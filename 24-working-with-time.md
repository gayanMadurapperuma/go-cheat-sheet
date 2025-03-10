# Go Cheat Sheet #24: Working with Time

## time Package Basics

```go
import "time"

func main() {
    // Current time
    now := time.Now()
    fmt.Println(now)  // 2024-01-15 10:30:00.123456789 -0500 EST
    
    // Components
    fmt.Println(now.Year())        // 2024
    fmt.Println(now.Month())       // January
    fmt.Println(now.Day())         // 15
    fmt.Println(now.Hour())        // 10
    fmt.Println(now.Minute())      // 30
    fmt.Println(now.Second())      // 0
    fmt.Println(now.Nanosecond())  // 123456789
    fmt.Println(now.Weekday())     // Monday
    fmt.Println(now.YearDay())     // 15 (day of year)
    
    // Unix timestamps
    fmt.Println(now.Unix())        // 1705329000 (seconds)
    fmt.Println(now.UnixMilli())   // 1705329000123 (milliseconds)
    fmt.Println(now.UnixNano())    // 1705329000123456789 (nanoseconds)
}
```

## Creating Time Values

```go
// Specific date and time
t := time.Date(2024, time.January, 15, 10, 30, 0, 0, time.UTC)
// time.Date(year, month, day, hour, min, sec, nsec, location)

// From Unix timestamp
t := time.Unix(1705329000, 0)          // From seconds
t := time.UnixMilli(1705329000123)     // From milliseconds

// Parse from string
t, err := time.Parse("2006-01-02", "2024-01-15")
t, err := time.Parse(time.RFC3339, "2024-01-15T10:30:00Z")

// Zero time
var t time.Time
fmt.Println(t.IsZero())  // true
```

## Time Formatting and Parsing

Go uses a reference time: `Mon Jan 2 15:04:05 MST 2006` (1/2 3:4:5 2006)

```go
now := time.Now()

// Format to string
fmt.Println(now.Format("2006-01-02"))           // 2024-01-15
fmt.Println(now.Format("02/01/2006"))           // 15/01/2024
fmt.Println(now.Format("January 2, 2006"))      // January 15, 2024
fmt.Println(now.Format("Mon, 02 Jan 2006"))     // Mon, 15 Jan 2024
fmt.Println(now.Format("15:04:05"))             // 10:30:00
fmt.Println(now.Format("3:04 PM"))              // 10:30 AM
fmt.Println(now.Format("2006-01-02T15:04:05Z07:00"))  // ISO 8601

// Predefined formats
fmt.Println(now.Format(time.RFC3339))      // 2024-01-15T10:30:00-05:00
fmt.Println(now.Format(time.RFC822))       // 15 Jan 24 10:30 EST
fmt.Println(now.Format(time.Kitchen))      // 10:30AM
fmt.Println(now.Format(time.DateOnly))     // 2024-01-15 (Go 1.20+)
fmt.Println(now.Format(time.TimeOnly))     // 10:30:00 (Go 1.20+)

// Parse from string
t, err := time.Parse("2006-01-02", "2024-01-15")
t, err := time.Parse("01/02/2006 3:04 PM", "01/15/2024 10:30 AM")
t, err := time.Parse(time.RFC3339, "2024-01-15T10:30:00Z")

// Parse in location
loc, _ := time.LoadLocation("America/New_York")
t, err := time.ParseInLocation("2006-01-02 15:04", "2024-01-15 10:30", loc)
```

### Format Reference

| Layout | Example | Description |
|--------|---------|-------------|
| `2006` | 2024 | 4-digit year |
| `06` | 24 | 2-digit year |
| `01` | 01 | 2-digit month |
| `1` | 1 | 1 or 2-digit month |
| `January` | January | Full month name |
| `Jan` | Jan | Abbreviated month |
| `02` | 02 | 2-digit day |
| `2` | 2 | 1 or 2-digit day |
| `Monday` | Monday | Full weekday |
| `Mon` | Mon | Abbreviated weekday |
| `15` | 15 | 24-hour hour |
| `03` | 03 | 12-hour hour (with leading zero) |
| `3` | 3 | 12-hour hour |
| `04` | 04 | Minutes |
| `05` | 05 | Seconds |
| `PM` | PM | AM/PM |
| `MST` | EST | Timezone abbreviation |
| `-07:00` | -05:00 | Timezone offset |
| `Z07:00` | Z or -05:00 | Z for UTC, offset otherwise |

