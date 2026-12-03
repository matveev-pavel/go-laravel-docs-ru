# Feature Flags

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Таблица значений](#the-features-table)
- [Определение feature flag](#defining-features)
    - [Список feature flag](#listing-your-features)
    - [Имена в хранилище](#stored-names)
    - [Запросы к базе данных, сервисы и конфигурация](#services-and-config)
- [Небулевы значения](#rich-values)
- [Проверка feature flag](#checking-features)
    - [Пользователи](#users)
    - [Команды и другие области действия](#teams-and-other-scopes)
    - [Гости](#guests)
    - [Глобальные feature flag](#application-wide-features)
    - [Middleware](#middleware)
    - [Передача значений на страницы](#sharing-features-with-pages)
    - [Жадная загрузка](#eager-loading)
- [Hook перед проверкой](#before-hooks)
- [Обновление значений](#updating-values)
    - [Обновление во всех областях действия](#every-scope-at-once)
    - [Удаление сохранённых значений](#purging-features)
- [Работа с feature flag по имени](#features-by-name)
- [Собственные хранилища значений](#feature-stores-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

С помощью feature flag можно включать новые возможности постепенно, без отдельного deploy на каждом этапе. Например, сначала можно открыть новый API сотрудникам, затем дать доступ одному клиенту из ста, а со временем открыть его для всех. Можно также проводить A/B-эксперименты. Например, показывать каждому пользователю кнопку «Купить сейчас» в одном из трёх цветов, а затем оставить цвет, который принёс больше всего продаж.

В Laravel каждый feature flag задаётся функцией Go, которая определяет его первое значение для пользователя, команды или всего приложения. Laravel сохраняет это значение, и при следующих запросах пользователь получает тот же результат, пока вы не измените или не удалите значение. Пакет `feature` позволяет определять и проверять feature flag. При проверке передайте контекст, например запрос в обработчике.

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel хранит значения feature flag в базе данных. Благодаря этому все серверы получают одно и то же значение для каждого пользователя, а значения сохраняются после deploy. Хранилище настраивается через переменные окружения:

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `FEATURE_STORE` | `database` | `database`, `memory` или имя хранилища, которое добавил [пакет](packages.md#what-a-package-can-add). |
| `DB_FEATURE_CONNECTION` | База данных по умолчанию | Соединение хранилища `database`, одно из [`cfg.Database.Connections`](database.md#using-more-than-one-database). |
| `DB_FEATURE_TABLE` | `features` | Таблица хранилища `database`. |

Хранилище `memory` держит значения в памяти каждого процесса и теряет их при его остановке. Оно подходит для локальной разработки и тестов. Laravel выбирает его автоматически, если у приложения нет базы данных, то есть если переменная `DATABASE_URL` не задана.

<a name="the-features-table"></a>
### Таблица значений

Хранилище `database` записывает значения в таблицу `features`. Перед первой проверкой feature flag создайте [миграцию](migrations.md), которая вызывает `feature.CreateTable(ctx)`, и добавьте её в [`migrations.All`](migrations.md#registering-migrations):

```go
// database/migrations/2026_01_01_000000_create_features_table.go
package migrations

import (
	"context"

	"go.laravel.com/feature"
)

func createFeaturesTable(ctx context.Context) error {
	return feature.CreateTable(ctx)
}
```

Затем выполните миграции:

```shell
laravel migrate
```

`feature.CreateTable` создаёт таблицу `features` (или таблицу, заданную в `DB_FEATURE_TABLE`) с уникальным индексом по столбцам `name` и `scope`. Если несколько первых проверок идут одновременно, все они получают одно и то же сохранённое значение.

<a name="defining-features"></a>
## Определение feature flag

Чтобы определить feature flag, передайте его имя и функцию в `feature.Define`, а результат присвойте переменной уровня пакета в пакете `features`. Функция принимает контекст и область действия, обычно `*models.User`, и возвращает признак того, включён ли feature flag. Например, если у модели `User` есть поле `IsStaff`, этот feature flag открывает новый API сотрудникам и одному из ста остальных пользователей:

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/lottery"

	"app/models"
)

var NewAPI = feature.Define("new_api", func(ctx context.Context, user *models.User) (bool, error) {
	return user.IsStaff || lottery.Odds(1, 100).Draw(ctx), nil
})
```

Функция выполняется для пользователя один раз, при первой проверке feature flag, и Laravel сохраняет результат. При следующих проверках Laravel читает сохранённое значение без повторного вызова функции. Так для каждого пользователя [лотерея](lottery.md) проводится один раз, и её результат сохраняется.

<a name="listing-your-features"></a>
### Список feature flag

Laravel должен знать обо всех feature flag, которые определены в приложении, поэтому перечислите их в `Options.Features`. Laravel использует этот список, чтобы проверить уникальность имён, [передать](#sharing-features-with-pages) все feature flag на страницы и сохранить значения перечисленных feature flag при [удалении](#purging-features) значений для тех, которые вы убрали из приложения. Храните список в `features.All`, рядом с определениями, и передайте его в `Options.Features` в файле `bootstrap/app.go`:

```go
// features/features.go
var All = []feature.Definition{NewAPI, PurchaseButton, BillingV2}
```

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Features: features.All,
}
```

Проверка feature flag, которого нет в списке, вызывает панику с сообщением о том, что его нужно добавить. [Пакет](packages.md#feature-flags) добавляет собственные feature flag через `app.Features` при регистрации, поэтому перечислять их самостоятельно не нужно.

<a name="stored-names"></a>
### Имена в хранилище

Laravel записывает каждое значение под именем, которое вы передали в `feature.Define`, независимо от имени переменной Go. Если изменить имя feature flag, все значения, записанные под прежним именем, станут недоступны. При переименовании переменной сохраните имя в хранилище:

```go
var NewServersAPI = feature.Define(
	"new_api",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user.IsStaff, nil
	},
)
```

Именем может быть любой текст. Например, для страниц приложения и интерфейса администратора можно выбрать понятное имя `purchase-button`.

<a name="services-and-config"></a>
### Запросы к базе данных, сервисы и конфигурация

Функция feature flag получает контекст проверки и может перед вычислением значения обратиться к базе данных или вызвать другой сервис. Например, этот feature flag включает новый редактор для авторов, у которых опубликовано не меньше десяти записей:

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/model"

	"app/models"
)

var NewEditor = feature.Define("new_editor", func(ctx context.Context, user *models.User) (bool, error) {
	published, err := model.Query[models.Post]().
		Where("user_id", "=", user.ID).
		WhereNotNull("published_at").
		Count(ctx)
	if err != nil {
		return false, err
	}

	return published >= 10, nil
})
```

Если функция возвращает ошибку, проверка завершается с той же ошибкой. Laravel не сохраняет значение и при следующей проверке снова вызывает функцию.

Через контекст доступно и само приложение. Функция может получить его [сервисы](services.md) через `services.From(ctx)`, а конфигурацию — через `config.From(ctx)`. Функция выполняется только при первой проверке для данной области действия, поэтому дальнейшие изменения конфигурации не влияют на уже сохранённые значения.

<a name="rich-values"></a>
## Небулевы значения

У feature flag может быть больше двух состояний. Если в эксперименте несколько вариантов, например вы тестируете три цвета кнопки «Купить сейчас», пусть функция возвращает выбранный вариант. Подойдёт любой тип, который поддерживает `encoding/json`. Нулевое значение типа (`""` или нулевой указатель) означает, что feature flag выключен:

```go
// features/features.go
type ButtonColor string

const (
	BlueSapphire ButtonColor = "blue-sapphire"
	SeafoamGreen ButtonColor = "seafoam-green"
	TartOrange   ButtonColor = "tart-orange"
)

var PurchaseButton = feature.Define(
	"purchase-button",
	func(ctx context.Context, user *models.User) (ButtonColor, error) {
		colors := []ButtonColor{BlueSapphire, SeafoamGreen, TartOrange}

		return colors[user.ID%3], nil
	},
)
```

Laravel хранит небулево значение в формате JSON (например, `"seafoam-green"`). Если сохранённое значение больше не удаётся декодировать в тип feature flag, например после замены строки на структуру, Laravel снова выполняет функцию и сохраняет новый результат.

<a name="checking-features"></a>
## Проверка feature flag

Для каждой проверки указывают feature flag и область его действия: пользователя, команду или другое значение, для которого нужно вычислить результат. Чтобы проверить feature flag, передайте область действия в `feature.For`, затем вызовите `Active` или `Value` с запросом или другим контекстом.

<a name="users"></a>
### Пользователи

При проверке feature flag Laravel вызывает у переданного объекта метод `FeatureScope`. Он возвращает ключ, под которым Laravel хранит значения для этой области действия. Добавьте к модели `User` метод `FeatureScope` в файле `models/user.go` и формируйте в нём ключ через `feature.KeyOf`:

```go
// models/user.go
func (u *User) FeatureScope() string {
	return feature.KeyOf("User", u.ID)
}
```

В обработчике получите вошедшего пользователя через `r.User`, передайте его в `feature.For` и вызовите `Active`:

```go
package servers

import (
	"go.laravel.com/feature"
	"go.laravel.com/web"

	"app/features"
	"app/handlers/servers/v1"
	"app/handlers/servers/v2"
	"app/models"
)

func Index(r *web.Request) *web.Response {
	user := r.User[models.User]()
	active, err := feature.For(user).Active(r, features.NewAPI)
	if err != nil {
		return web.Fail(err)
	}
	if active {
		return v2.Index(r)
	}

	return v1.Index(r)
}
```

Чтобы получить типизированное значение, которое вернула функция, вызовите `Value`. Так можно получить и `bool`, и [небулево значение](#rich-values):

```go
color, err := feature.For(user).Value(r, features.PurchaseButton)
if err != nil {
	return web.Fail(err)
}

if color == "" {
	// Don't show the button...
} else {
	// Show the button in this color...
}
```

Laravel держит каждое значение в памяти до конца запроса. Если несколько раз проверить один и тот же feature flag для одного пользователя, Laravel обратится к хранилищу только один раз. При новом запросе Laravel снова обращается к хранилищу. [Команда](console.md) или [job в queue](queues.md) проверяет feature flag с полученным `ctx`. При каждом запуске команды и каждой попытке выполнения job значения заново читаются из хранилища.

<a name="teams-and-other-scopes"></a>
### Команды и другие области действия

Чтобы задать feature flag для всей команды, добавьте к модели `Team` метод `FeatureScope`. Это пригодится, например, если все участники команды должны одновременно увидеть новую страницу оплаты:

```go
// models/team.go
func (t *Team) FeatureScope() string {
	return feature.KeyOf("Team", t.ID)
}
```

Передайте в `feature.KeyOf` короткое обозначение типа, которое не будет меняться, например `"Team"`. Если изменить это обозначение, все ранее сохранённые значения для команд станут недоступны.

Функция feature flag для команды принимает `*models.Team`. В этом примере feature flag включает новую страницу оплаты для команд с 50 и более местами, а также для одной из ста команд меньшего размера:

```go
var BillingV2 = feature.Define("billing_v2", func(ctx context.Context, team *models.Team) (bool, error) {
	return team.Seats >= 50 || lottery.Odds(1, 100).Draw(ctx), nil
})
```

Затем проверьте feature flag для команды, которую вы загрузили:

```go
active, err := feature.For(team).Active(r, features.BillingV2)
if err != nil {
	return web.Fail(err)
}
if active {
	return web.Redirect("/billing/v2")
}
```

Тип каждого feature flag привязан к типу его области действия, поэтому код, который проверяет feature flag команды для пользователя, не скомпилируется.

<a name="guests"></a>
### Гости

Если никто не вошёл в систему, `r.User` возвращает нулевой указатель на пользователя, поэтому обработчики из примеров выше работают и на страницах, доступных гостям. Для нулевого указателя feature flag выключен, и Laravel не вызывает его функцию. Чтобы вычислять значение и для гостей, вызовите `ForGuests` при определении feature flag. Тогда при проверке для гостя Laravel передаст в функцию нулевой указатель на пользователя. Сохранённое значение будет общим для всех гостей:

```go
var HolidayBanner = feature.Define(
	"holiday_banner",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user == nil || !user.IsStaff, nil
	},
).ForGuests()
```

<a name="application-wide-features"></a>
### Глобальные feature flag

Если у feature flag одно значение для всех, как у баннера о плановых работах, определите его с помощью функции, которая принимает `feature.Global` вместо области действия:

```go
var MaintenanceBanner = feature.Define(
	"maintenance_banner",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)
```

Проверяйте и обновляйте глобальные feature flag с помощью функций уровня пакета `feature`. Область действия при вызове указывать не нужно:

```go
active, err := feature.Active(r, features.MaintenanceBanner)
if err != nil {
	return web.Fail(err)
}

if active {
	// Show the banner...
}
```

<a name="middleware"></a>
### Middleware

Чтобы маршрут был доступен только пользователям, для которых включён feature flag, подключите `middleware.RequireFeature` в файле маршрутов. Если область действия — пользователь, middleware автоматически получает вошедшего пользователя из запроса. Для feature flag с типом `feature.Global` он проверяет значение в глобальной области действия. Если feature flag выключен, Laravel отвечает `400 Bad Request`:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/features"
	"app/handlers/servers"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(middleware.RequireFeature(features.NewAPI)).
		Get("/servers", servers.Index)
}
```

Если для доступа к маршруту нужны сразу несколько включённых feature flag, подключите по одному `RequireFeature` для каждого. Чтобы вернуть другой ответ при выключенном feature flag, например перенаправить пользователя на страницу смены тарифа, передайте обработчик в `Otherwise`. Он выполнится вместо обработчика маршрута:

```go
route.Middleware(
	middleware.RequireFeature(features.NewAPI).Otherwise(func(r *web.Request) *web.Response {
		return web.Redirect("/upgrade")
	}),
).Get("/servers", servers.Index)
```

Если нужна другая область действия, например команда, вызовите в цепочке `For` и передайте функцию, которая определит область действия по запросу:

```go
route.Middleware(
	middleware.RequireFeature(features.BillingV2).For(func(r *web.Request) (*models.Team, error) {
		team, err := model.FromRoute[models.Team](r, "team")

		return &team, err
	}),
).Get("/teams/{team}/billing", billing.Show)
```

<a name="sharing-features-with-pages"></a>
### Передача значений на страницы

На странице значения feature flag часто нужны, чтобы показывать или скрывать элементы интерфейса, например ссылку, или выбирать цвет кнопки. `All` возвращает значения всех feature flag для данного типа области действия. Ключами служат имена feature flag в хранилище. Для выключенного feature flag значение равно `false`, а для небулева значения возвращается сам вариант (например, `"seafoam-green"`). Эту map можно преобразовать в JSON, доступный страницам приложения:

```json
{ "new_api": true, "purchase-button": "seafoam-green", "holiday_banner": false }
```

Если приложение использует [Inertia](inertia.md), добавьте map в props, которые возвращает функция `share` в файле `bootstrap/app.go`. Тогда она будет доступна на каждой странице:

```go
// bootstrap/app.go
func share(r *web.Request) (inertia.Props, error) {
	user := models.CurrentUser(r)

	flags, err := feature.For(user).All(r)
	if err != nil {
		return nil, err
	}

	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": user,
		"features":  flags,
	}, nil
}
```

В map, которую возвращает `feature.For(user).All`, нет глобальных feature flag. Если они тоже нужны на страницах, добавьте map, которую возвращает `feature.All(r)`.

Если страницы приложения построены на [представлениях](views.md), в каждом из них есть встроенная функция `feature`. Она проверяет feature flag по имени в хранилище для вошедшего пользователя, а глобальный feature flag проверяет для всего приложения. Если feature flag выключен, функция возвращает нулевое значение его типа (`false` или `""`). Для небулева значения она возвращает само значение. Если feature flag с таким именем не определён, рендеринг завершается ошибкой:

```html
{{if feature "new_api"}}
	<a href="/api/docs">Try the new API</a>
{{end}}

{{if eq (feature "purchase-button") "tart-orange"}}
	<button class="bg-orange-500">Buy now</button>
{{end}}
```

Если область действия feature flag — другая модель, например команда, передайте её вторым аргументом. Так же укажите область действия в представлении письма, в котором нет вошедшего пользователя:

```html
{{if feature "billing_v2" .Team}}
	<a href="/billing">Manage billing</a>
{{end}}
```

> [!WARNING]
> Скрывая ссылку или кнопку, вы не защищаете маршрут, на который она ведёт. Всегда проверяйте feature flag и в обработчике маршрута или защитите маршрут с помощью [`RequireFeature`](#middleware).

<a name="eager-loading"></a>
### Жадная загрузка

Если при выводе списка областей действия, например таблицы команд, проверять feature flag для каждой из них, Laravel выполнит отдельный запрос к хранилищу для каждой команды. Чтобы прочитать значения для всех команд одним запросом, перед циклом передайте команды в `feature.Load`:

```go
if err := feature.Load(r, features.BillingV2, teams...); err != nil {
	return web.Fail(err)
}

for _, team := range teams {
	billing, err := feature.For(team).Active(r, features.BillingV2)
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

<a name="before-hooks"></a>
## Hook перед проверкой

Иногда значение feature flag нужно временно переопределить, сохранив прежние значения. Например, если при постепенном запуске нового процесса оформления заказа обнаружилась ошибка, можно на время исправления оставить его доступным только сотрудникам. Hook перед проверкой выполняется при каждой проверке до того, как Laravel прочитает сохранённое значение. Он может определить результат проверки без записи в хранилище. Чтобы добавить его к feature flag, вызовите `Before`. В этом примере новый процесс оформления заказа видят только сотрудники, пока для `CHECKOUT_PAUSED` задано значение `true` в файле `.env`:

```go
// features/features.go
var NewCheckout = feature.Define(
	"new_checkout",
	func(ctx context.Context, user *models.User) (bool, error) {
		return lottery.Odds(1, 10).Draw(ctx), nil
	},
).Before(func(ctx context.Context, user *models.User) (bool, bool) {
	if os.Getenv("CHECKOUT_PAUSED") != "true" {
		return false, false
	}

	return user.IsStaff, true
})
```

Hook возвращает значение и признак того, должно ли оно стать результатом проверки. Если признак равен `true`, проверка возвращает значение из hook, а в хранилище остаётся прежнее значение. Если он равен `false`, проверка возвращает сохранённое значение. Когда вы уберёте `CHECKOUT_PAUSED`, каждый пользователь снова получит своё сохранённое значение. При запуске приложения Laravel загружает переменные из `.env` в окружение процесса, поэтому они доступны через `os.Getenv`.

<a name="updating-values"></a>
## Обновление значений

Из обработчика, команды или job можно самостоятельно изменить сохранённое значение для нужной области действия, например чтобы дать клиенту ранний доступ к новому API:

```go
flags := feature.For(user)

err := flags.Activate(r, features.NewAPI)
err = flags.ActivateWith(r, features.PurchaseButton, features.TartOrange)
err = flags.Deactivate(r, features.NewAPI)
err = flags.Forget(r, features.PurchaseButton)
```

Используйте `Activate` для feature flag, возвращающих `bool`, и `ActivateWith` для feature flag с небулевым значением. Метод `Forget` удаляет сохранённое значение, поэтому при следующей проверке функция снова выполнится. Для глобальных feature flag вызывайте одноимённые функции пакета `feature`, например `feature.Deactivate(r, features.MaintenanceBanner)`.

<a name="every-scope-at-once"></a>
### Обновление во всех областях действия

Когда новую возможность можно открыть всем или в эксперименте определился лучший вариант, вызовите `feature.ForEveryone`, чтобы разом обновить все сохранённые значения feature flag:

```go
err := feature.ForEveryone().Activate(r, features.NewAPI)

err = feature.ForEveryone().ActivateWith(r, features.PurchaseButton, features.SeafoamGreen)
```

`Activate`, `ActivateWith` и `Deactivate` меняют только уже сохранённые значения. Пользователь, для которого feature flag ещё не проверяли, при первой проверке получит результат функции. Поэтому, завершая постепенный запуск, обновите и саму функцию. Метод `Forget` удаляет все сохранённые значения feature flag. В каждой области действия при следующей проверке функция выполнится заново.

<a name="purging-features"></a>
### Удаление сохранённых значений

Команда `feature:purge` удаляет сохранённые значения feature flag, имена которых вы указали. Если feature flag по-прежнему определён в коде, при следующей проверке в каждой области действия его функция выполнится заново. Если вы убрали feature flag из кода, команда удалит оставшиеся от него значения:

```shell
laravel feature:purge new_api purchase-button
```

Если запустить `feature:purge` без имён, команда удалит все сохранённые значения, и значения всех feature flag будут вычислены заново. Чтобы сохранить значения отдельных feature flag, передайте по одному `--except` для каждого из них. Можно также передать `--except-defined` (например, при deploy), чтобы удалить значения только тех feature flag, которых больше нет в `Options.Features`:

```shell
laravel feature:purge --except-defined
```

<a name="features-by-name"></a>
## Работа с feature flag по имени

Дашборд администратора или API получает имена feature flag в виде текста, без привязки к переменным Go. Чтобы найти feature flag по имени в хранилище, вызовите `feature.Find`. Функция возвращает feature flag в виде `feature.Definition`, а если feature flag с таким именем не определён в приложении, сообщает об этом значением `false`. Методы `ValueOf` и `Set` принимают `Definition` и работают со значениями без заранее заданного типа, например с JSON из запроса.

В этом примере обработчик запроса `PUT /admin/users/{user}/features` задаёт значение feature flag для пользователя. Разрешите доступ к маршруту только администраторам, как описано в руководстве по [авторизации](authorization.md):

```go
package admin

import (
	"net/http"

	"go.laravel.com/feature"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func UpdateFeature(r *web.Request) *web.Response {
	type featureInput struct {
		Name  string `json:"name"`
		Value any    `json:"value"`
	}
	input, err := r.Bind[featureInput]()
	if err != nil {
		return web.Fail(err)
	}

	flag, ok := feature.Find(r, input.Name)
	if !ok {
		return web.Abort(http.StatusNotFound)
	}

	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	if err := feature.For(&user).Set(r, flag, input.Value); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

Передайте значение в том виде, в каком оно кодируется для типа feature flag, например `"seafoam-green"` для `features.SeafoamGreen`. Чтобы выключить feature flag, передайте `false` или `null`. Если значение не соответствует типу feature flag, Laravel отвечает кодом `422`, указывает имя feature flag и ничего не сохраняет. Чтобы получить список всех feature flag, определённых в приложении, вызовите `feature.Defined(r)`.

<a name="feature-stores-of-your-own"></a>
## Собственные хранилища значений

Чтобы хранить значения feature flag в другом бэкенде, например в Redis или во внешнем сервисе feature flag, реализуйте интерфейс `feature.Store`. Каждое значение — это JSON для одного feature flag в одной области действия. Ключ записи состоит из имени feature flag и ключа области действия. Хранилище сохраняет байты и возвращает их без изменений:

```go
type Store interface {
	Get(ctx context.Context, features, scopes []string) (map[feature.Pair][]byte, error)
	Add(ctx context.Context, feature, scope string, value []byte) ([]byte, error)
	Set(ctx context.Context, feature, scope string, value []byte) error
	UpdateAll(ctx context.Context, feature string, value []byte) error
	Forget(ctx context.Context, feature, scope string) error
	Purge(ctx context.Context, features ...string) error
	Names(ctx context.Context) ([]string, error)
}
```

Что должен делать каждый метод, описано в его документационном комментарии. Метод `Add` должен проверить наличие значения и сохранить его за одну атомарную операцию. Например, можно вставить запись, игнорируя конфликт по уникальному ключу. Тогда одновременные первые проверки получат одно и то же значение.

Зарегистрируйте хранилище под выбранным именем в опции `Register` в файле `bootstrap/app.go`. В этом примере `stores` — ваш пакет, в котором реализовано хранилище на Redis:

```go
return laravel.Options{
	// ...

	Features: features.All,
	Register: func(app *laravel.Registrar) error {
		app.FeatureStore("redis", stores.NewRedisFeatureStore(
			app.Env().String("REDIS_ADDR", "127.0.0.1:6379"),
		))

		return nil
	},
}
```

Затем выберите хранилище в `.env`, указав `FEATURE_STORE=redis`. Хранилище выбирается через `FEATURE_STORE`, поэтому тесты продолжат использовать хранилище `memory`, которое они выбирают автоматически. Пакет регистрирует хранилище так же: вызывает `app.FeatureStore` в своём методе `Register`. Подробнее об этом в разделе [о том, что может добавить пакет](packages.md#what-a-package-can-add) руководства по пакетам.

<a name="testing"></a>
## Тестирование

Тесты используют хранилище `memory`, и каждый тест создаёт свой экземпляр приложения. Поэтому каждый тест начинается с пустого хранилища и не требует таблицы значений feature flag.

Чтобы закрепить одно значение feature flag для всех областей действия до конца теста, передайте контекст клиента в `feature.Fake`:

```go
package feature_test

import (
	"testing"

	"go.laravel.com/feature"

	"app/features"
	"app/tests"
)

func TestTheNewAPIListsServers(t *testing.T) {
	client := tests.New(t)
	feature.Fake(client.Context(), features.NewAPI, true)
	feature.Fake(client.Context(), features.PurchaseButton, features.TartOrange)

	client.Get("/api/servers").AssertOK()
}
```

Чтобы поменять значение по ходу теста, ещё раз вызовите `feature.Fake`. Чтобы возвращать разные значения для разных областей действия, передайте в `feature.FakeUsing` функцию, которая принимает область действия feature flag (например, `*models.User`) и возвращает значение для неё:

```go
feature.FakeUsing(client.Context(), features.NewAPI, func(user *models.User) bool {
	return user.ID == 1
})
```

Если значение feature flag зависит от розыгрыша [лотереи](lottery.md#testing), можно также создать клиент с опцией `laraveltest.Lottery(lottery.AlwaysWin)` или `laraveltest.Lottery(lottery.AlwaysLose)`. В HTTP-тестах, где важно значение конкретного feature flag, лучше использовать `feature.Fake`, а не `lottery.Fix`: middleware сессии может исчерпать заданные результаты розыгрышей ещё до запуска вашего обработчика.
