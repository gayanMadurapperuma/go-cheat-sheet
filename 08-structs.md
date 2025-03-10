# Go Cheat Sheet #8: Structs

## What are Structs?

Structs are Go's way to create custom types with named fields. They're similar to:
- JavaScript objects/classes
- TypeScript interfaces (for shape)
- C structs

```go
// Go struct ≈ JS class without methods
// Or ≈ TS interface (for type definition)

// TypeScript:
// interface Person {
//     name: string;
//     age: number;
// }

// Go:
type Person struct {
    Name string
    Age  int
}
```

## Defining Structs

```go
// Basic struct
type Person struct {
    Name string
    Age  int
}

// Multiple fields of same type
type Rectangle struct {
    Width, Height float64
}

// Nested struct
type Address struct {
    Street  string
    City    string
    Country string
}

type Employee struct {
    Name    string
    Age     int
    Address Address  // Nested struct
}

// Anonymous nested struct
type User struct {
    Name    string
    Contact struct {
        Email string
        Phone string
    }
}
```

## Creating Struct Instances

```go
// 1. Named fields (preferred)
p1 := Person{
    Name: "Alice",
    Age:  30,
}

// 2. Positional (order matters, all fields required)
p2 := Person{"Bob", 25}

// 3. Partial initialization (others get zero values)
p3 := Person{Name: "Charlie"}  // Age = 0

// 4. Zero value (all fields zero)
var p4 Person  // Name = "", Age = 0

// 5. new() - returns pointer
p5 := new(Person)  // *Person, all zero values
p5.Name = "Diana"

// 6. & shorthand for pointer
p6 := &Person{Name: "Eve", Age: 28}  // *Person
```

## Accessing and Modifying Fields

```go
p := Person{Name: "Alice", Age: 30}

// Access
fmt.Println(p.Name)  // Alice
fmt.Println(p.Age)   // 30

// Modify
p.Name = "Alicia"
p.Age = 31

// With pointers (no -> operator like C!)
pp := &p
pp.Name = "Alice"  // Same as (*pp).Name = "Alice"
pp.Age = 30
// Go automatically dereferences pointers to structs
```

## Struct Methods

```go
type Rectangle struct {
    Width, Height float64
}

// Value receiver (doesn't modify original)
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Pointer receiver (can modify original)
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

// Usage
rect := Rectangle{10, 5}
fmt.Println(rect.Area())  // 50

rect.Scale(2)             // Modifies rect
fmt.Println(rect.Area())  // 200

// Go handles pointer/value automatically
// Both work:
ptr := &Rectangle{10, 5}
ptr.Area()   // Go converts to (*ptr).Area()
ptr.Scale(2)
```

### When to Use Pointer Receiver
```go
// USE POINTER RECEIVER when:
// 1. Method needs to modify the receiver
func (r *Rectangle) SetWidth(w float64) {
    r.Width = w
}

// 2. Struct is large (avoid copying)
type LargeStruct struct {
    Data [1000000]int
}
func (l *LargeStruct) Process() { /* ... */ }

// 3. Consistency - if ANY method uses pointer, use pointer for ALL
type Counter struct { count int }
func (c *Counter) Increment() { c.count++ }
func (c *Counter) Value() int { return c.count }  // Pointer for consistency

// USE VALUE RECEIVER when:
// 1. Struct is small and doesn't need modification
// 2. You want immutable behavior
// 3. The type is a map, func, or chan (already reference types)
```

## Struct Embedding (Composition)

Go uses composition over inheritance. Embed structs to "inherit" fields and methods.

```go
type Animal struct {
    Name string
    Age  int
}

func (a Animal) Speak() string {
    return "..."
}

// Embedding Animal in Dog
type Dog struct {
    Animal        // Embedded (no field name = promoted)
    Breed string
}

// Dog "inherits" Animal's fields and methods
dog := Dog{
    Animal: Animal{Name: "Rex", Age: 3},
    Breed:  "German Shepherd",
}

fmt.Println(dog.Name)    // Rex (promoted from Animal)
fmt.Println(dog.Age)     // 3 (promoted from Animal)
fmt.Println(dog.Breed)   // German Shepherd
fmt.Println(dog.Speak()) // ... (promoted method)

// Can also access explicitly
fmt.Println(dog.Animal.Name)

// Override methods
func (d Dog) Speak() string {
    return "Woof!"
}
fmt.Println(dog.Speak())  // Woof! (Dog's method)

// Multiple embedding
type Cat struct {
    Animal
    Indoor bool
}

type Pet struct {
    Dog
    Owner string
}
```

