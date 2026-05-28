# Protocol

В проекте используется собственный прикладной протокол поверх TCP.

Архитура обмена данными:

```text
Browser
   ↓ WebSocket
bridge.js
   ↓ TCP
C++ Server
```

---

# Уровни протокола

Проект использует два уровня взаимодействия:

## 1. Browser ↔ bridge.js

Используется:

* WebSocket;
* JSON-сообщения.

Браузер отправляет JSON через JavaScript:

```js
socket.send(JSON.stringify(...))
```

---

## 2. bridge.js ↔ C++ Server

Используется:

* TCP socket;
* текстовый протокол.

bridge.js преобразует JSON в текстовые TCP-команды.

---

# Browser → bridge.js

## Отправка сообщения

Браузер отправляет:

```json
{
  "type": "message",
  "to": "Alex",
  "text": "Hello"
}
```

bridge.js преобразует это в:

```text
/msg Alex Hello
```

---

## Запрос списка пользователей

Браузер:

```json
{
  "type": "users"
}
```

bridge.js:

```text
/users
```

---

## Запрос истории сообщений

Браузер:

```json
{
  "type": "history",
  "with": "Alex"
}
```

bridge.js:

```text
/history Alex
```

---

# C++ Server Protocol

Сервер использует текстовые команды.

Каждая команда передаётся как строка.

---

# Команды клиента

## /msg

Отправка личного сообщения.

Формат:

```text
/msg username text
```

Пример:

```text
/msg Alex Hello
```

Сервер:

1. ищет пользователя;
2. сохраняет сообщение в PostgreSQL;
3. отправляет сообщение адресату.

---

## /users

Получение списка активных пользователей.

Формат:

```text
/users
```

Ответ сервера:

```text
USERS|Alex,Maria,John,
```

---

## /history

Получение истории сообщений.

Формат:

```text
/history username
```

Пример:

```text
/history Maria
```

---

# Ответы сервера

## USERS

Список активных пользователей.

Формат:

```text
USERS|user1,user2,user3,
```

Пример:

```text
USERS|Alex,Maria,John,
```

---

## MSG

Новое сообщение.

Формат:

```text
MSG|sender|text
```

Пример:

```text
MSG|Alex|Hello
```

---

## HISTORY

Сообщение истории.

Формат:

```text
HISTORY|sender|text
```

Пример:

```text
HISTORY|Maria|Hi
```

---

## HISTORY_END

Конец истории сообщений.

Формат:

```text
HISTORY_END
```

Используется для обозначения завершения передачи истории.

---

# TCP

Сервер использует TCP sockets:

```cpp
socket(AF_INET, SOCK_STREAM, 0);
```

TCP обеспечивает:

* надёжную доставку;
* сохранение порядка сообщений;
* постоянное соединение.

---

# WebSocket

WebSocket используется между браузером и bridge.js.

Причина:

* браузер не поддерживает прямую работу с TCP sockets.

Создание WebSocket:

```js
new WebSocket(...)
```

---

# Работа bridge.js

bridge.js выполняет:

* преобразование JSON ↔ TCP;
* пересылку сообщений;
* управление WebSocket-подключениями.
