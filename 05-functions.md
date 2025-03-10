# Go Cheat Sheet #5: Functions

## Function Declaration

### Basic Function
```go
// Basic function
func greet() {
    fmt.Println("Hello!")
}

// Function with parameters
func greetPerson(name string) {
    fmt.Println("Hello,", name)
}

// Function with return value
func add(a int, b int) int {
    return a + b
}

// Shorthand for same-type parameters
func add(a, b int) int {
    return a + b
}

func fullName(first, middle, last string) string {
    return first + " " + middle + " " + last
}
```

### Multiple Return Values (Go's Superpower!)
```go
// Return multiple values
func divmod(a, b int) (int, int) {
    return a / b, a % b
}

quotient, remainder := divmod(10, 3)
fmt.Println(quotient, remainder)  // 3, 1

// Common pattern: return value + error
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    log.Fatal(err)
}
fmt.Println(result)  // 5

// Ignore unwanted return values with _
quotient, _ := divmod(10, 3)  // Ignore remainder
```

### Named Return Values
```go
// Named returns (act as variables)
func rectangle(width, height float64) (area, perimeter float64) {
    area = width * height
    perimeter = 2 * (width + height)
    return  // "Naked return" - returns named values
}

a, p := rectangle(5, 3)
fmt.Println(a, p)  // 15, 16

// Named returns are documented in godoc
// func Split(path string) (dir, file string)

// ⚠️ Naked returns can hurt readability in long functions
// Use explicit return in complex functions
func complex(x int) (result int) {
    if x < 0 {
        result = -1
        return  // OK: short function
    }
    // ... many lines of code ...
    return result  // Better: explicit in long functions
}
```

## Variadic Functions

```go
// Accept any number of arguments
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)         // 6
sum(1, 2, 3, 4, 5)   // 15
sum()                // 0

// Pass slice to variadic function
numbers := []int{1, 2, 3, 4, 5}
sum(numbers...)  // Use ... to spread slice

// Mixed parameters (variadic must be last)
func greetAll(greeting string, names ...string) {
    for _, name := range names {
        fmt.Println(greeting, name)
    }
}

greetAll("Hello", "Alice", "Bob", "Charlie")

// JS equivalent
// function sum(...nums) { return nums.reduce((a,b) => a+b, 0); }
// sum(...numbers)  // spread
```

## Anonymous Functions & Closures

### Anonymous Functions
```go
// Assign to variable
add := func(a, b int) int {
    return a + b
}
result := add(3, 4)  // 7

// Immediately invoked (IIFE)
func() {
    fmt.Println("Executed immediately!")
}()

// With arguments
result := func(x, y int) int {
    return x * y
}(3, 4)  // 12
```

### Closures
```go
// Closures capture surrounding variables
func counter() func() int {
    count := 0
    return func() int {
        count++  // Captures 'count' by reference
        return count
    }
}

c := counter()
fmt.Println(c())  // 1
fmt.Println(c())  // 2
fmt.Println(c())  // 3

// Each call creates new closure
c2 := counter()
fmt.Println(c2()) // 1 (independent counter)

// Closure factory
func multiplier(factor int) func(int) int {
    return func(x int) int {
        return x * factor
    }
}

double := multiplier(2)
triple := multiplier(3)
fmt.Println(double(5))  // 10
fmt.Println(triple(5))  // 15

// ⚠️ Closure gotcha in loops
funcs := make([]func(), 3)
for i := 0; i < 3; i++ {
    funcs[i] = func() {
        fmt.Println(i)  // Captures reference to i
    }
}
for _, f := range funcs {
    f()  // Prints: 3, 3, 3 (not 0, 1, 2!)
}

// Fix: capture value
for i := 0; i < 3; i++ {
    i := i  // Shadow with new variable
    funcs[i] = func() {
        fmt.Println(i)
    }
}
// Or pass as parameter
for i := 0; i < 3; i++ {
    funcs[i] = func(n int) func() {
        return func() { fmt.Println(n) }
    }(i)
}
```

## Higher-Order Functions

```go
// Function as parameter
func apply(nums []int, fn func(int) int) []int {
    result := make([]int, len(nums))
    for i, v := range nums {
        result[i] = fn(v)
    }
    return result
}

numbers := []int{1, 2, 3, 4, 5}
doubled := apply(numbers, func(x int) int { return x * 2 })
// [2, 4, 6, 8, 10]

// Function type alias for clarity
type transformer func(int) int

func apply(nums []int, fn transformer) []int {
    // ...
}

// Common functional patterns
// Map
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

// Filter
func Filter[T any](slice []T, fn func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}

// Reduce
func Reduce[T, U any](slice []T, initial U, fn func(U, T) U) U {
    result := initial
    for _, v := range slice {
        result = fn(result, v)
    }
    return result
}

// Usage
nums := []int{1, 2, 3, 4, 5}
squares := Map(nums, func(x int) int { return x * x })
evens := Filter(nums, func(x int) bool { return x%2 == 0 })
sum := Reduce(nums, 0, func(acc, x int) int { return acc + x })
```

