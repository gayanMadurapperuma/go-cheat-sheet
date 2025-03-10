# Go Cheat Sheet #21: Building REST APIs

## Complete REST API Example

This document shows how to build a production-ready REST API, bringing together all the concepts from previous cheat sheets.

## Project Structure

```
bookstore-api/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── config/
│   │   └── config.go
│   ├── model/
│   │   └── book.go
│   ├── repository/
│   │   ├── interfaces.go
│   │   └── book_postgres.go
│   ├── service/
│   │   └── book.go
│   ├── handler/
│   │   ├── book.go
│   │   └── response.go
│   └── middleware/
│       ├── logging.go
│       ├── recovery.go
│       └── cors.go
├── migrations/
│   ├── 001_create_books.up.sql
│   └── 001_create_books.down.sql
├── go.mod
├── Makefile
└── Dockerfile
```

## Model Layer

```go
// internal/model/book.go
package model

import (
    "errors"
    "time"
)

type Book struct {
    ID          int64     `json:"id"`
    Title       string    `json:"title"`
    Author      string    `json:"author"`
    ISBN        string    `json:"isbn"`
    PublishedAt time.Time `json:"published_at"`
    Price       float64   `json:"price"`
    CreatedAt   time.Time `json:"created_at"`
    UpdatedAt   time.Time `json:"updated_at"`
}

func (b *Book) Validate() error {
    if b.Title == "" {
        return errors.New("title is required")
    }
    if len(b.Title) > 255 {
        return errors.New("title too long")
    }
    if b.Author == "" {
        return errors.New("author is required")
    }
    if b.ISBN == "" {
        return errors.New("isbn is required")
    }
    if b.Price < 0 {
        return errors.New("price cannot be negative")
    }
    return nil
}

// Pagination helpers
type Pagination struct {
    Page     int `json:"page"`
    PageSize int `json:"page_size"`
    Total    int `json:"total"`
}

func (p *Pagination) Offset() int {
    return (p.Page - 1) * p.PageSize
}

func (p *Pagination) TotalPages() int {
    if p.Total == 0 {
        return 0
    }
    return (p.Total + p.PageSize - 1) / p.PageSize
}
```

## Repository Layer

```go
// internal/repository/interfaces.go
package repository

import (
    "context"
    "errors"
    
    "bookstore/internal/model"
)

var (
    ErrNotFound = errors.New("not found")
    ErrConflict = errors.New("conflict")
)

type BookRepository interface {
    GetByID(ctx context.Context, id int64) (*model.Book, error)
    GetByISBN(ctx context.Context, isbn string) (*model.Book, error)
    List(ctx context.Context, page, pageSize int) ([]*model.Book, int, error)
    Search(ctx context.Context, query string, page, pageSize int) ([]*model.Book, int, error)
    Create(ctx context.Context, book *model.Book) error
    Update(ctx context.Context, book *model.Book) error
    Delete(ctx context.Context, id int64) error
}
```

