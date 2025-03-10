# Go Cheat Sheet #3: Operators

## Arithmetic Operators

```go
a, b := 10, 3

// Basic arithmetic
sum := a + b      // 13 (addition)
diff := a - b     // 7  (subtraction)
prod := a * b     // 30 (multiplication)
quot := a / b     // 3  (integer division - truncates!)
rem := a % b      // 1  (modulo/remainder)

// ⚠️ Important: Integer division truncates
fmt.Println(10 / 3)     // 3 (not 3.333...)
fmt.Println(10.0 / 3.0) // 3.333...

// Mixed types require conversion
var i int = 10
var f float64 = 3.0
// result := i / f     // ERROR! Type mismatch
result := float64(i) / f  // 3.333...

// Increment/Decrement (statements, not expressions!)
x := 5
x++  // x = 6
x--  // x = 5

// ⚠️ Unlike JS, these are NOT expressions
// y := x++  // ERROR! Can't use as expression
// In JS: let y = x++ (valid)
```

## Comparison Operators

```go
a, b := 10, 20

a == b  // false (equal)
a != b  // true  (not equal)
a < b   // true  (less than)
a > b   // false (greater than)
a <= b  // true  (less than or equal)
a >= b  // false (greater than or equal)

// Strings can be compared
"apple" < "banana"   // true (lexicographic)
"Apple" < "apple"    // true (uppercase < lowercase)

// ⚠️ Unlike JS, no === or !== (strict equality)
// Go is statically typed, so == is always strict
```

## Logical Operators

```go
t, f := true, false

t && f  // false (AND)
t || f  // true  (OR)
!t      // false (NOT)

// Short-circuit evaluation (same as JS)
func check() bool {
    fmt.Println("check() called")
    return true
}

// check() won't be called (short-circuit)
result := false && check()  // false
result = true || check()    // true

// ⚠️ No truthy/falsy! Must use explicit booleans
count := 5
// if count { }      // ERROR!
if count > 0 { }     // OK
if count != 0 { }    // OK
```

## Assignment Operators

```go
x := 10

x = 5     // Simple assignment
x += 3    // x = x + 3  → 8
x -= 2    // x = x - 2  → 6
x *= 4    // x = x * 4  → 24
x /= 3    // x = x / 3  → 8
x %= 3    // x = x % 3  → 2

// Bitwise assignment
x = 10
x &= 3    // x = x & 3
x |= 4    // x = x | 4
x ^= 2    // x = x ^ 2
x <<= 1   // x = x << 1
x >>= 1   // x = x >> 1

// ⚠️ No ++= or --= operators
// x++= 1  // ERROR! Use x += 1 instead
```

## Bitwise Operators

```go
a, b := 12, 10  // binary: 1100, 1010

a & b   // 8   (AND)      1000
a | b   // 14  (OR)       1110
a ^ b   // 6   (XOR)      0110
^a      // -13 (NOT)      ...0011 (two's complement)
a << 2  // 48  (left shift)  110000
a >> 2  // 3   (right shift) 11

// Common bitwise patterns

// Check if bit is set
num := 12  // 1100
bit := 2
isSet := (num & (1 << bit)) != 0  // true (bit 2 is set)

// Set a bit
num |= (1 << 3)  // Set bit 3

// Clear a bit
num &^= (1 << 2)  // Clear bit 2 (AND NOT)

// Toggle a bit
num ^= (1 << 1)  // Toggle bit 1

// Bit clear operator (AND NOT) - unique to Go
a &^ b  // Clear bits in a that are set in b
// 12 &^ 10 = 1100 &^ 1010 = 0100 = 4
```

## Address and Pointer Operators

