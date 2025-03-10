# Go Cheat Sheet #16: HTTP & Web Servers

## net/http Package

Go's standard library includes a production-ready HTTP server. No framework required.

```go
import "net/http"

// Simple server
func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello, World!")
    })
    
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## Handlers

### Handler Interface
```go
// Handler interface
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}

// Any type implementing ServeHTTP is a Handler
type MyHandler struct{}

func (h *MyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello from MyHandler"))
}

func main() {
    http.Handle("/", &MyHandler{})
    http.ListenAndServe(":8080", nil)
}
```

### HandlerFunc
```go
// HandlerFunc is a convenience type
type HandlerFunc func(ResponseWriter, *Request)

// Use regular functions as handlers
func helloHandler(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello!"))
}

http.HandleFunc("/hello", helloHandler)

// Or convert explicitly
http.Handle("/hello", http.HandlerFunc(helloHandler))
```

## Request Object

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // Method
    method := r.Method  // "GET", "POST", etc.
    
    // URL and path
    path := r.URL.Path        // "/users/123"
    rawQuery := r.URL.RawQuery  // "sort=name&page=1"
    
    // Query parameters
    page := r.URL.Query().Get("page")  // "1"
    
    // Headers
    contentType := r.Header.Get("Content-Type")
    auth := r.Header.Get("Authorization")
    
    // Body
    body, err := io.ReadAll(r.Body)
    defer r.Body.Close()
    
    // Context (for cancellation, values)
    ctx := r.Context()
    
    // Form data (must call ParseForm first)
    r.ParseForm()
    username := r.FormValue("username")
    
    // Multipart form (file uploads)
    r.ParseMultipartForm(10 << 20)  // 10 MB max
    file, header, err := r.FormFile("upload")
    
    // Remote address
    ip := r.RemoteAddr
    
    // Cookies
    cookie, err := r.Cookie("session")
}
```

## Response Writer

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // Set headers (must be before Write or WriteHeader)
    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("X-Custom-Header", "value")
    w.Header().Add("Set-Cookie", "a=b")  // Add allows multiple values
    
    // Set status code
    w.WriteHeader(http.StatusCreated)  // 201
    
    // Write body
    w.Write([]byte(`{"message": "created"}`))
    
    // Or use fmt
    fmt.Fprintf(w, "Hello, %s!", name)
}

// Status codes
http.StatusOK                  // 200
http.StatusCreated             // 201
http.StatusNoContent           // 204
http.StatusBadRequest          // 400
http.StatusUnauthorized        // 401
http.StatusForbidden           // 403
http.StatusNotFound            // 404
http.StatusInternalServerError // 500
```

## Routing (Go 1.22+)

Go 1.22 added method and path parameter support to the default mux.

```go
mux := http.NewServeMux()

// Method-specific routing (Go 1.22+)
mux.HandleFunc("GET /users", listUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("GET /users/{id}", getUser)
mux.HandleFunc("PUT /users/{id}", updateUser)
mux.HandleFunc("DELETE /users/{id}", deleteUser)

// Path parameters (Go 1.22+)
func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")  // Extract {id} from path
    // ...
}

// Wildcards
mux.HandleFunc("/files/{path...}", serveFile)  // Matches /files/a/b/c

func serveFile(w http.ResponseWriter, r *http.Request) {
    path := r.PathValue("path")  // "a/b/c"
}

// Host-based routing
mux.HandleFunc("api.example.com/", apiHandler)
mux.HandleFunc("www.example.com/", webHandler)

http.ListenAndServe(":8080", mux)
```

## Middleware

```go
// Middleware is a function that wraps a handler
type Middleware func(http.Handler) http.Handler

// Logging middleware
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        // Call next handler
        next.ServeHTTP(w, r)
        
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

// Auth middleware
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        
        if !isValidToken(token) {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        
        // Add user to context
        ctx := context.WithValue(r.Context(), userKey, user)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Recovery middleware (catch panics)
func RecoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("panic: %v\n%s", err, debug.Stack())
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}

// CORS middleware
func CORSMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Access-Control-Allow-Origin", "*")
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
        
        if r.Method == "OPTIONS" {
            w.WriteHeader(http.StatusOK)
            return
        }
        
        next.ServeHTTP(w, r)
    })
}

// Chain middleware
func Chain(handler http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        handler = middlewares[i](handler)
    }
    return handler
}

// Usage
func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /api/users", getUsers)
    
    // Apply middleware chain
    handler := Chain(mux,
        RecoveryMiddleware,
        LoggingMiddleware,
        CORSMiddleware,
    )
    
    http.ListenAndServe(":8080", handler)
}
```

## JSON Handling

```go
import "encoding/json"

// Response struct
type User struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"created_at"`
}

// JSON response
func getUser(w http.ResponseWriter, r *http.Request) {
    user := User{
        ID:    1,
        Name:  "John",
        Email: "john@example.com",
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(user)
}

// JSON request
func createUser(w http.ResponseWriter, r *http.Request) {
    var input struct {
        Name  string `json:"name"`
        Email string `json:"email"`
    }
    
    // Decode request body
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }
    
    // Validate
    if input.Name == "" || input.Email == "" {
        http.Error(w, "Name and email required", http.StatusBadRequest)
        return
    }
    
    // Create user...
    
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(user)
}

// Helper function for JSON responses
func writeJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func writeError(w http.ResponseWriter, status int, message string) {
    writeJSON(w, status, map[string]string{"error": message})
}
```