## Duration

```go
// Create duration
d := 5 * time.Second
d := 2*time.Hour + 30*time.Minute
d := time.Duration(500) * time.Millisecond

// Parse duration string
d, err := time.ParseDuration("1h30m")
d, err := time.ParseDuration("2h45m30s")
d, err := time.ParseDuration("100ms")
d, err := time.ParseDuration("-1h")  // Negative duration

// Duration components
d := 2*time.Hour + 30*time.Minute + 45*time.Second
fmt.Println(d.Hours())        // 2.5125
fmt.Println(d.Minutes())      // 150.75
fmt.Println(d.Seconds())      // 9045
fmt.Println(d.Milliseconds()) // 9045000
fmt.Println(d.String())       // 2h30m45s

// Duration constants
time.Nanosecond   // 1
time.Microsecond  // 1000 nanoseconds
time.Millisecond  // 1000 microseconds
time.Second       // 1000 milliseconds
time.Minute       // 60 seconds
time.Hour         // 60 minutes
```

## Time Arithmetic

```go
now := time.Now()

// Add duration
future := now.Add(24 * time.Hour)
future := now.Add(2*time.Hour + 30*time.Minute)

// Add date components (handles month/year boundaries)
nextMonth := now.AddDate(0, 1, 0)   // Add 1 month
nextYear := now.AddDate(1, 0, 0)    // Add 1 year
lastWeek := now.AddDate(0, 0, -7)   // Subtract 7 days

// Difference between times
diff := future.Sub(now)  // Returns Duration
fmt.Println(diff.Hours())

// Since and Until (shortcuts)
elapsed := time.Since(start)    // time.Now().Sub(start)
remaining := time.Until(deadline) // deadline.Sub(time.Now())
```

## Time Comparison

```go
t1 := time.Now()
t2 := t1.Add(time.Hour)

// Comparison
fmt.Println(t1.Before(t2))  // true
fmt.Println(t1.After(t2))   // false
fmt.Println(t1.Equal(t2))   // false

// Compare (Go 1.20+)
// Returns -1, 0, or 1
cmp := t1.Compare(t2)  // -1 (t1 is before t2)

// Check if zero
var t time.Time
fmt.Println(t.IsZero())  // true
```

## Time Zones

```go
// Load location
nyc, err := time.LoadLocation("America/New_York")
tokyo, err := time.LoadLocation("Asia/Tokyo")
utc := time.UTC
local := time.Local

// Convert time zones
now := time.Now()  // Local time
utcTime := now.UTC()
nycTime := now.In(nyc)

// Create time in specific zone
t := time.Date(2024, 1, 15, 10, 30, 0, 0, nyc)

// Get zone info
name, offset := now.Zone()
fmt.Println(name, offset)  // EST -18000 (seconds)

// Fixed offset zone
est := time.FixedZone("EST", -5*60*60)
```

## Timers and Tickers

```go
// Timer: fires once after duration
timer := time.NewTimer(2 * time.Second)
<-timer.C  // Blocks until timer fires
fmt.Println("Timer fired!")

// Stop timer before it fires
timer := time.NewTimer(5 * time.Second)
go func() {
    <-timer.C
    fmt.Println("Timer fired!")
}()
timer.Stop()  // Cancel the timer

// Reset timer
timer.Reset(3 * time.Second)

// After: shorthand for timer channel
<-time.After(2 * time.Second)
fmt.Println("2 seconds passed")

// AfterFunc: run function after duration
time.AfterFunc(2*time.Second, func() {
    fmt.Println("Callback executed!")
})
```

```go
// Ticker: fires repeatedly
ticker := time.NewTicker(1 * time.Second)
defer ticker.Stop()

for i := 0; i < 5; i++ {
    <-ticker.C
    fmt.Println("Tick", i)
}

// Ticker in goroutine with stop
ticker := time.NewTicker(1 * time.Second)
done := make(chan bool)

go func() {
    for {
        select {
        case <-done:
            return
        case t := <-ticker.C:
            fmt.Println("Tick at", t)
        }
    }
}()

time.Sleep(5 * time.Second)
ticker.Stop()
done <- true
```

## Timeouts with Context