```go
// & = address of (get pointer)
// * = dereference (get value)

x := 42
ptr := &x     // ptr is *int, holds address of x
val := *ptr   // val is 42, dereferenced value

fmt.Println(x)     // 42
fmt.Println(ptr)   // 0xc000018090 (memory address)
fmt.Println(*ptr)  // 42

// Modify through pointer
*ptr = 100
fmt.Println(x)     // 100 (x changed!)

// JS comparison
// JavaScript doesn't have pointers
// Closest is object references:
// const obj = { value: 42 };
// const ref = obj;  // ref points to same object
// ref.value = 100;  // obj.value is now 100
```

## Channel Operator

```go
// <- for sending and receiving on channels
ch := make(chan int)

// Send to channel
go func() {
    ch <- 42  // Send 42 to channel
}()

// Receive from channel
value := <-ch  // Receive from channel
fmt.Println(value)  // 42

// Direction in function signatures
func send(ch chan<- int) {   // Send-only channel
    ch <- 1
}

func receive(ch <-chan int) { // Receive-only channel
    val := <-ch
    fmt.Println(val)
}
```

## Operator Precedence (Highest to Lowest)

```go
// 1. Unary operators (highest)
//    *  &  +  -  !  ^

// 2. Multiplicative
//    *  /  %  <<  >>  &  &^

// 3. Additive
//    +  -  |  ^

// 4. Comparison
//    ==  !=  <  <=  >  >=

// 5. Logical AND
//    &&

// 6. Logical OR (lowest)
//    ||

// Examples
result := 2 + 3 * 4      // 14 (not 20)
result = (2 + 3) * 4     // 20

a && b || c              // (a && b) || c
a || b && c              // a || (b && c)
```

## Type Assertion Operator

```go
// Used with interfaces to extract concrete type
var i interface{} = "hello"

// Type assertion
s := i.(string)        // s is "hello"
fmt.Println(s)

// Safe type assertion (with ok pattern)
s, ok := i.(string)    // ok is true
if ok {
    fmt.Println(s)
}

n, ok := i.(int)       // ok is false, n is zero value
if !ok {
    fmt.Println("Not an int!")
}

// Panics if wrong type without ok
// n := i.(int)  // PANIC! interface is string, not int
```

## Comparison with JavaScript Operators

| Operation | JavaScript | Go | Notes |
|-----------|-----------|-----|-------|
| Equal | `==` or `===` | `==` | Go has only strict equality |
| Not equal | `!=` or `!==` | `!=` | Go has only strict inequality |
| Logical AND | `&&` | `&&` | Same |
| Logical OR | `\|\|` | `\|\|` | Same |
| Logical NOT | `!` | `!` | Same |
| Nullish coalescing | `??` | None | Use `if` or helper function |
| Optional chaining | `?.` | None | Check for nil explicitly |
| Spread | `...` | `...` | Go uses for variadic functions/slices |
| Increment | `x++` (expression) | `x++` (statement) | Can't use as expression in Go |
| Ternary | `a ? b : c` | None | Use `if-else` |
| Exponent | `**` | `math.Pow()` | No operator in Go |
| Bit NOT | `~` | `^` | Different symbol in Go |

## Common Patterns

### Nullish Coalescing Alternative
```go
// JS: const value = input ?? "default"

// Go: Use if statement
var value string
if input != "" {
    value = input
} else {
    value = "default"
}

// Or helper function
func coalesce(values ...string) string {
    for _, v := range values {
        if v != "" {
            return v
        }
    }
    return ""
}
value := coalesce(input, "default")
```

### Ternary Alternative
```go
// JS: const max = a > b ? a : b

// Go: Use if-else (inline not possible)
var max int
if a > b {
    max = a
} else {
    max = b
}

// Or helper function
func ternary[T any](condition bool, a, b T) T {
    if condition {
        return a
    }
    return b
}
max := ternary(a > b, a, b)
```

### Swap Variables
```go
// JS: [a, b] = [b, a]

// Go: Multiple assignment
a, b = b, a
```

---
[← Previous: Variables, Constants & Data Types](02-variables-types.md) | **Next**: [Control Flow →](04-control-flow.md)
