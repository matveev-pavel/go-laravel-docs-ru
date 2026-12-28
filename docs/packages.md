# Разработка пакетов

- [Введение](#introduction)
- [Создание пакета](#creating-a-package)
- [Метод Register](#the-register-method)
    - [Что может добавить пакет](#what-a-package-can-add)
    - [Регистрация дополнительных пакетов](#registering-additional-packages)
    - [Свои конструкторы для регистрации](#custom-registrar-builders)
- [Установка пакета](#installing-a-package)
    - [Добавление модуля](#adding-the-module)
    - [Добавление пакета в список](#listing-the-package)
- [Конфигурация](#configuration)
- [Сервисы](#services)
- [Маршруты](#routes)
- [Middleware](#middleware)
- [Представления](#views)
- [Ассеты](#assets)
    - [Сборка ассетов с Vite](#building-assets-with-vite)
- [Миграции](#migrations)
    - [Seeder](#seeders)
- [Команды и задачи по расписанию](#commands)
- [Feature flag](#feature-flags)
- [Ошибки](#errors)
- [Logging](#logging)
- [Проверки при запуске](#checks-at-startup)
- [Тестирование пакетов](#testing-packages)

<a name="introduction"></a>
## Введение

Пакеты — основной способ расширить Laravel возможностями, которые можно использовать в разных приложениях. Пакет может содержать как клиент для платёжного провайдера, так и полноценную панель администрирования со своими маршрутами, представлениями и таблицами в базе данных.

Универсальные модули Go, например SDK платёжного провайдера, работают в любой программе на Go. Их подключают командой `go get`. Пакеты Laravel умеют больше. Пакет Laravel — обычный модуль Go с типом, который реализует интерфейс `laravel.Package`. Через [метод `Register`](#the-register-method) этого типа пакет добавляет настройки, сервисы, маршруты, представления, ассеты и миграции в каждое приложение, где он установлен.

Чтобы показать, как устроены эти части, создадим `github.com/example/inspire` — пакет, который выдаёт вдохновляющие цитаты. У него будут свои настройки, сервис, маршруты, middleware, представление и таблица стилей.

<a name="creating-a-package"></a>
## Создание пакета

Создайте модуль для пакета и добавьте в него Laravel:

```shell
go mod init github.com/example/inspire
go get go.laravel.com
```

<a name="the-register-method"></a>
## Метод Register

Пакетом может быть любой тип с методом `Register`, который принимает `*laravel.Registrar`. Через этот метод пакет добавляет в приложение всё, что ему нужно. Пакет с цитатами хранит их в значении типа `Quotes`, а функция `New` возвращает значение, которое приложения используют при установке:

```go
// Package inspire serves inspiring quotes in a Laravel application.
package inspire

import (
	"math/rand/v2"

	laravel "go.laravel.com"
)

// Quotes are inspiring quotes. Install them with laravel.Options.Packages.
type Quotes struct {
	all []string
}

// New returns the package.
func New() *Quotes {
	return &Quotes{}
}

// Register installs the package in an application.
func (q *Quotes) Register(app *laravel.Registrar) error {
	// Read settings, then add routes, middleware, views, commands, and more...

	return nil
}

// Random returns one of the quotes.
func (q *Quotes) Random() string {
	return q.all[rand.IntN(len(q.all))]
}
```

При запуске приложения Laravel вызывает метод `Register` каждого установленного пакета, прежде чем начать обрабатывать запросы или выполнять команды. Пакет читает свои [настройки](#configuration) в начале `Register` и по ним определяет, что добавить. Если метод возвращает ошибку, приложение не запускается. Так пакет может [обнаружить неверную настройку](#checks-at-startup) уже при deploy.

<a name="what-a-package-can-add"></a>
### Что может добавить пакет

Внутри `Register` у `*laravel.Registrar` есть метод для каждой опции, которую приложение задаёт в `bootstrap/app.go`:

| Метод | Что добавляет | Соответствие в `laravel.Options` |
| --- | --- | --- |
| `Env()`, `Config()` | Ничего. Они возвращают окружение, из которого пакет читает [свои настройки](#configuration), и итоговую конфигурацию приложения. | `Env`, `Config` |
| `Packages` | [Дополнительные пакеты](#registering-additional-packages), которые входят в состав вашего пакета | `Packages` |
| `Services` | [Сервисы](#services) пакета, которые его job и обработчики приложения находят через контекст | `Services` |
| `Web`, `API`, `Bare` | [Маршруты](#routes) в группе веб-маршрутов или API либо отдельные маршруты без префикса и middleware группы | `Routes.Web`, `Routes.API`, `Routes.Bare` |
| `Channels` | Правила, определяющие, кто может подписываться на [каналы broadcasting](#routes) пакета | `Routes.Channels` |
| `Middleware` | Глобальный [middleware](#middleware) и middleware для групп веб-маршрутов и API | `Middleware` |
| `Views`, `ViewFuncs` | Пространства имён [представлений](#views) и [функции](templates.md#functions-of-your-own), доступные любому представлению | `Views`, `ViewFuncs` |
| `Assets` | Встроенные [ассеты](#assets), доступные по адресу `/vendor/<namespace>/` | Нет |
| `Migrations`, `Seeders` | [Миграции](#migrations) для команды `migrate` и [seeder](#seeders) для команды `db:seed` | `Migrations`, `Seeders` |
| `Commands` | [Консольные команды](#commands) | `Commands` |
| `Jobs`, `Workflows`, `Schedule` | [Job в queue и задачи по расписанию](#commands), а также устойчивые к сбоям [workflow](workflows.md) | `Jobs`, `Workflows`, `Schedule` |
| `Listeners` | [Listener событий](events.md#listeners-from-packages) | `Listeners` |
| `Ticks` | [Тики](tasks.md#ticks), которые повторяются в каждом процессе сервера | `Ticks` |
| `Features` | [Feature flag](#feature-flags) | `Features` |
| `Errors` | Свои правила отправки сообщений об [ошибках](#errors) и формирования ответов на них | `Errors` |
| `LogHandler` | [Обработчик log](#logging), который получает каждую запись | `LogHandler` |
| `CacheStore`, `SessionStore`, `FeatureStore`, `WorkflowStore` | Свои хранилища (например, [хранилище cache](cache.md#cache-stores-of-your-own) или [хранилище сессий](session.md#session-stores-of-your-own)), которые приложение выбирает по имени | `CacheStores`, `SessionStores`, `FeatureStore`, `WorkflowStore` |
| `StorageDriver` | Свой [драйвер хранилища](filesystem.md#custom-drivers) для дисков `config.CustomDisk` и вызовов `storage.Build` | `StorageDrivers` |
| `Mailer`, `QueueConnection`, `NotificationChannels`, `SlackActions` | [Mailer](mail.md#writing-a-transport), [соединение для queue](queues.md#writing-a-driver), [каналы уведомлений](notifications.md#package-channels) или [действия Slack](notifications.md#writing-actions) | `Mailers`, `QueueConnections`, `NotificationChannels`, `SlackActions` |
| `SearchEngine` | [Поисковый движок](search.md#custom-engines), который выбирают через `SEARCH_ENGINE` | `SearchEngines` |

Если пакет добавляет хранилище, задайте ему имя, например `vault`. Приложение выбирает его той же настройкой, что и встроенные хранилища Laravel, например `CACHE_STORE=vault`.

<a name="registering-additional-packages"></a>
### Регистрация дополнительных пакетов

Крупные пакеты часто делят на более мелкие по назначению или поставляют вместе со вспомогательными пакетами, чтобы приложению не приходилось подключать их по одному. Например, пакет мониторинга может вынести health check и отслеживание доступности в отдельные пакеты, предоставив приложению единую точку входа для установки. В методе `Register` своего пакета можно зарегистрировать эти дочерние пакеты через `app.Packages`:

```go
package monitoring

import (
	laravel "go.laravel.com"

	"github.com/example/monitoring/health"
	"github.com/example/monitoring/uptime"
)

type Monitoring struct{}

func New() *Monitoring {
	return &Monitoring{}
}

func (m *Monitoring) Register(app *laravel.Registrar) error {
	app.Packages(health.New(), uptime.New())

	return nil
}
```

Приложению достаточно указать `monitoring.New()` в `bootstrap/app.go`. Laravel вызывает метод `Register` каждого добавленного пакета сразу после одноимённого метода родительского пакета, в порядке перечисления. Если при запуске возникает ошибка, Laravel указывает, в каком дочернем пакете она произошла. Дочерние пакеты тоже могут регистрировать дополнительные пакеты. Laravel регистрирует каждый добавленный тип пакета не более одного раза. Если два пакета подключают один и тот же пакет или приложение уже указало его в `Options.Packages`, Laravel пропускает повторную регистрацию.

<a name="custom-registrar-builders"></a>
### Свои конструкторы для регистрации

Иногда приложению или другим пакетам нужно расширить возможности вашего пакета при запуске. Например, пакет для health check может позволить приложению и другим пакетам регистрировать свои проверки, подобно тому как Laravel позволяет пакетам добавлять маршруты через `app.Web` или команды через `app.Commands`.

Внутри `Register` или `Options.Register` вызов `laravel.Builder[T](app)` возвращает указатель `*T`, через который можно менять значение. При первом вызове Laravel создаёт это значение через `new(T)`. Для удобства вызова оберните `laravel.Builder` в отдельную функцию и разместите её рядом с helper `From` вашего пакета:

```go
package health

import (
	"context"

	laravel "go.laravel.com"
)

type Check struct {
	Name string
	Run  func() bool
}

type Checks struct {
	checks []Check
}

func (c *Checks) Add(name string, run func() bool) *Checks {
	c.checks = append(c.checks, Check{Name: name, Run: run})

	return c
}

func (c *Checks) Failing() []string {
	var failed []string
	for _, check := range c.checks {
		if !check.Run() {
			failed = append(failed, check.Name)
		}
	}

	return failed
}

// For returns the application's Checks builder during startup registration...
func For(app *laravel.Registrar) *Checks {
	return laravel.Builder[Checks](app)
}

// From returns the registered Checks from ctx...
func From(ctx context.Context) *Checks {
	return laravel.ServicesOf[*Checks](ctx)
}
```

Другие пакеты могут вызвать `health.For(app)` в своём методе `Register`, а приложение — в callback `Options.Register`:

```go
func (q *QueuePackage) Register(app *laravel.Registrar) error {
	health.For(app).Add("queue", func() bool { return true })

	return nil
}
```

```go
// bootstrap/app.go (in the consuming application)
laravel.Options{
	Register: func(app *laravel.Registrar) error {
		health.For(app).Add("disk", func() bool { return true })

		return nil
	},
}
```

Когда все пакеты завершат регистрацию и отработает callback `Options.Register`, Laravel регистрирует каждый конструктор как сервис типа `*T` (если только callback `Options.Register` явно не заменил сервис типа `*T` через `app.Services`). После этого обработчики, job и команды могут получить сервис через helper `From` вашего пакета:

```go
func Show(r *web.Request) *web.Response {
	if len(health.From(r).Failing()) > 0 {
		return web.Abort(http.StatusServiceUnavailable)
	}

	return web.Text("OK")
}
```

> [!NOTE]
> Laravel регистрирует конструктор как сервис, только если во время регистрации был вызов `laravel.Builder[T](app)`. Вызовите `health.For(app)` в методе `Register` своего пакета, чтобы вызов `health.From(r)` работал, даже если приложение не зарегистрировало ни одной проверки.

<a name="installing-a-package"></a>
## Установка пакета

Чтобы установить пакет Laravel, нужно явно выполнить два шага: добавить модуль в приложение и указать пакет в `bootstrap/app.go`. Так при чтении кода сразу видно, какие пакеты загружает приложение при запуске: все они перечислены в одном месте.

<a name="adding-the-module"></a>
### Добавление модуля

В корневом каталоге приложения добавьте пакет командой `go get`:

```shell
go get github.com/example/inspire
```

Go найдёт последнюю версию и добавит модуль в блок `require` файла `go.mod`:

```text
require github.com/example/inspire v0.1.0
```

Если вы разрабатываете пакет вместе с приложением, Go может брать пакет из локальной копии репозитория. Для этого создайте рабочее пространство командой `go work init . ../inspire` в каталоге приложения.

<a name="listing-the-package"></a>
### Добавление пакета в список

После добавления модуля его типы можно импортировать, но сам пакет пока ничего не добавляет в приложение. Чтобы подключить настройки, сервисы, маршруты, представления, middleware и миграции пакета, добавьте его в `Packages` в файле `bootstrap/app.go`:

```go
package bootstrap

import (
	"github.com/example/inspire"
	laravel "go.laravel.com"
)

func Options() laravel.Options {
	return laravel.Options{
		Packages: []laravel.Package{inspire.New()},
		// ...
	}
}
```

Laravel регистрирует пакеты в том порядке, в котором вы их указали. Поэтому middleware пакета, стоящего в списке ниже, добавляются после middleware пакета, стоящего выше. Опции самого приложения (`Middleware`, `Commands`, `Errors` и другие) всегда применяются после регистрации всех пакетов. Поэтому приложение может изменить или удалить всё, что добавил пакет. Тесты создают приложение с помощью той же функции `bootstrap.Options`, поэтому пакет устанавливается и в тестах.

<a name="configuration"></a>
## Конфигурация

У большинства пакетов есть параметры, которые каждое приложение задаёт само. Например, приложение указывает ключ API или решает, включать ли ту или иную возможность. Объявите в пакете тип `Config` и заполните его в начале `Register` значениями из `app.Env()`. Laravel читает свои настройки из того же окружения, поэтому на машине разработчика пакет получает настройки из `.env`, а на сервере — из окружения процесса:

```go
// Config is the package's settings.
type Config struct {
	// Header adds an X-Inspiration header to every web response.
	// INSPIRE_HEADER sets it, and it is on unless set.
	Header bool
	// Quotes are added to the built-in ones. INSPIRE_QUOTES sets them,
	// separated by |.
	Quotes []string
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	env := app.Env()
	cfg := Config{
		Header: env.Bool("INSPIRE_HEADER", true),
		Quotes: strings.FieldsFunc(env.String("INSPIRE_QUOTES"), func(c rune) bool {
			return c == '|'
		}),
	}
	q.all = slices.Concat(builtIn, cfg.Quotes)

	// ...

	return nil
}
```

Здесь `builtIn` — список цитат, встроенный в пакет. Если значение переменной не удаётся разобрать, как в случае `INSPIRE_HEADER=maybe`, приложение не запустится. В сообщении об ошибке оно перечислит настройку пакета вместе со всеми некорректными настройками Laravel.

Иногда приложению нужно задать значение в коде вместо переменной окружения, например чтобы добавить свою цитату. Для этого предусмотрите в `New` приём функций, которые меняют настройки после того, как пакет прочитает их из окружения:

```go
// Quotes are inspiring quotes. Install them with laravel.Options.Packages.
type Quotes struct {
	configure []func(cfg *Config)
	all       []string
}

// New returns the package. Each configure function changes the settings
// that the package read from the environment.
func New(configure ...func(cfg *Config)) *Quotes {
	return &Quotes{configure: configure}
}
```

Вызовите каждую из этих функций в `Register` после чтения настроек из окружения, прежде чем использовать эти настройки:

```go
for _, change := range q.configure {
	change(&cfg)
}
q.all = slices.Concat(builtIn, cfg.Quotes)
```

Тогда приложение, которое устанавливает пакет, передаёт свои изменения в `inspire.New` в файле `bootstrap/app.go`. Остальные настройки сохраняют значения, которые пакет прочитал из окружения:

```go
Packages: []laravel.Package{
	inspire.New(func(cfg *inspire.Config) {
		cfg.Quotes = append(cfg.Quotes, "Ship it. - Taylor")
	}),
},
```

<a name="services"></a>
## Сервисы

Значение типа `*Quotes`, которое возвращает `New`, — это сервис пакета: в нём хранятся цитаты. В `Register` это значение можно передать обработчикам маршрутов напрямую. С [job](#commands) так не получится: worker создаёт каждый job из данных, отправленных в queue. Зарегистрируйте значение через `app.Services` и добавьте в пакет функцию `From`, которая возвращает это значение из контекста:

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)

	// ...

	return nil
}

// From returns the Quotes that ctx's application installed.
func From(ctx context.Context) *Quotes {
	return laravel.ServicesOf[*Quotes](ctx)
}
```

`laravel.ServicesOf` ищет сервис по типу в приложении, переданном через контекст. Поэтому регистрируйте тип из своего пакета. Если два пакета зарегистрируют сервисы одного и того же типа, приложение не запустится. Job смогут получить цитаты из переданного им `ctx`, а обработчики приложения — из запроса:

```go
quote := inspire.From(r).Random()
```

`From` вызывает панику, если приложение не указало пакет в `bootstrap.Options`: это ошибка настройки приложения, а не отдельного запроса.

<a name="routes"></a>
## Маршруты

Добавляйте веб-маршруты через `app.Web`, а маршруты группы API с префиксом `/api` — через `app.API`. Для endpoint, которым не нужны ни префикс `/api`, ни middleware веб-группы для сессий и защиты от CSRF, используйте `app.Bare`. Пример такого endpoint — webhook платёжного провайдера. Каждый метод принимает функцию такой же сигнатуры, как в файлах маршрутов приложения. Она получает маршрутизатор и конфигурацию приложения. Для маршрутов выполняются middleware той группы, в которую вы их добавили:

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Web(func(route *routing.Router, cfg *config.Config) {
		route.Get("/inspire", q.Show).Name("inspire")
		route.Get("/inspire/page", q.Page).Name("inspire.page")
	})

	return nil
}

// Show answers GET /inspire with a random quote.
func (q *Quotes) Show(r *web.Request) *web.Response {
	return web.Text(q.Random())
}
```

Начинайте имена маршрутов с имени пакета, как в `inspire.page`, чтобы они не конфликтовали с маршрутами приложения. Приложение может получить ссылку на маршрут пакета по его имени, например через `urls.Route(r, "inspire.page")`.

Если пакет [отправляет сообщения через broadcasting](broadcasting.md) в приватные каналы или каналы присутствия, настройте авторизацию для них через `app.Channels`. Например, пакет для выставления счетов может отправлять статус каждого счёта его владельцу. Метод принимает функцию такой же сигнатуры, как `Routes.Channels` приложения. Laravel сначала ищет совпадение среди шаблонов пакета и только затем среди шаблонов приложения, поэтому начинайте каждый шаблон с имени пакета:

```go
app.Channels(func(channel *routing.Channels) {
	channel.PrivateRequest("billing.invoices.{invoice}", b.AuthorizeInvoice)
})
```

<a name="middleware"></a>
## Middleware

Пакет может добавить глобальный [middleware](middleware.md) или middleware для группы веб-маршрутов либо API через `app.Middleware`. Переданная функция получает тот же `*laravel.Middleware`, что и функция в опции `Middleware` приложения. Пакет читает настройки в начале `Register`, поэтому `AddInspiration` можно подключать только при включённом `Header`, без проверки настройки на каждом запросе:

```go
if cfg.Header {
	app.Middleware(func(m *laravel.Middleware) {
		m.Web.Append(AddInspiration{Quotes: q})
	})
}
```

Здесь `AddInspiration` — middleware пакета, который добавляет цитату в заголовки каждого ответа. Приложение применяет свою опцию `Middleware` после регистрации всех пакетов. Поэтому оно также может удалить middleware пакета в `bootstrap/app.go` вызовом `m.Remove(inspire.AddInspiration{})`.

<a name="views"></a>
## Представления

После deploy Laravel-приложение часто состоит из одного исполняемого файла, рядом с которым нет исходных файлов пакета. Встройте [представления](views.md) пакета через `//go:embed` и зарегистрируйте их в пространстве имён через `app.Views`:

```go
//go:embed views
var views embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(views, "views")
	if err != nil {
		return err
	}
	app.Views("inspire", files)

	return nil
}
```

Представления пакета — файлы `html/template`. Из них можно вызывать все [helper Laravel](templates.md#laravels-helpers), в том числе `csrfField`, `route` и `vendorAsset`:

```html
<!-- views/quote.html -->

<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
<blockquote>{{.}}</blockquote>
<a href="{{route "inspire.page"}}">Another</a>
```

Чтобы отрендерить представление, укажите его пространство имён и имя, например `inspire::quote`:

```go
// Page answers GET /inspire/page with a quote on a page.
func (q *Quotes) Page(r *web.Request) *web.Response {
	return web.View("inspire::quote", q.Random())
}
```

Приложение может переопределить любое представление пакета, поместив свой файл по соответствующему пути, например `resources/views/vendor/inspire/quote.html`. Чтобы взять за основу копию представления, разработчик запускает `laravel vendor:publish inspire quote`. Опишите, какие данные получает каждое представление, чтобы его копия в приложении продолжала работать.

<a name="assets"></a>
## Ассеты

Встройте таблицы стилей, скрипты и изображения через `//go:embed` и зарегистрируйте их через `app.Assets`. Laravel отдаёт их по адресам вида `/vendor/<namespace>/<path>`:

```go
//go:embed public
var public embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(public, "public")
	if err != nil {
		return err
	}
	app.Assets("inspire", files)

	return nil
}
```

Чтобы сослаться на ассет пакета из представления, вызовите функцию [`vendorAsset`](urls.md#package-assets):

```html
<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
```

В коде Go, например в обработчике, вызывайте `view.VendorAsset(r, "inspire", "inspire.css")`. Laravel добавляет к URL хеш содержимого файла (`/vendor/inspire/inspire.css?id=34b6aba934cd2bfe`), чтобы после изменения файла браузер загрузил новую версию. Приложение может переопределить любой ассет, поместив файл на замену в `public/vendor/inspire/`.

<a name="building-assets-with-vite"></a>
### Сборка ассетов с Vite

Если пакет собирает JavaScript или CSS с помощью Vite, например скрипты дашборда администратора, соберите ассеты перед релизом, добавьте каталог сборки в commit и встройте его через `//go:embed`. Тогда приложениям, которые устанавливают пакет, не понадобятся Node и Vite.

При одной точке входа эта конфигурация Vite 8 сохраняет имена выходных файлов от сборки к сборке (`dist/app.js` и `dist/style.css`):

```js
import { defineConfig } from 'vite';

export default defineConfig({
	base: '/vendor/dashboard/',
	publicDir: false,
	build: {
		outDir: 'dist',
		cssCodeSplit: false,
		rolldownOptions: {
			input: 'resources/js/app.js',
			output: {
				entryFileNames: 'app.js',
				assetFileNames: '[name][extname]',
				codeSplitting: false,
			},
		},
	},
});
```

Импортируйте CSS из точки входа JavaScript (`import '../css/app.css'`) и задайте для `base` значение `/vendor/<namespace>/`, чтобы относительные URL шрифтов и изображений разрешались правильно. Зарегистрируйте каталог сборки и добавьте ссылки на ассеты в представлениях:

```go
//go:embed dist
var dist embed.FS

func (d *Dashboard) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(dist, "dist")
	if err != nil {
		return err
	}
	app.Assets("dashboard", files)

	return nil
}
```

```html
<link rel="stylesheet" href="{{vendorAsset "dashboard" "style.css"}}">
<script type="module" src="{{vendorAsset "dashboard" "app.js"}}"></script>
```

Приложение загружает модуль из его репозитория и получает только файлы, добавленные в commit. Добавьте `dist` в commit, хотя файлы сборки обычно указывают в `.gitignore`. Перед тем как поставить тег очередного релиза, соберите ассеты заново:

```shell
npx vite build
git add dist
git commit -m "Build assets"
git tag v0.2.0
```

<a name="migrations"></a>
## Миграции

Пакет может включать [миграции](migrations.md) для своих таблиц в базе данных, например для таблицы, в которой пакет для выставления счетов хранит счета. Храните их в пакете `migrations` внутри модуля. Перечислите их в переменной `All`, как это сделано в пакете `database/migrations` приложения, и зарегистрируйте через `app.Migrations`:

```go
app.Migrations(migrations.All...)
```

Команда `migrate` выполняет миграции пакетов и приложения в общем порядке по именам. `laraveltest.RefreshDatabase` выполняет их и в тестовой базе данных. Начинайте имя каждой миграции с даты и времени её создания, как это делает `make:migration` (например, `2026_11_11_090000_create_invoices_table`). Тогда миграция выполнится после создания таблиц, от которых она зависит.

<a name="seeders"></a>
### Seeder

Если для работы приложения в таблицах пакета уже должны быть строки, например строки с тарифными планами пакета для выставления счетов, включите в пакет [seeder](seeding.md), который добавляет эти строки, и зарегистрируйте его через `app.Seeders`:

```go
app.Seeders(laravel.Seeder{Name: "billing:plans", Run: seedPlans})
```

`db:seed` запускает seeder пакета раньше seeder приложения. Поэтому seeder приложения могут использовать строки, которые добавил пакет. Начинайте имя каждого seeder с имени пакета, как в `billing:plans`. Приложение может заменить seeder пакета, добавив свой seeder с тем же именем.

<a name="commands"></a>
## Команды и задачи по расписанию

Пакеты могут регистрировать свои [консольные команды](console.md#writing-commands). Они становятся доступны приложению сразу после установки пакета. Метод команды `Run` получает `ctx`, через который доступно приложение, поэтому команда работает с той же конфигурацией и базой данных, что и маршруты пакета. Если команде нужны другие данные из пакета, например цитаты, добавьте для них поле в структуру команды:

```go
// ListQuotes lists every inspiring quote.
type ListQuotes struct {
	quotes *Quotes
}

func (*ListQuotes) Name() string        { return "inspire:list" }
func (*ListQuotes) Description() string { return "List every inspiring quote" }

func (l *ListQuotes) Run(ctx context.Context, c *console.Console) error {
	for _, quote := range l.quotes.all {
		c.Line(quote)
	}

	return nil
}
```

Чтобы зарегистрировать команду, вызовите `app.Commands` в `Register` и передайте туда команду, у которой это поле заполнено значением из пакета:

```go
app.Commands(&ListQuotes{quotes: q})
```

Начинайте имена команд с имени пакета, как в `inspire:list`. Тогда `laravel list` покажет их вместе. Если приложение определит команду с таким же именем, она заменит команду пакета.

Если пакет должен выполнять работу регулярно, например каждое утро отправлять подписчикам цитату дня по почте, оформите её как [job в queue](queues.md#creating-jobs) и задайте расписание через `app.Schedule`. Этот метод принимает функцию такой же сигнатуры, как в [расписании приложения](scheduling.md#scheduling-from-packages). Зарегистрируйте через `app.Jobs` значение соответствующего типа, чтобы worker приложения могли выполнять этот job. Если пропустить регистрацию типа, отправка job вернёт ошибку:

```go
// SendDailyQuote emails the quote of the day to subscribers.
type SendDailyQuote struct{}

func (SendDailyQuote) Handle(ctx context.Context) error {
	quote := From(ctx).Random()

	// Email the quote...
	_ = quote

	return nil
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)
	app.Jobs(SendDailyQuote{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Job(SendDailyQuote{}).DailyAt("08:00")
	})

	return nil
}
```

Когда приложение запускает свой планировщик, задачи пакета выполняются по расписанию автоматически. Laravel регистрирует их раньше задач самого приложения.

<a name="feature-flags"></a>
## Feature flag

Чтобы вводить изменение в пакете постепенно, например перейти на новый способ выбора цитат, определите для него [feature flag](feature-flags.md) и зарегистрируйте через `app.Features`:

```go
var NewPicker = feature.Define(
	"inspire.new_picker",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Features(NewPicker)

	return nil
}
```

Обработчики пакета проверяют feature flag через `feature.Active(r, NewPicker)`, как и обработчики приложения. Начинайте имя каждого feature flag с имени пакета: если два feature flag называются одинаково, приложение не запустится.

<a name="errors"></a>
## Ошибки

Некоторые ошибки пакета отражают проблему на стороне пользователя, а не дефект в коде. Например, если банк клиента отклонил платёж по карте, браузер должен получить ответ с кодом `402` вместо `500`. Добавьте к типу ошибки метод `StatusCode`, чтобы приложениям не пришлось самим сопоставлять каждую ошибку с кодом состояния:

```go
// CardDeclined is a payment the customer's bank refused.
type CardDeclined struct{}

func (CardDeclined) Error() string { return "The card was declined." }

func (CardDeclined) StatusCode() int { return http.StatusPaymentRequired }
```

Чтобы дополнительно настроить обработку ошибок, передайте `web.Errors` в `app.Errors` внутри `Register`. У этой структуры те же поля, что и у [опции `Errors`](errors.md#customizing-the-error-handler) приложения. Например, пакет для выставления счетов может не сообщать об ожидаемых отказах в оплате, исключать номера карт из [сохранённых данных предыдущего запроса](validation.md#errors-and-old-input) и возвращать клиенту API JSON с причиной, по которой платёж отклонён:

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Errors(web.Errors{
		Ignore:    func(err error) bool { return errors.Is(err, CardDeclined{}) },
		DontFlash: []string{"card.number", "card.cvc"},
		Render: func(r *web.Request, err error) *web.Response {
			if !errors.Is(err, CardDeclined{}) || !r.ExpectsJSON() {
				return nil
			}

			body := map[string]string{
				"error":   "card_declined",
				"message": err.Error(),
			}

			return web.JSON(body).WithStatus(http.StatusPaymentRequired)
		},
	})

	return nil
}
```

Приложение применяет свою опцию `Errors` после применения опций всех пакетов. Поэтому для одной и той же ошибки Laravel сначала вызывает `Render` приложения. Если тот возвращает ответ, он имеет приоритет над ответами пакетов. Если `Render` приложения возвращает `nil`, Laravel по очереди пробует `Render` каждого пакета.

<a name="logging"></a>
## Logging

Через `app.LogHandler` пакет может направлять записи log приложения туда, куда ему нужно, например в систему отслеживания ошибок. Метод принимает функцию, которая получает обработчик `slog` приложения и возвращает обработчик, первым получающий каждую запись. Передавайте каждую запись также обработчику приложения, чтобы она по-прежнему поступала в его каналы log. `slog.NewMultiHandler` отправляет каждую запись обоим обработчикам:

```go
func (t *Tracker) Register(app *laravel.Registrar) error {
	if t.key == "" {
		return nil
	}

	app.LogHandler(func(next slog.Handler) slog.Handler {
		return slog.NewMultiHandler(next, t.Handler(slog.LevelError))
	})

	return nil
}
```

Здесь `t.Handler` обозначает собственный обработчик пакета, реализующий интерфейс `slog.Handler`. Он отправляет в систему отслеживания ошибок записи с указанным уровнем или выше. Ваш обработчик получает запись вместе с контекстом, с которым её записали в log. Поэтому `web.RequestID(ctx)` возвращает ID запроса, при обработке которого появилась запись. Какие записи Laravel добавляет в log, в том числе какую строку он пишет для каждого запроса, описано в [руководстве по logging](logging.md).

<a name="checks-at-startup"></a>
## Проверки при запуске

Если `Register` возвращает ошибку, приложение не запускается. Это позволяет обнаружить неверную конфигурацию при deploy, не дожидаясь первого запроса. Например, цитату с переводом строки нельзя отправить в заголовке. Поэтому, если заголовок включён, пакет проверяет каждую цитату в конце `Register`:

```go
if !cfg.Header {
	return nil
}

i := slices.IndexFunc(q.all, func(quote string) bool {
	return strings.ContainsFunc(quote, unicode.IsControl)
})
if i >= 0 {
	return fmt.Errorf(
		"the quote %q can't be sent in a header: turn off INSPIRE_HEADER, or remove the quote",
		q.all[i],
	)
}

return nil
```

В сообщении об ошибке при запуске указан тип пакета. Разработчик сразу увидит, какой пакет не удалось подключить.

Laravel может вызвать `Register` несколько раз для одного и того же значения. Например, тест может запросить список миграций приложения до его создания. Каждый вызов должен настраивать пакет одинаково. Для этого в `Register` присваивайте настройки и списки заново, как в `q.all = slices.Concat(...)`, не дополняя данные, оставшиеся от предыдущего вызова.

<a name="testing-packages"></a>
## Тестирование пакетов

Размещайте тесты пакета рядом с его кодом в файлах с суффиксом `_test.go` (например, `inspire_test.go`) в пакете `inspire_test`. Go компилирует пакет `_test` отдельно. Поэтому тесты работают с пакетом через его экспортируемый API, как и приложение.

В отличие от приложения, у пакета нет файлов `bootstrap/app.go` и `tests/tests.go`. Вынесите создание тестового приложения во вспомогательную функцию, например `newApp`. Пусть она передаёт `laravel.Options` с установленным пакетом в `laraveltest.New` и принимает переменное число опций типа `laraveltest.Option`. Тогда каждый тест сможет переопределять настройки:

```go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/laraveltest"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	return laraveltest.New(t, laravel.Options{
		Packages: []laravel.Package{inspire.New()},
	}, with...)
}

func TestTheRouteAnswersWithAQuote(t *testing.T) {
	client := newApp(t)

	client.Get("/inspire").AssertOK().AssertHeaderPresent("X-Inspiration")
	client.Get("/vendor/inspire/inspire.css").AssertOK()
}
```

Выносите вспомогательную функцию, а не общий экземпляр приложения. При каждом вызове `newApp` создаётся новое приложение со своими сессиями, cache, fake, часами и конфигурацией. Тесты не влияют друг на друга и могут выполняться параллельно с помощью `t.Parallel()`. Если при настройке произойдёт ошибка, благодаря `t.Helper()` Go укажет на строку вызова в тесте, а не на строку внутри `newApp`.

Когда тесты займут несколько файлов, перенесите `newApp` в отдельный файл, например `helpers_test.go`, с объявлением `package inspire_test`. Тогда функцию можно будет вызвать из любого файла `*_test.go` в этом пакете. Если одно и то же тестовое приложение нужно нескольким пакетам Go в модуле, поместите вспомогательную функцию в пакет `internal/testapp`.

Если у всех тестов пакета общие настройки, например драйвер базы данных и [`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database) для миграций пакета, значения переменных окружения по умолчанию или маршрут тестового приложения для проверки middleware пакета, добавьте эти настройки в `newApp`. Поместите общие опции `laraveltest.Option` перед `with...`, чтобы опции отдельного теста переопределяли значения по умолчанию:

```go
// helpers_test.go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/db"
	"go.laravel.com/db/sqlite"
	"go.laravel.com/laraveltest"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{"DATABASE_URL": "sqlite::memory:"}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, laravel.Options{
		Drivers:  []db.Driver{sqlite.Driver},
		Packages: []laravel.Package{inspire.New()},
		Routes: laravel.Routes{
			Web: func(route *routing.Router, _ *config.Config) {
				route.Get("/host", func(r *web.Request) *web.Response {
					return web.Text("ok")
				})
			},
		},
	}, with...)
}
```

Если в репозитории пакета нет файла `.env`, действуют запасные значения настроек пакета. Чтобы изменить настройку для одного теста, передайте `laraveltest.Env` в `newApp`:

```go
func TestTurningOffTheHeaderSkipsTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.Env(map[string]string{"INSPIRE_HEADER": "off"}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

Если отдельному тесту нужно изменить `laravel.Options` напрямую, например чтобы проверить, что приложение, в котором установлен пакет, может удалить его middleware, передайте `laraveltest.OptionFunc` в `newApp`:

```go
func TestAnApplicationCanRemoveTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.OptionFunc(func(_ testing.TB, options *laravel.Options) {
		options.Middleware = func(m *laravel.Middleware, _ *config.Config) {
			m.Remove(inspire.AddInspiration{})
		}
	}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

Если приложение не удаётся запустить, `laraveltest.New` завершает тест с ошибкой. Поэтому для тестирования [проверки при запуске](#checks-at-startup) вызовите `laravel.New` напрямую и проверьте, что функция возвращает ошибку:

```go
func TestAQuoteWithALineBreakStopsTheApplication(t *testing.T) {
	_, err := laravel.New(laravel.Options{
		Config: laraveltest.Config(),
		Env:    config.NewEnv(nil),
		Packages: []laravel.Package{
			inspire.New(func(cfg *inspire.Config) {
				cfg.Quotes = append(cfg.Quotes, "Line one\nLine two")
			}),
		},
	})

	if err == nil || !strings.Contains(err.Error(), "can't be sent in a header") {
		t.Fatalf("got %v, want an error about the header", err)
	}
}
```

Запустите тесты пакета командой `go test ./...`. Другие запросы, assertion и fake, доступные в тестовом клиенте, описаны в [руководстве по тестированию](testing.md).
