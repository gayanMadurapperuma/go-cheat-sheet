# Go Cheat Sheet #25: Generics (Go 1.18+)

## What Are Generics?

Generics allow you to write functions and types that work with multiple types, reducing code duplication while maintaining type safety.

```go
// Before generics: separate functions for each type
func MinInt(a, b int) int {
    if a < b { return a }
    return b
}

func MinFloat(a, b float64) float64 {
    if a < b { return a }
    return b
}

// With generics: one function for all comparable types
func Min[T cmp.Ordered](a, b T) T {
    if a < b { return a }
    return b
}

// Usage
fmt.Println(Min(3, 5))       // 3
fmt.Println(Min(3.14, 2.71)) // 2.71
fmt.Println(Min("a", "b"))   // "a"
```

## Generic Functions

### Basic Syntax

```go
// [T any] - T is a type parameter that can be any type
func Print[T any](value T) {
    fmt.Println(value)
}

// Multiple type parameters
func Pair[T, U any](first T, second U) (T, U) {
    return first, second
}

// Usage - type can be inferred
Print(42)           // Print[int](42)
Print("hello")      // Print[string]("hello")
a, b := Pair(1, "one")
```

### Type Constraints

```go
import "cmp"  // Go 1.21+

// any - accepts any type
func Identity[T any](v T) T {
    return v
}

// comparable - types that support == and !=
func Contains[T comparable](slice []T, target T) bool {
    for _, v := range slice {
        if v == target {
            return true
        }
    }
    return false
}

// cmp.Ordered - types that support < > <= >= (Go 1.21+)
func Max[T cmp.Ordered](values ...T) T {
    if len(values) == 0 {
        var zero T
        return zero
    }
    max := values[0]
    for _, v := range values[1:] {
        if v > max {
            max = v
        }
    }
    return max
}

// Usage
Contains([]int{1, 2, 3}, 2)           // true
Contains([]string{"a", "b"}, "c")     // false
Max(1, 5, 3)                          // 5
Max("apple", "banana", "cherry")      // "cherry"
```

### Custom Constraints

```go
// Define constraint using interface
type Number interface {
    int | int8 | int16 | int32 | int64 |
    uint | uint8 | uint16 | uint32 | uint64 |
    float32 | float64
}

func Sum[T Number](values []T) T {
    var sum T
    for _, v := range values {
        sum += v
    }
    return sum
}

// Constraint with methods
type Stringer interface {
    String() string
}

func PrintAll[T Stringer](items []T) {
    for _, item := range items {
        fmt.Println(item.String())
    }
}

// Combined constraints
type OrderedStringer interface {
    cmp.Ordered
    fmt.Stringer
}

// Approximation constraint (~) - includes underlying types
type Integer interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
}

type MyInt int  // Custom type based on int

func Double[T Integer](v T) T {
    return v * 2
}

var x MyInt = 5
Double(x)  // Works because MyInt's underlying type is int
```

## Generic Types

### Generic Structs

```go
// Generic stack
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

func (s *Stack[T]) Peek() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    return s.items[len(s.items)-1], true
}

func (s *Stack[T]) Len() int {
    return len(s.items)
}

// Usage
intStack := &Stack[int]{}
intStack.Push(1)
intStack.Push(2)
val, _ := intStack.Pop()  // 2

stringStack := &Stack[string]{}
stringStack.Push("hello")
```

### Generic Pairs and Tuples

```go
type Pair[T, U any] struct {
    First  T
    Second U
}

func NewPair[T, U any](first T, second U) Pair[T, U] {
    return Pair[T, U]{First: first, Second: second}
}

// Usage
p := NewPair("name", 42)
fmt.Println(p.First, p.Second)  // name 42
```

### Generic Result Type

```go
// Like Rust's Result type
type Result[T any] struct {
    value T
    err   error
}

func Ok[T any](value T) Result[T] {
    return Result[T]{value: value}
}

func Err[T any](err error) Result[T] {
    return Result[T]{err: err}
}

func (r Result[T]) IsOk() bool {
    return r.err == nil
}

func (r Result[T]) Unwrap() T {
    if r.err != nil {
        panic(r.err)
    }
    return r.value
}

func (r Result[T]) UnwrapOr(defaultValue T) T {
    if r.err != nil {
        return defaultValue
    }
    return r.value
}

// Usage
func divide(a, b float64) Result[float64] {
    if b == 0 {
        return Err[float64](errors.New("division by zero"))
    }
    return Ok(a / b)
}

result := divide(10, 2)
if result.IsOk() {
    fmt.Println(result.Unwrap())  // 5
}
```

### Generic Optional Type

```go
type Optional[T any] struct {
    value *T
}

func Some[T any](value T) Optional[T] {
    return Optional[T]{value: &value}
}

func None[T any]() Optional[T] {
    return Optional[T]{value: nil}
}

func (o Optional[T]) IsSome() bool {
    return o.value != nil
}

func (o Optional[T]) IsNone() bool {
    return o.value == nil
}

func (o Optional[T]) Unwrap() T {
    if o.value == nil {
        panic("unwrap on None")
    }
    return *o.value
}

func (o Optional[T]) UnwrapOr(defaultValue T) T {
    if o.value == nil {
        return defaultValue
    }
    return *o.value
}
```

## Useful Generic Functions

### Map, Filter, Reduce

