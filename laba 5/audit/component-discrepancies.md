# Аудит компонентної моделі

Звірено з [spec.md](../spec.md), [ER-моделлю](../../model/er-diagram.mmd),
вимогами та UC, sequence-моделями і [activity-процесом](../../laba%204/model/solution-submission.mmd).
Таблиця фіксує реальні розбіжності в історії згенерованої діаграми, коміти,
якими їх виправляли (`1b59d43`, `33b60cf`, `a7dd061`), та фінальні уточнення за
зауваженнями перевірки.

| # | Реальна розбіжність | Виправлення та історія комітів | Поточний стан |
|---|---|---|---|
| 1 | У `750f777` вилучено named interfaces; у `c4da73a` їх перенесено в таблицю, а `4f74409` видалив і її — здана версія лишила прості стрілки без контрактів. У `a7dd061` напис `SYSTEM BOUNDARY` накладався на `Presentation`, а підписи біля `Repository Adapter` і лінія `TestExecution` перетиналися. | `1b59d43` повернув контракти; `33b60cf` додав lollipop/socket для `ApplicationAPI` і `TestExecution`; `a7dd061` перевів внутрішні зв'язки на пунктирні `<<requires>>`. У фінальній правці прибрано дворядковий заголовок межі, перерозташовано `Submission` ліворуч до `Runner` і скорочено багаторядкові підписи. | У `component-architecture.puml` і рендері `component-architecture.svg` немає накладань тексту і перетину стрілок; контракти відповідають критерію 2 `spec.md`. |
| 2 | У спрощеній версії зникли контракти UC-07 (`KataManagement`, `CatalogRepository`), `Codewars Database` була всередині пакета `Data Access`, а пакет і компонент мали однакову назву. Також `note` біля `Submission` стверджувала `passed -> RankService`, хоча за ЛР3 `Rank Service` викликає `API / Backend`. | `1b59d43` відновив контракти UC-07 і виніс БД із пакета; `a7dd061` перейменував компонент на `Repository Adapter` у пакеті `Data Access`. Після `a7dd061` `note` перенесено до `API / Backend` із точним формулюванням `API calls Rank Service only on passed`. | Пакет `Data Access`, `Repository Adapter` і `Codewars Database` чітко розділені; UC-07 трасується через `CatalogQuery / KataManagement` і `CatalogRepository / Validation`; поведінка рангу узгоджена з ЛР3. |
| 3 | Стрілка `Runner --> Submission : result` утворювала цикл. У `a7dd061` callback оформили як `portout` зі стрілкою `Submission --> port`, що читалося як вихід із системи, а `TestExecution` оголосили всередині пакета `Domain Services`. | `1b59d43` розділив `TestExecution` і `TestResult`; `33b60cf` додав provided/required сторони; `a7dd061` ввів порт. У фінальній версії `TestResult in` замінено на вхідний порт `portin` із lollipop `TestResult` і делегуванням `порт → Submission Service`, а `TestExecution` винесено за межу системи. | `Submission` викликає зовнішній `TestExecution` за межею системи, а результат надходить у систему через `portin TestResult in` і делегується до `Submission Service` без циклу залежностей. |

## Повнота трасування

### Трасування до вимог, сценаріїв, UC та ER

- `REQ-01/02`, `SC-01/02`, `UC-01/02` → `Web UI` → `ApplicationAPI` →
  `API / Backend` → `Catalog Service` (`CatalogQuery / KataManagement`) →
  `Repository Adapter` (`CatalogRepository / Validation`) → `Codewars Database`.
- `REQ-03--06`, `SC-03/04`, `UC-03--06` → `Web UI` → `ApplicationAPI` →
  `API / Backend` → `Submission Service` (`SubmissionWorkflow`),
  `Repository Adapter` (`AttemptRepository / Validation`), `TestExecution`
  (до `Test Runner Service`), `portin TestResult in` (`TestResult`),
  `Rank Service` (`RankQuery`, `RankRepository`).
- `REQ-07/08`, `SC-05/06`, `UC-07` → `Web UI` → `ApplicationAPI` →
  `API / Backend` → `Catalog Service` (`CatalogQuery / KataManagement`) →
  `Repository Adapter` (`CatalogRepository / Validation`) → `Codewars Database`.
- ER `User`, `Rank`, `Kata`, `Language`, `Attempt` → `Repository Adapter` і
  `Codewars Database`; жодної нової доменної сутності не додано.

### Трасування всіх гілок activity-процесу (ЛР4)

1. **Валідація входу (`Yes` / `No` → `End: rejected`):** `Web UI` передає запит
   через `ApplicationAPI` до `API / Backend`, який залучає сервіси й
   `Repository Adapter` (`Validation`) для перевірки `User`, `Kata`, `Language`
   та непорожнього коду. За гілкою `No` помилка повертається у `Web UI` без
   створення `Attempt`; за гілкою `Yes` `Submission Service` через
   `AttemptRepository` створює одну `Attempt(pending)` у `Codewars Database`.
2. **Паралелізм `Fork` / `Join`:** після прийняття надсилання перша гілка
   повертає статус `pending` через `API / Backend` і `ApplicationAPI` у
   `Web UI`; друга гілка передає ту саму `attemptId` через зовнішній контракт
   `TestExecution` до `Test Runner Service`.
3. **Очікування та повторний перегляд (`Learner refreshes status?` /
   `Existing attemptId supplied?`):** якщо користувач оновлює статус або
   надсилає запит із наявним `attemptId`, `Web UI` → `API / Backend` →
   `Submission Service` → `Repository Adapter` (`AttemptRepository`) читає стан
   тієї самої `Attempt` без створення дубля; якщо не оновлює — UI лишається
   в очікуванні результату до `Join`.
4. **Фінальне розгалуження після `Join` (`passed` / `failed`):** `Test Runner
   Service` викликає `TestResult` на вхідному порту `portin TestResult in`,
   який делегує подію `Submission Service`; той оновлює `Attempt` через
   `Repository Adapter` і повертає фінальний статус до `API / Backend`:
   - за гілкою `passed` `API / Backend` додатково викликає `Rank Service`
     (`RankQuery` → `RankRepository`) та передає у `Web UI` результат і
     оновлений `Rank`;
   - за гілкою `failed` `API / Backend` не викликає `Rank Service` і повертає
     у `Web UI` лише невдалий результат.
