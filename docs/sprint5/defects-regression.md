# Дефекти спринта 5: регресія v2 і верифікація виправлень

**Спринт 5, команда $Win (ФБ-42).** Автор: Бурмай Юлія, Інженер з тестування спринта 5.  
Документ фіксує результат регресії версії 2 для всіх 20 дефектів проєкту: новий регресійний дефект BUG-020,
верифікацію заявлених виправлень модуля (BUG-014…BUG-019) і повторну перевірку дефектів demo (BUG-001…BUG-013).
Звіти опубліковано в [GitHub Issues](https://github.com/artemfb42/autorateFB42/issues); статуси збігаються з аркушем «Дефекти»
у [матриці простежуваності](traceability-matrix.xlsx) і з [журналом регресії](regression-log.xlsx).

## Зведення

| Група | Дефекти | Результат на v2 | Статус після регресії |
|---|---|---|---|
| Новий регресійний (модуль) | BUG-020 | тест, що проходив на v1, падає на v2 | **New** |
| Виправлення модуля підтверджено | BUG-014, BUG-016, BUG-017, BUG-019 | тести проходять (Failed → Passed) | **Closed (verified)** |
| Виправлення модуля не підтверджено | BUG-015, BUG-018 | тести падають з тим самим результатом (Failed → Failed) | **Reopened** |
| Дефекти demo | BUG-001…BUG-013 | усі 13 відтворюються (Failed → Failed) | **Open** |
| Нові дефекти demo | — | не знайдено | — |

Разом: 20 дефектів, з них відкритих 16 (13 Open, 2 Reopened, 1 New), виправлення підтверджено й Issues закрито для 4 (Closed (verified), 04.12.2026).

---

## 1. BUG-020 — новий регресійний дефект v2

**Issue:** [#25](https://github.com/artemfb42/autorateFB42/issues/25) · **Заголовок:** [BUG-020] Регресія v2: стоп-слова у верхньому регістрі не відхиляються (BL-80)  
**Мітки:** `bug`, `Major`, `module`, `regression`

**Bug ID:** BUG-020  
**Severity:** Major  
**Priority:** P3  
**Linked:** test `VoteValidatorTest.commentWithStopWordIsRejected`; requirement BL-80 (SRS 1.1, розділ 5)  
**Reporter:** Бурмай Юлія  
**Date:** 2026-11-30  
**Status:** New  
**Regression:** так — у v1 (autorate-module 1.0.0) тест проходив 7 / 7, у v2 (2.0.0) падає 3 / 7

### Description

**Суть і вплив:** У версії 2 метод `VoteValidator.containsStopWord(comment)` порівнює слова коментаря зі стоп-списком
без зведення до нижнього регістру. Стоп-список у конструкторі зводиться до нижнього регістру, тому слова, написані великими
літерами або з великої літери («SCAM», «Casino», «КАЗИНО»), не розпізнаються, і голос із таким коментарем приймається.
Модерацію коментарів можна обійти простою зміною регістру.

**Місце в коді:** `VoteValidator.java`, рядок 99.

| Версія | Рядок | Код |
|---|---|---|
| v1 | 100 | `comment.toLowerCase(Locale.ROOT).split("[^\\p{L}\\p{N}]+")` |
| v2 | 99 | `comment.split("[^\\p{L}\\p{N}]+")` |

Виклик `toLowerCase(Locale.ROOT)` зник під час рефакторингу v2, заявленого як «без зміни поведінки».

**Вимога:** [SRS 1.1, розділ 5](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint2/SRS-1.1.md), BL-80:
стоп-слова порівнюються цілими словами без урахування регістру.

**Обґрунтування Severity:** Major — правило модерації BL-80 виконується лише для слів у нижньому регістрі, тож його обходить
будь-який користувач. Збою немає, решта перевірок голосу (BL-30, BL-40, BL-50) працює.

**Обґрунтування Priority:** P3 — дефект не блокує виконання інших кейсів і тестів набору.

**Статус вимоги:** правило «без урахування регістру» однакове в SRS 1.0 і SRS 1.1; рішення замовника не потребує.

### Preconditions

- Репозиторій клоновано; проєкт модуля v2 з тестами спринта 4 — у `docs/sprint5/autorate-v2/`.
- Встановлено JDK 17 і Maven 3.9.16.
- Стоп-список за замовчуванням: `spam, scam, casino, казино`.

### Steps to reproduce

1. Створити валідатор зі стоп-списком за замовчуванням: `VoteValidator validator = new VoteValidator();`
2. Викликати `validator.validate("u1", "m1", 4, "SCAM!", List.of())`.
3. Для порівняння викликати те саме з коментарем `"this is spam"`.
4. Або запустити тест, що фіксує дефект:
   ```
   cd docs/sprint5/autorate-v2
   mvn test "-Dtest=VoteValidatorTest#commentWithStopWordIsRejected"
   ```

### Actual result

- Крок 2: повертається порожній список порушень `[]` — голос прийнято.
- Крок 3: повертається `[недопустиме слово]`.
- Тест `commentWithStopWordIsRejected` падає на 3 наборах із 7:

| Набір | Коментар | v1 | v2 |
|---|---|---|---|
| [1] | `this is spam` | Passed | Passed |
| [2] | `SCAM!` | Passed | **Failed** |
| [3] | `Best Casino ever` | Passed | **Failed** |
| [4] | `це казино, не рейтинг` | Passed | Passed |
| [5] | `КАЗИНО` | Passed | **Failed** |
| [6] | `anti-spam` | Passed | Passed |
| [7] | `spam` | Passed | Passed |

Падають лише набори, у яких стоп-слово містить великі літери.

### Expected result

За BL-80 крок 2 повертає `[недопустиме слово]`, так само як для `"this is spam"`; регістр літер не впливає на результат.
Усі 7 наборів тесту проходять.

### Result on v1

Той самий тест на autorate-module 1.0.0: `commentWithStopWordIsRejected` — 7 / 7 passed
([surefire-v1](https://github.com/artemfb42/autorateFB42/tree/main/docs/sprint5/surefire-v1)).

### Чому це не помилка середовища

- На тому самому комп'ютері, з тим самим JDK і Maven, v1 проходить 7 / 7, v2 — 4 / 7; відрізняється лише код модуля.
- Падають рівно набори з великими літерами, що відповідає різниці в рядку 99; кириличний набір у нижньому регістрі проходить,
  отже кодування файлів ні до чого.
- Юніт-тест не має зовнішніх залежностей (браузер, мережа, demo, файли).

### Environment

- **Об'єкт:** модуль бізнес-логіки `autorate-module` 2.0.0 (v2), пакет `ua.kpi.tzyapz.autorate`
- **Команда запуску:** `mvn test` з папки `docs/sprint5/autorate-v2`
- **JDK:** 17.0.21
- **Maven:** 3.9.16
- **ОС:** Windows 11
- **Дані:** вигадані тестові дані, задані в тесті; зовнішніх залежностей немає

### Attachments

Фрагмент `surefire-v2/ua.kpi.tzyapz.autorate.VoteValidatorTest.txt`:

```
Tests run: 37, Failures: 3, Errors: 0, Skipped: 1, Time elapsed: 0.056 s <<< FAILURE! -- in ua.kpi.tzyapz.autorate.VoteValidatorTest
ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(String)[2] -- Time elapsed: 0.002 s <<< FAILURE!
org.opentest4j.AssertionFailedError: Порушення: [] ==> expected: <true> but was: <false>
	at ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(VoteValidatorTest.java:184)
ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(String)[3] -- Time elapsed: 0.001 s <<< FAILURE!
org.opentest4j.AssertionFailedError: Порушення: [] ==> expected: <true> but was: <false>
	at ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(VoteValidatorTest.java:184)
ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(String)[5] -- Time elapsed: 0.001 s <<< FAILURE!
org.opentest4j.AssertionFailedError: Порушення: [] ==> expected: <true> but was: <false>
	at ua.kpi.tzyapz.autorate.VoteValidatorTest.commentWithStopWordIsRejected(VoteValidatorTest.java:184)
```

`Skipped: 1` — це `emptyCommentIsRejectedAsRequired` (@Disabled, RD-09), до дефекту не стосується.

### Suggested fix

Повернути зведення до нижнього регістру у `VoteValidator.containsStopWord`:

```java
for (String token : comment.toLowerCase(Locale.ROOT).split("[^\\p{L}\\p{N}]+")) {
```

`Locale.ROOT` — щоб результат не залежав від мови системи (у турецькій локалі «I» стає «ı»).

### Traceability

- **Requirement:** BL-80 — [SRS 1.1](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint2/SRS-1.1.md)
- **Test:** `VoteValidatorTest.commentWithStopWordIsRejected` — [VoteValidatorTest.java](https://github.com/artemfb42/autorateFB42/blob/main/docs/sprint5/autorate-v2/src/test/java/ua/kpi/tzyapz/autorate/VoteValidatorTest.java)
- **Execution:** [журнал регресії](regression-log.xlsx), рядок № 77; [surefire-v1](surefire-v1/), [surefire-v2](surefire-v2/)
- **Matrix:** рядок BL-80 і аркуш «Дефекти» в [матриці простежуваності](traceability-matrix.xlsx)
- **Related Issues:** немає; BL-80 у спринті 4 дефектів не мав.

### Вплив на рішення go / no-go

BUG-020 — єдиний відкритий регресійний дефект, тому критерій **К4** (безумовний, «відкритих регресійних дефектів = 0»)
не виконано. Це самостійна підстава для рішення **no-go** ([regression-plan.md](regression-plan.md), розд. 4).

### Review

- **Reviewer:** Деркач Юрій (СМ, рецензент спринта 5)
- **Review date:** 07.12.2026
- **Checklist:**

| Критерій | Результат |
|---|---|
| Опис зрозумілий без вкладень | так |
| Один дефект в одному звіті | так — лише BL-80, регістр стоп-слів |
| Передумови достатні для відтворення | так — шлях проєкту, JDK / Maven, стоп-список за замовчуванням |
| Кроки незалежні та точні | так — виклик `validate(...)` і команда запуску тесту |
| Фактичний і очікуваний результати перевірювані | так — `[]` проти `[недопустиме слово]`, таблиця 7 наборів v1 / v2 |
| Немає описок і сленгу | так |
| Посилання на вимогу, тест, Surefire; Severity / Priority обґрунтовані | так — BL-80 (SRS 1.1), `VoteValidatorTest`, фрагмент Surefire v2; Major / P3 з поясненням |
| Позначено регресію і результат на v1 | так — «Регресія v2» у заголовку, v1 — 7 / 7 |

- **Decision:** approved
- **Comments:** Звіт відповідає формату спринта 3 і вимогам до регресійного дефекту (методичка спринта 5, §3.3, §7). Позначку рецензента з датою залишено також коментарем в Issue [#25](https://github.com/artemfb42/autorateFB42/issues/25).

---

## 2. Верифікація дефектів модуля (BUG-014…BUG-019)

У трекері всі шість Issues до перевірки мали статус **Open**: у GitHub статус Fixed не виставлявся. Виправлення заявив
розробник під час передачі v2 («дефекти спринта 4 виправлено»), тож саме цю заяву і перевіряє регресія.
Перевірка — повторний запуск тестів спринта 4, що виявили дефекти, на autorate-module 2.0.0; прогін 30.11.2026,
JDK 17.0.21, Windows 11; звіти — [surefire-v1](surefire-v1/) і [surefire-v2](surefire-v2/).

| Bug ID | Issue | Вимога | Severity | Тест | Падіння v1 | Падіння v2 | Причина в коді v2 | Статус після |
|---|---|---|---|---|---|---|---|---|
| BUG-014 | [#15](https://github.com/artemfb42/autorateFB42/issues/15) | BL-10 | Normal | `RatingAggregatorTest.roundsHalfUpToOneDecimal` | 4 / 4 | 0 / 4 | `RoundingMode.HALF_UP` | **Closed (verified)** |
| BUG-015 | [#19](https://github.com/artemfb42/autorateFB42/issues/19) | BL-20 | Major | `RatingAggregatorTest.modelNeedsAtLeastThreeVotes` | 1 / 4 | 1 / 4 | лишилось `votes() > MIN_VOTES` | **Reopened** |
| BUG-016 | [#22](https://github.com/artemfb42/autorateFB42/issues/22) | BL-30 | Critical | `VoteValidatorTest.sameUserOtherModelIsAccepted` | 1 / 1 | 0 / 1 | перевірка пари `userId` + `modelId` | **Closed (verified)** |
| BUG-017 | [#21](https://github.com/artemfb42/autorateFB42/issues/21) | BL-40 | Major | `VoteValidatorTest.ratingWithinRangeIsAccepted` | 1 / 5 | 0 / 5 | `rating > 5` | **Closed (verified)** |
| BUG-018 | [#17](https://github.com/artemfb42/autorateFB42/issues/17) | BL-60 | Normal | `ModelSearchTest.blankQueryGivesEmptyResult` | 4 / 4 | 4 / 4 | порожній запит і далі повертає весь каталог | **Reopened** |
| BUG-019 | [#18](https://github.com/artemfb42/autorateFB42/issues/18) | BL-70 | Major | `ModelSearchTest.sortsByRatingDescending` | 1 / 1 | 0 / 1 | `comparingDouble(...).reversed()` | **Closed (verified)** |

«Падіння» — кількість наборів параметризованого тесту, що впали, із загальної кількості.

**Closed (verified)** — виправлення підтверджено тестом (коментар верифікації в Issue); Керівник тестування закрив Issue 04.12.2026.  
**Reopened** — заявлене виправлення не підтверджено; Issue відкрито з міткою `reopened`, дефект повертається розробнику.
BUG-015 (Major) провалює критерій **К6** («Reopened Major і вище = 0»).

---

## 3. Повторна перевірка дефектів demo (BUG-001…BUG-013)

Постачальник demo виправлень не заявляв. Кожен дефект перевірено за кроками відтворення його Issue під час ручного прогону
пов'язаного кейса на https://buggy.justtestit.org (Chrome, Windows 11). Усі 13 дефектів **відтворюються**; у кожному Issue
залишено коментар «Регресія v2 (спринт 5): відтворюється, Failed → Failed, статус лишається Open».

| Bug ID | Issue | Вимога | Severity / Priority | Кейси | Що спостерігалося на v2 | Статус |
|---|---|---|---|---|---|---|
| BUG-001 | [#1](https://github.com/artemfb42/autorateFB42/issues/1) | F-30 | Major / P3 | TC-006, 009, 010, 011 | Register активна для пароля з 7 і 49 символів, без цифр, без літер; акаунт із паролем 49 символів створено | Open |
| BUG-002 | [#2](https://github.com/artemfb42/autorateFB42/issues/2) | GUI-20 | Minor / P3 | TC-006, 010, 011 | після Register — технічне `InvalidPasswordException: Password did not conform with policy…` | Open |
| BUG-003 | [#5](https://github.com/artemfb42/autorateFB42/issues/5) | F-30 | Normal / P3 | TC-013 | логін, що відрізняється лише регістром, реєструється | Open |
| BUG-004 | [#3](https://github.com/artemfb42/autorateFB42/issues/3) | F-50 | Major / P3 | TC-015 | на Overall Rating Logout не спрацьовує | Open |
| BUG-005 | [#4](https://github.com/artemfb42/autorateFB42/issues/4) | GUI-30 | Minor / P3 | TC-016 | після зміни поля Password повідомлення «Invalid username/password» не зникає | Open |
| BUG-006 | [#6](https://github.com/artemfb42/autorateFB42/issues/6) | GUI-10 | Normal / P3 | TC-020 | на сторінці марки (`/make/…`) логотип «Buggy Rating» веде на `/broken`; зі сторінок моделі й Overall Rating — на головну | Open |
| BUG-007 | [#7](https://github.com/artemfb42/autorateFB42/issues/7) | F-140 | Normal / P3 | TC-024 | на останній сторінці «››» активна, відкривається порожня «page 6 of 5» | Open |
| BUG-008 | [#8](https://github.com/artemfb42/autorateFB42/issues/8) | F-80 | Normal / P3 | TC-026 | стовпець Author порожній для всіх коментарів | Open |
| BUG-009 | [#9](https://github.com/artemfb42/autorateFB42/issues/9) | F-90 | Major / P3 | TC-028 | без змін порівняно зі спринтом 3 | Open |
| BUG-010 | [#10](https://github.com/artemfb42/autorateFB42/issues/10) | F-90 | Major / P3 | TC-029, 030 | без змін порівняно зі спринтом 3 | Open |
| BUG-011 | [#11](https://github.com/artemfb42/autorateFB42/issues/11) | BL-50 | Normal / P3 | TC-033 | без змін порівняно зі спринтом 3 | Open |
| BUG-012 | [#12](https://github.com/artemfb42/autorateFB42/issues/12) | F-110 | Normal / P3 | TC-041 | без змін порівняно зі спринтом 3 | Open |
| BUG-013 | [#13](https://github.com/artemfb42/autorateFB42/issues/13) | S-20 | Major / P3 | TC-044 | сеанс активний після понад 30 хв бездіяльності | Open |

У звітах спринта 3 деякі дефекти мали дві вимоги (напр. BUG-001: F-30, GUI-20). У матриці кожен дефект прив'язано до однієї,
найконкретнішої вимоги з таблиці вище (методичка, п. 3.4); інші вимоги з проваленими кейсами вказано в колонці «Дефекти»
матриці як «пов'язані».

Відкриті дефекти demo не порушують критеріїв К1 і К4: серед них немає Blocker / Critical і немає регресійних
(усі переходи Failed → Failed). Вони враховуються в pass rate (К3) і в щільності дефектів.

---

## 4. Нові дефекти demo

Під час ручного прогону 45 кейсів нових дефектів не знайдено: жоден кейс, що проходив у спринті 3, не впав
(переходів Passed → Failed на demo немає). Наступний вільний ID — BUG-021.