```go
// Map - transform each element
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

// Filter - keep elements matching predicate
func Filter[T any](slice []T, predicate func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if predicate(v) {
            result = append(result, v)
        }
    }
    return result
}

// Reduce - combine elements into single value
func Reduce[T, U any](slice []T, initial U, fn func(U, T) U) U {
    result := initial
    for _, v := range slice {
        result = fn(result, v)
    }
    return result
}

// Usage
numbers := []int{1, 2, 3, 4, 5}

doubled := Map(numbers, func(n int) int { return n * 2 })
// [2, 4, 6, 8, 10]

evens := Filter(numbers, func(n int) bool { return n%2 == 0 })
// [2, 4]

sum := Reduce(numbers, 0, func(acc, n int) int { return acc + n })
// 15

// Chain operations
result := Reduce(
    Filter(
        Map(numbers, func(n int) int { return n * 2 }),
        func(n int) bool { return n > 4 },
    ),
    0,
    func(acc, n int) int { return acc + n },
)
// 24 (6 + 8 + 10)
```

### Find and Index

```go
func Find[T any](slice []T, predicate func(T) bool) (T, bool) {
    for _, v := range slice {
        if predicate(v) {
            return v, true
        }
    }
    var zero T
    return zero, false
}

func FindIndex[T any](slice []T, predicate func(T) bool) int {
    for i, v := range slice {
        if predicate(v) {
            return i
        }
    }
    return -1
}

func IndexOf[T comparable](slice []T, target T) int {
    for i, v := range slice {
        if v == target {
            return i
        }
    }
    return -1
}

// Usage
users := []User{{ID: 1, Name: "Alice"}, {ID: 2, Name: "Bob"}}
user, found := Find(users, func(u User) bool { return u.ID == 2 })
```

### Keys and Values from Maps

```go
func Keys[K comparable, V any](m map[K]V) []K {
    keys := make([]K, 0, len(m))
    for k := range m {
        keys = append(keys, k)
    }
    return keys
}

func Values[K comparable, V any](m map[K]V) []V {
    values := make([]V, 0, len(m))
    for _, v := range m {
        values = append(values, v)
    }
    return values
}

// Usage
m := map[string]int{"a": 1, "b": 2, "c": 3}
keys := Keys(m)    // ["a", "b", "c"] (order not guaranteed)
vals := Values(m)  // [1, 2, 3] (order not guaranteed)
```

### Generic Cache

```go
type Cache[K comparable, V any] struct {
    mu    sync.RWMutex
    items map[K]V
}

func NewCache[K comparable, V any]() *Cache[K, V] {
    return &Cache[K, V]{
        items: make(map[K]V),
    }
}

func (c *Cache[K, V]) Get(key K) (V, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    val, ok := c.items[key]
    return val, ok
}

func (c *Cache[K, V]) Set(key K, value V) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = value
}

func (c *Cache[K, V]) Delete(key K) {
    c.mu.Lock()
    defer c.mu.Unlock()
    delete(c.items, key)
}

// Usage
userCache := NewCache[int, *User]()
userCache.Set(1, &User{ID: 1, Name: "Alice"})
user, found := userCache.Get(1)
```

## slices and maps Packages (Go 1.21+)

```go
import (
    "slices"
    "maps"
)

// slices package
numbers := []int{3, 1, 4, 1, 5, 9}

slices.Sort(numbers)                    // [1, 1, 3, 4, 5, 9]
slices.Contains(numbers, 4)             // true
slices.Index(numbers, 4)                // 3
slices.Max(numbers)                     // 9
slices.Min(numbers)                     // 1
slices.Reverse(numbers)                 // [9, 5, 4, 3, 1, 1]
slices.Equal([]int{1, 2}, []int{1, 2})  // true
slices.Clone(numbers)                   // Creates copy

sorted := slices.IsSorted(numbers)      // Check if sorted

// Custom comparison
slices.SortFunc(numbers, func(a, b int) int {
    return b - a  // Descending
})

// Binary search (must be sorted)
idx, found := slices.BinarySearch(numbers, 4)

// maps package
m := map[string]int{"a": 1, "b": 2}

maps.Clone(m)                           // Creates copy
maps.Equal(m, map[string]int{"a": 1, "b": 2})  // true
maps.DeleteFunc(m, func(k string, v int) bool {
    return v < 2
})

// Collect keys/values
keys := slices.Collect(maps.Keys(m))
vals := slices.Collect(maps.Values(m))
```

## Best Practices

```go
// 1. Use generics when you have duplicate code for different types
// Before:
func SumInts(nums []int) int { ... }
func SumFloats(nums []float64) float64 { ... }

// After:
func Sum[T Number](nums []T) T { ... }

// 2. Don't over-generalize - use concrete types when only one type is needed

// 3. Use type constraints to be specific about requirements
// Bad: [T any] when you need comparison
// Good: [T comparable] or [T cmp.Ordered]

// 4. Name type parameters meaningfully
// Single types: T, U, V
// Maps: K (key), V (value)
// Specific: E (element), N (number)

// 5. Consider using standard library generic functions
// slices.Contains, slices.Sort, maps.Clone, etc.
```

## Comparison with TypeScript

| TypeScript | Go |
|------------|-----|
| `function f<T>(x: T): T` | `func f[T any](x T) T` |
| `T extends Comparable` | `T comparable` or custom interface |
| `T extends number` | `T Number` (custom constraint) |
| `Array<T>` | `[]T` |
| `Map<K, V>` | `map[K]V` |

---
[← Previous: Working with Time](24-working-with-time.md) | **Next**: [Common Real-World Use Cases →](26-common-use-cases.md)