### Named vs Anonymous Embedding
```go
// Anonymous (promoted)
type Employee struct {
    Person        // Fields promoted: employee.Name works
    Department string
}

// Named (not promoted)
type Employee2 struct {
    PersonData Person  // Must use: employee.PersonData.Name
    Department string
}
```

## Struct Tags

Tags are metadata attached to struct fields, commonly used for JSON, databases, validation.

```go
type User struct {
    ID        int    `json:"id" db:"user_id"`
    FirstName string `json:"first_name,omitempty"`
    LastName  string `json:"last_name"`
    Email     string `json:"email" validate:"required,email"`
    Password  string `json:"-"`  // Ignored in JSON
    Age       int    `json:"age,string"`  // Encode as string
}

// JSON example
user := User{
    ID:        1,
    FirstName: "Alice",
    LastName:  "Smith",
    Email:     "alice@example.com",
    Password:  "secret",
}

jsonBytes, _ := json.Marshal(user)
// {"id":1,"first_name":"Alice","last_name":"Smith","email":"alice@example.com"}
// Note: Password is omitted, FirstName uses snake_case

// Common tag formats
type Example struct {
    // JSON tags
    Field1 string `json:"field_name"`        // Custom name
    Field2 string `json:"field,omitempty"`   // Omit if empty
    Field3 string `json:"-"`                 // Always omit
    
    // Database tags (varies by ORM)
    Field4 int    `db:"column_name"`
    Field5 string `gorm:"primaryKey"`
    
    // Validation tags (e.g., go-playground/validator)
    Field6 string `validate:"required,min=3,max=100"`
    Field7 string `validate:"email"`
    
    // XML tags
    Field8 string `xml:"element_name,attr"`
}

// Access tags via reflection
import "reflect"

t := reflect.TypeOf(User{})
field, _ := t.FieldByName("FirstName")
tag := field.Tag.Get("json")  // "first_name,omitempty"
```

## Anonymous Structs

```go
// One-off struct without defining a type
person := struct {
    Name string
    Age  int
}{
    Name: "Alice",
    Age:  30,
}

// Useful for:
// 1. JSON parsing of unknown structure
var result struct {
    Status string `json:"status"`
    Data   struct {
        ID   int    `json:"id"`
        Name string `json:"name"`
    } `json:"data"`
}
json.Unmarshal(jsonBytes, &result)

// 2. Test cases
tests := []struct {
    name     string
    input    int
    expected int
}{
    {"positive", 5, 10},
    {"negative", -5, -10},
    {"zero", 0, 0},
}

// 3. Grouping related data
config := struct {
    Host string
    Port int
}{
    Host: "localhost",
    Port: 8080,
}
```

## Comparing Structs

```go
// Structs are comparable if all fields are comparable
type Point struct {
    X, Y int
}

p1 := Point{1, 2}
p2 := Point{1, 2}
p3 := Point{3, 4}

fmt.Println(p1 == p2)  // true
fmt.Println(p1 == p3)  // false

// ⚠️ Can't compare if struct contains non-comparable types
type Invalid struct {
    Data []int  // Slices are not comparable
}
// i1 == i2  // Compile error!

// Use reflect.DeepEqual for non-comparable
import "reflect"
reflect.DeepEqual(i1, i2)  // Works but slower
```

## Copying Structs

```go
// Structs are copied by value
type Person struct {
    Name string
    Age  int
}

p1 := Person{Name: "Alice", Age: 30}
p2 := p1  // p2 is a copy

p2.Name = "Bob"
fmt.Println(p1.Name)  // Alice (unchanged)

// ⚠️ But pointer fields are shallow copied!
type Company struct {
    Name      string
    Employees []string  // Slice (reference type)
}

c1 := Company{Name: "Acme", Employees: []string{"Alice", "Bob"}}
c2 := c1  // Shallow copy!

c2.Name = "Beta"
c2.Employees[0] = "Charlie"

fmt.Println(c1.Name)         // Acme (different)
fmt.Println(c1.Employees[0]) // Charlie (same slice!)

// Deep copy requires manual implementation
func (c Company) Clone() Company {
    employees := make([]string, len(c.Employees))
    copy(employees, c.Employees)
    return Company{
        Name:      c.Name,
        Employees: employees,
    }
}
```

