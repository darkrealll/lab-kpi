# DEFENSE — Завдання 5: Component Diagram

## 1. Намір і критерії

Модель показує межу Codewars і залежності від UI до БД та зовнішнього Test
Runner для всіх покритих UC-01--UC-07. Критерії в [spec.md](spec.md)
перевіряють named provided/required interfaces, п'ять ER-сутностей,
асинхронний `Attempt` і трасування попередніх моделей.

## 2. Топ-3 розбіжності, які знайдено і виправлено

1. Фінальна діаграма втратила named provided/required interfaces після
   спрощення лейауту — повернув `CatalogQuery`, service/repository interfaces,
   `TestExecution` і окремий `TestResult`.
2. БД залишалася всередині пакета Data Access, а UC-07 не мав видимих
   контрактів — БД винесено окремо, додано `KataManagement` і
   `CatalogRepository`, а залежності переведено на пунктир.
3. Дві протилежні стрілки між Submission і Test Runner утворювали цикл —
   розділено виклик через `TestExecution` і асинхронне повернення через
   callback-інтерфейс `TestResult`.

Повний аудит: [audit/component-discrepancies.md](audit/component-discrepancies.md).
Зміни зафіксовані комітами виправлення `1b59d43` і `33b60cf`;
ключове рішення — в
[ADR 0005](adr/0005-component-boundaries-and-contracts.md).

## 3. Ключове рішення

Обрано шарову компонентну модель із API як фасадом і Data Access як єдиною
точкою доступу до БД. Альтернатива — показати кожну ER-сутність як окремий
сервіс — відхилена, бо попередні моделі не вимагають мікросервісної межі й це
створило б зайві залежності. Альтернатива — додати OAuth, Payment та
сповіщення — відхилена через відсутність вимог.

## 4. Перевірка

Перевірено вручну: кожен компонент і контракт має рядок у трасуванні аудиту;
сутності збігаються з [ER-моделлю](../../model/er-diagram.mmd), сценарії —
з [requirements.md](../../laba%202/requirements.md), повідомлення —
з sequence-моделями, а `pending`/`passed`/`failed` і fork/join — з
[activity-процесом](../../laba%204/model/solution-submission.mmd). SVG
згенеровано з того самого PlantUML-джерела.
