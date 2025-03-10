# Go Cheat Sheet #2: Variables, Constants & Data Types

## Variable Declaration

### Three Ways to Declare Variables

```go
package main

import "fmt"

func main() {
    // 1. var with type (explicit)
    var name string = "John"
    
    // 2. var with type inference
    var age = 25  // Go infers int
    
    // 3. Short declaration := (most common, only inside functions)
    city := "New York"  // Go infers string
    
    fmt.Println(name, age, city)
}
```

### JS/TS Comparison
```javascript
// JavaScript/TypeScript
let name = "John";        // mutable
const age = 25;           // immutable
var city = "New York";    // function-scoped (avoid)

// Go
name := "John"            // mutable (like let)
const age = 25            // immutable
var city = "New York"     // same as :=, explicit
```

### Multiple Variable Declaration

```go
// Declare multiple variables
var a, b, c int
var x, y, z = 1, 2, "three"

// Short form
i, j, k := 1, 2, 3

// Block declaration (common for package-level vars)
var (
    firstName = "John"
    lastName  = "Doe"
    age       = 30
)
```

### Zero Values (Default Values)

Unlike JS (undefined), Go initializes variables with "zero values":

```go
var i int        // 0
var f float64    // 0.0
var b bool       // false
var s string     // "" (empty string)
var p *int       // nil (pointer)
var sl []int     // nil (slice)
var m map[string]int  // nil (map)
var ch chan int  // nil (channel)
var fn func()    // nil (function)

// In JS: let x; // undefined
// In Go: var x int // 0
```

## Constants

```go
// Single constant
const Pi = 3.14159
const Greeting string = "Hello"

// Block of constants
const (
    StatusOK       = 200
    StatusNotFound = 404
    StatusError    = 500
)

// iota - auto-incrementing constant generator
const (
    Sunday = iota    // 0
    Monday           // 1
    Tuesday          // 2
    Wednesday        // 3
    Thursday         // 4
    Friday           // 5
    Saturday         // 6
)

// iota with expressions
const (
    _  = iota             // 0 (ignore first value)
    KB = 1 << (10 * iota) // 1 << 10 = 1024
    MB                    // 1 << 20 = 1048576
    GB                    // 1 << 30
    TB                    // 1 << 40
)

// iota resets in each const block
const (
    A = iota  // 0
    B         // 1
)
const (
    C = iota  // 0 (reset!)
    D         // 1
)
```

## Basic Data Types

### Numeric Types

```go
// Integers (signed)
var i8 int8   = 127                  // -128 to 127
var i16 int16 = 32767                // -32768 to 32767
var i32 int32 = 2147483647           // -2^31 to 2^31-1
var i64 int64 = 9223372036854775807  // -2^63 to 2^63-1
var i int     = 42                   // Platform dependent (32 or 64 bit)

// Integers (unsigned)
var u8 uint8   = 255                  // 0 to 255 (alias: byte)
var u16 uint16 = 65535                // 0 to 65535
var u32 uint32 = 4294967295           // 0 to 2^32-1
var u64 uint64 = 18446744073709551615 // 0 to 2^64-1
var u uint     = 42                   // Platform dependent

// Floating point
var f32 float32 = 3.14               // ~6-7 decimal digits precision
var f64 float64 = 3.141592653589793  // ~15-16 decimal digits precision

// Complex numbers (not in JS!)
var c64 complex64 = 1 + 2i
var c128 complex128 = 1 + 2i

// Type aliases
var b byte = 255  // alias for uint8
var r rune = 'A'  // alias for int32 (Unicode code point)
```

### Boolean

```go
var isActive bool = true
var isComplete = false

// No truthy/falsy in Go! Must be explicit boolean
count := 5
// if count { }           // ERROR! Can't use int as bool
if count > 0 { }          // OK
if count != 0 { }         // OK

// String to bool? Must use strconv
import "strconv"
b, err := strconv.ParseBool("true")  // b = true
```

### Strings

