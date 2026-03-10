# Pull Request #29

## 1. Общая цель Pull Request
* внедрение версирования API (v1, v2)
* выделение слоя ресурсов (resources)
* внедрение dependency injection через Google Wire
* улучшение конфигурации и hot-reload
* увеличение покрытия unit-тестами
* улучшение логирования
PR значительно меняет архитектуру backend-модуля.

## 2. Основные архитектурные изменения
### 2.1 Введение версии API
Добавлены новые версии API:
```
/api/v1
/api/v2
```
В `router.go`:
```go
const (
    BaseURL = "/api"
    V1      = "/v1"
    V2      = "/v2"
    OK      = "/ok"
)

r.Mount(BaseURL+V1, handlers.apiV1())
r.Mount(BaseURL+V2, handlers.apiV2())
```
#### После PR
Маршруты делегируются в отдельные routers.
#### Результат:
- поддержка нескольких версий API
- расширяемость
- разделение ответственности

## 3. Новая архитектура слоев
После PR архитектура выглядит так:
```
Server
 │
Router
 │
Handlers (API aggregator)
 │
 ├── ApiV1
 │     │
 │     └── ResourceV1
 │
 └── ApiV2
       │
       └── ResourceV2
```
#### Слои
Слой | Назначение
-- | --
Router | HTTP middleware
Handlers | агрегирует версии API
ApiV1 / ApiV2 | router для версии
Resources | бизнес-обработчики
Это чистая layered архитектура.

## 4. Новый слой resources
Добавлен новый пакет: `internal/server/resources`
### ResourceV1
```go
type ResourceV1 interface {
    Ok(w http.ResponseWriter, r *http.Request)
}
```
Реализация:
```go
func (v V1) Ok(w http.ResponseWriter, r *http.Request)
```
Функции ресурса:
* получение config
* обработка HTTP запроса
* request context

## 5. Dependency Injection через Google Wire
Файл: `cmd/server/wire/di.go`
Добавлены зависимости:
```go
handler.NewApiV1
handler.NewApiV2
handler.NewHandlers
resources.NewV1
resources.NewV2
```
#### Преимущества
- уменьшение ручной инициализации
- улучшение тестируемости
- декларативная DI схема

## 6. Рефакторинг Router
#### До PR
Router создавал endpoint: `/api/v1/ok`
#### После PR
Router только монтирует handlers:
```go
r.Mount(BaseURL+V1, handlers.apiV1())
r.Mount(BaseURL+V2, handlers.apiV2())
```
Router теперь отвечает только за:
- middleware
- routing
- CORS
- timeout
Это соответствует Single Responsibility Principle.

## 7. Изменения в конфигурации
Файл: `internal/server/config/config.go`
Добавлены:
### 1. Mutex для потокобезопасности
```go
mu sync.RWMutex
```
``` go
v.mu.RLock()
defer v.mu.RUnlock()
```
Теперь чтение конфигурации безопасно в многопоточной среде.
### 2. Hot reload конфигурации
Добавлено:
```go
viper.WatchConfig()
viper.OnConfigChange(configChange)
```
Функция:
```go
func configChange(_ fsnotify.Event)
```
Конфигурация обновляется при изменении файла.
### 3. Reload по сигналу SIGHUP
Добавлена функция:
```go
loopSigHup()
```
Это стандартный UNIX-подход для reload конфигурации.

## 8. Улучшение тестирования
PR добавляет большое количество unit-тестов.
#### Новые тесты
```
api_v1_test.go
api_v2_test.go
handlers_test.go
resource_v1_test.go
resource_v2_test.go
router_test.go
config_test.go
```
Mock интерфейсов:
```
ApiHandlers
mockApiHandlers.EXPECT().apiV1()
```
Это повышает качество тестирования.

## 9. Новые зависимости
Добавлены:
```
github.com/google/subcommands
golang.org/x/mod
golang.org/x/sync
golang.org/x/tools
```
Используются для:
- tooling
- генерации кода
- concurrency utilities

## 10. Преимущества PR
### 1. Улучшенная архитектура
Код теперь соответствует:
- Clean Architecture
- Layered Architecture
### 2. Поддержка API versioning
```
/api/v1
/api/v2
```
### 3. Dependency Injection
Используется Wire.
### 4. Hot reload конфигурации
Через:
```
fsnotify
SIGHUP
```
### 5. Высокое покрытие тестами
Добавлены unit tests.

## 11. Общая оценка PR
Критерий | Оценка
-- | --
Архитектура | 9/10
Читаемость | 9/10
Тестируемость | 9/10
Расширяемость | 9/10
Надежность | 8/10

## 12. Итог
Pull Request №29 выполняет крупный архитектурный рефакторинг auth-сервера.

Основные результаты:
* введена версионированная API архитектура
* выделен слой ресурсов
* внедрен dependency injection
* добавлен горячий reload конфигурации
* значительно расширено unit-тестирование

В результате система становится:
- более модульной
- более расширяемой
- более тестируемой
- более готовой к production.