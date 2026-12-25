# База данных: отношения между моделями

- [Введение](#introduction)
- [Объявление отношений](#declaring-relationships)
    - [Отношения «один к одному» и «один ко многим»](#has-one-and-has-many)
    - [Обратное отношение](#belongs-to)
    - [Отношение «многие ко многим»](#belongs-to-many)
    - [Выбор одной модели из нескольких](#has-one-of-many)
    - [Отношения «один к одному» и «один ко многим» через промежуточную модель](#has-many-through)
    - [Отношения с фильтрацией](#filtered-relationships)
- [Запросы к связанным моделям](#querying-related-models)
- [Фильтрация по связанным моделям](#filtering-by-related-models)
    - [Фильтрация по родительской модели](#filtering-by-a-parent-model)
    - [Фильтрация по числу связанных моделей](#filtering-by-the-number-of-related-models)
- [Жадная загрузка](#eager-loading)
    - [Жадная загрузка вложенных отношений](#nested-eager-loading)
    - [Ограничения при жадной загрузке](#constraining-eager-loads)
    - [Подсчёт связанных моделей](#counting-related-models)
    - [Сумма, минимум, максимум, среднее и проверка наличия](#sums-extremes-averages-and-existence)
    - [Загрузка отношений для уже полученных моделей](#loading-into-models-you-already-have)
    - [Чтение загруженных отношений](#reading-loaded-relationships)
- [Создание и обновление связанных моделей](#creating-related-models)
- [Добавление и синхронизация строк промежуточной таблицы](#attaching-and-syncing-join-rows)
    - [Запись значений в столбцы промежуточной таблицы](#writing-join-row-columns)
- [Объявление моделей для строк промежуточной таблицы](#defining-join-row-models)
    - [Чтение атрибутов строк промежуточной таблицы](#accessing-join-row-attributes)
    - [Чтение строк промежуточной таблицы отдельным запросом](#querying-join-rows-directly)
    - [Фильтрация и сортировка по столбцам промежуточной таблицы](#filtering-and-ordering-by-join-row-columns)
- [Полиморфные отношения](#polymorphic-relationships)
    - [Объявление полиморфных отношений](#declaring-polymorphic-relationships)
    - [Загрузка полиморфных отношений](#loading-polymorphic-relationships)
    - [Фильтрация по модели, на которую указывает отношение](#filtering-polymorphic-relationships)
    - [Запись через полиморфные отношения](#writing-polymorphic-relationships)
    - [Полиморфные отношения «многие ко многим»](#many-to-many-polymorphic-relationships)
- [Сериализация отношений](#serializing-relationships)

<a name="introduction"></a>
## Введение

Таблицы в базе данных часто связаны между собой. Например, пост в блоге принадлежит пользователю, который его написал, а у самого поста может быть много комментариев. Достаточно один раз объявить эти отношения в [моделях](models.md). После этого вы сможете загружать связанные модели, фильтровать по ним и создавать их, не прописывая соединения таблиц в запросах вручную.

Отношение задаётся полем модели с тегом `model`, который указывает вид отношения. Например, у модели `Post` один автор и много комментариев:

```go
// models/post.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Post struct {
	model.Model

	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes" db:",default"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`

	User     *User     `json:"user,omitzero" model:"belongs_to"`
	Comments []Comment `json:"comments,omitzero" model:"has_many"`
}
```

```go
// models/comment.go
package models

import "go.laravel.com/model"

type Comment struct {
	model.Model

	ID       int64  `json:"id"`
	PostID   int64  `json:"post_id"`
	UserID   int64  `json:"user_id"`
	Body     string `json:"body"`
	Approved bool   `json:"approved" db:",default"`

	User *User `json:"user,omitzero" model:"belongs_to"`
}
```

После объявления отношения его можно [жадно загрузить](#eager-loading) в запросе к модели. Этот обработчик загружает пост вместе с автором и комментариями, а затем читает их из полей самого поста:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.Query[models.Post]().
		With("user", "comments").
		FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":    post.Title,
		"author":   post.User.Name,
		"comments": len(post.Comments),
	})
}
```

При обращении к полю отношения запрос к базе данных никогда не выполняется автоматически. Загрузите нужные отношения заранее с помощью `With` или запросите связанные модели напрямую с помощью `model.Related`. В каждый запрос передаётся контекст, например `r`. Поэтому всегда видно, где код обращается к базе данных, а цикл по постам не выполнит скрытых запросов для каждого поста.

<a name="declaring-relationships"></a>
## Объявление отношений

Поле отношения содержит одну или несколько связанных моделей, в зависимости от вида отношения. Например, у поста один автор и много комментариев, поэтому поле `User` содержит указатель, а поле `Comments` — slice. Чтобы объявить отношение, укажите его вид в теге поля и задайте полю тип из таблицы:

| Тег | Тип поля | Что содержит |
| --- | --- | --- |
| `model:"has_one"` | `*Profile` | Модель, внешний ключ которой указывает на текущую модель |
| `model:"has_many"` | `[]Comment` | Модели, внешние ключи которых указывают на текущую модель |
| `model:"belongs_to"` | `*User` | Модель, на которую указывает внешний ключ текущей модели |
| `model:"belongs_to_many"` | `[]Tag` | Модели, связанные с текущей моделью через промежуточную таблицу |
| `model:"has_one_through,through=car.owner"` | `*Owner` | Модель, доступная через другое отношение (например, владелец машины механика) |
| `model:"has_many_through,through=environments.deployments"` | `[]Deployment` | Модели, доступные через другое отношение (например, deploy в окружениях проекта) |
| `model:"morph_to"` | `Commentable`, интерфейс | Модель, на которую указывают столбцы с типом и ключом текущей модели. Она может быть одного из нескольких типов |
| `model:"morph_one,name=imageable"` | `*Image` | Модель, столбцы с типом и ключом которой указывают на текущую модель |
| `model:"morph_many,name=commentable"` | `[]Comment` | Модели, столбцы с типом и ключом которых указывают на текущую модель |
| `model:"morph_to_many,name=taggable"` | `[]Tag` | Модели, связанные с текущей моделью через полиморфную промежуточную таблицу |
| `model:"morphed_by_many,name=taggable"` | `[]Post` | Модели одного типа, связанные с текущей моделью через полиморфную промежуточную таблицу |

Отношения с `morph` в названии — это [полиморфные отношения](#polymorphic-relationships). Они позволяют ссылаться на модели разных типов. Например, комментарий может относиться к посту или видео.

Полю отношения не соответствует столбец в базе данных. Поэтому запрос оставляет его пустым, пока вы не укажете отношение для [жадной загрузки](#eager-loading). Название отношения, как и название столбца, получается из имени поля в формате snake case: `Comments` становится `comments`, а `BlogPosts` — `blog_posts`. Именно это название передаётся в `With`, `Has` и другие методы на этой странице. Если допустить в нём опечатку, Laravel вызовет панику и перечислит отношения, которые есть у модели:

```text
model: Post has no relationship "coments": its relationships are user, comments
```

Имена ключей и таблиц для отношений следуют соглашениям Laravel. Если ваши столбцы называются иначе, их имена можно указать в теге после вида отношения через запятую, как в `model:"belongs_to,foreign_key=author_id"`.

<a name="has-one-and-has-many"></a>
### Отношения «один к одному» и «один ко многим»

Отношение `has_many` связывает модель с любым числом строк. Например, у пользователя много постов, и столбец `user_id` каждого поста хранит ID пользователя. По умолчанию Laravel ожидает, что внешний ключ в таблице связанных моделей называется как тип текущей модели в формате snake case с суффиксом `_id` (`user_id` для `User` и `blog_post_id` для `BlogPost`). Чтобы получать посты через модель `User` в вашем приложении, добавьте поле:

```go
// models/user.go
type User struct {
	model.Model

	ID    int64  `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email"`
	// Other fields...

	Posts []Post `json:"posts,omitzero" model:"has_many"`
}
```

Для отношения `has_one` действует то же соглашение, если у каждого пользователя не более одной связанной строки, например `Profile` со столбцом `user_id`. Поле отношения содержит указатель, который остаётся nil, если у пользователя нет профиля:

```go
Profile *Profile `json:"profile,omitzero" model:"has_one"`
```

Если столбец связанной модели называется иначе или содержит другое значение вместо ID текущей модели, укажите имена столбцов в `foreign_key` и `local_key`. Например, это отношение содержит посты, у которых значение столбца `author_email` совпадает со значением `email` пользователя:

```go
AuthoredPosts []Post `json:"authored_posts,omitzero" model:"has_many,foreign_key=author_email,local_key=email"`
```

<a name="belongs-to"></a>
### Обратное отношение

Отношение `belongs_to` — обратная сторона отношения `has_one` или `has_many`. Оно читает внешний ключ в таблице текущей модели, где хранится ID связанной модели. По умолчанию имя внешнего ключа состоит из названия отношения и суффикса `_id`, поэтому `User` читает `user_id`. Если столбец допускает NULL, как `editor_id` у поста, объявите поле ключа указателем. Тогда у поста без редактора поле `Editor` при загрузке останется nil:

```go
// models/post.go
type Post struct {
	model.Model

	ID       int64  `json:"id"`
	UserID   int64  `json:"user_id"`
	EditorID *int64 `json:"editor_id"`

	User   *User `json:"user,omitzero" model:"belongs_to"`
	Editor *User `json:"editor,omitzero" model:"belongs_to"`
}
```

Если имена столбцов отличаются от принятых по умолчанию, укажите их в теге. В `foreign_key` указывается столбец текущей модели, а в `owner_key` — соответствующий ему столбец связанной модели. Например, отношение `Author` читает столбец поста `author_email`, в котором хранится `email` пользователя вместо его ID:

```go
Author *User `json:"author,omitzero" model:"belongs_to,foreign_key=author_email,owner_key=email"`
```

Чтобы найти посты, которые пользователь написал или отредактировал, см. раздел о [фильтрации по родительской модели](#filtering-by-a-parent-model).

<a name="belongs-to-many"></a>
### Отношение «многие ко многим»

У некоторых отношений с обеих сторон может быть несколько моделей. Например, у поста может быть много тегов, а каждый тег может встречаться во многих постах. Отношение `belongs_to_many` связывает такие модели через промежуточную таблицу. В каждой её строке хранятся ключ одного поста и ключ одного тега. Объявите отношение в обеих моделях:

```go
// models/post.go
type Post struct {
	model.Model

	ID int64 `json:"id"`
	// ...

	Tags []Tag `json:"tags,omitzero" model:"belongs_to_many"`
}
```

```go
// models/tag.go
type Tag struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts []Post `json:"posts,omitzero" model:"belongs_to_many"`
}
```

По умолчанию Laravel ожидает следующие имена у промежуточной таблицы и её столбцов:

| Опция | По умолчанию | Для `Post` и `Tag` |
| --- | --- | --- |
| `table` | Имена типов обеих моделей в формате snake case, в алфавитном порядке, через `_` | `post_tag` |
| `parent_column` | Имя типа текущей модели в формате snake case с суффиксом `_id` | `post_id` |
| `related_column` | Имя типа связанной модели в формате snake case с суффиксом `_id` | `tag_id` |

Создайте промежуточную таблицу в [миграции](migrations.md). Добавьте уникальный индекс по двум ключевым столбцам, чтобы один и тот же тег нельзя было добавить к посту дважды:

```go
// database/migrations/2026_11_10_130000_create_post_tag_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostTagTable(ctx context.Context) error {
	return schema.Create(ctx, "post_tag", func(table *schema.Blueprint) {
		table.ForeignID("post_id").Constrained().CascadeOnDelete()
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()

		table.Unique("post_id", "tag_id")
	})
}
```

Если промежуточная таблица или её столбцы называются иначе, задайте нужные опции в теге. Например, это отношение читает роли пользователя из таблицы `role_user`, где идентификатор пользователя хранится в столбце `member_id`:

```go
Roles []Role `json:"roles,omitzero" model:"belongs_to_many,table=role_user,parent_column=member_id,related_column=role_id"`
```

<a name="has-one-of-many"></a>
### Выбор одной модели из нескольких

Иногда у модели много связанных моделей, но часто нужна только одна из них. Например, пользователь мог оформить много заказов, а в личном кабинете показывается только последний. Рядом с полем `has_many` объявите поле `has_one` с опцией `of_many`:

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// ...

	Orders      []Order `json:"orders,omitzero" model:"has_many"`
	LatestOrder *Order  `json:"latest_order,omitzero" model:"has_one,of_many=latest"`
}
```

В `LatestOrder` хранится заказ с наибольшим ID, а `of_many=oldest` выбрало бы заказ с наименьшим ID. Если пользователь ещё ничего не заказывал, в поле останется nil.

Чтобы выбирать по другому столбцу, например по времени оформления или стоимости заказа, укажите его имя после `max:` или `min:`. В этом примере первое отношение выбирает последний оформленный заказ, а второе — самый дорогой:

```go
LatestOrder  *Order `json:"latest_order,omitzero" model:"has_one,of_many=max:placed_at"`
LargestOrder *Order `json:"largest_order,omitzero" model:"has_one,of_many=max:price"`
```

Если у двух заказов одинаковая максимальная цена, Laravel выбирает заказ с бо́льшим ID. При `min:` выбирается заказ с меньшим ID. Заказ со значением NULL в столбце выбора никогда не попадёт в результат. Для отношений `morph_one` и [`has_one_through`](#has-many-through) также можно задать `of_many`.

Отношение `has_one` с опцией `of_many` работает с `With`, `WithCount` и `HasWhere` так же, как любое другое отношение `has_one`. Условие применяется к заказу, который выбрало отношение. Например, этот запрос найдёт пользователей, у которых ещё ожидает обработки именно последний заказ, а не любой из заказов:

```go
waiting, err := model.Query[models.User]().
	HasWhere("latest_order", func(q *model.Builder[models.Order]) *model.Builder[models.Order] {
		return q.WhereEq("status", "pending")
	}).
	With("latest_order").
	Get(r)
```

[Ограничения при жадной загрузке](#constraining-eager-loads) тоже применяются после того, как Laravel выберет заказ. Поэтому `WithWhere("latest_order", ...)` загрузит последний заказ каждого пользователя, только если именно этот заказ отвечает условиям запроса. Чтобы выбрать последний заказ среди тех, что отвечают условию, например последний оплаченный заказ, задайте отношению [`scope`](#filtered-relationships). Laravel применит scope до выбора заказа.

<a name="has-many-through"></a>
### Отношения «один к одному» и «один ко многим» через промежуточную модель

Такое отношение находит связанные строки через промежуточную модель. Например, у проекта может быть несколько окружений, а в каждом окружении может быть несколько deploy. В таблице `deployments` нет столбца, который указывает на проект. Deploy проекта — это все deploy его окружений. Объявите отношение `has_many_through` через окружения проекта:

```go
// models/project.go
type Project struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Environments []Environment `json:"environments,omitzero" model:"has_many"`
	Deployments  []Deployment  `json:"deployments,omitzero" model:"has_many_through,through=environments.deployments"`
}
```

```go
// models/environment.go
type Environment struct {
	model.Model

	ID        int64  `json:"id"`
	ProjectID int64  `json:"project_id"`
	Name      string `json:"name"`

	Deployments []Deployment `json:"deployments,omitzero" model:"has_many"`
}
```

В опции `through` указываются два названия отношений через точку. Первое связывает текущую модель с промежуточной, второе — промежуточную со связанной. Каждое из двух отношений может быть `has_one`, `has_many`, `morph_one` или `morph_many` без опции `of_many`. Laravel берёт ключи и столбцы из этих двух отношений, поэтому у отношения через промежуточную модель нет собственных опций для ключей или столбцов.

Отношение `has_one_through` задаётся так же, если связанных строк не больше одной. Например, у механика одна машина, а у машины один владелец. Поэтому `CarOwner` у механика определяется через его отношение `car`:

```go
// models/mechanic.go
Car      *Car   `json:"car,omitzero" model:"has_one"`
CarOwner *Owner `json:"car_owner,omitzero" model:"has_one_through,through=car.owner"`
```

Чтобы выбрать одну из нескольких строк через промежуточную модель, например последний deploy проекта в любом окружении, задайте [`of_many`](#has-one-of-many) в самом отношении через промежуточную модель, а не в отношении промежуточной модели:

```go
LatestDeployment *Deployment `json:"latest_deployment,omitzero" model:"has_one_through,through=environments.deployments,of_many=latest"`
```

Отношения через промежуточную модель можно использовать с `With`, `WithCount`, `Has`, `HasWhere` и `model.Related` так же, как отношения `has_many` или `has_one`. Запрос присоединяет таблицу промежуточной модели, поэтому можно фильтровать и по её столбцам. Например, этот запрос читает только deploy проекта в production:

```go
deployments, err := model.Related[models.Deployment](&project, "deployments").
	WhereEq("environments.name", "production").
	Get(r)
```

Отношение через промежуточную модель доступно только для чтения, поскольку Laravel не может определить, к какому окружению отнести новый deploy. Создайте deploy через его окружение: `model.CreateRelated(r, &environment, &deployment, "deployments")`. Если вызвать `model.CreateRelated` через отношение `deployments` проекта, Laravel вызовет панику и укажет на отношение `deployments` модели `Environment`.

<a name="filtered-relationships"></a>
### Отношения с фильтрацией

Иногда в отношение нужно включить только часть связанных строк. Например, на странице профиля могут отображаться только опубликованные посты пользователя, а на странице администрирования — только роли, которыми он управляет. Добавьте в связанную модель метод, который задаёт условия запроса и имеет ту же сигнатуру, что и [scope](models.md#scopes). Рядом с отношением без фильтра объявите новое отношение и укажите имя метода в опции `scope`:

```go
// models/post.go
func (Post) Published(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereNotNull("published_at")
}
```

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// ...

	Posts          []Post `json:"posts,omitzero" model:"has_many"`
	PublishedPosts []Post `json:"published_posts,omitzero" model:"has_many,scope=Published"`
}
```

Отношение `PublishedPosts` работает как любое другое отношение `has_many`, но читает только опубликованные посты. Это относится к `model.Related`, `With`, `WithCount`, `Has`, `HasWhere`, `DoesntHave` и [агрегатам](#sums-extremes-averages-and-existence). Например, этот запрос возвращает всех пользователей, опубликовавших хотя бы один пост, вместе с их опубликованными постами:

```go
authors, err := model.Query[models.User]().WithRequired("published_posts").Get(r)
```

Опцию `scope` поддерживают все виды отношений, кроме `morph_to`. Если в теге указан несуществующий метод или метод, который не принимает или не возвращает конструктор запросов связанной модели, Laravel при первом обращении к отношению вызовет панику и укажет, какой метод ожидает.

<a name="filtering-join-row-columns"></a>
#### Фильтрация по столбцам промежуточной таблицы

Scope для отношения `belongs_to_many` может также фильтровать по столбцам промежуточной таблицы. Например, этот scope оставляет только роли, у которых в строке `role_user` указан уровень `admin`:

```go
// models/role.go
func (Role) Administered(q *model.Builder[Role]) *model.Builder[Role] {
	return q.WhereEq("role_user.level", "admin")
}
```

```go
// models/user.go
AdminRoles []Role `json:"admin_roles,omitzero" model:"belongs_to_many,table=role_user,scope=Administered"`
```

<a name="creating-and-updating-through-filtered-relationships"></a>
#### Создание и обновление через отношения с фильтрацией

При записи через отношение с фильтрацией столбцы, которые проверяет scope, нужно заполнить самостоятельно. Например, `model.CreateRelated(r, &user, &post, "published_posts")` создаст черновик, если у поста не задано поле `PublishedAt`. Аналогично `model.AttachTo(r, &user, "admin_roles", role.ID)` вставит строку в промежуточную таблицу со значением по умолчанию для столбца `level`. Чтобы выдать роль с уровнем администратора, передайте этот уровень через [`model.AttachWith`](#writing-join-row-columns):

```go
err := model.AttachWith(r, &user, map[int64]db.Values{
	role.ID: {"level": "admin"},
}, "admin_roles")
```

При [синхронизации строк промежуточной таблицы](#attaching-and-syncing-join-rows) через отношение `belongs_to_many` с фильтрацией функции `model.Detach`, `Sync`, `Toggle` и `UpdateJoinRow` меняют только строки тех ролей, которые оставляет scope. Поэтому этот вызов заменит роли пользователя с уровнем администратора, а остальные роли останутся прежними:

```go
_, err := model.Sync(r, &user, "admin_roles", form.RoleIDs)
```

Для каждой роли у пользователя есть только одна строка в `role_user`. Если попытаться добавить роль, которая у пользователя уже есть с другим уровнем, вставка нарушит ограничение уникального индекса промежуточной таблицы. Чтобы повысить уровень для уже назначенной роли, обновите её строку через отношение без фильтрации:

```go
err := model.UpdateJoinRow(r, &user, role.ID, db.Values{"level": "admin"}, "roles")
```

<a name="combining-filters-with-other-relationships"></a>
#### Сочетание фильтров с другими отношениями

Scope применяется везде, где используется отношение. Поэтому можно сочетать его с [`of_many`](#has-one-of-many) и с [отношениями через промежуточную модель](#has-many-through):

```go
// Picks the latest published post...
LatestPublishedPost *Post `json:"latest_published_post,omitzero" model:"has_one,of_many=latest,scope=Published"`

// Reads only the comments on the user's published posts...
PublishedComments []Comment `json:"published_comments,omitzero" model:"has_many_through,through=published_posts.comments"`
```

Если [вложенный маршрут](models.md#nested-models) ищет модель через отношение с фильтрацией (`model.Related[models.Post](&user, "published_posts").FromRoute(r)`), он тоже найдёт только строки, которые оставляет scope.

<a name="querying-related-models"></a>
## Запросы к связанным моделям

Иногда нужны только некоторые посты пользователя. Например, можно показать черновики вошедшего пользователя, начиная с самых новых. Функция `model.Related` создаёт [запрос к модели](models.md#retrieving-models), который уже ограничивает выборку постами этого пользователя.

Чтобы выбрать, какие посты запрашивать, передайте название отношения, как в `model.Related[models.Post](user, "posts")`. Если у `User` только одно отношение возвращает модели `Post`, название можно опустить:

```go
func Drafts(r *web.Request) *web.Response {
	user := r.User[models.User]()

	drafts, err := model.Related[models.Post](user).
		WhereNull("published_at").
		Latest().
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(drafts)
}
```

Если у `User` объявлены и `Posts`, и `PublishedPosts`, Laravel попросит указать название отношения, а не будет угадывать, какие посты выбрать. Например, можно подсчитать только опубликованные посты, а непопулярные удалить из всех постов пользователя:

```go
count, err := model.Related[models.Post](user, "published_posts").Count(r)

deleted, err := model.Related[models.Post](user, "posts").WhereLt("votes", -10).Delete(r)
```

Laravel объединяет ваши условия с условием отбора постов этого пользователя через `and`. Если добавить условие через `OrWhere`, оно присоединится через `or` и сможет выбрать посты других пользователей. Чтобы объединить условия через `or`, поместите их в `WhereGroup`. Этот запрос вернёт популярные посты пользователя и его посты с заголовком «Hello». Посты других пользователей в результат не попадут:

```go
posts, err := model.Related[models.Post](user, "posts").
	WhereGroup(func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 100).OrWhereEq("title", "Hello")
	}).
	Get(r)
```

`model.Related` работает со всеми видами отношений, кроме `morph_to`. Для отношения `belongs_to_many` запрос читает связанные модели через промежуточную таблицу. Например, этот запрос читает теги поста в алфавитном порядке:

```go
tags, err := model.Related[models.Tag](&post).OrderBy("name").Get(r)
```

<a name="filtering-by-related-models"></a>
## Фильтрация по связанным моделям

Иногда нужно выбрать только модели, у которых есть связанные модели. Например, на странице авторов можно показать только пользователей, написавших хотя бы один пост. Передайте отношение в `Has`. Чтобы найти пользователей, которые не написали ни одного поста, используйте `DoesntHave`:

```go
authors, err := model.Query[models.User]().Has("posts").Get(r)

lurkers, err := model.Query[models.User]().DoesntHave("posts").Get(r)
```

Чтобы выбрать модели, у которых связанная модель отвечает одному условию, используйте `WhereRelation` или `WhereRelationEq`. Для этого не нужно писать callback. Первый запрос найдёт авторов постов, набравших больше 10 голосов, а второй — авторов опубликованных постов:

```go
popular, err := model.Query[models.User]().
	WhereRelation("posts", "votes", ">", 10).
	Get(r)

publishers, err := model.Query[models.User]().
	WhereRelationEq("posts", "published", true).
	Get(r)
```

Если для фильтра нужна комбинация условий, scope или отношение `morph_to`, используйте `HasWhere`. Этот метод принимает функцию, которая получает конструктор запросов связанной модели и добавляет в запрос условия:

```go
popular, err := model.Query[models.User]().
	HasWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10).WhereNotNull("published_at")
	}).
	Get(r)
```

`DoesntHaveWhere` и `WhereDoesntHaveRelation` (вместе с `WhereDoesntHaveRelationEq`) выполняют обратную проверку. В таблице показано, каких пользователей оставляет каждый метод при отборе по постам:

| Метод | Оставляет пользователей, у которых |
| --- | --- |
| `Has("posts")` | Есть хотя бы один пост |
| `WhereRelation("posts", "votes", ">", 10)` | Есть хотя бы один пост, который отвечает условию |
| `HasWhere("posts", query)` | Есть хотя бы один пост, который подходит под `query` |
| `DoesntHave("posts")` | Нет постов |
| `WhereDoesntHaveRelation("posts", "status", "=", "flagged")` | Нет постов, отвечающих условию, в том числе если постов нет вообще |
| `DoesntHaveWhere("posts", query)` | Нет постов, подходящих под `query`, в том числе если постов нет вообще |

Название с точками задаёт последовательный переход по отношениям. Например, `Has("posts.comments")` оставляет пользователей, у которых есть пост хотя бы с одним комментарием, а `WhereRelationEq("posts.tags", "name", "go")` — пользователей, у которых есть пост с тегом `go`.

Каждый из этих методов присоединяет своё условие к предыдущим через `and`. Чтобы присоединить его через `or`, используйте `OrHas`, `OrDoesntHave`, `OrWhereRelation`, `OrWhereRelationEq`, `OrWhereDoesntHaveRelation`, `OrWhereDoesntHaveRelationEq`, `OrHasWhere` или `OrDoesntHaveWhere`. Например, этот запрос найдёт пользователей, которые написали пост, набравший больше 10 голосов, или имеют почтовый адрес в домене `laravel.com`:

```go
users, err := model.Query[models.User]().
	WhereLike("email", "%@laravel.com", false).
	OrWhereRelation("posts", "votes", ">", 10).
	Get(r)
```

<a name="filtering-by-a-parent-model"></a>
### Фильтрация по родительской модели

Чтобы найти посты пользователя, передайте указатель на него в `WhereBelongsTo`. Laravel возьмёт ключи из [отношения `belongs_to`](#belongs-to), поэтому указывать внешний ключ в запросе не нужно. Если у `Post` только одно отношение к родительской модели `User`, название отношения можно опустить:

```go
posts, err := model.Query[models.Post]().WhereBelongsTo(&user).Get(r)
```

Если у `Post` есть оба отношения к модели `User` (`User` и `Editor`), передайте название отношения после указателя на пользователя. Например, укажите `"user"`, чтобы найти посты, которые он написал:

```go
posts, err := model.Query[models.Post]().WhereBelongsTo(&user, "user").Get(r)
```

Чтобы найти посты, которые пользователь написал или отредактировал, добавьте в цепочку вызов `OrWhereBelongsTo` с отношением `"editor"`:

```go
posts, err := model.Query[models.Post]().
	WhereBelongsTo(&user, "user").
	OrWhereBelongsTo(&user, "editor").
	Get(r)
```

<a name="filtering-by-the-number-of-related-models"></a>
### Фильтрация по числу связанных моделей

Если проверить наличие одной связанной модели недостаточно, передайте в `HasCount` отношение, оператор сравнения и число. Например, так можно составить рейтинг только из пользователей, написавших три поста или больше. Laravel сравнит число постов каждого пользователя с указанным числом:

```go
prolific, err := model.Query[models.User]().HasCount("posts", ">=", 3).Get(r)
```

Чтобы подсчитать только часть связанных моделей, используйте `HasCountWhere`. Этот метод также принимает функцию, которая добавляет условия в запрос к связанной модели. Такой запрос найдёт пользователей, у которых есть хотя бы три поста, каждый из которых набрал больше 10 голосов:

```go
popular, err := model.Query[models.User]().
	HasCountWhere("posts", ">=", 3, func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10)
	}).
	Get(r)
```

В функции, переданной в `HasWhere`, тоже можно проверить число связанных моделей. Например, этот запрос найдёт пользователей, у которых есть пост с пятью или более комментариями:

```go
discussed, err := model.Query[models.User]().
	HasWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.HasCount("comments", ">=", 5)
	}).
	Get(r)
```

Допустимые операторы: `=`, `<>`, `<`, `<=`, `>` и `>=`. Если ноль удовлетворяет сравнению, как в `HasCount("posts", "<", 3)`, запрос также оставит пользователей, у которых вообще нет постов.

В начале рейтинга идут самые активные авторы. `OrderByCountDesc` сортирует модели по убыванию числа связанных моделей, а `OrderByCount` — по возрастанию. У пользователя без постов их число считается равным нулю. Этот запрос вернёт десять пользователей с наибольшим числом постов и отсортирует по имени пользователей с одинаковым числом постов:

```go
busiest, err := model.Query[models.User]().
	OrderByCountDesc("posts").
	OrderBy("name").
	Limit(10).
	Get(r)
```

Для [отношения с фильтрацией](#filtered-relationships) учитываются только строки, которые оставляет scope. Поэтому `OrderByCountDesc("published_posts")` ранжирует пользователей по числу опубликованных постов. Модели также можно отсортировать по [сумме, среднему, минимуму или максимуму](#sums-extremes-averages-and-existence) для отношения.

<a name="eager-loading"></a>
## Жадная загрузка

Допустим, на странице показаны 25 постов и имя автора каждого из них. Если искать автора каждого поста в цикле, получится 26 запросов: один для постов и по одному на каждого автора. При жадной загрузке достаточно двух запросов. Передайте название отношения в `With`, и Laravel загрузит его для каждой модели, которую вернёт запрос:

```go
posts, err := model.Query[models.Post]().With("user").Latest().Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "by", post.User.Name)
}
```

Сначала выполняется запрос постов. Затем ещё один запрос загружает авторов всех этих постов, и Laravel записывает каждого автора в поле `User` соответствующего поста. Чтобы загрузить несколько отношений, перечислите их: `With("user", "comments")`. Для каждого отношения выполняется один запрос, сколько бы постов ни было.

`With` работает со всеми методами чтения моделей, в том числе `Get`, `First`, `Find`, `Sole`, `ChunkByID`, `LazyByID`, а также с [paginator](pagination.md).

<a name="nested-eager-loading"></a>
### Жадная загрузка вложенных отношений

Иногда нужны и отношения самих связанных моделей, например автор каждого комментария к посту. Чтобы их загрузить, соедините названия отношений точкой. Этот запрос загрузит автора и комментарии каждого поста, а также автора каждого комментария:

```go
posts, err := model.Query[models.Post]().With("user", "comments.user").Get(r)
```

Для каждого отношения на соответствующем уровне выполняется один запрос. Всего в этом примере их четыре: для постов, их авторов, комментариев и авторов комментариев.

<a name="constraining-eager-loads"></a>
### Ограничения при жадной загрузке

Иногда нужны лишь некоторые из связанных моделей. Например, в списке авторов можно показать по три последних опубликованных поста каждого автора. Чтобы при жадной загрузке отфильтровать или отсортировать связанные модели либо ограничить их число, используйте `WithWhere`. Метод принимает название отношения и функцию, которая получает конструктор запросов связанной модели и дополняет запрос для её загрузки:

```go
users, err := model.Query[models.User]().
	WithWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(3)
	}).
	Get(r)
```

`Limit` и `Offset` применяются к постам каждого пользователя отдельно, поэтому у каждого пользователя будет не больше трёх его собственных постов. Если ограничиваете число загружаемых моделей, задайте порядок сортировки, чтобы определить, какие посты получит каждый пользователь.

Конструктор в функции — это отдельный запрос модели, поэтому на нём можно вызвать `With`, чтобы загрузить отношения связанных моделей. Например, этот запрос загрузит по три последних опубликованных поста каждого пользователя и только одобренные комментарии к этим постам:

```go
users, err := model.Query[models.User]().
	WithWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.
			WhereNotNull("published_at").
			Latest("published_at").
			Limit(3).
			WithWhere("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
				return q.WhereEq("approved", true)
			})
	}).
	Get(r)
```

Если передать в `WithWhere` название с точками, условия применятся только к последнему отношению, а предшествующие отношения Laravel загрузит целиком. Например, `WithWhere("posts.comments", ...)` загрузит все посты каждого пользователя, но только те комментарии, которые отвечают условиям запроса.

Метод `WithWhere` оставляет в результате всех пользователей, даже если ни один из их постов не отвечает условиям. Чтобы загрузить посты и исключить пользователей без постов, используйте `WithRequired("posts")`. Чтобы оставить только пользователей хотя бы с одним опубликованным постом и загрузить только опубликованные посты, используйте `WithRequiredWhere`:

```go
authors, err := model.Query[models.User]().
	WithRequiredWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at")
	}).
	Get(r)
```

<a name="counting-related-models"></a>
### Подсчёт связанных моделей

Иногда нужно узнать число связанных моделей без их загрузки. Например, в списке постов можно показать, сколько комментариев у каждого поста. Добавьте в модель поле-указатель с именем отношения и суффиксом `Count` и пометьте его тегом `model:"count"`:

```go
// models/post.go
type Post struct {
	// ...

	Comments      []Comment `json:"comments,omitzero" model:"has_many"`
	CommentsCount *int      `json:"comments_count,omitzero" model:"count"`
}
```

Если использовать `*int` с `omitzero`, поле `comments_count` не попадёт в JSON-ответ, когда запрос не подсчитывает комментарии. При этом результат подсчёта, равный нулю, сериализуется как `"comments_count": 0`. Обычный `int` подойдёт, если модель не сериализуется или если можно не различать отсутствие результата и нулевой результат.

Затем передайте отношение в `WithCount`, и Laravel заполнит поле `CommentsCount` у каждого поста:

```go
posts, err := model.Query[models.Post]().WithCount("comments").Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "has", *post.CommentsCount, "comments")
}
```

Чтобы подсчитать только часть связанных моделей, используйте `WithCountWhere`. Как и `WithWhere`, этот метод принимает функцию, которая добавляет условия в запрос к связанной модели. Например, этот запрос подсчитает одобренные комментарии к каждому посту:

```go
posts, err := model.Query[models.Post]().
	WithCountWhere("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
		return q.WhereEq("approved", true)
	}).
	Get(r)
```

<a name="sums-extremes-averages-and-existence"></a>
### Сумма, минимум, максимум, среднее и проверка наличия

Laravel может не только подсчитывать связанные модели, но и суммировать значения их столбца, вычислять среднее или выбирать наибольшее или наименьшее значение без загрузки самих моделей. Например, в списке авторов можно показать общее число голосов за все посты каждого автора и время его последней публикации. Добавьте в модель по полю для каждого результата и укажите в теге поля функцию, отношение и столбец связанной модели:

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// ...

	Posts         []Post     `json:"posts,omitzero" model:"has_many"`
	PostsVotes    *int64     `json:"posts_votes,omitzero" model:"sum=posts.votes"`
	LastPublished *time.Time `json:"last_published,omitzero" model:"max=posts.published_at"`
	HasPosts      *bool      `json:"has_posts,omitzero" model:"exists=posts"`
}
```

Затем передайте отношение и столбец в `WithSum`, `WithAvg`, `WithMin` или `WithMax`. Чтобы проверить, есть ли хотя бы одна связанная модель, передайте отношение в `WithExists`:

```go
users, err := model.Query[models.User]().
	WithSum("posts", "votes").
	WithMax("posts", "published_at").
	WithExists("posts").
	Get(r)
if err != nil {
	return web.Fail(err)
}

for _, user := range users {
	if user.PostsVotes != nil {
		fmt.Println(user.Name, "has", *user.PostsVotes, "votes")
	}
}
```

Тип поля должен подходить для результата соответствующей функции. Поля-указатели с `omitzero` остаются nil, если запрос их не загрузил, и тогда не попадают в JSON-ответ. Поля со значениями вместо указателей тоже подойдут. В таблице указан тип поля для каждого тега и значение, которое будет в поле, если у пользователя нет постов:

| Тег | Тип поля | Значение без связанных моделей |
| --- | --- | --- |
| `sum=posts.votes` | Указатель на целое число или число с плавающей точкой (либо числовое значение без указателя) | `nil` или `0` для поля без указателя |
| `avg=posts.votes` | Число с плавающей точкой, обычно `*float64` | `nil` |
| `min=posts.votes`, `max=posts.votes` | Тип столбца, обычно указатель на него | `nil` или нулевое значение |
| `exists=posts` | `*bool` (или `bool`) | `false` (ненулевой указатель для `*bool`) |

Для каждого агрегата выполняется один запрос, сколько бы пользователей ни было. Если в модели нет поля для агрегата, Laravel вызовет панику и укажет, какой тег нужно добавить. Чтобы агрегировать только часть связанных строк, например голоса за опубликованные посты, используйте [отношение с фильтрацией](#filtered-relationships) и тег `sum=published_posts.votes`.

Чтобы отсортировать модели по одному из этих значений, передайте отношение и столбец в `OrderBySum`, `OrderByAvg`, `OrderByMin` или `OrderByMax`. Чтобы начать с наибольших значений, добавьте к имени метода суффикс `Desc`. Для моделей без связанных строк сумма равна `0`, а среднее, минимум и максимум равны `NULL`. Чтобы исключить такие модели, добавьте вызов `Has`:

```go
topAuthors, err := model.Query[models.User]().
	WithSum("posts", "votes").
	OrderBySumDesc("posts", "votes").
	Limit(10).
	Get(r)
```

<a name="loading-into-models-you-already-have"></a>
### Загрузка отношений для уже полученных моделей

Иногда модель уже получена, например пользователь из маршрута, и теперь нужно загрузить её отношения. Передайте модель и названия отношений в `model.Load`. Как и в `With`, в названиях можно использовать точки:

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Load(r, &user, "posts.comments", "profile"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

Чтобы загрузить отношения для моделей в slice, используйте `model.LoadMany`. Как и `With`, эта функция выполняет один запрос на отношение независимо от числа моделей в slice:

```go
err := model.LoadMany(r, users, "posts", "profile")
```

Чтобы [задать ограничения при загрузке](#constraining-eager-loads), передайте в `model.LoadWhere` или `model.LoadManyWhere` функцию, которая дополняет запрос к связанным моделям, как при вызове `WithWhere`. Например, на странице профиля можно показать только пять последних опубликованных постов пользователя:

```go
err := model.LoadWhere(
	r,
	&user,
	"posts",
	func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(5)
	},
)
```

Как и в случае с `WithWhere`, ограничение `Limit` в `LoadManyWhere` применяется к связанным моделям каждой модели отдельно. Поэтому для каждого пользователя в slice загрузится не больше пяти постов.

`Load` и `LoadMany` заменяют значения в полях отношений. Чтобы сохранить уже загруженные отношения, используйте `model.LoadMissing` или `model.LoadManyMissing`. Например, этот helper загружает авторов постов для ленты. Он пропускает посты, для которых авторов уже загружали, даже если предыдущий запрос не нашёл автора:

```go
func withAuthors(ctx context.Context, posts []models.Post) error {
	return model.LoadManyMissing(ctx, posts, "user")
}
```

Если в названии есть точки, уже загруженные отношения пропускаются на каждом уровне. Например, `model.LoadManyMissing(r, users, "posts.comments")` загружает посты только для пользователей, у которых они ещё не загружены, а затем загружает комментарии ко всем постам без загруженных комментариев, включая посты, загруженные ранее.

<a name="loading-counts-and-aggregates"></a>
#### Загрузка результатов подсчёта и агрегатов

Для уже полученной модели тоже можно подсчитать связанные модели или [агрегировать значения их столбцов](#sums-extremes-averages-and-existence). `model.LoadCount` заполняет поле для результата подсчёта, как это делает `WithCount` в запросе, а `model.LoadSum`, `LoadAvg`, `LoadMin`, `LoadMax` и `LoadExists` заполняют поля агрегатов. Например, этот обработчик возвращает пользователя из маршрута, его `PostsCount` и общее число голосов за его посты:

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.LoadCount(r, &user, "posts"); err != nil {
		return web.Fail(err)
	}

	if err := model.LoadSum(r, &user, "posts", "votes"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

Эти функции загружают данные в одну модель за вызов. При чтении нескольких моделей добавьте `WithCount` и другие агрегаты в запрос, чтобы подсчитать связанные модели для всех моделей одним запросом.

<a name="reading-loaded-relationships"></a>
### Чтение загруженных отношений

После загрузки отношения его поле содержит связанные модели, которые можно читать как любое другое поле. В `post.User` хранится `*User`, а в `post.Comments` — `[]Comment`, по которому можно пройти циклом:

```go
post, err := model.Query[models.Post]().With("user", "comments").FromRoute(r)
if err != nil {
	return web.Fail(err)
}

fmt.Println(post.Title, "by", post.User.Name)

for _, comment := range post.Comments {
	fmt.Println(comment.Body)
}
```

<a name="checking-whether-a-relationship-is-loaded"></a>
#### Загружено ли отношение

Допустим, рядом с постом без редактора нужно показать надпись «Нет редактора». Если `post.Editor` равно nil, по одному этому значению нельзя понять, отсутствует редактор или запрос не загрузил отношение. Чтобы различить эти случаи, передайте в `RelationLoaded` то же название отношения, которое передали бы в `With`:

```go
if !post.RelationLoaded("editor") {
	return
}

if post.Editor == nil {
	fmt.Println("No editor")
} else {
	fmt.Println("Edited by", post.Editor.Name)
}
```

`RelationLoaded` читает состояние, которое `model.Model` хранит в каждой записи. Метод никогда не выполняет запрос к базе данных. Для вложенного отношения вроде `comments.user` вызовите `comment.RelationLoaded("user")` у комментария. Если у поста нет комментариев, при загрузке `comments` получится пустой slice, а `post.RelationLoaded("comments")` вернёт `true`.

Загрузка результата подсчёта или агрегата не загружает само отношение. Например, `WithCount("comments")` заполняет `CommentsCount`, а в `Comments` оставляет nil, поэтому `LoadMissing` всё равно загрузит комментарии.

Если изменить `editor_id` с помощью `model.Update` или `model.Save`, `LoadMissing` сохранит результат прежней загрузки, даже если тогда редактор не нашёлся. Чтобы загрузить нового редактора, вызовите `model.Load(r, &post, "editor")` или [загрузите пост заново](models.md#reloading-from-the-database). Если новый редактор уже получен, [свяжите модели](#creating-related-models), чтобы обновить оба поля сразу.

> [!WARNING]
> Чтение данных через незагруженное отношение, например обращение к `post.User.Name` после запроса без `With("user")`, вызывает панику из-за разыменования нулевого указателя. Цикл по незагруженному отношению `has_many` не вызовет паники, но и не найдёт ни одной модели. Если на странице забыть про `With("comments")`, она отобразится без комментариев, а не завершится ошибкой.

<a name="creating-related-models"></a>
## Создание и обновление связанных моделей

Когда читатель оставляет комментарий к посту, в столбце `post_id` нового комментария должен храниться ID поста. Функция `model.CreateRelated` заполняет `post_id` перед созданием комментария. Название отношения можно указать явно, как в `model.CreateRelated(r, &post, &comment, "comments")`. Если у `Post` только одно отношение к комментариям допускает запись, после запроса передайте только пост и комментарий:

```go
type StoreComment struct {
	Body string `json:"body"`
}

func (f *StoreComment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Body, rule.Required, rule.Max(2000)),
	)
}

func Store(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[StoreComment]()
	if err != nil {
		return web.Fail(err)
	}

	comment := models.Comment{UserID: r.User[models.User]().ID, Body: form.Body}
	if err := model.CreateRelated(r, &post, &comment); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

После этого `comment` содержит свой новый ID и `post_id`. Если у отношения заданы собственные ключи (`foreign_key=author_email,local_key=email`), Laravel заполнит соответствующие столбцы. `model.CreateRelated` работает с отношениями `has_one`, `has_many`, `morph_one`, `morph_many` и с отношениями через промежуточные таблицы.

Чтобы сразу задать внешний ключ, а комментарий сохранить позже, вызовите `model.Relate(&post, &comment)`. Название отношения можно передать явно, как в `model.Relate(&post, &comment, "comments")`. Функция `Relate` не пишет в базу данных, поэтому не может связать модели через промежуточную таблицу.

Для отношения `belongs_to_many` функция `model.CreateRelated` вставляет связанную модель и строку промежуточной таблицы, которая её связывает, в одной транзакции. Например, этот код создаёт тег и добавляет его к посту. Если вставить строку в промежуточную таблицу не удастся, Laravel откатит и создание тега:

```go
tag := models.Tag{Name: "Go"}
if err := model.CreateRelated(r, &post, &tag); err != nil {
	return web.Fail(err)
}
```

Чтобы создать несколько связанных моделей сразу, передайте slice в `model.CreateManyRelated`. Название отношения можно передать после slice, как в `model.CreateManyRelated(r, &post, tags, "tags")`. Как и [`model.CreateMany`](models.md#creating-many-models), эта функция создаёт все модели в одной транзакции. Если хотя бы одна вставка завершится ошибкой, Laravel не создаст ни одной из них:

```go
tags := []models.Tag{{Name: "Go"}, {Name: "Laravel"}}
if err := model.CreateManyRelated(r, &post, tags); err != nil {
	return web.Fail(err)
}
```

Как и при вызове `model.Create`, для каждой модели, созданной через отношение, выполняется [hook](models.md#hooks) `Creating` и отправляется [событие](models.md#events) `model.Created`.

Отношение `belongs_to` работает в обратную сторону, поскольку внешний ключ хранится в модели, которую вы записываете. Чтобы указать автора поста, передайте пользователя в `model.Associate`. Эта функция запишет ID пользователя в `user_id` поста, а копию пользователя — в поле `User` поста. После этого `post.User` можно прочитать без дополнительного запроса. Затем создайте пост как обычно:

```go
post := models.Post{Title: "Release notes"}
model.Associate(&post, r.User[models.User](), "user")

if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

Если у `Post` только одно отношение к родительской модели `User`, аргумент `"user"` в вызове `model.Associate` можно опустить:

```go
model.Associate(&post, r.User[models.User]())
```

Чтобы сменить автора существующего поста, свяжите пост с новым автором и сохраните его с помощью [`model.Save`](models.md#saving-every-column):

```go
model.Associate(&post, &author)

if err := model.Save(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="attaching-and-syncing-join-rows"></a>
## Добавление и синхронизация строк промежуточной таблицы

В отношении `has_many` внешний ключ находится в таблице связанной модели. Отношение `belongs_to_many` хранит связи в промежуточной таблице, например в `post_tag` между `posts` и `tags`. Чтобы добавлять, удалять, синхронизировать и переключать связи, можно использовать функции пакета `model`. Эти функции сами вставляют и удаляют строки.

Чтобы добавить тег к посту, передайте тег в `model.Attach`. Laravel найдёт у поста единственное отношение к тегам через промежуточную таблицу. Например, если выбор тега сохраняется при каждом нажатии, один тег можно добавить к посту через маршрут вида `/posts/{post}/tags/{tag}`:

```go
func AddTag(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	tag, err := model.FromRoute[models.Tag](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Attach(r, &post, tag); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Attach` принимает сохранённые модели или указатели на них, как в `model.Attach(r, &post, tag1, tag2)` или `model.Attach(r, &post, tags...)`. Функция пытается вставить строку в промежуточную таблицу, даже если тег уже привязан. В этом случае вставка нарушит ограничение уникального индекса.

Если у поста уже могут быть некоторые из этих тегов, используйте `model.AttachMissing`, чтобы добавить только недостающие. Например, если у поста уже есть тег `tutorial`, этот вызов добавит только `release` и сохранит все имеющиеся теги:

```go
changes, err := model.AttachMissing(r, &post, tutorial, release)
```

В `changes.Attached` находятся модели, которые вы добавили.

Чтобы удалить связи, сохранив сами связанные модели, передайте модели в `model.Detach`. Функция вернёт число удалённых строк промежуточной таблицы:

```go
removed, err := model.Detach(r, &post, tag)
```

Если у поста несколько отношений к тегам, укажите нужное, как в `model.AttachTo(r, &post, "tags", tag)`. Те же варианты вызова с названием отношения используйте, если вместо моделей у вас есть ID или UUID. Если передать ID, в `changes.Attached` будут ID:

```go
err := model.AttachTo(r, &post, "tags", tag.ID)
changes, err := model.AttachMissingTo(r, &post, "tags", ids...)
removed, err := model.DetachFrom(r, &post, "tags", tag.ID)
```

Если форма отправляет полный набор связанных моделей, который должен быть у модели, используйте `model.Sync`. Например, так можно сохранить теги, выбранные автором при редактировании поста. В одной транзакции функция добавит связи для ещё не привязанных ID и удалит связи для тех ID, которых нет в списке. Чтобы убрать все теги, передайте пустой список:

```go
type PostTags struct {
	TagIDs []int64 `json:"tag_ids"`
}

func (f *PostTags) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}

func UpdateTags(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[PostTags]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Чтобы переключить связи с несколькими моделями, используйте `model.Toggle`. Функция удалит существующие связи и добавит недостающие:

```go
_, err := model.Toggle(r, &post, "tags", []int64{tutorial.ID, release.ID})
```

`Sync` и `Toggle` возвращают `model.Changes`. Поля `Attached` и `Detached` содержат соответственно ID моделей, с которыми добавлены и удалены связи. В поле `Updated` перечислены ID, для которых вызов обновил существующие [строки промежуточной таблицы](#writing-join-row-columns). Например, можно уведомить подписчиков каждого нового тега:

```go
changes, err := model.Sync(r, &post, "tags", form.TagIDs)
if err != nil {
	return web.Fail(err)
}

if len(changes.Attached) > 0 {
	// Notify the followers of the new tags...
}
```

<a name="writing-join-row-columns"></a>
### Запись значений в столбцы промежуточной таблицы

В промежуточной таблице часто хранятся и другие данные помимо двух ключей. Например, пользователь может иметь каждую роль на определённом уровне, поэтому в таблице `role_user` наряду со столбцами `user_id` и `role_id` есть столбец `level`. Когда администратор назначает пользователю роль, на странице администрирования он указывает и уровень. Функции `model.AttachWith` и `model.SyncWith` принимают map, в которой каждому ID связанной модели соответствуют значения столбцов её строки в промежуточной таблице:

```go
type GrantRole struct {
	RoleID int64  `json:"role_id"`
	Level  string `json:"level"`
}

func (f *GrantRole) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoleID, rule.Required, model.Exists[models.Role]()),
		rule.Field(&f.Level, rule.Required, rule.In("owner", "member")),
	)
}

func Grant(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[GrantRole]()
	if err != nil {
		return web.Fail(err)
	}

	err = model.AttachWith(r, &user, map[int64]db.Values{
		form.RoleID: {"level": form.Level},
	}, "roles")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`SyncWith` записывает переданные для каждого ID значения столбцов и в новые строки промежуточной таблицы, и в те, которые остаются в ней. Поэтому форма, которая отправляет все роли с их уровнями, позволяет и назначить роли, и обновить их уровни. Как и `Sync`, функция `SyncWith` возвращает `model.Changes`. В поле `Updated` перечислены ID ролей, которые у пользователя уже были и для которых функция записала уровни. В этом примере `owner` и `editor` — значения типа `models.Role`:

```go
changes, err := model.SyncWith(r, &user, "roles", map[int64]db.Values{
	owner.ID:  {"level": "owner"},
	editor.ID: {"level": "member"},
})
if err != nil {
	return web.Fail(err)
}

for _, roleID := range changes.Updated {
	// Record each level that was set in the audit log...
}
```

Если нужно назначить роль или изменить её уровень, используйте `model.AttachMissingWith`, чтобы сохранить остальные роли пользователя. И `AttachWith`, и `AttachMissingWith` принимают модели или указатели в качестве ключей map. Используйте указатели, если модель содержит slice или map. Если передаёте ID или подходит несколько отношений, укажите название отношения последним аргументом. В `Attached` попадут только что назначенные роли, а в `Updated` — ранее назначенные роли, для которых вызов изменил строки промежуточной таблицы:

```go
changes, err := model.AttachMissingWith(r, &user, map[*models.Role]db.Values{
	&editor: {"level": "member"},
})
```

Чтобы изменить столбцы одной строки промежуточной таблицы без добавления или удаления связей, передайте связанную модель или её ID и новые значения столбцов в `model.UpdateJoinRow`. Если у пользователя нет этой роли, `UpdateJoinRow` ничего не изменит:

```go
err := model.UpdateJoinRow(r, &user, owner, db.Values{"level": "member"})
```

Чтобы создать и назначить новую роль за один шаг, выполните обе операции записи в одной [транзакции](database.md#transactions). Тогда при ошибке назначения новая роль не останется в базе данных. Передайте `ctx` транзакции в каждую операцию записи:

```go
err := db.Transaction(r, func(ctx context.Context) error {
	role := models.Role{Name: "Billing"}
	if err := model.Create(ctx, &role); err != nil {
		return err
	}

	return model.AttachWith(ctx, &user, map[*models.Role]db.Values{
		&role: {"level": "owner"},
	})
})
```

В map `db.Values` можно указать любой столбец промежуточной таблицы. Чтобы читать эти столбцы вместе со связанными моделями и чтобы Laravel заполнял столбцы `created_at` и `updated_at`, объявите [модель для строки промежуточной таблицы](#defining-join-row-models).

<a name="defining-join-row-models"></a>
## Объявление моделей для строк промежуточной таблицы

Если в строках промежуточной таблицы хранится уровень пользователя, на странице администрирования нужно показать каждую его роль вместе с уровнем. Чтобы читать столбцы промежуточной таблицы вместе со связанными моделями, объявите две структуры. В первой добавьте по полю для каждого используемого столбца промежуточной таблицы. Вторая задаёт тип элемента отношения. Она встраивает связанную модель и хранит строку промежуточной таблицы в поле с тегом `model:"join"`:

```go
// models/role.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Role struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`
}

// Membership is a row of role_user: a user's level in a role.
type Membership struct {
	Level     string    `json:"level"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

// UserRole is one of a user's roles, with its row of role_user.
type UserRole struct {
	Role
	Join Membership `json:"join" model:"join"`
}
```

Поля строки промежуточной таблицы сопоставляются со столбцами так же, как поля модели. Например, `CreatedAt` получает значение из `created_at`. Перечислите только нужные столбцы. Для ключевых столбцов `user_id` и `role_id` тоже можно добавить поля.

Как и в модели, поля `CreatedAt` и `UpdatedAt` включают автоматическое заполнение меток времени. При вставке строки в промежуточную таблицу функции записи заполняют оба столбца, а при обновлении строки — только `updated_at`. Если для столбца передано собственное значение, используется оно. В отношении с обычным полем типа `[]Role` модель строки промежуточной таблицы не объявлена, поэтому операции записи не меняют эти столбцы.

Затем укажите тип элемента в поле отношения. Отношение по-прежнему читает таблицу `roles` и использует `role_user` как промежуточную:

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// ...

	Roles []UserRole `json:"roles,omitzero" model:"belongs_to_many"`
}
```

<a name="accessing-join-row-attributes"></a>
### Чтение атрибутов строк промежуточной таблицы

При загрузке отношения Laravel читает каждую роль вместе с соответствующей строкой промежуточной таблицы. Поскольку `UserRole` встраивает `Role`, к полям самой роли можно обращаться напрямую, а строку промежуточной таблицы читать из поля `Join`:

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("roles").FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	for _, role := range user.Roles {
		fmt.Println(role.Name, "as", role.Join.Level)
	}

	return web.JSON(user)
}
```

Если нужно передать роль в функцию с аргументом типа `models.Role` или в операцию записи вроде `model.Update`, передайте `role.Role`.

<a name="querying-join-rows-directly"></a>
### Чтение строк промежуточной таблицы отдельным запросом

Иногда нужно получить роли пользователя вместе со строками промежуточной таблицы без загрузки ролей в модель пользователя, например чтобы показать одну страницу длинного списка. Укажите тип элемента в `model.Related`. В этом примере запрос сортирует роли пользователя по времени назначения, разбивает их по 15 на страницу и возвращает каждую роль вместе с её `Membership`:

```go
roles, err := model.Related[models.UserRole](&user, "roles").
	Latest("role_user.created_at").
	Paginate(r, r.Page(15))
```

Запрос читает таблицу `roles`, но методы чтения, такие как `Get`, `First`, `Find` и `ChunkByID`, а также paginator возвращают значения типа `UserRole`. Метод `Find` читает одну назначенную роль по её ID вместе со строкой промежуточной таблицы. Если у пользователя нет этой роли, метод возвращает `*db.NotFoundError`:

```go
role, err := model.Related[models.UserRole](&user, "roles").Find(r, 2)
```

Это работает с любым отношением `belongs_to_many`, даже если его поле имеет обычный тип `[]Role`. Поэтому если строки промежуточной таблицы нужны лишь на нескольких страницах, поле отношения можно оставить типа `[]Role`, а `model.Related[models.Role]` будет читать роли без этих строк.

<a name="filtering-and-ordering-by-join-row-columns"></a>
### Фильтрация и сортировка по столбцам промежуточной таблицы

Иногда нужны только связанные модели, строки которых в промежуточной таблице отвечают условию, например роли, у которых пользователь указан владельцем. В запросе для отношения `belongs_to_many` присоединяется промежуточная таблица, поэтому её столбцы можно использовать в условиях, если указывать имя таблицы перед именем столбца (`role_user.level`). Это работает в запросах `model.Related` и в функциях, переданных в `WithWhere`, `WithCountWhere`, `HasWhere` и `DoesntHaveWhere`. Например, этот запрос для каждого пользователя загрузит роли, которыми он владеет, начиная с последних назначенных:

```go
users, err := model.Query[models.User]().
	WithWhere("roles", func(q *model.Builder[models.UserRole]) *model.Builder[models.UserRole] {
		return q.WhereEq("role_user.level", "owner").Latest("role_user.created_at")
	}).
	Get(r)
```

Чтобы найти пользователей, которые владеют хотя бы одной ролью, добавьте в `HasWhere` условие по столбцу промежуточной таблицы:

```go
owners, err := model.Query[models.User]().
	HasWhere("roles", func(q *model.Builder[models.Role]) *model.Builder[models.Role] {
		return q.WhereEq("role_user.level", "owner")
	}).
	Get(r)
```

Чтобы проверить уровень пользователя без загрузки ролей, например при [проверке права доступа с запросом к базе данных](authorization.md#abilities-that-query-the-database), задайте условия для запроса к отношению и вызовите `Exists`. Этот запрос проверяет, владеет ли пользователь ролью `billing`:

```go
isOwner, err := model.Related[models.Role](&user, "roles").
	WhereEq("name", "billing").
	WhereEq("role_user.level", "owner").
	Exists(r)
```

Имя без префикса таблицы Laravel считает именем столбца связанной модели и сверяет его с полями этой модели. Имена столбцов промежуточной таблицы Laravel не проверяет, поэтому при опечатке в таком имени ошибка возникнет, когда база данных выполнит запрос.

<a name="polymorphic-relationships"></a>
## Полиморфные отношения

Иногда у одного типа моделей может быть несколько типов родительских моделей. Например, в приложении можно разрешить комментарии и к постам блога, и к видео. С полиморфным отношением все комментарии хранятся в одной таблице `comments`, и отдельная таблица для каждого типа не нужна. В каждой строке записаны тип и ключ модели, к которой относится комментарий.

В таблице `comments` есть два столбца для родительской модели: тип и ключ. В миграции этой таблицы метод `Morphs` конструктора схемы добавляет оба столбца и общий индекс по ним:

```go
// database/migrations/2026_11_13_090000_create_comments_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createCommentsTable(ctx context.Context) error {
	return schema.Create(ctx, "comments", func(table *schema.Blueprint) {
		table.ID()
		table.Text("body")
		table.Morphs("commentable")
		table.Timestamps()
	})
}
```

Метод `Morphs("commentable")` добавляет строковый столбец `commentable_type` и столбец `commentable_id` для больших целых чисел. Если у родительских моделей ключи UUID или ULID, используйте `UUIDMorphs` или `ULIDMorphs`. Если у строки может не быть родительской модели, используйте варианты `Nullable`.

<a name="declaring-polymorphic-relationships"></a>
### Объявление полиморфных отношений

Комментарий может относиться к посту или видео, поэтому в поле отношения хранится значение интерфейсного типа, который реализуют и `*Post`, и `*Video`. Объявите интерфейс рядом с моделью `Comment`, добавьте в интерфейс неэкспортируемый метод и пометьте поле тегом `model:"morph_to"`:

```go
// models/comment.go
package models

import (
	"time"

	"go.laravel.com/model"
)

// Commentable is a model that users comment on: a *Post or a *Video.
type Commentable interface{ commentable() }

type Comment struct {
	model.Model

	ID              int64     `json:"id"`
	Body            string    `json:"body"`
	CommentableType string    `json:"commentable_type"`
	CommentableID   int64     `json:"commentable_id"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`

	Commentable Commentable `json:"commentable,omitzero" model:"morph_to"`
}
```

Затем реализуйте этот метод интерфейса в каждой родительской модели. Если попытаться указать в качестве родительской другую модель, компилятор выдаст ошибку:

```go
// models/post.go
func (*Post) commentable() {}
```

```go
// models/video.go
func (*Video) commentable() {}
```

Поле с отношением `morph_to` читает два столбца, имена которых образованы от имени поля. Например, `Commentable` читает `commentable_type` и `commentable_id`. Если эти столбцы допускают NULL, объявите оба соответствующих поля указателями типов `*string` и `*int64`.

В столбце типа хранится имя полиморфного типа модели. По умолчанию это имя типа модели в формате snake case. Например, для комментария к `Post` записывается `post`, а для комментария к `BlogPost` — `blog_post`. При переименовании типа Go меняется и имя, которое должно храниться в его строках. Чтобы сохранить имя, которое уже записано в таблице, например после переименования `Clip` в `Video`, добавьте в модель метод `MorphName`:

```go
// models/video.go
func (Video) MorphName() string { return "clip" }
```

Go не умеет перечислять типы, которые реализуют интерфейс, поэтому укажите все модели, имена которых могут встретиться в столбце типа, в поле `Morphs` опций приложения в `bootstrap/app.go`. Для каждого отношения `morph_to` Laravel читает только модели из `Morphs`, которые реализуют его интерфейс:

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Morphs: []any{models.Post{}, models.Video{}},
}
```

Если в столбце типа записано имя, которое не использует ни одна модель из `Morphs`, чтение этой строки завершится ошибкой.

Затем объявите обратную сторону отношения в каждой родительской модели. В поле с отношением `morph_many` опция `name` указывает на отношение `morph_to` связанной модели. Поэтому `name=commentable` ссылается на поле `Commentable` модели `Comment`:

```go
// models/post.go
type Post struct {
	model.Model

	ID    int64  `json:"id"`
	Title string `json:"title"`

	Comments []Comment `json:"comments,omitzero" model:"morph_many,name=commentable"`
	Image    *Image    `json:"image,omitzero" model:"morph_one,name=imageable"`
}
```

Отношение `morph_one` задаётся так же, как `morph_many`, если у родительской модели не больше одной связанной строки, например одного изображения обложки у поста. В этом примере у `Image` есть поля `ImageableType` и `ImageableID` и отношение `morph_to` в поле `Imageable`, как у `Comment` есть поле `Commentable`.

Отношения `morph_many` и `morph_one` можно использовать с `With`, `Has`, `HasWhere`, `WithCount`, `model.Related` и `model.CreateRelated` так же, как отношения `has_many` и `has_one`. Они читают только строки, в столбце типа которых записано имя полиморфного типа родительской модели. Поэтому комментарии к видео никогда не появятся под постом с тем же ID:

```go
post, err := model.Query[models.Post]().With("comments", "image").FromRoute(r)
if err != nil {
	return web.Fail(err)
}

recent, err := model.Related[models.Comment](&post).Latest().Limit(10).Get(r)
```

В отношении `morph_one` можно также задать [`of_many`](#has-one-of-many), чтобы выбрать одну запись по определённому признаку, например последнее изображение поста:

```go
LatestImage *Image `json:"latest_image,omitzero" model:"morph_one,name=imageable,of_many=latest"`
```

<a name="loading-polymorphic-relationships"></a>
### Загрузка полиморфных отношений

Отношение `morph_to` загружается с помощью `With`, как и отношение `belongs_to`. Например, на странице последних комментариев под каждым комментарием можно вывести заголовок поста или название видео. Поле `Commentable` содержит указатель на модель одного из двух типов, поэтому для доступа к модели используйте переключатель типов:

```go
func Index(r *web.Request) *web.Response {
	comments, err := model.Query[models.Comment]().
		With("commentable").
		Latest().
		Limit(50).
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	for _, comment := range comments {
		switch parent := comment.Commentable.(type) {
		case *models.Post:
			fmt.Println(comment.Body, "on", parent.Title)
		case *models.Video:
			fmt.Println(comment.Body, "on", parent.Name)
		}
	}

	return web.JSON(comments)
}
```

Laravel выполняет один запрос для каждого типа, на который ссылаются комментарии. Поэтому для загрузки 50 комментариев к постам и видео достаточно трёх запросов. Если родительскую модель удалили, после загрузки в поле `Commentable` комментария останется nil.

У каждого типа родительской модели свои отношения, например автор поста или канал видео. Чтобы загрузить эти отношения, вызовите `WithWhere` по одному разу для каждого нужного типа родительской модели. Laravel применит каждую функцию только к запросу для её модели. Этот запрос загрузит все комментарии с их родительскими моделями, а для каждого поста — автора, для каждого видео — канал и теги:

```go
comments, err := model.Query[models.Comment]().
	WithWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.With("user")
	}).
	WithWhere("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.With("channel", "tags")
	}).
	Get(r)
```

В названии с точками нельзя указать продолжение пути после отношения `morph_to`, потому что у разных типов родительских моделей разные отношения. Вызов `With("commentable.user")` приведёт к панике и сообщению о том, что нужно использовать `WithWhere`.

Отношение `morph_to` можно загрузить и для уже полученных комментариев с помощью `model.Load`, `model.LoadMany` и `model.LoadManyMissing`. Чтобы найти родительскую модель одного комментария, не записывая её в сам комментарий, передайте значения столбцов типа и ключа комментария в [`model.FindMorph`](#writing-polymorphic-relationships):

```go
parent, err := model.FindMorph[models.Commentable](r, comment.CommentableType, comment.CommentableID)
```

Отношение `morph_to` указывает на одну модель, поэтому `WithCount("commentable")` вызывает панику. Чтобы проверить, существует ли родительская модель комментария, используйте фильтр `Has`.

<a name="filtering-polymorphic-relationships"></a>
### Фильтрация по модели, на которую указывает отношение

По отношению `morph_to` можно фильтровать так же, как и по другим отношениям. `Has("commentable")` оставляет комментарии, чья родительская модель ещё существует, а `DoesntHave("commentable")` — комментарии, у которых её уже нет. Чтобы отфильтровать комментарии по столбцам родительской модели, передайте в `HasWhere` функцию, которая принимает конструктор запросов для одного типа родительской модели. Тогда `HasWhere` оставит только комментарии к моделям этого типа. Например, этот запрос найдёт комментарии к постам, в заголовках которых упоминается Go. Комментарии к видео в результат не попадут:

```go
aboutGo, err := model.Query[models.Comment]().
	HasWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	Get(r)
```

Чтобы учесть несколько типов родительских моделей в одном запросе, добавьте второе условие `HasWhere` через `OrHasWhere`. Например, этот запрос найдёт комментарии к постам, в заголовках которых упоминается Go, и к видео, в названиях которых упоминается Go:

```go
aboutGo, err := model.Query[models.Comment]().
	HasWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	OrHasWhere("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.WhereLike("name", "%Go%", false)
	}).
	Get(r)
```

Чтобы найти комментарии к уже полученной модели, передайте её в `WhereBelongsTo`. Метод сравнивает значения обоих столбцов, типа и ключа, поэтому видео с тем же ID, что и у поста, не подойдёт:

```go
comments, err := model.Query[models.Comment]().WhereBelongsTo(&post).Get(r)
```

Запрос `model.Related[models.Comment](&post)` читает те же строки со стороны родительской модели.

Чтобы отфильтровать по типу родительской модели без её экземпляра, сравните значение столбца типа с именем полиморфного типа, которое возвращает `model.MorphName`. Этот запрос найдёт все комментарии к видео:

```go
onVideos, err := model.Query[models.Comment]().
	WhereEq("commentable_type", model.MorphName[models.Video]()).
	Get(r)
```

<a name="writing-polymorphic-relationships"></a>
### Запись через полиморфные отношения

Когда вы [создаёте комментарий через отношение родительской модели](#creating-related-models), Laravel заполняет оба столбца: тип и ключ. Например, этот код создаёт комментарий к посту:

```go
comment := models.Comment{Body: form.Body}
if err := model.CreateRelated(r, &post, &comment); err != nil {
	return web.Fail(err)
}
```

Чтобы задать родительскую модель напрямую, передайте любую модель, которая реализует интерфейс, в `model.Associate`. Функция заполняет столбцы типа и ключа и помещает копию родительской модели в поле `Commentable`. После этого чтение `comment.Commentable` не выполняет запрос:

```go
comment := models.Comment{Body: "Great video!"}
model.Associate(&comment, &video)

if err := model.Create(r, &comment); err != nil {
	return web.Fail(err)
}
```

Чтобы перенести комментарий к другой родительской модели, свяжите комментарий с новой моделью, а затем сохраните его с помощью `model.Save(r, &comment)`.

Иногда родительскую модель задают в форме. Например, при редактировании изображения пользователь может выбрать из списка пост или пользователя, которому оно принадлежит. Примите тип и ключ родительской модели как поля формы и найдите модель с помощью `model.FindMorph`. В качестве аргумента типа укажите интерфейс отношения `morph_to`. Функция ищет только среди моделей из `Morphs`, которые реализуют этот интерфейс:

```go
type ImageOwner struct {
	ImageableType string `json:"imageable_type"`
	ImageableID   int64  `json:"imageable_id"`
}

func (f *ImageOwner) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.ImageableType, rule.Required, rule.In("post", "user")),
		rule.Field(&f.ImageableID, rule.Required),
	)
}

func UpdateOwner(r *web.Request) *web.Response {
	image, err := model.FromRoute[models.Image](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[ImageOwner]()
	if err != nil {
		return web.Fail(err)
	}

	owner, err := model.FindMorph[models.Imageable](r, form.ImageableType, form.ImageableID)
	if err != nil {
		return web.Fail(err)
	}

	model.Associate(&image, owner)

	if err := model.Save(r, &image); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если указанный тип не соответствует ни одной модели, реализующей интерфейс, или в таблице этой модели нет строки с указанным ключом, `FindMorph` возвращает `*db.NotFoundError`. Если передать эту ошибку в `web.Fail`, ответ вернётся с кодом 404.

<a name="many-to-many-polymorphic-relationships"></a>
### Полиморфные отношения «многие ко многим»

Полиморфное отношение «многие ко многим» часто используют для тегов. Например, у поста и у видео может быть много тегов, а каждый тег может встречаться во многих постах и видео. Все связи хранятся в одной промежуточной таблице `taggables`. В каждой строке записаны ключ тега, а также тип и ключ модели, которой назначен тег:

```go
func createTaggablesTable(ctx context.Context) error {
	return schema.Create(ctx, "taggables", func(table *schema.Blueprint) {
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()
		table.Morphs("taggable")

		table.Unique("tag_id", "taggable_type", "taggable_id")
	})
}
```

Каждая модель, которой можно назначить тег, объявляет отношение `morph_to_many`, а модель `Tag` объявляет по одному отношению `morphed_by_many` для каждого типа, которому может назначаться тег. Опция `name` задаёт префикс столбцов типа и ключа в промежуточной таблице, поэтому при `name=taggable` читаются столбцы `taggable_type` и `taggable_id`:

```go
// models/post.go
Tags []Tag `json:"tags,omitzero" model:"morph_to_many,name=taggable"`
```

```go
// models/tag.go
type Tag struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts  []Post  `json:"posts,omitzero" model:"morphed_by_many,name=taggable"`
	Videos []Video `json:"videos,omitzero" model:"morphed_by_many,name=taggable"`
}
```

По умолчанию промежуточная таблица называется как значение `name` во множественном числе, так что `taggable` становится `taggables`. Имя столбца тега образуется из имени модели тега в формате snake case с суффиксом `_id`. Поэтому для `Tag` читается `tag_id`. Если имена отличаются от принятых по умолчанию, задайте имя таблицы через `table`, а имя столбца — через `related_column` в `morph_to_many` или через `parent_column` в `morphed_by_many`. С обеих сторон отношения типы моделей уже указаны в полях, поэтому интерфейс и запись в `Morphs` не нужны.

Эти отношения работают так же, как [`belongs_to_many`](#belongs-to-many), и тоже поддерживают тип элемента, который [содержит строку промежуточной таблицы](#defining-join-row-models). Они читают только строки промежуточной таблицы, в которых записано имя полиморфного типа модели. Функции `model.Attach`, `Detach`, `Sync`, `Toggle`, `UpdateJoinRow` и `CreateRelated` сами записывают значение в столбец `taggable_type`. Поэтому синхронизация тегов поста никогда не затрагивает теги видео:

```go
if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
	return web.Fail(err)
}

if err := model.Attach(r, &video, tag); err != nil {
	return web.Fail(err)
}
```

<a name="serializing-relationships"></a>
## Сериализация отношений

Когда вы возвращаете модель в JSON через `web.JSON` или в props [Inertia](inertia.md), каждое загруженное отношение сериализуется под именем из тега `json` его поля. Так страница получает связанные модели без отдельной структуры ответа. Незагруженное отношение равно nil, поэтому `omitzero` в теге `json` исключает его из ответа. В ответ попадают только загруженные отношения:

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("posts").FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

Этот обработчик возвращает пользователя вместе с загруженным массивом `posts`. Загруженное отношение без моделей сериализуется как `[]`:

```json
{
	"id": 1,
	"name": "Taylor",
	"posts": [
		{
			"id": 1,
			"user_id": 1,
			"title": "Hello"
		}
	]
}
```

Для отношений с одной связанной моделью Laravel различает отсутствие записи и незагруженное отношение. Например, с тегом `json:"editor,omitzero"` `web.JSON` и Inertia не включают поле `editor` в ответ, пока вы не загрузите отношение. Если у поста нет редактора, после загрузки в ответе появится `"editor": null`. При прямом вызове `json.Marshal` в Go поле со значением nil в обоих случаях не попадёт в JSON.

Для связанных моделей действуют те же [правила сериализации](models.md#serializing-models), что и для возвращаемой модели. Поэтому поля связанных моделей с тегом `json:"-"` остаются на сервере.

<a name="serializing-aggregates"></a>
#### Сериализация агрегатов

Количество или агрегат сериализуется под именем из тега `json` своего поля (`comments_count` или `posts_votes`), на одном уровне со столбцами модели:

```json
{
	"id": 1,
	"title": "Hello",
	"comments_count": 3
}
```

Поля-указатели, например `*int` и `*bool`, остаются nil, пока запрос их не загрузит. Поэтому `omitzero` исключает незагруженные результаты подсчёта и агрегаты из JSON-ответа. Результат подсчёта, равный нулю, по-прежнему сериализуется как `"comments_count": 0`, а загруженный результат проверки наличия при отсутствии связанных моделей — как `"has_posts": false`. Если же задать агрегату обычный тип `int` или `bool`, то запросы, которые его не загружают, всё равно отправят клиенту `0` или `false`, а добавление `omitzero` исключит даже загруженные значения, если они равны нулю или `false`.

<a name="serializing-join-rows"></a>
#### Сериализация строк промежуточной таблицы

Если тип элемента отношения [содержит строку промежуточной таблицы](#defining-join-row-models), эта строка сериализуется внутри каждой связанной модели. Ключ берётся из тега `json` поля, в котором хранится строка, например `join`:

```json
{
	"id": 1,
	"name": "Taylor",
	"roles": [
		{
			"id": 2,
			"name": "admin",
			"join": {
				"level": "owner",
				"created_at": "2026-11-10T09:00:00Z",
				"updated_at": "2026-11-10T09:00:00Z"
			}
		}
	]
}
```

<a name="serializing-polymorphic-relationships"></a>
#### Сериализация полиморфных отношений

Загруженное отношение `morph_to` сериализуется как модель, которую оно содержит, без поля с типом этой модели. Чтобы узнать тип родительской модели, прочитайте столбец типа комментария (`"commentable_type": "clip"` для видео):

```json
{
	"id": 4,
	"body": "Great video!",
	"commentable_type": "clip",
	"commentable_id": 1,
	"commentable": {
		"id": 1,
		"name": "Intro"
	}
}
```
