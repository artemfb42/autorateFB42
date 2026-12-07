# АвтоРейт — Спринт 5: таблиця розподілу задач

**Команда:** $Win (ФБ-42) · **Спринт:** 5 «Регресія і звіт про якість» · **Інкремент:** звіт про якість продукту v2 + регресія + матриця простежуваності.  
Статуси: `To do` → `In progress` → `In review` → `Done` (Done — артефакт у `main` або оновлений Issue).

## 1. Ролі спринта 5 (за графіком ротації [статуту](../team/charter.md))

| Учасник | GitHub | Роль у спринті 5 |
|---|---|---|---|
| Найда Владислав | @vladnaj-ipt28-cmd | Керівник тестування (КТ) |
| Собко Артем | @artemfb42 | Тест-аналітик (ТА) |
| Бурмай Юлія | @b-yuliia | Інженер з тестування (ІТ) |
| Деркач Юрій | @ShiftSSS3 | Скрам-майстер / рецензент (СМ) |
| Фощій Дмитро | @fb42dima | Аудитор-опонент (АО) |

Ротація за семестр перевірена: кожен учасник пройшов кожну з 5 ролей рівно один раз.
Розподіл слайдів 4–7 (за ролями попередніх спринтів) — у розділі 3.

## 2. Задачі

