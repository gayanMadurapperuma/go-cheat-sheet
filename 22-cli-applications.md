# Go Cheat Sheet #22: CLI Applications

## Why Go for CLI Tools?

Go is the dominant language for CLI tools because:
- **Single binary**: No runtime dependencies
- **Cross-compilation**: Build for any OS from anywhere
- **Fast startup**: Unlike JVM or interpreted languages
- **Great stdlib**: `flag`, `os`, `exec` packages

Popular Go CLI tools: Docker, Kubernetes (kubectl), Terraform, Hugo, GitHub CLI

## Basic CLI with flag Package

```go
package main

import (
    "flag"
    "fmt"
    "os"
)

func main() {
    // Define flags
    name := flag.String("name", "World", "Name to greet")
    count := flag.Int("count", 1, "Number of greetings")
    verbose := flag.Bool("verbose", false, "Enable verbose output")
    
    // Custom usage message
    flag.Usage = func() {
        fmt.Fprintf(os.Stderr, "Usage: %s [options]\n\nOptions:\n", os.Args[0])
        flag.PrintDefaults()
    }
    
    // Parse flags
    flag.Parse()
    
    // Remaining arguments (after flags)
    args := flag.Args()
    
    if *verbose {
        fmt.Printf("Name: %s, Count: %d, Args: %v\n", *name, *count, args)
    }
    
    for i := 0; i < *count; i++ {
        fmt.Printf("Hello, %s!\n", *name)
    }
}
```

```bash
# Usage
./greet -name=Go -count=3 -verbose
./greet --name Go --count 3
./greet -h  # Show help
```

## Subcommands Pattern

```go
package main

import (
    "flag"
    "fmt"
    "os"
)

func main() {
    if len(os.Args) < 2 {
        fmt.Println("Usage: app <command> [options]")
        fmt.Println("Commands: add, list, delete")
        os.Exit(1)
    }
    
    switch os.Args[1] {
    case "add":
        addCmd := flag.NewFlagSet("add", flag.ExitOnError)
        name := addCmd.String("name", "", "Item name (required)")
        addCmd.Parse(os.Args[2:])
        
        if *name == "" {
            fmt.Println("Error: -name is required")
            addCmd.Usage()
            os.Exit(1)
        }
        fmt.Printf("Adding: %s\n", *name)
        
    case "list":
        listCmd := flag.NewFlagSet("list", flag.ExitOnError)
        all := listCmd.Bool("all", false, "Show all items")
        listCmd.Parse(os.Args[2:])
        
        fmt.Printf("Listing items (all=%v)\n", *all)
        
    case "delete":
        deleteCmd := flag.NewFlagSet("delete", flag.ExitOnError)
        id := deleteCmd.Int("id", 0, "Item ID to delete")
        deleteCmd.Parse(os.Args[2:])
        
        fmt.Printf("Deleting item: %d\n", *id)
        
    default:
        fmt.Printf("Unknown command: %s\n", os.Args[1])
        os.Exit(1)
    }
}
```

## Using Cobra (Industry Standard)

Cobra is used by Kubernetes, Hugo, GitHub CLI, and most major Go CLI tools.

```bash
go get -u github.com/spf13/cobra/cobra
```

### Project Structure
```
mycli/
├── cmd/
│   ├── root.go
│   ├── add.go
│   ├── list.go
│   └── delete.go
├── main.go
└── go.mod
```

### main.go
```go
package main

import "mycli/cmd"

func main() {
    cmd.Execute()
}
```

### cmd/root.go
```go
package cmd

import (
    "fmt"
    "os"
    
    "github.com/spf13/cobra"
    "github.com/spf13/viper"
)

var (
    cfgFile string
    verbose bool
)

var rootCmd = &cobra.Command{
    Use:   "mycli",
    Short: "A brief description of your application",
    Long: `A longer description that spans multiple lines
