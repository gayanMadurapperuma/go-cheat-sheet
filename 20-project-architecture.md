# Go Cheat Sheet #20: Project Architecture

## How Real Go Applications Are Structured

This document covers production patterns for structuring Go applications. These patterns are used by companies like Google, Uber, and in major open-source projects.

## Standard Project Layout

```
myapp/
├── cmd/                    # Entry points
│   ├── api/
│   │   └── main.go        # API server
│   ├── worker/
│   │   └── main.go        # Background worker
│   └── migrate/
│       └── main.go        # DB migrations CLI
├── internal/              # Private packages
│   ├── config/
│   ├── handler/
│   ├── service/
│   ├── repository/
│   └── model/
├── pkg/                   # Public/reusable packages
│   └── validator/
├── api/                   # API definitions (OpenAPI, protobuf)
├── migrations/            # Database migrations
├── scripts/               # Build/deploy scripts
├── Makefile
├── Dockerfile
├── go.mod
└── go.sum
```

## Layered Architecture

```
┌─────────────────────────────────────┐
│           HTTP Handlers             │  ← Accept requests, return responses
├─────────────────────────────────────┤
│            Services                 │  ← Business logic
├─────────────────────────────────────┤
│           Repositories              │  ← Data access
├─────────────────────────────────────┤
│            Database                 │
└─────────────────────────────────────┘
```

## Dependency Injection with App Struct

```go
// internal/app/app.go
package app

type App struct {
    Config     *Config
    DB         *sql.DB
    Logger     *slog.Logger
    
    // Repositories
    UserRepo   repository.UserRepository
    OrderRepo  repository.OrderRepository
    
    // Services
    UserService   *service.UserService
    OrderService  *service.OrderService
}

func New(cfg *Config) (*App, error) {
    // Initialize database
    db, err := sql.Open("postgres", cfg.DatabaseURL)
    if err != nil {
        return nil, fmt.Errorf("open database: %w", err)
    }
    
    // Initialize logger
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
    
    // Initialize repositories
    userRepo := repository.NewPostgresUserRepository(db)
    orderRepo := repository.NewPostgresOrderRepository(db)
    
    // Initialize services (inject dependencies)
    userService := service.NewUserService(userRepo, logger)
    orderService := service.NewOrderService(orderRepo, userRepo, logger)
    
    return &App{
        Config:       cfg,
        DB:           db,
        Logger:       logger,
        UserRepo:     userRepo,
        OrderRepo:    orderRepo,
        UserService:  userService,
        OrderService: orderService,
    }, nil
}

func (a *App) Close() error {
    return a.DB.Close()
}
```

## Configuration

```go
// internal/config/config.go
package config

import (
    "os"
    "strconv"
    "time"
)

type Config struct {
    // Server
    Port         int
    ReadTimeout  time.Duration
    WriteTimeout time.Duration
    
    // Database
    DatabaseURL     string
    MaxOpenConns    int
    MaxIdleConns    int
    ConnMaxLifetime time.Duration
    
    // External services
    RedisURL string
    
    // Feature flags
    EnableMetrics bool
}

func Load() (*Config, error) {
    return &Config{
        Port:            getEnvInt("PORT", 8080),
        ReadTimeout:     getEnvDuration("READ_TIMEOUT", 15*time.Second),
        WriteTimeout:    getEnvDuration("WRITE_TIMEOUT", 15*time.Second),
        DatabaseURL:     mustGetEnv("DATABASE_URL"),
        MaxOpenConns:    getEnvInt("DB_MAX_OPEN_CONNS", 25),
        MaxIdleConns:    getEnvInt("DB_MAX_IDLE_CONNS", 5),
        ConnMaxLifetime: getEnvDuration("DB_CONN_MAX_LIFETIME", 5*time.Minute),
        RedisURL:        os.Getenv("REDIS_URL"),
        EnableMetrics:   getEnvBool("ENABLE_METRICS", true),
    }, nil
}

func mustGetEnv(key string) string {
    val := os.Getenv(key)
    if val == "" {
        panic(fmt.Sprintf("required env var %s not set", key))
    }
    return val
}

func getEnvInt(key string, defaultVal int) int {
    if val := os.Getenv(key); val != "" {
        if i, err := strconv.Atoi(val); err == nil {
            return i
        }
    }
    return defaultVal
}

func getEnvDuration(key string, defaultVal time.Duration) time.Duration {
    if val := os.Getenv(key); val != "" {
        if d, err := time.ParseDuration(val); err == nil {
            return d
        }
    }
    return defaultVal
}

func getEnvBool(key string, defaultVal bool) bool {
    if val := os.Getenv(key); val != "" {
        return val == "true" || val == "1"
    }
    return defaultVal
}
```

