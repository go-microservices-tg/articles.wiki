В прошлый раз мы добавили возможность конфигурации нашего микросервиса. Там был файл _build.go_, в котором мы определили переменные, устанавливаемые в процессе компиляции.
Задавать значения этим переменным будем при сборке с помощью флага `-ldflags`.

Для удобства составим _Makefile_, в который добавим ещё и цель для генерации файлов из proto:

```makefile
GOPATH=$(shell go env GOPATH)
BIN:=$(CURDIR)/bin

VERSION:= 0.0.1

NOW:=$(shell date +%FT%T%z)
GIT_COMMIT:=$(shell git log --format="%h" -n 1 2> /dev/null)

LDFLAGS=-X 'microservices.go/auth/pkg/config.AppVersion=${VERSION}'\
        -X 'microservices.go/auth/pkg/config.BuildDate=${NOW}'\
        -X 'microservices.go/auth/pkg/config.GitCommit=${GIT_COMMIT}'

.PHONY: build
build:
	go mod tidy -v
	go build -o ${BIN}/auth -ldflags "${LDFLAGS}" ./cmd/auth/main.go

.PHONY: gen-proto
gen-proto:
	protoc -I ./api \
		--go_out=pkg/api           --go_opt=paths=source_relative \
		--go-grpc_out=pkg/api      --go-grpc_opt=paths=source_relative \
		--grpc-gateway_out=pkg/api --grpc-gateway_opt=paths=source_relative \
		--openapiv2_out=pkg/api \
		api/auth_v1/auth_v1.proto

```

Здесь в переменную `LDFLAGS` мы сохранили строку, состоящую из подстановок значений переменных в виде `-X <имя переменной, включая пакет>=<значение>`.
Версию пока будем прописывать в _Makefile_ руками. Улучшим это в дальнейшем.

Теперь для генерации файлов и сборки можно использовать следующие команды:
```bash
$ make gen-proto
$ make build

# Запускаем скомпилированный бинарник
$ ./bin/auth
```

## Добавляем _/version_

Добавим ещё парочку переменных в _pkg/config/build.go_. Дополнительно определим в нём HTTP обработчик, отдающий все эти переменные в виде JSON (дополнительно к expvar):

```go
package config

import (
	"encoding/json"
	"net/http"
	"time"
)

func init() {
	StartTime = time.Now().UTC()
}

// Переменные, задаваемые при компиляции через LDFLAGS=-X
var (
	AppName    string
	AppVersion string
	BuildDate  string
	GitCommit  string
	StartTime  time.Time
)

// Для мониторинга через expvar
func build() any {
	return struct {
		AppName    string
		AppVersion string
		BuildDate  string
		GitCommit  string
		StartTime  string
		Uptime     string
	}{
		AppName:    AppName,
		AppVersion: AppVersion,
		BuildDate:  BuildDate,
		GitCommit:  GitCommit,
		StartTime:  StartTime.Format(time.RFC3339),
		Uptime:     time.Since(StartTime).String(),
	}
}

// Version HTTP handler
var Version = http.HandlerFunc(version)

func version(w http.ResponseWriter, _ *http.Request) {
	b, err := json.Marshal(build())
	if err == nil {
		w.Header().Set("Content-Type", "application/json; charset=utf-8")
		_, _ = w.Write(b)
		return
	}

	// fallback
	_, _ = w.Write([]byte(AppVersion))
}

```

И подключим созданный обработчик в _main.go_ в нашем служебном сервисе:
```go
		// Версия
		r.Handle("/version", config.Version)

```

Собираем, запускаем, любуемся!
