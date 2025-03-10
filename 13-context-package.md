# Go Cheat Sheet #13: Context Package (Deep Dive)

## What is Context?

The `context` package is essential for real Go applications. It provides:
- **Cancellation signals**: Stop work when no longer needed
- **Deadlines/Timeouts**: Automatically cancel after time limit
- **Request-scoped values**: Pass data through call chain

```go
import "context"

// Think of context as a way to manage the lifecycle of operations
// Similar to AbortController in JavaScript fetch API

// JavaScript:
const controller = new AbortController();
fetch(url, { signal: controller.signal });
controller.abort();  // Cancel the fetch

// Go:
ctx, cancel := context.WithCancel(context.Background())
go doWork(ctx)
cancel()  // Signal doWork to stop
```

## Creating Contexts

### context.Background() - The Root Context
```go
// Starting point for all contexts
// Use at program start, incoming requests, or tests
ctx := context.Background()

// Never nil, never cancelled, no values, no deadline
```

### context.TODO() - Placeholder Context
```go
// Use when you don't know which context to use yet
// Signals "I need to add proper context handling here"
ctx := context.TODO()

// Functionally same as Background(), but for documentation
```

## Context with Cancellation

### WithCancel - Manual Cancellation
```go
func main() {
    // Create cancellable context
    ctx, cancel := context.WithCancel(context.Background())
    
    // ALWAYS defer cancel to prevent resource leaks
    defer cancel()
    
    go worker(ctx, "worker-1")
    go worker(ctx, "worker-2")
    
    time.Sleep(3 * time.Second)
    
    // Cancel all workers
    cancel()
    
    time.Sleep(time.Second)  // Let workers clean up
}

func worker(ctx context.Context, name string) {
    for {
        select {
        case <-ctx.Done():
            // Context cancelled
            fmt.Printf("%s: stopping, reason: %v\n", name, ctx.Err())
            return
        default:
            fmt.Printf("%s: working...\n", name)
            time.Sleep(500 * time.Millisecond)
        }
    }
}
```

### WithTimeout - Auto-cancel after duration
```go
func main() {
    // Cancel automatically after 2 seconds
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()  // Still call cancel to release resources early
    
    result, err := fetchData(ctx)
    if err != nil {
        if err == context.DeadlineExceeded {
            fmt.Println("Request timed out")
        }
        return
    }
    fmt.Println(result)
}

func fetchData(ctx context.Context) (string, error) {
    // Simulate slow operation
    select {
    case <-time.After(5 * time.Second):
        return "data", nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}
```

### WithDeadline - Cancel at specific time
```go
func main() {
    // Cancel at specific time
    deadline := time.Now().Add(2 * time.Second)
    ctx, cancel := context.WithDeadline(context.Background(), deadline)
    defer cancel()
    
    // Check remaining time
    if d, ok := ctx.Deadline(); ok {
        fmt.Printf("Deadline: %v\n", d)
        fmt.Printf("Time remaining: %v\n", time.Until(d))
    }
    
    doWork(ctx)
}
```

## Context with Values

### Passing Request-Scoped Data
```go
// Define custom key type to avoid collisions
type contextKey string

const (
    userIDKey    contextKey = "userID"
    requestIDKey contextKey = "requestID"
)

func main() {
    // Add values to context
    ctx := context.Background()
    ctx = context.WithValue(ctx, userIDKey, "user-123")
    ctx = context.WithValue(ctx, requestIDKey, "req-456")
    
    handleRequest(ctx)
}

func handleRequest(ctx context.Context) {
    // Retrieve values (type assertion required)
    userID, ok := ctx.Value(userIDKey).(string)
    if !ok {
        fmt.Println("No user ID in context")
        return
    }
    
    requestID := ctx.Value(requestIDKey).(string)
    
    fmt.Printf("Processing request %s for user %s\n", requestID, userID)
}
```