and provides more detail about your application.`,
    // Run when no subcommand is provided
    Run: func(cmd *cobra.Command, args []string) {
        fmt.Println("Use 'mycli --help' for usage")
    },
}

func Execute() {
    if err := rootCmd.Execute(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}

func init() {
    cobra.OnInitialize(initConfig)
    
    // Persistent flags (available to all subcommands)
    rootCmd.PersistentFlags().StringVar(&cfgFile, "config", "", "config file (default is $HOME/.mycli.yaml)")
    rootCmd.PersistentFlags().BoolVarP(&verbose, "verbose", "v", false, "verbose output")
    
    // Bind to viper for config file support
    viper.BindPFlag("verbose", rootCmd.PersistentFlags().Lookup("verbose"))
}

func initConfig() {
    if cfgFile != "" {
        viper.SetConfigFile(cfgFile)
    } else {
        home, err := os.UserHomeDir()
        cobra.CheckErr(err)
        
        viper.AddConfigPath(home)
        viper.SetConfigType("yaml")
        viper.SetConfigName(".mycli")
    }
    
    viper.AutomaticEnv()  // Read from environment
    
    if err := viper.ReadInConfig(); err == nil {
        if verbose {
            fmt.Println("Using config file:", viper.ConfigFileUsed())
        }
    }
}
```

### cmd/add.go
```go
package cmd

import (
    "fmt"
    
    "github.com/spf13/cobra"
)

var (
    itemName  string
    itemPrice float64
    itemTags  []string
)

var addCmd = &cobra.Command{
    Use:   "add",
    Short: "Add a new item",
    Long:  `Add a new item to the inventory with name, price, and optional tags.`,
    Example: `  mycli add --name "Widget" --price 9.99 --tags "new,featured"
  mycli add -n "Gadget" -p 19.99`,
    Args: cobra.NoArgs,  // No positional arguments
    RunE: func(cmd *cobra.Command, args []string) error {
        if itemName == "" {
            return fmt.Errorf("name is required")
        }
        
        fmt.Printf("Adding item:\n")
        fmt.Printf("  Name:  %s\n", itemName)
        fmt.Printf("  Price: $%.2f\n", itemPrice)
        fmt.Printf("  Tags:  %v\n", itemTags)
        
        // Your logic here
        return nil
    },
}

func init() {
    rootCmd.AddCommand(addCmd)
    
    // Local flags (only for this command)
    addCmd.Flags().StringVarP(&itemName, "name", "n", "", "Item name (required)")
    addCmd.Flags().Float64VarP(&itemPrice, "price", "p", 0, "Item price")
    addCmd.Flags().StringSliceVarP(&itemTags, "tags", "t", []string{}, "Item tags (comma-separated)")
    
    // Mark required
    addCmd.MarkFlagRequired("name")
}
```

### cmd/list.go
```go
package cmd

import (
    "fmt"
    
    "github.com/spf13/cobra"
)

var (
    showAll bool
    limit   int
    format  string
)

var listCmd = &cobra.Command{
    Use:   "list",
    Short: "List all items",
    Aliases: []string{"ls", "l"},  // Short aliases
    Run: func(cmd *cobra.Command, args []string) {
        fmt.Printf("Listing items (all=%v, limit=%d, format=%s)\n", 
            showAll, limit, format)
    },
}

func init() {
    rootCmd.AddCommand(listCmd)
    
    listCmd.Flags().BoolVarP(&showAll, "all", "a", false, "Show all items including archived")
    listCmd.Flags().IntVarP(&limit, "limit", "l", 10, "Maximum items to show")
    listCmd.Flags().StringVarP(&format, "format", "f", "table", "Output format (table, json, yaml)")
}
```

## Interactive Input

```go
import (
    "bufio"
    "fmt"
    "os"
    "strings"
)

// Simple input
func readInput(prompt string) string {
    fmt.Print(prompt)
    reader := bufio.NewReader(os.Stdin)
    input, _ := reader.ReadString('\n')
    return strings.TrimSpace(input)
}

// Confirmation prompt
func confirm(prompt string) bool {
    input := readInput(fmt.Sprintf("%s [y/N]: ", prompt))
    return strings.ToLower(input) == "y" || strings.ToLower(input) == "yes"
}

// Password input (no echo) - requires terminal package
import "golang.org/x/term"

func readPassword(prompt string) (string, error) {
    fmt.Print(prompt)
    password, err := term.ReadPassword(int(os.Stdin.Fd()))
    fmt.Println()  // New line after password
    return string(password), err
}

// Usage
func main() {
    name := readInput("Enter your name: ")
    
    if confirm("Are you sure?") {
        password, _ := readPassword("Enter password: ")
        fmt.Printf("Hello %s, password length: %d\n", name, len(password))
    }
}
```

