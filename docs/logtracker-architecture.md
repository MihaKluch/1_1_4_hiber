# Архитектурная схема проекта LogTracker

## 1. Общая схема сервисов

```text
Frontend / Mobile App
        |
        v
API Gateway
        |
        |---- Auth Service
        |---- Order Service
        |---- Driver Service
        |---- Trip Service
        |---- Fuel Report Service
        |---- Finance Report Service
        |---- Media Service
        |---- Report Generator Service
        |---- Notification Service
```

## 2. Общая схема взаимодействия

```text
User / Driver / Manager
        |
        v
API Gateway
        |
        v
Order Service  ---- Kafka ----> Notification Service
        |                         ^
        |                         |
        v                         |
Trip Service  ---- Kafka ---------|
        |
        v
Fuel Report Service ---- Kafka ----> Report Generator Service
        |                              |
        v                              v
Media Service <------------------- PDF file
        |
        v
MinIO/S3

Finance Report Service ---- Kafka ---> Report Generator Service
        |                              |
        v                              v
Media Service <------------------- PDF file
        |
        v
MinIO/S3
```

## 3. Основные сервисы и их ответственность

### API Gateway

Назначение:

* единая точка входа;
* маршрутизация запросов;
* проверка JWT;
* CORS;
* проксирование запросов к сервисам.

Не имеет своей бизнес-БД.

### Auth Service

Назначение:

* регистрация;
* логин;
* выдача JWT;
* роли пользователей.

База данных: `auth_db`

Таблицы:

```text
users
- id
- username
- email
- password
- enabled
- created_at
- updated_at

roles
- id
- name

users_roles
- user_id
- role_id

refresh_tokens
- id
- user_id
- token
- expires_at
- created_at
```

### Order Service

Назначение:

* создание заказов;
* управление статусами доставки;
* отмена заказа;
* завершение доставки;
* публикация событий в Kafka;
* Transactional Outbox.

База данных: `order_db`

Таблицы:

```text
orders
- id
- order_number
- customer_name
- customer_phone
- pickup_address
- delivery_address
- status
- driver_id
- trip_id
- created_at
- updated_at

order_status_history
- id
- order_id
- old_status
- new_status
- changed_by
- changed_at
- comment

routes
- id
- order_id
- start_point
- end_point
- distance_km
- estimated_time_minutes

outbox_events
- id
- aggregate_type
- aggregate_id
- event_type
- payload
- status
- created_at
- published_at
```

### Driver Service

Назначение:

* хранение водителей;
* статусы водителей;
* связь водителя с автомобилем;
* проверка доступности водителя.

База данных: `driver_db`

Таблицы:

```text
drivers
- id
- user_id
- first_name
- last_name
- phone
- status
- created_at
- updated_at

vehicles
- id
- plate_number
- brand
- model
- fuel_type
- current_mileage
- active

driver_vehicle_assignments
- id
- driver_id
- vehicle_id
- assigned_from
- assigned_to
- active
```

### Trip Service

Назначение:

* создание рейса;
* назначение водителя;
* назначение автомобиля;
* добавление заказов в рейс;
* закрытие рейса.

База данных: `trip_db`

Таблицы:

```text
trips
- id
- trip_number
- driver_id
- vehicle_id
- status
- started_at
- completed_at
- closed_at
- created_at
- updated_at

trip_orders
- id
- trip_id
- order_id
- sequence_number

trip_status_history
- id
- trip_id
- old_status
- new_status
- changed_by
- changed_at
```

Статусы рейса:

```text
CREATED
ASSIGNED
IN_PROGRESS
COMPLETED
CLOSED
CANCELLED
```

### Fuel Report Service

Назначение:

* создание топливного отчёта;
* расчёт километража;
* расчёт расхода топлива;
* расчёт стоимости топлива;
* отправка отчёта менеджеру.

База данных: `fuel_report_db`

Таблицы:

