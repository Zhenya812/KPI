# Компонентна діаграма CampusCare

Нижче наведено рендеровану Mermaid-модель компонентної архітектури. Вихідний UML Component Diagram у PlantUML збережено окремо у файлі [component-diagram.puml](component-diagram.puml).

```mermaid
flowchart LR
    Staff["Працівник-заявник<br/>(StaffMember)"]
    Agent["Технічний спеціаліст<br/>(SupportAgent)"]

    subgraph CC["CampusCare — межа системи"]
        subgraph UI_LAYER["UI"]
            UI["CampusCare UI"]
        end

        subgraph API_LAYER["API / Backend"]
            API["CampusCare API"]
        end

        subgraph APP["Application Services"]
            Request["RequestService"]
            Equipment["EquipmentService"]
            Cases["ServiceCaseService"]
            Logs["ServiceLogService"]
        end

        subgraph DATA["Data Access"]
            EquipmentRepo["EquipmentRepository"]
            CasesRepo["ServiceCaseRepository"]
            LogsRepo["ServiceLogRepository"]
            StaffRepo["StaffMemberRepository"]
            AgentRepo["SupportAgentRepository"]
        end

        DB[("CampusCare Database<br/>OrgUnit · StaffMember · Equipment<br/>ServiceCase · SupportAgent · ServiceLog")]
    end

    Staff --> UI
    Agent --> UI
    UI -->|"IRequestAPI"| API

    API -->|"IRequestOperations"| Request
    API -->|"IEquipmentQueries"| Equipment
    API -->|"IServiceCaseQueries"| Cases
    API -->|"IServiceLogOperations"| Logs

    Request -->|"IEquipmentStore"| EquipmentRepo
    Request -->|"IServiceCaseStore"| CasesRepo
    Request -->|"IStaffMemberStore"| StaffRepo

    Equipment -->|"IEquipmentStore"| EquipmentRepo

    Cases -->|"IServiceCaseStore"| CasesRepo
    Cases -->|"IServiceLogStore"| LogsRepo
    Cases -->|"IStaffMemberStore"| StaffRepo
    Cases -->|"ISupportAgentStore"| AgentRepo

    Logs -->|"IServiceLogStore"| LogsRepo
    Logs -->|"ISupportAgentStore"| AgentRepo

    EquipmentRepo -->|"читання"| DB
    CasesRepo -->|"читання / створення"| DB
    LogsRepo -->|"читання / створення"| DB
    StaffRepo -->|"читання"| DB
    AgentRepo -->|"читання"| DB
```

## Пояснення

- Стрілка від компонента-споживача до компонента-постачальника позначає required-залежність.
- Назва на стрілці — інтерфейс, який надає цільовий компонент.
- `CampusCare API` — внутрішній логічний шар між UI та прикладними сервісами. У Sequence Diagram Завдання 3 цей шар не деталізовано: прямий виклик `RequestUI → RequestService` відображає скорочений потік взаємодії, а не відсутність API в архітектурі.
- Для UC-01 `RequestService` звертається до `EquipmentRepository` безпосередньо через `IEquipmentStore`. Інтерфейс `IEquipmentQueries` надає `EquipmentService` для запитів, які маршрутизує API; `RequestService` у сценарії UC-01 його не використовує.
- Актори розташовані за межею CampusCare; прямого доступу до БД вони не мають.
- Зовнішні платформи не показані, оскільки їх не визначено в попередніх вимогах.

Це спрощене графічне подання логічної архітектурної моделі у Mermaid, а не повна UML-нотація provided/required інтерфейсів. Формальніше відображення інтерфейсів наведено у PlantUML-файлі. Модель не означає, що компоненти вже реалізовані або розгорнуті як окремі процеси.
