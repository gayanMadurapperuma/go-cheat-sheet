# Go Cheat Sheet #7: Maps

## What is a Map?

Maps are Go's built-in hash table / dictionary type. Similar to JavaScript objects or Map.

```go
// JS equivalent:
// const ages = { "Alice": 30, "Bob": 25 };
// const map = new Map([["Alice", 30], ["Bob", 25]]);

// Go:
ages := map[string]int{"Alice": 30, "Bob": 25}
```

## Creating Maps

```go
// 1. Literal syntax
ages := map[string]int{
    "Alice": 30,
    "Bob":   25,
    "Charlie": 35,
}

// 2. Empty map literal
scores := map[string]int{}

// 3. make() function
users := make(map[string]int)          // Empty map
users2 := make(map[string]int, 100)    // With capacity hint

// 4. nil map (read-only until assigned!)
var nilMap map[string]int
// nilMap["key"] = 1  // PANIC! Can't write to nil map
fmt.Println(nilMap["key"])  // OK - returns zero value (0)

// Key types: must be comparable (==, !=)
// ✅ Valid: string, int, float, bool, pointer, struct (with comparable fields)
// ❌ Invalid: slice, map, function (not comparable)

// Complex keys
type Point struct { X, Y int }
pointMap := map[Point]string{
    {0, 0}: "origin",
    {1, 1}: "diagonal",
}
```

## Map Operations

### Basic Operations
```go
ages := map[string]int{
    "Alice": 30,
    "Bob":   25,
}

// Get value
age := ages["Alice"]     // 30
unknown := ages["Eve"]   // 0 (zero value, key doesn't exist)

// Check if key exists (comma ok idiom)
age, exists := ages["Alice"]    // 30, true
age, exists = ages["Eve"]       // 0, false

if age, ok := ages["Alice"]; ok {
    fmt.Println("Alice's age:", age)
} else {
    fmt.Println("Alice not found")
}

// Set value
ages["Eve"] = 28         // Add new
ages["Alice"] = 31       // Update existing

// Delete
delete(ages, "Bob")      // Remove key
delete(ages, "Nobody")   // No error if key doesn't exist

// Length
len(ages)                // Number of key-value pairs
```

### Iteration
```go
ages := map[string]int{
    "Alice": 30,
    "Bob":   25,
    "Charlie": 35,
}

// Iterate over all key-value pairs
for name, age := range ages {
    fmt.Printf("%s is %d years old\n", name, age)
}

// ⚠️ Iteration order is RANDOM!
// Don't rely on consistent order

// Keys only
for name := range ages {
    fmt.Println(name)
}

// Values only
for _, age := range ages {
    fmt.Println(age)
}

// Sorted iteration
import "sort"

// Get sorted keys
names := make([]string, 0, len(ages))
for name := range ages {
    names = append(names, name)
}
sort.Strings(names)

// Iterate in sorted order
for _, name := range names {
    fmt.Printf("%s: %d\n", name, ages[name])
}
```

### Maps are Reference Types
```go
// Maps are passed by reference (like JS objects)
original := map[string]int{"a": 1}
copy := original      // Both point to same map
copy["a"] = 100
fmt.Println(original["a"])  // 100 (changed!)

// To truly copy a map
func copyMap(m map[string]int) map[string]int {
    result := make(map[string]int, len(m))
    for k, v := range m {
        result[k] = v
    }
    return result
}

clone := copyMap(original)
clone["a"] = 200
fmt.Println(original["a"])  // 100 (unchanged)
```

## Common Map Patterns

### Set (using map[T]bool or map[T]struct{})
```go
// Using bool
visited := make(map[string]bool)
visited["page1"] = true
visited["page2"] = true

if visited["page1"] {
    fmt.Println("Already visited")
}

// Using struct{} (more memory efficient)
seen := make(map[string]struct{})
seen["item1"] = struct{}{}
seen["item2"] = struct{}{}

if _, exists := seen["item1"]; exists {
    fmt.Println("Already seen")
}

// Set operations
setA := map[int]struct{}{1: {}, 2: {}, 3: {}}
setB := map[int]struct{}{2: {}, 3: {}, 4: {}}

// Union
union := make(map[int]struct{})
for k := range setA { union[k] = struct{}{} }
for k := range setB { union[k] = struct{}{} }

// Intersection
intersection := make(map[int]struct{})
for k := range setA {
    if _, ok := setB[k]; ok {
        intersection[k] = struct{}{}
    }
}

// Difference (A - B)
difference := make(map[int]struct{})
for k := range setA {
    if _, ok := setB[k]; !ok {
        difference[k] = struct{}{}
    }
}
```

### Counter / Frequency Map
```go
// Count occurrences
words := []string{"apple", "banana", "apple", "cherry", "banana", "apple"}
counter := make(map[string]int)

for _, word := range words {
    counter[word]++  // Zero value is 0, so this works!
}

fmt.Println(counter)  // map[apple:3 banana:2 cherry:1]

// Find most common
func mostCommon(counter map[string]int) string {
    var maxKey string
    var maxVal int
    for k, v := range counter {
        if v > maxVal {
            maxKey = k
            maxVal = v
        }
    }
    return maxKey
}
```

### Grouping
```go
type Person struct {
    Name string
    City string
}

people := []Person{
    {"Alice", "NYC"},
    {"Bob", "LA"},
    {"Charlie", "NYC"},
    {"Diana", "LA"},
}

// Group by city
byCity := make(map[string][]Person)
for _, p := range people {
    byCity[p.City] = append(byCity[p.City], p)
}

// map[NYC:[{Alice NYC} {Charlie NYC}] LA:[{Bob LA} {Diana LA}]]
```

