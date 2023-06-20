## Тестируем `Readiness`

Пожалуй, первая наша функция, для которой мы можем (чего уж там, должны) написать тесты, это `Readiness` из прошлого поста.
Ниже я написал вариант того, как можно протестировать эту функцию. После того как мы подготовили контекст, `chi.Mux` и подключили к нему наш обработчик `Readiness`, следую три условные теста:
1. Проверяем, что запрос к _/readyz_ успешно отрабатывает в том случае, когда никто не создавал никаких проб.
2. Проверяем различные кейсы (тут у нас получилось 4 различных теста), когда создана проба и в неё передаётся либо true, либо false. Кроме того, проверяются варианты с параметром verbose.
3. Проверяем, что после отмены контекста обработчик всегда возвращает 502, даже если в пробу передаём true.

```go
package healthz

import (
	"context"
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/go-chi/chi/v5"
	"github.com/stretchr/testify/require"
)

func TestReadiness(t *testing.T) {
	ctx, cancel := context.WithCancel(context.Background())

	mux := chi.NewMux()
	Readiness(ctx, mux)

	// Проверяем, что всё хорошо, когда нет никаких проб
	code, body := get(t, mux, "/readyz")

	require.Equal(t, http.StatusOK, code)
	require.Empty(t, body)

	// Пробуем варианты с пробами
	probe, err := NewProbe(ctx, "test")
	require.NoError(t, err)

	for _, tc := range []struct {
		name       string
		url        string
		probe      bool
		resultCode int
		resultBody string
	}{
		{
			name:       "set probe true",
			url:        "/readyz",
			probe:      true,
			resultCode: http.StatusOK,
			resultBody: "",
		},
		{
			name:       "set probe false",
			url:        "/readyz",
			probe:      false,
			resultCode: http.StatusBadGateway,
			resultBody: "",
		},
		{
			name:       "set probe true verbose",
			url:        "/readyz?verbose",
			probe:      true,
			resultCode: http.StatusOK,
			resultBody: `{"test":true}`,
		},
		{
			name:       "set probe false verbose",
			url:        "/readyz?verbose",
			probe:      false,
			resultCode: http.StatusOK,
			resultBody: `{"test":false}`,
		},
	} {
		t.Run(tc.name, func(t *testing.T) {
			probe(tc.probe)

			code, body = get(t, mux, tc.url)

			require.Equal(t, tc.resultCode, code)
			require.Equal(t, tc.resultBody, body)
		})
	}

	// Отменяем контекст
	cancel()
	probe(true)

	code, _ = get(t, mux, "/readyz")

	require.Equal(t, http.StatusBadGateway, code)
}

func get(t *testing.T, mux *chi.Mux, url string) (int, string) {
	w := httptest.NewRecorder()
	r := httptest.NewRequest(http.MethodGet, url, nil)
	mux.ServeHTTP(w, r)

	body, err := io.ReadAll(w.Body)
	require.NoError(t, err)

	// Приучаем себя закрывать Body ответа, даже там, где это не нужно
	err = w.Result().Body.Close()
	require.NoError(t, err)

	return w.Code, string(body)
}

```

Запускаем:
```bash
$ cd $HOME/microservices.go/auth
$ go mod tidy -v
$ go test ./...
```

## Небольшой бонус

Придумал как упростить функцию `SwaggerUI` из _pkg/swagger-ui/swagger.go_:
<details><summary>Код под спойлером</summary>

```go
package swagger_ui

import (
	"embed"
	"io/fs"
	"net/http"
	"strings"

	"github.com/go-chi/chi/v5"
)

//go:embed dist/*
var efs embed.FS

var handler http.Handler

func init() {
	FS, err := fs.Sub(efs, "dist")
	if err != nil {
		panic(err)
	}
	handler = http.FileServer(http.FS(FS))
}

// SwaggerUI HTTP handler
func SwaggerUI(prefix string, swaggerJSON []byte, mux *chi.Mux) {
	if strings.HasSuffix(prefix, "/") {
		prefix = prefix[:len(prefix)-1]
	}
	mux.Mount(prefix+"/", http.StripPrefix(prefix, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Обрабатываем запрос описания OpenAPI `GET /swagger.json`
		if r.URL.Path == "/swagger.json" && r.Method == http.MethodGet {
			_, _ = w.Write(swaggerJSON)
			return
		}

		// Отдаём статику
		handler.ServeHTTP(w, r)
	})))
}

```

</details>

Теперь мы не мудрим сами с URL запроса, а отдали это на откуп в `http.StripPrefix`. Пришлось только немного помудрить с префиксами, маунтим с префиксом, заканчивающимся `/`, а отрезаем с префиксом без `/` в конце.
Кроме того, при создании `http.FileServer` мы передаём туда не исходную файловую систему, а делаем что-то вроде _chroot_, в директорию _dist_, чтобы все файлы были доступны без указания префикса _dist_.
Данное действие я вынес в функцию `init()`, отрабатывающую однократно при инициализации пакета, поскольку `fs.Sub` возвращает ошибку, и надо что-то делать с этой ошибкой (самое простое при инициализации - кинуть панику, если нельзя проигнорировать эту ошибку).

Можно было бы протестировать и эту функцию, но на мой взгляд, тут нечего тестировать именно unit-тестами.
