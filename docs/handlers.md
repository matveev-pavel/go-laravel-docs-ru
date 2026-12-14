# Обработчики

- [Введение](#introduction)
- [Создание обработчиков](#writing-handlers)
    - [Простые обработчики](#basic-handlers)
    - [Обработчики и маршруты](#handlers-and-routes)
- [Чтение запроса](#reading-the-request)
- [Обработчики с зависимостями](#handlers-with-dependencies)
- [Стандартные обработчики](#standard-handlers)

<a name="introduction"></a>
## Введение

Код обработки запросов можно вынести из анонимных функций в файлах маршрутов в отдельные обработчики. Обработчик — это функция, которая принимает запрос и возвращает ответ. Связанные обработчики объединяют в пакет. Например, в пакете `posts` могут быть обработчики, которые выводят список постов блога, показывают отдельный пост и создают новый. Приложение хранит такие пакеты в каталоге `handlers`.

<a name="writing-handlers"></a>
## Создание обработчиков

<a name="basic-handlers"></a>
### Простые обработчики

Обработчик читает нужные ему данные из [запроса](requests.md) и возвращает [ответ](responses.md). Возьмём пакет `posts` из файла `handlers/posts/posts.go`. В нём обработчик `Index` выводит список всех постов, `Show` показывает один пост, а `Store` создаёт пост по данным отправленной формы:

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *NewPost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Index", inertia.Props{"posts": posts})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[NewPost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

Каждый обработчик читает из запроса только то, что ему нужно:

- `Show` находит [пост, указанный в пути маршрута](models.md#finding-a-model-from-a-route) (например, пост с ID 42 для `/posts/42`). Если в маршруте указан параметр `{article}` вместо `{post}`, передайте его имя явно: `model.FromRoute[models.Post](r, "article")`. Если поста с таким ID нет, `web.Fail` отвечает страницей с кодом `404`.
- `Store` [валидирует](validation.md) данные формы и записывает их в структуру `NewPost`. Если данные некорректны, `web.Fail` возвращает пользователя к форме с сообщениями об ошибках. Если данные корректны, `Store` создаёт пост и перенаправляет пользователя на его страницу.

Когда обработчик получает ошибку, например при неудачном запросе к базе данных, он возвращает `web.Fail(err)`. Laravel [преобразует](errors.md) ошибку в ответ, например в страницу ошибки. Если ошибка серверная, Laravel также сообщает о ней. Если обработчику нужно вернуть определённый код состояния, например `403` для пользователя, у которого нет права просматривать пост, он возвращает `web.Abort(http.StatusForbidden)`. Подробнее см. раздел [«Ошибки HTTP»](errors.md#http-errors) руководства по обработке ошибок.

<a name="handlers-and-routes"></a>
### Обработчики и маршруты

Привяжите готовый обработчик к маршруту в файле вроде `routes/web.go`. Когда путь запроса соответствует пути маршрута, Laravel читает тело запроса и вызывает обработчик:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts", posts.Index).Name("posts.index")
	route.Get("/posts/{post}", posts.Show).Name("posts.show")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

Имя маршрута позволяет ссылаться на него из других частей приложения без повторения пути. Например, `urls.Route(r, "posts.show", &post)` возвращает URL поста (`http://example.com/posts/42`).

У маршрута `posts.show` только один параметр, поэтому его имя можно опустить. Чтобы указать его явно, вызовите `urls.Route(r, "posts.show", "post", &post)` или `web.RedirectRoute("posts.show", "post", &post)`.

Если у маршрута несколько параметров, Laravel может сопоставить каждую модель с нужным параметром по имени. Например, чтобы получить URL для `/users/{user}/posts/{post}`, вызовите `urls.Route(r, "users.posts.show", &user, &post)`. Как явно указать имена нескольких параметров, описано в разделе об [именованных маршрутах](routing.md#named-routes) в руководстве по маршрутизации.

Некоторые обработчики должны запускаться только для определённых пользователей. Например, создавать посты могут только вошедшие пользователи. Чтобы проверить запрос перед вызовом обработчика, назначьте его маршруту [middleware](middleware.md#assigning-middleware-to-routes). Например, `auth.Authenticate` перенаправляет гостей на страницу входа:

```go
import "go.laravel.com/auth"

route.Post("/posts", posts.Store).Name("posts.store").Middleware(auth.Authenticate{})
```

Во многих пакетах используется один и тот же набор обработчиков: `Index`, `Create`, `Store`, `Show`, `Edit`, `Update` и `Destroy`. Они выводят список моделей, создают, показывают, изменяют и удаляют модели. Вместо отдельного маршрута для каждого из них можно зарегистрировать все сразу с помощью `route.Resource`. Подробнее см. раздел о [ресурсных маршрутах](routing.md#resource-routes) в руководстве по маршрутизации.

<a name="reading-the-request"></a>
## Чтение запроса

У всех обработчиков одна сигнатура: `func(r *web.Request) *web.Response`. Нужные данные они читают из `r`. В запрос встроен стандартный тип Go `*http.Request`, поэтому вам доступны знакомые `r.Header`, `r.URL` и `r.PathValue`. Запрос также служит [контекстом](context.md), поэтому передавайте `r` в операции, которые могут ждать результата, например в запрос к базе данных. Тогда запрос к базе данных прервётся [при завершении HTTP-запроса](context.md#when-a-request-ends), например если посетитель закроет страницу.

В обработчиках чаще всего используют следующие вызовы:

| Вызов | Что возвращает |
| --- | --- |
| `model.FromRoute[models.Post](r)` | Модель, указанную в [параметре маршрута](models.md#finding-a-model-from-a-route), либо ошибку, которая приводит к ответу с кодом `404`. |
| `r.User[models.User]()` | [Вошедшего пользователя](authentication.md#retrieving-the-logged-in-user) или nil для гостя. |
| `r.Validate[NewPost]()` | Данные из тела запроса в виде вашей структуры после [валидации](validation.md). |
| `r.Query[PostFilters]()` | Данные из [строки запроса](requests.md#query-string-input) в виде вашей структуры. |
| `r.PathValue("post")` | Значение [параметра маршрута](routing.md#route-parameters) в виде строки. |
| `r.Session()` | [Сессию](session.md) запроса для маршрутов из группы `web`. |
| `services.From(r)` | [Сервисы](#handlers-with-dependencies) вашего приложения. |

Laravel читает тело запроса до вызова обработчика. Если тело имеет неверный формат или слишком велико, запрос отклоняется ещё до выполнения вашего кода. Затем обработчик может получать пользователя, модель, указанную в маршруте, и входные данные в любом порядке и сколько угодно раз. Например, этот обработчик привязан к маршруту с `auth.Authenticate`. Он обновляет профиль вошедшего пользователя по данным формы, прошедшим валидацию, и перенаправляет пользователя на страницу, с которой тот пришёл:

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name string `json:"name"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
	)
}

func Update(r *web.Request) *web.Response {
	user := r.User[models.User]()

	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Update(r, user, db.Values{"name": form.Name}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Поскольку в запрос встроен `*http.Request`, у него можно вызывать стандартные методы, например `r.FormValue`. Для чтения входных данных лучше использовать `r.Validate` и методы, перечисленные выше, чем вызывать `r.FormValue` или самостоятельно разбирать `r.Body`. Стандартные методы возвращают пустое значение или ошибку, которую обработчик должен сам преобразовать в ответ, поэтому пользователь, который ввёл некорректные данные, так и не узнает, что пошло не так. При вызове `r.Validate` ошибки возвращаются в форму после перенаправления, а клиент, работающий с JSON, получает их в виде JSON.

<a name="handlers-with-dependencies"></a>
## Обработчики с зависимостями

Многим обработчикам нужны зависимости, которые живут дольше отдельного запроса, например клиент платёжного провайдера или поисковый индекс. Это [сервисы](services.md) вашего приложения. Laravel создаёт их при запуске приложения на основе [ваших настроек](configuration.md#your-own-settings). Обработчик получает к ним доступ через `services.From(r)`. Например, этот обработчик выводит список счетов пользователя, полученный от вашего биллингового сервиса:

```go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Index(r *web.Request) *web.Response {
	invoices, err := services.From(r).Billing.Invoices(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(invoices)
}
```

В middleware тоже вызывают `services.From(r)`, передавая туда полученный запрос. Функции, вызываемые из обработчиков, принимают `ctx context.Context` и вызывают `services.From(ctx)`. Поэтому они работают и при вызове из job или команды. За сервисами пакета обращайтесь к самому пакету (например, через `inspire.From(r)`). Подробнее см. раздел о [сервисах](packages.md#services) в руководстве по пакетам.

В тесте один из сервисов можно заменить на fake, например на клиент биллингового сервиса, который никогда не списывает деньги с карты. У каждого приложения, которое создаётся в тестах, свои сервисы, поэтому возвращать исходный сервис после теста не нужно. Как это сделать, описано в разделе о [замене зависимостей](testing.md#replacing-dependencies) руководства по тестированию.

Значение, которое относится только к одному запросу (например, вошедший пользователь), не является сервисом. Его хранит контекст запроса. Если вы хотите, чтобы middleware добавлял в контекст своё значение, например команду, указанную в поддомене, см. раздел о [добавлении собственных значений](context.md#adding-values-of-your-own) в руководстве по контексту.

<a name="standard-handlers"></a>
## Стандартные обработчики

Значительная часть экосистемы Go рассчитана на `net/http`. Многие библиотеки предоставляют `http.Handler`, например endpoint метрик Prometheus или обратный прокси. Чтобы подключить такой обработчик к приложению, используйте `route.Handle`. Тогда он будет отвечать на запросы с любым HTTP-методом по указанному пути:

```go
import (
	"github.com/prometheus/client_golang/prometheus/promhttp"

	"go.laravel.com/config"
	"go.laravel.com/routing"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Handle("/metrics", promhttp.Handler())
}
```

Middleware маршрута выполняются и для стандартного обработчика, поэтому его можно защитить с помощью `auth.Authenticate`. Laravel оставляет тело запроса непрочитанным, и стандартный обработчик может прочитать его сам.

Чтобы подключить стандартный обработчик только для одного HTTP-метода, укажите метод в начале шаблона, как в `http.ServeMux`. Например, библиотека платёжного провайдера может предоставлять обработчик `webhook` для своих запросов `POST`:

```go
route.Handle("POST /webhooks/stripe", webhook)
```

Для стандартного обработчика используйте `route.Handle` вместо `route.Post`. Маршрут с `route.Post` читает тело запроса с данными формы до вызова обработчика. О том, как использовать стандартный middleware, см. раздел о [стандартных middleware](middleware.md#standard-middleware) в руководстве по middleware.

Ваше приложение само реализует `http.Handler`. Поэтому значение, которое возвращает `laravel.New`, можно передать собственному `http.Server`. Приложение также можно подключить внутри более крупной программы.
