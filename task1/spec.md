# Специфікація CampusCare

## Намір і межі

CampusCare — концептуальна модель обліку звернень про несправності обладнання в університеті: працівник повідомляє про проблему, спеціаліст опрацьовує її та фіксує виконані дії.

Модель охоплює підрозділи, працівників-заявників, обладнання, звернення, технічних спеціалістів і записи про роботи. Закупівлі, склад запчастин, фінанси, чергування та фізична схема БД не входять до цього завдання.

## Сутності та атрибути

- **OrgUnit** — підрозділ: `unit_code`, `name`, `unit_type`, `building`, `contact_email`.
- **StaffMember** — працівник-заявник: `staff_code`, `full_name`, `work_email`, `position`.
- **Equipment** — одиниця обладнання: `inventory_tag`, `name`, `category`, `manufacturer`, `model`, `serial_number`, `condition`, `location_note`.
- **ServiceCase** — звернення: `case_no`, `subject`, `description`, `priority`, `status`, `reported_at`, `closed_at`.
- **SupportAgent** — технічний спеціаліст: `agent_code`, `full_name`, `work_email`, `specialization`, `availability`.
- **ServiceLog** — запис про дію: `log_no`, `logged_at`, `action_type`, `details`, `time_spent_minutes`, `result`.

## Зв'язки та кардинальності

- **OrgUnit—StaffMember:** підрозділ має 0..* працівників; працівник належить одному підрозділу.
- **OrgUnit—Equipment:** підрозділ обліковує 0..* одиниць; обладнання належить одному підрозділу.
- **StaffMember—ServiceCase:** працівник подає 0..* звернень; звернення має одного заявника.
- **Equipment—ServiceCase:** обладнання фігурує в 0..* зверненнях; звернення стосується однієї одиниці.
- **SupportAgent—ServiceCase:** спеціаліст має 0..* призначень; звернення має 0..1 поточного виконавця.
- **ServiceCase—ServiceLog:** звернення має 0..* записів; запис належить одному зверненню.
- **SupportAgent—ServiceLog:** спеціаліст створює 0..* записів; кожен запис має одного автора.

Історія перепризначень не моделюється; ServiceLog описує виконані дії.

## Критерії приймання

1. `unit_code`, `staff_code`, `inventory_tag`, `case_no`, `agent_code` і `log_no` — унікальні рядкові бізнес-ідентифікатори. `work_email` унікальна окремо для StaffMember і SupportAgent.
2. Кожен Equipment належить одному OrgUnit; зв'язку Equipment—StaffMember немає.
3. Кожен ServiceCase має одного заявника й одну одиницю Equipment; SupportAgent необов'язковий (0..1).
4. ServiceCase може мати 0..* ServiceLog; кожен запис належить одному зверненню та має одного автора SupportAgent.
5. `priority`: `Low`, `Normal`, `High`, `Critical`; `status`: `New`, `Assigned`, `In progress`, `Waiting`, `Resolved`, `Closed`.
6. `time_spent_minutes` — ціле невід'ємне число. Для `Closed` `closed_at` обов'язкова; для інших статусів не заповнюється. Дата `closed_at` не передує `reported_at`.
7. ER-модель містить лише сутності, атрибути, зв'язки й кардинальності: без SQL, ORM, PK/FK та сполучних сутностей для зв'язків без власних атрибутів.
