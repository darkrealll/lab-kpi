Аудит компонентної моделі

Аудит звіряє [spec.md](../spec.md), ER-модель, вимоги/UC, sequence-моделі та
activity-процес. Розбіжності нижче виявлені в уже згенерованій діаграмі й
виправлені самим артефактом, а не лише зміною опису.

| # | Реальна розбіжність із попередньою моделлю/spec | Виправлення в артефакті | Результат |
|---|---|---|---|
| 1 | Після комітів перепроектування фінальна діаграма мала лише суцільні стрілки й не показувала обов'язкові named provided/required interfaces із критерію 2. | Повернено інтерфейси `CatalogQuery`, `SubmissionWorkflow`, `RankQuery`, service/repository interfaces і окремі `TestExecution`/`TestResult`. | Диференційовані лінії зв'язку, lollipop-style named interfaces і explicit stereotypes відновлені. |
| 2 | База даних була вкладена в пакет, названий так само як компонент `Data Access`; це не розділяло шар даних і сховище. UC-07 також згадувався в spec і аудиту, але `KataManagement`/`CatalogRepository` не були видимі на фінальній діаграмі. | БД винесено окремо; додано UC-07 контракти `KataManagement` і `CatalogRepository`; усі внутрішні залежності позначено пунктиром. | Діаграма розділяє Data Access і БД та повністю відображає створення kata з UC-07. |
| 3 | Зворотна стрілка Runner → Submission разом із прямою Submission → Runner створювала видимий цикл і не розділяла виклик від асинхронного callback-повернення. | Виклик моделується через `TestExecution` від Submission до runner; результат — через окремий provided-інтерфейс `TestResult`, який потребує runner. | Неможливий цикл усунено: Submission ініціює тест, runner публікує подію результату. |

Виправлення зафіксовано комітом `1b59d43`. Після коміту повторно відрендерено
SVG з того самого PlantUML-джерела.

Додаткове виправлення після повторної перевірки: у версії `1b59d43` контракти
визначені як interface-вузли, але не показані явним UML lollipop/socket.
Фінальна версія додає `ApplicationAPI` на межі UI/API і `TestExecution` з
provided-стороною Test Runner; асинхронний `TestResult` показаний окремо без
зворотної залежності від Runner до Submission.
Фінальні lollipop/socket контракти і точний слід промптів зафіксовано комітом
`33b60cf`.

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
