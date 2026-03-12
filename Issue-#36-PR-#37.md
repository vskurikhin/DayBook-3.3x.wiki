Анализ Pull Request #37

Репозиторий: vskurikhin/DayBook-3.3x
Pull Request: https://github.com/vskurikhin/DayBook-3.3x/pull/37

# 📋 Общий обзор PR

Pull Request #37 продолжает архитектурную эволюцию сервера аутентификации в проекте DayBook. Основной фокус изменений:

- улучшение обработки ошибок
- повышение тестируемости
- упрощение dependency injection
- улучшение структуры CLI
- улучшение структурированного логирования
- добавление поддержки pprof debug endpoints
- введение нового типа обработчика APISyncHandler
- расширение конфигурации окружения (DebugPprof)
- существенная переработка unit-тестов router
- добавление вспомогательных структур для тестирования

В целом PR развивает изменения предыдущих PR (№33–35), в которых происходил переход на модель propagate error вверх по стеку вместо принудительного завершения процесса.

# Основные изменения
## 1. Расширение конфигурации окружения
Файл: `auth/internal/server/env/env.go`
Добавлено новое поле:
```go
DebugPprof bool `env:"SERVER_DEBUG_PPROF_API" envDefault:"false"`
```
### Назначение
Флаг включает pprof debug endpoints.

Это позволяет включать профилирование:
```
/debug
/debug/profile
/debug/heap
/debug/goroutine
...
```
### Плюсы
* хорошая практика для production-debugging
* включается через env-переменную
* по умолчанию отключено

### Рекомендации
Можно добавить документацию переменной:
```
SERVER_DEBUG_PPROF_API=true
```
## 2. Подключение pprof endpoints
Файл: `handler/router.go`
Добавлен условный mount:
```go
if env.Values().DebugPprof {
    r.Route("/debug", func(r chi.Router) {
        r.HandleFunc("/", pprof.Index)
        r.HandleFunc("/cmdline", pprof.Cmdline)
        r.HandleFunc("/profile", pprof.Profile)
        ...
    })
}
```
### Плюсы

✔ стандартный набор Go pprof

✔ управляется env переменной

✔ не влияет на production при отключении

## 3. Новый тип обработчика APISyncHandler
Добавлен новый handler:
```go
type APISyncHandler func(w http.ResponseWriter, r *http.Request) error
```
## 4. Большая переработка router_test
Файл: `handler/router_test.go`
### Добавлено
* table driven tests
* mock environments
* тесты debug endpoints
* тесты CORS
* тесты методов

### Пример
```go
tests := []testType{
    {
        name: "positive #1 returns 200 (OK) endpoint /auth/api/v1",
        ...
    }
}
```
### Плюсы

✔ масштабируемость тестов

✔ меньше дублирования

✔ легче добавлять кейсы

## Качество кода
### Плюсы PR
#### 1. Добавлен pprof debug
Очень полезно для:
- performance profiling
- memory debugging
#### 2. Улучшены тесты router
Используется:
- table driven tests
- gomock
- httptest
#### 3. Исправлены flaky тесты
Улучшена стабильность CI.
#### 4. Улучшена читаемость router constants
Теперь:
```
HeapURL
BlockURL
Trace
SymbolURL
```
