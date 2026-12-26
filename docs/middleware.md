# Middleware

- [Введение](#introduction)
- [Определение middleware](#defining-middleware)
    - [Middleware и ответы](#middleware-and-responses)
- [Регистрация middleware](#registering-middleware)
    - [Глобальный middleware](#global-middleware)
    - [Назначение middleware маршрутам](#assigning-middleware-to-routes)
    - [Группы middleware](#middleware-groups)
    - [Исключение middleware](#excluding-middleware)
    - [Порядок выполнения](#ordering)
- [Middleware с настройками](#middleware-with-settings)
- [Middleware Laravel по умолчанию](#laravels-default-middleware)
    - [Настройка middleware по умолчанию](#customizing-the-defaults)
    - [Доверенные прокси](#trusting-proxies)
    - [Доверенные хосты](#trusting-hosts)
    - [Заголовки безопасности](#security-headers)
- [Ограничение частоты запросов](#rate-limiting)
- [Заголовки для cache](#cache-headers)
- [Стандартный middleware](#standard-middleware)

<a name="introduction"></a>
## Введение

Middleware позволяют проверять и фильтровать HTTP-запросы, поступающие в приложение. Например, в Laravel есть middleware, который проверяет, вошёл ли пользователь в систему. Если пользователь не вошёл, middleware перенаправляет его на страницу входа в приложение. Если вошёл, запрос передаётся дальше, к обработчику.

Свои middleware можно писать и для других задач помимо аутентификации. Например, один middleware может проверять, есть ли у пользователя платная подписка, а другой — добавлять заголовок к каждому ответу. В Laravel уже есть несколько middleware, в том числе для запуска сессии и защиты форм от межсайтовой подделки запросов. Свой middleware обычно размещают в том же пакете, что и код, к которому он относится. Например, проверки подписки можно держать в пакете `billing`.

Laravel также ограничивает размер тела запроса и время его обработки. Эти лимиты задают на маршрутах, а не через middleware. Подробнее см. разделы о [лимитах запросов](routing.md#request-limits) и [тайм-аутах](routing.md#timeouts) в руководстве по маршрутизации.

<a name="defining-middleware"></a>
## Определение middleware

Middleware — это тип с методом `Handle`. Метод `Handle` принимает запрос и функцию `next`, которая передаёт запрос дальше по приложению. Метод возвращает ответ. Поскольку каждый middleware лежит в пакете той части приложения, к которой относится, маршрут, который его использует, читается понятно: `billing.Subscribed{}`. Например, этот middleware отправляет пользователей без подписки на страницу тарифов:

```go
package billing

import (
	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Subscribed sends users without an active subscription to the pricing page.
type Subscribed struct{}

func (Subscribed) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	subscribed, err := store.HasSubscription(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if !subscribed {
		return web.Redirect("/pricing")
	}

	return next(r)
}
```

Если у пользователя нет подписки, middleware возвращает перенаправление. Функция `next` в этом случае не вызывается, и обработчик не запускается. Если при проверке подписки возникает ошибка, `web.Fail(err)` превращает её в [ответ с ошибкой](errors.md), как и в обработчике. В остальных случаях `next(r)` передаёт запрос дальше по приложению, а middleware возвращает полученный ответ.

Как и обработчик, middleware берёт нужные данные из `r`. Это могут быть заголовки и входные данные, параметр маршрута через `r.PathValue`, вошедший пользователь через `r.User` или [сервисы приложения](services.md) через `services.From(r)`. Учтите, что `Subscribed` обращается к вошедшему пользователю, поэтому на маршруте он должен выполняться после `auth.Authenticate`. Чтобы передать обработчику значение, например аккаунт, на который указывает поддомен, поместите его в контекст запроса. Подробнее см. раздел о [добавлении собственных значений](context.md#adding-values-of-your-own) в руководстве по контексту.

> [!NOTE]
> В этом примере из запроса получают только пользователя. Чтение входных данных из тела запроса, например через `r.Bind`, считывает само тело. При этом глобальный middleware выполняется до того, как Laravel определит лимиты запросов для маршрута. О том, как безопасно читать и преобразовывать входные данные, см. раздел о [входных данных в middleware](requests.md#input-in-middleware) в руководстве по запросам.

Некоторые middleware настолько просты, что отдельный тип для них избыточен. Такой middleware можно написать как функцию и преобразовать с помощью `web.MiddlewareFunc`. Например, этот middleware просит поисковые системы не индексировать страницу предпросмотра:

```go
func noIndex(r *web.Request, next web.Next) *web.Response {
	return next(r).WithHeader("X-Robots-Tag", "noindex")
}

route.Get("/preview", preview.Show).Middleware(web.MiddlewareFunc(noIndex))
```

<a name="middleware-and-responses"></a>
### Middleware и ответы

Некоторые middleware выполняют свою работу после обработчика, например добавляют заголовок к каждому ответу. Код до вызова `next` выполняется до обработчика, а код после вызова — когда ответ уже готов. Например, этот middleware измеряет время обработки запроса и добавляет к ответу заголовок `Server-Timing`:

```go
package metrics

import (
	"fmt"
	"time"

	"go.laravel.com/web"
)

// Timing reports how long the application took in the Server-Timing header.
type Timing struct{}

func (Timing) Handle(r *web.Request, next web.Next) *web.Response {
	start := time.Now()

	res := next(r)
	res.Header.Set("Server-Timing", fmt.Sprintf("app;dur=%d", time.Since(start).Milliseconds()))

	return res
}
```

Функция `next` всегда возвращает ответ, даже если обработчик завершился ошибкой. К этому моменту Laravel уже превратил ошибку обработчика в страницу ошибки. Поэтому middleware увидит в `res.Status` код состояния, например `404` или `500`, а заголовки, которые он добавит, попадут и в ответы со страницами ошибок.

Чтобы заменить тело ответа в middleware и сохранить код состояния и такие заголовки, как `Retry-After` и `Set-Cookie`, вызовите `WithBody`. Этот метод удаляет заголовки прежнего тела (например, `Content-Length`, `Content-Type` и `ETag`) и устанавливает заголовки нового тела:

```go
func wrapNotFound(r *web.Request, next web.Next) *web.Response {
	res := next(r)
	if res.Status != http.StatusNotFound {
		return res
	}

	return res.WithBody(web.JSON(map[string]any{"error": "Not found"})).
		WithHeader("Content-Type", "application/problem+json")
}
```

Чтобы в middleware проверить ответы обработчика ошибок Laravel или изменить их формат, вызовите `res.Cause()`. Подробнее о настройке ответов с ошибками см. в [руководстве по обработке ошибок](errors.md#formatting-json-error-responses).

Чтобы выполнить действие после отправки ответа, например удалить временный файл, зарегистрируйте функцию через `r.AfterResponse`. Подробнее см. раздел о [выполнении работы после отправки ответа](context.md#running-work-after-the-response) в руководстве по контексту.

<a name="registering-middleware"></a>
## Регистрация middleware

<a name="global-middleware"></a>
### Глобальный middleware

Чтобы middleware выполнялся для каждого HTTP-запроса к приложению, как `metrics.Timing` из примера выше, добавьте его в конец списка глобальных middleware. Для этого используйте опцию `Middleware` в `bootstrap/app.go`. Эта опция принимает функцию, которой Laravel передаёт набор middleware по умолчанию:

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/metrics"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...

		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Global.Append(metrics.Timing{})
		},
	}
}
```

Метод `Append` добавляет middleware в конец списка глобальных middleware, ближе всего к обработчику, а `Prepend` — в начало. Второй аргумент функции — [конфигурация](configuration.md) приложения, поэтому middleware можно добавлять только в нужных окружениях. Например, здесь заголовок со временем обработки добавляется только при включённом режиме отладки:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	if cfg.App.Debug {
		m.Global.Append(metrics.Timing{})
	}
},
```

<a name="assigning-middleware-to-routes"></a>
### Назначение middleware маршрутам

Большинство middleware нужны только на отдельных маршрутах. Чтобы назначить middleware одному маршруту, добавьте вызов `Middleware` к определению маршрута в файле маршрутов:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/profile"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/profile", profile.Show).Middleware(auth.Authenticate{})
}
```

Чтобы назначить middleware нескольким маршрутам, вызовите `Middleware` у маршрутизатора. Метод вернёт [группу маршрутов](routing.md#route-groups), в которой middleware выполняется на каждом маршруте:

```go
account := route.Middleware(auth.Authenticate{})

account.Get("/profile", profile.Show)
account.Get("/invoices", invoices.Index)
```

Чтобы назначить несколько middleware сразу, передайте их все в `Middleware`. Laravel выполняет их в том порядке, в котором вы их указали. В этом примере `auth.Authenticate` проверяет, что пользователь вошёл, прежде чем `auth.RequireVerifiedEmail` проверит его адрес электронной почты:

```go
route.Get("/billing", subscriptions.Edit).Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{})
```

<a name="middleware-groups"></a>
### Группы middleware

Если на нескольких маршрутах нужен один и тот же набор middleware, его можно собрать в своей функции. Например, маршруты с отчётами могут быть доступны только подписчикам, которые вошли и подтвердили адрес электронной почты. Такую группу регистрировать не нужно. Верните из функции список middleware и передайте его в `Middleware`:

```go
func subscribers() []web.Middleware {
	return []web.Middleware{auth.Authenticate{}, auth.RequireVerifiedEmail{}, billing.Subscribed{}}
}

route.Prefix("/reports").Middleware(subscribers()...).Group(func(route *routing.Router) {
	// ...
})
```

У Laravel также есть две собственные группы middleware, по одной на каждый [файл маршрутов](routing.md#the-default-route-files). Для маршрутов из `routes/web.go` выполняются middleware группы `web`, а для маршрутов из `routes/api.go` — группы `api`. Чтобы добавить middleware в конец одной из этих групп, используйте опцию `Middleware` в `bootstrap/app.go`. В этом примере каждая веб-страница получает заголовок со временем обработки, а в каждом запросе к API должен быть ключ API, который проверяет ваш middleware `apikeys.Required`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(metrics.Timing{})
	m.API.Append(apikeys.Required{})
},
```

<a name="excluding-middleware"></a>
### Исключение middleware

Иногда на маршруте нужно пропустить один из middleware его группы. Например, пользователь с истёкшей подпиской всё равно должен иметь доступ к странице оплаты, чтобы продлить подписку. Добавьте вызов `Without` к определению этого маршрута:

```go
account := route.Middleware(auth.Authenticate{}, billing.Subscribed{})

account.Get("/invoices", invoices.Index)
account.Get("/billing", subscriptions.Edit).Without(billing.Subscribed{})
```

Метод `Without` исключает middleware и из групп `web` и `api`. Например, Stripe не может передать CSRF token в запросах webhook, поэтому на маршрутах для webhook нужно пропустить [защиту от CSRF](csrf.md#excluding-uris-from-protection) из группы `web`. Если исключение нужно для нескольких маршрутов, например для всех ваших webhook, вызовите `Without` у маршрутизатора. Middleware будет пропущен на всех маршрутах, которые вы зарегистрируете в возвращённом маршрутизаторе:

```go
import "go.laravel.com/middleware"

hooks := route.Prefix("/webhooks").Without(middleware.ValidateCSRFToken{})

hooks.Post("/stripe", webhooks.Stripe)
hooks.Post("/github", webhooks.GitHub)
```

Метод `Without` определяет middleware по типу, поэтому `Without(billing.Plan{})` исключает [`billing.Plan`](#middleware-with-settings) при любом значении поля `Name`. Чтобы исключить middleware, написанный как функция, снова преобразуйте ту же функцию: `Without(web.MiddlewareFunc(noIndex))`.

Метод `Without` не может исключить глобальный middleware, поскольку глобальные middleware выполняются до того, как Laravel подберёт маршрут. Чтобы изменить глобальный middleware, [замените или удалите](#customizing-the-defaults) его.

<a name="ordering"></a>
### Порядок выполнения

Когда запрос доходит до маршрута, middleware выполняются в таком порядке:

1. Глобальные middleware, которые выполняются при каждом запросе.
2. Группа middleware `web` или `api`, в зависимости от того, где определён маршрут: в `routes/web.go` или `routes/api.go`. [Маршруты вне этих групп](routing.md#the-default-route-files) пропускают этот шаг.
3. Все middleware, назначенные [группе маршрутов](routing.md#route-groups), в которую входит маршрут. Если группы вложены, сначала выполняются middleware внешней группы, затем внутренней.
4. Все middleware, назначенные прямо в определении маршрута, например `route.Get(...).Middleware(auth.Authenticate{})`.

На каждом шаге middleware выполняются в порядке добавления. Ответ проходит через них в обратном порядке.

Глобальные middleware выполняются до того, как Laravel подберёт маршрут, поэтому они срабатывают и для запросов, которым ни один маршрут не соответствует. Они также выполняются до того, как группа `web` запустит сессию. Поэтому им недоступны [текущий маршрут](routing.md#accessing-the-current-route), сессия и вошедший пользователь. Если middleware нужны эти данные, назначьте его маршрутам или добавьте в группу `web`. Middleware, назначенные маршрутам, всегда выполняются после `StartSession` и `auth.Session`. Если добавляете middleware в конец группы `web`, сделайте это после строки в `bootstrap/app.go`, которая добавляет `auth.Session`.

Чтобы проверить порядок выполнения, выведите список маршрутов с их middleware. Под обработчиком каждого маршрута будут перечислены его middleware в порядке выполнения. Глобальные middleware в этом списке не отображаются:

```shell
laravel route:list --middleware
```

<a name="middleware-with-settings"></a>
## Middleware с настройками

Некоторым middleware нужно значение, заданное на маршруте, например тариф, необходимый для доступа к странице. Храните такие настройки в полях middleware. В этом примере middleware отвечает кодом `403`, если тариф вошедшего пользователя не совпадает с тарифом в поле `Name`:

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Plan forbids users whose plan isn't Name.
type Plan struct {
	Name string
}

func (m Plan) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	plan, err := store.PlanOf(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if plan != m.Name {
		return web.Abort(http.StatusForbidden)
	}

	return next(r)
}
```

Чтобы использовать `Plan` на маршруте, укажите в поле `Name` тариф, который требуется для доступа. Например, `billing.Plan{Name: "team"}`. Middleware `Plan` обращается к вошедшему пользователю, поэтому укажите его после `auth.Authenticate`. В этом примере пользователи на тарифе «team» могут просматривать список участников команды, а журнал аудита доступен только на тарифе «enterprise»:

```go
import "go.laravel.com/auth"

team := route.Middleware(auth.Authenticate{})

team.Get("/team/members", members.Index).Middleware(billing.Plan{Name: "team"})
team.Get("/team/audit-log", auditlog.Index).Middleware(billing.Plan{Name: "enterprise"})
```

<a name="laravels-default-middleware"></a>
## Middleware Laravel по умолчанию

В новом приложении Laravel уже зарегистрировано несколько middleware. Некоторые выполняются при каждом запросе. Например, одни убирают пробельные символы по краям значений полей формы, другие отвечают на кросс-доменные запросы к API. Остальные выполняются только для маршрутов группы `web`, где запускают сессию, шифруют cookie и защищают формы от межсайтовой подделки запросов. Настраивать их самостоятельно не нужно, но полезно знать, что делает каждый из них. Они выполняются в указанном порядке, и каждый из них — тип из пакета `middleware`:

| Middleware | Где выполняется | Что делает |
| --- | --- | --- |
| Доверенные прокси | До всех остальных | Удаляет заголовки `X-Forwarded-*`, если запрос пришёл не через [доверенный прокси](#trusting-proxies). |
| `SecurityHeaders` | Глобально | Добавляет [заголовки безопасности](#security-headers) к каждому ответу. |
| `TrustHosts` | Глобально | Отклоняет запросы к [хостам, которые приложение не обслуживает](#trusting-hosts). |
| `HandleCORS` | Глобально | Отвечает на [кросс-доменные запросы](routing.md#cors) к API. |
| `SpoofMethods` | Глобально | Позволяет [HTML-формам](routing.md#form-method-spoofing) отправлять запросы `PUT`, `PATCH` и `DELETE`. |
| `TrimStrings` | Глобально | Удаляет пробельные символы в начале и конце строковых входных данных, кроме паролей. |
| `ConvertEmptyStrings` | Глобально | Преобразует пустые строки во входных данных в `nil`, поэтому пустое поле считается отсутствующим. |
| `EncryptCookies` | `web` | Шифрует [cookie](cookies.md), которые вы устанавливаете, и расшифровывает их, когда они приходят обратно. |
| `StartSession` | `web` | Загружает [сессию](session.md) перед обработкой запроса и сохраняет её после. |
| `ValidateCSRFToken` | `web` | Отклоняет межсайтовые запросы, которые меняют состояние. Подробнее см. раздел о [защите от CSRF](csrf.md). |

В новых приложениях в `bootstrap/app.go` в конец группы `web` также добавляются два middleware. [`auth.Session`](authentication.md#the-session-middleware) находит вошедшего пользователя, а [`inertia.Middleware`](inertia.md#the-inertia-middleware) выполняет рендеринг страниц Inertia.

<a name="customizing-the-defaults"></a>
### Настройка middleware по умолчанию

Иногда middleware по умолчанию нужны другие настройки, а иногда он вовсе не нужен. Например, вы можете включить защиту от CSRF везде, кроме webhook, сохранить пробелы в начале и конце текста в поле «О себе» или сделать так, чтобы пустые строки оставались строками. Метод `m.Replace` ставит middleware с другими настройками на место исходного, а `m.Remove` удаляет middleware. Оба метода проверяют список глобальных middleware и группы `web` и `api`, поэтому группу указывать не нужно. Если middleware найден в нескольких списках, он заменяется или удаляется в каждом из них:

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"webhooks/*"}})
	m.Replace(middleware.TrimStrings{Except: []string{"profile.bio"}})

	m.Remove(middleware.ConvertEmptyStrings{})
},
```

Для `TrimStrings` и `ConvertEmptyStrings` в `Except` указывают поля, которые нужно оставить без изменений. Части имени вложенного поля разделяйте точками. Например, `profile.bio` — это поле `bio` внутри `profile`.

Ваша функция `Middleware` вызывается после того, как каждый [пакет](packages.md#middleware) добавит свои middleware. Поэтому `m.Replace` и `m.Remove` работают и с middleware из пакетов.

<a name="trusting-proxies"></a>
### Доверенные прокси

Когда приложение работает за балансировщиком нагрузки, который завершает TLS-соединение, балансировщик передаёт сведения об исходном запросе в заголовках `X-Forwarded-*`. В них указаны IP-адрес посетителя и то, использовал ли он HTTPS. Эти заголовки может отправить любой клиент, поэтому Laravel учитывает их только для запросов, пришедших через доверенный прокси. Без доверенного прокси `r.IP()` возвращает адрес балансировщика, а URL, которые генерирует приложение, начинаются с `http://`.

Укажите IP-адреса или сети балансировщика нагрузки в опции `Middleware` в `bootstrap/app.go`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.TrustedProxies = []string{"10.0.0.0/8"}
},
```

Если адрес балансировщика неизвестен (например, он меняется у облачного балансировщика), укажите `"*"`, чтобы доверять любому прокси, который обращается к приложению. В этом случае IP-адрес посетителя — последний адрес в `X-Forwarded-For`, который не совпадает с адресом этого прокси. Laravel игнорирует все адреса перед ним, поскольку их мог прислать посетитель.

В [Laravel Cloud](https://laravel.com/cloud) ничего настраивать не нужно. Если вы сами не задали список прокси, Laravel доверяет прокси, который обращается к приложению, как и при настройке `"*"`.

По умолчанию Laravel учитывает все заголовки `X-Forwarded-*` от доверенного прокси, в том числе `X-Forwarded-Host`, который заменяет хост запроса. Некоторые прокси сами задают `X-Forwarded-For`, но передают `X-Forwarded-Host` без изменений, как его прислал посетитель. Тогда посетитель может выбрать хост в URL, которые генерирует приложение. Если ваш прокси работает так, перечислите заголовки, которые он задаёт сам, в `m.TrustedHeaders`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.TrustedProxies = []string{"10.0.0.0/8"}
	m.TrustedHeaders = []string{"X-Forwarded-For", "X-Forwarded-Proto"}
},
```

Laravel удаляет из каждого запроса все заголовки пересылки, которых нет в списке. В этом примере `r.IP()` по-прежнему возвращает адрес посетителя, а в `r.Host` остаётся хост, который прокси передал в заголовке `Host`.

> [!WARNING]
> Если запросы проходят через несколько прокси, например через CDN перед балансировщиком нагрузки, при настройке `"*"` Laravel вернёт адрес CDN. Укажите сети всех прокси, чтобы Laravel пропустил их адреса и нашёл IP-адрес посетителя.

<a name="trusting-hosts"></a>
### Доверенные хосты

Laravel строит абсолютные URL, например ссылки для сброса пароля, на основе хоста из запроса. Из-за поддельного заголовка `Host` такие ссылки могут вести на другой сайт. В production Laravel принимает запросы только к хосту из `APP_URL` и его поддоменам. На запросы к остальным хостам он отвечает кодом `400 Bad Request`. В окружениях `local` и `testing` Laravel не проверяет хосты, поэтому разрабатывать можно на любом адресе.

Если приложение обслуживает и другие хосты, замените `TrustHosts` на middleware со своим списком. Этот список заменяет список по умолчанию, поэтому добавьте в него и хост из `APP_URL`. Шаблон `*.example.com` включает все поддомены `example.com`, но не сам `example.com`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.TrustHosts{
		Hosts: []string{"example.com", "*.example.com", "example.org"},
	})
},
```

<a name="security-headers"></a>
### Заголовки безопасности

Laravel добавляет два заголовка безопасности в каждый ответ, в том числе при выдаче страниц ошибок и файлов из каталога `public`. Эти заголовки защищают посетителей от кликджекинга и от попыток браузера определить MIME-тип по содержимому ответа:

| Заголовок | Что делает |
| --- | --- |
| `X-Frame-Options: SAMEORIGIN` | Запрещает другим сайтам показывать ваши страницы в `<iframe>`. Встраивать их на своём сайте по-прежнему можно. |
| `X-Content-Type-Options: nosniff` | Указывает браузеру использовать присланный вами `Content-Type` и не определять тип ответа по его содержимому. |

Если в ответе уже задан один из этих заголовков, Laravel сохраняет ваше значение. Если эти заголовки уже добавляет балансировщик нагрузки или CDN, middleware можно удалить через `m.Remove(middleware.SecurityHeaders{})`.

Иногда какую-то страницу нужно показывать на других сайтах. Например, это может быть виджет, который встраивают ваши клиенты. `SecurityHeaders` — глобальный middleware, поэтому исключить его на маршруте через `Without` нельзя. Перенесите `SecurityHeaders` в группу `web` в `bootstrap/app.go`. Если нужно сохранить заголовки в ответах API, добавьте его и в группу `api`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Remove(middleware.SecurityHeaders{})

	m.Web.Prepend(middleware.SecurityHeaders{})
	m.API.Prepend(middleware.SecurityHeaders{})
},
```

Затем исключите `SecurityHeaders` из маршрута виджета в `routes/web.go`:

```go
route.Get("/widget", widget.Show).Without(middleware.SecurityHeaders{})
```

Учтите, что после переноса `SecurityHeaders` в группы `web` и `api` этих заголовков больше не будет в ответах с файлами из `public` и в ответах со страницами `404` для путей, которым не соответствует ни один маршрут.

<a name="rate-limiting"></a>
## Ограничение частоты запросов

Некоторыми маршрутами легко злоупотребить. Например, это может быть форма обратной связи, которая отправляет вам письмо, или endpoint API, который выполняет ресурсоёмкую работу. Чтобы защитить такие маршруты, добавьте к ним middleware `Throttle` и ограничьте число запросов от каждого клиента. Как только клиент превысит лимит, Laravel будет отвечать кодом `429 Too Many Requests`, пока не пройдёт нужное время. Например, этот маршрут принимает до 60 сообщений в минуту от каждого клиента:

```go
import "go.laravel.com/middleware"

route.Post("/messages", messages.Store).Middleware(middleware.ThrottlePerMinute(60))
```

О том, как задать лимит отдельно для каждого пользователя и как установить несколько лимитов на одном маршруте, см. [документацию по ограничению частоты запросов](rate-limiting.md).

<a name="cache-headers"></a>
## Заголовки для cache

Некоторые ответы одинаковы для всех посетителей, например список тарифов на странице с ценами. Чтобы браузеры и CDN могли сохранять ответы маршрута в cache, добавьте `CacheHeaders` к маршруту или группе. Middleware `CacheHeaders` устанавливает заголовок `Cache-Control` только для успешных ответов на запросы `GET` и `HEAD`, поэтому страницы ошибок никогда не сохраняются в cache. Например, этот маршрут в `routes/api.go` позволяет хранить список тарифов в любом cache в течение часа:

```go
import (
	"time"

	"go.laravel.com/middleware"
)

route.Get("/plans", plans.Index).Middleware(middleware.CacheHeaders{
	Public: true,
	MaxAge: time.Hour,
	ETag:   true,
})
```

Поле `Public` разрешает сохранять ответ в общем cache, например в CDN. Поле `Private` разрешает хранить его только в браузере посетителя. Поле `MaxAge` задаёт время, в течение которого ответ считается свежим. Другие поля (`NoStore`, `SharedMaxAge` и прочие) задают остальные директивы `Cache-Control`.

С `ETag` браузер, у которого уже есть актуальная версия ответа, получает `304 Not Modified` без тела. Обработчик всё равно выполняется, поэтому ETag экономит трафик, но не работу по формированию ответа.

> [!WARNING]
> Группа `web` устанавливает в ответах cookie, например cookie сессии. Ответы, которые устанавливают cookie, не следует хранить в общем cache. Используйте `Public` только на маршрутах вне группы `web`, например на маршрутах API. Никогда не используйте его для ответов, которые содержат какие-либо сведения о вошедшем пользователе.

<a name="standard-middleware"></a>
## Стандартный middleware

Многие middleware в Go написаны для `net/http` в виде функций, которые принимают один `http.Handler` и возвращают другой. Чтобы использовать такую функцию как middleware Laravel, оберните её с помощью `web.WrapMiddleware`. Полученный middleware подходит для всех способов подключения, описанных на этой странице. Например, здесь пакет `unrolled/secure` добавляет к каждому ответу заголовки `Referrer-Policy` и `Permissions-Policy`:

```go
import (
	"github.com/unrolled/secure"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/web"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	headers := secure.New(secure.Options{
		ReferrerPolicy:    "strict-origin-when-cross-origin",
		PermissionsPolicy: "camera=(), microphone=(), geolocation=()",
	})

	m.Global.Append(web.WrapMiddleware(headers.Handler))
},
```

Laravel различает обёрнутые middleware по исходной функции. Чтобы [исключить](#excluding-middleware) или [удалить](#customizing-the-defaults) обёрнутый middleware, снова оберните ту же функцию: `Without(web.WrapMiddleware(headers.Handler))`.

> [!NOTE]
> Обёрнутый middleware может изменить тело ответа, который обработчик формирует в памяти, а также заголовки ответа с файлом или потокового ответа.

Если вы хотите обслуживать маршрут стандартным обработчиком `http.Handler`, см. раздел о [стандартных обработчиках](handlers.md#standard-handlers) в руководстве по обработчикам.
