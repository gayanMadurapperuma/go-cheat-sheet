# Go Cheat Sheet #18: File I/O & OS Operations

## Reading Files

### Read Entire File
```go
import (
    "os"
    "io"
)

// Simplest way (Go 1.16+)
data, err := os.ReadFile("file.txt")
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(data))

// Using os.Open
file, err := os.Open("file.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()  // Always close!

data, err := io.ReadAll(file)
if err != nil {
    log.Fatal(err)
}
```

### Read Line by Line
```go
import "bufio"

file, err := os.Open("file.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

scanner := bufio.NewScanner(file)
for scanner.Scan() {
    line := scanner.Text()
    fmt.Println(line)
}

if err := scanner.Err(); err != nil {
    log.Fatal(err)
}

// For very long lines, increase buffer
scanner := bufio.NewScanner(file)
buf := make([]byte, 0, 64*1024)
scanner.Buffer(buf, 1024*1024)  // 1MB max line
```

### Read Chunks
```go
file, _ := os.Open("large_file.bin")
defer file.Close()

buf := make([]byte, 4096)  // 4KB buffer

for {
    n, err := file.Read(buf)
    if err == io.EOF {
        break
    }
    if err != nil {
        log.Fatal(err)
    }
    
    // Process buf[:n]
    process(buf[:n])
}
```

## Writing Files

### Write Entire File
```go
// Simplest way (Go 1.16+)
data := []byte("Hello, World!")
err := os.WriteFile("output.txt", data, 0644)
if err != nil {
    log.Fatal(err)
}

// Using os.Create (truncates if exists)
file, err := os.Create("output.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

_, err = file.WriteString("Hello, World!")
// or
_, err = file.Write([]byte("Hello, World!"))
```

### Append to File
```go
file, err := os.OpenFile("output.txt", 
    os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
if err != nil {
    log.Fatal(err)
}
defer file.Close()

_, err = file.WriteString("New line\n")
```

### Buffered Writing
```go
file, _ := os.Create("output.txt")
defer file.Close()

writer := bufio.NewWriter(file)

for i := 0; i < 1000; i++ {
    writer.WriteString(fmt.Sprintf("Line %d\n", i))
}

// Don't forget to flush!
writer.Flush()
```

### Using fmt for Writing
```go
file, _ := os.Create("output.txt")
defer file.Close()

fmt.Fprintf(file, "Name: %s, Age: %d\n", name, age)
fmt.Fprintln(file, "Another line")
```

## File Operations

### Check If File Exists
```go
func fileExists(path string) bool {
    _, err := os.Stat(path)
    return !os.IsNotExist(err)
}

// More detailed
func checkFile(path string) error {
    info, err := os.Stat(path)
    if os.IsNotExist(err) {
        return fmt.Errorf("file does not exist")
    }
    if err != nil {
        return err
    }
    if info.IsDir() {
        return fmt.Errorf("path is a directory")
    }
    return nil
}
```

### File Info
```go
info, err := os.Stat("file.txt")
if err != nil {
    log.Fatal(err)
}

fmt.Println("Name:", info.Name())
fmt.Println("Size:", info.Size())
fmt.Println("Mode:", info.Mode())
fmt.Println("ModTime:", info.ModTime())
fmt.Println("IsDir:", info.IsDir())
```

### Copy File
```go
func copyFile(src, dst string) error {
    source, err := os.Open(src)
    if err != nil {
        return err
    }
    defer source.Close()
    
    destination, err := os.Create(dst)
    if err != nil {
        return err
    }
    defer destination.Close()
    
    _, err = io.Copy(destination, source)
    return err
}
```

### Move/Rename File
```go
err := os.Rename("old.txt", "new.txt")
// Works for moving too (same filesystem)
err := os.Rename("old/path/file.txt", "new/path/file.txt")
```

### Delete File
```go
err := os.Remove("file.txt")

// Remove directory and contents
err := os.RemoveAll("directory")
```

### Permissions
```go
// Change permissions
err := os.Chmod("file.txt", 0755)

// Change owner (Unix)
err := os.Chown("file.txt", uid, gid)
```

## Directory Operations

### Create Directory
```go
// Single directory
err := os.Mkdir("dirname", 0755)

// Nested directories (like mkdir -p)
err := os.MkdirAll("path/to/dir", 0755)
```

### List Directory
```go
// Simple list
entries, err := os.ReadDir(".")
if err != nil {
    log.Fatal(err)
}

for _, entry := range entries {
    fmt.Println(entry.Name(), entry.IsDir())
}

// With file info
for _, entry := range entries {
    info, _ := entry.Info()
    fmt.Printf("%s %d\n", entry.Name(), info.Size())
}
```

### Walk Directory Tree
```go
import "path/filepath"

err := filepath.Walk(".", func(path string, info os.FileInfo, err error) error {
    if err != nil {
        return err
    }
    
    fmt.Println(path, info.Size())
    return nil
})

// WalkDir is faster (Go 1.16+)
err := filepath.WalkDir(".", func(path string, d fs.DirEntry, err error) error {
    if err != nil {
        return err
    }
    
    if d.IsDir() && d.Name() == "node_modules" {
        return filepath.SkipDir  // Skip this directory
    }
    
    fmt.Println(path)
    return nil
})
```

### Current Directory
```go
// Get current directory
cwd, err := os.Getwd()

// Change directory
err := os.Chdir("/path/to/dir")
```

## Path Manipulation

