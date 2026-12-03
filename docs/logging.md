# Logging

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Уровни log](#log-levels)
    - [Форматы](#formats)
    - [Каналы](#channels)
    - [Уровни и форматы каналов](#channel-levels-and-formats)
- [Запись сообщений в log](#writing-log-messages)
    - [Структурированные поля](#structured-fields)
- [Контекст запроса](#request-context)
    - [ID запросов](#request-ids)
    - [Команды, job и задачи по расписанию](#command-context)
    - [Добавление значений в контекст](#adding-context)
- [Ошибки и паники](#errors-and-panics)
- [Записи фреймворка в log](#framework-log-lines)
- [Отправка записей log в другие места](#sending-logs-elsewhere)
    - [Sentry](#sentry)

<a name="introduction"></a>
## Введение

В Laravel изначально доступен структурированный logging. Он помогает понять, что происходит в приложении, когда что-то идёт не так. Сообщения можно записывать в стандартный поток ошибок, в отдельный файл на каждый день или в оба канала сразу, обычным текстом или в формате JSON. Laravel автоматически помечает каждую запись log данными запроса, команды или job, от которых она поступила. Так даже в большом потоке записей в production можно проследить отдельную операцию.

Для записи сообщений используйте `log/slog`, пакет структурированного logging в Go. При запуске приложения Laravel делает свой logger вариантом по умолчанию для `slog`. Поэтому все пакеты, которые пишут через `slog`, используют те же каналы и тот же формат.

<a name="configuration"></a>
## Конфигурация

С настройками из файла `.env` нового приложения Laravel пишет сообщения уровня `info` и выше в стандартный поток ошибок. Файлы log Laravel пишет, только если включён канал `daily`.

```ini
LOG_CHANNEL=stderr
LOG_LEVEL=info
```

При настройке logging Laravel читает следующие переменные окружения:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `LOG_LEVEL` | [Уровень](#log-levels) записываемых сообщений. Для отдельных пакетов можно задать свой уровень, например `info,sms=debug` | `info` |
| `LOG_FORMAT` | [Формат](#formats): `text` или `json` | `text` |
| `LOG_CHANNEL` | [Каналы](#channels) для записи, например `stderr,daily` | `stderr` |
| `LOG_DAILY_LEVEL`, `LOG_STDERR_LEVEL`, `LOG_STDOUT_LEVEL` | [Уровень отдельного канала](#channel-levels-and-formats) | `LOG_LEVEL` |
| `LOG_DAILY_FORMAT`, `LOG_STDERR_FORMAT`, `LOG_STDOUT_FORMAT` | [Формат отдельного канала](#channel-levels-and-formats) | `LOG_FORMAT` |
| `LOG_DAILY_DAYS` | Сколько дней канал `daily` хранит файлы. Значение `0` сохраняет все файлы | `14` |

<a name="log-levels"></a>
### Уровни log

Уровень log определяет, какие сообщения Laravel записывает: `debug`, `info`, `warning` или `error`. Laravel пишет сообщения заданного уровня и выше. Например, при `info` он записывает сообщения уровней `info`, `warning` и `error`, а сообщения уровня `debug` пропускает.

Уровень применяется и к вашим сообщениям, и к сообщениям Laravel. Например, с `LOG_LEVEL=debug` вы увидите каждый запрос приложения к базе данных и другие [записи фреймворка в log](#framework-log-lines), которые Laravel пишет на уровне `debug`.

Чтобы задать отдельным пакетам другой уровень, добавьте записи вида `package=level` в `LOG_LEVEL` через запятую. Имя пакета может совпадать с полным путём импорта или с его последними сегментами. Например, эта настройка оставляет для большинства пакетов уровень `info`, включает уровень `debug` для `app/orders` и повышает уровень для `sms` до `warning`:

```ini
LOG_LEVEL=info,app/orders=debug,sms=warning
```

<a name="formats"></a>
### Форматы

В формате `text` каждое сообщение записывается одной строкой из пар `key=value`. Такие строки удобно читать в терминале при локальной разработке. Формат `json` записывает по одному объекту JSON на строку. Это удобно в production, когда сервис собирает записи log и индексирует их поля:

```ini
LOG_FORMAT=json
```

В начале каждой строки JSON идут время сообщения `time` в UTC, уровень `level` строчными буквами (`debug`, `info`, `warning` или `error`) и текст `message`. За ними идут структурированные поля записи и теги текущего запроса, команды, job или задачи, если они выполняются. Значения, которые вы [добавили в контекст](#adding-context) через `log.With`, попадают в `context`. Например, обработчик, который записывает данные заказа во время запроса, выдаёт такой объект JSON в одну строку (здесь он разбит на строки для удобства чтения):

```json
{
    "time": "2026-11-10T03:53:15.478213Z",
    "level": "info",
    "message": "Order placed.",
    "order": 1042,
    "total": 4999,
    "request_id": "ab42b08da41e7b2ddd21a1bf552b06d7",
    "context": {
        "tenant": "acme"
    }
}
```

В [Laravel Cloud](https://laravel.com/cloud) канал `laravel-cloud-socket` отправляет такие же строки JSON на страницу Logs. Если включена [трассировка](tracing.md) и есть активный span, строки JSON также содержат `trace_id` и `span_id`. По ним можно переходить от записей log к trace и обратно.

<a name="channels"></a>
### Каналы

Каналы определяют, куда Laravel записывает сообщения:

| Канал | Куда пишет |
| --- | --- |
| `stderr` | Стандартный поток ошибок, из которого менеджеры процессов и контейнеры собирают записи log. Канал по умолчанию. |
| `stdout` | Стандартный поток вывода. |
| `daily` | Отдельный файл на каждый день в `storage/logs` (например, `laravel-2026-11-12.log`). |

Чтобы писать сразу в несколько каналов, перечислите их имена через запятую в `LOG_CHANNEL`.

<a name="channel-levels-and-formats"></a>
### Уровни и форматы каналов

По умолчанию `LOG_LEVEL` и `LOG_FORMAT` действуют на все каналы. Чтобы задать отдельному каналу другой минимальный уровень, используйте `LOG_DAILY_LEVEL`, `LOG_STDERR_LEVEL` или `LOG_STDOUT_LEVEL`.

Чтобы сохранять копию предупреждений и ошибок локально, добавьте `daily` в `LOG_CHANNEL` в файле `.env`. С такой конфигурацией Laravel по-прежнему пишет сообщения уровня `info` и выше в стандартный поток ошибок, а на диск сохраняет только предупреждения и ошибки:

```ini
LOG_CHANNEL=stderr,daily
LOG_LEVEL=info
LOG_DAILY_LEVEL=warning
```

Чтобы задать каналу свой формат, используйте `LOG_DAILY_FORMAT`, `LOG_STDERR_FORMAT` или `LOG_STDOUT_FORMAT`. Например, с такой конфигурацией Laravel пишет в `stderr` обычным текстом, а в ежедневные файлы — в формате JSON:

```ini
LOG_CHANNEL=stderr,daily
LOG_FORMAT=text
LOG_DAILY_FORMAT=json
```

<a name="writing-log-messages"></a>
## Запись сообщений в log

Функции из `log/slog` позволяют писать сообщения в log из любой части приложения. Для каждого уровня есть своя функция:

```go
slog.DebugContext(ctx, "Looking up the user.")
slog.InfoContext(ctx, "Order placed.")
slog.WarnContext(ctx, "The mail provider is slow.")
slog.ErrorContext(ctx, "The welcome email couldn't be sent.")
```

В обработчике передавайте в качестве контекста запрос `r`, а в остальных местах — тот `ctx`, который получает ваш код. Тогда к каждому сообщению автоматически добавится [контекст](#request-context) текущего запроса, команды или job и вам не придётся вручную записывать ID запроса в log. В записях, сделанных без контекста (например, через `slog.Info`), этих данных нет. Поэтому всегда используйте функции, имена которых заканчиваются на `Context`.

<a name="structured-fields"></a>
### Структурированные поля

Если сообщение в log относится к конкретной записи, например к заказу или пользователю, передавайте её данные в структурированных полях отдельно от текста сообщения. Когда текст сообщения не меняется, такие сообщения легко искать и считать. Каждое поле задаётся ключом, за которым следует значение. Например, этот обработчик записывает в log каждый заказ клиента:

```go
package orders

import (
	"log/slog"

	"go.laravel.com/web"

	"app/store"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Product int `json:"product"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	order, err := store.PlaceOrder(r, form.Product)
	if err != nil {
		return web.Fail(err)
	}

	slog.InfoContext(r, "Order placed.", "order", order.ID, "total", order.Total)

	return web.Created(order)
}
```

В формате `text` поля идут после сообщения. В формате `json` каждое поле становится ключом JSON, поэтому сервис сбора log может найти все записи по заказу `1042`:

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7
```

Чтобы объединить связанные поля под одним ключом (например, ID клиента и его адрес электронной почты), используйте `slog.Group`. В формате `text` имя группы становится префиксом каждого её ключа (`customer.id=7`):

```go
slog.InfoContext(r, "Order placed.",
	"order", order.ID,
	slog.Group("customer", "id", order.UserID, "email", order.Email),
)
```

<a name="request-context"></a>
## Контекст запроса

Приложение обрабатывает много запросов параллельно, поэтому записи log разных запросов идут вперемешку. Чтобы можно было проследить отдельный запрос, Laravel присваивает ему ID и добавляет его под ключом `request_id` в каждое сообщение, записанное с контекстом этого запроса. Это относится и к сообщениям приложения, и к сообщениям пакетов:

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Looking up the user." request_id=4bf92f3577b34da6a3ce929d0e0e4736
```

Когда запрос завершается, Laravel также записывает его [статус и длительность](#framework-log-lines).

<a name="request-ids"></a>
### ID запросов

В каждом ответе ID запроса передаётся в заголовке `X-Request-Id`. Если пользователь сообщит об ошибке, по этому ID можно найти нужные записи в log. Если запрос уже пришёл с заголовком `X-Request-Id`, например от балансировщика нагрузки, Laravel сохраняет его. Чтобы прочитать ID запроса внутри обработчика, вызовите `r.ID()`:

```go
func Show(r *web.Request) *web.Response {
	return web.Text("Your request was " + r.ID())
}
```

Если ваш код получает только контекст, например в сервисе, вызванном из обработчика, используйте `web.RequestID(ctx)`.

<a name="command-context"></a>
### Команды, job и задачи по расписанию

Laravel помечает и записи о работе, которая выполняется вне HTTP-запроса. В каждой записи, сделанной с контекстом [консольной команды](console.md), указывается имя команды:

```text
time=2026-11-10T04:00:00.112Z level=INFO msg="Generating the monthly report." command=reports:generate
```

[Длительно работающие команды](console.md#long-running-commands), такие как `serve`, `schedule:work` и `queue:work`, не помечают строки своими именами. У каждого запроса, [задачи по расписанию](scheduling.md), [тика](tasks.md#ticks), [job из queue](queues.md) и [workflow](workflows.md), которые выполняют эти команды, свои отметки в log. У задачи по расписанию её имя пишется в `task`, у тика — в `tick`. У job имя и ID пишутся в `job` и `job_id`, у workflow имя и ID его run — в `workflow` и `workflow_run` (при выполнении шага добавляются `step` и `attempt`).

<a name="adding-context"></a>
### Добавление значений в контекст

Иногда во все записи log за время запроса нужно добавить общие данные, например текущий tenant в мультитенантном приложении. Любое значение, добавленное в контекст запроса функцией `log.With` из пакета `log` фреймворка Laravel, автоматически попадёт во все последующие записи с этим контекстом. Удобно добавлять такие значения в [middleware](middleware.md):

```go
package middleware

import (
	"strings"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func IdentifyTenant(r *web.Request, next web.Next) *web.Response {
	tenant, _, _ := strings.Cut(r.Host, ".")

	return next(r.WithContext(log.With(r, "tenant", tenant)))
}
```

Это значение попадёт в записи кода, выполняемого при обработке запроса, и в данные об ошибках, о которых сообщает запрос. Его получат и [job](queues.md), которые запрос отправляет в queue. В формате `text` значение идёт после полей самого сообщения, а в формате `json` попадает в `context`:

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7 tenant=acme
```

Для записи о завершении запроса Laravel использует исходный контекст. Поэтому в этой записи есть ID запроса, а значений, добавленных в middleware, нет. Чтобы сохранить значение и не писать его в log, используйте [`log.WithHidden`](context.md#hidden-values). Подробнее см. раздел о [значениях для записей log и job](context.md#adding-to-the-context) в руководстве по контексту.

<a name="errors-and-panics"></a>
## Ошибки и паники

[Обработчик ошибок](errors.md) записывает все серверные ошибки `5xx` на уровне `error`. В запись попадают сообщение об ошибке, метод и путь запроса, а также его контекст. Поскольку ошибка Go не содержит трассировки стека, в записи есть поле `location` с файлом и номером строки, где обработчик или middleware вызвал `web.Fail`, и поле `type` с типом ошибки в Go. Если обработчик вызывает панику, `location` указывает на строку, которая её вызвала. В поле `stack` записывается трассировка стека с этой строки:

```text
time=2026-11-10T03:53:15.478Z level=ERROR msg="charge declined" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*errors.errorString request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
time=2026-11-10T03:54:02.031Z level=ERROR msg="panic: runtime error: index out of range [3] with length 3" method=GET path=/reports location=/srv/app/handlers/reports/reports.go:27 type=*web.PanicError stack="goroutine 34 [running]:\n…" request_id=0b7e2d4c9a1f4e6b8d3c5a7f9e1b2d4c
```

Обработчик ошибок записывает только ошибки `5xx`. Ошибки клиента, например `404` или ошибка валидации, считаются ожидаемым результатом. Они не порождают записей уровня `error`. Чтобы исключить из log также конкретную серверную ошибку, [настройте её игнорирование](errors.md#ignoring-errors).

Если вы обработали ошибку и продолжаете работу, сообщите о ней, не записывая её в log самостоятельно. Вызовите [`r.Report`](errors.md#reporting-and-carrying-on) в обработчике или `laravel.Report(ctx, err)` в другом коде. Laravel запишет ошибку в log и передаст её в вашу систему отслеживания ошибок.

<a name="framework-log-lines"></a>
## Записи фреймворка в log

Laravel пишет в log и то, что делает сам. Большинство таких записей имеют уровень `debug`, поэтому при уровне по умолчанию `info` их не видно. Чтобы увидеть их, присвойте `LOG_LEVEL` значение `debug`:

```ini
LOG_LEVEL=debug
```

| Сообщение | Уровень | Что записывается |
| --- | --- | --- |
| Метод, путь и статус (например, `GET /users/7 200`) | `info` при локальной разработке, `debug` в остальных случаях | Каждый завершённый запрос, включая `status` и `duration_ms`. Запросы к [маршруту health check](routing.md#the-health-route) всегда записываются с уровнем `debug`. |
| `command finished` | `debug` | Каждая завершённая [консольная команда](console.md), включая `exit_code` и `duration_ms` |
| Ошибка job или задачи | `error` | Каждая неудачная попытка выполнить [job из queue](queues.md), включая `attempt`, и каждая [задача по расписанию](scheduling.md), завершившаяся ошибкой |
| `a workflow step failed and will be tried again` | `warning` | Каждая неудачная попытка выполнить шаг [workflow](workflows.md), после которой шаг будет повторён, включая `workflow`, `workflow_run`, `step`, `attempt` и `error` |
| Метод, URL и статус (например, `GET https://api.example.com/rates 200`) | `debug` | Каждый завершённый [исходящий запрос](http-client.md#logging), включая `status` или `error`, а также `duration_ms` |
| `cache hit`, `cache missed`, `cache written`, `cache forgotten` | `debug` | Каждый ключ, по которому [cache](cache.md#logging) читает, записывает или удаляет значение |
| `mail sent` | `debug` | Каждое письмо, отправленное через [mailer](mail.md#tracing-and-logging), включая `mailer`, `id` и `mailable` |
| `SMS sent` | `debug` | Каждое текстовое сообщение, переданное через отправителя [SMS](sms.md), включая `sender` и `id` |
| `Slack message posted` | `debug` | Каждое опубликованное сообщение [Slack](slack.md), включая `route` |
| `process finished` | `debug` | Каждый [процесс](processes.md), который запускает приложение, включая `program`, `exit_code` и `duration_ms` |
| `query` | `debug` | Каждый запрос к [базе данных](database.md#logging-queries), включая `sql` и `duration_ms` |

При разработке с `APP_ENV=local` и форматом `text` Laravel сокращает записи о запросах в стандартных потоках вывода и ошибок. В них остаются метод, статус, путь и длительность. В ежедневных файлах сохраняются все поля:

```text
GET     200  /users/7  1.5ms
```

Чтобы скрыть записи о запросах, повысьте `LOG_LEVEL` до `warning`. Все ошибки, о которых было сообщено, по-прежнему будут видны.

Записи о запросах имеют уровень `info`, только если `APP_ENV` равна `local`. В production платформа хостинга обычно уже записывает все запросы в свой log доступа. Чтобы запросы не записывались дважды, Laravel пишет эти строки на уровне `debug`. Если ни один компонент перед вашим приложением не ведёт log доступа, записи о запросах можно снова включить:

```ini
LOG_LEVEL=info,web=debug
```

<a name="sending-logs-elsewhere"></a>
## Отправка записей log в другие места

Каналы пишут в стандартный поток вывода или в локальные файлы. Ошибки также можно передавать во внешнюю систему отслеживания ошибок, которая уведомляет вашу команду. Любой сервис, предоставляющий `slog.Handler`, может получать записи log через опцию `LogHandler` в `bootstrap/app.go`. Ваша функция получает обработчик log приложения в параметре `next` и возвращает обработчик, который передаёт каждую запись и обработчику `next`, и внешнему сервису. Это показано в примере с [Sentry](#sentry).

Чтобы полностью заменить каналы, передайте приложению свой logger через опцию `Logger`. Оберните его обработчик в `web.LogHandler`. Эта обёртка добавляет в каждую запись ID запроса, сведения о команде, job или задаче, а также [добавленные вами значения](#adding-context). Переданный вами logger игнорирует переменные `LOG_`:

```go
Logger: slog.New(web.LogHandler(slog.NewJSONHandler(os.Stdout, nil))),
```

[Пакет](packages.md) также может добавить обработчик log через `app.LogHandler` в своём методе `Register`. Подробнее об этом см. раздел о [logging](packages.md#logging) в руководстве по разработке пакетов. Если вместо сообщений log вы хотите экспортировать распределённые trace, см. [руководство по трассировке](tracing.md).

<a name="sentry"></a>
### Sentry

Чтобы отправлять ошибки в [Sentry](https://sentry.io), добавьте в приложение SDK Sentry для Go и его обработчик для `slog`:

```shell
go get github.com/getsentry/sentry-go github.com/getsentry/sentry-go/slog
```

Затем инициализируйте Sentry и зарегистрируйте его обработчик log для ошибок через опцию `LogHandler` в `bootstrap/app.go`:

```go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	"github.com/getsentry/sentry-go"
	sentryslog "github.com/getsentry/sentry-go/slog"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		LogHandler: errorTracking,

		// ...
	}
}

func errorTracking(next slog.Handler, env *config.Env) (slog.Handler, error) {
	transport := sentry.NewHTTPSyncTransport()
	transport.Timeout = 3 * time.Second

	err := sentry.Init(sentry.ClientOptions{
		Dsn:         env.String("SENTRY_DSN", ""),
		Environment: env.String("APP_ENV", "production"),
		Transport:   transport,
	})
	if err != nil {
		return nil, err
	}

	errors := sentryslog.Option{
		LogLevel: []slog.Level{slog.LevelError},
	}.NewSentryHandler(context.Background())

	return slog.NewMultiHandler(next, web.LogHandler(errors)), nil
}
```

Инициализируйте Sentry в `LogHandler`, а не в `services.New`. Laravel создаёт logger раньше, чем сервисы приложения, а обработчик Sentry отправляет записи через клиент, который был доступен в момент его создания. Функция получает значения из файла `.env` и читает `SENTRY_DSN` оттуда. Если `SENTRY_DSN` пуста, например при разработке или в тестах, Sentry ничего не отправляет. Если `SENTRY_DSN` недействительна, приложение не запустится.

Обработчик ошибок записывает все серверные ошибки на уровне `error`, поэтому они попадают в Sentry как записи log вместе с ошибками, которые вы записываете сами. Если обернуть обработчик Sentry в `web.LogHandler`, каждая запись получит ID запроса, сведения о job или задаче, а также [значения, добавленные вами в контекст запроса](#adding-context).

Чтобы в Sentry для каждой серверной ошибки также создавалась карточка с трассировкой стека, отправляйте ошибку из [hook Report](errors.md#reporting-errors). Laravel вызывает этот hook для каждой серверной ошибки, о которой сообщает запрос, `r.Report` или `laravel.Report`, а также для ошибки, из-за которой не удалось выполнить команду, job из queue или задачу по расписанию. Этот hook помечает ошибку ID запроса и значениями, которые вы добавили в его контекст:

```go
package bootstrap

import (
	"context"

	"github.com/getsentry/sentry-go"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func reportError(ctx context.Context, err error) {
	sentry.WithScope(func(scope *sentry.Scope) {
		if id := web.RequestID(ctx); id != "" {
			scope.SetTag("request_id", id)
		}
		for _, attr := range log.Attrs(ctx) {
			scope.SetTag(attr.Key, attr.Value.String())
		}

		sentry.CaptureException(err)
	})
}
```

Затем установите hook в `bootstrap/app.go` через `Errors: web.Errors{Report: reportError}`. Синхронный транспорт отправляет в Sentry данные для каждой карточки до того, как hook вернёт управление. Поэтому ошибка не потеряется, даже если deploy остановит сервер сразу после этого. Чтобы экспортировать в Sentry ещё и trace, см. раздел о [Sentry](tracing.md#sentry) в руководстве по трассировке.
