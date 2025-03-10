# Go Cheat Sheet #12: Goroutines & Concurrency

## Concurrency Model: CSP

Go uses **Communicating Sequential Processes (CSP)** model:
- Goroutines = lightweight threads
- Channels = communication between goroutines
- Motto: "Don't communicate by sharing memory; share memory by communicating"

```
JavaScript:              Go:
Event Loop + Callbacks   Goroutines + Channels
Promises/async-await     Goroutines + WaitGroup
Web Workers              Goroutines (much lighter)
```

## Goroutines

A goroutine is a lightweight thread managed by Go runtime (~2KB initial stack).

### Starting Goroutines
```go
// Just add 'go' before function call
func sayHello() {
    fmt.Println("Hello!")
}

go sayHello()  // Runs concurrently

// With anonymous function
go func() {
    fmt.Println("Hello from goroutine!")
}()

// With parameters
go func(msg string) {
    fmt.Println(msg)
}("Hello!")

// ⚠️ Main doesn't wait for goroutines!
func main() {
    go fmt.Println("This might not print")
}  // Program exits immediately
```

### Waiting for Goroutines
```go
import (
    "sync"
    "time"
)

// Method 1: time.Sleep (bad, don't use in production)
func main() {
    go doWork()
    time.Sleep(time.Second)  // Hope it's done...
}

// Method 2: sync.WaitGroup (good)
func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 3; i++ {
        wg.Add(1)  // Add before goroutine
        go func(n int) {
            defer wg.Done()  // Signal completion
            fmt.Println("Worker", n)
        }(i)
    }
    
    wg.Wait()  // Block until all done
    fmt.Println("All workers completed")
}

// Method 3: Channels (idiomatic)
func main() {
    done := make(chan bool)
    
    go func() {
        fmt.Println("Working...")
        done <- true  // Signal completion
    }()
    
    <-done  // Wait for signal
}
```

### Goroutine Gotchas

```go
// ⚠️ Loop variable capture problem
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // Probably prints: 3, 3, 3
    }()
}

// Fix 1: Pass as parameter
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)  // Prints: 0, 1, 2 (in some order)
    }(i)
}

// Fix 2: Shadow the variable (Go 1.22+ makes this automatic)
for i := 0; i < 3; i++ {
    i := i  // Create new variable
    go func() {
        fmt.Println(i)
    }()
}
```

## Channels

Channels are typed conduits for sending and receiving values.

### Creating Channels
```go
// Unbuffered channel
ch := make(chan int)

// Buffered channel (capacity 10)
ch := make(chan int, 10)

// Typed channels
stringCh := make(chan string)
structCh := make(chan MyStruct)
errorCh := make(chan error)
```

### Sending and Receiving
```go
ch := make(chan int)

// Send (blocks until received for unbuffered)
go func() {
    ch <- 42
}()

// Receive (blocks until value available)
value := <-ch
fmt.Println(value)  // 42

// Receive with ok (check if channel closed)
value, ok := <-ch
if !ok {
    fmt.Println("Channel closed")
}
```

### Channel Directions
```go
// Bidirectional (default)
ch := make(chan int)

// Send-only (in function signatures)
func send(ch chan<- int) {
    ch <- 42
    // <-ch  // Error! Can't receive
}

// Receive-only
func receive(ch <-chan int) {
    value := <-ch
    // ch <- 1  // Error! Can't send
}

// Converting direction
func process(in <-chan int, out chan<- int) {
    value := <-in
    out <- value * 2
}

bidirectional := make(chan int)
go process(bidirectional, bidirectional)  // Works!
```

### Buffered vs Unbuffered

```go
// Unbuffered: synchronous (sender blocks until receiver ready)
unbuffered := make(chan int)

go func() {
    unbuffered <- 1  // Blocks until main receives
    fmt.Println("Sent 1")
}()
<-unbuffered  // Unblocks sender

// Buffered: asynchronous (up to capacity)
buffered := make(chan int, 3)

buffered <- 1  // Doesn't block
buffered <- 2  // Doesn't block
buffered <- 3  // Doesn't block
// buffered <- 4  // Would block! Buffer full

fmt.Println(<-buffered)  // 1
fmt.Println(<-buffered)  // 2
```

### Closing Channels
```go
ch := make(chan int)

go func() {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)  // Signal no more values
}()

// Range over channel until closed
for value := range ch {
    fmt.Println(value)  // 0, 1, 2, 3, 4
}

// Check if closed
value, ok := <-ch
if !ok {
    fmt.Println("Channel closed")
}

// ⚠️ Closing rules
// - Only sender should close
// - Don't close receive-only channels
// - Sending to closed channel = panic
// - Receiving from closed channel = zero value, ok=false
```

## Select Statement

Select lets you wait on multiple channels.

