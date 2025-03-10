# Go Cheat Sheet #17: JSON & Data Encoding

## JSON Encoding/Decoding

```go
import "encoding/json"

// Basic struct for JSON
type User struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"created_at"`
}
```

## Struct Tags

```go
type Product struct {
    // Rename field in JSON
    ID int `json:"id"`
    
    // Omit if empty (zero value)
    Description string `json:"description,omitempty"`
    
    // Ignore field completely
    InternalCode string `json:"-"`
    
    // String representation for numbers
    Price float64 `json:"price,string"`
    
    // Multiple tags
    Name string `json:"name" validate:"required" db:"product_name"`
}

// What "empty" means for omitempty:
// - numbers: 0
// - strings: ""
// - booleans: false
// - pointers/slices/maps: nil
// - arrays: never omitted (even if all zeros)
```

## Marshal (Encode)

```go
// Struct to JSON
user := User{
    ID:    1,
    Name:  "John",
    Email: "john@example.com",
}

// Marshal to []byte
data, err := json.Marshal(user)
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(data))
// {"id":1,"name":"John","email":"john@example.com","created_at":"..."}

// Pretty print (indented)
data, err := json.MarshalIndent(user, "", "  ")
// {
//   "id": 1,
//   "name": "John",
//   ...
// }

// Encode to io.Writer (e.g., http.ResponseWriter)
json.NewEncoder(w).Encode(user)
```

## Unmarshal (Decode)

```go
// JSON to struct
jsonStr := `{"id": 1, "name": "John", "email": "john@example.com"}`

var user User
err := json.Unmarshal([]byte(jsonStr), &user)
if err != nil {
    log.Fatal(err)
}
fmt.Println(user.Name)  // "John"

// Decode from io.Reader (e.g., http.Request.Body)
var user User
err := json.NewDecoder(r.Body).Decode(&user)

// Decode to map (unknown structure)
var data map[string]interface{}
json.Unmarshal([]byte(jsonStr), &data)

name := data["name"].(string)  // Type assertion required
```

## Working with Unknown JSON

```go
// Using map[string]interface{}
jsonStr := `{"name": "John", "age": 30, "active": true}`

var data map[string]interface{}
json.Unmarshal([]byte(jsonStr), &data)

// Access with type assertions
name := data["name"].(string)
age := data["age"].(float64)  // Numbers are float64!
active := data["active"].(bool)

// Nested objects
jsonStr = `{"user": {"name": "John"}}`
var data map[string]interface{}
json.Unmarshal([]byte(jsonStr), &data)

user := data["user"].(map[string]interface{})
name := user["name"].(string)

// Using json.RawMessage for partial decoding
type Response struct {
    Status string          `json:"status"`
    Data   json.RawMessage `json:"data"`  // Keep as raw JSON
}

var resp Response
json.Unmarshal([]byte(jsonStr), &resp)

// Decode data based on type
if resp.Status == "user" {
    var user User
    json.Unmarshal(resp.Data, &user)
}
```

## Custom JSON Marshaling

```go
// Implement json.Marshaler interface
type Status int

const (
    StatusActive Status = iota
    StatusInactive
)

func (s Status) MarshalJSON() ([]byte, error) {
    var str string
    switch s {
    case StatusActive:
        str = "active"
    case StatusInactive:
        str = "inactive"
    default:
        str = "unknown"
    }
    return json.Marshal(str)
}

func (s *Status) UnmarshalJSON(data []byte) error {
    var str string
    if err := json.Unmarshal(data, &str); err != nil {
        return err
    }
    
    switch str {
    case "active":
        *s = StatusActive
    case "inactive":
        *s = StatusInactive
    default:
        return fmt.Errorf("unknown status: %s", str)
    }
    return nil
}

// Custom time format
type CustomTime struct {
    time.Time
}

const customFormat = "2006-01-02"

func (ct CustomTime) MarshalJSON() ([]byte, error) {
    return json.Marshal(ct.Format(customFormat))
}

func (ct *CustomTime) UnmarshalJSON(data []byte) error {
    var s string
    if err := json.Unmarshal(data, &s); err != nil {
        return err
    }
    t, err := time.Parse(customFormat, s)
    if err != nil {
        return err
    }
    ct.Time = t
    return nil
}
```

## Handling Null and Optional Fields

```go
// Using pointers for nullable fields
type User struct {
    ID       int     `json:"id"`
    Name     string  `json:"name"`
    Nickname *string `json:"nickname"`  // Can be null
    Age      *int    `json:"age"`       // Can be null
}

// JSON with null
jsonStr := `{"id": 1, "name": "John", "nickname": null, "age": 30}`

var user User
json.Unmarshal([]byte(jsonStr), &user)

// Check if field was present and not null
if user.Nickname != nil {
    fmt.Println(*user.Nickname)
}

// Distinguish between missing and null
type UpdateRequest struct {
    Name     *string `json:"name,omitempty"`     // Optional
    Nickname *string `json:"nickname,omitempty"` // Optional
}

// If field is missing in JSON: pointer will be nil
// If field is null in JSON: pointer will be nil (same!)
// If field has value: pointer will point to value

// To distinguish missing from null, use custom type
type NullString struct {
    Value   string
    IsNull  bool
    IsSet   bool
}

