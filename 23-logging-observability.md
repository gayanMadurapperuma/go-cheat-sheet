# Go Cheat Sheet #23: Logging & Observability

## Why Logging Matters

Production Go applications need structured logging for:
- Debugging issues in production
- Monitoring application health
- Tracing requests across services
- Compliance and audit trails

## Standard Library: log Package

```go
import "log"

func main() {
    // Basic logging
    log.Println("Server starting...")
    log.Printf("Listening on port %d", 8080)
    
    // Fatal logs and exits (os.Exit(1))
    if err != nil {
        log.Fatal("Failed to start:", err)
    }
    
    // Panic logs and panics
    log.Panic("Something terrible happened")
    
    // Configure output
    log.SetOutput(os.Stdout)
    log.SetPrefix("[APP] ")
    log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
    // Output: [APP] 2024/01/15 10:30:00 main.go:15: message
}

// Custom logger
func main() {
    logger := log.New(os.Stdout, "[API] ", log.LstdFlags|log.Lshortfile)
    logger.Println("Request received")
    
    // Log to file
    file, _ := os.OpenFile("app.log", os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    defer file.Close()
    fileLogger := log.New(file, "", log.LstdFlags)
    fileLogger.Println("This goes to file")
}
```

## slog Package (Go 1.21+) - Structured Logging

The modern, recommended approach for Go logging.

```go
import "log/slog"

func main() {
    // Default text logger
    slog.Info("Server starting", "port", 8080)
    // Output: 2024/01/15 10:30:00 INFO Server starting port=8080
    
    // With more attributes
    slog.Info("User logged in",
        "user_id", 123,
        "email", "user@example.com",
        "ip", "192.168.1.1",
    )
    
    // Different log levels
    slog.Debug("Debug message")  // Hidden by default
    slog.Info("Info message")
    slog.Warn("Warning message")
    slog.Error("Error message", "err", err)
}
```

### JSON Handler (for production)

```go
import (
    "log/slog"
    "os"
)

func main() {
    // JSON output for production
    logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    }))
    
    slog.SetDefault(logger)
    
    slog.Info("Request processed",
        "method", "GET",
        "path", "/api/users",
        "status", 200,
        "duration_ms", 45,
    )
    // Output: {"time":"2024-01-15T10:30:00Z","level":"INFO","msg":"Request processed","method":"GET","path":"/api/users","status":200,"duration_ms":45}
}
```

### Custom Logger with Context

```go
import (
    "context"
    "log/slog"
)

// Create logger with default attributes
func NewLogger(service string) *slog.Logger {
    return slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    })).With(
        "service", service,
        "version", "1.0.0",
    )
}

// Add request context
func LoggerWithContext(ctx context.Context, logger *slog.Logger) *slog.Logger {
    requestID := ctx.Value("request_id")
    userID := ctx.Value("user_id")
    
    return logger.With(
        "request_id", requestID,
        "user_id", userID,
    )
}

// Usage
func handleRequest(ctx context.Context, logger *slog.Logger) {
    log := LoggerWithContext(ctx, logger)
    
    log.Info("Processing request")
    // All logs will include request_id and user_id
    
    log.Info("Request completed", "status", 200)
}
```

### Logger Groups

```go
// Group related attributes
slog.Info("User action",
    slog.Group("user",
        "id", 123,
        "email", "user@example.com",
    ),
    slog.Group("request",
        "method", "POST",
        "path", "/api/orders",
    ),
)
// JSON: {"user":{"id":123,"email":"..."},"request":{"method":"POST","path":"..."}}
```

### Custom Log Levels

```go
func main() {
    // Set minimum level
    opts := &slog.HandlerOptions{
        Level: slog.LevelDebug,  // Show debug logs
    }
    
    // Or use environment-based level
    var level slog.Level
    switch os.Getenv("LOG_LEVEL") {
    case "debug":
        level = slog.LevelDebug
    case "warn":
        level = slog.LevelWarn
    case "error":
        level = slog.LevelError
    default:
        level = slog.LevelInfo
    }
    
    opts.Level = level
    logger := slog.New(slog.NewJSONHandler(os.Stdout, opts))
    slog.SetDefault(logger)
}
```

