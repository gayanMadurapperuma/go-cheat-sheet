# Go Cheat Sheet #11: Error Handling

## Philosophy: Errors Are Values

Go takes a fundamentally different approach than JavaScript:

```javascript
// JavaScript: Exceptions
try {
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    console.error(error);
}
```

```go
// Go: Errors as return values
result, err := riskyOperation()
if err != nil {
    log.Println(err)
    return
}
fmt.Println(result)
```

**Why?** Explicit error handling:
- Forces you to think about errors
- No hidden control flow
- Errors are just values you can manipulate
- More predictable code

## The error Interface

```go
// Built-in error interface
type error interface {
    Error() string
}

// Any type with Error() method is an error
type MyError struct {
    Message string
}

func (e MyError) Error() string {
    return e.Message
}
```

## Creating Errors

### Using errors.New()
```go
import "errors"

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 0)
if err != nil {
    fmt.Println("Error:", err)
}
```

### Using fmt.Errorf()
```go
import "fmt"

func findUser(id int) (*User, error) {
    if id <= 0 {
        return nil, fmt.Errorf("invalid user ID: %d", id)
    }
    // ...
    return nil, fmt.Errorf("user not found: %d", id)
}

// With error wrapping (Go 1.13+)
func processFile(path string) error {
    data, err := os.ReadFile(path)
    if err != nil {
        return fmt.Errorf("failed to read file %s: %w", path, err)
    }
    // ... process data
    return nil
}
```

## Handling Errors

### Basic Pattern
```go
result, err := someFunction()
if err != nil {
    // Handle error
    return err  // Or handle differently
}
// Use result
```

### Multiple Return Values
```go
func process() (string, int, error) {
    // ...
    if somethingWrong {
        return "", 0, errors.New("something went wrong")
    }
    return "success", 42, nil
}

str, num, err := process()
if err != nil {
    log.Fatal(err)
}
```

### Ignore Error (When Appropriate)
```go
// Sometimes you intentionally ignore errors
// Use _ to be explicit about it

// Reading from buffer that won't fail
n, _ := buffer.WriteString("hello")

// But document WHY you're ignoring it
// _ = json.Unmarshal(data, &config)  // Config is optional
```

## Error Handling Patterns

### Early Return (Guard Clause)
```go
func processOrder(order *Order) error {
    if order == nil {
        return errors.New("order is nil")
    }
    if order.ID == 0 {
        return errors.New("order ID is required")
    }
    if len(order.Items) == 0 {
        return errors.New("order has no items")
    }
    
    // Happy path (no nesting!)
    return submitOrder(order)
}
```

### Error Wrapping
```go
// Wrap errors to add context
func loadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("loading config from %s: %w", path, err)
    }
    
    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, fmt.Errorf("parsing config: %w", err)
    }
    
    return &cfg, nil
}

// Error chain: "loading config from /etc/app.json: open /etc/app.json: permission denied"
```

### Unwrapping Errors
```go
import "errors"

// Check if error wraps specific error
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("File does not exist")
}

// Check if error wraps specific type
var pathError *os.PathError
if errors.As(err, &pathError) {
    fmt.Println("Path:", pathError.Path)
    fmt.Println("Op:", pathError.Op)
}

// Unwrap to get original error
unwrapped := errors.Unwrap(err)
```

### Sentinel Errors
```go
// Package-level error variables (sentinels)
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrInvalidInput = errors.New("invalid input")
)

func findUser(id int) (*User, error) {
    if id <= 0 {
        return nil, ErrInvalidInput
    }
    user := db.Find(id)
    if user == nil {
        return nil, ErrNotFound
    }
    return user, nil
}

// Caller can check specific errors
user, err := findUser(0)
if errors.Is(err, ErrNotFound) {
    // Handle not found specifically
} else if errors.Is(err, ErrInvalidInput) {
    // Handle invalid input
}
```

### Custom Error Types
```go
// Custom error with additional data
type ValidationError struct {
    Field   string
    Value   interface{}
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on %s: %s", e.Field, e.Message)
}

func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{
            Field:   "age",
            Value:   age,
            Message: "must be non-negative",
        }
    }
    if age > 150 {
        return &ValidationError{
            Field:   "age",
            Value:   age,
            Message: "must be realistic",
        }
    }
    return nil
}

// Usage
if err := validateAge(-5); err != nil {
    var ve *ValidationError
    if errors.As(err, &ve) {
        fmt.Printf("Invalid %s: %v - %s\n", ve.Field, ve.Value, ve.Message)
    }
}
```

### Error with Multiple Causes
```go
// Collecting multiple errors
type MultiError struct {
    Errors []error
}

func (m *MultiError) Error() string {
    var msgs []string
    for _, err := range m.Errors {
        msgs = append(msgs, err.Error())
    }
    return strings.Join(msgs, "; ")
}

func (m *MultiError) Add(err error) {
    if err != nil {
        m.Errors = append(m.Errors, err)
    }
}

func (m *MultiError) HasErrors() bool {
    return len(m.Errors) > 0
}

// Usage
func validateForm(form Form) error {
    var errs MultiError
    errs.Add(validateName(form.Name))
    errs.Add(validateEmail(form.Email))
    errs.Add(validateAge(form.Age))
    
    if errs.HasErrors() {
        return &errs
    }
    return nil
}
```

