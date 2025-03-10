# Go Cheat Sheet #14: Advanced Concurrency Patterns

## Beyond Basic Goroutines

This document covers production-ready concurrency patterns used in real Go applications. These patterns solve common problems: controlling concurrency, handling errors, managing resources, and building robust systems.

## Semaphore Pattern (Limit Concurrency)

Control how many goroutines run simultaneously.

```go
// Semaphore using buffered channel
type Semaphore chan struct{}

func NewSemaphore(max int) Semaphore {
    return make(Semaphore, max)
}

func (s Semaphore) Acquire() {
    s <- struct{}{}  // Block if full
}

func (s Semaphore) Release() {
    <-s  // Free a slot
}

// Usage: Limit to 10 concurrent operations
func processURLs(urls []string) {
    sem := NewSemaphore(10)
    var wg sync.WaitGroup
    
    for _, url := range urls {
        wg.Add(1)
        go func(url string) {
            defer wg.Done()
            
            sem.Acquire()  // Wait for slot
            defer sem.Release()  // Release when done
            
            fetch(url)
        }(url)
    }
    
    wg.Wait()
}

// Alternative: Using golang.org/x/sync/semaphore
import "golang.org/x/sync/semaphore"

func processWithSemaphore(ctx context.Context, items []Item) error {
    sem := semaphore.NewWeighted(10)  // Max 10 concurrent
    
    g, ctx := errgroup.WithContext(ctx)
    
    for _, item := range items {
        item := item  // Capture
        
        if err := sem.Acquire(ctx, 1); err != nil {
            return err
        }
        
        g.Go(func() error {
            defer sem.Release(1)
            return process(ctx, item)
        })
    }
    
    return g.Wait()
}
```

## Error Group Pattern

Handle errors from multiple goroutines elegantly.

```go
import "golang.org/x/sync/errgroup"

// Basic errgroup
func fetchAll(ctx context.Context, urls []string) ([]Response, error) {
    responses := make([]Response, len(urls))
    
    g, ctx := errgroup.WithContext(ctx)
    
    for i, url := range urls {
        i, url := i, url  // Capture loop variables
        
        g.Go(func() error {
            resp, err := fetch(ctx, url)
            if err != nil {
                return fmt.Errorf("fetch %s: %w", url, err)
            }
            responses[i] = resp
            return nil
        })
    }
    
    // Wait for all goroutines, return first error
    if err := g.Wait(); err != nil {
        return nil, err
    }
    
    return responses, nil
}

// errgroup with concurrency limit
func fetchAllLimited(ctx context.Context, urls []string) ([]Response, error) {
    responses := make([]Response, len(urls))
    
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(10)  // Max 10 concurrent goroutines
    
    for i, url := range urls {
        i, url := i, url
        
        g.Go(func() error {
            resp, err := fetch(ctx, url)
            if err != nil {
                return err
            }
            responses[i] = resp
            return nil
        })
    }
    
    return responses, g.Wait()
}
```

## Worker Pool with Error Handling

Production-ready worker pool.

```go
type Job struct {
    ID   int
    Data interface{}
}

type Result struct {
    JobID int
    Data  interface{}
    Err   error
}

func WorkerPool(ctx context.Context, numWorkers int, jobs <-chan Job) <-chan Result {
    results := make(chan Result)
    
    var wg sync.WaitGroup
    
    // Start workers
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            
            for {
                select {
                case <-ctx.Done():
                    return
                case job, ok := <-jobs:
                    if !ok {
                        return  // Jobs channel closed
                    }
                    
                    result := Result{JobID: job.ID}
                    data, err := processJob(ctx, job)
                    result.Data = data
                    result.Err = err
                    
                    select {
                    case results <- result:
                    case <-ctx.Done():
                        return
                    }
                }
            }
        }(i)
    }
    
    // Close results when all workers done
    go func() {
        wg.Wait()
        close(results)
    }()
    
    return results
}

// Usage
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    jobs := make(chan Job, 100)
    results := WorkerPool(ctx, 5, jobs)
    
    // Send jobs
    go func() {
        for i := 0; i < 50; i++ {
            jobs <- Job{ID: i, Data: fmt.Sprintf("task-%d", i)}
        }
        close(jobs)
    }()
    
    // Collect results
    for result := range results {
        if result.Err != nil {
            log.Printf("Job %d failed: %v", result.JobID, result.Err)
            continue
        }
        log.Printf("Job %d completed: %v", result.JobID, result.Data)
    }
}
```

