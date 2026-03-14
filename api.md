# REST API документация

## Базовый URL
http://localhost:8080

## Эндпоинты

### 1. Получение рекомендаций
`GET /recommendation/{userId}`

**Пример запроса:**
GET /recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d

**Пример ответа:**
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Откройте свой путь к успеху..."
    }
  ]
}

### 2. Создание динамического правила
`POST /rule`

**Headers:** `Content-Type: application/json`

**Тело запроса:**
{
  "product_name": "Простой кредит",
  "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
  "product_text": "Откройте мир выгодных кредитов с нами!",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["CREDIT"],
      "negate": true
    },
    {
      "query": "TRANSACTION_SUM_COMPARE",
      "arguments": ["DEBIT", "DEPOSIT", ">", "100000"],
      "negate": false
    }
  ]
}

### 3. Получение всех правил
`GET /rule`

**Пример ответа:**
{
  "data": [
    {
      "id": "7a1b0b03-2ab5-495a-bbad-910503451134",
      "product_name": "Простой кредит",
      "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
      "product_text": "Откройте мир выгодных кредитов...",
      "rule": [...]
    }
  ]
}

### 4. Удаление правила
`DELETE /rule/{productId}`

### 5. Статистика правил
`GET /rule/stats`

**Пример ответа:**
{
  "stats": [
    {
      "rule_id": "7a1b0b03-2ab5-495a-bbad-910503451134",
      "count": 5
    }
  ]
}

### 6. Очистка кэша
`POST /management/clear-caches`

### 7. Информация о сервисе
`GET /management/info`

**Пример ответа:**
{
  "name": "StarBankRecommender",
  "version": "0.0.1-SNAPSHOT"
}