```text
fuel_reports
- id
- driver_id
- vehicle_id
- trip_id
- report_date
- start_mileage
- end_mileage
- distance_km
- fuel_filled_liters
- fuel_used_liters
- fuel_price_per_liter
- total_fuel_cost
- average_consumption
- receipt_file_id
- status
- comment
- created_at
- updated_at

fuel_report_status_history
- id
- fuel_report_id
- old_status
- new_status
- changed_by
- changed_at
- comment

outbox_events
- id
- aggregate_type
- aggregate_id
- event_type
- payload
- status
- created_at
- published_at
```

Формулы:

```text
distance_km = end_mileage - start_mileage

average_consumption = fuel_used_liters / distance_km * 100

total_fuel_cost = fuel_filled_liters * fuel_price_per_liter
```

### Finance Report Service

Назначение:

* создание денежного отчёта;
* учёт полученных денег;
* учёт расходов;
* расчёт баланса;
* определение, кто кому должен.

База данных: `finance_report_db`

Таблицы:

```text
money_reports
- id
- driver_id
- trip_id
- period_start
- period_end
- total_received
- total_expenses
- final_balance
- balance_type
- status
- comment
- created_at
- updated_at

money_incomes
- id
- report_id
- received_date
- source
- amount
- comment

money_expenses
- id
- report_id
- expense_date
- category
- amount
- receipt_file_id
- comment

money_report_status_history
- id
- money_report_id
- old_status
- new_status
- changed_by
- changed_at
- comment

outbox_events
- id
- aggregate_type
- aggregate_id
- event_type
- payload
- status
- created_at
- published_at
```

Формула:

```text
final_balance = total_received - total_expenses
```

Логика:

```text
final_balance > 0  → DRIVER_OWES_COMPANY
final_balance < 0  → COMPANY_OWES_DRIVER
final_balance = 0  → BALANCED
```

### Media Service

Назначение:

* загрузка файлов;
* хранение файлов в MinIO/S3;
* хранение метаданных;
* связь файлов с заказами, отчётами и PDF.

База данных: `media_db`

Таблицы:

```text
media_files
- id
- owner_type
- owner_id
- original_filename
- content_type
- size
- bucket
- object_key
- uploaded_by
- uploaded_at

file_links
- id
- file_id
- linked_service
- linked_entity_id
- linked_entity_type
```

Типы `owner_type`:

```text
ORDER
PROOF_OF_DELIVERY
FUEL_REPORT
MONEY_REPORT
MONEY_EXPENSE
PDF_REPORT
```

Хранилище: MinIO / S3.

### Report Generator Service

Назначение:

* генерация PDF;
* создание PDF по топливному отчёту;
* создание PDF по денежному отчёту;
* сохранение PDF через Media Service;
* публикация события о готовности PDF.

Можно сделать без отдельной БД на первом этапе.

Если нужна БД:

```text
generated_reports
- id
- source_type
- source_id
- file_id
- status
- generated_at
- error_message
```

### Notification Service

Назначение:

* получение событий из Kafka;
* отправка email;
* отправка PDF менеджеру;
* уведомление водителя о статусе отчёта.

База данных: `notification_db`

Таблицы:

```text
notifications
- id
- recipient
- subject
- message
- status
- type
- created_at
- sent_at

notification_attempts
- id
- notification_id
- attempt_number
- status
- error_message
- created_at
```

## 4. Kafka topics

### Order topics

```text
order.created
order.status.changed
order.driver.assigned
order.delivered
order.cancelled
```

### Trip topics

```text
trip.created
trip.started
trip.completed
trip.closed
```

### Fuel report topics

```text
fuel-report.created
fuel-report.submitted
fuel-report.approved
fuel-report.rejected
```

### Finance report topics

```text
finance-report.created
finance-report.submitted
finance-report.approved
finance-report.rejected
finance-report.paid
finance-report.closed
```

### PDF topics

```text
pdf.generation.requested
pdf.generated
pdf.generation.failed
```

### Notification topics

```text
notification.email.requested
notification.email.sent
notification.email.failed
```

### Dead Letter Topics

```text
order.dlt
trip.dlt
fuel-report.dlt
finance-report.dlt
pdf.dlt
notification.dlt
```

## 5. Кто с кем общается

### Через REST