### Best Practices for Context Values
```go
// ✅ DO: Use custom key types
type contextKey string
const userKey contextKey = "user"

// ❌ DON'T: Use built-in types as keys
ctx = context.WithValue(ctx, "user", user)  // Bad: string key

// ✅ DO: Store small, request-scoped data
ctx = context.WithValue(ctx, requestIDKey, "req-123")

// ❌ DON'T: Store function arguments in context
// Pass them explicitly instead

// ✅ DO: Create helper functions for type safety
func WithUser(ctx context.Context, user *User) context.Context {
    return context.WithValue(ctx, userKey, user)
}

func UserFromContext(ctx context.Context) (*User, bool) {
    user, ok := ctx.Value(userKey).(*User)
    return user, ok
}
```

## Context in HTTP Handlers

```go
import (
    "context"
    "net/http"
    "time"
)

func main() {
    http.HandleFunc("/api/data", handleData)
    http.ListenAndServe(":8080", nil)
}

func handleData(w http.ResponseWriter, r *http.Request) {
    // Request already has context attached!
    ctx := r.Context()
    
    // Add timeout for this specific handler
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    
    // Pass context to downstream operations
    data, err := fetchFromDB(ctx)
    if err != nil {
        if err == context.DeadlineExceeded {
            http.Error(w, "Request timeout", http.StatusGatewayTimeout)
            return
        }
        if err == context.Canceled {
            // Client disconnected
            return
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    w.Write([]byte(data))
}

func fetchFromDB(ctx context.Context) (string, error) {
    // Check if context already cancelled
    if ctx.Err() != nil {
        return "", ctx.Err()
    }
    
    // Simulate DB query with context
    select {
    case <-time.After(2 * time.Second):
        return "data from DB", nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}
```

## Context Propagation Chain

```go
// Context flows down through function calls
func handleRequest(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Add request ID
    ctx = context.WithValue(ctx, requestIDKey, generateID())
    
    // Add timeout for entire request
    ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
    defer cancel()
    
    // Context flows through all layers
    result, err := service.ProcessOrder(ctx, orderData)
    // ...
}

// Service layer
func (s *Service) ProcessOrder(ctx context.Context, data OrderData) (*Order, error) {
    // Check context at expensive operations
    if ctx.Err() != nil {
        return nil, ctx.Err()
    }
    
    // Pass context to repository
    user, err := s.userRepo.GetByID(ctx, data.UserID)
    if err != nil {
        return nil, err
    }
    
    // Pass context to external service
    inventory, err := s.inventoryClient.Check(ctx, data.Items)
    if err != nil {
        return nil, err
    }
    
    return s.orderRepo.Create(ctx, order)
}

// Repository layer
func (r *UserRepo) GetByID(ctx context.Context, id string) (*User, error) {
    // Use context with database query
    row := r.db.QueryRowContext(ctx, "SELECT * FROM users WHERE id = $1", id)
    // ...
}
```

## Practical Patterns

### Pattern 1: Graceful Shutdown
```go
func main() {
    // Create root context
    ctx, cancel := context.WithCancel(context.Background())
    
    // Start server
    server := &http.Server{Addr: ":8080"}
    
    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    // Wait for interrupt signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt, syscall.SIGTERM)
    <-quit
    
    // Cancel context to stop background jobs
    cancel()
    
    // Graceful shutdown with timeout
    shutdownCtx, shutdownCancel := context.WithTimeout(
        context.Background(), 
        10*time.Second,
    )
    defer shutdownCancel()
    
    if err := server.Shutdown(shutdownCtx); err != nil {
        log.Println("Shutdown error:", err)
    }
}
```

