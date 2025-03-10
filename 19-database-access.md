# Go Cheat Sheet #19: Database Access

## database/sql Package

Go's standard library provides a generic interface for SQL databases. You need a driver for your specific database.

```go
import (
    "database/sql"
    _ "github.com/lib/pq"           // PostgreSQL
    // _ "github.com/go-sql-driver/mysql"  // MySQL
    // _ "github.com/mattn/go-sqlite3"     // SQLite
)
```

## Connecting to Database

```go
// Open connection pool (doesn't actually connect yet)
db, err := sql.Open("postgres", 
    "host=localhost port=5432 user=postgres password=secret dbname=mydb sslmode=disable")
if err != nil {
    log.Fatal(err)
}
defer db.Close()

// Verify connection
if err := db.Ping(); err != nil {
    log.Fatal(err)
}

// Connection string formats
// PostgreSQL: "postgres://user:pass@host:port/dbname?sslmode=disable"
// MySQL: "user:pass@tcp(host:port)/dbname"
// SQLite: "file:test.db?cache=shared&mode=memory"
```

## Connection Pool Configuration

```go
db, _ := sql.Open("postgres", connStr)

// Set pool limits
db.SetMaxOpenConns(25)                 // Max open connections
db.SetMaxIdleConns(5)                  // Max idle connections
db.SetConnMaxLifetime(5 * time.Minute) // Max connection lifetime
db.SetConnMaxIdleTime(1 * time.Minute) // Max idle time
```

## Query Single Row

```go
type User struct {
    ID        int
    Name      string
    Email     string
    CreatedAt time.Time
}

func getUser(ctx context.Context, db *sql.DB, id int) (*User, error) {
    var user User
    
    err := db.QueryRowContext(ctx,
        "SELECT id, name, email, created_at FROM users WHERE id = $1", id,
    ).Scan(&user.ID, &user.Name, &user.Email, &user.CreatedAt)
    
    if err == sql.ErrNoRows {
        return nil, nil  // Not found
    }
    if err != nil {
        return nil, fmt.Errorf("get user: %w", err)
    }
    
    return &user, nil
}
```

## Query Multiple Rows

```go
func listUsers(ctx context.Context, db *sql.DB) ([]User, error) {
    rows, err := db.QueryContext(ctx,
        "SELECT id, name, email, created_at FROM users ORDER BY id")
    if err != nil {
        return nil, err
    }
    defer rows.Close()  // Always close rows!
    
    var users []User
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Name, &u.Email, &u.CreatedAt); err != nil {
            return nil, err
        }
        users = append(users, u)
    }
    
    // Check for errors from iteration
    if err := rows.Err(); err != nil {
        return nil, err
    }
    
    return users, nil
}
```

## Insert, Update, Delete

```go
// Insert
func createUser(ctx context.Context, db *sql.DB, name, email string) (int64, error) {
    result, err := db.ExecContext(ctx,
        "INSERT INTO users (name, email) VALUES ($1, $2)",
        name, email)
    if err != nil {
        return 0, err
    }
    
    // Get inserted ID (database-specific)
    id, err := result.LastInsertId()  // May not work with PostgreSQL
    return id, err
}

// PostgreSQL: Use RETURNING
func createUserPG(ctx context.Context, db *sql.DB, name, email string) (int, error) {
    var id int
    err := db.QueryRowContext(ctx,
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
        name, email).Scan(&id)
    return id, err
}

// Update
func updateUser(ctx context.Context, db *sql.DB, id int, name string) error {
    result, err := db.ExecContext(ctx,
        "UPDATE users SET name = $1 WHERE id = $2",
        name, id)
    if err != nil {
        return err
    }
    
    rows, err := result.RowsAffected()
    if err != nil {
        return err
    }
    if rows == 0 {
        return sql.ErrNoRows  // Or custom error
    }
    
    return nil
}

// Delete
func deleteUser(ctx context.Context, db *sql.DB, id int) error {
    _, err := db.ExecContext(ctx,
        "DELETE FROM users WHERE id = $1", id)
    return err
}
```

## Prepared Statements

```go
// Prepare once, execute many times
stmt, err := db.PrepareContext(ctx,
    "SELECT id, name FROM users WHERE id = $1")
if err != nil {
    return err
}
defer stmt.Close()

// Use prepared statement
var name string
err = stmt.QueryRowContext(ctx, 123).Scan(&id, &name)
```

## Transactions