## HTTP Request Logging Middleware

```go
import (
    "log/slog"
    "net/http"
    "time"
)

func LoggingMiddleware(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            
            // Wrap response writer to capture status code
            wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}
            
            // Process request
            next.ServeHTTP(wrapped, r)
            
            // Log after request completes
            logger.Info("HTTP request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", wrapped.statusCode,
                "duration_ms", time.Since(start).Milliseconds(),
                "remote_addr", r.RemoteAddr,
                "user_agent", r.UserAgent(),
            )
        })
    }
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

## Error Logging Best Practices

```go
// Include error details
func processOrder(ctx context.Context, orderID string) error {
    logger := slog.With("order_id", orderID)
    
    order, err := fetchOrder(ctx, orderID)
    if err != nil {
        logger.Error("Failed to fetch order",
            "err", err,
            "operation", "fetch_order",
        )
        return fmt.Errorf("fetch order %s: %w", orderID, err)
    }
    
    logger.Info("Order processed", "total", order.Total)
    return nil
}

// Structured error logging
type AppError struct {
    Code    string
    Message string
    Err     error
    Context map[string]any
}

func (e *AppError) LogValue() slog.Value {
    return slog.GroupValue(
        slog.String("code", e.Code),
        slog.String("message", e.Message),
        slog.Any("context", e.Context),
        slog.Any("cause", e.Err),
    )
}

// Usage
err := &AppError{
    Code:    "ORDER_NOT_FOUND",
    Message: "Order not found",
    Context: map[string]any{"order_id": "123"},
}
slog.Error("Operation failed", "error", err)
```

## Distributed Tracing

```go
import (
    "context"
    "github.com/google/uuid"
)

type contextKey string

const (
    RequestIDKey contextKey = "request_id"
    TraceIDKey   contextKey = "trace_id"
    SpanIDKey    contextKey = "span_id"
)

// Middleware to add trace context
func TracingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Get or create trace ID
        traceID := r.Header.Get("X-Trace-ID")
        if traceID == "" {
            traceID = uuid.New().String()
        }
        
        // Create span ID for this request
        spanID := uuid.New().String()[:8]
        
        // Add to context
        ctx := context.WithValue(r.Context(), TraceIDKey, traceID)
        ctx = context.WithValue(ctx, SpanIDKey, spanID)
        
        // Add to response headers
        w.Header().Set("X-Trace-ID", traceID)
        
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Logger with trace context
func LoggerFromContext(ctx context.Context) *slog.Logger {
    logger := slog.Default()
    
    if traceID := ctx.Value(TraceIDKey); traceID != nil {
        logger = logger.With("trace_id", traceID)
    }
    if spanID := ctx.Value(SpanIDKey); spanID != nil {
        logger = logger.With("span_id", spanID)
    }
    
    return logger
}
```

## Metrics with Prometheus

```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    // Counter: only increases
    requestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "path", "status"},
    )
    
    // Histogram: measures distributions
    requestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10},
        },
        []string{"method", "path"},
    )
    
    // Gauge: can go up or down
    activeConnections = prometheus.NewGauge(
        prometheus.GaugeOpts{
            Name: "active_connections",
            Help: "Number of active connections",
        },
    )
)

func init() {
    prometheus.MustRegister(requestsTotal)
    prometheus.MustRegister(requestDuration)
    prometheus.MustRegister(activeConnections)
}

// Metrics middleware
func MetricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}
        
        next.ServeHTTP(wrapped, r)
        
        duration := time.Since(start).Seconds()
        status := strconv.Itoa(wrapped.statusCode)
        
        requestsTotal.WithLabelValues(r.Method, r.URL.Path, status).Inc()
        requestDuration.WithLabelValues(r.Method, r.URL.Path).Observe(duration)
    })
}

