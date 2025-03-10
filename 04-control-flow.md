# Go Cheat Sheet #4: Control Flow

## If Statement

### Basic If
```go
age := 18

if age >= 18 {
    fmt.Println("You're an adult")
}

// ⚠️ Braces are REQUIRED, even for single statements
// if age >= 18
//     fmt.Println("Adult")  // ERROR!

// ⚠️ Opening brace must be on same line
// if age >= 18
// {                         // ERROR!
//     fmt.Println("Adult")
// }
```

### If-Else
```go
if age >= 18 {
    fmt.Println("Adult")
} else {
    fmt.Println("Minor")
}
```

### If-Else If-Else
```go
score := 85

if score >= 90 {
    fmt.Println("A")
} else if score >= 80 {
    fmt.Println("B")
} else if score >= 70 {
    fmt.Println("C")
} else {
    fmt.Println("F")
}
```

### If with Initialization (Unique to Go!)
```go
// Initialize variable scoped to if-else block
if age := getAge(); age >= 18 {
    fmt.Println("Adult, age:", age)
} else {
    fmt.Println("Minor, age:", age)
}
// age is NOT accessible here!

// Very common with error handling
if err := doSomething(); err != nil {
    fmt.Println("Error:", err)
    return
}

// Multiple initializations
if x, y := getCoords(); x > 0 && y > 0 {
    fmt.Println("Positive quadrant")
}

// JS equivalent would need extra scope
// {
//     const age = getAge();
//     if (age >= 18) { ... }
// }
```

### No Truthy/Falsy Values!
```go
// Unlike JS, conditions MUST be boolean

count := 5
name := "John"
slice := []int{1, 2, 3}

// ❌ These are ERRORS in Go
// if count { }         // ERROR: int is not bool
// if name { }          // ERROR: string is not bool  
// if slice { }         // ERROR: slice is not bool

// ✅ Must be explicit
if count > 0 { }
if name != "" { }
if len(slice) > 0 { }
if slice != nil { }
```

## Switch Statement

### Basic Switch
```go
day := "Monday"

switch day {
case "Monday":
    fmt.Println("Start of week")
case "Friday":
    fmt.Println("TGIF!")
case "Saturday", "Sunday":  // Multiple values
    fmt.Println("Weekend!")
default:
    fmt.Println("Midweek")
}

// ⚠️ No automatic fallthrough! (opposite of JS)
// Each case breaks automatically
```

### Switch with Initialization
```go
switch day := getDay(); day {
case "Monday":
    fmt.Println("Monday")
default:
    fmt.Println("Other day:", day)
}
```

### Switch with No Expression (like if-else chain)
```go
score := 85

switch {  // No expression = switch true
case score >= 90:
    fmt.Println("A")
case score >= 80:
    fmt.Println("B")
case score >= 70:
    fmt.Println("C")
default:
    fmt.Println("F")
}

// Great for complex conditions
hour := 14
switch {
case hour < 12:
    fmt.Println("Morning")
case hour < 17:
    fmt.Println("Afternoon")
default:
    fmt.Println("Evening")
}
```

### Fallthrough (Explicit)
```go
switch num := 1; num {
case 1:
    fmt.Println("One")
    fallthrough  // Continues to next case
case 2:
    fmt.Println("Two")
    fallthrough
case 3:
    fmt.Println("Three")
}
// Output: One, Two, Three

// ⚠️ fallthrough is unconditional - doesn't check next case!
```

### Type Switch (Unique to Go!)
```go
func checkType(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("Integer: %d\n", v)
    case string:
        fmt.Printf("String: %s\n", v)
    case bool:
        fmt.Printf("Boolean: %t\n", v)
    case []int:
        fmt.Printf("Int slice: %v\n", v)
    case nil:
        fmt.Println("nil value")
    default:
        fmt.Printf("Unknown: %T\n", v)
    }
}

checkType(42)         // Integer: 42
checkType("hello")    // String: hello
checkType(true)       // Boolean: true
checkType(nil)        // nil value
```

## For Loop (Go's ONLY Loop!)

### Classic For Loop
```go
// C-style for loop
for i := 0; i < 5; i++ {
    fmt.Println(i)  // 0, 1, 2, 3, 4
}

// Multiple variables
for i, j := 0, 10; i < j; i, j = i+1, j-1 {
    fmt.Println(i, j)  // 0 10, 1 9, 2 8, 3 7, 4 6
}
```

### While Loop (for with condition only)
```go
// Go doesn't have 'while', use 'for'
count := 0
for count < 5 {
    fmt.Println(count)
    count++
}

// JS equivalent
// while (count < 5) { ... }
```

