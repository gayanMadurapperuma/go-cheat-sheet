# Go Cheat Sheet #26: Common Real-World Use Cases

## Where Go Excels

Go is the language of choice for:
- **Cloud Infrastructure**: Docker, Kubernetes, Terraform, Prometheus
- **Microservices**: High-throughput APIs with low latency
- **CLI Tools**: Single binary deployment, fast startup
- **Network Services**: Proxies, load balancers, gateways
- **Data Pipelines**: Stream processing, ETL jobs
- **DevOps Tools**: Automation, deployment, monitoring

## 1. Background Worker / Job Processor

Processing jobs from a queue (Redis, RabbitMQ, SQS):

```go
package main

import (
    "context"
    "encoding/json"
    "log/slog"
    "os"
    "os/signal"
    "sync"
    "syscall"
    "time"
)

type Job struct {
    ID      string          `json:"id"`
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"`
}

type Worker struct {
    id       int
    jobs     <-chan Job
    logger   *slog.Logger
    handlers map[string]func(context.Context, json.RawMessage) error
}

func (w *Worker) Start(ctx context.Context, wg *sync.WaitGroup) {
    defer wg.Done()
    
    w.logger.Info("Worker started", "worker_id", w.id)
    
    for {
        select {
        case <-ctx.Done():
            w.logger.Info("Worker stopping", "worker_id", w.id)
            return
        case job, ok := <-w.jobs:
            if !ok {
                return
            }
            w.processJob(ctx, job)
        }
    }
}

func (w *Worker) processJob(ctx context.Context, job Job) {
    start := time.Now()
    logger := w.logger.With("job_id", job.ID, "job_type", job.Type)
    
    handler, exists := w.handlers[job.Type]
    if !exists {
        logger.Error("Unknown job type")
        return
    }
    
    // Create timeout context for job
    jobCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
    defer cancel()
    
    if err := handler(jobCtx, job.Payload); err != nil {
        logger.Error("Job failed", "err", err, "duration_ms", time.Since(start).Milliseconds())
        // Here: implement retry logic, dead letter queue
        return
    }
    
    logger.Info("Job completed", "duration_ms", time.Since(start).Milliseconds())
}

type WorkerPool struct {
    jobs     chan Job
    workers  []*Worker
    wg       sync.WaitGroup
    handlers map[string]func(context.Context, json.RawMessage) error
    logger   *slog.Logger
}

func NewWorkerPool(numWorkers int, logger *slog.Logger) *WorkerPool {
    return &WorkerPool{
        jobs:     make(chan Job, 100),
        workers:  make([]*Worker, numWorkers),
        handlers: make(map[string]func(context.Context, json.RawMessage) error),
        logger:   logger,
    }
}

func (p *WorkerPool) RegisterHandler(jobType string, handler func(context.Context, json.RawMessage) error) {
    p.handlers[jobType] = handler
}

func (p *WorkerPool) Start(ctx context.Context) {
    for i := 0; i < len(p.workers); i++ {
        p.workers[i] = &Worker{
            id:       i,
            jobs:     p.jobs,
            logger:   p.logger,
            handlers: p.handlers,
        }
        p.wg.Add(1)
        go p.workers[i].Start(ctx, &p.wg)
    }
}

func (p *WorkerPool) Submit(job Job) {
    p.jobs <- job
}

func (p *WorkerPool) Shutdown() {
    close(p.jobs)
    p.wg.Wait()
}

// Example handlers
func sendEmailHandler(ctx context.Context, payload json.RawMessage) error {
    var data struct {
        To      string `json:"to"`
        Subject string `json:"subject"`
        Body    string `json:"body"`
    }
    if err := json.Unmarshal(payload, &data); err != nil {
        return err
    }
    // Send email logic
    return nil
}

func processImageHandler(ctx context.Context, payload json.RawMessage) error {
    var data struct {
        ImageURL string `json:"image_url"`
        Size     string `json:"size"`
    }
    if err := json.Unmarshal(payload, &data); err != nil {
        return err
    }
    // Image processing logic
    return nil
}

