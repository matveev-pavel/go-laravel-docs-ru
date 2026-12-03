# Redis

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Кластеры](#clusters)
- [Выполнение команд](#running-commands)
    - [Выбор соединения](#choosing-a-connection)
    - [Другие команды и типы возвращаемых значений](#other-commands-and-return-types)
- [Конвейеры и транзакции](#pipelines-and-transactions)
    - [Скрипты Lua](#lua-scripts)
- [Публикация и подписка](#pubsub)
- [Блокирующие команды](#blocking-commands)
- [Обрыв соединения](#lost-connections)
- [Добавление соединений во время выполнения](#adding-connections-at-runtime)

<a name="introduction"></a>
## Введение

[Redis](https://redis.io) — хранилище пар «ключ — значение» с открытым исходным кодом. Оно держит данные в оперативной памяти и поддерживает строки, хеши, списки, множества и отсортированные множества. Redis хорошо подходит для общих счётчиков, таблиц лидеров и распределённых блокировок, когда приложение работает на нескольких серверах. Именованные соединения с Redis в Laravel настраиваются по тому же принципу, что и [соединения с базой данных](database.md). Для каждого соединения Laravel предоставляет клиент [go-redis](https://redis.uptrace.dev).

Через клиент выполняются все команды, конвейеры и скрипты Redis, а также обслуживаются подписки. Те же соединения позволяют хранить в Redis данные [cache](cache.md#the-redis-store), [сессий](session.md#redis-sessions) и [queue](queues.md#redis).

<a name="configuration"></a>
## Конфигурация

Настройки Redis для приложения задаются в `cfg.Redis.Connections`. Они подходят и для Valkey, в том числе для управляемого сервиса Laravel Valkey в [Laravel Cloud](https://laravel.com/cloud). В новом приложении два соединения: `default` для большей части кода и `cache` для хранилища cache. Оба соединения считывают одни и те же переменные окружения. Значения по умолчанию рассчитаны на локальный сервер Redis.

| Соединение | URL | База данных по умолчанию |
| --- | --- | --- |
| `default` | `REDIS_URL` или `redis://127.0.0.1:6379` | `REDIS_DB` или 0 |
| `cache` | `REDIS_URL` или `redis://127.0.0.1:6379` | `REDIS_CACHE_DB` или 1 |

У cache своя база данных, поэтому его очистка не удаляет данные приложения. Если указать номер базы в URL, например `2` в `redis://redis.internal:6379/2`, эта база будет общей для обоих соединений. Указывайте номер в URL, только если хотите использовать одну базу на оба соединения.

В URL также задаются схема, хост и, при необходимости, учётные данные. С `redis://` клиент подключается по TCP, с `rediss://` — по TLS, а с `unix:///run/redis.sock` — через сокет Unix.

```ini
REDIS_URL=rediss://app:secret@redis.internal:6380
```

Для символов со специальным значением в URL, например `@`, `:`, `/` и `#`, используйте процентное кодирование. Так пароль `p@ss` превращается в `p%40ss`.

Если помимо `default` и `cache` вам нужно ещё одно соединение с Redis, добавьте его в `cfg.Redis.Connections` в [функции `Configure`](configuration.md#changing-laravels-configuration), которую вы задаёте в опциях приложения в `bootstrap/app.go`. В примере ниже добавляется соединение `reports` для базы данных 2.

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["reports"] = config.RedisConnection{
		URL: env.String("REDIS_REPORTS_URL", "redis://reports.internal:6379"),
		DB:  2,
	}
}
```

По умолчанию тайм-аут подключения и тайм-аут ожидания ответа составляют по 5 секунд. Любой из них можно поменять в строке запроса URL, например через `?read_timeout=10s`. Там же можно задать другие параметры клиента, например `pool_size=20`.

> [!WARNING]
> У ключей queue, например `queues:{default}`, и у ключей, которые вы записываете сами, нет префикса приложения. Если окружения production и staging используют один сервер Redis, задайте каждому свои базы данных через `REDIS_DB` и `REDIS_CACHE_DB`. Иначе queue worker одного окружения будут выполнять job другого.

<a name="clusters"></a>
### Кластеры

Если приложение использует [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/), перечислите один или несколько узлов для первоначального подключения в поле `Cluster` вместо `URL`. Клиент сам обнаружит остальные узлы и определит топологию кластера.

```go
cfg.Redis.Connections["sessions"] = config.RedisConnection{
	Cluster: []string{"redis://10.0.0.1:6379", "redis://10.0.0.2:6379"},
}
```

Для всех узлов используются учётные данные и параметры строки запроса первого узла. Redis Cluster поддерживает только базу данных 0. Если задать `DB` для соединения с кластером, возникнет ошибка. Для команд с несколькими ключами и для транзакций все задействованные ключи должны находиться в одном хеш-слоте. Поэтому группируйте связанные ключи с помощью хеш-тега, как в `{user:42}:name` и `{user:42}:email`.

<a name="running-commands"></a>
## Выполнение команд

Передайте контекст в `redis.Default`, чтобы получить клиент для соединения по умолчанию. У клиента есть метод для каждой команды Redis. В обработчике передавайте запрос как контекст. Каждый метод тоже принимает контекст и возвращает объект команды. Метод `Result` у этого объекта дожидается ответа. В примере ниже обработчик увеличивает счётчик просмотров поста и возвращает новое значение.

```go
package posts

import (
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

func View(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	views, err := redis.Default(r).Incr(r, fmt.Sprintf("post:%d:views", id)).Result()
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(views)
}
```

Вне обработки запроса, например в [консольной команде](console.md) или в [job](queues.md), передавайте контекст `ctx`, который получает ваш метод `Run` или `Handle`.

Для ответов на команды Redis используются типы Go, например `string` для `Get`, `[]string` для `LRange`, `int64` для `Incr` и `map[string]string` для `HGetAll`. При обращении к отсутствующему списку или хешу вы получите пустую коллекцию. Если же передать отсутствующий ключ в `Get`, метод вернёт ошибку `redis.Nil`. Если ключа может не быть, проверяйте эту ошибку.

```go
name, err := redis.Default(r).Get(r, "user:42:name").Result()
if errors.Is(err, redis.Nil) {
	name = "Guest"
} else if err != nil {
	return web.Fail(err)
}
```

Чтобы ключ удалялся автоматически, передайте время жизни в `Set`, как в `Set(r, "report:42", data, 10*time.Minute)`, или вызовите `Expire`. Передайте `0` в `Set`, чтобы ключ хранился, пока вы его не удалите.

Redis хранит значения в виде строк, поэтому структурированные данные перед сохранением нужно кодировать самостоятельно. В примере ниже обработчики сохраняют и читают настройки пользователя в формате JSON.

```go
package preferences

import (
	"encoding/json/v2"
	"errors"
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

type Preferences struct {
	Theme string `json:"theme"`
}

func Update(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	preferences, err := r.Bind[Preferences]()
	if err != nil {
		return web.Fail(err)
	}

	data, err := json.Marshal(preferences)
	if err != nil {
		return web.Fail(err)
	}

	key := fmt.Sprintf("user:%d:preferences", id)
	if err := redis.Default(r).Set(r, key, data, 0).Err(); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	data, err := redis.Default(r).Get(r, fmt.Sprintf("user:%d:preferences", id)).Bytes()
	if errors.Is(err, redis.Nil) {
		return web.JSON(Preferences{Theme: "light"})
	} else if err != nil {
		return web.Fail(err)
	}

	var preferences Preferences
	if err := json.Unmarshal(data, &preferences); err != nil {
		return web.Fail(err)
	}

	return web.JSON(preferences)
}
```

Если не хотите кодировать значения самостоятельно, храните их в [cache](cache.md), который сделает это за вас.

<a name="choosing-a-connection"></a>
### Выбор соединения

Для доступа к соединению по умолчанию вызовите `redis.Default`. Для другого настроенного соединения передайте его имя в `redis.Connection`.

```go
reports := redis.Connection(r, "reports")

if err := reports.HSet(r, "report:42", "status", "done").Err(); err != nil {
	return web.Fail(err)
}
if err := reports.Expire(r, "report:42", time.Hour).Err(); err != nil {
	return web.Fail(err)
}
```

Вызовы с одним именем возвращают один и тот же клиент. У клиента есть пул соединений, общий для всех запросов. Получайте клиент по мере необходимости, не храните его в полях структур и не закрывайте. Если передать в `redis.Connection` имя, которого нет в `cfg.Redis.Connections`, возникнет паника. Laravel подключается к Redis только при выполнении первой команды. До её выполнения ошибки подключения не возникнут.

<a name="other-commands-and-return-types"></a>
### Другие команды и типы возвращаемых значений

Чтобы преобразовать ответ в другой тип, например получить последовательность байтов или число, вызовите `Bytes`, `Int` или `Bool` вместо `Result`.

```go
avatar, err := redis.Default(r).Get(r, "avatar:42").Bytes()
```

Если у клиента нет метода для нужной команды, передайте команду и её аргументы в `Do`, затем прочитайте ответ через `Text`, `Int64`, `Slice` или другой метод возвращённого объекта.

```go
info, err := redis.Default(r).Do(r, "CLIENT", "INFO").Text()
```

<a name="pipelines-and-transactions"></a>
## Конвейеры и транзакции

Когда нужно отправить в Redis сразу много команд, используйте `Pipelined`. Так вы отправите команды и получите ответы за один обмен с сервером, без ожидания ответа на каждую команду по отдельности. Redis выполняет команды конвейера по порядку, но между ними могут выполняться команды других клиентов.

Функция, которую вы передаёте конвейеру, получает `redis.Pipeliner`. Пакет `redis` из Laravel реэкспортирует этот тип, поэтому отдельный импорт не нужен. В примере ниже метод `Run` консольной команды сбрасывает счётчики просмотров у тысячи постов.

```go
func (*ResetViews) Run(ctx context.Context, c *console.Console) error {
	_, err := redis.Default(ctx).Pipelined(ctx, func(pipe redis.Pipeliner) error {
		for id := 1; id <= 1000; id++ {
			pipe.Set(ctx, fmt.Sprintf("post:%d:views", id), 0, 0)
		}

		return nil
	})

	return err
}
```

Если команды должны выполняться атомарно, без команд других клиентов между ними, используйте `TxPipelined`. Этот метод отправляет все команды одним блоком `MULTI` / `EXEC`. К моменту возврата из `TxPipelined` в объекте каждой команды уже есть её ответ.

```go
var userVisits, totalVisits *redis.IntCmd

_, err := redis.Default(r).TxPipelined(r, func(tx redis.Pipeliner) error {
	userVisits = tx.Incr(r, "user_visits")
	totalVisits = tx.Incr(r, "total_visits")

	return nil
})
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]int64{"user": userVisits.Val(), "total": totalVisits.Val()})
```

Redis выполняет все команды транзакции вместе после получения всего блока. Поэтому команда не может прочитать результат команды, выполненной ранее в той же транзакции. Если нужно выполнить разные действия в зависимости от промежуточных значений, используйте скрипт Lua.

<a name="lua-scripts"></a>
### Скрипты Lua

Скрипты Lua выполняются атомарно на сервере Redis и позволяют читать значения и ветвиться по результатам. Определите скрипт один раз через `redis.NewScript`, затем вызовите его метод `Run` и передайте клиент, имена ключей (в Lua они доступны как `KEYS`) и дополнительные аргументы, если они есть (доступны как `ARGV`). Скрипт в примере увеличивает первый счётчик и, если его новое значение больше пяти, увеличивает второй.

```go
var countVisit = redis.NewScript(`
local counter = redis.call("incr", KEYS[1])

if counter > 5 then
	redis.call("incr", KEYS[2])
end

return counter
`)

counter, err := countVisit.Run(r, redis.Default(r), []string{"first-counter", "second-counter"}).Int64()
```

Подробнее о том, как писать скрипты, читайте в [документации Redis по скриптам Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/).

<a name="pubsub"></a>
## Публикация и подписка

Механизм публикации и подписки в Redis позволяет одному процессу рассылать сообщения любому числу подписанных процессов. Например, обработчик может опубликовать событие при отправке заказа, и его получит каждый процесс, подписанный на канал `orders`. Метод `Publish` отправляет строку или байты, поэтому структуру сначала нужно закодировать в JSON.

```go
type OrderShipped struct {
	ID int64 `json:"id"`
}

message, err := json.Marshal(OrderShipped{ID: 42})
if err != nil {
	return web.Fail(err)
}

if err := redis.Default(r).Publish(r, "orders", message).Err(); err != nil {
	return web.Fail(err)
}
```

Вызов `Subscribe` открывает выделенное соединение, по которому приходят сообщения, и передаёт их в канал Go. Подписчик ждёт сообщения, пока его не остановят, поэтому запускайте его в [консольной команде](console.md), контекст которой завершается при нажатии Ctrl+C.

```go
func (*WatchOrders) Run(ctx context.Context, c *console.Console) error {
	subscription := redis.Default(ctx).Subscribe(ctx, "orders")
	defer subscription.Close()

	messages := subscription.Channel()
	for {
		select {
		case <-ctx.Done():
			return nil
		case message := <-messages:
			var order OrderShipped
			if err := json.Unmarshal([]byte(message.Payload), &order); err != nil {
				return err
			}

			// Handle the shipped order...
		}
	}
}
```

В каждом сообщении есть следующие поля.

| Поле | Содержимое |
| --- | --- |
| `Channel` | Канал, в котором опубликовали сообщение |
| `Pattern` | Шаблон, которому соответствует канал при подписке по шаблону, или пустая строка |
| `Payload` | Опубликованное сообщение в виде строки |

Чтобы подписаться сразу на несколько каналов, передайте несколько имён, как в `Subscribe(ctx, "orders", "refunds")`. Чтобы подписаться на все каналы, подходящие под glob-шаблон, вызовите `PSubscribe(ctx, "users.*")`. При закрытии подписки клиент отписывается от каналов и закрывает её соединение.

Если соединение, по которому работает подписка, оборвётся, клиент подключится заново. Redis не буферизует сообщения для отключившегося подписчика, поэтому сообщения, опубликованные во время переподключения, теряются. Для гарантированной доставки используйте [queue](queues.md).

<a name="blocking-commands"></a>
## Блокирующие команды

Блокирующая команда, например `BLPOP`, ждёт появления значения. Пока команда ждёт, она занимает одно соединение из пула клиента. Другие запросы выполняют команды на остальных соединениях пула, так что отдельное соединение открывать не нужно.

В примере ниже worker ждёт до 5 секунд, пока в списке `uploads` появится элемент. Он возвращает имя списка и элемент, а при истечении времени ожидания — `redis.Nil`.

```go
upload, err := redis.Default(ctx).BLPop(ctx, 5*time.Second, "uploads").Result()
```

Блокирующая команда ждёт столько, сколько вы указали, даже если это дольше тайм-аута ожидания ответа у клиента. Она прекращает ждать, когда завершается её контекст.

<a name="lost-connections"></a>
## Обрыв соединения

Если Redis перезапускается или переключается на резервный узел, клиент сам открывает новые соединения для следующих команд. При обрыве соединения клиент повторяет команду до трёх раз. Это касается и команд записи: если такая команда успела дойти до Redis до обрыва, она может выполниться дважды. Если двойное изменение счётчика недопустимо, выбирайте команды записи, которые безопасно повторять, например `SET` вместо `INCR`.

<a name="adding-connections-at-runtime"></a>
## Добавление соединений во время выполнения

Если URL соединения с Redis становится известен только во время выполнения приложения, добавляйте или заменяйте соединения методом `Add` у объекта, который возвращает `redis.From`. Например, приложение может читать из базы данных URL собственного сервера команды. Вызывать этот метод можно из обработчиков, консольных команд и job.

```go
redis.From(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})

keys, err := redis.Connection(ctx, "team:"+team.Slug).DBSize(ctx).Result()
```

При последующих вызовах `redis.Connection` действуют новые настройки. Ранее полученный клиент продолжит обращаться к старому серверу до завершения работы приложения. То же касается хранилищ cache и сессий. Если добавить соединение с прежними настройками, оно будет использовать тот же клиент. Поэтому соединение для команды можно добавлять при каждом запросе, которому оно нужно, без создания нового пула на каждый запрос. Давайте каждому серверу своё имя соединения. Если использовать одно имя для разных серверов, при каждой смене настроек будет создаваться новый пул.

Добавленные соединения остаются в памяти, пока их явно не удалят. Если динамическое соединение больше не нужно, например после удаления команды, вызовите `Remove`. Метод `Remove` закрывает клиент этого соединения, а все команды, которые ещё выполняются через него, завершаются ошибкой.

```go
if err := redis.From(ctx).Remove("team:" + team.Slug); err != nil {
	return err
}
```
