# Book Management Backend

Мини-бэкенд для управления книгами на Spring Boot.

Автор: Ильвир Низаев

---

## API Endpoints

Базовый URL: `http://localhost:8080/api/books`

---

### 1. POST /api/books - Создание книги

**Запрос:**
```bash
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "1984",
    "author": "George Orwell",
    "year": 1949,
    "description": "Dystopian novel"
  }'
```

**Скриншот:**

![POST create book](screenshots/create.jpg)

**Статус:** `201 Created`

---

### 2. GET /api/books - Получение всех книг

**Запрос:**
```bash
curl -X GET http://localhost:8080/api/books
```

**Скриншот:**

![GET all books](screenshots/get_all.jpg)

**Статус:** `200 OK`

---

### 3. GET /api/books/{id} - Получение книги по ID

**Запрос:**
```bash
curl -X GET http://localhost:8080/api/books/1
```

**Скриншот:**

![GET book by id](screenshots/get_by_id.jpg)

**Статус:** `200 OK`

---

### 4. PUT /api/books/{id} - Обновление книги

**Запрос:**
```bash
curl -X PUT http://localhost:8080/api/books/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "1984 (Updated Edition)",
    "author": "George Orwell",
    "year": 1950,
    "description": "Updated description"
  }'
```

**Скриншот:**

![PUT update book](screenshots/update.jpg)

**Статус:** `200 OK`

---

### 5. DELETE /api/books/{id} - Удаление книги

**Запрос:**
```bash
curl -X DELETE http://localhost:8080/api/books/1
```

**Скриншот:**

![DELETE book](screenshots/delete.jpg)

**Статус:** `204 No Content`

---

### 6. GET /api/books/{id} - Книга не найдена

**Запрос:**
```bash
curl -X GET http://localhost:8080/api/books/999
```

**Скриншот:**

![GET not found](screenshots/not_found.jpg)

**Статус:** `404 Not Found`

---

## Автор

**Ильвир Низаев**

Проект создан для выполнения задания по Spring Boot в ITMO.