func main() {
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
    
    pool := NewWorkerPool(5, logger)
    pool.RegisterHandler("send_email", sendEmailHandler)
    pool.RegisterHandler("process_image", processImageHandler)
    
    ctx, cancel := context.WithCancel(context.Background())
    pool.Start(ctx)
    
    // Handle shutdown
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)
    <-sigCh
    
    logger.Info("Shutting down worker pool")
    cancel()
    pool.Shutdown()
    logger.Info("Worker pool stopped")
}
```

## 2. Real-Time Event Stream Processor

```go
package main

import (
    "context"
    "encoding/json"
    "log/slog"
    "time"
)

type Event struct {
    ID        string    `json:"id"`
    Type      string    `json:"type"`
    Timestamp time.Time `json:"timestamp"`
    Data      any       `json:"data"`
}

type EventProcessor struct {
    input    <-chan Event
    handlers map[string][]func(context.Context, Event) error
    logger   *slog.Logger
    metrics  *Metrics
}

type Metrics struct {
    processed int64
    failed    int64
}

func (p *EventProcessor) Subscribe(eventType string, handler func(context.Context, Event) error) {
    p.handlers[eventType] = append(p.handlers[eventType], handler)
}

func (p *EventProcessor) Start(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        case event, ok := <-p.input:
            if !ok {
                return
            }
            p.processEvent(ctx, event)
        }
    }
}

func (p *EventProcessor) processEvent(ctx context.Context, event Event) {
    handlers := p.handlers[event.Type]
    if len(handlers) == 0 {
        return
    }
    
    for _, handler := range handlers {
        if err := handler(ctx, event); err != nil {
            p.logger.Error("Handler failed",
                "event_id", event.ID,
                "event_type", event.Type,
                "err", err,
            )
            p.metrics.failed++
            continue
        }
    }
    p.metrics.processed++
}

// Fan-out pattern for parallel processing
func FanOut(ctx context.Context, input <-chan Event, numWorkers int) []<-chan Event {
    outputs := make([]<-chan Event, numWorkers)
    
    for i := 0; i < numWorkers; i++ {
        out := make(chan Event)
        outputs[i] = out
        
        go func(out chan<- Event) {
            defer close(out)
            for event := range input {
                select {
                case out <- event:
                case <-ctx.Done():
                    return
                }
            }
        }(out)
    }
    
    return outputs
}

// Pipeline stage
func Transform(ctx context.Context, input <-chan Event, fn func(Event) Event) <-chan Event {
    out := make(chan Event)
    
    go func() {
        defer close(out)
        for event := range input {
            select {
            case out <- fn(event):
            case <-ctx.Done():
                return
            }
        }
    }()
    
    return out
}

// Batch events for bulk processing
func Batch(ctx context.Context, input <-chan Event, size int, timeout time.Duration) <-chan []Event {
    out := make(chan []Event)
    
    go func() {
        defer close(out)
        
        batch := make([]Event, 0, size)
        timer := time.NewTimer(timeout)
        
        for {
            select {
            case event, ok := <-input:
                if !ok {
                    if len(batch) > 0 {
                        out <- batch
                    }
                    return
                }
                batch = append(batch, event)
                if len(batch) >= size {
                    out <- batch
                    batch = make([]Event, 0, size)
                    timer.Reset(timeout)
                }
            case <-timer.C:
                if len(batch) > 0 {
                    out <- batch
                    batch = make([]Event, 0, size)
                }
                timer.Reset(timeout)
            case <-ctx.Done():
                return
            }
        }
    }()
    
    return out
}
```

## 3. Scheduled Task Runner (Cron-like)

```go
package main

import (
    "context"
    "log/slog"
    "sync"
    "time"
)

type ScheduledTask struct {
    Name     string
    Schedule time.Duration
    Handler  func(context.Context) error
    LastRun  time.Time
}

