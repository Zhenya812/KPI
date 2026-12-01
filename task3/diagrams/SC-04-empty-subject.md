# Sequence Diagram — SC-04: Відмова через порожню тему

## Призначення

Діаграма деталізує сценарій **UC01-S04 — «Відмова через незаповнену тему звернення»** із Завдання 2. Вона показує, як CampusCare виявляє порожню тему під час перевірки форми, повертає повідомлення про помилку та залишає форму доступною для виправлення.

## Учасники

- **StaffMember** — працівник-заявник, який заповнює та надсилає форму.
- **RequestUI** — приймає дані форми й показує повідомлення про помилку.
- **RequestService** — перевіряє обов'язкові поля та повертає результат валідації.

У цьому сценарії не потрібні EquipmentRepository і ServiceCaseRepository: порожню тему виявлено до пошуку обладнання та до створення звернення.

## Діаграма

```mermaid
sequenceDiagram
    actor StaffMember
    participant RequestUI
    participant RequestService

    StaffMember->>RequestUI: selectEquipment("INV-2048")
    RequestUI-->>StaffMember: selectedEquipment("INV-2048")

    StaffMember->>RequestUI: enterSubject("")
    StaffMember->>RequestUI: enterDescription("Після натискання кнопки живлення екран не реагує")
    StaffMember->>RequestUI: selectPriority("Normal")
    StaffMember->>RequestUI: submitRequest()

    activate RequestUI
    RequestUI->>RequestService: submitRequest(staffMemberId, requestData)
    activate RequestService

    alt Subject is empty
        RequestService->>RequestService: validateSubject("")
        RequestService-->>RequestService: validationFailed("SUBJECT_REQUIRED")
        RequestService-->>RequestUI: requestRejected("SUBJECT_REQUIRED")
        RequestUI-->>StaffMember: showSubjectRequiredError()
        RequestUI-->>StaffMember: keepSubmissionFormOpen()
    else Subject is provided
        RequestService->>RequestService: validateSubject(subject)
        RequestService-->>RequestService: subjectIsValid
        Note over RequestService: Подальші перевірки та пошук обладнання не деталізуються в SC-04
    end

    Note over RequestService,RequestUI: Репозиторії не викликаються, ServiceCase не створюється

    deactivate RequestService
    deactivate RequestUI
```

## Послідовність взаємодії

1. Працівник вибирає зареєстроване обладнання INV-2048.
2. Уводить опис проблеми та пріоритет Normal, але залишає тему порожньою.
3. Працівник надсилає форму через RequestUI.
4. RequestUI передає ідентифікатор заявника та дані форми до RequestService.
5. RequestService перевіряє тему та виявляє порожнє значення.
6. Сервіс повертає помилку SUBJECT_REQUIRED.
7. RequestUI повідомляє про необхідність указати тему й залишає форму доступною для виправлення.

## Відповідність моделі даних і вимогам

- Сценарій відповідає Gherkin **UC01-S04** та функціональним вимогам **FR-07** і **FR-11** із Завдання 2.
- Новий ServiceCase не створюється, тому зв'язки із StaffMember та Equipment не зберігаються.
- EquipmentRepository і ServiceCaseRepository не викликаються.
- SupportAgent не призначається, ServiceLog не створюється.

Джерела: [Gherkin UC-01](../../task2/scenarios/UC-01-submit-request.md), [функціональні вимоги](../../task2/requirements/functional.md), [ER-модель](../../task1/README.md).

## Пояснення елементів діаграми

- Фрагмент **alt** розділяє результати перевірки: тема порожня або тема заповнена.
- У гілці UC01-S04 сервіс повертає SUBJECT_REQUIRED, а інтерфейс показує повідомлення та залишає форму відкритою.
- Пунктирні стрілки позначають return-повідомлення з результатами перевірки та відмови.
- Activation bars RequestUI і RequestService охоплюють умовний фрагмент повністю.
- Пошук обладнання й збереження звернення не входять до цього сценарію; успішний шлях наведено в [SC-01](SC-01-success.md).
