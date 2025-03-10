# Go Cheat Sheet #6: Arrays & Slices

## Arrays (Fixed Length)

### Declaration
```go
// Arrays have FIXED length (part of type!)
var arr1 [5]int                    // [0, 0, 0, 0, 0]
var arr2 [3]string                 // ["", "", ""]
arr3 := [5]int{1, 2, 3, 4, 5}      // Initialized
arr4 := [...]int{1, 2, 3}          // Length inferred: [3]int
arr5 := [5]int{0: 10, 4: 50}       // Sparse: [10, 0, 0, 0, 50]

// ⚠️ Array length is part of the type!
var a [3]int
var b [5]int
// a = b  // ERROR! [3]int and [5]int are different types

// Multi-dimensional arrays
var matrix [3][4]int  // 3 rows, 4 columns
matrix[0][0] = 1
```

### Array Operations
```go
arr := [5]int{10, 20, 30, 40, 50}

// Access
arr[0]           // 10
arr[len(arr)-1]  // 50

// Modify
arr[0] = 100

// Length
len(arr)         // 5

// Iterate
for i := 0; i < len(arr); i++ {
    fmt.Println(arr[i])
}

for i, v := range arr {
    fmt.Printf("Index: %d, Value: %d\n", i, v)
}

// ⚠️ Arrays are VALUES (copied on assignment!)
a := [3]int{1, 2, 3}
b := a        // b is a COPY of a
b[0] = 100
fmt.Println(a[0])  // 1 (unchanged!)
fmt.Println(b[0])  // 100
```

## Slices (Dynamic Length) - You'll Use These 99% of the Time!

### Slice vs Array
```go
// Arrays: fixed length, value type
arr := [5]int{1, 2, 3, 4, 5}   // Array

// Slices: dynamic length, reference type
slice := []int{1, 2, 3, 4, 5}  // Slice (no size!)

// Think of JS arrays as Go slices
// let arr = [1, 2, 3]  ←→  slice := []int{1, 2, 3}
```

### Creating Slices
```go
// 1. Literal
s1 := []int{1, 2, 3, 4, 5}
s2 := []string{"a", "b", "c"}

// 2. From array (slice is a "view")
arr := [5]int{1, 2, 3, 4, 5}
s3 := arr[1:4]    // [2, 3, 4] - elements 1,2,3
s4 := arr[:3]     // [1, 2, 3] - first 3
s5 := arr[2:]     // [3, 4, 5] - from index 2
s6 := arr[:]      // [1, 2, 3, 4, 5] - all

// 3. make() - allocate with length and capacity
s7 := make([]int, 5)      // len=5, cap=5, [0,0,0,0,0]
s8 := make([]int, 3, 10)  // len=3, cap=10, [0,0,0]

// 4. nil slice
var s9 []int              // nil, len=0, cap=0
// s9 == nil is true
// Can still append to nil slice!
s9 = append(s9, 1)  // [1]
```

### Slice Internals (Important!)
```go
// A slice is a struct with 3 fields:
// - Pointer to underlying array
// - Length (len)
// - Capacity (cap)

s := make([]int, 3, 5)
fmt.Println(len(s))  // 3 - current length
fmt.Println(cap(s))  // 5 - capacity before reallocation

// Slice header (conceptually):
// type slice struct {
//     array *[...]T
//     len   int
//     cap   int
// }
```

### Slice Operations

```go
s := []int{10, 20, 30, 40, 50}

// Access
s[0]            // 10
s[len(s)-1]     // 50

// Modify
s[0] = 100

// Length and Capacity
len(s)          // 5
cap(s)          // 5

// Slicing (creates new slice, same backing array!)
s[1:4]          // [20, 30, 40]
s[:3]           // [10, 20, 30]
s[2:]           // [30, 40, 50]
s[:]            // copy of slice header

// ⚠️ Slices share underlying array!
original := []int{1, 2, 3, 4, 5}
slice := original[1:4]  // [2, 3, 4]
slice[0] = 200
fmt.Println(original)   // [1, 200, 3, 4, 5] - modified!
```

### Append
```go
s := []int{1, 2, 3}

// Append elements
s = append(s, 4)           // [1, 2, 3, 4]
s = append(s, 5, 6, 7)     // [1, 2, 3, 4, 5, 6, 7]

// Append another slice
other := []int{8, 9, 10}
s = append(s, other...)    // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

// ⚠️ append may return NEW slice if capacity exceeded
s := make([]int, 3, 3)     // len=3, cap=3
s = append(s, 4)           // New backing array allocated!

// Always reassign: s = append(s, ...)
```

### Copy
```go
// copy() copies elements between slices
src := []int{1, 2, 3}
dst := make([]int, len(src))
copied := copy(dst, src)  // Returns count copied
fmt.Println(dst)          // [1, 2, 3]
fmt.Println(copied)       // 3

// copy() copies min(len(dst), len(src)) elements
small := make([]int, 2)
copy(small, src)          // Only copies 2 elements
fmt.Println(small)        // [1, 2]

// Deep copy a slice
original := []int{1, 2, 3}
clone := make([]int, len(original))
copy(clone, original)
// Now clone is independent

// Or use append trick
clone2 := append([]int{}, original...)
```

### Delete, Insert, and Other Operations