## Progress and Spinners

```go
import (
    "fmt"
    "time"
)

// Simple progress bar
func progressBar(current, total int, width int) string {
    percent := float64(current) / float64(total)
    filled := int(percent * float64(width))
    bar := strings.Repeat("█", filled) + strings.Repeat("░", width-filled)
    return fmt.Sprintf("[%s] %3.0f%%", bar, percent*100)
}

func main() {
    total := 100
    for i := 0; i <= total; i++ {
        fmt.Printf("\r%s", progressBar(i, total, 40))
        time.Sleep(50 * time.Millisecond)
    }
    fmt.Println()
}

// Spinner
func spinner(done chan bool) {
    chars := []rune{'⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'}
    i := 0
    for {
        select {
        case <-done:
            fmt.Print("\r \r")  // Clear spinner
            return
        default:
            fmt.Printf("\r%c Working...", chars[i%len(chars)])
            i++
            time.Sleep(100 * time.Millisecond)
        }
    }
}

func main() {
    done := make(chan bool)
    go spinner(done)
    
    time.Sleep(3 * time.Second)  // Simulate work
    
    done <- true
    fmt.Println("Done!")
}
```

## Colored Output

```go
// ANSI color codes
const (
    Reset   = "\033[0m"
    Red     = "\033[31m"
    Green   = "\033[32m"
    Yellow  = "\033[33m"
    Blue    = "\033[34m"
    Magenta = "\033[35m"
    Cyan    = "\033[36m"
    White   = "\033[37m"
    Bold    = "\033[1m"
)

func main() {
    fmt.Println(Green + "✓ Success!" + Reset)
    fmt.Println(Red + "✗ Error!" + Reset)
    fmt.Println(Yellow + "⚠ Warning!" + Reset)
    fmt.Println(Bold + Blue + "Info" + Reset)
}

// Or use a library like fatih/color
import "github.com/fatih/color"

func main() {
    color.Green("Success!")
    color.Red("Error!")
    
    success := color.New(color.FgGreen, color.Bold)
    success.Println("Bold green success!")
    
    // Disable color when not terminal
    color.NoColor = !term.IsTerminal(int(os.Stdout.Fd()))
}
```

## Table Output

```go
import (
    "fmt"
    "os"
    "text/tabwriter"
)

func main() {
    // Create tab writer
    w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
    
    // Header
    fmt.Fprintln(w, "ID\tNAME\tPRICE\tSTATUS")
    fmt.Fprintln(w, "--\t----\t-----\t------")
    
    // Data
    items := []struct {
        ID     int
        Name   string
        Price  float64
        Status string
    }{
        {1, "Widget", 9.99, "active"},
        {2, "Gadget", 19.99, "active"},
        {3, "Gizmo", 29.99, "archived"},
    }
    
    for _, item := range items {
        fmt.Fprintf(w, "%d\t%s\t$%.2f\t%s\n", 
            item.ID, item.Name, item.Price, item.Status)
    }
    
    w.Flush()
}

// Output:
// ID  NAME    PRICE   STATUS
// --  ----    -----   ------
// 1   Widget  $9.99   active
// 2   Gadget  $19.99  active
// 3   Gizmo   $29.99  archived
```

## Exit Codes

```go
import "os"

const (
    ExitSuccess         = 0
    ExitError           = 1
    ExitUsageError      = 2
    ExitConfigError     = 3
    ExitPermissionError = 4
)

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, "Error:", err)
        
        switch {
        case errors.Is(err, ErrConfig):
            os.Exit(ExitConfigError)
        case errors.Is(err, os.ErrPermission):
            os.Exit(ExitPermissionError)
        default:
            os.Exit(ExitError)
        }
    }
    
    os.Exit(ExitSuccess)
}
```

## Cross-Compilation

```bash
# Build for different platforms
GOOS=linux GOARCH=amd64 go build -o mycli-linux-amd64
GOOS=darwin GOARCH=amd64 go build -o mycli-darwin-amd64
GOOS=darwin GOARCH=arm64 go build -o mycli-darwin-arm64
GOOS=windows GOARCH=amd64 go build -o mycli-windows-amd64.exe

# Common targets
# linux/amd64, linux/arm64, linux/arm
# darwin/amd64, darwin/arm64 (M1 Macs)
# windows/amd64, windows/386

# Smaller binaries
go build -ldflags="-s -w" -o mycli

# With version info
VERSION=$(git describe --tags)
BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
go build -ldflags="-X main.version=${VERSION} -X main.buildTime=${BUILD_TIME}" -o mycli
```