```text
Frontend → API Gateway
API Gateway → Auth Service
API Gateway → Order Service
API Gateway → Driver Service
API Gateway → Trip Service
API Gateway → Fuel Report Service
API Gateway → Finance Report Service
API Gateway → Media Service
```

### Через Kafka

```text
Order Service → Notification Service
Order Service → Trip Service

Trip Service → Fuel Report Service
Trip Service → Finance Report Service
Trip Service → Notification Service

Fuel Report Service → Report Generator Service
Fuel Report Service → Notification Service

Finance Report Service → Report Generator Service
Finance Report Service → Notification Service

Report Generator Service → Media Service
Report Generator Service → Notification Service

Media Service → Notification Service
```

## 6. Пример полного бизнес-процесса

### Доставка

```text
1. Manager создаёт заказ.
2. Frontend отправляет запрос в API Gateway.
3. API Gateway направляет запрос в Order Service.
4. Order Service сохраняет заказ в order_db.
5. Order Service создаёт outbox event.
6. Outbox publisher отправляет событие order.created в Kafka.
7. Notification Service получает событие и отправляет уведомление.
8. Manager создаёт рейс в Trip Service.
9. В рейс добавляется водитель, автомобиль и заказы.
10. Водитель выполняет доставку.
11. Order Service меняет статусы заказа.
12. После доставки водитель загружает proof-of-delivery файл.
13. Media Service сохраняет файл в MinIO/S3.
```

### Топливный отчёт

```text
1. Driver открывает рейс.
2. Driver создаёт fuel report.
3. Вводит начальный и конечный километраж.
4. Вводит литры топлива и цену.
5. Fuel Report Service рассчитывает:
   - distance_km;
   - average_consumption;
   - total_fuel_cost.
6. Driver загружает чек через Media Service.
7. Driver отправляет отчёт.
8. Fuel Report Service публикует fuel-report.submitted.
9. Report Generator Service получает событие.
10. Report Generator Service генерирует PDF.
11. PDF сохраняется через Media Service в MinIO.
12. Notification Service отправляет PDF менеджеру.
```

### Денежный отчёт

```text
1. Driver создаёт money report.
2. Добавляет полученные деньги.
3. Добавляет расходы.
4. Finance Report Service считает:
   - total_received;
   - total_expenses;
   - final_balance;
   - balance_type.
5. Driver отправляет отчёт.
6. Manager проверяет отчёт.
7. Manager утверждает или отклоняет отчёт.
8. После утверждения генерируется PDF.
9. PDF отправляется менеджеру и/или водителю.
```

## 7. Минимальная архитектура для MVP

Чтобы не перегрузить проект, сначала делаем так:

```text
API Gateway можно временно не делать.

MVP сервисы:

1. Order Service
2. Trip Service
3. Fuel Report Service
4. Finance Report Service
5. Media Service
6. Report Generator Service
```

На первом этапе можно запускать их напрямую через порты:

```text
Order Service              : 8081
Trip Service               : 8082
Fuel Report Service        : 8083
Finance Report Service     : 8084
Media Service              : 8085
Report Generator Service   : 8086
Notification Service       : 8087
Auth Service               : 8088
API Gateway                : 8080
```

## 8. Инфраструктура проекта

```text
PostgreSQL
Kafka
MinIO
Docker Compose
Prometheus
Grafana
```

## 9. Рекомендуемая структура репозиториев

Вариант 1 — monorepo:

```text
log-tracker/
  api-gateway/
  auth-service/
  order-service/
  driver-service/
  trip-service/
  fuel-report-service/
  finance-report-service/
  media-service/
  report-generator-service/
  notification-service/
  docker-compose.yml
```

Вариант 2 — отдельные репозитории:

```text
log-tracker-api-gateway
log-tracker-auth-service
log-tracker-order-service
log-tracker-driver-service
log-tracker-trip-service
log-tracker-fuel-report-service
log-tracker-finance-report-service
log-tracker-media-service
log-tracker-report-generator-service
log-tracker-notification-service
log-tracker-infrastructure
```

Для обучения лучше начать с monorepo.
