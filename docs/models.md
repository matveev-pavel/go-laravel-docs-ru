# База данных: модели

- [Введение](#introduction)
- [Объявление моделей](#declaring-models)
    - [Имена таблиц и столбцов](#table-and-column-names)
    - [Первичные ключи](#primary-keys)
    - [Объявление полей](#defining-fields)
    - [Значения по умолчанию в базе данных](#database-defaults)
    - [Метки времени](#timestamps)
    - [Столбцы с перечислениями](#enum-columns)
    - [Столбцы JSON](#json-columns)
    - [Значения из нескольких столбцов](#values-over-several-columns)
- [Получение моделей](#retrieving-models)
    - [Фильтрация моделей](#filtering-models)
    - [Агрегаты](#aggregates)
    - [Сравнение с подзапросами](#comparing-with-subqueries)
    - [Пагинация результатов](#paginating-results)
    - [Scope для запросов](#scopes)
    - [Чтение порциями и потоковая обработка](#chunking-and-streaming)
    - [Сортировка результатов](#ordering-results)
    - [Сравнение моделей](#comparing-models)
- [Поиск модели по параметру маршрута](#finding-a-model-from-a-route)
    - [Настройка ключа маршрута](#customizing-the-key)
    - [Вложенные модели](#nested-models)
- [Создание моделей](#creating-models)
    - [Получение значений из формы](#taking-values-from-a-form)
    - [Создание нескольких моделей](#creating-many-models)
    - [Поиск или создание моделей](#finding-or-creating-models)
    - [Вставка с обновлением при конфликте](#upserts)
    - [Копирование моделей](#replicating-models)
- [Обновление моделей](#updating-models)
    - [Обновление только полей из запроса](#updating-only-the-fields-a-request-sends)
    - [Сохранение всех столбцов](#saving-every-column)
    - [Увеличение и уменьшение значения столбца](#incrementing-a-column)
    - [Обновление нескольких строк](#updating-many-rows)
    - [Повторная загрузка из базы данных](#reloading-from-the-database)
- [Удаление моделей](#deleting-models)
- [Модели в транзакциях](#models-in-transactions)
- [Сериализация моделей](#serializing-models)
- [Hook моделей](#hooks)
- [События](#events)
    - [Отключение отправки событий](#muting-events)
    - [Какие операции вызывают hook и отправляют события](#which-writes-run-hooks-and-events)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel есть встроенные средства объектно-реляционного отображения (ORM) для работы с базой данных через обычные структуры Go. Каждой таблице соответствует модель. Через неё можно получать, добавлять, обновлять и удалять записи без шаблонного SQL-кода.

Модель — это структура Go, которая представляет строку в таблице базы данных. Встройте `model.Model`, чтобы Laravel запоминал, через какое соединение получена строка и какие [отношения](model-relationships.md#reading-loaded-relationships) вы загрузили. Столбцы, включая первичный ключ и метки времени, вы объявляете сами.

Для начала [настройте базу данных](database.md#configuration) и создайте таблицу модели с помощью [миграции](migrations.md). Храните модели в пакете `models` приложения рядом с готовой моделью `User`, по одной модели на файл.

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
	Body        *string    `json:"body"`
	Votes       int64      `json:"votes" db:",default"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`

	User *User `json:"user,omitzero" model:"belongs_to"`
}
```

Столбцам, допускающим NULL, соответствуют поля-указатели (`*string`, `*time.Time`). В Go указатель равен `nil`, если в базе стоит `NULL`. Тег `db:",default"` помечает столбец со [значением по умолчанию в базе данных](#database-defaults). При создании записи такой столбец можно пропустить и получить значение, которое подставила база. Полю `User` столбец не соответствует. Оно задаёт [отношение](model-relationships.md#belongs-to) с пользователем, написавшим пост.

Запрос к модели можно выполнить прямо из обработчика маршрута. Каждая функция пакета `model` принимает `context.Context` с соединением приложения с базой данных. Тип `*web.Request` реализует `context.Context`.

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().
		WhereGt("votes", 100).
		WhereNotNull("published_at").
		Latest("published_at").
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Index", inertia.Props{"posts": posts})
}
```

`Get` возвращает `[]models.Post`. Если подходящих строк нет, метод возвращает пустой slice вместо `nil`, поэтому в JSON-ответе получается `[]` вместо `null`.

<a name="declaring-models"></a>
## Объявление моделей

Объявите поле `ID` и по одному полю для каждого дополнительного [столбца](#defining-fields). Тип поля в Go определяет, как Laravel читает и записывает соответствующий столбец. Встроенная структура `model.Model` не добавляет столбцов в базу данных и полей в JSON.

Выполнять запросы и сохранять структуру можно и без `model.Model`. В этом случае Laravel распознаёт отношение как загруженное, только если его поле содержит значение, отличное от nil. Функция `model.Is` при этом сравнивает только первичные ключи.

При сериализации моделей в JSON используются стандартные теги `json`. Как выбрать поля для ответов JSON и Inertia, описано в разделе [Сериализация моделей](#serializing-models).

<a name="table-and-column-names"></a>
### Имена таблиц и столбцов

Laravel определяет имена таблиц и столбцов по соглашениям. Для большинства моделей их переопределять не нужно.

| Соглашение | Правило | Как переопределить |
| --- | --- | --- |
| Таблица | Имя структуры во множественном числе, слова разделены подчёркиваниями и записаны строчными буквами. Для `BlogPost` это `blog_posts`, для `Category` — `categories` | Реализуйте `TableName() string` |
| Столбец | Имя поля строчными буквами с подчёркиваниями между словами. Для `UserID` это `user_id`, для `PublishedAt` — `published_at`, для `GitHubToken` — `git_hub_token` | Тег `db:"is_admin"` у поля |
| Поле без столбца | ORM игнорирует поле | Тег `db:"-"` или тег `model` для [отношения](model-relationships.md) |

```go
type Person struct {
	model.Model

	ID    int64  `json:"id"`
	Admin bool   `json:"admin" db:"is_admin"`
	Notes string `json:"-" db:"-"`
}

func (Person) TableName() string {
	return "members"
}
```

<a name="primary-keys"></a>
### Первичные ключи

Laravel определяет способ генерации первичных ключей по типу поля `ID` и его тегу `db`. В большинстве таблиц база данных назначает ключ типа `int64` с автоинкрементом.

| Поле ключа | Как получают новые ключи |
| --- | --- |
| `int64`, `int32` и другие целочисленные типы | Значение назначает база данных (например, в столбце с автоинкрементом, созданном через `table.ID()`) |
| `uuid.UUID` | При нулевом значении `Create`, `FirstOrCreate`, `InsertMany` и `Upsert` генерируют UUID версии 7, которые можно сортировать по времени. С тегом `db:",default"` ключ назначает база данных |
| `string` с тегом `db:",uuid"` | Если поле пустое, Laravel генерирует строку с UUID версии 7 |
| `string` с тегом `db:",ulid"` | Если поле пустое, Laravel генерирует строку с ULID из 26 символов |
| Обычный `string` или пользовательский тип | Ключ нужно указать явно при создании модели |

Если вы сами зададите ключ типа `uuid.UUID` или ключ с тегом `db:",uuid"` либо `db:",ulid"` перед созданием модели, Laravel сохранит ваше значение. Если пользовательский тип ключа реализует `encoding.TextUnmarshaler`, как `uuid.UUID`, функция [`model.FromRoute`](#finding-a-model-from-a-route) сможет прочитать ключ из параметров маршрута.

<a name="defining-fields"></a>
### Объявление полей

Для столбцов, допускающих NULL, используйте указатели (`*T`). Поля со значением по умолчанию в базе помечайте тегом `db:",default"`, чтобы их можно было пропустить при создании записей.

Например, у модели `Invoice` могут быть числовые поля, в том числе для точных десятичных чисел, а также поля для календарных дат, IP-адресов и меток времени.

```go
// models/invoice.go
package models

import (
	"net/netip"
	"time"
	"uuid"

	"go.laravel.com/date"
	"go.laravel.com/model"
	"go.laravel.com/numeric"
)

type Invoice struct {
	model.Model

	ID         uuid.UUID       `json:"id"`
	Number     string          `json:"number"`
	Subtotal   numeric.Decimal `json:"subtotal"`
	Paid       bool            `json:"paid" db:",default"`
	DueOn      *date.Date      `json:"due_on"`
	BilledFrom *netip.Addr     `json:"billed_from"`
	CreatedAt  time.Time       `json:"created_at"`
	UpdatedAt  time.Time       `json:"updated_at"`
}
```

Laravel поддерживает следующие типы полей без дополнительной настройки. Для столбца, допускающего NULL, можно использовать указатель `*T` на любой из них.

| Тип Go | Импорт | Вид столбца |
| --- | --- | --- |
| `int64`, `int32` и другие целочисленные типы | Встроенные типы | Целые числа со знаком и без знака |
| `float32`, `float64` | Встроенные типы | Числа с плавающей точкой |
| `numeric.Decimal` | `go.laravel.com/numeric` | Точные [десятичные числа](database.md#dates-times-and-decimals) (денежные суммы, ставки) |
| `bool` | Встроенный тип | Логические значения |
| `string` или пользовательский строковый тип | Встроенный тип | Текст / `VARCHAR` и [столбцы с перечислениями](#enum-columns) |
| `[]byte` | Встроенный тип | Двоичные данные / `BLOB` / `BYTEA` |
| `time.Time` | `time` | Метки времени (`TIMESTAMPTZ` / `TIMESTAMP`) |
| `date.Date` | `go.laravel.com/date` | Календарные даты |
| `uuid.UUID` | `uuid` | Значения [UUID](database.md#enums-uuids-and-ip-addresses) |
| `netip.Addr` | `net/netip` | [IP-адреса](database.md#enums-uuids-and-ip-addresses) |
| `db.JSON[T]` | `go.laravel.com/db` | [Столбцы JSON](#json-columns) |
| `db.Vector` | `go.laravel.com/db` | Векторные embedding (`pgvector` / MariaDB) |
| `crypt.Encrypted[T]` | `go.laravel.com/crypt` | [Зашифрованные столбцы](encryption.md#encrypting-model-columns) |

В полях модели также можно напрямую использовать пользовательские типы, которые реализуют `driver.Valuer` и `sql.Scanner`. Если у нескольких моделей есть общие столбцы, например `CreatedAt` и `UpdatedAt`, их можно объединить во встроенную структуру. Её поля будут соответствовать столбцам так же, как если бы они были объявлены прямо в модели.

<a name="database-defaults"></a>
### Значения по умолчанию в базе данных

По умолчанию `model.Create` записывает все столбцы, включая те, поля которых остались с нулевыми значениями. Если у столбца есть значение по умолчанию, нулевое значение Go его перекроет. Например, в столбец `status` со значением по умолчанию `'draft'` попадёт `""`.

Помечайте такие поля тегом `db:",default"`. Если помеченное поле содержит нулевое значение, `model.Create` пропускает столбец в `INSERT`. База подставляет значение по умолчанию, а Laravel считывает сохранённое значение обратно в структуру.

```go
type Order struct {
	model.Model

	ID        int64     `json:"id"`
	Status    string    `json:"status" db:",default"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

Если явно задать полю значение (`Order{Status: "paid"}`), будет записано именно оно. Опцию `default` можно указать вместе с собственным именем столбца, например `db:"state,default"`.

Go не отличает явно заданное нулевое значение от пропущенного поля. Чтобы записать нулевое значение в столбец со значением по умолчанию, используйте указатель (например, `Active *bool`, если для `active` по умолчанию задано `true`). При `nil` сработает значение по умолчанию в базе, а указатель на `false` запишет `false`.

<a name="timestamps"></a>
### Метки времени

Если в модели есть поля `CreatedAt` и `UpdatedAt` (типа `time.Time` или `*time.Time`, в соответствии с [`table.Timestamps()`](schema.md#column-types)), Laravel автоматически заполняет оба при вызове `model.Create` и меняет `UpdatedAt` при каждом обновлении. Если вы явно задали метку времени до создания модели, Laravel сохранит это значение. Такой приём удобен при импорте старых записей.

Методы запроса к модели (`Update`, `Increment` и `Decrement`) тоже обновляют `updated_at`. Прямые запросы через [`db.Table`](queries.md) не заполняют метки времени автоматически, поэтому задавайте их явно, когда они нужны.

<a name="enum-columns"></a>
### Столбцы с перечислениями

Чтобы хранить перечисление в текстовом столбце, объявите строковый тип с константой для каждого варианта. Значения именованных строковых типов читаются и записываются как текст без дополнительных методов.

```go
// models/customer.go
package models

import "go.laravel.com/model"

type Plan string

const (
	Free Plan = "free"
	Pro  Plan = "pro"
)

type Customer struct {
	model.Model

	ID    int64  `json:"id"`
	Email string `json:"email"`
	Plan  Plan   `json:"plan"`
}
```

Поля с перечислениями можно использовать напрямую в запросах и операциях записи, например `WhereEq("plan", models.Pro)` и `db.Values{"plan": models.Pro}`. Для структурированных значений с дополнительными полями используйте [столбец JSON](#json-columns).

<a name="json-columns"></a>
### Столбцы JSON

Если столбец хранит структурированные данные JSON, например настройки пользователя или интеграции, опишите их структуру и оберните её в [`db.JSON[T]`](database.md#json-columns-and-types-of-your-own). В миграции объявите столбец через `table.JSON` или `table.JSONB`.

```go
// models/user.go
type Preferences struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

type User struct {
	model.Model

	ID          int64                `json:"id"`
	Email       string               `json:"email"`
	Preferences db.JSON[Preferences] `json:"preferences"`
}
```

`model.Create` сериализует значение в JSON. При чтении модели данные декодируются в `user.Preferences.V`. При вызове `model.Update`, `model.Query[T]().Update`, `model.FirstOrCreate` и `model.UpdateOrCreate` можно передать само значение, указатель на него или поле типа `validation.Sometimes` прямо в `db.Values`, без вызова `db.NewJSON`. Чтобы обновить значение по одному вложенному ключу без замены всего документа JSON, используйте запись со стрелкой (`column->key`) в [`model.Update`](#updating-models). Вызов `model.Update` записывает изменение в SQL и считывает новое значение столбца в структуру. Вызов `Update` у запроса обновляет все подходящие строки одним оператором.

```go
err := model.Update(r, &user, db.Values{"preferences->theme": "dark"})

_, err = model.Query[models.User]().
	WhereEq("id", user.ID).
	Update(r, db.Values{"preferences->notifications": false})
```

Та же запись со стрелкой позволяет фильтровать модели по ключам JSON.

```go
darkModeUsers, err := model.Query[models.User]().
	WhereEq("preferences->theme", "dark").
	Get(r)
```

О выражениях для путей JSON, а также о `WhereJSONContains` и `WhereJSONLength` читайте в [разделе о столбцах JSON в конструкторе запросов](queries.md#json-columns).

<a name="values-over-several-columns"></a>
### Значения из нескольких столбцов

Если значение занимает несколько столбцов, объявите структуру с полями для этих столбцов и пометьте поле модели тегом `db:",embed"`. Например, у цены можно хранить сумму и валюту в отдельных столбцах, чтобы суммировать и индексировать их по отдельности.

```go
// models/order.go
type Money struct {
	Amount   int64  `json:"amount"`
	Currency string `json:"currency"`
}

type Order struct {
	model.Model

	ID       int64 `json:"id"`
	Total    Money `json:"total" db:",embed"`
	Refunded Money `json:"refunded" db:"refund,embed"`
}
```

По умолчанию Laravel использует имя столбца поля модели как префикс для каждого столбца встроенной структуры. Так, `Total` соответствует столбцам `total_amount` и `total_currency`, а `Refunded` с тегом `db:"refund,embed"` — столбцам `refund_amount` и `refund_currency`. Чтобы использовать имена столбцов встроенной структуры без префикса, встройте её анонимно (`struct { ID int64; Money }`).

Если передать значение `Money` в `model.Create`, `model.Update` или `WhereEq`, Laravel подставит значения всех его столбцов. Отдельные столбцы можно указывать по имени при фильтрации, сортировке или выборке значений.

```go
order := models.Order{Total: models.Money{Amount: 1500, Currency: "USD"}}
err := model.Create(r, &order)

err = model.Update(r, &order, db.Values{"refund": models.Money{Amount: 500, Currency: "USD"}})

matching, err := model.Query[models.Order]().WhereEq("total", order.Total).Get(r)
large, err := model.Query[models.Order]().WhereGt("total_amount", 1000).Get(r)
```

При сериализации в JSON встроенные поля становятся вложенными объектами (`"total": {"amount": 1500, "currency": "USD"}`). Тег `db:",embed"` также работает в запросах через [`db.Table`](queries.md).

<a name="retrieving-models"></a>
## Получение моделей

Объявив модель и создав её таблицу миграцией, можно получить все записи из таблицы с помощью `model.Query` и `Get`.

```go
posts, err := model.Query[models.Post]().Get(r)
```

Чтобы добавить фильтрацию, сортировку, лимит или [пагинацию](pagination.md), вызовите соответствующие методы [конструктора запросов](queries.md) цепочкой перед `Get`.

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	Latest("published_at").
	Limit(10).
	Get(r)
```

Чтобы получить одну модель по первичному ключу, вызовите `model.Find`. Если подходящей строки нет, `Find` вернёт `*db.NotFoundError`, а `web.Fail` автоматически преобразует эту ошибку в ответ с кодом `404`.

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.Find[models.Post](r, r.PathValue("post"))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

Если ключ модели берётся из параметра маршрута, обычно используют [`model.FromRoute`](#finding-a-model-from-a-route). Эта функция также приводит к ответу `404`, если параметр разобрать не удалось, например в `/posts/hello`. Если вы хотите обработать отсутствие строки самостоятельно, используйте проверку `db.IsNotFound(err)`. Она распознаёт и `*db.NotFoundError`, и `sql.ErrNoRows`.

Чтобы получить несколько моделей по их ID одним запросом, передайте эти ID в `FindMany`. Метод вернёт найденные модели в порядке, заданном запросом, и пропустит ID, для которых строк нет.

```go
posts, err := model.Query[models.Post]().OrderBy("title").FindMany(r, form.PostIDs)
```

Чтобы получить первую модель, подходящую под запрос, вызовите `First`. Если подходящих строк нет, метод вернёт `*db.NotFoundError`. Если запрос должен найти ровно одну строку, вызовите `Sole`. Этот метод дополнительно возвращает `*db.MultipleRowsError`, если подходящих строк больше одной.

```go
post, err := model.Query[models.Post]().
	WhereGt("votes", 100).
	Latest("published_at").
	First(r)

post, err = model.Query[models.Post]().WhereEq("slug", slug).Sole(r)
```

Чтобы извлечь первичные ключи из slice с моделями, передайте его в `model.Keys`.

```go
users, err := model.Query[models.User]().OrderBy("name").Limit(10).Get(r)
if err != nil {
	return web.Fail(err)
}

posts, err := model.Query[models.Post]().WhereIn("user_id", model.Keys(users)).Get(r)
```

Чтобы получить значения одного столбца без загрузки моделей целиком, вызовите `Pluck` для получения slice со значениями или `Value` для получения значения из первой подходящей строки.

```go
titles, err := model.Query[models.Post]().OrderBy("title").Pluck[string](r, "title")

title, err := model.Query[models.Post]().WhereEq("id", 1).Value[string](r, "title")
```

> [!NOTE]
> Запросы к моделям выбирают все столбцы, чтобы заполнить структуру. Чтобы добавить вычисляемые значения из связанных строк, например число комментариев к каждому посту, используйте [`WithCount` и другие агрегатные методы для отношений](model-relationships.md#counting-related-models). Чтобы выбрать только часть столбцов в собственную структуру, используйте [`db.Table`](queries.md#retrieving-rows).

<a name="filtering-models"></a>
### Фильтрация моделей

Чтобы сузить выборку, вызовите подходящий helper (`WhereEq`, `WhereNe`, `WhereLt`, `WhereLe`, `WhereGt`, `WhereGe`) или явно задайте оператор в `Where`. Условия в цепочке соединяются через `AND`.

```go
posts, err := model.Query[models.Post]().
	WhereEq("user_id", user.ID).
	WhereGe("votes", 10).
	WhereNotNull("published_at").
	Get(r)
```

Запросы к моделям поддерживают те же условия, что и конструктор запросов.

| Метод | Условие для значения столбца |
| --- | --- |
| `WhereEq`, `WhereNe`, `WhereLt`, `WhereLe`, `WhereGt`, `WhereGe` | Сравнивается с `value` через `=`, `<>`, `<`, `<=`, `>` или `>=` |
| `Where(column, operator, value)` | Сравнивается с `value` через `=`, `<>`, `<`, `<=`, `>`, `>=`, `like` или `not like` |
| `WhereIn(column, values)`, `WhereNotIn` | Входит или не входит в slice либо результат [подзапроса](#comparing-with-subqueries). При пустом slice условию `WhereIn` не соответствует ни одна строка, а условию `WhereNotIn` соответствуют все строки |
| `WhereBetween(column, low, high)` | Находится между двумя значениями |
| `WhereNull(column)`, `WhereNotNull` | Равно или не равно `NULL` |
| `WhereLike(column, pattern, caseSensitive)` | Соответствует шаблону `like` (также доступны `OrWhereLike`, `WhereNotLike` и `OrWhereNotLike`) |
| `WhereColumn(first, operator, second)` | Сравнивается со значением другого столбца той же строки |
| `WherePast(column)`, `WhereFuture` | Предшествует текущему моменту или следует за ним |
| `WhereToday(column)`, `WhereBeforeToday`, `WhereAfterToday` | Попадает в текущий день по UTC, предшествует ему или следует за ним |

Используйте `OrWhere` (а также `OrWhereEq`, `OrWhereGt` и другие методы), чтобы соединить условия через `OR`. Метод `WhereGroup` заключает группу условий в скобки.

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	WhereGroup(func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 100).OrWhereEq("user_id", user.ID)
	}).
	Get(r)
```

При построении запроса Laravel сверяет имя каждого столбца со схемой модели и сразу вызывает панику, если в имени есть опечатка.

```text
model: Post has no column "vots": its columns are id, user_id, title, body, votes, published_at, created_at, updated_at
```

Поскольку неизвестный столбец вызывает панику, всегда сверяйте имена столбцов, полученные от пользователя, со списком разрешённых, прежде чем передавать их в условие запроса. Это касается, например, параметров сортировки.

Для фильтрации по присоединённой таблице добавьте её имя перед именами столбцов. Имена без префикса относятся к таблице модели.

```go
posts, err := model.Query[models.Post]().
	Join("users", "users.id", "=", "user_id").
	WhereEq("users.active", true).
	Get(r)
```

Для выражений, специфичных для вашей базы данных и не поддерживаемых методами запроса, используйте `WhereRaw`. Этот метод не проверяет имена столбцов.

```go
posts, err := model.Query[models.Post]().
	WhereGt("votes", 100).
	WhereRaw("extract(dow from created_at) = ?", 1).
	Get(r)
```

Запросы к моделям неизменяемы. Каждый вызов, добавляющий условие к запросу, возвращает новый конструктор, а исходный остаётся прежним. Поэтому можно сохранить базовый запрос в переменной и получить из него несколько разных запросов.

<a name="aggregates"></a>
### Агрегаты

У запросов к моделям те же агрегатные методы, что и у [запросов через `db.Table`](queries.md#aggregates), а именно `Count`, `CountDistinct`, `Exists`, `Sum`, `Avg`, `Min` и `Max`. Методы `Sum`, `Avg`, `Min` и `Max` принимают тип результата как аргумент типа.

```go
published, err := model.Query[models.Post]().WhereNotNull("published_at").Count(r)

hasDrafts, err := model.Query[models.Post]().WhereNull("published_at").Exists(r)

totalVotes, err := model.Query[models.Post]().Sum[int64](r, "votes")
averageVotes, err := model.Query[models.Post]().Avg[*float64](r, "votes")
topVotes, err := model.Query[models.Post]().Max[*int64](r, "votes")
```

Если подходящих строк нет, `Sum` возвращает `0`. SQL возвращает `NULL` для `Avg`, `Min` и `Max` на пустом множестве. Поэтому, если запрос может не найти ни одной строки, укажите тип указателя (`*float64` или `*int64`).

<a name="comparing-with-subqueries"></a>
### Сравнение с подзапросами

Если фильтр зависит от значений другой таблицы или агрегата по нескольким строкам, вызовите `Select` у запроса к модели или у запроса через `db.Table`. Передайте результат напрямую в `WhereIn` или `Where`, чтобы база данных вычислила подзапрос в рамках одного оператора.

```go
banned := model.Query[models.User]().WhereEq("banned", true).Select("id")

posts, err := model.Query[models.Post]().WhereIn("user_id", banned).Get(r)

average := db.Table("posts").SelectRaw("avg(votes)")

popular, err := model.Query[models.Post]().WhereGt("votes", average).Get(r)
```

Как и другие методы построения запроса, `Select` сверяет имена столбцов с полями модели.

<a name="paginating-results"></a>
### Пагинация результатов

Для длинного списка моделей замените `Get` на `Paginate`. Метод вернёт одну страницу записей и метаданные пагинации. Метод `r.Page` читает номер текущей страницы из запроса.

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	Latest("published_at").
	Paginate(r, r.Page(15))
```

Можно также использовать `SimplePaginate` для ссылок на предыдущую и следующую страницы без подсчёта общего числа строк или `CursorPaginate` для больших наборов данных. Как выводить ссылки пагинации и настраивать URL, описано в [руководстве по пагинации](pagination.md).

<a name="scopes"></a>
### Scope для запросов

Scope позволяет вынести повторно используемые условия запроса в обычные функции рядом с моделью. Чтобы применить их к запросу, вызовите `Scope`.

```go
// models/post.go
func Popular(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereGt("votes", 100)
}

func Published(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereNotNull("published_at")
}
```

```go
posts, err := model.Query[models.Post]().
	Scope(models.Popular).
	Scope(models.Published).
	Latest("published_at").
	Get(r)
```

Чтобы scope принимал параметры, возвращайте функцию, которая применяет условия к запросу.

```go
func By(userID int64) func(*model.Builder[Post]) *model.Builder[Post] {
	return func(q *model.Builder[Post]) *model.Builder[Post] {
		return q.WhereEq("user_id", userID)
	}
}
```

Используйте [`WhereContainsIf`](queries.md#conditional-clauses), чтобы искать по заголовкам, только если посетитель ввёл поисковый запрос. Laravel воспринимает `%` и `_` как обычные символы. Чтобы применить сразу несколько условий, используйте `When`.

```go
posts, err := model.Query[models.Post]().
	WhereContainsIf(search != "", "title", search).
	When(publishedOnly, func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at")
	}).
	Get(r)
```

<a name="chunking-and-streaming"></a>
### Чтение порциями и потоковая обработка

Если [консольная команда](console.md) или фоновый job обрабатывает тысячи строк, загружайте записи порциями, чтобы не держать всю таблицу в памяти. Метод `ChunkByID` обходит таблицу страницами в порядке первичного ключа. Во время такого обхода можно безопасно обновлять или удалять строки.

```go
func DeleteUnvotedPosts(ctx context.Context) error {
	unvoted := model.Query[models.Post]().WhereEq("votes", 0)

	for posts, err := range unvoted.ChunkByID(ctx, 100) {
		if err != nil {
			return err
		}
		for _, post := range posts {
			if err := model.Delete(ctx, &post); err != nil {
				return err
			}
		}
	}

	return nil
}
```

Метод `LazyByID` также загружает записи страницами, но выдаёт модели по одной (`for post, err := range unvoted.LazyByID(ctx, 100)`). Методы `ChunkByIDDesc` и `LazyByIDDesc` обходят первичные ключи в порядке убывания.

Метод `Chunk` разбивает результаты на страницы с помощью `OrderBy` из запроса и `OFFSET`. Это удобно для проходов только на чтение в заданном порядке. Избегайте этого метода, если изменение или удаление строк влияет на фильтрацию или сортировку. Методы `Chunk`, `ChunkByID` и `LazyByID` поддерживают [жадную загрузку](model-relationships.md#eager-loading).

Метод `Cursor` выполняет один запрос и выдаёт модели по одной, не сохраняя страницы в буфере. Метод не загружает отношения жадно и держит курсор базы данных открытым до конца обхода, поэтому обработка в цикле должна занимать мало времени.

<a name="ordering-results"></a>
### Сортировка результатов

Для сортировки по возрастанию используйте `OrderBy`, по убыванию — `OrderByDesc`. Если значения по одному критерию равны, порядок определяется следующим критерием в цепочке вызовов.

```go
posts, err := model.Query[models.Post]().
	OrderByDesc("votes").
	OrderBy("title").
	Get(r)
```

Методы `Latest()` и `Oldest()` сортируют записи по `created_at`. Первый выводит сначала новые записи, второй — старые. Чтобы отсортировать записи по другому столбцу, передайте его имя, например `Latest("published_at")`.

```go
posts, err := model.Query[models.Post]().Latest().Limit(10).Get(r)
```

Чтобы упорядочить модели по значению из другой таблицы, например отсортировать пользователей по времени последнего входа, передайте скалярный подзапрос через [`db.Table`](queries.md) в `OrderBySub` или `OrderBySubDesc`.

```go
lastLogin := db.Table("logins").
	SelectRaw("max(created_at)").
	WhereColumn("logins.user_id", "=", "users.id")

users, err := model.Query[models.User]().OrderBySubDesc(lastLogin).Get(r)
```

Как сортировать по числу связанных записей, описано в разделе [Сортировка по числу связанных записей](model-relationships.md#filtering-by-the-number-of-related-models).

Чтобы задать собственный порядок вместо сортировки по алфавиту или числам, используйте `InOrderOf`. Например, можно поставить срочные обращения в поддержку перед обращениями с высоким приоритетом. Строки со значениями, которых нет в списке, попадут в конец.

```go
// models/ticket.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Priority string

const (
	Low    Priority = "low"
	Medium Priority = "medium"
	High   Priority = "high"
	Urgent Priority = "urgent"
)

type Ticket struct {
	model.Model

	ID        int64     `json:"id"`
	Priority  Priority  `json:"priority"`
	CreatedAt time.Time `json:"created_at"`
}
```

```go
tickets, err := model.Query[models.Ticket]().
	InOrderOf("priority", models.Urgent, models.High).
	OrderBy("created_at").
	Get(r)
```

В этом примере сначала идут срочные обращения, затем обращения с высоким приоритетом, а за ними — обращения с низким и средним приоритетом в одной группе. В каждой группе первыми идут самые старые обращения.

<a name="comparing-models"></a>
### Сравнение моделей

Чтобы проверить, представляют ли два экземпляра модели одну и ту же строку базы данных, передайте указатели в `model.Is`. Например, так можно узнать, написал ли комментарий автор поста.

```go
post, err := model.Query[models.Post]().With("user", "comments.user").Find(r, r.PathValue("post"))
if err != nil {
	return web.Fail(err)
}

for _, comment := range post.Comments {
	fromAuthor := model.Is(comment.User, post.User)
	// ...
}
```

Функция `model.Is` сравнивает первичные ключи и соединения с базой данных, через которые получены записи. Например, у пользователей из архивной и основной баз может быть один и тот же ID `1`. Laravel считает их разными пользователями. Транзакция и соединение, на котором она начата, считаются одним и тем же соединением.

Изменение значения поля, например `Name`, не влияет на сравнение. Функция `model.Is` возвращает `false`, если хотя бы один указатель равен `nil`, хотя бы один ID равен нулю или сведения о соединении есть только у одной модели. Последующие запросы по-прежнему выполняются через соединение, переданное в контексте.

<a name="finding-a-model-from-a-route"></a>
## Поиск модели по параметру маршрута

Функция `model.FromRoute` ищет параметр маршрута по имени типа модели, записанному строчными буквами с подчёркиваниями между словами. Например, для `BlogPost` она читает `{blog_post}`. Так можно загрузить `Post` из `/posts/{post}`.

```go
// routes/web.go
route.Get("/posts/{post}", posts.Show).Name("posts.show")
```

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

Если параметр называется иначе, укажите его имя явно, как в вызове `model.FromRoute[models.Post](r, "article")` для маршрута `/articles/{article}`.

Функция `FromRoute` преобразует параметр в тип поля `ID` модели и возвращает `*db.NotFoundError` (ответ `404`), если параметр не удалось разобрать или подходящей строки нет. Если у вас уже есть ключ нужного типа, например `post.UserID`, вызовите `model.Find` напрямую.

```go
author, err := model.Find[models.User](r, post.UserID)
```

<a name="customizing-the-key"></a>
### Настройка ключа маршрута

Если во всех маршрутах для модели поиск должен идти по другому столбцу вместо `id`, например по `slug`, реализуйте у модели метод `RouteKeyName() string`.

```go
// models/post.go
func (Post) RouteKeyName() string { return "slug" }
```

Когда вы передаёте модель, при генерации URL автоматически учитывается `RouteKeyName`.

```go
return web.RedirectRoute("posts.show", &post) // /posts/hello-world
```

Чтобы привязать модель к одному маршруту по другому столбцу и продолжить использовать `id` в остальных маршрутах, укажите имя столбца после двоеточия в пути маршрута.

```go
// routes/web.go
route.Get("/blog/{post:slug}", posts.Show).Name("blog.show")
```

Можно также указать столбец явно через `model.FromRouteBy` или ограничить поиск запросом к модели. Записи, которые не соответствуют запросу, дадут ответ `404`.

```go
post, err := model.FromRouteBy[models.Post](r, "post", "slug")

post, err = model.Query[models.Post]().Scope(models.Published).FromRoute(r)
```

<a name="nested-models"></a>
### Вложенные модели

Для вложенного маршрута, например `/users/{user}/posts/{post}`, ищите дочернюю модель через [отношение](model-relationships.md#querying-related-models) родительской модели. Запрос поста другого пользователя вернёт `404`, а у двух пользователей могут быть посты с одинаковым slug.

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	post, err := model.Related[models.Post](&user).FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"user": user, "post": post})
}
```

Если у `User` несколько отношений с `Post`, передайте в `Related` имя нужного отношения. Имя параметра маршрута тоже можно указать явно. Например, `model.Related[models.Post](&user, "published_posts").FromRoute(r, "article")` ищет `{article}` среди опубликованных постов пользователя.

Это работает и для отношений `belongs_to_many`. Например, по маршруту `/teams/{team}/members/{user}` можно найти только участника указанной команды.

<a name="creating-models"></a>
## Создание моделей

Функция `model.Create` вставляет строку и заполняет в структуре сгенерированный первичный ключ, [метки времени](#timestamps) и [значения по умолчанию в базе данных](#database-defaults).

```go
post := models.Post{Title: "My first post", UserID: user.ID}
if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}

return web.RedirectRoute("posts.show", &post)
```

Если вставка нарушает ограничение уникальности, например когда адрес электронной почты уже существует, `db.IsUniqueViolation(err)` возвращает `true`. Так можно вернуть понятную ошибку валидации вместо того, чтобы завершать запрос ошибкой.

<a name="taking-values-from-a-form"></a>
### Получение значений из формы

При создании модели из данных запроса учитывайте, что клиент может прислать поля, которых не было в форме. Валидируйте данные запроса в отдельную структуру для формы и переносите в модель только разрешённые поля.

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

	post := models.Post{Title: form.Title, Body: &form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

Никогда не валидируйте входные данные запроса прямо в структуру модели. Иначе клиент сможет заполнить защищённые столбцы, например `votes` или `is_admin`.

<a name="creating-many-models"></a>
### Создание нескольких моделей

Чтобы вставить несколько моделей в одной транзакции, передайте slice в `model.CreateMany`. Для каждой записи вызываются её [hook](#hooks) и отправляются её [события](#events). Каждый экземпляр получает сгенерированный ключ. Если хотя бы одна вставка завершится ошибкой, транзакция откатится, а slice останется прежним.

```go
posts := []models.Post{
	{Title: "Release notes", UserID: user.ID},
	{Title: "Upgrade guide", UserID: user.ID},
}
if err := model.CreateMany(r, posts); err != nil {
	return web.Fail(err)
}

// posts[0].ID and posts[1].ID hold the new IDs...
```

Для массового импорта или запуска seeder, которые вставляют тысячи строк, используйте `model.InsertMany`. Эта функция выполняет операторы `INSERT` для нескольких строк сразу, не считывает сгенерированные ключи и пропускает [hook](#hooks) и [события](#events).

Как создавать модели через отношения, описано в разделе [Создание связанных моделей](model-relationships.md#creating-related-models).

<a name="finding-or-creating-models"></a>
### Поиск или создание моделей

Чтобы получить запись по набору атрибутов или создать её при отсутствии подходящей строки, вызовите `model.FirstOrCreate`. Сначала передайте атрибуты для поиска, затем дополнительные атрибуты для новой строки (или `nil`, если они не нужны).

```go
// models/tag.go
type Tag struct {
	model.Model

	ID        int64     `json:"id"`
	Slug      string    `json:"slug"`
	Name      string    `json:"name"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

```go
tag, _, err := model.FirstOrCreate[models.Tag](r,
	db.Values{"slug": form.Slug},
	db.Values{"name": form.Name},
)
```

Функция `model.UpdateOrCreate` принимает те же аргументы. Если она находит подходящую строку, то обновляет её вторым набором атрибутов.

```go
tag, _, err := model.UpdateOrCreate[models.Tag](r,
	db.Values{"slug": form.Slug},
	db.Values{"name": form.Name},
)
```

Обе функции возвращают `bool`, который показывает, была ли создана новая строка.

```go
user, created, err := model.FirstOrCreate[models.User](r,
	db.Values{"email": profile.Email},
	db.Values{"name": profile.Name},
)
if err != nil {
	return web.Fail(err)
}

if created {
	// Queue the welcome email to user.Email...
}
```

Создайте уникальный индекс по столбцам поиска (`slug` или `email`), чтобы одновременные запросы не могли вставить дубликаты. Если другой запрос вставит строку первым, Laravel прочитает её. В MariaDB чтение этой строки может привести к откату транзакции. Чтобы повторить всю транзакцию, используйте [`db.TransactionWithAttempts`](database.md#handling-deadlocks).

<a name="upserts"></a>
### Вставка с обновлением при конфликте

Чтобы одним оператором SQL вставить новые строки и обновить существующие, например при синхронизации ленты товаров, вызовите `model.Upsert`. Передайте модели, столбцы, однозначно определяющие строку, и столбцы, которые нужно обновить при конфликте.

```go
func ImportProducts(ctx context.Context) error {
	products := []models.Product{
		{SKU: "TSHIRT-M", Name: "T-shirt, medium", Price: 2500},
		{SKU: "TSHIRT-L", Name: "T-shirt, large", Price: 2500},
	}

	_, err := model.Upsert(ctx, products, []string{"sku"}, "name", "price")

	return err
}
```

Для столбцов, определяющих строку, нужен уникальный индекс. При конфликте `Upsert` обновляет перечисленные столбцы и `updated_at`. Если столбцы для обновления не указаны, функция обновляет все столбцы, которые не определяют строку, кроме `id` и `created_at`. Как и `InsertMany`, `Upsert` не заполняет сгенерированные ID, не вызывает hook и не отправляет события.

<a name="replicating-models"></a>
### Копирование моделей

Чтобы скопировать существующую модель в новую строку, например создать платёжный адрес из адреса доставки, вызовите `model.Replicate`. Функция вернёт копию с нулевыми значениями ID, меток времени и полей отношений. Эту копию можно изменить и вставить через `model.Create`.

```go
billing := model.Replicate(shipping)
billing.Kind = "billing"
billing.Instructions = nil

if err := model.Create(r, &billing); err != nil {
	return web.Fail(err)
}
```

Если сбросить поле до нулевого значения (`Instructions = nil`), при создании в столбец попадёт `NULL` или значение по умолчанию из базы данных.

<a name="updating-models"></a>
## Обновление моделей

Функция `model.Update` записывает только указанные столбцы и `updated_at`, затем заново считывает обновлённые поля в структуру.

```go
package posts

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Update(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[UpdatePost]()
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Update(r, &post, db.Values{"title": form.Title}); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

Если `values` пуст или содержит только поля типа [`validation.Sometimes`](#updating-only-the-fields-a-request-sends), которых не было в запросе, функция `model.Update` не выполняет запрос к базе данных, не вызывает [hook `Updating`](#hooks) и не отправляет [событие `Updated`](#events). Если строки больше нет, `Update` возвращает `*db.NotFoundError`.

Как обновить несколько строк одним оператором, описано в разделе [Обновление нескольких строк](#updating-many-rows).

<a name="updating-only-the-fields-a-request-sends"></a>
### Обновление только полей из запроса

В запросах `PATCH` и при частичной отправке формы клиент передаёт только изменённые поля. Оберните необязательные поля в [`validation.Sometimes`](validation.md#fields-a-request-may-leave-out) и передайте их прямо в `db.Values`. Laravel извлечёт значения переданных полей и пропустит поля, которых не было в запросе.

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
	Name validation.Sometimes[string]  `json:"name"`
	Bio  validation.Sometimes[*string] `json:"bio"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Bio, rule.Max(1000)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"name": form.Name,
		"bio":  form.Bio,
	}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

С такой формой `{"name": "Taylor"}` обновит `name`, сохранив прежнее значение `bio`, а `{"bio": null}` очистит `bio`, сохранив прежнее значение `name`. Значения `Sometimes` можно передавать напрямую в `db.Values` при вызове `model.Update`, `model.Query[T]().Update`, `model.UpdateJoinRow`, `model.AttachWith` и `model.SyncWith`.

<a name="saving-every-column"></a>
### Сохранение всех столбцов

Если вы уже изменили несколько полей структуры модели, вызовите `model.Save`. Функция записывает все столбцы, кроме `id` и `created_at`, обновляет `updated_at` и заново считывает сохранённую строку.

```go
published := date.Now(r)
post.Title = "Release notes"
post.PublishedAt = &published

err := model.Save(r, &post)
```

Функция `Save` обновляет только существующие строки и возвращает ошибку, если ID модели равен нулю. Для новых записей используйте `model.Create`.

<a name="incrementing-a-column"></a>
### Увеличение и уменьшение значения столбца

Чтобы атомарно изменить счётчик, например число голосов за пост, и избежать потери обновлений при одновременных запросах, используйте `model.Increment` или `model.Decrement`. Обе функции меняют значение в SQL (`votes = votes + 1`), обновляют `updated_at`, вызывают [hook](#hooks), отправляют [события](#events) и записывают сохранённое значение в структуру.

```go
err := model.Increment(r, &post, "votes", 1)
err = model.Decrement(r, &post, "votes", 1)
```

Для других выражений SQL передавайте `db.Raw` в `model.Update`, например `db.Values{"rating": db.Raw("rating * ?", 1.1)}`.

<a name="updating-many-rows"></a>
### Обновление нескольких строк

Чтобы обновить все подходящие под запрос строки одним оператором `UPDATE` без загрузки моделей в память, вызовите `Update` у запроса к модели. Метод автоматически обновляет `updated_at`, если вы не задали его явно, и возвращает число затронутых строк.

```go
package posts

import (
	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func PublishDrafts(r *web.Request) *web.Response {
	user := r.User[models.User]()

	_, err := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereNull("published_at").
		Update(r, db.Values{"published_at": date.Now(r)})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Запросы также поддерживают методы `Increment` и `Decrement`.

```go
changed, err := model.Query[models.Post]().WhereNotNull("published_at").Increment(r, "votes", 1)
```

При обновлении через запрос имена столбцов сверяются со схемой модели. Поддерживаются [пути JSON](#json-columns) и выражения `db.Raw`. Запрос изменяет строки напрямую в SQL, не создавая экземпляры моделей, поэтому [hook](#hooks) не вызываются и [события](#events) не отправляются. В таком запросе нельзя присоединять таблицы, использовать `OrderBy` или `Limit`.

<a name="reloading-from-the-database"></a>
### Повторная загрузка из базы данных

Чтобы заново загрузить модель и все ранее загруженные отношения из базы данных в ту же структуру, вызовите `model.Refresh`.

```go
if err := model.Refresh(r, &post); err != nil {
	return web.Fail(err)
}
```

Чтобы получить свежую копию из базы, не изменяя текущую структуру и не загружая отношения, вызовите `model.Fresh`. Обе функции возвращают `*db.NotFoundError`, если строку удалили.

```go
stored, err := model.Fresh(r, &post)
```

<a name="deleting-models"></a>
## Удаление моделей

Чтобы удалить экземпляр модели, передайте его в `model.Delete`. Если строку уже удалили, `Delete` вернёт `*db.NotFoundError`.

```go
func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Delete(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.index")
}
```

Чтобы удалить несколько моделей по первичным ключам с вызовом [hook `Deleting`](#hooks) и отправкой [события `Deleted`](#events) для каждой модели, используйте `model.Destroy`. Функция загружает и удаляет подходящие строки в одной транзакции, возвращает число удалённых строк и пропускает ID, которых нет в таблице.

```go
deleted, err := model.Destroy[models.Post](r, form.PostIDs...)
```

Чтобы удалить подходящие строки напрямую в SQL без загрузки моделей, вызовите `Delete` у запроса к модели. Как и [при обновлении через запрос](#updating-many-rows), hook при этом не вызываются и события не отправляются.

```go
deleted, err := model.Query[models.Post]().WhereNull("published_at").Delete(r)
```

<a name="models-in-transactions"></a>
## Модели в транзакциях

Каждая функция пакета `model` берёт соединение с базой данных из переданного `context.Context`. Внутри [`db.Transaction`](database.md#transactions) передавайте `ctx` из callback в каждый вызов. Тогда изменения от всех операций записи пройдут commit или откатятся вместе.

```go
func Vote(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	err = db.Transaction(r, func(ctx context.Context) error {
		vote := models.Vote{PostID: post.ID}
		if err := model.Create(ctx, &vote); err != nil {
			return err
		}

		return model.Increment(ctx, &post, "votes", 1)
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

Если в вызов передать `r` вместо `ctx`, он выполнится вне транзакции и при ошибке не откатится.

<a name="serializing-models"></a>
## Сериализация моделей

Когда вы возвращаете модель через `web.JSON` или передаёте её в props [Inertia](inertia.md), она сериализуется напрямую в JSON с помощью стандартных тегов `json`.

Чтобы скрыть из JSON-ответов столбцы с чувствительными данными, например с хешами паролей, token для запоминания входа или внутренними заметками, пометьте соответствующие поля тегом `json:"-"`. При попытке сериализовать поле [`crypt.Encrypted`](encryption.md#encrypting-model-columns) без тега `json:"-"` возникнет ошибка. Это защищает от случайной передачи зашифрованных секретов в браузер.

```go
// models/user.go
type User struct {
	model.Model

	ID            int64     `json:"id"`
	Name          string    `json:"name"`
	Email         string    `json:"email"`
	Password      string    `json:"-"`
	RememberToken *string   `json:"-"`
	InternalNotes *string   `json:"-"`
	CreatedAt     time.Time `json:"created_at"`
}
```

Стандартные опции тега `json` работают как обычно. Опция `omitzero` исключает незагруженные [отношения](model-relationships.md#serializing-relationships) и нулевые значения. Также можно задать собственные имена полей, например `json:"createdAt"`.

Если endpoint должен возвращать JSON, структура которого отличается от структуры модели, объявите отдельную структуру для ответа и верните её через `web.JSON`.

```go
type PublicProfile struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`
}

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(PublicProfile{ID: user.ID, Name: user.Name})
}
```

<a name="hooks"></a>
## Hook моделей

Некоторые правила должны соблюдаться при любой записи модели, откуда бы она ни исходила. Например, slug статьи должен соответствовать её заголовку, а заблокированные статьи нельзя редактировать. Hook модели — это методы с получателем-указателем. Они выполняются при записи отдельной модели до изменения строки. В них можно изменить значения, которые предстоит записать, или вернуть ошибку, чтобы отменить запись. Реализуйте только те hook, которые вам нужны.

```go
// models/article.go
package models

import (
	"context"
	"errors"
	"strings"
	"time"

	"go.laravel.com/db"
	"go.laravel.com/model"
)

var ErrLocked = errors.New("the article is locked")

type Article struct {
	model.Model

	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Slug      string    `json:"slug"`
	Locked    bool      `json:"locked"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

func (a *Article) Creating(ctx context.Context) error {
	a.Slug = slug(a.Title)

	return nil
}

func (a *Article) Updating(ctx context.Context, values db.Values) error {
	if a.Locked {
		return ErrLocked
	}
	if title, ok := values["title"].(string); ok {
		values["slug"] = slug(title)
	}

	return nil
}

func (a *Article) Deleting(ctx context.Context) error {
	if a.Locked {
		return ErrLocked
	}

	return nil
}

func slug(title string) string {
	return strings.ToLower(strings.Join(strings.Fields(title), "-"))
}
```

| Hook | Что получает | Когда выполняется |
| --- | --- | --- |
| `Creating(ctx)` | Модель, которую предстоит вставить | Перед вставкой. Вставка учитывает все изменения из hook |
| `Updating(ctx, values)` | Текущую модель и записываемые `db.Values` | Перед обновлением. При обновлении учитываются все изменения в `values` |
| `Deleting(ctx)` | Модель | Перед удалением |

Во время выполнения `Updating` в модели ещё хранятся прежние значения, а в `values` — переданные изменения (или все столбцы при вызове `model.Save`). Поэтому новые значения полей нужно читать из `values`.

Hook выполняются в той же транзакции, что и запись, и получают её через `ctx`. Если запись завершится ошибкой, все запросы к базе данных из hook откатятся. Чтобы сопоставить ошибку из hook, например `ErrLocked`, с определённым кодом состояния HTTP, проверьте `errors.Is(err, models.ErrLocked)` в обработчике или добавьте к типу ошибки метод [`StatusCode() int`](errors.md#errors-with-their-own-status).

<a name="events"></a>
## События

После каждой записи отдельной модели Laravel отправляет [событие](events.md) `model.Created[M]`, `model.Updated[M]` или `model.Deleted[M]`. Зарегистрируйте listener, чтобы реагировать на запись модели без привязки побочных эффектов к обработчикам. Например, так можно отправлять приветственное письмо при каждой регистрации нового пользователя.

```go
// listeners/send_welcome_email.go
package listeners

import (
	"context"

	"go.laravel.com/model"

	"app/models"
)

func SendWelcomeEmail(ctx context.Context, e model.Created[models.User]) error {
	// Send the welcome email to e.Model.Email...

	return nil
}
```

Зарегистрируйте listener в `listeners.All`.

```go
// listeners/listeners.go
var All = []laravel.Listener{
	laravel.Listen(SendWelcomeEmail),
}
```

В каждом событии модели затронутая запись доступна через `e.Model`. Внутри [транзакции](#models-in-transactions) Laravel откладывает вызов listener до commit и пропускает его при откате. Поэтому письма не уходят после неудачной регистрации. Если listener должен выполняться синхронно внутри транзакции, зарегистрируйте его с помощью [`laravel.ListenAtDispatch`](events.md#running-listeners-in-the-transaction).

В событиях `model.Updated` также доступны `e.Changes` и `e.Changed(column)`. С их помощью можно узнать, какие столбцы изменились и каковы их прежние и новые значения (`Old` и `New`).

```go
func NotifyPreviousEmail(ctx context.Context, e model.Updated[models.User]) error {
	change, ok := e.Changed("email")
	if !ok {
		return nil
	}

	// Notify change.Old.(string) that the account now uses e.Model.Email...

	return nil
}
```

<a name="muting-events"></a>
### Отключение отправки событий

Чтобы записывать данные без отправки событий модели, например внутри [seeder](seeding.md), который не должен рассылать приветственные письма, передайте `event.Muted(ctx)`. Hook модели по-прежнему вызываются, поэтому производные поля, например slug, по-прежнему заполняются.

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/models"
)

func users(ctx context.Context) error {
	users := []models.User{
		{Name: "Taylor", Email: "taylor@laravel.com"},
		{Name: "Abigail", Email: "abigail@laravel.com"},
	}

	return model.CreateMany(event.Muted(ctx), users)
}
```

<a name="which-writes-run-hooks-and-events"></a>
### Какие операции вызывают hook и отправляют события

Hook и события срабатывают только при операциях записи над экземплярами моделей. Массовые операции записи через запрос, `model.Upsert` и `model.InsertMany` меняют строки напрямую в SQL и не создают экземпляры моделей, поэтому hook и события пропускаются.

| Операция записи | Hook | Событие |
| --- | --- | --- |
| `model.Create`, `model.CreateMany`, `model.CreateRelated` и `model.CreateManyRelated` | `Creating` | `Created` |
| `model.FirstOrCreate` | `Creating` при вставке | `Created` при вставке |
| `model.UpdateOrCreate` | `Creating` при вставке, `Updating` при обновлении | `Created` при вставке, `Updated` при обновлении |
| `model.Update`, `model.Save`, `model.Increment` и `model.Decrement` | `Updating` | `Updated` |
| `model.Delete` и `model.Destroy` | `Deleting` | `Deleted` для каждой модели |
| `model.Upsert`, `model.InsertMany` и вызовы `Update` или `Delete` у запроса | Нет | Нет |

<a name="testing"></a>
## Тестирование

В тестах создавайте записи через [фабрики](factories.md), выполняйте запросы к маршрутам и проверяйте состояние базы данных с помощью [assertion для базы данных](testing.md#database-assertions). Helper `tests.New` вашего приложения автоматически [обновляет базу данных](testing.md#refreshing-the-database), поэтому каждый тест начинается с чистой схемы.

```go
// tests/feature/posts_test.go
func TestUsersCanDeleteTheirPosts(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	post := client.Create(factories.Post.For(user))

	client.ActingAs(&user).Delete(fmt.Sprintf("/posts/%d", post.ID)).AssertRedirect("/posts")

	client.AssertModelMissing(&post)
}
```

Счётчики автоинкремента продолжают расти от теста к тесту. В проверках используйте ID, возвращённые фабриками (`post.ID`), вместо заданных вручную чисел вроде `1`. Подробнее об assertion для базы данных, обновлении и заполнении тестовых баз данных и тестировании событий моделей читайте в разделе [Assertion для базы данных](testing.md#database-assertions) руководства по тестированию.
