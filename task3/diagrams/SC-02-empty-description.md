# Sequence Diagram — SC-02: Відмова через порожній опис

## Призначення

Діаграма деталізує сценарій **UC01-S02 — «Відмова через незаповнений опис проблеми»** із Завдання 2. Вона показує, як CampusCare виявляє порожній опис під час перевірки форми, повертає помилку та залишає форму доступною для виправлення.

## Учасники

- **StaffMember** — працівник-заявник, який заповнює та надсилає форму.
- **RequestUI** — приймає дані форми й показує повідомлення про помилку.
- **RequestService** — перевіряє дані звернення та повертає результат валідації.

У цьому сценарії не потрібні EquipmentRepository і ServiceCaseRepository: помилку виявлено до пошуку обладнання та до створення звернення. Ці компоненти не викликаються.

## Діаграма

```mermaid
sequenceDiagram
    actor StaffMember
    participant RequestUI
    participant RequestService

    StaffMember->>RequestUI: selectEquipment("INV-2048")
    RequestUI-->>StaffMember: selectedEquipment("INV-2048")

    StaffMember->>RequestUI: enterSubject("Не вмикається монітор")
    StaffMember->>RequestUI: enterDescription("")
    StaffMember->>RequestUI: selectPriority("Normal")
    StaffMember->>RequestUI: submitRequest()

    activate RequestUI
    RequestUI->>RequestService: submitRequest(staffMemberId, requestData)
    activate RequestService

    RequestService->>RequestService: validateSubject(subject)
    RequestService-->>RequestService: subjectIsValid

    opt Description is empty
        RequestService->>RequestService: validateDescription("")
        RequestService-->>RequestService: validationFailed("DESCRIPTION_REQUIRED")
        RequestService-->>RequestUI: requestRejected("DESCRIPTION_REQUIRED")
        RequestUI-->>StaffMember: showDescriptionRequiredError()
        RequestUI-->>StaffMember: keepSubmissionFormOpen()
    end

    Note over RequestService: EquipmentRepository і ServiceCaseRepository не викликаються; ServiceCase не створюється

    deactivate RequestService
    deactivate RequestUI
```

## Послідовність взаємодії

1. Працівник вибирає зареєстроване обладнання INV-2048.
2. Уводить тему «Не вмикається монітор», залишає опис порожнім і вибирає пріоритет Normal.
3. Працівник надсилає форму через RequestUI.
4. RequestUI передає ідентифікатор заявника та дані форми до RequestService.
5. RequestService перевіряє тему й отримує позитивний результат.
6. Під час перевірки опису сервіс виявляє порожнє значення та повертає помилку DESCRIPTION_REQUIRED.
7. RequestUI показує повідомлення про необхідність заповнити опис і залишає форму відкритою для виправлення.

## Відповідність моделі даних і вимогам

- Сценарій відповідає Gherkin **UC01-S02** та функціональним вимогам **FR-07** і **FR-08** із Завдання 2.
- Новий ServiceCase не створюється, тому зв'язки із StaffMember та Equipment не записуються.
- SupportAgent не призначається, ServiceLog не створюється.
- Оскільки опис порожній, сценарій завершується на перевірці даних; звернення не передається до компонента збереження.

Джерела: [Gherkin UC-01](../../task2/scenarios/UC-01-submit-request.md), [функціональні вимоги](../../task2/requirements/functional.md), [ER-модель](../../task1/README.md).

## Пояснення елементів діаграми

- opt показує обробку ситуації, коли опис порожній. Для цього окремого сценарію умова фрагмента виконується.
- Пунктирні стрілки показують результати перевірки та повернення помилки.
- Activation bars RequestUI і RequestService охоплюють обробку запиту та умовний фрагмент повністю.
- Відсутність EquipmentRepository і ServiceCaseRepository на діаграмі підкреслює, що валідація завершується до пошуку обладнання та збереження звернення.
