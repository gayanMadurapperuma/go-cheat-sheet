# Go Cheat Sheet #9: Pointers

## What are Pointers?

A pointer is a variable that stores the memory address of another variable.

```
Variable:  value
Pointer:   → address of value

x := 42        // x holds value 42
p := &x        // p holds address of x (like 0xc0000180a0)
*p             // dereference: get value at that address (42)
```

**Coming from JS/TS**: JavaScript doesn't have explicit pointers, but references work similarly for objects. The key difference is Go gives you explicit control.

```javascript
// JS: Objects are always passed by reference
const obj = { value: 42 };
const ref = obj;  // ref points to same object

// Go: You choose value or reference
x := 42
copy := x      // copy is independent
ptr := &x      // ptr references x
```

## Basic Pointer Operations

```go
// & = "address of" (get pointer)
// * = "dereference" (get value) or "pointer type"

x := 42

// Get pointer to x
ptr := &x         // ptr is *int (pointer to int)

// Read value through pointer
fmt.Println(*ptr) // 42

// Modify value through pointer
*ptr = 100
fmt.Println(x)    // 100 (x changed!)

// Pointer type declaration
var p *int        // p is a pointer to int, currently nil
p = &x            // p now points to x

// Check for nil
if p != nil {
    fmt.Println(*p)
}
```

## Zero Value of Pointers

```go
var p *int        // nil (zero value for pointers)

// ⚠️ Dereferencing nil = PANIC!
// fmt.Println(*p)  // panic: invalid memory address

// Always check for nil
if p != nil {
    fmt.Println(*p)
}

// Or use "comma ok" pattern with type assertions
```

## Why Use Pointers?

### 1. Modify Function Arguments
```go
// Without pointer: value is copied, original unchanged
func double(n int) {
    n = n * 2  // Modifies copy only
}

x := 5
double(x)
fmt.Println(x)  // 5 (unchanged!)

// With pointer: can modify original
func doublePtr(n *int) {
    *n = *n * 2  // Modifies original
}

x = 5
doublePtr(&x)
fmt.Println(x)  // 10 (changed!)
```

### 2. Avoid Copying Large Data
```go
type LargeStruct struct {
    Data [1000000]int  // 4MB of data
}

// Bad: copies entire 4MB on each call
func processValue(s LargeStruct) {
    // ...
}

// Good: only copies 8 bytes (pointer size)
func processPointer(s *LargeStruct) {
    // ...
}
```

### 3. Express Optional/Nullable Values
```go
// Pointers can be nil, primitives can't
type User struct {
    Name     string
    Age      int      // Can't be nil, defaults to 0
    Nickname *string  // Can be nil (no nickname)
}

// Without pointer
user := User{Name: "Alice", Age: 0}  // Is age 0 or unknown?

// With pointer
nick := "Ali"
user := User{
    Name:     "Alice",
    Age:      30,
    Nickname: &nick,
}

// Check if set
if user.Nickname != nil {
    fmt.Println(*user.Nickname)
}

// Helper for creating string pointers
func StringPtr(s string) *string { return &s }
user.Nickname = StringPtr("Ali")
```

### 4. Return Multiple Values Including Error State
```go
// Return pointer = nil means "not found"
func findUser(id int) *User {
    if id <= 0 {
        return nil  // Not found
    }
    return &User{Name: "Alice"}
}

user := findUser(1)
if user == nil {
    fmt.Println("User not found")
}
```

## Pointers and Functions

```go
// Pass by value (copy)
func modifyValue(s string) {
    s = "modified"  // Only local copy changed
}

// Pass by pointer (reference)
func modifyPointer(s *string) {
    *s = "modified"  // Original changed
}

name := "original"

modifyValue(name)
fmt.Println(name)  // "original"

modifyPointer(&name)
fmt.Println(name)  // "modified"

// Return pointer to local variable (safe in Go!)
func createUser() *User {
    u := User{Name: "Alice"}  // Local variable
    return &u                  // Safe! Go handles this
}
// Go's escape analysis moves u to heap automatically
```

## Pointers and Structs

```go
type Person struct {
    Name string
    Age  int
}

// Value receiver: works on copy
func (p Person) Birthday() {
    p.Age++  // Only modifies copy!
}

// Pointer receiver: works on original
func (p *Person) BirthdayPtr() {
    p.Age++  // Modifies original
}

person := Person{Name: "Alice", Age: 30}

person.Birthday()
fmt.Println(person.Age)  // 30 (unchanged)

person.BirthdayPtr()
fmt.Println(person.Age)  // 31 (changed)

// Automatic dereferencing for struct fields
ptr := &Person{Name: "Bob", Age: 25}
fmt.Println(ptr.Name)    // "Bob" (same as (*ptr).Name)
ptr.Age = 26             // Same as (*ptr).Age = 26
```

## The new() Function

```go
// new() allocates zeroed memory and returns pointer
ptr := new(int)      // *int pointing to 0
fmt.Println(*ptr)    // 0

// Equivalent to:
var i int
ptr := &i

// With structs
p := new(Person)     // *Person with zero values
// Same as:
p := &Person{}

// When to use new()
// - Rarely! &Type{} is more common and clearer
// - Useful when you need pointer without initialization
```

