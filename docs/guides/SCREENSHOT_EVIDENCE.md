# Воспроизводимые скриншоты и проверка ролевой базы знаний

> **Состояние:** автоматические screenshots и навигационный smoke тестируются
> только на локальных синтетических страницах Docsify. Это **не независимая
> ручная QA-приёмка** и не скриншоты реального клиента.

## Как воспроизвести

В checkout точного Git SHA выполните из корня репозитория:

```bash
python scripts/check_docs_links.py
cd apps/web
npm ci
npx playwright install chromium
npm run test:docs:e2e
```

Windows CMD — аналогично:

```cmd
python scripts/check_docs_links.py
cd apps\web
npm ci
npx playwright install chromium
npm run test:docs:e2e
```

Docsify автоматически обслуживает Markdown из `docs/` на
`http://127.0.0.1:3080/docs/`. Скрипт Playwright
`apps/web/e2e-docs/role-screenshots.spec.ts` строит screenshots
**всех восьми ролевых руководств** на ширинах **390, 1280 и 1440 px**,
с цветовыми схемами **light, dark и auto**, без cookie, реальных VIN, имён,
платёжных реквизитов и иных персональных данных.
Ролевые руководства дают 8 × 3 × 3 = **72 снимка**, а навигатор задач дополнительно 1 × 3 × 3 = **9 снимков**; итого **81 проверяемый PNG**, плюс скриншоты ошибок
и текущие проверки навигации/поиска в `portal.spec.ts`.

Снимки сохраняются в каталоге результатов Playwright
`apps/web/test-results`. В GitHub Actions job `browser-e2e`
публикует артефакт **`roboport-browser-evidence`**, а `windows-cmd`
— **`roboport-windows-cmd-evidence`**. Срок хранения — 14 дней;
в обязательном PR указывайте ссылку на точный run ID, commit SHA
и реальное присутствие PNG/trace в артефакте. Отсутствующие screenshots
**нельзя** заменять макетами без пометки.

**Единый сценарий для ручной QA:** [сквозное прохождение одного синтетического заказа шестью ролями](END_TO_END_WORKSHOP.md). Следуйте каждой строке таблицы, фиксируйте ожидаемое состояние, отрицательный ответ и отдельную сессию; сам документ не подтверждает фактическое выполнение QA.

## Чек-лист независимого ручного QA

После автоматического прогона проверяющий с отдельной test-role и
синтетическими данными последовательно открывает:

| Что проверить | Desktop 1280 | Mobile 390 | Особые отказы |
|---|---|---|---|
| Администратор и журнал | light/dark | light/dark | 403 чужая организация, нет опасного bootstrap |
| Приёмщик и записи | light/dark | light/dark | отказ в работе без verified proof, двойная бронь |
| Механик и QC | light/dark | light/dark | FAIL, запрет QC своих работ, незакрытая выдача |
| Склад и возвраты | light/dark | light/dark | чужой филиал, 409 по резерву, idempotency |
| Руководитель и смета | light/dark | light/dark | версия устарела, принятую нельзя менять |
| Бухгалтер | light/dark | light/dark | **нет** реальной кассы, SIM не платёж |
| Клиент и история | light/dark | light/dark | другой владелец, revoke/404, застарелая смета |
| Мобильное приложение | light/dark | light/dark | только planned, не выдавать web за app |

Отдельно проверить: [навигатор задач](ROLE_NAVIGATOR.md) доступен через sidebar и клавиатуру на 390/1280, карточки ролей ведут к существующим страницам, таблицы прокручиваются внутри контента и не создают горизонтальный overflow; найти текущую запись клиента, а отдельную настоящую кассу и mobile — только как `planned`. Проверить поиск по запросам «смета», «отзыв», «склад»,
открытие sidebar клавиатурой с Enter/Space, видимый фокус, AA-контраст,
отсутствие горизонтального overflow, работа относительных ссылок;
для каждой страницы проверить действующий `current-dev` либо честный
`planned` и отсутствие скрытой реальной операции.
Для backend сценариев — отрицательные PG17 RBAC/BOLA и replay,
зафиксированные в [матрице](ACCESS_AND_TEST_MATRIX.md).

## Что записать в протокол

- Дата и **точный Git SHA**, run ID/URL GitHub Actions, браузер/ОС.
- Синтетический fixture/отдельная роль; никакой утечки credentials и PII.
- Какие PNG доступны, какие страницы и пункты меню сравнивались.
- Результат PASS/FAIL для каждой строки, шаги воспроизведения дефекта.
- Подпись **независимого** QA и отдельные security/legal решения по #119.

