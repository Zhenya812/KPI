
# UC-01 — Діаграма процесу подання звернення

Діаграма описує процес подання працівником звернення про несправність обладнання. Використано одну нотацію — Activity Diagram у вигляді Mermaid flowchart.

## Діаграма

```mermaid
flowchart TD
    START((Початок))
    OPEN["StaffMember: відкрити форму подання"]
    FILL["StaffMember: вибрати обладнання, ввести тему, опис і пріоритет"]
    SUBMIT["StaffMember: надіслати форму"]
    RECEIVE["RequestUI: прийняти дані форми"]
    VALIDATE["RequestService: перевірити тему, опис і пріоритет"]

    SUBJECT{"Тему вказано?"}
    DESCRIPTION{"Опис заповнено?"}
    PRIORITY{"Пріоритет допустимий?"}

    SEND_SUBJECT["RequestUI: Send Signal — SUBJECT_REQUIRED"]
    ACCEPT_SUBJECT["StaffMember: Accept Event — отримати повідомлення про порожню тему"]
    SEND_DESCRIPTION["RequestUI: Send Signal — DESCRIPTION_REQUIRED"]
    ACCEPT_DESCRIPTION["StaffMember: Accept Event — отримати повідомлення про порожній опис"]
    SEND_PRIORITY["RequestUI: Send Signal — повідомлення про недопустимий пріоритет"]
    ACCEPT_PRIORITY["StaffMember: Accept Event — отримати повідомлення про пріоритет"]

    CORRECT{"Працівник продовжує подання?"}
    EDIT["StaffMember: виправити дані форми"]
    CANCEL((Завершення: подання припинено))

    FORK(("Fork — паралельне виконання"))
    PREPARE["RequestService: підготувати дані нового звернення"]
    LOOKUP["EquipmentRepository: знайти обладнання за інвентарним номером"]
    JOIN(("Join — дочекатися обох дій"))
    FOUND{"Обладнання знайдено?"}

    SEND_NOT_FOUND["RequestUI: Send Signal — EQUIPMENT_NOT_FOUND"]
    ACCEPT_NOT_FOUND["StaffMember: Accept Event — отримати повідомлення про відсутнє обладнання"]
    EQUIPMENT_RESPONSE{"Працівник продовжує подання?"}
    CHANGE_EQUIPMENT["StaffMember: вибрати інше зареєстроване обладнання"]
    RETRY_EQUIPMENT{"Повторити подання?"}
    STOP_EQUIPMENT((Завершення: припинити подання))

    CREATE["ServiceCaseRepository: створити ServiceCase зі статусом New"]
    CONFIRM["RequestUI: Send Signal — підтвердження подання звернення"]
    ACCEPT_CONFIRM["StaffMember: Accept Event — отримати підтвердження (відповідь не потрібна)"]
    END((Завершення: звернення створено))

    START --> OPEN --> FILL --> SUBMIT --> RECEIVE --> VALIDATE --> SUBJECT

    SUBJECT -- "Ні" --> SEND_SUBJECT --> ACCEPT_SUBJECT --> CORRECT
    SUBJECT -- "Так" --> DESCRIPTION

    DESCRIPTION -- "Ні" --> SEND_DESCRIPTION --> ACCEPT_DESCRIPTION --> CORRECT
    DESCRIPTION -- "Так" --> PRIORITY

    PRIORITY -- "Ні" --> SEND_PRIORITY --> ACCEPT_PRIORITY --> CORRECT
    PRIORITY -- "Так" --> FORK

    CORRECT -- "Так, виправити" --> EDIT --> FILL
    CORRECT -- "Ні, закрити форму або не продовжувати" --> CANCEL

    FORK --> PREPARE --> JOIN
    FORK --> LOOKUP --> JOIN
    JOIN --> FOUND

    FOUND -- "Ні" --> SEND_NOT_FOUND --> ACCEPT_NOT_FOUND --> EQUIPMENT_RESPONSE
    EQUIPMENT_RESPONSE -- "Так" --> CHANGE_EQUIPMENT --> RETRY_EQUIPMENT
    EQUIPMENT_RESPONSE -- "Ні, закрити форму або не продовжувати" --> STOP_EQUIPMENT
    RETRY_EQUIPMENT -- "Так" --> FILL
    RETRY_EQUIPMENT -- "Ні, припинити подання" --> STOP_EQUIPMENT

    FOUND -- "Так" --> CREATE --> CONFIRM --> ACCEPT_CONFIRM --> END
```

## Пояснення позначень

- **Fork** розділяє процес на дві паралельні дії: підготовку даних звернення та пошук обладнання.
- **Join** об'єднує ці дії. Створення звернення відбувається тільки після завершення обох гілок та успішного пошуку обладнання.
- **Send Signal** і **Accept Event** показують, хто надсилає повідомлення та хто його отримує.
- Після повідомлення про помилку працівник може виправити дані й повторити подання або закрити форму. У другому випадку процес завершується без створення звернення.
- Після повідомлення про відсутнє обладнання працівник може вибрати іншу одиницю та повторити подання або припинити процес.
- Після успішного підтвердження відповідь працівника не очікується, процес завершується.
- У негативних гілках звернення не створюється. Успішна гілка створює один `ServiceCase` зі статусом `New`, без автоматичного призначення `SupportAgent` і без записів `ServiceLog`.

