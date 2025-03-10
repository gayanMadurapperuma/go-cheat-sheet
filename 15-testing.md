# Go Cheat Sheet #15: Testing in Go

## Testing Philosophy

Go has built-in testing support - no external frameworks needed. Testing is a first-class citizen.

```bash
# File naming convention
mycode.go      # Source code
mycode_test.go # Test file (same package)
```

## Basic Test

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}

func Divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

```go
// math_test.go
package math

import "testing"

// Test function must start with Test and take *testing.T
func TestAdd(t *testing.T) {
    result := Add(2, 3)
    expected := 5
    
    if result != expected {
        t.Errorf("Add(2, 3) = %d; want %d", result, expected)
    }
}

// Test error cases
func TestDivide(t *testing.T) {
    result, err := Divide(10, 2)
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if result != 5 {
        t.Errorf("Divide(10, 2) = %d; want 5", result)
    }
}

func TestDivideByZero(t *testing.T) {
    _, err := Divide(10, 0)
    if err == nil {
        t.Error("expected error for division by zero")
    }
}
```

## Running Tests

```bash
# Run all tests in current directory
go test

# Run with verbose output
go test -v

# Run all tests recursively
go test ./...

# Run specific test
go test -run TestAdd

# Run tests matching pattern
go test -run "TestDivide.*"

# Run with coverage
go test -cover

# Generate coverage report
go test -coverprofile=coverage.out
go tool cover -html=coverage.out

# Run with race detector
go test -race ./...

# Run benchmarks
go test -bench=.

# Set timeout
go test -timeout 30s
```

## Table-Driven Tests

The idiomatic way to test multiple cases.

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive numbers", 2, 3, 5},
        {"negative numbers", -2, -3, -5},
        {"mixed numbers", -2, 3, 1},
        {"zeros", 0, 0, 0},
        {"large numbers", 1000000, 2000000, 3000000},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d", 
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}

// With error cases
func TestDivide(t *testing.T) {
    tests := []struct {
        name      string
        a, b      int
        expected  int
        wantErr   bool
    }{
        {"normal division", 10, 2, 5, false},
        {"integer division", 7, 2, 3, false},
        {"divide by zero", 10, 0, 0, true},
        {"negative divisor", 10, -2, -5, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := Divide(tt.a, tt.b)
            
            if tt.wantErr {
                if err == nil {
                    t.Error("expected error, got nil")
                }
                return
            }
            
            if err != nil {
                t.Errorf("unexpected error: %v", err)
                return
            }
            
            if result != tt.expected {
                t.Errorf("got %d; want %d", result, tt.expected)
            }
        })
    }
}
```

## Test Helpers

```go
// Helper function - call t.Helper() to improve error reporting
func assertEqual(t *testing.T, got, want interface{}) {
    t.Helper()  // Marks this as helper, errors point to caller
    if got != want {
        t.Errorf("got %v; want %v", got, want)
    }
}

func assertNoError(t *testing.T, err error) {
    t.Helper()
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
}

func assertError(t *testing.T, err error) {
    t.Helper()
    if err == nil {
        t.Fatal("expected error, got nil")
    }
}

// Usage
func TestWithHelpers(t *testing.T) {
    result, err := SomeFunction()
    assertNoError(t, err)
    assertEqual(t, result, "expected")
}
```

## Setup and Teardown

```go
// Setup/Teardown for each test
func TestWithSetup(t *testing.T) {
    // Setup
    db := setupTestDB(t)
    
    // Teardown (runs even if test fails)
    t.Cleanup(func() {
        db.Close()
    })
    
    // Test code
    // ...
}

// Setup/Teardown for all tests in package
func TestMain(m *testing.M) {
    // Setup before all tests
    setup()
    
    // Run tests
    code := m.Run()
    
    // Teardown after all tests
    teardown()
    
    os.Exit(code)
}

// Parallel tests with shared setup
func TestParallel(t *testing.T) {
    // Setup once
    db := setupTestDB(t)
    t.Cleanup(func() { db.Close() })
    
    t.Run("test1", func(t *testing.T) {
        t.Parallel()  // Run in parallel
        // ...
    })
    
    t.Run("test2", func(t *testing.T) {
        t.Parallel()
        // ...
    })
}
```

## Testing HTTP Handlers

```go
import (
    "net/http"
    "net/http/httptest"
    "testing"
)

// Handler to test
func HelloHandler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "World"
    }
    fmt.Fprintf(w, "Hello, %s!", name)
}

