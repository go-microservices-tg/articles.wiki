## Установка софта

Собственно, по традиции начнём с установки необходимого софта. О том, как это сделать, подробно написано в доке на официальном сайте https://grpc.io/docs/languages/go/quickstart/, приведём ниже краткую выжимку (все версии актуальны на момент написания текста):

1. Устанавливаем компилятор `protoc` (если он был установлен ранее, просто пропускаем этот шаг, либо обновляемся):
    ```bash
    # Если у вас Linux
    $ apt install -y protobuf-compiler

    # Если у вас MacOS
    $ brew install protobuf
    ```
    - Убеждаемся, что установилась 3-я версия компилятор:
    ```bash
    # Проверяем, что установилась версия 3+
    $ protoc --version
    ```
    - <details><summary>Если установилась версия ниже 3-й</summary>

      - скачиваем последнюю актуальную версию для своей системы отсюда https://github.com/protocolbuffers/protobuf/releases
      - распаковываем архив, директорию с бинарником добавляем в _PATH_ (см. https://grpc.io/docs/protoc-installation/#install-pre-compiled-binaries-any-os)
      ```bash
      $ PB_REL="https://github.com/protocolbuffers/protobuf/releases"
      $ curl -LO $PB_REL/download/v3.15.8/protoc-3.15.8-linux-x86_64.zip

      $ unzip protoc-3.15.8-linux-x86_64.zip -d $HOME/.local

      $ export PATH="$PATH:$HOME/.local/bin"
      ```
    </details>

2. Устанавливаем плагины для генерации кода структур сообщений, клиента и сервара на языке go:
    ```bash
    $ go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
    $ go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2
    ```

3. Устанавливаем дополнительные плагины, которые нам понадобятся в дальнейшем (о них напишу в отдельных статьях):
    ```bash
    $ go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@v2.15.0
    $ go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-openapiv2@v2.15.0
    $ go install github.com/planetscale/vtprotobuf/cmd/protoc-gen-go-vtproto@v0.3.0
    ```

## Создание proto описания сервиса

Все дальнейшие действия будем производить для микросервиса созданного на предыдущем этапе - https://t.me/go_microservices/6 (соответственно, ваши названия будут отличаться).

Создаём в нашем проекте директорию `api`, а в ней поддиректорию с именем сервиса и версией, в моём случае это `auth_v1`. В этой директории с помощью вашей IDE необходимо создать и сохранить файл с расширением `.proto`:
```bash
$ cd $HOME/microservices.go/auth
$ mkdir -p api/auth_v1
```

В результате, у нас должна получиться примерно такая структура проекта:
```bash
$ tree
.
├── api
│   └── auth_v1
│       └── auth_v1.proto
└── go.mod

2 directories, 2 files
```

Наполним содержимым наш proto файл. Подробное описание языка можно найти на официальном сайте https://protobuf.dev/programming-guides/proto3/
```proto
syntax = "proto3";

package microservices.go.auth.v1;

option go_package = "microservices.go/auth/pkg/api/auth_v1";


service Auth {
  rpc Authorize(AuthorizeRequest) returns (AuthorizeResponse);
}

message AuthorizeRequest {}

message AuthorizeResponse {}
```

Здесь первой строкой идёт указание версии Protocol Buffers, в нашем случае это `proto3`.

Далее идет имя нашего пакета в системе имён Protocol Buffers, во избежание коллизий тут лучше указывать полностью (например, квалифицировать его доменным именем).

Далее идут опции. Мы указали только одну опцию - имя go пакета генерируемого из данного описания. Аналогичным образом можно задать имена пакетов для других языков, например, чтобы сгенерировать для них клиентов к вашему микросервису.

Далее идёт описание самого сервиса и всех его методов.

И завершается всё описанием сообщений запросов и ответов к методам. Они, кстати, могут быть вынесены в отдельные файлы и подключены тут через `import`.

## Генерация go файлов из proto описания

Пока у нас простое описание, не содержит посторонних импортов, не использует других плагинов, генерить можно напрямую компилятором `protoc`. По мере усложнения проекта нам придётся использовать и более удобные инструменты (например Buf). Но это чуть позже, а пока:
``` bash
$ cd $HOME/microservices.go/auth
$ mkdir pkg
$ protoc --go_out=pkg --go_opt=paths=source_relative \
    --go-grpc_out=pkg --go-grpc_opt=paths=source_relative \
    api/auth_v1/auth_v1.proto
```

Теперь обновим наши зависимости
```bash
$ go mod tidy -v
```

В результате получим примерно такую структуру проекта:
```bash
$ tree
.
├── api
│   └── auth_v1
│       └── auth_v1.proto
├── go.mod
├── go.sum
└── pkg
    └── api
        └── auth_v1
            ├── auth_v1_grpc.pb.go
            └── auth_v1.pb.go

5 directories, 5 files
```

Сгенерированные файлы размещены в директории `pkg/api/auth_v1`, как видно, путь к ним от самой верхней директории (в которой будут находиться все наши микросервисы) полностью совпадает с пакетом go - `microservices.go/auth/pkg/api/auth_v1`, который мы прописали в нашем proto файле. Это позволит в дальнейшем без всяких проблем подключать эти файлы в других проектах, скачивать через go get и т.п.

В следующем посте рассмотрим создание сервера и клиента с использованием сгенерированных файлов. Продолжение следует...