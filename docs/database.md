# База данных

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Драйверы](#drivers)
    - [SQLite](#sqlite)
    - [Настройка дополнительных соединений](#defining-more-connections)
    - [Точность времени](#time-precision)
    - [Опции драйвера](#driver-options)
    - [Пароли с коротким сроком действия](#short-lived-passwords)
- [Выполнение запросов](#running-queries)
    - [Выполнение запроса на выборку](#running-a-select-query)
    - [Выполнение операторов вставки, обновления и удаления](#running-insert-update-and-delete-statements)
    - [Привязка значений](#binding-values)
    - [Сопоставление строк со структурами](#mapping-rows-to-structs)
    - [Получение ID вставленных строк](#returning-inserted-ids)
    - [Столбцы JSON и собственные типы](#json-columns-and-types-of-your-own)
    - [Перечисления, UUID и IP-адреса](#enums-uuids-and-ip-addresses)
    - [Даты, время и десятичные числа](#dates-times-and-decimals)
    - [Потоковое чтение результатов](#streaming-results)
    - [Обработка ошибок](#handling-errors)
- [Транзакции](#transactions)
    - [Обработка взаимных блокировок](#handling-deadlocks)
    - [Работа после commit](#after-commit-work)
    - [Отслеживание результата транзакции](#observing-a-transaction)
    - [Ручное управление транзакцией](#managing-a-transaction-yourself)
    - [Одновременная работа внутри транзакции](#concurrent-work-in-a-transaction)
- [Работа с несколькими базами данных](#using-more-than-one-database)
    - [Открытие баз данных во время выполнения](#opening-databases-at-runtime)
- [Соединения для чтения и записи](#read-and-write-connections)
    - [Как избежать чтения устаревших данных в следующих запросах](#preventing-stale-reads-across-requests)
- [Запись запросов в log](#logging-queries)
- [Listener для запросов](#listening-for-queries)
- [Прямая работа с database/sql](#using-databasesql-directly)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Почти каждое современное веб-приложение работает с базой данных. Laravel использует пакет Go `database/sql` и официально поддерживает PostgreSQL, MySQL, MariaDB и SQLite. Можно писать SQL напрямую, составлять запросы цепочками методов [конструктора запросов](queries.md) или работать с [моделями](models.md). Во всех трёх случаях Laravel находит базу данных по переданному контексту. Если контекст связан с транзакцией, запросы выполняются в ней.

Большинство запросов приложения проходит через модели и конструктор запросов. Из этого руководства вы узнаете, как настроить соединения с базами данных, работать с транзакциями и репликами для чтения и писать SQL напрямую, когда так запрос понятнее. О том, как создавать и изменять таблицы, читайте в разделе о [миграциях](migrations.md).

<a name="configuration"></a>
## Конфигурация

Laravel читает настройки базы данных из файла `.env`. Укажите строку подключения в `DATABASE_URL`. В новых приложениях эта переменная указывает на PostgreSQL.

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

Laravel выбирает драйвер по схеме URL (`postgres://`, `mysql://`, `mariadb://` или `sqlite:`). MySQL и MariaDB используют один драйвер, но их диалекты SQL местами различаются. Для сервера MariaDB укажите схему `mariadb://`, чтобы конструктор запросов генерировал SQL, который принимает MariaDB.

<a name="drivers"></a>
### Драйверы

Каждый драйвер базы данных находится в отдельном пакете, поэтому при компиляции программы в неё попадают только нужные драйверы. Перечислите их в поле `Drivers` опций приложения в `bootstrap/app.go`. В новых приложениях там указан драйвер PostgreSQL.

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/db"
	"go.laravel.com/db/postgres"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Drivers: []db.Driver{postgres.Driver},
	}
}
```

| Пакет | Драйвер | Базы данных |
| --- | --- | --- |
| `db/postgres` | `postgres.Driver` | PostgreSQL |
| `db/mysql` | `mysql.Driver` | MySQL и MariaDB |
| `db/sqlite` | `sqlite.Driver` | SQLite |

Если ни один драйвер из списка не поддерживает схему `DATABASE_URL`, приложение остановится при запуске. В сообщении об ошибке будет указано, какой драйвер добавить.

<a name="sqlite"></a>
### SQLite

SQLite хранит всю базу данных в одном файле и не требует отдельного сервера. Это удобно для локальной разработки и небольших приложений. Драйвер написан на Go, поэтому компилятор C ему не нужен. Чтобы перейти с PostgreSQL на SQLite, перечислите `sqlite.Driver` вместо `postgres.Driver` в `bootstrap/app.go` и укажите файл в `DATABASE_URL`.

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

Путь отсчитывается от [базового пути](configuration.md#the-base-path) приложения. В URL вида `sqlite:///var/data/app.sqlite` указан абсолютный путь. Laravel создаёт файл при первом обращении, если его каталог уже существует. Он также включает проверку ограничений внешних ключей, чтобы SQLite проверяла их так же, как другие базы данных.

<a name="defining-more-connections"></a>
### Настройка дополнительных соединений

Если приложение работает с несколькими базами данных, например с отдельной базой для отчётов, добавьте именованные соединения в `cfg.Database.Connections`. Сделайте это в [функции `configure`](configuration.md#changing-laravels-configuration) из опций приложения. Laravel вызывает эту функцию для приложения и его тестов. URL каждого соединения считайте из выбранной вами переменной.

```go
// bootstrap/app.go
package bootstrap

import "go.laravel.com/config"

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {
			URL:            env.String("REPORTING_DATABASE_URL"),
			MaxConnections: 20,
		},
	}
}
```

Именованное соединение использует драйверы из `Options.Drivers`. Укажите драйвер для каждой схемы URL. Если URL соединения пуст, например когда переменная не задана на вашем компьютере, любой запрос через это соединение завершится ошибкой, в которой указана причина.

Когда в приложении есть именованные соединения, с помощью `DB_CONNECTION` можно использовать одно из них по умолчанию вместо базы из `DATABASE_URL`. Так можно переключаться между локальным файлом SQLite и PostgreSQL.

```ini
DB_CONNECTION=sqlite
```

По умолчанию в пуле каждого соединения может быть до 10 открытых подключений. При большом числе одновременных запросов размер пула для соединения по умолчанию можно увеличить через `DB_MAX_CONNECTIONS`. Следите, чтобы общее число подключений от всех экземпляров приложения оставалось ниже лимита сервера базы данных.

```ini
DB_MAX_CONNECTIONS=25
```

Для именованного соединения задайте поле `MaxConnections` в `config.Connection`, как в примере с `reporting` выше. Laravel откладывает открытие подключения до первого запроса, поэтому недоступная база данных не мешает запуску приложения.

Если каждое новое подключение в пуле требует настроек сессии, например `search_path` для PostgreSQL или `PRAGMA` для SQLite, перечислите эти операторы в `cfg.Database.Init` для соединения по умолчанию или в поле `Init` структуры `config.Connection` для именованного соединения.

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Init = []string{"set search_path to app, public"}
}
```

Если вы подключаетесь через пулер в режиме транзакций (например, PgBouncer, Neon или Laravel Cloud Serverless Postgres), не задавайте настройки сессии через `Init`: одни и те же подключения из пула используются в разных транзакциях. Задайте настройку на уровне роли базы данных (`alter role app set search_path to app, public`) или подключитесь по прямому URL.

Как выполнить запрос через именованное соединение, описано в разделе [Работа с несколькими базами данных](#using-more-than-one-database).

> [!NOTE]
> Тесты игнорируют `DB_CONNECTION`, потому что [`RefreshDatabase`](#testing) берёт основу для имени тестовой базы из `DATABASE_URL`. Чтобы выполнить тесты на другой базе, задайте `DATABASE_URL` на время запуска, например `DATABASE_URL=mysql://root@127.0.0.1/laravel go test ./...`.

<a name="time-precision"></a>
### Точность времени

По умолчанию каждое соединение с базой данных хранит время с точностью до микросекунды (6 знаков после запятой в секундах). Это максимальная точность PostgreSQL и MySQL. Перед записью `time.Time` Laravel усекает значение до точности соединения, а не даёт базе данных его округлить. Столбцы для времени, созданные [конструктором схемы](schema.md#column-types), по умолчанию используют ту же точность. Если записать строку с отметкой времени `date.Now(ctx)`, эта отметка никогда не округлится в сторону будущего. Запрос записей до текущего момента всегда найдёт эту строку.

Чтобы хранить время в целых секундах или задать точность от `0` до `6` знаков после запятой, укажите `DB_TIME_PRECISION` в файле `.env`.

```ini
DB_TIME_PRECISION=0
```

Для именованных соединений задайте поле `TimePrecision` структуры `config.Connection` в функции `configure`. Допустимые значения — от `time.Microsecond` до `time.Second`.

```go
cfg.Database.Connections = map[string]config.Connection{
	"legacy": {
		URL:           env.String("LEGACY_DATABASE_URL"),
		TimePrecision: time.Second,
	},
}
```

Если вы задаёте точность столбца через `.Precision(n)` в миграции, она должна быть не ниже точности соединения. При меньшей точности столбца база данных округлит входящие значения, а не усечёт их. При большей точности в столбец всё равно попадут только значения, усечённые до точности соединения.

> [!NOTE]
> Если вы меняете `DB_TIME_PRECISION` в приложении, где миграции уже выполнялись, создайте новую миграцию и обновите существующие столбцы времени через `.Precision(n).Change()`.

<a name="driver-options"></a>
### Опции драйвера

Хост базы данных может требовать TLS. Вам также может понадобиться тайм-аут соединения короче заданного по умолчанию. Такие настройки задавайте в строке запроса URL, используя имена параметров, которые читает драйвер.

```ini
# PostgreSQL
DATABASE_URL=postgres://app:secret@db.internal/app?sslmode=require

# MySQL and MariaDB
DATABASE_URL=mysql://app:secret@db.internal/app?tls=true
```

PostgreSQL принимает те же параметры, что и утилита `psql`, например `sslmode` и `connect_timeout`. MySQL и MariaDB принимают [опции драйвера MySQL для Go](https://github.com/go-sql-driver/mysql#parameters), в том числе `tls` и `timeout`. Если пароль содержит символы вроде `@`, `/` или `:`, используйте в URL процентное кодирование. Например, `p@ss` станет `p%40ss`.

<a name="short-lived-passwords"></a>
### Пароли с коротким сроком действия

В некоторых базах данных для входа используют пароль с ограниченным сроком действия. Это может быть [token аутентификации IAM](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) для Amazon RDS или Aurora, который действует 15 минут, или пароль, который меняет менеджер секретов. Вместо пароля в `DATABASE_URL` задайте callback `Password` в `cfg.Database` или в настройках именованного соединения `config.Connection` в функции `configure`. Пул вызывает этот callback при открытии каждого нового физического соединения и передаёт ему контекст вызывающего кода, а также хост, порт и имя пользователя для входа в базу данных.

```go
// bootstrap/app.go
package bootstrap

import (
	"context"

	"go.laravel.com/config"
)

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Password = func(
		ctx context.Context,
		req config.PasswordRequest,
	) (string, error) {
		// Retrieve the password from AWS RDS IAM auth, a secrets manager, etc...
		return fetchPassword(ctx, req.Host, req.Port, req.Username)
	}
}
```

Callback выполняется только при открытии соединения. Поэтому открытое соединение продолжает работать и после истечения срока действия пароля. Callback получает контекст вызывающего кода, поэтому отмена контекста или наступление крайнего срока прерывает получение пароля, если оно зависло. Если callback возвращает ошибку, запрос завершается с ошибкой `db.ErrPassword`, которая оборачивает исходную ошибку. У каждого хоста для записи и каждой реплики для чтения свой `config.PasswordRequest`, поэтому token, подписанный для одного хоста, не используется для другого. При выгрузке и загрузке схемы пароль из callback также передаётся в `pg_dump`, `psql`, `mysqldump` и `mysql`. Соединения с SQLite не используют пароль для входа и отклоняют callback `Password`.

Для аутентификации IAM в RDS и Aurora подписывайте token внутри callback (например, с помощью `auth.BuildAuthToken` из AWS SDK), оставьте `DATABASE_URL` без пароля и сделайте TLS обязательным.

```ini
DATABASE_URL=postgres://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?sslmode=verify-full&sslrootcert=/etc/ssl/rds-global-bundle.pem
```

Для аутентификации IAM в MySQL или Aurora MySQL добавьте `allowCleartextPasswords=true` и обязательно настройте TLS (например, с помощью `tls=true` или зарегистрированной конфигурации TLS с набором сертификатов центров сертификации RDS).

```ini
DATABASE_URL=mysql://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?tls=true&allowCleartextPasswords=true
```

<a name="running-queries"></a>
## Выполнение запросов

Настроив соединение, вы можете выполнять запросы через `db.Select`, `db.SelectOne` и `db.Exec`. Пишите SQL как обычно и ставьте `?` там, где должно быть значение. Laravel привязывает каждое значение как параметр запроса, поэтому через значение нельзя внедрить SQL. Этот обработчик ищет пользователя по ID из URL и отвечает кодом `404`, если такого пользователя нет.

```go
// handlers/users/users.go
package users

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	type userSummary struct {
		ID   int64  `json:"id"`
		Name string `json:"name"`
	}
	user, err := db.SelectOne[userSummary](r, "select id, name from users where id = ?", id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

Подстановочный знак `?` работает во всех базах данных. Для PostgreSQL Laravel нумерует подстановочные знаки как `$1`, `$2` и так далее ещё до отправки запроса. В таком виде они появляются в сообщениях об ошибках и в log.

Первый аргумент — `context.Context`, в котором доступно приложение. Через него `db` находит базу данных. В обработчике передайте HTTP-запрос, чтобы запрос к базе данных остановился, когда [завершится HTTP-запрос](context.md#when-a-request-ends). Код, который вызывают обработчики, принимает `context.Context` и выполняет с ним свои запросы к базе данных.

```go
// orders/orders.go
package orders

import (
	"context"

	"go.laravel.com/db"
)

func Ship(ctx context.Context, id int64) error {
	_, err := db.Exec(ctx, "update orders set status = 'shipped' where id = ?", id)

	return err
}
```

Обработчик вызывает `orders.Ship(r, id)`. Консольные команды, job в queue, listener и тесты тоже получают контекст, в котором доступно приложение, и могут вызвать `orders.Ship`. Если вызов происходит внутри [транзакции](#transactions), запросы функции выполняются в той же транзакции.

<a name="running-a-select-query"></a>
### Выполнение запроса на выборку

Чтобы прочитать строки, укажите тип строки в квадратных скобках после `db.Select`. Функция вернёт slice со всеми строками. `db.SelectOne` возвращает только первую строку. Каждая строка считывается в структуру с сопоставлением полей по именам столбцов, как описано в разделе [Сопоставление строк со структурами](#mapping-rows-to-structs).

```go
// users/users.go
package users

import (
	"context"

	"go.laravel.com/db"

	"app/models"
)

func Verified(ctx context.Context) ([]models.User, error) {
	return db.Select[models.User](ctx, "select * from users where email_verified_at is not null")
}
```

Если запрос выбирает один столбец, например адрес электронной почты каждого пользователя или число пользователей, каждая строка считывается как отдельное значение.

```go
emails, err := db.Select[string](ctx, "select email from users where name like ?", "T%")

count, err := db.SelectOne[int64](ctx, "select count(*) from users")
```

Если подходящих строк нет, `Select` возвращает пустой slice, а `SelectOne` — ошибку `*db.NotFoundError`, которой соответствует ответ с кодом `404`. Подробнее об этом в разделе [Обработка ошибок](#handling-errors). (Если нужно записать результат по уже имеющемуся указателю, например в helper, которые используют рефлексию, передайте этот указатель в `db.SelectInto` или `db.SelectOneInto`.)

Чтобы вызвать хранимую процедуру MySQL или MariaDB, которая возвращает несколько наборов результатов (например, данные клиента, а затем его заказы), используйте `db.SelectSets`. Функция считывает каждый набор результатов в slice на той же позиции в переданном списке.

```go
var users []models.User
var orders []models.Order

err := db.SelectSets(ctx, []any{&users, &orders}, "call customer_summary(?)", 42)
```

<a name="running-insert-update-and-delete-statements"></a>
### Выполнение операторов вставки, обновления и удаления

Используйте `Exec` для выполнения операторов, которые изменяют строки. Функция возвращает `sql.Result`. Его метод `RowsAffected` возвращает число строк, которые изменил оператор.

```go
_, err := db.Exec(ctx, "insert into users (name, email) values (?, ?)", "Taylor", "taylor@example.com")
if err != nil {
	return err
}

result, err := db.Exec(ctx, "update users set votes = 100 where name = ?", "Taylor")
if err != nil {
	return err
}

updated, err := result.RowsAffected()
```

Операторы, которые ничего не возвращают, например `drop table`, тоже выполняйте через `Exec`. Как получить ID новой строки, описано в разделе [Получение ID вставленных строк](#returning-inserted-ids).

Чтобы выполнить несколько операторов, разделённых точкой с запятой, без подготовки операторов и привязки значений, используйте `db.Unprepared`.

```go
_, err := db.Unprepared(ctx, `
	create table audit_logs (id integer primary key, message text);
	create index audit_logs_message_index on audit_logs (message);
`)
```

> [!WARNING]
> Никогда не подставляйте пользовательские данные в SQL для `db.Unprepared`. Эта функция отправляет SQL напрямую, без привязки параметров.

<a name="binding-values"></a>
### Привязка значений

Каждому `?` соответствует одно значение в порядке передачи аргументов. Можно передать строку, число, `bool`, `time.Time`, `[]byte` или указатель на значение одного из этих типов. Если указатель равен `nil`, вместо него привязывается `NULL`.

```go
var nickname *string // nil, so the column becomes NULL

_, err := db.Exec(ctx, "update users set nickname = ? where id = ?", nickname, 42)
```

Для сравнения со списком, например при поиске пользователей с любой из нескольких ролей, оберните slice в `db.In`. На месте `?` функция привяжет по одному значению на элемент.

```go
roles := []string{"admin", "editor"}

users, err := db.Select[models.User](ctx, "select * from users where role in (?)", db.In(roles))
```

Если slice пуст, Laravel вернёт ошибку до выполнения запроса, поскольку `in ()` недопустимо в SQL. Если список получен из входных данных, заранее проверьте, что он не пуст. Без `db.In` весь slice привязывается как одно значение, а большинство драйверов такие значения не принимает.

<a name="inserting-many-rows"></a>
#### Вставка нескольких строк

Чтобы вставить содержимое slice одним оператором, например при импорте списка пользователей, передайте его через `db.Rows` после `values`. `db.Rows` формирует по одной строке в круглых скобках на каждый элемент, располагая столбцы в указанном порядке. Элементом может быть структура, поля которой сопоставляются со столбцами, как описано в разделе [Сопоставление строк со структурами](#mapping-rows-to-structs), или `db.Values`.

```go
type NewUser struct {
	Name  string
	Email string
}

users := []NewUser{
	{Name: "Taylor", Email: "taylor@example.com"},
	{Name: "Jess", Email: "jess@example.com"},
}

result, err := db.Exec(ctx, "insert into users (name, email) values ?", db.Rows(users, "name", "email"))
```

Подстановочный знак для `db.Rows` (`?`) ставьте сразу после `values`, без круглых скобок. Каждый столбец каждой строки занимает один параметр. PostgreSQL и MySQL допускают 65 535 параметров в одном запросе, SQLite — 32 766. Если slice превышает этот лимит, вставляйте его по частям.

<a name="mapping-rows-to-structs"></a>
### Сопоставление строк со структурами

В большинстве запросов строки считываются в ваши структуры. Laravel сопоставляет поле со столбцом, преобразуя имя поля в snake case. Например, `CreatedAt` читает `created_at`, а `UserID` — `user_id`. В теге `db` можно указать другое имя столбца, а тег `db:"-"` исключает поле. Для столбца, допускающего `NULL`, объявите поле-указатель. Указатель будет равен `nil`, если в столбце `NULL`.

```go
type Subscriber struct {
	ID          int64      `json:"id"`
	Email       string     `json:"email" db:"email_address"`
	Nickname    *string    `json:"nickname"`
	GitHubLogin string     `json:"github_login" db:"github_login"`
	ConfirmedAt *time.Time `json:"confirmed_at"`
	Unread      int        `json:"unread" db:"-"`
}

subscribers, err := db.Select[Subscriber](ctx, "select * from subscribers order by id")
```

Обращайте внимание на имена, в которых в Go встречаются заглавные буквы внутри слова. Например, поле `GitHubLogin` читает `git_hub_login`, если в теге не указано `github_login`. Теги `db` и `json` независимы. Если вы возвращаете структуру в формате JSON, ей нужны оба тега.

Лишние столбцы при сопоставлении игнорируются. Попытка считать `NULL` в поле, которое не является указателем, приводит к ошибке. Если [модель](models.md) или [конструктор запросов](queries.md) читает все столбцы, поле без соответствующего столбца тоже вызовет ошибку. Например, при неверном теге можно получить `db: subscribers has no column git_hub_login for Subscriber.GitHubLogin`. Если полю не соответствует никакой столбец, укажите тег `db:"-"`, как в примере с полем `Unread`.

Когда в нескольких таблицах есть одни и те же столбцы, например `created_at` и `updated_at`, можно вынести их поля в отдельную структуру и встроить её. Поля встроенной структуры сопоставляются со столбцами так, словно они объявлены во внешней структуре.

```go
type Timestamps struct {
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
	Timestamps
}
```

<a name="returning-inserted-ids"></a>
### Получение ID вставленных строк

После вставки часто нужен ID новой строки, чтобы перенаправить пользователя на страницу этой записи. Метод [`InsertGetID`](queries.md#inserts) конструктора запросов возвращает ID на любой базе данных. Если вы пишете SQL напрямую для PostgreSQL, SQLite или MariaDB, добавьте предложение `returning` и прочитайте ID через `SelectOne`.

```go
id, err := db.SelectOne[int64](ctx, "insert into users (name) values (?) returning id", "Taylor")
```

MySQL не поддерживает `returning`. Выполните вставку через `Exec`. У полученного `sql.Result` вызовите метод `LastInsertId`, чтобы прочитать ID, который присвоил автоинкремент. Этот метод работает в MySQL, MariaDB и SQLite.

```go
result, err := db.Exec(ctx, "insert into users (name) values (?)", "Taylor")
if err != nil {
	return err
}

id, err := result.LastInsertId()
```

Чтобы получить строки целиком после вставки, обновления или удаления, включая значения по умолчанию и ключи, которые подставила база данных, используйте методы конструктора запросов `InsertReturning`, `UpdateReturning` и `DeleteReturning`. Все три доступны в PostgreSQL и SQLite. В MariaDB можно получить строки после вставки и удаления.

<a name="json-columns-and-types-of-your-own"></a>
### Столбцы JSON и собственные типы

У некоторых данных есть структура, но нет отдельных столбцов, например у настроек уведомлений пользователя. Храните такие данные в столбце `json`, а соответствующее поле объявите как `db.JSON` с типом Go, который описывает эти данные.

```go
import "go.laravel.com/db"

type Preferences struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

type User struct {
	ID          int64                 `json:"id"`
	Roles       db.JSON[[]string]     `json:"roles"`
	Preferences *db.JSON[Preferences] `json:"preferences"`
}
```

Тип `db.JSON` хранит значение в поле `V`, как и `sql.Null` из стандартной библиотеки. Оберните значения с помощью `db.NewJSON` и привязывайте их в запросах так же, как строки или числа. Когда строка считана, значение доступно в `V`.

```go
preferences := db.NewJSON(Preferences{Theme: "dark", Notifications: true})

_, err := db.Exec(ctx, "update users set preferences = ? where id = ?", preferences, 42)

user, err := db.SelectOne[User](ctx, "select id, roles, preferences from users where id = ?", 42)

theme := user.Preferences.V.Theme
```

Для столбца, допускающего NULL, объявите поле-указатель (`*db.JSON[Preferences]`). Он будет равен `nil`, если в столбце `NULL`. Когда вы возвращаете данные пользователя в формате JSON, поле `db.JSON` кодируется как само хранимое значение (`"roles": ["admin", "billing"]`), без объекта с ключом `V`. Как фильтровать по ключу внутри документа, например найти всех пользователей с тёмной темой, описано в разделе конструктора запросов о [столбцах JSON](queries.md#json-columns).

Если нужно своё преобразование, например для фирменного цвета, который хранится как строка вида `#ff2d20`, добавьте своему типу метод `Value`, который возвращает значение для записи, и метод `Scan`, который считывает значение из столбца. Эти методы определены в интерфейсах `driver.Valuer` и `sql.Scanner` стандартной библиотеки.

```go
import (
	"database/sql/driver"
	"fmt"
)

type Color struct {
	R, G, B uint8
}

func (c Color) Value() (driver.Value, error) {
	return fmt.Sprintf("#%02x%02x%02x", c.R, c.G, c.B), nil
}

func (c *Color) Scan(src any) error {
	var text string
	switch src := src.(type) {
	case string:
		text = src
	case []byte:
		text = string(src)
	default:
		return fmt.Errorf("color: can't scan a %T", src)
	}

	_, err := fmt.Sscanf(text, "#%02x%02x%02x", &c.R, &c.G, &c.B)

	return err
}
```

Метод `Scan` принимает и строку, и байты, поскольку одни драйверы возвращают текстовый столбец как строку, а другие — как байты.

<a name="enums-uuids-and-ip-addresses"></a>
### Перечисления, UUID и IP-адреса

Чтобы хранить одно из нескольких фиксированных значений, например статус поста, объявите строковый тип с константой для каждого значения. Значение такого типа привязывается к запросу и считывается из результата как обычная строка, поэтому собственные методы ему не нужны.

```go
type Status string

const (
	Draft     Status = "draft"
	Published Status = "published"
)

_, err := db.Exec(ctx, "update posts set status = ? where id = ?", Published, 42)
```

Для UUID используйте `uuid.UUID` из стандартной библиотеки, для IP-адресов — `netip.Addr`. В любой базе данных Laravel записывает такие значения в виде текста (`203.0.113.7`), а при чтении преобразует текст обратно в значение нужного типа. Для хранения этого текста используйте [столбцы `UUID` и `IPAddress`](schema.md#column-types) конструктора схемы.

```go
import (
	"context"
	"net/netip"
	"uuid"

	"go.laravel.com/db"
)

func RecordLogin(ctx context.Context, userID int64, ip netip.Addr) error {
	_, err := db.Exec(ctx,
		"insert into logins (id, user_id, ip_address) values (?, ?, ?)",
		uuid.NewV7(), userID, ip,
	)

	return err
}
```

Если у вашего типа есть оба метода, `MarshalText` и `UnmarshalText`, его значения тоже записываются и считываются как текст. Исключения — строковые, числовые и логические типы, а также типы с методами `Value` и `Scan`. Если `UnmarshalText` не принимает значение, при чтении вернётся ошибка. Для столбца, допускающего NULL, нужно поле-указатель (`*netip.Addr`).

<a name="dates-times-and-decimals"></a>
### Даты, время и десятичные числа

Храните моменты времени, например момент оплаты заказа, в `time.Time`, а календарные даты без времени суток, например день отправки заказа, — в [`date.Date`](time.md#calendar-dates). Для столбца, допускающего NULL, нужно поле-указатель (`*time.Time`).

```go
import (
	"context"
	"time"

	"go.laravel.com/date"
	"go.laravel.com/db"
)

type Order struct {
	ID      int64      `json:"id"`
	ShipsOn date.Date  `json:"ships_on"`
	PaidAt  *time.Time `json:"paid_at"`
}

func MarkPaid(ctx context.Context, id int64) (Order, error) {
	_, err := db.Exec(ctx, "update orders set paid_at = ? where id = ?", date.Now(ctx), id)
	if err != nil {
		return Order{}, err
	}

	return db.SelectOne[Order](ctx, "select id, ships_on, paid_at from orders where id = ?", id)
}
```

| Тип Go | Что хранит | PostgreSQL | MySQL | SQLite |
| --- | --- | --- | --- | --- |
| `date.Date` | Календарная дата | `date` | `DATE` | Текст |
| `time.Time` | Момент времени | `timestamptz` или `timestamp` | `TIMESTAMP` или `DATETIME` | Текст |

Laravel записывает любое значение `time.Time` в UTC, независимо от его часового пояса, и считывает время тоже в UTC. Поэтому в поле `time.Time` можно считывать значения столбцов, созданных методом `Timestamps()` конструктора схемы, на любой базе данных, даже если в некоторых из этих столбцов часовой пояс не хранится.

Для точных десятичных чисел, например цен или остатков на счетах, используйте `numeric.Decimal` вместо `float64`. Числа с плавающей точкой округляются, поэтому `0.1 + 0.2` даёт `0.30000000000000004`. Эта функция, например, прибавляет стоимость доставки к сумме заказа.

```go
import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/numeric"
)

func AddShipping(ctx context.Context, id int64) error {
	total, err := db.SelectOne[numeric.Decimal](ctx, "select total from orders where id = ?", id)
	if err != nil {
		return err
	}

	total = total.Add(numeric.MustParse("4.99"))
	_, err = db.Exec(ctx, "update orders set total = ? where id = ?", total, id)

	return err
}
```

Методы `Add`, `Sub` и `Mul` вычисляют точный результат. Методы `Div` и `Round` округляют до заданного числа знаков. Если значение ровно посередине, округление идёт от нуля. Десятичные числа нельзя сравнивать через `==`. Используйте `Equal` или `Cmp`. Оба метода считают `1.5` и `1.50` равными. Для столбца, допускающего NULL, объявите поле типа `*numeric.Decimal`. В JSON значение `Decimal` кодируется как строка (`"149.99"`), поэтому клиент на JavaScript сохраняет все цифры.

Типу `Decimal` соответствует столбец `decimal`, который конструктор схемы создаёт через `table.Decimal`. Чтобы сохранить все цифры, передавайте в `numeric.Parse` исходный текст, без промежуточного преобразования в число с плавающей точкой. В SQLite нет точного десятичного типа. Она хранит дробные значения столбца `decimal` как числа с плавающей точкой, которые сохраняют около 15 цифр. Если нужна более высокая точность, в SQLite храните десятичные числа в текстовом столбце.

<a name="streaming-results"></a>
### Потоковое чтение результатов

`Select` загружает все подходящие строки в память сразу. При обработке больших таблиц, например полного списка подписчиков, памяти может не хватить. Чтобы обрабатывать строки по одной, перебирайте результаты `db.Cursor`. По мере поступления строк из базы данных функция считывает каждую в указанный вами тип.

```go
for subscriber, err := range db.Cursor[Subscriber](ctx, "select * from subscribers order by id") {
	if err != nil {
		return err
	}

	// Send the newsletter...
}
```

Курсор удерживает подключение из пула до конца цикла, поэтому выполняйте медленные операции вне цикла. Если нужно обновлять строки по мере чтения, используйте [`LazyByID`](queries.md#chunking-and-streaming) из конструктора запросов. Этот метод читает по одной странице строк за раз.

<a name="handling-errors"></a>
### Обработка ошибок

Если запрос завершается ошибкой, он возвращает `*db.QueryError`. Если передать эту ошибку из обработчика в `web.Fail`, Laravel вернёт ответ с кодом `500` и сообщит об ошибке. Сообщение содержит ошибку базы данных и SQL без привязанных значений, поэтому пароли и token не попадают в log.

В двух случаях обычно нужен ответ с кодом, отличным от `500`.

- Если `SelectOne` не находит строку, функция возвращает ошибку `*db.NotFoundError`, которой соответствует ответ с кодом `404`. Обработчику, который показывает запись, отдельная проверка не нужна. Чтобы самостоятельно обработать отсутствие строки, вызовите `db.IsNotFound(err)`. Эта функция распознаёт и `*db.NotFoundError`, и `sql.ErrNoRows`.
- Если запись нарушает ограничение уникального индекса, например при создании второго аккаунта с тем же адресом электронной почты, `db.IsUniqueViolation(err)` распознаёт такую ошибку.

Например, этот обработчик подписывает адрес электронной почты на рассылку. Если адрес уже подписан, пользователь увидит ошибку валидации вместо ответа с кодом `500`.

```go
// handlers/subscribers/subscribers.go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Subscribe struct {
	Email string `json:"email"`
}

func (f *Subscribe) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Subscribe]()
	if err != nil {
		return web.Fail(err)
	}

	_, err = db.Exec(r, "insert into subscribers (email_address) values (?)", form.Email)
	if db.IsUniqueViolation(err) {
		return web.Invalid("email", "That email address is already subscribed.")
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Back().With("status", "You're subscribed!")
}
```

Чтобы различать и другие распространённые ошибки PostgreSQL, MySQL, MariaDB и SQLite, используйте `db.FailureOf(err)`. Функция возвращает вид сбоя.

| Вид сбоя | Что произошло |
| --- | --- |
| `db.UniqueViolation` | Нарушено ограничение уникальности или ограничение первичного ключа |
| `db.ForeignKeyViolation` | Нарушено ограничение внешнего ключа |
| `db.CheckViolation` | Нарушено [проверочное ограничение](schema.md#check-constraints) |
| `db.Deadlock`, `db.LockTimeout` | База данных отменила транзакцию, или истекло время ожидания блокировки при выполнении оператора |
| `db.ConnectionFailure`, `db.MissingDatabase` | Не удалось открыть соединение, или база данных не существует |
| `db.LostConnection` | Соединение оборвалось, сервер перезапустился, недоступна ветка или шард базы данных, либо прежний основной сервер перестал принимать запись после переключения |
| `db.InvalidValue` | Тип столбца не допускает это значение |

Если Laravel теряет соединение во время выполнения запроса, он восстанавливает соединение и повторяет запрос один раз. Это относится и к чтению, и к записи. Laravel не повторяет запрос внутри транзакции, а также если драйвер уже начал возвращать строки.

Если база данных выполнила commit операции записи до обрыва соединения, при повторе запроса эта операция может выполниться второй раз. Например, чтобы избежать дублирования заказов, присваивайте каждому заказу уникальный идентификатор и создайте уникальный индекс по этому полю.

<a name="transactions"></a>
## Транзакции

При переводе денег между двумя счетами оба изменения должны либо пройти, либо быть отменены вместе. Чтобы выполнить функцию в транзакции базы данных, используйте `db.Transaction`. Laravel пытается выполнить commit, если функция возвращает `nil`, и откатывает транзакцию, если она возвращает ошибку или вызывает панику. Функция получает контекст, связанный с транзакцией. Все запросы с этим контекстом выполняются в той же транзакции.

```go
// accounts/accounts.go
package accounts

import (
	"context"

	"go.laravel.com/db"
)

func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Exec(ctx, "update accounts set balance = balance - ? where id = ?", amount, from)
		if err != nil {
			return err
		}

		_, err = db.Exec(ctx, "update accounts set balance = balance + ? where id = ?", amount, to)

		return err
	})
}
```

`Transaction` возвращает ошибку функции без изменений, поэтому `*db.NotFoundError`, возвращённая из функции, по-прежнему даёт ответ с кодом `404`, а `errors.Is` по-прежнему распознаёт ваши собственные ошибки. Если транзакция должна вернуть значение, используйте `db.TransactionValue` (или `db.TransactionValueWithAttempts`). Тогда объявлять переменную вне замыкания не нужно.

```go
order, err := db.TransactionValue(r, func(ctx context.Context) (models.Order, error) {
	return createOrder(ctx, form)
})
```

Чтобы выполнить транзакцию через именованное соединение, передайте в `Transaction` или `TransactionValue` контекст, который возвращает [`db.Connection`](#using-more-than-one-database).

Всё, что выполняется внутри функции с её контекстом, входит в транзакцию. Это прямые SQL-запросы, запросы [конструктора запросов](queries.md), запись через [модели](models.md) и их hook, [фабрики](factories.md), правила валидации [`Unique` и `Exists`](validation.md#database-records) и любые ваши функции, которым вы передаёте этот контекст. Запись в [хранилище cache на базе данных](cache.md#the-database-store) тоже входит в транзакцию, если cache находится в той же базе.

Если вызвать `db.Transaction` с контекстом, уже связанным с транзакцией, Laravel создаст точку сохранения. Если внутренняя функция вернёт ошибку, Laravel откатит только её операции записи. Однако при [взаимной блокировке](#handling-deadlocks) MySQL и MariaDB откатывают всю транзакцию. В этом случае последующие запросы и `db.Transaction` возвращают ошибку взаимной блокировки, даже если ваша функция возвращает `nil`.

Чтобы проверить, связан ли контекст с активной транзакцией, вызовите `db.InTransaction(ctx)`. Для именованного соединения передайте в `db.InTransaction` контекст, который вернула `db.Connection`.

Внутри транзакции некоторые запросы ведут себя иначе.

- Если вы сами запустили горутину и она выполняет запрос после возврата из `Transaction`, запрос завершится ошибкой `db.ErrTransactionEnded`, потому что транзакция уже закончилась. Дождитесь завершения работы внутри функции или передайте горутине `db.Outside(ctx)`.
- Чтобы сохранить данные даже при откате, например запись о неудачной попытке оплаты, выполните запись с `db.Outside(ctx)`. Функция возвращает копию контекста, с которой запросы выполняются за пределами транзакции. В SQLite запись доступна только одной транзакции за раз. Выполняйте такие записи до начала транзакции или после её завершения, иначе они будут ждать снятия её блокировки.
- Запрос внутри цикла по [`db.Cursor`](#streaming-results) завершится ошибкой `db.ErrCursorOpen`, поскольку курсор удерживает подключение транзакции. Сначала считайте строки через `Select`.
- MySQL и MariaDB выполняют commit транзакции, когда выполняется оператор, меняющий таблицу, например `create table`. Меняйте схему вне транзакций.

<a name="handling-deadlocks"></a>
### Обработка взаимных блокировок

При большом числе одновременных операций две транзакции могут взаимно заблокироваться. Тогда база данных отменяет одну из них. `TransactionWithAttempts` запускает функцию повторно при взаимной блокировке или по истечении времени ожидания блокировки. Общее число попыток задаёте вы.

```go
err := db.TransactionWithAttempts(ctx, 3, func(ctx context.Context) error {
	_, err := db.Exec(ctx, "update accounts set balance = balance + 1 where id = ?", 42)

	return err
})
```

При других ошибках, например при нарушении ограничения уникальности, повторных попыток нет. Вынесите из функции побочные эффекты, которые нельзя выполнять дважды, например отправку письма. С помощью [`AfterCommit`](#after-commit-work) отложите их до commit.

<a name="after-commit-work"></a>
### Работа после commit

Некоторые действия нужно выполнять только после commit соответствующих данных. Например, отправлять квитанцию за заказ по электронной почте. Через `db.AfterCommit` можно зарегистрировать такую работу в любой части транзакции, не передавая саму транзакцию из функции в функцию. Эта функция записывает заказ и отправляет квитанцию после commit.

```go
import (
	"context"

	"go.laravel.com/db"

	"app/store"
)

func PlaceOrder(ctx context.Context, email string, total int64) error {
	_, err := db.Exec(ctx, "insert into orders (email, total) values (?, ?)", email, total)
	if err != nil {
		return err
	}

	return db.AfterCommit(ctx, func(ctx context.Context) error {
		return store.SendReceipt(ctx, email, total)
	})
}

err := db.Transaction(ctx, func(ctx context.Context) error {
	return PlaceOrder(ctx, "taylor@example.com", 4999)
})
```

Здесь `app/store` обозначает ваш собственный пакет. Если активной транзакции нет, функция выполняется сразу. Если транзакция откатывается, Laravel удаляет отложенную функцию. Если функция зарегистрирована внутри точки сохранения, она ждёт commit самой внешней транзакции.

Если отложенная функция завершается ошибкой, данные уже прошли commit и вызывающему коду нечего откатывать. `Transaction` [сообщает](errors.md#reporting-and-carrying-on) об ошибке как о `*db.AfterCommitError` и возвращает `nil`. Отложенные функции, которые идут после завершившейся ошибкой, не выполняются.

Отложенные функции хранятся в памяти. Если процесс остановится до их выполнения, они пропадут. Чтобы последующая работа сохранилась, [отправьте job в queue](queues.md#jobs-and-database-transactions). Если отправить job или [события](events.md#database-transactions) с контекстом транзакции, они автоматически дождутся commit.

<a name="observing-a-transaction"></a>
### Отслеживание результата транзакции

Иногда нужно узнать, прошла ли транзакция commit или откатилась. Это может понадобиться для сбора метрик или записи в журнал аудита. Вызовите `db.ObserveTransaction(ctx)` внутри транзакции. Вы получите `*db.TransactionObserver`, с помощью которого можно дождаться результата транзакции в [фоновой работе](tasks.md#background-work). Передайте `db.Outside(ctx)` в `laravel.Background`, чтобы фоновая горутина запустилась сразу, не дожидаясь commit.

```go
// orders/metrics.go
package orders

import (
	"context"
	"log/slog"

	laravel "go.laravel.com"
	"go.laravel.com/db"
)

func TrackOrderOutcome(ctx context.Context, orderID int64) {
	observer, ok := db.ObserveTransaction(ctx)
	if !ok {
		return
	}

	laravel.Background(db.Outside(ctx), func(ctx context.Context) error {
		outcome, err := observer.Wait(ctx)
		if err != nil {
			return err
		}

		switch outcome {
		case db.TransactionCommitted:
			slog.InfoContext(ctx, "Order committed", "order_id", orderID)
		case db.TransactionRolledBack:
			slog.WarnContext(ctx, "Order rolled back", "order_id", orderID)
		case db.TransactionUnknown:
			slog.WarnContext(ctx, "Order outcome unknown", "order_id", orderID)
		}

		return nil
	})
}
```

`db.ObserveTransaction(ctx)` возвращает `(nil, false)` вне транзакции. Если вы [управляете транзакцией вручную](#managing-a-transaction-yourself), вызовите `tx.Observe()` напрямую.

`observer.Wait(ctx)` блокирует выполнение до завершения транзакции и возврата её соединения в пул либо до отмены контекста `ctx`. Этот метод возвращает `db.TransactionCommitted` при commit самой внешней транзакции, `db.TransactionRolledBack` при её откате и `db.TransactionUnknown`, если соединение оборвалось до того, как база данных ответила на `COMMIT`. Не вызывайте `observer.Wait` внутри транзакции, которую отслеживаете. Она не может завершиться, пока выполняется её callback.

Чтобы без ожидания проверить, завершилась ли транзакция, вызовите `observer.Outcome()`.

```go
if outcome, ok := observer.Outcome(); ok {
	// The transaction has already finished...
}
```

В операторе select можно также использовать канал `observer.Done()`. Он закрывается, когда транзакция завершается и её соединение возвращается в пул.

<a name="managing-a-transaction-yourself"></a>
### Ручное управление транзакцией

В большинстве случаев используйте `db.Transaction`. Она сама выполняет commit или откат. Если нужно управлять ими вручную, вызовите `Begin` у `*db.DB`, который возвращает `db.From`, а затем `Commit` или `Rollback` у транзакции, которую вернул `Begin`. После commit откат ничего не делает, поэтому запланируйте отложенный вызов `Rollback` сразу после `Begin`. Тогда при любом досрочном выходе транзакция откатится.

```go
tx, err := db.From(ctx).Begin(ctx)
if err != nil {
	return err
}
defer tx.Rollback(ctx)

if _, err := tx.Exec(ctx, "insert into notes (body) values ('Keep this note')"); err != nil {
	return err
}

savepoint, err := tx.Begin(ctx)
if err != nil {
	return err
}

if _, err := savepoint.Exec(ctx, "insert into notes (body) values ('Discard this note')"); err != nil {
	return err
}
if err := savepoint.Rollback(ctx); err != nil {
	return err
}

return tx.Commit(ctx)
```

Вызов `Begin` у транзакции создаёт точку сохранения, как в примере. Конструктор запросов и модели выполняют запросы в транзакции, только если передать им `tx.Context(ctx)`. Этот метод возвращает копию контекста, с которой запросы выполняются через `tx`.

<a name="concurrent-work-in-a-transaction"></a>
### Одновременная работа внутри транзакции

Иногда работу внутри транзакции можно разбить на независимые части. Например, одновременно резервировать товары по разным позициям заказа, обращаясь к складскому сервису. Транзакция использует одно подключение, на котором выполняется только один запрос за раз. Поэтому запросы разных частей идут по очереди, а остальная работа выполняется одновременно. Вложенная `db.Transaction` удерживает подключение до завершения, и операции записи из других частей не могут попасть в её точку сохранения. Чтобы запустить части в собственных горутинах, передайте каждой `db.Concurrent(ctx)`. Такой контекст помечает запросы горутины, чтобы они ждали своей очереди.

```go
// orders/orders.go
package orders

import (
	"context"
	"errors"
	"sync"

	"go.laravel.com/db"

	"app/inventory"
	"app/models"
)

func Reserve(ctx context.Context, items []models.OrderItem) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		var wg sync.WaitGroup
		errs := make([]error, len(items))
		for i, item := range items {
			wg.Go(func() {
				errs[i] = inventory.Reserve(db.Concurrent(ctx), item)
			})
		}
		wg.Wait()

		return errors.Join(errs...)
	})
}
```

Здесь `app/inventory` обозначает ваш собственный пакет, в котором `Reserve` выполняет свои запросы и вложенные транзакции. Функции пакета [`task`](tasks.md#tasks-in-a-transaction), в том числе `task.Run`, сами передают каждой функции контекст `db.Concurrent`.

Пока открыта вложенная транзакция другой горутины, горутина без `db.Concurrent` получит ошибку `db.ErrSavepointOpen`. Внутри вложенной `db.Transaction` выполняйте запросы с `ctx`, который получает внутренняя функция. Запрос с `ctx` внешней функции завершится той же ошибкой.

<a name="using-more-than-one-database"></a>
## Работа с несколькими базами данных

`db.Select`, `db.Exec` и другие функции работают с базой данных по умолчанию. Чтобы выполнять запросы через [именованное соединение](#defining-more-connections), передайте контекст и имя соединения в `db.Connection`. Функция вернёт копию контекста, с которой прямые SQL-запросы, запросы [конструктора запросов](queries.md), операции с [моделями](models.md) и транзакции будут выполняться через это соединение.

```go
func Totals(r *web.Request) *web.Response {
	type regionTotal struct {
		Region string `json:"region"`
		Total  int64  `json:"total"`
	}

	reporting := db.Connection(r, "reporting")

	totals, err := db.Select[regionTotal](
		reporting,
		"select region, sum(total) as total from sales group by region",
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(totals)
}
```

Если имени нет в `cfg.Database.Connections`, Laravel вызовет панику и перечислит доступные имена. Опечатка в имени означает ошибку в коде приложения, а не в HTTP-запросе. Чтобы запустить [миграции](migrations.md#choosing-a-connection) через именованное соединение, передайте его имя в `migrate --database`.

Laravel не преобразует написанный вручную SQL из одного диалекта в другой. Если SQL зависит от СУБД, проверьте диалект соединения через `Dialect`. Например, в PostgreSQL оператор `like` учитывает регистр, поэтому здесь для поиска по именам используется `ilike`.

```go
query := "select * from users where name like ?"
if db.From(ctx).Dialect() == db.Postgres {
	query = "select * from users where name ilike ?"
}

users, err := db.Select[models.User](ctx, query, "tay%")
```

Поддерживаются диалекты `db.Postgres`, `db.MySQL`, `db.MariaDB` и `db.SQLite`.

<a name="opening-databases-at-runtime"></a>
### Открытие баз данных во время выполнения

Некоторые приложения используют отдельную базу для каждого клиента и хранят URL этих баз в таблице вместо конфигурации. Чтобы открыть такую базу, передайте в `db.Open` URL и список драйверов для выбора. У `*db.DB` есть метод `Context`, который возвращает копию контекста. Запросы с таким контекстом выполняются через этот пул.

```go
conn, err := db.Open(db.Config{URL: customer.DatabaseURL, MaxConnections: 5}, postgres.Driver)
if err != nil {
	return err
}

ctx = conn.Context(ctx)

unpaid, err := db.Table("invoices").WhereEq("paid", false).Count(ctx)
```

Объект `*db.DB` представляет пул соединений. Функция `db.Open` не подключается к базе до первого запроса. Для каждого клиента открывайте базу один раз и переиспользуйте пул. Например, храните пулы в map, доступ к которой один из ваших [сервисов](services.md) защищает мьютексом. Если открывать базу для каждого запроса, подключения будут оставаться открытыми. Чтобы закрыть пул, вызовите `Close` у `*db.DB`, когда он больше не нужен.

<a name="read-and-write-connections"></a>
## Соединения для чтения и записи

При росте нагрузки операторы `select` можно направлять на реплики для чтения, а все операции записи — в основную базу данных. Перечислите хосты реплик в `DB_READ_HOSTS`.

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,replica-2.internal:5433
```

При подключении к реплике Laravel берёт из `DATABASE_URL` учётные данные, имя базы и опции, заменяя только хост. Если у хоста не указан порт (`replica-1.internal`), Laravel берёт порт из `DATABASE_URL`. Для каждой выборки Laravel выбирает реплику случайно.

Иногда реплике нужны отдельные учётные данные, например для пользователя с доступом только на чтение, или другое имя базы данных. Для такой реплики укажите полный URL вместо хоста. Laravel воспользуется этим URL без изменений. В одном списке можно сочетать оба формата.

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,postgres://reader:secret@replica-2.internal/app
```

Если провайдер предоставляет отдельный URL для основного сервера, укажите его в `DB_WRITE_URL`. Например, это может быть endpoint для записи, который при сбое переключается на новый основной сервер. Тогда операции записи и транзакции используют `DB_WRITE_URL`. Для реплик, заданных только хостом, учётные данные, имя базы и опции по-прежнему берутся из `DATABASE_URL`.

```ini
DATABASE_URL=postgres://app:secret@db.internal/app
DB_WRITE_URL=postgres://app:secret@writer.db.internal/app
DB_READ_HOSTS=reader-1.db.internal,reader-2.db.internal
```

Все URL одного соединения должны использовать один драйвер базы данных. Поэтому основной сервер PostgreSQL нельзя использовать вместе с репликами MySQL. Для именованного соединения задайте поля `WriteURL` и `ReadHosts` в его `config.Connection`.

Выборка вне транзакции читает данные с реплики, если строки не блокируются с помощью `LockForUpdate` или `SharedLock`. Все остальные операторы и все запросы внутри транзакции выполняются на основном сервере. Они используют `DB_WRITE_URL`, если он задан, и `DATABASE_URL` в остальных случаях. Эти правила действуют для прямых SQL-запросов, конструктора запросов и моделей.

Реплики могут ненадолго отставать от основного сервера. После первой записи через соединение все последующие чтения через него идут на основной сервер до завершения текущего HTTP-запроса, job в queue или консольной команды. Так каждый из них всегда видит собственные изменения. Чтобы эти чтения по-прежнему шли на реплики, задайте для `DB_STICKY` значение `false`. Для именованного соединения укажите в поле `Sticky` структуры `config.Connection` значение `config.NeverSticky`. Чтобы отправить отдельный запрос на основной сервер, например прочитать строку, которую мгновение назад записал другой запрос, передайте `db.Writer(r)` в качестве контекста.

```go
post, err := db.Table("posts").Find[models.Post](db.Writer(r), id)
```

Чтобы до конца HTTP-запроса направлять все чтения на основной сервер, передайте этот запрос в `db.ReadFromWriter`.

```go
db.ReadFromWriter(r)
```

<a name="preventing-stale-reads-across-requests"></a>
### Как избежать чтения устаревших данных в следующих запросах

Если пользователь отредактировал пост и браузер загрузил его снова, на реплике может ещё оставаться старый заголовок. Чтобы дать репликам время получить изменения, добавьте `PreventStaleDatabaseReads` в группу middleware `web` в `bootstrap/app.go`.

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(middleware.PreventStaleDatabaseReads{})
},
```

Если HTTP-запрос записал данные через соединение с базой данных по умолчанию, следующие запросы той же сессии в течение двух секунд после его завершения читают данные с основного сервера этого соединения. Чтение через другие соединения и запросы из других сессий идут как обычно. Чтение после записи в рамках того же HTTP-запроса уже идёт с основного сервера, если для `DB_STICKY` не задано значение `false`.

Если репликам обычно нужно больше времени, увеличьте интервал с помощью `middleware.PreventStaleDatabaseReads{Window: 5 * time.Second}`. Middleware должен выполняться после [запуска сессии](session.md#interacting-with-the-session) и на маршруте записи, и на маршруте чтения.

<a name="logging-queries"></a>
## Запись запросов в log

Чтобы во время разработки видеть каждый запрос к базе данных, который выполняет приложение, задайте для `LOG_LEVEL` значение `debug`.

```ini
LOG_LEVEL=debug
```

Тогда Laravel [записывает в log](logging.md) SQL и длительность каждого запроса без привязанных значений. У запроса к базе данных из обработчика в log есть ID HTTP-запроса. По нему можно найти все запросы к базе данных, выполненные в рамках одного HTTP-запроса.

```text
time=2026-11-10T14:03:27.512Z level=DEBUG msg=query sql="select * from users where id = $1" duration_ms=0.42 dialect=postgres request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

<a name="listening-for-queries"></a>
## Listener для запросов

Чтобы реагировать на каждый запрос приложения к базе данных, например сообщать о медленных запросах, задайте `QueryListener` в опциях в `bootstrap/app.go`.

```go
// bootstrap/app.go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/db"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		QueryListener: func(ctx context.Context, q db.ExecutedQuery) {
			if q.Duration > 500*time.Millisecond {
				slog.WarnContext(
					ctx,
					"slow query",
					"connection", q.Connection,
					"sql", q.SQL,
					"duration", q.Duration,
				)
			}
		},
	}
}
```

Laravel вызывает listener после каждого успешного запроса на любом соединении, в том числе после начала [транзакции](#transactions), её commit, отката или создания точки сохранения. Listener получает контекст, с которым выполнился запрос, и `db.ExecutedQuery`, где доступны `SQL`, `Duration`, `Dialect` и `Connection` (например, `default` или `reporting`). SQL сохраняет подстановочные знаки без привязанных значений, поэтому пароли и token не попадают в log. Listener выполняется до возврата из запроса, а если запрос возвращает строки — после закрытия результата. Поэтому listener должен работать быстро. Если вы открываете соединение самостоятельно через `db.Open`, задайте поле `Listener` в его `db.Config`.

<a name="using-databasesql-directly"></a>
## Прямая работа с database/sql

Если вам нужна возможность, для которой в Laravel нет обёртки, используйте методы `database/sql` напрямую. У `*db.DB` есть методы `ExecContext`, `QueryContext`, `QueryRowContext` и `PrepareContext`. Поэтому его можно передать библиотеке, которая вызывает эти методы, например коду, сгенерированному [sqlc](https://sqlc.dev). Функция `db.From` возвращает `*db.DB` из контекста. Внутри `db.Transaction` этот `*db.DB` представляет транзакцию, поэтому запросы библиотеки выполняются в ней.

```go
// sqlc generated the queries package from your SQL.
post, err := queries.New(db.From(r)).FindPost(r, id)
```

Эти методы передают SQL драйверу как есть, поэтому в запросе используются подстановочные знаки самого драйвера. В MySQL и SQLite это `?`, а в PostgreSQL — нумерованные знаки, например `$1` и `$2`. Если строки нет, эти методы возвращают `sql.ErrNoRows` вместо `*db.NotFoundError`. Проверьте ошибку через `errors.Is` и, если нужен ответ об отсутствии записи, верните `web.Abort(http.StatusNotFound)`.

Если библиотеке нужен `*sql.DB`, метод `Pool` возвращает лежащий в основе объект. Запросы через этот `*sql.DB` обходят listener запросов Laravel и никогда не участвуют в транзакции, даже если вызвать `Pool` у транзакции.

<a name="testing"></a>
## Тестирование

Тестам, которые работают с базой данных, нужны таблицы для запросов и чистое исходное состояние при каждом запуске. Новые приложения передают [`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database) в `tests/tests.go`. Для каждого теста Laravel создаёт тестовую базу рядом с вашей основной, например `laravel_test_1`, и применяет к ней ваши [миграции](migrations.md). Тест выполняется в транзакции, которая откатывается после его завершения. В этой же транзакции выполняются запросы теста и код, который вы вызываете с `client.Context()`. Проверки через assertion, заполнение базы начальными данными и обновление базы в тестах подробно описаны в разделе [Тестирование базы данных](testing.md#testing-the-database) руководства по тестированию.