## Pointer vs Value: Decision Guide

```go
// USE POINTER when:
// 1. Need to modify the receiver/argument
// 2. Struct is large (>64 bytes rule of thumb)
// 3. Any method on the type uses pointer receiver
// 4. Representing optional/nullable value
// 5. Sharing data across goroutines (with proper sync)

// USE VALUE when:
// 1. Small, immutable types (int, string, small structs)
// 2. You want a copy (isolation)
// 3. Type is map, slice, channel (already references)
// 4. Thread safety (immutable data is safe)

// Examples:
type SmallConfig struct {  // ~16 bytes
    Port    int
    Timeout int
}
func (c SmallConfig) Validate() error  // Value OK

type LargeData struct {  // Large
    Matrix [1000][1000]float64
}
func (d *LargeData) Process() {}  // Use pointer
```

## Common Pointer Patterns

### Pointer to Slice Element
```go
nums := []int{1, 2, 3, 4, 5}

// Get pointer to element
ptr := &nums[2]
*ptr = 100
fmt.Println(nums)  // [1, 2, 100, 4, 5]

// ⚠️ Dangerous! Slice might reallocate
nums = append(nums, 6, 7, 8, 9, 10, 11)  // May reallocate
// ptr might now point to old memory!
```

### Double Pointer
```go
// Pointer to pointer (rare but useful)
x := 42
p := &x      // *int
pp := &p     // **int

**pp = 100
fmt.Println(x)  // 100

// Use case: modify what a pointer points to
func setToNew(p **int) {
    n := 999
    *p = &n
}
```

### Nil Safety Patterns
```go
// Safe dereference helper
func SafeString(s *string) string {
    if s == nil {
        return ""
    }
    return *s
}

// Method safe for nil receiver
type Node struct {
    Value int
    Next  *Node
}

func (n *Node) GetValue() int {
    if n == nil {
        return 0
    }
    return n.Value
}

var node *Node = nil
node.GetValue()  // Returns 0, no panic!
```

### Optional Fields Pattern
```go
type UpdateRequest struct {
    Name  *string  // nil = don't update
    Email *string  // nil = don't update
    Age   *int     // nil = don't update
}

func updateUser(id int, req UpdateRequest) {
    user := getUser(id)
    
    if req.Name != nil {
        user.Name = *req.Name
    }
    if req.Email != nil {
        user.Email = *req.Email
    }
    if req.Age != nil {
        user.Age = *req.Age
    }
    
    saveUser(user)
}

// Usage
name := "New Name"
updateUser(1, UpdateRequest{Name: &name})  // Only update name
```

## Pointers and Interfaces

```go
type Stringer interface {
    String() string
}

type Person struct {
    Name string
}

func (p Person) String() string {
    return p.Name
}

// Both value and pointer satisfy interface
var s Stringer
s = Person{Name: "Alice"}   // OK
s = &Person{Name: "Bob"}    // OK

// But if method has pointer receiver...
func (p *Person) String() string {
    return p.Name
}

// s = Person{Name: "Alice"}  // ERROR! Value doesn't satisfy
s = &Person{Name: "Bob"}      // OK, only pointer satisfies
```

## Memory and Performance

```go
// Pointer size is fixed (8 bytes on 64-bit)
// Always consider:
// 1. Size of data being pointed to
// 2. Frequency of access (indirection has cost)
// 3. Escape analysis (heap vs stack)

// Stack (fast): values that don't escape function
// Heap (slower): values that escape (returned, stored in pointers)

func stackAlloc() int {
    x := 42  // Stays on stack
    return x
}

func heapAlloc() *int {
    x := 42   // Escapes to heap
    return &x
}

// Check escape analysis
// go build -gcflags="-m" main.go
```

## Comparison with JavaScript

| Concept | JavaScript | Go |
|---------|------------|-----|
| Reference types | Objects, Arrays, Functions | Pointers, Slices, Maps, Channels |
| Get reference | Automatic for objects | `&x` (explicit) |
| Dereference | Automatic | `*p` (explicit) |
| Null check | `if (obj)` | `if p != nil` |
| Optional field | `undefined` | `*Type` (pointer) |
| Modify argument | Pass object | Pass pointer |

## Quick Reference

```go
// Declaration
var p *int           // Nil pointer to int
p = &x               // Point to x

// Operators
&x                   // Address of x
*p                   // Value at p (dereference)

// New
p := new(int)        // Allocate and return pointer

// Check nil
if p != nil { }

// Struct access (equivalent)
(*p).Field           // Explicit
p.Field              // Automatic (preferred)

// Function patterns
func modify(p *int)  // Modify original
func read(x int)     // Work with copy

// Method receivers
func (t Type) M()    // Value receiver (copy)
func (t *Type) M()   // Pointer receiver (modify)
```

---
[← Previous: Structs](08-structs.md) | **Next**: [Methods & Interfaces →](10-methods-interfaces.md)
