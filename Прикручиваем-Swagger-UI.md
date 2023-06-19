## Генерируем swagger.json

Плагин gRPC-Gateway позволяет сгенерировать не только HTTP reverse proxy для нашего микросервиса, но также сгенерировать JSON описание в формате OpenAPI.

Описание API сервиса в формате OpenAPI позволяет не только документировать, но и генерировать HTTP клиенты на разных языках. Нас больше интересует возможность использования такого описания в Swagger UI - интерактивном веб-клиенте.

В Swagger UI мы можем не только видеть описание API нашего сервиса, но и выполнять запросы к нему.

![img](https://github.com/go-microservices-tg/articles/assets/136714020/6baca9e5-2235-4c86-b970-789cdbf0b9e4)

Сгенерируем описание API нашего микросервиса в формате OpenAPI. Для этого в команде запуска компилятора `protoc` из предыдущей статьи добавим `--openapiv2_out=pkg/api`:
```bash
$ protoc -I ./api \
    --go_out=pkg/api           --go_opt=paths=source_relative \
    --go-grpc_out=pkg/api      --go-grpc_opt=paths=source_relative \
    --grpc-gateway_out=pkg/api --grpc-gateway_opt=paths=source_relative \
    --openapiv2_out=pkg/api \
    api/auth_v1/auth_v1.proto
```

После выполнения этой команды у нас появится файл _pkg/api/auth_v1/auth_v1.swagger.json_ (если вы используете продукты JetBrains, то этот файл можно просмотреть не только в виде JSON, но и в виде SwaggerUI).

Поправим немного это описание, но не напрямую в сгенерированном JSON файле, а с помощью аннотаций в proto файле нашего микросервиса. Для этого придётся ещё немного пошаманить с зависимостями. Нам нужны эти два файла в проекте:
- [_protoc-gen-openapiv2/options/annotations.proto_](https://github.com/grpc-ecosystem/grpc-gateway/blob/main/protoc-gen-openapiv2/options/annotations.proto)
- [_protoc-gen-openapiv2/options/openapiv2.proto_](https://github.com/grpc-ecosystem/grpc-gateway/blob/main/protoc-gen-openapiv2/options/openapiv2.proto)
```bash
$ cd $HOME/microservices.go/auth
$ mkdir -p ./api/protoc-gen-openapiv2/options
$ cd ./api/protoc-gen-openapiv2/options
$ wget https://raw.githubusercontent.com/grpc-ecosystem/grpc-gateway/main/protoc-gen-openapiv2/options/annotations.proto
$ wget https://raw.githubusercontent.com/grpc-ecosystem/grpc-gateway/main/protoc-gen-openapiv2/options/openapiv2.proto
```

Теперь структура нашего проекта выглядит так:
```bash
.
├── api
│   ├── auth_v1
│   │   └── auth_v1.proto
│   ├── google
│   │   └── api
│   │       ├── annotations.proto
│   │       └── http.proto
│   └── protoc-gen-openapiv2
│       └── options
│           ├── annotations.proto
│           └── openapiv2.proto
├── cmd
│   ├── auth
│   │   └── main.go
│   └── client
│       └── main.go
├── go.mod
├── go.sum
├── internal
│   └── app
│       └── auth_v1
│           └── service.go
└── pkg
    └── api
        └── auth_v1
            ├── auth_v1_grpc.pb.go
            ├── auth_v1.pb.go
            ├── auth_v1.pb.gw.go
            └── auth_v1.swagger.json

15 directories, 14 files

```

Добавим аннотации в наш proto файл с аннотациями:
```proto
syntax = "proto3";

package microservices.go.auth.v1;

option go_package = "microservices.go/auth/pkg/api/auth_v1";

import "google/api/annotations.proto";
import "protoc-gen-openapiv2/options/annotations.proto";

option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_swagger) = {
    info: {
        title: "Auth - сервис авторизации"
        version: "0.0.1"
    };
    schemes: [HTTP,HTTPS]
    consumes: "application/json"
    produces: "application/json"

    security_definitions: {
        security: {
            key: "Authorization";
            value: {
                type: TYPE_API_KEY;
                in: IN_HEADER;
                name: "Authorization";
            }
        };
    };
    security: {
        security_requirement: {
            key: "Authorization";
            value: {};
        };
    };
};

service Auth {
    rpc Authorize(AuthorizeRequest) returns (AuthorizeResponse) {
        option (google.api.http) = {
            get: "/v1/authorize"
        };
        option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
            summary: "Авторизует клиента";
        };
    }
}

message AuthorizeRequest {}

message AuthorizeResponse {}
```

## Встраиваем Swagger UI

Скачиваем отсюда - https://swagger.io/tools/swagger-ui/download/ (нам нужна только директория _dist_). Копируем её в _pkg/swagger-ui_:
```bash
$ cd $HOME/microservices.go/auth
$ mkdir -p ./pkg/swagger-ui # Копируем dist сюда
```

Сразу же отредактируем файл _pkg/swagger-ui/dist/swagger-initializer.js_, заменим https://petstore.swagger.io/v2/swagger.json на _/swagger.json_ (параметр url).

Создадим файл _pkg/swagger.go_:
```go
package pkg

import (
	_ "embed"
	"encoding/json"
)

//go:embed api/auth_v1/auth_v1.swagger.json
var swaggerJSON []byte

func SwaggerJSON(addr string) []byte {
	var m map[string]interface{}
	err := json.Unmarshal(swaggerJSON, &m)
	if err != nil {
		return swaggerJSON
	}

	m["host"] = addr
	b, err := json.Marshal(m)
	if err != nil {
		return swaggerJSON
	}
	return b
}

```

Что здесь происходит:
- встраиваем содержимое указанного файла в переменную `swaggerJSON` в виде массива байт
- создаём функцию, которая добавляет в описание (подменяет) параметр host, куда мы передадим адрес нашей reverse proxy

Создадим ещё один файл, _pkg/swagger-ui/swagger.go_:

```go
package swagger_ui

import (
	"embed"
	"net/http"

	"github.com/rs/cors"
)

//go:embed dist/*
var fs embed.FS

// SwaggerUI HTTP handler
func SwaggerUI(swaggerJSON []byte) http.Handler {
	handler := http.FileServer(http.FS(fs))
	return cors.Default().Handler(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.URL.Path == "/swagger.json" && r.Method == http.MethodGet {
			_, _ = w.Write(swaggerJSON)
			return
		}
		handler.ServeHTTP(w, r)
	}))
}

```

Здесь есть три момента:
- мы встраиваем содержимое директории _dist_ в виде файловой системы, расположенной в оперативной памяти
- мы создали HTTP обработчик, отдающий содержимое этой файловой системы, а также содержимое файла _/swagger.json_, который мы встраивали в переменную чуть выше
- по-быстрому прикрутили простейшие CORS

Наконец, модифицируем код в файле _main.go_, добавим ещё один HTTP сервер, который будет обрабатывать запросы к Swagger UI и никак не будет пересекаться с reverse proxy нашего микросервиса.
```go
// Добавляем в импорты новые пакеты
import (
	"microservices.go/auth/pkg"
    swgger_ui "microservices.go/auth/pkg/swagger-ui"
)

    // Добавляем в main() запуск нового HTTP сервера в отдельной горутине
    eg.Go(func() (err error) {
        // Создаём Listener для HTTP
        listener, err := (&net.ListenConfig{}).Listen(ctx, "tcp", "127.0.0.1:8088")
        if err != nil {
            return err
        }
        // Начинаем в цикле принимать и обрабатывать входящие HTTP запросы с использованием ранее созданного Listener
		return http.Serve(listener, swgger_ui.SwaggerUI(pkg.SwaggerJSON("127.0.0.1:8080")))
    })
```

<details>
<summary>Итоговое содержимое файла <i>main.go</i></summary>

```go
package main

import (
	"context"
	"net"
	"net/http"

	"github.com/grpc-ecosystem/grpc-gateway/v2/runtime"
	"github.com/rs/cors"
	"golang.org/x/sync/errgroup"
	"google.golang.org/grpc"
	"microservices.go/auth/internal/app/auth_v1"
	"microservices.go/auth/pkg"
	swgger_ui "microservices.go/auth/pkg/swagger-ui"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Создаём gRPC сервер
	server := grpc.NewServer()
	defer server.Stop()

	// Создаём мультиплексор HTTP запросов для нашего gRPC-Gateway
	mux := runtime.NewServeMux()

	// Создаём наше приложение (объект той реализации, которую мы написали ранее) и регистрируем его в gRPC сервере и gRPC-Gateway
	app := auth_v1.New()
	app.RegisterOnServer(server)
	err := app.RegisterOnGateway(ctx, mux)
	if err != nil {
		panic(err)
	}

	// Err group для контроля запущенных горутин
	eg, ctx := errgroup.WithContext(ctx)

	eg.Go(func() (err error) {
		// Создаём Listener для gRPC
		listener, err := (&net.ListenConfig{}).Listen(ctx, "tcp", "127.0.0.1:8081")
		if err != nil {
			return err
		}
		// Начинаем в цикле принимать и обрабатывать входящие gRPC запросы с использованием ранее созданного Listener
		return server.Serve(listener)
	})

	eg.Go(func() (err error) {
		// Создаём Listener для HTTP
		listener, err := (&net.ListenConfig{}).Listen(ctx, "tcp", "127.0.0.1:8080")
		if err != nil {
			return err
		}
		// Начинаем в цикле принимать и обрабатывать входящие HTTP запросы с использованием ранее созданного Listener
		return http.Serve(listener, cors.Default().Handler(mux))
	})

	eg.Go(func() (err error) {
		// Создаём Listener для HTTP
		listener, err := (&net.ListenConfig{}).Listen(ctx, "tcp", "127.0.0.1:8088")
		if err != nil {
			return err
		}
		// Начинаем в цикле принимать и обрабатывать входящие HTTP запросы с использованием ранее созданного Listener
		return http.Serve(listener, swgger_ui.SwaggerUI(pkg.SwaggerJSON("127.0.0.1:8080")))
	})

	// Ждём завершения горутин
	err = eg.Wait()
	if err != nil {
		panic(err)
	}
}

```
</details>

<details>
<summary>Итоговая структура проекта</summary>

```bash
.
├── api
│   ├── auth_v1
│   │   └── auth_v1.proto
│   ├── google
│   │   └── api
│   │       ├── annotations.proto
│   │       └── http.proto
│   └── protoc-gen-openapiv2
│       └── options
│           ├── annotations.proto
│           └── openapiv2.proto
├── cmd
│   ├── auth
│   │   └── main.go
│   └── client
│       └── main.go
├── go.mod
├── go.sum
├── internal
│   └── app
│       └── auth_v1
│           └── service.go
└── pkg
    ├── api
    │   └── auth_v1
    │       ├── auth_v1_grpc.pb.go
    │       ├── auth_v1.pb.go
    │       ├── auth_v1.pb.gw.go
    │       └── auth_v1.swagger.json
    ├── swagger.go
    └── swagger-ui
        ├── dist
        │   ├── favicon-16x16.png
        │   ├── favicon-32x32.png
        │   ├── index.css
        │   ├── index.html
        │   ├── oauth2-redirect.html
        │   ├── swagger-initializer.js
        │   ├── swagger-ui-bundle.js
        │   ├── swagger-ui-bundle.js.map
        │   ├── swagger-ui.css
        │   ├── swagger-ui.css.map
        │   ├── swagger-ui-es-bundle-core.js
        │   ├── swagger-ui-es-bundle-core.js.map
        │   ├── swagger-ui-es-bundle.js
        │   ├── swagger-ui-es-bundle.js.map
        │   ├── swagger-ui.js
        │   ├── swagger-ui.js.map
        │   ├── swagger-ui-standalone-preset.js
        │   └── swagger-ui-standalone-preset.js.map
        └── swagger.go

17 directories, 34 files

```
</details>

Запускаем наш микросервис и открываем в браузере _http://127.0.0.1:8088/dist/_:
```bash
$ cd $HOME/microservices.go/auth
$ go mod tidy -v
$ go run ./cmd/auth/main.go
```

Пробуем отправить запрос (кнопка Try it out, заполняем параметры, если есть, далее жмём Execute).

## Итог

Добавили третий сервер в наш микросервис - сервер, который пока предоставляет интерфейс Swagger UI, но в дальнейшем мы туда прикрутим дополнительный внутренний функционал.

Этот функционал не предполагает наличие доступа извне и носит служебный характер. Пример того, что иуда можно добавить:
- метрики
- liveness хэндлеры
- pprof
- и т.д., и т.п.
