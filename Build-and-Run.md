# Установка зависимостей

## Установка компилятора и PostgreSQL

```bash id="jlwm01"
sudo apt update
sudo apt install g++ postgresql postgresql-contrib libpqxx-dev
```

---

## Установка Node.js

```bash id="jlwm02"
sudo apt install nodejs npm
```

---

# Настройка PostgreSQL

## Запуск PostgreSQL

```bash id="jlwm06"
sudo service postgresql start
```

---

## Вход в PostgreSQL

```bash id="jlwm07"
sudo -u postgres psql
```

---

## Создание базы данных

```sql id="jlwm08"
CREATE DATABASE messenger_db;
```

---

## Создание пользователя

```sql id="jlwm09"
CREATE USER messenger_user WITH PASSWORD '12345';
```

---

## Выдача прав

```sql id="jlwm10"
GRANT ALL PRIVILEGES ON DATABASE messenger_db TO messenger_user;
```

---

## Подключение к базе данных

```sql id="jlwm11"
\c messenger_db
```

---

# Создание таблиц

## Таблица users

```sql id="jlwm12"
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    login VARCHAR(50) UNIQUE NOT NULL
);
```

---

## Таблица chats

```sql id="jlwm13"
CREATE TABLE chats (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

---

## Таблица chat_users

```sql id="jlwm14"
CREATE TABLE chat_users (
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY(chat_id, user_id)
);
```

---

## Таблица messages

```sql id="jlwm15"
CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    sender_id INTEGER REFERENCES users(id),
    text TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

# Компиляция проекта

## Компиляция сервера

```bash id="jlwm16"
g++ server.cpp -o server -pthread -lpqxx -lpq
```

---

## Компиляция консольного клиента

```bash id="jlwm17"
g++ client.cpp -o client -pthread
```

---

# Запуск проекта

## 1. Запуск PostgreSQL

```bash id="jlwm18"
sudo service postgresql start
```

---

## 2. Запуск сервера

```bash id="jlwm19"
./server
```

После запуска сервер начинает слушать TCP-порт:

```text id="jlwm20"
5555
```

---

## 3. Запуск bridge.js

```bash id="jlwm21"
node bridge.js
```

bridge.js запускает WebSocket-сервер на порту:

```text id="jlwm22"
3000
```

---

## 4. Запуск web server

Перейти в папку web:

```bash id="jlwm23"
cd web
```

Запустить HTTP-сервер:

```bash id="jlwm24"
python3 -m http.server 8080 --bind 0.0.0.0
```

Web-клиент будет доступен на:

```text id="jlwm25"
http://localhost:8080
```

---

# Запуск консольного клиента

```bash id="jlwm26"
./client
```

После запуска необходимо ввести логин.


# Запуск web-клиента

Открыть браузер:

```text id="jlwm30"
http://localhost:8080
```

Ввести логин и нажать кнопку входа.

---

# Сетевой режим

Проект поддерживает работу между разными машинами.

Пример:

* Windows + WSL — сервер;
* Linux VM — клиент.

---

# Настройка bridge.js

bridge.js должен слушать все интерфейсы:

```js id="jlwm31"
const wss = new WebSocket.Server({
    host: '0.0.0.0',
    port: 3000
});
```

---

# Portproxy Windows

Для доступа к WSL из VM используется:

```powershell id="’wini32"
netsh interface portproxy add v4tov4 listenaddress=192.168.73.1 listenport=8080 connectaddress=WSL_IP connectport=8080
```

---

# Firewall Windows

Необходимо открыть порты:

```powershell id="’wini33"
netsh advfirewall firewall add rule name="Messenger8080" dir=in action=allow protocol=TCP localport=8080
```

```powershell id="’wini34"
netsh advfirewall firewall add rule name="Messenger3000" dir=in action=allow protocol=TCP localport=3000
```

```powershell id="’wini35"
netsh advfirewall firewall add rule name="Messenger5555" dir=in action=allow protocol=TCP localport=5555
```

---

# Запуск в Virtual Machine

На Linux VM открыть браузер:

```text id="’wini36"
http://WINDOWS_IP:8080
```

Пример:

```text id="’wini37"
http://192.168.73.1:8080
```

---

# Логирование

Сервер записывает логи в файл:

```text id="’wini38"
/home/vasilina/server.log
```