### Memoization / Cache
```go
// Cache function results
var fibCache = make(map[int]int)

func fib(n int) int {
    if n <= 1 {
        return n
    }
    if result, ok := fibCache[n]; ok {
        return result
    }
    result := fib(n-1) + fib(n-2)
    fibCache[n] = result
    return result
}

// With closure
func memoize(fn func(int) int) func(int) int {
    cache := make(map[int]int)
    return func(n int) int {
        if v, ok := cache[n]; ok {
            return v
        }
        result := fn(n)
        cache[n] = result
        return result
    }
}
```

### Default Values
```go
// Get with default (like JS ?? or Python .get())
func getOrDefault(m map[string]int, key string, defaultVal int) int {
    if val, ok := m[key]; ok {
        return val
    }
    return defaultVal
}

ages := map[string]int{"Alice": 30}
age := getOrDefault(ages, "Bob", 0)  // 0

// Using generics (Go 1.18+)
func GetOr[K comparable, V any](m map[K]V, key K, defaultVal V) V {
    if val, ok := m[key]; ok {
        return val
    }
    return defaultVal
}
```

### Nested Maps
```go
// Map of maps
graph := make(map[string]map[string]int)

// Must initialize inner maps!
graph["A"] = make(map[string]int)
graph["A"]["B"] = 5
graph["A"]["C"] = 3

// Helper for nested access
func setNested(m map[string]map[string]int, k1, k2 string, v int) {
    if m[k1] == nil {
        m[k1] = make(map[string]int)
    }
    m[k1][k2] = v
}

setNested(graph, "B", "C", 2)
```

### Inverting a Map
```go
original := map[string]int{
    "one":   1,
    "two":   2,
    "three": 3,
}

inverted := make(map[int]string)
for k, v := range original {
    inverted[v] = k
}
// map[1:one 2:two 3:three]

// ⚠️ Only works if values are unique!
```

### Merging Maps
```go
func mergeMaps[K comparable, V any](maps ...map[K]V) map[K]V {
    result := make(map[K]V)
    for _, m := range maps {
        for k, v := range m {
            result[k] = v
        }
    }
    return result
}

m1 := map[string]int{"a": 1, "b": 2}
m2 := map[string]int{"b": 3, "c": 4}
merged := mergeMaps(m1, m2)  // map[a:1 b:3 c:4]
```

## Maps and Concurrency

```go
// ⚠️ Maps are NOT safe for concurrent access!
// Use sync.Map or mutex

import "sync"

// Option 1: sync.Mutex
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]int
}

func (s *SafeMap) Get(key string) (int, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    v, ok := s.m[key]
    return v, ok
}

func (s *SafeMap) Set(key string, value int) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.m[key] = value
}

// Option 2: sync.Map (optimized for specific use cases)
var cache sync.Map

cache.Store("key", "value")
value, ok := cache.Load("key")
cache.Delete("key")

// LoadOrStore - atomic get-or-set
actual, loaded := cache.LoadOrStore("key", "default")

// Range for iteration
cache.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true  // continue iteration
})
```

## Comparison with JavaScript

| JS | Go | Notes |
|-----|-----|-------|
| `{}` or `new Object()` | `map[K]V{}` or `make(map[K]V)` | Must specify types |
| `obj.key` or `obj["key"]` | `m["key"]` | Only bracket notation |
| `obj.key = val` | `m["key"] = val` | Same |
| `delete obj.key` | `delete(m, "key")` | Function call |
| `"key" in obj` | `_, ok := m["key"]` | Comma-ok idiom |
| `Object.keys(obj)` | Loop to collect | No built-in |
| `Object.values(obj)` | Loop to collect | No built-in |
| `Object.entries(obj)` | `for k, v := range m` | Iterate directly |
| `{...obj1, ...obj2}` | Loop or helper function | No spread operator |
| `Object.assign()` | Loop or helper function | No built-in |
| `obj?.key` | Check explicitly | No optional chaining |
| `JSON.parse/stringify` | `encoding/json` package | Separate package |

## JSON and Maps

```go
import "encoding/json"

// Map to JSON
ages := map[string]int{"Alice": 30, "Bob": 25}
jsonBytes, err := json.Marshal(ages)
// {"Alice":30,"Bob":25}

// JSON to map
var result map[string]int
json.Unmarshal(jsonBytes, &result)

// Arbitrary JSON
var data map[string]interface{}
json.Unmarshal([]byte(`{"name":"Alice","age":30,"active":true}`), &data)
// Type assert to access
name := data["name"].(string)
age := data["age"].(float64)  // JSON numbers are float64!

// Better: use struct for known structure
type Person struct {
    Name   string `json:"name"`
    Age    int    `json:"age"`
    Active bool   `json:"active"`
}
var person Person
json.Unmarshal(jsonBytes, &person)
```

## Key Takeaways

1. **Initialize maps before writing** - nil maps panic on write
2. **Use comma-ok idiom** - Always check if key exists when needed
3. **Maps are reference types** - Changes affect all references
4. **Iteration order is random** - Sort keys if order matters
5. **Not concurrency-safe** - Use sync.Map or mutex for concurrent access
6. **Use struct{} for sets** - More memory efficient than bool
7. **Keys must be comparable** - No slices, maps, or functions as keys

---
[← Previous: Arrays & Slices](06-arrays-slices.md) | **Next**: [Structs →](08-structs.md)