## Constructor Patterns

```go
// Go doesn't have constructors, use factory functions

// Basic constructor
func NewPerson(name string, age int) Person {
    return Person{Name: name, Age: age}
}

// Constructor returning pointer
func NewPerson(name string, age int) *Person {
    return &Person{Name: name, Age: age}
}

// Constructor with validation
func NewPerson(name string, age int) (*Person, error) {
    if name == "" {
        return nil, errors.New("name is required")
    }
    if age < 0 {
        return nil, errors.New("age must be non-negative")
    }
    return &Person{Name: name, Age: age}, nil
}

// Options pattern (for many optional params)
type ServerOptions struct {
    Host    string
    Port    int
    Timeout time.Duration
    MaxConn int
}

func NewServer(opts ServerOptions) *Server {
    // Set defaults
    if opts.Host == "" {
        opts.Host = "localhost"
    }
    if opts.Port == 0 {
        opts.Port = 8080
    }
    if opts.Timeout == 0 {
        opts.Timeout = 30 * time.Second
    }
    return &Server{opts: opts}
}

// Functional options pattern (more flexible)
type Option func(*Server)

func WithHost(host string) Option {
    return func(s *Server) { s.host = host }
}

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func NewServer(opts ...Option) *Server {
    s := &Server{host: "localhost", port: 8080}  // Defaults
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage
server := NewServer(WithHost("0.0.0.0"), WithPort(3000))
```

## Comparison with JavaScript/TypeScript

| JS/TS | Go | Notes |
|-------|-----|-------|
| `class Person {}` | `type Person struct {}` | No classes in Go |
| `new Person()` | `Person{}` or `&Person{}` | No `new` keyword (well, rarely used) |
| `this.name` | Explicit receiver `p.Name` | No `this` |
| `extends` | Embedding | Composition over inheritance |
| `implements` | Implicit satisfaction | Just implement methods |
| `private` | lowercase name | Unexported |
| `public` | Uppercase name | Exported |
| `constructor()` | `NewPerson()` function | Factory pattern |
| `getter/setter` | Methods | `func (p *Person) SetName(n string)` |
| `static` | Package-level functions | Not tied to struct |
| Decorators | Struct tags | Different purpose |

## Example: Full Struct Usage

```go
package main

import (
    "encoding/json"
    "fmt"
)

// Define struct with tags
type User struct {
    ID       int    `json:"id"`
    Username string `json:"username"`
    Email    string `json:"email"`
    password string // unexported (private)
}

// Constructor
func NewUser(username, email, password string) *User {
    return &User{
        Username: username,
        Email:    email,
        password: password,
    }
}

// Methods
func (u *User) SetPassword(pwd string) {
    u.password = pwd
}

func (u User) CheckPassword(pwd string) bool {
    return u.password == pwd
}

func (u User) String() string {
    return fmt.Sprintf("User{ID: %d, Username: %s}", u.ID, u.Username)
}

// Embedding example
type Admin struct {
    User              // Embed User
    Permissions []string
}

func main() {
    // Create user
    user := NewUser("alice", "alice@example.com", "secret123")
    user.ID = 1
    
    // Use methods
    fmt.Println(user.CheckPassword("secret123"))  // true
    
    // JSON serialization
    jsonData, _ := json.Marshal(user)
    fmt.Println(string(jsonData))
    // {"id":1,"username":"alice","email":"alice@example.com"}
    // Note: password is not included (unexported)
    
    // Admin with embedded User
    admin := Admin{
        User:        *user,
        Permissions: []string{"read", "write", "delete"},
    }
    fmt.Println(admin.Username)  // alice (promoted)
}
```

---
[← Previous: Maps](07-maps.md) | **Next**: [Pointers →](09-pointers.md)