## Pipeline Pattern (Advanced)

Build composable data processing pipelines.

```go
// Generic pipeline stage
type Stage[In, Out any] func(ctx context.Context, in <-chan In) <-chan Out

// Generator - start of pipeline
func Generator[T any](ctx context.Context, items ...T) <-chan T {
    out := make(chan T)
    go func() {
        defer close(out)
        for _, item := range items {
            select {
            case out <- item:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// Map - transform items
func Map[In, Out any](ctx context.Context, in <-chan In, fn func(In) Out) <-chan Out {
    out := make(chan Out)
    go func() {
        defer close(out)
        for item := range in {
            select {
            case out <- fn(item):
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// Filter - keep matching items
func Filter[T any](ctx context.Context, in <-chan T, predicate func(T) bool) <-chan T {
    out := make(chan T)
    go func() {
        defer close(out)
        for item := range in {
            if predicate(item) {
                select {
                case out <- item:
                case <-ctx.Done():
                    return
                }
            }
        }
    }()
    return out
}

// Batch - group items
func Batch[T any](ctx context.Context, in <-chan T, size int) <-chan []T {
    out := make(chan []T)
    go func() {
        defer close(out)
        batch := make([]T, 0, size)
        
        for item := range in {
            batch = append(batch, item)
            if len(batch) >= size {
                select {
                case out <- batch:
                    batch = make([]T, 0, size)
                case <-ctx.Done():
                    return
                }
            }
        }
        
        // Send remaining items
        if len(batch) > 0 {
            out <- batch
        }
    }()
    return out
}

// Usage: Composable pipeline
func processingPipeline(ctx context.Context) {
    // Generate -> Filter -> Map -> Batch
    numbers := Generator(ctx, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    evens := Filter(ctx, numbers, func(n int) bool { return n%2 == 0 })
    doubled := Map(ctx, evens, func(n int) int { return n * 2 })
    batches := Batch(ctx, doubled, 2)
    
    for batch := range batches {
        fmt.Println(batch)  // [4 8] [12 16] [20]
    }
}
```

## Fan-Out/Fan-In with Error Handling

```go
// Fan-out: distribute work to multiple workers
func FanOut[T, R any](
    ctx context.Context,
    input <-chan T,
    numWorkers int,
    worker func(context.Context, T) (R, error),
) <-chan Result[R] {
    outputs := make([]<-chan Result[R], numWorkers)
    
    for i := 0; i < numWorkers; i++ {
        outputs[i] = runWorker(ctx, input, worker)
    }
    
    return FanIn(ctx, outputs...)
}

type Result[T any] struct {
    Value T
    Err   error
}

func runWorker[T, R any](
    ctx context.Context,
    input <-chan T,
    fn func(context.Context, T) (R, error),
) <-chan Result[R] {
    out := make(chan Result[R])
    go func() {
        defer close(out)
        for item := range input {
            select {
            case <-ctx.Done():
                return
            default:
                result, err := fn(ctx, item)
                out <- Result[R]{Value: result, Err: err}
            }
        }
    }()
    return out
}

// Fan-in: merge multiple channels
func FanIn[T any](ctx context.Context, channels ...<-chan T) <-chan T {
    out := make(chan T)
    var wg sync.WaitGroup
    
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan T) {
            defer wg.Done()
            for item := range c {
                select {
                case out <- item:
                case <-ctx.Done():
                    return
                }
            }
        }(ch)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

## Rate Limiter Pattern

Control throughput of operations.

```go
import (
    "golang.org/x/time/rate"
    "time"
)

// Using rate.Limiter
func rateLimitedProcessor(ctx context.Context, items []Item) error {
    // 10 requests per second with burst of 20
    limiter := rate.NewLimiter(rate.Limit(10), 20)
    
    for _, item := range items {
        // Wait for permission
        if err := limiter.Wait(ctx); err != nil {
            return err
        }
        
        if err := process(item); err != nil {
            return err
        }
    }
    
    return nil
}

// Token bucket from scratch
type TokenBucket struct {
    tokens chan struct{}
    ticker *time.Ticker
}