## Configuration with Viper

```go
import (
    "github.com/spf13/viper"
)

type Config struct {
    Server struct {
        Host string `mapstructure:"host"`
        Port int    `mapstructure:"port"`
    } `mapstructure:"server"`
    Database struct {
        URL string `mapstructure:"url"`
    } `mapstructure:"database"`
    LogLevel string `mapstructure:"log_level"`
}

func loadConfig() (*Config, error) {
    viper.SetConfigName("config")
    viper.SetConfigType("yaml")
    viper.AddConfigPath(".")
    viper.AddConfigPath("$HOME/.mycli")
    viper.AddConfigPath("/etc/mycli")
    
    // Environment variables
    viper.SetEnvPrefix("MYCLI")
    viper.AutomaticEnv()
    
    // Defaults
    viper.SetDefault("server.host", "localhost")
    viper.SetDefault("server.port", 8080)
    viper.SetDefault("log_level", "info")
    
    if err := viper.ReadInConfig(); err != nil {
        if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
            return nil, err
        }
    }
    
    var config Config
    if err := viper.Unmarshal(&config); err != nil {
        return nil, err
    }
    
    return &config, nil
}
```

## Complete CLI Example

```go
// A simple task manager CLI
package main

import (
    "encoding/json"
    "fmt"
    "os"
    "path/filepath"
    "strconv"
    "time"
    
    "github.com/spf13/cobra"
)

type Task struct {
    ID        int       `json:"id"`
    Title     string    `json:"title"`
    Done      bool      `json:"done"`
    CreatedAt time.Time `json:"created_at"`
}

var tasks []Task
var dataFile string

var rootCmd = &cobra.Command{
    Use:   "tasks",
    Short: "A simple task manager",
}

var addCmd = &cobra.Command{
    Use:   "add [title]",
    Short: "Add a new task",
    Args:  cobra.MinimumNArgs(1),
    Run: func(cmd *cobra.Command, args []string) {
        task := Task{
            ID:        len(tasks) + 1,
            Title:     args[0],
            Done:      false,
            CreatedAt: time.Now(),
        }
        tasks = append(tasks, task)
        saveTasks()
        fmt.Printf("✓ Added task #%d: %s\n", task.ID, task.Title)
    },
}

var listCmd = &cobra.Command{
    Use:   "list",
    Short: "List all tasks",
    Run: func(cmd *cobra.Command, args []string) {
        if len(tasks) == 0 {
            fmt.Println("No tasks yet. Add one with: tasks add \"My task\"")
            return
        }
        for _, t := range tasks {
            status := "[ ]"
            if t.Done {
                status = "[✓]"
            }
            fmt.Printf("%s #%d: %s\n", status, t.ID, t.Title)
        }
    },
}

var doneCmd = &cobra.Command{
    Use:   "done [id]",
    Short: "Mark a task as done",
    Args:  cobra.ExactArgs(1),
    Run: func(cmd *cobra.Command, args []string) {
        id, _ := strconv.Atoi(args[0])
        for i := range tasks {
            if tasks[i].ID == id {
                tasks[i].Done = true
                saveTasks()
                fmt.Printf("✓ Completed task #%d\n", id)
                return
            }
        }
        fmt.Printf("Task #%d not found\n", id)
    },
}

func loadTasks() {
    data, err := os.ReadFile(dataFile)
    if err != nil {
        return
    }
    json.Unmarshal(data, &tasks)
}

func saveTasks() {
    data, _ := json.MarshalIndent(tasks, "", "  ")
    os.WriteFile(dataFile, data, 0644)
}

func main() {
    home, _ := os.UserHomeDir()
    dataFile = filepath.Join(home, ".tasks.json")
    
    loadTasks()
    
    rootCmd.AddCommand(addCmd, listCmd, doneCmd)
    rootCmd.Execute()
}
```

---
[← Previous: Building REST APIs](21-building-rest-apis.md) | **Next**: [Logging & Observability →](23-logging-observability.md)
