## Запускаем сервер

Для запуска gRPC сервера нашего микросервиса необходимо добавить обвязку к ранее [сгенерированным](https://github.com/go-microservices-tg/articles/wiki/%D0%93%D0%B5%D0%BD%D0%B5%D1%80%D0%B8%D1%80%D1%83%D0%B5%D0%BC-gRPC-%D0%B8%D0%B7-proto) файлам.

Для начала напишем реализацию интерфейса нашего сервиса. Вот этот интерфейс в сегнерированном файле _auth_v1_grpc.pb.go_:
```go
// AuthServer is the server API for Auth service.
// All implementations must embed UnimplementedAuthServer
// for forward compatibility
type AuthServer interface {
	Authorize(context.Context, *AuthorizeRequest) (*AuthorizeResponse, error)
	mustEmbedUnimplementedAuthServer()
}
```

Разместим реализацию в файле _internal/app/auth_v1/service.go_:
```go
package auth_v1

import (
	"context"
	"log"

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

// Authorize тут мы обрабатываем пользовательский запрос и возвращаем ответ
func (s *ServiceImplementation) Authorize(context.Context, *auth_v1.AuthorizeRequest) (*auth_v1.AuthorizeResponse, error) {
	log.Println("Request received")
	return &auth_v1.AuthorizeResponse{}, nil
}

```

Далее создадим файл _cmd/auth/main.go_, в котором разместим код инициализации и запуска нашего микросервиса. Именно этот файли является входной точкой нашего приложения, его мы будем компилировать и запускать.


Содержимое файла _main.go_:
```go
package main

import (
	"net"

	"google.golang.org/grpc"
	"microservices.go/auth/internal/app/auth_v1"
)

func main() {
	
	// Создаём gRPC сервер
	server := grpc.NewServer()
	defer server.Stop()

	// Создаём наше приложение (объект той реализации, которую мы написали ранее) и регистрируем его в gRPC сервере
	app := auth_v1.New()
	app.RegisterOnServer(server)

	// Создаём Listener (создаём сокет, биндим его к определённому порту определённого адреса)
	listener, err := net.Listen("tcp", "127.0.0.1:8081")
	if err != nil {
		panic(err)
	}

	// Начинаем в цикле принимать и обрабатывать входящие запросы с использованием ранее созданного Listener
	err = server.Serve(listener)
	if err != nil {
		panic(err)
	}
}


```

## Подготавливаем клиент

Код клиента мы разместим в следующем файле _cmd/client/main.go_. Клиент тривиальный, шлёт запрос на единственную ручку, и пишет `Success!` в консоль в случае успеха. В случае неудачи не будем сильно заморачиваться, просто кинем панику:

```go
package main

import (
	"context"
	"log"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	"microservices.go/auth/pkg/api/auth_v1"
)

func main() {
	
	// Создаём подключение к нашему gRPC серверу
	conn, err := grpc.Dial("127.0.0.1:8081", grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	defer conn.Close()

	// Создаём новый клиент и инициализируем его ранее созданным подключением
	client := auth_v1.NewAuthClient(conn)
	
	// Отправляем запрос, проверяем всё ли прошло успешно. В случае ошибки кидаем панику
	_, err = client.Authorize(context.Background(), &auth_v1.AuthorizeRequest{})
	if err != nil {
		panic(err)
	}
	log.Println("Success!")
}

```

## Первый запрос

Откроем две консоли:
1. В первой консоли запустим наш микросервис:
    ```bash
    $ go run ./cmd/auth/main.go
    ```
2. Во второй консоли запустим наш клиент, можно даже несколько раз:
    ```bash
    $ go run ./cmd/client/main.go
    ```

В результате в той консоли, в которой заускали клиента, сообщение об успешно обработанном запросе:
    ```bash
    2023/06/16 18:59:28 Success!
    ```

А в консоли, где запущен микросервис, мы будем видеть сообщения следующего вида:
```bash
2023/06/16 18:59:28 Request received
2023/06/16 19:00:19 Request received
2023/06/16 19:00:24 Request received
```

## Итог

Поздравляю! Теперь у нас есть минимальная реализация микросервиса. Далее остаётся усложнять её - добавлять новые методы (ручки), накручивать логику, подключать трейсинг, метрики, внешние хранилища (базы данных), выносить общий код в библиотеки, добавлять новые генераторы, облегчающие создание новых микросервисов и т.д. и т.п.

Ну а пока, структура нашего проекта выглядит так:
```bash
$ tree
.
├── api
│   └── auth_v1
│       └── auth_v1.proto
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
            └── auth_v1.pb.go

11 directories, 8 files
```