# autorateFB42 — досьє якості продукту «АвтоРейт»

Дисципліна «Технології забезпечення якості програмних засобів», команда **$Win** (ФБ-42).

**Продукт:** «АвтоРейт» — каталог і рейтинг автомобілів: demo-застосунок [Buggy Cars Rating](https://buggy.justtestit.org/)
і модуль бізнес-логіки `autorate-module` (Java 17).  
**Трекер дефектів:** [GitHub Issues](https://github.com/artemfb42/autorateFB42/issues)  
**Статут команди, ролі й графік ротації:** [docs/team/charter.md](docs/team/charter.md)

## Підсумок семестру

**Звіт про якість версії 2:** [quality-report.pdf](docs/sprint5/quality-report.pdf) ([docx](docs/sprint5/quality-report.docx)).  
**Рішення: no-go** — версія 2 внесла регресійний дефект BUG-020 ([#25](https://github.com/artemfb42/autorateFB42/issues/25)),
що порушує безумовний критерій К4; pass rate 80,4 % при порозі 90 %; 1 Reopened дефект рівня Major.

| Показник | Значення |
|---|---|
| Вимог у SRS 1.1 / покрито | 40 / 34 (85,0 %), вимог High — 23 / 23 |
| Кейсів регресії | 98: 45 ручних, 43 JUnit, 10 WebDriver |
| Результат на v2 | 78 Passed / 19 Failed / 1 Blocked |
| Дефектів / відкритих | 20 / 16 |

## Спринти

| Спринт | Тема | Головні артефакти |
|---|---|---|
| [1](docs/sprint1/) | Продукт і бізнес-процеси | [опис продукту](docs/sprint1/product.md), [BPMN-моделі](docs/sprint1/bpmn/), [беклог](docs/sprint1/backlog.md) |
| [2](docs/sprint2/README.md) | Аудит вимог і стратегія тестування | [SRS 1.1](docs/sprint2/SRS-1.1.md), [дефекти вимог](docs/sprint2/requirements-defects.md), [план тестування](docs/sprint2/test-plan.md) |
| [3](docs/sprint3/README.md) | Тест-кейси і перший прогін на demo | [тест-кейси](docs/sprint3/test-cases.xlsx), [журнал виконання](docs/sprint3/execution-log.xlsx), дефекти BUG-001…013 |
| [4](docs/sprint4/README.md) | Автоматизація | [Maven-проєкт з JUnit 5 і Selenium](docs/sprint4/qa-autorate/), дефекти модуля BUG-014…019 |
| [5](docs/sprint5/README.md) | Регресія версії 2 і звіт про якість | [план регресії](docs/sprint5/regression-plan.md), [журнал регресії](docs/sprint5/regression-log.xlsx), [матриця простежуваності](docs/sprint5/traceability-matrix.xlsx), [дефекти регресії](docs/sprint5/defects-regression.md), [звіт про якість](docs/sprint5/quality-report.pdf) |

## Структура репозиторію

```
docs/
├── team/        статут команди, ротація ролей
├── sprint1/     продукт, BPMN, беклог
├── sprint2/     SRS 1.1, аудит вимог, план тестування
├── sprint3/     тест-кейси, журнал Run1, вкладення до дефектів
├── sprint4/     qa-autorate — модуль v1 і автотести (JUnit 5, Selenium)
└── sprint5/     autorate-v2, звіти Surefire v1/v2, журнал регресії, матриця, звіт про якість
```

## Як запустити автотести

Потрібні JDK 17 і Maven 3.9; для UI-тестів — Google Chrome. Команди виконуються з папки Maven-проєкту:

```powershell
cd docs\sprint5\autorate-v2        # версія 2; для версії 1 — docs\sprint4\qa-autorate
mvn clean test                                   # юніт-тести модуля
mvn test "-Dgroups=ui" "-DexcludedGroups=none"   # UI-тести на demo
```

Червоні юніт-тести (`BUILD FAILURE`) — очікуваний стан: вони фіксують відкриті дефекти. Подробиці — у
[README спринта 5](docs/sprint5/README.md), розд. 4–5.