func NewTokenBucket(rps int) *TokenBucket {
    tb := &TokenBucket{
        tokens: make(chan struct{}, rps),
        ticker: time.NewTicker(time.Second / time.Duration(rps)),
    }
    
    // Fill bucket initially
    for i := 0; i < rps; i++ {
        tb.tokens <- struct{}{}
    }
    
    // Refill tokens
    go func() {
        for range tb.ticker.C {
            select {
            case tb.tokens <- struct{}{}:
            default:  // Bucket full
            }
        }
    }()
    
    return tb
}

func (tb *TokenBucket) Take(ctx context.Context) error {
    select {
    case <-tb.tokens:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}

func (tb *TokenBucket) Stop() {
    tb.ticker.Stop()
}
```

## Circuit Breaker Pattern

Prevent cascading failures.

```go
type CircuitBreaker struct {
    mu sync.RWMutex
    
    failures     int
    successes    int
    lastFailure  time.Time
    state        State
    
    maxFailures  int
    resetTimeout time.Duration
}

type State int

const (
    StateClosed State = iota  // Normal operation
    StateOpen                  // Failing, reject requests
    StateHalfOpen             // Testing if recovered
)

func NewCircuitBreaker(maxFailures int, resetTimeout time.Duration) *CircuitBreaker {
    return &CircuitBreaker{
        maxFailures:  maxFailures,
        resetTimeout: resetTimeout,
        state:        StateClosed,
    }
}

func (cb *CircuitBreaker) Execute(fn func() error) error {
    if !cb.canExecute() {
        return errors.New("circuit breaker is open")
    }
    
    err := fn()
    
    cb.recordResult(err)
    
    return err
}

func (cb *CircuitBreaker) canExecute() bool {
    cb.mu.RLock()
    defer cb.mu.RUnlock()
    
    switch cb.state {
    case StateClosed:
        return true
    case StateOpen:
        // Check if timeout passed
        if time.Since(cb.lastFailure) > cb.resetTimeout {
            cb.mu.RUnlock()
            cb.mu.Lock()
            cb.state = StateHalfOpen
            cb.mu.Unlock()
            cb.mu.RLock()
            return true
        }
        return false
    case StateHalfOpen:
        return true
    }
    return false
}

func (cb *CircuitBreaker) recordResult(err error) {
    cb.mu.Lock()
    defer cb.mu.Unlock()
    
    if err != nil {
        cb.failures++
        cb.lastFailure = time.Now()
        cb.successes = 0
        
        if cb.failures >= cb.maxFailures {
            cb.state = StateOpen
        }
    } else {
        cb.successes++
        if cb.state == StateHalfOpen && cb.successes >= 3 {
            cb.state = StateClosed
            cb.failures = 0
        }
    }
}

// Usage
func main() {
    cb := NewCircuitBreaker(5, 30*time.Second)
    
    for i := 0; i < 100; i++ {
        err := cb.Execute(func() error {
            return callExternalService()
        })
        
        if err != nil {
            log.Println("Request failed:", err)
        }
    }
}
```

## Pub/Sub Pattern

Event-driven architecture.

```go
type PubSub[T any] struct {
    mu     sync.RWMutex
    subs   map[string][]chan T
    closed bool
}

func NewPubSub[T any]() *PubSub[T] {
    return &PubSub[T]{
        subs: make(map[string][]chan T),
    }
}

func (ps *PubSub[T]) Subscribe(topic string) <-chan T {
    ps.mu.Lock()
    defer ps.mu.Unlock()
    
    ch := make(chan T, 10)  // Buffered to prevent blocking
    ps.subs[topic] = append(ps.subs[topic], ch)
    
    return ch
}

func (ps *PubSub[T]) Publish(topic string, msg T) {
    ps.mu.RLock()
    defer ps.mu.RUnlock()
    
    if ps.closed {
        return
    }
    
    for _, ch := range ps.subs[topic] {
        select {
        case ch <- msg:
        default:
            // Subscriber too slow, drop message
        }
    }
}

func (ps *PubSub[T]) Close() {
    ps.mu.Lock()
    defer ps.mu.Unlock()
    
    ps.closed = true
    for _, subs := range ps.subs {
        for _, ch := range subs {
            close(ch)
        }
    }
}

// Usage
func main() {
    ps := NewPubSub[Event]()
    
    // Subscribe
    events := ps.Subscribe("user.created")
    
    go func() {
        for event := range events {
            fmt.Println("Received:", event)
        }
    }()
    
    // Publish
    ps.Publish("user.created", Event{Type: "user.created", Data: user})
}
```

## Graceful Shutdown Pattern

Clean shutdown of concurrent services.

```go
type Server struct {
    httpServer *http.Server
    db         *sql.DB
    workers    *WorkerPool
    
    shutdownCh chan struct{}
    doneCh     chan struct{}
}

func (s *Server) Start(ctx context.Context) error {
    s.shutdownCh = make(chan struct{})
    s.doneCh = make(chan struct{})
    
    // Start HTTP server
    go func() {
        if err := s.httpServer.ListenAndServe(); err != http.ErrServerClosed {
            log.Printf("HTTP server error: %v", err)
        }
    }()
    
    // Start background workers
    go s.workers.Start(ctx)
    
    // Wait for shutdown signal
    <-s.shutdownCh
    
    return s.shutdown()
}

func (s *Server) shutdown() error {
    defer close(s.doneCh)
    
    // Create shutdown context with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    var g errgroup.Group
    
    // Shutdown HTTP server
    g.Go(func() error {
        return s.httpServer.Shutdown(ctx)
    })
    
    // Shutdown workers
    g.Go(func() error {
        return s.workers.Shutdown(ctx)
    })
    
    // Wait for all shutdowns
    if err := g.Wait(); err != nil {
        return fmt.Errorf("shutdown error: %w", err)
    }
    
    // Close database last
    return s.db.Close()
}

func (s *Server) Stop() {
    close(s.shutdownCh)
    <-s.doneCh  // Wait for shutdown complete
}

// Main with signal handling
func main() {
    server := NewServer()
    
    // Handle shutdown signals
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)
    
    go func() {
        <-sigCh
        log.Println("Shutdown signal received")
        server.Stop()
    }()
    
    if err := server.Start(context.Background()); err != nil {
        log.Fatal(err)
    }
}
```

## Retry with Backoff

```go
type RetryConfig struct {
    MaxRetries  int
    InitialWait time.Duration
    MaxWait     time.Duration
    Multiplier  float64
}