```go
// internal/repository/book_postgres.go
package repository

import (
    "context"
    "database/sql"
    "fmt"
    "strings"
    
    "bookstore/internal/model"
)

type postgresBookRepo struct {
    db *sql.DB
}

func NewPostgresBookRepository(db *sql.DB) BookRepository {
    return &postgresBookRepo{db: db}
}

func (r *postgresBookRepo) GetByID(ctx context.Context, id int64) (*model.Book, error) {
    var book model.Book
    err := r.db.QueryRowContext(ctx, `
        SELECT id, title, author, isbn, published_at, price, created_at, updated_at
        FROM books WHERE id = $1
    `, id).Scan(
        &book.ID, &book.Title, &book.Author, &book.ISBN,
        &book.PublishedAt, &book.Price, &book.CreatedAt, &book.UpdatedAt,
    )
    
    if err == sql.ErrNoRows {
        return nil, ErrNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("query book: %w", err)
    }
    return &book, nil
}

func (r *postgresBookRepo) List(ctx context.Context, page, pageSize int) ([]*model.Book, int, error) {
    offset := (page - 1) * pageSize
    
    // Get total count
    var total int
    err := r.db.QueryRowContext(ctx, "SELECT COUNT(*) FROM books").Scan(&total)
    if err != nil {
        return nil, 0, err
    }
    
    // Get books
    rows, err := r.db.QueryContext(ctx, `
        SELECT id, title, author, isbn, published_at, price, created_at, updated_at
        FROM books
        ORDER BY created_at DESC
        LIMIT $1 OFFSET $2
    `, pageSize, offset)
    if err != nil {
        return nil, 0, err
    }
    defer rows.Close()
    
    var books []*model.Book
    for rows.Next() {
        var b model.Book
        err := rows.Scan(
            &b.ID, &b.Title, &b.Author, &b.ISBN,
            &b.PublishedAt, &b.Price, &b.CreatedAt, &b.UpdatedAt,
        )
        if err != nil {
            return nil, 0, err
        }
        books = append(books, &b)
    }
    
    return books, total, rows.Err()
}

func (r *postgresBookRepo) Create(ctx context.Context, book *model.Book) error {
    err := r.db.QueryRowContext(ctx, `
        INSERT INTO books (title, author, isbn, published_at, price)
        VALUES ($1, $2, $3, $4, $5)
        RETURNING id, created_at, updated_at
    `, book.Title, book.Author, book.ISBN, book.PublishedAt, book.Price,
    ).Scan(&book.ID, &book.CreatedAt, &book.UpdatedAt)
    
    if err != nil {
        if strings.Contains(err.Error(), "unique") {
            return ErrConflict
        }
        return fmt.Errorf("insert book: %w", err)
    }
    return nil
}

func (r *postgresBookRepo) Update(ctx context.Context, book *model.Book) error {
    result, err := r.db.ExecContext(ctx, `
        UPDATE books 
        SET title = $1, author = $2, isbn = $3, published_at = $4, price = $5, updated_at = NOW()
        WHERE id = $6
    `, book.Title, book.Author, book.ISBN, book.PublishedAt, book.Price, book.ID)
    
    if err != nil {
        return fmt.Errorf("update book: %w", err)
    }
    
    rows, _ := result.RowsAffected()
    if rows == 0 {
        return ErrNotFound
    }
    return nil
}

func (r *postgresBookRepo) Delete(ctx context.Context, id int64) error {
    result, err := r.db.ExecContext(ctx, "DELETE FROM books WHERE id = $1", id)
    if err != nil {
        return fmt.Errorf("delete book: %w", err)
    }
    
    rows, _ := result.RowsAffected()
    if rows == 0 {
        return ErrNotFound
    }
    return nil
}
```

## Service Layer

```go
// internal/service/book.go
package service

import (
    "context"
    "fmt"
    "log/slog"
    
    "bookstore/internal/model"
    "bookstore/internal/repository"
)

type BookService struct {
    repo   repository.BookRepository
    logger *slog.Logger
}

func NewBookService(repo repository.BookRepository, logger *slog.Logger) *BookService {
    return &BookService{repo: repo, logger: logger}
}

func (s *BookService) GetBook(ctx context.Context, id int64) (*model.Book, error) {
    book, err := s.repo.GetByID(ctx, id)
    if err == repository.ErrNotFound {
        return nil, nil
    }
    if err != nil {
        return nil, fmt.Errorf("get book: %w", err)
    }
    return book, nil
}

func (s *BookService) ListBooks(ctx context.Context, page, pageSize int) ([]*model.Book, *model.Pagination, error) {
    // Validate pagination
    if page < 1 {
        page = 1
    }
    if pageSize < 1 || pageSize > 100 {
        pageSize = 20
    }
    
    books, total, err := s.repo.List(ctx, page, pageSize)
    if err != nil {
        return nil, nil, fmt.Errorf("list books: %w", err)
    }
    
    pagination := &model.Pagination{
        Page:     page,
        PageSize: pageSize,
        Total:    total,
    }
    
    return books, pagination, nil
}

func (s *BookService) CreateBook(ctx context.Context, book *model.Book) error {
    // Validate
    if err := book.Validate(); err != nil {
        return fmt.Errorf("validation failed: %w", err)
    }
    
    // Check for duplicate ISBN
    existing, err := s.repo.GetByISBN(ctx, book.ISBN)
    if err != nil && err != repository.ErrNotFound {
        return fmt.Errorf("check isbn: %w", err)
    }
    if existing != nil {
        return fmt.Errorf("book with ISBN %s already exists", book.ISBN)
    }
    
    // Create
    if err := s.repo.Create(ctx, book); err != nil {
        return fmt.Errorf("create book: %w", err)
    }
    
    s.logger.Info("book created", 
        slog.Int64("id", book.ID),
        slog.String("title", book.Title))
    
    return nil
}

func (s *BookService) UpdateBook(ctx context.Context, id int64, book *model.Book) error {
    // Check exists
    existing, err := s.repo.GetByID(ctx, id)
    if err == repository.ErrNotFound {
        return repository.ErrNotFound
    }
    if err != nil {
        return fmt.Errorf("get existing book: %w", err)
    }
    
    // Update fields
    book.ID = existing.ID
    book.CreatedAt = existing.CreatedAt
    
    // Validate
    if err := book.Validate(); err != nil {
        return fmt.Errorf("validation failed: %w", err)
    }
    
    // Save
    if err := s.repo.Update(ctx, book); err != nil {
        return fmt.Errorf("update book: %w", err)
    }
    
    s.logger.Info("book updated", slog.Int64("id", id))
    return nil
}

func (s *BookService) DeleteBook(ctx context.Context, id int64) error {
    if err := s.repo.Delete(ctx, id); err == repository.ErrNotFound {
        return repository.ErrNotFound
    } else if err != nil {
        return fmt.Errorf("delete book: %w", err)
    }
    
    s.logger.Info("book deleted", slog.Int64("id", id))
    return nil
}
```

