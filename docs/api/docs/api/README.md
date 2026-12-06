# SmartShopping API Documentation

Документация REST API приложения «Умный список покупок».
Тестирование выполнено в Postman: коллекция **Buy Manager**, mock-сервер **SmartShopping Mock Server**.

## Mock Server URL
`https://8f95c93b-9074-41fe-ac5d-baf88d44c91b.mock.pstmn.io`

В Postman адрес хранится в переменной окружения `base_url`.

## Структура коллекции
- **Authentication** — Login
- **Purchase management** — Get all purchase, Create Product, Update Product, Delete Product
- **Categories** — Get Categories

## Endpoints

### Authentication
- `POST /auth/login` — авторизация пользователя

### Products
- `GET /products` — получить товары списка (параметры: `list_id`, `purchased`)
- `POST /products` — добавить товар в список
- `PATCH /products/:id` — обновить товар (количество, статус «куплено»)
- `DELETE /products/:id` — удалить товар

### Categories
- `GET /categories` — получить категории (параметр: `name`)

## Examples

### Login

**Success - Login**
- URL: `{{base_url}}/auth/login?username=sasha`
- Status: 200 OK
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.mock_token",
  "user_id": 1,
  "username": "sasha",
  "message": "Login successful"
}
```

**Error - Invalid credentials**
- URL: `{{base_url}}/auth/login?username=sasha1`
- Status: 401 Unauthorized
```json
{
  "error": "Invalid credentials",
  "code": "AUTH_ERROR"
}
```

### Get all purchase

**Success - With products**
- URL: `{{base_url}}/products?list_id=1&purchased=false`
- Status: 200 OK
```json
{
  "products": [
    {"id": 1, "list_id": 1, "category_id": 1, "name": "Молоко", "quantity": 2, "purchased": false, "created_at": "2026-12-01T10:00:00Z"},
    {"id": 2, "list_id": 1, "category_id": 2, "name": "Яблоки", "quantity": 3, "purchased": false, "created_at": "2026-12-01T10:05:00Z"}
  ]
}
```

**Success - Empty list**
- URL: `{{base_url}}/products?list_id=2&purchased=false`
- Status: 200 OK
```json
{"products": []}
```

### Create Product

**Success - Product created**
- URL: `{{base_url}}/products?name=Молоко`
- Status: 201 Created
```json
{
  "product_id": 3,
  "message": "Product created successfully",
  "created_at": "2026-12-06T09:00:00Z"
}
```

**Error - Validation failed**
- URL: `{{base_url}}/products?name`
- Status: 400 Bad Request
```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {"name": "Name is required"}
}
```

**Error - Duplicate product**
- URL: `{{base_url}}/products?name=Хлеб`
- Status: 409 Conflict
```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {"name": "Product is already in the list"}
}
```

### Update Product

**Success - Product updated**
- URL: `PATCH {{base_url}}/products/1`
- Status: 200 OK
```json
{"message": "Product updated"}
```

**Error - Not found**
- URL: `PATCH {{base_url}}/products/999`
- Status: 404 Not Found
```json
{"error": "Product not found"}
```

### Delete Product

**Success - Product deleted**
- URL: `DELETE {{base_url}}/products/1`
- Status: 200 OK
```json
{"message": "Product deleted"}
```

**Error - Not found**
- URL: `DELETE {{base_url}}/products/999`
- Status: 404 Not Found
```json
{"error": "Product not found"}
```

### Get Categories

**Success - All categories**
- URL: `{{base_url}}/categories`
- Status: 200 OK
```json
{
  "categories": [
    {"id": 1, "name": "Молочные продукты"},
    {"id": 2, "name": "Овощи и фрукты"},
    {"id": 3, "name": "Мясо и рыба"},
    {"id": 4, "name": "Хлеб и выпечка"},
    {"id": 5, "name": "Бытовая химия"}
  ]
}
```

**Success - Filter by name**
- URL: `{{base_url}}/categories?name=Мясо`
- Status: 200 OK
```json
{
  "categories": [
    {"id": 3, "name": "Мясо и рыба"}
  ]
}
```

## Автоматические тесты

Для каждого запроса написаны тесты (вкладка Scripts → After response):
- проверка статус-кода;
- проверка структуры ответа (`token`, `products`, `categories`, `product_id`);
- сохранение значений в переменные окружения.

## Переменные окружения

| Переменная | Назначение |
|---|---|
| `base_url` | адрес mock-сервера |
| `auth_token` | токен после Login |
| `user_id` | ID пользователя после Login |
| `product_id` | ID первого товара из Get all purchase |
| `created_product_id` | ID товара, созданного запросом Create Product |

## Файлы
- `postman/SmartShopping_API_Collection.json` — экспортированная коллекция (Collection v2.1)
- `postman/SmartShopping_Local_Environment.json` — экспортированное окружение

## Как запустить
1. Импортируйте файлы из папки `postman/` в Postman.
2. Выберите окружение справа вверху.
3. Отправляйте запросы или запустите коллекцию целиком через Run collection.

## Результат запуска коллекции
Все 14 тестов пройдены, ошибок нет.

![Run collection]([screenshots/run_collection.jpg](https://github.com/sanyaVBA/smart-shopping-list-srs/blob/main/docs/api/screenshots/500CBWGnEzdvUm9myJiisyG3uEWxJONzbPX1lqM1ry25imcmyzO3ziXv0H5CgnhZ8Y54mISApIBf2X_r3E1DlHaD.jpg))
