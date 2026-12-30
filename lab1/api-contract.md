# API-контракт — Mini Issue Tracker

**Версія:** 1.0-draft  
**Джерело бізнес-правил:** [`requirements.md`](requirements.md)

## 1. Загальні домовленості

- Формат запитів і відповідей: JSON, кодування UTF-8.
- Час: ISO 8601 у UTC, наприклад `2026-12-30T12:00:00Z`.
- `id` заявки генерує сервер; `created_at` задає сервер.
- Enum-значення чутливі до регістру.
- Схеми й бізнес-правила, включно з PATCH та матрицею статусів, визначені в `requirements.md` і тут не змінюються.
- Невідомі поля у body відхиляються з 422.

## 2. Маршрути

| №   | Метод і шлях                 | Призначення                                 | Успіх |
| --- | ---------------------------- | ------------------------------------------- | ----- |
| 1   | `GET /health`                | Перевірка працездатності                    | 200   |
| 2   | `GET /users`                 | Два тестові користувачі                     | 200   |
| 3   | `POST /issues`               | Створити заявку                             | 201   |
| 4   | `GET /issues`                | Список; optional `status`, `priority` (AND) | 200   |
| 5   | `GET /issues/{id}`           | Одна заявка                                 | 200   |
| 6   | `PATCH /issues/{id}`         | Часткове редагування основних полів         | 200   |
| 7   | `PATCH /issues/{id}/status`  | Окрема зміна статусу                        | 200   |
| 8   | `POST /issues/{id}/comments` | Додати коментар                             | 201   |
| 9   | `GET /issues/{id}/comments`  | Переглянути коментарі                       | 200   |

## 3. Формат ресурсів

### Issue

```json
{
  "id": 17,
  "title": "Login page returns an error",
  "description": "The issue occurs after submitting the form.",
  "status": "OPEN",
  "priority": "medium",
  "assignee_id": 1,
  "created_at": "2026-12-30T12:00:00Z"
}
```

### Comment

```json
{
  "id": 4,
  "issue_id": 17,
  "author_id": 2,
  "text": "I can reproduce this issue.",
  "created_at": "2026-12-30T12:05:00Z"
}
```

## 4. Деталі операцій

### 4.1 `GET /health`

- **Path/query/body:** немає.
- **200:**

```json
{ "status": "ok" }
```

### 4.2 `GET /users`

- **Path/query/body:** немає.
- **200:**

```json
[
  { "id": 1, "name": "Agent A" },
  { "id": 2, "name": "Agent B" }
]
```

### 4.3 `POST /issues`

- **Body:** `title` (required string), `description` (optional string, default `""`), `priority` (optional enum, default `medium`), `assignee_id` (optional integer 1/2 або null;).
- **Серверні поля:** `id`, `status=OPEN`, `created_at`.
- **201:** повертає створений `Issue`.
- **422:** невалідні поля.

Приклад запиту:

```json
{
  "title": "Login page returns an error",
  "description": "The issue occurs after submitting the form.",
  "priority": "high"
}
```

Приклад помилки:

```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "Title must contain 3 to 120 characters",
      "type": "value_error"
    }
  ]
}
```

### 4.4 `GET /issues`

- **Query:** `status` (optional: `OPEN|IN_PROGRESS|CLOSED`), `priority` (optional: `low|medium|high`).
- Якщо передано обидва фільтри, застосовується логічне AND.
- **200:** масив `Issue`; якщо збігів немає — `[]`.
- **422:** некоректне значення query-параметра.

Приклад: `GET /issues?status=OPEN&priority=high`

### 4.5 `GET /issues/{id}`

- **Path:** `id` — додатне ціле.
- **200:** об’єкт `Issue`.
- **404:** заявка не існує.
- **422:** некоректний формат `id`.

### 4.6 `PATCH /issues/{id}`

- **Body:** будь-яка непорожня підмножина `title`, `description`, `priority`, `assignee_id`.
- Відсутнє поле не змінюється; `assignee_id: null` знімає призначення. `null` для інших полів не допускається.
- `status`, `id`, `created_at` та невідомі поля заборонені.
- Валідація всіх полів перед збереженням; атомарна операція.
- **200:** повертає актуальний `Issue`.
- **404:** заявки немає.
- **409:** заявка `CLOSED`.
- **422:** невалідне поле, null для забороненого поля, порожній body або невідоме поле.

Приклад запиту:

```json
{ "priority": "high", "assignee_id": null }
```

Приклад відповіді: повертається повний актуальний об’єкт `Issue`.

### 4.7 `PATCH /issues/{id}/status`

- **Body:** обов’язкове поле `status` зі значенням `OPEN|IN_PROGRESS|CLOSED`.
- **200:** актуальний `Issue`; повторне встановлення поточного статусу — успішний no-op.
- **404:** заявки немає.
- **409:** заборонений перехід.
- **422:** невалідний статус або структура body.

Приклад запиту:

```json
{ "status": "IN_PROGRESS" }
```

Приклад помилки (заявка вже CLOSED, запит на OPEN):

```json
{
  "detail": "Transition from CLOSED to OPEN is not allowed"
}
```

### 4.8 `POST /issues/{id}/comments`

- **Path:** `id` заявки.
- **Body:** `author_id` (1 або 2), `text` (непорожній текст до 1000 символів).
- Додавання коментарів до `CLOSED` дозволено.
- **201:** повертає створений `Comment`.
- **404:** заявки немає.
- **422:** невідомий автор, порожній або надто довгий текст.

Приклад запиту:

```json
{ "author_id": 2, "text": "I can reproduce this issue." }
```

Приклад помилки:

```json
{
  "detail": [
    {
      "loc": ["body", "author_id"],
      "msg": "Author must be one of: 1, 2",
      "type": "value_error"
    }
  ]
}
```

### 4.9 `GET /issues/{id}/comments`

- **Path:** `id` заявки.
- **200:** масив коментарів у порядку створення; порожній масив, якщо коментарів немає.
- **404:** заявки немає.
- **422:** некоректний `id`.

## 5. Узгоджена таблиця HTTP-помилок

| Код                       | Використання                                                                     |
| ------------------------- | -------------------------------------------------------------------------------- |
| 404 Not Found             | Заявка з указаним ID не існує                                                    |
| 409 Conflict              | Заборонений перехід статусу; спроба редагувати основні поля CLOSED-заявки        |
| 422 Unprocessable Entity  | Некоректні значення, типи, enum, невідомі поля, порожній PATCH, невалідний автор |
| 500 Internal Server Error | Непередбачена внутрішня помилка; часткове збереження не допускається             |

## 6. Посилання на єдине джерело правил

Повна матриця переходів, поведінка CLOSED, нормалізація, межі полів, відмінність відсутнього поля від null та атомарність PATCH визначені лише в `requirements.md`. У разі зміни правила спочатку оновлюється цей документ, а потім перевіряється відповідність API.
