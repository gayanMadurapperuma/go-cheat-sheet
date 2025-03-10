# Go Cheat Sheet #1: Introduction & Setup

## What is Go?

Go (Golang) is a statically typed, compiled language designed at Google by Robert Griesemer, Rob Pike, and Ken Thompson. Released in 2009, it's known for:

- **Simplicity**: Clean syntax, minimal keywords (25 total)
- **Performance**: Compiled to machine code (faster than JS/TS)
- **Concurrency**: Built-in goroutines and channels
- **Fast Compilation**: Near-instant build times
- **Garbage Collection**: Automatic memory management
- **Strong Standard Library**: Batteries included

## Go vs JavaScript/TypeScript (Quick Comparison)

| Feature | JavaScript/TypeScript | Go |
|---------|----------------------|-----|
| Typing | Dynamic (TS: Static) | Static |
| Execution | Interpreted/JIT | Compiled |
| Concurrency | Event loop, Promises | Goroutines, Channels |
| Package Manager | npm/yarn | go modules (built-in) |
| Error Handling | try/catch | Explicit error returns |
| Classes | Yes | No (structs + methods) |
| Inheritance | Prototype/Class | Composition |
| Null | null/undefined | nil (only for specific types) |

## Installation

### macOS
```bash
# Using Homebrew
brew install go

# Or download from https://go.dev/dl/
```

### Linux
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install golang-go

# Or download tarball
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz
```

### Windows
Download installer from https://go.dev/dl/

## Environment Setup

### Set GOPATH and GOROOT
Add to your shell config (~/.bashrc, ~/.zshrc):

```bash
export GOROOT=/usr/local/go          # Where Go is installed
export GOPATH=$HOME/go               # Your workspace
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

### Verify Installation
```bash
go version    # go version go1.22.0 linux/amd64
go env        # Shows all Go environment variables
```

## Project Structure

### Modern Go (with modules) - Recommended
```
myproject/
├── go.mod          # Module definition (like package.json)
├── go.sum          # Dependency checksums (like package-lock.json)
├── main.go         # Entry point
├── internal/       # Private packages (can't be imported externally)
│   └── auth/
│       └── auth.go
├── pkg/            # Public packages (can be imported)
│   └── utils/
│       └── utils.go
├── cmd/            # Multiple entry points
│   └── server/
│       └── main.go
└── api/            # API definitions
```

## Your First Go Program

### Initialize a module
```bash
mkdir myproject && cd myproject
go mod init github.com/yourusername/myproject
```

### Create main.go
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go Developer!")
}
```

### Run Your Program
```bash
# Run directly (compile + execute)
go run main.go

# Build executable
go build -o myapp main.go
./myapp

# Install to $GOPATH/bin
go install
```

## Essential Go Commands

```bash
# Running and Building
go run main.go          # Compile and run
go build                # Compile package
go build -o app         # Compile with custom output name
go install              # Compile and install

# Dependencies
go mod init <name>      # Initialize new module
go mod tidy             # Add missing, remove unused deps
go get <package>        # Add dependency
go get -u <package>     # Update dependency
go mod download         # Download dependencies

# Code Quality
go fmt ./...            # Format all code
go vet ./...            # Report suspicious constructs
go test ./...           # Run tests
go test -cover ./...    # Run tests with coverage
go test -bench ./...    # Run benchmarks

# Documentation
go doc <package>        # Show package docs
go doc fmt.Println      # Show specific function docs

# Other
go env                  # Print Go environment
go list -m all          # List all dependencies
go clean                # Remove build artifacts
```

## VS Code Setup (Recommended IDE)

### Install Go Extension
1. Install "Go" extension by Go Team at Google
2. Open Command Palette (Ctrl+Shift+P)
3. Run "Go: Install/Update Tools"
4. Select all tools and install

### Recommended settings.json
```json
{
    "go.useLanguageServer": true,
    "go.lintTool": "golangci-lint",
    "go.lintOnSave": "package",
    "go.formatTool": "goimports",
    "[go]": {
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.organizeImports": true
        }
    }
}
```

## Key Differences from JS/TS to Remember

1. **No semicolons needed** (but valid if used)
2. **Opening brace `{` must be on same line**
3. **Unused variables/imports = compile error**
4. **No implicit type conversion**
5. **Functions can return multiple values**
6. **No classes, only structs with methods**
7. **Exported names start with Capital letter**
8. **No exceptions, errors are values**

## Quick Syntax Preview

```go
package main

import (
    "fmt"
    "strings"
)

// Constants
const Pi = 3.14159

// Variables
var globalVar = "I'm global"

func main() {
    // Short variable declaration (most common)
    name := "Gopher"
    age := 10
    
    // Multiple assignment
    x, y := 1, 2
    
    // If statement
    if age > 5 {
        fmt.Println(name, "is old enough")
    }
    
    // For loop (Go's only loop)
    for i := 0; i < 3; i++ {
        fmt.Println(i)
    }
    
    // Range (like forEach)
    fruits := []string{"apple", "banana", "cherry"}
    for index, fruit := range fruits {
        fmt.Printf("%d: %s\n", index, fruit)
    }
    
    // Functions with multiple returns
    result, err := divide(10, 2)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("Result:", result)
}

// Function with multiple return values
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide by zero")
    }
    return a / b, nil
}
```

---
**Next**: [Variables, Constants & Data Types →](02-variables-types.md)