## Models (Domain Entities)

```go
// internal/model/user.go
package model

import "time"

type User struct {
    ID        int64     `json:"id"`
    Email     string    `json:"email"`
    Name      string    `json:"name"`
    Role      UserRole  `json:"role"`
    CreatedAt time.Time `json:"created_at"`
    UpdatedAt time.Time `json:"updated_at"`
}

type UserRole string

const (
    RoleUser  UserRole = "user"
    RoleAdmin UserRole = "admin"
)

// Validate validates the user data
func (u *User) Validate() error {
    if u.Email == "" {
        return errors.New("email is required")
    }
    if u.Name == "" {
        return errors.New("name is required")
    }
    return nil
}
```

## Repository Layer

```go
// internal/repository/interfaces.go
package repository

import (
    "context"
    "myapp/internal/model"
)

// Interface defines the contract
type UserRepository interface {
    GetByID(ctx context.Context, id int64) (*model.User, error)
    GetByEmail(ctx context.Context, email string) (*model.User, error)
    List(ctx context.Context, limit, offset int) ([]*model.User, error)
    Create(ctx context.Context, user *model.User) error
    Update(ctx context.Context, user *model.User) error
    Delete(ctx context.Context, id int64) error
}

// Common errors
var (
    ErrNotFound = errors.New("not found")
    ErrConflict = errors.New("conflict")
)
```

```go
// internal/repository/user_postgres.go
package repository

import (
    "context"
    "database/sql"
    "myapp/internal/model"
)

type postgresUserRepo struct {
    db *sql.DB
}

func NewPostgresUserRepository(db *sql.DB) UserRepository {
    return &postgresUserRepo{db: db}
}

func (r *postgresUserRepo) GetByID(ctx context.Context, id int64) (*model.User, error) {
    var user model.User
    
    err := r.db.QueryRowContext(ctx, `
        SELECT id, email, name, role, created_at, updated_at
        FROM users WHERE id = $1
    `, id).Scan(
        &user.ID, &user.Email, &user.Name, 
        &user.Role, &user.CreatedAt, &user.UpdatedAt,
    )
    
    if err == sql.ErrNoRows {
        return nil, ErrNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("query user: %w", err)
    }
    
    return &user, nil
}

func (r *postgresUserRepo) Create(ctx context.Context, user *model.User) error {
    err := r.db.QueryRowContext(ctx, `
        INSERT INTO users (email, name, role)
        VALUES ($1, $2, $3)
        RETURNING id, created_at, updated_at
    `, user.Email, user.Name, user.Role).Scan(
        &user.ID, &user.CreatedAt, &user.UpdatedAt,
    )
    
    if err != nil {
        // Check for unique constraint violation
        if strings.Contains(err.Error(), "unique") {
            return ErrConflict
        }
        return fmt.Errorf("insert user: %w", err)
    }
    
    return nil
}
```

## Service Layer (Business Logic)

