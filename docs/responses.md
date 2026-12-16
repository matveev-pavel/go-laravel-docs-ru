# Ответы

- [Введение](#introduction)
- [Создание ответов](#creating-responses)
    - [Текст и JSON](#text-and-json)
    - [HTML](#html)
    - [Inertia](#inertia)
    - [Создание ресурса и ответ без тела](#created-and-no-content)
    - [Коды состояния и заголовки](#status-codes-and-headers)
    - [Cookie](#cookies)
- [Перенаправления](#redirects)
    - [Перенаправление на маршрут](#redirecting-to-routes)
    - [Перенаправление с временными данными сессии](#redirecting-with-flashed-session-data)
    - [Перенаправление на исходную страницу](#redirecting-to-the-intended-page)
    - [Коды состояния при перенаправлении](#redirect-status-codes)
- [Файлы](#files)
    - [Скачивание файлов](#file-downloads)
    - [Ответы с файлом](#file-responses)
    - [Скачивание сгенерированных данных](#downloads-of-generated-content)
- [Потоковые ответы](#streamed-responses)
    - [Потоковые ответы в формате JSON](#streamed-json-responses)
    - [Потоки событий](#event-streams)
- [Собственные ответы](#responses-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Каждый маршрут и обработчик в вашем приложении возвращает HTTP-ответ, который получит браузер пользователя или клиент API. В Laravel каждый [обработчик](handlers.md) возвращает `*web.Response`. В пакете `web` есть функция для каждого вида ответа, например `web.JSON`, `web.View` и `web.Redirect`.

Обработчик может вернуть обычный текст, JSON, готовое представление, перенаправление, файл для скачивания или поток данных в реальном времени. Laravel сам формирует код состояния, заголовки и тело ответа. Ответ, полученный от любой из этих функций, можно изменить перед возвратом, например задать код состояния или добавить заголовок.

<a name="creating-responses"></a>
## Создание ответов

<a name="text-and-json"></a>
### Текст и JSON

Самый простой ответ — обычный текст. Чтобы вернуть его, используйте `web.Text`:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", func(r *web.Request) *web.Response {
		return web.Text("Hello World")
	})
}
```

Если вы пишете API или возвращаете структурированные данные, передайте любое значение в `web.JSON`. Laravel кодирует его в JSON и задаёт заголовку `Content-Type` значение `application/json`. Структуры кодируются с учётом тегов `json`:

```go
package health

import "go.laravel.com/web"

type Health struct {
	Status  string `json:"status"`
	Version string `json:"version"`
}

func Show(r *web.Request) *web.Response {
	return web.JSON(Health{Status: "ok", Version: "1.0.0"})
}
```

Для небольшого payload, ради которого нет смысла объявлять структуру, можно передать map:

```go
return web.JSON(map[string]any{"status": "ok", "version": "1.0.0"})
```

[Модели](models.md) — это структуры с тегами `json`, поэтому можно вернуть и одну модель, и slice моделей:

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(users)
}
```

Поля с тегом `json:"-"` не попадают в JSON. В модели `User` вашего приложения этот тег стоит у полей `Password` и `RememberToken`, поэтому их нет в ответах в формате JSON.

<a name="html"></a>
### HTML

Чтобы сформировать HTML-страницу на сервере, верните [представление](views.md) через `web.View`. Передайте имя представления и данные для него:

```go
package pages

import "go.laravel.com/web"

func About(r *web.Request) *web.Response {
	return web.View("about", map[string]any{"Company": "Laravel"})
}
```

Иногда у вас уже есть HTML, которому можно доверять. Например, на этапе сборки из Markdown создаётся страница с условиями использования. Передайте этот HTML в `web.HTML`, чтобы отправить его как HTML-страницу. `web.HTML` отправляет строку как есть, без экранирования, поэтому никогда не передавайте в неё данные от пользователей. В этом примере сгенерированный файл `terms.html` лежит рядом с файлом обработчика, а `//go:embed` встраивает его в приложение:

```go
package legal

import (
	_ "embed"

	"go.laravel.com/web"
)

//go:embed terms.html
var terms string

func Terms(r *web.Request) *web.Response {
	return web.HTML(terms)
}
```

<a name="inertia"></a>
### Inertia

Если вы хотите написать фронтенд на React, Vue или Svelte и обойтись без разработки и поддержки отдельного API, верните ответ [Inertia](inertia.md) вместо представления, сформированного на сервере. Передайте имя компонента страницы на фронтенде и его props в `inertia.Render`:

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

О том, как формировать страницы Inertia, передавать общие данные и обрабатывать формы на фронтенде, читайте в [руководстве по Inertia](inertia.md).

<a name="created-and-no-content"></a>
### Создание ресурса и ответ без тела

В JSON API после создания ресурса обычно возвращают `201 Created`, а после удаления — `204 No Content`. В Laravel функция `web.Created` кодирует значение в JSON и возвращает ответ с кодом `201`, а `web.NoContent` отправляет пустой ответ с кодом `204`.

В этом пакете обработчиков `posts` тип `StorePost` описывает [входные данные поста после валидации](validation.md#defining-the-input). Обработчик `Store` создаёт пост для вошедшего пользователя, а `Destroy` удаляет пост, указанный в маршруте:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: &form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.Created(post)
}

func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Delete(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

Чтобы сообщить клиенту, где находится новый пост, добавьте заголовок `Location` с URL поста. Функция [`urls.Route`](urls.md#models-and-your-own-types) строит URL по имени маршрута и самому посту:

```go
link, err := urls.Route(r, "posts.show", &post)
if err != nil {
	return web.Fail(err)
}

return web.Created(post).WithHeader("Location", link)
```

<a name="status-codes-and-headers"></a>
### Коды состояния и заголовки

Иногда обработчику нужен код состояния, отличный от `200 OK`. Например, после отправки фонового экспорта в queue можно вернуть `202 Accepted`. Чтобы задать код состояния, вызовите `WithStatus` на любом ответе:

```go
package exports

import (
	"net/http"

	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	// Queue the export...

	return web.Text("Your export is being prepared.").WithStatus(http.StatusAccepted)
}
```

Чтобы добавить заголовки к ответу, вызовите `WithHeader` по одному разу для каждого заголовка. Новый заголовок заменяет существующий с тем же именем, даже если тот был задан по умолчанию, как `Content-Type` у представления:

```go
func Feed(r *web.Request) *web.Response {
	return web.View("feed", nil).WithHeader("Content-Type", "application/rss+xml")
}

func Report(r *web.Request) *web.Response {
	return web.View("reports.show", nil).
		WithHeader("Cache-Control", "no-store").
		WithHeader("X-Frame-Options", "DENY")
}
```

Чтобы добавить к заголовку второе значение, сохранив первое, используйте поле `Header` ответа. У него стандартный тип `http.Header` (например, можно вызвать `res.Header.Add("Link", next)`). Чтобы задать заголовки управления cache для всего маршрута, используйте [middleware `CacheHeaders`](middleware.md#cache-headers).

Поскольку у всех ответов тип `*web.Response`, разные ветви обработчика могут возвращать ответы разных видов. Например, этот обработчик возвращает JSON клиенту API, а браузеру — представление:

```go
func Show(r *web.Request) *web.Response {
	report := map[string]any{"title": "Q3 Sales", "total": 1200}

	if r.ExpectsJSON() {
		return web.JSON(report)
	}

	return web.View("reports.show", report)
}
```

Чтобы вернуть ответ с кодом ошибки, используйте `web.Abort` с кодом состояния или `web.Fail` с ошибкой. Laravel превращает [ошибку](errors.md) в страницу для браузера или в JSON для клиента API и отправляет вместе с ответом все добавленные к нему заголовки и cookie:

```go
return web.Abort(http.StatusServiceUnavailable).WithHeader("Retry-After", "60")
```

<a name="cookies"></a>
### Cookie

Иногда обработчику нужно сохранить в браузере пользователя небольшое значение, например его цветовую тему. Метод `WithCookie` добавляет cookie к любому исходящему ответу, а `WithoutCookie` удаляет cookie из браузера. Для создания cookie служит пакет `cookie`, а функция `cookie.Forever` создаёт cookie, которое браузер хранит максимально допустимое время:

```go
package settings

import (
	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func UpdateTheme(r *web.Request) *web.Response {
	return web.Back().WithCookie(cookie.Forever("theme", "dark"))
}

func ForgetTheme(r *web.Request) *web.Response {
	return web.Back().WithoutCookie("theme")
}
```

О времени жизни cookie, их атрибутах и о том, как Laravel их шифрует, читайте в [руководстве по cookie](cookies.md).

<a name="redirects"></a>
## Перенаправления

После сохранения формы или завершения действия пользователя обычно перенаправляют на другую страницу, не формируя её в текущем ответе. Чтобы перенаправить его на заданный путь или полный URL, например на страницу оплаты платёжного сервиса, верните `web.Redirect`. Чтобы отправить пользователя обратно на страницу, с которой он пришёл, верните `web.Back`:

```go
func Dashboard(r *web.Request) *web.Response {
	return web.Redirect("/home/dashboard")
}

func Update(r *web.Request) *web.Response {
	// Save the user's settings...

	return web.Back()
}
```

Если отправленная форма не прошла валидацию, перенаправлять пользователя вручную не нужно. Когда вы передаёте ошибку валидации в `web.Fail`, Laravel возвращает пользователя к форме с ошибками и введёнными данными. Подробнее об этом в разделе [«Ответы при валидации»](validation.md#validation-responses) руководства по валидации.

<a name="redirecting-to-routes"></a>
### Перенаправление на маршрут

Чтобы перенаправить пользователя на один из [именованных маршрутов](routing.md#named-routes) приложения, верните `web.RedirectRoute` с именем маршрута. Если путь маршрута изменится, перенаправление будет вести на новый путь. Например, обработчик, который создаёт пост, может перенаправить пользователя на страницу нового поста:

```go
return web.RedirectRoute("posts.show", &post)
```

Имя параметра можно указать явно, как в `return web.RedirectRoute("posts.show", "post", &post)`. Laravel подставляет в параметр `post` ID поста или его slug, если slug указан в маршруте (например, `/posts/{post:slug}`). Подробнее об этом в разделе [о моделях и собственных типах](urls.md#models-and-your-own-types) руководства по генерации URL.

Для перенаправления на `/posts/{post}/comments/{comment}` можно передать `Post` и `Comment` напрямую:

```go
return web.RedirectRoute("comments.show", &post, &comment)
```

Если хотите указать имена параметров, передавайте каждое имя сразу перед соответствующим значением:

```go
return web.RedirectRoute("comments.show", "post", &post, "comment", &comment)
```

Как и `urls.Route`, `web.RedirectRoute` принимает [map типа `urls.Params`](urls.md#route-parameters):

```go
return web.RedirectRoute("comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

Чтобы добавить к перенаправлению параметры строки запроса, например активную вкладку или фильтр, вызовите `WithQuery` и передайте `url.Values`. Чтобы браузер прокрутил целевую страницу до нужного раздела, например до комментариев к посту, вызовите `WithFragment`. В этом примере перенаправление ведёт на `/posts/42?tab=comments#reply`:

```go
return web.RedirectRoute("posts.show", &post).
	WithQuery(url.Values{"tab": {"comments"}}).
	WithFragment("reply")
```

<a name="redirecting-with-flashed-session-data"></a>
### Перенаправление с временными данными сессии

При переходе на новую страницу часто нужно [сохранить данные в сессии на один запрос](session.md#flash-data). Например, так можно показать баннер с подтверждением, что данные формы сохранены. Чтобы сохранить значение для следующего запроса, вызовите `With` на ответе с перенаправлением:

```go
func Update(r *web.Request) *web.Response {
	// Update the user's profile...

	return web.Back().With("status", "Profile saved.")
}
```

Сохранённое значение доступно только в следующем запросе. Представление может прочитать его через [`session "status"`](templates.md#session-data). Если приложение использует Inertia, сохраняйте значение через [`inertia.Flash`](inertia.md#flash-data), чтобы следующая страница получила его в составе временных данных.

Если проверка в обработчике не прошла, например истёк срок действия купона, можно вернуть пользователя к форме и показать ошибку рядом с нужным полем. На ответе с перенаправлением вызовите `WithError` с именем поля и сообщением, а затем `WithInput`, чтобы форма могла [восстановить введённые данные](requests.md#old-input):

```go
return web.Back().WithError("coupon", "That coupon has expired.").WithInput()
```

Чтобы добавить ошибки к нескольким полям, вызовите `WithError` для каждого из них. При перенаправлении после неудачной [валидации формы](validation.md) можно также передать `*web.InputError` в `WithErrors`. Временные данные хранятся в сессии, поэтому методы `With`, `WithInput`, `WithError` и `WithErrors` для перенаправлений работают только на маршрутах из группы middleware `web`.

<a name="redirecting-to-the-intended-page"></a>
### Перенаправление на исходную страницу

Когда гость открывает страницу, требующую аутентификации, middleware [`Authenticate`](authentication.md#redirecting-guests) сохраняет URL страницы в сессии и отправляет гостя на страницу входа. После входа `auth.RedirectIntended` перенаправляет пользователя на страницу, которую он изначально запросил. Если адрес этой страницы в сессии отсутствует, перенаправление ведёт на переданный вами путь. Чтобы в таком случае отправить пользователя на именованный маршрут, используйте `auth.RedirectIntendedRoute`:

```go
package login

import (
	"go.laravel.com/auth"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	// Log the user in...

	return auth.RedirectIntendedRoute("dashboard")
}
```

<a name="redirect-status-codes"></a>
### Коды состояния при перенаправлении

По умолчанию ответ с перенаправлением имеет код состояния `302 Found`. Чтобы задать другой код, вызовите `WithStatus` на ответе с перенаправлением. Например, передайте `http.StatusSeeOther` для кода `303` или `http.StatusMovedPermanently`, если страница сменила адрес навсегда:

```go
return web.Redirect("/login").WithStatus(http.StatusSeeOther)

return web.Redirect("/pricing").WithStatus(http.StatusMovedPermanently)
```

Если для старого адреса отдельный обработчик не нужен, можно зарегистрировать [маршрут перенаправления](routing.md#redirect-routes).

Если приложение использует Inertia, Laravel [автоматически меняет код перенаправления с `302` на `303`](inertia.md#redirects) после запросов `PUT`, `PATCH` и `DELETE`. Задавать код вручную не нужно.

<a name="files"></a>
## Файлы

Некоторые файлы нельзя делать общедоступными. Например, счета и отчёты должен видеть только их владелец. Проверив, что у пользователя есть доступ, обработчик может вернуть файл с диска.

<a name="file-downloads"></a>
### Скачивание файлов

Чтобы браузер предложил пользователю скачать файл, верните результат `web.Download`. Передайте путь к файлу и имя, под которым браузер должен его сохранить. Чтобы сохранить исходное имя файла, передайте `""` вместо имени:

```go
func Report(r *web.Request) *web.Response {
	return web.Download("storage/reports/q3.pdf", "Q3 Report.pdf")
}
```

<a name="file-responses"></a>
### Ответы с файлом

Чтобы показать файл, например изображение или PDF, прямо в браузере вместо скачивания, верните результат `web.File`. Например, этот обработчик показывает счёт для маршрута вида `/invoices/{invoice}`:

```go
package invoices

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("invoice")
	if err != nil {
		return web.Fail(err)
	}

	return web.File(fmt.Sprintf("storage/invoices/%d.pdf", id))
}
```

При вызове `web.Download` или `web.File` Laravel задаёт заголовок `Content-Type` по расширению файла и отвечает на условные запросы и запросы диапазонов. Благодаря этому браузеры могут сохранять файл в cache и возобновлять прерванные скачивания. Если файла нет, Laravel возвращает `404`. Относительные пути отсчитываются от [базового пути](configuration.md#the-base-path) приложения, а не от рабочего каталога процесса.

> [!WARNING]
> Никогда не составляйте путь к файлу напрямую из недоверенных входных данных пользователя, например из имени файла, которое вернул `r.PathValue`. Если путь содержит `..` или начинается с `/`, пользователь может прочитать любой файл, доступный вашему приложению. Используйте целочисленный ID, который возвращает `r.PathInt`, ищите путь в базе данных или отдавайте файл с [диска хранилища](filesystem.md).

Если файл хранится без расширения, задайте тип содержимого вручную через `WithHeader`:

```go
return web.File(fmt.Sprintf("storage/avatars/%d", id)).WithHeader("Content-Type", "image/png")
```

Если вы создали на диске временный файл только для этого ответа, например для разового экспорта, зарегистрируйте через `r.AfterResponse` функцию, которая удалит файл. Laravel вызовет её после отправки ответа:

```go
path := "storage/exports/tmp-users.csv"

// Write the export...

r.AfterResponse(func() { os.Remove(path) })

return web.Download(path, "users.csv")
```

Для файла на одном из [дисков хранилища](filesystem.md), например в бакете S3, используйте `web.DiskFile` или `web.DiskDownload`. Обе функции принимают диск и путь к файлу на нём. Функция `storage.From` возвращает диск приложения по умолчанию:

```go
return web.DiskDownload(storage.From(r), "invoices/2026-11.pdf", "invoice.pdf")
```

> [!NOTE]
> Laravel отдаёт файлы из каталога `public` без маршрута. Используйте `web.File` и `web.Download` для закрытых файлов, если решение о выдаче файла принимает обработчик.

<a name="downloads-of-generated-content"></a>
### Скачивание сгенерированных данных

Иногда нужно отдать сгенерированные данные, например экспорт в CSV, для скачивания без предварительной записи временного файла на диск. Верните результат `web.Attachment`, передав имя файла и любой `io.Reader`. Laravel определит тип содержимого по имени:

```go
package users

import (
	"encoding/csv"
	"strings"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Export(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	var export strings.Builder

	rows := csv.NewWriter(&export)
	rows.Write([]string{"name", "email"})
	for _, user := range users {
		rows.Write([]string{user.Name, user.Email})
	}
	rows.Flush()

	return web.Attachment("users.csv", strings.NewReader(export.String()))
}
```

`web.Attachment` отправляет содержимое по мере чтения, поэтому через него можно передать файл от другого сервиса без загрузки всего файла в память. Например, этот обработчик отправляет счёт в PDF, полученный от сервиса выставления счетов. Laravel закроет тело ответа этого сервиса после отправки файла:

```go
package invoices

import (
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	invoice, err := httpclient.EnsureSuccessful().
		Stream(r, http.MethodGet, "https://billing.example.com/invoices/7.pdf")
	if err != nil {
		return web.Fail(err)
	}

	return web.Attachment("invoice.pdf", invoice.Body)
}
```

При большом экспорте нет смысла держать весь файл в памяти. Вместо этого верните результат [`web.StreamDownload`](#streamed-responses). Функция отправляет каждую строку по мере записи.

<a name="streamed-responses"></a>
## Потоковые ответы

Некоторые ответы формируются долго. Например, модель ИИ выдаёт ответ по одному token, а вывод процесса deploy поступает в реальном времени. Потоковый ответ отправляет клиенту каждую порцию данных сразу после того, как ваш код её записал, не дожидаясь готовности всего ответа.

Чтобы отправить потоковый ответ, верните результат `web.Stream`, передав функцию, которая пишет тело ответа. Laravel вызовет её, когда обработчик вернёт ответ, и сразу отправит клиенту данные после каждой записи:

```go
package deploys

import (
	"fmt"
	"io"

	"go.laravel.com/web"
)

func Deploy(r *web.Request) *web.Response {
	return web.Stream(func(w io.Writer) error {
		for _, step := range []string{"Building", "Migrating", "Done"} {
			// Run the step...

			if _, err := fmt.Fprintln(w, step); err != nil {
				return err
			}
		}

		return nil
	})
}
```

Как только клиент отключится, запись вернёт ошибку. Верните эту ошибку, чтобы функция завершилась. Если функция вернёт любую другую ошибку, Laravel [сообщит](errors.md#reporting-errors) о ней и прервёт ответ, чтобы клиент мог определить, что поток оборвался. К моменту вызова функции Laravel уже отправил код состояния и заголовки, поэтому показать страницу ошибки уже нельзя. Проведите все возможные проверки в обработчике до возврата потока, например проверьте, может ли пользователь видеть вывод deploy.

По умолчанию потоковые ответы используют тип содержимого `text/plain`. Чтобы задать другой тип, вызовите `WithHeader` на ответе:

```go
func Answer(r *web.Request) *web.Response {
	return web.Stream(func(w io.Writer) error {
		_, err := io.WriteString(w, "# Summary\n\nHere is the streamed Markdown reply.")

		return err
	}).WithHeader("Content-Type", "text/markdown")
}
```

Если хотите, чтобы браузер сохранил поток в файл, верните результат `web.StreamDownload`. Эта функция принимает имя файла и функцию того же вида, а тип содержимого определяет по имени. Например, этот обработчик отправляет каждый пост отдельной строкой CSV, читая посты из базы данных по 1000 за раз через [`LazyByID`](models.md#chunking-and-streaming):

```go
package posts

import (
	"encoding/csv"
	"io"
	"strconv"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Export(r *web.Request) *web.Response {
	posts := model.Query[models.Post]().LazyByID(r, 1000)

	return web.StreamDownload("posts.csv", func(w io.Writer) error {
		rows := csv.NewWriter(w)
		for post, err := range posts {
			if err != nil {
				return err
			}
			if err := rows.Write([]string{strconv.FormatInt(post.ID, 10), post.Title}); err != nil {
				return err
			}
		}

		rows.Flush()

		return rows.Error()
	})
}
```

[Тайм-аут](routing.md#timeouts) маршрута действует только на обработчик. Поток может продолжаться, пока есть что отправлять.

> [!NOTE]
> Laravel сохраняет сессию после того, как обработчик вернёт ответ, и до отправки тела ответа. Вносите все изменения в [сессию](session.md) в обработчике до возврата потока. В функции, которая пишет поток, менять сессию уже поздно.

На фронтенде читать потоковый ответ можно через hook `useStream` из `@laravel/stream-react` или `@laravel/stream-vue`. Установите пакет для вашего фронтенда:

```shell
npm install @laravel/stream-react
```

`useStream` отправляет `POST`-запрос, поэтому зарегистрируйте маршрут через `route.Post` в `routes/web.go`, например `route.Post("/deploy", deploys.Deploy)`. Hook читает CSRF token из cookie `XSRF-TOKEN`, которое устанавливает группа `web`. После вызова `send` hook автоматически дописывает каждую полученную порцию данных в `data`:

```tsx
import { useStream } from "@laravel/stream-react";

export default function Deploy() {
    const { data, isFetching, isStreaming, send } = useStream("/deploy");

    return (
        <div>
            <pre>{data}</pre>
            {isFetching && <p>Connecting...</p>}
            <button onClick={() => send({})} disabled={isStreaming}>
                Deploy
            </button>
        </div>
    );
}
```

<a name="streamed-json-responses"></a>
### Потоковые ответы в формате JSON

Если нужно вернуть большой список в формате JSON, например всех пользователей из базы данных, загрузка всего списка в память может занять много времени и ресурсов. Вместо этого верните результат `web.StreamJSON`. Эта функция кодирует и отправляет каждый элемент по мере поступления.

Передайте в `web.StreamJSON` итератор. Например, метод [`LazyByID`](models.md#chunking-and-streaming) запроса к модели возвращает итератор, который читает строки из базы данных порциями. Laravel отправляет элементы в виде массива JSON:

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	return web.StreamJSON(model.Query[models.User]().LazyByID(r, 500)) // [{"id":1,...},...]
}
```

Если нужен объект JSON, в котором массив находится под ключом верхнего уровня, создайте `web.JSONStream`, задайте `Key` и вызовите метод `Response`:

```go
return web.JSONStream[models.User]{
	Items: model.Query[models.User]().LazyByID(r, 500),
	Key:   "users",
}.Response() // {"users":[{"id":1,...},...]}
```

Если запрос к базе данных завершится ошибкой в процессе чтения, Laravel [сообщит](errors.md#reporting-errors) об ошибке и прервёт ответ. Клиент получит неполный JSON, а не список, который выглядит полным.

На фронтенде hook `useJsonStream` из `@laravel/stream-react` или `@laravel/stream-vue` читает потоковый ответ и разбирает JSON, когда поток завершается:

```tsx
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

export default function Users() {
    const { data, send } = useJsonStream<{ users: User[] }>("/users");

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li key={user.id}>{user.name}</li>
                ))}
            </ul>
            <button onClick={() => send({})}>Load Users</button>
        </div>
    );
}
```

<a name="event-streams"></a>
### Потоки событий

Чтобы обновлять страницу по мере того, как на сервере происходят события, отправляйте события с сервера (`text/event-stream`) по одному долгоживущему соединению. Например, так можно обновлять счётчик постов на дашборде по мере того, как авторы их публикуют. Верните результат `web.StreamEvents`, передав функцию, которая вызывает `send` для каждого `web.Event` и возвращает ошибку, если она возникла. Если у события не задано поле `Name`, оно отправляется как событие `update`. Например, этот обработчик отправляет число постов каждые пять секунд:

```go
package posts

import (
	"time"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Count(r *web.Request) *web.Response {
	return web.StreamEvents(func(send func(web.Event) error) error {
		ticker := time.NewTicker(5 * time.Second)
		defer ticker.Stop()

		for {
			count, err := model.Query[models.Post]().Count(r)
			if err != nil {
				return err
			}
			if err := send(web.Event{Data: count}); err != nil {
				return err
			}

			select {
			case <-r.Done():
				return nil
			case <-ticker.C:
			}
		}
	})
}
```

При отключении клиента `send` возвращает ошибку. Верните её из функции, чтобы та корректно завершилась. Если функция вернёт любую другую ошибку, Laravel [сообщит](errors.md#reporting-errors) о ней и завершит поток без заключительного события `</stream>`. Останавливайте функцию при завершении запроса, как в примере с `r.Done()`. Иначе она продолжит выполняться после того, как пользователь уйдёт со страницы. Если у вас уже есть `iter.Seq[web.Event]`, который не может завершиться ошибкой, передайте его в `web.Events`.

Laravel отправляет `Data` события как есть, если это строка или `[]byte`. В остальных случаях он отправляет данные в формате JSON. Чтобы дать событию своё имя, по которому браузер сможет отдельно на него подписаться, задайте `Name`. Чтобы отправить HTML, например строку таблицы для каждого нового поста в момент публикации, передайте `web.Partial` с именем представления и его данными. Laravel сформирует представление для события:

```go
if err := send(web.Event{
	Name: "post-published",
	Data: web.Partial{View: "posts.row", Data: post},
}); err != nil {
	return err
}
```

На фронтенде hook `useEventStream` из `@laravel/stream-react` или `@laravel/stream-vue` подписывается на события `update` и обновляет `message` при получении каждого события:

```tsx
import { useEventStream } from "@laravel/stream-react";

export default function PostCount() {
    const { message } = useEventStream("/posts/count");

    return <div>{message}</div>;
}
```

Когда в итераторе больше не остаётся событий, Laravel отправляет заключительное событие `update` со значением `</stream>`. По нему hook из `@laravel/stream` определяют, что поток завершился. Если вы читаете поток напрямую через API браузера `EventSource`, закройте соединение, как только придёт `</stream>`, чтобы браузер не переподключался автоматически:

```js
const source = new EventSource("/posts/count");

source.addEventListener("update", (event) => {
    if (event.data === "</stream>") {
        source.close();

        return;
    }

    console.log(event.data);
});
```

Чтобы отправить другое заключительное событие или обойтись совсем без него, создайте `web.EventStream` и вызовите его метод `Response`:

```go
return web.EventStream{
	Events: events,
	End:    &web.Event{Name: "done", Data: "complete"},
}.Response()

return web.EventStream{
	Events:          events,
	WithoutEndEvent: true,
}.Response()
```

Пока событий нет, Laravel отправляет комментарий каждые 15 секунд, чтобы прокси не закрывали соединение.

<a name="responses-of-your-own"></a>
## Собственные ответы

Если несколько обработчиков приложения возвращают один и тот же вид ответа, для него можно написать отдельную функцию, которая возвращает `*web.Response`. Например, в API, которое ставит фоновую работу в queue, можно определить функцию `Accepted`. Она кодирует payload в JSON и возвращает ответ с кодом `202 Accepted`:

```go
package responses

import (
	"net/http"

	"go.laravel.com/web"
)

// Accepted answers a request whose work was queued.
func Accepted(value any) *web.Response {
	return web.JSON(value).WithStatus(http.StatusAccepted)
}
```

Теперь обработчики могут возвращать `responses.Accepted(job)`. Поскольку эта функция возвращает `*web.Response`, на её результате можно вызвать `WithHeader`, `WithCookie` и `WithoutCookie`, как и на любом другом ответе.

<a name="testing"></a>
## Тестирование

Чтобы проверить ответы маршрутов, отправляйте запросы через [тестовый клиент](testing.md) и вызывайте методы assertion на каждом ответе. Например, эти тесты проверяют, что `/feed` возвращает ответ с типом содержимого RSS, а сохранение профиля перенаправляет обратно с сообщением о результате. Метод `From` задаёт страницу, с которой пришёл запрос, а `AssertRedirectBack` проверяет, что ответ перенаправил на эту страницу:

```go
package feature_test

import (
	"net/url"
	"testing"

	"app/tests"
)

func TestTheFeedIsRSS(t *testing.T) {
	tests.New(t).Get("/feed").
		AssertOK().
		AssertHeader("Content-Type", "application/rss+xml")
}

func TestSavingTheProfileRedirectsBack(t *testing.T) {
	tests.New(t).From("/profile").Post("/profile", url.Values{"name": {"Taylor"}}).
		AssertRedirectBack().
		AssertSessionHas("status", "Profile saved.")
}
```

Тестовый клиент дочитывает потоковый ответ до конца, прежде чем вернуть его, поэтому `AssertSee` проверяет всё тело ответа. О том, как проверять коды состояния, заголовки, cookie, перенаправления и ответы в формате JSON, читайте в разделе [доступных assertion](testing.md#available-assertions) руководства по тестированию. Если нужно проверить страницу, на которую ведёт перенаправление, см. раздел [«Переход по перенаправлениям»](testing.md#following-redirects).
