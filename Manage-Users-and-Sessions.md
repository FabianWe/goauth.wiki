If you've read everything from before you should be well prepared. Simply use `uint64` for [UserKeyType](https://godoc.org/github.com/FabianWe/goauth#UserKeyType), to do this make sure to create a [SQLSessionHandler](https://godoc.org/github.com/FabianWe/goauth#SQLSessionHandler) with `ForceUIDuint`. For example like this:

```go
func NewPostgresSessionController(db *sql.DB, tableName, userIDType string) *SessionController {
	if userIDType == "" {
		userIDType = "BIGINT NOT NULL"
	}
	handler := NewSQLSessionHandler(db, NewPostgresSessionTemplate(), tableName, userIDType, false)
	handler.ForceUIDuint = true
	return NewSessionController(handler)
}
```
Everything should work fine...