```go
func transferFunds(ctx context.Context, db *sql.DB, from, to int, amount float64) error {
    // Begin transaction
    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    
    // Defer rollback (no-op if committed)
    defer tx.Rollback()
    
    // Deduct from sender
    _, err = tx.ExecContext(ctx,
        "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
        amount, from)
    if err != nil {
        return err
    }
    
    // Add to receiver
    _, err = tx.ExecContext(ctx,
        "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
        amount, to)
    if err != nil {
        return err
    }
    
    // Commit transaction
    return tx.Commit()
}

// With transaction options
tx, err := db.BeginTx(ctx, &sql.TxOptions{
    Isolation: sql.LevelSerializable,
    ReadOnly:  false,
})
```

## Null Values

```go
import "database/sql"

type User struct {
    ID       int
    Name     string
    Nickname sql.NullString  // Can be NULL
    Age      sql.NullInt64
}

func getUser(ctx context.Context, db *sql.DB, id int) (*User, error) {
    var u User
    err := db.QueryRowContext(ctx,
        "SELECT id, name, nickname, age FROM users WHERE id = $1", id,
    ).Scan(&u.ID, &u.Name, &u.Nickname, &u.Age)
    
    if err != nil {
        return nil, err
    }
    
    // Check if null
    if u.Nickname.Valid {
        fmt.Println("Nickname:", u.Nickname.String)
    }
    
    return &u, nil
}

// Available null types:
// sql.NullString
// sql.NullInt64
// sql.NullInt32
// sql.NullFloat64
// sql.NullBool
// sql.NullTime (Go 1.13+)

// Or use pointers
type User struct {
    ID       int
    Nickname *string  // nil if NULL
}
```

## Repository Pattern

```go
// Define interface
type UserRepository interface {
    GetByID(ctx context.Context, id int) (*User, error)
    GetByEmail(ctx context.Context, email string) (*User, error)
    List(ctx context.Context, limit, offset int) ([]User, error)
    Create(ctx context.Context, user *User) error
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id int) error
}

// Implementation
type PostgresUserRepository struct {
    db *sql.DB
}

func NewUserRepository(db *sql.DB) *PostgresUserRepository {
    return &PostgresUserRepository{db: db}
}

func (r *PostgresUserRepository) GetByID(ctx context.Context, id int) (*User, error) {
    var user User
    err := r.db.QueryRowContext(ctx,
        `SELECT id, name, email, created_at 
         FROM users WHERE id = $1`, id,
    ).Scan(&user.ID, &user.Name, &user.Email, &user.CreatedAt)
    
    if err == sql.ErrNoRows {
        return nil, ErrNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("get user by id: %w", err)
    }
    
    return &user, nil
}

func (r *PostgresUserRepository) Create(ctx context.Context, user *User) error {
    err := r.db.QueryRowContext(ctx,
        `INSERT INTO users (name, email) 
         VALUES ($1, $2) 
         RETURNING id, created_at`,
        user.Name, user.Email,
    ).Scan(&user.ID, &user.CreatedAt)
    
    if err != nil {
        return fmt.Errorf("create user: %w", err)
    }
    
    return nil
}

func (r *PostgresUserRepository) List(ctx context.Context, limit, offset int) ([]User, error) {
    rows, err := r.db.QueryContext(ctx,
        `SELECT id, name, email, created_at 
         FROM users 
         ORDER BY id 
         LIMIT $1 OFFSET $2`,
        limit, offset)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    var users []User
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Name, &u.Email, &u.CreatedAt); err != nil {
            return nil, err
        }
        users = append(users, u)
    }
    
    return users, rows.Err()
}
```

## SQL Injection Prevention

```go
// ❌ NEVER do this - SQL injection vulnerability!
query := fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", userInput)
db.Query(query)

// ✅ Always use parameterized queries
db.QueryContext(ctx, "SELECT * FROM users WHERE name = $1", userInput)

// ✅ For IN clauses, build safely
func getUsers(ctx context.Context, db *sql.DB, ids []int) ([]User, error) {
    // Build placeholders: $1, $2, $3, ...
    placeholders := make([]string, len(ids))
    args := make([]interface{}, len(ids))
    for i, id := range ids {
        placeholders[i] = fmt.Sprintf("$%d", i+1)
        args[i] = id
    }
    
    query := fmt.Sprintf(
        "SELECT id, name FROM users WHERE id IN (%s)",
        strings.Join(placeholders, ", "))
    
    return db.QueryContext(ctx, query, args...)
}
```

