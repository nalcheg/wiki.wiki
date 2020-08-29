https://golangci.com/
```bash
docker run -ti --rm -v `pwd`:/goapp golangci/build-runner golangci-lint -v run
```
---
```bash
CGO_ENABLED=0 GOOS=linux go build -ldflags '-w -s' -a -installsuffix cgo -o executable-file-name ./cmd/main.go
```
---
```bash
go test -coverprofile=cover.out ./...
go tool cover -html=cover.out
```
---
```go
defer func() {
    if err := connection.Close(); err != nil {
        log.Print(err)
    }
}()
```
---
generate mocks with gomock
```bash
mockgen -source=subdirectory/service.go -destination mocks/service_mock.go -package mocks
```