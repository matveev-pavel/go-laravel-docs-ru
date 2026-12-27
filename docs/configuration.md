# Конфигурация

- [Введение](#introduction)
- [Конфигурация окружения](#environment-configuration)
    - [Определение текущего окружения](#determining-the-current-environment)
    - [Встроенные настройки](#the-built-in-settings)
- [Изменение конфигурации Laravel](#changing-laravels-configuration)
    - [Чтение переменных окружения](#reading-environment-variables)
    - [Чтение значений конфигурации](#accessing-configuration-values)
- [Собственные настройки](#your-own-settings)
- [Режим отладки](#debug-mode)
- [Базовый путь](#the-base-path)
- [Конфигурация в тестах](#configuration-in-tests)

<a name="introduction"></a>
## Введение

Приложению нужны настройки, которые различаются на вашем компьютере и на серверах. Среди них учётные данные для подключения к базе данных, почтовый сервер и ключи сервисов, к которым обращается приложение. Laravel читает большинство этих настроек из переменных окружения, поэтому писать код для настройки приходится редко.

Если переменной окружения недостаточно, например чтобы добавить второе соединение с базой данных, задайте настройку в собственной функции `Configure`. Laravel передаёт вашему коду настройки в типизированной структуре `config.Config`. Опечатка в имени настройки приведёт к ошибке компиляции, а не к тому, что код молча прочитает пустое значение.

<a name="environment-configuration"></a>
## Конфигурация окружения

Настройки удобно менять в зависимости от того, где работает приложение. Например, на своём компьютере можно хранить cache в памяти, а в production использовать Redis.

Laravel читает переменные окружения из файла `.env` в корневом каталоге приложения. В новом приложении есть файл `.env.example` с самыми распространёнными переменными. Установщик копирует его в `.env`. Если вы работаете в команде, поддерживайте `.env.example` в актуальном состоянии и указывайте в нём условные значения. Так каждый увидит, какие переменные нужны приложению.

Переменные, которые задаёт сервер или менеджер процессов, имеют приоритет над значениями из `.env`. В production можно задавать переменные этим способом. При запуске приложения Laravel также копирует переменные из файла `.env` в окружение процесса. Поэтому библиотека, которая вызывает `os.Getenv`, например SDK платёжного сервиса, тоже их увидит.

> [!WARNING]
> В файле `.env` хранятся секреты, например ключ шифрования и пароль базы данных. Не добавляйте этот файл в commit.

Значения с пробелами заключайте в двойные кавычки. Чтобы сослаться на другую переменную, используйте запись `${NAME}`. Если значение содержит `$`, например пароль, заключите его в одинарные кавычки, чтобы оно сохранилось в исходном виде.

```ini
APP_NAME="My Application"
MAIL_FROM_NAME="${APP_NAME} Support"
DATABASE_URL='postgres://app:s3cr$t@127.0.0.1/app'
```

<a name="determining-the-current-environment"></a>
### Определение текущего окружения

Переменная `APP_ENV` задаёт окружение, в котором работает приложение. На своём компьютере установите `local`, а на серверах — `production`. Если `APP_ENV` не задана, приложение работает в окружении `production`.

В production Laravel действует осторожнее. Например:

- Команды, которые могут уничтожить данные, например [`migrate`](migrations.md#running-migrations-in-production), запрашивают подтверждение перед выполнением.
- Laravel [отвечает только на запросы](middleware.md#trusting-hosts) к хосту из `APP_URL` и его поддоменам.

Можно также ограничить [запуск задач по расписанию](scheduling.md#additional-constraints) определёнными окружениями. Тесты всегда выполняются в окружении `testing`.

Проверить окружение можно в любом месте, где вашему коду доступен контекст, например в обработчике. В пакете `config` есть константы для `local`, `testing`, `staging` и `production`.

```go
env := config.From(r).App.Env

if env == config.Local {
	// The environment is local...
}

if env == config.Local || env == config.Staging {
	// The environment is either local or staging...
}
```

<a name="the-built-in-settings"></a>
### Встроенные настройки

У каждой части фреймворка есть своя секция в `config.Config`. Значение каждого поля берётся из переменной окружения. Ниже перечислены настройки, которые меняют в большинстве приложений.

| Поле | Переменная | По умолчанию | Что задаёт |
| --- | --- | --- | --- |
| `App.Name` | `APP_NAME` | `Laravel` | Название приложения. |
| `App.Env` | `APP_ENV` | `production` | [Окружение](#determining-the-current-environment), в котором работает приложение. |
| `App.Debug` | `APP_DEBUG` | `false` | Показывать ли [подробности](#debug-mode) на страницах ошибок. |
| `App.URL` | `APP_URL` | `http://localhost` | URL, по которому доступно приложение. |
| `App.Key` | `APP_KEY` | нет | [Ключ шифрования](encryption.md#configuration). |
| `Server.Host` | `SERVER_HOST` | `127.0.0.1` | Адрес, на котором сервер принимает соединения. |
| `Server.Port` | `SERVER_PORT` | `8000` | Порт, на котором сервер принимает соединения. |
| `Database.URL` | `DATABASE_URL` | нет | [База данных](database.md#configuration), к которой подключается приложение. |
| `Database.WriteURL` | `DB_WRITE_URL` | `DATABASE_URL` | База данных для записи и транзакций, когда у соединения есть [реплики для чтения](database.md#read-and-write-connections). |
| `Database.ReadHosts` | `DB_READ_HOSTS` | нет | [Реплики для чтения](database.md#read-and-write-connections) в виде списка хостов или полных URL через запятую. |
| `Database.Sticky` | `DB_STICKY` | `config.StickyAfterWrites` | Читать ли из основной базы после записи [до конца текущего запроса](database.md#read-and-write-connections). Если в `DB_STICKY` указано `false`, поле принимает значение `config.NeverSticky`. |
| `Session.Driver` | `SESSION_DRIVER` | `cookie` | Где хранятся данные [сессии](session.md#configuration). |
| `Session.Lifetime` | `SESSION_LIFETIME` | `120` минут | Сколько живёт сессия без активности. |
| `Cache.Store` | `CACHE_STORE` | `memory` | Где хранятся значения [cache](cache.md#configuration). |
| `Cache.Connection` | `DB_CACHE_CONNECTION` | База данных по умолчанию | Соединение для [хранилища cache `database`](cache.md#the-database-store), одно из перечисленных в [`cfg.Database.Connections`](database.md#using-more-than-one-database). |
| `Cache.LockConnection` | `DB_CACHE_LOCK_CONNECTION` | `Cache.Connection` | Соединение для [блокировок](cache.md#atomic-locks) в хранилище cache `database`. |
| `Filesystems.Default` | `FILESYSTEM_DISK` | `local` | [Диск для хранения файлов](filesystem.md#configuration) по умолчанию. |
| `Log.Level` | `LOG_LEVEL` | `info` | Laravel записывает сообщения с этим [уровнем log](logging.md#log-levels) и выше. |
| `Log.Channels` | `LOG_CHANNEL` | `stderr` | Куда Laravel отправляет [записи log](logging.md#channels): в `stderr`, `stdout`, `daily` или в несколько каналов, перечисленных через запятую. |
| `Mail.Mailer` | `MAIL_MAILER` | `log` | [Mailer](mail.md#mailers), который отправляет почту приложения. |
| `Queue.Default` | `QUEUE_CONNECTION` | `database`, если задана `DATABASE_URL`, иначе `sync` | Соединение, в которое Laravel отправляет [job](queues.md#connections-and-queues). |
| `Redis.Connections["default"]` | `REDIS_URL` | `redis://127.0.0.1:6379` | [Соединение с Redis](redis.md#configuration), которое используют ваш код, сессии и queue. |
| `Inertia.SSR` | `INERTIA_SSR` | `false` | Нужно ли сначала [выполнять серверный рендеринг](inertia.md#server-side-rendering) страниц Inertia. |

В документации пакета `config` перечислены все поля и соответствующие им переменные окружения. Настройки каждой возможности описаны в её руководстве.

<a name="changing-laravels-configuration"></a>
## Изменение конфигурации Laravel

Для большинства настроек достаточно переменных окружения. Для некоторых нужен код, например чтобы добавить второе соединение с базой данных или собственный диск. В таких случаях укажите в опциях функцию `Configure` в файле `bootstrap/app.go`. Laravel передаст в неё конфигурацию, собранную из переменных окружения, а функция изменит только нужные поля.

Например, чтобы добавить второе соединение для базы данных, по которой строятся отчёты, внесите его в `cfg.Database.Connections`.

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// ...
	}
}

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {URL: env.String("REPORTING_DATABASE_URL")},
	}
}
```

К моменту вызова `configure` в `cfg` уже есть соединение по умолчанию из `DATABASE_URL` и все остальные настройки, заданные переменными окружения. Соединения подробно описаны в [руководстве по базам данных](database.md#using-more-than-one-database).

Laravel вызывает `configure` и в тестах, передавая ей [конфигурацию теста](#configuration-in-tests). Поэтому в тестах доступны те же соединения и диски, что и в приложении.

<a name="reading-environment-variables"></a>
### Чтение переменных окружения

Функция `configure` читает переменные через аргумент `env`. Если переменная не задана или пуста (`SESSION_DOMAIN=`), `String` возвращает `""`, `Int` возвращает `0`, а `Bool` возвращает `false`.

```go
domain := env.String("SESSION_DOMAIN")
retries := env.Int("IMPORT_RETRIES")
debug := env.Bool("APP_DEBUG")
```

Другое значение по умолчанию можно передать вторым аргументом.

```go
name := env.String("APP_NAME", "Laravel")
lifetime := env.Int("SESSION_LIFETIME", 120)
secure := env.Bool("SESSION_SECURE_COOKIE", true)
```

Если без переменной приложение не может запуститься, используйте `Require`. Когда переменная не задана, Laravel сообщит об этом при запуске вместе с остальными ошибками в переменных окружения. Метод `List` разбивает значение по запятым и возвращает slice строк.

```go
key := env.Require("STRIPE_KEY")
roles := env.List("ADMIN_ROLES") // ADMIN_ROLES=admin,editor gives ["admin", "editor"]
```

Если у настройки свой тип, например длительность, передайте в `env.Value` функцию, которая разбирает текстовое значение переменной.

```go
timeout := env.Value("REPORTING_TIMEOUT", 10*time.Second, time.ParseDuration)
```

Если значение переменной недопустимо, например `APP_DEBUG=maybe`, приложение не запустится и перечислит все ошибки, в том числе в переменных, которые читает ваш код.

```text
config: APP_DEBUG is set to "maybe", which isn't true or false
config: SERVER_PORT is set to "http", which isn't a port from 1 to 65535
```

<a name="accessing-configuration-values"></a>
### Чтение значений конфигурации

Конфигурацию можно читать в любом месте приложения: в обработчиках, в middleware, при выполнении job и в командах. Вызовите `config.From` и передайте [контекст](context.md), который получил ваш код. У каждой части фреймворка есть своя секция (`App`, `Session`, `Mail` и так далее), а у каждой настройки — поле в этой секции. В обработчике передайте запрос.

```go
package welcome

import (
	"go.laravel.com/config"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return web.Text("Welcome to " + config.From(r).App.Name)
}
```

Настройки, которые вы добавляете для своего приложения, например ключ Stripe, хранятся в его сервисах. Подробнее об этом в разделе «[Собственные настройки](#your-own-settings)».

Исключение составляют функции, которые регистрируют [маршруты](routing.md) и [настраивают middleware](middleware.md#customizing-the-defaults). Они выполняются, когда Laravel собирает приложение, ещё до первого запроса, поэтому у них нет контекста для вызова `config.From`. Конфигурацию они получают вторым аргументом. К этому моменту она уже готова, и функция регистрации маршрутов может по ней решить, какие маршруты добавить. Например, можно зарегистрировать маршрут, который нужен только на вашем компьютере.

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/mail-preview", mailpreview.Show)
	}
}
```

Все запросы используют одну и ту же структуру `config.Config`. После сборки приложения используйте её только для чтения. Если обработчик изменит поле, значение изменится и для всех остальных запросов.

<a name="your-own-settings"></a>
## Собственные настройки

Когда приложение обращается к стороннему сервису, например к Stripe, ему нужен ключ доступа. Могут понадобиться и дополнительные настройки, например время ожидания ответа. Читайте их из того же окружения, что и Laravel. Тогда на вашем компьютере они будут браться из `.env`, а на серверах — из окружения процесса.

Laravel передаёт это окружение в `services.New`, функцию из файла `services/services.go`, которая создаёт [сервисы](services.md) приложения. Читайте каждую настройку там, где создаёте сервис, которому она нужна. Если отдельного клиента нет, а настроек всего несколько, можно объявить небольшую структуру прямо в `services/services.go`, добавить поле в `Services` и заполнить его значениями из окружения.

```go
// services/services.go
package services

import (
	"context"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct {
	Stripe Stripe
}

type Stripe struct {
	// Key is Stripe's secret key.
	Key string
	// Timeout is how long to wait for Stripe before giving up.
	Timeout time.Duration
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Stripe: Stripe{
			Key:     env.String("STRIPE_KEY"),
			Timeout: time.Duration(env.Int("STRIPE_TIMEOUT", 10)) * time.Second,
		},
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

В новых приложениях уже есть функция `From`, которая возвращает сервисы приложения из контекста. У аргумента `env` те же [методы](#reading-environment-variables), что и у одноимённого аргумента функции `configure`. Если эти методы не могут прочитать значение переменной, например `STRIPE_TIMEOUT=soon`, приложение не запустится и сообщит об ошибке. Когда у интеграции появится собственный полноценный клиент, перенесите его в отдельный пакет и подключите в `services.New`. Подробнее об этом в разделе руководства по сервисам об [организации сервисов по мере роста приложения](services.md#organizing-services-as-your-application-grows).

На примере поля `Timeout` видно, как прочитать длительность. Переменные окружения содержат обычный текст, а `time.Second` задаёт единицу измерения: `STRIPE_TIMEOUT=30` означает 30 секунд. Если переменная не задана, тайм-аут составляет 10 секунд. В поле всегда хранится значение типа `time.Duration`. Его можно передать прямо в [HTTP-клиент](http-client.md), как в обработчике ниже.

Чтобы воспользоваться настройками в обработчике, передайте запрос в `services.From`.

```go
package payments

import (
	"net/url"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	stripe := services.From(r).Stripe

	_, err := httpclient.Token(stripe.Key).
		Timeout(stripe.Timeout).
		Form(url.Values{"amount": {"2000"}, "currency": {"usd"}}).
		EnsureSuccessful().
		Post(r, "https://api.stripe.com/v1/payment_intents")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

В других местах, например в [job](queues.md#services-in-jobs) или команде, передайте `ctx`, который получил ваш код.

```go
key := services.From(ctx).Stripe.Key
```

> [!NOTE]
> Читайте секреты вроде `STRIPE_KEY` через `env.String("STRIPE_KEY")`. Если значение пустое, код, который использует секрет, должен вернуть ошибку с именем переменной. Laravel создаёт сервисы приложения для каждой команды, поэтому ошибка в `services.New` помешает запустить `key:generate` в только что клонированном репозитории без файла `.env`.

<a name="debug-mode"></a>
## Режим отладки

Переменная `APP_DEBUG` определяет, сколько подробностей увидит пользователь при сбое. При включённом режиме отладки [страница ошибки](errors.md#debug-mode) показывает сообщение и тип серверной ошибки, а при панике — стек вызовов. Когда режим выключен, на странице есть только надпись «Server Error». В режиме отладки изменения в представлениях видны без перезапуска. В файле `.env.example` приложения режим отладки включён для локальной разработки.

> [!WARNING]
> В production всегда задавайте для `APP_DEBUG` значение `false`. Страницы отладки могут показать пользователям конфиденциальные сведения о приложении.

<a name="the-base-path"></a>
## Базовый путь

Приложение хранит файлы в каталогах `public` и `storage`. Чтобы получить путь к файлу в одном из этих каталогов, вызовите у секции `App` метод `StoragePath` или `PublicPath`. Они берут путь к соответствующему каталогу и дополняют его переданными частями.

```go
app := config.From(ctx).App

invoice := app.StoragePath("app", "invoices", "1234.pdf")
logo := app.PublicPath("images", "logo.svg")
```

Laravel ищет эти каталоги по базовому пути приложения. Относительные пути, которые вы передаёте в [`web.File` и `web.Download`](responses.md#files), отсчитываются от него же. При разработке базовый путь — это каталог с файлом `go.mod`, из какого бы каталога вы ни запускали `laravel` или `go test`. После deploy рядом с исполняемым файлом нет `go.mod`, поэтому базовым становится каталог, из которого вы запускаете этот файл.

Если менеджер процессов запускает исполняемый файл из другого каталога, задайте в `APP_BASE_PATH` путь к каталогу, в котором лежат `public` и `storage`.

```ini
APP_BASE_PATH=/var/www/app
```

Переменную `APP_BASE_PATH` можно задать в окружении сервера или в файле `.env`. Базовый путь не влияет на то, откуда Laravel читает `.env`. При разработке Laravel по-прежнему читает его из каталога с `go.mod`, а после deploy — из каталога, из которого вы запускаете исполняемый файл.

<a name="configuration-in-tests"></a>
## Конфигурация в тестах

У каждого теста своя конфигурация, поэтому изменение настройки в одном тесте не влияет на другой. Тесты читают файл `.env` (или `.env.testing`, если он есть), а затем применяют переопределения из `tests/tests.go`. В [руководстве по тестированию](testing.md#configuring-your-tests) перечислены переопределения, которые уже есть в новых приложениях.

Чтобы изменить переменную для одного теста, передайте `laraveltest.Env` в `tests.New`. Это работает и для настроек Laravel, и для [собственных настроек](#your-own-settings). В примере ниже тест проверяет, что на приветственной странице отображается название приложения.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/tests"
)

func TestTheWelcomePageShowsTheApplicationName(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_NAME": "Bookings",
	}))

	client.Get("/").AssertOK().AssertProp("name", "Bookings")
}
```

`laraveltest.Env` меняет только те переменные, которые вы указали. Для всех остальных настроек сохраняются значения из `.env` и `tests/tests.go`.
