# DEFENSE — Завдання 5: Component Diagram

## 1. Намір і критерії

Модель показує межу системи Codewars і залежності від `Web UI` до
`Codewars Database` та зовнішнього `Test Runner Service` для всіх покритих
прецедентів `UC-01`--`UC-07`. Критерії в [spec.md](spec.md) перевіряють
lollipop/socket-контракти, пунктирні `<<requires>>`-залежності, п'ять
ER-сутностей, асинхронний `Attempt` і трасування попередніх моделей.

## 2. Топ-3 розбіжності, які знайдено і виправлено

1. Спрощена діаграма втратила контракти та показувала лише суцільні лінії
   маршрутів — повернуто lollipop/socket для `ApplicationAPI` (UI/API) та
   `TestExecution` (Submission/Runner), а внутрішні зв'язки оформлено як
   пунктирні `<<requires>>`-залежності з іменованими контрактами (`CatalogQuery /
   KataManagement`, `SubmissionWorkflow`, `RankQuery`, репозиторні контракти).
2. `Codewars Database` залишалася всередині пакета `Data Access`, пакет і
   компонент мали однакову назву, а `UC-07` не мав видимих контрактів — БД
   винесено за межі пакета, компонент перейменовано на `Repository Adapter`, а
   `UC-07` трасується через `CatalogQuery / KataManagement` та
   `CatalogRepository / Validation`.
3. Пряма зворотна стрілка від `Test Runner Service` до `Submission Service`
   утворювала цикл — виклик тестів відділено в `TestExecution`, а повернення
   результату оформлено як окремий `TestResult (callback port)`.

Повний аудит: [audit/component-discrepancies.md](audit/component-discrepancies.md).
Ключове рішення: [ADR 0005](adr/0005-component-boundaries-and-contracts.md).

## 3. Ключове рішення

Обрано шарову компонентну модель із `API / Backend` як фасадом і
`Repository Adapter` (у пакеті `Data Access`) як єдиною точкою доступу до БД.
Альтернатива — показати кожну ER-сутність як окремий сервіс — відхилена, бо
попередні моделі не вимагають мікросервісної межі й це створило б зайві
залежності. Альтернатива — додати OAuth, Payment та SMS/Email — відхилена через
відсутність вимог; це зафіксовано в `note` на діаграмі.

## 4. Перевірка

Перевірено вручну: кожен компонент і контракт має рядок у трасуванні аудиту;
сутності збігаються з [ER-моделлю](../../model/er-diagram.mmd), сценарії —
з [requirements.md](../../laba%202/requirements.md), повідомлення —
з sequence-моделями, а `pending`/`passed`/`failed` і fork/join — з
[activity-процесом](../../laba%204/model/solution-submission.mmd). Джерело
[component-architecture.puml](model/component-architecture.puml) та рендер
[component-architecture.svg](model/component-architecture.svg) повністю
узгоджені.