Без такого протокола нельзя закрывать человеческие acceptance criteria
#173/#123/#124, считать Docsify публичной готовой справкой или выпускать
автомобильный продукт.


## Автомобильный визуальный аудит #92

Дополнительный Playwright-тест `apps/web/e2e/visual-audit.spec.ts`
создаёт **189 PNG**: 21 актуальный маршрут/состояние × 390/1280/1440 px ×
Light/Dark/Auto. В отличие от старой версии, главная страница не дублируется:
включены публичная главная, вход, клиентские 401/403, пустой список
подтверждённых автомобилей, запись, заказ-наряды, рабочее место СТО,
календарь, приёмка, диагностика, сметы, QC, исполнение, закупки, приход,
CRM, сверка, 404 и статическая UI-галерея.

**Объём автоматической проверки:** один `main` и видимый `h1`,
отсутствие root horizontal overflow, отсутствие неперехваченных JS-ошибок,
keyboard/dialog/disabled/status в `/dev/ui-gallery`.
Роуты авторизации и автомобильного API в этом тесте возвращают исключительно
синтетические ответы: `401`, `403` и `{ "items": [] }`; тест **не**
утверждает, что есть законный доступ к чужому аккаунту или реальная операция.
Действительные ACL/tenant/QC проверяются отдельно в PG17/HTTP тестах.

Каждый прогон пытается снять **все 21 состояния**, даже если один из
маршрутов не загрузился, не показал обязательный заголовок или не прошёл
проверку overflow. Скрипт сохраняет PNG и `manifest.json` с
`syntheticOnly=true`, `approvedBaseline=false` и отдельными полями
`captured`, `checks` (`PASS/FAIL`), `failureKinds` для каждого состояния.
При ошибках проверки или JavaScript итоговый тест возвращает FAIL **после**
сбора доступных снимков; `captured=true` означает только наличие PNG, а не
успешную проверку. В манифест не записываются response bodies, токены или
персональные данные. Любой `FAIL` требует просмотра trace и исправления
корневой причины; не принимать такой набор за утверждённый baseline.

PNG и `manifest.json` сохраняются в `apps/web/test-results`, которые уже публикуются
GitHub Actions как `roboport-browser-evidence` (14 дней). Это **candidate
screenshots для независимого просмотра**, не утверждённые golden baselines
и не автоматическая pixel-diff регрессия. Не объявлять завершённый дизайн-DoD
по факту наличия PNG или green CI.

### Негативная регрессия сборщика доказательств

В том же `apps/web/e2e/visual-audit.spec.ts` запускается отдельный
Playwright-тест **с намеренно сломанным синтетическим HTML-маршрутом**.
Он проверяет три последовательных состояния: исправная главная → экран
без переключателя темы → исправная страница входа. Ожидаемый результат:
`PASS → FAIL (RENDER_THEME) → PASS`, три PNG на диске и полноценный
`manifest.json` с `syntheticOnly=true` и `approvedBaseline=false`.
Это **проверка самого механизма отказа**, а не разрешение ослабить боевой
аудит: в основной матрице любая запись `FAIL` по-прежнему делает CI красным.

Для адресного повторного запуска в `apps/web`:

```bash
npx playwright test e2e/visual-audit.spec.ts --grep "visual evidence continues after a deliberately broken screen"
```

Проверяются реально созданные ненулевые файлы, порядок обхода и содержимое
манифеста; в сценарии нет реальных данных, секретов и внешних сервисов.

**Для полного закрытия #92:** независимый проверяющий сопоставляет
каждую группу изображений с утверждённым Auto Digital #110, реальными
пользовательскими сценариями, contrast WCAG AA, keyboard/focus и мобильной
иерархией. В протоколе указывает точный commit SHA, run ID, PASS/FAIL,
проблемы и утверждённые изображения; только после sign-off допустимо
зафиксировать golden PNG и threshold для автоматического pixel-diff.
Автоматическое обновление baseline при падении теста запрещено.


## Снимки гранулярных ограничений (current-dev #446)

Тест `apps/web/e2e/auto-document-access.spec.ts` воспроизводит
в тестовом браузере 390 px и 1280 px: `/staff/auto-admin`,
публикацию DENY и ALLOW правил, аудит, effective preview,
отзыв доступа и тёмную тему. PNG `admin-deny-390-dark.png`
и `admin-allowed-1280-dark.png` попадают в CI
`roboport-browser-evidence`. Все имена сотрудников и ID
в тесте синтетические. Открыть UI по прямому адресу недостаточно:
ACL проверяется сервером. Без отдельного owner sign-off изображения
**не** считаются утверждёнными baseline #92 и не доказывают
независимый WCAG AA/manual PASS.


