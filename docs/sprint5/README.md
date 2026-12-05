# АвтоРейт — Спринт 5: регресія версії 2 і звіт про якість

**Дисципліна:** Технології забезпечення якості програмних засобів  
**Продукт:** «АвтоРейт» — каталог і рейтинг автомобілів  
**Команда:** $Win, ФБ-42  
**Керівник тестування:** Найда Владислав (`@vladnaj-ipt28-cmd`)  
**Базова специфікація:** [SRS 1.1](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint2/SRS-1.1.md) — 40 вимог  

## 1. Мета спринту

Розробники передали версію 2: модуль бізнес-логіки `autorate-module` 2.0.0 із заявленими виправленнями дефектів спринта 4
і «рефакторингом без зміни поведінки»; demo Buggy Cars Rating — у поточному стані. Мета спринту — виконати повну регресію
версії 2, перевірити заявлені виправлення, порахувати метрики якості й дати раді директорів обґрунтоване рішення **go / no-go**.

Основні завдання:
1. Зафіксувати план регресії й пороги критеріїв go / no-go до прогону.
2. Перезапустити тести на v1 і v2, порівняти звіти Surefire.
3. Виконати 45 ручних кейсів на demo, 43 юніт-тести і 10 UI-тестів на v2.
4. Верифікувати виправлення BUG-014…019, перевірити дефекти demo BUG-001…013, зареєструвати нові дефекти.
5. Побудувати матрицю простежуваності для 40 вимог і порахувати метрики.
6. Підготувати звіт про якість, рецензію, висновок аудитора і презентацію.

## 2. Команда

| Учасник | Роль у спринті 5 | Відповідальність |
|---|---|---|
| Найда Владислав (`@vladnaj-ipt28-cmd`) | Керівник тестування (КТ) | План регресії, критерії go / no-go, затвердження статусів, звіт, презентація |
| Собко Артем (`@artemfb42`) | Тест-аналітик (ТА) | Ручні кейси TC-024…045, матриця простежуваності, метрики |
| Бурмай Юлія (`@b-yuliia`) | Інженер з тестування (ІТ) | Прогони Surefire v1 / v2, ручні кейси TC-001…023, журнал регресії, дефекти |
| Деркач Юрій (`@ShiftSSS3`) | Скрам-майстер (СМ) | Задачі спринта, рецензія звіту, репетиція, ретроспектива семестру |
| Фощій Дмитро (`@fb42dima`) | Аудитор-опонент (АО) | Незалежна перевірка досьє, висновок аудитора |

## 3. Артефакти спринта

