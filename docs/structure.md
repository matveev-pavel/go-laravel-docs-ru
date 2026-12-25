# Структура каталогов

- [Введение](#introduction)
- [Корневой каталог](#the-root-directory)
    - [Каталог `resources`](#the-resources-directory)
    - [Каталог `storage`](#the-storage-directory)
    - [Каталог `tests`](#the-tests-directory)
- [Пакеты приложения](#your-applications-packages)
    - [Настройка приложения](#configuring-your-application)
    - [Маршруты, обработчики и middleware](#routes-handlers-and-middleware)
    - [Модели](#models)
    - [Сервисы и настройки](#services-and-settings)
    - [Консольные команды и расписание](#console-commands-and-the-schedule)
    - [События и listener](#events-and-listeners)
    - [Job](#jobs)
    - [Добавление своих пакетов](#adding-your-own-packages)

<a name="introduction"></a>
## Введение

В новом приложении Laravel уже отведено место для маршрутов, обработчиков, моделей и компонентов страниц. Так вы, ваши коллеги и агенты, с которыми вы пишете код, знаете, где искать каждую часть приложения.

В процессе работы появляются файлы и каталоги, которые Git игнорирует: исполняемый файл `app`, который создаёт `go build`, каталог `node_modules/`, ассеты, которые Vite собирает в `public/build/`, сборка для SSR в `bootstrap/ssr/` и файл `.env`.

<a name="the-root-directory"></a>
## Корневой каталог

| Путь | Содержимое |
| --- | --- |
| `go.mod`, `go.sum` | Имя модуля и его зависимости, включая Laravel. |
| `main.go` | Точка входа программы, которая загружает и запускает приложение. |
| `.env` | [Конфигурация окружения](configuration.md#environment-configuration), в том числе URL базы данных и ключ шифрования. |
| `package.json` | Зависимости фронтенда и скрипты npm (например, `npm run dev`). |
| `vite.config.ts` | Конфигурация Vite, в том числе плагины, точка входа фронтенда и правила форматирования и линтера, которые применяет `npm run check`. |
| `database/migrations/` | [Миграции базы данных](migrations.md) приложения. |
| `database/schema/` | [Дампы схемы](migrations.md#squashing-migrations), которые `schema:dump` создаёт при объединении миграций. |
| `database/seeders/` | [Seeder базы данных](seeding.md), которые заполняют её начальными или тестовыми данными. |
| `database/factories/` | [Фабрики моделей](factories.md) для генерации тестовых данных и данных для seeder. |
| `bootstrap/`, `routes/`, `handlers/`, `models/` и другие | [Пакеты Go](#your-applications-packages) приложения. |
| `resources/` | [Исходники фронтенда](#the-resources-directory), в том числе компоненты страниц, представления и стили. |
| `public/` | Статические ассеты в открытом доступе, например `favicon.ico` и результат сборки Vite в `public/build/`. |
| `storage/` | [Файлы, которые создаёт приложение](#the-storage-directory), например загруженные файлы и файлы log. |
| `bootstrap/ssr/` | Сборка для [серверного рендеринга](inertia.md#server-side-rendering), которую создаёт `npm run build:ssr`. |
| `tests/` | [Тесты](#the-tests-directory). |

В `go.mod` модуль называется `app`, поэтому пакеты импортируют друг друга по путям, которые начинаются с `app` (например, `app/models`). Если вы добавите каталог `billing`, он станет пакетом `app/billing`.

<a name="the-resources-directory"></a>
### Каталог `resources`

В каталоге `resources` лежат исходники фронтенда, которые Vite собирает в `public/build/`, и представления:

| Путь | Содержимое |
| --- | --- |
| `resources/js/app.tsx` | Точка входа фронтенда, которая запускает Inertia. |
| `resources/js/pages/` | Компоненты страниц [Inertia](inertia.md). Обработчик рендерит компонент по имени: например, `inertia.Render("Welcome", ...)` рендерит `Welcome.tsx`. Компонент `Error.tsx` рендерит [страницы ошибок](inertia.md#error-pages) приложения. |
| `resources/views/app.html` | [Корневое представление](inertia.md#the-root-view), HTML-документ, внутри которого рендерится каждая страница. Остальные [представления](views.md) тоже лежат в `resources/views`. |
| `resources/css/app.css` | Стили, которые импортируют Tailwind. |
| `resources/images/` | Изображения, которые импортируют страницы. Vite включает их в сборку вместе с остальными ассетами. |
| `resources/resources.go` | Переменная `Views` встраивает `resources/views` в исполняемый файл, поэтому при deploy достаточно выложить один файл. |

<a name="the-storage-directory"></a>
### Каталог `storage`

В каталоге `storage` лежат файлы, которые записывает приложение. Git игнорирует содержимое каталога. В `storage/app/` приложение хранит свои файлы, например загруженные пользователями. [Диск](filesystem.md) `public` хранит файлы в `storage/app/public`, а Laravel [отдаёт их](filesystem.md#the-public-disk) по пути `/storage`. Например, пользователь может скачать аватар, сохранённый как `avatars/1.png`, по адресу `/storage/avatars/1.png`. Диск `local` хранит закрытые файлы в `storage/app/private`.

В production загруженные файлы обычно держат в объектном хранилище. Тогда все серверы видят одни и те же файлы, которые сохраняются и после повторного deploy. [Laravel Cloud Object Storage](filesystem.md#laravel-cloud-object-storage) работает из коробки и не требует установки. Можно также использовать любой [диск, совместимый с S3](filesystem.md#s3-compatible-disks): укажите значения переменных `AWS_*` в файле `.env`.

В `storage/logs/` лежат файлы [канала log](logging.md#channels) `daily`. Новые приложения пишут в стандартный поток ошибок, а предупреждения и ошибки дополнительно записывают сюда в отдельный файл на каждый день.

<a name="the-tests-directory"></a>
### Каталог `tests`

В каталоге `tests` находятся [тесты](testing.md). Они лежат в `tests/feature`, в пакете `feature_test`, и импортируют пакеты приложения по путям, как и остальные пакеты (`app/models` и `app/tests`). В новом приложении есть два теста: `welcome_test.go` проверяет приветственную страницу, а `api_test.go` — маршрут `/api/version`. Запустите их командой `go test ./...`. Для них нужна база данных PostgreSQL. Подробнее об этом в разделе [«Обновление базы данных»](testing.md#refreshing-the-database).

<a name="your-applications-packages"></a>
## Пакеты приложения

Большая часть кода находится в пакетах Go в корне приложения. У каждого пакета своё назначение: в `routes` лежат файлы маршрутов, в `models` — модели и так далее.

<a name="configuring-your-application"></a>
### Настройка приложения

Приложение настраивается в `bootstrap/app.go`. Функция `Options` в этом файле указывает файлы маршрутов, представления, [драйверы базы данных](database.md#drivers) и сервисы приложения, а также добавляет к веб-маршрутам [аутентификацию через сессию](authentication.md) и [middleware Inertia](inertia.md#the-inertia-middleware). Она также собирает списки из других пакетов, например `migrations.All` и `commands.All`. К этому файлу вы будете возвращаться, когда понадобится [изменить middleware по умолчанию](middleware.md#customizing-the-defaults) или [настроить обработку ошибок](errors.md#customizing-the-error-handler).

Файл `main.go` запускает приложение с этой конфигурацией вызовом `laravel.Run(bootstrap.Options())`. При запуске без аргументов приложение отвечает на веб-запросы. Если указать имя команды (например, `laravel migrate`), приложение выполнит эту [консольную команду](console.md).

В `tests/tests.go` используется та же функция `Options`, поэтому тесты запускают то же приложение, которое вы выкладываете. Функция `New` переопределяет настройки окружения для тестов через `laraveltest.Env` и добавляет `laraveltest.RefreshDatabase`, благодаря чему у каждого теста своя база данных. Тесты вызывают `tests.New(t)`, поэтому добавляйте в эту функцию переопределения и опции, которые нужны только тестам. Подробнее в разделе [«Настройка тестов»](testing.md#configuring-your-tests).

<a name="routes-handlers-and-middleware"></a>
### Маршруты, обработчики и middleware

В каталоге `routes` лежат файлы маршрутов. Большинство маршрутов стоит добавлять в `web.go`: для них доступны сессии, зашифрованные cookie, [защита от CSRF](csrf.md) и Inertia. Маршруты в `api.go` работают без сохранения состояния, а Laravel добавляет к их URI префикс `/api`, поэтому маршрут `/version` из `api.go` отвечает по адресу `/api/version`. Файл `channels.go` определяет, кто может подписываться на приватные каналы и каналы присутствия в [broadcasting](broadcasting.md). Подробнее об этом в разделе [«Файлы маршрутов по умолчанию»](routing.md#the-default-route-files) руководства по маршрутизации.

Маршруты указывают на [обработчики](handlers.md) — функции в `handlers`, которые принимают запрос и формируют ответ. Выделите для каждого ресурса свой пакет. Например, в `handlers/posts` поместите обработчики маршрутов, которые выводят список постов, показывают отдельный пост и сохраняют посты. Тогда в файле маршрутов можно обращаться к обработчикам по именам `posts.Index` и `posts.Store`. В новом приложении уже есть пакет `welcome`, чей обработчик `Show` рендерит приветственную страницу.

В приложении нет отдельного пакета для [middleware](middleware.md). Помещайте middleware в пакет, где реализована функциональность, для которой он нужен (например, `billing.Subscribed` в `app/billing`). Если назвать свой пакет `middleware`, его имя совпадёт с именем пакета Laravel `middleware`. Тогда в каждом файле, который использует оба пакета, понадобится псевдоним при импорте. Функция `share` в `bootstrap/app.go` [передаёт общие данные](inertia.md#shared-data) всем страницам, в том числе имя приложения и одноразовые сообщения о статусе.

<a name="models"></a>
### Модели

В каталоге `models` лежат [модели](models.md). Модель — это структура, которая читает и записывает данные одной таблицы базы данных. В новом приложении есть модель `User` в файле `models/user.go` для таблицы `users`. Данные из этой таблицы используются при [аутентификации](authentication.md), когда пользователи входят в приложение.

<a name="services-and-settings"></a>
### Сервисы и настройки

Большинство настроек берётся из файла `.env`, поэтому в новом приложении нет файлов конфигурации. Если нужную настройку нельзя задать переменными окружения, например если требуется добавить диск для хранения файлов, добавьте функцию `Configure` в набор опций в файле `bootstrap/app.go`. Подробнее в разделе [«Изменение конфигурации Laravel»](configuration.md#changing-laravels-configuration).

Обработчики и job часто используют один и тот же сервис, например клиент платёжного провайдера. Такой сервис достаточно создать один раз на основе [собственных настроек](configuration.md#your-own-settings). В `services/services.go` находятся структура `Services`, функция `New`, которая её создаёт, и функция `From`, которая возвращает её из контекста. Изначально структура пуста. Чтобы добавить клиент для биллинга, добавьте для него поле и присвойте ему значение в `New`:

```go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/billing"
)

type Services struct {
	Billing *billing.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY"),
			env.String("BILLING_CURRENCY", "usd"),
		),
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

Здесь `app/billing` — ваш собственный пакет. Laravel вызывает `New` один раз при создании приложения, а [обработчик](handlers.md#handlers-with-dependencies) получает доступ к клиенту через `services.From(r).Billing`. В `services/services.go` оставьте только код, который связывает зависимости. Для каждой интеграции заведите свой пакет, чтобы все реализации не скапливались в `services/`. О том, как организовать сервисы, избежать циклических импортов и вынести логику предметной области без сохранения состояния в обычные функции, читайте в [руководстве по сервисам](services.md).

Сервисы вынесены в отдельный пакет `services`, потому что `bootstrap` импортирует обработчики и job. Если бы job импортировал `bootstrap`, чтобы получить доступ к сервису, Go отклонил бы циклический импорт.

> [!WARNING]
> Все запросы используют одни и те же сервисы, созданные в `New`. Поэтому каждый сервис должен быть безопасен при одновременном вызове из нескольких горутин. Значения, которые относятся к конкретному запросу, например вошедшего пользователя, передавайте как аргументы методов сервиса. В полях сервиса их хранить нельзя.

<a name="console-commands-and-the-schedule"></a>
### Консольные команды и расписание

В каталоге `commands` лежат [консольные команды](console.md#writing-commands). В `commands.go` они перечислены в `All`, а в `schedule.go` задано [расписание](scheduling.md). Изначально в нём есть пример, который запускает `inspire` каждый час.

В новом приложении есть пример команды `inspire` в файле `inspire.go`. Она выводит вдохновляющую цитату при запуске `laravel inspire`. Пример показывает, как устроена команда. Когда напишете свою, пример можно удалить. Также удалите `&Inspire{}` из `All` в `commands.go` и соответствующую запись в `schedule.go`.

<a name="events-and-listeners"></a>
### События и listener

В каталоге `events` лежат [события](events.md). Событие — это структура, которая описывает действие приложения, например `OrderPlaced`. В каталоге `listeners` лежат функции, которые реагируют на события. В `listeners.go` они перечислены в `All`. Например, listener `SendOrderConfirmation` может отправлять каждому покупателю квитанцию по электронной почте. В новом приложении есть событие `ExampleEvent` в `events/example.go` и listener `HandleExample` в `listeners/example.go`. Когда напишете свои, эти примеры можно удалить.

<a name="jobs"></a>
### Job

В каталоге `jobs` лежат [job в queue](queues.md#creating-jobs). В `jobs.go` список `All` содержит по одному значению каждого типа job. Сначала список пуст. Команда `laravel make:job` добавляет каждый созданный job в `jobs.All`.

<a name="adding-your-own-packages"></a>
### Добавление своих пакетов

По мере роста приложения появится код, для которого ещё нет пакета. Для каждого вида кода заведите свой пакет. Вот распространённые варианты:

| Пакет | Содержимое |
| --- | --- |
| `features/` | [Feature flag](feature-flags.md#defining-features). |
| `lang/` | [Переводы](localization.md), которые `lang.go` встраивает в исполняемый файл. |
| `mails/` | [Mailable](mail.md#writing-mailables). |
| `notifications/` | [Уведомления](notifications.md#writing-notifications). |
| `policies/` | [Policy для авторизации](authorization.md#writing-policies). |

Называйте пакет по тому, что он предоставляет, например `billing` с функцией `billing.Charge`, а не по виду кода, который в нём лежит (например, `util`). Размещайте пакеты в корне приложения: каталог `internal` здесь не нужен, потому что другие модули не импортируют ваше приложение.

Laravel не просматривает каталоги и запускает только код, перечисленный в `bootstrap.Options`. Mailable и policy перечислять не нужно: их вызывает ваш код. Job, listener, команды и feature flag нужно перечислять, даже если они находятся в отдельных пакетах. Например, job `FulfillOrder` находится в пакете `store`, поэтому в `jobs.All` он указан с именем этого пакета:

```go
// jobs/jobs.go
package jobs

import "app/store"

var All = []any{
	store.FulfillOrder{},
}
```

> [!WARNING]
> Если забыть добавить job в список, при отправке этого job вернётся ошибка с указанием, что его нужно добавить. Если забыть добавить listener, Laravel его не вызовет и никакого предупреждения не будет.
