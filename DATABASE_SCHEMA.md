# Database Schema — TypeMind AI

SQLite file mặc định: `server/data/typemind.sqlite`.

```mermaid
erDiagram
  USERS ||--o{ PRACTICE_SESSIONS : completes
  TOPICS ||--o{ VOCABULARY : contains
  TOPICS ||--o{ PRACTICE_SESSIONS : context
  USERS { int id PK string name string email UK string password_hash string role string status datetime created_at }
  TOPICS { int id PK string name UK string description string status }
  VOCABULARY { int id PK string word string meaning string level int topic_id FK }
  PRACTICE_SESSIONS { int id PK int user_id FK string mode string target string typed int duration float wpm float accuracy int correct_chars int total_chars datetime created_at }
```

`vocabulary` có unique constraint `(word, topic_id)`; `practice_sessions.user_id` nullable để hỗ trợ guest. Các bảng kỹ thuật của SQLite do engine quản lý.
