PR: https://github.com/vskurikhin/DayBook-3.3x/pull/43

### Общая цель PR

Pull Request добавляет:

1. Команду миграций migrate (через goose)
1. SQLC-генерируемый repository слой
1. Docker compose для PostgreSQL
1. Тесты для migrate команды
1. Изменение API QueryRow
1. Конфигурацию sqlc

В целом PR направлен на формирование полноценного persistence слоя и миграций базы данных.

# Плюсы PR
## 1. Добавлена команда миграций
Добавлен `auth/cmd/server/cmd/migrate.go`

Используется:
- goose
- embed migrations
```go
//go:embed migrations/*.sql
```
Плюсы
* миграции встроены в бинарник
* не требуется внешний каталог
* стандартный подход для Go

## 2. Улучшена тестируемость
В migrate.go введены функции-переменные:
```go
var (
	dialect = Postgres
	gooseUp = func(db *sql.DB) error { return goose.Up(db, Migrations) }
	sqlOpen = func(connString string) (*sql.DB, error) { return sql.Open(Pgx, connString) }
)
```
Это позволяет мокать зависимости в тестах.

Плюсы
- unit тесты без реальной БД
- dependency injection

## 3. Добавлены unit тесты migrate
Файл: `migrate_test.go`

Покрываются сценарии:
тест | что проверяет
-- | --
ConfigError | ошибка конфигурации
ConnectionStringBuilderError | ошибка builder
SqlOpenError | ошибка открытия DB
SetDialectError | неправильный dialect
GooseUpError | ошибка миграции
Success | успешная миграция

Плюсы

* хорошее покрытие ошибок
* dependency mocking
* использование gomock

# 4. Внедрение SQLC
Добавлены:
```
internal/server/sqlc/
sqlc_role.yaml
sqlc_users.yaml
```
SQLC генерирует: `internal/server/repository/`

Поддерживаются сущности:
* role
* user_name
* user_has_roles
* user_view

Плюсы
- type-safe SQL
- compile-time проверка
- отсутствие ORM overhead

# 5. Разделение repository

Каждая сущность имеет:
```
repository/<entity>/
  db.go
  models.go
  queries_*.sql.go
```
Это соответствует архитектуре: `Repository Pattern`

# 6. Docker compose для PostgreSQL
6. Docker compose для PostgreSQL

Добавлен: `auth/compose.yaml`

Позволяет быстро поднять БД:
```bash
docker compose up
```
Это улучшает developer experience.

7. Изменён API QueryRow
Было
```go
QueryRow(ctx context.Context, sql string, args ...interface{}) (pgx.Row, error)
```
Стало
```go
QueryRow(ctx context.Context, sql string, args ...interface{}) pgx.Row
```

Добавлен тип:
```go
type errRow struct {
	err error
}
```
func (e errRow) Scan(_ ...any) error { return e.err }
Плюсы

Это полностью соответствует API pgx.

SQLC ожидает именно такой интерфейс:
```go
QueryRow(ctx,... ) pgx.Row
```