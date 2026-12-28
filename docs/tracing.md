# Трассировка

- [Введение](#introduction)
- [Экспорт trace](#exporting-traces)
    - [Sentry](#sentry)
    - [Выборка trace](#sampling)
- [Что трассируется](#whats-traced)
    - [Данные в экспортируемых span](#what-spans-export)
- [Собственные span](#your-own-spans)
- [Трассировка между сервисами](#traces-across-services)
- [Другие способы экспорта](#exporting-another-way)

<a name="introduction"></a>
## Введение

Если страница долго загружается или endpoint API медленно отвечает, trace показывает, на что именно ушло время. Из каждого запроса получается временная шкала, на которой видны отдельные span для всех запросов к базе данных, операций с cache и исходящих HTTP-запросов. По длительности этих span видно, какой шаг занял больше всего времени. Laravel использует [OpenTelemetry](https://opentelemetry.io), чтобы экспортировать trace в любую систему, которая принимает OTLP, например в Sentry или Grafana.

Чтобы начать пользоваться трассировкой, не нужно вручную добавлять код в приложение. Laravel уже записывает span для запросов, консольных команд, job в queue, запросов к базе данных и других операций из раздела [«Что трассируется»](#whats-traced). Как только вы укажете endpoint экспортёра, trace начнут поступать в систему трассировки.

<a name="exporting-traces"></a>
## Экспорт trace

Чтобы экспортировать trace, задайте стандартные переменные окружения OpenTelemetry в файле `.env`. Laravel начнёт экспорт, как только вы укажете endpoint.

```ini
OTEL_SERVICE_NAME=storefront
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

Чтобы опробовать трассировку локально, можно запустить [Jaeger](https://www.jaegertracing.io) в Docker. Он принимает trace по указанному выше endpoint, а его интерфейс доступен по адресу `http://localhost:16686`.

```shell
docker run --rm -p 4318:4318 -p 16686:16686 jaegertracing/jaeger
```

В большинстве приложений задают следующие переменные окружения.

| Переменная | Назначение |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Базовый URL для отправки trace. Laravel добавляет к нему `/v1/traces`. |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | Полный URL для отправки trace. Если задана эта переменная, Laravel использует адрес как есть, без добавления `/v1/traces` к базовому URL. |
| `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | Заголовки, которые нужно включать в запрос, например ключ API `x-api-key=secret`. |
| `OTEL_SERVICE_NAME` | Имя сервиса, по которому система трассировки группирует trace. По умолчанию используется `APP_NAME`. |
| `OTEL_RESOURCE_ATTRIBUTES` | Дополнительные атрибуты сервиса, например `deployment.environment.name=production`. |
| `OTEL_SDK_DISABLED` | Установите значение `true`, чтобы отключить экспорт и сохранить настройки endpoint. |

Laravel собирает span в группы и экспортирует их в фоне, поэтому система трассировки не задерживает обработку входящих запросов. Если она недоступна, приложение продолжает работать и пишет предупреждение в log. Перед завершением консольной команды или остановкой сервера Laravel экспортирует все оставшиеся span. Пока endpoint не настроен, Laravel вообще не записывает span, поэтому трассировка не расходует ресурсы приложения.

<a name="sentry"></a>
### Sentry

[Sentry](https://sentry.io) принимает trace по OTLP. В настройках проекта откройте раздел **Client Keys (DSN)**, найдите endpoint для приёма trace по OTLP и публичный ключ проекта, затем добавьте их в файл `.env`.

```ini
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://o123456.ingest.us.sentry.io/api/7891011/integration/otlp/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-sentry-auth=sentry sentry_key=your-public-key"
```

Если вы хотите отправлять в Sentry и ошибки, смотрите раздел [«Sentry»](logging.md#sentry) в руководстве по logging.

<a name="sampling"></a>
### Выборка trace

По умолчанию Laravel экспортирует каждый trace. При высокой нагрузке в production такой экспорт может обойтись дорого. Можно настроить правило выборки, чтобы сохранять заданную долю trace.

```ini
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

С этими настройками Laravel сохраняет 10 % trace, которые начинаются в вашем сервисе. Если запрос продолжает trace, начатый в другом сервисе, Laravel следует решению о выборке, принятому тем сервисом. Так trace либо сохраняется целиком, либо пропускается.

<a name="whats-traced"></a>
## Что трассируется

Laravel задаёт имена и атрибуты для каждого span по семантическим соглашениям OpenTelemetry.

| Span | Имя |
| --- | --- |
| Каждый HTTP-запрос, кроме запросов к [маршруту для health check](routing.md#the-health-route) | Метод и маршрут (`GET /users/{user}`). Для нестандартного метода используется `HTTP` и маршрут |
| Каждая [консольная команда](console.md), кроме [долгоживущих команд](console.md#long-running-commands) | Имя команды (`reports:generate`) |
| Каждая попытка выполнить [job из queue](queues.md) | Имя job |
| Каждая [задача по расписанию](scheduling.md) | Имя задачи |
| Каждый [тик](tasks.md#ticks) | Имя тика |
| Каждая [фоновая задача](tasks.md#background-work), запущенная через `r.Background` или `laravel.Background` | `background` |
| Каждое продвижение [run для workflow](workflows.md#how-a-run-advances) | `workflow` и имя workflow (`workflow orders.checkout`) |
| Каждая попытка выполнить [шаг workflow](workflows.md#steps) | `step` и имя шага (`step charge card`) |
| Каждая попытка выполнить [исходящий HTTP-запрос](http-client.md) | HTTP-метод (`GET`) или `HTTP` |
| Каждый запрос к [базе данных](database.md) | Операция SQL и таблица (`SELECT orders`). Если операция не относится к таблице, указывается только операция |
| Каждое начало, commit или откат [транзакции базы данных](database.md#transactions) | `BEGIN`, `COMMIT` или `ROLLBACK` |
| Каждая операция с [cache](cache.md) | Имя операции (`cache.get`) |
| Каждая команда, конвейер или транзакция [Redis](redis.md) | Имя команды (`GET`), `PIPELINE` или `MULTI` |
| Рендеринг и отправка каждого [письма](mail.md#tracing-and-logging) | `mail.render` или `mail.send` |
| Отправка каждого [SMS](notifications.md#sms-notifications) | `sms.send` |

Laravel отмечает span как завершившийся ошибкой, если входящий запрос возвращает код состояния `5xx` или консольная команда завершается ошибкой. Span также помечается ошибкой, если она произошла при попытке выполнить job, при выполнении задачи по расписанию, тика, фоновой задачи, run для workflow или его шага. Это же правило действует при ошибке запроса к базе данных, операции с cache, команды Redis, отправки письма или SMS. У исходящего запроса span помечается ошибкой, если в ответ приходит код `4xx` или `5xx` либо ответа нет вовсе. Чтение из cache завершается ошибкой и в том случае, если значение не удаётся декодировать в запрошенный тип.

При повторе исходящего запроса для каждой попытки создаётся отдельный span и отправляется свой `traceparent`. Например, если на исходный запрос пришёл ответ `503`, а на повторный — `200`, в trace сначала появится span `GET` с ошибкой, а затем успешный span. У второго span атрибут `http.request.resend_count` будет равен `1`.

<a name="what-spans-export"></a>
### Данные в экспортируемых span

Trace часто передаются из вашей инфраструктуры в сторонний сервис трассировки. Поэтому Laravel исключает из них данные пользователей. В span никогда не попадают значения привязанных параметров SQL-запросов, аргументы команд Redis, значения из cache, адреса электронной почты, темы и тексты писем, номера телефонов и тексты SMS, а также тела ответов на исходящие запросы:

- В `db.query.text` попадает текст SQL-запроса, в котором каждый литерал заменён на `?`. Например, `where email = 'taylor@laravel.com'` экспортируется как `where email = ?`. Заполнители вроде `$1` остаются в исходном виде.
- Из `url.full` исходящего запроса удаляются имя пользователя и пароль, а каждое значение в строке запроса заменяется на `REDACTED`. Например, `?token=abc` экспортируется как `?token=REDACTED`. Для запросов, отправленных с [`httpclient.RedactURL`](http-client.md#authentication) (включая запросы к webhook Slack и ответы на взаимодействия), в span сохраняются только схема и хост.
- Если одна из операций самого Laravel завершается ошибкой, в span записываются её тип в атрибуте `error.type` и краткое описание, в котором нет данных. Примеры таких описаний — `database error 22P02`, когда PostgreSQL не смог привести значение к нужному типу, `redis error WRONGTYPE`, `HTTP 404`, `timeout`, `cache decode failed` и `Resend rejected the email with HTTP 422`. Если запрос, команда или job завершаются ошибкой, которая оборачивает одну из этих ошибок (например, вы вернули её как `fmt.Errorf("charge: %w", err)`), в соответствующем span сообщение об ошибке заменяется тем же кратким описанием.
- Ошибка JSON может содержать значение, которое не удалось обработать, поэтому её записывают как `JSON error`, а атрибуту `error.type` присваивают значение `json`. Это относится к job в queue, у которого payload больше не декодируется, к ответу, который не удалось закодировать в JSON, и к любой ошибке из `encoding/json`, которую оборачивает ваш код.
- Для любой другой ошибки из вашего кода сохраняется исходное сообщение (например, `the payment gateway timed out`), а `error.type` получает значение `_OTHER`, поскольку это сообщение написали вы.

Полная информация об ошибке по-прежнему попадает в log и в [отчёты об ошибках](errors.md#reporting-errors). Там можно увидеть, что именно пошло не так.

Из собственных записей log Laravel переносит в события span только идентификаторы, количества, длительности, статусы, имена и краткие описания ошибок. Почтовый и SMS-транспорты, которые пишут в log, оставляют предпросмотр каждого сообщения только в log. Записи сторонних пакетов, сделанные через `slog`, тоже остаются в log, поскольку Laravel не знает, какие данные они могут содержать. Ваши собственные записи экспортируются в том виде, в каком вы их пишете. Пути URL, параметры маршрутов и ключи cache также экспортируются без изменений. Следите, чтобы в них и в ваших записях не было секретов.

Когда запрос возвращает строки (например, при вызове `QueryContext`), его span остаётся открытым до закрытия набора строк. Так в его длительность входит время чтения строк. В span для Redis также записываются адрес сервера, порт и номер базы данных, чтобы было видно, на каком сервере выполнялась медленная команда.

При включённой трассировке OpenTelemetry записи log в формате JSON также содержат `trace_id` и `span_id` активного span. По ним инструменты для работы с log могут построить прямую ссылку на trace.

Laravel находит текущий span в переданном `context.Context`. Поэтому запрос к базе данных, операция с cache или исходящий запрос попадут в trace, только если передать им контекст запроса, команды, job или [собственного span](#your-own-spans). Передавайте `r` или контекст `ctx`, который получает команда или job, дальше в код, который выполняет операцию. Новый контекст `context.Background()` не содержит ни span, ни вашего приложения, поэтому запросы с таким контекстом не попадут ни в один trace.

<a name="your-own-spans"></a>
## Собственные span

Встроенные span Laravel показывают, какой запрос выполнялся медленно, но не показывают, какой участок вашего кода его запустил. Чтобы увидеть свои функции в trace, оберните их в собственные span с помощью `tracing.Start`. Такой span станет дочерним по отношению к активному span запроса или команды. Если передать контекст, который вернул `tracing.Start`, в запросы к базе данных или исходящие запросы, их span станут дочерними для вашего span.

Например, эта функция находит самые популярные посты пользователя для еженедельной рассылки с дайджестом.

```go
package digest

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/tracing"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	ctx, span := tracing.Start(ctx, "PopularPosts", "user.id", user.ID)
	defer span.End()

	return model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereGt("votes", 100).
		OrderByDesc("votes").
		Limit(5).
		Get(ctx)
}
```

В span записываются только те атрибуты, которые вы передали в `tracing.Start`. Можно передать пары ключей и значений, как в `slog` (`"user.id", user.ID`), значения `slog.Attr` или значения `attribute.KeyValue` из OpenTelemetry. В этом примере в span записывается ID пользователя, а чувствительные данные, например адрес электронной почты, в trace не попадают. Возвращаемый тип `tracing.Span` — это псевдоним типа `trace.Span` из OpenTelemetry. По ходу работы можно добавлять атрибуты через `span.SetAttributes` или отметить span как завершившийся ошибкой через `span.SetStatus(codes.Error, err.Error())`.

Все сообщения, которые вы [записываете в log](logging.md) с контекстом span и с уровнем не ниже заданного, добавляются в этот span как события. Работа, которую вы запускаете через [пакет `task`](tasks.md), и [фоновая работа](context.md#background-work), запущенная через `r.Background` или `laravel.Background`, остаются в том span, из которого их запустили.

У [долгоживущей команды](console.md#long-running-commands) нет своего span, поэтому Laravel не трассирует её запросы. Внутри такой команды `tracing.Start` открывает корневой span нового trace. Так можно открывать по одному span на каждый цикл работы. Например, если команда `feeds:watch` обновляет ленты каждые пять минут, функция, которую команда вызывает на каждом цикле, может открыть свой span. Тогда каждое обновление появится в отдельном trace.

```go
func refresh(ctx context.Context) error {
	ctx, span := tracing.Start(ctx, "feeds:refresh")
	defer span.End()

	return refreshFeeds(ctx)
}
```

В этом примере под `refreshFeeds` подразумевается код вашего приложения, который загружает каждую ленту и сохраняет новые посты из неё.

<a name="traces-across-services"></a>
## Трассировка между сервисами

Когда один сервис обращается к другому, Laravel автоматически передаёт контекст trace в заголовках W3C Trace Context. Входящий запрос с заголовком `traceparent` продолжает trace вызывающего сервиса. Каждый [исходящий HTTP-запрос](http-client.md) передаёт заголовок `traceparent`, чтобы вызываемые сервисы могли продолжить ваш trace.

Если ваше приложение принимает запросы напрямую из интернета, клиенты могут задавать ID trace и влиять на то, какие запросы Laravel отбирает для трассировки. Чтобы игнорировать входящие заголовки `traceparent` и `tracestate`, задайте `IgnoreIncomingTraces` в callback `Configure` в файле `bootstrap/app.go`.

```go
Configure: func(cfg *config.Config, _ *config.Env) {
	cfg.Tracing.IgnoreIncomingTraces = true
},
```

Если в контексте запроса уже есть span, Laravel использует его и при этой настройке. Иначе Laravel начинает новый trace. Исходящие запросы продолжают активный trace.

[Job из queue](queues.md) тоже продолжает trace запроса или команды, которые его отправили, даже если его выполняет worker на другом сервере. Каждый job в [цепочке](queues.md#job-chains) продолжает trace предыдущего job. Когда [планировщик](scheduling.md) запускает консольную команду по расписанию, Laravel добавляет span команды как дочерний к span задачи, поэтому вся работа `schedule:run` видна в одном trace. У долгоживущей команды `schedule:work` своего span нет, поэтому каждая запущенная ею задача начинает отдельный trace, а span её команды становится дочерним по отношению к span задачи. Laravel передаёт контекст trace через переменные окружения `TRACEPARENT` и `TRACESTATE`. Внешние программы и команды оболочки, которые читают эти переменные, автоматически продолжают тот же trace.

<a name="exporting-another-way"></a>
## Другие способы экспорта

Переменные окружения `OTEL_*` настраивают экспортёр, который отправляет данные по OTLP поверх HTTP. Если вам нужен другой экспортёр, например из Go-модуля поставщика системы трассировки или с выводом в stdout для локальной отладки, создайте собственный провайдер трассировщиков OpenTelemetry. Сначала добавьте SDK OpenTelemetry и экспортёр в свой модуль.

```shell
go get go.opentelemetry.io/otel/sdk go.opentelemetry.io/otel/exporters/stdout/stdouttrace
```

Затем укажите провайдер в опции `TracerProvider` в `main.go`. В этом примере провайдер выводит каждый span в терминал, чтобы можно было локально посмотреть его атрибуты.

```go
package main

import (
	"log"

	laravel "go.laravel.com"
	"go.opentelemetry.io/otel/exporters/stdout/stdouttrace"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"

	"app/bootstrap"
)

func main() {
	options := bootstrap.Options()

	exporter, err := stdouttrace.New(stdouttrace.WithPrettyPrint())
	if err != nil {
		log.Fatal(err)
	}
	options.TracerProvider = sdktrace.NewTracerProvider(sdktrace.WithBatcher(exporter))

	laravel.Run(options)
}
```

Если вы задали свой провайдер, Laravel использует его вместо экспортёра, настроенного через `OTEL_*`, и корректно останавливает его при завершении приложения. Если задать провайдер в `main.go` вместо `bootstrap/app.go`, во время тестов span не будут выводиться.

Функция `main` создаёт провайдер до того, как Laravel прочитает `.env`. Поэтому SDK OpenTelemetry берёт переменные, такие как `OTEL_SERVICE_NAME` и `OTEL_TRACES_SAMPLER`, только из окружения процесса, без учёта значений из файла `.env`. Чтобы задать имя сервиса в коде, передайте провайдеру ресурс через `sdktrace.WithResource`.
