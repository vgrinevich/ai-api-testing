# ai-api-testing

API-регресія для публічного [Swagger Petstore](https://petstore.swagger.io/)
(`https://petstore.swagger.io/v2`, специфікація Swagger 2.0:
`https://petstore.swagger.io/v2/swagger.json`).

## Що перевіряється

Колекція `collections/petstore-collection.json` (Postman Collection v2.1) проходить
повний життєвий цикл тварини:

| # | Запит | Статус | Схема | Узгодженість даних |
|---|-------|--------|-------|--------------------|
| 1 | `POST /pet` — створити | 200* | `Pet` | відповідь = відправлені дані |
| 2 | `GET /pet/{petId}` — отримати | 200 | `Pet` | дані = створені |
| 3 | `PUT /pet` — оновити (name, status, photoUrls, tags) | 200* | `Pet` | відповідь = нові дані, поля справді змінились |
| 4 | `GET /pet/{petId}` — отримати знову | 200 | `Pet` | дані = оновлені |
| 5 | `DELETE /pet/{petId}` — видалити | 200* | `ApiResponse` | `code` = 200, `message` = petId |
| 6 | `GET /pet/{petId}` — перевірити видалення | 404 | `ApiResponse` | `message` = "Pet not found", тварини у відповіді немає |

\* Специфікація описує для `POST /pet`, `PUT /pet` і `DELETE /pet/{petId}` лише коди помилок
(400/404/405), а успішного коду для них не вказує. Тести чекають 200: саме так сервер
відповідає на успішну операцію. Це прогалина в документації, а не в тестах.

Особливості:

- `baseUrl` — змінна колекції; щоб запустити на іншому сервері, перевизначте її.
- `petId` та всі тестові дані генеруються в pre-request першого запиту, тож кожен запуск унікальний.
- Схеми `Pet` і `ApiResponse` узяті зі специфікації (`definitions`) і зберігаються у змінних колекції
  `petSchema` та `apiResponseSchema`. Формати `int32`/`int64` з них прибрано: валідатор Postman (Ajv)
  їх не знає і падає з `unknown format`; тип `integer` лишається.
- Якщо створення не вдалося, наступні запити пропускаються.
- Колекція прибирає за собою: крок 5 видаляє тварину, а якщо крок 6 бачить, що її не видалено,
  він ще раз шле `DELETE`. Наприкінці тимчасові змінні очищаються.

## Структура

```
collections/petstore-collection.json   Postman-колекція
.github/workflows/newman.yml           CI: прогін колекції в GitHub Actions
results/                               сирі результати запусків (не комітяться)
reports/                               HTML-звіт htmlextra (не комітиться)
```

## Як запустити

Потрібен [Node.js](https://nodejs.org) 18+.

Через Newman:

```bash
npx newman run collections/petstore-collection.json
```

З JSON-результатами і HTML-звітом (як у CI):

```bash
npm install --global newman@6 newman-reporter-htmlextra@1
```
```bash
newman run collections/petstore-collection.json --reporters cli,json,htmlextra --reporter-json-export results/newman-report.json --reporter-htmlextra-export reports/index.html
```

Відкрийте `reports/index.html` у браузері.

У Postman: **Import** → виберіть `collections/petstore-collection.json` → **Run collection**.

## CI і звіти

Workflow **API regression (Newman)** (`.github/workflows/newman.yml`) має три job:
`jira-gate` → `newman` → `publish-report`.

| Запуск | Перевірка Jira | Регресія |
|---|---|---|
| push у `main`, коли змінюється колекція або workflow | ні | завжди |
| вручну: **Actions** → **Run workflow** | ні | завжди |
| вручну з прапорцем **jira_gate** | так | лише якщо є тікети |
| щоп'ятниці о 17:30 UTC (`schedule`) | так | лише якщо є тікети |

Розклад задається в UTC і не переходить на літній час: 17:30 UTC — це 19:30 за Києвом узимку
і 20:30 влітку. GitHub може запускати scheduled-прогони із запізненням до кількох десятків хвилин.

### Jira gate

Job `jira-gate` вирішує, чи запускати регресію за розкладом:

1. Перевіряє, що задані секрети `JIRA_EMAIL` і `JIRA_API_TOKEN`. Якщо їх немає, прогін **падає**
   з явною помилкою, а не пропускається мовчки.
2. Перевіряє вхід через `GET /rest/api/3/myself`: потрібні HTTP 200 і справжній активний користувач
   (`accountType: atlassian`). Без цього Jira може відповісти як анонімному користувачу — 200 і 0 тікетів,
   тож gate падає з помилкою.
3. Шукає тікети через `POST /rest/api/3/search/jql`:
   ```
   project = SCRUM AND labels = "api-testing" AND status = "QA Ready" ORDER BY key ASC
   ```
   `SCRUM` — проєкт PayFlow Banking; лейбл і статус записані так, як вони є в Jira.
4. Пише знайдені тікети з посиланнями в summary прогону. Якщо тікетів немає, регресія пропускається,
   а прогін лишається зеленим.

Сайт Jira і JQL задані в `env` workflow (`JIRA_BASE_URL`, `JIRA_JQL`).

Секрети (**Settings → Secrets and variables → Actions**):

| Секрет | Значення |
|---|---|
| `JIRA_EMAIL` | email Atlassian-акаунта, якому належить API-токен |
| `JIRA_API_TOKEN` | API-токен цього акаунта ([створити](https://id.atlassian.com/manage-profile/security/api-tokens), **Create API token** без scopes) |

Через GitHub CLI (значення вводиться в прихованому запиті, у history не потрапляє):

```bash
gh secret set JIRA_EMAIL --repo vgrinevich/ai-api-testing
```
```bash
gh secret set JIRA_API_TOKEN --repo vgrinevich/ai-api-testing
```

Після кожного прогону на сторінці прогону є два артефакти:

- `newman-report` — JSON-звіт Newman (`results/newman-report.json`);
- `newman-html-report` — HTML-звіт [htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra) (`index.html`).

На `main` окремий job **Publish report to GitHub Pages** (`publish-report`) публікує HTML-звіт
на GitHub Pages через `actions/deploy-pages` — лише тоді, коли Newman справді відпрацював, у тому
числі коли assertions падають (сам job Newman при цьому лишається червоним). Якщо регресію
пропустив gate або Newman не встиг запуститись, звіт на Pages не змінюється. Адресу звіту видно в прогоні біля job і в **Settings → Pages**.

Одноразове налаштування: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Для приватного репозиторію Pages доступні лише на платних планах GitHub, і опублікований звіт
відкритий усім, хто знає адресу (крім GitHub Enterprise Cloud з приватними Pages).

Примітка: Petstore — спільний публічний демо-сервер, тож інколи він відповідає повільно або з помилками 5xx.
У такому разі перезапустіть прогін.
