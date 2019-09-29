defer with error handling
```go
defer func() {
    if err := connection.Close(); err != nil {
        log.Printf("%v", err)
    }
}()
```