| ID | Задача / критерій завершення | Відповідальний | Артефакт | Статус | Коміт / доказ |
|---|---|---|---|---|---|
| S5-01 | Підтвердити наявність v2 і звітів Surefire v1; інвентаризація досьє: 45 TC, 43 JUnit, 10 WebDriver, 19 дефектів | КТ | [regression-plan.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-plan.md), розд. 2 | Done | `2e48819` |
| S5-02 | План регресії з критеріями go/no-go і обґрунтуванням порогів — **до прогону** | КТ | [regression-plan.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-plan.md), розд. 4 | Done | `2e48819`; примітка про порядок комітів — `2de53d4` |
| S5-03 | Перезапуск тестів на v1, збереження звітів Surefire | ІТ | [surefire-v1/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v1/) | Done | `56caa7d`, `45cff37`, `4db29ca` |
| S5-04 | Прогін юніт-тестів на v2 (`mvn clean test` у `autorate-v2`), збереження звітів | ІТ | [surefire-v2/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v2/) | Done | `56caa7d` |
| S5-05 | Прогін UI-набору WebDriver на поточному demo | ІТ | [surefire-v2/](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v2/), журнал | Done | `56caa7d` |
| S5-06 | Порівняння Surefire v1 / v2 по кожному тесту | ІТ | [regression-log.xlsx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/regression-log.xlsx), аркуш «Surefire v1–v2» | Done | `811ffba` |
| S5-07 | Ручні кейси TC-001…TC-023 на demo | ІТ | журнал регресії | Done | `811ffba` |
| S5-08 | Ручні кейси TC-024…TC-045 на demo | ТА | журнал регресії | Done | `811ffba` |
| S5-09 | Верифікація BUG-014…BUG-019: коментарі в Issues, статуси Verified / Reopened | ІТ (виконує), КТ (затверджує) | Issues #15, #17, #18, #19, #21, #22 | Done | Issues #15, #17, #18, #19, #21, #22; `797ebe9` |
| S5-10 | Повторна перевірка BUG-001…BUG-013 на demo | ІТ, ТА | Issues #1–#13 | Done | коментарі в Issues #1–#13; `797ebe9` |
| S5-11 | Звіт про регресійний дефект BUG-020 (+ нові дефекти, якщо є) | ІТ | [defects-regression.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/defects-regression.md), новий Issue | Done | Issue [#25](https://github.com/artemfb42/autorateFB42/issues/25); `797ebe9` |
| S5-12 | Матриця простежуваності для всіх 40 вимог, аркуш «Непокриті» з причинами | ТА | [traceability-matrix.xlsx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/traceability-matrix.xlsx) | Done | `881f360` |
| S5-13 | Метрики п. 3.5 з формулами, числами й інтерпретацією | ТА | [traceability-matrix.xlsx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/traceability-matrix.xlsx), аркуш «Метрики»; розділ 8 звіту | Done | `881f360` |
| S5-14 | Звіт: титул, резюме, розділи 1–3, 9 | КТ | [quality-report.docx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.docx) | Done | `bcf2f3c`; розд. 1 (BPMN, user stories) і розд. 9 — `d48d620` |
| S5-15 | Звіт: розділи 4–5 | ТА | [quality-report.docx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.docx) | Done | `bcf2f3c` |
| S5-16 | Звіт: розділи 6–7 | ІТ | [quality-report.docx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.docx) | Done | `bcf2f3c`; уточнення розд. 7 — `d320701` |
| S5-17 | Звіт: розділ 8 і матриця в додатку | ТА | [quality-report.docx](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.docx) | Done | `bcf2f3c` |
| S5-18 | Рецензія звіту на повноту 9 розділів і DoD; зауваження → «виправлено» | СМ | [review-checklist.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/review-checklist.md) | Done | `3c7580b`, `2d7a607`, `52d3ccf`; усі 5 зауважень закрито (З-5 — `878874c`) |
| S5-19 | Висновок аудитора: чи випливає go/no-go з метрик, чи пороги встановлено до прогону, розбіжності журнал / трекер / матриця; 5 каверзних питань | АО | [auditor-opinion.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/auditor-opinion.md) | Done | `5df7093` |
| S5-20 | Експорт звіту в PDF | КТ | [quality-report.pdf](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/quality-report.pdf) | Done | `bcf2f3c`, оновлено `d48d620` |
| S5-21 | Презентація на 10 слайдів, розподіл слайдів | КТ | [presentation.pdf](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/presentation.pdf) | Done | `2a4460e`, `804d433` |
| S5-22 | Репетиція захисту з таймером і бліцом по одному питанню кожному | СМ | протокол у [review-checklist.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/review-checklist.md), новий розділ «Протокол репетиції» | Done | `36617d9`; протокол — `review-checklist.md`, розд. 5 |
| S5-23 | Ретроспектива семестру (Start / Stop / Continue за 5 спринтів) | СМ | [retro-semester.md](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/retro-semester.md) | In progress | `504e6b0` — шаблон; за вимогою викладача заповнюється на занятті, не оцінюється |
| S5-24 | Peer-review форма — кожен особисто | усі | форма викладача | To do | — |
| S5-25 | Посилання на трекер і sprint5 у README репозиторію | КТ | [README.md](https://github.com/artemfb42/autorateFB42/blob/main/README.md) у корені | Done | `6daedb0` |

### Підсумок на 07.12.2026

Done — 23 (S5-01…S5-22, S5-25), In progress — 1 (S5-23), To do — 1 (S5-24).  
Результат регресії: 98 кейсів — 78 Passed / 19 Failed / 1 Blocked; 20 дефектів, з них 16 відкритих
(13 Open, 2 Reopened, 1 New — регресійний BUG-020); рішення за метриками — **no-go** (К3, К4, К6 не виконано).

### 3. Розподіл слайдів захисту (методичка, п. 3.9)

| Слайд | Зміст | Представляє | Чому він |
|---|---|---|---|
| 1 | Титул: продукт, команда, репозиторій | Найда В. | КТ спринта 5 |
| 2 | Склад команди і ролі | Найда В. | КТ спринта 5 |
| 3 | Рішення go/no-go і три числа | Найда В. | КТ спринта 5 |
| 4 | Процеси й вимоги: BPMN, беклог | Найда В. | ТА спринта 1 |
| 5 | Аудит SRS: дефекти за критеріями | Фощій Д. | ТА спринта 2 |
| 6 | Стратегія і тест-кейси, результати на demo | Бурмай Ю. | КТ спринта 3 |
| 7 | Дефекти: зведення трекера, показовий дефект demo | Фощій Д. | ІТ спринта 3 |
| 8 | Автоматизація: склад набору, живий `mvn test` на v2 | Деркач Ю. | ІТ спринта 4 |
| 9 | Регресія: «до/після», Reopened, регресійний дефект | Бурмай Ю. | ІТ спринта 5 |
| 10 | Матриця і метрики | Собко А. | ТА спринта 5 |
| 11 | Висновок, рекомендації, ризики, що зробили б інакше | Найда В. | КТ спринта 5 |

Кожен виступає щонайменше з одним слайдом: Найда — 1, 2, 3, 4, 11; Фощій — 5, 7; Бурмай — 6, 9; Деркач — 8; Собко — 10.