```go
// internal/service/user.go
package service

import (
    "context"
    "log/slog"
    "myapp/internal/model"
    "myapp/internal/repository"
)

type UserService struct {
    repo   repository.UserRepository
    logger *slog.Logger
}

func NewUserService(repo repository.UserRepository, logger *slog.Logger) *UserService {
    return &UserService{
        repo:   repo,
        logger: logger,
    }
}

// CreateUser creates a new user with business validation
func (s *UserService) CreateUser(ctx context.Context, email, name string) (*model.User, error) {
    // Check if user already exists
    existing, err := s.repo.GetByEmail(ctx, email)
    if err != nil && err != repository.ErrNotFound {
        return nil, fmt.Errorf("check existing user: %w", err)
    }
    if existing != nil {
        return nil, fmt.Errorf("user with email %s already exists", email)
    }
    
    // Create user
    user := &model.User{
        Email: email,
        Name:  name,
        Role:  model.RoleUser,
    }
    
    // Validate
    if err := user.Validate(); err != nil {
        return nil, fmt.Errorf("invalid user: %w", err)
    }
    
    // Save
    if err := s.repo.Create(ctx, user); err != nil {
        return nil, fmt.Errorf("create user: %w", err)
    }
    
    s.logger.Info("user created", 
        slog.Int64("user_id", user.ID),
        slog.String("email", email))
    
    return user, nil
}

func (s *UserService) GetUser(ctx context.Context, id int64) (*model.User, error) {
    user, err := s.repo.GetByID(ctx, id)
    if err == repository.ErrNotFound {
        return nil, nil  // Or return custom error
    }
    if err != nil {
        return nil, fmt.Errorf("get user: %w", err)
    }
    return user, nil
}
```

## HTTP Handler Layer

```go
// internal/handler/user.go
package handler

import (
    "encoding/json"
    "net/http"
    "strconv"
    
    "myapp/internal/service"
)

type UserHandler struct {
    userService *service.UserService
}

func NewUserHandler(userService *service.UserService) *UserHandler {
    return &UserHandler{userService: userService}
}

func (h *UserHandler) RegisterRoutes(mux *http.ServeMux) {
    mux.HandleFunc("GET /users/{id}", h.GetUser)
    mux.HandleFunc("POST /users", h.CreateUser)
}

func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
    if err != nil {
        respondError(w, http.StatusBadRequest, "invalid user ID")
        return
    }
    
    user, err := h.userService.GetUser(r.Context(), id)
    if err != nil {
        respondError(w, http.StatusInternalServerError, "internal error")
        return
    }
    if user == nil {
        respondError(w, http.StatusNotFound, "user not found")
        return
    }
    
    respondJSON(w, http.StatusOK, user)
}

type createUserRequest struct {
    Email string `json:"email"`
    Name  string `json:"name"`
}

func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
    var req createUserRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        respondError(w, http.StatusBadRequest, "invalid JSON")
        return
    }
    
    user, err := h.userService.CreateUser(r.Context(), req.Email, req.Name)
    if err != nil {
        // Map business errors to HTTP status codes
        respondError(w, http.StatusBadRequest, err.Error())
        return
    }
    
    respondJSON(w, http.StatusCreated, user)
}

// Response helpers
func respondJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func respondError(w http.ResponseWriter, status int, message string) {
    respondJSON(w, status, map[string]string{"error": message})
}
```

## Main Entry Point

```go
// cmd/api/main.go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
    
    "myapp/internal/app"
    "myapp/internal/config"
    "myapp/internal/handler"
)

func main() {
    // Load configuration
    cfg, err := config.Load()
    if err != nil {
        log.Fatal("load config:", err)
    }
    
    // Initialize application
    application, err := app.New(cfg)
    if err != nil {
        log.Fatal("init app:", err)
    }
    defer application.Close()
    
    // Setup HTTP routes
    mux := http.NewServeMux()
    
    // Health check
    mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("OK"))
    })
    
    // Register handlers
    userHandler := handler.NewUserHandler(application.UserService)
    userHandler.RegisterRoutes(mux)
    
    // Apply middleware
    var h http.Handler = mux
    h = loggingMiddleware(application.Logger, h)
    h = recoveryMiddleware(h)
    
    // Create server
    server := &http.Server{
        Addr:         fmt.Sprintf(":%d", cfg.Port),
        Handler:      h,
        ReadTimeout:  cfg.ReadTimeout,
        WriteTimeout: cfg.WriteTimeout,
    }
    
    // Start server
    go func() {
        application.Logger.Info("server starting", "port", cfg.Port)
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal("server error:", err)
        }
    }()
    
    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt, syscall.SIGTERM)
    <-quit
    
    application.Logger.Info("shutting down")
    
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := server.Shutdown(ctx); err != nil {
        log.Printf("shutdown error: %v", err)
    }
}
```

