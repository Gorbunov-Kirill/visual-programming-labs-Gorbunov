# Отчёт по лабораторной работе №8 (Xano)

**ФИО:** Горбунов Кирилл
**Группа:** УИР-241

## 1. Предметная область и модель данных
Выбрана тема «Трекер задач». Созданы 4 таблицы: Users, Projects, Tasks, Comments. Настроены связи (Projects.owner_id → Users, Tasks.project_id → Projects, Tasks.assignee_id → Users, Comments.task_id → Tasks, Comments.user_id → Users).

## 2. Промпт и ответ ИИ
**Промпт:** «Придумай модель данных для учебного бэкенда на Xano на тему «Трекер задач»...»
**Ответ ИИ:** Были предложены 4 сущности с полями и связями. После проверки я добавил поле `created_at` в Users и `description` в Tasks, а также явно указал типы enum для статусов.

## 3. Ачивка 5: Swagger deep dive
В Swagger выполнен запрос `GET /tasks` через **Try it out** с параметром `status=high`. Получен ответ со списком задач. Скопирована cURL-команда для воспроизведения запроса.

## 4. Ссылка на Swagger
[https://x8ki-letl-twmt.n7.xano.io/api:8PzWgTyk]

## 5. Использованные AI-промпты
- «Придумай модель данных для трекера задач в Xano...»
- «Как в Xano создать эндпоинт с query-параметром для фильтрации?»

## 6. Освоенные компоненты и настройки
- Таблицы, связи (Table Reference), типы полей (enum, timestamp).
- Эндпоинты (GET, POST, PATCH), path- и query-параметры.
- Swagger/OpenAPI, Try it out, Execute.

## 7. Скриншоты

### Dashboard
![01-dashboard](../screenshots/01-dashboard.png)

### Схема данных
![02-entity-model](../screenshots/02-entity-model.png)

### База данных (Tasks)
![03-database](../screenshots/03-database.png)

### Эндпоинты
![04-endpoints](../screenshots/04-endpoints.png)

### Swagger
![05-swagger](../screenshots/05-swagger.png)

### Ачивка 5 (Swagger deep dive)
![06-achievement-5](../screenshots/06-achievement-5.png)

## 8. Ограничения бесплатного тарифа
- Недоступность Middleware и Triggers.
- Ограничение на отправку писем (100 писем).
- Ограничения на размер workspace.

## 9. Выводы
В ходе работы освоена платформа Xano для создания бэкенда без кода. Изучены таблицы, связи, эндпоинты и документация Swagger. Реализован CRUD для таблицы Tasks, проверена работа фильтрации через Swagger.