```go
// Delete element at index i
s := []int{1, 2, 3, 4, 5}
i := 2
s = append(s[:i], s[i+1:]...)  // [1, 2, 4, 5]

// Delete preserving order
func remove(s []int, i int) []int {
    return append(s[:i], s[i+1:]...)
}

// Delete without preserving order (faster)
func removeUnordered(s []int, i int) []int {
    s[i] = s[len(s)-1]
    return s[:len(s)-1]
}

// Insert element at index i
s = []int{1, 2, 4, 5}
i = 2
val := 3
s = append(s[:i], append([]int{val}, s[i:]...)...)
// [1, 2, 3, 4, 5]

// Better insert (avoids extra allocation)
func insert(s []int, i int, val int) []int {
    s = append(s, 0)      // Grow by one
    copy(s[i+1:], s[i:])  // Shift right
    s[i] = val
    return s
}

// Pop last element
s := []int{1, 2, 3}
last := s[len(s)-1]
s = s[:len(s)-1]  // [1, 2]

// Push/Unshift front (inefficient!)
s = append([]int{0}, s...)  // [0, 1, 2]

// Reverse
func reverse(s []int) {
    for i, j := 0, len(s)-1; i < j; i, j = i+1, j-1 {
        s[i], s[j] = s[j], s[i]
    }
}

// Filter
func filter(s []int, fn func(int) bool) []int {
    var result []int
    for _, v := range s {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}
evens := filter([]int{1,2,3,4,5}, func(n int) bool { return n%2 == 0 })
```

### Sorting

```go
import "sort"

// Sort ints
nums := []int{5, 2, 8, 1, 9}
sort.Ints(nums)  // [1, 2, 5, 8, 9]

// Sort strings
strs := []string{"banana", "apple", "cherry"}
sort.Strings(strs)  // [apple, banana, cherry]

// Sort floats
floats := []float64{3.14, 1.59, 2.65}
sort.Float64s(floats)

// Reverse sort
sort.Sort(sort.Reverse(sort.IntSlice(nums)))

// Custom sort
type Person struct {
    Name string
    Age  int
}

people := []Person{
    {"Alice", 30},
    {"Bob", 25},
    {"Charlie", 35},
}

// Sort by age
sort.Slice(people, func(i, j int) bool {
    return people[i].Age < people[j].Age
})

// Check if sorted
sort.IntsAreSorted(nums)  // true

// Binary search (must be sorted!)
idx := sort.SearchInts(nums, 5)  // Returns index
```

### Slice of Slices (2D)

```go
// Create 2D slice
rows := 3
cols := 4
matrix := make([][]int, rows)
for i := range matrix {
    matrix[i] = make([]int, cols)
}

// Access
matrix[0][0] = 1

// Initialize with values
matrix := [][]int{
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9},
}

// Iterate
for i, row := range matrix {
    for j, val := range row {
        fmt.Printf("matrix[%d][%d] = %d\n", i, j, val)
    }
}
```

## Comparison with JavaScript

| JS | Go | Notes |
|-----|-----|-------|
| `[]` | `[]int{}` | Must specify type |
| `arr.length` | `len(s)` | Function, not property |
| `arr.push(x)` | `s = append(s, x)` | Must reassign! |
| `arr.pop()` | `s = s[:len(s)-1]` | Manual |
| `arr.shift()` | `s = s[1:]` | Manual |
| `arr.unshift(x)` | `s = append([]int{x}, s...)` | Manual |
| `arr.slice(1,3)` | `s[1:3]` | Same syntax |
| `arr.splice()` | Manual operations | No equivalent |
| `arr.concat(b)` | `append(s, b...)` | Spread required |
| `arr.indexOf(x)` | Manual loop | No built-in |
| `arr.includes(x)` | Manual loop | No built-in |
| `arr.map(fn)` | Manual loop/generic | No built-in |
| `arr.filter(fn)` | Manual loop/generic | No built-in |
| `arr.reduce(fn)` | Manual loop/generic | No built-in |
| `[...arr]` | `append([]int{}, s...)` | Clone |

### Common Patterns

```go
// Check if slice contains element
func contains(s []int, val int) bool {
    for _, v := range s {
        if v == val {
            return true
        }
    }
    return false
}

// Find index of element
func indexOf(s []int, val int) int {
    for i, v := range s {
        if v == val {
            return i
        }
    }
    return -1
}

// Remove duplicates
func unique(s []int) []int {
    seen := make(map[int]bool)
    var result []int
    for _, v := range s {
        if !seen[v] {
            seen[v] = true
            result = append(result, v)
        }
    }
    return result
}

// Sum
func sum(s []int) int {
    total := 0
    for _, v := range s {
        total += v
    }
    return total
}

// Max/Min
func max(s []int) int {
    if len(s) == 0 {
        panic("empty slice")
    }
    m := s[0]
    for _, v := range s[1:] {
        if v > m {
            m = v
        }
    }
    return m
}
```

## Key Takeaways

1. **Use slices, not arrays** - Arrays are rarely used directly
2. **Slices are references** - Modifying a slice affects the underlying array
3. **Always reassign append** - `s = append(s, x)`
4. **Make copies explicitly** - Use `copy()` or `append([]T{}, s...)`
5. **Pre-allocate when size is known** - `make([]T, 0, capacity)` for performance
6. **nil slices are valid** - Can append to nil slices

---
[← Previous: Functions](05-functions.md) | **Next**: [Maps →](07-maps.md)
