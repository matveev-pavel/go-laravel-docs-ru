# Сервисы приложения

- [Введение](#introduction)
- [Создание сервисов](#building-your-services)
    - [Зависимости между сервисами](#depending-on-other-services)
    - [Интерфейсы и конкретные типы](#interfaces-and-concrete-types)
    - [HTTP-клиенты для повторного использования](#reusable-http-clients)
- [Использование сервисов](#using-services)
    - [В обработчиках и middleware](#in-handlers-and-middleware)
    - [В job, командах и пакетах предметной области](#in-jobs-commands-and-domain-packages)
- [Организация сервисов по мере роста приложения](#organizing-services-as-your-application-grows)
    - [Что хранить в `Services`](#what-belongs-on-services)
    - [Как избежать циклических импортов](#avoiding-import-cycles)
- [Общее состояние и конкурентность](#shared-state-and-concurrency)
- [Тестирование с сервисами](#testing-with-services)

<a name="introduction"></a>
## Введение

В большинстве приложений есть зависимости, которые создаются один раз при запуске и используются во многих обработчиках и job. Например, это клиент платёжного сервиса, клиент поисковой системы или геокодер. Если создавать клиент при каждом запросе, приложение зря тратит соединения и заново читает переменные окружения. Если же передавать каждую зависимость через файлы маршрутов, структуры job и вспомогательные функции, усложнятся все сигнатуры.

Эту задачу решает пакет `services` в файле `services/services.go`. В нём определены структура `Services` для общих зависимостей приложения, функция `New`, которая один раз создаёт их при запуске на основе переменных окружения, и функция `From`, которая позволяет получить их из любого запроса или [контекста](context.md).

```go
// services/services.go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct{}

func New(env *config.Env, app *laravel.App) Services {
	return Services{}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

В файле `bootstrap/app.go` запись `Services: laravel.BuildServices(services.New)` регистрирует вашу функцию-конструктор в приложении. Laravel один раз вызывает `services.New` после инициализации своих подсистем, таких как база данных, cache, queue и трассировка, и привязывает полученный `*Services` к приложению. Сервисы хранятся в экземпляре приложения, без глобальных переменных уровня пакета. Поэтому каждый тест создаёт свой изолированный `Services` и может менять значения его полей, не затрагивая другие тесты, которые выполняются параллельно.

Встроенные подсистемы Laravel (база данных, cache, mailer, диски и queue) уже доступны через контекст. Для работы с ними есть отдельные пакеты. Например, можно вызвать `db.Table` или `mail.To`. В `services.Services` добавляйте только собственные клиенты, SDK и настройки приложения.

<a name="building-your-services"></a>
## Создание сервисов

Если приложение обращается к внешнему сервису, например Stripe, напишите клиент в отдельном пакете, например `billing`, и подключите его экземпляр в `services/services.go`. В этом примере пакет `billing` предоставляет доступ к платёжному сервису через тип `Client`.

```go
// billing/client.go
package billing

import (
	"context"
	"errors"
	"net/url"
	"strconv"

	"go.laravel.com/httpclient"
)

type Client struct {
	key      string
	currency string
}

func NewClient(key, currency string) *Client {
	return &Client{key: key, currency: currency}
}

func (c *Client) Charge(ctx context.Context, cents int64) error {
	if c.key == "" {
		return errors.New("billing: STRIPE_KEY is not set")
	}

	_, err := httpclient.Token(c.key).
		Form(url.Values{
			"amount":   {strconv.FormatInt(cents, 10)},
			"currency": {c.currency},
		}).
		EnsureSuccessful().
		Post(ctx, "https://api.stripe.com/v1/payment_intents")

	return err
}
```

Затем добавьте поле `Billing` в `Services` и создайте клиент внутри `services.New`. Laravel передаёт туда тот же `*config.Env`, через который читает собственные настройки. Поэтому при локальном запуске переменные берутся из `.env`, а в production — из окружения процесса.

```go
// services/services.go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/billing"
)

type Services struct {
	Billing *billing.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY", ""),
			env.String("BILLING_CURRENCY", "usd"),
		),
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

Если в переменной окружения окажется недопустимое значение, например текст там, где `env.Int` ожидает число, Laravel прервёт запуск и сообщит, в чём проблема. О том, как читать из `env` переменные с указанием типа, рассказано в разделе [о собственных настройках](configuration.md#your-own-settings) руководства по конфигурации.

> [!NOTE]
> Для секретов вроде `STRIPE_KEY` задавайте в `services.New` пустую строку по умолчанию. Возвращайте ошибку при обращении к клиенту без ключа. Laravel создаёт сервисы для каждой консольной команды. Если прервать инициализацию в `services.New`, сразу после клонирования репозитория не удастся выполнить команды вроде `laravel key:generate`, потому что файла `.env` ещё нет.

<a name="depending-on-other-services"></a>
### Зависимости между сервисами

Если одному сервису нужен другой, сначала создайте зависимость в `services.New`, а затем передайте её в функцию-конструктор зависимого сервиса. Например, если клиенту `billing.Client` нужен `tax.Calculator`, чтобы рассчитать налог с продаж до списания денег с карты, сначала создайте `taxCalculator` и передайте его в `billing.NewClient`.

```go
// services/services.go
func New(env *config.Env, app *laravel.App) Services {
	taxCalculator := tax.NewCalculator(env.String("TAX_API_KEY", ""))

	billingClient := billing.NewClient(
		env.String("STRIPE_KEY", ""),
		env.String("BILLING_CURRENCY", "usd"),
		taxCalculator,
	)

	return Services{
		Tax:     taxCalculator,
		Billing: billingClient,
	}
}
```

Когда вы передаёте зависимости явно, весь их граф виден в одном месте, а компилятор Go обнаружит пропущенные аргументы ещё до запуска приложения.

<a name="interfaces-and-concrete-types"></a>
### Интерфейсы и конкретные типы

Сначала задавайте полям `Services` конкретные типы указателей, например `*billing.Client`. Поле с типом интерфейса пригодится, когда реализаций несколько или когда в тестах хочется использовать простой fake, который работает в памяти и не требует запуска тестового HTTP-сервера.

Например, в пакете `geo` можно определить небольшой интерфейс `Geocoder` и рядом с ним реализацию для Mapbox.

```go
// geo/geocoder.go
package geo

import "context"

type Coordinates struct {
	Latitude  float64
	Longitude float64
}

type Geocoder interface {
	Locate(ctx context.Context, address string) (Coordinates, error)
}
```

В `services/services.go` укажите для поля тип интерфейса `geo.Geocoder`. В `New` подключите реализацию для production.

```go
// services/services.go
type Services struct {
	Billing  *billing.Client
	Geocoder geo.Geocoder
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY", ""),
			env.String("BILLING_CURRENCY", "usd"),
		),
		Geocoder: geo.NewMapbox(env.String("MAPBOX_TOKEN", "")),
	}
}
```

<a name="reusable-http-clients"></a>
### HTTP-клиенты для повторного использования

Если для интеграции достаточно указать базовый URL, bearer token и тайм-аут, отдельный пакет-обёртка не нужен. Сохраните шаблон `*httpclient.Client` для повторного использования прямо в `Services`.

```go
// services/services.go
type Services struct {
	GitHub *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		GitHub: httpclient.BaseURL("https://api.github.com").
			Token(env.String("GITHUB_TOKEN", "")).
			AcceptJSON().
			EnsureSuccessful(),
	}
}
```

Если создать шаблон с помощью `httpclient.BaseURL`, запросы пойдут через приложение из контекста, который вы передаёте в `Get` или `Post`. Поэтому `httpclienttest` по-прежнему сможет перехватывать их в тестах. Подробнее об этом в разделе [о базовых URL и HTTP-клиентах для повторного использования](http-client.md#base-urls-and-reusable-clients) руководства по HTTP-клиенту.

<a name="using-services"></a>
## Использование сервисов

<a name="in-handlers-and-middleware"></a>
### В обработчиках и middleware

Чтобы получить доступ к сервисам приложения в любом обработчике или [middleware](middleware.md), передайте запрос `r` в `services.From`.

```go
// handlers/invoices/invoices.go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	if err := services.From(r).Billing.Charge(r, 2000); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

<a name="in-jobs-commands-and-domain-packages"></a>
### В job, командах и пакетах предметной области

За пределами обработчика функции принимают `ctx context.Context` вместо `*web.Request`. Передайте полученный `ctx` при вызове `services.From(ctx)`. Тогда код будет работать и при вызове из job в queue, listener события, консольной команды, задачи по расписанию или обработчика. Например, этот job списывает сумму по счёту через тот же клиент `Billing`.

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	AmountCents int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.AmountCents)
}
```

Установленные пакеты Laravel отдельно регистрируют свои сервисы и предоставляют собственный helper `From`, например `inspire.From(r)`. Как написать пакет с собственными сервисами, описано в разделе [о сервисах](packages.md#services) руководства по разработке пакетов.

<a name="organizing-services-as-your-application-grows"></a>
## Организация сервисов по мере роста приложения

В небольшом приложении можно поместить простую структуру с настройками или небольшой файл со вспомогательным кодом в каталог `services`. По мере роста приложения следите, чтобы в пакете `services` было как можно меньше кода. Оставьте в `services/services.go` структуру `Services` и функции `New` и `From`, а каждую полноценную интеграцию или часть предметной области вынесите в отдельный пакет в корне проекта.

```text
bootstrap/
    app.go              # Registers Services: laravel.BuildServices(services.New)
services/
    services.go         # Holds Services, New, and From
billing/
    client.go           # Stripe client and types
    middleware.go       # billing.Subscribed middleware
search/
    client.go           # Search index client
geo/
    geocoder.go         # Geocoder interface
    mapbox.go           # Mapbox implementation
orders/
    place.go            # Domain functions such as orders.Place(ctx, ...)
handlers/
    orders/             # HTTP handlers calling orders.Place(r, ...)
jobs/
    charge_invoice.go   # Queued jobs calling services.From(ctx) or orders
```

Все файлы в `services/` входят в один пакет Go (`package services`). Если собрать десять интеграций в одном каталоге, придётся добавлять префиксы к именам всех типов и вспомогательных функций (`StripeClient`, `StripeError`, `SearchClient`, `SearchError`), чтобы имена не совпадали. Отдельный пакет для каждой интеграции позволяет давать короткие имена (`billing.Client`, `search.Client`, `geo.Geocoder`) и держать связанный код вместе. Например, middleware `billing.Subscribed` можно разместить рядом с `billing.Client`.

<a name="what-belongs-on-services"></a>
### Что хранить в `Services`

Добавьте поле в `services.Services` для значения, которое нужно настраивать при запуске, для внешнего SDK, пула соединений или `httpclient.Client`, который используется повторно. Там же можно хранить общее состояние внутри процесса, например объект, который записывает метрики через буфер.

Логике предметной области без состояния не нужны ни структура, ни поле в `Services`. Вместо того чтобы создавать структуру `OrderService` без полей и регистрировать её в `services.New`, напишите обычные функции в пакете предметной области, например `orders`, с первым параметром `ctx context.Context`. Эти функции могут обращаться к базе данных, отправлять события и напрямую вызывать `services.From(ctx)`.

```go
// orders/place.go
package orders

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/services"
)

func Place(ctx context.Context, userID int64, totalCents int64) (models.Order, error) {
	if err := services.From(ctx).Billing.Charge(ctx, totalCents); err != nil {
		return models.Order{}, err
	}

	order := models.Order{
		UserID:     userID,
		TotalCents: totalCents,
	}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	return order, nil
}
```

Значения, которые относятся к одному запросу, например вошедший пользователь или текущий tenant, тоже не нужно хранить в `Services`. Чтобы получить пользователя, используйте `r.User` (или `auth.User`, если у вас есть `ctx`). Значения, общие для всего запроса, добавляйте в контекст запроса, как описано в разделе [о добавлении собственных значений](context.md#adding-values-of-your-own).

<a name="avoiding-import-cycles"></a>
### Как избежать циклических импортов

Go запрещает циклические импорты пакетов, поэтому зависимости между пакетами приложения идут в одном направлении.

```text
bootstrap -> handlers, jobs, commands -> orders -> services -> billing, search, geo
```

- `bootstrap` импортирует маршруты, обработчики, job, команды и `services`.
- `handlers`, `jobs`, `commands`, `listeners` и пакеты предметной области, например `orders`, импортируют `services`, чтобы вызывать `services.From(ctx)`.
- `services` импортирует пакеты интеграций, например `billing`, `search` и `geo`, чтобы `services.New` мог их создавать.

Пакет `services` импортирует `billing`, поэтому сам `billing` не должен импортировать `services`. Если `billing` нужен другой сервис, добавьте для него параметр в `billing.NewClient` и передайте сервис из `services.New`, как показано в разделе [о зависимостях между сервисами](#depending-on-other-services). Если пакеты интеграций не зависят от `services`, их также проще тестировать напрямую в модульных тестах.

<a name="shared-state-and-concurrency"></a>
## Общее состояние и конкурентность

Все HTTP-запросы, job в queue, listener и консольные команды используют один и тот же экземпляр `*services.Services`, созданный в `services.New`. Поэтому каждый сервис в `Services` должен быть безопасен при одновременном вызове из нескольких горутин.

Никогда не храните в полях структуры сервиса значения, относящиеся к одному запросу, например вошедшего пользователя или локаль запроса. Передавайте такие значения аргументами методов или читайте их из аргумента `ctx`. Если сервис хранит изменяемое состояние в памяти, например map для cache или буфер метрик, защитите это состояние с помощью `sync.Mutex` или атомарных значений. Запускайте весь набор тестов командой `go test -race ./...`, чтобы обнаруживать гонки данных на раннем этапе.

<a name="testing-with-services"></a>
## Тестирование с сервисами

Каждый тест, который вызывает `tests.New(t)`, создаёт отдельное приложение с новым экземпляром `*services.Services`. Настройки берутся из окружения теста (`.env.testing` или `.env`, с учётом переопределений в `tests/tests.go` и настроек конкретного теста через `laraveltest.Env`, если они заданы). Сервисы изолированы в каждом тесте, поэтому управлять внешними зависимостями в функциональных тестах можно тремя способами.

1. **Задайте переменные окружения для теста.** Передайте `laraveltest.Env` в `tests.New`, если тесту нужны конкретные настройки, которые читает `services.New`. Например, `laraveltest.Env(map[string]string{"BILLING_CURRENCY": "eur"})`.
2. **Замените значение поля в `services.From(client.Context())`.** Перед отправкой запросов подставьте fake или клиент, настроенный на `httptest.Server`, в нужное поле структуры `Services` тестового приложения. Например, `services.From(client.Context()).Geocoder = &fakeGeocoder{}`. По завершении теста восстанавливать ничего не нужно.
3. **Включите fake для HTTP-запросов через `httpclienttest`.** Если сервис отправляет запросы через пакет Laravel `httpclient`, вызовите `httpclienttest.New(t, client)`, чтобы включить fake для исходящих HTTP-запросов. Сам сервис при этом можно оставить как есть.

Полные примеры замены сервисов и использования fake для HTTP-ответов в тестах приведены в разделе [о замене зависимостей](testing.md#replacing-dependencies) руководства по тестированию и в разделе [о тестировании](http-client.md#testing) руководства по HTTP-клиенту.
