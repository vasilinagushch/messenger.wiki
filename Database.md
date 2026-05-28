**Database**

Для хранения данных в проекте используется PostgreSQL.

База данных хранит:

* пользователей;
* чаты;
* связи между пользователями и чатами;
* сообщения;
* историю переписки.

## Структура базы данных

### Таблица users

Хранит пользователей системы.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    login VARCHAR(50) UNIQUE NOT NULL
);
```

Поля:

* `id` — уникальный идентификатор пользователя;
* `login` — логин пользователя.

---

### Таблица chats

Хранит чаты.

```sql
CREATE TABLE chats (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Поля:

* `id` — идентификатор чата;
* `name` — имя чата.

Для личных чатов имя формируется автоматически:

```text
user1_user2
```

Например:

```text
Alex_Maria
```

---

### Таблица chat_users

Связующая таблица между пользователями и чатами.

```sql
CREATE TABLE chat_users (
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (chat_id, user_id)
);
```

Таблица реализует связь many-to-many:

* один пользователь может участвовать в нескольких чатах;
* один чат может содержать нескольких пользователей.

---

### Таблица messages

Хранит сообщения пользователей.

```sql
CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    sender_id INTEGER REFERENCES users(id),
    text TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Поля:

* `id` — идентификатор сообщения;
* `chat_id` — чат, к которому относится сообщение;
* `sender_id` — отправитель сообщения;
* `text` — текст сообщения;
* `created_at` — время отправки.

---

# Работа с PostgreSQL

Для взаимодействия с базой данных используется библиотека libpqxx.

Подключение к БД:

```cpp
const string DB_CONNECTION =
    "dbname=messenger_db user=messenger_user password=12345 host=localhost";
```

Создание соединения:

```cpp
pqxx::connection conn(DB_CONNECTION);
```

Создание транзакции:

```cpp
pqxx::work tx(conn);
```

---

# Основные функции работы с БД

## getOrCreateUser

Функция проверяет существование пользователя в таблице users.

Если пользователь отсутствует — создаётся новая запись.

Возвращает:

* id пользователя.

---

## getOrCreatePrivateChat

Функция ищет существующий чат между двумя пользователями.

Если чат отсутствует:

* создаётся новый чат;
* пользователи добавляются в таблицу chat_users.

Возвращает:

* id чата.

---

## saveMessageToDB

Функция сохраняет сообщение в таблицу messages.

Последовательность:

1. поиск sender_id;
2. получение или создание чата;
3. INSERT нового сообщения.

---

## getChatHistory

Функция загружает историю сообщений между двумя пользователями.

Используется SQL-запрос с JOIN:

```sql
SELECT u.login, m.text, m.created_at
FROM messages m
JOIN users u ON m.sender_id = u.id
JOIN chats c ON m.chat_id = c.id
WHERE c.name = $1
ORDER BY m.created_at ASC
```

История отправляется клиенту в формате:

```text
HISTORY|sender|text
```

---