func TestHelloHandler(t *testing.T) {
    tests := []struct {
        name       string
        query      string
        wantStatus int
        wantBody   string
    }{
        {"default", "", http.StatusOK, "Hello, World!"},
        {"with name", "?name=Go", http.StatusOK, "Hello, Go!"},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Create request
            req := httptest.NewRequest("GET", "/hello"+tt.query, nil)
            
            // Create response recorder
            rec := httptest.NewRecorder()
            
            // Call handler
            HelloHandler(rec, req)
            
            // Check status
            if rec.Code != tt.wantStatus {
                t.Errorf("status = %d; want %d", rec.Code, tt.wantStatus)
            }
            
            // Check body
            if rec.Body.String() != tt.wantBody {
                t.Errorf("body = %q; want %q", rec.Body.String(), tt.wantBody)
            }
        })
    }
}

// Testing with JSON body
func TestCreateUserHandler(t *testing.T) {
    body := `{"name": "John", "email": "john@example.com"}`
    
    req := httptest.NewRequest("POST", "/users", strings.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    
    rec := httptest.NewRecorder()
    
    CreateUserHandler(rec, req)
    
    if rec.Code != http.StatusCreated {
        t.Errorf("status = %d; want %d", rec.Code, http.StatusCreated)
    }
    
    // Parse response
    var response map[string]interface{}
    json.Unmarshal(rec.Body.Bytes(), &response)
    
    if response["name"] != "John" {
        t.Errorf("name = %v; want John", response["name"])
    }
}

// Test entire server
func TestServer(t *testing.T) {
    // Create server
    server := httptest.NewServer(http.HandlerFunc(HelloHandler))
    defer server.Close()
    
    // Make real HTTP request
    resp, err := http.Get(server.URL + "/hello?name=Test")
    if err != nil {
        t.Fatal(err)
    }
    defer resp.Body.Close()
    
    body, _ := io.ReadAll(resp.Body)
    if string(body) != "Hello, Test!" {
        t.Errorf("got %q", body)
    }
}
```

## Mocking with Interfaces

```go
// Define interface for dependency
type UserRepository interface {
    GetByID(ctx context.Context, id string) (*User, error)
    Create(ctx context.Context, user *User) error
}

// Service that depends on interface
type UserService struct {
    repo UserRepository
}

func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    return s.repo.GetByID(ctx, id)
}

// Mock implementation for testing
type MockUserRepository struct {
    users map[string]*User
    err   error
}

func NewMockUserRepo() *MockUserRepository {
    return &MockUserRepository{
        users: make(map[string]*User),
    }
}

func (m *MockUserRepository) GetByID(ctx context.Context, id string) (*User, error) {
    if m.err != nil {
        return nil, m.err
    }
    user, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return user, nil
}

func (m *MockUserRepository) Create(ctx context.Context, user *User) error {
    if m.err != nil {
        return m.err
    }
    m.users[user.ID] = user
    return nil
}

// Test with mock
func TestUserService_GetUser(t *testing.T) {
    // Setup mock
    mockRepo := NewMockUserRepo()
    mockRepo.users["user-1"] = &User{ID: "user-1", Name: "John"}
    
    service := &UserService{repo: mockRepo}
    
    // Test success case
    user, err := service.GetUser(context.Background(), "user-1")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if user.Name != "John" {
        t.Errorf("name = %s; want John", user.Name)
    }
    
    // Test not found
    _, err = service.GetUser(context.Background(), "nonexistent")
    if err != ErrNotFound {
        t.Errorf("expected ErrNotFound, got %v", err)
    }
}

// Test error path
func TestUserService_GetUser_Error(t *testing.T) {
    mockRepo := NewMockUserRepo()
    mockRepo.err = errors.New("database error")
    
    service := &UserService{repo: mockRepo}
    
    _, err := service.GetUser(context.Background(), "user-1")
    if err == nil {
        t.Error("expected error")
    }
}
```

## Benchmarks

```go
// Benchmark function must start with Benchmark
func BenchmarkAdd(b *testing.B) {
    // b.N is set by the testing framework
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}

// Benchmark with setup
func BenchmarkProcess(b *testing.B) {
    // Setup (not timed)
    data := generateTestData(1000)
    
    b.ResetTimer()  // Reset timer after setup
    
    for i := 0; i < b.N; i++ {
        Process(data)
    }
}

// Benchmark with different sizes
func BenchmarkSort(b *testing.B) {
    sizes := []int{100, 1000, 10000}
    
    for _, size := range sizes {
        b.Run(fmt.Sprintf("size-%d", size), func(b *testing.B) {
            data := generateRandomSlice(size)
            b.ResetTimer()
            
            for i := 0; i < b.N; i++ {
                // Create copy so each iteration starts fresh
                copy := make([]int, len(data))
                copy(copy, data)
                sort.Ints(copy)
            }
        })
    }
}

