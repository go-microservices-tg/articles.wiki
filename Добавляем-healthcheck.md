## Немного теории

Приведу лишь общие сведения о liveness, readiness и startup пробах. Более подробную информацию можно найти в документации к Kubernetes, а также в многочисленных статьях.
Вот пара ссылочек для начала:
- https://kubernetes.io/ru/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://ru.werf.io/guides/java_springboot/300_deployment_practices/010_life_cycle.html (не бойтесь java_springboot в ссылке, там не про это)
- https://habr.com/ru/companies/nixys/articles/544288/ (перевод, со всеми вытекающими...)

Если кратко, то, чтобы отслеживать состояние наших подов, и понимать, можно ли направлять на них живых пользователей с запросами (а также до кучи реализовывать blue/green, canary и прочие хитрые деплои) кубер использует хэлсчеки (от healthcheck).
Основных из них три:
- liveness - определяет, жив ли под. Если нет, то он прибивается и вместо него запускается другой
- readiness - определяет, готов ли под обслуживать запросы, можно ли направлять на него трафик. Если нет, через какое-то время под будет перезапущен
- startup - если эта проверка настроена, то до того, как она вернёт положительный результат, проверки liveness и readiness блокируются. Эта проверка хорошо подходит для долго стартующих микросервисов, когда происходит инициализация каких-то сложных объектов, прогрев кешей и т.п.

Каждые из этих проверок (проб) имеют свои настройки, в том числе, каким образом эти проверки проводить, с какой частотой, с каким таймаутом и прочее (одним словом, временн**ы**е параметры).
Одним из поддерживаемых способов осуществления данных проб является HTTP GET запрос на указанный обработчик (ручку). Считается, что если ручка вернулся 200 ОК - проверка пройдена, иначе - не пройдена.

## Простейшие хэлсчеки

Тривиальная реализация liveness пробы - если сервис "живой" и может отвечать, он всегда отвечает 200 ОК. Файл _pkg/healthz/liveness.go_:
```go
package healthz

import (
	"net/http"

	"github.com/go-chi/chi/v5"
)

// Liveness probe handler
func Liveness(mux *chi.Mux) {
	mux.Get("/livez", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
	})
}

```

Реализация readiness пробы посложнее. Тут мы определяем глобальный map, в котором ключ - название пробы (таким образом, все пробы имеют уникальные имена, и попытка создать пробу с существующим именем приведёт к ошибке), а значение - булевый результат.
Этот булевый результат проверки передаётся внешним пользователем в функцию `ReadyFunction`, которую возвращает `NewProbe`, далее все эти результаты используются для определения итогового значения readiness проверки.
Кроме того, все проверки завязаны на контекст, после того, как он будет отменён, будет без разницы, что передаётся в `ReadyFunction`, проверка всегда будет возвращать код ответа 502.
Дополнительно ручка `/readyz` поддерживает параметр `verbose`. Если он есть, в ответе будет JSON, отражающий текущее состояние глобального map.
Кстати, самые внимательные заметили, что для синхронизации доступа к этому map используется глобальный `sync.RWMutex`.
Его производительности должно быть достаточно, поскольку данная ручка запрашивается относительно редко, а частое изменение состояния проверок не предполагается (в общем случае, это плохо). Хотя, конечно, наличие блокировки в таком месте - это минус.

Файл _pkg/healthz/readiness.go_:
```go
package healthz

import (
	"context"
	"encoding/json"
	"errors"
	"net/http"
	"sync"

	"github.com/go-chi/chi/v5"
)

// Здесь хранятся все наши пробы в виде условных пар: "название" -> "булевый результат проверки"
var probes = make(map[string]bool)

// Используем для синхронизации доступа к probes
var mx = sync.RWMutex{}

// ReadyFunction - функция для переключения состояния готовности обслуживать запросы:
// - true - когда ваша часть сервиса готова обрабатывать запросы
// - false - когда ваша часть сервиса НЕ готова обрабатывать запросы
type ReadyFunction func(bool)

// NewProbe регистрирует новую readiness пробу по имени и возвращает ReadyFunction, для переключения состояния готовности к обслуживанию запросов.
func NewProbe(ctx context.Context, name string) (readyFn ReadyFunction, err error) {
	mx.RLock()
	defer mx.RUnlock()

	if _, ok := probes[name]; ok {
		err = errors.New("probe already defined: " + name)
		return
	}

	readyFn = func(ready bool) {
		if ctx.Err() != nil {
			return
		}
		mx.Lock()
		probes[name] = ready
		mx.Unlock()
	}
	return
}

// Readiness probe handler
func Readiness(ctx context.Context, mux *chi.Mux) {
	mux.Get("/readyz", func(w http.ResponseWriter, r *http.Request) {
		if ctx.Err() != nil {
			w.WriteHeader(http.StatusBadGateway)
			return
		}
		mx.RLock()
		defer mx.RUnlock()

		if r.URL.Query().Has("verbose") {
			b, err := json.Marshal(probes)
			if err == nil {
				w.Header().Set("Content-Type", "application/json; charset=utf-8")
				_, _ = w.Write(b)
				return
			}
		}
		for _, ready := range probes {
			if !ready {
				w.WriteHeader(http.StatusBadGateway)
				return
			}
		}
		w.WriteHeader(http.StatusOK)
	})
}

```

