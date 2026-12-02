# Sequence Diagram — SC-01: Успішне подання звернення

## Призначення

Діаграма деталізує сценарій **UC01-S01 — «Успішне подання звернення»** із Завдання 2. Вона показує взаємодію працівника-заявника з інтерфейсом і внутрішніми компонентами CampusCare: від надсилання заповненої форми до збереження нового звернення та отримання підтвердження.

## Учасники

- **StaffMember** — працівник-заявник, який вибирає обладнання та надсилає звернення.
- **RequestUI** — приймає дані форми та показує результат подання.
- **RequestService** — координує перевірку введених даних, пошук обладнання та створення звернення.
- **EquipmentRepository** — знаходить зареєстровану одиницю обладнання за інвентарним номером.
- **ServiceCaseRepository** — зберігає нове звернення та повертає результат збереження.

RequestUI, RequestService і репозиторії — логічні компоненти взаємодії, а не нові сутності ER-моделі. Вони працюють із даними StaffMember, Equipment та ServiceCase, визначеними в Завданні 1.

## Діаграма

```mermaid
sequenceDiagram
    actor StaffMember
    participant RequestUI
    participant RequestService
    participant EquipmentRepository
    participant ServiceCaseRepository

    StaffMember->>RequestUI: selectEquipment("INV-2048")
    RequestUI-->>StaffMember: selectedEquipment("INV-2048")

    StaffMember->>RequestUI: enterRequestData(subject, description, priority)
    StaffMember->>RequestUI: submitRequest()
    activate RequestUI

    RequestUI->>RequestService: submitRequest(staffMemberId, requestData)
    activate RequestService

    loop For each required field: subject, description, priority
        RequestService->>RequestService: validateRequiredField(field, value)
        RequestService-->>RequestService: fieldIsValid
    end

    RequestService->>EquipmentRepository: findByInventoryTag("INV-2048")
    activate EquipmentRepository
    EquipmentRepository->>EquipmentRepository: findEquipment()
    EquipmentRepository-->>RequestService: equipmentFound(equipmentId)
    deactivate EquipmentRepository

    RequestService->>ServiceCaseRepository: createServiceCase(staffMemberId, equipmentId, subject, description, priority)
    activate ServiceCaseRepository
    ServiceCaseRepository->>ServiceCaseRepository: saveServiceCase(status = "New")
    ServiceCaseRepository-->>RequestService: serviceCaseCreated(caseNo, reported_at)
    deactivate ServiceCaseRepository

    Note over RequestService,ServiceCaseRepository: Новий ServiceCase не має призначеного SupportAgent і записів ServiceLog

    RequestService-->>RequestUI: requestCreated(caseNo, status = "New", reported_at)
    deactivate RequestService

    RequestUI-->>StaffMember: showSubmissionConfirmation(caseNo)
    deactivate RequestUI
```

## Послідовність взаємодії

1. Працівник вибирає зареєстроване обладнання з інвентарним номером INV-2048.
2. Інтерфейс повертає вибрану одиницю обладнання.
3. Працівник уводить тему, опис проблеми та пріоритет і надсилає форму.
4. RequestUI передає ідентифікатор поточного заявника та дані звернення до RequestService.
5. RequestService послідовно перевіряє тему, опис і пріоритет. Фрагмент loop показує повторення однакової операції для кожного обов'язкового поля.
6. EquipmentRepository знаходить обладнання за інвентарним номером і повертає його ідентифікатор.
7. ServiceCaseRepository зберігає одне нове звернення зі статусом New та повертає номер звернення й час подання.
8. RequestService повертає результат до інтерфейсу, а RequestUI показує працівникові підтвердження.

## Відповідність моделі даних

- Створюється один ServiceCase.
- Звернення пов'язується з поточним StaffMember та знайденим Equipment.
- Початковий статус звернення — New; фіксується час reported_at.
- Поточний виконавець SupportAgent не призначається автоматично.
- Записи ServiceLog під час подання не створюються.

Ці правила відповідають сценарію [UC01-S01 у Завданні 2](../../task2/scenarios/UC-01-submit-request.md) та ER-моделі [Завдання 1](../../task1/README.md).

## Пояснення елементів діаграми

- Суцільні стрілки показують виклики операцій між учасниками.
- Пунктирні стрілки показують повернення результатів викликів.
- Activation bars охоплюють період обробки запиту відповідним учасником.
- Фрагмент loop використано для послідовної перевірки трьох обов'язкових полів.
- Діаграма описує тільки успішний сценарій UC01-S01; відмови через порожній опис, відсутнє обладнання або порожню тему винесені в окремі діаграми.
