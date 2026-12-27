# База данных: конструктор запросов

- [Введение](#introduction)
- [Выполнение запросов](#running-queries)
    - [Получение строк](#retrieving-rows)
    - [Агрегатные функции](#aggregates)
    - [Чтение порциями и потоковое чтение](#chunking-and-streaming)
- [Выборка столбцов](#select-statements)
- [Условия](#conditions)
    - [Сравнение столбцов и значений](#comparing-columns-and-values)
    - [Комбинирование условий](#combining-conditions)
    - [Списки и диапазоны](#lists-and-ranges)
    - [Подзапросы и проверка наличия строк](#subqueries-and-exists)
    - [Столбцы JSON](#json-columns)
    - [Даты](#dates)
    - [Полнотекстовый поиск](#full-text-search)
    - [Сходство векторов](#vector-similarity)
- [Сортировка, группировка, лимит и смещение](#ordering-grouping-limit-and-offset)
- [Добавление частей запроса по условию](#conditional-clauses)
- [Соединение таблиц](#joins)
- [Объединение результатов запросов](#unions)
- [Выражения на SQL](#raw-expressions)
- [Вставка строк](#inserts)
    - [Вставка или обновление](#upserts)
- [Обновление строк](#updates)
    - [Обновление или вставка](#update-or-insert)
    - [Обновление из другого источника](#updating-from-another-source)
- [Удаление строк](#deletes)
- [Соединения и транзакции](#connections-and-transactions)
    - [Пессимистическая блокировка](#pessimistic-locking)
- [Отладка](#debugging)

<a name="introduction"></a>
## Введение

Большинство операций с базой данных сводится к чтению и записи строк: вывести список свежих постов, подсчитать заказы или перенести неактивные записи в архив. Конструктор запросов позволяет собирать такие запросы из вызовов методов Go и считывать строки в свои структуры.

Laravel формирует SQL для вашей базы данных, привязывает каждое значение как параметр и выполняет запрос в PostgreSQL, MySQL, MariaDB или SQLite. Он использует те же соединения, реплики для чтения и транзакции, что и [запросы на SQL](database.md#running-queries). [Модели](models.md) работают на основе конструктора запросов, поэтому описанные на этой странице операции чтения, обновления и удаления доступны и в запросах к моделям.

Начните запрос к таблице с `db.Table`. Этот вызов возвращает `*db.Query`, так что запрос можно дополнить цепочкой вызовов и затем выполнить, например, методом `Get`. В этом примере обработчик выводит десять самых популярных опубликованных постов:

```go
// handlers/posts/posts.go
package posts

import (
	"time"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Post struct {
	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes"`
	PublishedAt *time.Time `json:"published_at"`
}

func Index(r *web.Request) *web.Response {
	posts, err := db.Table("posts").
		WhereGt("votes", 100).
		WhereNotNull("published_at").
		OrderByDesc("votes").
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

Метод `Get` возвращает slice строк и сопоставляет столбцы с полями по имени. Подробнее об этом в разделе [«Сопоставление строк со структурами»](database.md#mapping-rows-to-structs).

Запрос — обычное значение Go. Каждый метод, который дополняет запрос, возвращает новый запрос и оставляет исходный без изменений. Поэтому запрос можно сохранить, передать функции и выполнить несколько раз. Запрос отправляется в базу данных только при вызове метода, который принимает контекст (`Get`, `Count` или `Update`). В обработчике передайте HTTP-запрос `r`. В job, команде или своей функции передайте полученный `context.Context`. Запрос выполняется в базе данных, указанной в контексте. Если в контексте уже есть [транзакция](#connections-and-transactions), запрос выполняется в её рамках:

```go
published := db.Table("posts").WhereNotNull("published_at")

total, err := published.Count(ctx)
if err != nil {
	return err
}

posts, err := published.OrderByDesc("votes").Limit(20).Get[Post](ctx)
```

<a name="running-queries"></a>
## Выполнение запросов

<a name="retrieving-rows"></a>
### Получение строк

Каждый из этих методов выполняет запрос и считывает результат в значения типа, который вы указываете в квадратных скобках:

| Метод | Что возвращает |
| --- | --- |
| `Get[T](ctx)` | Все строки в виде `[]T` |
| `First[T](ctx)` | Первую строку в виде `T`. Если строк нет, возвращает `*db.NotFoundError` |
| `Find[T](ctx, id)` | Строку, в которой значение столбца `id` равно `id`, в виде `T`. Если такой строки нет, возвращает `*db.NotFoundError` |
| `Sole[T](ctx)` | Единственную подходящую строку в виде `T`. Если строк нет, возвращает `*db.NotFoundError`, если их несколько — `*db.MultipleRowsError` |
| `Value[V](ctx, column)` | Значение одного столбца из первой строки. Если строк нет, возвращает `*db.NotFoundError` |
| `Pluck[V](ctx, column)` | Значения одного столбца из всех строк в виде `[]V` |
| `Exists(ctx)` | Есть ли хотя бы одна подходящая строка |

Например, можно получить электронный адрес пользователя или заголовки избранных постов:

```go
email, err := db.Table("users").WhereEq("name", "Taylor").Value[string](ctx, "email")

titles, err := db.Table("posts").WhereEq("featured", true).Pluck[string](ctx, "title")
```

Если столбец допускает `NULL`, считайте значение как указатель, например через `Value[*string]`, чтобы получить `nil` для `NULL`. (Чтобы считать результат в уже существующую переменную, передайте указатель на неё в `GetInto`, `FirstInto`, `FindInto` или `SoleInto`.)

При ошибке `*db.NotFoundError` Laravel отвечает кодом `404`. Обработчику, который показывает одну запись, достаточно передать ошибку в `web.Fail`, отдельная проверка не нужна. Передавайте в `Find` целое число из `r.PathInt` вместо строки из `r.PathValue`. PostgreSQL отклоняет нечисловой текст вроде `hello` в запросе к целочисленному столбцу, и тогда ответ придёт с кодом `500` вместо `404`:

```go
func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	post, err := db.Table("posts").Find[Post](r, id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

<a name="aggregates"></a>
### Агрегатные функции

Методы `Count` и `CountDistinct` возвращают `int`. Методы `Sum`, `Avg`, `Min` и `Max` возвращают результат агрегатной функции по столбцу в виде значения типа, указанного в квадратных скобках:

```go
users, err := db.Table("users").Count(ctx)

votes, err := db.Table("posts").WhereEq("user_id", 42).Sum[int64](ctx, "votes")

rating, err := db.Table("reviews").Avg[*float64](ctx, "stars")

buyers, err := db.Table("orders").WhereMonth("created_at", "=", 11).CountDistinct(ctx, "user_id")
```

Если подходящих строк нет, `Sum` возвращает `0`, а `Avg`, `Min` и `Max` считывают `NULL`. Если запрос может не найти ни одной строки, у последних трёх методов считывайте результат как указатель (например, через `Max[*int64]`), чтобы получить `nil` для `NULL`.

Сумму значений столбца `decimal`, например итоговых сумм заказов, считывайте в [`numeric.Decimal`](database.md#dates-times-and-decimals). Этот тип сохраняет все цифры, которые были бы потеряны при округлении в `float64`:

```go
import "go.laravel.com/numeric"

revenue, err := db.Table("orders").WhereEq("status", "paid").Sum[numeric.Decimal](ctx, "total")
```

<a name="chunking-and-streaming"></a>
### Чтение порциями и потоковое чтение

При обработке тысяч строк лучше не держать их все в памяти одновременно. Метод `ChunkByID` возвращает итератор по страницам строк, отсортированных по уникальному ключу, который не допускает NULL. Ключом может быть, например, целое число, UUID, ULID или строка. Каждая страница начинается после последнего ключа предыдущей, поэтому прочитанные строки можно обновлять или удалять прямо в цикле. Укажите тип строки в квадратных скобках:

```go
type User struct {
	ID    int64
	Email string
}

inactive := db.Table("users").WhereEq("active", false)

for users, err := range inactive.ChunkByID[User](ctx, 100, "id") {
	if err != nil {
		return err
	}

	ids := make([]int64, len(users))
	for i, user := range users {
		ids[i] = user.ID
	}

	_, err = db.Table("users").
		WhereIn("id", ids).
		Update(ctx, db.Values{"archived": true})
	if err != nil {
		return err
	}
}
```

Чтобы обойти ключи от большего к меньшему, используйте `ChunkByIDDesc`. Методы `LazyByID` и `LazyByIDDesc` принимают те же аргументы. Они возвращают по одной строке за раз, хотя по-прежнему запрашивают данные целыми страницами:

```go
for user, err := range db.Table("users").LazyByIDDesc[User](ctx, 500, "id") {
	if err != nil {
		return err
	}

	fmt.Println(user.ID, user.Email)
}
```

Метод `Chunk(ctx, size)` разбивает строки на страницы с помощью лимита и смещения, поэтому в запросе нужен `OrderBy`. Используйте этот метод, только если цикл не меняет набор строк, которые подходят под условия. Метод `Cursor` читает все строки одного запроса потоком и удерживает соединение до конца цикла. Если в транзакции выполнить запрос внутри цикла по курсору, он завершится ошибкой `db.ErrCursorOpen`. Поэтому, если в цикле нужно писать в базу данных, сначала прочитайте строки методом `Get`.

<a name="select-statements"></a>
## Выборка столбцов

Запрашивать все столбцы таблицы нужно не всегда. Перечислите нужные столбцы в `Select` и при необходимости задайте им псевдонимы через `as`. Чтобы получить только уникальные строки, используйте `Distinct`. Каждый вызов `Select` дополняет список столбцов, которые читает запрос:

```go
type author struct {
	ID     int64
	Author string
}
authors, err := db.Table("users").Select("id", "users.name as author").Get[author](ctx)

roles, err := db.Table("users").Distinct().Pluck[string](ctx, "role")
```

Laravel заключает в кавычки каждое имя, переданное в `Select`, поэтому `Select("count(*)")` читает столбец с именем `count(*)`. Чтобы выбрать результат выражения, используйте `SelectRaw`:

```go
type userTotal struct {
	UserID        int64
	LifetimeTotal int64
}
totals, err := db.Table("orders").
	Select("user_id").
	SelectRaw("sum(total) as lifetime_total").
	GroupBy("user_id").
	Get[userTotal](ctx)
```

> [!WARNING]
> Laravel заключает имена таблиц и столбцов в кавычки, чтобы предотвратить SQL-инъекции. Но если передать имя столбца из непроверенных данных запроса, пользователи всё равно могут получить доступ к столбцам, которые им нельзя читать или использовать для сортировки. Всегда сверяйте имена столбцов от пользователя с явно заданным списком разрешённых столбцов, прежде чем передавать их в запрос.

<a name="conditions"></a>
## Условия

<a name="comparing-columns-and-values"></a>
### Сравнение столбцов и значений

Для типовых операций сравнения используйте вспомогательные методы. Чтобы явно передать оператор, вызовите `Where`:

```go
db.Table("users").WhereEq("active", true).WhereGe("votes", 100)

db.Table("users").Where("votes", ">=", 100)
```

| Метод | Метод с `Or` | Оператор | SQL |
| --- | --- | --- | --- |
| `WhereEq(column, value)` | `OrWhereEq` | `=` | `=` |
| `WhereNe(column, value)` | `OrWhereNe` | `<>`, `!=` | `<>` |
| `WhereLt(column, value)` | `OrWhereLt` | `<` | `<` |
| `WhereLe(column, value)` | `OrWhereLe` | `<=` | `<=` |
| `WhereGt(column, value)` | `OrWhereGt` | `>` | `>` |
| `WhereGe(column, value)` | `OrWhereGe` | `>=` | `>=` |
| `Where(column, "like", value)` | `OrWhere` | `like`, `not like` | `like`, `not like` |

Запрос с любым другим оператором завершится ошибкой при выполнении, поэтому оператор, переданный через переменную, не позволяет внедрить SQL.

Значение в `Where` всегда передаётся как параметр, поэтому строка в этой позиции никогда не трактуется как имя столбца. Чтобы сравнить два столбца одной строки, воспользуйтесь `WhereColumn`. Например, так можно найти посты, которые отредактировали после создания:

```go
db.Table("posts").WhereColumn("updated_at", ">", "created_at")
```

Оператор `like` не учитывает регистр в MySQL и SQLite. В PostgreSQL он учитывает регистр, поэтому шаблону `T%` не соответствует `taylor`. Чтобы шаблон работал одинаково во всех базах данных, используйте `WhereLike`. Его последний аргумент определяет, важен ли регистр. При поиске по тексту регистр обычно не важен, а при проверке кода купона он может иметь значение. В таком случае `SUMMER25` и `summer25` — разные коды:

```go
db.Table("users").WhereLike("name", "%taylor%", false)
db.Table("coupons").WhereLike("code", "SUMMER%", true)
```

Метод `WhereNotLike` принимает те же аргументы и оставляет строки, которые не соответствуют шаблону. Методы `OrWhereLike` и `OrWhereNotLike` присоединяют свои условия через `or`.

Для поля поиска используйте `WhereContains`. Метод ищет текст в любой части значения столбца без учёта регистра. Символы `%` и `_` он воспринимает буквально, поэтому поиск `50%` не найдёт `500`:

```go
db.Table("offers").WhereContains("title", "50%")
```

Метод `WhereNull` проверяет, равно ли значение `NULL`, а `WhereNotNull` добавляет проверку `IS NOT NULL`. При сравнении с `nil`, например в `Where("deleted_at", "=", nil)`, Laravel также записывает в SQL `is null`:

```go
db.Table("users").WhereNotNull("email_verified_at")
```

В SQL условие `Where("team_id", "<>", 2)` исключает строки, где `team_id` равен `NULL`. Чтобы включить и такие строки, используйте `WhereDistinctFrom`. Этот метод трактует `NULL` как отдельное значение. Обратный ему `WhereNotDistinctFrom` проверяет равенство, при котором `NULL` совпадает с `NULL`:

```go
var teamID *int64 // nil for users without a team

db.Table("users").WhereDistinctFrom("team_id", 2)
db.Table("users").WhereNotDistinctFrom("team_id", teamID)
```

Если для оператора конкретной базы данных нет отдельного метода, как для оператора регулярных выражений PostgreSQL (`~*`), задайте условие через [`WhereRaw`](#raw-expressions):

```go
db.Table("users").WhereRaw("email ~* ?", pattern)
```

<a name="combining-conditions"></a>
### Комбинирование условий

Каждый вызов `Where` добавляет условие через `and`, а `OrWhere` — через `or`. Приоритет такой же, как в SQL: `and` выполняется раньше `or`, поэтому `Where(a).OrWhere(b).Where(c)` вычисляется как `a or (b and c)`. Чтобы сгруппировать условия самостоятельно, передайте функцию в `WhereGroup`. Этот метод заключит в скобки условия, которые добавила функция:

```go
posts := db.Table("posts").
	WhereNotNull("published_at").
	WhereGroup(func(q *db.Query) *db.Query {
		return q.WhereEq("featured", true).OrWhereGe("votes", 50)
	})
```

```sql
select * from "posts" where "published_at" is not null and ("featured" = $1 or "votes" >= $2)
```

Метод `OrWhereGroup` присоединяет группу условий через `or`. Если в запросе кроме `OrWhere` есть другие условия, поместите `OrWhere` внутрь группы. Тогда условие, которое позже добавит общая функция, будет применяться ко всем строкам.

<a name="lists-and-ranges"></a>
### Списки и диапазоны

Метод `WhereIn` оставляет строки, чьё значение входит в slice, а `WhereNotIn` — те, чьё значение в него не входит. С пустым slice условию `WhereIn` не соответствует ни одна строка, а условию `WhereNotIn` соответствуют все:

```go
ids := []int64{3, 7, 42}

db.Table("users").WhereIn("id", ids)
db.Table("posts").WhereNotIn("status", []string{"draft", "archived"})
```

Метод `WhereBetween` оставляет строки, значение которых попадает в диапазон, включая его границы:

```go
db.Table("users").WhereBetween("votes", 1, 100)
```

<a name="subqueries-and-exists"></a>
### Подзапросы и проверка наличия строк

Передайте другой запрос в `WhereIn` или `WhereNotIn`, чтобы отфильтровать строки по результатам подзапроса, либо передайте его в `Where` как значение для сравнения с единственным значением из подзапроса. Соберите подзапрос через `db.Table` и не вызывайте метод, который его выполняет:

```go
following := db.Table("follows").Select("followed_id").WhereEq("follower_id", 42)

feed := db.Table("posts").WhereIn("user_id", following)

largest := db.Table("orders").SelectRaw("max(total)")

biggestOrders := db.Table("orders").WhereEq("total", largest)
```

Чтобы поставить подзапрос слева от оператора сравнения, используйте `WhereSub`. В подзапросе можно обратиться к столбцам внешнего запроса через `WhereColumn`, указав имя таблицы. Например, этот запрос находит всех пользователей с тарифом `"Pro"`:

```go
plan := db.Table("plans").Select("name").WhereColumn("plans.id", "=", "users.plan_id")

proUsers := db.Table("users").WhereSub(plan, "=", "Pro")
```

Чтобы включить значение подзапроса в выборку как отдельный столбец, используйте `SelectSub` с псевдонимом. Например, этот запрос выбирает имя каждого пользователя и общее число его постов под именем `posts_count`:

```go
posts := db.Table("posts").SelectRaw("count(*)").WhereColumn("posts.user_id", "=", "users.id")

type author struct {
	Name       string
	PostsCount int64
}
authors, err := db.Table("users").Select("name").SelectSub(posts, "posts_count").Get[author](ctx)
```

Чтобы отсортировать строки по значению подзапроса, используйте `OrderBySub` или `OrderBySubDesc`. Например, этот запрос сортирует пользователей по времени последнего входа, начиная с того, кто вошёл позже всех:

```go
lastLogin := db.Table("logins").
	SelectRaw("max(created_at)").
	WhereColumn("logins.user_id", "=", "users.id")

users := db.Table("users").OrderBySubDesc(lastLogin)
```

Метод `WhereExists` оставляет строки, для которых подзапрос возвращает хотя бы одну строку, а `WhereNotExists` — остальные. Например, этот запрос находит всех пользователей, которые сделали хотя бы один заказ:

```go
orders := db.Table("orders").WhereColumn("orders.user_id", "=", "users.id")

customers := db.Table("users").WhereExists(orders)
```

<a name="json-columns"></a>
### Столбцы JSON

Чтобы прочитать значение внутри столбца JSON, укажите путь через `->` в имени столбца. Для доступа к элементу массива используйте `[n]`. Столбец с путём можно передать в `Where`, `WhereIn`, `WhereNull`, `Select`, `OrderBy`, `GroupBy` и в методы агрегатных функций:

```go
db.Table("users").WhereEq("options->language", "en")
db.Table("users").WhereEq("options->languages[0]", "en")
db.Table("users").WhereEq("options->notifications->mentions", true)
```

При сравнении используйте тот же тип, что и в документе: число для числа в JSON, строку для строки. В SQLite условию `WhereEq("options->size", "3")` не соответствует `{"size": 3}`.

В запросах также можно проверять массивы JSON и ключи объектов. Метод `WhereJSONContains` оставляет строки, в которых массив содержит заданное значение или все значения из slice, а `WhereJSONDoesntContain` — остальные. Метод `WhereJSONContainsKey` оставляет строки, в которых у документа есть указанный ключ, даже если его значение — `null`, а `WhereJSONDoesntContainKey` — остальные. Метод `WhereJSONLength` сравнивает длину массива с заданным значением:

```go
db.Table("users").WhereJSONContains("options->languages", "en")
db.Table("users").WhereJSONContains("options->languages", []string{"en", "de"})
db.Table("users").WhereJSONDoesntContainKey("options->theme")
db.Table("users").WhereJSONLength("options->languages", ">", 1)
```

Если по выбранному пути в JSON лежит текст, его можно считать в `string`. Чтобы считать значение в поле структуры, задайте пути псевдоним, который совпадает с именем поля:

```go
type userLanguage struct {
	Name     string
	Language string
}
users, err := db.Table("users").Select("name", "options->language as language").Get[userLanguage](ctx)
```

<a name="dates"></a>
### Даты

Чтобы сравнить отдельную часть значения в столбце даты и времени, используйте `WhereDate`, `WhereTime`, `WhereYear`, `WhereMonth` или `WhereDay`. Методы `WhereDate` и `WhereTime` принимают строку или `time.Time`:

```go
db.Table("orders").WhereDate("created_at", "=", "2026-10-31")
db.Table("orders").WhereYear("created_at", "=", 2026)
```

Эти условия передают значение столбца в функцию, поэтому база данных не может воспользоваться индексом по этому столбцу. Для большой таблицы задайте диапазон значений напрямую, например через `WhereBetween("created_at", start, end)`.

Многие условия по дате сравнивают значение с текущим временем: например, ищут просроченные счета или заказы за сегодня. Методы `WherePast` и `WhereFuture` сравнивают значение столбца с текущим временем. Методы `WhereToday`, `WhereBeforeToday` и `WhereAfterToday` сравнивают дату из столбца с сегодняшней датой:

```go
db.Table("invoices").WherePast("due_at").WhereNull("paid_at")
db.Table("orders").WhereToday("created_at")
db.Table("events").WhereAfterToday("starts_at")
```

Чтобы в условие входил и текущий момент или сегодняшний день, используйте `WhereNowOrPast`, `WhereNowOrFuture`, `WhereTodayOrBefore` или `WhereTodayOrAfter`. Строки со значением `NULL` в столбце даты не подходят ни под одно из этих условий.

При выполнении запроса эти условия берут текущее время Laravel в UTC из контекста. Если нужно определить, что такое «сегодня» в часовом поясе конкретного пользователя, запросите диапазон между началом и концом дня в его часовом поясе:

```go
chicago, err := time.LoadLocation("America/Chicago")
if err != nil {
	return err
}

start := date.TodayIn(ctx, chicago).In(chicago)
end := start.AddDate(0, 0, 1)

db.Table("orders").WhereGe("created_at", start).WhereLt("created_at", end)
```

<a name="full-text-search"></a>
### Полнотекстовый поиск

Условие `like` медленно работает на больших текстовых столбцах и не умеет ранжировать совпадения. Для поиска по статьям или постам используйте полнотекстовый поиск. Структура `db.FullText` описывает поиск по словам в указанных столбцах, а не по точному совпадению подстроки. Такой поиск работает в PostgreSQL, MySQL и MariaDB. Метод `WhereFullText` фильтрует строки без сортировки. Чтобы самые релевантные результаты были первыми, передайте те же параметры поиска в `OrderByRelevance`:

```go
func Search(r *web.Request) *web.Response {
	var params struct {
		Q string `json:"q"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	search := db.FullText{Columns: []string{"title", "body"}, Terms: params.Q}

	posts, err := db.Table("posts").
		WhereFullText(search).
		OrderByRelevance(search).
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

Полнотекстовый индекс должен охватывать ровно те столбцы, по которым идёт поиск. Создайте его в миграции через [`table.FullText`](schema.md#creating-indexes), например `table.FullText("title", "body")`.

Поле `Mode` в структуре `db.FullText` определяет, как база данных разбирает поисковый запрос. Поле `Language` задаёт конфигурацию текстового поиска PostgreSQL. По умолчанию используется `english`:

```go
search := db.FullText{
	Columns:  []string{"title", "body"},
	Terms:    `"query builder" -legacy`,
	Mode:     db.WebSearch,
	Language: "english",
}
```

| Режим | База данных | Описание |
| --- | --- | --- |
| `db.NaturalLanguage` | PostgreSQL, MySQL, MariaDB | Режим по умолчанию. PostgreSQL ищет строки со всеми словами, а MySQL и MariaDB — хотя бы с одним из них |
| `db.WebSearch` | PostgreSQL | Синтаксис поисковых систем: кавычки выделяют фразу, `or` задаёт альтернативу, а `-` исключает слово |
| `db.Phrase` | PostgreSQL | Слова должны стоять рядом и в заданном порядке |
| `db.Boolean` | MySQL, MariaDB | Булев режим: `+` перед обязательным словом, `-` перед исключаемым и `*` после префикса |
| `db.Expanded` | MySQL, MariaDB | Расширяет поиск словами из самых релевантных результатов |

Запрос с режимом, предназначенным для другой базы данных, завершится ошибкой при выполнении. PostgreSQL приводит слова к общей основе, поэтому по запросу «running» найдётся «run». В MySQL такого преобразования нет. Чтобы искать по началу слова, задайте запрос `run*` в режиме `db.Boolean`.

В MySQL и MariaDB полнотекстовый поиск видит строки только после commit транзакции. В транзакции теста commit не происходит, поэтому тест не найдёт строки, которые сам вставил. Вставьте их в seeder, который тест запускает через [`laraveltest.SeedOnce`](testing.md#seeding-the-database). Для строк, добавленных этим способом, выполняется commit.

> [!WARNING]
> В режиме `db.Boolean` обычный ввод вроде `taylor@example.com` или `C++` вызывает синтаксическую ошибку. Используйте этот режим только для поисковых выражений, которые формирует само приложение. Для текста из поискового поля используйте режим по умолчанию в MySQL или `db.WebSearch` в PostgreSQL.

<a name="vector-similarity"></a>
### Сходство векторов

Векторный поиск находит строки по смыслу, без точного совпадения слов. Сохраняйте в каждой строке векторный embedding и ищите строки с векторами, ближайшими к целевому embedding. Векторные запросы работают в PostgreSQL с расширением [pgvector](https://github.com/pgvector/pgvector) и в MariaDB 11.7 и новее. Создайте столбец через [`table.Vector`](schema.md#vector-columns).

Если вы используете [AI SDK](ai.md#querying-embeddings), передавайте обычный текст через `db.Embed` при вставке или обновлении строк. Laravel автоматически создаст embedding перед выполнением запроса:

```go
err := db.Table("documents").Insert(ctx, db.Values{
	"title":     "Napa Valley Guide",
	"embedding": db.Embed("Napa Valley has great wine."),
})
```

Метод `WhereVectorSimilarTo(column, target, minSimilarity)` оставляет строки, у которых сходство с целевым embedding не ниже `minSimilarity`, и сортирует их по убыванию сходства. Косинусное сходство принимает значения от -1 до 1. Для сонаправленных векторов оно равно 1, для перпендикулярных — 0, для противоположно направленных — -1. Если передать обычную строку, Laravel автоматически создаст поисковый embedding и сохранит его в cache:

```go
type Document struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Embedding db.Vector `json:"-"`
}

documents, err := db.Table("documents").
	WhereVectorSimilarTo("embedding", "best wineries in Napa Valley", 0.4).
	Limit(10).
	Get[Document](ctx)
```

Если у вас уже есть вектор embedding (например, `db.Vector`, `ai.Embedding` или считанный из другой строки `[]float32`), передайте его напрямую в `Insert`, `WhereVectorSimilarTo` или `OrderByVectorDistance`:

```go
embedding := db.Vector{0.12, -0.53, 0.88}

documents, err := db.Table("documents").
	WhereVectorSimilarTo("embedding", embedding, 0.4).
	Limit(10).
	Get[Document](ctx)
```

У поискового embedding должно быть столько же измерений, сколько у векторов в столбце. Если нужно найти ближайшие строки независимо от степени сходства, например пять документов, наиболее близких к поисковой фразе или к документу, который сейчас просматривает читатель, используйте `OrderByVectorDistance("embedding", document.Embedding)` с лимитом. Вместо вектора можно передать обычную строку. Сохранённый вектор считывается в поле типа `db.Vector`, откуда его можно без преобразований передать в любой из этих двух методов. Подробнее о том, как создавать embedding, сохранять их в cache и выполнять по ним запросы, читайте в [руководстве по AI SDK](ai.md#querying-embeddings).

<a name="ordering-grouping-limit-and-offset"></a>
## Сортировка, группировка, лимит и смещение

Метод `OrderBy` сортирует результаты запроса по столбцу по возрастанию, а `OrderByDesc` — по убыванию. Чтобы отсортировать результаты по нескольким столбцам, объедините несколько вызовов в цепочку:

```go
db.Table("users").OrderByDesc("created_at").OrderBy("name")
```

Методы `Latest()` и `Oldest()` сортируют по `created_at`. Первый ставит в начало самые свежие записи, второй — самые старые. Можно передать другой столбец, например столбец с датой публикации поста:

```go
db.Table("logins").Latest().Limit(10)
db.Table("posts").Oldest("published_at")
```

Сортируйте по столбцам, которые не допускают `NULL`, например по `created_at`. Разные базы данных по-разному располагают `NULL` при сортировке.

Чтобы отсортировать строки по заданному порядку значений, используйте `InOrderOf`. Например, можно перечислить статусы обращений в том порядке, в котором их обрабатывает служба поддержки. Строки со значениями, которых нет в списке, попадут в конец:

```go
db.Table("tickets").InOrderOf("status", "escalated", "open", "pending").OrderBy("id")
```

Метод `InRandomOrder` сортирует строки в случайном порядке. Чтобы сбросить сортировку в запросе, который используется в нескольких местах, например в общем запросе для ленты, вызовите `Reorder`. Последующие вызовы `OrderBy` зададут новый порядок:

```go
quote, err := db.Table("quotes").InRandomOrder().Value[string](ctx, "body")

newest := db.Table("posts").Latest()
byTitle := newest.Reorder().OrderBy("title")
```

Чтобы взять направление сортировки из запроса (например, `?direction=desc`), разберите его через `db.ParseDirection` и передайте в `OrderByDirection`. Функция принимает `asc` и `desc` в любом регистре. При любом другом значении возникает ошибка, на которую Laravel отвечает кодом `400`:

```go
var params struct {
	Direction string `json:"direction"`
}
if err := r.QueryInto(&params); err != nil {
	return web.Fail(err)
}

direction, err := db.ParseDirection(cmp.Or(params.Direction, "asc"))
if err != nil {
	return web.Fail(err)
}

posts := db.Table("posts").OrderByDirection("title", direction)
```

Метод `GroupBy` группирует результаты запроса, а `Having` фильтрует получившиеся группы. В `Having` повторяйте агрегатное выражение целиком: PostgreSQL не позволяет ссылаться на псевдонимы столбцов в условиях `having`. Метод `OrHaving` присоединяет условие через `or`, а `HavingRaw` принимает любое другое выражение:

```go
type authorCount struct {
	UserID int64
	Posts  int64
}
authors, err := db.Table("posts").
	Select("user_id").
	SelectRaw("count(*) as posts").
	GroupBy("user_id").
	Having("count(*)", ">", 10).
	Get[authorCount](ctx)
```

С помощью `Limit` можно ограничить число возвращаемых строк, а с помощью `Offset` — пропустить заданное число строк. Метод `ForPage(page, perPage)` задаёт обе величины сразу. Нумерация страниц начинается с единицы:

```go
db.Table("users").OrderBy("id").ForPage(3, 15) // limit 15 offset 30
```

В списке постов часто показывают самые свежие комментарии к каждому посту. Вызов `Limit(3)` вернёт всего три комментария. Добавьте `LimitPer("post_id")`, чтобы применить лимит отдельно к комментариям каждого поста. Когда вы загружаете комментарии через отношение модели, достаточно задать лимит при [жадной загрузке с ограничениями](model-relationships.md#constraining-eager-loads):

```go
newest := db.Table("comments").
	WhereIn("post_id", postIDs).
	Latest().
	Limit(3).
	LimitPer("post_id")
```

Чтобы прочитать номер текущей страницы из запроса и автоматически создать ссылки для пагинации, используйте `Paginate`. Подробнее в [руководстве по пагинации](pagination.md).

Если вы используете запрос с пагинацией и для экспорта, вызовите `WithoutLimit`, чтобы снять лимит на число строк, и `Offset(0)`, чтобы начать с первой строки. Исходный запрос по-прежнему возвращает запрошенную страницу:

```go
page := db.Table("users").OrderBy("id").ForPage(3, 15)
allUsers := page.WithoutLimit().Offset(0)
```

<a name="conditional-clauses"></a>
## Добавление частей запроса по условию

На странице поиска посетители могут заполнить фильтры в любом сочетании. Методы `WhereContainsIf` и `WhereEqIf` добавляют условия к запросу, только если первый аргумент истинен.

Например, передайте поле `Present` значения типа [`validation.Sometimes`](validation.md#fields-a-request-may-leave-out), чтобы отличить `?votes=0` от запроса без этого фильтра. В первом случае запрос найдёт только посты без голосов. Если `votes` не передан, запрос вернёт посты с любым числом голосов:

```go
func Search(r *web.Request) *web.Response {
	var filters struct {
		Title string                    `json:"title"`
		Votes validation.Sometimes[int] `json:"votes"`
	}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	posts, err := db.Table("posts").
		WhereContainsIf(filters.Title != "", "title", filters.Title).
		WhereEqIf(filters.Votes.Present, "votes", filters.Votes.Value).
		Latest().
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

Если в раскрывающемся списке авторов значение `0` соответствует варианту «Все авторы», используйте `WhereEqIf(authorID != 0, "user_id", authorID)`. Чтобы применить несколько условий разом, используйте [`When`](models.md#scopes).

Если в нескольких запросах действуют одинаковые ограничения, вынесите их в функцию, которая принимает и возвращает `*db.Query`, и применяйте её через `Scope`:

```go
func published(q *db.Query) *db.Query {
	return q.WhereEq("status", "published").WhereNotNull("published_at")
}

posts := db.Table("posts").Scope(published).Latest("published_at").Limit(10)
count, err := db.Table("posts").Scope(published).WhereEq("user_id", 42).Count(ctx)
```

<a name="joins"></a>
## Соединение таблиц

Присоединяйте к запросу другие таблицы через `Join`, `LeftJoin` и `RightJoin`. Каждый метод принимает имя таблицы, при необходимости с псевдонимом, и два столбца, которые нужно сравнить с помощью оператора. В запросах с соединением указывайте имя таблицы вместе с именем столбца (например, `o.id`). При левом соединении считывайте значения из столбцов присоединённой таблицы в поля-указатели: если подходящей строки нет, эти значения равны `NULL`:

```go
type orderLine struct {
	ID       int64
	Email    string
	Refunded *int64
}
lines, err := db.Table("orders as o").
	Join("users as u", "u.id", "=", "o.user_id").
	LeftJoin("refunds as r", "r.order_id", "=", "o.id").
	Select("o.id", "u.email", "r.amount as refunded").
	Get[orderLine](ctx)
```

Если при соединении нужно проверить несколько условий, например выбрать только одобренные возвраты, используйте `JoinOn`, `LeftJoinOn` или `RightJoinOn`. Переданная функция добавляет условия соединения: `WhereColumn` сравнивает столбцы, остальные методы `Where` сравнивают со значениями:

```go
refunds := db.Table("orders as o").
	LeftJoinOn("refunds as r", func(q *db.Query) *db.Query {
		return q.WhereColumn("r.order_id", "=", "o.id").WhereEq("r.status", "approved")
	}).
	Select("o.id", "r.amount as refunded")
```

Чтобы получить декартово произведение без условия соединения, используйте `CrossJoin`:

```go
variants := db.Table("sizes").CrossJoin("colors")
```

С помощью `JoinSub` или `LeftJoinSub` можно присоединить и подзапрос, задав ему псевдоним. Например, этот запрос сопоставляет каждому пользователю метку времени его последнего поста:

```go
latest := db.Table("posts").
	Select("user_id").
	SelectRaw("max(created_at) as last_posted_at").
	GroupBy("user_id")

authors := db.Table("users").
	JoinSub(latest, "latest", "latest.user_id", "=", "users.id").
	Select("users.name", "latest.last_posted_at")
```

Можно также передать подзапрос и псевдоним в `db.TableSub`, чтобы читать данные непосредственно из производной таблицы. Например, так можно найти покупателей, которые суммарно потратили больше 1000:

```go
totals := db.Table("orders").Select("user_id").SelectRaw("sum(total) as spent").GroupBy("user_id")

bigSpenders, err := db.TableSub(totals, "totals").WhereGt("spent", 1000).Pluck[int64](ctx, "user_id")
```

<a name="unions"></a>
## Объединение результатов запросов

Чтобы объединить результаты двух или более запросов, используйте `Union`, если нужно отбросить дубликаты, или `UnionAll`, если нужно сохранить все строки. Запросы должны выбирать одинаковое число столбцов. Сортировка, лимит и смещение первого запроса применяются к общему результату. Методы `Count`, `Exists` и [paginator](pagination.md) также учитывают строки объединённого результата:

```go
noFirstName := db.Table("users").Select("id", "email").WhereNull("first_name")

type userEmail struct {
	ID    int64
	Email string
}
users, err := db.Table("users").
	Select("id", "email").
	WhereNull("last_name").
	Union(noFirstName).
	OrderBy("id").
	Get[userEmail](ctx)
```

<a name="raw-expressions"></a>
## Выражения на SQL

Иногда нужно включить в запрос SQL-выражение, для которого у конструктора запросов нет отдельного метода, например оконную функцию или произвольное арифметическое выражение. Эти методы вставляют ваш SQL в запрос и привязывают значение к каждому `?`, как и в [запросах на SQL](database.md#binding-values). Чтобы привязать список значений, передайте его через [`db.In`](database.md#binding-values):

| Метод | Что добавляет |
| --- | --- |
| `SelectRaw(sql, args...)` | Столбец в выборку |
| `WhereRaw(sql, args...)`, `OrWhereRaw(sql, args...)` | Условие в скобках |
| `HavingRaw(sql, args...)` | Условие для групп |
| `OrderByRaw(sql, args...)` | Сортировку |

```go
multiplier, minimum := 1.5, 1000
seasons := []int{2025, 2026}

type rankedPlayer struct {
	Name     string
	Position int64
}
ranked, err := db.Table("players").
	Select("name").
	SelectRaw("rank() over (order by score desc) as position").
	WhereRaw("score * ? > ?", multiplier, minimum).
	WhereRaw("season in (?)", db.In(seasons)).
	OrderByRaw("score * ? desc", multiplier).
	Get[rankedPlayer](ctx)
```

Чтобы подставить выражение туда, где обычно указывают значение, оберните его в `db.Raw`. Например, так можно найти посты, у которых число голосов за более чем вдвое превышает число голосов против. Выражение `db.Raw` можно передать как значение в `Where`, при вставке или при обновлении:

```go
db.Table("posts").WhereGt("votes", db.Raw("downvotes * ?", 2))
```

> [!WARNING]
> Laravel вставляет текст SQL-выражения в запрос без изменений. Передавайте входные данные как аргумент для `?` и никогда не собирайте строку SQL из пользовательского ввода.

<a name="inserts"></a>
## Вставка строк

Методы записи ниже работают напрямую с таблицами базы данных через `db.Table`. Если вы работаете с моделями, используйте [`model.Create`](models.md#creating-models), чтобы Laravel сам заполнил поля модели с метками времени. Конструктор запросов не заполняет столбцы с метками времени вроде `created_at`, поэтому указывайте их сами.

Чтобы вставить в таблицу новую строку, вызовите `Insert` и передайте map типа `db.Values`, где ключи — имена столбцов, а значения — данные для записи:

```go
err := db.Table("users").Insert(ctx, db.Values{
	"name":  "Taylor",
	"email": "taylor@example.com",
	"votes": 0,
})
```

Чтобы вставить несколько строк одним оператором, передайте несколько значений `db.Values` с одинаковым набором столбцов. Если строки лежат в slice, передайте его через `...`:

```go
emails := []string{"taylor@example.com", "abigail@example.com", "jess@example.com"}

rows := make([]db.Values, len(emails))
for i, email := range emails {
	rows[i] = db.Values{"email": email, "subscribed": true}
}

err := db.Table("subscribers").Insert(ctx, rows...)
```

Каждое значение передаётся как отдельный параметр, поэтому при вставке очень больших порций строк можно превысить лимит параметров базы данных. При большом импорте разбейте строки на порции через `slices.Chunk(rows, 1000)` и для каждой порции отдельно вызовите `Insert`.

Если в таблице есть автоинкрементный идентификатор, вызовите `InsertGetID`. Метод вставит строку и вернёт сгенерированный `id`, например для перенаправления на страницу новой записи. В MySQL и MariaDB `id` должен быть столбцом таблицы с автоинкрементом:

```go
func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	now := date.Now(r)

	id, err := db.Table("posts").InsertGetID(r, db.Values{
		"title":      form.Title,
		"created_at": now,
		"updated_at": now,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", id)
}
```

В своём приложении [валидируйте](validation.md) входные данные перед вставкой.

Чтобы без ошибки пропустить строки, вставка которых нарушила бы уникальность по индексу, используйте `InsertOrIgnore`. Метод возвращает число вставленных строк:

```go
inserted, err := db.Table("users").InsertOrIgnore(ctx,
	db.Values{"id": 1, "email": "taylor@example.com"},
	db.Values{"id": 2, "email": "abigail@example.com"},
)
```

> [!WARNING]
> Метод `InsertOrIgnore` может скрывать и ошибки, не связанные с дубликатами. Например, MySQL и MariaDB могут обрезать строковое значение, которое не помещается в столбец, и всё равно вставить строку. Используйте `Insert`, если при попытке вставить недопустимые данные нужно получить ошибку.

Чтобы вставить строки прямо из результатов другого запроса, используйте `InsertUsing`. Метод заполняет указанные вами столбцы в том же порядке, в котором столбцы выбраны в подзапросе, и возвращает число вставленных строк:

```go
inactive := db.Table("users").Select("id", "email").WhereEq("active", false)

archived, err := db.Table("archived_users").InsertUsing(ctx, []string{"user_id", "email"}, inactive)
```

<a name="upserts"></a>
### Вставка или обновление

Метод `Upsert` вставляет новые строки и обновляет существующие, если находит совпадение. Первый аргумент после контекста задаёт строки для вставки, второй перечисляет столбцы, по которым однозначно определяются существующие записи, а третий — столбцы, которые нужно обновить, если найдена подходящая строка:

```go
_, err := db.Table("flights").Upsert(ctx,
	[]db.Values{
		{"departure": "Oakland", "destination": "San Diego", "price": 99},
		{"departure": "Chicago", "destination": "New York", "price": 150},
	},
	[]string{"departure", "destination"},
	[]string{"price"},
)
```

По столбцам, по которым определяются существующие строки, должен быть уникальный индекс. Передайте `nil` последним аргументом, чтобы обновить все остальные столбцы.

Если новые значения нужно вычислить на основе существующей строки, используйте `UpsertSet`. Этот метод принимает значения для записи вместо списка столбцов. Чтобы сослаться на входящие значения, используйте `db.Excluded(column)`. Для столбцов существующей строки указывайте имя таблицы, чтобы PostgreSQL различал их и входящие значения. Например, эта операция увеличивает счётчик просмотров страницы, если её путь уже есть в таблице:

```go
_, err := db.Table("page_views").UpsertSet(ctx,
	[]db.Values{{"path": "/", "views": 1}},
	[]string{"path"},
	db.Values{"views": db.Raw("page_views.views + ?", db.Excluded("views"))},
)
```

<a name="updates"></a>
## Обновление строк

Чтобы обновить строки, подходящие под условия запроса, вызовите `Update` с `db.Values`. Метод возвращает число подходящих строк. Каждое переданное значение может быть значением Go, выражением `db.Raw` или полем [`validation.Sometimes`](validation.md#fields-a-request-may-leave-out). Если такое поле задано, метод запишет его значение, а если отсутствует — пропустит столбец:

```go
_, err := db.Table("users").
	WhereEq("id", 1).
	Update(ctx, db.Values{"votes": db.Raw("votes + ?", 1), "name": "Taylor"})
```

Для обновления числовых столбцов, например счётчиков или остатков на счетах, у конструктора запросов есть методы `Increment` и `Decrement`. Для денежных сумм и других величин, которые требуют точного представления, передавайте `numeric.Decimal`:

```go
_, err := db.Table("users").WhereEq("id", 1).Increment(ctx, "votes", 5)

_, err = db.Table("accounts").WhereEq("id", 42).Decrement(ctx, "balance", numeric.MustParse("25.00"))
```

Чтобы обновить одно поле в столбце JSON, не перезаписывая остальной документ, укажите путь через `->` в ключе, которым задаёте столбец:

```go
_, err := db.Table("users").WhereEq("id", 1).Update(ctx, db.Values{"options->theme": "dark"})
```

Обновление и удаление на уровне таблицы завершаются ошибкой, если в запросе есть соединение таблиц, группировка, сортировка или лимит. Если нужно ограничить операцию записи с помощью этих частей запроса, отфильтруйте строки через подзапрос, например `WhereIn("id", db.Table(...))`.

<a name="update-or-insert"></a>
### Обновление или вставка

Чтобы обновить существующую запись или вставить её, если подходящей записи нет, используйте `UpdateOrInsert`. Первый аргумент типа `db.Values` задаёт атрибуты для поиска существующей строки, а второй — значения для обновления или вставки:

```go
err := db.Table("users").UpdateOrInsert(ctx,
	db.Values{"email": "taylor@example.com"},
	db.Values{"name": "Taylor", "votes": 2},
)
```

Метод `UpdateOrInsert` проверяет наличие подходящей строки перед записью. Из-за этого два одновременных запроса могут оба вставить строку. Если нужна атомарная обработка конфликтов, используйте [`Upsert`](#upserts).

<a name="updating-from-another-source"></a>
### Обновление из другого источника

Иногда каждой строке нужно присвоить своё новое значение, взятое из другой таблицы или запроса. Например, если магазин обрабатывает все возвраты за день разом, остатки товаров нужно увеличить на разное число единиц. Чтобы обновить данные по всем товарам одним оператором, используйте `UpdateFrom`. Передайте ему источник значений, функцию, которая сопоставляет строки источника со строками таблицы, и значения для записи:

```go
returned := db.Table("returns as r").
	Select("product_id").
	SelectRaw("sum(quantity) as quantity").
	WhereNull("processed_at").
	GroupBy("product_id")

updated, err := db.Table("products").UpdateFrom(ctx, returned,
	func(q *db.Query) *db.Query {
		return q.WhereColumn("r.product_id", "=", "products.id")
	},
	db.Values{"stock": db.Raw("products.stock + r.quantity")},
)
```

В качестве источника можно передать запрос или имя таблицы. Строки запроса доступны по имени или псевдониму его таблицы. Остатки товаров, для которых в источнике нет подходящих строк, не изменятся. Оператор читает данные из двух источников, поэтому указывайте таблицу перед именем каждого столбца, который читаете, как в `products.stock`. Каждой обновляемой строке должно соответствовать не больше одной строки источника. Если таких строк может быть несколько, сначала сгруппируйте их. Метод `UpdateFrom` доступен и в запросах к моделям. При этом он также обновляет столбец `updated_at` модели.

Если в приложении уже есть новые значения, например данные о количестве товаров по результатам сканирования на складе, их можно передать как источник `db.Raw`. В PostgreSQL функция `unnest` преобразует slice в строки:

```go
ids := []int64{1, 2, 3}
counts := []int64{40, 12, 0}

_, err := db.Table("products").UpdateFrom(ctx,
	db.Raw("unnest(?::bigint[], ?::bigint[]) as counted (id, stock)", ids, counts),
	func(q *db.Query) *db.Query {
		return q.WhereColumn("counted.id", "=", "products.id")
	},
	db.Values{"stock": db.Raw("counted.stock")},
)
```

<a name="deletes"></a>
## Удаление строк

Чтобы удалить строки, подходящие под условия запроса, используйте `Delete`. Метод возвращает число удалённых строк. Чтобы удалить все строки из таблицы и сбросить счётчик автоинкремента, вызовите `Truncate`:

```go
_, err := db.Table("users").WhereLt("votes", 10).Delete(ctx)

err = db.Table("sessions").Truncate(ctx)
```

В PostgreSQL и MySQL вызов `Truncate` завершится ошибкой, если на таблицу ссылается внешний ключ другой таблицы. Чтобы очистить такую таблицу, используйте `Delete`.

<a name="connections-and-transactions"></a>
## Соединения и транзакции

Запросы используют соединение с базой данных по умолчанию, если контекст не указывает другое настроенное соединение. Вызовите `db.Connection`, чтобы получить контекст, в котором запросы выполняются через соединение с заданным именем:

```go
reporting := db.Connection(ctx, "reporting")

signups, err := db.Table("events").WhereEq("kind", "signup").Count(reporting)
```

Внутри функции, переданной в `db.Transaction`, каждый запрос с контекстом этой функции выполняется в рамках транзакции. Изменения всех операторов вместе проходят commit или откатываются:

```go
func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Table("accounts").
			WhereEq("id", from).
			Decrement(ctx, "balance", amount)
		if err != nil {
			return err
		}

		_, err = db.Table("accounts").
			WhereEq("id", to).
			Increment(ctx, "balance", amount)
		if err != nil {
			return err
		}

		return db.Table("transfers").Insert(ctx, db.Values{
			"from_id": from,
			"to_id":   to,
			"amount":  amount,
		})
	})
}
```

Если для соединения настроены [отдельные соединения для чтения и записи](database.md#read-and-write-connections), запросы на чтение автоматически идут на реплику. Чтобы выполнить конкретный запрос через соединение для записи, например когда нужно прочитать строку, которую недавно записал другой HTTP-запрос, передайте `db.Writer(r)` в качестве контекста запроса:

```go
order, err := db.Table("orders").Find[Order](db.Writer(r), id)
```

<a name="pessimistic-locking"></a>
### Пессимистическая блокировка

Когда два запроса одновременно читают и обновляют одну и ту же строку, например остаток на счёте, одно обновление может незаметно затереть результат другого. В транзакции можно предотвратить такую гонку с помощью `LockForUpdate`. Этот метод не даёт другим транзакциям изменить или заблокировать выбранные строки до завершения вашей транзакции. Метод `SharedLock` разрешает другим транзакциям читать строки, но блокирует изменения:

```go
var ErrInsufficientFunds = errors.New("the account's balance is too low")

func Withdraw(ctx context.Context, id, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		balance, err := db.Table("accounts").
			WhereEq("id", id).
			LockForUpdate().
			Value[int64](ctx, "balance")
		if err != nil {
			return err
		}
		if balance < amount {
			return ErrInsufficientFunds
		}

		_, err = db.Table("accounts").WhereEq("id", id).Decrement(ctx, "balance", amount)

		return err
	})
}
```

Запросы с блокировкой всегда используют соединение для записи. SQLite не поддерживает блокировки на уровне строк, поэтому оба метода в ней ничего не делают. Но поскольку одновременно писать в неё может только одна транзакция, конкурирующие транзакции можно безопасно повторить с помощью [`db.TransactionWithAttempts`](database.md#handling-deadlocks).

<a name="skipping-or-failing-on-locked-rows"></a>
#### Пропуск заблокированных строк и отказ без ожидания

По умолчанию запрос с блокировкой ждёт, пока снимут конфликтующие блокировки. Вызовите `SkipLocked`, чтобы пропустить строки, заблокированные другими транзакциями. Это полезно, когда несколько worker забирают job из общей таблицы. Чтобы запрос сразу завершился ошибкой, если строка уже заблокирована, вызовите `NoWait`. Для такой ошибки `db.FailureOf` возвращает `db.LockTimeout`. Оба метода блокируют строки для обновления, если в запросе не задана блокировка. В MySQL для обоих методов требуется версия 8.0 или новее, а в MariaDB — 10.6 или новее:

```go
id, err := db.Table("exports").
	WhereNull("started_at").
	OrderBy("id").
	SkipLocked().
	Value[int64](ctx, "id")
```

<a name="locking-specific-tables"></a>
#### Блокировка отдельных таблиц

Если запрос соединяет несколько таблиц, блокировка охватывает строки всех таблиц, из которых он читает данные. Если вы собираетесь изменить строки только в одной из них, вызовите `LockOnly` с именем или псевдонимом этой таблицы. Тогда другие транзакции по-прежнему смогут блокировать строки остальных таблиц. Например, этот запрос блокирует строку заказа, а строку покупателя оставляет доступной для блокировки. В MySQL метод `LockOnly` доступен начиная с версии 8.0, а MariaDB в любом случае блокирует строки всех таблиц:

```go
status, err := db.Table("orders as o").
	Join("customers as c", "c.id", "=", "o.customer_id").
	WhereEq("o.id", 42).
	WhereEq("c.active", true).
	LockForUpdate().
	LockOnly("o").
	Value[string](ctx, "o.status")
```

<a name="non-key-updates"></a>
#### Обновление без изменения ключа

В PostgreSQL при `LockForUpdate` другим транзакциям также приходится ждать, прежде чем вставить строку, внешний ключ которой ссылается на заблокированную строку. Например, это касается нового заказа для покупателя, чья строка заблокирована. Если вы не собираетесь менять ключ заблокированной строки или удалять её, используйте `LockForNoKeyUpdate`, чтобы эта блокировка не мешала таким вставкам. В MySQL и MariaDB такой блокировки нет, поэтому там этот метод работает как `LockForUpdate`:

```go
credit, err := db.Table("customers").
	WhereEq("id", 7).
	LockForNoKeyUpdate().
	Value[int64](ctx, "credit")
```

<a name="debugging"></a>
## Отладка

Чтобы посмотреть SQL и значения параметров, которые запрос отправит в базу данных, без выполнения запроса, вызовите `ToSQL`:

```go
sql, args, err := db.Table("users").WhereGt("votes", 100).ToSQL(ctx)

// On PostgreSQL, sql is: select * from "users" where "votes" > $1
// and args is []any{100}.
```

Чтобы видеть все запросы, которые выполняет приложение, задайте для `LOG_LEVEL` значение `debug`. Чтобы выполнять действие для каждого запроса, например сообщать о медленных запросах, зарегистрируйте [listener запросов](database.md#listening-for-queries).
