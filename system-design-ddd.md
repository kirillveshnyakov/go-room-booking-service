# HW2 — Domain-Driven Design

## 1. Описание предметной области

Сервис помогает сотрудникам найти свободную переговорную и забронировать её без накладок. Администратор заводит комнаты и задаёт расписание. Сотрудник выбирает свободный слот, может отменить свою бронь и посмотреть историю. У администратора есть общий список броней.

## 2. Problem Space

| Subdomain | Тип | Ответственность | Почему этот тип                          |
| --- | --- | --- |------------------------------------------|
| Booking Management | Core | Поиск свободных слотов, создание и отмена броней. | Это основной сценарий сервиса.           |
| Room Management | Supporting | Каталог переговорных. | Задаёт, какие комнаты можно бронировать. |
| Schedule Management | Supporting | Правила доступности по дням недели. | Задаёт, когда комнаты можно бронировать. |
| Identity Management | Generic | Вход, учётные записи, роли и сессии. | Не влияет на основной функционал.        |


## 3. Solution Space


| Bounded Context | Ответственность | Subdomain |
| --- | --- | --- |
| Room Administration | Хранит комнаты и их расписания. | Room Management, Schedule Management |
| Availability | Создаёт слоты на дату и показывает свободные. | Schedule Management, Booking Management |
| Booking | Создаёт и отменяет брони, хранит историю и защищает от двойной брони. | Booking Management |
| Identity | Проверяет, кто пользователь и какая у него роль. | Identity Management |


## 4. Integration Patterns

| Upstream Context | Downstream Context | Integration Pattern | Обоснование |
| --- | --- | --- | --- |
| Room Administration | Availability | Customer-Supplier | Согласуют формат недельного правила, по которому строятся слоты. |
| Availability | Booking | Customer-Supplier | Согласуют ID и время начала слота, чтобы Booking мог проверить запрос. |
| Booking | Availability | Customer-Supplier | Согласуют, какая бронь считается активной, чтобы правильно показать свободное время. |
| Identity | Room Administration | Conformist | Принимает роль от Identity. Создание доступно администратору. |
| Identity | Availability | Conformist | Использует данные Identity для доступа к списку слотов. |
| Identity | Booking | Conformist | Принимает ID и роль от Identity. Право на отмену проверяет по владельцу брони и роли. |

![Context Map](docs/ddd-context-map.png)
