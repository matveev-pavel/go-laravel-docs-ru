# Inertia

- [Введение](#introduction)
- [Middleware Inertia](#the-inertia-middleware)
- [Корневое представление](#the-root-view)
    - [Другое корневое представление](#using-another-root-view)
- [Рендеринг страниц](#rendering-pages)
    - [Props](#props)
    - [Отложенные props](#deferred-props)
    - [Загрузка при появлении в области просмотра](#load-when-visible)
    - [Ленивые и другие props](#lazy-deferred-and-other-props)
- [Общие данные](#shared-data)
- [Ссылки и предварительная загрузка](#links-and-prefetching)
    - [Предварительная загрузка](#prefetching)
- [Формы](#forms)
    - [Ошибки валидации](#validation-errors)
    - [Одноразовые данные](#flash-data)
    - [Перенаправления](#redirects)
- [Периодический опрос](#polling)
- [Props с обновлением по событиям](#live-props)
    - [Настройка клиента](#set-up-the-client)
    - [Подписка на один канал](#listen-on-one-channel)
    - [Ограничение частоты обновлений](#throttle-refreshes)
    - [Отправка новых значений через broadcasting](#broadcast-new-values)
- [Страницы ошибок](#error-pages)
    - [Отдельная страница для ошибки](#rendering-an-error-as-a-page)
    - [Страницы с истёкшим сроком действия](#expired-pages)
- [Шифрование истории](#history-encryption)
- [Версии ассетов](#asset-versioning)
- [Серверный рендеринг](#server-side-rendering)
- [Просмотр запросов с помощью DevTools](#inspecting-requests-with-devtools)
- [Тестирование страниц](#testing-pages)
    - [Assertion для вложенных props](#scoping-assertions)
    - [Тестирование частичной перезагрузки](#testing-partial-reloads)

<a name="introduction"></a>
## Введение

При разработке одностраничного приложения обычно приходится поддерживать два отдельных приложения: JSON API на сервере и клиентскую часть, которая отвечает за маршрутизацию и загрузку данных. С [Inertia](https://laravel.com/inertia) можно обойтись без API. Вы определяете маршруты и обработчики так же, как для [представлений](views.md) с серверным рендерингом, а каждый обработчик рендерит компонент страницы на React, Vue или Svelte и передаёт ему нужные props.

Например, обработчик в `handlers/posts/posts.go` загружает пост и передаёт его компоненту `Posts/Show`:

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

Компонент React в `resources/js/pages/Posts/Show.tsx` получает `post` напрямую через props:

```tsx
type Post = {
    id: number;
    title: string;
    body: string;
};

export default function Show({ post }: { post: Post }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>
        </article>
    );
}
```

Поддержка Inertia встроена в Laravel и доступна в пакете `inertia`. В [новых приложениях](installation.md) уже настроены React, TypeScript, Tailwind и [Vite](vite.md) и подключён middleware Inertia, поэтому можно сразу [рендерить страницы](#rendering-pages).

> [!NOTE]
> В этом руководстве описаны интеграция Inertia с Laravel и самые распространённые возможности Inertia. Подробности о возможностях на стороне клиента, таких как постоянные макеты, программные переходы, управление прокруткой и адаптеры для Vue или Svelte, см. в [документации Inertia](https://laravel.com/inertia/docs).

<a name="the-inertia-middleware"></a>
## Middleware Inertia

Inertia настраивается через поля `inertia.Middleware`. В новых приложениях этот middleware добавляется в [группу middleware](middleware.md) `web` в `bootstrap/app.go` после middleware [аутентификации](authentication.md). Все поля необязательны, поэтому задавайте только нужные. По умолчанию новые приложения передают каждой странице название приложения и значение `status` из сессии, а ошибки показывают через компонент страницы `Error`:

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
	"app/resources"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Views: resources.Views,
		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Web.Append(auth.Session[models.User]{})
			m.Web.Append(inertia.Middleware{
				Share:     share,
				ErrorPage: "Error",
			})
		},
	}
}

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":   config.From(r).App.Name,
		"status": r.Session().Get("status"),
	}, nil
}
```

Остальные поля `inertia.Middleware` позволяют задать [корневое представление](#using-another-root-view) и [версию ассетов](#asset-versioning), а также включить [шифрование истории](#history-encryption) для всех страниц. С `AllErrors` для каждого поля передаются [все сообщения валидации](#validation-errors), а без него только первое. Если при вызове `createInertiaApp` страница монтируется в элемент с идентификатором, отличным от `app`, укажите в `RootID` тот же `id`.

Inertia работает только на маршрутах, где выполняется `inertia.Middleware`. Если вызвать `inertia.Render` на маршруте вне группы `web` (например, в `routes/api.go`), сервер вернёт ошибку.

<a name="the-root-view"></a>
## Корневое представление

При первом посещении приложения пользователь получает полный HTML-документ. Это корневое представление, которое запускает фронтенд и монтирует страницу. При последующих переходах загружаются только JSON-данные следующей страницы. Корневое представление по умолчанию находится в `resources/views/app.html`:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{viteReactRefresh}}
        {{vite "resources/js/app.tsx" (print "resources/js/pages/" .Component ".tsx")}}
        {{.Head}}
    </head>
    <body>
        {{.Body}}
    </body>
</html>
```

Данные корневого представления хранятся в структуре `inertia.Root` со следующими полями:

| Поле корневого представления | Что выводит |
| --- | --- |
| `{{.Body}}` | Корневой элемент, в который Inertia монтирует страницу. |
| `{{.Head}}` | [Метаданные страницы](head.md#in-inertia-pages), за которыми идут остальные теги заголовочной части HTML, возвращённые при [серверном рендеринге](#server-side-rendering). |
| `{{.Component}}` | Имя компонента страницы (например, `Users/Show`). |
| `{{.Props}}`, `{{.URL}}`, `{{.Version}}` | Props страницы, её URL и [версия ассетов](#asset-versioning). |
| `{{.Data}}` | Данные, которые обработчик передал через `inertia.ViewData`, как показано ниже. |

Корневое представление работает как обычное [представление](views.md). В нём можно вызывать любые [helper Laravel](templates.md#laravels-helpers), например `vite`, и использовать макет. Иногда корневому представлению нужны данные, которые не нужны компоненту страницы, например класс элемента `<html>` для тёмной темы. Чтобы передать данные только корневому представлению в рамках одного ответа и не включать их в props Inertia, вызовите `inertia.ViewData` перед рендерингом:

```go
func Dashboard(r *web.Request) *web.Response {
	inertia.ViewData(r, "theme", "dark")

	return inertia.Render("Dashboard")
}
```

Корневое представление читает значение из `.Data`, например как в `<html lang="en" class="{{.Data.theme}}">`. При переходе через Inertia страница приходит в JSON без корневого представления, поэтому `.Data` используется только при полной загрузке страницы.

Вне [режима отладки](errors.md#debug-mode) Laravel читает результаты сборки Vite всего один раз при запуске. После пересборки ассетов фронтенда перезапустите приложение.

<a name="using-another-root-view"></a>
### Другое корневое представление

Чтобы использовать другой шаблон как корневое представление, укажите имя представления в поле `RootView` структуры `inertia.Middleware`:

```go
m.Web.Append(inertia.Middleware{
	RootView:  "layouts.inertia",
	Share:     share,
	ErrorPage: "Error",
})
```

<a name="rendering-pages"></a>
## Рендеринг страниц

Чтобы отрендерить страницу Inertia из обработчика, верните результат вызова `inertia.Render` с именем компонента страницы и его props:

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Users/Show", inertia.Props{"user": user})
}
```

Компоненты страниц хранятся в `resources/js/pages`, поэтому для рендеринга `Users/Show` используется файл `resources/js/pages/Users/Show.tsx`.

Если странице достаточно [общих данных](#shared-data), аргумент с props можно опустить:

```go
return inertia.Render("Dashboard")
```

Если нужно проверять типы props на этапе компиляции, объявите структуру с тегами `json` и методом `Component() string`, чтобы она реализовала интерфейс `inertia.Page`, и верните результат вызова `inertia.RenderPage`. Поля структуры могут содержать обычные значения или обёртки типа `*inertia.Prop`, такие как [`inertia.Defer`](#deferred-props), [`inertia.Lazy`](#lazy-deferred-and-other-props) или [`inertia.Optional`](#load-when-visible):

```go
type ShowUserPage struct {
	User     models.User   `json:"user"`
	CanEdit  bool          `json:"canEdit"`
	Posts    *inertia.Prop `json:"posts"`
	Activity *inertia.Prop `json:"activity"`
}

func (ShowUserPage) Component() string { return "Users/Show" }

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		Latest()

	activity := model.Query[models.Activity]().
		WhereEq("user_id", user.ID).
		Latest()

	return inertia.RenderPage(ShowUserPage{
		User:     user,
		CanEdit:  true,
		Posts:    inertia.Defer(posts.Get),
		Activity: inertia.Lazy(activity.Get),
	})
}
```

Если странице вовсе не нужна логика в обработчике, зарегистрируйте её прямо в `routes/web.go` через [`route.Inertia`](routing.md#view-and-inertia-routes), передав URI и имя компонента:

```go
route.Inertia("/about", "About")
```

<a name="props"></a>
### Props

`inertia.Props` — это map, в которой каждому имени соответствует значение. Значением может быть всё, что сериализуется в JSON, в том числе модель. Чтобы задать вложенное значение, используйте в ключе точку. Например, `"auth.permissions"` обозначает `permissions` внутри `auth`:

```go
return inertia.Render("Users/Show", inertia.Props{
	"user":             user,
	"canEdit":          true,
	"auth.permissions": []string{"users.edit"},
})
```

Компоненты читают ключи ровно в том регистре, в котором вы их записали. Поэтому называйте props так, как ожидает фронтенд. Обычно это camelCase.

Чтобы передать значение в props только при определённом условии, добавьте его в map внутри `if` перед рендерингом:

```go
props := inertia.Props{"user": user}
if user.EmailVerifiedAt == nil {
	props["verificationNotice"] = "Please verify your email address."
}

return inertia.Render("Users/Show", props)
```

Если не добавить значение в props, ключ будет отсутствовать в ответе. Он не передаётся даже как `null`. Если же добавить нулевой указатель, страница получит для этого ключа `null`.

Все props отправляются в браузер и видны любому, кто просмотрит данные страницы. Передавайте только то, что нужно странице. Исключайте закрытые поля структуры из JSON через `json:"-"`, как это сделано в модели `User` новых приложений для пароля и remember token.

JavaScript точно представляет целые числа только до `9007199254740991` включительно. Браузер округлит число больше этого предела (например, 64-битный ID из другой системы), и ссылка с таким ID будет указывать не на ту запись. Если в props есть такие числа, задайте `PreserveBigIntegers: true` в `inertia.Middleware` или вызовите `inertia.PreserveBigIntegers(r)` в обработчике отдельной страницы. Если `PreserveBigIntegers` включён глобально, вызовите `inertia.PreserveBigIntegers(r, false)`, чтобы отключить его для конкретной страницы. Клиент Inertia получает каждое такое число как [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt), поэтому укажите для соответствующего параметра компонента тип `bigint`.

<a name="deferred-props"></a>
### Отложенные props

Если получение данных для страницы (например, постов пользователя или аналитики на дашборде) требует времени и не должно задерживать первый рендеринг, оберните их в `inertia.Defer`. Inertia пропускает эти данные в первом ответе и автоматически получает их фоновым запросом сразу после монтирования страницы:

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().WhereEq("user_id", user.ID).Latest()

	return inertia.Render("Users/Show", inertia.Props{
		"user":  user,
		"posts": inertia.Defer(posts.Get),
	})
}
```

Функция для вычисления значения принимает `context.Context` и возвращает значение и ошибку, поэтому метод запроса `Get` можно передать в исходном виде. Для другой работы передайте анонимную функцию, например `inertia.Defer(func(ctx context.Context) (int, error) { ... })`. Laravel вызывает эти функции во время рендеринга страницы, после завершения обработчика, и передаёт им контекст запроса.

На фронтенде оберните отложенное содержимое в компонент Inertia `<Deferred>` и передайте элемент `fallback`, который будет отображаться до загрузки значения:

```tsx
import { Deferred } from '@inertiajs/react';

type User = { id: number; name: string };
type Post = { id: number; title: string };

export default function Show({ user, posts }: { user: User; posts?: Post[] }) {
    return (
        <div>
            <h1>{user.name}</h1>

            <Deferred data="posts" fallback={<div>Loading posts...</div>}>
                <ul>
                    {posts?.map((post) => (
                        <li key={post.id}>{post.title}</li>
                    ))}
                </ul>
            </Deferred>
        </div>
    );
}
```

По умолчанию все отложенные props страницы загружаются одним дополнительным запросом. Чтобы получить более медленные данные отдельным параллельным запросом, передайте имя группы вторым аргументом в `inertia.Defer`. Если функция вычисления значения возвращает ошибку, рендеринг страницы завершается ошибкой, как если бы обработчик передал её в `web.Fail`. Можно добавить вызов `.Rescue()`: тогда Laravel сообщит об ошибке и пропустит проблемное значение, а остальные props в запросе всё равно загрузятся:

```go
"posts": inertia.Defer(posts.Get, "posts").Rescue(),
```

<a name="load-when-visible"></a>
### Загрузка при появлении в области просмотра

Иногда раздел ниже по странице (например, комментарии или похожие материалы) достаточно загрузить, когда пользователь прокрутит страницу до него. Используйте `inertia.Optional` на сервере вместе с компонентом Inertia `<WhenVisible>` на фронтенде:

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	comments := model.Query[models.Comment]().WhereEq("post_id", post.ID)

	return inertia.Render("Posts/Show", inertia.Props{
		"post":     post,
		"comments": inertia.Optional(comments.Get),
	})
}
```

На фронтенде `<WhenVisible>` отслеживает элемент с помощью `IntersectionObserver`. Когда элемент попадает в область просмотра, компонент запрашивает `comments` через частичную перезагрузку:

```tsx
import { WhenVisible } from '@inertiajs/react';

export default function Show({ post, comments }: { post: Post; comments?: Comment[] }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>

            <WhenVisible data="comments" fallback={<div>Loading comments...</div>}>
                <ul>
                    {comments?.map((comment) => (
                        <li key={comment.id}>{comment.body}</li>
                    ))}
                </ul>
            </WhenVisible>
        </article>
    );
}
```

Можно передать компоненту параметр `buffer` с расстоянием в пикселях (`buffer={500}`), чтобы данные начали загружаться ещё до того, как пользователь прокрутит страницу до элемента.

<a name="lazy-deferred-and-other-props"></a>
### Ленивые и другие props

Помимо отложенных props, Inertia поддерживает и другие типы props. Они определяют, когда вычисляется значение и как клиент обновляет его при частичной перезагрузке (например, при вызове `router.reload({ only: ['posts'] })`, когда пользователь меняет фильтр):

| Вариант props | Поведение |
| --- | --- |
| `inertia.Lazy(fn)` | Значение вычисляется, только если оно входит в ответ. Обычная функция в `inertia.Props` тоже вычисляется лениво. |
| `inertia.Optional(fn)` | Значение отправляется, только если его явно запросили при частичной перезагрузке. |
| `inertia.Always(value)` | Значение включается в каждый ответ, даже если его не запрашивали при частичной перезагрузке. |
| `inertia.Merge(value)` | Новые элементы добавляются в конец текущего значения на клиенте (например, в списках с кнопкой «Загрузить ещё»). Добавьте вызов `.Prepend()`, чтобы вставить новые элементы в начало, `.MatchOn("id")`, чтобы заменить уже имеющиеся элементы, или `.AppendAt("data")`, чтобы объединить только список внутри [paginator](pagination.md). `inertia.DeepMerge(value)` объединяет данные на всех уровнях вложенности. |
| `inertia.Once(value)` | Значение вычисляется один раз и сохраняется в cache на клиенте. Добавьте вызов `.For(24 * time.Hour)`, чтобы срок хранения истёк через заданное время, `.Until(t)`, чтобы он истёк в момент `time.Time`, или `.Fresh(condition)`, чтобы принудительно обновить значение при выполнении условия. |
| `inertia.Scroll(fn)` | Оборачивает [paginator](pagination.md#infinite-scroll) для компонента Inertia `<InfiniteScroll>`. |

Эти варианты можно сочетать цепочкой вызовов. Например, `inertia.Defer(fn).Merge()` задаёт отложенное значение, которое объединяется с текущим.

<a name="shared-data"></a>
## Общие данные

Некоторые данные нужны на каждой странице, например сведения о вошедшем пользователе в панели навигации. Чтобы не передавать их из каждого обработчика, верните их из функции `Share` в `inertia.Middleware`. Тогда каждая страница будет получать их вместе со своими props. Помимо props, `Share` возвращает ошибку, поэтому в этой функции можно обращаться к базе данных. Если она вернёт ошибку, запрос завершится так же, как при ошибке в обработчике. Собственное значение в props страницы заменяет общее значение с тем же именем. Передавайте в общих данных только необходимое, поскольку они входят в каждый ответ Inertia.

Чтобы передавать сведения о вошедшем пользователе каждой странице, добавьте `"auth.user"` в функцию `share` в [`bootstrap/app.go`](#the-inertia-middleware) и получите значение через [`models.CurrentUser`](authentication.md#retrieving-the-logged-in-user). Для гостей страница получит `null`:

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
	}, nil
}
```

`Share` выполняется при каждом запросе до вызова обработчика. Если общее значение долго вычисляется или может измениться в обработчике (например, количество товаров в корзине, сохранённое в сессии), оберните его в [`inertia.Lazy`](#lazy-deferred-and-other-props). Тогда Inertia вычислит его при рендеринге страницы, когда обработчик уже завершится:

```go
package bootstrap

import (
	"context"

	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
		"cartCount": inertia.Lazy(func(context.Context) (int, error) {
			cart, _ := r.Session().Value[[]string]("cart")

			return len(cart), nil
		}),
	}, nil
}
```

Поскольку `Share` определяет, кто вошёл в систему, до вызова обработчика, всегда возвращайте перенаправление после входа или выхода пользователя. Тогда следующая страница получит актуальные сведения о пользователе.

Иногда значение в props нужно только группе маршрутов, например активная команда на маршрутах под `/teams/{team}`. Чтобы не проверять маршрут в `bootstrap/app.go`, вызовите `inertia.Share` из middleware этой группы или из обработчика:

```go
func ShareTeam(r *web.Request, next web.Next) *web.Response {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Share(r, "team", team)

	return next(r)
}
```

Для props, добавленных через `inertia.Share`, действуют те же правила, что и для `Middleware.Share`. Собственное значение страницы заменяет общее значение с тем же именем, а ключи с точками, например `"auth.can"`, объединяются в общий объект.

<a name="links-and-prefetching"></a>
## Ссылки и предварительная загрузка

Чтобы переходить между страницами без полной перезагрузки в браузере, используйте компонент Inertia `<Link>` вместо стандартных тегов `<a>`:

```tsx
import { Link } from '@inertiajs/react';

export default function Navigation() {
    return (
        <nav>
            <Link href="/dashboard">Dashboard</Link>
            <Link href="/posts">Posts</Link>
            <Link href="/logout" method="post" as="button">
                Log out
            </Link>
        </nav>
    );
}
```

Если ссылка использует метод, отличный от `GET` (например, `POST` или `DELETE`), передайте `as="button"`, чтобы Inertia отрендерила элемент `<button>` вместо тега ссылки.

<a name="prefetching"></a>
### Предварительная загрузка

Чтобы переходы казались мгновенными, добавьте параметр `prefetch` в любой компонент `<Link>`. По умолчанию Inertia заранее загружает данные целевой страницы, когда пользователь держит указатель над ссылкой дольше 75 миллисекунд, и ненадолго сохраняет ответ в cache. При нажатии на ссылку страница отрисовывается сразу:

```tsx
import { Link } from '@inertiajs/react';

<Link href="/dashboard" prefetch>
    Dashboard
</Link>
```

Чтобы загрузить данные страницы сразу при монтировании ссылки, не дожидаясь наведения указателя, передайте `prefetch="mount"`. Срок хранения ответа в cache можно настроить через `cacheFor`:

```tsx
<Link href="/dashboard" prefetch="mount" cacheFor="1m">
    Dashboard
</Link>
```

Пользователь может навести указатель на ссылку и не нажать на неё. В обработчике можно проверить [`r.IsPrefetch()`](requests.md#content-negotiation), чтобы избежать побочных эффектов, таких как увеличение счётчика просмотров страницы:

```go
if !r.IsPrefetch() {
	// Count the view...
}
```

<a name="forms"></a>
## Формы

Компонент Inertia `<Form>` и hook `useForm` отправляют стандартные HTTP-запросы обработчикам Laravel без полной перезагрузки страницы в браузере. Обработчик валидирует входные данные, сохраняет их и возвращает перенаправление, а Inertia обновляет страницу или показывает ошибки валидации.

Для большинства форм компонент Inertia `<Form>` работает как обычная HTML-форма `<form>`. Через функцию рендеринга, переданную в props, он предоставляет `errors`, `processing` и другие данные о состоянии формы:

```tsx
import { Form } from '@inertiajs/react';

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors, processing }) => (
                <>
                    <div>
                        <input type="text" name="title" placeholder="Title" />
                        {errors.title && <p>{errors.title}</p>}
                    </div>

                    <div>
                        <textarea name="body" placeholder="Write your post..." />
                        {errors.body && <p>{errors.body}</p>}
                    </div>

                    <button type="submit" disabled={processing}>
                        {processing ? "Publishing..." : "Publish"}
                    </button>
                </>
            )}
        </Form>
    );
}
```

Если нужно управлять состоянием формы из кода, например динамически менять поля или сбрасывать значения после отправки, используйте hook `useForm`:

```tsx
import { useForm } from '@inertiajs/react';

export default function CreatePost() {
    const { data, setData, post, processing, errors } = useForm({
        title: "",
        body: "",
    });

    function submit(event: React.FormEvent) {
        event.preventDefault();
        post("/posts");
    }

    return (
        <form onSubmit={submit}>
            <div>
                <input
                    type="text"
                    value={data.title}
                    onChange={(event) => setData("title", event.target.value)}
                />
                {errors.title && <p>{errors.title}</p>}
            </div>

            <div>
                <textarea
                    value={data.body}
                    onChange={(event) => setData("body", event.target.value)}
                />
                {errors.body && <p>{errors.body}</p>}
            </div>

            <button type="submit" disabled={processing}>
                Publish
            </button>
        </form>
    );
}
```

На сервере обработчик валидирует отправленные данные через `r.Validate`, сохраняет запись и возвращает перенаправление:

```go
package posts

import (
	"go.laravel.com/auth"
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

func (StorePost) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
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

	post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

Если данные не проходят валидацию, Laravel перенаправляет обратно и заполняет `errors` на странице. Тогда `<Form>` и `useForm` сразу показывают ошибку каждого поля и сохраняют введённые пользователем данные.

> [!NOTE]
> О загрузке файлов, сбросе полей, отслеживании изменений и других возможностях форм на стороне клиента читайте в [документации Inertia о формах](https://laravel.com/inertia/docs/forms).

<a name="validation-errors"></a>
### Ошибки валидации

Валидируйте данные формы через [`r.Validate`](validation.md) и передавайте возвращённую ошибку в `web.Fail`. Если данные не проходят валидацию, Laravel перенаправляет обратно и записывает в `errors` из props страницы первое сообщение для каждого поля (`{"title": "The title field is required."}`). При этом helper Inertia для работы с формами показывают ошибку каждого поля.

Если форма показывает сразу все ошибки поля (например, все правила, которым не соответствует новый пароль), задайте `AllErrors: true` в `inertia.Middleware`. Тогда каждому полю будет соответствовать список его сообщений, поэтому укажите на странице, что в `errors` значения полей имеют тип списка строк.

Если обработчик обнаружил ошибку, которую не выявили правила валидации (например, имя уже занято), верните результат [`web.Invalid`](validation.md#adding-errors-after-validation) с именем поля и сообщением. Laravel перенаправит обратно и заполнит `errors` в props:

```go
return web.Invalid("name", "This name is already in use.")
```

<a name="flash-data"></a>
### Одноразовые данные

После сохранения данных формы часто нужно показать на следующей странице всплывающее уведомление или баннер с подтверждением. Вызовите `inertia.Flash`. Этот вызов работает так же, как [одноразовые данные сессии](session.md#flash-data), но отправляет значение в поле страницы `flash` вместо props. Поэтому сообщение не появится снова, когда пользователь нажмёт в браузере кнопку «Назад»:

```go
func Store(r *web.Request) *web.Response {
	// Create the user...

	inertia.Flash(r, "toast", "User created!")

	return web.Back()
}
```

В качестве одноразового значения можно передать всё, что сериализуется в JSON. Чтобы отправить одноразовые данные прямо на страницу, которую вы рендерите, вызовите `inertia.Flash` перед `inertia.Render`:

```go
inertia.Flash(r, "toast", "Welcome back!")

return inertia.Render("Users/Index", inertia.Props{"users": users})
```

В макете React читайте одноразовые значения из `usePage().flash`. По умолчанию Inertia присваивает таким значениям тип `unknown`, поэтому перед рендерингом проверьте, что `toast` — строка:

```tsx
import { usePage } from '@inertiajs/react';
import type { ReactNode } from 'react';

export default function Layout({ children }: { children: ReactNode }) {
    const { toast } = usePage().flash;

    return (
        <main>
            {typeof toast === 'string' && <div role="status">{toast}</div>}
            {children}
        </main>
    );
}
```

<a name="redirects"></a>
### Перенаправления

В обработчиках Inertia используйте для перенаправления [`web.Redirect`](responses.md#redirects), как обычно. После запроса `PUT`, `PATCH` или `DELETE` middleware `inertia.Middleware` преобразует перенаправление с кодом `302` в `303`, чтобы браузер перешёл по новому адресу запросом `GET`.

При переходе через Inertia нельзя перенаправить пользователя на другой домен. Чтобы отправить его на внешний URL (например, на страницу оплаты Stripe) или принудительно перезагрузить страницу целиком, верните результат `inertia.Location`:

```go
func Billing(r *web.Request) *web.Response {
	return inertia.Location("https://billing.stripe.com/p/session/test_123")
}
```

<a name="polling"></a>
## Периодический опрос

Если страницу нужно регулярно обновлять без настройки WebSockets, используйте hook Inertia `usePoll`. Передайте интервал опроса в миллисекундах. Inertia будет перезагружать страницу с этим интервалом и прекратит опрос при размонтировании компонента:

```tsx
import { usePoll } from '@inertiajs/react';

export default function Dashboard({ stats }: { stats: Stats }) {
    usePoll(5000);

    return <div>Active users: {stats.activeUsers}</div>;
}
```

Чтобы при каждом опросе обновлять только нужные props, передайте вторым аргументом опции частичной перезагрузки. Можно также извлечь `start` и `stop` деструктуризацией, чтобы управлять опросом вручную:

```tsx
import { usePoll } from '@inertiajs/react';

export default function Notifications({ notifications }: { notifications: Notification[] }) {
    const { start, stop } = usePoll(
        5000,
        { only: ["notifications"] },
        { autoStart: false },
    );

    return (
        <div>
            <button onClick={start}>Start polling</button>
            <button onClick={stop}>Stop polling</button>
        </div>
    );
}
```

<a name="live-props"></a>
## Props с обновлением по событиям

На некоторых страницах данные меняются прямо во время просмотра, например статус заказа или число непрочитанных уведомлений. Inertia обновляет соответствующее значение в props, когда страница получает нужное [событие через broadcasting](broadcasting.md). По умолчанию клиент Inertia запускает частичную перезагрузку только для этого значения, чтобы получить его актуальную версию из обработчика.

Чтобы обновлять значение по событию, передайте событие методу `Live`. Inertia будет ждать его на всех каналах, которые возвращает метод события `BroadcastOn`:

```go
package orders

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type OrderUpdated struct {
	OrderID int64 `json:"order_id"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("order")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Orders/Show", inertia.Props{
		"order": inertia.Lazy(func(ctx context.Context) (models.Order, error) {
			return model.Find[models.Order](ctx, id)
		}).Live(OrderUpdated{OrderID: id}),
	})
}
```

В приложении `OrderUpdated` обычно размещают в пакете `events` вместе с другими событиями. На это рассчитаны примеры ниже. `Live` только читает список каналов и имя события, а само событие не отправляет. Чтобы обновлять значение при получении любого из нескольких событий, передайте каждое из них в `Live`. Обновление по событиям можно сочетать с `Defer`, `Optional`, `Once` или `Always`. Для обычного значения его включает `inertia.Live(value, event)`. С объединяемыми props такое обновление не работает.

<a name="set-up-the-client"></a>
### Настройка клиента

Для обновления props по событиям нужен клиент Inertia версии `3.11` или новее и транспорт, переданный в опцию `live` функции `createInertiaApp`. Если в приложении используется более ранняя версия клиента, сначала обновите её:

```shell
npm install @inertiajs/react@^3.11.0 @inertiajs/vite@^3.11.0
```

Если вы используете Reverb с React, [установите и настройте Echo](broadcasting.md#installing-echo), затем передайте транспорт `echo()` в `resources/js/app.tsx`:

```js
import { createInertiaApp } from '@inertiajs/react';
import { echo } from '@inertiajs/react/echo';
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

createInertiaApp({
    live: echo(),
    // ...
});
```

Inertia подписывается на каналы и отписывается от них при переходах между страницами. Для приватных каналов и каналов присутствия требуется авторизация. Подробнее см. раздел [об авторизации подписок](broadcasting.md#authorizing-subscriptions) в руководстве по broadcasting.

Чтобы проверить обновление props по событиям локально, настройте [broadcasting](broadcasting.md#configuration) на работу с Reverb и запустите `laravel reverb:start` вместе с приложением и queue worker. Подробнее о запуске локального сервера читайте в [руководстве по WebSockets](websockets.md).

<a name="listen-on-one-channel"></a>
### Подписка на один канал

По умолчанию Inertia ждёт событие на всех каналах, в которые оно отправляется. Если `OrderUpdated` отправляется и в `orders.42`, и в `orders`, значение обновится при изменении любого заказа. Чтобы получать событие только из одного канала, передайте канал и событие в `LiveOn`. Достаточно нулевого значения типа события, поскольку `LiveOn` читает только его имя:

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}),
```

<a name="throttle-refreshes"></a>
### Ограничение частоты обновлений

По умолчанию клиент Inertia обновляет каждое значение по событиям не чаще одного раза в секунду. Чтобы изменить интервал для отдельного значения в props, добавьте вызов `.Throttle(...)` с нужной длительностью. Клиент объединяет события, полученные за этот интервал, в одно обновление:

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}).
	Throttle(5 * time.Second),
```

<a name="broadcast-new-values"></a>
### Отправка новых значений через broadcasting

По умолчанию каждая открытая вкладка, которая ждёт событие, отправляет на сервер запрос частичной перезагрузки. Это может вызвать всплеск трафика, если дашборд одновременно открыт в тысячах браузеров. Чтобы передавать обновлённые значения прямо в payload события, добавьте типу события метод `BroadcastProps`, который возвращает новые значения с именами props в качестве ключей:

```go
type OrderUpdated struct {
	OrderID int64  `json:"order_id"`
	Status  string `json:"status"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastProps() any {
	return map[string]any{"order": map[string]any{"id": e.OrderID, "status": e.Status}}
}
```

Клиент Inertia обновляет соответствующие props прямо в браузере без дополнительного HTTP-запроса. Значение, которое подписано на событие, но не передано в нём, обновляется обычной частичной перезагрузкой. Подробнее о payload события см. раздел [о настройке отправки событий](broadcasting.md#custom-broadcasts) в руководстве по broadcasting.

Клиент Inertia отправляет ID сокета страницы с каждым запросом. Поэтому если отправить событие с контекстом из [`broadcast.ToOthers`](broadcasting.md#dispatch-options), вкладка, в которой произошло изменение, не станет обновлять данные по этому событию.

> [!WARNING]
> Все подписанные на канал клиенты получают один и тот же payload. Отправляйте через broadcasting только те значения, которые разрешено видеть каждому из них, а данные отдельных пользователей обновляйте обычной частичной перезагрузкой.

<a name="error-pages"></a>
## Страницы ошибок

Когда возникает ошибка или посетитель запрашивает несуществующий URL, обычно нужно показать страницу ошибки в общем оформлении приложения. Укажите имя компонента страницы в поле `ErrorPage` структуры `inertia.Middleware`, чтобы рендерить ошибки этим компонентом Inertia. В новых приложениях в [`bootstrap/app.go`](#the-inertia-middleware) для этого задано `ErrorPage: "Error"`:

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
})
```

Компонент `Error` в `resources/js/pages/Error.tsx` получает общие props и значение `error` с кодом состояния `status` и сообщением `message` для вывода (`{"status": 404, "message": "Not Found"}`). Сообщение содержит стандартную фразу для этого кода, но при `403` передаётся сообщение самой ошибки (например, причина отказа со стороны policy). В ответ на запросы, ожидающие JSON, по-прежнему приходит JSON, а при ошибках сервера в [режиме отладки](errors.md#debug-mode) по-прежнему показывается страница отладки.

На маршрутах, где выполняется `inertia.Middleware`, этот компонент заменяет [HTML-представления ошибок](errors.md#error-pages). Если URL не соответствует ни одному маршруту, middleware маршрута не запускается. Поэтому в новых приложениях файл `routes/web.go` заканчивается [fallback-маршрутом](routing.md#fallback-routes), чтобы страницы `404` тоже отображались через компонент Inertia `Error`:

```go
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
})
```

<a name="rendering-an-error-as-a-page"></a>
### Отдельная страница для ошибки

Чтобы для определённого типа ошибки отобразить отдельную страницу Inertia, например страницу об отклонённом платеже по карте со ссылкой для обновления платёжных данных, добавьте этому типу [метод `Respond`](errors.md#errors-that-build-their-own-response), который рендерит страницу. Laravel отправит ответ, сформированный `Respond`, вместо рендеринга компонента `Error`:

```go
type CardDeclined struct {
	Code string
}

func (e *CardDeclined) Error() string {
	return "Your card was declined."
}

func (e *CardDeclined) Respond(r *web.Request) *web.Response {
	return inertia.Render("Billing/CardDeclined", inertia.Props{"code": e.Code}).
		WithStatus(http.StatusPaymentRequired)
}
```

<a name="expired-pages"></a>
### Страницы с истёкшим сроком действия

Если запрос не проходит [защиту от CSRF](csrf.md#how-laravel-protects-your-application), возникает ошибка с кодом `403` (`middleware.ErrCSRFTokenMismatch`). Современные браузеры при работе по HTTPS проходят проверку источника запроса. При обычном HTTP или в старом браузере проверка выявит несовпадение CSRF token, если сессия истекла, пока форма оставалась открытой. Защита от CSRF срабатывает до `inertia.Middleware`, поэтому Laravel рендерит встроенную страницу `403`, а клиент Inertia показывает её в модальном окне поверх формы.

Чтобы пользователю было проще продолжить работу, перенаправьте его обратно к форме и покажите уведомление. Напишите функцию наподобие `renderError` ниже и назначьте её [функцией `Render`](errors.md#rendering-errors) в опции `Errors` файла `bootstrap/app.go` (`Errors: web.Errors{Render: renderError}`):

```go
import (
	"errors"
	"net/http"

	"go.laravel.com/middleware"
	"go.laravel.com/web"
)

func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, middleware.ErrCSRFTokenMismatch) && r.Header.Get("X-Inertia") != "" {
		return web.Back().
			WithStatus(http.StatusSeeOther).
			With("status", "The page expired. Please try again.")
	}

	return nil
}
```

Сохраните все три части этой функции:

- Проверка `middleware.ErrCSRFTokenMismatch` через `errors.Is` ограничивает обработку ошибками проверки CSRF token. Остальные ответы с кодом `403`, например при отказе в доступе, по-прежнему отображаются как обычно.
- Проверка `X-Inertia` ограничивает перенаправление переходами через Inertia. Клиенты, ожидающие JSON, по-прежнему получают ответ `403` в JSON, а при отправке формы с другого сайта по-прежнему возвращается страница ошибки.
- Код `303` указывает браузеру перейти по новому адресу запросом `GET`. Поскольку `inertia.Middleware` ещё не выполнялся, Laravel не преобразовал `302` в `303` для запросов `PUT`, `PATCH` и `DELETE`. При ответе `302` браузер повторил бы исходный HTTP-метод.

При перенаправлении вызов `With` сохраняет уведомление как [одноразовые данные сессии](session.md#flash-data). Чтобы показать уведомление, прочитайте `status` из сессии в функции `share`. Целевая страница получает уведомление в `props.status`, минуя поле `flash`:

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		// The application's name and user...
		"status": r.Session().Get("status"),
	}, nil
}
```

Если вы хотите обработать истечение срока действия формы на фронтенде и оставить пользователя на странице с несохранёнными данными, подпишитесь на событие `httpException` Inertia в `resources/js/app.tsx` и проверьте заголовок `X-CSRF-Error`. Laravel отправляет его при несовпадении CSRF token:

```tsx
import { router } from "@inertiajs/react";

router.on("httpException", (event) => {
	if (event.detail.response.headers["x-csrf-error"] === "token-mismatch") {
		event.preventDefault();
		// Show a notice or dialog prompting the user to refresh...
	}
});
```

<a name="history-encryption"></a>
## Шифрование истории

Inertia использует состояние истории браузера как cache для props каждой страницы. Это позволяет по кнопке «Назад» мгновенно восстанавливать предыдущие страницы без запроса к серверу. Однако после выхода пользователя из системы кто-то может нажать эту кнопку и увидеть закрытые страницы из его сессии. Чтобы этого избежать, задайте `EncryptHistory` в `inertia.Middleware` в файле `bootstrap/app.go`:

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

Затем вызовите `inertia.ClearHistory(r)` в обработчике [выхода пользователя из системы](authentication.md#logging-out). Inertia удалит ключ шифрования, и браузер больше не сможет расшифровать ранее посещённые страницы при нажатии кнопки «Назад».

Если нужно шифровать только определённые страницы (например, страницы счетов и оплаты), оставьте `EncryptHistory` выключенным и вызывайте `inertia.EncryptHistory(r)` в обработчиках этих страниц:

```go
inertia.EncryptHistory(r)

return inertia.Render("Billing/Invoices", inertia.Props{"invoices": invoices})
```

Если вы включили `EncryptHistory` глобально в `inertia.Middleware`, для отдельной страницы его можно отключить, передав `false`:

```go
inertia.EncryptHistory(r, false)

return inertia.Render("Pricing")
```

Шифрование истории использует Web Crypto API браузера, доступный только по HTTPS и на `localhost`.

<a name="asset-versioning"></a>
## Версии ассетов

После deploy новых ассетов фронтенда у пользователей, которые уже открыли приложение, продолжает работать прежний JavaScript. При следующем переходе Inertia обнаруживает несовпадение версий и полностью перезагружает страницу, чтобы подгрузить новые ассеты.

По умолчанию Laravel вычисляет версию ассетов как хеш манифеста сборки Vite. В большинстве приложений этого достаточно. Чтобы использовать собственную версию ассетов (например, commit релиза в Git), верните её из функции `Version` структуры `inertia.Middleware`:

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
	Version:   func(r *web.Request) string { return os.Getenv("RELEASE") },
})
```

<a name="server-side-rendering"></a>
## Серверный рендеринг

Без серверного рендеринга при первой загрузке страницы браузер получает пустой корневой контейнер. Он остаётся пустым, пока браузер не загрузит и не выполнит собранный JavaScript-код. При серверном рендеринге (SSR) исходный HTML формируется на сервере. Браузеры и поисковые системы сразу получают полную разметку.

По умолчанию SSR отключён. Включите его в `.env`:

```ini
INERTIA_SSR=true
```

При локальной разработке Vite рендерит страницы по запросу, пока выполняется `npm run dev`. В production выполните сборку для SSR командой `npm run build:ssr` и запустите SSR-сервер рядом с приложением командой `node bootstrap/ssr/app.js`. Laravel отправляет каждую страницу на SSR-сервер по адресу `http://127.0.0.1:13714`. Если SSR-сервер работает по другому адресу, укажите этот адрес в `INERTIA_SSR_URL`.

Если SSR-сервер недоступен или страницу не удаётся отрендерить, Laravel записывает сведения об ошибке в log и возвращается к обычному рендерингу на клиенте.

> [!NOTE]
> При deploy в [Laravel Cloud](https://laravel.com/cloud) платформа может собрать и запустить за вас SSR-сервер Inertia. Управлять отдельным сервером не потребуется.

<a name="inspecting-requests-with-devtools"></a>
## Просмотр запросов с помощью DevTools

В [расширении Inertia DevTools](https://laravel.com/inertia/docs/devtools) можно посмотреть, какие props и код состояния вернулись при переходе и какому маршруту соответствовал запрос. Чтобы начать запись, задайте `INERTIA_DEVTOOLS_ENABLED=true` в `.env` и перезапустите приложение. Откройте приложение по адресу `localhost` или `127.0.0.1`, затем выберите вкладку **Inertia** в инструментах разработчика браузера.

Laravel ведёт запись только при `APP_ENV=local` и только если браузер подключается через loopback-интерфейс. Последние записи хранятся в памяти. Тела запросов и заголовки с учётными данными в них не попадают. Чтобы увидеть подробности на стороне клиента, например группировку переходов, запустите сервер разработки Vite.

Если вы открываете локальное приложение через другой хост, например через туннель или в удалённой среде разработки, укажите этот хост в `INERTIA_DEVTOOLS_HOSTS`. Несколько хостов разделяйте запятыми. Шаблон `*.example.com` соответствует всем поддоменам `example.com`. При `APP_ENV=local` Laravel записывает запросы к указанным хостам с любого адреса:

```ini
INERTIA_DEVTOOLS_HOSTS=*.ngrok.app
```

<a name="testing-pages"></a>
## Тестирование страниц

В [HTTP-тестах](testing.md) вызывайте `AssertInertia`, чтобы проверить, какой компонент страницы отрендерился. Для проверки его props вызывайте `AssertProp`. Например, следующий тест отправляет запрос к [именованному маршруту](testing.md#named-routes) `users.show` и проверяет наличие имени пользователя и отсутствие пароля на странице:

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTheUserPageShowsTheUser(t *testing.T) {
	client := tests.New(t)

	user := client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.GetRoute("users.show", &user).
		AssertOK().
		AssertInertia("Users/Show").
		AssertProp("user.name", "Taylor").
		AssertPropMissing("user.password")
}
```

В путях к значениям в props можно использовать точечную нотацию (`user.name` или `users.0.name`). `AssertProp` сравнивает фактическое значение с JSON-представлением ожидаемого значения, поэтому можно передать структуру, map или slice. `AssertInertia` также проверяет, существует ли соответствующий файл страницы в `resources/js/pages`. Если в имени компонента опечатка, тест завершится ошибкой.

Чтобы проверить количество элементов списка или полей объекта без сравнения каждого значения, используйте `AssertPropCount`. Например, создав три поста, можно проверить, что все три появились на странице списка:

```go
client.Get("/posts").
	AssertInertia("Posts/Index").
	AssertPropCount("posts", 3)
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertInertia(component)` | Компонент страницы. |
| `AssertProp(path, want)`, `AssertPropMissing(path)` | Значение в props или его отсутствие у страницы. |
| `AssertPropCount(path, n)` | Количество элементов списка или полей объекта. |
| `AssertDeferred(props...)` | Что страница загружает каждое указанное значение после рендеринга. |
| `AssertFlash(path, want)` | [Одноразовые данные](#flash-data) страницы. |
| `AssertInertiaMatches(check)` | Props через [цепочки assertion для JSON](testing.md#fluent-json-assertions), как показано ниже в разделе [«Assertion для вложенных props»](#scoping-assertions). |
| `AssertTitle(text)`, `AssertMeta(name, content)` | [Метаданные страницы](head.md#testing-the-head). |

Иногда на следующем шаге теста нужно использовать значение из props, например перейти по ссылке-приглашению. Декодируйте это значение через `Prop[T]` или прочитайте [одноразовые данные](#flash-data) страницы через `Flash[T]` (например, новый token API, который страница показывает один раз):

```go
link := client.Get("/events/7").AssertOK().Prop[string]("inviteLink")

client.Get(link).AssertOK()
```

<a name="scoping-assertions"></a>
### Assertion для вложенных props

Чтобы проверить вложенные props, передайте функцию в `AssertInertiaMatches` и перейдите внутрь вложенного объекта через `Scope`. Пути внутри функции задаются относительно выбранного значения. Используйте `First`, чтобы перейти к первому элементу списка, и `Each`, чтобы проверить каждый элемент:

```go
client.Get("/posts").AssertInertia("Posts/Index").AssertInertiaMatches(func(props *webtest.JSON) {
	props.Count("posts", 2).
		First("posts", func(post *webtest.JSON) {
			post.Equals("title", "Hello").
				Where("views", func(views int) bool { return views > 10 }).
				Scope("author", func(author *webtest.JSON) { author.Equals("name", "Taylor").Etc() })
		}).
		Each("posts", func(post *webtest.JSON) { post.Has("id").Missing("author.email").Etc() })
})
```

Проверка вложенного объекта завершается ошибкой, если хотя бы одно его поле осталось без проверки. Так можно обнаружить неожиданные данные на странице, например адрес электронной почты пользователя в общедоступном списке. Вызовите `Etc` в конце проверки объекта, чтобы разрешить любые оставшиеся поля без отдельных проверок. На верхнем уровне можно оставлять props без проверки, в том числе `errors` и общие props всех страниц.

<a name="testing-partial-reloads"></a>
### Тестирование частичной перезагрузки

Чтобы проверить поведение страницы при [частичной перезагрузке](#lazy-deferred-and-other-props), перезагрузите страницу прямо из результата проверки. `ReloadOnly` запрашивает только указанные props, как `router.reload({ only: [...] })`. `ReloadExcept` запрашивает все props, кроме указанных, а `Reload` перезагружает страницу целиком. При каждой перезагрузке передаются cookie и вошедший пользователь тестового клиента:

```go
page := client.Get("/posts/1").AssertPropMissing("reviews")

page.ReloadOnly("reviews").AssertProp("reviews.0.rating", 5)

page.ReloadExcept("reviews").AssertProp("post.id", 1).AssertPropMissing("reviews")
```

Чтобы имитировать загрузку [отложенных props](#deferred-props) браузером после первого рендеринга, вызовите `LoadDeferredProps`. Чтобы загрузить только определённые группы отложенных props, вызовите `LoadDeferredGroups`:

```go
page := client.Get("/dashboard").AssertDeferred("stats").AssertPropMissing("stats")

page.LoadDeferredProps().AssertProp("stats.visits", 120)

page.LoadDeferredGroups("sidebar").AssertProp("teams.0.name", "Laravel")
```
