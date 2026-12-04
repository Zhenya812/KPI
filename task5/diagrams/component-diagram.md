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
- Актори розташовані за межею CampusCare; прямого доступу до БД вони не мають.
- Зовнішні платформи не показані, оскільки їх не визначено в попередніх вимогах.

Це логічна архітектурна модель. Вона не означає, що компоненти вже реалізовані або розгорнуті як окремі процеси.