## Handler Layer

```go
// internal/handler/response.go
package handler

import (
    "encoding/json"
    "net/http"
)

type Response struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   *APIError   `json:"error,omitempty"`
    Meta    interface{} `json:"meta,omitempty"`
}

type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

func respondJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(Response{
        Success: status < 400,
        Data:    data,
    })
}

func respondWithMeta(w http.ResponseWriter, status int, data, meta interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(Response{
        Success: true,
        Data:    data,
        Meta:    meta,
    })
}

func respondError(w http.ResponseWriter, status int, code, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(Response{
        Success: false,
        Error: &APIError{
            Code:    code,
            Message: message,
        },
    })
}
```

```go
// internal/handler/book.go
package handler

import (
    "encoding/json"
    "net/http"
    "strconv"
    "time"
    
    "bookstore/internal/model"
    "bookstore/internal/repository"
    "bookstore/internal/service"
)

type BookHandler struct {
    bookService *service.BookService
}

func NewBookHandler(bookService *service.BookService) *BookHandler {
    return &BookHandler{bookService: bookService}
}

func (h *BookHandler) RegisterRoutes(mux *http.ServeMux) {
    mux.HandleFunc("GET /api/v1/books", h.ListBooks)
    mux.HandleFunc("GET /api/v1/books/{id}", h.GetBook)
    mux.HandleFunc("POST /api/v1/books", h.CreateBook)
    mux.HandleFunc("PUT /api/v1/books/{id}", h.UpdateBook)
    mux.HandleFunc("DELETE /api/v1/books/{id}", h.DeleteBook)
}

func (h *BookHandler) ListBooks(w http.ResponseWriter, r *http.Request) {
    page, _ := strconv.Atoi(r.URL.Query().Get("page"))
    pageSize, _ := strconv.Atoi(r.URL.Query().Get("page_size"))
    
    books, pagination, err := h.bookService.ListBooks(r.Context(), page, pageSize)
    if err != nil {
        respondError(w, http.StatusInternalServerError, "INTERNAL_ERROR", "failed to list books")
        return
    }
    
    respondWithMeta(w, http.StatusOK, books, pagination)
}

func (h *BookHandler) GetBook(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
    if err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_ID", "invalid book ID")
        return
    }
    
    book, err := h.bookService.GetBook(r.Context(), id)
    if err != nil {
        respondError(w, http.StatusInternalServerError, "INTERNAL_ERROR", "failed to get book")
        return
    }
    if book == nil {
        respondError(w, http.StatusNotFound, "NOT_FOUND", "book not found")
        return
    }
    
    respondJSON(w, http.StatusOK, book)
}

type createBookRequest struct {
    Title       string  `json:"title"`
    Author      string  `json:"author"`
    ISBN        string  `json:"isbn"`
    PublishedAt string  `json:"published_at"`
    Price       float64 `json:"price"`
}

func (h *BookHandler) CreateBook(w http.ResponseWriter, r *http.Request) {
    var req createBookRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_JSON", "invalid request body")
        return
    }
    
    publishedAt, err := time.Parse("2006-01-02", req.PublishedAt)
    if err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_DATE", "invalid published_at format, use YYYY-MM-DD")
        return
    }
    
    book := &model.Book{
        Title:       req.Title,
        Author:      req.Author,
        ISBN:        req.ISBN,
        PublishedAt: publishedAt,
        Price:       req.Price,
    }
    
    if err := h.bookService.CreateBook(r.Context(), book); err != nil {
        respondError(w, http.StatusBadRequest, "CREATE_FAILED", err.Error())
        return
    }
    
    respondJSON(w, http.StatusCreated, book)
}

func (h *BookHandler) UpdateBook(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
    if err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_ID", "invalid book ID")
        return
    }
    
    var req createBookRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_JSON", "invalid request body")
        return
    }
    
    publishedAt, _ := time.Parse("2006-01-02", req.PublishedAt)
    
    book := &model.Book{
        Title:       req.Title,
        Author:      req.Author,
        ISBN:        req.ISBN,
        PublishedAt: publishedAt,
        Price:       req.Price,
    }
    
    if err := h.bookService.UpdateBook(r.Context(), id, book); err == repository.ErrNotFound {
        respondError(w, http.StatusNotFound, "NOT_FOUND", "book not found")
        return
    } else if err != nil {
        respondError(w, http.StatusBadRequest, "UPDATE_FAILED", err.Error())
        return
    }
    
    respondJSON(w, http.StatusOK, book)
}

func (h *BookHandler) DeleteBook(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
    if err != nil {
        respondError(w, http.StatusBadRequest, "INVALID_ID", "invalid book ID")
        return
    }
    
    if err := h.bookService.DeleteBook(r.Context(), id); err == repository.ErrNotFound {
        respondError(w, http.StatusNotFound, "NOT_FOUND", "book not found")
        return
    } else if err != nil {
        respondError(w, http.StatusInternalServerError, "DELETE_FAILED", "failed to delete book")
        return
    }
    
    w.WriteHeader(http.StatusNoContent)
}
```