## SQLX (Popular Extension)

```go
import "github.com/jmoiron/sqlx"

// Connect
db, err := sqlx.Connect("postgres", connStr)

// Scan directly to struct
type User struct {
    ID        int       `db:"id"`
    Name      string    `db:"name"`
    Email     string    `db:"email"`
    CreatedAt time.Time `db:"created_at"`
}

// Get single row
var user User
err := db.GetContext(ctx, &user, 
    "SELECT * FROM users WHERE id = $1", id)

// Get multiple rows
var users []User
err := db.SelectContext(ctx, &users, 
    "SELECT * FROM users ORDER BY id")

// Named queries
_, err := db.NamedExecContext(ctx,
    "INSERT INTO users (name, email) VALUES (:name, :email)",
    User{Name: "John", Email: "john@example.com"})

// Named query with struct
var users []User
err := db.NamedSelectContext(ctx, &users,
    "SELECT * FROM users WHERE name = :name",
    map[string]interface{}{"name": "John"})
```

## Migrations

```go
// Using golang-migrate
import "github.com/golang-migrate/migrate/v4"

// Run migrations
m, err := migrate.New(
    "file://migrations",
    "postgres://localhost:5432/mydb?sslmode=disable")
if err != nil {
    log.Fatal(err)
}

if err := m.Up(); err != nil && err != migrate.ErrNoChange {
    log.Fatal(err)
}

// Rollback
m.Down()

// Migration files:
// migrations/001_create_users.up.sql
// migrations/001_create_users.down.sql
```

```sql
-- 001_create_users.up.sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 001_create_users.down.sql
DROP TABLE users;
```

## Connection Testing

```go
func waitForDB(db *sql.DB, maxAttempts int) error {
    for i := 0; i < maxAttempts; i++ {
        err := db.Ping()
        if err == nil {
            return nil
        }
        
        log.Printf("Database not ready (attempt %d/%d): %v", 
            i+1, maxAttempts, err)
        time.Sleep(time.Second)
    }
    
    return fmt.Errorf("database not available after %d attempts", maxAttempts)
}
```

## Complete Example

```go
package main

import (
    "context"
    "database/sql"
    "log"
    "time"
    
    _ "github.com/lib/pq"
)

type User struct {
    ID        int
    Name      string
    Email     string
    CreatedAt time.Time
}

type App struct {
    db *sql.DB
}

func NewApp(db *sql.DB) *App {
    return &App{db: db}
}

func (a *App) CreateUser(ctx context.Context, name, email string) (*User, error) {
    user := &User{Name: name, Email: email}
    
    err := a.db.QueryRowContext(ctx,
        `INSERT INTO users (name, email) 
         VALUES ($1, $2) 
         RETURNING id, created_at`,
        name, email,
    ).Scan(&user.ID, &user.CreatedAt)
    
    if err != nil {
        return nil, err
    }
    
    return user, nil
}

func (a *App) GetUser(ctx context.Context, id int) (*User, error) {
    var user User
    
    err := a.db.QueryRowContext(ctx,
        `SELECT id, name, email, created_at 
         FROM users WHERE id = $1`, id,
    ).Scan(&user.ID, &user.Name, &user.Email, &user.CreatedAt)
    
    if err == sql.ErrNoRows {
        return nil, nil
    }
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}

func main() {
    // Connect
    db, err := sql.Open("postgres",
        "postgres://postgres:secret@localhost/mydb?sslmode=disable")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()
    
    // Configure pool
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(5)
    
    // Verify connection
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    if err := db.PingContext(ctx); err != nil {
        log.Fatal(err)
    }
    
    // Use app
    app := NewApp(db)
    
    user, err := app.CreateUser(ctx, "John", "john@example.com")
    if err != nil {
        log.Fatal(err)
    }
    
    log.Printf("Created user: %+v", user)
}
```

## Comparison with Node.js

| Node.js (pg/mysql2) | Go database/sql |
|---------------------|-----------------|
| `pool.query()` | `db.QueryContext()` |
| `pool.query()` with single row | `db.QueryRowContext()` |
| `pool.execute()` | `db.ExecContext()` |
| Result object | `rows.Scan()` into variables |
| Transaction via callback | `db.BeginTx()` / `tx.Commit()` |
| Connection pooling automatic | Pool configured via `SetMax*` |

---
[← Previous: File I/O & OS Operations](18-file-io-os.md) | **Next**: [Project Architecture →](20-project-architecture.md)