```go
// Timeout context
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case result := <-doWork(ctx):
    fmt.Println("Result:", result)
case <-ctx.Done():
    fmt.Println("Timeout:", ctx.Err())
}

// Deadline context
deadline := time.Now().Add(5 * time.Second)
ctx, cancel := context.WithDeadline(context.Background(), deadline)
defer cancel()
```

## Common Patterns

### Measure Execution Time

```go
func measureTime(name string) func() {
    start := time.Now()
    return func() {
        fmt.Printf("%s took %v\n", name, time.Since(start))
    }
}

func main() {
    defer measureTime("main")()
    
    // Your code here
    time.Sleep(100 * time.Millisecond)
}
// Output: main took 100.123ms
```

### Rate Limiting

```go
// Simple rate limiter: 1 request per second
limiter := time.Tick(time.Second)

for req := range requests {
    <-limiter  // Wait for next tick
    process(req)
}

// Burst rate limiter
type RateLimiter struct {
    ticker *time.Ticker
    tokens chan struct{}
}

func NewRateLimiter(rate time.Duration, burst int) *RateLimiter {
    rl := &RateLimiter{
        ticker: time.NewTicker(rate),
        tokens: make(chan struct{}, burst),
    }
    
    // Fill initial burst
    for i := 0; i < burst; i++ {
        rl.tokens <- struct{}{}
    }
    
    // Refill tokens
    go func() {
        for range rl.ticker.C {
            select {
            case rl.tokens <- struct{}{}:
            default:
            }
        }
    }()
    
    return rl
}

func (rl *RateLimiter) Wait() {
    <-rl.tokens
}
```

### Retry with Backoff

```go
func retryWithBackoff(fn func() error, maxRetries int) error {
    backoff := 100 * time.Millisecond
    maxBackoff := 10 * time.Second
    
    for i := 0; i < maxRetries; i++ {
        err := fn()
        if err == nil {
            return nil
        }
        
        if i == maxRetries-1 {
            return err
        }
        
        time.Sleep(backoff)
        backoff *= 2
        if backoff > maxBackoff {
            backoff = maxBackoff
        }
    }
    
    return nil
}
```

### Periodic Tasks

```go
func runPeriodically(ctx context.Context, interval time.Duration, fn func()) {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()
    
    // Run immediately
    fn()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            fn()
        }
    }
}

// Usage
ctx, cancel := context.WithCancel(context.Background())
go runPeriodically(ctx, 5*time.Minute, func() {
    fmt.Println("Running periodic task")
})

// Later...
cancel()  // Stop periodic task
```

### Schedule at Specific Time

```go
func scheduleAt(t time.Time, fn func()) {
    duration := time.Until(t)
    if duration < 0 {
        return  // Time already passed
    }
    
    time.AfterFunc(duration, fn)
}

// Schedule for next midnight
func nextMidnight() time.Time {
    now := time.Now()
    return time.Date(now.Year(), now.Month(), now.Day()+1, 0, 0, 0, 0, now.Location())
}

scheduleAt(nextMidnight(), func() {
    fmt.Println("It's midnight!")
})
```

## JSON Marshaling

```go
type Event struct {
    Name      string    `json:"name"`
    Timestamp time.Time `json:"timestamp"`  // RFC3339 by default
}

// Custom format
type CustomTime struct {
    time.Time
}

func (ct CustomTime) MarshalJSON() ([]byte, error) {
    return []byte(`"` + ct.Format("2006-01-02") + `"`), nil
}

func (ct *CustomTime) UnmarshalJSON(data []byte) error {
    s := strings.Trim(string(data), `"`)
    t, err := time.Parse("2006-01-02", s)
    if err != nil {
        return err
    }
    ct.Time = t
    return nil
}

type Event struct {
    Name string     `json:"name"`
    Date CustomTime `json:"date"`
}
```

## Comparison with JavaScript

| JavaScript | Go |
|------------|-----|
| `new Date()` | `time.Now()` |
| `Date.parse()` | `time.Parse()` |
| `date.toISOString()` | `t.Format(time.RFC3339)` |
| `date.getTime()` | `t.UnixMilli()` |
| `setTimeout()` | `time.AfterFunc()` |
| `setInterval()` | `time.NewTicker()` |
| `moment.js` | Built into stdlib |

---
[← Previous: Logging & Observability](23-logging-observability.md) | **Next**: [Generics →](25-generics.md)