## Подключаем хэлсчеки в _main.go_

<details><summary>Собственно, файл <i>main.go</i> под спойлером</summary>

```go
package main

import (
	"context"
	"net"
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/cors"
	"github.com/grpc-ecosystem/grpc-gateway/v2/runtime"
	"golang.org/x/sync/errgroup"
	"google.golang.org/grpc"
	"microservices.go/auth/internal/app/auth_v1"
	"microservices.go/auth/pkg/healthz"
)

const (
	grpcAddr    = "127.0.0.1:8081"
	httpAddr    = "127.0.0.1:8080"
	privateAddr = "127.0.0.1:8088"

	protoTCP = "tcp"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Создаём наше приложение (объект той реализации, которую мы написали ранее) и регистрируем его в gRPC сервере и gRPC-Gateway
	app := auth_v1.New()

	// Настраиваем CORS для нашего API (пока всё разрешаем)
	CORS := cors.New(cors.Options{
		AllowedOrigins: []string{"*"},
		AllowedMethods: []string{
			http.MethodHead,
			http.MethodGet,
			http.MethodPost,
			http.MethodPut,
			http.MethodPatch,
			http.MethodDelete,
		},
		AllowedHeaders:   []string{"*"},
		AllowCredentials: false,
	})

	// Err group для контроля запущенных горутин
	eg, ctx := errgroup.WithContext(ctx)

	eg.Go(func() (err error) {
		// Создаём Listener для gRPC
		listener, err := (&net.ListenConfig{}).Listen(ctx, protoTCP, grpcAddr)
		if err != nil {
			return err
		}
		defer listener.Close()

		// Создаём gRPC сервер
		server := grpc.NewServer()
		defer server.Stop()
		app.RegisterOnServer(server)

		readyFn, err := healthz.NewProbe(ctx, "gRPC server")
		if err != nil {
			return err
		}
		readyFn(true)
		defer readyFn(false)

		// Начинаем в цикле принимать и обрабатывать входящие gRPC запросы с использованием ранее созданного Listener
		return server.Serve(listener)
	})

	eg.Go(func() (err error) {
		// Создаём Listener для HTTP
		listener, err := (&net.ListenConfig{}).Listen(ctx, protoTCP, httpAddr)
		if err != nil {
			return err
		}
		defer listener.Close()

		// Создаём мультиплексор HTTP запросов для нашего gRPC-Gateway
		mux := runtime.NewServeMux()
		err = app.RegisterOnGateway(ctx, mux)
		if err != nil {
			return err
		}

		readyFn, err := healthz.NewProbe(ctx, "gRPC-Gateway")
		if err != nil {
			return err
		}
		readyFn(true)
		defer readyFn(false)

		// Начинаем в цикле принимать и обрабатывать входящие HTTP запросы с использованием ранее созданного Listener
		return http.Serve(listener, CORS.Handler(mux))
	})

	eg.Go(func() (err error) {
		// Создаём Listener для HTTP
		listener, err := (&net.ListenConfig{}).Listen(ctx, protoTCP, privateAddr)
		if err != nil {
			return err
		}
		defer listener.Close()

		r := chi.NewRouter()
		r.Use(CORS.Handler)
		app.RegisterOnSwaggerUI(httpAddr, r)

		// Healthcheck
		healthz.Liveness(r)
		healthz.Readiness(ctx, r)

		// Начинаем в цикле принимать и обрабатывать входящие HTTP запросы с использованием ранее созданного Listener
		return http.Serve(listener, r)
	})

	// Ждём завершения горутин
	err := eg.Wait()
	if err != nil {
		panic(err)
	}
}

```

</details>

Тут мы в горутинах gRPC сервера и gRPC-Gateway добавили примеры того, как создавать ready пробы и устанавливать для них актуальное состояние.
В горутине с нашим служебным HTTP сервером зарегистрировали обработчики `/livez` и `/readyz` для проверок liveness и readiness микросервиса.

# Итог

<details><summary>Структура нашего проекта на текущий момент</summary>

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
    ├── healthz
    │   ├── liveness.go
    │   └── readiness.go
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

18 directories, 36 files

```

</details>

Запускаем наш микросервис и открываем в браузере _http://127.0.0.1:8088/readyz?verbose_:
```bash
$ cd $HOME/microservices.go/auth
$ go mod tidy -v
$ go run ./cmd/auth/main.go
```

Осталось "прикрутить" эти ручки в liveness, readiness и startup пробах (если вы вообще их используете), а также, в зависимости от сложности вашего микросервиса, и от того, как долго он стартует, подкрутить временн**ы**е параметры этих проб.
Но это всё уже ближе к dev ops, а нам есть ещё что программировать. Как насчёт тестов?
