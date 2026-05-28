**Architecture**

Проект состоит из четырёх основных частей:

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