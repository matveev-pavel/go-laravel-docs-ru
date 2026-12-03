# Представления

- [Введение](#introduction)
- [Создание и рендеринг представлений](#creating-and-rendering-views)
    - [Представления во вложенных каталогах](#nested-view-directories)
    - [Проверка наличия представления](#determining-if-a-view-exists)
    - [Рендеринг представления в строку](#rendering-a-view-to-a-string)
- [Передача данных в представления](#passing-data-to-views)
    - [Общие данные для всех представлений](#sharing-data-with-all-views)
    - [Передача HTML-разметки](#passing-markup)
- [Рендеринг фрагментов](#rendering-fragments)
- [Перезагрузка и deploy представлений](#reloading-and-deploying-views)
- [Представления из пакетов](#views-from-packages)
- [Тестирование представлений](#testing-views)

<a name="introduction"></a>
## Введение

Возвращать из обработчиков маршрутов целые HTML-документы в виде строк непрактично. Представления позволяют вынести HTML в отдельные файлы в `resources/views`, чтобы в обработчиках можно было сосредоточиться на загрузке данных для страницы.

Представления Laravel — это [шаблоны](templates.md) на основе пакета Go [`html/template`](https://pkg.go.dev/html/template). Он экранирует каждое значение с учётом того, где оно подставляется: в тексте HTML, в атрибуте или в URL. Например, простое представление с приветствием в `resources/views/greeting.html` выглядит так:

```html
<!-- resources/views/greeting.html -->

<html>
    <body>
        <h1>Hello, {{.}}</h1>
    </body>
</html>
```

В новых приложениях Laravel основную часть интерфейса создают с помощью [Inertia](inertia.md) и React. Эта связка лучше всего подходит для интерактивных веб-приложений. Представления пригодятся, когда нужны HTML-страницы с серверным рендерингом (в том числе с такими инструментами, как [htmx](https://htmx.org)), а также для [корневого представления](inertia.md#the-root-view) Inertia и HTML-[писем](mail.md).

> [!NOTE]
> Синтаксис шаблонов, в том числе циклы, макеты и helper, описан в [руководстве по шаблонам](templates.md).

<a name="creating-and-rendering-views"></a>
## Создание и рендеринг представлений

Чтобы создать представление, поместите файл с расширением `.html` в `resources/views` и верните представление из обработчика через `web.View`:

```go
package greetings

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	return web.View("greeting", "James")
}
```

Первый аргумент — имя представления (путь внутри `resources/views` без расширения `.html`). Второй аргумент — данные, доступные в представлении как `.`. Если представлению не нужны данные, передайте `nil`: `web.View("about", nil)`.

Laravel рендерит представление сразу после того, как обработчик возвращает результат. Если представление отсутствует или обращается к полю, которого нет в переданных данных, Laravel отвечает ошибкой `500`. В [режиме отладки](errors.md#debug-mode) на странице ошибки указаны имя представления и строка, в которой возникла ошибка.

Если статической странице не нужны логика обработчика и собственные данные, зарегистрируйте её прямо в `routes/web.go` с помощью [`route.View("/about", "about", nil)`](routing.md#view-and-inertia-routes).

<a name="nested-view-directories"></a>
### Представления во вложенных каталогах

Представления можно организовать по подкаталогам внутри `resources/views`. При обращении к вложенному представлению разделяйте части его имени точками. Например, чтобы отрендерить `resources/views/admin/profile.html`, укажите `admin.profile`:

```go
return web.View("admin.profile", user)
```

Чтобы включить вложенное представление в другое, используйте ту же запись через точку (`{{template "admin.sidebar" .}}`). Точки разделяют каталоги, поэтому не ставьте их в именах файлов.

<a name="determining-if-a-view-exists"></a>
### Проверка наличия представления

Иногда для одних записей у страницы есть отдельные представления, а для остальных используется общее. Например, на странице тарифов у нескольких тарифов может быть свой макет. Чтобы до рендеринга проверить, существует ли представление, вызовите `view.Exists` с запросом и именем представления. Функция проверяет и представления приложения, и те, что зарегистрированы [пакетами](#views-from-packages):

```go
name := "plans." + plan.Slug
if !view.Exists(r, name) {
	name = "plans.default"
}

return web.View(name, plan)
```

<a name="rendering-a-view-to-a-string"></a>
### Рендеринг представления в строку

Иногда нужен HTML представления, например чтобы сохранить сформированный отчёт в [файловом хранилище](filesystem.md). Чтобы получить этот HTML без HTTP-ответа, передайте в `view.Render` запрос, имя представления и его данные. Функция вернёт HTML в виде байтов:

```go
package reports

import (
	"go.laravel.com/storage"
	"go.laravel.com/view"
	"go.laravel.com/web"
)

type Summary struct {
	Month  string
	Orders int
}

func Store(r *web.Request) *web.Response {
	html, err := view.Render(r, "reports.summary", Summary{Month: "October", Orders: 42})
	if err != nil {
		return web.Fail(err)
	}

	if err := storage.From(r).Put(r, "reports/october.html", html); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/reports")
}
```

При вызове из [job](queues.md) или [команды](console.md) передайте полученный контекст `ctx` вместо `r`. Даже без запроса представление может строить ссылки через `route` и читать конфигурацию через `config`. Вызов любого helper, которому нужен запрос (`csrfField`, `auth` или `head`), приведёт к ошибке рендеринга.

> [!WARNING]
> Макет сайта обычно вызывает `head`, поэтому представление, которое наследует этот макет, не отрендерится из job или команды. Сделайте для него небольшой отдельный макет без вызовов helper, которым нужен запрос.

<a name="passing-data-to-views"></a>
## Передача данных в представления

Представление получает от обработчика одно значение. На большинстве страниц несколько элементов, например заголовок и список пользователей. Передайте структуру: представление сможет обращаться к каждому её полю по имени. Обработчик в примере загружает пользователей и передаёт их в представление вместе с заголовком. Представление ниже перебирает `.Users` в цикле и выводит `{{.Title}}`:

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type IndexPage struct {
	Title string
	Users []models.User
}

func Index(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().OrderBy("name").Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.View("users.index", IndexPage{Title: "Users", Users: users})
}
```

```html
<!-- resources/views/users/index.html -->

<h1>{{.Title}}</h1>

<ul>
    {{range .Users}}
        <li>{{.Name}}</li>
    {{end}}
</ul>
```

Представлению доступны только экспортируемые поля и методы. Их имена должны начинаться с заглавной буквы. Структура особенно полезна, когда несколько обработчиков рендерят одно представление: компилятор проверяет, что каждый обработчик передаёт нужные поля. Можно передать и `map[string]any`, но при опечатке в ключе представление ничего не выведет на этом месте и ошибки не будет.

<a name="sharing-data-with-all-views"></a>
### Общие данные для всех представлений

Если всем представлениям приложения нужно одно и то же значение, например адрес электронной почты службы поддержки, читайте его из [конфигурации](configuration.md) через helper `config`. Передавать это значение из каждого обработчика не нужно:

```html
<a href="mailto:{{config.Mail.FromAddress}}">Contact support</a>
```

Если в конфигурации нет нужного значения, добавьте в опцию `ViewFuncs` в `bootstrap/app.go` функцию, которая его возвращает. Как это сделать, описано в разделе [о собственных функциях](templates.md#functions-of-your-own) руководства по шаблонам.

Для данных, которые меняются от запроса к запросу, например команды, в которой работает пользователь, вызывайте `view.Share` внутри [middleware](middleware.md). `view.Share` возвращает копию запроса с добавленным значением. Передайте эту копию в `next`. Значение получат только представления, которые рендерятся при обработке этого запроса:

```go
package teams

import (
	"go.laravel.com/model"
	"go.laravel.com/view"
	"go.laravel.com/web"

	"app/models"
)

func ShareCurrent(r *web.Request, next web.Next) *web.Response {
	id, ok := r.Session().Value[int64]("team_id")
	if !ok {
		return next(r)
	}

	team, err := model.Find[models.Team](r, id)
	if err != nil {
		return web.Fail(err)
	}

	return next(view.Share(r, "team", team))
}
```

Добавьте `ShareCurrent` в группу middleware `web` в `bootstrap/app.go` с помощью `m.Web.Append(web.MiddlewareFunc(teams.ShareCurrent))`. После этого любое представление, отрендеренное при обработке запроса, включая макет, может получить данные команды через `shared`. Если при обработке запроса под указанным именем ничего не передали, эта функция ничего не вернёт:

```html
{{with shared "team"}}<span>{{.Name}}</span>{{end}}
```

Если два middleware передают значение под одним именем, представления получат значение от того middleware, который ближе к обработчику. Вошедшего пользователя передавать не нужно: `{{user}}` возвращает его в любом представлении, а для гостя ничего не возвращает.

<a name="passing-markup"></a>
### Передача HTML-разметки

Представления экранируют все строки при выводе, поэтому HTML, сформированный в обработчике, отобразится как обычный текст. Чтобы вывести доверенную HTML-разметку, например текст поста после преобразования из Markdown, передайте её в представление как `template.HTML`. Здесь `renderMarkdown` — ваша функция, которая преобразует Markdown с помощью выбранной вами библиотеки:

```go
package posts

import (
	"html/template"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type ShowPage struct {
	Post models.Post
	Body template.HTML
}

func Show(r *web.Request) *web.Response {
	post, err := model.Find[models.Post](r, r.PathValue("post"))
	if err != nil {
		return web.Fail(err)
	}

	return web.View("posts.show", ShowPage{Post: post, Body: template.HTML(renderMarkdown(post.Body))})
}
```

Тогда представление выведет `{{.Body}}` как разметку.

> [!WARNING]
> Никогда не преобразуйте недоверенные пользовательские данные в `template.HTML` без предварительного экранирования или очистки. HTML без экранирования выводится как есть, что может привести к атакам с межсайтовым скриптингом (XSS).

<a name="rendering-fragments"></a>
## Рендеринг фрагментов

Иногда в ответ на запрос нужна только часть страницы. Например, [htmx](https://htmx.org) может заменить форму на странице после отправки. Отрендерите один именованный блок существующего представления, чтобы не дублировать разметку в другом представлении. В примере форма определена как блок `form`:

```html
<!-- resources/views/posts/create.html -->

{{template "layout" .}}

{{define "content"}}{{template "form" .}}{{end}}

{{define "form"}}
<form method="POST" action="/posts" hx-post="/posts" hx-swap="outerHTML">
    {{csrfField}}
    <input name="title" value="{{old "title" .}}">
    {{with error "title"}}<p class="error">{{.}}</p>{{end}}
</form>
{{end}}
```

Вызовите `Fragment` у ответа, чтобы отрендерить только блок `form`, без макета и остальной части страницы:

```go
return web.View("posts.create", "").Fragment("form")
```

Если один обработчик отвечает и за полную загрузку страницы, и за частичное обновление, вызывайте `Fragment` только для запросов фрагмента страницы. htmx отправляет заголовок `HX-Request` с каждым своим запросом:

```go
res := web.View("posts.create", "")
if r.Header.Get("HX-Request") != "" {
	res = res.Fragment("form")
}

return res
```

Теперь при обычном переходе на `/posts/create` отрендерится вся страница, а htmx получит только блок `form`.

Если форма, которую htmx заменяет на странице, не прошла [валидацию](validation.md), верните форму с ошибками без перенаправления. Перехватите ошибку валидации с помощью `errors.AsType` и передайте её в представление через `WithErrors`. Тогда helper `error` и `errors` в представлении смогут показать ошибку:

```go
package posts

import (
	"errors"
	"net/http"

	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type StorePost struct {
	Title string `json:"title"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Title, rule.Required, rule.Max(255)))
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		invalid, ok := errors.AsType[*web.InputError](err)
		if !ok {
			return web.Fail(err)
		}

		return web.View("posts.create", form.Title).
			Fragment("form").
			WithErrors(invalid).
			WithStatus(http.StatusUnprocessableEntity)
	}

	// Store the post...

	return web.Redirect("/posts")
}
```

Поскольку обработчик не возвращает перенаправление, Laravel не сохраняет введённые данные для следующего запроса. Передайте их в представление сами, как обработчик в примере передаёт `form.Title`. Представление передаст это значение в `old` как значение по умолчанию. По умолчанию htmx не подставляет содержимое ответа с кодом `422`. Чтобы htmx подставлял его, [настройте обработку ответа](https://htmx.org/docs/#response-handling).

<a name="reloading-and-deploying-views"></a>
## Перезагрузка и deploy представлений

В [режиме отладки](configuration.md#debug-mode) Laravel читает представления с диска из `resources/views`. При изменении представления Laravel перечитывает его, поэтому правки видны без перезапуска приложения. Пока работает `npm run dev`, сохранение представления также перезагружает страницу в браузере.

Вне режима отладки Laravel использует представления, встроенные при компиляции в исполняемый файл приложения. Новые приложения встраивают каталог `resources/views` в `resources/resources.go` и передают его Laravel через опцию `Views` в `bootstrap/app.go`, поэтому копия `resources/views` на серверах не нужна. При запуске приложения Laravel разбирает каждое представление. Если в каком-либо из них есть синтаксическая ошибка, приложение остановится, а в сообщении об ошибке будет указано имя файла.

<a name="views-from-packages"></a>
## Представления из пакетов

[Пакет](packages.md), который предоставляет страницы или письма, встраивает свои представления в модуль и регистрирует их в пространстве имён через `app.Views` в методе `Register`:

```go
//go:embed views
var views embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(views, "views")
	if err != nil {
		return err
	}
	app.Views("inspire", files)

	return nil
}
```

К представлениям пакета обращаются с префиксом `namespace::`. Например, `inspire::quote` указывает на `views/quote.html` в пакете. Собственные [почтовые компоненты](mail.md#mail-components) Laravel находятся в пространстве имён `mail`.

Чтобы переопределить представление пакета в приложении, поместите свой вариант в `resources/views/vendor/inspire/quote.html`. Laravel проверяет этот путь прежде, чем взять файл из пакета. Чтобы взять за основу файл из пакета, выполните `vendor:publish`, указав пространство имён и имя представления, а затем отредактируйте созданный командой файл:

```shell
laravel vendor:publish inspire quote
```

<a name="testing-views"></a>
## Тестирование представлений

В [HTTP-тестах](testing.md) можно проверить, какое представление отрендерилось в ответе и какие данные в него переданы:

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTheUsersPageListsUsers(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get("/users").
		AssertOK().
		AssertViewIs("users.index").
		AssertViewHas("Users.0.Name", "Taylor").
		AssertViewWhere("Users", func(users []models.User) bool { return len(users) == 1 })
}
```

Методы `AssertViewHas`, `AssertViewMissing`, `AssertViewPresent` и `AssertViewWhere` принимают путь из полей структуры, ключей map и индексов списка, разделённых точками. Они проверяют данные, переданные непосредственно в `web.View`. [Общие данные](#sharing-data-with-all-views), которые передаёт middleware, в эту проверку не входят. Чтобы проверить полученный HTML, используйте `AssertSee`. Этот метод находит текст независимо от того, экранировало ли его представление. Например, `AssertSee("Tom & Jerry")` находит `Tom &amp; Jerry`.

Чтобы проверить всю страницу сразу, передайте в `AssertRenders` имя представления и ожидаемые данные. Laravel рендерит это представление с запросом и сессией из ответа, затем сравнивает HTML и показывает различия:

```go
client.Get("/greeting").AssertOK().AssertRenders("greeting", "James")
```
