# Анализ Pull Request #39

Repository: DayBook-3.3x
Модуль: auth

PR вносит значительное архитектурное изменение: добавляется полноценный слой работы с PostgreSQL через pgx pool, расширяется конфигурация, изменяется DI, добавляется поддержка reload DB pool по SIGHUP.

## 1. Основные изменения
### 1.1 Добавлен пакет `db`
Новый пакет: `auth/internal/server/db`
Содержит:
- db.go — инициализация и управление DB pool
- pgx_pool.go — адаптер над pgxpool
- cs_builder.go — builder connection string

Архитектура:
```
Config
   ↓
ConnectionStringBuilder
   ↓
pgxpool.ParseConfig
   ↓
pgxpool.NewWithConfig
   ↓
PgxPool (singleton)
```
Также реализовано:
* singleton DB
* hot reload pool по SIGHUP

## 2. Изменения CLI конфигурации
Файл: `auth/cmd/server/cmd/init.go`
Добавлены флаги:
```
--dbhost
--dbname
--dboptions
--dbpassword
--dbuser
--dbport
--db-pool-max-conns
--db-pool-min-conns
--db-pool-max-conn-lifetime
--db-pool-max-conn-idle-time
--db-pool-health-check-period
```
Плюсы

✔ расширенная конфигурация

✔ параметры pgx pool

✔ duration флаги

## 3. Изменения DI (Wire)
Файл: `wire/di.go`
Разделены dependency sets:
```
serverSet
handlerSet
resourceSet
```
Архитектурно правильное изменение.

## 4. Изменение AuthServer
```go
type AuthServer struct {
    cfg config.Config
}
```
Преимущества

✔ lazy access к config

✔ поддержка reload

✔ cleaner DI

## 5. Добавлен ConnectionStringBuilder
Реализует fluent API.
Пример:
```go
builder := ConstructConnectionStringBuilder(
    WithDBUser(...),
    WithDBPassword(...),
    ...
).
WithDBPoolMaxConns(...).
...
WithDBPoolHealthCheckPeriod(...)
```
Плюсы

✔ читаемый builder

✔ изолированная логика строки подключения

✔ легко тестировать


## 6. Реализация DB singleton
Файл: `db.go`
Singleton:
```go
var (
    pgxPool *PgxPool
    once = new(sync.Once)
)
```


## 7. Reload DB pool по SIGHUP
Реализовано: `loopSigHup()`
Логика:
```
SIGHUP
  ↓
newDB()
  ↓
swap pool
```
Плюсы

✔ hot reload

✔ zero downtime pool replacement


## 8. go.mod изменения
Добавлены:
```
github.com/jackc/pgx/v5
github.com/jackc/puddle
github.com/jackc/pgpassfile
```
Удалены лишние indirect зависимости.

Это нормальная оптимизация.


## 9. Архитектура после PR
Новая архитектура:
```
cmd
 └ run.go
     ↓
 config
     ↓
 db.NewDB
     ↓
 wire.InitializeServer
     ↓
 AuthServer
```
Теперь:
```
Server
 ├ config
 ├ env
 ├ db
 └ handlers
```
Правильная layered архитектура.


## 10. Что сделано очень хорошо

### Архитектура
✔ разделение db слоя

✔ builder pattern

✔ DI через wire

✔ interface DB

### Тесты
✔ высокий coverage

✔ error paths

✔ singleton tests

### Конфигурация
✔ pgx pool tuning

✔ duration flags