```go
ch1 := make(chan string)
ch2 := make(chan string)

go func() {
    time.Sleep(100 * time.Millisecond)
    ch1 <- "from ch1"
}()

go func() {
    time.Sleep(200 * time.Millisecond)
    ch2 <- "from ch2"
}()

// Wait for first available
select {
case msg1 := <-ch1:
    fmt.Println(msg1)
case msg2 := <-ch2:
    fmt.Println(msg2)
}
// Prints: "from ch1" (whichever is first)

// With timeout
select {
case msg := <-ch1:
    fmt.Println(msg)
case <-time.After(50 * time.Millisecond):
    fmt.Println("Timeout!")
}

// Non-blocking check
select {
case msg := <-ch1:
    fmt.Println(msg)
default:
    fmt.Println("No message available")
}

// Loop with select
for {
    select {
    case msg := <-messages:
        fmt.Println(msg)
    case <-quit:
        fmt.Println("Quitting")
        return
    }
}
```

## Common Concurrency Patterns

### Worker Pool
```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
        time.Sleep(time.Second)  // Simulate work
        results <- job * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // Start 3 workers
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }
    
    // Send 5 jobs
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)  // No more jobs
    
    // Collect results
    for r := 1; r <= 5; r++ {
        fmt.Println(<-results)
    }
}
```

### Fan-Out, Fan-In
```go
// Fan-out: distribute work to multiple goroutines
func fanOut(input <-chan int, n int) []<-chan int {
    outputs := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        outputs[i] = worker(input)
    }
    return outputs
}

// Fan-in: combine multiple channels into one
func fanIn(channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    out := make(chan int)
    
    // For each input channel, start goroutine to copy to output
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                out <- v
            }
        }(ch)
    }
    
    // Close output when all inputs done
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

### Pipeline
```go
// Stage 1: Generate numbers
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

// Stage 2: Square numbers
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

// Usage: chain stages
func main() {
    ch := generate(1, 2, 3, 4, 5)
    out := square(ch)
    
    for result := range out {
        fmt.Println(result)  // 1, 4, 9, 16, 25
    }
}
```

### Context for Cancellation
```go
import "context"

func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("Worker cancelled")
            return
        default:
            fmt.Println("Working...")
            time.Sleep(500 * time.Millisecond)
        }
    }
}

func main() {
    // With cancel
    ctx, cancel := context.WithCancel(context.Background())
    go worker(ctx)
    
    time.Sleep(2 * time.Second)
    cancel()  // Signal worker to stop
    time.Sleep(time.Second)  // Let worker clean up
    
    // With timeout
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()
    go worker(ctx)
    
    time.Sleep(3 * time.Second)  // Worker stops after 2s
}
```

## Sync Package

### Mutex
```go
import "sync"

type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}

// RWMutex: multiple readers, single writer
type Cache struct {
    mu    sync.RWMutex
    items map[string]string
}

func (c *Cache) Get(key string) string {
    c.mu.RLock()  // Read lock (multiple allowed)
    defer c.mu.RUnlock()
    return c.items[key]
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock()  // Write lock (exclusive)
    defer c.mu.Unlock()
    c.items[key] = value
}
```

### Once
```go
var (
    instance *Database
    once     sync.Once
)

func GetDatabase() *Database {
    once.Do(func() {
        instance = &Database{}
        instance.Connect()
    })
    return instance  // Returns same instance always
}
```

### sync.Map
```go
// Thread-safe map
var cache sync.Map

// Store
cache.Store("key", "value")

// Load
value, ok := cache.Load("key")

// LoadOrStore
actual, loaded := cache.LoadOrStore("key", "default")

// Delete
cache.Delete("key")

// Range
cache.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true  // Continue iteration
})
```

## Comparison with JavaScript

| JavaScript | Go | Notes |
|------------|-----|-------|
| Single-threaded | Multi-threaded | True parallelism |
| Event loop | Goroutines | Different model |
| `Promise` | Channel | Communication |
| `async/await` | Goroutines + channels | Different syntax |
| `Promise.all()` | `sync.WaitGroup` | Wait for multiple |
| `Promise.race()` | `select` | First to complete |
| Web Workers | Goroutines | Workers are heavier |
| Mutex (Web Lock API) | `sync.Mutex` | Similar |

```javascript
// JavaScript
async function fetchAll(urls) {
    return Promise.all(urls.map(url => fetch(url)));
}
```

```go
// Go
func fetchAll(urls []string) []Response {
    var wg sync.WaitGroup
    responses := make([]Response, len(urls))
    
    for i, url := range urls {
        wg.Add(1)
        go func(i int, url string) {
            defer wg.Done()
            responses[i] = fetch(url)
        }(i, url)
    }
    
    wg.Wait()
    return responses
}
```

## Best Practices

```go
// 1. Always sync access to shared data
// Either: channels OR mutexes, not both usually

// 2. Pass channels as parameters with direction
func process(in <-chan int, out chan<- int)

// 3. Close channels from sender
close(ch)  // Only sender should close

// 4. Use buffered channels for known workloads
ch := make(chan int, numJobs)

// 5. Use context for cancellation
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

// 6. Prevent goroutine leaks
// Always ensure goroutines can exit

// 7. Use WaitGroup for fan-out
var wg sync.WaitGroup

// 8. Prefer channels for coordination
// Use mutexes for protecting shared state

// 9. Keep critical sections short
mu.Lock()
x := sharedVar  // Quick access
mu.Unlock()
process(x)  // Process outside lock
```

---
[← Previous: Error Handling](11-error-handling.md) | **Next**: [Context Package →](13-context-package.md)
