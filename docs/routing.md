# Маршрутизация

- [Основы маршрутизации](#basic-routing)
    - [Файлы маршрутов по умолчанию](#the-default-route-files)
    - [Методы маршрутизатора](#available-router-methods)
    - [Маршруты перенаправления](#redirect-routes)
    - [Маршруты для представлений и Inertia](#view-and-inertia-routes)
    - [Список маршрутов](#listing-your-routes)
- [Параметры маршрута](#route-parameters)
    - [Необязательные параметры](#optional-parameters)
    - [Ограничение значений параметров](#restricting-parameter-values)
    - [Модели в параметрах маршрута](#models-in-route-parameters)
- [Именованные маршруты](#named-routes)
- [Группы маршрутов](#route-groups)
    - [Префиксы](#prefixes)
    - [Middleware](#middleware)
    - [Префиксы имён маршрутов](#route-name-prefixes)
    - [Маршрутизация по домену](#domain-routing)
    - [Метаданные страницы](#head-metadata)
- [Ресурсные маршруты](#resource-routes)
    - [Вложенные ресурсы](#nested-resources)
    - [Одиночные ресурсы](#singleton-resources)
    - [Middleware для отдельных действий](#resource-middleware)
- [Fallback-маршруты](#fallback-routes)
- [Подмена метода формы](#form-method-spoofing)
- [Доступ к текущему маршруту](#accessing-the-current-route)
- [Лимиты запросов](#request-limits)
- [Тайм-ауты](#timeouts)
- [CORS](#cors)
- [Маршрут health check](#the-health-route)

<a name="basic-routing"></a>
## Основы маршрутизации

Когда посетитель открывает страницу приложения или отправляет форму, Laravel определяет, какой маршрут соответствует методу и пути запроса, например `GET /greeting`. Маршрут указывает, какая функция должна ответить на запрос. В простейшем случае маршрут связывает путь с анонимной функцией, которая возвращает ответ:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/greeting", func(r *web.Request) *web.Response {
		return web.Text("Hello World")
	})
}
```

Анонимная функция удобна, когда нужно быстро добавить страницу. Но по мере роста приложения файл маршрутов с такими функциями становится трудно читать: логика всех страниц собрана в одном месте. Поэтому большинство маршрутов указывают на [обработчик](handlers.md), то есть именованную функцию в пакете внутри каталога `handlers/`. Файл маршрутов остаётся коротким списком путей, а код каждой страницы находится в её обработчике. Обработчик получает [запрос](requests.md) с [параметрами](#route-parameters) маршрута и возвращает [ответ](responses.md):

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/users"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/users", users.Index)
	route.Get("/users/{user}", users.Show)
	route.Post("/users", users.Store)
}
```

<a name="the-default-route-files"></a>
### Файлы маршрутов по умолчанию

Маршруты определяются в двух функциях пакета `routes` — `Web` и `API`. Приложение передаёт обе функции Laravel в `bootstrap/app.go`:

```go
package bootstrap

import (
	laravel "go.laravel.com"

	"app/routes"
)

func Options() laravel.Options {
	return laravel.Options{
		Routes: laravel.Routes{
			Web:    routes.Web,
			API:    routes.API,
			Health: "/up",
		},
	}
}
```

В большинстве приложений маршруты начинают определять в `routes/web.go`. Они обслуживают страницы, которые открывают в браузере. Для этих маршрутов действует [группа middleware](middleware.md#middleware-groups) `web`, которая предоставляет зашифрованные cookie, [сессию](session.md) и [защиту от CSRF](csrf.md).

Если к API приложения будут обращаться другие приложения, скрипты или сервисы, определите маршруты API в `routes/api.go`. Маршруты в группе middleware `api` по умолчанию работают без сохранения состояния. Для [аутентификации запросов к API](api-authentication.md) можно использовать персональные token доступа или, если запросы идут с вашего фронтенда, сессионное cookie.

Laravel добавляет `/api` в начало каждого пути из `routes/api.go`, поэтому маршрут `/users` из этого файла отвечает по адресу `/api/users`. Эти маршруты всегда возвращают [ошибки](errors.md) в формате JSON. Если у приложения нет API, не указывайте `API` в опциях.

Для API можно задать другой префикс, например с номером версии. Укажите `APIPrefix` рядом с функциями маршрутов в `bootstrap/app.go`:

```go
Routes: laravel.Routes{
	Web:       routes.Web,
	API:       routes.API,
	APIPrefix: "/api/v1",
},
```

По умолчанию [CORS](#cors) разрешает запросы из других источников только к путям с префиксом `/api`. Если префикс начинается иначе, например с `/v1`, добавьте соответствующие пути и в `Paths` у middleware для CORS.

Иногда маршруты не подходят ни для одного из этих файлов. Например, webhook от платёжного сервиса приходят без участия браузера, поэтому им не нужны ни сессия, ни проверка CSRF. Сервис отправляет их по выбранному вами пути, например `/webhooks/stripe`, за пределами `/api`. Зарегистрируйте эти маршруты в отдельной функции и передайте её Laravel в опции `Bare`. У таких маршрутов нет сессии, проверки CSRF и префикса, поэтому middleware для них вы выбираете сами:

```go
// bootstrap/app.go
Routes: laravel.Routes{
	Web:    routes.Web,
	API:    routes.API,
	Bare:   routes.Webhooks,
	Health: "/up",
},
```

```go
// routes/webhooks.go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/webhooks"
	"app/stripe"
)

func Webhooks(route *routing.Router, cfg *config.Config) {
	route.Middleware(stripe.VerifySignature{}).Post("/webhooks/stripe", webhooks.Stripe)
}
```

Каждая функция маршрутов получает [конфигурацию](configuration.md) приложения, поэтому некоторые маршруты можно регистрировать только в отдельных окружениях. Например, страница предпросмотра писем пригодится при работе над ними, но в production её быть не должно:

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/previews/welcome-email", previews.WelcomeEmail)
	}
}
```

<a name="available-router-methods"></a>
### Методы маршрутизатора

У маршрутизатора есть отдельный метод для каждого HTTP-метода:

```go
route.Get(uri, handler)
route.Post(uri, handler)
route.Put(uri, handler)
route.Patch(uri, handler)
route.Delete(uri, handler)
route.Options(uri, handler)
```

Маршрут `Get` также отвечает на запросы `HEAD`. Чтобы маршрут отвечал на несколько методов, используйте `Match`. Чтобы он отвечал на любые методы, используйте `Any`:

```go
import "net/http"

route.Match([]string{http.MethodGet, http.MethodPost}, "/search", search.Show)

route.Any("/webhooks/stripe", webhooks.Stripe)
```

Некоторые библиотеки предоставляют стандартный обработчик `http.Handler` вместо обработчика Laravel. Например, так может быть устроен endpoint метрик. Как подключить его через `route.Handle`, описано в разделе о [стандартных обработчиках](handlers.md#standard-handlers).

<a name="redirect-routes"></a>
### Маршруты перенаправления

Маршруту, который только перенаправляет на другой URI, обработчик не нужен. Вызовите `Redirect` для перенаправления с кодом `302` или `PermanentRedirect` для перенаправления с кодом `301`:

```go
route.Redirect("/here", "/there")

route.PermanentRedirect("/here", "/there")
```

Перенаправления особенно удобны, когда вы меняете адрес раздела сайта. Допустим, записи блога переехали с `/posts` на `/articles`. У посетителей и поисковых систем остались старые ссылки, поэтому настройте перенаправление на новые адреса. В целевом URI можно использовать те же параметры, что и в старом:

```go
route.PermanentRedirect("/posts/{post}", "/articles/{post}")

route.PermanentRedirect("/blog/{slug...}", "https://blog.example.com/{slug...}")
```

Во втором перенаправлении используется [подстановочный параметр](#wildcard-parameters) `{slug...}`. Он захватывает остаток пути вместе с косыми чертами. Так, `/blog/2026/hello-world` перенаправляет на `https://blog.example.com/2026/hello-world`. Это удобно, если вы переносите целый раздел сайта на другой домен.

<a name="view-and-inertia-routes"></a>
### Маршруты для представлений и Inertia

Некоторым страницам не нужна дополнительная логика. Это может быть страница «О нас» или страница с тарифами, всё содержимое которой задано в шаблоне. Если обработчик только отображает страницу, в нём больше нечего писать. Вместо него маршрут может сам отобразить [представление](views.md) или [компонент страницы Inertia](inertia.md). Вызовите `View` с именем представления и его данными или `Inertia` с именем компонента страницы:

```go
route.View("/about", "about", nil)

route.Inertia("/pricing", "Pricing")
```

Представление получает переданные вами данные, в данном случае `nil`, а также данные, [общие для всех представлений](views.md#sharing-data-with-all-views). Компонент страницы получает только [общие props](inertia.md#shared-data). Если странице нужны данные из базы или запроса, напишите обработчик.

<a name="listing-your-routes"></a>
### Список маршрутов

[Консольная команда](console.md) `route:list` выводит все маршруты, определённые в приложении. Для каждого маршрута она показывает метод, URI, обработчик и [имя](#named-routes):

```shell
laravel route:list
```

У команды есть несколько опций. Опция `--middleware` (или `-v`) показывает middleware каждого маршрута, а `--json` выводит список в формате JSON для скриптов и других инструментов. Чтобы увидеть только часть маршрутов, отфильтруйте список по URI опцией `--path=admin`, по имени — `--name=users`, по обработчику — `--handler=photos` или по методу — `--method=POST`.

<a name="route-parameters"></a>
## Параметры маршрута

Чтобы получить из пути отдельный сегмент, например ID пользователя, задайте параметр маршрута в фигурных скобках. Параметр должен занимать весь сегмент, поэтому путь `/users/user-{id}` недопустим:

```go
route.Get("/users/{user}", users.Show)
route.Get("/posts/{post}/comments/{comment}", comments.Show)
```

Обработчик читает параметры по имени через `r.PathValue`. Этот метод возвращает сегмент в виде строки. Чтобы получить число, вызовите `r.PathInt`: он возвращает `int64`. Если сегмент не содержит целого числа, как в `/users/taylor`, `PathInt` возвращает ошибку. Передайте её в `web.Fail`, чтобы вернуть ответ с кодом `404`:

```go
package comments

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	post, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("Comment %s on post %d", r.PathValue("comment"), post))
}
```

<a name="wildcard-parameters"></a>
Подстановочный параметр записывается с `...` после имени и захватывает весь остаток пути вместе с косыми чертами. Такой параметр должен быть последним сегментом пути. Например, запрос к `/files/reports/2026/summary.pdf` попадёт в этот маршрут, а `r.PathValue("path")` вернёт `reports/2026/summary.pdf`:

```go
route.Get("/files/{path...}", files.Show)
```

Если пути соответствуют несколько маршрутов, Laravel выбирает самый конкретный независимо от порядка регистрации. Фиксированный сегмент (`create`) конкретнее параметра (`{user}`), а обычный параметр конкретнее подстановочного (`{path...}`). Поэтому запрос к `/users/create` попадёт в маршрут `/users/create`, даже если вы первым зарегистрировали `/users/{user}`. Если ни один из двух маршрутов не конкретнее другого, приложение не запустится. Например, это произойдёт с маршрутами `/teams/{team}/new` и `/teams/all/{view}`, которым обоим соответствует путь `/teams/all/new`. Laravel укажет файл и строку, где зарегистрирован каждый маршрут.

> [!WARNING]
> Подстановочный параметр может содержать `..`, через который путь выходит за пределы каталога. Если вы открываете файл по пути из такого параметра, используйте `os.OpenInRoot`: он отклоняет пути за пределами заданного каталога.

<a name="optional-parameters"></a>
### Необязательные параметры

Добавьте `?` к имени параметра, чтобы его сегмент стал необязательным. Необязательные параметры должны стоять в конце пути:

```go
route.Get("/archive/{year?}/{month?}", archive.Show)
```

Этот маршрут соответствует путям `/archive`, `/archive/2026` и `/archive/2026/10`. Если в запросе нет параметра, `PathValue` возвращает `""`. Как обработать отсутствие параметра, решает обработчик:

```go
func Show(r *web.Request) *web.Response {
	year := r.PathValue("year")
	if year == "" {
		return web.Text("All archives")
	}

	return web.Text("Archive for " + year + ", month " + r.PathValue("month"))
}
```

<a name="restricting-parameter-values"></a>
### Ограничение значений параметров

Параметру соответствует любой текст в его сегменте, но для многих маршрутов допустимы только определённые значения. Например, ID пользователя — число, поэтому запрос к `/users/taylor` должен получить ответ с кодом `404`, не доходя до обработчика. Добавьте к определению маршрута вызов `Where` с именем параметра и ограничением из пакета `routing`:

```go
import "go.laravel.com/routing"

route.Get("/users/{user}", users.Show).Where("user", routing.Number)
```

Если значение параметра не подходит, запрос получает ответ с кодом `404` ещё до запуска middleware и обработчика маршрута. Если необязательный параметр отсутствует, проверка для него не выполняется. В пакете `routing` доступны следующие ограничения:

| Ограничение | Допустимые значения |
| --- | --- |
| `routing.Number` | Цифры (`42`) |
| `routing.Alpha` | Буквы (`taylor`) |
| `routing.AlphaNumeric` | Буквы и цифры (`abc123`) |
| `routing.UUID` | UUID (`9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`) |
| `routing.ULID` | ULID (`01ARZ3NDEKTSV4RRFFQ69G5FAV`) |
| `routing.In(values...)` | Только перечисленные значения |
| `routing.Matches(pattern)` | Текст, который целиком соответствует регулярному выражению |

Например, магазин может продавать только фильмы, песни и картины, а slug его записей могут состоять из строчных букв, цифр и дефисов:

```go
route.Get("/categories/{category}", categories.Show).
	Where("category", routing.In("movies", "songs", "paintings"))

route.Get("/posts/{slug}", posts.Show).Where("slug", routing.Matches(`[a-z0-9-]+`))
```

С такими маршрутами `/categories/songs` открывает раздел с песнями, а `/categories/podcasts` возвращает ответ с кодом `404`. Ограничение имеет тип `func(string) bool`, поэтому можно передать и свою функцию.

Если у многих маршрутов есть общий параметр, например `id` у всех маршрутов раздела администрирования, вызовите `Where` на маршрутизаторе. Ограничение действует на маршруты, зарегистрированные через возвращённый маршрутизатор, если у них есть этот параметр. Вызов `Where` у самого маршрута переопределяет ограничение маршрутизатора для того же параметра:

```go
admin := route.Prefix("/admin").Where("id", routing.Number)

admin.Get("/users/{id}", adminusers.Show)
admin.Get("/teams/{id}", adminteams.Show)
```

Вызов `Where` также ограничивает значения параметров [домена](#domain-routing), например `{account}` в `{account}.example.com`.

<a name="models-in-route-parameters"></a>
### Модели в параметрах маршрута

Если параметр содержит ID [модели](models.md), например ID записи в `/posts/{post}`, найдите модель в обработчике через `model.FromRoute`. Если записи с таким ID нет или значение вообще не является ID, `FromRoute` возвращает ошибку, которая приводит к ответу с кодом `404`:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

`FromRoute` ищет параметр по имени типа модели в формате snake_case. Так, `Post` соответствует `{post}`, а `BlogPost` — `{blog_post}`. Если в маршруте другое имя параметра, как в `/articles/{article}`, укажите его явно:

```go
post, err := model.FromRoute[models.Post](r, "article")
```

Чтобы искать запись по другому столбцу, например по slug, укажите имя столбца после двоеточия, как в `/blog/{post:slug}`. Тогда `model.FromRoute` найдёт запись по этому столбцу. Функция `FromRoute` работает и в [middleware](middleware.md), потому что ей нужен только запрос. Во вложенном маршруте вроде `/users/{user}/posts/{post}` ищите запись среди записей указанного пользователя, чтобы запись одного пользователя никогда не открывалась по URL другого. Подробнее об этом в разделе о том, [как найти модель по маршруту](models.md#finding-a-model-from-a-route).

<a name="named-routes"></a>
## Именованные маршруты

Имя позволяет ссылаться на маршрут из других частей приложения без повторения его пути. Чтобы задать имя маршрута, добавьте вызов `Name` к его определению:

```go
route.Get("/users/{user}", users.Show).Name("users.show")
```

В обработчике или middleware передайте имя маршрута в `urls.Route`, чтобы получить его URL, или в `web.RedirectRoute`, чтобы перенаправить пользователя на этот URL. Если у маршрута один параметр, передайте его значение сразу после имени маршрута:

```go
import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

link, err := urls.Route(r, "users.show", 7) // http://localhost/users/7

return web.RedirectRoute("users.show", 7)
```

Имя параметра можно указать и явно. Оба способа дают один и тот же URL для `/users/{user}`:

```go
link, err := urls.Route(r, "users.show", "user", 7)

return web.RedirectRoute("users.show", "user", 7)
```

Вместо ID можно передать саму модель. Laravel подставит в параметр ключ маршрута модели. По умолчанию это её ID. Модель может задать другой столбец через [`RouteKeyName`](models.md#finding-a-model-from-a-route), а если столбец указан в самом маршруте, Laravel возьмёт значение из него. Например, для `/blog/{post:slug}` это значение slug:

```go
link, err := urls.Route(r, "posts.show", &post) // http://localhost/posts/42

return web.RedirectRoute("blog.show", &post) // http://localhost/blog/hello-world
```

Для вложенного маршрута вроде `/posts/{post}/comments/{comment}` можно передать обе модели напрямую. Как и [`model.FromRoute`](models.md#finding-a-model-from-a-route), Laravel сопоставляет каждую модель с параметром по имени её типа в формате snake_case. Например, `Post` соответствует `{post}`, а `Comment` — `{comment}`, поэтому порядок моделей не важен:

```go
// http://localhost/posts/42/comments/7
link, err := urls.Route(r, "comments.show", &post, &comment)

return web.RedirectRoute("comments.show", &post, &comment)
```

Можно также указать имя каждого параметра явно. Передайте имена и значения парами или воспользуйтесь map `urls.Params`. Оба вызова дают один и тот же URL:

```go
link, err := urls.Route(r, "comments.show", "post", &post, "comment", &comment)

link, err = urls.Route(r, "comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

Указывайте имена явно, если передаёте ID, если имена параметров отличаются от имён моделей или если два параметра принимают модели одного типа. Например, Laravel не может определить, какой `User` обозначает отправителя, а какой — получателя:

```go
return web.RedirectRoute("messages.show", "sender", &sender, "recipient", &recipient)
```

Чтобы сослаться на маршрут в [представлении](templates.md#urls), передайте в `route` имя маршрута, а затем параметры парами из имени и значения:

```html
<a href="{{route "posts.show" "post" .Post.ID}}">{{.Post.Title}}</a>
```

Подробнее о том, как добавлять строки запроса и создавать подписанные URL, читайте в [руководстве по генерации URL](urls.md).

<a name="route-groups"></a>
## Группы маршрутов

У маршрутов часто бывают общие префикс, middleware или домен. Например, все маршруты раздела администрирования могут начинаться с `/admin` и требовать, чтобы пользователь вошёл в систему. Чтобы не повторять настройки для каждого маршрута, получите маршрутизатор с этими настройками. Каждый из методов `Prefix`, `Name`, `Middleware` и `Domain` возвращает новый маршрутизатор, который регистрирует маршруты в том же приложении. Так группу маршрутов можно хранить в переменной. В этом примере [`auth.Authenticate`](authentication.md#protecting-routes) перенаправляет посетителей, которые ещё не вошли в систему, на страницу входа:

```go
import "go.laravel.com/auth"

admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/users", adminusers.Index)
```

Исходный маршрутизатор не меняется. Маршруты, которые вы затем зарегистрируете через `route`, будут без этого префикса и middleware.

Чтобы записать маршруты группы с отступом под её настройками, вызовите `Group` и передайте функцию, которая получит новый маршрутизатор. Этот пример регистрирует те же маршруты, что и предыдущий:

```go
route.Prefix("/admin").Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/", dashboard.Show)
	route.Get("/users", adminusers.Index)
})
```

Одну группу можно вложить в другую. Префикс внутренней группы добавляется после префикса внешней, а маршруты внутренней группы выполняют middleware обеих групп.

<a name="prefixes"></a>
### Префиксы

Метод `Prefix` добавляет путь в начало каждого маршрута группы. Например, можно сделать так, чтобы все маршруты раздела администрирования начинались с `/admin`:

```go
admin := route.Prefix("/admin")

admin.Get("/users", adminusers.Index) // Answers /admin/users.
```

<a name="middleware"></a>
### Middleware

Чтобы запустить [middleware](middleware.md) для каждого маршрута группы, вызовите `Middleware`. Этот вызов можно сочетать с другими настройками, например с префиксом. Laravel запускает middleware в том порядке, в котором вы их перечислили:

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/reports", reports.Index)
```

Middleware можно назначить и отдельному маршруту. Если маршрут входит в группу, его middleware выполняются после middleware группы. В этом примере любая страница раздела администрирования требует входа в систему, а страница оплаты — ещё и подтверждённого адреса электронной почты:

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/billing", billing.Show).Middleware(auth.RequireVerifiedEmail{})
```

Иногда для отдельного маршрута нужно исключить один из middleware группы. Вызовите `Without` на этом маршруте. В этом примере страница статуса находится в разделе `/admin`, но доступна всем:

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/status", status.Show).Without(auth.Authenticate{})
```

Через `Without` можно исключать и middleware из групп `web` и `api`, в том числе защиту от CSRF. Чтобы исключить middleware для всей группы, вызовите метод на маршрутизаторе, например `route.Without(middleware.ValidateCSRFToken{})`. Подробнее об этом в разделе об [исключении middleware](middleware.md#excluding-middleware).

<a name="route-name-prefixes"></a>
### Префиксы имён маршрутов

В разделе администрирования часто есть маршруты, похожие на общедоступные, например список пользователей в каждом из разделов. Без префикса их имена совпадут. Метод `Name` добавляет префикс к имени каждого маршрута в группе. Laravel добавляет префикс в том виде, в каком вы его указали, поэтому поставьте в конце `.`:

```go
admin := route.Prefix("/admin").Name("admin.")

admin.Get("/users", adminusers.Index).Name("users.index") // Named admin.users.index.
```

<a name="domain-routing"></a>
### Маршрутизация по домену

Используйте `Domain`, чтобы ограничить группу определённым хостом. Часть имени хоста можно получить как параметр домена, например чтобы определить аккаунт клиента в мультитенантном приложении:

```go
route.Domain("admin.example.com").Group(func(route *routing.Router) {
	route.Get("/dashboard", admin.Dashboard)
})

route.Domain("{account}.example.com").Group(func(route *routing.Router) {
	route.Get("/users/{user}", users.Show)
})
```

Вторая группа соответствует адресу `acme.example.com/users/42`. Обработчик читает параметр аккаунта из домена через `r.PathValue`. Тем же методом он читает параметр пользователя из пути:

```go
func Show(r *web.Request) *web.Response {
	account, user := r.PathValue("account"), r.PathValue("user")

	return web.Text("User " + user + " on the " + account + " account")
}
```

Параметр домена соответствует одной части имени хоста, поэтому `{account}.example.com` подходит для `acme.example.com`, но не для `eu.acme.example.com`. Маршруты с доменом имеют приоритет над маршрутами без домена, а домены с меньшим числом параметров — над доменами с большим числом. Поэтому запросы к `admin.example.com` попадут в его собственные маршруты независимо от порядка регистрации групп.

> [!WARNING]
> В production Laravel отвечает только на запросы к хосту, указанному в `APP_URL`, и его поддоменам. Если маршрут с доменом использует другой хост, например `example.org` при значении `APP_URL`, равном `https://example.com`, добавьте его в [доверенные хосты](middleware.md#trusting-hosts). Иначе Laravel отклонит запросы к нему с кодом `400`.

Когда вы создаёте ссылку на маршрут на одном из этих доменов, передайте параметры домена вместе с параметрами пути:

```go
// http://acme.example.com/users/42
link, err := urls.Route(r, "users.show", "account", "acme", "user", 42)
```

Подробнее об этом в разделе о [параметрах домена](urls.md#domain-parameters) в руководстве по генерации URL.

<a name="head-metadata"></a>
### Метаданные страницы

С помощью `WithHead` можно задать маршруту или группе [метаданные страницы](head.md#metadata-for-routes), в том числе заголовок и директиву для поисковых роботов. Например, раздел администрирования не должен попадать в поисковый индекс, а его дашборду нужен заголовок:

```go
import "go.laravel.com/head"

admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
```

Если маршрут и его группа задают один и тот же тег, например заголовок, Laravel использует значение маршрута. При этом обработчик может изменить любой тег для своей страницы через [`head.Merge`](head.md#metadata-for-a-page).

<a name="resource-routes"></a>
## Ресурсные маршруты

В большинстве приложений есть модели, которым нужен один и тот же набор маршрутов для создания, чтения, обновления и удаления (CRUD). Например, фотогалерее нужны список фотографий, форма загрузки новой фотографии, страница просмотра отдельной фотографии и маршруты для её редактирования и удаления. Чтобы не регистрировать все семь маршрутов для каждой модели вручную, Laravel позволяет добавить их одним вызовом. Передайте в `Resource` имя ресурса и [обработчики](handlers.md) его действий:

```go
import (
	"go.laravel.com/routing"

	"app/handlers/photos"
)

route.Resource("photos", routing.Resource{
	Index:   photos.Index,
	Create:  photos.Create,
	Store:   photos.Store,
	Show:    photos.Show,
	Edit:    photos.Edit,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

Для каждого заданного поля Laravel регистрирует маршрут соответствующего действия и присваивает ему имя:

| Поле | Метод | URI | Имя маршрута |
| --- | --- | --- | --- |
| `Index` | `GET` | `/photos` | `photos.index` |
| `Create` | `GET` | `/photos/create` | `photos.create` |
| `Store` | `POST` | `/photos` | `photos.store` |
| `Show` | `GET` | `/photos/{photo}` | `photos.show` |
| `Edit` | `GET` | `/photos/{photo}/edit` | `photos.edit` |
| `Update` | `PUT` или `PATCH` | `/photos/{photo}` | `photos.update` |
| `Destroy` | `DELETE` | `/photos/{photo}` | `photos.destroy` |

Если поле не задано, соответствующий маршрут не создаётся. Например, для API, которое только выводит список фотографий и показывает отдельные фотографии, достаточно задать `Index` и `Show`.

Это обычные маршруты, поэтому их обработчики могут получать фотографию в виде [модели](#models-in-route-parameters). Функция `model.FromRoute` находит фотографию по параметру `{photo}` или возвращает ошибку, которая приводит к ответу с кодом `404`. Чтобы создать ссылку на маршрут, можно передать саму модель:

```go
// handlers/photos/photos.go
func Show(r *web.Request) *web.Response {
	photo, err := model.FromRoute[models.Photo](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(photo.Title)
}
```

```go
link, err := urls.Route(r, "photos.show", &photo) // http://localhost/photos/42
```

Имя параметра — это имя ресурса в единственном числе, где дефисы заменены на подчёркивания. Так, у `photos` параметр называется `{photo}`, а у `blog-posts` — `{blog_post}`. Обработчик читает последний через `r.PathValue("blog_post")`. Чтобы задать другое имя, укажите его в поле `Parameter`:

```go
route.Resource("categories", routing.Resource{
	Show:      categories.Show,
	Parameter: "slug",
})
```

Чтобы задать ресурсу префикс или middleware, зарегистрируйте его в [группе](#route-groups).

<a name="nested-resources"></a>
### Вложенные ресурсы

Некоторые ресурсы имеют смысл только внутри другого ресурса. Например, в фотогалерее каждый комментарий относится к фотографии. Список комментариев к фотографии 42 можно показать по адресу `/photos/42/comments`, а отдельный комментарий — по адресу `/photos/42/comments/7`. Чтобы вложить ресурс таким образом, зарегистрируйте его в группе, задав путь родительского ресурса в качестве префикса пути и указав [префикс имён маршрутов](#route-name-prefixes). Тогда обработчики комментариев будут читать оба параметра, `photo` и `comment`:

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments, named photos.comments.index.
	Store: comments.Store,
	Show:  comments.Show, // GET /photos/{photo}/comments/{comment}, named photos.comments.show.
})
```

Если комментарий уже существует, для поиска часто достаточно его собственного ID, без ID фотографии в начале пути. Чтобы сократить URI, зарегистрируйте действия с отдельным комментарием как самостоятельный ресурс. Маршруты для вывода списка и сохранения комментариев сохраняют префикс с ID фотографии: им нужно знать, к какой фотографии относятся комментарии:

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments
	Store: comments.Store, // POST /photos/{photo}/comments
})

route.Resource("comments", routing.Resource{
	Show:    comments.Show,    // GET /comments/{comment}
	Update:  comments.Update,  // PUT /comments/{comment}
	Destroy: comments.Destroy, // DELETE /comments/{comment}
})
```

<a name="singleton-resources"></a>
### Одиночные ресурсы

Некоторые ресурсы представлены одним объектом. У каждого пользователя ровно один профиль, поэтому ID в его URI не нужен. По адресу `/profile` открывается профиль вошедшего пользователя, а по адресу `/profile/edit` — форма редактирования. Чтобы зарегистрировать такой ресурс, вызовите `Singleton`. Для одиночного ресурса доступны все действия, кроме `Index`: список из одного объекта здесь не нужен:

```go
route.Singleton("profile", routing.Singleton{
	Show:   profile.Show,   // GET /profile, named profile.show.
	Edit:   profile.Edit,   // GET /profile/edit
	Update: profile.Update, // PUT or PATCH /profile
})
```

Одиночный ресурс может принадлежать другому ресурсу. Например, у каждого пользователя есть один аватар по адресу `/users/{user}/avatar`:

```go
route.Prefix("/users/{user}").Name("users.").Singleton("avatar", routing.Singleton{
	Show:   avatars.Show, // GET /users/{user}/avatar, named users.avatar.show.
	Update: avatars.Update,
})
```

<a name="resource-middleware"></a>
### Middleware для отдельных действий

Иногда middleware нужен только для некоторых действий ресурса. Каждое действие — обычный маршрут, поэтому часть действий можно зарегистрировать через один маршрутизатор, а остальные — через другой. В этом примере любой вошедший пользователь может просматривать список фотографий и отдельные фотографии. Сохранять, изменять и удалять фотографии могут только пользователи, которые [подтвердили свой адрес электронной почты](verification.md#requiring-a-verified-email):

```go
signedIn := route.Middleware(auth.Authenticate{})

signedIn.Resource("photos", routing.Resource{
	Index: photos.Index,
	Show:  photos.Show,
})

signedIn.Middleware(auth.RequireVerifiedEmail{}).Resource("photos", routing.Resource{
	Store:   photos.Store,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

У каждого маршрута сохраняются стандартные путь и имя (например, `photos.store`). Чтобы для отдельных действий не выполнялся один из middleware группы, зарегистрируйте эти действия через маршрутизатор, который вернул `Without`.

<a name="fallback-routes"></a>
## Fallback-маршруты

Если fallback-маршрут не задан, приложение возвращает страницу с кодом `404` на запросы, которые не соответствуют ни одному маршруту. Метод `Fallback` задаёт маршрут, который будет обрабатывать такие запросы:

```go
route.Fallback(pages.NotFound)
```

В новых приложениях в конце `routes/web.go` есть fallback-маршрут, который возвращает `web.Abort(http.StatusNotFound)`. Для него, как и для остальных маршрутов в `routes/web.go`, выполняется группа middleware `web`, поэтому для неизвестных страниц отображается ваша [страница ошибки](inertia.md#error-pages) Inertia. Fallback-маршрут обрабатывает только пути с префиксом своей группы. Например, fallback-маршрут, зарегистрированный через `route.Prefix("/v2")`, обрабатывает неизвестные пути внутри `/v2`, а fallback-маршрут в конце `routes/web.go` — все остальные. Писать свой fallback-маршрут для API не нужно: на запросы к неизвестным путям внутри `/api` Laravel уже возвращает JSON-ответ с кодом `404`.

Fallback-маршрут обрабатывает запросы `GET` и `HEAD`. На запрос с любым другим методом к неизвестному пути, например при отправке формы на несуществующую страницу, Laravel возвращает `404` без вызова fallback-маршрута и его middleware. Поэтому запрос `POST` к несуществующей странице получает `404` вместо `403`, который вернула бы защита от CSRF. Для путей внутри `/api` этот ответ с кодом `404` тоже приходит в формате JSON.

Прежде чем передать запрос fallback-маршруту, Laravel проверяет, есть ли подходящий файл в каталоге `public` приложения. Если файл есть, Laravel отдаёт его. Например, на запрос к `/robots.txt` Laravel отдаёт `public/robots.txt`.

<a name="form-method-spoofing"></a>
## Подмена метода формы

HTML-формы умеют отправлять только запросы `GET` и `POST`. Чтобы вызвать из формы маршрут для `PUT`, `PATCH` или `DELETE`, добавьте скрытое поле `_method`. Laravel использует значение поля как метод запроса. В представлении это поле можно вывести через `methodField`:

```html
<form action="/photos/7" method="POST">
    {{methodField "DELETE"}}
    {{csrfField}}

    <button>Delete photo</button>
</form>
```

В форме для загрузки файлов поместите поле `_method` перед полями выбора файлов: Laravel ищет его только в начале тела запроса. [Inertia](inertia.md) и другие клиенты на JavaScript отправляют запросы методами `PUT`, `PATCH` и `DELETE` напрямую, поэтому им не нужно поле `_method`.

<a name="accessing-the-current-route"></a>
## Доступ к текущему маршруту

Иногда важно знать, какой маршрут подошёл, и за пределами обработчика — например, в [middleware](middleware.md), который действует только на отдельных страницах. Middleware маршрута, как и обработчик, читает параметры домена и пути через `r.PathValue`. Если параметра у маршрута нет, метод возвращает `""`:

```go
if account := r.PathValue("account"); account != "" {
	slog.InfoContext(r, "Serving an account page", "account", account)
}
```

Метод `r.Route()` возвращает маршрут, которому соответствует запрос. В его полях хранятся имя маршрута, URI, домен, методы и обработчик:

```go
current := r.Route()

current.Name    // "users.show"
current.URI     // "/users/{user}"
current.Handler // "app/handlers/users.Show"
```

Чтобы проверить, соответствует ли имя маршрута одному или нескольким шаблонам, вызовите `r.RouteIs`. Символ `*` в шаблоне означает любой текст:

```go
if r.RouteIs("admin.*") {
	// ...
}
```

[Глобальный middleware](middleware.md#global-middleware) выполняется до маршрутизации, поэтому `r.Route()` возвращает в нём пустой маршрут. Маршрут, которому соответствует запрос, доступен в middleware маршрута и в обработчиках.

<a name="request-limits"></a>
## Лимиты запросов

Если сервер принимает тела запросов любого размера, даже один клиент может исчерпать память сервера или заполнить его диск. Поэтому Laravel ограничивает тело каждого запроса и отвечает кодом `413 Content Too Large`, если запрос превышает лимит:

| Лимит | По умолчанию | Что ограничивает |
| --- | --- | --- |
| `Body` | 2 МиБ | Размер тела запроса в формате JSON или формы. Лимит на суммарный размер ключей JSON равен десятикратному значению `Body` (20 МиБ по умолчанию). |
| `Uploads` | 16 МиБ | Размер тела запроса в формате multipart, включая файлы. |
| `Fields` | 1000 | Число полей в теле запроса в формате JSON, в теле формы или в строке запроса. |
| `Files` | 20 | Число файлов в теле запроса. |

Лимиты по умолчанию подходят большинству маршрутов, но для некоторых, например для загрузки видео, лимит нужен выше. Вызовите `Limits` для этого маршрута, чтобы повысить его лимит. В остальном приложении продолжат действовать значения по умолчанию. Если маршрут сам читает тело запроса потоком, передайте `web.NoLimit`, чтобы снять лимит:

```go
import "go.laravel.com/web"

route.Post("/videos", videos.Store).Limits(web.Limits{Uploads: 512 << 20})
route.Post("/streams", streams.Ingest).Limits(web.Limits{Body: web.NoLimit})
```

Чтобы изменить лимиты для всех маршрутов группы, вызовите `Limits` на маршрутизаторе (`route.Prefix("/imports").Limits(...)`). Если оставить в поле нулевое значение, у маршрута сохранится прежний лимит. Чтобы изменить лимиты числа полей и файлов по умолчанию для всего приложения, задайте `SERVER_MAX_INPUT_VARS` и `SERVER_MAX_FILE_UPLOADS` в файле `.env`.

<a name="timeouts"></a>
## Тайм-ауты

Если обработчик бесконечно ждёт результата медленного запроса к базе данных, соединение остаётся открытым. Если таких соединений наберётся достаточно, другим посетителям не хватит свободных соединений. Поэтому каждому маршруту даётся 30 секунд на ответ. Если маршрут не укладывается в этот срок, посетитель получает ответ `503 Service Unavailable`, а Laravel сообщает об ошибке и указывает, какой маршрут её вызвал.

Некоторым маршрутам нужно больше времени, например для формирования большого отчёта. Чтобы изменить тайм-аут, вызовите `Timeout` для маршрута или группы. Нулевой тайм-аут позволяет маршруту работать столько, сколько ему нужно:

```go
import "time"

route.Post("/reports", reports.Store).Timeout(2 * time.Minute)

exports := route.Prefix("/exports").Timeout(5 * time.Minute)
```

Тайм-аут охватывает работу middleware и обработчика маршрута. Отправка ответа в него не входит, поэтому [потоковый ответ](responses.md#streamed-responses) или скачивание большого файла может продолжаться и после истечения тайм-аута.

> [!WARNING]
> Когда наступает крайний срок, Laravel отвечает посетителю и отменяет [контекст запроса](context.md#when-a-request-ends), но остановить ваш обработчик он не может. Передавайте `r` во все запросы к базе данных и HTTP-вызовы, чтобы они тоже прекратили работу.

<a name="cors"></a>
## CORS

Когда JavaScript из другого источника обращается к приложению, браузер сначала проверяет, разрешено ли это. Например, так происходит, когда одностраничное приложение на `app.example.com` обращается к вашему API. В Laravel на запросы кросс-доменного обмена ресурсами (cross-origin resource sharing, CORS) отвечает middleware `HandleCORS`. По умолчанию запросы из любого источника разрешены только к путям с префиксом `/api`.

Чтобы изменить список источников, которым разрешён доступ к приложению, замените middleware в опции `Middleware` в `bootstrap/app.go`. В этом примере разрешён только источник `https://app.example.com`. Его запросы могут содержать cookie, а браузеры могут запоминать ответ на час:

```go
import (
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.HandleCORS{
		Paths:            []string{"api/*"},
		AllowedOrigins:   []string{"https://app.example.com"},
		AllowCredentials: true,
		MaxAge:           time.Hour,
	})
},
```

Настройки `HandleCORS`:

| Поле | Что разрешает | Если не задано |
| --- | --- | --- |
| `Paths` | Пути, доступные из других источников, где `*` означает любой текст | `api/*` |
| `AllowedOrigins` | Источники, которые могут обращаться к приложению, например `https://*.example.com` | Любой источник, если не задано `AllowedOriginPatterns` |
| `AllowedOriginPatterns` | Регулярные выражения для других источников, которые могут обращаться к приложению | Нет выражений |
| `AllowedMethods` | Методы, которые можно использовать в запросах из других источников | Все методы |
| `AllowedHeaders` | Заголовки, которые можно отправлять в запросах из других источников | Все заголовки |
| `ExposedHeaders` | Заголовки ответа, которые может читать JavaScript из этих источников | Нет доступных заголовков |
| `MaxAge` | Сколько времени браузер может хранить ответ на предварительный запрос | Значение по умолчанию в браузере |
| `AllowCredentials` | Могут ли запросы содержать cookie посетителя | `false` |

Если шаблон для разрешённых источников нельзя выразить через `*`, например когда для каждого pull request выполняется deploy превью-окружения с адресом вроде `https://pr-42.preview.example.com`, задайте регулярное выражение в `AllowedOriginPatterns`. Laravel разрешает источник, если выражение совпадает с любой частью его адреса. Чтобы проверять адрес целиком, поставьте `^` в начале выражения и `$` в конце:

```go
m.Replace(middleware.HandleCORS{
	AllowedOrigins: []string{"https://app.example.com"},
	AllowedOriginPatterns: []*regexp.Regexp{
		regexp.MustCompile(`^https://pr-\d+\.preview\.example\.com$`),
	},
})
```

Если вы включаете `AllowCredentials`, перечислите доверенные источники в `AllowedOrigins` или `AllowedOriginPatterns`. Иначе любой сайт сможет обращаться к вашему приложению от имени вошедшего посетителя.

<a name="the-health-route"></a>
## Маршрут health check

Балансировщики нагрузки, контейнерные платформы и системы мониторинга доступности проверяют, работает ли приложение, прежде чем отправить ему трафик. В новых приложениях на эти проверки отвечает маршрут `/up`, заданный опцией `Health` в `bootstrap/app.go`:

```go
Routes: laravel.Routes{
	Web:    routes.Web,
	Health: "/up",
},
```

Маршрут health check отвечает на запросы `GET` кодом `200` до запуска любого middleware. Поэтому проверка работает на любом хосте и не требует сессии. Чтобы отключить этот маршрут, оставьте `Health` пустым.