| Артефакт | Файл | Відповідальний | Стан |
|---|---|---|---|
| План регресії, критерії go / no-go К1–К6 | [regression-plan.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-plan.md) | Найда В. | готово |
| Модуль v2 з тестами спринта 4 | [autorate-v2/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/autorate-v2) | Бурмай Ю. | готово |
| Звіти Surefire v1 і v2 (юніт і UI) | [surefire-v1/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v1), [surefire-v2/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v2) | Бурмай Ю. | готово |
| Журнал регресії: 98 кейсів, підсумок, порівняння Surefire | [regression-log.xlsx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-log.xlsx) | Бурмай Ю., Собко А. | готово |
| Матриця простежуваності, непокриті вимоги, дефекти, метрики | [traceability-matrix.xlsx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/traceability-matrix.xlsx) | Собко А. | готово |
| Регресійний дефект, верифікація виправлень, дефекти demo | [defects-regression.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/defects-regression.md) | Бурмай Ю. | готово |
| Ретроспектива семестру | [retro-semester.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/retro-semester.md) | Деркач Ю. | шаблон є. не оцінюється |
| Звіт про якість продукту | [quality-report.docx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.docx), [quality-report.pdf](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.pdf) | Найда В., Собко А., Бурмай Ю. | готово |
| Рецензія звіту, протокол репетиції | [review-checklist.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/review-checklist.md) | Деркач Ю. | готово |
| Висновок аудитора | [auditor-opinion.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/auditor-opinion.md) | Фощій Д. | готово |
| Презентація захисту | [presentation.pdf](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/presentation.pdf) | Найда В. | готово |
| Таблиця задач S5-01…S5-25 | [tasks.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/tasks.md) | Деркач Ю. | готово |
| Трекер дефектів | [GitHub Issues](https://github.com/artemfb42/autorateFB42/issues) | — | — |

## 4. Вимоги до робочого місця

| Що | Версія | Перевірка |
|---|---|---|
| JDK (Eclipse Temurin) | 17.0.21 | `java -version` |
| Apache Maven | 3.9.16 | `mvn -v` |
| Google Chrome | актуальна | лише для UI-тестів; chromedriver завантажує Selenium Manager |

Налаштування `JAVA_HOME` і `Path` — у [README спринта 4](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint4/README.md), розд. 4.

## 5. Як відтворити регресію

Maven-проєкти лежать не в корені репозиторію. Команди виконуються з папки потрібної версії, інакше Maven відповідає
«there is no POM in this directory». Параметри `-D…` у PowerShell беруться в лапки.

```powershell
# версія 1 (проєкт спринта 4)
cd C:\dev\autorateFB42\docs\sprint4\qa-autorate
mvn clean test                                   # очікувано: 96 / 12 / 0 / 1, BUILD FAILURE
mvn test "-Dgroups=ui" "-DexcludedGroups=none"   # очікувано: 10 / 0 / 0 / 0

# версія 2
cd C:\dev\autorateFB42\docs\sprint5\autorate-v2
mvn clean test                                   # очікувано: 96 / 8 / 0 / 1, BUILD FAILURE
mvn test "-Dgroups=ui" "-DexcludedGroups=none"   # очікувано: 10 / 0 / 0 / 0
```

Формат: Tests run / Failures / Errors / Skipped. `BUILD FAILURE` на юніт-наборі — очікуваний стан: червоні тести
фіксують відкриті дефекти. Звіти — у `target\surefire-reports\`, копії збережено в `surefire-v1/` і `surefire-v2/`.

Якщо UI-тести дають Errors із `NoSuchDriverException … chrome must exist`, Selenium Manager не знайшов Chrome:
очистіть `%USERPROFILE%\.cache\selenium` і повторіть запуск.

## 6. Результати регресії

### 6.1. Surefire: v1 і v2

| Тест-клас | v1 | v2 | Що змінилось |
|---|---|---|---|
| `RatingAggregatorTest` | 34 / 5 / 0 / 0 | 34 / 1 / 0 / 0 | BUG-014 виправлено; BUG-015 ні |
| `VoteValidatorTest` | 37 / 2 / 0 / 1 | 37 / 3 / 0 / 1 | BUG-016, BUG-017 виправлено; **новий BUG-020** (3 падіння) |
| `ModelSearchTest` | 20 / 5 / 0 / 0 | 20 / 4 / 0 / 0 | BUG-019 виправлено; BUG-018 ні |
| `ExampleTest` | 5 / 0 / 0 / 0 | 5 / 0 / 0 / 0 | — |
| **Юніт разом** | **96 / 12 / 0 / 1** | **96 / 8 / 0 / 1** | |
| UI: `CatalogUiTest`, `LoginUiTest`, `RegistrationUiTest` | 10 / 0 / 0 / 0 | 10 / 0 / 0 / 0 | — |

Skipped: 1 — `emptyCommentIsRejectedAsRequired`, вимкнений до рішення замовника за RD-09; у журналі — Blocked з обґрунтуванням.

### 6.2. Журнал регресії

| Частина набору | Кейсів | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Ручні кейси на demo (TC-001…045) | 45 | 29 | 16 | 0 |
| JUnit на модулі v2 | 43 | 39 | 3 | 1 |
| WebDriver на demo | 10 | 10 | 0 | 0 |
| **Разом** | **98** | **78** | **19** | **1** |

Переходи v1 → v2: регресія (Passed → Failed) — 1 тест-метод модуля; виправлено (Failed → Passed) — 4 тест-методи;
без змін Failed → Failed — 2 тест-методи модуля і 16 кейсів demo;
на demo переходів немає, усі кейси мають той самий результат, що й у спринті 3.

### 6.3. Дефекти

| Група | Дефекти | Статус після регресії |
|---|---|---|
| Новий регресійний дефект модуля | BUG-020 ([#25](https://github.com/artemfb42/autorateFB42/issues/25)) | New |
| Виправлення підтверджено | BUG-014, BUG-016, BUG-017, BUG-019 | Closed (verified) |
| Виправлення не підтверджено | BUG-015, BUG-018 | Reopened |
| Дефекти demo (відтворюються) | BUG-001…BUG-013 | Open |

**BUG-020:** у v2 з `VoteValidator.containsStopWord` зникло зведення до нижнього регістру, тому стоп-слова з великими
літерами («SCAM!», «Best Casino ever», «КАЗИНО») не відхиляються (BL-80). Повний звіт — у [defects-regression.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/defects-regression.md).

### 6.4. Метрики

| Метрика | Значення |
|---|---|
| Покриття вимог C | 34 / 40 = 85,0 % (F 13/13, GUI 9/10, BL 8/8, NFR 4/9) |
| Покриття вимог High | 23 / 23 = 100 % |
| Виконання E | 97 / 98 = 99,0 % |
| Pass rate PR | 78 / 97 = 80,4 % |
| Частка автоматизації A | 53 / 98 = 54,1 % |
| Дефектів усього / відкритих | 20 / 16 |
| Щільність дефектів на 10 вимог | F 6,2 · GUI 3,0 · BL 10,0 · NFR 1,1 · загалом 5,0 |

Формули й непокриті вимоги з причинами — у [матриці простежуваності](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/traceability-matrix.xlsx), аркуші «Метрики» і «Непокриті».

### 6.5. Рішення go / no-go

| Критерій ([regression-plan.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-plan.md), розд. 4) | Факт | Поріг | Виконано |
|---|---|---|---|
| К1 (безумовний): відкриті Blocker + Critical | 0 | 0 | так |
| К2: покриття High / загалом | 100 % / 85 % | 100 % / ≥ 80 % | так |
| К3: pass rate | 80,4 % | ≥ 90 % | ні |
| К4 (безумовний): відкриті регресійні дефекти | 1 (BUG-020) | 0 | **ні** |
| К5: Blocked без обґрунтування | 0 | 0 | так |
| К6: Reopened Major і вище | 1 (BUG-015) | 0 | ні |

**Рішення: no-go.** Версія 2 внесла регресію BUG-020, що порушує безумовний критерій К4; додатково не виконано
умовні критерії К3 і К6. Для повторної регресії потрібно виправити BUG-020 і BUG-015 у модулі.

## 7. Простежуваність

Вимога SRS → тест-кейс або автотест → результат у [журналі регресії](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-log.xlsx) → дефект у
[GitHub Issues](https://github.com/artemfb42/autorateFB42/issues) → рядок у [матриці простежуваності](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/traceability-matrix.xlsx).
Попередні спринти: [спринт 3](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint3/README.md) — ручні кейси й Run1 на demo; [спринт 4](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint4/README.md) — автотести й модуль v1.
