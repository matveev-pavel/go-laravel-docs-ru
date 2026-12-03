# База данных: заполнение данными

- [Введение](#introduction)
- [Создание seeder](#writing-seeders)
    - [Где хранить seeder](#where-seeders-live)
    - [Использование фабрик моделей](#using-model-factories)
    - [Вызов других seeder](#calling-other-seeders)
    - [Отключение событий моделей](#muting-model-events)
    - [Безопасный повторный запуск seeder](#seeders-you-can-run-again)
- [Запуск seeder](#running-seeders)
    - [Заполнение базы данных после миграций](#seeding-after-migrating)
    - [Выбор соединения](#choosing-a-connection)
    - [Запуск seeder без подтверждения в production](#forcing-seeders-to-run-in-production)
- [Заполнение базы данных в тестах](#seeding-in-tests)

<a name="introduction"></a>
## Введение

В Laravel можно заполнить базу тестовыми данными с помощью seeder. Так сразу после выполнения миграций у вас будут тестовая учётная запись, демонстрационные записи и базовые справочные данные.

Seeder — это именованная функция, которая заполняет базу начальными или тестовыми данными. В новых приложениях список таких функций находится в `database/seeders/seeders.go`. Команда `db:seed` запускает все seeder в том порядке, в котором они перечислены. В примере ниже seeder создаёт тестового пользователя с помощью [фабрики](factories.md) `User`, которая есть в новых приложениях.

```go
// database/seeders/seeders.go
package seeders

import (
	"context"

	laravel "go.laravel.com"

	"app/database/factories"
	"app/models"
)

var All = []laravel.Seeder{
	{Name: "users", Run: users},
}

func users(ctx context.Context) error {
	_, err := factories.User.Create(ctx, func(user *models.User) {
		user.Name = "Test User"
		user.Email = "test@example.com"
	})

	return err
}
```

Чтобы заполнить базу данных с помощью всех seeder из списка, выполните команду `db:seed`.

```shell
laravel db:seed
```

<a name="writing-seeders"></a>
## Создание seeder

Функция `Run` у seeder принимает контекст и возвращает ошибку. Контекст содержит транзакцию текущего запуска. При commit этой транзакции все строки, которые вы запишете с этим `ctx`, сохранятся вместе с остальными изменениями, а при откате все эти изменения отменятся. Внутри seeder можно записывать строки через [модели](models.md), [конструктор запросов](queries.md), напрямую через SQL или через [фабрики моделей](factories.md). Чтобы запустить только один seeder, передайте его `Name` команде `db:seed`. В этом примере seeder создаёт роли приложения по умолчанию.

```go
// database/seeders/roles.go
package seeders

import (
	"context"

	"go.laravel.com/db"
)

func roles(ctx context.Context) error {
	_, err := db.Table("roles").InsertOrIgnore(ctx,
		db.Values{"name": "admin"},
		db.Values{"name": "editor"},
		db.Values{"name": "viewer"},
	)

	return err
}
```

Если по столбцу `name` есть уникальный индекс, `InsertOrIgnore` пропускает строку, которая уже существует. При повторном запуске этого seeder дубликаты ролей не появятся.

Как и в [консольной команде](console.md), контекст `ctx` в seeder даёт доступ к остальным частям приложения. В seeder можно вызвать `config.From(ctx)` и `storage.From(ctx)`, а также работать с моделями.

```go
disk := storage.From(ctx)
```

<a name="where-seeders-live"></a>
### Где хранить seeder

В новых приложениях у каждого seeder свой файл в каталоге `database/seeders`, а все seeder перечислены в `All` в файле `database/seeders/seeders.go`. Чтобы добавить seeder, напишите его функцию и добавьте её в `All`. Команда `db:seed` запускает seeder в порядке списка, поэтому помещайте каждый seeder после тех, которые записывают нужные ему строки.

```go
// database/seeders/seeders.go
var All = []laravel.Seeder{
	{Name: "users", Run: users},
	{Name: "roles", Run: roles},
	{Name: "posts", Run: posts},
}
```

В новых приложениях этот список передаётся Laravel в файле `bootstrap/app.go`.

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Migrations: migrations.All,
	Seeders:    seeders.All,
}
```

Установленный [пакет](packages.md#seeders) может добавить свои seeder. Например, пакет для биллинга может добавить seeder с тарифами. Команда `db:seed` запускает seeder пакета перед вашими, поэтому в своих seeder можно использовать записанные пакетом строки.

<a name="using-model-factories"></a>
### Использование фабрик моделей

Вручную заполнять столбцы для десятков записей быстро надоедает. В seeder можно использовать [фабрики моделей](factories.md#using-factories-in-seeders), чтобы генерировать реалистичные тестовые данные. В примере ниже seeder использует фабрику `User` и фабрику `Post`, подобную той, что показана в руководстве по фабрикам. Он создаёт десять пользователей и по пять опубликованных постов для каждого.

```go
// database/seeders/posts.go
package seeders

import (
	"context"

	"app/database/factories"
)

func posts(ctx context.Context) error {
	published := factories.Post.State(factories.Published)

	_, err := factories.User.Has("posts", 5, published).CreateMany(ctx, 10)

	return err
}
```

Если при заполнении базы нужно вставить тысячи строк и получать их обратно в виде моделей не требуется, вызовите у фабрики [`InsertMany`](factories.md#inserting-many-rows) вместо `CreateMany`. Этот метод записывает много строк в каждом SQL-операторе вместо отдельной вставки для каждой модели.

<a name="calling-other-seeders"></a>
### Вызов других seeder

Если одному seeder нужны строки, которые записывает другой, сначала можно запустить второй. Вызовите `laravel.CallSeeder` и передайте полученный вашим seeder контекст `ctx` и имя другого seeder. Строки, которые он запишет, попадут в ту же транзакцию.

За один запуск `db:seed` каждый seeder выполняется не больше одного раза, даже если он указан в `All` и его вызывают другие seeder. Поэтому seeder может вызывать seeder, от которых зависит, без риска создать дубликаты. Например, `comments` вызывает seeder `posts`, поэтому даже при отдельном запуске `db:seed comments` будут посты, к которым можно добавить комментарии. Затем этот seeder распределяет триста комментариев между существующими пользователями и постами. Для этого он использует фабрику `Comment`, подобную той, что показана в [разделе о повторном использовании моделей](factories.md#recycling-models) руководства по фабрикам.

```go
// database/seeders/comments.go
package seeders

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/model"

	"app/database/factories"
	"app/models"
)

func comments(ctx context.Context) error {
	if err := laravel.CallSeeder(ctx, "posts"); err != nil {
		return err
	}

	users, err := model.Query[models.User]().Get(ctx)
	if err != nil {
		return err
	}

	posts, err := model.Query[models.Post]().Get(ctx)
	if err != nil {
		return err
	}

	return factories.Comment.Recycle(users, posts).InsertMany(ctx, 300)
}
```

Если вам нужен helper, который можно вызывать несколько раз с разными аргументами, например чтобы создать две команды разного размера, напишите обычную функцию вместо seeder. Пусть она принимает `ctx` и нужные значения. Вызывайте её из своих seeder. Её операции записи тоже попадут в транзакцию текущего запуска.

<a name="muting-model-events"></a>
### Отключение событий моделей

При заполнении базы данными для разработки обычно нежелательны побочные эффекты событий моделей, например отправка приветственных писем. Чтобы отключить [события моделей](models.md#muting-events) на всё время выполнения seeder, задайте для него `WithoutEvents: true` в файле `database/seeders/seeders.go`. Либо оберните отдельные операции записи в `event.Muted(ctx)`.

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"go.laravel.com/event"

	"app/database/factories"
)

func users(ctx context.Context) error {
	_, err := factories.User.CreateMany(event.Muted(ctx), 50)

	return err
}
```

[Hook](models.md#hooks) моделей по-прежнему выполняются, поэтому поля, которые задаёт hook `Creating`, например slug, всё равно получают значения. Чтобы отключить события и в вызываемых seeder, передайте `event.Muted(ctx)` в `laravel.CallSeeder`.

<a name="seeders-you-can-run-again"></a>
### Безопасный повторный запуск seeder

Если запустить seeder `users` из введения дважды, при втором запуске возникнет ошибка из-за уникального индекса по столбцу `email`. Тестовый пользователь уже существует. При локальной разработке этой ошибки можно избежать с помощью `migrate:fresh --seed`. Эта команда начинает с пустой базы. Если вы собираетесь запускать seeder в production, например чтобы добавить роли по умолчанию, предусмотрите безопасный повторный запуск. Используйте [`model.FirstOrCreate`](models.md#finding-or-creating-models), `model.UpdateOrCreate`, `model.Upsert` или `InsertOrIgnore`, как в примере с seeder `roles` выше.

Например, эта версия seeder `users` ищет тестового пользователя по адресу электронной почты и создаёт его из обоих наборов значений, только если подходящей строки нет.

```go
password, err := hash.Make(ctx, "password")
if err != nil {
	return err
}

_, _, err = model.FirstOrCreate[models.User](ctx,
	db.Values{"email": "test@example.com"},
	db.Values{"name": "Test User", "password": password},
)
```

Строки, которые нужны приложению ещё до обработки запросов, добавляйте через [миграцию](migrations.md). Тогда в каждую базу эти строки попадут один раз в рамках миграций, которые выполняются при каждом deploy.

<a name="running-seeders"></a>
## Запуск seeder

Выполните `db:seed`, чтобы запустить все seeder из `All`, или передайте имя seeder, чтобы запустить только его.

```shell
laravel db:seed
laravel db:seed posts
```

По завершении каждого seeder команда `db:seed` выводит его имя и время выполнения. Seeder, который [вызывает другой seeder](#calling-other-seeders), завершит работу после вызванного.

```text
◆ roles  2.1ms
◆ posts  118.0ms
◆ comments  41.6ms
◆ Database seeded.
```

Laravel выполняет каждый запуск `db:seed` в одной транзакции. Если любой seeder завершится ошибкой, Laravel откатит все изменения за этот запуск. В MySQL и MariaDB операторы, меняющие таблицу, например `TRUNCATE` или `CREATE TABLE`, приводят к досрочному commit транзакции. Поэтому строки, записанные до этих операторов, сохраняются.

Если из-за ограничений внешних ключей сложно подобрать порядок вставки, оберните операции записи в [`schema.WithoutForeignKeyConstraints`](schema.md#turning-foreign-key-checks-off). В PostgreSQL это действует только для внешних ключей, созданных с `.Deferrable()`.

<a name="seeding-after-migrating"></a>
### Заполнение базы данных после миграций

Чтобы одной командой пересоздать и заполнить базу данных для разработки, передайте `--seed` команде `migrate:fresh`. Чтобы запустить только один seeder, передайте `--seeder` с именем этого seeder. Команда `migrate` принимает те же опции.

```shell
laravel migrate:fresh --seed
laravel migrate:fresh --seeder posts
```

<a name="choosing-a-connection"></a>
### Выбор соединения

Seeder записывают данные в базу по умолчанию, если только вы не укажете другое [соединение](database.md#using-more-than-one-database) через `--database`. На время выполнения команды в `ctx` каждого seeder хранится транзакция для этого соединения, поэтому модели и запросы записывают данные через него.

```shell
laravel db:seed --database reporting
```

<a name="forcing-seeders-to-run-in-production"></a>
### Запуск seeder без подтверждения в production

Заполнение базы может изменить или заменить данные, поэтому `db:seed` в production запрашивает подтверждение. Передайте `--force`, чтобы выполнить команду без подтверждения, например в скрипте deploy. На сервере запускайте скомпилированный исполняемый файл приложения вместо `laravel`.

```shell
./app db:seed roles --force
```

<a name="seeding-in-tests"></a>
## Заполнение базы данных в тестах

О том, как запускать seeder для отдельного теста или один раз для каждой копии тестовой базы, читайте в [разделе о заполнении базы данных](testing.md#seeding-the-database) руководства по тестированию.
