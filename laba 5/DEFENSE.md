# DEFENSE — Завдання 5: Component Diagram

## 1. Намір і критерії

Модель показує межу системи Codewars і залежності від `Web UI` до
`Codewars Database` та зовнішнього `Test Runner Service` для всіх покритих
прецедентів `UC-01`--`UC-07`. Критерії в [spec.md](spec.md) перевіряють
lollipop/socket-контракти (`ApplicationAPI`, `TestExecution`), вхідний порт
`portin TestResult in`, пунктирні `<<requires>>`-залежності, п'ять ER-сутностей,
асинхронний `Attempt` і повне трасування попередніх моделей.

## 2. Топ-3 розбіжності (взято з відгуку перевірки)

1. **Втрата інтерфейсів і накладання на діаграмі:** у версії від 21.11
   (`4f74409`) після спрощення лейауту зникли контракти, на що вказав відгук
   від 22.11. Контракти повернуто в `1b59d43`, lollipop/socket для
   `ApplicationAPI` і `TestExecution` додано в `33b60cf`, а пунктирні
   `<<requires>>`-залежності закріплено в `a7dd061`. Наступний відгук виявив у
   `a7dd061` накладання `SYSTEM BOUNDARY` на `Presentation` і перетин підписів
   біля `Repository Adapter` — у фінальній версії заголовок межі зроблено
   однорядковим, `Submission` розміщено ліворуч до `Runner`, а підписи
   розведено без накладань.
2. **Межі Data Access, UC-07 і точність `Rank Service`:** у першій версії БД
   лежала всередині пакета `Data Access`, пакет і компонент мали однакову
   назву, а контракти UC-07 зникли. Це виправлено в `1b59d43` (винос БД та
   відновлення контрактів UC-07) і `a7dd061` (компонент перейменовано на
   `Repository Adapter`, пакет лишився `Data Access`). У фінальній правці
   також виправлено `note`: замість `passed -> RankService` біля `Submission`
   зазначено біля `API / Backend`, що саме API викликає `Rank Service` при
   `passed` (відповідно до ЛР3).
3. **Цикл залежностей і напрямок порту результату:** початкова стрілка
   `Runner --> Submission : result` утворювала цикл. Розділення `TestExecution`
   і `TestResult` виконано в `1b59d43` і `33b60cf`, у `a7dd061` додано порт,
   але як `portout`, а `TestExecution` лишався в пакеті `Domain Services`. У
   фінальній правці `TestExecution` винесено за межу системи, а для
   результату використано вхідний порт `portin TestResult in` із lollipop
   `TestResult` і делегуванням до `Submission Service`.

Повний аудит і трасування всіх гілок activity-процесу:
[audit/component-discrepancies.md](audit/component-discrepancies.md).
Ключове рішення: [ADR 0005](adr/0005-component-boundaries-and-contracts.md).
Слід промптів і фідбеку AI: [ai/prompts.md](ai/prompts.md) та
[ai/feedback.md](ai/feedback.md).

## 3. Ключове рішення

Обрано шарову компонентну модель із `API / Backend` як фасадом і
`Repository Adapter` (у пакеті `Data Access`) як єдиною точкою доступу до
`Codewars Database`. Зовнішня взаємодія з `Test Runner Service` розділена на
вихідний контракт `TestExecution` за межею системи та вхідний порт
`portin TestResult in`. Альтернатива — окремі мікросервіси на кожну сутність
або додавання OAuth/Payment/SMS — відхилена в
[ADR 0005](adr/0005-component-boundaries-and-contracts.md) через відсутність
підстав у попередніх вимогах.

## 4. Перевірка

Перевірено вручну за моделлю та згенерованим SVG: кожен компонент, порт і
контракт має рядок у трасуванні аудиту; сутності збігаються з
[ER-моделлю](../../model/er-diagram.mmd), сценарії — з
[requirements.md](../../laba%202/requirements.md), виклики (`API -> Rank
Service` при `passed`) — із sequence-моделями ЛР3, а всі гілки (`Valid?`,
`Fork`/`Join`, повторне читання `Attempt`, `passed`/`failed`) — з
[activity-процесом](../../laba%204/model/solution-submission.mmd). Джерело
[component-architecture.puml](model/component-architecture.puml) та рендер
[component-architecture.svg](model/component-architecture.svg) повністю
узгоджені і не мають накладань тексту.