### Pattern 2: Concurrent Operations with Cancellation
```go
func fetchAllData(ctx context.Context, ids []string) ([]Data, error) {
    // Create child context for this operation
    ctx, cancel := context.WithCancel(ctx)
    defer cancel()  // Cancel remaining goroutines on first error
    
    results := make(chan Data, len(ids))
    errors := make(chan error, len(ids))
    
    for _, id := range ids {
        go func(id string) {
            data, err := fetchOne(ctx, id)
            if err != nil {
                errors <- err
                return
            }
            results <- data
        }(id)
    }
    
    var data []Data
    for i := 0; i < len(ids); i++ {
        select {
        case d := <-results:
            data = append(data, d)
        case err := <-errors:
            cancel()  // Cancel other goroutines
            return nil, err
        case <-ctx.Done():
            return nil, ctx.Err()
        }
    }
    
    return data, nil
}
```

### Pattern 3: Background Task with Periodic Work
```go
func startBackgroundWorker(ctx context.Context) {
    ticker := time.NewTicker(1 * time.Minute)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            log.Println("Background worker stopping")
            return
        case <-ticker.C:
            // Do periodic work
            if err := doPeriodicTask(ctx); err != nil {
                log.Println("Periodic task error:", err)
            }
        }
    }
}

func doPeriodicTask(ctx context.Context) error {
    // Create timeout for this specific task
    taskCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
    defer cancel()
    
    return processItems(taskCtx)
}
```

## Context Error Types

```go
func handleContextError(err error) {
    switch err {
    case context.Canceled:
        // Context was explicitly cancelled
        // Usually means: client disconnected, parent cancelled
        fmt.Println("Operation cancelled")
        
    case context.DeadlineExceeded:
        // Timeout or deadline passed
        fmt.Println("Operation timed out")
        
    default:
        // Other error
        fmt.Println("Error:", err)
    }
}

// Check context state
func checkContext(ctx context.Context) {
    // ctx.Done() returns a channel that's closed when context is done
    select {
    case <-ctx.Done():
        fmt.Println("Context done:", ctx.Err())
    default:
        fmt.Println("Context still active")
    }
    
    // ctx.Err() returns nil if context is not done
    if err := ctx.Err(); err != nil {
        fmt.Println("Context error:", err)
    }
}
```

## Common Mistakes

```go
// ❌ WRONG: Not passing context
func badHandler(w http.ResponseWriter, r *http.Request) {
    data := fetchData()  // No context, can't be cancelled!
}

// ✅ RIGHT: Pass context everywhere
func goodHandler(w http.ResponseWriter, r *http.Request) {
    data := fetchData(r.Context())
}

// ❌ WRONG: Not checking context in long operations
func badLoop(ctx context.Context) {
    for i := 0; i < 1000000; i++ {
        process(i)  // Never checks if cancelled
    }
}

// ✅ RIGHT: Periodically check context
func goodLoop(ctx context.Context) error {
    for i := 0; i < 1000000; i++ {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            process(i)
        }
    }
    return nil
}

// ❌ WRONG: Storing context in struct
type BadService struct {
    ctx context.Context  // Don't do this!
}

// ✅ RIGHT: Pass context per-method
type GoodService struct {
    db *sql.DB
}

func (s *GoodService) GetUser(ctx context.Context, id string) (*User, error) {
    return s.db.QueryRowContext(ctx, "SELECT...", id)
}

// ❌ WRONG: Not calling cancel
func bad() {
    ctx, _ := context.WithTimeout(context.Background(), time.Second)
    // Resource leak!
}

// ✅ RIGHT: Always defer cancel
func good() {
    ctx, cancel := context.WithTimeout(context.Background(), time.Second)
    defer cancel()  // Always!
}
```

## JS/TS Comparison

```javascript
// JavaScript: AbortController
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

try {
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeoutId);
    return await response.json();
} catch (err) {
    if (err.name === 'AbortError') {
        console.log('Request cancelled');
    }
    throw err;
}
```

```go
// Go: Context with timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
resp, err := http.DefaultClient.Do(req)
if err != nil {
    if err == context.DeadlineExceeded {
        fmt.Println("Request timed out")
    }
    return err
}
defer resp.Body.Close()
```

---
[← Previous: Goroutines & Concurrency](12-goroutines-concurrency.md) | **Next**: [Advanced Concurrency Patterns →](14-advanced-concurrency.md)
