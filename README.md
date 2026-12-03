# ai-api-testing

API-регресія для публічного [Swagger Petstore](https://petstore3.swagger.io)
(`https://petstore3.swagger.io/api/v3`, OpenAPI:
`https://petstore3.swagger.io/api/v3/openapi.json`).

## Що перевіряється

Колекція `collections/petstore-collection.json` (Postman Collection v2.1) проходить
повний життєвий цикл тварини:

| # | Запит | Очікування за OpenAPI |
|---|-------|------------------------|
| 1 | `POST /pet` — створити | 200, відповідь за схемою `Pet`, дані = відправлені |
| 2 | `GET /pet/{petId}` — отримати | 200, схема `Pet`, дані = створені |
| 3 | `PUT /pet` — оновити (name, status, photoUrls, tags) | 200, схема `Pet`, дані = оновлені, поля справді змінились |
| 4 | `GET /pet/{petId}` — отримати знову | 200, схема `Pet`, дані = оновлені |
| 5 | `DELETE /pet/{petId}` — видалити | 200 |
| 6 | `GET /pet/{petId}` — перевірити видалення | 404 |

Особливості:

- `baseUrl` — змінна колекції; щоб запустити на іншому сервері, перевизначте її.
- `petId` та всі тестові дані генеруються в pre-request першого запиту, тож кожен запуск унікальний.
- Схема `Pet` узята з OpenAPI (`components.schemas.Pet`) і зберігається у змінній колекції `petSchema`.
  OpenAPI-формати `int64` з неї прибрано: валідатор Postman (Ajv) їх не знає і падає з `unknown format`;
  тип `integer` лишається.
- Якщо створення не вдалося, наступні запити пропускаються.
- Колекція прибирає за собою: крок 5 видаляє тварину, а якщо крок 6 бачить, що її не видалено,
  він ще раз шле `DELETE`. Наприкінці тимчасові змінні очищаються.

## Структура

```
collections/petstore-collection.json   Postman-колекція
results/                               сирі результати запусків (не комітяться)
reports/                               звіти (HTML тощо, не комітяться)
```

## Як запустити

Потрібен [Node.js](https://nodejs.org) 18+.

Через Newman:

```bash
npx newman run collections/petstore-collection.json
```

Зі збереженням результатів і звіту:

```bash
npx newman run collections/petstore-collection.json --reporters cli,json,junit --reporter-json-export results/run.json --reporter-junit-export reports/junit.xml
```

У Postman: **Import** → виберіть `collections/petstore-collection.json` → **Run collection**.

Примітка: Petstore — спільний публічний демо-сервер, тож інколи він відповідає повільно або з помилками 5xx.
У такому разі перезапустіть прогін.
