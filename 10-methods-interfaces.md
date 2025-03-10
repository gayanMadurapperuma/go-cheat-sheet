# Go Cheat Sheet #10: Methods & Interfaces

## Methods

Methods are functions with a special **receiver** argument. They're how Go achieves object-oriented behavior without classes.

### Defining Methods
```go
type Rectangle struct {
    Width, Height float64
}

// Method with value receiver
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Method with pointer receiver
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

// Usage
rect := Rectangle{10, 5}
fmt.Println(rect.Area())  // 50

rect.Scale(2)
fmt.Println(rect.Area())  // 200
```

### Methods on Any Type
```go
// Can define methods on any type you own
type MyInt int

func (n MyInt) Double() MyInt {
    return n * 2
}

func (n MyInt) IsEven() bool {
    return n%2 == 0
}

num := MyInt(5)
fmt.Println(num.Double())  // 10
fmt.Println(num.IsEven())  // false

// ⚠️ Can't add methods to types from other packages
// func (s string) MyMethod() {}  // ERROR!

// Workaround: create alias type
type MyString string
func (s MyString) Reverse() string {
    // ...
}
```

### Value vs Pointer Receiver

```go
type Counter struct {
    count int
}

// Value receiver: works on COPY
func (c Counter) ValueIncrement() {
    c.count++  // Modifies copy, original unchanged
}

// Pointer receiver: works on ORIGINAL
func (c *Counter) PointerIncrement() {
    c.count++  // Modifies original
}

c := Counter{count: 0}
c.ValueIncrement()
fmt.Println(c.count)  // 0 (unchanged!)

c.PointerIncrement()
fmt.Println(c.count)  // 1 (changed!)

// Go automatically converts between value and pointer
ptr := &Counter{count: 0}
ptr.ValueIncrement()     // Go converts: (*ptr).ValueIncrement()

val := Counter{count: 0}
val.PointerIncrement()   // Go converts: (&val).PointerIncrement()
```

### When to Use Each Receiver Type

```go
// USE POINTER RECEIVER when:
// 1. Method modifies the receiver
func (c *Counter) Reset() { c.count = 0 }

// 2. Receiver is large struct (avoid copying)
type BigData struct { data [1000000]int }
func (b *BigData) Process() { }

// 3. Consistency - if ANY method uses pointer, ALL should
// (Keeps the method set consistent for interface satisfaction)

// USE VALUE RECEIVER when:
// 1. Receiver is small, immutable type
type Point struct { X, Y int }
func (p Point) Distance() float64 { }

// 2. You want immutable behavior (functional style)
func (p Point) Translate(dx, dy int) Point {
    return Point{p.X + dx, p.Y + dy}  // Returns new Point
}

// 3. Type is map, slice, channel (already reference types)
type MySlice []int
func (s MySlice) Sum() int { }
```

## Interfaces

Interfaces define behavior (method signatures). Any type that implements all methods satisfies the interface **implicitly** (no `implements` keyword!).

### Defining Interfaces
```go
// Interface definition
type Shape interface {
    Area() float64
    Perimeter() float64
}

// Types that implement Shape
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

// Both Rectangle and Circle satisfy Shape
// No explicit "implements Shape" needed!
```

### Using Interfaces
```go
// Function accepting interface
func printShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

rect := Rectangle{10, 5}
circle := Circle{7}

printShapeInfo(rect)    // Works!
printShapeInfo(circle)  // Works!

// Interface as variable type
var shape Shape
shape = rect    // OK
shape = circle  // OK
```

### Empty Interface (any)
```go
// interface{} accepts ANY value (like 'any' in TypeScript)
// Go 1.18+ added 'any' as alias for interface{}

func printAnything(v interface{}) {
    fmt.Println(v)
}

// Or using 'any' (Go 1.18+)
func printAnything(v any) {
    fmt.Println(v)
}

printAnything(42)
printAnything("hello")
printAnything([]int{1, 2, 3})
printAnything(struct{ Name string }{"Alice"})

// Slice of any
items := []interface{}{1, "two", 3.0, true}
// Or: items := []any{1, "two", 3.0, true}
```

### Type Assertions
```go
// Extract concrete type from interface
var i interface{} = "hello"

// Type assertion
s := i.(string)        // s is "hello"
fmt.Println(s)

// ⚠️ Panics if wrong type
// n := i.(int)  // panic: interface conversion

// Safe type assertion (comma ok idiom)
s, ok := i.(string)    // "hello", true
n, ok := i.(int)       // 0, false

if s, ok := i.(string); ok {
    fmt.Println("It's a string:", s)
} else {
    fmt.Println("Not a string")
}
```

### Type Switch
```go
func describe(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("Integer: %d\n", v)
    case string:
        fmt.Printf("String: %s (length %d)\n", v, len(v))
    case bool:
        fmt.Printf("Boolean: %t\n", v)
    case []int:
        fmt.Printf("Int slice: %v\n", v)
    case nil:
        fmt.Println("nil")
    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}

describe(42)           // Integer: 42
describe("hello")      // String: hello (length 5)
describe(true)         // Boolean: true
describe([]int{1,2})   // Int slice: [1 2]
```