type Scheduler struct {
    tasks  []*ScheduledTask
    logger *slog.Logger
    mu     sync.RWMutex
}

func NewScheduler(logger *slog.Logger) *Scheduler {
    return &Scheduler{
        tasks:  make([]*ScheduledTask, 0),
        logger: logger,
    }
}

func (s *Scheduler) AddTask(name string, schedule time.Duration, handler func(context.Context) error) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    s.tasks = append(s.tasks, &ScheduledTask{
        Name:     name,
        Schedule: schedule,
        Handler:  handler,
    })
}

func (s *Scheduler) Start(ctx context.Context) {
    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            s.logger.Info("Scheduler stopping")
            return
        case <-ticker.C:
            s.runDueTasks(ctx)
        }
    }
}

func (s *Scheduler) runDueTasks(ctx context.Context) {
    s.mu.RLock()
    tasks := make([]*ScheduledTask, len(s.tasks))
    copy(tasks, s.tasks)
    s.mu.RUnlock()
    
    now := time.Now()
    
    for _, task := range tasks {
        if now.Sub(task.LastRun) >= task.Schedule {
            go s.runTask(ctx, task)
        }
    }
}

func (s *Scheduler) runTask(ctx context.Context, task *ScheduledTask) {
    start := time.Now()
    logger := s.logger.With("task", task.Name)
    
    // Create timeout context
    taskCtx, cancel := context.WithTimeout(ctx, task.Schedule/2)
    defer cancel()
    
    logger.Info("Task starting")
    
    if err := task.Handler(taskCtx); err != nil {
        logger.Error("Task failed", "err", err, "duration_ms", time.Since(start).Milliseconds())
        return
    }
    
    task.LastRun = time.Now()
    logger.Info("Task completed", "duration_ms", time.Since(start).Milliseconds())
}

// Usage
func main() {
    logger := slog.Default()
    scheduler := NewScheduler(logger)
    
    // Run every 5 minutes
    scheduler.AddTask("cleanup-temp-files", 5*time.Minute, func(ctx context.Context) error {
        // Cleanup logic
        return nil
    })
    
    // Run every hour
    scheduler.AddTask("sync-external-data", time.Hour, func(ctx context.Context) error {
        // Sync logic
        return nil
    })
    
    // Run daily
    scheduler.AddTask("generate-reports", 24*time.Hour, func(ctx context.Context) error {
        // Report generation
        return nil
    })
    
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    scheduler.Start(ctx)
}
```

## 4. TCP Server

```go
package main

import (
    "bufio"
    "context"
    "fmt"
    "log/slog"
    "net"
    "sync"
)

type TCPServer struct {
    listener net.Listener
    logger   *slog.Logger
    handler  func(net.Conn)
    wg       sync.WaitGroup
}

func NewTCPServer(addr string, logger *slog.Logger) (*TCPServer, error) {
    listener, err := net.Listen("tcp", addr)
    if err != nil {
        return nil, err
    }
    
    return &TCPServer{
        listener: listener,
        logger:   logger,
    }, nil
}

func (s *TCPServer) SetHandler(handler func(net.Conn)) {
    s.handler = handler
}

func (s *TCPServer) Start(ctx context.Context) error {
    s.logger.Info("TCP server starting", "addr", s.listener.Addr())
    
    go func() {
        <-ctx.Done()
        s.listener.Close()
    }()
    
    for {
        conn, err := s.listener.Accept()
        if err != nil {
            select {
            case <-ctx.Done():
                return nil
            default:
                s.logger.Error("Accept error", "err", err)
                continue
            }
        }
        
        s.wg.Add(1)
        go func() {
            defer s.wg.Done()
            defer conn.Close()
            s.handler(conn)
        }()
    }
}

func (s *TCPServer) Shutdown() {
    s.listener.Close()
    s.wg.Wait()
}