```go
import "path/filepath"

// Join paths (handles separators)
path := filepath.Join("dir", "subdir", "file.txt")
// "dir/subdir/file.txt" (Unix) or "dir\subdir\file.txt" (Windows)

// Get directory
dir := filepath.Dir("/path/to/file.txt")  // "/path/to"

// Get filename
name := filepath.Base("/path/to/file.txt")  // "file.txt"

// Get extension
ext := filepath.Ext("file.txt")  // ".txt"

// Split path
dir, file := filepath.Split("/path/to/file.txt")
// dir = "/path/to/", file = "file.txt"

// Clean path (remove . and ..)
clean := filepath.Clean("./dir/../other/./file.txt")
// "other/file.txt"

// Absolute path
abs, err := filepath.Abs("relative/path")

// Check if absolute
isAbs := filepath.IsAbs("/path/to/file")  // true

// Match pattern (glob)
matched, _ := filepath.Match("*.txt", "file.txt")  // true

// Find matching files
files, _ := filepath.Glob("*.go")  // []string of matching files
```

## Temporary Files and Directories

```go
// Temp file
file, err := os.CreateTemp("", "prefix-*.txt")
if err != nil {
    log.Fatal(err)
}
defer os.Remove(file.Name())  // Clean up
defer file.Close()

fmt.Println("Temp file:", file.Name())
file.WriteString("temporary data")

// Temp directory
dir, err := os.MkdirTemp("", "prefix-")
if err != nil {
    log.Fatal(err)
}
defer os.RemoveAll(dir)

fmt.Println("Temp dir:", dir)
```

## Environment Variables

```go
// Get
value := os.Getenv("HOME")
value, exists := os.LookupEnv("MY_VAR")

// Set
os.Setenv("MY_VAR", "value")

// Unset
os.Unsetenv("MY_VAR")

// Get all
for _, env := range os.Environ() {
    fmt.Println(env)  // "KEY=value"
}

// Expand $VAR in string
expanded := os.ExpandEnv("Home is $HOME")
```

## Executing Commands

```go
import "os/exec"

// Simple command
output, err := exec.Command("ls", "-la").Output()
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(output))

// With more control
cmd := exec.Command("grep", "pattern", "file.txt")
cmd.Dir = "/path/to/run/in"
cmd.Env = append(os.Environ(), "MY_VAR=value")

// Capture stdout and stderr
var stdout, stderr bytes.Buffer
cmd.Stdout = &stdout
cmd.Stderr = &stderr

err := cmd.Run()
if err != nil {
    log.Printf("Error: %v, stderr: %s", err, stderr.String())
}
fmt.Println(stdout.String())

// Check exit code
if exitErr, ok := err.(*exec.ExitError); ok {
    fmt.Println("Exit code:", exitErr.ExitCode())
}

// Pipe stdin
cmd := exec.Command("cat")
cmd.Stdin = strings.NewReader("input data")
output, _ := cmd.Output()

// Combined output
output, err := exec.Command("ls").CombinedOutput()  // stdout + stderr
```

## Working with Processes

```go
// Current process
pid := os.Getpid()
ppid := os.Getppid()

// Exit
os.Exit(1)  // Exit with code 1

// Handle signals
sigCh := make(chan os.Signal, 1)
signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)

go func() {
    sig := <-sigCh
    fmt.Println("Received:", sig)
    cleanup()
    os.Exit(0)
}()

// Command line arguments
args := os.Args  // []string, args[0] is program name
```

## Embedded Files (Go 1.16+)

```go
import "embed"

// Embed single file
//go:embed config.json
var configFile []byte

// Embed multiple files
//go:embed templates/*.html
var templates embed.FS

// Embed directory
//go:embed static/*
var staticFiles embed.FS

// Usage
func main() {
    // Read embedded file
    data, _ := staticFiles.ReadFile("static/style.css")
    
    // Use with http.FileServer
    http.Handle("/static/", http.FileServer(http.FS(staticFiles)))
    
    // Walk embedded files
    fs.WalkDir(staticFiles, ".", func(path string, d fs.DirEntry, err error) error {
        fmt.Println(path)
        return nil
    })
}
```

## Common Patterns

### Config File Loading
```go
func loadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("read config: %w", err)
    }
    
    var config Config
    if err := json.Unmarshal(data, &config); err != nil {
        return nil, fmt.Errorf("parse config: %w", err)
    }
    
    return &config, nil
}
```

### Log File Rotation
```go
func openLogFile(path string) (*os.File, error) {
    return os.OpenFile(path,
        os.O_APPEND|os.O_CREATE|os.O_WRONLY,
        0644)
}

// Simple rotation
func rotateLog(path string) error {
    backup := path + "." + time.Now().Format("2006-01-02")
    return os.Rename(path, backup)
}
```

### Safe File Writing (Atomic)
```go
func writeFileAtomic(path string, data []byte) error {
    // Write to temp file first
    tmp := path + ".tmp"
    if err := os.WriteFile(tmp, data, 0644); err != nil {
        return err
    }
    
    // Rename atomically
    return os.Rename(tmp, path)
}
```

## Comparison with Node.js

| Node.js | Go |
|---------|-----|
| `fs.readFile()` | `os.ReadFile()` |
| `fs.writeFile()` | `os.WriteFile()` |
| `fs.appendFile()` | `os.OpenFile()` with `O_APPEND` |
| `fs.readdir()` | `os.ReadDir()` |
| `fs.stat()` | `os.Stat()` |
| `fs.mkdir()` | `os.Mkdir()` / `os.MkdirAll()` |
| `path.join()` | `filepath.Join()` |
| `path.dirname()` | `filepath.Dir()` |
| `process.env` | `os.Getenv()` |
| `child_process.exec()` | `exec.Command()` |

---
[← Previous: JSON & Data Encoding](17-json-encoding.md) | **Next**: [Database Access →](19-database-access.md)
