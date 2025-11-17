# go-sqlite-crud

A practical Go + SQLite project demonstrating how to connect to a database, execute SQL queries, perform CRUD operations, use context for timeouts, and work with Go’s built-in `database/sql` package.

---

## 📌 Features

- Connect to SQLite using `database/sql`
- Execute SQL using:
  - `Exec`
  - `Query`
  - `QueryRow`
- CRUD (Create, Read, Update, Delete) operations
- Scan SQL rows into Go structs
- Context usage (`context.Context`) for cancellation and timeouts

---