func (ns *NullString) UnmarshalJSON(data []byte) error {
    ns.IsSet = true
    if string(data) == "null" {
        ns.IsNull = true
        return nil
    }
    return json.Unmarshal(data, &ns.Value)
}
```

## Streaming JSON

```go
// Encode multiple objects
encoder := json.NewEncoder(w)

for _, item := range items {
    if err := encoder.Encode(item); err != nil {
        return err
    }
}

// Decode stream of objects (newline-delimited JSON)
decoder := json.NewDecoder(r.Body)

for {
    var item Item
    if err := decoder.Decode(&item); err == io.EOF {
        break
    } else if err != nil {
        return err
    }
    process(item)
}

// Decode array element by element (memory efficient)
decoder := json.NewDecoder(r.Body)

// Read opening bracket
token, _ := decoder.Token()  // Should be '['

for decoder.More() {
    var item Item
    if err := decoder.Decode(&item); err != nil {
        return err
    }
    process(item)
}

// Read closing bracket
token, _ = decoder.Token()  // Should be ']'
```

## Validation

```go
// Manual validation
func (u *User) Validate() error {
    if u.Name == "" {
        return errors.New("name is required")
    }
    if u.Email == "" {
        return errors.New("email is required")
    }
    if !isValidEmail(u.Email) {
        return errors.New("invalid email format")
    }
    return nil
}

// With validation library (go-playground/validator)
import "github.com/go-playground/validator/v10"

type User struct {
    Name  string `json:"name" validate:"required,min=2,max=100"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age" validate:"gte=0,lte=150"`
}

var validate = validator.New()

func createUser(w http.ResponseWriter, r *http.Request) {
    var user User
    if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }
    
    if err := validate.Struct(user); err != nil {
        // Extract validation errors
        validationErrors := err.(validator.ValidationErrors)
        http.Error(w, validationErrors.Error(), http.StatusBadRequest)
        return
    }
    
    // User is valid
}
```

## Other Encodings

### XML
```go
import "encoding/xml"

type Person struct {
    XMLName xml.Name `xml:"person"`
    Name    string   `xml:"name"`
    Age     int      `xml:"age,attr"`  // Attribute
    Address Address  `xml:"address"`
}

type Address struct {
    City    string `xml:"city"`
    Country string `xml:"country"`
}

// Marshal
data, _ := xml.MarshalIndent(person, "", "  ")

// Unmarshal
var person Person
xml.Unmarshal(data, &person)
```

### YAML (external package)
```go
import "gopkg.in/yaml.v3"

type Config struct {
    Server struct {
        Port int    `yaml:"port"`
        Host string `yaml:"host"`
    } `yaml:"server"`
    Database struct {
        URL string `yaml:"url"`
    } `yaml:"database"`
}

// Read config file
data, _ := os.ReadFile("config.yaml")

var config Config
yaml.Unmarshal(data, &config)
```

### CSV
```go
import "encoding/csv"

// Read CSV
file, _ := os.Open("data.csv")
defer file.Close()

reader := csv.NewReader(file)
records, _ := reader.ReadAll()

for _, record := range records {
    fmt.Println(record[0], record[1])
}

// Write CSV
file, _ := os.Create("output.csv")
defer file.Close()

writer := csv.NewWriter(file)
defer writer.Flush()

writer.Write([]string{"Name", "Age"})
writer.Write([]string{"John", "30"})
```

### Base64
```go
import "encoding/base64"

// Encode
data := []byte("Hello, World!")
encoded := base64.StdEncoding.EncodeToString(data)
// "SGVsbG8sIFdvcmxkIQ=="

// Decode
decoded, _ := base64.StdEncoding.DecodeString(encoded)
// "Hello, World!"

// URL-safe encoding
urlEncoded := base64.URLEncoding.EncodeToString(data)
```

## Performance Tips

```go
// 1. Reuse encoder/decoder
var encoder = json.NewEncoder(os.Stdout)
for _, item := range items {
    encoder.Encode(item)
}

// 2. Use streaming for large files
decoder := json.NewDecoder(file)
for decoder.More() {
    var item Item
    decoder.Decode(&item)
    process(item)
}

// 3. Consider alternative libraries for performance
// - easyjson (code generation)
// - jsoniter (drop-in replacement)
// - sonic (very fast, uses SIMD)

import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary

// Use same API as encoding/json
data, _ := json.Marshal(user)
json.Unmarshal(data, &user)

// 4. Avoid interface{} when possible
// Specific types are faster than interface{}

// 5. Use json.RawMessage for partial decoding
type Envelope struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"`
}
```

## Common Patterns

```go
// API Response wrapper
type APIResponse struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   *APIError   `json:"error,omitempty"`
}

type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

func respondJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(APIResponse{
        Success: status < 400,
        Data:    data,
    })
}

func respondError(w http.ResponseWriter, status int, code, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(APIResponse{
        Success: false,
        Error: &APIError{
            Code:    code,
            Message: message,
        },
    })
}
```

## Comparison with JavaScript

| JavaScript | Go |
|------------|-----|
| `JSON.stringify(obj)` | `json.Marshal(obj)` |
| `JSON.parse(str)` | `json.Unmarshal([]byte(str), &obj)` |
| Object fields are dynamic | Must define struct or use map |
| `null` handling built-in | Use pointers for nullable fields |
| `Date` auto-converts | Must use time.Time with RFC3339 |

---
[← Previous: HTTP & Web Servers](16-http-web-servers.md) | **Next**: [File I/O & OS Operations →](18-file-io-os.md)
