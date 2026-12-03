# Аудит компонентної моделі

Звірено з [spec.md](../spec.md), [ER-моделлю](../../model/er-diagram.mmd),
вимогами та UC, sequence-моделями і activity-процесом. Таблиця фіксує
розбіжності у згенерованій діаграмі, коміти історичних виправлень і стан
поточних змін. Поточні локальні правки ще не закомічені.

| # | Реальна розбіжність | Виправлення / commit | Поточний стан |
|---|---|---|---|
| 1 | У `750f777` вилучено named interfaces; у `c4da73a` їхні назви перенесено в таблицю-легенду, а `4f74409` видалив і її. Здана версія лишила загальні суцільні лінії замість контрактів, потрібних за критерієм 2 `spec.md`. | `1b59d43` повернув named contracts; `33b60cf` додав lollipop/socket для `ApplicationAPI` і `TestExecution`. У поточному джерелі інші залежності показані пунктиром з іменами та `<<requires>>`. | Межові контракти та пунктирні залежності є в `component-architecture.puml` і SVG. |
| 2 | У спрощеній діаграмі зникли `KataManagement` і `CatalogRepository` для UC-07. БД була всередині пакета `Data Access`, а пакет і компонент мали однакову назву. | `1b59d43` відновив модельні контракти й виніс БД із пакета. Поточна незакомічена зміна перейменувала компонент на `Repository Adapter`; UC-07 показаний через `CatalogQuery / KataManagement` та `CatalogRepository / Validation`. | Пакет `Data Access`, `Repository Adapter` і `Codewars Database` розрізняються; UC-07 має видимі назви контрактів. |
| 3 | `Runner --> Submission : result` показував зворотну залежність і цикл; попередній callback interface не був портом на системній межі. | `1b59d43` відокремив `TestExecution` і `TestResult`; `33b60cf` додав lollipop/socket. Поточне незакомічене джерело замінило callback interface на `TestResult (callback port)` — `portout` на системному компоненті, який надає Submission і потребує Runner. | Результат проходить через окремий boundary port, а не через зворотну залежність Runner → Submission. |

## Повнота трасування

- `REQ-01/02`, `SC-01/02`, `UC-01/02` → `Web UI`, `ApplicationAPI`, `API / Backend`,
  `Catalog Service` (`CatalogQuery / KataManagement`),
  `CatalogRepository / Validation`, `Repository Adapter`.
- `REQ-03--06`, `SC-03/04`, `UC-03--06` → `Submission Service` (`SubmissionWorkflow`),
  `AttemptRepository / Validation`, `TestExecution`, `TestResult (callback port)`,
  `Rank Service` (`RankQuery`), `RankRepository`, `Attempt`.
- `REQ-07/08`, `SC-05/06`, `UC-07` → `Web UI`, `ApplicationAPI`, `API / Backend`,
  `Catalog Service` (`CatalogQuery / KataManagement`),
  `CatalogRepository / Validation`, `Repository Adapter`.
- ER `User`, `Rank`, `Kata`, `Language`, `Attempt` → `Repository Adapter` і
  `Codewars Database`; жодної нової доменної сутності не додано.
- Sequence `pending` і activity fork/join → `Submission Service` та
  асинхронні контракти `TestExecution` / `TestResult (callback port)`;
  `passed` викликає `Rank Service`, `failed` не оновлює `Rank`.
