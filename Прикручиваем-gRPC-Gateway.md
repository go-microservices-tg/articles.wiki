## Модифицируем proto файл

Весь необходимый софт мы установили ранее, поэтому сразу приступим. План такой:
- модифицируем proto файл с описанием нашего микросервиса
- генерируем новые go файлы с помощью `protoc` и плагина `protoc-gen-grpc-gateway`
- добавляем к нашему gRPC серверу обычный HTTP сервер

Итак, proto файл после внесённых изменений:
```protobuf
syntax = "proto3";

package microservices.go.auth.v1;

option go_package = "microservices.go/auth/pkg/api/auth_v1";

import "google/api/annotations.proto";

service Auth {
    rpc Authorize(AuthorizeRequest) returns (AuthorizeResponse) {
        option (google.api.http) = {
            get: "/v1/authorize"
        };
    }
}

message AuthorizeRequest {}

message AuthorizeResponse {}

```

Из основных изменений тут:
- добавился импорт файла _google/api/annotations.proto_
- у нашей ручки появились опции `google.api.http`. В этой опции мы указываем плагину `protoc-gen-grpc-gateway` что нам нужно сгенерировать обработчик HTTP GET запросов к _/v1/authorize_. Сама обработка запросов будет производиться нашей реализацией сервиса, конвертацию запроса и ответа будет осуществляться автоматически.

## Генерируем gRPC-Gateway

Поскольку пока мы генерируем с помощью одного только `protoc`, нам придётся скачать необходимые для генерации зависимости, а именно:
- [_google/api/annotations.proto_](https://github.com/googleapis/googleapis/blob/master/google/api/annotations.proto)
- [_google/api/http.proto_](https://github.com/googleapis/googleapis/blob/master/google/api/http.proto)
```bash
$ cd $HOME/microservices.go/auth
$ mkdir -p ./api/google/api/
$ cd ./api/google/api/
$ wget https://raw.githubusercontent.com/googleapis/googleapis/master/google/api/annotations.proto
$ wget https://raw.githubusercontent.com/googleapis/googleapis/master/google/api/http.proto
```

Модифицируем нашу команду для компилятора `protoc` следующим образом и запустим её:
```bash
$ protoc -I ./api \
    --go_out=pkg/api           --go_opt=paths=source_relative \
    --go-grpc_out=pkg/api      --go-grpc_opt=paths=source_relative \
    --grpc-gateway_out=pkg/api --grpc-gateway_opt=paths=source_relative \
    api/auth_v1/auth_v1.proto

# Обновим зависимости
$ go mod tidy -v
```

В результате будет сгенерирован файл _pkg/api/auth_v1/auth_v1.pb.gw.go_

Структура нашего проекта теперь выглядит так:
```bash
$ tree
.
├── api
│   ├── auth_v1
│   │   └── auth_v1.proto
│   └── google
│       └── api
│           ├── annotations.proto
│           └── http.proto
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
            └── auth_v1.pb.gw.go

13 directories, 11 files
```

## Модифицируем сервер

Для начала немного модифицируем нашу реализацию, добавим туда метод регистрации нашей реализации в gRPC-Gateway:
```go
// Добавляем в блок импортов
import "github.com/grpc-ecosystem/grpc-gateway/v2/runtime"

// RegisterOnGateway регистрирует нашу реализацию в HTTP сервере
func (s *ServiceImplementation) RegisterOnGateway(ctx context.Context, mux *runtime.ServeMux) error {
    return auth_v1.RegisterAuthHandlerServer(ctx, mux, s)
}
```

В результате наша реализация будет выглядеть следующим образом:
```go
package auth_v1

import (
	"context"
	"log"

	"github.com/grpc-ecosystem/grpc-gateway/v2/runtime"
	"google.golang.org/grpc"
	"microservices.go/auth/pkg/api/auth_v1"
)

// ServiceImplementation - наша реализация интерфейса gRPC сервера
type ServiceImplementation struct {
	auth_v1.UnimplementedAuthServer
}

// New создаёт новый объект нашей реализации и возвращает указатель на него
func New() *ServiceImplementation {
	return &ServiceImplementation{}
}

// RegisterOnServer регистрирует нашу реализацию в gRPC сервере
func (s *ServiceImplementation) RegisterOnServer(r grpc.ServiceRegistrar) {
	auth_v1.RegisterAuthServer(r, s)
}

// RegisterOnGateway регистрирует нашу реализацию в HTTP сервере
func (s *ServiceImplementation) RegisterOnGateway(ctx context.Context, mux *runtime.ServeMux) error {
	return auth_v1.RegisterAuthHandlerServer(ctx, mux, s)
}

// Authorize тут мы обрабатываем пользовательский запрос и возвращаем ответ
func (s *ServiceImplementation) Authorize(context.Context, *auth_v1.AuthorizeRequest) (*auth_v1.AuthorizeResponse, error) {
	log.Println("Request received")
	return &auth_v1.AuthorizeResponse{}, nil
}

```

Новая версия файла сервера _cmd/auth/main.go_:
```go
package main

import (
	"context"
	"net"
	"net/http"

	"github.com/grpc-ecosystem/grpc-gateway/v2/runtime"
	"golang.org/x/sync/errgroup"
	"google.golang.org/grpc"
	"microservices.go/auth/internal/app/auth_v1"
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
		return http.Serve(listener, mux)
	})

	// Ждём завершения горутин
	err = eg.Wait()
	if err != nil {
		panic(err)
	}
}

```

Как видно, тут я прикрутил `errgroup.Group`, эта штука нужна для того, чтобы отслеживать запуск, выполнение и завершение горутин. Если одна из запущенных горутин завершится с ошибкой - все остальные будут остановлены автоматически (через отмену контекста). После запуска горутин, мы блокируем основной поток выполнения программы до тех пор, пока все запущенные горутины не завершатся.

Поясню, если вдруг кто-то не понял, зачем тут вообще нужны горутины. Дело в том, что оба сервера - и gRPC, и HTTP запускают обработку запросов в бесконечном цикле, поэтому без горутин тут никак, иначе, запуск одного из серверов заблокирует дальнейшее выполнение программы. На самом деле, в отдельной горутине можно было запустить только один из серверов, второй мог бы работать в основном потоке выполнения программы.

## Делаем HTTP запрос к нашему микросервису

Запускаем наш микросервис так же, как и в прошлый раз:
```bash
$ cd $HOME/microservices.go/auth
$ go mod tidy -v
$ go run ./cmd/auth/main.go
```

Далее переходим в браузере по такой ссылке: http://127.0.0.1:8080/v1/authorize

В ответ получаем пустой JSON `{}`, а у сервера в логах видим:
```bash
2023/06/16 23:06:34 Request received
2023/06/16 23:21:36 Request received

```

## Итог

Теперь наш микросервис умеет обрабатывать не только gRPC запросы, но и HTTP запросы. Оба типа запросов обрабатываются одной и той же реализацией.

В дальнейшем нам надо будет добавить преобразование заголовков HTTP запроса в метаданные gRPC запроса, преобразование заголовков gRPC ответа в заголовки HTTP ответа, а также преобразование gRPC статусов в коды ответов HTTP.

Но в следующий раз мы займёмся не этим. В следующий раз будем прикручивать swagger.