// Echo server handler
func echoHandler(conn net.Conn) {
    scanner := bufio.NewScanner(conn)
    for scanner.Scan() {
        text := scanner.Text()
        fmt.Fprintf(conn, "Echo: %s\n", text)
    }
}

// Simple protocol handler
func protocolHandler(conn net.Conn) {
    reader := bufio.NewReader(conn)
    
    for {
        // Read command
        line, err := reader.ReadString('\n')
        if err != nil {
            return
        }
        
        // Parse and handle command
        switch line[:len(line)-1] {
        case "PING":
            conn.Write([]byte("PONG\n"))
        case "TIME":
            conn.Write([]byte(time.Now().Format(time.RFC3339) + "\n"))
        case "QUIT":
            conn.Write([]byte("BYE\n"))
            return
        default:
            conn.Write([]byte("UNKNOWN COMMAND\n"))
        }
    }
}
```

## 5. Reverse Proxy / API Gateway

```go
package main

import (
    "log/slog"
    "net/http"
    "net/http/httputil"
    "net/url"
    "strings"
    "time"
)

type ProxyConfig struct {
    Routes map[string]string  // path prefix -> backend URL
}

type Gateway struct {
    config  ProxyConfig
    proxies map[string]*httputil.ReverseProxy
    logger  *slog.Logger
}

func NewGateway(config ProxyConfig, logger *slog.Logger) *Gateway {
    g := &Gateway{
        config:  config,
        proxies: make(map[string]*httputil.ReverseProxy),
        logger:  logger,
    }
    
    for prefix, backend := range config.Routes {
        target, _ := url.Parse(backend)
        proxy := httputil.NewSingleHostReverseProxy(target)
        
        // Customize proxy behavior
        proxy.ModifyResponse = func(resp *http.Response) error {
            resp.Header.Set("X-Proxy", "my-gateway")
            return nil
        }
        
        proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, err error) {
            logger.Error("Proxy error", "err", err, "path", r.URL.Path)
            http.Error(w, "Bad Gateway", http.StatusBadGateway)
        }
        
        g.proxies[prefix] = proxy
    }
    
    return g
}

func (g *Gateway) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    
    // Find matching route
    for prefix, proxy := range g.proxies {
        if strings.HasPrefix(r.URL.Path, prefix) {
            // Strip prefix before forwarding
            r.URL.Path = strings.TrimPrefix(r.URL.Path, prefix)
            if r.URL.Path == "" {
                r.URL.Path = "/"
            }
            
            g.logger.Info("Proxying request",
                "path", r.URL.Path,
                "backend", prefix,
            )
            
            proxy.ServeHTTP(w, r)
            
            g.logger.Info("Request completed",
                "duration_ms", time.Since(start).Milliseconds(),
            )
            return
        }
    }
    
    http.NotFound(w, r)
}

func main() {
    logger := slog.Default()
    
    gateway := NewGateway(ProxyConfig{
        Routes: map[string]string{
            "/api/users":    "http://users-service:8080",
            "/api/orders":   "http://orders-service:8080",
            "/api/products": "http://products-service:8080",
        },
    }, logger)
    
    // Add middleware
    handler := rateLimitMiddleware(
        authMiddleware(
            loggingMiddleware(gateway),
        ),
    )
    
    http.ListenAndServe(":8080", handler)
}
```

## 6. File Watcher / Hot Reload

```go
package main

import (
    "context"
    "log/slog"
    "os"
    "path/filepath"
    "time"
)

type FileWatcher struct {
    paths    []string
    interval time.Duration
    onChange func(path string)
    logger   *slog.Logger
    mtimes   map[string]time.Time
}

func NewFileWatcher(interval time.Duration, onChange func(string), logger *slog.Logger) *FileWatcher {
    return &FileWatcher{
        interval: interval,
        onChange: onChange,
        logger:   logger,
        mtimes:   make(map[string]time.Time),
    }
}

func (w *FileWatcher) Watch(paths ...string) {
    w.paths = append(w.paths, paths...)
}