## Panic and Recover

### Panic (Exception-like)
```go
// Panic stops normal execution
func mustDivide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}

// Panic with any value
panic("string message")
panic(42)
panic(errors.New("wrapped error"))

// Deferred functions still run!
func example() {
    defer fmt.Println("This runs!")
    panic("oops")
}
```

### When to Panic
```go
// ✅ DO panic for:
// 1. Unrecoverable programmer errors
if config == nil {
    panic("config must not be nil")  // Bug in code
}

// 2. Invalid program state (impossible conditions)
switch state {
case "running": // ...
case "stopped": // ...
default:
    panic("invalid state: " + state)
}

// 3. Failed assertions in tests

// ❌ DON'T panic for:
// - File not found
// - Network errors  
// - User input validation
// - Any recoverable error
// Use error returns instead!
```

### Recover
```go
// Recover catches panic
func safeCall(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    
    fn()
    return nil
}

err := safeCall(func() {
    panic("boom!")
})
fmt.Println(err)  // "panic recovered: boom!"

// Recover only works in deferred functions
func example() {
    recover()  // Does nothing here!
    defer func() {
        r := recover()  // Works here
        fmt.Println("Recovered:", r)
    }()
    panic("help")
}
```

### Must Functions (Panic on Error)
```go
// Convention: Must prefix means it panics
func MustParse(s string) int {
    n, err := strconv.Atoi(s)
    if err != nil {
        panic(fmt.Sprintf("MustParse(%q): %v", s, err))
    }
    return n
}

// Standard library examples
template.Must(template.New("t").Parse("{{.Name}}"))
regexp.MustCompile(`\d+`)

// Only use in init() or main() for config that must work
var config = MustLoadConfig("config.json")
```

## Comparison with JavaScript

| JavaScript | Go | Notes |
|------------|-----|-------|
| `try { } catch { }` | `if err != nil { }` | Explicit vs implicit |
| `throw new Error()` | `return errors.New()` | Return vs throw |
| `Error` class | `error` interface | Interface vs class |
| `error.message` | `err.Error()` | Method call |
| `instanceof` | `errors.As()` | Type checking |
| `error.cause` | `errors.Unwrap()` | Error chaining |
| `finally { }` | `defer` | Cleanup |
| Uncaught exception | `panic` | Stop execution |
| `process.on('uncaughtException')` | `recover()` | Catch panics |

## Best Practices

```go
// 1. Always check errors
result, err := doSomething()
if err != nil {
    return err  // or handle appropriately
}

// 2. Wrap errors with context
if err != nil {
    return fmt.Errorf("processing user %d: %w", userID, err)
}

// 3. Use sentinel errors for expected conditions
var ErrNotFound = errors.New("not found")

// 4. Use custom error types for rich error data
type APIError struct {
    Code    int
    Message string
}

// 5. Handle errors at the right level
// - Low level: wrap and propagate
// - High level: log and respond to user

// 6. Don't ignore errors silently
// Bad:
json.Unmarshal(data, &v)

// Good:
if err := json.Unmarshal(data, &v); err != nil {
    return err
}

// 7. Use defer for cleanup
f, err := os.Open(path)
if err != nil {
    return err
}
defer f.Close()

// 8. Only panic for programming errors
// NOT for operational errors (file not found, etc.)
```

## Complete Example

```go
package main

import (
    "errors"
    "fmt"
)

// Sentinel errors
var (
    ErrInvalidAmount = errors.New("invalid amount")
    ErrInsufficientFunds = errors.New("insufficient funds")
)

// Custom error
type TransactionError struct {
    AccountID string
    Amount    float64
    Err       error
}

func (e *TransactionError) Error() string {
    return fmt.Sprintf("transaction failed for account %s (amount: %.2f): %v",
        e.AccountID, e.Amount, e.Err)
}

func (e *TransactionError) Unwrap() error {
    return e.Err
}

// Business logic
func withdraw(accountID string, amount float64, balance float64) error {
    if amount <= 0 {
        return &TransactionError{
            AccountID: accountID,
            Amount:    amount,
            Err:       ErrInvalidAmount,
        }
    }
    
    if amount > balance {
        return &TransactionError{
            AccountID: accountID,
            Amount:    amount,
            Err:       ErrInsufficientFunds,
        }
    }
    
    return nil
}

func main() {
    err := withdraw("ACC-123", -50, 100)
    
    if err != nil {
        // Check specific error type
        var txErr *TransactionError
        if errors.As(err, &txErr) {
            fmt.Println("Account:", txErr.AccountID)
        }
        
        // Check underlying error
        if errors.Is(err, ErrInvalidAmount) {
            fmt.Println("Please enter a positive amount")
        } else if errors.Is(err, ErrInsufficientFunds) {
            fmt.Println("Not enough money in account")
        }
    }
}
```

---
[← Previous: Methods & Interfaces](10-methods-interfaces.md) | **Next**: [Goroutines & Concurrency →](12-goroutines-concurrency.md)