## Касса — скриншоты 390/1280 (#445)

Playwright `apps/web/e2e/auto-treasury.spec.ts` сохраняет
`treasury-390-light.png` (тестовый аванс, lost POST/replay),
`treasury-1280-dark-closed.png` (закрытый день, сверка)
в browser-evidence artifact. Снимки содержат только фиксированные
synthetic UUID, no PII/payment data. Визуальные baseline и
независимая ручная приёмка остаются в #92/#76.

## Public booking #442 — DEV screenshots

`apps/web/e2e/auto-public-booking.spec.ts` фиксирует 390px страницу публичной заявки и 1280px staff-консоль, тестирует повтор потерянного POST и 403-clearing. CI browser evidence после успешного прогона.

## Скриншоты проверки выработки (#448)

`apps/web/e2e/auto-mechanic-productivity.spec.ts` сохраняет
`mechanic-productivity-390-dark.png` и
`mechanic-productivity-1280-dark.png` по искусственным данным,
проверяет отсутствие переполнения, клавиатуру, отказ 403/409,
повреждённую сумму и отзыв прав перед CSV. Evidence является
candidate, не approved golden baseline и не независимой приемкой #92.


## Кандидаты скриншотов кассовой книги (synthetic #445)

`apps/web/e2e/auto-treasury-cashbook.spec.ts` сохраняет
`treasury-cashbook-390-light.png` и
`treasury-cashbook-1280-dark.png` по синтетическим событиям, плюс
проверяет клавиатуру, 403, 409, повреждённый JSON и отзыв доступа
перед CSV. Это candidate evidence, **не** утверждённый golden baseline,
не реальные платёжные доказательства и не независимая приёмка #92/#76.

## Визуальные доказательства закупочной первички (#448)

Playwright apps/web/e2e/auto-material-cost-evidence.spec.ts собирает material-cost-evidence-390-dark.png и material-cost-evidence-1280-dark.png на синтетической базе и проверяет клавиатуру, 403/409, повреждённый summary и отзыв права перед CSV. Только candidate evidence, не утверждённые golden baseline или независимая приёмка #92/#76.


## Candidate-скриншоты очереди механиков (#500)

`apps/web/e2e/auto-assignments.spec.ts` сохраняет на синтетических UUID
`auto-assignments-390-light.png` и
`auto-assignments-1280-dark.png`; тестирует клавиатуру,
смену филиала, 403, повреждённый JSON и воспроизводимый POST
после потери ответа без второго `requestKey`. Эти файлы являются
**candidate browser evidence**, а не независимой визуальной приёмкой,
утверждёнными goldens или WCAG sign-off #92. Скриншоты не содержат
реальных VIN/ФИО/платежей.



## Автоматическая проверка доступности элементов управления (#92)

В рамках **каждого** из 189 снимков Playwright теперь проверяет
доступные имена для видимых кнопок, ссылок, полей, селекторов
и ARIA button/link внутри `main`. Имя должно содержаться в тексте,
связанной метке, `aria-label`, `aria-labelledby` или `title`.
Один лишь placeholder не считается доступным именем.
Неназванные действия вызывают `A11Y_UNNAMED_CONTROLS` и статус
`FAIL` в `manifest.json` (без пользовательского текста/значений).
Как и при ошибке маршрута, сбор остальных PNG продолжается;
итоговый обязательный browser-e2e CI становится красным.
Отрицательный тест `accessibility evidence rejects unnamed action`
последовательно добавляет в реальную синтетическую UI-галерею три
независимых дефекта: неназванные кнопку, `select` и `textarea`;
для каждого подтверждает `FAIL` и наличие PNG, а не ложный PASS.

Для UI gallery отдельный тест проверяет видимость клавиатурной
рамки `:focus-visible` у действия «Открыть диалог» на 390 px.
Это **технический контроль**, не полноценный аудит screen reader,
контрастности WCAG AA или всех возможных динамических состояний.
Независимые ручные проверки и golden baseline/sign-off #76/#92
по-прежнему обязательны. DDL и приложение не меняются;
rollback — revert теста, без затрагивания данных.


## Снимки переноса и отмены публичной заявки (current-dev #442)

