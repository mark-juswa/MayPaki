---
status: accepted
date: 2026-12-12
---

# PostgreSQL as the database

MayPaki's **data is relational**: users, sessions, requests, conversations, conversation members, messages, offices and status history all reference each other through foreign keys. We use **PostgreSQL** for its strong constraints (`FOREIGN KEY`, `CHECK`, `UNIQUE`) and transactions. An **atomic conditional `UPDATE`** solves the staff claim race in one statement: `UPDATE requests SET assignee_id = $1 WHERE id = $2 AND assignee_id IS NULL`. Zero affected rows means another staff member already claimed the request. Partial indexes also suit the New and Overdue queues, which only ever look at open requests.

## Considered Options

- **MySQL 8:** relational and handles the same claim query, but it has no partial indexes, its constraints and types are less expressive, and fewer free managed hosts offer it.
- **MongoDB:** documents fit messages, but the core data is relations between members, conversations, requests and offices. Joins and multi-document transactions are awkward, and the required ERD is a relational artifact.
- **SQLite:** zero setup, but one writer at a time and hard to host for a networked multi-client app.
