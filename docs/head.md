# Метаданные страницы

- [Введение](#introduction)
- [Рендеринг метаданных](#rendering-the-head)
    - [В представлениях](#in-views)
    - [На страницах Inertia](#in-inertia-pages)
- [Настройка значений по умолчанию](#setting-defaults)
    - [Заголовки](#titles)
    - [Страницы ошибок](#error-pages)
- [Метаданные маршрутов](#metadata-for-routes)
- [Метаданные отдельной страницы](#metadata-for-a-page)
    - [Как объединяются слои](#how-layers-combine)
- [Open Graph и Twitter](#open-graph-and-twitter)
- [Иконки, подсказки браузеру и другие теги](#icons-hints-and-other-tags)
- [Структурированные данные](#structured-data)
- [Тестирование метаданных](#testing-the-head)

<a name="introduction"></a>
## Введение

Когда кто-то находит пост вашего блога в результатах поиска или делится ссылкой на него в чате, заголовок, описание и изображение для предпросмотра берутся из `<head>` страницы. Поисковые роботы и сервисы предпросмотра ссылок читают первый HTML-ответ ещё до выполнения JavaScript, поэтому эти теги нужно сформировать на сервере. Пакет `head` формирует метаданные страницы на сервере как для [представлений](views.md), так и для страниц [Inertia](inertia.md).

Метаданные описываются структурой `head.Head`. Приложение задаёт значения по умолчанию для всех страниц, маршруты могут добавлять неизменные метаданные, а обработчики перед возвратом ответа объединяют их с метаданными, которые зависят от запроса. В следующем примере обработчик берёт заголовок и описание поста из полей его модели.

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{Title: post.Title, Description: post.Summary})

	return web.View("posts.show", post)
}
```

<a name="rendering-the-head"></a>
## Рендеринг метаданных

В новых приложениях метаданные уже выводятся в корневом представлении Inertia. Если вы создаёте макет для своих представлений, выводите метаданные и в нём.

<a name="in-views"></a>
### В представлениях

Вызовите `head` внутри элемента `<head>` макета, сразу после тегов, одинаковых для всех страниц, например `charset` и `viewport`.

```html
<!-- resources/views/layout.html -->

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    {{head}}
    {{vite "resources/css/app.css"}}
</head>
```

Теги формируются вместе с представлением, поэтому вызовите `head.Merge` до того, как обработчик вернёт ответ. Подключайте таблицы стилей и скрипты после `{{head}}` с помощью [`vite`](templates.md#assets-with-vite).

Представление может задать собственный заголовок, передав его в `head`, как в примере `{{head "Users"}}`. Laravel подставит этот заголовок в [шаблон заголовка](#titles) и использует его вместо заголовка, который задал обработчик. Как задать заголовок страницы внутри макета, описано в разделе о [макетах](templates.md#layouts) руководства по шаблонам.

<a name="in-inertia-pages"></a>
### На страницах Inertia

[Корневое представление](inertia.md#the-root-view) Inertia выводит теги через `{{.Head}}` вместо `head`. Laravel также передаёт теги страницы в свойстве `head` среди props, чтобы клиент Inertia обновлял метаданные документа при переходах между страницами. В новых приложениях это поведение включает опция `serverHead` в `resources/js/app.tsx`.

```ts
createInertiaApp({
    serverHead: true,
    // ...
});
```

Не задавайте клиентский callback `title` в Inertia, поскольку Laravel уже применяет [шаблон заголовка](#titles) на сервере. Задавайте заголовки, описания и теги для соцсетей через `head.Merge`, а компонент Inertia `<Head>` используйте для тегов, которые сервер не выводит. Если заголовок задан обоими способами, после гидратации страницы клиент заменит серверный `<title>`, а поисковые роботы по-прежнему будут читать заголовок, сформированный на сервере.

При [частичной перезагрузке](inertia.md#lazy-deferred-and-other-props), например `router.reload({ only: ['reviews'] })`, свойство `head` не передаётся, поэтому теги страницы сохраняются, пока остальные props обновляются.

<a name="setting-defaults"></a>
## Настройка значений по умолчанию

По умолчанию Laravel добавляет название приложения к заголовку каждой страницы. Например, получается `About · Laravel`. В большинстве приложений каждой странице также нужны описание по умолчанию, каноническая ссылка и теги для соцсетей. Чтобы задать эти значения, укажите для опции `Head` в файле `bootstrap/app.go` конфигурацию `head.Config`.

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/head"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Head: head.Config{
			Defaults: head.Head{
				Description: "Build something great.",
				Canonical:   head.CurrentURL(),
				Type:        "website",
				SiteName:    "Laravel",
				TwitterCard: "summary_large_image",
			},
		},
	}
}
```

`head.CurrentURL()` формирует тег `<link rel="canonical">` для текущего URL без строки запроса. Поэтому у `/posts?utm_source=news` и `/posts` один канонический URL. Чтобы сохранить отдельные параметры строки запроса, например номер страницы списка, перечислите их по имени, как в вызове `head.CurrentURL("page")`. Чтобы указать другой URL, вызовите `head.CanonicalURL("/posts/1")`.

<a name="titles"></a>
### Заголовки

Laravel формирует заголовки по шаблону, подставляя заголовок страницы вместо `%s`. Шаблон по умолчанию состоит из `%s · ` и названия приложения. Поэтому для страницы с заголовком `About` получится `About · Laravel`. Если у страницы нет заголовка, выводится только название приложения. Если в настройках по умолчанию задан `Title`, его значение выводится в указанном виде, без шаблона.

Чтобы настроить шаблон для всех страниц или для [группы маршрутов](#metadata-for-routes), например для раздела администрирования, задайте `TitleTemplate`. Если заголовок отдельной страницы нужно вывести в указанном виде, передайте вместе с ним шаблон `"%s"`.

```go
Defaults: head.Head{
	TitleTemplate: "%s | Laravel News",
},
```

```go
head.Merge(r, head.Head{Title: "Laravel News: Every update in one place", TitleTemplate: "%s"})
```

<a name="error-pages"></a>
### Страницы ошибок

По умолчанию заголовок каждой страницы ошибки берётся из текстового описания кода состояния. Пример такого заголовка — `Not Found · Laravel`. Чтобы поисковые системы не индексировали страницы ошибок, а у страницы `404` было более понятное описание, задайте в `head.Config` функцию `Errors`. Laravel передаёт ей код состояния ответа, а она возвращает метаданные страницы ошибки.

```go
Head: head.Config{
	Errors: func(status int) head.Head {
		if status == http.StatusNotFound {
			return head.Head{
				Robots:      "noindex, follow",
				Description: "The page you are looking for could not be found.",
			}
		}

		return head.Head{Robots: "noindex, follow"}
	},
},
```

Метаданные ошибки имеют приоритет над любыми метаданными маршрута или обработчика и применяются к [представлениям ошибок](errors.md#error-pages) и к [странице ошибки Inertia](inertia.md#error-pages). Если ваша [функция `Render`](errors.md#rendering-errors) формирует собственную страницу ошибки, вызовите `head.ErrorPage(r, status)` перед возвратом ответа, чтобы страница получила те же метаданные. Каноническая ссылка появится на странице ошибки только в том случае, если вы задали её в метаданных ошибки.

<a name="metadata-for-routes"></a>
## Метаданные маршрутов

Если метаданные страницы никогда не меняются, привяжите `head.Head` прямо к маршруту или группе маршрутов методом `WithHead` в файле `routes/web.go`. Так можно задать заголовок страницы контактов или правило для поисковых роботов во всём разделе администрирования.

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/head"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.View("/contact", "contact", nil).
		WithHead(head.Head{Title: "Contact Us", Description: "Get in touch."})

	admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

	admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
}
```

Если один и тот же тег задан во вложенных группах или в маршруте, Laravel берёт значение с наиболее узкой областью действия. Метаданные маршрута имеют приоритет над метаданными его группы, а метаданные внутренней группы — над метаданными внешней.

<a name="metadata-for-a-page"></a>
## Метаданные отдельной страницы

Большинство метаданных зависит от текущего запроса. Например, у каждого поста свои заголовок и изображение. Вызовите `head.Merge` в обработчике или middleware до того, как будет сформирован ответ, и передайте в него `r`. Функция, которую вызывает обработчик, тоже может объединять метаданные, передав дальше полученный от него `ctx`. За один запрос можно вызвать `head.Merge` несколько раз. Значения из более поздних вызовов имеют приоритет над более ранними.

В следующем примере обработчик задаёт изображение поста для Open Graph по значениям из столбцов `image_url` и `image_alt` и скрывает неопубликованные черновики от поисковых систем.

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: post.Title,
		Type:  "article",
		Images: []head.Image{
			{URL: post.ImageURL, Alt: post.ImageAlt, Width: 1200, Height: 630},
		},
	})

	if post.PublishedAt == nil {
		head.Merge(r, head.Head{Robots: "noindex, nofollow"})
	}

	return web.View("posts.show", post)
}
```

Если несколько обработчиков описывают одну и ту же модель, можно определить рядом с её полями метод, который возвращает её `head.Head`, а в обработчике передавать результат этого метода в `head.Merge`.

```go
func (p Post) Head() head.Head {
	return head.Head{Title: p.Title, Description: p.Summary}
}
```

```go
head.Merge(r, post.Head())
```

<a name="how-layers-combine"></a>
### Как объединяются слои

Laravel объединяет метаданные из шести слоёв. Ниже они перечислены в порядке возрастания приоритета.

1. Название приложения, которое используется, если заголовок не задан.
2. Значения по умолчанию из `head.Config`, заданные в `bootstrap/app.go`.
3. Метаданные групп маршрутов, затем метаданные самого маршрута.
4. Все вызовы `head.Merge` во время обработки запроса в порядке их выполнения.
5. Заголовок, который представление передаёт в `head`, например `{{head "Users"}}`.
6. На страницах ошибок — текстовое описание кода состояния в качестве заголовка, затем метаданные из функции `Errors`.

Для каждого поля (`Title`, `Description` и так далее) Laravel берёт значение из слоя с наивысшим приоритетом среди тех, где поле задано. Значения остальных полей из менее приоритетных слоёв сохраняются. Например, если обработчик задаёт только заголовок, описание из маршрута сохраняется. Значения `Meta`, `Links`, `ThemeColors`, `Icons`, `Preconnect`, `Preloads` и `Feeds` из разных слоёв объединяются. Более приоритетный слой заменяет совпадающие записи, например записи `Meta` с одинаковым именем, записи `ThemeColor` с одинаковым медиазапросом или ссылки с одинаковыми `Rel` и `Hreflang`. Значение `Images` для страницы заменяет изображения из менее приоритетных слоёв. Поэтому фотография поста не выводится вместе с изображением для соцсетей, заданным по умолчанию для сайта.

<a name="open-graph-and-twitter"></a>
## Open Graph и Twitter

Когда кто-то делится ссылкой в соцсети или мессенджере, предпросмотр ссылки строится по тегам Open Graph и Twitter Card со страницы. Пример ниже показывает вызов `head.Merge` в обработчике `/posts/1` с учётом [заданных ранее значений по умолчанию](#setting-defaults).

```go
head.Merge(r, head.Head{
	Title:       "Introducing head metadata",
	Description: "Titles and social tags for every page.",
	Images:      []head.Image{{URL: "/images/social.jpg", Alt: "Introducing head metadata"}},
})
```

Вот какие теги появятся в `<head>` документа.

```html
<title>Introducing head metadata · Laravel</title>
<meta name="description" content="Titles and social tags for every page.">
<link rel="canonical" href="https://example.com/posts/1">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:title" content="Introducing head metadata · Laravel">
<meta property="og:description" content="Titles and social tags for every page.">
<meta property="og:image" content="https://example.com/images/social.jpg">
<meta property="og:image:alt" content="Introducing head metadata">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing head metadata · Laravel">
<meta name="twitter:description" content="Titles and social tags for every page.">
<meta name="twitter:image" content="https://example.com/images/social.jpg">
<meta name="twitter:image:alt" content="Introducing head metadata">
```

Если на странице задано хотя бы одно поле Open Graph, например `Type`, для `og:title` и `og:description` по умолчанию берутся заголовок и описание страницы. Точно так же, если задано поле `TwitterCard`, теги Twitter по умолчанию берут значения из Open Graph. Чтобы задать для соцсетей другой текст, укажите тег в `Meta`. Запись в `Meta` всегда имеет приоритет над этими значениями по умолчанию, а теги Twitter используют заданные вами значения `og:title`, `og:description` или `og:image`.

```go
head.Merge(r, head.Head{Meta: map[string]string{"og:title": "Read this first"}})
```

Относительные пути к изображениям, например `/images/social.jpg`, преобразуются в абсолютные URL, потому что роботам соцсетей нужны полные URL.

<a name="icons-hints-and-other-tags"></a>
## Иконки, подсказки браузеру и другие теги

Браузеры также читают из `<head>` данные об иконках сайта, цветах темы, ресурсах для предварительной загрузки и лентах RSS или Atom. В большинстве приложений эти параметры достаточно один раз задать в `Head.Defaults` в файле `bootstrap/app.go`.

```go
Head: head.Config{
	Defaults: head.Head{
		ThemeColors: []head.ThemeColor{
			{Color: "#ffffff"},
			{Color: "#111827", Media: head.Dark},
		},
		Icons: []head.Icon{
			{Href: "/favicon.svg", Type: "image/svg+xml"},
			head.AppleTouchIcon("/apple-touch-icon.png", "180x180"),
		},
		Manifest:   "/site.webmanifest",
		Preconnect: []string{"https://fonts.bunny.net"},
		Preloads: []head.Preload{
			{Href: "/fonts/inter.woff2", As: "font", Type: "font/woff2"},
		},
		Feeds: []head.Feed{
			head.Atom("/feed.atom", "Laravel Atom"),
		},
	},
},
```

Для записей в `Preloads` с `As: "font"` Laravel автоматически добавляет атрибут `crossorigin`, если вы явно не задали `CrossOrigin`. Браузеры всегда запрашивают шрифты при предварительной загрузке в режиме CORS. Для лент RSS используйте `head.RSS` вместо `head.Atom`.

Если для тега `<meta>` нет отдельного поля, как в случае с автором статьи, добавьте его в `Meta` по имени. Для имён Open Graph, например `og:locale` и `article:author`, используется атрибут `property`, а для остальных имён — атрибут `name`.

```go
head.Merge(r, head.Head{Meta: map[string]string{
	"article:author": post.Author,
	"twitter:site":   "@laravelphp",
}})
```

Чтобы добавить любой другой тег `<link>`, например ссылку на версию страницы на другом языке или на описание OpenSearch, внесите соответствующую запись в `Links`.

```go
head.Merge(r, head.Head{Links: []head.Link{
	{Rel: "alternate", Href: "/fr/posts", Hreflang: "fr"},
	{Rel: "search", Href: "/opensearch.xml", Type: "application/opensearchdescription+xml", Title: "Search"},
}})
```

На страницах с пагинацией передайте paginator в `head.Paginated`. Эта функция сохраняет параметр страницы из paginator (`page` или `cursor`) в каноническом URL и добавляет теги `<link rel="prev">` и `<link rel="next">`, если есть соответствующие соседние страницы.

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest("published_at").Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Paginated(posts))

	return web.View("posts.index", posts)
}
```

<a name="structured-data"></a>
## Структурированные данные

Поисковые системы читают структурированные данные JSON-LD, чтобы показывать расширенные результаты поиска. Например, рядом со ссылкой на товар в выдаче могут появиться его цена и сведения о наличии. Добавьте данные в поле страницы `Schemas`, и каждая схема будет выведена отдельным тегом `<script type="application/ld+json">`. Пакет `head/jsonld` содержит типы для `Article`, `BlogPosting`, `Product`, `Offer`, `Brand`, `Breadcrumbs`, `FAQ`, `Organization`, `Person`, `WebPage` и `WebSite`.

```go
package products

import (
	"go.laravel.com/head"
	"go.laravel.com/head/jsonld"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r, "product")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: product.Name,
		Schemas: []head.Schema{
			jsonld.Product{
				Name: product.Name,
				Offers: &jsonld.Offer{
					Price:        product.Price,
					Currency:     "USD",
					Availability: jsonld.InStock,
				},
			},
			jsonld.Breadcrumbs{
				{Name: "Home", URL: "https://example.com"},
				{Name: "Shop", URL: "https://example.com/shop"},
			},
		},
	})

	return web.View("products.show", product)
}
```

В отличие от других полей, схемы каждого слоя дополняют схемы менее приоритетных слоёв. Поэтому сайт можно описать один раз с помощью `jsonld.WebSite` в [настройках по умолчанию](#setting-defaults), а на каждой странице добавить свои схемы.

Для любого другого типа schema.org используйте `jsonld.Thing` и укажите тип в поле `@type`, как в примере `jsonld.Thing{"@type": "Recipe", "name": "Pancakes"}`. Если один и тот же собственный тип схемы используется в разных частях приложения, объявите для своей структуры метод `SchemaType`.

```go
type JobPosting struct {
	Title    string `json:"title"`
	Location string `json:"jobLocation,omitzero"`
}

func (JobPosting) SchemaType() string { return "JobPosting" }
```

Исключайте пустые поля с помощью `omitzero`, как у поля `Location`, чтобы не отправлять пустые строки или `nil`. Если в схеме есть пустое значение, сервер вернёт ответ с кодом `500`. В [режиме отладки](errors.md#debug-mode) на странице ошибки будет указан путь к этому значению.

<a name="testing-the-head"></a>
## Тестирование метаданных

В [HTTP-тестах](testing.md) одни и те же assertion подходят для представлений и страниц Inertia. В первом случае они проверяют `<head>` HTML-ответа, во втором — свойство `head` среди props страницы Inertia.

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestPostPagesHaveSocialTags(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts/1").AssertOK().
		AssertTitle("Hello World · Laravel").
		AssertMeta("og:title", "Hello World · Laravel").
		AssertLink("canonical", "http://example.com/posts/1").
		AssertMetaMissing("robots")
}
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertTitle(text)` | В метаданных есть ровно один тег `<title>`, и его текст совпадает с заданным. |
| `AssertMeta(name, content)` | Тег `<meta>` с заданным `name` или `property` содержит ожидаемое значение. |
| `AssertMetaMissing(name)` | В метаданных нет тега `<meta>` с заданным `name` или `property`, например с именем `robots`. |
| `AssertLink(rel, href)` | Есть тег `<link>` с заданными `rel` и URL. |
| `AssertLinkMissing(rel)` | В метаданных нет тега `<link>` с заданным `rel`, например `canonical` на странице ошибки. |
| `AssertSchema(type)` | Есть схема JSON-LD с заданным `@type`, например `Product`. |

Чтобы убедиться, что при [частичной перезагрузке](inertia.md#testing-partial-reloads) свойство `head` отсутствует в props, перезагрузите страницу и проверьте это вызовом `AssertPropMissing("head")`.

```go
func TestReviewsReloadWithoutTheHead(t *testing.T) {
	client := tests.New(t)

	client.Get("/products/1").ReloadOnly("reviews").AssertPropMissing("head")
}
```