## Middleware

```go
// internal/middleware/logging.go
package middleware

func LoggingMiddleware(logger *slog.Logger, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        // Wrap response writer to capture status
        wrapped := &responseWriter{ResponseWriter: w, statusCode: http.StatusOK}
        
        next.ServeHTTP(wrapped, r)
        
        logger.Info("request",
            slog.String("method", r.Method),
            slog.String("path", r.URL.Path),
            slog.Int("status", wrapped.statusCode),
            slog.Duration("duration", time.Since(start)),
        )
    })
}

type responseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}
```

## Testing the Architecture

```go
// internal/service/user_test.go
package service_test

import (
    "context"
    "testing"
    
    "myapp/internal/model"
    "myapp/internal/service"
)

// Mock repository
type mockUserRepo struct {
    users map[int64]*model.User
}

func newMockUserRepo() *mockUserRepo {
    return &mockUserRepo{users: make(map[int64]*model.User)}
}

func (m *mockUserRepo) GetByID(ctx context.Context, id int64) (*model.User, error) {
    if user, ok := m.users[id]; ok {
        return user, nil
    }
    return nil, repository.ErrNotFound
}

func (m *mockUserRepo) GetByEmail(ctx context.Context, email string) (*model.User, error) {
    for _, user := range m.users {
        if user.Email == email {
            return user, nil
        }
    }
    return nil, repository.ErrNotFound
}

func (m *mockUserRepo) Create(ctx context.Context, user *model.User) error {
    user.ID = int64(len(m.users) + 1)
    m.users[user.ID] = user
    return nil
}

func TestUserService_CreateUser(t *testing.T) {
    repo := newMockUserRepo()
    logger := slog.New(slog.NewTextHandler(io.Discard, nil))
    svc := service.NewUserService(repo, logger)
    
    user, err := svc.CreateUser(context.Background(), "test@example.com", "Test User")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    
    if user.Email != "test@example.com" {
        t.Errorf("email = %s; want test@example.com", user.Email)
    }
    
    // Test duplicate
    _, err = svc.CreateUser(context.Background(), "test@example.com", "Another User")
    if err == nil {
        t.Error("expected error for duplicate email")
    }
}
```

## Makefile

```makefile
.PHONY: build run test lint migrate

build:
	go build -o bin/api ./cmd/api

run:
	go run ./cmd/api

test:
	go test -v -race ./...

lint:
	golangci-lint run

migrate-up:
	go run ./cmd/migrate up

migrate-down:
	go run ./cmd/migrate down

docker-build:
	docker build -t myapp .

docker-run:
	docker run -p 8080:8080 myapp
```

## Key Principles

1. **Dependency Injection**: Pass dependencies via constructors
2. **Interfaces for Abstraction**: Define interfaces where needed (repositories)
3. **Separation of Concerns**: Each layer has a specific responsibility
4. **Configuration from Environment**: 12-factor app style
5. **Graceful Shutdown**: Handle signals properly
6. **Context Propagation**: Pass context through all layers
7. **Error Wrapping**: Add context to errors with `%w`
8. **Structured Logging**: Use slog or similar

---
[← Previous: Database Access](19-database-access.md) | **Next**: [Building REST APIs →](21-building-rest-apis.md)
