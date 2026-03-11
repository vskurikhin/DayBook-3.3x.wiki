# Pull Request #33
## Общий обзор
Pull Request #33 содержит несколько логически связанных изменений, направленных на:

1. Интеграцию Swagger/OpenAPI документации
2. Улучшение обработки ошибок конфигурации и environment
3. Улучшение обработки контекста в HTTP handler
4. Обновление CLI и конфигурации сервера
5. Повышение test coverage
6. Стандартизацию портов и API base path

PR является архитектурным улучшением + улучшением наблюдаемости API.

## Основные архитектурные изменения
### 1. Интеграция Swagger документации
#### Добавлено
Новый файл: `auth/docs/swagger.yaml`
#### Также добавлены Swagger-аннотации
В `main.go`:
```go
// @title DayBook Auth API
// @version 0.0.1
// @description API for authentication in DayBook
// @host localhost:8089
// @BasePath /auth/api
// @schemes http
```
В ресурсах:
```
resource_v1.go
resource_v2.go
```
Пример:
```go
// @Summary Ok Краткое содержание
// @Description Ok - Описание (v2)
// @ID ResourceV2-ok
// @Tags ok
// @Produce json
// @Success 200 {object} APIResponse{data=[]map[string]string}
// @Router /v2/ok [get]
```
#### Плюсы:
✔ автоматическая генерация API документации

✔ возможность использовать Swagger UI

✔ улучшение developer experience

### 2. Изменения Makefile (Swagger generation)
```makefile
swag init --parseInternal --st -ot yaml -g $(MAIN_GO) --output $(DOCS_DIR)
```
#### Изменения
Опция | Назначение
-- | --
--parseInternal | включает internal пакеты
--st | генерация схем
-ot yaml | output формат YAML

Также изменена постобработка:
```makefile
gsed -i 's/host: localhost:8089/host: $(ADDRESS)/' swagger.yaml
```
#### Плюсы
✔ документация отражает реальный адрес сервера

✔ YAML удобнее для CI/CD


# Изменение API Base Path
В `router.go`:
### Было
```go
BaseURL = "/api"
```
Стало
```go
BaseURL = "/auth/api"
```
### Причина
Это изменение делает API:
```
/auth/api/v1/ok
/auth/api/v2/ok
```
Это правильно для микросервисной архитектуры.


# Изменения конфигурации
### Улучшение логирования reload конфигурации
В `config.go` добавлено:
```go
slog.Info(
    "Config file changed, reload fail",
    slog.String("file", viper.ConfigFileUsed()),
    slog.String("error", err.Error()),
)
```
### Раньше
```go
func EnvironmentsLoad() *Config
```
### ошибка парсинга просто логировалась:
```go
slog.Error(...)
return &Config{}
```
### Стало
```go
func EnvironmentsLoad() (*Config, error)
```
### Теперь
```go
if err := env.Parse(&values); err != nil {
    return nil, err
}
```
Это важное улучшение

Теперь:
* ошибки не скрываются
* App может корректно завершиться


# Улучшение CLI команды run
В `run.go`:
### Было
```go
env := envLoad()
```
Стало
```go
env, errEnvLoad := envLoad()
if errEnvLoad != nil {
    return errEnvLoad
}
```
### Плюсы
✔ fail-fast

✔ корректная обработка ошибок


# Изменение APIHandler (обработка context)
### Было
```go
select {
case <-ctx.Done():
    return
default:
    ...
}
```
### Стало
Handler выполняется в goroutine:
```go
done := make(chan struct{})

go func() {
    defer close(done)
    ...
}()
```
Далее:
```go
select {
case <-ctx.Done():
    return
case <-done:
    return
}
```
Что это даёт
Handler теперь **реагирует на отмену контекста**.
Плюсы
✔ корректная cancellation semantics

✔ предотвращение блокировок


# Улучшение тестов
Добавлены тесты для:
- ошибок env
- ошибок config
- context cancellation
- App error handling

### Пример
```go
TestRunCmd_EnvLoad_ShouldReturnTestError
```
Проверяет:
```
envLoad → error
runCmd → error
server не запускается
```
Это хороший **unit test для App orchestration**.


# Изменения зависимостей
Добавлены библиотеки:
```
github.com/swaggo/swag
github.com/go-openapi/*
```
Назначение:
* генерация OpenAPI
* поддержка swagger
Также обновлены:
```
golang.org/x/tools
golang.org/x/sync
golang.org/x/mod
```


# Изменения APIResponse
Добавлены теги:
```go
swaggerignore:"true"
```
```go
Data    interface{} `swaggerignore:"true"`
Error   string      `swaggerignore:"true"`
```
Причина
Swagger не умеет корректно выводить `interface{}`.
Теги исключают поля из схемы.


# Изменение default port
Во многих местах:
```
8080 → 8089
```
Изменено:
- CLI flags
- тесты
- swagger
- server comments
- config tests

Это **унификация порта сервера**.


# Оценка качества изменений
Категория | Оценка
-- | --
Архитектура | ⭐⭐⭐⭐☆
Качество кода | ⭐⭐⭐⭐☆
Тестирование | ⭐⭐⭐⭐⭐
Документация API | ⭐⭐⭐⭐⭐
Observability | ⭐⭐⭐⭐☆


# Основные улучшения PR
## 1️⃣ Добавлена Swagger документация
Теперь API можно документировать автоматически.
## 2️⃣ Улучшена обработка ошибок
Ошибки больше не игнорируются:
* env
* config
## 3️⃣ Улучшена тестируемость
Добавлены тесты для:
- CLI
- env
- config
## 4️⃣ Улучшена архитектура API
* Swagger annotations
* стандартный APIResponse


# Итог
Pull Request #33 является **качественным инфраструктурным улучшением проекта**.
Основные достижения:
* добавлена **Swagger документация**
* улучшена **обработка ошибок**
* улучшена **архитектура**
* повышено **покрытие тестами**
* улучшена **наблюдаемость системы**