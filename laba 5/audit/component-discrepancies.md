# Аудит компонентної моделі

Аудит звіряє [spec.md](../spec.md), ER-модель, вимоги/UC, sequence-моделі та
activity-процес. Кожна розбіжність спочатку виправлена уточненням `spec.md`,
після чого відображена в компонентному артефакті.

| # | Розбіжність | Виправлення через `spec.md` | Результат |
|---|---|---|---|
| 1 | Чернетка архітектури могла додати `Submission`/`TestRun` як нові сутності. | Критерій 3 прямо обмежує домен п'ятьма ER-сутностями й забороняє нові фізичні таблиці. | `Submission Service` є компонентом поведінки, а `Attempt` — єдиною сутністю стану. |
| 2 | Загальний API і Data Access приховували межі внутрішніх зв'язків без named contracts. | Критерій 2 поширено на API↔сервіси та DA↔БД і вимагає `TestExecution` для runner. | На діаграмі видно публічні контракти API, `CatalogServiceAPI`, `SubmissionServiceAPI`, `RankServiceAPI`, репозиторії, `DatabasePersistence` і контракт runner. |
| 3 | Payment, SMS/Email та OAuth/Identity могли з'явитися без опори на попередні моделі. | Розділ «Компоненти й інтеграції» та «Поза межами» прямо залишає тільки Test Runner і вимагає нових вимог для інших інтеграцій. | Межа системи не містить непідтверджених залежностей; UC-08 також лишається поза scope. |

Зміни зафіксовано комітами `a7cde75` (початковий комплект) та `bfd8b26`
(фінальні посилання в аудиту і DEFENSE).

## Повнота трасування

- `REQ-01/02`, `SC-01/02`, `UC-01/02` → `Web UI`, `API`, `Catalog Service`,
  `CatalogQuery`, `User/Kata/Language Validation`.
- `REQ-03--06`, `SC-03/04`, `UC-03--06` → `Submission Service`, `Attempt`,
  `TestExecution`, `Rank Service`, `RankQuery`.
- `REQ-07/08`, `SC-05/06`, `UC-07` → `Web UI`, `API`, `Catalog Service`,
  `KataManagement`, `CatalogRepository`, `User/Kata/Language Validation`,
  `Data Access`.
- ER `User`, `Rank`, `Kata`, `Language`, `Attempt` → `Data Access` і
  `Codewars Database`; жодної нової доменної сутності не додано.
- Sequence `pending` і activity fork/join → `Submission Service` та
  асинхронний контракт `TestExecution`; `passed` викликає `Rank Service`,
  `failed` не оновлює `Rank`.
