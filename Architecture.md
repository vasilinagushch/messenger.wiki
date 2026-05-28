**Architecture**

Проект состоит из четырёх основных частей:
```text
Browser Client
      |
      | WebSocket
      v
bridge.js
      |
      | TCP socket
      v
C++ Server
      |
      | SQL
      v
PostgreSQL