## Defer, Panic, and Recover

### Defer
```go
// Defer executes when function returns
func example() {
    defer fmt.Println("3. Cleanup")
    fmt.Println("1. Start")
    fmt.Println("2. Working")
}
// Output: 1. Start, 2. Working, 3. Cleanup

// Multiple defers: LIFO order
func multiDefer() {
    defer fmt.Println("First")
    defer fmt.Println("Second")
    defer fmt.Println("Third")
}
// Output: Third, Second, First

// Common use: resource cleanup
func readFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()  // Always closes!
    
    return io.ReadAll(f)
}

// Defer with locks
var mu sync.Mutex

func criticalSection() {
    mu.Lock()
    defer mu.Unlock()  // Always unlocks!
    
    // Do work...
}
```

### Panic
```go
// Panic is like throwing an exception
func mustDivide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}

// Panic stops normal execution
func example() {
    fmt.Println("Before panic")
    panic("something went wrong")
    fmt.Println("After panic")  // Never reached
}

// Defers still run during panic
func example() {
    defer fmt.Println("This still runs")
    panic("oops")
}
```

### Recover
```go
// Recover catches panics (like catch)
func safeCall(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    
    fn()
    return nil
}

err := safeCall(func() {
    panic("boom!")
})
fmt.Println(err)  // recovered: boom!

// Real-world example: HTTP handler
func handler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Panic in handler: %v", r)
            http.Error(w, "Internal Error", 500)
        }
    }()
    
    // Handler logic that might panic...
}
```

## Init Functions

```go
// init() runs before main()
// Can have multiple init() in same package

var config Config

func init() {
    // Initialize package-level variables
    config = loadConfig()
}

func init() {
    // Another init - both will run
    validateConfig(config)
}

func main() {
    // config is already initialized
    fmt.Println(config)
}

// Init order:
// 1. Imported packages' init()
// 2. Package-level variable declarations
// 3. init() functions (in order of appearance)
// 4. main()
```

## Methods (Functions on Types)

```go
// Method = function with receiver
type Rectangle struct {
    Width, Height float64
}

// Value receiver
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Pointer receiver (can modify)
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

rect := Rectangle{10, 5}
fmt.Println(rect.Area())  // 50

rect.Scale(2)
fmt.Println(rect.Area())  // 200

// When to use pointer receiver:
// 1. Need to modify the receiver
// 2. Large struct (avoid copying)
// 3. Consistency (if some methods need pointer, use for all)
```

## Generics (Go 1.18+)

```go
// Type parameters with constraints
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

Min(3, 5)        // 3
Min(3.14, 2.71)  // 2.71
Min("a", "b")    // "a"

// Multiple type parameters
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

// Custom constraints
type Number interface {
    int | int32 | int64 | float32 | float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}

// Generic structs
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    item := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return item, true
}
```

## Comparison with JavaScript

| JS/TS | Go | Notes |
|-------|-----|-------|
| `function fn() {}` | `func fn() {}` | Similar syntax |
| `const fn = () => {}` | `fn := func() {}` | Anonymous functions |
| `fn(...args)` | `fn(args...)` | Spread syntax |
| `(...args) => {}` | `func(args ...T) {}` | Rest parameters |
| Arrow functions | Not available | Use regular `func` |
| `async/await` | Goroutines | Different model |
| `try/catch/finally` | `defer/panic/recover` | Different paradigm |
| `this` binding | Explicit receiver | No `this` ambiguity |
| Default parameters | Not built-in | Use variadic or struct |

### Default Parameters Alternative
```go
// Option 1: Variadic
func greet(name string, greeting ...string) {
    g := "Hello"
    if len(greeting) > 0 {
        g = greeting[0]
    }
    fmt.Println(g, name)
}

greet("Alice")           // Hello Alice
greet("Alice", "Hi")     // Hi Alice

// Option 2: Options struct (idiomatic)
type Options struct {
    Timeout  time.Duration
    Retries  int
    Verbose  bool
}

func fetch(url string, opts *Options) {
    if opts == nil {
        opts = &Options{
            Timeout: 30 * time.Second,
            Retries: 3,
            Verbose: false,
        }
    }
    // ...
}

// Option 3: Functional options pattern
type Option func(*Config)

func WithTimeout(d time.Duration) Option {
    return func(c *Config) { c.Timeout = d }
}

func NewClient(opts ...Option) *Client {
    cfg := defaultConfig()
    for _, opt := range opts {
        opt(&cfg)
    }
    return &Client{config: cfg}
}

client := NewClient(WithTimeout(5 * time.Second))
```

---
[← Previous: Control Flow](04-control-flow.md) | **Next**: [Arrays & Slices →](06-arrays-slices.md)