func (w *FileWatcher) Start(ctx context.Context) {
    // Initial scan
    w.scan(false)
    
    ticker := time.NewTicker(w.interval)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            w.scan(true)
        }
    }
}

func (w *FileWatcher) scan(notify bool) {
    for _, path := range w.paths {
        filepath.Walk(path, func(filePath string, info os.FileInfo, err error) error {
            if err != nil || info.IsDir() {
                return nil
            }
            
            mtime := info.ModTime()
            if lastMtime, exists := w.mtimes[filePath]; exists {
                if mtime.After(lastMtime) && notify {
                    w.logger.Info("File changed", "path", filePath)
                    w.onChange(filePath)
                }
            }
            w.mtimes[filePath] = mtime
            
            return nil
        })
    }
}

// Usage: Hot reload configuration
func main() {
    logger := slog.Default()
    
    watcher := NewFileWatcher(time.Second, func(path string) {
        logger.Info("Reloading configuration", "file", path)
        // Reload config logic
    }, logger)
    
    watcher.Watch("./config")
    
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    watcher.Start(ctx)
}
```

## 7. Webhook Handler

```go
package main

import (
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "encoding/json"
    "io"
    "net/http"
)

type WebhookHandler struct {
    secret   string
    handlers map[string]func(json.RawMessage) error
}

func NewWebhookHandler(secret string) *WebhookHandler {
    return &WebhookHandler{
        secret:   secret,
        handlers: make(map[string]func(json.RawMessage) error),
    }
}

func (h *WebhookHandler) On(eventType string, handler func(json.RawMessage) error) {
    h.handlers[eventType] = handler
}

func (h *WebhookHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    // Read body
    body, err := io.ReadAll(r.Body)
    if err != nil {
        http.Error(w, "Bad request", http.StatusBadRequest)
        return
    }
    
    // Verify signature
    signature := r.Header.Get("X-Webhook-Signature")
    if !h.verifySignature(body, signature) {
        http.Error(w, "Invalid signature", http.StatusUnauthorized)
        return
    }
    
    // Parse event
    var event struct {
        Type string          `json:"type"`
        Data json.RawMessage `json:"data"`
    }
    if err := json.Unmarshal(body, &event); err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }
    
    // Handle event
    handler, exists := h.handlers[event.Type]
    if !exists {
        w.WriteHeader(http.StatusOK)
        return
    }
    
    if err := handler(event.Data); err != nil {
        http.Error(w, "Processing failed", http.StatusInternalServerError)
        return
    }
    
    w.WriteHeader(http.StatusOK)
}

func (h *WebhookHandler) verifySignature(body []byte, signature string) bool {
    mac := hmac.New(sha256.New, []byte(h.secret))
    mac.Write(body)
    expected := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(expected), []byte(signature))
}

// Usage
func main() {
    handler := NewWebhookHandler("webhook-secret")
    
    handler.On("payment.completed", func(data json.RawMessage) error {
        var payment struct {
            ID     string  `json:"id"`
            Amount float64 `json:"amount"`
        }
        json.Unmarshal(data, &payment)
        // Process payment
        return nil
    })
    
    handler.On("user.created", func(data json.RawMessage) error {
        // Send welcome email
        return nil
    })
    
    http.Handle("/webhooks", handler)
    http.ListenAndServe(":8080", nil)
}
```

## Summary: When to Use Go

| Use Case | Why Go Excels |
|----------|---------------|
| **Microservices** | Fast startup, low memory, great concurrency |
| **CLI Tools** | Single binary, cross-compilation, fast execution |
| **API Servers** | High throughput, efficient goroutines |
| **Data Pipelines** | Channels for data flow, easy parallelism |
| **DevOps Tools** | Portable binaries, system access |
| **Network Services** | Excellent net package, low-level control |
| **Background Workers** | Goroutines, graceful shutdown patterns |

---
**Previous**: ← Generics | **Complete Series** 🎉
