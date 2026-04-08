# Backend Best Practices

Whenever altering the Go Engine inside `/backend`, conform to these strict rules:

## 1. Domain Separation
Never import `github.com/gin-gonic/gin` into `internal/services/` or `internal/models/`. 
- **Rule:** Handlers unwrap HTTP context. Services compute logic.

## 2. Sentinel Errors over Strings
Always create Sentinel variables inside your service block:
```go
var ErrTodoNotFound = errors.New("todo not found")
```
Handlers should evaluate via `if err == services.ErrTodoNotFound` rather than parsing error text. 

## 3. Parameterization
Always use parameter-bound inputs natively inside Postgres queries to prevent SQL injections.
```go
// CORRECT
db.Exec("SELECT * FROM todos WHERE item = $1", query)

// WRONG
db.Exec("SELECT * FROM todos WHERE item = " + query)
```

## 4. Environment Variables
Never hardcode configuration values (like `8080`, or Auth Secrets). Utilize the `internal/config/config.go` struct which automatically marshals data from environment overlays.

## 5. Security & Auth Guardrails
Any new features manipulating personal information must be placed strictly behind `middleware.Auth()`, injecting context:
```go
userID := c.MustGet("userID").(uuid.UUID)
```
