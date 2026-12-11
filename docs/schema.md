# База данных: конструктор схемы

- [Введение](#introduction)
- [Таблицы](#tables)
    - [Создание таблиц](#creating-tables)
    - [Изменение таблиц](#changing-tables)
    - [Переименование и удаление таблиц](#renaming-and-dropping-tables)
    - [Опции таблицы](#table-options)
- [Столбцы](#columns)
    - [Типы столбцов](#column-types)
    - [Модификаторы столбцов](#column-modifiers)
    - [Значения по умолчанию](#defaults)
    - [Вычисляемые столбцы](#generated-columns)
    - [Изменение столбцов](#changing-columns)
    - [Переименование и удаление столбцов](#renaming-and-dropping-columns)
- [Индексы](#indexes)
    - [Создание индексов](#creating-indexes)
    - [Переименование и удаление индексов](#renaming-and-dropping-indexes)
- [Внешние ключи](#foreign-keys)
    - [Отключение проверки внешних ключей](#turning-foreign-key-checks-off)
- [Ограничения CHECK](#check-constraints)
- [Векторные столбцы](#vector-columns)
- [Изменение больших таблиц](#changing-large-tables)
- [Просмотр схемы](#inspecting-the-schema)

<a name="introduction"></a>
## Введение

Синтаксис `CREATE TABLE` и `ALTER TABLE` немного различается от одной СУБД к другой. Поэтому SQL для создания таблицы в PostgreSQL может не выполниться в SQLite на ноутбуке коллеги. Конструктор схемы Laravel позволяет один раз описать таблицы, столбцы и индексы на Go. Laravel сгенерирует SQL для нужной СУБД, и один и тот же код будет работать в PostgreSQL, MySQL, MariaDB и SQLite.

Чаще всего конструктор схемы нужен в [миграциях](migrations.md). Функции пакета `schema` меняют таблицы через соединение, с которым связан `ctx`. В миграции изменения выполняются в её транзакции. Например, в этой миграции в `schema.Create` передают функцию, которая описывает таблицу `posts`:

```go
// database/migrations/2026_11_10_120000_create_posts_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostsTable(ctx context.Context) error {
	return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
		table.ID()
		table.ForeignID("user_id").Constrained().CascadeOnDelete()
		table.String("title")
		table.String("slug").Unique()
		table.Text("body").Nullable()
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

Каждая функция пакета `schema` применяет изменение сразу при вызове и возвращает ошибку, если оно не удалось. Поэтому, если миграция вносит несколько изменений, проверяйте ошибку после каждого вызова, прежде чем переходить к следующему:

```go
if err := schema.DropIfExists(ctx, "drafts"); err != nil {
	return err
}

return schema.Rename(ctx, "articles", "posts")
```

<a name="tables"></a>
## Таблицы

<a name="creating-tables"></a>
### Создание таблиц

Чтобы создать таблицу, передайте её имя и функцию в `schema.Create`. Функция получает `*schema.Blueprint`, в котором вы задаёте столбцы, индексы и внешние ключи таблицы:

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("name")
	table.String("airline")
	table.Timestamps()
})
```

<a name="changing-tables"></a>
### Изменение таблиц

Чтобы изменить существующую таблицу, вызовите `schema.Alter` с такой же функцией. `Alter` добавляет в таблицу все объявленные вами столбцы, а методы вроде `RenameColumn` и `DropColumn` работают с уже существующими столбцами:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.Integer("votes").Default(0)
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags")
})
```

SQLite не может вносить некоторые изменения на месте, например менять или удалять столбец либо добавлять внешний ключ. В этих случаях Laravel пересоздаёт таблицу, сохраняя её строки и индексы.

<a name="renaming-and-dropping-tables"></a>
### Переименование и удаление таблиц

Чтобы переименовать таблицу, вызовите `schema.Rename`. Чтобы удалить таблицу вместе со строками, вызовите `schema.Drop` или `schema.DropIfExists`:

```go
if err := schema.Rename(ctx, "articles", "posts"); err != nil {
	return err
}

return schema.Drop(ctx, "legacy_posts")
```

Если таблицы нет, `Drop` возвращает ошибку, а `DropIfExists` завершается без ошибки. При переименовании таблицы имена её индексов и внешних ключей сохраняются. Чтобы удалить их в следующих миграциях, указывайте прежние имена, например `articles_user_id_foreign`.

<a name="table-options"></a>
### Опции таблицы

Эти опции можно задать при описании таблицы в `Create`. MySQL и MariaDB используют их все. Остальные СУБД игнорируют опции, которые не поддерживают:

| Метод | Действие |
| --- | --- |
| `table.Temporary()` | Создаёт временную таблицу, видимую только в текущей сессии базы данных |
| `table.Engine("InnoDB")` | Задаёт механизм хранения таблицы в MySQL и MariaDB |
| `table.Charset("utf8mb4")` | Задаёт набор символов по умолчанию в MySQL и MariaDB |
| `table.Collation("utf8mb4_unicode_ci")` | Задаёт правила сравнения и сортировки строк по умолчанию в MySQL и MariaDB |
| `table.Comment("Blog posts")` | Добавляет комментарий в PostgreSQL, MySQL и MariaDB. Работает и в `Alter` |

<a name="columns"></a>
## Столбцы

<a name="column-types"></a>
### Типы столбцов

Для каждого распространённого типа столбца есть свой метод. Если метод указан без `()`, он принимает имя столбца:

| Метод | Столбец |
| --- | --- |
| `ID()` | Автоинкрементный 64-битный целочисленный первичный ключ с именем `id` |
| `Increments`, `BigIncrements`, `MediumIncrements`, `SmallIncrements`, `TinyIncrements` | Автоинкрементный целочисленный первичный ключ соответствующего размера |
| `Integer`, `BigInteger`, `MediumInteger`, `SmallInteger`, `TinyInteger` | Целое число соответствующего размера |
| `Float`, `Double` | Число с плавающей точкой |
| `Decimal(name, total, places)` | Точное десятичное число из `total` цифр, из которых `places` стоят после запятой |
| `Boolean` | Логическое значение |
| `Char`, `String` | Текст длиной до 255 символов. Другую длину можно задать через `.Length(n)` |
| `TinyText`, `Text`, `MediumText`, `LongText` | Текст большей длины. Только MySQL и MariaDB различают эти типы по размеру |
| `Enum(name, "draft", "published")` | Строка, которая должна совпадать с одним из перечисленных значений |
| `Set(name, "parking", "wifi")` | Любое количество значений из списка в MySQL и MariaDB |
| `JSON`, `JSONB` | Документ JSON. Только PostgreSQL выделяет `JSONB` в отдельный тип |
| `Date`, `Time`, `TimeTZ` | Календарная дата или время суток. Только PostgreSQL сохраняет часовой пояс для `TimeTZ` |
| `DateTime` | Дата и время по местным часам без часового пояса, например встреча в 9:00, где бы она ни проходила |
| `Timestamp` | Момент времени, который Laravel записывает в UTC. В PostgreSQL это `timestamp`, в MySQL, MariaDB и SQLite — `datetime` |
| `Timestamps()` | Метки времени `created_at` и `updated_at`, допускающие NULL |
| `SoftDeletes()` | Метка времени `deleted_at`, допускающая NULL |
| `TimestampTZ`, `TimestampsTZ()`, `SoftDeletesTZ()` | Те же столбцы с часовым поясом. В PostgreSQL это `timestamp with time zone`, в других СУБД тип совпадает с `Timestamp` |
| `Year` | Год |
| `Binary` | Двоичные данные |
| `UUID`, `ULID` | UUID или ULID |
| `ForeignID`, `ForeignUUID`, `ForeignULID` | Столбец для ключа другой таблицы, по которому можно создать [внешний ключ](#foreign-keys) |
| `IPAddress`, `MACAddress` | Сетевой адрес |
| `Geometry`, `Geography` | Пространственное значение. В PostgreSQL необходимо расширение PostGIS |
| `Vector(name, dimensions)` | Embedding фиксированной длины для [векторных столбцов](#vector-columns) |
| `Morphs`, `UUIDMorphs`, `ULIDMorphs` и их варианты с `Nullable` | Столбцы `{name}_type` и `{name}_id` с общим индексом |
| `RememberToken()` | Столбец `remember_token` длиной 100 символов, допускающий NULL |

Тип Go, в который считывается значение столбца, одинаков для всех СУБД. Это справедливо и для [модели](models.md), и для вашей собственной структуры:

| Столбцы | Тип Go |
| --- | --- |
| `ID`, `ForeignID` и целочисленные типы | `int64` или целочисленный тип меньшего размера, например `int32` |
| `Float`, `Double` | `float64` |
| `Decimal` | [`numeric.Decimal`](database.md#dates-times-and-decimals), чтобы сохранить все цифры |
| `Boolean` | `bool` |
| `Char`, `String`, текстовые типы, `Enum`, `Set`, `ULID` и `MACAddress` | `string` |
| `UUID`, `ForeignUUID` | `uuid.UUID` из пакета `uuid` стандартной библиотеки |
| `IPAddress` | `netip.Addr` из `net/netip` |
| `JSON`, `JSONB` | Ваш тип в [`db.JSON`](database.md#json-columns-and-types-of-your-own), либо `string` или `[]byte` |
| `Date` | [`date.Date`](time.md#calendar-dates) или `time.Time` |
| `DateTime`, `Timestamp`, `TimestampTZ` и столбцы, которые добавляют `Timestamps()`, `SoftDeletes()` и их варианты с `TZ` | `time.Time` |
| `Time`, `TimeTZ` | `string` |
| `Year` | `int64` |
| `Binary` | `[]byte` |
| `Vector` | `db.Vector` |

Если для столбца указан модификатор `.Nullable()`, считывайте значение в указатель на соответствующий тип, например `*string` или `*time.Time`. Если в столбце NULL, указатель будет нулевым.

<a name="column-modifiers"></a>
### Модификаторы столбцов

По умолчанию у столбцов действует ограничение `not null`. Чтобы изменить определение столбца, вызовите нужные модификаторы цепочкой. Например, этот столбец вмещает до 50 символов, допускает NULL и имеет комментарий:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("nickname").Length(50).Nullable().Comment("Shown next to posts")
})
```

| Модификатор | Действие |
| --- | --- |
| `.Nullable()` | Разрешает NULL |
| `.Default(value)` | Задаёт [значение по умолчанию](#defaults), если при вставке столбец не указан |
| `.UseCurrent()` | Задаёт текущее время как значение по умолчанию для столбца с датой или временем |
| `.UseCurrentOnUpdate()` | В MySQL и MariaDB записывает текущее время в столбец с меткой времени при каждом изменении строки |
| `.StoredAs(expr)`, `.VirtualAs(expr)` | Определяет [вычисляемый столбец](#generated-columns) |
| `.Unsigned()` | Делает число беззнаковым в MySQL и MariaDB |
| `.AutoIncrement()` | Включает автоинкремент для целочисленного столбца и делает его первичным ключом |
| `.StartingValue(1000)` | Задаёт первое значение автоинкрементного столбца в PostgreSQL, MySQL и MariaDB |
| `.Length(n)` | Задаёт длину столбца типа `String`, `Char` или `Binary` |
| `.Precision(n)` | Для столбца со временем задаёт число знаков в дробной части секунды вместо [точности времени](database.md#time-precision) соединения. Для `Float` задаёт число битов |
| `.Comment(text)` | Добавляет комментарий в PostgreSQL, MySQL и MariaDB |
| `.Charset(name)`, `.Collation(name)` | Задаёт набор символов текстового столбца в MySQL и MariaDB или правила сравнения и сортировки его значений |
| `.After(column)`, `.First()` | Задаёт позицию нового столбца в MySQL и MariaDB |
| `.Invisible()` | Исключает столбец из результата `select *` в MySQL и MariaDB |
| `.Instant()`, `.Lock(schema.LockNone)` | В MySQL и MariaDB позволяет изменить [большую таблицу](#changing-large-tables) без копирования строк и блокировки записи |
| `.Primary()`, `.Unique()`, `.Index()`, `.FullText()`, `.SpatialIndex()` | Добавляет [индекс](#indexes) по столбцу |

Чтобы добавить в MySQL или MariaDB несколько столбцов после указанного, например строки адреса после `password`, объявите их внутри `table.After`. Каждый новый столбец встанет сразу за предыдущим, поэтому порядок объявления сохранится. Остальные СУБД добавляют столбцы в конец таблицы:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.After("password", func(table *schema.Blueprint) {
		table.String("address_line1")
		table.String("address_line2").Nullable()
		table.String("city")
	})
})
```

<a name="defaults"></a>
### Значения по умолчанию

Если при вставке строки столбец не указан, в него записывается значение по умолчанию. Метод `.Default` принимает строку, число, логическое значение или готовое SQL-выражение из `db.Raw`. Laravel экранирует строку, число или логическое значение по правилам SQL-литералов вашей СУБД, а выражение `db.Raw` переносит в SQL без изменений:

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("status").Default("scheduled")
	table.Integer("seats").Default(180)
	table.Boolean("international").Default(false)
	table.JSON("movies").Default("[]")
	table.Date("booked_on").Default(db.Raw("(current_date)"))
})
```

MySQL принимает выражение как значение по умолчанию только в скобках, как `(current_date)` в этом примере. PostgreSQL и SQLite тоже принимают выражение в скобках.

Чтобы [модель](models.md) не включала столбец в запрос на вставку и база данных применила значение по умолчанию, укажите для поля модели тег [`db:",default"`](models.md#database-defaults).

<a name="generated-columns"></a>
### Вычисляемые столбцы

Иногда значение столбца всегда определяется другими столбцами той же строки, например общая стоимость позиции. Вычисляемый столбец позволяет базе данных самой вычислять это значение. Передайте SQL-выражение в `StoredAs` или `VirtualAs`:

```go
return schema.Create(ctx, "line_items", func(table *schema.Blueprint) {
	table.ID()
	table.Integer("price")
	table.Integer("quantity")
	table.Integer("total").StoredAs("price * quantity")
})
```

Метод `StoredAs` задаёт столбец, значение которого вычисляется при каждой вставке или обновлении строки и хранится в таблице. Для столбца с `VirtualAs` значение вычисляется при каждом чтении. В PostgreSQL для этого нужна версия 18 или новее.

<a name="changing-columns"></a>
### Изменение столбцов

Чтобы изменить тип или модификаторы существующего столбца, объявите его заново в `Alter` и завершите цепочку вызовом `.Change()`:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("name").Length(100).Nullable().Change()
})
```

Новое определение заменяет старое, поэтому перечислите все модификаторы, которые должны остаться у столбца. Например, если столбец допускал NULL и вы не указали `.Nullable()` снова, у него появится ограничение `not null`.

Если PostgreSQL не может сам преобразовать имеющиеся значения столбца к новому типу, передайте выражение приведения типа в `.Using`:

```go
table.Date("birthday").Change().Using("birthday::date")
```

<a name="renaming-and-dropping-columns"></a>
### Переименование и удаление столбцов

Чтобы переименовать или удалить столбцы, вызовите `RenameColumn` или `DropColumn` в `Alter`:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags", "legacy_notes")
})
```

Метод `DropColumn` принимает одно или несколько имён и удаляет также индексы по этим столбцам. Методы `DropTimestamps`, `DropSoftDeletes`, `DropRememberToken` и `DropMorphs` удаляют столбцы, которые добавляют соответственно `Timestamps`, `SoftDeletes`, `RememberToken` и `Morphs`.

<a name="indexes"></a>
## Индексы

<a name="creating-indexes"></a>
### Создание индексов

Индекс позволяет базе данных находить строки без чтения всей таблицы. Уникальный индекс ещё и не позволяет добавить вторую строку с тем же значением. Индекс по одному столбцу можно добавить модификатором столбца, а по нескольким — методом конструктора схемы:

```go
return schema.Create(ctx, "users", func(table *schema.Blueprint) {
	table.ID()
	table.String("email").Unique()
	table.ForeignID("team_id")
	table.Timestamps()

	table.Index("team_id", "created_at")
})
```

| Метод | Индекс |
| --- | --- |
| `Primary(columns...)` | Первичный ключ |
| `Unique(columns...)` | Уникальный индекс |
| `Index(columns...)` | Обычный индекс |
| `FullText(columns...)` | Полнотекстовый индекс для [полнотекстового поиска](queries.md#full-text-search) в PostgreSQL, MySQL и MariaDB |
| `SpatialIndex(columns...)` | Пространственный индекс по столбцу `Geometry` или `Geography`. В SQLite недоступен |
| `VectorIndex(column)` | Индекс по косинусному расстоянию для [поиска по сходству векторов](queries.md#vector-similarity) в PostgreSQL и MariaDB |

Laravel присваивает индексам имена вида `{table}_{columns}_{kind}`, например `users_email_unique` или `users_team_id_created_at_index`. Чтобы задать другое имя индекса, вызовите `.Name`:

```go
table.Unique("team_id", "email").Name("users_team_email_unique")
```

Чтобы выбрать алгоритм индекса, например `gin` для столбца `JSONB` в PostgreSQL, вызовите `.Algorithm`:

```go
table.Index("attributes").Algorithm("gin")
```

В PostgreSQL полнотекстовый индекс по умолчанию использует конфигурацию текстового поиска `english`. Чтобы выбрать другую конфигурацию, вызовите `.Language("simple")` для индекса. Укажите тот же язык в запросе [полнотекстового поиска](queries.md#full-text-search), чтобы запрос мог использовать индекс.

<a name="renaming-and-dropping-indexes"></a>
### Переименование и удаление индексов

Чтобы удалить или переименовать индекс, укажите его имя в `Alter`:

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.DropUnique("users_email_unique")
	table.DropIndex("users_team_id_created_at_index")
	table.RenameIndex("users_name_index", "users_display_name_index")
})
```

Выберите метод по типу индекса. Для уникального индекса используйте `DropUnique`, для полнотекстового, пространственного или векторного — соответственно `DropFullText`, `DropSpatialIndex` или `DropVectorIndex`, для обычного — `DropIndex`. Метод `DropPrimary()` не принимает аргументов, потому что у таблицы только один первичный ключ.

<a name="foreign-keys"></a>
## Внешние ключи

Внешний ключ позволяет базе данных проверять, что значение ключа ссылается на существующую строку. Например, каждый пост принадлежит пользователю, поэтому `user_id` поста должен совпадать с `id` одного из пользователей. Метод `Constrained` добавляет ограничение внешнего ключа к столбцу с ключом и определяет таблицу, на которую он ссылается, по имени столбца. Так `user_id` будет ссылаться на `id` в таблице `users`:

```go
return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
	table.ID()
	table.ForeignID("user_id").Constrained().CascadeOnDelete()
})
```

Если по имени столбца нельзя определить нужную таблицу, передайте её имя в `References`. Если внешний ключ ссылается на столбец с именем, отличным от `id`, укажите и его. Чтобы создать внешний ключ по уже объявленным столбцам, например составной ключ, передайте эти столбцы в `Foreign`. Модификаторы столбца, такие как `.Nullable()`, вызывайте перед `Constrained` или `References`, поскольку эти методы возвращают внешний ключ, а не столбец:

```go
table.ForeignID("author_id").Nullable().References("users").NullOnDelete()
table.ForeignUUID("team_uuid").References("teams", "uuid")
table.Foreign("order_number").References("orders", "number").CascadeOnUpdate()
```

Если строку, на которую ссылается внешний ключ, удаляют или её ключ меняется, базе данных нужно знать, что делать со строками, которые на неё ссылаются. Задайте нужное поведение одним из этих методов:

| Метод | Действие |
| --- | --- |
| `CascadeOnDelete()`, `CascadeOnUpdate()` | Удаляет зависимую строку или меняет значение её ключа |
| `RestrictOnDelete()`, `RestrictOnUpdate()` | Запрещает изменение |
| `NullOnDelete()`, `NullOnUpdate()` | Устанавливает значение ключа в NULL |
| `NoActionOnDelete()`, `NoActionOnUpdate()` | Запрещает изменение по результатам проверки в конце выполнения SQL-оператора |

Laravel даёт внешним ключам имена вида `{table}_{columns}_foreign`, например `posts_user_id_foreign`. Другое имя можно задать через `.Name`. Чтобы удалить внешний ключ, передайте его имя в `DropForeign`. Чтобы удалить внешний ключ вместе с его столбцом, передайте имя столбца в `DropConstrainedForeignID`:

```go
table.DropForeign("posts_user_id_foreign")
table.DropConstrainedForeignID("author_id")
```

<a name="turning-foreign-key-checks-off"></a>
### Отключение проверки внешних ключей

При очистке или заполнении связанных таблиц внешние ключи диктуют порядок операций. Например, комментарии пришлось бы удалить раньше постов, к которым они относятся. Функция `schema.WithoutForeignKeyConstraints` выполняет вашу функцию в транзакции с отключённой проверкой внешних ключей и снова включает проверку по завершении транзакции, даже если ваша функция вернула ошибку. Её можно вызвать в миграции, в [seeder](seeding.md) или в консольной команде:

```go
err := schema.WithoutForeignKeyConstraints(ctx, func(ctx context.Context) error {
	if _, err := db.Table("posts").Delete(ctx); err != nil {
		return err
	}

	_, err := db.Table("comments").Delete(ctx)

	return err
})
```

Для запросов внутри функции используйте переданный ей `ctx`, поскольку проверка отключена только на соединении этой транзакции.

В PostgreSQL и SQLite к моменту возврата из функции все ссылки снова должны быть действительными. SQLite проверяет каждую ссылку до commit транзакции. В PostgreSQL отключить проверку нельзя. Он только откладывает проверку внешних ключей, созданных с `.Deferrable()`, до commit транзакции:

```go
table.ForeignID("post_id").Constrained().Deferrable()
```

<a name="check-constraints"></a>
## Ограничения CHECK

Ограничение CHECK задаёт условие, которому должна удовлетворять каждая строка. Например, цена товара не может быть отрицательной. База данных отклоняет любую вставку или обновление, нарушающее условие, независимо от того, какой код записывает строку. Задайте имя ограничения и запишите его условие на SQL:

```go
return schema.Create(ctx, "products", func(table *schema.Blueprint) {
	table.ID()
	table.Decimal("price", 8, 2)
	table.Check("products_price_check", "price >= 0")
})
```

В условии CHECK нельзя передавать значения через параметры, поэтому укажите их прямо в SQL. Чтобы удалить ограничение, передайте его имя с помощью вызова `table.DropCheck("products_price_check")` внутри `Alter`.

<a name="vector-columns"></a>
## Векторные столбцы

Если приложение ищет документы по смыслу, например подбирает статьи справки, близкие к вопросу пользователя, храните embedding каждого документа в векторном столбце. Размерность столбца совпадает с размерностью embedding вашей модели ИИ. По столбцу можно выполнять запросы [на сходство векторов](queries.md#vector-similarity). Векторные столбцы поддерживаются в PostgreSQL с расширением pgvector и в MariaDB 11.7 и новее.

В PostgreSQL функция `schema.EnsureVectorExtension` устанавливает pgvector, если этого расширения ещё нет в базе данных. В MariaDB поддержка векторов встроена, поэтому функция ничего не делает:

```go
func createDocumentsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Create(ctx, "documents", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Vector("embedding", 1536).Index()
	})
}
```

Вызов `.Index()` для векторного столбца добавляет индекс по косинусному расстоянию. Благодаря ему при поиске по сходству не приходится читать все строки. Чтобы создать индекс по существующему векторному столбцу, вызовите `table.VectorIndex("embedding")` в `Alter` вместо `table.Index("embedding")`. В MariaDB можно проиндексировать не более одного векторного столбца на таблицу, и у этого столбца должно быть ограничение `not null`.

<a name="changing-large-tables"></a>
## Изменение больших таблиц

Изменение, которое выполняется мгновенно на новой таблице, может на несколько минут заблокировать активно используемую таблицу в production, пока база данных копирует строки или держит блокировку. PostgreSQL, MySQL и MariaDB предлагают опции, которые позволяют сохранить доступ к таблице во время изменений.

В PostgreSQL при создании индекса запись в таблицу блокируется до готовности индекса. Чтобы строить индекс параллельно с записью, вызовите `.Online()`. PostgreSQL не умеет создавать индекс в таком режиме внутри транзакции. Укажите `NoTransaction` в записи миграции в `All`, чтобы [выполнить миграцию без транзакции](migrations.md#running-a-migration-without-a-transaction). Другие СУБД игнорируют `.Online()`:

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// ...
	{Name: "2026_11_12_090000_index_users_last_seen_at", Run: indexUsersLastSeenAt, NoTransaction: true},
}
```

```go
// database/migrations/2026_11_12_090000_index_users_last_seen_at.go
func indexUsersLastSeenAt(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.Index("last_seen_at").Online()
	})
}
```

В MySQL и MariaDB модификатор `.Instant()` позволяет добавить, изменить или удалить столбец, меняя только метаданные таблицы и не копируя её строки. Вызов `.Lock(...)` для столбца, индекса или внешнего ключа задаёт максимально допустимый уровень блокировки на время изменения. При `schema.LockNone` чтение и запись продолжаются, при `schema.LockShared` чтение продолжается, а запись ждёт. Если база данных не может выполнить операцию в этих пределах, оператор завершится ошибкой вместо копирования или блокировки таблицы. Так вы узнаете о проблеме до того, как из-за неё застопорится deploy. Другие СУБД игнорируют обе опции:

```go
return schema.Alter(ctx, "orders", func(table *schema.Blueprint) {
	table.String("coupon").Nullable().Instant()
	table.Index("coupon").Lock(schema.LockNone)
	table.DropColumn("legacy_notes").Instant()
})
```

<a name="inspecting-the-schema"></a>
## Просмотр схемы

Иногда миграции нужно проверить текущее состояние базы данных, например узнать, добавили ли столбец вручную при предыдущем deploy. Функции `schema.HasTable` и `schema.HasColumn` читают текущую схему базы данных:

```go
has, err := schema.HasColumn(ctx, "users", "email")
if err != nil {
	return err
}
if !has {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("email").Nullable()
	})
}

return nil
```

В пакете `schema` есть следующие функции для чтения схемы базы данных:

| Функция | Что возвращает |
| --- | --- |
| `HasTable(ctx, table)` | Существует ли таблица |
| `HasColumn(ctx, table, column)`, `HasColumns(ctx, table, columns...)` | Есть ли в таблице указанный столбец или все указанные столбцы |
| `HasView(ctx, view)` | Существует ли представление |
| `HasIndex(ctx, table, nameOrColumns...)`, `HasUnique(...)` | Есть ли в таблице индекс (для второго метода — уникальный) с указанным именем либо по указанным столбцам в заданном порядке |
| `Tables(ctx)`, `Views(ctx)` | Таблицы и представления базы данных |
| `Columns(ctx, table)`, `Indexes(ctx, table)`, `ForeignKeys(ctx, table)` | Столбцы, индексы и внешние ключи таблицы |
| `Types(ctx)` | Собственные типы базы данных PostgreSQL, например перечисления |

Функция `Columns` возвращает тип и значение по умолчанию для каждого столбца в том виде, в каком их сообщает база данных. Поэтому для одного и того же столбца результат различается в PostgreSQL, MySQL, MariaDB и SQLite.