```go
// Strings are immutable (like JS)
var s string = "Hello, Go!"

// String literals
s1 := "Double quotes for strings"
s2 := `Raw string literal
       Can span multiple lines
       No escape sequences processed
       Great for regex: \d+\w*`

// Common string operations
import (
    "fmt"
    "strings"
)

str := "Hello, World!"

len(str)                          // 13 (bytes, not chars!)
str[0]                            // 72 (byte value of 'H')
str[0:5]                          // "Hello" (slicing)

strings.Contains(str, "World")    // true
strings.HasPrefix(str, "Hello")   // true
strings.HasSuffix(str, "!")       // true
strings.Index(str, "W")           // 7
strings.ToUpper(str)              // "HELLO, WORLD!"
strings.ToLower(str)              // "hello, world!"
strings.TrimSpace("  hi  ")       // "hi"
strings.Split(str, ", ")          // ["Hello", "World!"]
strings.Join([]string{"a","b"}, "-") // "a-b"
strings.Replace(str, "World", "Go", 1) // "Hello, Go!"
strings.ReplaceAll(str, "l", "L") // "HeLLo, WorLd!"

// String formatting (like template literals)
name := "Alice"
age := 30
formatted := fmt.Sprintf("Name: %s, Age: %d", name, age)
// JS: `Name: ${name}, Age: ${age}`
```

### Runes and Unicode

```go
// A rune is a Unicode code point (int32)
var r rune = '世'  // Chinese character
fmt.Println(r)     // 19990 (code point)

// String iteration
s := "Hello, 世界"

// By byte (wrong for Unicode)
for i := 0; i < len(s); i++ {
    fmt.Printf("%c ", s[i])  // Breaks on Unicode
}

// By rune (correct way)
for i, r := range s {
    fmt.Printf("Index: %d, Rune: %c\n", i, r)
}

// Get rune count (character count)
import "unicode/utf8"
utf8.RuneCountInString("Hello, 世界")  // 9 characters
len("Hello, 世界")                     // 13 bytes
```

## Type Conversion

Go requires explicit type conversion (no implicit coercion like JS):

```go
// Numeric conversions
var i int = 42
var f float64 = float64(i)    // int to float64
var u uint = uint(f)          // float64 to uint

// String conversions
import "strconv"

// Int to string
s := strconv.Itoa(42)         // "42"
s = fmt.Sprintf("%d", 42)     // "42"

// String to int
i, err := strconv.Atoi("42")  // i = 42, err = nil
i, err = strconv.ParseInt("42", 10, 64)  // base 10, 64-bit

// Float to string
s = strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"
s = fmt.Sprintf("%.2f", 3.14)              // "3.14"

// String to float
f, err := strconv.ParseFloat("3.14", 64)

// Bool to string
s = strconv.FormatBool(true)  // "true"

// String to bool
b, err := strconv.ParseBool("true")  // true

// Byte slice to string
bytes := []byte{72, 101, 108, 108, 111}
s = string(bytes)  // "Hello"

// String to byte slice
bytes = []byte("Hello")  // [72 101 108 108 111]
```

## Type Aliases and Custom Types

```go
// Type alias (same underlying type)
type UserID = int  // UserID IS int

// Custom type (new distinct type)
type Age int       // Age is based on int but distinct

var id UserID = 1
var a Age = 25
var i int = 10

id = i    // OK - same type
// a = i  // ERROR - different types
a = Age(i)  // OK - explicit conversion

// Custom types with methods
type Celsius float64
type Fahrenheit float64

func (c Celsius) ToFahrenheit() Fahrenheit {
    return Fahrenheit(c*9/5 + 32)
}

temp := Celsius(100)
fmt.Println(temp.ToFahrenheit())  // 212
```

## Checking Types

```go
import (
    "fmt"
    "reflect"
)

x := 42
s := "hello"

// Using fmt.Printf with %T
fmt.Printf("Type: %T\n", x)  // Type: int

// Using reflect package
fmt.Println(reflect.TypeOf(x))  // int
fmt.Println(reflect.TypeOf(s))  // string

// Type switch (like typeof in JS but better)
func checkType(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("Integer: %d\n", v)
    case string:
        fmt.Printf("String: %s\n", v)
    case bool:
        fmt.Printf("Boolean: %t\n", v)
    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}
```

## Summary: JS/TS to Go Quick Reference

| JS/TS | Go | Notes |
|-------|-----|-------|
| `let x = 1` | `x := 1` | Short declaration |
| `const X = 1` | `const X = 1` | Immutable |
| `number` | `int`, `float64` | Go has specific sizes |
| `string` | `string` | Both immutable |
| `boolean` | `bool` | No truthy/falsy |
| `null`/`undefined` | `nil` | Only for pointers, slices, maps, etc. |
| `typeof x` | `reflect.TypeOf(x)` | Or `%T` format |
| Template literal | `fmt.Sprintf()` | String formatting |

---
[← Previous: Introduction & Setup](01-introduction-setup.md) | **Next**: [Operators →](03-operators.md)