## Main Entry Point

```go
// cmd/api/main.go
package main

import (
    "context"
    "database/sql"
    "fmt"
    "log"
    "log/slog"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
    
    _ "github.com/lib/pq"
    
    "bookstore/internal/config"
    "bookstore/internal/handler"
    "bookstore/internal/middleware"
    "bookstore/internal/repository"
    "bookstore/internal/service"
)

func main() {
    // Load config
    cfg := config.Load()
    
    // Setup logger
    logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    }))
    
    // Connect to database
    db, err := sql.Open("postgres", cfg.DatabaseURL)
    if err != nil {
        log.Fatal("open database:", err)
    }
    defer db.Close()
    
    db.SetMaxOpenConns(cfg.MaxOpenConns)
    db.SetMaxIdleConns(cfg.MaxIdleConns)
    db.SetConnMaxLifetime(cfg.ConnMaxLifetime)
    
    // Verify connection
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    if err := db.PingContext(ctx); err != nil {
        log.Fatal("ping database:", err)
    }
    
    // Initialize layers
    bookRepo := repository.NewPostgresBookRepository(db)
    bookService := service.NewBookService(bookRepo, logger)
    bookHandler := handler.NewBookHandler(bookService)
    
    // Setup routes
    mux := http.NewServeMux()
    
    // Health check
    mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"status":"ok"}`))
    })
    
    // Register API routes
    bookHandler.RegisterRoutes(mux)
    
    // Apply middleware
    var h http.Handler = mux
    h = middleware.CORS(h)
    h = middleware.Logging(logger, h)
    h = middleware.Recovery(logger, h)
    
    // Create server
    server := &http.Server{
        Addr:         fmt.Sprintf(":%d", cfg.Port),
        Handler:      h,
        ReadTimeout:  cfg.ReadTimeout,
        WriteTimeout: cfg.WriteTimeout,
        IdleTimeout:  cfg.IdleTimeout,
    }
    
    // Start server
    go func() {
        logger.Info("server starting", slog.Int("port", cfg.Port))
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal("server error:", err)
        }
    }()
    
    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt, syscall.SIGTERM)
    <-quit
    
    logger.Info("shutting down server")
    
    shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer shutdownCancel()
    
    if err := server.Shutdown(shutdownCtx); err != nil {
        logger.Error("shutdown error", slog.Any("error", err))
    }
    
    logger.Info("server stopped")
}
```

## API Examples

```bash
# List books with pagination
curl "http://localhost:8080/api/v1/books?page=1&page_size=10"

# Get single book
curl http://localhost:8080/api/v1/books/1

# Create book
curl -X POST http://localhost:8080/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Go Programming Language",
    "author": "Alan Donovan",
    "isbn": "978-0134190440",
    "published_at": "2015-10-26",
    "price": 49.99
  }'

# Update book
curl -X PUT http://localhost:8080/api/v1/books/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Go Programming Language",
    "author": "Alan Donovan & Brian Kernighan",
    "isbn": "978-0134190440",
    "published_at": "2015-10-26",
    "price": 44.99
  }'

# Delete book
curl -X DELETE http://localhost:8080/api/v1/books/1
```

## Response Examples

```json
// Success response
{
  "success": true,
  "data": {
    "id": 1,
    "title": "The Go Programming Language",
    "author": "Alan Donovan",
    "isbn": "978-0134190440",
    "published_at": "2015-10-26T00:00:00Z",
    "price": 49.99,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}

// List response with pagination
{
  "success": true,
  "data": [...],
  "meta": {
    "page": 1,
    "page_size": 10,
    "total": 45
  }
}

// Error response
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "book not found"
  }
}
```

---
[← Previous: Project Architecture](20-project-architecture.md) | **Next**: [CLI Applications →](22-cli-applications.md)
