# База данных: миграции

- [Введение](#introduction)
- [Создание миграций](#generating-migrations)
- [Структура миграции](#migration-structure)
    - [Таблицы фреймворка](#framework-tables)
    - [Изменение уже выполненной миграции](#changing-a-migration-that-has-run)
    - [Выполнение миграции без транзакции](#running-a-migration-without-a-transaction)
    - [Поддержка нескольких СУБД](#supporting-several-databases)
- [Запуск миграций](#running-migrations)
    - [Создание отсутствующей базы данных](#creating-a-missing-database)
    - [Проверка статуса миграций](#checking-which-migrations-have-run)
    - [Пересоздание базы данных](#rebuilding-the-database)
    - [Выбор соединения](#choosing-a-connection)
    - [Запуск миграций в production](#running-migrations-in-production)
- [Регистрация миграций](#registering-migrations)
    - [Миграции пакетов](#package-migrations)
- [Объединение миграций](#squashing-migrations)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Миграции работают как система контроля версий для базы данных. С ними команда может описывать схему в коде и делиться ею. Если вам приходилось просить коллегу добавить столбец в локальную базу после того, как он получил ваши изменения из репозитория, вы уже сталкивались с проблемой, которую решают миграции.

Каждая миграция — это функция Go в каталоге `database/migrations`, которая меняет схему базы данных с помощью [конструктора схемы](schema.md) или SQL. Laravel записывает сведения о каждой выполненной миграции в таблицу `migrations`, поэтому команда `migrate` запускает только миграции, которые ещё не выполнялись на этой базе. Миграции входят в собранный исполняемый файл приложения, поэтому на сервере их можно запускать без исходного кода.

<a name="generating-migrations"></a>
## Создание миграций

Миграцию можно создать командой `make:migration`. Она записывает файл в каталог `database/migrations`. Имя файла начинается с текущей даты и времени по UTC, поэтому миграции выполняются в порядке создания.

```shell
laravel make:migration create_posts_table
```

Команда также добавляет новую миграцию в список `All` в файле `database/migrations/migrations.go`. По этому списку приложение находит миграции. Подробнее о нём читайте в разделе [о регистрации миграций](#registering-migrations).

По имени миграции команда `make:migration` пытается определить, с какой таблицей она работает и нужно ли создать эту таблицу. Для имён вроде `create_posts_table` и `create_posts` команда добавляет в миграцию создание таблицы `posts` со столбцом `id` и метками времени. Для имён вроде `add_slug_to_posts_table` она добавляет пустой вызов `schema.Alter` для таблицы `posts`. Имя таблицы команда берёт из части имени миграции после последнего `_to_`, `_from_` или `_in_`.

Если по имени нельзя определить таблицу, команда создаёт пустую миграцию. Чтобы указать таблицу явно, передайте `--create=posts` для новой таблицы или `--table=posts` для существующей.

```shell
laravel make:migration add_featured_flag --table=posts
```

<a name="migration-structure"></a>
## Структура миграции

Каждая миграция — это функция, которая принимает контекст и возвращает ошибку. Laravel вызывает её один раз для каждой базы данных. Команда `make:migration` берёт имя функции из имени миграции. Так, `create_posts_table` превращается в `createPostsTable`. В примере ниже миграция создаёт таблицу `posts` с помощью [конструктора схемы](schema.md), который формирует SQL для PostgreSQL, MySQL, MariaDB или SQLite.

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
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

Все типы столбцов, индексы и ограничения, которые можно добавить в таблицу, перечислены в [руководстве по конструктору схемы](schema.md). В миграциях можно обращаться к базе так же, как в остальном коде приложения, через [`db.Exec`](database.md#running-queries), [конструктор запросов](queries.md) или [модели](models.md). Например, так можно заполнить новый столбец для существующих строк.

Laravel выполняет миграцию и добавляет запись о ней в таблицу `migrations` в одной транзакции. Транзакция доступна через контекст миграции `ctx`. Все вызовы конструктора схемы, запросы и операции записи через модели с этим `ctx` выполняются в той же транзакции. В PostgreSQL и SQLite при ошибке все изменения схемы откатываются, поэтому можно исправить миграцию и снова запустить `migrate`.

MySQL и MariaDB выполняют commit транзакции при каждом операторе, меняющем таблицу, например `CREATE TABLE`. Поэтому при ошибке результаты предыдущих операторов миграции могут сохраниться. Чтобы миграции в MySQL и MariaDB не применялись частично, выносите каждое изменение таблицы в отдельную миграцию.

<a name="framework-tables"></a>
### Таблицы фреймворка

Некоторые драйверы Laravel, использующие базу данных, хранят данные в таблицах, которые редко приходится менять. Например, хранилище cache `database` использует таблицу `cache`, а драйвер queue `database` — таблицу `jobs`. Чтобы не описывать столбцы этих таблиц в приложении, передайте helper миграции соответствующего драйвера напрямую в поле `Run` в файле `database/migrations/migrations.go`.

```go
// database/migrations/migrations.go
package migrations

import (
	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/queue"
)

var All = []db.Migration{
	{Name: "0001_01_01_000001_create_cache_table", Run: cache.CreateTables},
	{Name: "0001_01_01_000002_create_jobs_table", Run: queue.CreateTables},
}
```

| Helper | Что создаёт |
| --- | --- |
| `auth.CreateTokensTable` | Таблицу [персональных token доступа](api-authentication.md#the-tokens-table) |
| `cache.CreateTables` | Таблицы `cache` и `cache_locks` для [хранилища cache](cache.md#the-database-store) |
| `feature.CreateTable` | Таблицу `features` для [хранилища feature flag](feature-flags.md#the-features-table) |
| `queue.CreateTables` | Таблицы `jobs`, `failed_jobs`, `job_batches` и `job_batch_jobs` для [queue](queues.md#the-jobs-table) |
| `session.CreateTable` | Таблицу `sessions` для [драйвера сессий](session.md#the-database-session-table) |
| `workflow.CreateTables` | Пять таблиц `workflow_*` для [хранилища workflow](workflows.md#the-workflow-tables) |

Чтобы позже изменить одну из этих таблиц, например добавить индекс или столбец, напишите новую миграцию после выполнения той, которая создала таблицу.

<a name="changing-a-migration-that-has-run"></a>
### Изменение уже выполненной миграции

Миграции выполняются только вперёд. Функции `down` и команды отката нет. Откатывать изменения схемы в production часто небезопасно, потому что при удалении таблиц или столбцов можно потерять рабочие данные. Чтобы в работающем приложении изменить или отменить результат предыдущей миграции, напишите новую. Например, она может удалить столбец, который добавила предыдущая миграция.

```go
// database/migrations/2026_11_12_090000_drop_posts_published_at.go
func dropPostsPublishedAt(ctx context.Context) error {
	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.DropColumn("published_at")
	})
}
```

Laravel определяет миграцию по полю `Name` в её записи в списке `All`. Команда `make:migration` записывает в это поле имя файла без расширения `.go`. Если миграция уже выполнялась в общем окружении или в production, никогда не редактируйте и не переименовывайте её. После редактирования Laravel не запустит её повторно, а после переименования запустит второй раз.

> [!NOTE]
> При локальной разработке, пока приложение ещё не вышло или новая миграция ещё не прошла deploy, можно напрямую изменить существующую миграцию для таблицы и запустить [`migrate:fresh`](#rebuilding-the-database), чтобы пересоздать локальную базу с нуля.

<a name="running-a-migration-without-a-transaction"></a>
### Выполнение миграции без транзакции

Некоторые операторы нельзя выполнять внутри транзакции. Например, так нельзя создать индекс с [`Online`](schema.md#changing-large-tables) в PostgreSQL. Когда нужно заполнить много существующих строк, часто приходится обрабатывать их порциями и делать commit после каждой, чтобы не держать открытой одну долгую транзакцию. Чтобы запустить миграцию без автоматической транзакции, задайте `NoTransaction` в её записи в списке `All`.

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// ...
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

В этом случае через `ctx` миграция получает пул соединений вместо транзакции. Миграция из примера создаёт индекс в PostgreSQL и не блокирует запись в таблицу `posts`.

```go
// database/migrations/2026_11_10_160000_index_posts_slug.go
func indexPostsSlug(ctx context.Context) error {
	// A failed concurrent build leaves an invalid index behind, so drop it before trying again.
	if _, err := db.Exec(ctx, "drop index concurrently if exists posts_slug_index"); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Index("slug").Online()
	})
}
```

После каждого оператора сразу происходит commit, а Laravel добавляет запись о миграции, когда функция возвращает `nil`. Если миграция без транзакции прервётся из-за ошибки, изменения от уже выполненных операторов сохранятся, а при следующем запуске `migrate` миграция выполнится заново с самого начала. Пишите такие миграции так, чтобы их было безопасно запускать дважды. Например, используйте `if exists`, как в примере выше.

<a name="supporting-several-databases"></a>
### Поддержка нескольких СУБД

Большинство приложений рассчитано на одну СУБД, но миграции из [пакетов](#package-migrations) часто должны работать с любой СУБД, которую использует приложение. По переносимому описанию схемы конструктор сам формирует SQL нужного диалекта. SQL, который вы передаёте в `db.Exec`, Laravel отправляет без изменений. Если миграции нужен SQL для конкретной СУБД, определите диалект соединения через `db.From(ctx).Dialect()`.

```go
// database/migrations/2026_11_11_090000_index_published_posts.go
func indexPublishedPosts(ctx context.Context) error {
	var query string

	switch db.From(ctx).Dialect() {
	case db.Postgres, db.SQLite:
		query = "create index posts_published_at_index on posts (published_at) " +
			"where published_at is not null"
	case db.MySQL, db.MariaDB:
		// MySQL and MariaDB have no partial indexes, so they index every row.
		query = "create index posts_published_at_index on posts (published_at)"
	}

	_, err := db.Exec(ctx, query)

	return err
}
```

<a name="running-migrations"></a>
## Запуск миграций

Чтобы запустить все миграции, которые ещё не выполнялись, воспользуйтесь командой `migrate`.

```shell
laravel migrate
```

При первом запуске `migrate` создаёт таблицу `migrations`, затем запускает оставшиеся миграции в порядке их имён. Если миграция завершается ошибкой, `migrate` останавливается и выводит ошибку базы данных вместе с SQL, который её вызвал. Результаты предыдущих миграций сохраняются. Исправьте миграцию с ошибкой и снова запустите `migrate`, чтобы выполнить оставшиеся.

<a name="creating-a-missing-database"></a>
### Создание отсутствующей базы данных

На новой машине `DATABASE_URL` может указывать на базу данных, которой ещё нет. В PostgreSQL, MySQL и MariaDB команды `migrate` и `migrate:fresh` предложат её создать. Чтобы создать базу без подтверждения, передайте `--force`. Laravel подключается с учётными данными из URL, поэтому у указанного там пользователя должно быть право создавать базы данных.

SQLite сама создаёт файл базы данных, когда приложение впервые его открывает. Достаточно, чтобы каталог для файла уже существовал. Подробнее об этом читайте в [руководстве по базам данных](database.md#sqlite).

<a name="checking-which-migrations-have-run"></a>
### Проверка статуса миграций

Команда `migrate:status` выводит список всех миграций и показывает, какие из них уже выполнились. Все миграции, выполненные за один запуск `migrate`, получают один и тот же номер batch.

```text
Migration                                Batch  Status
2026_09_01_120000_create_audits_table    1      ran, not registered
2026_10_20_090000_create_teams_table     1      ran
2026_10_21_110000_add_team_to_users             pending, out of order
2026_10_27_143000_create_posts_table     2      ran
2026_10_28_101500_create_comments_table         pending
```

Статус `pending, out of order` означает, что миграция ещё не выполнялась, хотя она датирована раньше одной из уже выполненных. Так бывает, например, после слияния с другой веткой. Команда `migrate` всё равно её выполнит. Статус `ran, not registered` означает, что миграция уже выполнена на этой базе, но её больше нет в списке `All`. Обычно так бывает после переименования или удаления миграции.

Если в каталоге `database/migrations` есть файл миграции, которой нет в списке `All`, команда `migrate:status` предупредит об этом. Например, так бывает, если вы добавили файл вручную. Команда `migrate` не запустит эту миграцию, пока вы не добавите её в `All`.

<a name="rebuilding-the-database"></a>
### Пересоздание базы данных

При локальной разработке может понадобиться пересоздать базу данных с нуля. Команда `migrate:fresh` удаляет все таблицы и представления в базе, затем выполняет все миграции с самого начала. В PostgreSQL она также удаляет материализованные представления, внешние таблицы, функции, процедуры, агрегатные функции, пользовательские типы (в том числе перечисления), домены и последовательности из схем, перечисленных в пути поиска. Установленные расширения, например `citext` или PostGIS, и их объекты сохраняются.

```shell
laravel migrate:fresh
```

Команда `migrate:fresh` удаляет все таблицы в базе, в том числе те, которые созданы вне миграций. Поэтому не запускайте её для базы, которой также пользуется другое приложение.

Чтобы заполнить базу сразу после пересоздания, передайте `--seed` для запуска ваших [seeder](seeding.md) или `--seeder=posts` для запуска одного seeder по имени.

```shell
laravel migrate:fresh --seed
```

<a name="choosing-a-connection"></a>
### Выбор соединения

По умолчанию миграции выполняются на базе данных, указанной в `DATABASE_URL`. Чтобы выбрать [другое соединение](database.md#using-more-than-one-database), например с базой для отчётности, передайте его имя через опцию `--database` команде `migrate`, `migrate:fresh` или `migrate:status`.

```shell
laravel migrate --database reporting
```

Выбранное соединение передаётся через `ctx` миграции, поэтому конструктор схемы и вызовы `db.Exec` внутри миграции тоже используют его. У каждого соединения своя таблица `migrations`, поэтому каждая база хранит сведения о том, какие миграции на ней выполнились.

<a name="running-migrations-in-production"></a>
### Запуск миграций в production

Миграции могут изменить или удалить данные в production, поэтому команды `migrate` и `migrate:fresh` запрашивают подтверждение, если переменная `APP_ENV` имеет значение `production` или не задана. Передайте `--force`, чтобы запустить миграции без запроса, например в скрипте для deploy. Без `--force` скрипт для deploy завершится ошибкой, если нет терминала для ответа на запрос. Миграции при этом не запустятся. На сервере запустите собранный исполняемый файл напрямую, минуя `laravel`.

```shell
./app migrate --force
```

При deploy на несколько серверов запускайте `migrate` только на одном сервере или на одном шаге deploy. Если два сервера всё же запустят команду одновременно, `migrate` будет удерживать блокировку в базе данных во время работы, поэтому каждая миграция выполнится только один раз.

> [!NOTE]
> При deploy на [Laravel Cloud](https://laravel.com/cloud) включите `./app migrate --force` в список команд deploy. Cloud запускает их один раз за deploy независимо от числа экземпляров приложения. Вам не нужно координировать запуск самостоятельно.

<a name="registering-migrations"></a>
## Регистрация миграций

Go не умеет находить функции в каталоге во время выполнения, поэтому в файле `database/migrations/migrations.go` миграции перечислены в списке `All`. Команда `make:migration` добавляет каждую новую миграцию в конец этого списка.

```go
// database/migrations/migrations.go
package migrations

import "go.laravel.com/db"

// All are the application's migrations, which migrate runs in name order.
var All = []db.Migration{
	{Name: "2026_11_10_120000_create_posts_table", Run: createPostsTable},
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

В новых приложениях список передаётся Laravel в файле `bootstrap/app.go`, поэтому все миграции из `All` выполняются автоматически.

```go
return laravel.Options{
	// ...
	Migrations: migrations.All,
}
```

Команда `migrate` выполняет миграции в порядке их имён, независимо от порядка в `All`. Поэтому миграцию из другой ветки можно добавить в любое место списка. Если у двух миграций одинаковое имя, команда `migrate` не запустится.

<a name="package-migrations"></a>
### Миграции пакетов

Пакеты могут включать собственные миграции, например миграцию для таблицы, в которой платёжный пакет хранит счета, и добавлять их через свой [метод `Register`](packages.md#the-register-method). Laravel выполняет миграции пакетов вместе с миграциями приложения в порядке их имён.

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Migrations(migrations.All...)

	return nil
}
```

Для своих миграций пакет использует отдельный пакет `migrations` со списком `All`, как в приложении. Подробнее читайте в [разделе о миграциях в руководстве по разработке пакетов](packages.md#migrations).

<a name="squashing-migrations"></a>
## Объединение миграций

По мере разработки приложения в каталоге `database/migrations` могут накопиться сотни миграций. При создании каждой базы данных, в том числе тестовой, нужно выполнить их все. При желании можно объединить миграции в один SQL-файл командой `schema:dump`.

```shell
laravel schema:dump

# Dump the database schema and delete the migrations it holds...
laravel schema:dump --prune
```

Эта команда сохраняет схему базы данных и строки из её таблицы `migrations` в файл `database/schema/<connection>-schema.sql`. Для соединения по умолчанию это `database/schema/default-schema.sql` (или `<name>-schema.sql`, если через `DB_CONNECTION` выбрано именованное [соединение](database.md#using-more-than-one-database)). Чтобы создать дамп для другого соединения, передайте `--database`. Чтобы сохранить файл по другому пути, передайте `--path`. Опция `--without-migration-data` исключает из дампа строки таблицы `migrations`.

Опция `--prune` удаляет файлы миграций из каталога `database/migrations`, сохраняя `migrations.go` и все файлы `_test.go`. Она также очищает список `All`, чтобы пакет по-прежнему компилировался.

Если запустить `migrate` на базе с пустой таблицей `migrations`, например на новой базе или сразу после `migrate:fresh`, Laravel сначала загрузит файл схемы для этого соединения, а затем выполнит миграции, добавленные после создания дампа. Команда `migrate:status` не перечисляет объединённые миграции в таблице и выводит их общее число отдельной строкой.

```text
Migration                              Batch  Status
2026_11_20_090000_add_avatar_to_users         pending

42 migrations are squashed into the schema dump.
```

В новых приложениях каталог `database/schema` встраивается через файл `database/schema/schema.go`, а результат передаётся Laravel в `bootstrap/app.go`. Так сервер может создать новую базу из дампа, даже если на нём есть только собранный исполняемый файл.

```go
return laravel.Options{
	// ...
	Migrations: migrations.All,
	Schema:     schema.Dumps,
}
```

После создания дампа схемы пересоберите исполняемый файл, как после добавления миграции. Если для соединения нет встроенного дампа, Laravel прочитает с диска файл `database/schema/<connection>-schema.sql`. Чтобы загрузить определённый файл, можно передать `--schema-path` команде `migrate` или `migrate:fresh`. Чтобы загрузить схему без запуска оставшихся миграций, передайте `--schema-only`.

Сохраните файл схемы в системе контроля версий, добавив его в commit. Тогда другие разработчики команды смогут быстро создать исходную структуру базы данных приложения.

Тесты тоже загружают файл схемы для соединения по умолчанию. Если в тестах используется другой драйвер базы данных, чем при локальной разработке, например SQLite вместо PostgreSQL, задайте отдельное [соединение](database.md#defining-more-connections) в `bootstrap/app.go`, чтобы у него был собственный файл схемы.

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"testing": {
			URL: env.String("TESTING_DATABASE_URL", "sqlite:database/testing.sqlite"),
		},
	}
}
```

Выберите это соединение в [`.env.testing`](testing.md#configuring-your-tests).

```ini
DB_CONNECTION=testing
```

Затем создайте дампы для обоих соединений, чтобы `laraveltest.RefreshDatabase` загружал `database/schema/testing-schema.sql` в каждую тестовую базу.

```shell
laravel schema:dump
laravel migrate --database=testing
laravel schema:dump --database=testing --prune
```

> [!WARNING]
> Объединение миграций поддерживается в PostgreSQL, MySQL, MariaDB и SQLite. Для этого используется консольный клиент СУБД (`pg_dump` и `psql`, `mysqldump` и `mysql` или `sqlite3`). Установите клиент на всех машинах, где создаются или загружаются дампы схемы, в том числе на серверах CI и в production. Для тестовых баз SQLite в памяти файл схемы загружается напрямую, без клиента.

<a name="testing"></a>
## Тестирование

Чтобы выполнять миграции перед тестами, передайте [`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database) при создании тестового клиента, как это сделано в новых приложениях. Laravel сохраняет тестовую базу с применёнными миграциями между запусками тестов. При каждом изменении кода или файла схемы Laravel пересоздаёт базу из [файла схемы](#squashing-migrations) и выполняет все миграции, поэтому запускать их для тестовой базы вручную не нужно.