func main() {
    // Expose metrics endpoint
    http.Handle("/metrics", promhttp.Handler())
    
    // Your app handlers with middleware
    http.Handle("/", MetricsMiddleware(yourHandler))
    
    http.ListenAndServe(":8080", nil)
}
```

## Health Checks

```go
type HealthChecker struct {
    db    *sql.DB
    redis *redis.Client
}

type HealthStatus struct {
    Status    string            `json:"status"`
    Checks    map[string]Check  `json:"checks"`
    Timestamp time.Time         `json:"timestamp"`
}

type Check struct {
    Status  string `json:"status"`
    Message string `json:"message,omitempty"`
}

func (h *HealthChecker) Handler(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
    defer cancel()
    
    status := HealthStatus{
        Status:    "healthy",
        Checks:    make(map[string]Check),
        Timestamp: time.Now(),
    }
    
    // Check database
    if err := h.db.PingContext(ctx); err != nil {
        status.Status = "unhealthy"
        status.Checks["database"] = Check{Status: "unhealthy", Message: err.Error()}
    } else {
        status.Checks["database"] = Check{Status: "healthy"}
    }
    
    // Check Redis
    if err := h.redis.Ping(ctx).Err(); err != nil {
        status.Status = "unhealthy"
        status.Checks["redis"] = Check{Status: "unhealthy", Message: err.Error()}
    } else {
        status.Checks["redis"] = Check{Status: "healthy"}
    }
    
    // Response
    w.Header().Set("Content-Type", "application/json")
    if status.Status != "healthy" {
        w.WriteHeader(http.StatusServiceUnavailable)
    }
    json.NewEncoder(w).Encode(status)
}

// Endpoints
// GET /health       - Full health check
// GET /health/live  - Liveness (is app running?)
// GET /health/ready - Readiness (can app serve traffic?)
```

## Log Aggregation Pattern

```go
// Structured log format for log aggregation (ELK, Datadog, etc.)
type LogEntry struct {
    Timestamp   time.Time         `json:"timestamp"`
    Level       string            `json:"level"`
    Message     string            `json:"message"`
    Service     string            `json:"service"`
    Version     string            `json:"version"`
    Environment string            `json:"environment"`
    TraceID     string            `json:"trace_id,omitempty"`
    SpanID      string            `json:"span_id,omitempty"`
    UserID      string            `json:"user_id,omitempty"`
    Error       *ErrorInfo        `json:"error,omitempty"`
    HTTP        *HTTPInfo         `json:"http,omitempty"`
    Extra       map[string]any    `json:"extra,omitempty"`
}

type ErrorInfo struct {
    Message    string `json:"message"`
    Type       string `json:"type"`
    StackTrace string `json:"stack_trace,omitempty"`
}

type HTTPInfo struct {
    Method     string `json:"method"`
    Path       string `json:"path"`
    StatusCode int    `json:"status_code"`
    Duration   int64  `json:"duration_ms"`
    UserAgent  string `json:"user_agent"`
    RemoteAddr string `json:"remote_addr"`
}
```

## Best Practices

```go
// 1. Use structured logging (slog)
slog.Info("event", "key1", value1, "key2", value2)

// 2. Include context in every log
logger := slog.With("request_id", requestID)

// 3. Log at appropriate levels
slog.Debug("Detailed info for debugging")
slog.Info("Normal operations")
slog.Warn("Something unexpected but handled")
slog.Error("Something failed", "err", err)

// 4. Don't log sensitive data
// BAD: slog.Info("User login", "password", password)
// GOOD: slog.Info("User login", "user_id", userID)

// 5. Use consistent field names
// Always: user_id, request_id, trace_id, duration_ms

// 6. Include error details
slog.Error("Operation failed",
    "err", err,
    "operation", "create_order",
    "order_id", orderID,
)

// 7. Sample high-volume logs
if rand.Float64() < 0.01 {  // 1% sampling
    slog.Debug("High volume event", ...)
}
```

---
[← Previous: CLI Applications](22-cli-applications.md) | **Next**: [Working with Time →](24-working-with-time.md)
