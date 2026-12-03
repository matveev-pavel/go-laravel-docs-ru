# Cache

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Хранилище в базе данных](#the-database-store)
    - [Хранилище в Redis](#the-redis-store)
    - [Переключение между хранилищами при сбое](#the-failover-store)
    - [Использование нескольких хранилищ](#using-several-stores)
- [Работа с cache](#using-the-cache)
    - [Чтение значений](#retrieving-items)
    - [Чтение и сохранение значения](#retrieve-and-store)
    - [Возврат устаревшего значения при обновлении](#stale-while-revalidate)
    - [Сохранение значений](#storing-items)
    - [Счётчики](#counters)
    - [Удаление значений](#removing-items)
    - [Мемоизация чтения](#memoizing-reads)
- [Атомарные блокировки](#atomic-locks)
    - [Управление блокировками](#managing-locks)
    - [Управление блокировками между процессами](#managing-locks-across-processes)
    - [Продление блокировок](#refreshing-locks)
- [Logging](#logging)
- [Собственные хранилища cache](#cache-stores-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Некоторые операции в приложении могут занимать много времени или обходиться дорого. Например, на формирование отчёта уходит несколько секунд, а внешний API ограничивает частоту вызовов. Если данные меняются не при каждом запросе, их можно на время сохранить в cache. Тогда следующие запросы смогут прочитать сохранённое значение без повторного выполнения операции.

В Laravel у всех хранилищ cache один API. Можно начать с хранилища в памяти, а затем перейти на базу данных или Redis без изменений в коде приложения. В этом примере обработчик дашборда подсчитывает пользователей не чаще одного раза в 10 минут.

```go
package dashboard

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	users, err := cache.Remember(
		r,
		"users:count",
		10*time.Minute,
		func(ctx context.Context) (int, error) {
			return db.Table("users").Count(ctx)
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("%d users", users))
}
```

<a name="configuration"></a>
## Конфигурация

Переменная окружения `CACHE_STORE` задаёт хранилище по умолчанию для функций пакета `cache`. В Laravel есть несколько встроенных хранилищ.

| Хранилище | Где хранятся значения |
| --- | --- |
| `memory` | В памяти каждого процесса, пока он работает. Laravel использует это хранилище, если `CACHE_STORE` не задана. |
| `database` | В общей таблице [базы данных](database.md). Подробнее в разделе «[Хранилище в базе данных](#the-database-store)». |
| `redis` | На общем сервере [Redis](redis.md). Подробнее в разделе «[Хранилище в Redis](#the-redis-store)». |
| `failover` | В первом работающем хранилище из списка. Подробнее в разделе «[Переключение между хранилищами при сбое](#the-failover-store)». |
| `discard` | Нигде. При чтении значение никогда не находится, поэтому cache отключён. |

В новых приложениях выбрано хранилище `database`. Значения из cache, [блокировки](#atomic-locks) и [ограничения частоты](rate-limiting.md) общие для всех процессов и серверов.

```ini
CACHE_STORE=database
```

Хранилище `memory` подходит, если приложение работает на одном сервере и сохранять cache при перезапуске не нужно.

Laravel добавляет `CACHE_PREFIX` в начало каждого ключа cache, чтобы приложения с общим хранилищем не читали значения друг друга. По умолчанию префикс строится из имени приложения (например, `laravel_cache_`).

<a name="the-database-store"></a>
### Хранилище в базе данных

В хранилище `database` значения записываются в таблицу `cache`, а [атомарные блокировки](#atomic-locks) — в таблицу `cache_locks`. Миграция `create_cache_table` в вашем приложении создаёт обе таблицы через `cache.CreateTables(ctx)`. Запустите миграции перед использованием хранилища `database`.

```shell
laravel migrate
```

Чтобы добавить таблицы cache в существующее приложение, вызовите `cache.CreateTables(ctx)` в [миграции](migrations.md). Вызов создаст обе таблицы с именами из конфигурации (`DB_CACHE_TABLE` и `DB_CACHE_LOCK_TABLE`).

По умолчанию хранилище `database` использует базу данных из `DATABASE_URL`. Имена таблиц можно изменить через `DB_CACHE_TABLE` и `DB_CACHE_LOCK_TABLE`. Чтобы хранить cache в другой базе данных, добавьте соединение с ней в [`cfg.Database.Connections`](database.md#defining-more-connections) и укажите имя соединения в `DB_CACHE_CONNECTION`.

Блокировки хранятся в той же базе данных, что и значения из cache. Если хотите хранить блокировки в другой базе данных, тоже добавьте соединение с ней в `cfg.Database.Connections` и укажите его имя в `DB_CACHE_LOCK_CONNECTION`.

```ini
DB_CACHE_LOCK_CONNECTION=locks
```

Laravel удаляет строки с истёкшим временем жизни примерно раз в час, поэтому задача по расписанию не нужна. Чтобы удалить такие строки сразу, запустите `cache:prune`. Чтобы выбрать конкретное хранилище, передайте его имя. Без имени команда использует хранилище по умолчанию.

```shell
laravel cache:prune
laravel cache:prune database
```

> [!NOTE]
> Если вы пишете в cache внутри [транзакции](database.md#transactions) в базе данных хранилища, эти записи входят в транзакцию и при её сбое откатываются. Чтобы запись в cache не зависела от ваших транзакций, укажите другую базу данных для cache через `DB_CACHE_CONNECTION`. [Блокировки](#atomic-locks) действуют вне ваших транзакций, поэтому другие запросы видят блокировку сразу после захвата, а откат её не снимает. SQLite допускает только одну операцию записи за раз, поэтому в нём блокировки тоже входят в транзакцию. Захват блокировки вне транзакции потребовал бы дождаться её окончания.

<a name="the-redis-store"></a>
### Хранилище в Redis

Хранилище `redis` хранит значения через [соединение с Redis](redis.md#configuration) `cache`. Это соединение использует базу данных 1, если не задана переменная `REDIS_CACHE_DB`. Для блокировок используется соединение `default`. Хранилище также работает с Valkey, в том числе с управляемым Valkey в [Laravel Cloud](https://laravel.com/cloud). Настроив соединения Redis, выберите хранилище `redis` в файле `.env`.

```ini
CACHE_STORE=redis
```

Чтобы использовать другие соединения Redis для значений или блокировок, укажите имена соединений в `REDIS_CACHE_CONNECTION` и `REDIS_CACHE_LOCK_CONNECTION`. Redis сам удаляет ключи с истёкшим временем жизни, поэтому отдельная очистка не нужна.

> [!WARNING]
> При очистке хранилища `redis` удаляются все ключи в базе данных Redis, которую использует соединение `cache`, независимо от префикса. Выделите для соединения `cache` отдельную базу данных Redis, как в конфигурации по умолчанию, и храните свои ключи Redis в другой базе.

<a name="the-failover-store"></a>
### Переключение между хранилищами при сбое

Если основное хранилище cache становится недоступным, любой запрос, который читает из него или пишет в него, завершается ошибкой. Хранилище `failover` пробует хранилища по порядку и переходит к следующему при сбое операции. Список задаётся в `CACHE_FAILOVER_STORES`, по умолчанию это `database,memory`.

```ini
CACHE_STORE=failover
CACHE_FAILOVER_STORES=redis,database
```

Когда хранилище начинает выдавать ошибки, Laravel записывает предупреждение в log. При переключении значения не копируются между хранилищами. Для [атомарных блокировок](#atomic-locks) переключения не происходит. Они всегда используют первое хранилище в списке. Пока оно недоступно, попытка захвата блокировки корректно завершается ошибкой.

<a name="using-several-stores"></a>
### Использование нескольких хранилищ

Большинству приложений достаточно хранилища, заданного в `CACHE_STORE`. Иногда нужно ещё одно хранилище, например для отчётов в базе данных, когда всё остальное хранится в Redis. Передайте имя хранилища в `cache.Named`. Вызов вернёт `*cache.Cache` с методом для каждой функции на этой странице.

```go
reports := cache.Named(r, "database")

total, err := reports.Remember[int](
	r,
	"reports:total",
	time.Hour,
	func(ctx context.Context) (int, error) {
		return db.Table("orders").Count(ctx)
	},
)
```

Имя для `cache.Named` можно взять из [таблицы хранилищ](#configuration). Можно также указать имя [собственного хранилища](#cache-stores-of-your-own) или хранилища, которое добавил [пакет](packages.md). Если указать несуществующее хранилище или выбрать `database` в приложении без базы данных, возникнет паника. В сообщении будет указано, что исправить.

<a name="using-the-cache"></a>
## Работа с cache

Функции пакета `cache` (`Get`, `Remember` и остальные) принимают первым аргументом `context.Context` и по нему определяют, с cache какого приложения работать. В обработчике передайте запрос `r`. В [job из queue](queues.md), [listener события](events.md) и [консольной команде](console.md) передайте полученный `ctx`. Один и тот же код работы с cache подходит для всех этих случаев.

Если нужно обращаться к cache в горутине, которая продолжит работу после завершения запроса, запустите её через [`r.Background`](context.md#background-work) вместо оператора `go`. Используйте контекст, который получит ваша функция.

<a name="retrieving-items"></a>
### Чтение значений

Используйте `cache.Get`, чтобы получить значение указанного в квадратных скобках типа. Go не может вывести тип по ключу, поэтому скобки обязательны. `Get` возвращает `false`, если ключа нет или его время жизни истекло. Проверить, есть ли значение по ключу, можно через `cache.Has`.

```go
name, ok, err := cache.Get[string](r, "user:42:name")

cached, err := cache.Has(r, "user:42:name")
```

Чтобы одним вызовом прочитать значение и удалить его из cache, используйте `cache.Pull`. Такой вызов пригодится, например, если код приглашения должен сработать только один раз.

```go
code, ok, err := cache.Pull[string](r, "invitation:42:code")
```

Чтобы прочитать значения по нескольким ключам за один вызов, используйте `cache.Many`. Функция возвращает map, в которой каждому найденному ключу соответствует его значение. Ключей без значений в ней нет.

```go
names, err := cache.Many[string](r, "user:1:name", "user:2:name")
```

<a name="retrieve-and-store"></a>
### Чтение и сохранение значения

Часто нужно прочитать значение из cache, а если его там нет — вычислить. `cache.Remember` делает и то и другое за один вызов. Если значение есть в cache, функция его вернёт. Иначе она вызовет вашу функцию и сохранит её результат на указанное время. В этом примере заголовки опубликованных постов сохраняются в cache на час.

```go
titles, err := cache.Remember(r, "posts:titles", time.Hour, func(ctx context.Context) ([]string, error) {
	return db.Table("posts").WhereNotNull("published_at").Pluck[string](ctx, "title")
})
```

Если ваша функция возвращает ошибку, `Remember` вернёт её и ничего не сохранит в cache.

Если несколько запросов одновременно не находят значение в cache, каждый вызывает функцию. Если работу должен выполнять только один запрос за раз, используйте [атомарную блокировку](#atomic-locks).

<a name="stale-while-revalidate"></a>
### Возврат устаревшего значения при обновлении

С `Remember` первый запрос, обнаруживший значение с истёкшим временем жизни, ждёт, пока ваша функция вычислит его заново. При медленных запросах к базе данных или вызовах API `cache.Flexible` позволяет избежать ожидания. Функция сразу возвращает устаревшее значение и обновляет его в фоне. Сначала передайте время, в течение которого значение считается актуальным, затем общее время, в течение которого Laravel может его возвращать.

```go
posts, err := cache.Flexible(
	r,
	"posts:count",
	5*time.Minute,
	10*time.Minute,
	func(ctx context.Context) (int, error) {
		return db.Table("posts").Count(ctx)
	},
)
```

Первые 5 минут `Flexible` просто возвращает значение из cache. Между 5-й и 10-й минутами функция сразу возвращает устаревшее значение и вызывает вашу функцию в новой горутине, чтобы обновить его. Запрос при этом не ждёт. Через 10 минут время жизни значения истекает. При следующем запросе `Flexible` дождётся результата вашей функции, как это делает `Remember`.

Фоновый вызов может завершиться уже после отправки ответа, поэтому он получает контекст, который не отменяется при завершении запроса. Для работы внутри функции используйте этот `ctx` вместо запроса. Если фоновый вызов завершится ошибкой, Laravel запишет её в log и продолжит возвращать устаревшее значение.

<a name="storing-items"></a>
### Сохранение значений

Чтобы сохранить значение на заданное время, используйте `cache.Put`. Для каждого значения в cache нужно задать время жизни. Для значений, которые редко меняются, задавайте большее время жизни.

```go
err := cache.Put(r, "user:42:name", "Taylor", 10*time.Minute)

err = cache.Put(r, "settings", map[string]string{"theme": "dark"}, 24*time.Hour)
```

Значения хранятся в JSON. Можно сохранить любое значение, которое `encoding/json` умеет кодировать, и прочитать его, указав любой тип, в который этот пакет может декодировать значение. Если `Get` найдёт значение, которое не декодируется в запрошенный тип, функция вернёт ошибку вместо `false`. Функции `Remember` и `Flexible` считают такое значение отсутствующим и вычисляют его заново. Поэтому приложение продолжит работать и после deploy, при котором изменились поля структуры.

С помощью `cache.Add` можно записать значение, только если ключ ещё не занят. Laravel проверяет наличие значения и записывает его за один шаг. `Add` возвращает `true`, если значение сохранено, и `false`, если другой запрос записал его первым.

```go
started, err := cache.Add(r, "report:monthly:started", true, 10*time.Minute)
if err != nil {
	return web.Fail(err)
}
if started {
	// This request generates the report...
}
```

Чтобы сохранить несколько пар «ключ — значение» с одинаковым временем жизни, используйте `cache.PutMany`. Чтобы задать новое время жизни существующему ключу без перезаписи значения, используйте `cache.Touch`. `Touch` сообщает, было ли по ключу значение.

```go
err := cache.PutMany(r, map[string]any{
	"user:1:name": "Taylor",
	"user:2:name": "Abigail",
}, 10*time.Minute)

touched, err := cache.Touch(r, "report:monthly", 30*time.Minute)
```

<a name="counters"></a>
### Счётчики

Используйте `cache.IncrementOrAdd`, чтобы увеличить целочисленный счётчик и получить его новое значение. Если счётчика ещё нет, `IncrementOrAdd` создаст его с указанным значением и временем жизни. В примере подсчитываются запросы клиента в пределах минутного интервала.

```go
hits, err := cache.IncrementOrAdd(r, "hits:"+r.IP(), 1, time.Minute)
```

`cache.Increment` меняет значение существующего счётчика, сохраняя его время жизни, и возвращает `false`, если ключа нет. Чтобы уменьшить значение счётчика, передайте отрицательное число.

```go
visits, ok, err := cache.Increment(r, "visits", 1)

remaining, ok, err := cache.Increment(r, "credits", -1)
```

<a name="removing-items"></a>
### Удаление значений

Чтобы удалить один ключ, используйте `cache.Forget`. Чтобы удалить все значения из хранилища, используйте `cache.Flush`.

```go
err := cache.Forget(r, "user:42:name")

err = cache.Flush(r)
```

Командой `cache:clear` можно очистить хранилище по умолчанию или указать имя нужного хранилища.

```shell
laravel cache:clear
laravel cache:clear database
```

У каждого запущенного процесса своё хранилище `memory`, поэтому `cache:clear` не может очистить хранилище `memory` работающего веб-сервера. Чтобы очистить хранилище `memory`, перезапустите сервер.

> [!WARNING]
> При очистке `CACHE_PREFIX` игнорируется. Очистка хранилища `database` удаляет все записи из таблицы cache, включая значения, записанные другими приложениями с той же таблицей.

<a name="memoizing-reads"></a>
### Мемоизация чтения

Если в одном запросе один и тот же ключ cache читают несколько раз (например, когда одно значение настройки нужно middleware, макету и обработчику), `cache.Memo` избавляет от повторных обращений к хранилищу. Функция возвращает хранилище по умолчанию с мемоизацией. Каждое прочитанное значение остаётся в памяти до конца текущего запроса.

```go
settings := cache.Memo(r)

theme, ok, err := settings.Get[string](r, "settings:theme") // Reads the store...
theme, ok, err = settings.Get[string](r, "settings:theme")  // Served from memory...
```

Все вызовы `cache.Memo(r)` в рамках одного запроса используют одни и те же значения в памяти. Даже если один ключ нужен и middleware, и обработчику, к хранилищу за ним обратятся только один раз. Чтобы включить мемоизацию для другого хранилища, вызовите у него `Memo`, как в `cache.Named(r, "database").Memo()`. При записи или удалении ключа его копия сбрасывается, поэтому запрос всегда видит собственные изменения.

<a name="atomic-locks"></a>
## Атомарные блокировки

Атомарные блокировки позволяют согласовать работу так, чтобы критический участок кода выполнял только один процесс за раз. Например, это может быть формирование ресурсоёмкого отчёта, который одновременно запросили несколько пользователей. Блокировки в хранилищах `database` и `redis` общие для всех процессов и серверов. Блокировки в хранилище `memory` действуют только в пределах одного процесса, а хранилище `discard` не ограничивает доступ с помощью блокировок.

<a name="managing-locks"></a>
### Управление блокировками

Передайте в `cache.Lock` имя блокировки и максимальное время её удержания. `Run` пытается захватить блокировку. Если это удаётся, метод запускает вашу функцию и автоматически освобождает блокировку, когда функция возвращает управление или вызывает панику. В этом примере, если запрос поступит во время формирования отчёта, он получит сообщение, а отчёт не будет формироваться второй раз.

```go
package reports

import (
	"context"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/web"
)

func Generate(r *web.Request) *web.Response {
	lock := cache.Lock(r, "reports", 10*time.Second)

	acquired, err := lock.Run(r, func(ctx context.Context) error {
		// Generate the report...
		return nil
	})
	if err != nil {
		return web.Fail(err)
	}
	if !acquired {
		return web.Text("The report is already being generated.")
	}

	return web.Text("Report generated.")
}
```

Если блокировка недоступна, можно дождаться её с помощью `BlockRun`. Передайте время ожидания и функцию, которую нужно выполнить. Если захватить блокировку за это время не удалось, `BlockRun` возвращает `*cache.LockTimeoutError`. Когда вы передаёте эту ошибку в `web.Fail`, Laravel формирует ответ с кодом состояния `423 Locked`.

```go
lock := cache.Lock(r, "reports", 10*time.Second)
err := lock.BlockRun(r, 5*time.Second, func(ctx context.Context) error {
	// Lock acquired after waiting up to 5 seconds...
	return nil
})
if err != nil {
	return web.Fail(err)
}
```

Чтобы управлять захватом и освобождением блокировки самостоятельно, например при [продлении блокировки](#refreshing-locks) или её освобождении в другом процессе, вызовите `Acquire` или `Block` в паре с `defer lock.Release(r)`.

Чтобы самостоятельно обработать тайм-аут, например попросить пользователя повторить попытку позже, проверьте ошибку через `errors.AsType`.

```go
if _, ok := errors.AsType[*cache.LockTimeoutError](err); ok {
	// Unable to acquire the lock...
}
```

Если блокировка защищает [транзакцию базы данных](database.md#transactions), захватите её до начала транзакции. Тогда блокировка будет освобождена только после commit транзакции.

> [!WARNING]
> Если вы захватываете блокировки вручную через `Acquire` или `Block`, освобождайте каждую из них через `Release` (или лучше используйте `Run` и `BlockRun`, которые освобождают блокировки автоматически). Если блокировку не освободить, она будет действовать, пока не истечёт её время жизни. Задайте время с запасом на всю защищённую операцию или [продлевайте](#refreshing-locks) блокировку по мере выполнения работы.

<a name="managing-locks-across-processes"></a>
### Управление блокировками между процессами

Иногда блокировку нужно захватить в одном процессе, а освободить в другом. Например, захватить в обработчике, а освободить по завершении [job из queue](queues.md). `Owner` возвращает token, по которому можно определить владельца блокировки. Передайте этот token в job.

```go
package podcasts

import (
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
)

func Process(r *web.Request) *web.Response {
	podcastID, err := r.PathInt("podcast")
	if err != nil {
		return web.Fail(err)
	}

	lock := cache.Lock(r, "processing", 2*time.Minute)

	acquired, err := lock.Acquire(r)
	if err != nil {
		return web.Fail(err)
	}
	if acquired {
		job := jobs.ProcessPodcast{PodcastID: podcastID, Owner: lock.Owner()}

		if _, err := queue.Dispatch(r, job); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

Внутри job восстановите блокировку, передав в `cache.RestoreLock` token владельца, а затем освободите её.

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/cache"
)

type ProcessPodcast struct {
	PodcastID int64
	Owner     string
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	// Process the podcast...

	_, err := cache.RestoreLock(ctx, "processing", j.Owner).Release(ctx)

	return err
}
```

Чтобы освободить блокировку независимо от того, кто сейчас её держит, вызовите `ForceRelease`.

```go
err := cache.RestoreLock(r, "processing", "").ForceRelease(r)
```

<a name="refreshing-locks"></a>
### Продление блокировок

Для долгой работы захватите блокировку на короткое время и продлевайте её по мере выполнения работы, чтобы не гадать заранее, сколько времени понадобится. `Refresh` отсчитывает исходное время жизни блокировки заново с момента вызова и возвращает `false`, если блокировка захвачена другим владельцем.

```go
lock := cache.Lock(r, "yearly-reports", time.Minute)

acquired, err := lock.Acquire(r)
if err != nil {
	return web.Fail(err)
}
if !acquired {
	return web.Text("The reports are already being generated.")
}
defer lock.Release(r)

for month := 1; month <= 12; month++ {
	refreshed, err := lock.Refresh(r)
	if err != nil {
		return web.Fail(err)
	}
	if !refreshed {
		return web.Text("Another process took over the reports.")
	}

	// Generate the month's report...
}
```

Если время жизни блокировки истекло и никто другой за это время её не захватил, `Refresh` снова захватывает её и возвращает `true`. Пока блокировка была свободна, другой процесс мог выполнить часть работы. Поэтому продлевайте блокировку перед каждым шагом.

У восстановленной блокировки нет сведений об исходном времени жизни. Чтобы её продлить, воспользуйтесь `RefreshFor` (`RefreshFor(ctx, 2*time.Minute)`).

<a name="logging"></a>
## Logging

При каждом чтении, записи или удалении ключа cache добавляет запись уровня `debug` в [log](logging.md). В записи есть имя хранилища и ключ без `CACHE_PREFIX`. Сами значения в неё не попадают. Если запись сделана во время запроса, в ней есть ID запроса, по которому можно найти все ключи, прочитанные этим запросом. Чтобы видеть эти записи, задайте уровень log `debug`.

```ini
LOG_LEVEL=debug
```

| Сообщение | Когда появляется |
| --- | --- |
| `cache hit` | При чтении найдено значение. |
| `cache missed` | При чтении значение не найдено. |
| `cache written` | Сохранено значение или изменился счётчик. |
| `cache forgotten` | Удалён ключ. |
| `cache flushed` | Очищено хранилище. |

<a name="cache-stores-of-your-own"></a>
## Собственные хранилища cache

Если для бэкенда нет встроенного хранилища (например, для Memcached), реализуйте интерфейс `cache.Store`, чтобы сохранять в нём значения из cache. Достаточно, чтобы ваше хранилище сохраняло данные по ключам в виде байтов. Laravel сам кодирует значения в JSON, добавляет префиксы к ключам, учитывает время жизни значений и ведёт log.

```go
type Store interface {
	Get(ctx context.Context, key string) ([]byte, error)
	Put(ctx context.Context, key string, value []byte, ttl time.Duration) error
	CompareAndSwap(ctx context.Context, key string, old, value []byte, ttl time.Duration) (bool, error)
	Increment(ctx context.Context, key string, by int64) (int64, bool, error)
	Forget(ctx context.Context, key string) error
	Flush(ctx context.Context) error
	AcquireLock(ctx context.Context, name, owner string, ttl time.Duration) (bool, error)
	ReleaseLock(ctx context.Context, name, owner string) (bool, error)
	LockOwner(ctx context.Context, name string) (string, error)
}
```

В комментарии к каждому методу описано, что он должен делать. `CompareAndSwap` должен проверять и записывать значение за один шаг, потому что от этого зависят `Add` и [ограничение частоты](rate-limiting.md). Если бэкенд умеет читать и записывать значения по нескольким ключам за одно обращение, можно также реализовать методы `GetMany` и `PutMany` из `cache.ManyStore`. Тогда `cache.Many` и `cache.PutMany` будут их использовать. Если бэкенд хранит значения с истёкшим временем жизни до явного удаления, реализуйте метод `Prune` из `cache.PruningStore`. Его будет вызывать `cache:prune`.

Зарегистрируйте хранилище под выбранным именем в опции `Register` файла `bootstrap/app.go`. В этом примере `stores` — собственный пакет с реализацией хранилища Memcached.

```go
return laravel.Options{
	// ...

	Register: func(app *laravel.Registrar) error {
		app.CacheStore("memcached", stores.NewMemcachedStore(
			app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		))

		return nil
	},
}
```

[Пакет](packages.md#what-a-package-can-add) регистрирует хранилище так же. В своём методе `Register` он вызывает `app.CacheStore`. Затем выберите хранилище в файле `.env`.

```ini
CACHE_STORE=memcached
```

Имя можно использовать везде, где принимается имя хранилища, в том числе в `cache.Named(r, "memcached")` и `CACHE_FAILOVER_STORES=memcached,memory`. Если дать хранилищу имя встроенного хранилища, например `redis`, оно заменит встроенное.

<a name="testing"></a>
## Тестирование

В тестах используется хранилище `memory`, как описано в разделе «[Настройка тестов](testing.md#configuring-your-tests)». Каждый тест запускается со своим приложением и начинает работу с пустым cache. `client.Context()` передаёт приложение теста в контексте. В тестах этот контекст можно передать в любую функцию пакета `cache`.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/cache"

	"app/tests"
)

func TestReportsAreCached(t *testing.T) {
	client := tests.New(t)

	client.Get("/reports/monthly").AssertOK()

	cached, err := cache.Has(client.Context(), "report:monthly")
	if err != nil || !cached {
		t.Errorf("the monthly report isn't cached (%v)", err)
	}
}
```

Время жизни значений в cache отсчитывается по часам приложения. Чтобы сразу проверить, что произойдёт после истечения времени жизни значения, [переведите время](testing.md#time-travel) (`client.Travel(2 * time.Hour)`).
