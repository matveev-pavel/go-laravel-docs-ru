# Поиск

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Поисковые движки](#search-engines)
    - [Создание индексов](#creating-indexes)
- [Подключение поиска по моделям](#making-models-searchable)
    - [Теги поиска](#search-tags)
    - [Особенности движков](#engine-specific-behavior)
    - [Имя индекса](#naming-the-index)
    - [Выбор строк, доступных для поиска](#choosing-which-rows-are-searchable)
- [Выполнение поиска](#searching)
    - [Фильтрация и сортировка](#filtering-and-ordering)
    - [Загрузка отношений](#loading-relationships)
    - [Пагинация](#pagination)
    - [Опции движка](#engine-options)
- [Семантический поиск](#semantic-search)
    - [Генерация embedding для моделей](#embedding-your-models)
    - [Поиск по смыслу](#searching-by-meaning)
    - [Гибридный поиск](#hybrid-search)
    - [Генерация embedding на стороне движка](#letting-the-engine-embed)
- [Синхронизация индекса](#keeping-the-index-in-sync)
    - [Синхронизация через queue](#queueing-syncs)
    - [Запись без событий модели](#writes-that-skip-model-events)
    - [Приостановка синхронизации](#pausing-syncing)
    - [Импорт и очистка](#importing-and-flushing)
- [Собственные движки](#custom-engines)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Пакет `search` позволяет добавить полнотекстовый и семантический поиск по [моделям](models.md). Например, читатели блога могут искать посты по заголовкам и тексту, а в результатах будут только опубликованные посты. Отметьте тегами поля модели, которые должен читать поиск. Вызов `search.Query` позволяет получить подходящие модели: результаты можно фильтровать, сортировать и разбивать на страницы, как в любом запросе к модели:

```go
// models/post.go
package models

import "time"

type Post struct {
	ID        int64     `json:"id"`
	UserID    int64     `json:"user_id" search:"filterable"`
	Title     string    `json:"title" search:"text,weight=3"`
	Body      string    `json:"body" search:"fulltext"`
	Category  string    `json:"category" search:"filterable"`
	Published bool      `json:"published" search:"filterable"`
	CreatedAt time.Time `json:"created_at" search:"filterable,sortable"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

Затем обработчик передаёт поисковый запрос читателя в `search.Query`, чтобы получить подходящие посты:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Limit(15).
	Get(r)
```

По умолчанию Laravel использует движок `database`. Он выполняет поиск прямо в таблице модели с помощью условий `like` и полнотекстовых индексов базы данных в PostgreSQL, MySQL и MariaDB. С него удобно начать: отдельный сервис и копия данных не нужны.

Когда возможностей поиска в базе данных перестанет хватать, например если читатели ждут, что поиск будет учитывать опечатки, или в таблице уже миллионы строк, можно переключиться на [Meilisearch](#meilisearch), [Typesense](#typesense) или [Turbopuffer](#turbopuffer), изменив переменные окружения. Эти сервисы хранят отдельный индекс строк, доступных для поиска, а Laravel [синхронизирует](#keeping-the-index-in-sync) его при изменении моделей. Определения моделей и поисковые запросы одинаковы для всех движков.

<a name="configuration"></a>
## Конфигурация

В `Searchable` в файле `bootstrap/app.go` перечислите нулевые значения всех моделей, доступных для поиска:

```go
// bootstrap/app.go
Searchable: []any{models.Post{}},
```

При запуске приложения Laravel проверяет теги поиска у каждой модели из списка. Если тегов нет или среди них есть неизвестный, Laravel возвращает ошибку.

Laravel читает настройки поиска из переменных окружения. Значения по умолчанию подходят большинству приложений:

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `SEARCH_ENGINE` | `database` | Выбирает поисковый движок: `database`, `meilisearch`, `typesense`, `turbopuffer` или `discard`. |
| `SEARCH_QUEUE` | `false` | Синхронизирует индекс через [job в queue](#queueing-syncs), а не во время обработки запроса. |
| `SEARCH_PREFIX` | Без префикса | Добавляет префикс (например, `staging_`) к имени каждого индекса и ключу каждой блокировки синхронизации. Так приложения, которые используют общий сервис поиска или cache, не конфликтуют. |

<a name="search-engines"></a>
### Поисковые движки

Движок `database` выполняет поиск напрямую в PostgreSQL, MySQL, MariaDB и SQLite. Дополнительные переменные окружения ему не нужны. Чтобы отключить индексацию и поиск, например на сервере тестового окружения, который использует базу данных из production, задайте `SEARCH_ENGINE=discard`. Движок `discard` ничего не хранит, ничего не находит и не вычисляет embedding, поэтому он никогда не вызывает ваш [генератор embedding](#embedding-your-models).

Чтобы использовать отдельный сервис поиска, укажите `SEARCH_ENGINE` и учётные данные сервиса в файле `.env`.

<a name="meilisearch"></a>
#### Meilisearch

[Meilisearch](https://www.meilisearch.com) — поисковый движок с открытым исходным кодом. Его можно запустить на своём сервере или использовать в Meilisearch Cloud. Задайте `SEARCH_ENGINE`, URL своего сервера и мастер-ключ или ключ API:

```ini
SEARCH_ENGINE=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

Значение `MEILISEARCH_HOST` по умолчанию — `http://localhost:7700`. Если локальный сервер запущен без мастер-ключа, `MEILISEARCH_KEY` можно оставить незаданной.

<a name="typesense"></a>
#### Typesense

[Typesense](https://typesense.org) — поисковый движок с открытым исходным кодом. Его можно запустить на своём сервере или использовать в Typesense Cloud. Задайте `SEARCH_ENGINE`, а также хост, порт, протокол и ключ API сервера:

```ini
SEARCH_ENGINE=typesense
TYPESENSE_HOST=127.0.0.1
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

Значения по умолчанию: `TYPESENSE_HOST` — `localhost`, `TYPESENSE_PORT` — `8108`, `TYPESENSE_PROTOCOL` — `http`.

<a name="turbopuffer"></a>
#### Turbopuffer

[Turbopuffer](https://turbopuffer.com) — облачный поисковый движок на основе объектного хранилища. Задайте `SEARCH_ENGINE`, ключ API и регион, если он отличается от региона по умолчанию `gcp-us-central1`:

```ini
SEARCH_ENGINE=turbopuffer
TURBOPUFFER_API_KEY=tpuf_your_key
TURBOPUFFER_REGION=gcp-us-central1
```

<a name="creating-indexes"></a>
### Создание индексов

Отдельные поисковые движки хранят настройки индексов, которые Laravel формирует по [тегам поиска](#search-tags). Среди прочего эти настройки определяют, по каким полям можно искать, фильтровать и сортировать. Чтобы создать недостающие индексы и передать настройки движку, выполните `search:index`:

```shell
laravel search:index
```

Нужно ли заранее запускать `search:index`, зависит от движка:

- **Meilisearch** требует запустить `search:index` перед фильтрацией, сортировкой или использованием генераторов embedding. Meilisearch отклоняет фильтры и сортировку, пока не получит эти настройки. Laravel ждёт, пока настройки обновятся, чтобы поиск учитывал их сразу после deploy.
- **Typesense** автоматически создаёт отсутствующую коллекцию при первой записи, поэтому `search:index` нужна только при добавлении новых полей с тегами в существующую коллекцию.
- **Turbopuffer** автоматически создаёт пространство имён и применяет схему при каждой записи. Поэтому записывать документы можно сразу, без предварительного запуска `search:index` (эта команда позволяет применить изменения схемы до следующей записи).
- **`database` и `discard`** не хранят отдельных индексов, поэтому `search:index` и `search:delete-index` сообщают, что делать нечего.

Ни Typesense, ни Turbopuffer не позволяют изменить тип существующего поля. Если вы изменили тип Go у поля с тегом, перестройте индекс командами `search:delete-index`, `search:index` и `search:import`. Если изменений нет, повторный запуск `search:index` безопасен. Можно оставить эту команду в скрипте deploy перед `search:import`.

Чтобы создать или обновить индексы только для определённых моделей, передайте их имена:

```shell
laravel search:index Post
```

Если индекса ещё нет, поиск вернёт пустой результат без ошибки. Страницы будут работать и до первого импорта. Если поиск на новом сервере совсем ничего не находит, проверьте, совпадает ли `SEARCH_PREFIX` с префиксом, который использовался при создании индексов.

Чтобы удалить индекс вместе со всеми документами и настройками, например после его переименования через `SearchIndex`, выполните `search:delete-index`, указав имя модели или индекса. Префикс `SEARCH_PREFIX` добавляется автоматически, если имя ещё с него не начинается:

```shell
laravel search:delete-index Post
laravel search:delete-index old_posts
```

Если индекса нет, команда сообщает, что удалять нечего, и завершается успешно. Скрипты deploy, которые удаляют старые индексы, можно безопасно запускать повторно.

<a name="making-models-searchable"></a>
## Подключение поиска по моделям

Чтобы подключить поиск по модели, добавьте теги структуры `search` к полям, которые должен читать поиск, и укажите нулевое значение модели в `Searchable` в файле `bootstrap/app.go`:

```go
// models/post.go
package models

type Post struct {
	ID        int64  `json:"id"`
	Title     string `json:"title" search:"text"`
	Published bool   `json:"published" search:"filterable"`
}
```

<a name="search-tags"></a>
### Теги поиска

Поиск читает только поля с тегами, поэтому столбцы без тегов, например `stripe_customer_id`, в индекс не попадают. Тег `text` отмечает поле, в котором можно искать текст. Чтобы совпадения в одном текстовом поле имели больший вес, чем в другом, добавьте `weight=N`. Это работает в движках, которые поддерживают веса полей:

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

Для фильтрации и сортировки тоже нужны теги: обе операции доступны только по полям, которые включены в индекс. Тег `filterable` разрешает фильтровать результаты поиска по полю, а `sortable` — сортировать по нему. Чтобы указать несколько тегов, разделите их запятыми (`search:"filterable,sortable"` или `search:"text,filterable"`).

Каждый тег поиска определяет, как индекс использует поле:

| Тег | Назначение |
| --- | --- |
| `text` | Делает поле доступным для поиска по тексту. |
| `weight=N` | Повышает приоритет совпадений в этом текстовом поле относительно полей с меньшим весом, если движок поддерживает веса. |
| `filterable` | Позволяет фильтровать результаты поиска по полю. |
| `sortable` | Позволяет сортировать результаты поиска по полю. |

Теги текстового поиска применяются к строковым полям. Для каждой модели, доступной для поиска, нужен хотя бы один такой тег. Теги `filterable` и `sortable` подходят для строк, чисел, логических значений, полей типа `time.Time` и типов, которые сериализуются в текст (например, `uuid.UUID`). Первичный ключ модели индексируется всегда: по нему можно фильтровать и сортировать без тегов. Для первичного ключа нельзя задать тег текстового поиска. Если в поисковом запросе может быть ID, ищите строку по первичному ключу в обработчике.

<a name="engine-specific-behavior"></a>
### Особенности движков

Определения моделей и поисковые запросы не зависят от движка. При этом у каждого движка свои возможности и особенности поиска по тексту, индексации полей и сортировки результатов. Учитывайте их при выборе или смене движка.

<a name="database-engine"></a>
#### База данных

В движке `database` тег `text` включает поиск подстроки без учёта регистра через `like` (`%terms%`), а `weight=N` игнорируется. Чтобы ускорить поиск в базе данных или сделать условия совпадения строже, можно использовать ещё два тега:

- `prefix` ищет по префиксу через `like` (`terms%`). Такой запрос может использовать обычный индекс и подходит, например, для адресов электронной почты или полей со slug.
- `fulltext` выполняет полнотекстовый поиск по словам и сортирует результаты по релевантности. Он подходит для длинных текстов, например биографий или текстов статей.

```go
// models/user.go
package models

type User struct {
	ID    int64  `json:"id"`
	Name  string `json:"name" search:"text"`
	Email string `json:"email" search:"prefix"`
	Bio   string `json:"bio" search:"fulltext"`
}
```

Отдельные движки обрабатывают `prefix` и `fulltext` так же, как `text`: они уже автоматически разбивают текст на токены, ищут по префиксам и ведут полнотекстовый индекс.

В PostgreSQL, MySQL и MariaDB полю с тегом `fulltext` нужен полнотекстовый индекс. Создайте его в миграции с помощью [`table.FullText`](schema.md#creating-indexes):

```go
table.Text("body")
table.FullText("body")
```

<a name="meilisearch-and-typesense"></a>
#### Meilisearch и Typesense

Meilisearch и Typesense ищут по целым словам и их префиксам с учётом опечаток. Произвольные подстроки не учитываются, поэтому `onara` не найдёт «Editorial Carbonara», а `otw` найдёт «Taylor Otwell».

В Typesense первичные ключи хранятся как текст. Сортировать результаты по первичному ключу нельзя. Для фильтрации по нему недоступны `WhereLt`, `WhereLe`, `WhereGt` и `WhereGe`. Поддерживаются только `WhereEq`, `WhereNe`, `WhereIn` и `WhereNotIn`.

<a name="turbopuffer-engine"></a>
#### Turbopuffer

Turbopuffer ищет по целым словам, а последнее слово запроса считает префиксом. Turbopuffer не поддерживает сортировку, если в запросе есть поисковый текст. Поэтому `OrderBy`, `Latest` и `Oldest` возвращают ошибку, если поисковый текст не пуст.

<a name="naming-the-index"></a>
### Имя индекса

По умолчанию индекс каждой модели, доступной для поиска, получает имя её таблицы с префиксом `SEARCH_PREFIX`. В движке `database` индексом служит сама таблица. Если нужно другое имя индекса, например когда две модели используют одну таблицу, определите у модели метод `SearchIndex`:

```go
func (Post) SearchIndex() string {
	return "articles"
}
```

<a name="choosing-which-rows-are-searchable"></a>
### Выбор строк, доступных для поиска

По умолчанию поиск охватывает все строки таблицы модели. Если в результатах должны появляться только некоторые строки, например опубликованные посты без черновиков, определите у модели метод `SearchIndexed`. Он получает запрос к модели и сужает его условия. Поиск, синхронизация и импорт начинаются с запроса, который возвращает этот метод. Так черновики не попадут в результаты даже без `WhereEq("published", true)`:

```go
func (Post) SearchIndexed(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereEq("published", true)
}
```

Поскольку `SearchIndexed` использует обычный запрос к модели, можно задать любые условия и жадно загрузить отношения с помощью `With`.

<a name="searching"></a>
## Выполнение поиска

Вызовите `search.Query`, указав тип модели и текст для поиска. Затем выполните запрос завершающим методом, например `Get`, `First`, `Keys`, `Paginate` или `SimplePaginate`. По умолчанию результаты упорядочены по релевантности. В этом примере обработчик читает параметр строки запроса `q` через [`r.Query`](requests.md#query-string-input) и возвращает подходящие посты в JSON:

```go
// handlers/posts/index.go
package posts

import (
	"go.laravel.com/search"
	"go.laravel.com/web"

	"app/models"
)

type PostSearch struct {
	Q string `json:"q"`
}

func Index(r *web.Request) *web.Response {
	params, err := r.Query[PostSearch]()
	if err != nil {
		return web.Fail(err)
	}

	posts, err := search.Query[models.Post](params.Q).Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

Помимо получения результатов через `Get`, можно взять только самое релевантное совпадение, ограничить число результатов или получить только первичные ключи без загрузки моделей:

```go
post, err := search.Query[models.Post]("carbonara").First(r)

posts, err := search.Query[models.Post]("carbonara").Limit(5).Get(r)

ids, err := search.Query[models.Post]("carbonara").Keys(r)
```

Если совпадений нет, `First` возвращает ошибку `*db.NotFoundError`, которой соответствует ответ с кодом `404`. Чтобы разбить результаты на страницы, вызовите `Paginate` или `SimplePaginate`, как описано в разделе [«Пагинация»](#pagination).

<a name="filtering-and-ordering"></a>
### Фильтрация и сортировка

Поиск принимает те же условия фильтрации, что и запрос к модели. Чтобы сравнить значение столбца с одним значением, используйте `WhereEq`, `WhereNe`, `WhereLt`, `WhereLe`, `WhereGt` и `WhereGe`. Для сравнения со slice значений используйте `WhereIn` или `WhereNotIn`:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereNe("user_id", user.ID).
	WhereGe("created_at", time.Now().AddDate(0, 0, -30)).
	Limit(20).
	Get(r)
```

По умолчанию результаты упорядочены по релевантности. Чтобы отсортировать результаты по другому полю, вызовите `OrderBy` или `OrderByDesc`. Без аргументов `Latest()` и `Oldest()` сортируют по `created_at`. Чтобы выбрать другой столбец, передайте его имя, например `Latest("published_at")`. Пометьте столбец, по которому сортируете, тегом `search:"sortable"`:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Latest().
	Get(r)
```

Внешние ключи часто используют в фильтрах, например чтобы ограничить поиск документами текущей команды в мультитенантном приложении. Добавьте к внешнему ключу тег `search:"filterable"` и фильтруйте по нему при каждом поиске:

```go
type Document struct {
	ID     int64  `json:"id"`
	TeamID int64  `json:"team_id" search:"filterable"`
	Title  string `json:"title" search:"text"`
}

documents, err := search.Query[models.Document](terms).
	WhereEq("team_id", team.ID).
	Paginate(r, r.Page(15))
```

Если рядом с полем поиска можно выбрать категорию, используйте `WhereEqIf`. Фильтр по категории применяется, только если читатель её выбрал. Первый аргумент определяет, добавит ли Laravel фильтр. Поэтому фильтровать можно и по таким значениям, как `0` или `false`:

```go
type PostSearch struct {
	Q        string `json:"q"`
	Category string `json:"category"`
}

params, err := r.Query[PostSearch]()
if err != nil {
	return web.Fail(err)
}

posts, err := search.Query[models.Post](params.Q).
	WhereEq("published", true).
	WhereEqIf(params.Category != "", "category", params.Category).
	Paginate(r, r.Page(15))
```

Когда от одного условия зависят несколько частей запроса, передайте callback в `When`. Например, если автор, вошедший в систему, отмечает «Только мои посты», можно показать только его посты, начиная с самых новых:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	When(onlyMine, func(q *search.Builder[models.Post]) *search.Builder[models.Post] {
		return q.WhereEq("user_id", user.ID).Latest()
	}).
	Get(r)
```

Передавайте в фильтр значение того же типа, что и поле, например целое число для `team_id`, `bool` для `published` или `time.Time` для `created_at`. Laravel передаёт значение движку как есть, за исключением `time.Time`: его Laravel преобразует в секунды с начала эпохи Unix, как в индексе. Поэтому сначала преобразуйте дату или число из строки запроса в нужный тип, а затем фильтруйте по этому значению.

Каждый метод `Where` добавляет условие, которому должен удовлетворять каждый результат. Чтобы найти строки, в которых поле принимает любое из нескольких значений, например посты в любой из двух категорий, используйте `WhereIn`:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereIn("category", []string{"go", "rust"}).
	Get(r)
```

Фильтровать результаты можно только по первичному ключу и полям с тегом `filterable`, а сортировать — только по первичному ключу и полям с тегом `sortable`.

<a name="loading-relationships"></a>
### Загрузка отношений

Поиск возвращает обычные модели, поэтому их [отношения](model-relationships.md) можно жадно загрузить через `With`, как и в запросе к модели:

```go
posts, err := search.Query[models.Post](terms).
	With("user").
	Paginate(r, r.Page(15))
```

Чтобы жадно загружать отношение при каждом поиске по модели, вызовите `With` внутри [`SearchIndexed`](#choosing-which-rows-are-searchable).

<a name="pagination"></a>
### Пагинация

Чтобы разбить результаты поиска на страницы, вызовите `Paginate` или `SimplePaginate`. Они возвращают те же типы `*pagination.Paginator` и `*pagination.SimplePaginator`, что описаны в [руководстве по пагинации](pagination.md). В ссылках на страницы сохраняется вся строка запроса. Например, ссылка на вторую страницу для `/posts?q=carbonara&sort=new` ведёт на `/posts?q=carbonara&sort=new&page=2`:

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Paginate(r, r.Page(15))
```

Метод `Paginate` подсчитывает все подходящие строки, чтобы отобразить общее число страниц. Если нужны только ссылки на предыдущую и следующую страницы, вызовите `SimplePaginate`, чтобы пропустить подсчёт.

<a name="engine-options"></a>
### Опции движка

У каждого сервиса поиска есть возможности, которые Laravel не предоставляет через свой API. Например, фасеты Meilisearch позволяют подсчитать совпадения для каждого значения поля. Передайте параметры сервиса через `Options`, чтобы добавить их к исходящему запросу. Вызовите `Raw`, если нужен полный JSON-ответ сервиса в виде `map[string]any`. Движок `database` не отправляет запросов к сервису, поэтому при поиске через него `Options` и `Raw` приводят к ошибке. В этом примере обработчик подсчитывает подходящие посты по авторам:

```go
results, err := search.Query[models.Post](terms).
	Options(map[string]any{"facets": []string{"user_id"}}).
	Raw(r)
if err != nil {
	return web.Fail(err)
}

return web.JSON(results["facetDistribution"])
```

Если имя опции совпадает с именем параметра, который Laravel отправляет сам, значение из опции заменяет значение Laravel. Например, `filter` в Meilisearch и `filter_by` в Typesense заменяют фильтры, сформированные Laravel, а опция пагинации вроде `per_page` переопределяет `Limit` и `Paginate`.

Через опцию фильтра самого движка можно также объединить условия по разным полям с помощью `OR`. Такой фильтр заменяет все фильтры Laravel, в том числе ограничения по tenant вроде `team_id`. Поэтому включите в выражение все обязательные условия. Пример для Meilisearch, в котором у полей `team_id`, `shared` и `owner_id` есть тег `filterable`:

```go
filter := fmt.Sprintf(
	"team_id = %d AND (shared = true OR owner_id = %d)",
	team.ID,
	user.ID,
)

documents, err := search.Query[models.Document](terms).
	Options(map[string]any{"filter": filter}).
	Get(r)
```

<a name="semantic-search"></a>
## Семантический поиск

Текстовый поиск находит посты, в которых есть слова из запроса, но читатели часто описывают то, что ищут, другими словами. Например, по запросу «pasta recipes» читатель хочет найти ваш пост «How I make carbonara», хотя в нём ни разу не встречается слово «pasta».

Семантический поиск находит посты по смыслу. Модель для генерации embedding преобразует текст каждого поста в embedding — список чисел. В этом представлении тексты с похожим смыслом оказываются близко друг к другу. При поиске Laravel сравнивает запрос читателя с сохранёнными embedding.

<a name="embedding-your-models"></a>
### Генерация embedding для моделей

Чтобы по модели можно было искать по смыслу, определите у неё метод `SearchEmbeddingDimensions`. Он возвращает размерность вектора, который выдаёт модель для генерации embedding (например, 1536 для `text-embedding-3-small` от OpenAI):

```go
// models/post.go
func (Post) SearchEmbeddingDimensions() int {
	return 1536
}
```

Способ хранения векторов зависит от поискового движка:

- **Meilisearch, Typesense и Turbopuffer** хранят embedding каждой модели прямо в поисковом индексе, рядом с другими полями. Столбец `embedding` в таблице базы данных не нужен. После добавления `SearchEmbeddingDimensions` запустите `search:index` в Meilisearch и Typesense, чтобы добавить в индекс векторное поле. Затем выполните [`search:import`](#importing-and-flushing), чтобы вычислить embedding для существующих строк.
- **`database`** хранит embedding каждой модели в векторном столбце `embedding` в таблице модели. Это поддерживается в PostgreSQL с pgvector и в MariaDB 11.7 и новее.

<a name="storing-embeddings-in-your-database"></a>
#### Хранение embedding в базе данных

Для движка `database` добавьте в миграции векторный столбец `embedding` той же размерности, допускающий NULL. Добавлять соответствующее поле в структуру модели не нужно. В PostgreSQL сначала вызовите `schema.EnsureVectorExtension`, чтобы установить pgvector, если его ещё нет:

```go
// database/migrations/2026_11_21_090000_add_embedding_to_posts_table.go
func addEmbeddingToPostsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Vector("embedding", 1536).Nullable()
	})
}
```

В PostgreSQL можно добавить к цепочке вызов `.Index()` (или вызвать `table.VectorIndex("embedding")`), чтобы создать векторный индекс HNSW и ускорить семантический поиск в больших таблицах. Подробнее об этом в [разделе о векторных столбцах руководства по конструктору схемы](schema.md#vector-columns):

```go
table.Vector("embedding", 1536).Nullable().Index()
```

<a name="registering-an-embedder"></a>
#### Регистрация генератора embedding

Laravel автоматически вычисляет embedding с помощью [AI SDK](ai.md#embeddings). Провайдер задаётся в `AI_EMBEDDINGS_PROVIDER`, а размерность возвращает `SearchEmbeddingDimensions`. Laravel сам передаёт подсказки для документов и запросов и управляет cache. Дополнительная настройка в `bootstrap/app.go` не нужна.

Чтобы заменить генератор embedding для поиска (например, чтобы использовать другого провайдера или другую модель), реализуйте интерфейс `search.Embedder`, возвращающий по одному `db.Vector` на каждый входной текст в том же порядке, и зарегистрируйте реализацию как `SearchEmbedder` в `bootstrap/app.go`:

```go
// services/embedder.go
package services

import (
	"context"

	"go.laravel.com/ai"
	"go.laravel.com/db"
)

type Embedder struct{}

func (Embedder) Embed(ctx context.Context, texts []string) ([]db.Vector, error) {
	res, err := ai.Embeddings(texts...).
		Provider("openai").
		Dimensions(1536).
		Run(ctx)
	if err != nil {
		return nil, err
	}

	return res.Embeddings, nil
}
```

```go
// bootstrap/app.go
return laravel.Options{
	SearchEmbedder: services.Embedder{},
	// ...
}
```

Laravel вычисляет embedding модели при каждой [синхронизации](#keeping-the-index-in-sync), обрабатывая до 100 строк за вызов. С движком `database` Laravel тоже вычисляет embedding после `model.Create` и после обновления полей с тегами. Он сохраняет вектор в столбец `embedding` без повторной синхронизации. Чтобы вычислить embedding для уже существующих строк, выполните [`search:import`](#importing-and-flushing).

<a name="customizing-the-embedded-text"></a>
#### Выбор текста для генерации embedding

По умолчанию Laravel объединяет все непустые текстовые поля с тегами `text`, `prefix` или `fulltext`, разделяя их пустыми строками, и вычисляет embedding для полученного текста. Столбцы без тегов не используются для генерации embedding и никогда не отправляются в индекс.

Чтобы указать, из какого текста вычислять embedding, определите `SearchEmbeddingInput`. Например, можно использовать только заголовок, если тексты постов превышают лимит модели на число token. Laravel не может определить, какие поля читает `SearchEmbeddingInput`, поэтому при наличии этого метода синхронизация происходит при каждом обновлении, если вы также не определили [`SearchNeedsReindex`](#keeping-the-index-in-sync):

```go
func (p Post) SearchEmbeddingInput() string {
	return p.Title
}
```

Если текст для генерации embedding пуст, Laravel не вызывает генератор embedding и удаляет сохранённый embedding модели.

<a name="searching-by-meaning"></a>
### Поиск по смыслу

Вызовите `Semantic`, чтобы упорядочить посты по близости их сохранённых embedding к embedding поискового запроса. Самые близкие по смыслу посты появятся первыми. Laravel вычисляет embedding запроса при выполнении поиска, без прямого сопоставления с текстом поста. Поэтому запрос «pasta recipes» находит пост о карбонаре:

```go
posts, err := search.Query[models.Post]("pasta recipes").
	Semantic().
	Limit(10).
	Get(r)
```

Для оценки близости используется косинусное сходство. Значение 1 соответствует одинаковому смыслу, а для текстов, не связанных по смыслу, значения приближаются к 0. В движке `database` семантический поиск по умолчанию оставляет посты со сходством не ниже `0.4`. Meilisearch, Typesense и Turbopuffer упорядочивают все посты по сходству без собственного порога. Чтобы задать порог, вызовите `MinSimilarity`. Turbopuffer не поддерживает порог сходства, поэтому в нём `MinSimilarity` возвращает ошибку:

```go
posts, err := search.Query[models.Post](q).
	Semantic().
	MinSimilarity(0.5).
	Paginate(r, r.Page(15))
```

В Meilisearch метод `MinSimilarity` задаёт порог по оценке релевантности самого движка, а не по косинусному сходству. Пост, не связанный с запросом по смыслу, получает оценку около 0,5.

У каждой модели для генерации embedding своё распределение значений косинусного сходства. Чтобы подобрать `MinSimilarity` для своих данных, попробуйте несколько типичных запросов и поднимите порог до уровня, при котором нерелевантные результаты отсеиваются.

Фильтры, `With`, `Limit` и все завершающие методы работают так же, как при текстовом поиске. Порядок результатов определяется сходством, поэтому вызов `OrderBy`, `OrderByDesc`, `Latest` или `Oldest` в семантическом поиске возвращает ошибку с указанием конфликта. Семантический и гибридный поиск также возвращают ошибку, если текст запроса пуст. Когда поле поиска пустое, используйте текстовый поиск.

<a name="hybrid-search"></a>
### Гибридный поиск

Семантический поиск может пропустить пост с точным ключевым словом или кодом товара, а текстовый — посты, которые выражают ту же мысль другими словами. Метод `Hybrid` объединяет результаты обоих способов ранжирования. Первыми идут посты, которые получили высокую оценку и по тексту, и по смыслу:

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Paginate(r, r.Page(15))
```

По умолчанию текстовое и семантическое ранжирование имеют одинаковые веса (`1` и `1`). Чтобы одно влияло на результат сильнее, вызовите `Weights` и передайте сначала вес текстового поиска, затем вес семантического. Важна пропорция: при `1` и `2` сходство по смыслу влияет на результат вдвое сильнее совпадения по тексту. Это удобно, например, в справочном центре, где читатели редко используют те же термины, что и авторы:

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Weights(1, 2).
	Paginate(r, r.Page(15))
```

Метод `MinSimilarity` задаёт минимальное сходство для семантической части гибридного поиска. Пост, который не совпадает с запросом ни по словам, ни по смыслу, не появится в результатах.

Каждый движок объединяет два способа ранжирования по-своему, поэтому один и тот же запрос может вернуть посты в разном порядке.

<a name="letting-the-engine-embed"></a>
### Генерация embedding на стороне движка

Если вы не хотите обращаться к провайдеру embedding из приложения, Meilisearch, Typesense и Turbopuffer могут сами вычислять embedding для документов и поисковых запросов. Модели достаточно обычных тегов `search`. Определять метод `SearchEmbeddingDimensions` и регистрировать `SearchEmbedder` не нужно:

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

Задайте переменную окружения для генерации embedding в выбранном движке по одному из примеров ниже. После этого `Semantic()` и `Hybrid()` заработают автоматически.

<a name="typesense-embeddings"></a>
#### Typesense

Укажите в `TYPESENSE_EMBEDDING_MODEL` модель, которую поддерживает Typesense (например, встроенную `ts/all-MiniLM-L12-v2`), затем выполните `laravel search:index`. Команда добавит поле `embedding`, значение которого Typesense вычисляет по текстовым полям вашей модели:

```ini
TYPESENSE_EMBEDDING_MODEL=ts/all-MiniLM-L12-v2
```

<a name="turbopuffer-embeddings"></a>
#### Turbopuffer

Укажите в `TURBOPUFFER_EMBEDDING_MODEL` одну из [моделей Turbopuffer для генерации embedding](https://turbopuffer.com/docs/embedding), доступных в вашем регионе. Laravel объединяет текстовые поля каждого поста, разделяя их пустыми строками, и записывает результат в атрибут `embedding_input`. Turbopuffer вычисляет embedding по этому атрибуту:

```ini
TURBOPUFFER_EMBEDDING_MODEL=openai/text-embedding-3-small
```

Turbopuffer берёт плату за каждый token, обработанный при генерации embedding. Поэтому, чтобы вычислить embedding для существующих строк, выполните `laravel search:import` один раз, а не при каждом deploy. Если в пространстве имён остались документы, записанные до того, как вы задали `TURBOPUFFER_EMBEDDING_MODEL`, пересоздайте пространство имён командами `search:delete-index`, `search:index` и `search:import`.

<a name="meilisearch-embeddings"></a>
#### Meilisearch

Задайте в `MEILISEARCH_EMBEDDING_SOURCE` значение `huggingFace` для модели Hugging Face, которую Meilisearch запускает сам, или `openAi` для модели OpenAI. Имя модели укажите в `MEILISEARCH_EMBEDDING_MODEL`. Для модели OpenAI также нужно задать `MEILISEARCH_EMBEDDING_API_KEY`:

```ini
MEILISEARCH_EMBEDDING_SOURCE=huggingFace
MEILISEARCH_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
```

```ini
MEILISEARCH_EMBEDDING_SOURCE=openAi
MEILISEARCH_EMBEDDING_MODEL=text-embedding-3-small
MEILISEARCH_EMBEDDING_API_KEY=sk-your-key
```

Meilisearch хранит конфигурацию генератора embedding в настройках каждого индекса. Чтобы зарегистрировать генератор для поисковых индексов, выполните `laravel search:index`, даже если приложение новое и данных ещё нет. Для каждой модели Meilisearch соединяет текстовые поля с тегами через пустые строки и вычисляет embedding по первым 400 байтам полученного текста.

Если позже вы смените источник, модель или набор текстовых полей с тегами либо уберёте `MEILISEARCH_EMBEDDING_SOURCE`, снова выполните `laravel search:index`, чтобы обновить или удалить генератор embedding.

Если вы предпочитаете настроить генератор embedding вручную, например задать собственный `documentTemplate`, как показано в [руководстве Meilisearch по поиску с ИИ](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started), укажите его имя в `MEILISEARCH_EMBEDDER`. Тогда `search:index` не изменит его настройки:

```ini
MEILISEARCH_EMBEDDER=posts
```

<a name="keeping-the-index-in-sync"></a>
## Синхронизация индекса

Когда приложение вызывает `model.Create`, `model.Update`, `model.Save` или `model.Delete` для модели, доступной для поиска, Laravel синхронизирует строку после commit [транзакции базы данных](database.md#transactions), в которой прошла запись. При откате транзакции синхронизации не будет.

В Typesense и Turbopuffer изменения видны сразу после завершения записи в индекс. Meilisearch применяет изменения асинхронно в фоновом режиме, поэтому новый или обновлённый пост может появиться в результатах поиска с небольшой задержкой после завершения `model.Create` или `model.Update`.

При каждой синхронизации Laravel заново читает строку через [`SearchIndexed`](#choosing-which-rows-are-searchable). Если `SearchIndexed` по-прежнему возвращает строку, Laravel отправляет её поля с тегами в индекс. Иначе Laravel удаляет строку из индекса. Это происходит, например, если пост сняли с публикации или удалили.

Если у модели заданы только теги поиска, Laravel синхронизирует её при обновлении, только если изменилось поле с тегом. Поэтому вызов `model.Increment(r, &post, "views", 1)` при каждом просмотре страницы не запускает синхронизацию. Если у модели определён `SearchIndexed` или `SearchEmbeddingInput`, синхронизация выполняется при каждом обновлении: изменение любого столбца может повлиять на то, попадёт ли строка в индекс и какие данные она будет там содержать. Чтобы явно задать столбцы, при изменении которых нужна синхронизация, определите `SearchNeedsReindex`:

```go
func (Post) SearchNeedsReindex(e model.Updated[Post]) bool {
	for _, column := range []string{"title", "body", "published"} {
		if _, ok := e.Changed(column); ok {
			return true
		}
	}

	return false
}
```

Если во время синхронизации произошёл сбой поискового движка, например сервис недоступен, запись в базу данных всё равно считается успешной. Строка уже сохранена, а повтор запроса мог бы сохранить её дважды. Метод `model.Create` и другие операции записи модели возвращают `nil` как внутри, так и вне `db.Transaction`, а Laravel передаёт ошибку синхронизации механизму приложения, который сообщает об ошибках. Чтобы при кратковременных сбоях Laravel повторял попытки автоматически, включите [синхронизацию через queue](#queueing-syncs). Когда сервис снова заработает, вызовите `search.Sync` или выполните [`search:import`](#importing-and-flushing), чтобы отправить пропущенные строки. При прямом вызове `search.Sync` возвращает ошибки синхронизации вызывающему коду.

Движок `database` обращается к таблицам напрямую. Отдельного индекса для синхронизации у него нет. Синхронизируются только embedding моделей, у которых определён [`SearchEmbeddingDimensions`](#embedding-your-models).

<a name="queueing-syncs"></a>
### Синхронизация через queue

По умолчанию Laravel синхронизирует индекс во время обработки запроса, который записывает модель. В production задайте `SEARCH_QUEUE=true`, чтобы синхронизация выполнялась через [queue](queues.md) и медленный сервис поиска не задерживал веб-запросы:

```ini
SEARCH_QUEUE=true
```

Job синхронизации содержит ключ модели. Когда worker выполняет этот job, он перечитывает строку, чтобы в индекс попала последняя сохранённая версия. Если редактор автоматически сохраняет пост несколько раз за несколько секунд, Laravel [объединяет запросы на синхронизацию](queues.md#debounced-jobs) одной строки, откладывая запуск на 5 секунд, но не более чем на 1 минуту. Если сервис поиска временно недоступен, job синхронизации повторяет попытку до 10 раз с backoff в 1, 5 и 30 секунд, а затем попадает в таблицу job, завершившихся ошибкой. В тексте ошибки указаны модель и ключи (`search: syncing models.Post 42: ...`).

При синхронизации одной строки Laravel также ставит на эту строку блокировку в хранилище [cache](cache.md) по умолчанию. Так более ранняя и медленная синхронизация не перезапишет результат более поздней. Если строка уже заблокирована, job синхронизации возвращается в queue и повторяет попытку через секунду. Она засчитывается как одна из 10 попыток. Поскольку данные для объединения запросов и блокировки строк хранятся в cache, в production используйте общее хранилище cache, например `database` или `redis`.

Чтобы изменить задержку и максимальное время ожидания при объединении запросов, задайте `cfg.Search.DebounceFor` и `cfg.Search.MaxWait` в [callback `Configure`](configuration.md#changing-laravels-configuration) у `laravel.Options` в файле `bootstrap/app.go`:

```go
// bootstrap/app.go
return laravel.Options{
	Configure: func(cfg *config.Config, env *config.Env) {
		cfg.Search.DebounceFor = 10 * time.Second
		cfg.Search.MaxWait = 2 * time.Minute
	},
	// ...
}
```

<a name="writes-that-skip-model-events"></a>
### Запись без событий модели

При массовых операциях через запросы, например `db.Table("posts").Update` или `Insert`, [события модели](models.md#events) не отправляются, поэтому Laravel не синхронизирует изменения автоматически. После массовой записи передайте модель, slice моделей или запрос к модели в `search.Sync`:

```go
_, err := db.Table("posts").
	WhereEq("user_id", user.ID).
	Update(r, db.Values{"published": false})
if err != nil {
	return web.Fail(err)
}

err = search.Sync(r, model.Query[models.Post]().WhereEq("user_id", user.ID))
```

Метод `search.Sync` извлекает первичные ключи из переданной модели, slice или запроса и повторно читает строки из базы данных через [`SearchIndexed`](#choosing-which-rows-are-searchable) порциями по 500 строк. В индексе он добавляет или обновляет строки, которые всё ещё удовлетворяют условиям, и удаляет ключи отсутствующих строк и строк, которые больше не удовлетворяют условиям `SearchIndexed`. При `SEARCH_QUEUE=true` он отправляет в queue по одному job на каждые 500 строк, без объединения повторных запросов на синхронизацию.

Запрос находит только строки, которые ещё существуют. После массового удаления запрос, переданный в `search.Sync`, уже не найдёт удалённые посты и не сможет убрать их из индекса. Считайте их ключи до удаления, а затем передайте в `search.Sync` посты, у которых заполнены только эти ключи. При запуске синхронизации Laravel заново читает строки и убирает из индекса ключи тех строк, которых больше нет:

```go
posts := model.Query[models.Post]().WhereEq("user_id", user.ID)

ids, err := posts.Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

if _, err := posts.Delete(r); err != nil {
	return web.Fail(err)
}

deleted := make([]models.Post, len(ids))
for i, id := range ids {
	deleted[i] = models.Post{ID: id}
}

err = search.Sync(r, deleted)
```

<a name="pausing-syncing"></a>
### Приостановка синхронизации

Если нужно записать много строк без синхронизации каждой по отдельности, например в seeder, который затем импортирует всю таблицу, передайте контекст, обёрнутый через `search.Muted`:

```go
muted := search.Muted(ctx)

for _, post := range posts {
	if err := model.Create(muted, &post); err != nil {
		return err
	}
}
```

Функция `search.Muted` возвращает производный контекст, оставляя исходный `ctx` как есть. Последующие операции записи с `ctx` синхронизируются как обычно. Остальные listener событий модели продолжают получать события записи, а явный вызов `search.Sync` синхронизирует строки даже с контекстом, в котором синхронизация отключена. Чтобы пропустить все listener событий, включая синхронизацию, используйте `event.Muted`.

<a name="importing-and-flushing"></a>
### Импорт и очистка

При подключении поиска к существующей модели или изменении её тегов выполните `search:import` с именем модели (`Post` или `models.Post`). Команда обрабатывает все строки, которые возвращает `SearchIndexed`, порциями по 500 строк. Она добавляет новые документы в индекс и обновляет существующие на месте. При `SEARCH_QUEUE=true` Laravel вместо этого отправляет в queue один job на каждые 500 строк. Передайте `--fresh`, чтобы сначала очистить индекс, например чтобы удалить устаревшие документы, которые больше не удовлетворяют условиям `SearchIndexed`:

```shell
laravel search:import Post
laravel search:import Post --fresh
```

Чтобы удалить все документы из индекса модели без повторного импорта, выполните `search:flush`:

```shell
laravel search:flush Post
```

Если у модели определён [`SearchEmbeddingDimensions`](#embedding-your-models), команда `search:import` также заново вычисляет embedding для каждой строки. Это работает и в движке `database`, где команда заполняет столбец `embedding`. Запускайте её после смены модели для генерации embedding или изменения текста, из которого вычисляется embedding. Laravel обращается к провайдеру embedding порциями по 100 строк, поэтому импорт большой таблицы может занять некоторое время.

<a name="custom-engines"></a>
## Собственные движки

Чтобы воспользоваться сервисом поиска, который Laravel не поддерживает из коробки, например Algolia, реализуйте интерфейс `search.Engine`. Движок хранит документы и возвращает в ответ на поисковые запросы ключи совпадений. Laravel преобразует каждый запрос в `search.Request`, проверяет фильтры и сортировку по тегам и сам загружает модели по ключам, которые вернул движок. Модели и запросы к базе данных движку не передаются:

```go
type Engine interface {
	Upsert(
		ctx context.Context,
		index *search.Index,
		documents []search.Document,
	) error
	Delete(ctx context.Context, index *search.Index, keys []any) error
	Search(
		ctx context.Context,
		index *search.Index,
		request search.Request,
	) (search.Hits, error)
	Flush(ctx context.Context, index *search.Index) error
	SyncIndex(ctx context.Context, index *search.Index) error
	DeleteIndex(ctx context.Context, name string) (bool, error)
}
```

Тип `search.Index` описывает поля модели с тегами, чтобы движок мог сформировать по ним свои настройки. Метод `SyncIndex` создаёт индекс, если его ещё нет, и передаёт эти настройки. Команда `search:index` вызывает его для каждой модели, доступной для поиска. Зарегистрируйте движок по имени в опции `Register` в файле `bootstrap/app.go`, затем выберите его с помощью `SEARCH_ENGINE=algolia`:

```go
// bootstrap/app.go
return laravel.Options{
	// ...

	Register: func(app *laravel.Registrar) error {
		app.SearchEngine("algolia", algolia.New())

		return nil
	},
}
```

[Пакет](packages.md#what-a-package-can-add) регистрирует поисковый движок так же: в своём методе `Register` через `app.SearchEngine`. Движок, зарегистрированный в `bootstrap/app.go`, переопределяет одноимённый движок из пакета.

<a name="testing"></a>
## Тестирование

Для тестов рекомендуется движок `database`. Он выполняет поиск в тестовой базе данных, поэтому тест может создавать посты и искать их без отдельного сервиса поиска. В новых приложениях переменной `SEARCH_ENGINE` задают значение `database` в `tests/tests.go`:

```go
// tests/tests.go
laraveltest.Env(map[string]string{
	// ...
	"SEARCH_ENGINE": "database",
	// ...
}),
```

В этом примере тест создаёт два поста и ищет опубликованный:

```go
// tests/feature/search_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestSearchesFindOnlyPublishedPosts(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Carbonara at home", true
	})
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Draft about carbonara", false
	})

	posts, err := search.Query[models.Post]("carbonara").
		WhereEq("published", true).
		Get(client.Context())
	if err != nil || len(posts) != 1 || posts[0].Title != "Carbonara at home" {
		t.Errorf("found %v, %v, want only the published post", posts, err)
	}
}
```

Если большинству тестов поиск не нужен, можно задать для `SEARCH_ENGINE` значение `discard` в `tests/tests.go`. Движок `discard` ничего не хранит и ничего не находит, а Laravel не вычисляет для него embedding. Поэтому при создании модели, у которой определён [`SearchEmbeddingDimensions`](#embedding-your-models), генератор embedding не вызывается. Тест, которому нужен поиск, может снова выбрать движок `database` через `laraveltest.Env(map[string]string{"SEARCH_ENGINE": "database"})`.

<a name="testing-against-a-dedicated-engine"></a>
#### Тестирование с отдельным движком

Особенности движка, например поиск с учётом опечаток в Typesense, проявляются только при работе с реальным сервисом (см. [«Особенности движков»](#engine-specific-behavior)). Храните такие тесты в файле с тегом сборки, например `integration`. Переопределите `SEARCH_ENGINE` через `laraveltest.Env` и задайте отдельный `SEARCH_PREFIX` (`test_blog_`), чтобы очистка или удаление тестового индекса не затрагивали индексы окружения разработки:

```go
//go:build integration

// tests/feature/search_integration_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTypesenseToleratesTypos(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"SEARCH_ENGINE": "typesense",
		"SEARCH_PREFIX": "test_blog_",
	}))

	client.Command("search:flush Post").AssertSuccessful()
	client.Command("search:index Post").AssertSuccessful()

	// Defer deletion so it runs before the test context ends...
	defer client.Command("search:delete-index Post")

	client.Create(factories.Post, func(p *models.Post) {
		p.Title = "Carbonara at home"
	})

	posts, err := search.Query[models.Post]("carbonra").Get(client.Context())
	if err != nil || len(posts) != 1 {
		t.Errorf("found %v, %v, want the carbonara post", posts, err)
	}
}
```

Запускайте тесты с тегом `integration`, передавая опцию `-tags`. Обычная команда `go test ./...` пропускает файлы с тегом сборки, поэтому для повседневных прогонов тестов сервис поиска не нужен:

```shell
go test -tags integration ./...
```

Семантический поиск вызывает ваш `SearchEmbedder`, чтобы вычислить embedding запроса читателя. Поэтому тесты семантического поиска тоже добавьте в группу интеграционных.

> [!NOTE]
> В MySQL и MariaDB полнотекстовый поиск не видит строки, записанные в транзакции до её commit. В тестах с обновлением базы данных commit не выполняется. Чтобы проверить поиск с тегом `fulltext` в MySQL или MariaDB, добавьте строки через seeder с помощью [`laraveltest.SeedOnce`](testing.md#seeding-the-database). Для записанных таким способом строк выполняется commit.
