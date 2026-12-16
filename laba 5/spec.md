# Специфікація компонентної архітектури

## Намір

Описати компонентну межу Codewars для каталогів kata, перегляду деталей,
надсилання розв'язку, асинхронного виконання тестів, збереження `Attempt` і
оновлення `Rank`. Архітектура має трасуватися до ER, вимог, sequence та
activity-моделей без додавання нових доменних сутностей.

## Компоненти й інтеграції

- **UI** приймає дії Visitor/Learner/Kata Author і показує каталог, деталі,
  `pending`, результат та помилки.
- **API/Backend** є єдиною точкою входу та перевіряє `User`, опубліковану
  `Kata`, підтримувану `Language` і непорожній код.
- **Catalog Service**, **Submission Service**, **Rank Service** реалізують
  відповідно читання каталогу/деталей, життєвий цикл однієї `Attempt` і
  оновлення рангу. Для UC-07 Kata Author створює kata через
  `KataManagement` та `CatalogRepository`.
- **Repository Adapter** (у пакеті **Data Access**) надає репозиторії для п'яти
  сутностей ER-моделі: `User`, `Rank`, `Kata`, `Language`, `Attempt`;
  **Codewars Database** (окремо від пакета Data Access) їх зберігає.
- **Test Runner Service** — єдина зовнішня інтеграція в поточному scope:
  приймає `attemptId` і повертає `passed` або `failed`.
- Payment, SMS/Email, OAuth/Identity та інші External API не є частиною
  вимог і не моделюються; додавання адаптерів потребувало б нових вимог.

## Критерії прийняття

1. `model/component-architecture.puml` і SVG містять чітку межу системи,
   UI, API, сервіси, Data Access, БД і зовнішній Test Runner.
2. Між UI та API використано `ApplicationAPI` lollipop/socket; між API,
   сервісами, `Repository Adapter` і БД застосовано пунктирні
   `<<requires>>`-залежності з іменованими контрактами; зовнішній runner надає
   `TestExecution` lollipop/socket за межею системи, а callback результату
   входить через `portin TestResult in` із lollipop `TestResult` і
   делегуванням до `Submission Service`.
3. Модель містить рівно п'ять ER-сутностей у Data Access/Database і не
   вводить `Submission`, `TestRun`, чергу чи нову фізичну таблицю.
4. Трасування покриває REQ-01--REQ-08, SC-01--SC-06, UC-01--UC-07,
   SC-03/SC-04 та всі гілки activity-процесу; UC-08 лишається поза scope.
5. `audit/component-discrepancies.md`, ADR і `DEFENSE.md` пояснюють топ-3
   розбіжності, межі та перевірку узгодженості.

## Поза межами

Авторизація як окремий use case, Payment, SMS/Email, retry UC-08, внутрішня
черга runner, push-механізм, SQL/ORM і фізична схема БД.