`apps/web/e2e/auto-public-booking.spec.ts` фиксирует в CI
дополнительные синтетические кандидаты:
`public-moved-390.png` — клиент после переноса,
`public-canceled-1280.png` — очередь сотрудника после
отмены. Тест проверяет исходное и фактическое время,
отсутствие кнопки повторного оформления,
изолированный 403 и отсутствие горизонтального overflow.
Не являются утверждёнными golden baselines (#92/#76).


## Архив закрытого технического заказ-наряда — кандидаты #441

`apps/web/e2e/auto-demo-close.spec.ts` создаёт
`dossier-390-staff.png` и `dossier-1280-client.png`:
только синтетический `CLOSED_TECHNICAL`, проверка
скачивания ZIP, отказ скачивания до закрытия и удаление
старого пакета по 403. Реальную целостность ZIP проверяет
отдельный PG17/HTTPS тест
`tests/integration/test_pg_auto_technical_dossier_http.py`.
Скриншоты — **candidate evidence**, не подписанные
golden baselines/независимая visual QA (#92/#76);
клиентских ФИО, VIN или реальных платежей нет.


## Кандидаты визуальной приёмки отзыва предложения (#511)

Playwright `apps/web/e2e/auto-assignments.spec.ts` сохраняет
`withdraw-390-stale-offer.png` для потерявшего действующую
смену OFFERED в отдельной очереди MANAGER и
`withdraw-1280-after-recall.png` после успешного точного replay
`WITHDRAWN`. Дополнительно `withdraw-390-page3.png` фиксирует
третью страницу при 101 отозваемом предложении; без ложного
409 из-за размера очереди отзыва. Тест проверяет доступное имя кнопки,
keyboard Enter, отсутствие overflow, очистку после 403,
отсутствие права MECHANIC на чужую очередь и синтетические UUID
вместо персональных данных. Только candidate evidence —
не утверждённый golden baseline, независимая QA #76
или WCAG AA sign-off #92.


## Кандидаты экрана освобождения принятой работы (#513)

Новые снимки Playwright
`apps/web/e2e/auto-assignments.spec.ts`:
`accepted-release-390-light.png` — исходное
`ACCEPTED` без исполнения с явным предупреждением
и менеджерской кнопкой, `accepted-release-1280-dark.png`
— состояние после `RELEASED` и безопасного точного
replay, `accepted-release-390-page3.png` — третья
страница из 101 принятых, ещё не начатых назначений.
При перегрузке основной очереди >100 строк UI явно показывает
`activeQueueLimited`, но релиз на третьей странице по-прежнему доступен.
Проверяются keyboard Enter, отзыв 403 с очисткой данных,
отсутствие горизонтального overflow и невидимость служебного
блока для MECHANIC. PostgreSQL/HTTPS независимо проверяет
реальные переходы, исходный timestamp и запреты после
начатого исполнения. Только синтетические UUID, без
ФИО/телефонов/VIN/денег. Снимки — **candidate evidence**,
не golden baseline и не независимый WCAG/legal sign-off #92/#76/#119.


## Синтетические страницы документационного ACL (#515)

`apps/web/e2e/auto-document-access.spec.ts` сохраняет
`policy-audit-390-page3.png` (третья страница из 120
синтетических policy events) и
`policy-audit-1280-dark-page2.png` (возврат на предыдущую
страницу, Dark). Browser проверяет Enter на доступной
кнопке, сброс курсора после POST, 403 с очисткой
старого audit и формы, недоверенный `nextBefore`,
390/1280 без overflow. Длинная история >520
проверяется отдельно в настоящем PG17/HTTPS тесте.
Это кандидаты visual evidence без ПДн, не
golden baseline/WCAG AA или release approval #92/#76/#119.


## Candidate-снимки сопоставления смен и труда (#448)

`apps/web/e2e/auto-mechanic-shift-comparison.spec.ts` создаёт
`shift-comparison-390-light.png` и `shift-comparison-1280-dark.png`
из фиксированных synthetic UUID, с отдельным механиком без закрытых
работ; проверяет keyboard, 403/409, испорченный API-итог, смену филиала
и повторную авторизацию CSV. Эти PNG — **candidate evidence**,
не утверждённые эталоны и не независимая приёмка по #92/#76.


## Candidate-снимки сверяемого ДДС филиала (#445)

`apps/web/e2e/auto-branch-cashflow.spec.ts` сохраняет
`branch-cashflow-390-light.png` и
`branch-cashflow-1280-dark.png` с фиксированными
synthetic UUID двух счетов и первичных событий.
Проверены keyboard, overflow, malformed financial totals,
duplicated UUID, 403/409/422 и отдельный denied CSV.
Снимки только browser evidence, **не** golden baseline
и не независимое WCAG/design/financial approval #92/#76/#119.


## Candidate evidence полного мостового отчёта по закрытым ЗН (#448)

Playwright `apps/web/e2e/auto-closed-contribution.spec.ts`
сохраняет `closed-contribution-390-light.png` и
`closed-contribution-1280-dark.png` после раскрытия
синтетических immutable UUID платежа, времени, ставки,
складской оценки и физического движения.
Тесты включают keyboard, no-overflow, неполный источник,
403/409/422, и новую авторизацию перед CSV.
Это не утверждённые golden baselines и не
manual WCAG/independent QA или finance sign-off
#92/#76/#119.

## Кандидатные визуальные доказательства двух независимых реестров (#448)

`apps/web/e2e/auto-closed-order-ledger-reconciliation.spec.ts`
сохраняет `closed-ledgers-390-light.png` и
`closed-ledgers-1280-dark.png` из синтетических фиксированных
UUID/отрицательной условной разницы; проверяет раскрытие
источников и отсутствие overflow на 390/1280, keyboard,
403/409/422, повреждённые агрегаты, дубли UUID и отказ CSV
после отзыва права. Это **не утверждённые golden PNG**,
не юридический/e-sign/финансовый документ и не независимая
приёмка #92/#76/#119.


Отдельный браузерный сценарий проверяет раскрытие валидной
`FIFO_TRACED` стоимости со ссылками на конкретные документы
прихода/оценки и отсутствием ошибочного текста «не доказана»
при нескольких распределениях.


### Раздельные доказательства приложения и Docsify (#119, #171)

Playwright очищает свой `outputDir` перед каждым запуском. Поэтому `playwright.config.ts` сохраняет приложение в `apps/web/test-results/application/`, а `playwright.docs.config.ts` — документацию в `apps/web/test-results/docs/`. Оба каталога попадают в существующий артефакт `roboport-browser-evidence` (14 дней); Windows CMD сохраняет каталог `docs/` в `roboport-windows-cmd-evidence`. Ранее успешный запуск Docsify стирал trace/error-context и снимки приложения, в том числе flaky ABC/XYZ. Проверять наличие фактических файлов в артефакте, не считать кандидатные снимки утверждёнными baseline. Запуск только одного набора не доказывает другой; перед ручной приёмкой используйте свежий одноразовый стенд и не смешивайте артефакты разных SHA.


**Кандидат #172:** `/staff/auto-cutover` — synthetic only, 390/1280, проверка перед импортом, сводка, 403/409/422 и ZIP. Автоматизированный browser сценарий не является независимой визуальной приёмкой #92.


### Проверка вычисленного accessible name (#92)

Автоматический аудит `apps/web/e2e/visual-audit.spec.ts` использует штатный Playwright matcher `toHaveAccessibleName` для видимых button/link/input/select/textarea и ARIA button/link внутри main. Для полей с placeholder требуется также подпись (label/ARIA name или title), а не только подсказка. Непустой, но отсутствующий или пустой `aria-labelledby`, текст только внутри `aria-hidden` и placeholder без подписи не считаются доказательством доступного имени. Независимые synthetic fixtures проверяют эти отказы, три прежних unnamed controls и положительные примеры настоящих label/ARIA names; для каждого сохраняются PNG и статус manifest без самих имён. Ошибка по-прежнему блокирует аудит после сбора снимков.

Адресный запуск из `apps/web`:

```bash
npx playwright test e2e/visual-audit.spec.ts --grep "accessibility evidence rejects unnamed controls and accepts real accessible names"
```

Это техническая регрессия имён, не полный WCAG AA audit, не утверждение golden PNG и не независимый design sign-off #92/#76. Откат — revert теста и документации, runtime и авторизация не изменяются.

### Контраст общих контролов (#92)

В `apps/web/e2e/visual-audit.spec.ts` сценарии `rendered shared control contrast` используют реальные computed RGB в synthetic UI gallery (не только theme.json). В артефакте приложения искать `control-contrast.json` и `contrast-mobile.png`, `contrast-tablet.png`, `contrast-desktop.png` внутри четырёх тестов Light/Dark/Auto (светлая/тёмная системная схема). Проверяются текст, граница с обеих сторон и outline фокуса вторичной кнопки, поля и select. Пороги 4,5:1 / 3:1, 36 записей на четыре теста; отрицательный контроль с совпадающими цветами. Отдельные экранные переопределения, прозрачные/градиентные поверхности и утверждённые эталоны не покрыты. PNG не является независимым QA/owner approval. Сопоставлять с точным CI SHA.