## Server Configuration

```go
func main() {
    mux := http.NewServeMux()
    // ... register handlers
    
    // Configured server
    server := &http.Server{
        Addr:         ":8080",
        Handler:      mux,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
        MaxHeaderBytes: 1 << 20,  // 1 MB
    }
    
    log.Printf("Server starting on %s", server.Addr)
    log.Fatal(server.ListenAndServe())
}

// HTTPS
func main() {
    server := &http.Server{
        Addr:    ":443",
        Handler: mux,
    }
    
    log.Fatal(server.ListenAndServeTLS("cert.pem", "key.pem"))
}
```

## Graceful Shutdown

```go
func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/", homeHandler)
    
    server := &http.Server{
        Addr:    ":8080",
        Handler: mux,
    }
    
    // Channel to listen for shutdown signal
    shutdown := make(chan os.Signal, 1)
    signal.Notify(shutdown, os.Interrupt, syscall.SIGTERM)
    
    // Start server in goroutine
    go func() {
        log.Println("Server starting on :8080")
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("Server error: %v", err)
        }
    }()
    
    // Wait for shutdown signal
    <-shutdown
    log.Println("Shutting down...")
    
    // Create deadline for shutdown
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    // Shutdown gracefully
    if err := server.Shutdown(ctx); err != nil {
        log.Printf("Shutdown error: %v", err)
    }
    
    log.Println("Server stopped")
}
```

## HTTP Client

```go
// Simple GET
resp, err := http.Get("https://api.example.com/users")
if err != nil {
    log.Fatal(err)
}
defer resp.Body.Close()

body, _ := io.ReadAll(resp.Body)

// Simple POST
resp, err := http.Post(
    "https://api.example.com/users",
    "application/json",
    strings.NewReader(`{"name": "John"}`),
)

// Configured client
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}

// Custom request
req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
if err != nil {
    return err
}

req.Header.Set("Authorization", "Bearer "+token)
req.Header.Set("Accept", "application/json")

resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()

if resp.StatusCode != http.StatusOK {
    return fmt.Errorf("unexpected status: %d", resp.StatusCode)
}

var result Response
if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
    return err
}
```

## File Serving

```go
// Serve static files
mux.Handle("/static/", http.StripPrefix("/static/", 
    http.FileServer(http.Dir("./public"))))

// Serve single file
mux.HandleFunc("/robots.txt", func(w http.ResponseWriter, r *http.Request) {
    http.ServeFile(w, r, "robots.txt")
})

// Embedded files (Go 1.16+)
//go:embed static/*
var staticFiles embed.FS

mux.Handle("/static/", http.FileServer(http.FS(staticFiles)))
```

## Complete Server Example

```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

type App struct {
    router *http.ServeMux
    server *http.Server
}

func NewApp() *App {
    app := &App{
        router: http.NewServeMux(),
    }
    app.routes()
    return app
}

func (a *App) routes() {
    // Health check
    a.router.HandleFunc("GET /health", a.healthHandler)
    
    // API routes
    a.router.HandleFunc("GET /api/users", a.listUsers)
    a.router.HandleFunc("POST /api/users", a.createUser)
    a.router.HandleFunc("GET /api/users/{id}", a.getUser)
}

func (a *App) healthHandler(w http.ResponseWriter, r *http.Request) {
    json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
}

func (a *App) listUsers(w http.ResponseWriter, r *http.Request) {
    // Implementation...
}

func (a *App) createUser(w http.ResponseWriter, r *http.Request) {
    // Implementation...
}

func (a *App) getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    // Implementation...
}

func (a *App) Start(addr string) error {
    // Apply middleware
    handler := Chain(a.router,
        RecoveryMiddleware,
        LoggingMiddleware,
    )
    
    a.server = &http.Server{
        Addr:         addr,
        Handler:      handler,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
    }
    
    return a.server.ListenAndServe()
}

func (a *App) Shutdown(ctx context.Context) error {
    return a.server.Shutdown(ctx)
}

func main() {
    app := NewApp()
    
    // Graceful shutdown
    shutdown := make(chan os.Signal, 1)
    signal.Notify(shutdown, os.Interrupt, syscall.SIGTERM)
    
    go func() {
        log.Println("Server starting on :8080")
        if err := app.Start(":8080"); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    <-shutdown
    
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := app.Shutdown(ctx); err != nil {
        log.Printf("Shutdown error: %v", err)
    }
    
    log.Println("Server stopped")
}
```

## Comparison with Express.js

| Express.js | Go net/http |
|------------|-------------|
| `app.get('/users', handler)` | `mux.HandleFunc("GET /users", handler)` |
| `req.params.id` | `r.PathValue("id")` |
| `req.query.page` | `r.URL.Query().Get("page")` |
| `req.body` | `json.NewDecoder(r.Body).Decode(&data)` |
| `res.json({})` | `json.NewEncoder(w).Encode(data)` |
| `res.status(201).json({})` | `w.WriteHeader(201); json.NewEncoder(w).Encode(data)` |
| `app.use(middleware)` | `Chain(handler, middleware)` |
| `express.static()` | `http.FileServer()` |

---
[← Previous: Testing](15-testing.md) | **Next**: [JSON & Data Encoding →](17-json-encoding.md)