### Infinite Loop
```go
for {
    fmt.Println("Forever...")
    // Use 'break' to exit
    if condition {
        break
    }
}

// JS equivalent
// while (true) { ... }
```

### For Range (like forEach)
```go
// Arrays and Slices
numbers := []int{10, 20, 30, 40, 50}

for index, value := range numbers {
    fmt.Printf("Index: %d, Value: %d\n", index, value)
}

// Ignore index with _
for _, value := range numbers {
    fmt.Println(value)
}

// Only index
for index := range numbers {
    fmt.Println(index)
}

// Strings (iterates over runes, not bytes!)
for i, char := range "Hello, 世界" {
    fmt.Printf("%d: %c\n", i, char)
}

// Maps
ages := map[string]int{"Alice": 30, "Bob": 25}

for key, value := range ages {
    fmt.Printf("%s is %d\n", key, value)
}

// Only keys
for key := range ages {
    fmt.Println(key)
}

// Channels
ch := make(chan int)
go func() {
    for i := 0; i < 3; i++ {
        ch <- i
    }
    close(ch)
}()

for val := range ch {
    fmt.Println(val)  // 0, 1, 2
}
```

## Break and Continue

### Break
```go
// Exit the innermost loop
for i := 0; i < 10; i++ {
    if i == 5 {
        break
    }
    fmt.Println(i)  // 0, 1, 2, 3, 4
}

// Break with label (exit outer loop)
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if i == 1 && j == 1 {
            break outer  // Exits outer loop
        }
        fmt.Printf("i=%d, j=%d\n", i, j)
    }
}
```

### Continue
```go
// Skip to next iteration
for i := 0; i < 5; i++ {
    if i == 2 {
        continue
    }
    fmt.Println(i)  // 0, 1, 3, 4 (skips 2)
}

// Continue with label
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if j == 1 {
            continue outer  // Skip to next outer iteration
        }
        fmt.Printf("i=%d, j=%d\n", i, j)
    }
}
```

## Goto Statement

```go
// ⚠️ Use sparingly! Usually indicates poor design

func example() {
    i := 0
loop:
    if i < 5 {
        fmt.Println(i)
        i++
        goto loop
    }
    
    // Can't jump over variable declarations
    // goto end
    // x := 10  // Error: goto jumps over declaration
    // end:
}
```

## Defer Statement (Unique to Go!)

```go
// Defer executes when function returns
// Think of it like 'finally' but for any statement

func example() {
    defer fmt.Println("Cleanup!") // Runs last
    fmt.Println("Working...")
}
// Output: Working... Cleanup!

// Common use: closing resources
func readFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return err
    }
    defer file.Close()  // Always closes, even on error
    
    // Process file...
    return nil
}

// Multiple defers: LIFO order (stack)
func multiDefer() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
}
// Output: 3, 2, 1

// Defer evaluates arguments immediately
func deferArgs() {
    x := 10
    defer fmt.Println(x)  // Captures x=10 now
    x = 20
    fmt.Println(x)        // 20
}
// Output: 20, 10

// Defer with closures (captures reference)
func deferClosure() {
    x := 10
    defer func() {
        fmt.Println(x)  // Uses current x value
    }()
    x = 20
}
// Output: 20
```

## Comparison with JavaScript

| JS/TS | Go | Notes |
|-------|-----|-------|
| `if (x) {}` | `if x {}` | No parentheses needed, braces required |
| `if (x) y;` | Not allowed | Braces always required |
| `while (x) {}` | `for x {}` | Go only has `for` |
| `do {} while(x)` | Not available | Use `for` with break |
| `for...of` | `for range` | Similar iteration |
| `for...in` | `for range` (maps) | Keys only |
| `switch(x){}` | `switch x {}` | No automatic fallthrough |
| `try/finally` | `defer` | Different paradigm |
| `x ? a : b` | Not available | Use if-else |
| truthy/falsy | Not available | Must be explicit bool |

## Common Patterns

### Early Return Pattern
```go
func process(data []int) error {
    if data == nil {
        return errors.New("nil data")
    }
    if len(data) == 0 {
        return errors.New("empty data")
    }
    
    // Main logic here
    return nil
}
```

### Loop with Index Needed Later
```go
var found int
for found = 0; found < len(items); found++ {
    if items[found] == target {
        break
    }
}
if found < len(items) {
    fmt.Println("Found at:", found)
}
```

### Infinite Loop with Select (Common in Go)
```go
for {
    select {
    case msg := <-msgChan:
        process(msg)
    case <-quit:
        return
    case <-time.After(time.Second):
        fmt.Println("Timeout")
    }
}
```

---
[← Previous: Operators](03-operators.md) | **Next**: [Functions →](05-functions.md)