## Common Interface Patterns

### Stringer Interface
```go
// From fmt package - like toString() in JS
type Stringer interface {
    String() string
}

type Person struct {
    Name string
    Age  int
}

func (p Person) String() string {
    return fmt.Sprintf("%s (%d years old)", p.Name, p.Age)
}

p := Person{"Alice", 30}
fmt.Println(p)  // "Alice (30 years old)"
```

### Error Interface
```go
// Built-in error interface
type error interface {
    Error() string
}

// Custom error type
type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}

func validate(name string) error {
    if name == "" {
        return ValidationError{"name", "cannot be empty"}
    }
    return nil
}

// Usage
if err := validate(""); err != nil {
    fmt.Println(err)  // "name: cannot be empty"
    
    // Type assert to get details
    if ve, ok := err.(ValidationError); ok {
        fmt.Println("Field:", ve.Field)
    }
}
```

### Reader and Writer
```go
import "io"

// io.Reader - anything you can read from
type Reader interface {
    Read(p []byte) (n int, err error)
}

// io.Writer - anything you can write to
type Writer interface {
    Write(p []byte) (n int, err error)
}

// Many types implement these:
// - os.File
// - bytes.Buffer
// - strings.Reader
// - http.Response.Body
// - net.Conn

// Function accepting io.Reader works with all of them!
func countBytes(r io.Reader) (int64, error) {
    return io.Copy(io.Discard, r)
}

// Works with file
file, _ := os.Open("test.txt")
countBytes(file)

// Works with string
countBytes(strings.NewReader("hello world"))

// Works with HTTP response
resp, _ := http.Get("https://example.com")
countBytes(resp.Body)
```

### Interface Composition
```go
// Small, focused interfaces
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

// Compose larger interfaces
type ReadWriter interface {
    Reader
    Writer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

// os.File satisfies ReadWriteCloser
var rwc ReadWriteCloser = os.Stdout
```

### Interface Best Practices

```go
// 1. Keep interfaces small (1-3 methods ideal)
// BAD
type DoEverything interface {
    Read()
    Write()
    Delete()
    Update()
    Validate()
    // ...10 more methods
}

// GOOD
type Reader interface { Read([]byte) (int, error) }
type Writer interface { Write([]byte) (int, error) }

// 2. Accept interfaces, return concrete types
// BAD
func NewBuffer() io.ReadWriter { return &bytes.Buffer{} }

// GOOD
func NewBuffer() *bytes.Buffer { return &bytes.Buffer{} }

// Accept interface in parameters
func Process(r io.Reader) { }

// 3. Define interfaces where they're used, not implemented
// Define in consumer package, not provider package
// This is opposite of Java/C#!

// 4. Don't export interfaces for testing only
// Use unexported interfaces or test packages
```

## Interfaces and nil

```go
// An interface is nil only when BOTH type and value are nil
var w io.Writer          // nil interface
fmt.Println(w == nil)    // true

var buf *bytes.Buffer    // nil pointer
w = buf                  // NOT nil! Has type info
fmt.Println(w == nil)    // false (!)

// This can cause surprises
func getWriter() io.Writer {
    var buf *bytes.Buffer  // nil pointer
    return buf             // Returns non-nil interface!
}

w := getWriter()
fmt.Println(w == nil)  // false!

// Fix: return nil explicitly
func getWriter() io.Writer {
    var buf *bytes.Buffer
    if buf == nil {
        return nil
    }
    return buf
}
```

## Comparison with TypeScript

| TypeScript | Go | Notes |
|------------|-----|-------|
| `interface Shape { area(): number }` | `type Shape interface { Area() float64 }` | Similar syntax |
| `implements Shape` | Implicit | No keyword needed |
| `extends Interface` | Embedding | Compose interfaces |
| `any` | `interface{}` or `any` | Any type |
| `unknown` | `interface{}` + type assertion | Must assert |
| `x as Type` | `x.(Type)` | Type assertion |
| `typeof x` | Type switch | `switch v := x.(type)` |
| Duck typing | Structural typing | Both work similarly |
| `abstract class` | Interface + embedding | Composition |

## Complete Example

```go
package main

import (
    "fmt"
    "math"
)

// Interface definition
type Shape interface {
    Area() float64
    Describe() string
}

// Rectangle implementation
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Describe() string {
    return fmt.Sprintf("Rectangle %.2fx%.2f", r.Width, r.Height)
}

// Circle implementation
type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Describe() string {
    return fmt.Sprintf("Circle with radius %.2f", c.Radius)
}

// Function using interface
func totalArea(shapes []Shape) float64 {
    total := 0.0
    for _, shape := range shapes {
        total += shape.Area()
    }
    return total
}

func main() {
    shapes := []Shape{
        Rectangle{10, 5},
        Circle{7},
        Rectangle{3, 4},
    }
    
    for _, s := range shapes {
        fmt.Printf("%s - Area: %.2f\n", s.Describe(), s.Area())
    }
    
    fmt.Printf("Total area: %.2f\n", totalArea(shapes))
}
```

---
[← Previous: Pointers](09-pointers.md) | **Next**: [Error Handling →](11-error-handling.md)
