# Генерация URL

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [URL для маршрутов](#urls-for-routes)
    - [Параметры маршрута](#route-parameters)
    - [Параметры домена](#domain-parameters)
    - [Модели и собственные типы](#models-and-your-own-types)
- [URL для путей](#urls-for-paths)
    - [Ассеты пакета](#package-assets)
- [Текущий URL](#the-current-url)
- [Подписанные URL](#signed-urls)
    - [Проверка запросов по подписанным URL](#validating-signed-route-requests)
    - [Ответ на запрос с недействительным подписанным URL](#responding-to-invalid-signed-routes)

<a name="introduction"></a>
## Введение

В пакете `urls` есть функции для генерации абсолютных URL к маршрутам и путям приложения. Например, если вы готовите ответ API со ссылкой на комментарии к посту или отправляете клиенту письмо со ссылкой для отписки, `urls` соберёт полный URL с нужной схемой и хостом.

Можно также генерировать подписанные URL, которые защищают параметры маршрута и строки запроса от подмены или автоматически перестают действовать через заданное время.

<a name="configuration"></a>
## Конфигурация

Каждая функция пакета `urls` принимает первым аргументом `context.Context`. По контексту Laravel определяет, откуда взять схему и хост. При обработке HTTP-запроса передайте `r`, и эти данные будут взяты из запроса. Вне запроса, например в [job в queue](queues.md) или в [консольной команде](console.md), передайте `ctx`, который Laravel передал этому job или команде. В таком случае Laravel использует переменную окружения `APP_URL`. В production обязательно укажите в `APP_URL` публичный URL приложения, чтобы ссылки, отправленные из фоновых job, не вели на `http://localhost`.

```ini
APP_URL=https://example.com
```

<a name="urls-for-routes"></a>
## URL для маршрутов

Чтобы сгенерировать URL для любого [именованного маршрута](routing.md#named-routes) приложения, передайте его имя в `urls.Route`. Ссылки строятся по имени маршрута. Если позже изменить его путь, Laravel автоматически будет использовать новый путь во всех URL, которые генерирует для этого маршрута.

Например, для маршрута, зарегистрированного как `route.Get("/users/{user}", users.Show).Name("users.show")`, обработчик может сгенерировать URL для пользователя `1` следующим образом:

```go
package users

import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	link, err := urls.Route(r, "users.show", 1) // "http://example.com/users/1"
	if err != nil {
		return web.Fail(err)
	}

	return web.Created(map[string]string{"url": link})
}
```

`urls.Route` возвращает ошибку, если маршрута с таким именем нет или пропущен обязательный параметр. Передайте ошибку в `web.Fail`, и Laravel вернёт ответ с кодом `500` и [сообщит об ошибке](errors.md).

В шаблоне имя маршрута и его параметры передавайте в `route` (`{{route "users.show" "user" .ID}}`). Подробнее о генерации ссылок в представлениях читайте в разделе [URL](templates.md#urls) руководства по шаблонам. Чтобы перенаправить пользователя на маршрут из обработчика, верните результат вызова [`web.RedirectRoute`](responses.md#redirecting-to-routes) с теми же параметрами.

<a name="route-parameters"></a>
### Параметры маршрута

Если у маршрута один параметр, можно передать только его значение или указать и имя, и значение. Чтобы передать несколько ID, укажите для каждого параметра сначала имя, затем значение. Именованные параметры, которых нет в маршруте, попадут в строку запроса.

```go
urls.Route(r, "home")                                   // "http://example.com"
urls.Route(r, "users.show", 1)                          // "http://example.com/users/1"
urls.Route(r, "users.show", "user", 1)                  // "http://example.com/users/1"
urls.Route(r, "comments.show", "post", 1, "comment", 2) // "http://example.com/posts/1/comments/2"

// "http://example.com/users?page=2"
urls.Route(r, "users.index", "page", 2)

// "http://example.com/users/1?tab=posts"
urls.Route(r, "users.show", "user", 1, "tab", "posts")
```

Если у вас уже есть модели, их можно передать напрямую. Например, чтобы сгенерировать ссылку на `/posts/{post}/comments/{comment}`, передайте `Post` и `Comment`. Laravel преобразует имя типа каждой модели в snake_case и по этому имени находит параметр домена или пути. Поэтому модели можно передавать в любом порядке.

```go
link, err := urls.Route(r, "comments.show", &post, &comment)
```

Если две модели соответствуют одному и тому же параметру или для модели нет подходящего параметра, `urls.Route` возвращает ошибку. Имена параметров всегда можно задать явно, передав пары из имени и значения или собрав их в одной map типа `urls.Params`.

```go
link, err := urls.Route(r, "comments.show", "post", &post, "comment", &comment)

link, err = urls.Route(r, "comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

Map также пригодится, когда набор параметров определяется при генерации ссылки. Например, в ссылке можно сохранить фильтр поиска, только если пользователь его задал.

```go
params := urls.Params{"page": 2}
if filters.Search != "" {
	params["search"] = filters.Search
}

link, err := urls.Route(r, "users.index", params)
```

[Необязательные параметры](routing.md#optional-parameters) в конце пути можно пропустить или передать для них пустую строку. Если параметр отсутствует в запросе, `r.PathValue` возвращает `""`, поэтому обработчик может передать полученные значения прямо в `urls.Route`. Ниже показано, как это работает для маршрута `/archive/{year?}/{month?}`.

```go
urls.Route(r, "archive")                            // "http://example.com/archive"
urls.Route(r, "archive", "year", 2026, "month", 10) // "http://example.com/archive/2026/10"

// For a request to /archive/2026: "http://example.com/archive/2026"
urls.Route(r, "archive", "year", r.PathValue("year"), "month", r.PathValue("month"))
```

<a name="domain-parameters"></a>
### Параметры домена

Если маршрут входит в [группу маршрутов с доменом](routing.md#domain-routing), `urls.Route` строит хост URL на основе этого домена. Передавайте параметры домена вместе с параметрами пути. Laravel никогда не берёт параметры домена из текущего запроса.

В примере ниже маршрут с именем `users.show` и путём `/users/{user}` входит в группу с доменом `{account}.example.com`.

```go
// "http://acme.example.com/users/42"
urls.Route(r, "users.show", "account", "acme", "user", 42)
```

<a name="models-and-your-own-types"></a>
### Модели и собственные типы

Ссылки на [модель](models.md) нужны часто, поэтому в качестве параметра маршрута можно передать саму модель или указатель на неё. Laravel подставит в параметр ID модели, значение столбца, который возвращает [метод `RouteKeyName`](models.md#finding-a-model-from-a-route), или конкретного столбца, указанного в маршруте (например, `slug` в `{post:slug}`).

Например, этот обработчик API возвращает пост и URL его комментариев.

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	// "http://example.com/posts/42/comments"
	comments, err := urls.Route(r, "posts.comments.index", &post)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":        post.Title,
		"comments_url": comments,
	})
}
```

Строки, целые числа и UUID можно передавать как параметры маршрута без дополнительных настроек. Laravel форматирует каждое значение так же, как `fmt.Sprint`. Если вы хотите передать значение собственного типа (например, перечисления категорий), реализуйте у этого типа метод `String`, который возвращает текст для подстановки в URL.

```go
type Category int

const (
	Engineering Category = iota
	Design
	Product
)

func (c Category) String() string {
	return [...]string{"engineering", "design", "product"}[c]
}

// "http://example.com/articles/engineering"
link, err := urls.Route(r, "articles.category", Engineering)
```

<a name="urls-for-paths"></a>
## URL для путей

Иногда нужен абсолютный URL для пути без именованного маршрута, например к статическому файлу в каталоге `public`. Передайте путь в `urls.To`, и Laravel добавит перед ним схему и хост приложения. Если передать полный URL, например `https://laravel.com`, `urls.To` вернёт его без изменений.

```go
import "go.laravel.com/urls"

link := urls.To(r, "/about") // "http://example.com/about"
```

<a name="package-assets"></a>
### Ассеты пакета

[Пакет](packages.md#assets) может отдавать собственные CSS, JavaScript и изображения. Чтобы сгенерировать URL для такого файла, вызовите `view.VendorAsset`, передав пространство имён ассетов пакета и путь к файлу. Laravel добавляет хеш файла в строку запроса, чтобы браузеры автоматически загружали свежую копию при каждом изменении файла.

```go
// "http://example.com/vendor/inspire/inspire.css?id=34b6aba934cd2bfe"
link := view.VendorAsset(r, "inspire", "inspire.css")
```

<a name="the-current-url"></a>
## Текущий URL

Чтобы получить URL входящего запроса в обработчике, вызовите `r.FullURL`. Если нужен только путь, прочитайте `r.URL.Path`. Чтобы узнать URL предыдущей страницы пользователя, вызовите `PreviousURL` у [сессии](session.md). Если пользователь ещё не посещал другую страницу, метод вернёт `""`.

```go
func Show(r *web.Request) *web.Response {
	current := r.FullURL()                // "http://example.com/users?page=2"
	path := r.URL.Path                    // "/users"
	previous := r.Session().PreviousURL() // "http://example.com/dashboard"

	// ...
}
```

Как собрать ссылку на текущую страницу, добавив или удалив параметры строки запроса, описано в разделе [о пути, хосте и методе запроса](requests.md#request-path-host-and-method) руководства по запросам.

<a name="signed-urls"></a>
## Подписанные URL

Некоторые ссылки позволяют выполнить действие от имени пользователя без входа в аккаунт. Пример — ссылка для отписки от рассылки. Маршрут общедоступен, поэтому нужно проверить, что никто не изменил ID пользователя или другие параметры в URL. В строку запроса подписанного URL добавляется криптографический хеш `signature`, по которому Laravel проверяет, не изменились ли какие-либо части URL.

Чтобы создать подписанный URL для маршрута, вызовите `urls.SignedRoute`. Эта функция принимает те же параметры, что и `urls.Route`.

```go
import "go.laravel.com/urls"

// "http://example.com/unsubscribe/1?signature=…"
link, err := urls.SignedRoute(r, "unsubscribe", 1)
```

Для ссылки с ограниченным сроком действия, например для скачивания счёта, вызовите `urls.TemporarySignedRoute` и укажите, сколько времени ссылка должна работать. Если ссылка должна перестать работать в конкретный момент, например при наступлении срока оплаты счёта, передайте этот момент в `urls.TemporarySignedRouteUntil`.

```go
import "time"

download, err := urls.TemporarySignedRoute(r, "invoices.download", 30*time.Minute, 42)

payment, err := urls.TemporarySignedRouteUntil(r, "invoices.pay", invoice.DueAt, &invoice)
```

Laravel подписывает URL с помощью ключа приложения `APP_KEY`. Если `APP_KEY` не задан, подписать URL не получится. Для подписанных URL также зарезервированы параметры строки запроса `signature` и `expires`. Избегайте этих имён для собственных параметров маршрута и строки запроса.

<a name="validating-signed-route-requests"></a>
### Проверка запросов по подписанным URL

Чтобы отклонять запросы без действительной подписи, назначьте маршруту [middleware](middleware.md#assigning-middleware-to-routes) `ValidateSignature` в `routes/web.go`. Он вернёт ответ с кодом `403`, если подписи нет, она недействительна или срок её действия истёк.

```go
import "go.laravel.com/middleware"

route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{})
```

Если вы хотите проверить подпись вручную в обработчике, вызовите `r.HasValidSignature`.

```go
func Unsubscribe(r *web.Request) *web.Response {
	if !r.HasValidSignature() {
		return web.Abort(http.StatusForbidden)
	}

	// Unsubscribe the user...

	return web.Redirect("/")
}
```

> [!WARNING]
> Подпись охватывает только URL, а не тело запроса. Читайте подписанные значения из параметров маршрута через `r.PathValue` или из строки запроса через `r.Query`. Методы `r.Validate` и `r.Bind` для этого использовать нельзя.

Некоторые почтовые сервисы автоматически добавляют к ссылкам в исходящих письмах параметры для отслеживания, например `utm_source`. Если это происходит, подпись становится недействительной. Чтобы разрешить отдельные параметры строки запроса на одном маршруте, перечислите их в поле `Ignore` у `ValidateSignature`.

```go
route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{Ignore: []string{"utm_source", "utm_campaign"}})
```

Чтобы игнорировать параметры для отслеживания во всех подписанных URL приложения, перечислите их в переменной окружения `APP_SIGNED_URL_IGNORE`. Метод `r.HasValidSignature` тоже игнорирует эти параметры.

```ini
APP_SIGNED_URL_IGNORE=utm_source,utm_campaign,fbclid
```

Подпись не защищает игнорируемые параметры. Их может изменить кто угодно, поэтому никогда не доверяйте их значениям.

Если приложение работает за балансировщиком нагрузки, который завершает TLS-соединения, [укажите этот балансировщик как доверенный](middleware.md#trusting-proxies). Иначе Laravel будет считать, что все запросы пришли по `http`, и проверка подписи URL для `https` завершится ошибкой.

<a name="responding-to-invalid-signed-routes"></a>
### Ответ на запрос с недействительным подписанным URL

При переходе по изменённой или просроченной подписанной ссылке Laravel вернёт страницу ошибки с кодом `403` и сообщением «Срок действия ссылки истёк» или «Недействительная подпись». Ошибка, которую возвращает middleware `ValidateSignature`, оборачивает `urls.ErrExpired`, если срок действия временной ссылки истёк, или `urls.ErrInvalidSignature`, если подпись отсутствует или недействительна. Функция `errors.Is` позволяет различить эти два случая.

Чтобы вернуть свой ответ, например предложить отправить новую ссылку по истечении срока действия старой, напишите [функцию `Render`](errors.md#rendering-errors) в пакете `bootstrap` и задайте её как `Render` в опции `Errors` файла `bootstrap/app.go`.

```go
package bootstrap

import (
	"errors"
	"net/http"

	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, urls.ErrExpired) {
		return web.Text("This link has expired. Please request a new one.").
			WithStatus(http.StatusForbidden)
	}

	return nil
}
```

Если вернуть `nil`, все остальные ошибки обработает Laravel.
