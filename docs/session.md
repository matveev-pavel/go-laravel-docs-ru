# Сессии

- [Введение](#introduction)
    - [Конфигурация](#configuration)
    - [Таблица сессий в базе данных](#the-database-session-table)
    - [Сессии в Redis](#redis-sessions)
- [Работа с сессией](#interacting-with-the-session)
    - [Чтение данных](#retrieving-data)
    - [Сохранение данных](#storing-data)
    - [Временные данные](#flash-data)
    - [Удаление данных](#deleting-data)
    - [Обновление ID сессии](#regenerating-the-session-id)
- [Собственные хранилища сессий](#session-stores-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

HTTP работает без сохранения состояния. Сессии позволяют хранить сведения о пользователе между запросами: например, запоминать, кто вошёл в приложение, сохранять выбранную цветовую тему или передавать сообщение о статусе при перенаправлении.

Middleware `StartSession` в Laravel загружает сессию в начале обработки каждого запроса и сохраняет её при отправке ответа. В [группу middleware](middleware.md#middleware-groups) `web` входит `StartSession`, поэтому сессия автоматически доступна на каждом маршруте из `routes/web.go`. Маршруты из `routes/api.go` по умолчанию работают без сохранения состояния.

<a name="configuration"></a>
### Конфигурация

Переменная окружения `SESSION_DRIVER` определяет, где Laravel хранит данные сессий. Новые приложения используют драйвер `database`. Он подходит большинству приложений, поскольку все серверы используют одни и те же сессии, а сами сессии сохраняются при deploy.

В Laravel есть несколько встроенных драйверов сессий:

- `database` хранит сессии в [таблице](#the-database-session-table) вашей базы данных.
- `redis` хранит сессии в [Redis / Valkey](#redis-sessions).
- `file` хранит сессии на диске в каталоге `storage/framework/sessions`.
- `cookie` хранит сессию в зашифрованном cookie, поэтому хранилище на сервере не требуется. Laravel использует этот драйвер по умолчанию, если `SESSION_DRIVER` не задана.
- `memory` хранит сессии в памяти, поэтому при перезапуске сервера они исчезают. Этот драйвер хорошо подходит для тестов.

Срок действия сессии истекает через `SESSION_LIFETIME` минут бездействия (по умолчанию через 120 минут). Драйвер `cookie` всегда шифрует данные сессии. Чтобы другие драйверы тоже сохраняли данные в зашифрованном виде, задайте `SESSION_ENCRYPT=true`:

```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
```

Эти переменные окружения позволяют настроить само cookie сессии. Большинству приложений подходят значения по умолчанию:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `SESSION_COOKIE` | Имя cookie | Имя приложения в формате `laravel_session` |
| `SESSION_DOMAIN` | Атрибут `Domain` у cookie | Не задан |
| `SESSION_SECURE_COOKIE` | Отправляется ли cookie только по HTTPS | Да, если запрос поступил по HTTPS |
| `SESSION_SAME_SITE` | Атрибут `SameSite` у cookie | `lax` |
| `SESSION_EXPIRE_ON_CLOSE` | Завершается ли сессия при закрытии браузера | `false` |

Драйвер `cookie` хорошо работает, пока в сессии мало данных. Браузеры игнорируют cookie размером больше 4 КБ. В этот лимит входят ранее введённые данные и ошибки валидации, которые временно сохраняются в сессии после неудачной отправки формы. Поэтому даже одного длинного текстового поля может хватить, чтобы превысить лимит. В режиме отладки и в тестах запрос завершается ошибкой, если сессия превышает допустимый размер cookie. Если вы столкнулись с этим ограничением, храните в сессии меньше данных или перейдите на драйвер `database` или `redis`.

<a name="the-database-session-table"></a>
### Таблица сессий в базе данных

Драйвер `database` хранит сессии в таблице `sessions`. В новых приложениях есть миграция, которая создаёт эту таблицу. Если в вашем приложении её ещё нет, сгенерируйте [миграцию](migrations.md). Команда `make:migration` также добавит её в список `All` в файле `database/migrations/migrations.go`:

```shell
laravel make:migration create_sessions_table
```

Затем вызовите в миграции `session.CreateTable(ctx)`, чтобы создать таблицу `sessions` со столбцами, которые нужны драйверу `database`:

```go
// database/migrations/2026_01_01_000000_create_sessions_table.go
package migrations

import (
	"context"

	"go.laravel.com/session"
)

func createSessionsTable(ctx context.Context) error {
	return session.CreateTable(ctx)
}
```

Этот helper задаёт столбец `user_id` через `table.ForeignID("user_id").Nullable().Index()`. Тип столбца совпадает с типом `users.id` по умолчанию, при этом ограничение внешнего ключа не добавляется. Если первичные ключи пользователей — UUID, создайте таблицу через `schema.Create`, а столбец `user_id` задайте через `table.UUID("user_id")`. В каждой строке хранятся ID вошедшего пользователя, IP-адрес и строка User-Agent из последнего запроса в этой сессии. Это позволяет показывать пользователям список активных устройств.

Драйвер `database` использует [соединение с базой данных](database.md#configuration) по умолчанию и таблицу `sessions`. Чтобы выбрать [другое соединение](database.md#using-more-than-one-database) или задать другое имя таблицы, установите `SESSION_CONNECTION` или `SESSION_TABLE`.

Планировать отдельный job для очистки не нужно. Laravel автоматически удаляет строки с истёкшими сессиями. При каждом запросе [лотерея](lottery.md) запускает очистку с вероятностью 2 из 100. Чтобы изменить эту вероятность, задайте `cfg.Session.Lottery` в [функции `Configure`](configuration.md#changing-laravels-configuration) в опциях приложения в `bootstrap/app.go`:

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/lottery"
)

func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="redis-sessions"></a>
### Сессии в Redis

Чтобы хранить сессии в Redis, выберите драйвер `redis` в файле `.env`:

```ini
SESSION_DRIVER=redis
```

Драйвер использует [соединение с Redis](redis.md#configuration) `default`, которое читает `REDIS_URL`, или соединение, указанное в `SESSION_CONNECTION`. Redis автоматически удаляет сессии, срок которых истёк из-за бездействия. По умолчанию сессии и [cache](cache.md#the-redis-store) хранятся в разных базах Redis, поэтому очистка cache не приводит к выходу пользователей из приложения.

<a name="interacting-with-the-session"></a>
## Работа с сессией

Чтобы читать или записывать данные сессии в обработчике, вызовите у запроса `r.Session()`. Метод `Value` читает значение из сессии, преобразует его к типу, указанному в квадратных скобках, и сообщает, удалось ли это сделать. В этом примере обработчик читает выбранную пользователем тему как строку и использует светлую тему, если `ok` равно `false`:

```go
package settings

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	theme, ok := r.Session().Value[string]("theme")
	if !ok {
		theme = "light"
	}

	return web.Text(fmt.Sprintf("You're using the %s theme", theme))
}
```

В middleware маршрута тоже можно вызвать `r.Session()`. На маршруте без `StartSession` (например, в группе `api`) метод `r.Session()` вызывает панику, и запрос завершается ошибкой сервера. Если ваш middleware выполняется на маршрутах, где сессии может не быть, сначала проверьте `r.HasSession()`.

> [!NOTE]
> Laravel сохраняет сессию после завершения обработчика, перед отправкой ответа. Если вы возвращаете [потоковый ответ](responses.md#streamed-responses), измените сессию в обработчике до того, как вернёте `web.Stream`. Laravel вызывает функцию, которая формирует потоковый ответ, уже после сохранения сессии.

<a name="retrieving-data"></a>
### Чтение данных

Если ключа нет, его значение равно `nil` или сохранённое значение нельзя преобразовать к нужному типу, вторым результатом `Value` будет `false`. Чтобы прочитать вложенное значение, можно указать ключи через точку:

```go
locale, ok := r.Session().Value[string]("settings.locale")
```

Если вы проверяете `ok` только для того, чтобы подставить значение по умолчанию, используйте `ValueOr`. Go выводит тип из значения по умолчанию, поэтому предыдущий пример с темой можно сократить до одной строки:

```go
theme := r.Session().ValueOr("theme", "light")
```

`ValueOr` возвращает значение по умолчанию, только если `Value` вернул бы `false` в `ok`. Например, если пользователь выключил компактный режим, этот вызов вернёт сохранённое значение `false`, хотя по умолчанию задано `true`:

```go
compact := r.Session().ValueOr("settings.compact", true)
```

Данные сессии хранятся в JSON. Метод `Get` возвращает значение в том виде, в каком оно получилось после декодирования JSON, или `nil`, если значения нет. Поэтому `Get` вернёт число, сохранённое как `int`, в виде `float64`, а структуру — в виде `map[string]any`:

```go
status := r.Session().Get("status")
```

Чтобы проверить, что значение есть и оно отлично от `nil`, используйте `Has`. Чтобы проверить наличие ключа, даже если его значение равно `nil`, используйте `Exists`:

```go
if r.Session().Has("settings") {
	// ...
}

if r.Session().Exists("settings") {
	// ...
}
```

Чтобы получить значение нужного типа и сразу удалить его из сессии, используйте `Pull`. Как и `Value`, этот метод преобразует сохранённое значение к типу, указанному в квадратных скобках, и возвращает `false`, если ключа нет или значение не подходит. Чтобы получить копию всех данных сессии в виде map, используйте `All`:

```go
coupon, ok := r.Session().Pull[string]("coupon")

data := r.Session().All()
```

<a name="storing-data"></a>
### Сохранение данных

Чтобы сохранить значение в сессии, передайте в `Put` ключ и любое значение, которое можно закодировать в JSON. Это может быть, например, строка, число, slice, map или структура с экспортируемыми полями:

```go
r.Session().Put("theme", "dark")
```

При записи вложенных значений тоже можно указать ключи через точку. Laravel автоматически создаст вложенный объект JSON, который затем можно прочитать в структуру с помощью `Value`:

```go
type Settings struct {
	Theme  string `json:"theme"`
	Locale string `json:"locale"`
}

r.Session().Put("settings.theme", "dark")
r.Session().Put("settings.locale", "fr")

settings, ok := r.Session().Value[Settings]("settings")
```

<a name="flash-data"></a>
### Временные данные

Иногда данные нужны в сессии только на следующий запрос, например чтобы после отправки формы показать баннер с подтверждением. Метод `Flash` сохраняет значение на время текущего и следующего запросов. После следующего запроса Laravel удаляет его:

```go
package posts

import "go.laravel.com/web"

func Store(r *web.Request) *web.Response {
	// Create the post...

	r.Session().Flash("status", "Post published!")

	return web.Redirect("/posts")
}
```

При следующем запросе прочитайте временное значение через `r.Session().Value[string]("status")`. Сохранить временные данные можно и прямо при перенаправлении с помощью [`With`](responses.md#redirecting-with-flashed-session-data):

```go
return web.Redirect("/posts").With("status", "Post published!")
```

Чтобы сохранить временные данные ещё на один запрос, вызовите `Reflash` для всех временных значений или `Keep` для отдельных ключей:

```go
r.Session().Reflash()
r.Session().Keep("status", "error")
```

Чтобы временно сохранить значение только на текущий запрос, используйте `Now`:

```go
r.Session().Now("status", "Post published!")
```

<a name="deleting-data"></a>
### Удаление данных

Чтобы удалить значения из сессии, передайте их ключи в `Forget`. Чтобы разом очистить все данные сессии, вызовите `Flush`. Вызов `Flush` сохраняет [CSRF token](csrf.md) сессии, поэтому пользователь по-прежнему может отправить уже открытые формы:

```go
r.Session().Forget("coupon")

r.Session().Flush()
```

<a name="regenerating-the-session-id"></a>
### Обновление ID сессии

Обновление ID сессии защищает от атаки с фиксацией сессии, при которой злоумышленник подставляет заранее известный ему ID в браузер пользователя до его входа в приложение. При входе пользователя [система аутентификации](authentication.md) Laravel автоматически создаёт новый ID сессии. Если вы реализуете собственный сценарий входа, вызовите `Regenerate`. Все данные сессии сохранятся под новым ID:

```go
r.Session().Regenerate()
```

При выходе пользователя вызовите `Invalidate`, чтобы сразу очистить все данные сессии и создать новый ID. Если вы используете встроенную аутентификацию Laravel, [`auth.Logout`](authentication.md#logging-out) уже вызывает `Invalidate` за вас:

```go
r.Session().Invalidate()
```

Оба метода, `Regenerate` и `Invalidate`, также создают новый CSRF token. С серверным драйвером, например `database` или `redis`, старый ID сессии сразу перестаёт действовать. Драйвер `cookie` не хранит состояние на сервере, поэтому копия старого cookie сессии остаётся действительной до истечения срока действия cookie. Если выход из приложения должен прекращать действие сессии на всех устройствах, используйте серверный драйвер.

<a name="session-stores-of-your-own"></a>
## Собственные хранилища сессий

Если вам нужно хранить сессии в бэкенде, для которого в Laravel нет встроенного драйвера (например, в Memcached), реализуйте интерфейс `session.Store`:

```go
package sessions

import (
	"context"
	"time"

	"go.laravel.com/session"
)

type MemcachedStore struct {
	Addr     string
	Lifetime time.Duration
	// Your Memcached client...
}

func (s *MemcachedStore) Read(ctx context.Context, id string) ([]byte, error) {
	// Return the payload stored under the ID...
	return nil, nil
}

func (s *MemcachedStore) Write(
	ctx context.Context,
	id string,
	payload []byte,
	write session.Write,
) error {
	// Store the payload under the ID, and expire it after the lifetime...
	return nil
}

func (s *MemcachedStore) Destroy(ctx context.Context, id string) error {
	// Delete the payload stored under the ID...
	return nil
}
```

Laravel сам кодирует данные сессии и шифрует их, если `SESSION_ENCRYPT` задана как `true`. Хранилище сохраняет каждый payload и возвращает его без изменений:

- `Read` возвращает payload, сохранённый под этим ID. Если сессии нет или время бездействия превысило время её жизни, метод возвращает `nil` без ошибки.
- `Write` сохраняет payload. Если `write.Existing` равно `true`, обновляйте запись, только если сессия всё ещё существует. Так сессия, удалённая при выходе пользователя во время обработки запроса, не появится снова. В `write` также передаются ID пользователя, IP-адрес и строка User-Agent для хранилищ, которые записывают эти сведения.
- `Destroy` удаляет сессию (например, после обновления или аннулирования её ID).

Каждый метод получает контекст запроса, поэтому хранилище может получить клиент из [сервисов приложения](services.md#in-jobs-commands-and-domain-packages) с помощью `services.From(ctx)`.

Ещё два интерфейса реализовать необязательно. Реализуйте `session.GarbageCollector`, чтобы удалять сессии с истёкшим сроком действия, если ваш бэкенд не удаляет ключи автоматически по истечении их срока. Если хранилище умеет искать сессии по ID пользователя, реализуйте `session.UserSessions`, чтобы удалять остальные сессии пользователя при смене пароля.

Реализовав хранилище, зарегистрируйте его под выбранным именем в функции `Register` в опциях приложения в `bootstrap/app.go`. Затем выберите его с помощью `SESSION_DRIVER=memcached`:

```go
Register: func(app *laravel.Registrar) error {
	app.SessionStore("memcached", &sessions.MemcachedStore{
		Addr:     app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		Lifetime: 2 * time.Hour,
	})

	return nil
},
```

Хранилище выбирает `SESSION_DRIVER`, поэтому тесты по-прежнему работают на драйвере `memory`, который выбирается для них автоматически. Пакет регистрирует собственный драйвер так же: вызывает `app.SessionStore("memcached", store)` в своём методе `Register`. Подробнее об этом читайте в разделе [«Что может добавить пакет»](packages.md#what-a-package-can-add) руководства по пакетам.

<a name="testing"></a>
## Тестирование

По умолчанию тесты используют драйвер сессий `memory`. Чтобы задать начальные данные сессии для запроса, вызовите `WithSession`. Чтобы проверить, какие данные остались в сессии после запроса (в том числе временные), используйте `AssertSessionHas` и `AssertSessionMissing`:

```go
package feature_test

import (
	"net/url"
	"testing"

	"app/tests"
)

func TestPlacingAnOrderUsesTheCoupon(t *testing.T) {
	client := tests.New(t)

	client.WithSession(map[string]any{"coupon": "WELCOME10"}).
		Post("/orders", url.Values{"product": {"42"}}).
		AssertSessionHas("status", "Order placed!").
		AssertSessionMissing("coupon")
}
```

Если нужно проверить только наличие ключа в сессии без проверки его точного значения, используйте `AssertSessionPresent`. О том, как сохранить сессию между несколькими запросами или имитировать второй браузер, читайте в разделе [«Cookie и сессии»](testing.md#cookies-and-sessions) руководства по тестированию.