func RetryWithBackoff[T any](
    ctx context.Context,
    config RetryConfig,
    fn func() (T, error),
) (T, error) {
    var result T
    var lastErr error
    
    wait := config.InitialWait
    
    for i := 0; i <= config.MaxRetries; i++ {
        result, lastErr = fn()
        if lastErr == nil {
            return result, nil
        }
        
        if i == config.MaxRetries {
            break
        }
        
        // Wait with jitter
        jitter := time.Duration(rand.Float64() * float64(wait) * 0.1)
        select {
        case <-time.After(wait + jitter):
        case <-ctx.Done():
            return result, ctx.Err()
        }
        
        // Increase wait time
        wait = time.Duration(float64(wait) * config.Multiplier)
        if wait > config.MaxWait {
            wait = config.MaxWait
        }
    }
    
    return result, fmt.Errorf("max retries exceeded: %w", lastErr)
}

// Usage
func fetchWithRetry(ctx context.Context, url string) ([]byte, error) {
    return RetryWithBackoff(ctx, RetryConfig{
        MaxRetries:  3,
        InitialWait: 100 * time.Millisecond,
        MaxWait:     5 * time.Second,
        Multiplier:  2.0,
    }, func() ([]byte, error) {
        return httpGet(ctx, url)
    })
}
```

## Best Practices Summary

```go
// 1. Always use context for cancellation
func process(ctx context.Context, data Data) error

// 2. Use errgroup for concurrent error handling
g, ctx := errgroup.WithContext(ctx)

// 3. Limit concurrency with semaphores or errgroup.SetLimit
g.SetLimit(10)

// 4. Prefer channels for coordination, mutexes for state
// Channels: signaling, data flow
// Mutexes: protecting shared state

// 5. Always handle channel closing
for item := range ch { }  // Range handles close
value, ok := <-ch         // Comma-ok checks close

// 6. Prevent goroutine leaks
// - Always have exit path via context or close
// - Don't start goroutines you can't stop

// 7. Use buffered channels for known workloads
ch := make(chan Job, numJobs)

// 8. Close channels from sender, not receiver
close(outputCh)  // Sender closes

// 9. Handle backpressure
select {
case ch <- item:
default:
    // Handle full channel
}

// 10. Test concurrent code with -race flag
// go test -race ./...
```

---
[← Previous: Context Package](13-context-package.md) | **Next**: [Testing →](15-testing.md)
