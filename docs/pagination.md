# База данных: пагинация

- [Введение](#introduction)
- [Основы работы](#basic-usage)
    - [Пагинация результатов запроса](#paginating-query-results)
    - [Пагинация моделей](#paginating-models)
    - [Пагинация по курсору](#cursor-pagination)
    - [Методы paginator](#paginator-methods)
    - [Настройка URL пагинации](#customizing-pagination-urls)
    - [Несколько paginator на одной странице](#multiple-paginators-per-page)
    - [Получение конкретной страницы](#fetching-a-specific-page)
    - [Создание paginator вручную](#manually-creating-a-paginator)
- [Отображение результатов пагинации](#displaying-pagination-results)
    - [Преобразование результатов в JSON](#converting-results-to-json)
    - [Отображение ссылок в представлениях](#rendering-links-in-views)
    - [Отображение ссылок в Inertia](#rendering-links-with-inertia)
    - [Бесконечная прокрутка](#infinite-scroll)

<a name="introduction"></a>
## Введение

По мере роста приложения возвращать всю таблицу базы данных в одном ответе быстро становится непрактично. В Laravel paginator работает с [конструктором запросов](queries.md) и [моделями](models.md) без дополнительной настройки. В обработчике `r.Page` читает номер текущей страницы из параметра запроса `page`. Метод запроса `Paginate` выбирает только строки этой страницы и строит ссылки на соседние страницы. Из обработчика API можно вернуть paginator в формате JSON, передать его странице [Inertia](inertia.md) или вывести его ссылки в [представлении](views.md).

<a name="basic-usage"></a>
## Основы работы

<a name="paginating-query-results"></a>
### Пагинация результатов запроса

Чтобы разбить результаты запроса на страницы, вызовите `Paginate`, передайте ему HTTP-запрос и нужную страницу, а в квадратных скобках укажите тип строки результата. Вызов `r.Page(15)` читает номер страницы из параметра запроса `page` и задаёт размер страницы в 15 строк. Всегда задавайте сортировку в запросе, чтобы при повторных запросах строки попадали на те же страницы. Например, этот обработчик возвращает по 15 подписчиков на страницу в формате JSON:

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Subscriber struct {
	ID    int64  `json:"id"`
	Email string `json:"email"`
}

func Index(r *web.Request) *web.Response {
	subscribers, err := db.Table("subscribers").OrderBy("email").Paginate[Subscriber](r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(subscribers)
}
```

`Paginate` возвращает `*pagination.Paginator[Subscriber]`. В обработчике можно вернуть paginator в формате JSON, передать его в представление или вызвать его методы, чтобы получить строки текущей страницы, итоговые значения и URL для перехода между страницами (полный список см. в разделе [«Методы paginator»](#paginator-methods)):

```go
for _, subscriber := range subscribers.Items() {
	fmt.Println(subscriber.Email)
}

page := subscribers.CurrentPage()
total := subscribers.Total()
nextURL := subscribers.NextPageURL()
```

Чтобы определить число страниц, `Paginate` выполняет второй запрос и подсчитывает все строки, которые удовлетворяют условиям. Если для перехода между страницами достаточно ссылок «Назад» и «Далее», используйте `SimplePaginate`. Он возвращает `SimplePaginator` и позволяет обойтись без запроса на подсчёт строк в больших таблицах:

```go
subscribers, err := db.Table("subscribers").OrderBy("id").SimplePaginate[Subscriber](r, r.Page(15))
```

<a name="paginating-models"></a>
### Пагинация моделей

Результаты запроса к модели тоже можно разбить на страницы. Каждая строка результата уже представлена моделью, поэтому при вызове `Paginate` квадратные скобки не нужны. Например, этот обработчик использует модель `Post` из [руководства по моделям](models.md) и выводит опубликованные посты, начиная с самых свежих:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().
		WhereNotNull("published_at").
		Latest("published_at").
		Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

При пагинации запроса к модели все отношения, переданные в [`With`](model-relationships.md#eager-loading), загружаются жадно, как и при вызове `Get`. Чтобы преобразовать каждую модель перед возвратом paginator, например в структуру ответа с меньшим числом полей, вызовите `Map`. Он возвращает новый paginator, в котором вместо каждого элемента стоит результат вызова вашей функции. Номера страниц и ссылки сохраняются:

```go
type PostSummary struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
}

summaries := posts.Map(func(post models.Post) PostSummary {
	return PostSummary{ID: post.ID, Title: post.Title}
})
```

<a name="cursor-pagination"></a>
### Пагинация по курсору

`Paginate` и `SimplePaginate` пропускают строки через конструкцию SQL `offset`. Чтобы отдать страницу с большим номером, база данных всё равно должна прочитать и отбросить все пропущенные строки. Если во время просмотра результатов в таблицу добавятся новые записи, строки сдвинутся и некоторые могут попасть на две соседние страницы.

`CursorPaginate` решает обе проблемы. Он кодирует значения столбцов сортировки из последней строки страницы в непрозрачный параметр запроса `cursor`. Следующий запрос начнёт выборку сразу после этой строки. В обработчике `r.Page` читает курсор из запроса. Метод `CursorPaginate` возвращает `CursorPaginator`:

```go
posts, err := model.Query[models.Post]().
	Latest("created_at").
	Latest("id").
	CursorPaginate(r, r.Page(15))
```

Например, чтобы получить страницу 500, `Paginate` просит базу данных прочитать и отбросить 7 485 строк:

```sql
select * from posts order by created_at desc, id desc limit 15 offset 7485
```

`CursorPaginate`, напротив, запрашивает строки после курсора предыдущей страницы. Индекс по столбцам сортировки позволяет найти их сразу. Метод читает одну дополнительную строку, чтобы определить, есть ли следующая страница:

```sql
select * from posts
where (created_at < ? or (created_at = ? and (id < ?)))
order by created_at desc, id desc
limit 16
```

Для лент, бесконечной прокрутки и больших таблиц мы рекомендуем пагинацию по курсору. Такой paginator даёт ссылки только на предыдущую и следующую страницы. Если вы выводите ссылки с номерами страниц, используйте `Paginate`.

Сортируйте по сочетанию столбцов, которое однозначно определяет каждую строку, например сначала по метке времени, затем по ID. Если сортировка в запросе не задана, страницы формируются в порядке `id`. Столбцы сортировки не могут содержать `NULL`.

<a name="paginator-methods"></a>
### Методы paginator

У всех paginator (`Paginator`, `SimplePaginator` и `CursorPaginator`) есть следующие методы:

| Метод | Описание |
| --- | --- |
| `Items()` | Возвращает элементы текущей страницы. |
| `PerPage()` | Возвращает число элементов на страницу. |
| `HasMorePages()` | Сообщает, есть ли следующая страница. |
| `PreviousPageURL()`, `NextPageURL()` | Возвращают URL предыдущей или следующей страницы. Если такой страницы нет, возвращают `""`. |
| `Map(fn)` | Возвращает новый paginator, где вместо каждого элемента текущей страницы стоит результат вызова `fn`. |
| `WithQueryString()`, `Appends(values)`, `WithPath(path)` | Возвращают новый paginator с настроенными URL пагинации. |

У paginator на основе смещения (`Paginator` и `SimplePaginator`) есть ещё два метода:

| Метод | Описание |
| --- | --- |
| `CurrentPage()` | Возвращает номер текущей страницы. Нумерация начинается с 1. |
| `URL(page)` | Возвращает URL страницы с указанным номером. |

У `Paginator` (его возвращает `Paginate`) есть дополнительные методы, которые опираются на общее число строк:

| Метод | Описание |
| --- | --- |
| `Total()` | Возвращает общее число строк, которые удовлетворяют условиям, на всех страницах. |
| `LastPage()` | Возвращает номер последней страницы. |
| `Links()` | Возвращает ссылки на страницы для отображения в том же виде, в каком они хранятся в массиве JSON `links`. |
| `OnEachSide(count)` | Возвращает новый paginator, у которого в `Links` по `count` ссылок с каждой стороны от текущей страницы. |

У `CursorPaginator` (его возвращает `CursorPaginate`) есть дополнительные методы для работы с курсором:

| Метод | Описание |
| --- | --- |
| `PreviousCursor()`, `NextCursor()` | Возвращают курсор предыдущей или следующей страницы. Если такой страницы нет, возвращают нулевое значение курсора. |
| `OnFirstPage()` | Сообщает, является ли текущая страница первой. |

<a name="customizing-pagination-urls"></a>
### Настройка URL пагинации

По умолчанию URL страниц строятся на основе URL текущего запроса. К нему добавляется только параметр `page`, как в `https://example.com/users?page=2`. Остальные параметры запроса отбрасываются, поэтому при переходе на вторую страницу теряются поисковый запрос и выбранный порядок сортировки. Чтобы сохранить всю строку запроса, вызовите `WithQueryString`:

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.WithQueryString())
```

`WithQueryString` сохраняет все параметры запроса, даже те, которые обработчик не читает. Если нужно сохранить только параметры, которые использует обработчик, передайте их в `Appends` в виде `url.Values` из стандартного пакета `net/url`. Метод `Appends` пропускает пустые значения, поэтому, если запрос не содержит поиска, в URL страниц не будет параметра `search=`. Например, этот обработчик ищет пользователей по имени и сохраняет поисковый запрос в ссылке на каждую страницу:

```go
var filters struct {
	Search string `json:"search"`
}
if err := r.QueryInto(&filters); err != nil {
	return web.Fail(err)
}

users, err := model.Query[models.User]().
	When(filters.Search != "", func(q *model.Builder[models.User]) *model.Builder[models.User] {
		return q.Where("name", "like", "%"+filters.Search+"%")
	}).
	OrderBy("name").
	Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.Appends(url.Values{"search": {filters.Search}}))
```

Чтобы построить URL страниц на основе другого пути, например `https://example.com/admin/users?page=2`, вызовите `WithPath`:

```go
return web.JSON(users.WithPath("/admin/users"))
```

Каждый из методов `WithQueryString`, `Appends` и `WithPath` создаёт новый paginator и оставляет исходный без изменений. Возвращайте или передавайте дальше paginator, который вернул метод.

<a name="multiple-paginators-per-page"></a>
### Несколько paginator на одной странице

Если на одной странице несколько списков с пагинацией, например список пользователей и список постов на дашборде, задайте каждому свой параметр запроса через `r.PageNamed`. Он читает из указанного параметра номер страницы или, для `CursorPaginate`, курсор. В URL страниц используется тот же параметр. Вызовите `WithQueryString` у обоих paginator, чтобы при переходе на другую страницу одного списка второй оставался на своей странице:

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.PageNamed("users", 15))
if err != nil {
	return web.Fail(err)
}

posts, err := model.Query[models.Post]().Latest("id").Paginate(r, r.PageNamed("posts", 15))
if err != nil {
	return web.Fail(err)
}

return inertia.Render("Dashboard", inertia.Props{
	"users": users.WithQueryString(),
	"posts": posts.WithQueryString(),
})
```

<a name="fetching-a-specific-page"></a>
### Получение конкретной страницы

По умолчанию `r.Page` читает номер страницы или курсор из строки запроса. Если номер приходит из другого источника, например из тела запроса в формате JSON, задайте поле `Number` в `pagination.Page`, которую возвращает `r.Page`. Если приходит курсор, разберите его строковое представление с помощью `pagination.ParseCursor` и заполните поле `Cursor`:

```go
type UserSearch struct {
	Page int `json:"page"`
}

func Search(r *web.Request) *web.Response {
	search, err := r.Bind[UserSearch]()
	if err != nil {
		return web.Fail(err)
	}

	page := r.Page(15)
	page.Number = search.Page

	users, err := model.Query[models.User]().OrderBy("id").Paginate(r, page)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(users)
}
```

У [консольной команды](console.md) или теста нет запроса, из которого можно прочитать эти данные. Создайте `pagination.Page` самостоятельно и передайте контекст команды. Если `URL` не задан, URL страниц начинаются с `/`:

```go
posts, err := model.Query[models.Post]().
	OrderBy("id").
	Paginate(ctx, pagination.Page{Number: 2, Size: 15})
```

<a name="manually-creating-a-paginator"></a>
### Создание paginator вручную

Иногда элементы получают в обход конструктора запросов, например напрямую через SQL или из внешнего API. Получите одну страницу самостоятельно, затем передайте её элементы, общее число элементов и саму страницу в `pagination.New`. Метод `page.Offset()` возвращает число строк перед текущей страницей. Используйте его для `offset` в запросе:

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/pagination"
	"go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {
	page := r.Page(15)

	subscribers, err := db.Select[Subscriber](r,
		"select id, email from subscribers order by id limit ? offset ?", page.Size, page.Offset())
	if err != nil {
		return web.Fail(err)
	}

	total, err := db.SelectOne[int](r, "select count(*) from subscribers")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(pagination.New(subscribers, total, page))
}
```

<a name="displaying-pagination-results"></a>
## Отображение результатов пагинации

<a name="converting-results-to-json"></a>
### Преобразование результатов в JSON

Все paginator реализуют интерфейс `json.Marshaler`. При преобразовании в JSON элементы попадают в поле `data`, рядом с метаданными пагинации и URL. Верните paginator напрямую через `web.JSON`. Вторая страница при вызове `r.Page(15)` будет выглядеть так:

```json
{
    "current_page": 2,
    "data": [{ "id": 16, "name": "Taylor" }],
    "first_page_url": "https://example.com/users?page=1",
    "from": 16,
    "last_page": 3,
    "last_page_url": "https://example.com/users?page=3",
    "links": [
        { "url": "https://example.com/users?page=1", "label": "&laquo; Previous", "page": 1, "active": false },
        { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
        { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": true },
        { "url": "https://example.com/users?page=3", "label": "3", "page": 3, "active": false },
        { "url": "https://example.com/users?page=3", "label": "Next &raquo;", "page": 3, "active": false }
    ],
    "next_page_url": "https://example.com/users?page=3",
    "path": "https://example.com/users",
    "per_page": 15,
    "prev_page_url": "https://example.com/users?page=1",
    "to": 16,
    "total": 45
}
```

Когда страниц много, в `links` попадают первые две страницы, по три страницы с каждой стороны от текущей и последние две страницы. Вместо каждого пропущенного промежутка добавляется запись `{ "url": null, "label": "...", "active": false }`. Вызовите у paginator метод `OnEachSide`, чтобы изменить число страниц с каждой стороны от текущей:

```go
return web.JSON(users.OnEachSide(1))
```

Например, на странице 10 из 20 при `OnEachSide(1)` в массиве `links` будут записи для `1`, `2`, `...`, `9`, `10`, `11`, `...`, `19` и `20`:

```json
[
    { "url": "https://example.com/users?page=9", "label": "&laquo; Previous", "page": 9, "active": false },
    { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
    { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=9", "label": "9", "page": 9, "active": false },
    { "url": "https://example.com/users?page=10", "label": "10", "page": 10, "active": true },
    { "url": "https://example.com/users?page=11", "label": "11", "page": 11, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=19", "label": "19", "page": 19, "active": false },
    { "url": "https://example.com/users?page=20", "label": "20", "page": 20, "active": false },
    { "url": "https://example.com/users?page=11", "label": "Next &raquo;", "page": 11, "active": false }
]
```

В JSON от `SimplePaginator` нет полей `last_page`, `last_page_url`, `links` и `total`, но есть дополнительное поле `current_page_url`. При преобразовании `CursorPaginator` в JSON получаются поля `data`, `path`, `per_page`, `next_cursor`, `next_page_url`, `prev_cursor` и `prev_page_url`.

<a name="rendering-links-in-views"></a>
### Отображение ссылок в представлениях

В [представление](views.md) можно включить встроенное представление Laravel `pagination::links`, которое выводит ссылки из paginator. Передайте paginator как данные представления и подключите `pagination::links` в том месте, где нужны ссылки. Это представление выводит ссылки с номерами страниц и добавляет по краям ссылки **Назад** и **Далее**. Ссылки оформлены с помощью Tailwind CSS. Если все элементы умещаются на одной странице, представление ничего не выводит:

```go
return web.View("posts.index", posts)
```

```html
<!-- resources/views/posts/index.html -->

{{range .Items}}
    <article>{{.Title}}</article>
{{end}}

{{template "pagination::links" .}}
```

У paginator, полученного через [`SimplePaginate`](#paginating-query-results) или [`CursorPaginate`](#cursor-pagination), нет общего числа страниц, поэтому вывести ссылки с номерами не получится. Подключите `pagination::simple`. Это представление выводит только ссылки **Назад** и **Далее** и работает с любым paginator:

```html
{{template "pagination::simple" .}}
```

Tailwind CSS генерирует стили только для классов, которые находит в файлах приложения. Поэтому в новых приложениях в `resources/css/app.css` перечислены классы, которые нужны этим ссылкам. Если в таблице стилей вашего приложения этой строки нет, добавьте её, иначе ссылки будут без оформления:

```css
@source inline("flex items-center justify-between gap-1 rounded-md border border-gray-200 border-gray-300 border-gray-900 bg-gray-900 hover:bg-gray-50 px-3 py-1.5 text-sm text-white text-gray-400 text-gray-700");
```

Если хотите написать разметку самостоятельно, переберите ссылки из `.Links` у paginator. У каждой ссылки есть `URL`, подпись `Label`, номер страницы `Page` и флаг `Active`, который отмечает текущую страницу. Подписи содержат обычный текст, например `« Previous`, `2` и `Next »`, а для пропущенного промежутка — `...`:

```html
<nav>
    {{range .Links}}
        {{if .URL}}
            <a href="{{.URL}}" {{if .Active}}aria-current="page"{{end}}>{{.Label}}</a>
        {{else}}
            <span>{{.Label}}</span>
        {{end}}
    {{end}}
</nav>
```

Чтобы изменить оформление ссылок, которые `pagination::links` и `pagination::simple` выводят по всему приложению, скопируйте представления пагинации Laravel в приложение командой `vendor:publish`, а затем отредактируйте `resources/views/vendor/pagination/link.html`:

```shell
laravel vendor:publish pagination
```

<a name="rendering-links-with-inertia"></a>
### Отображение ссылок в Inertia

Передайте paginator в props, например `inertia.Props{"users": users}`, и выведите его `links` с помощью компонента `Link` из Inertia. Подписи «Назад» и «Далее» содержат HTML-сущности, поэтому выводите подписи как HTML:

```tsx
import { Link } from '@inertiajs/react';

export default function Index({ users }) {
    return (
        <nav>
            {users.links.map((link, index) =>
                link.url ? (
                    <Link
                        key={index}
                        href={link.url}
                        className={link.active ? 'font-bold' : ''}
                        dangerouslySetInnerHTML={{ __html: link.label }}
                    />
                ) : (
                    <span key={index} dangerouslySetInnerHTML={{ __html: link.label }} />
                ),
            )}
        </nav>
    );
}
```

Если вы выводите ссылки пагинации на нескольких страницах, вынесите этот код в общий компонент (например, `<Pagination links={users.links} />`), чтобы хранить разметку и стили пагинации в одном месте.

<a name="infinite-scroll"></a>
### Бесконечная прокрутка

Ленту часто удобнее читать как единый список, который пополняется при прокрутке, чем как набор пронумерованных страниц. Компонент Inertia `<InfiniteScroll>` загружает следующую страницу, когда пользователь приближается к концу списка. Передайте в `inertia.Scroll` функцию, которая получает страницу:

```go
package posts

import (
	"context"

	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	return inertia.Render("Posts/Index", inertia.Props{
		"posts": inertia.Scroll(func(ctx context.Context) (any, error) {
			return model.Query[models.Post]().Latest("id").CursorPaginate(ctx, r.Page(15))
		}),
		"authors": inertia.Lazy(model.Query[models.User]().OrderBy("name").Get),
	})
}
```

Чтобы загрузить следующую страницу, компонент запрашивает из props только `posts`. Inertia вызывает функцию для значения из props, только если это значение должно попасть в ответ. Поэтому при прокрутке выполняется запрос к базе данных за постами, а запрос за авторами пропускается.

В `inertia.Scroll(posts)` можно передать и уже полученный paginator. В таком случае обработчик выполнит все запросы к базе данных ещё до того, как Inertia определит, какие props нужны. Поэтому, если у страницы есть другие props, лучше передать функцию.

На странице оберните элементы в `<InfiniteScroll>` и укажите в `data` имя нужного значения из props. Чтобы показывать индикатор, пока загружается следующая страница, можно передать функцию отображения в `loading`:

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll data="posts" loading={() => <div>Loading more posts...</div>}>
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

Если вместо автоматической подгрузки при прокрутке нужна кнопка «Загрузить ещё», добавьте `manual` и передайте в `next` функцию отрисовки, которая получает `loading`, `fetch` и `hasMore`:

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll
            data="posts"
            manual
            next={({ loading, fetch, hasMore }) =>
                hasMore ? (
                    <button onClick={fetch} disabled={loading}>
                        {loading ? 'Loading...' : 'Load more'}
                    </button>
                ) : null
            }
        >
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

Другие возможности, включая обратную прокрутку, буферы прокрутки и табличную вёрстку, описаны в [документации Inertia по бесконечной прокрутке](https://inertiajs.com/docs/v3/data-props/infinite-scroll).
