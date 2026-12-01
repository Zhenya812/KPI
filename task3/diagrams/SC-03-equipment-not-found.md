# Sequence Diagram — SC-03: Обладнання відсутнє в реєстрі

## Призначення

Діаграма деталізує сценарій **UC01-S03 — «Відмова, якщо обладнання відсутнє в реєстрі»** із Завдання 2. Вона показує, як CampusCare перевіряє введені дані, шукає обладнання за інвентарним номером і відхиляє подання, якщо відповідного запису немає.

## Учасники

- **StaffMember** — працівник-заявник, який заповнює та надсилає форму.
- **RequestUI** — приймає дані форми й показує повідомлення про результат пошуку.
- **RequestService** — перевіряє поля та координує пошук обладнання.
- **EquipmentRepository** — шукає обладнання за інвентарним номером і повертає знайдений запис або результат «не знайдено».

RequestService і EquipmentRepository є логічними компонентами взаємодії. Вони працюють із сутністю Equipment з ER-моделі, але самі не є її сутностями.

## Діаграма

```mermaid
sequenceDiagram
    actor StaffMember
    participant RequestUI
    participant RequestService
    participant EquipmentRepository

    StaffMember->>RequestUI: enterInventoryTag("INV-9999")
    StaffMember->>RequestUI: enterRequestData(subject, description, priority)
    StaffMember->>RequestUI: submitRequest()

    activate RequestUI
    RequestUI->>RequestService: submitRequest(staffMemberId, requestData)
    activate RequestService

    RequestService->>RequestService: validateSubject(subject)
    RequestService-->>RequestService: subjectIsValid
    RequestService->>RequestService: validateDescription(description)
    RequestService-->>RequestService: descriptionIsValid
    RequestService->>RequestService: validatePriority(priority)
    RequestService-->>RequestService: priorityIsValid

    RequestService->>EquipmentRepository: findByInventoryTag("INV-9999")
    activate EquipmentRepository

    alt Equipment is not registered
        EquipmentRepository->>EquipmentRepository: findEquipmentByInventoryTag()
        EquipmentRepository-->>RequestService: equipmentNotFound()
        RequestService-->>RequestUI: requestRejected("EQUIPMENT_NOT_FOUND")
        RequestUI-->>StaffMember: showEquipmentNotFoundError()
        RequestUI-->>StaffMember: suggestRegisteredEquipment()
    else Equipment is registered
        EquipmentRepository->>EquipmentRepository: findEquipmentByInventoryTag()
        EquipmentRepository-->>RequestService: equipmentFound(equipmentId)
        Note over RequestService: Продовження успішного сценарію показано в SC-01
    end

    deactivate EquipmentRepository
    deactivate RequestService
    deactivate RequestUI
```

## Послідовність взаємодії

1. Працівник указує інвентарний номер **INV-9999**, тему, опис проблеми та пріоритет.
2. Працівник надсилає форму через **RequestUI**.
3. **RequestUI** передає ідентифікатор заявника та дані звернення до **RequestService**.
4. **RequestService** перевіряє тему, опис і допустимість пріоритету.
5. Після успішної перевірки полів **RequestService** звертається до **EquipmentRepository** із запитом пошуку за номером **INV-9999**.
6. У гілці, що відповідає UC01-S03, репозиторій повертає результат **equipmentNotFound()**.
7. **RequestService** відхиляє подання з помилкою **EQUIPMENT_NOT_FOUND**.
8. **RequestUI** повідомляє працівника, що обладнання не знайдено, та пропонує вибрати зареєстровану одиницю.

## Відповідність моделі даних і вимогам

- Сценарій відповідає Gherkin **UC01-S03** та функціональним вимогам **FR-07**, **FR-09** і **FR-10** із Завдання 2.
- У межах негативної гілки новий **ServiceCase** не створюється.
- Оскільки звернення не створюється, зв'язки ServiceCase із StaffMember та Equipment не зберігаються.
- **ServiceCaseRepository** не викликається; **SupportAgent** не призначається, **ServiceLog** не створюється.

Джерела: [Gherkin UC-01](../../task2/scenarios/UC-01-submit-request.md), [функціональні вимоги](../../task2/requirements/functional.md), [ER-модель](../../task1/README.md).

## Пояснення елементів діаграми

- Фрагмент **alt** розділяє два результати пошуку: обладнання не зареєстроване або знайдене.
- У гілці UC01-S03 повертається помилка, а інтерфейс показує повідомлення та пропонує вибрати зареєстроване обладнання.
- Пунктирні стрілки позначають return-повідомлення з результатами перевірок і пошуку.
- Activation bars RequestUI, RequestService та EquipmentRepository охоплюють обробку запиту й умовний фрагмент.
- Гілка, у якій обладнання знайдено, не деталізується тут: продовження успішного подання наведено в [SC-01](SC-01-success.md).