// Report allocations
func BenchmarkWithAllocs(b *testing.B) {
    b.ReportAllocs()  // Report memory allocations
    
    for i := 0; i < b.N; i++ {
        _ = make([]int, 1000)
    }
}

// Parallel benchmark
func BenchmarkParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            SomeFunction()
        }
    })
}
```

```bash
# Run benchmarks
go test -bench=.

# Run specific benchmark
go test -bench=BenchmarkAdd

# With memory stats
go test -bench=. -benchmem

# Run for longer
go test -bench=. -benchtime=5s

# Compare benchmarks (using benchstat)
go test -bench=. -count=10 > old.txt
# Make changes
go test -bench=. -count=10 > new.txt
benchstat old.txt new.txt
```

## Test Coverage

```bash
# Show coverage percentage
go test -cover

# Generate coverage profile
go test -coverprofile=coverage.out

# View coverage in browser
go tool cover -html=coverage.out

# View coverage by function
go tool cover -func=coverage.out

# Coverage for specific packages
go test -coverprofile=coverage.out ./...
```

```go
// Coverage modes
// -covermode=set    (default) did statement run? (boolean)
// -covermode=count  how many times did statement run?
// -covermode=atomic like count, but safe for parallel tests
```

## Testing with Files

```go
// Use testdata directory (ignored by go build)
func TestReadConfig(t *testing.T) {
    // testdata/config.json is automatically available
    config, err := ReadConfig("testdata/config.json")
    if err != nil {
        t.Fatal(err)
    }
    // ...
}

// Create temp files
func TestWriteFile(t *testing.T) {
    // Create temp directory
    dir := t.TempDir()  // Automatically cleaned up
    
    path := filepath.Join(dir, "test.txt")
    
    err := WriteFile(path, "content")
    if err != nil {
        t.Fatal(err)
    }
    
    // Verify
    data, _ := os.ReadFile(path)
    if string(data) != "content" {
        t.Error("file content mismatch")
    }
}
```

## Testing Timeouts and Context

```go
func TestWithTimeout(t *testing.T) {
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()
    
    err := slowOperation(ctx)
    
    if err != context.DeadlineExceeded {
        t.Errorf("expected timeout, got %v", err)
    }
}

func TestCancellation(t *testing.T) {
    ctx, cancel := context.WithCancel(context.Background())
    
    // Start operation
    done := make(chan error)
    go func() {
        done <- longOperation(ctx)
    }()
    
    // Cancel after short delay
    time.Sleep(10 * time.Millisecond)
    cancel()
    
    // Check result
    err := <-done
    if err != context.Canceled {
        t.Errorf("expected canceled, got %v", err)
    }
}
```

## Example Tests (Documentation)

```go
// Example functions appear in godoc
func ExampleAdd() {
    result := Add(2, 3)
    fmt.Println(result)
    // Output: 5
}

func ExampleUser_FullName() {
    u := User{FirstName: "John", LastName: "Doe"}
    fmt.Println(u.FullName())
    // Output: John Doe
}

// Unordered output
func ExampleShuffle() {
    items := []string{"a", "b", "c"}
    shuffled := Shuffle(items)
    for _, item := range shuffled {
        fmt.Println(item)
    }
    // Unordered output:
    // a
    // b
    // c
}
```

## Fuzz Testing (Go 1.18+)

```go
// Fuzz testing finds edge cases automatically
func FuzzReverse(f *testing.F) {
    // Add seed corpus
    f.Add("hello")
    f.Add("")
    f.Add("12345")
    
    f.Fuzz(func(t *testing.T, s string) {
        // Property: reversing twice should give original
        rev := Reverse(s)
        doubleRev := Reverse(rev)
        
        if s != doubleRev {
            t.Errorf("Reverse(Reverse(%q)) = %q", s, doubleRev)
        }
        
        // Property: length should be preserved
        if len(rev) != len(s) {
            t.Errorf("len mismatch")
        }
    })
}
```

```bash
# Run fuzz tests
go test -fuzz=FuzzReverse

# Run for specific duration
go test -fuzz=FuzzReverse -fuzztime=30s
```

## Comparison with JS Testing

| JavaScript (Jest) | Go |
|-------------------|-----|
| `describe()` | `t.Run()` |
| `it()` / `test()` | `func TestXxx(t *testing.T)` |
| `beforeEach()` | Setup in test or `t.Cleanup()` |
| `afterEach()` | `t.Cleanup()` |
| `beforeAll()` | `TestMain()` |
| `expect().toBe()` | `if got != want { t.Error() }` |
| `jest.mock()` | Interface + mock implementation |
| Coverage: `--coverage` | `go test -cover` |

---
[← Previous: Advanced Concurrency Patterns](14-advanced-concurrency.md) | **Next**: [HTTP & Web Servers →](16-http-web-servers.md)
