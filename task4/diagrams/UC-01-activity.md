# UC-01 — Діаграма процесу подання звернення

Діаграма описує подання працівником звернення про несправність обладнання. Використано одну нотацію — Mermaid flowchart як Activity Diagram.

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
    SEND_PRIORITY["RequestUI: Send Signal — повідомлення про некоректний пріоритет"]
    ACCEPT_PRIORITY["StaffMember: Accept Event — отримати повідомлення про пріоритет"]

    CORRECT{"Виправити дані?"}
    EDIT["StaffMember: виправити форму"]
    CANCEL((Завершення без створення звернення))

    FORK(("Fork — паралельне виконання"))
    PREPARE["RequestService: підготувати дані нового звернення"]
    LOOKUP["EquipmentRepository: знайти обладнання за інвентарним номером"]
    JOIN(("Join — дочекатися обох дій"))
    FOUND{"Обладнання знайдено?"}

    SEND_NOT_FOUND["RequestUI: Send Signal — повідомлення equipmentNotFound"]
    ACCEPT_NOT_FOUND["StaffMember: Accept Event — отримати повідомлення про відсутнє обладнання"]
    CHANGE_EQUIPMENT["StaffMember: вибрати інше зареєстроване обладнання"]

    CREATE["ServiceCaseRepository: створити ServiceCase зі статусом New"]
    CONFIRM["RequestUI: Send Signal — підтвердження подання звернення"]
    ACCEPT_CONFIRM["StaffMember: Accept Event — отримати підтвердження"]
    END((Завершення: звернення створено))

    START --> OPEN --> FILL --> SUBMIT --> RECEIVE --> VALIDATE --> SUBJECT
    SUBJECT -- "Ні" --> SEND_SUBJECT --> ACCEPT_SUBJECT --> CORRECT
    SUBJECT -- "Так" --> DESCRIPTION
    DESCRIPTION -- "Ні" --> SEND_DESCRIPTION --> ACCEPT_DESCRIPTION --> CORRECT
    DESCRIPTION -- "Так" --> PRIORITY
    PRIORITY -- "Ні" --> SEND_PRIORITY --> ACCEPT_PRIORITY --> CORRECT
    PRIORITY -- "Так" --> FORK

    CORRECT -- "Так" --> EDIT --> FILL
    CORRECT -- "Ні" --> CANCEL

    FORK --> PREPARE --> JOIN
    FORK --> LOOKUP --> JOIN
    JOIN --> FOUND
    FOUND -- "Ні" --> SEND_NOT_FOUND --> ACCEPT_NOT_FOUND --> CHANGE_EQUIPMENT --> FILL
    FOUND -- "Так" --> CREATE --> CONFIRM --> ACCEPT_CONFIRM --> END
```

## Пояснення позначень

- **Fork** розділяє процес на дві паралельні дії: підготовку даних звернення та пошук обладнання.
- **Join** позначає очікування завершення обох дій. Перевірка результату пошуку виконується після їх об'єднання.
- **Send Signal** і **Accept Event** показують надсилання повідомлення інтерфейсом та його отримання працівником.
- Після помилки працівник може виправити дані й повторити подання або завершити процес.
- Якщо обладнання не знайдено, звернення не створюється. Якщо його знайдено, створюється один `ServiceCase` зі статусом `New`; автоматичне призначення `SupportAgent` і створення `ServiceLog` не виконуються.
