# Обработка ошибок

- [Введение](#introduction)
- [Режим отладки](#debug-mode)
- [Возврат ошибок](#returning-errors)
    - [Определение собственных ошибок](#defining-your-own-errors)
    - [Ошибки со своим кодом состояния](#errors-with-their-own-status)
    - [Ошибки, которые сами формируют ответ](#errors-that-build-their-own-response)
    - [Добавление контекста](#adding-context)
- [Ошибки HTTP](#http-errors)
    - [Заголовки](#headers)
- [Недопустимые входные данные](#invalid-input)
- [Сбои и ожидаемые исходы](#failures-and-expected-outcomes)
    - [Как сообщить об ошибке и продолжить обработку](#reporting-and-carrying-on)
    - [Паники](#panics)
- [Страницы ошибок](#error-pages)
- [Настройка обработчика ошибок](#customizing-the-error-handler)
    - [Как сообщать об ошибках](#reporting-errors)
    - [Игнорирование ошибок](#ignoring-errors)
    - [Формирование ответов об ошибках](#rendering-errors)
    - [Изменение каждого ответа об ошибке](#adjusting-every-error-response)
    - [Форматирование ответов об ошибках в JSON](#formatting-json-error-responses)
    - [Исключение полей при сохранении введённых данных](#keeping-input-out-of-old-input)
    - [Ошибки из пакетов](#errors-from-packages)
    - [Проверка свойств ошибки](#inspecting-errors)
- [Тестирование ошибок](#testing-errors)

<a name="introduction"></a>
## Введение

В новом проекте Laravel обработка ошибок уже настроена. Если обработчик завершится ошибкой, например если запрошенного поста нет или не удался запрос к базе данных, Laravel преобразует ошибку в HTTP-ответ. Клиенты API получат JSON, а браузеры — страницу ошибки. При серверном [сбое](#failures-and-expected-outcomes) Laravel также записывает ошибку в log, чтобы вы могли выяснить, что пошло не так.

Чтобы настроить, как приложение сообщает об ошибках и формирует ответы на них, задайте опцию `Errors` в `bootstrap/app.go`.

<a name="debug-mode"></a>
## Режим отладки

Переменная окружения `APP_DEBUG` определяет, сколько подробностей Laravel показывает при серверном сбое. Если `APP_DEBUG=true`, на странице ошибки видны сообщение ошибки и её тип в Go, фрагмент исходного кода вокруг строки, где произошёл сбой или возникла паника, вложенные ошибки, а также заголовки и маршрут запроса. При панике страница показывает и трассировку стека. В ответе JSON тип ошибки хранится в ключе `error`, а трассировка стека при панике — в ключе `trace`. Laravel определяет тип исходной ошибки, обходя все обёртки с контекстом, добавленным через `fmt.Errorf`. Поэтому `*db.QueryError`, обёрнутая через `loading post 7: %w`, по-прежнему отображается как `*db.QueryError`.

Если `APP_DEBUG=false`, Laravel заменяет сообщения о сбоях на «Server Error», чтобы внутренние сообщения для log никогда не попадали к пользователям. Единственное исключение — сбои, которые вы намеренно возвращаете клиентам через `web.Abort` или `web.Abortf`, например `web.Abortf(http.StatusServiceUnavailable, "We're upgrading. Back in a minute.")`. Их сообщения попадают в ответы JSON. При любом значении переменной Laravel [записывает](logging.md) в log полные сведения об ошибке. Режим отладки выключен, пока вы его не включите. В новых приложениях он включён в `.env` для локальной разработки:

```ini
APP_DEBUG=true
```

> [!WARNING]
> В production всегда задавайте для `APP_DEBUG` значение `false`. Страница отладки показывает пользователям трассировки стека и внутренние сообщения об ошибках, в которых могут быть, например, запрос к базе данных или путь к файлу.

<a name="returning-errors"></a>
## Возврат ошибок

Обработчики и middleware возвращают `*web.Response`. Если вызванный код вернул ошибку, обработчик завершает работу, возвращая `web.Fail(err)`. Если у ошибки нет своего кода состояния, Laravel отвечает `500 Internal Server Error`:

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

Если запрос к базе данных завершится ошибкой, `model.FromRoute` вернёт ошибку, на которую Laravel ответит кодом `500`. Если с указанным в маршруте ID нет ни одного пользователя, функция вернёт `*db.NotFoundError`. У этой ошибки [свой код состояния](#errors-with-their-own-status), поэтому Laravel ответит кодом `404`.

Только обработчик преобразует ошибку в ответ. Код, который вызывают обработчики, возвращает обычную ошибку типа `error`. Например, это может быть функция в одном из [ваших пакетов](structure.md#adding-your-own-packages), которую также вызывает job. Чтобы вернуть ошибку для отдельного случая, создайте её через `errors.New` или `fmt.Errorf`:

```go
func headerRow(contents string) (string, error) {
	header, _, _ := strings.Cut(contents, "\n")
	if header == "" {
		return "", errors.New("the import file has no header row")
	}

	return header, nil
}
```

Если обработчик завершится такой ошибкой, Laravel обработает её как сбой с кодом `500`. Он запишет сообщение в log, а пользователям вне режима отладки покажет «Server Error».

<a name="defining-your-own-errors"></a>
### Определение собственных ошибок

Если вызывающему коду нужно различать причины сбоя, например отказ в оплате картой и недоступность базы данных, определите для каждой причины свою ошибку. Если подробности не нужны, объявите сигнальную ошибку через `errors.New`. Если ошибка содержит подробности, например причину отказа в оплате картой, определите тип с методом `Error`:

```go
package billing

import "errors"

// ErrBelowMinimum means the amount is too small to charge.
var ErrBelowMinimum = errors.New("The amount is below the minimum.")

// A DeclinedError means the card issuer declined the charge.
type DeclinedError struct {
	Reason string
}

func (e *DeclinedError) Error() string {
	return "The card was declined: " + e.Reason
}
```

Вызывающий код проверяет сигнальную ошибку через `errors.Is`, а тип ошибки — через `errors.As` или `errors.AsType`. Обе проверки находят искомую ошибку, даже если она [обёрнута](#adding-context) в одну или несколько других ошибок:

```go
if declined, ok := errors.AsType[*billing.DeclinedError](err); ok {
	// Show declined.Reason to the customer...
}
```

<a name="errors-with-their-own-status"></a>
### Ошибки со своим кодом состояния

Чтобы связать ошибку с кодом состояния HTTP, например `402 Payment Required` при отказе в оплате картой, добавьте к ней метод `StatusCode`. Тогда любой обработчик, который завершится этой ошибкой, ответит с таким кодом без преобразования самой ошибки:

```go
func (e *DeclinedError) StatusCode() int {
	return http.StatusPaymentRequired
}
```

У сигнальной ошибки из `errors.New` нет собственных методов. Поэтому, если сигнальной ошибке нужен код состояния, используйте значение неэкспортируемого типа:

```go
// ErrBelowMinimum means the amount is too small to charge.
var ErrBelowMinimum = belowMinimum{}

type belowMinimum struct{}

func (belowMinimum) Error() string   { return "The amount is below the minimum." }
func (belowMinimum) StatusCode() int { return http.StatusUnprocessableEntity }
```

У ошибки из библиотеки нет метода `StatusCode`, и добавить его нельзя. Чтобы указать код состояния при возврате такой ошибки, оберните её в `web.Error` с нужным кодом, а саму ошибку передайте в поле `Err`. Например, этот обработчик отвечает кодом `503`, когда сервис поиска недоступен:

```go
results, err := search.Posts(r, filters.Query)
if err != nil {
	return web.Fail(&web.Error{Status: http.StatusServiceUnavailable, Err: err})
}
```

<a name="errors-that-build-their-own-response"></a>
### Ошибки, которые сами формируют ответ

При некоторых сбоях пользователя всегда направляют в одно и то же место. Например, если для доступа к функции нужна подписка, можно перенаправить браузер на страницу тарифов, а клиенту API вернуть код `402`. Ошибка может сама сформировать весь ответ, если реализует интерфейс `web.Responder`. Тогда любой обработчик, который завершится этой ошибкой, отправит один и тот же ответ:

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"
)

// ErrSubscriptionRequired sends the user to the plans page.
var ErrSubscriptionRequired = subscriptionRequired{}

type subscriptionRequired struct{}

func (subscriptionRequired) Error() string { return "A subscription is required." }

func (subscriptionRequired) Respond(r *web.Request) *web.Response {
	if r.ExpectsJSON() {
		return web.Abort(http.StatusPaymentRequired)
	}

	return web.RedirectRoute("billing.plans")
}
```

Если приложение использует Inertia, метод `Respond` может также показать ошибку на отдельной странице. Подробнее об этом читайте в разделе о том, [как показать ошибку на отдельной странице](inertia.md#rendering-an-error-as-a-page), в руководстве по Inertia.

<a name="adding-context"></a>
### Добавление контекста

По низкоуровневой ошибке вроде `connection refused` редко понятно, что делало приложение в момент сбоя. Чтобы в log был виден контекст, оберните ошибку через `fmt.Errorf` с `%w`:

```go
post, err := model.FromRoute[models.Post](r)
if err != nil {
	return web.Fail(fmt.Errorf("loading post %s for editing: %w", r.PathValue("post"), err))
}
```

Контекст становится началом сообщения. В log вы увидите `loading post 42 for editing: ...`, а следом — сообщение исходной ошибки. Обёртка сохраняет код состояния исходной ошибки, поэтому `404` с контекстом остаётся `404`, а `errors.Is` и `errors.As` по-прежнему находят исходную ошибку.

Контекст предназначен для разработчиков, а не для конечных пользователей. Laravel записывает полный текст в log и передаёт его целиком, когда сообщает об ошибке. В ответ попадает только сообщение той ошибки, которая задала код состояния, поэтому в контекст можно безопасно добавлять ID или имена tenant. Даже если к ошибке добавлен контекст, ответ с кодом `404` содержит «Not Found». Чтобы изменить страницу, которую видят пользователи, настройте [страницы ошибок](#error-pages).

<a name="http-errors"></a>
## Ошибки HTTP

Иногда обработчику нужно сразу завершить работу и ответить с определённым кодом состояния HTTP, например `404 Not Found` или `403 Forbidden`. `web.Abort` возвращает ответ об ошибке с указанным кодом. Например, этот обработчик разрешает удалить пост только его автору:

```go
package posts

import (
	"net/http"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if post.UserID != models.CurrentUser(r).ID {
		return web.Abort(http.StatusForbidden)
	}

	// Delete the post...

	return web.RedirectRoute("posts.index")
}
```

Пользователь видит стандартное сообщение для этого кода состояния, например «Forbidden». Чтобы показать своё сообщение, используйте `web.Abortf`. Эта функция форматирует сообщение так же, как `fmt.Errorf`:

```go
return web.Abortf(http.StatusConflict, "The name %q is taken.", user.Name)
```

Функции `web.Abort` и `web.Abortf` формируют ответ, поэтому вернуть его могут только обработчик или middleware. Вызванный обработчиком код возвращает значение типа `error`. Например, попытка отметить заявку как решённую приводит к конфликту, если у неё уже такой статус. Верните ошибку через `web.Errorf`. Эта функция принимает тот же код состояния и сообщение, что и `web.Abortf`:

```go
func Resolve(ctx context.Context, ticket *models.Ticket) error {
	if ticket.Status == models.StatusResolved {
		return web.Errorf(http.StatusConflict, "Ticket #%d is already resolved.", ticket.ID)
	}

	// Resolve the ticket...

	return nil
}
```

Обработчик передаёт ошибку в `web.Fail`, как и любую другую, и пользователь получает ответ с кодом `409` и сообщением. Job, который вызывает `Resolve`, получает обычную ошибку с этим сообщением.

Если одна и та же проверка прав нужна в нескольких обработчиках, обычно понятнее вынести её в [policy](authorization.md), чем повторять условия в каждом обработчике.

<a name="headers"></a>
### Заголовки

В любой ответ об ошибке можно добавить заголовки, например `Retry-After` в ответ `503 Service Unavailable`. Laravel включит их в ответ и в формате JSON, и в формате HTML. В обработчике вызовите `WithHeader` у ответа, который вернула `web.Abort`:

```go
return web.Abort(http.StatusServiceUnavailable).WithHeader("Retry-After", "60")
```

Вызванный обработчиком код возвращает ошибку, поэтому заголовок нужно задать у самой ошибки. Например, функция экспорта может ограничивать частоту, с которой пользователь может выгружать свои данные. Создайте `web.Error` и задайте поле `Header`. Обработчик, как обычно, передаст ошибку в `web.Fail`:

```go
return &web.Error{
	Status:  http.StatusTooManyRequests,
	Message: "You've already exported your data this minute. Try again shortly.",
	Header:  http.Header{"Retry-After": {"60"}},
}
```

<a name="invalid-input"></a>
## Недопустимые входные данные

В большинстве случаев правила валидации выявляют недопустимые входные данные ещё до того, как с ними начнёт работать обработчик. Если обработчик обнаружит проблему, которую нельзя выразить правилами, например если на этот адрес электронной почты уже отправили приглашение, верните результат `web.Invalid`, передав имя поля и сообщение об ошибке:

```go
return web.Invalid("email", "That email is already invited.")
```

Laravel обрабатывает такую ошибку как ошибку [валидации](validation.md#adding-errors-after-validation). Если форму отправили из браузера, Laravel перенаправит пользователя обратно на форму с ошибками и ранее введёнными данными. На запросы к API Laravel отвечает кодом `422 Unprocessable Content` и возвращает в JSON ошибки по каждому полю:

```json
{
    "message": "That email is already invited.",
    "errors": {
        "email": ["That email is already invited."]
    }
}
```

О том, как задавать правила валидации и возвращать ошибки валидации, читайте в [руководстве по валидации](validation.md).

<a name="failures-and-expected-outcomes"></a>
## Сбои и ожидаемые исходы

Laravel обрабатывает ошибки по-разному в зависимости от кода состояния HTTP:

- **Сбои** имеют серверный код состояния `5xx` (`500`, `503` и так далее). Сообщая о сбое, Laravel записывает ошибку в log и передаёт её в [hook для сообщений об ошибках](#reporting-errors). Вне режима отладки Laravel скрывает от пользователей сообщение о сбое.
- **Ожидаемые исходы** имеют любой другой код состояния, обычно клиентский `4xx` (`404`, `403`, `422` и так далее). Laravel о них не сообщает. Ответ JSON содержит сообщение об ошибке, а страница ошибки в HTML показывает её код состояния.

Когда вы задаёте код состояния через `web.Abort`, `web.Abortf` или `web.Error` без поля `Err`, Laravel не считает такой ответ сбоем и не сообщает о нём даже при коде `503`. Если за этим кодом действительно стоит сбой, передайте его причину через `%w` или поле `Err`, и Laravel сообщит о сбое вместе с причиной.

<a name="reporting-and-carrying-on"></a>
### Как сообщить об ошибке и продолжить обработку

Иногда из-за сбоя не стоит прерывать обработку всего запроса. Например, страницу товара можно показать без рекомендаций. При этом вам важно узнать, что сервис рекомендаций недоступен. Вызовите `r.Report`, чтобы записать ошибку в log и сообщить о ней, а затем продолжить работу обработчика.

Этот обработчик получает рекомендации через [HTTP-клиент](http-client.md). Если запрос завершится ошибкой, обработчик сообщит о ней и покажет страницу с пустым списком:

```go
package products

import (
	"fmt"

	"go.laravel.com/httpclient"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r)
	if err != nil {
		return web.Fail(err)
	}

	var recommendations []map[string]any

	url := fmt.Sprintf("https://recommendations.example.com/products/%d", product.ID)
	res, err := httpclient.EnsureSuccessful().Get(r, url)
	if err == nil {
		recommendations, err = res.JSON[[]map[string]any]()
	}
	if err != nil {
		r.Report(err)
	}

	return web.View("products.show", map[string]any{
		"Product":         product,
		"Recommendations": recommendations,
	})
}
```

`r.Report` записывает ошибку в log вместе с [контекстом](logging.md#adding-context) запроса и передаёт её в hook для сообщений об ошибках. Метод пропускает ожидаемые исходы, поэтому вызов для ошибки с кодом `404` ничего не делает.

Код ниже обработчика (например, job или функция, которую вызывают и обработчик, и команда) получает контекст `ctx` вместо запроса. Чтобы сообщить об ошибке в таком коде, используйте `laravel.Report`. Функция работает при обработке запроса, выполнении job, команды, listener или задачи по расписанию:

```go
if err := search.Index(ctx, post); err != nil {
	laravel.Report(ctx, fmt.Errorf("indexing post %d for search: %w", post.ID, err))
}
```

<a name="panics"></a>
### Паники

Если обработчик или middleware вызывает панику, Laravel перехватывает её и сообщает об ошибке `*web.PanicError`. В ней хранятся значение, переданное при панике, и трассировка стека. Laravel формирует ответ с кодом `500`, а приложение продолжает обслуживать другие запросы. Для сбоев, которые можно предусмотреть, возвращайте ошибки. Паники оставляйте для ошибок в коде.

> [!WARNING]
> Laravel не перехватывает панику в горутине, которую вы запускаете самостоятельно, поэтому такая паника завершает весь процесс. Запускайте работу через [`r.Background`](context.md#background-work), который перехватывает панику и сообщает о ней, или перехватывайте панику сами внутри горутины.

<a name="error-pages"></a>
## Страницы ошибок

На запросы, которые [ожидают JSON](requests.md#content-negotiation), и на все запросы к маршрутам из `routes/api.go` Laravel возвращает ошибки в формате JSON, например `{"message": "Not Found"}`. На все остальные запросы Laravel отвечает страницей ошибки в формате HTML.

В ответ JSON попадает сообщение той ошибки, которая задала код состояния. Это сообщение может быть передано в `web.Abortf` или `web.Errorf`. Его также может вернуть метод `Error` у ошибки с [методом `StatusCode`](#errors-with-their-own-status):

```go
return web.Abortf(http.StatusNotFound, "That post doesn't exist.")
```

Например, для ошибки `*billing.DeclinedError` (`402`) ответ содержит «The card was declined: insufficient funds», даже если вы обернули ошибку, чтобы добавить контекст. `web.Abort` возвращает текстовое описание кода состояния, например «Not Found» или «Service Unavailable». Если строки в базе данных нет, вне режима отладки ответ содержит «Not Found». При серверном сбое ответ содержит «Server Error», если режим отладки выключен и вы не использовали `web.Abort` или `web.Abortf`.

Страницы ошибок в HTML показывают код состояния и его текстовое описание, например «404 Not Found» или «503 Service Unavailable», независимо от режима отладки. Страница с кодом `403` выводит вместо описания сообщение об ошибке, чтобы [отказ по policy](authorization.md#denying-with-a-message) мог объяснить, почему доступ запрещён. При серверном сбое в режиме отладки отображается страница отладки.

Чтобы настроить страницы ошибок, создайте [представление](views.md) с именем по коду состояния, например `resources/views/errors/404.html`. Для кодов без отдельного представления можно создать запасные представления `errors/4xx.html` и `errors/5xx.html`. Каждое представление получает `web.ErrorPage` с кодом состояния `Status`, его заголовком `Title` (например, «Not Found») и сообщением `Message`, которое выводится на странице:

```html
{{template "layout" .}}

{{define "content"}}
	<h1>{{.Status}}</h1>
	<p>{{.Message}}</p>
{{end}}
```

Если приложение использует [Inertia](inertia.md), для показа ошибок можно использовать компонент страницы на фронтенде. Укажите имя компонента в поле `ErrorPage` у `inertia.Middleware` в `bootstrap/app.go`. В новых приложениях это задано как `ErrorPage: "Error"`. Подробнее читайте в разделе о [страницах ошибок](inertia.md#error-pages) руководства по Inertia.

О том, как задавать заголовки и другие метаданные страниц ошибок, читайте в разделе о [страницах ошибок](head.md#error-pages) руководства по метаданным страницы.

<a name="customizing-the-error-handler"></a>
## Настройка обработчика ошибок

Чтобы настроить, как приложение сообщает об ошибках и формирует ответы на них, задайте опцию `Errors` в `bootstrap/app.go`. Все поля `web.Errors` необязательны, поэтому можно задать только нужные:

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		Errors: web.Errors{
			Ignore:  ignoreError,
			Report:  reportError,
			Render:  renderError,
			Respond: finishError,
		},

		// ...
	}
}
```

В следующих разделах показано, как определить каждую из этих функций в пакете `bootstrap`.

<a name="reporting-errors"></a>
### Как сообщать об ошибках

Laravel автоматически записывает каждый серверный сбой в log с уровнем `error`. Чтобы также отправлять сведения о сбоях во внешний сервис, задайте функцию `Report`. Laravel вызывает её для каждой ошибки, о которой сообщает, и передаёт саму ошибку и контекст. При обработке запроса контекстом служит сам `*web.Request`, поэтому можно узнать маршрут запроса. У ошибок, о которых `laravel.Report` сообщает из job или команды, запроса нет. Запроса также нет у ошибок, которыми завершаются [команда](console.md#exit-status), [job в queue](queues.md) или [задача по расписанию](scheduling.md) и о которых Laravel тоже сообщает:

```go
func reportError(ctx context.Context, err error) {
	if r, ok := ctx.(*web.Request); ok {
		// Tag the error with r.Route().Name...
	}

	// Send the error to your error tracker...
}
```

Чтобы отправлять сведения о сбоях в Sentry, см. раздел [Sentry](logging.md#sentry) в руководстве по logging. В нём приведён полный пример hook `Report`.

В поле `type` записи log Laravel указывает тип Go каждой ошибки, о которой сообщает. В поле `location` указаны файл и номер строки, где ваш обработчик или middleware вызвал `web.Fail`, `web.Abort` или `web.Abortf`:

```text
level=ERROR msg="charge failed: connection refused" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*net.OpError request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

Если запрос к базе данных завершается ошибкой, `*db.QueryError` содержит трассировку стека. Поэтому и `location`, и Sentry указывают на строку кода, где выполнялся запрос.

<a name="ignoring-errors"></a>
### Игнорирование ошибок

Чтобы ожидаемые сбои не попадали в log и систему отслеживания ошибок, возвращайте `true` из `Ignore` для каждой ошибки, о которой Laravel не должен сообщать. Например, если приложение уже отслеживает состояние сервиса поиска в другом месте, его ошибки можно игнорировать:

```go
func ignoreError(err error) bool {
	return errors.Is(err, search.ErrUnavailable)
}
```

Laravel по-прежнему формирует ответы на эти ошибки.

<a name="rendering-errors"></a>
### Формирование ответов об ошибках

Чтобы по-своему формировать ответы на отдельные ошибки, задайте функцию `Render`. Она получает запрос и ошибку и возвращает ответ для отправки. Если функция вернёт `nil`, Laravel сформирует ответ сам. Laravel вызывает `Render` для каждой ошибки, даже для `404`, когда ни один маршрут не соответствует пути. Если Laravel вызывает собственный [метод `Respond`](#errors-that-build-their-own-response) ошибки, эта функция выполняется раньше.

Например, если блог переехал на отдельный домен, эта функция перенаправляет старые адреса `/blog/` на новый домен, а остальные ошибки обрабатывает Laravel:

```go
func renderError(r *web.Request, err error) *web.Response {
	if web.StatusOf(err) == http.StatusNotFound && strings.HasPrefix(r.URL.Path, "/blog/") {
		return web.Redirect("https://blog.example.com" + strings.TrimPrefix(r.URL.Path, "/blog"))
	}

	return nil
}
```

Laravel отправляет ответ, который вернула `Render`. Если ответ показывает ошибку, задайте код состояния через `WithStatus`, иначе Laravel отправит `200 OK`. Если `Render` формирует собственную страницу, показывайте сообщение через `web.PublicMessage(r, err)`, поскольку `err.Error()` вернёт добавленный вами контекст. Так на странице не будет этого контекста, а при сбое вне режима отладки появится «Server Error».

Если приложение использует Inertia, через `Render` можно обработать ошибку `middleware.ErrCSRFTokenMismatch` и при истечении срока действия CSRF token перенаправить пользователей обратно к форме и показать сообщение. Подробнее читайте в разделе о [страницах с истёкшим сроком действия](inertia.md#expired-pages) руководства по Inertia.

<a name="adjusting-every-error-response"></a>
### Изменение каждого ответа об ошибке

Чтобы изменить каждый сформированный ответ об ошибке, задайте функцию `Respond`. Она получает запрос, сформированный ответ и ошибку, а возвращает ответ для отправки. Это работает и для ответов от `Render`, и для ответов, которые сформировал сам Laravel. Например, эта функция запрещает браузерам и прокси сохранять страницы ошибок в cache:

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	return res.WithHeader("Cache-Control", "no-store")
}
```

<a name="formatting-json-error-responses"></a>
### Форматирование ответов об ошибках в JSON

Если все ответы об ошибках в вашем API должны соответствовать единой схеме, например RFC 7807 Problem Details, используйте `Respond` вместе с `web.PublicMessage` и `res.WithBody`. `PublicMessage` возвращает безопасное для клиента сообщение без контекста для разработчиков, а вне режима отладки — и без внутренних подробностей сбоя. Метод `WithBody` заменяет тело ответа и сохраняет код состояния и заголовки, например `Retry-After`:

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	if !r.ExpectsJSON() {
		return res
	}

	body := map[string]any{
		"type":   "about:blank",
		"title":  http.StatusText(res.Status),
		"status": res.Status,
		"detail": web.PublicMessage(r, err),
	}
	if invalid, ok := errors.AsType[*web.InputError](err); ok {
		body["errors"] = invalid.Fields
	}

	return res.WithBody(web.JSON(body)).WithHeader("Content-Type", "application/problem+json")
}
```

Чтобы только на отдельных маршрутах проверить ошибку, по которой сформирован ответ, или изменить формат этого ответа, вызывайте `res.Cause()` в middleware маршрута. Метод возвращает ошибку, по которой Laravel сформировал стандартный ответ об ошибке, или `nil` для обычного ответа. Middleware маршрута не выполняется для запросов без подходящего маршрута, на которые Laravel отвечает кодом `404` или `405`. Если для всего API нужен единый формат, используйте `Errors.Respond`.

<a name="keeping-input-out-of-old-input"></a>
### Исключение полей при сохранении введённых данных

Когда Laravel перенаправляет пользователя обратно на форму, не прошедшую валидацию, он временно сохраняет отправленные поля в сессии как [ранее введённые данные](validation.md#errors-and-old-input). Laravel никогда не сохраняет таким способом `password`, `password_confirmation` и `current_password`. Чтобы исключить и другие поля с конфиденциальными данными, перечислите их в поле `DontFlash`. Имена вложенных полей указывайте через точку:

```go
Errors: web.Errors{
	DontFlash: []string{"ssn", "card.number", "card.cvc"},
},
```

Laravel также исключает эти поля, когда вы сами временно сохраняете входные данные через `WithInput` при [перенаправлении](responses.md#redirecting-with-flashed-session-data).

<a name="errors-from-packages"></a>
### Ошибки из пакетов

Пакет настраивает обработку своих ошибок, передавая `web.Errors` в `app.Errors` в своём методе `Register`. Опция `Errors` вашего приложения применяется после настроек всех пакетов. Поэтому ваша функция `Render` выполняется до функций пакетов, а ваша функция `Respond` получает ответ последней. Подробнее о регистрации ошибок в пакете читайте в разделе об [ошибках](packages.md#errors) руководства по разработке пакетов.

<a name="inspecting-errors"></a>
### Проверка свойств ошибки

В обработчике ошибок и в тестах можно узнать свойства ошибки с помощью этих функций:

| Функция | Что возвращает |
| --- | --- |
| `web.StatusOf(err)` | Код состояния ответа на ошибку, например `402`. Если у ошибки нет своего кода, возвращает `500`. |
| `web.PublicMessage(r, err)` | Сообщение, которое пользователь увидит в ответе на ошибку. |
| `errors.Is(err, billing.ErrBelowMinimum)` | Совпадает ли ошибка с `billing.ErrBelowMinimum` или содержит её как вложенную ошибку. |
| `errors.AsType[*billing.DeclinedError](err)` | Ошибку типа `*billing.DeclinedError` из цепочки ошибок, если такая есть. |
| `err.Error()` | Полное сообщение ошибки вместе со всем контекстом, который вы добавили, обернув ошибку. |

<a name="testing-errors"></a>
## Тестирование ошибок

В [HTTP-тестах](testing.md) каждый ответ хранит ошибку, из которой он сформирован. Поэтому можно проверять саму ошибку без сравнения текста HTML. Используйте `AssertError`, чтобы проверить ошибку ответа через `errors.Is`, `AssertReportedWhere`, чтобы проверить, что при обработке запроса приложение сообщило об ошибке нужного типа, в том числе через `r.Report`, и `AssertNothingReported`, чтобы убедиться, что приложение не сообщило ни об одном сбое:

```go
package feature_test

import (
	"fmt"
	"net/http"
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/httpclient"
	"go.laravel.com/httpclienttest"
	"go.laravel.com/model"

	"app/billing"
	"app/models"
	"app/tests"
)

func TestASmallChargeIsRejected(t *testing.T) {
	client := tests.New(t)

	client.Post("/checkout", url.Values{"amount": {"10"}}).
		AssertStatus(http.StatusUnprocessableEntity).
		AssertError(billing.ErrBelowMinimum).
		AssertNothingReported()
}

func TestProductsShowWithoutRecommendations(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).
		Respond("recommendations.example.com/*", httpclienttest.FailedConnection())

	product := models.Product{Name: "Desk lamp"}
	if err := model.Create(client.Context(), &product); err != nil {
		t.Fatal(err)
	}

	client.Get(fmt.Sprintf("/products/%d", product.ID)).
		AssertOK().
		AssertReportedWhere(func(err *httpclient.ConnectionError) bool {
			return strings.HasPrefix(err.URL, "https://recommendations.example.com/")
		})
}
```

`AssertReportedWhere` ищет среди ошибок, о которых приложение сообщило, ошибку того типа, который принимает переданная функция. Поиск работает так же, как `errors.AsType`. Проверка проходит, если функция возвращает `true`. Чтобы проверить тип и поля ошибки, из которой сформирован ответ, используйте `AssertErrorWhere`. Чтобы проверить через `errors.Is`, что приложение сообщило об ошибке, используйте `AssertReported`. Если приложение не должно было сообщить об ошибке, используйте `AssertNotReported`:

```go
client.Post("/checkout", url.Values{"card": {"4000000000000002"}}).
	AssertErrorWhere(func(err *billing.DeclinedError) bool {
		return err.Reason == "insufficient funds"
	}).
	AssertNotReported(billing.ErrBelowMinimum)
```

Когда `laravel.Report` сообщает об ошибке вне запроса, например из job, который тест запускает через `client.Attempt`, эта ошибка не хранится ни в одном ответе. Вызовите `AssertReported` у тестового клиента. Клиент хранит все ошибки, о которых приложение сообщило за время теста:

```go
client.Attempt(jobs.PublishPost{PostID: post.ID}).AssertSucceeded()
client.AssertReported(search.ErrUnavailable)
```

Тестируемое приложение работает в режиме отладки, а записи log попадают в вывод теста. Поэтому, если запрос неожиданно завершится с кодом `500`, в выводе теста будет видна ошибка, которая к этому привела.
