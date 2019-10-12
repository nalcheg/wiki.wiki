defer with error handling
```go
defer func() {
    if err := connection.Close(); err != nil {
        log.Printf("%v", err)
    }
}()
```
---
generate mocks with gomock
```bash
mockgen -source=subdirectory/service.go -destination mocks/service_mock.go -package mocks
```