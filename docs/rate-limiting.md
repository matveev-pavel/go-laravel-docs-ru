# Ограничение частоты

- [Введение](#introduction)
    - [Настройка cache](#cache-configuration)
- [Ограничение частоты запросов к маршрутам](#throttling-routes)
    - [Как считаются запросы](#how-requests-are-counted)
    - [Несколько лимитов](#several-limits)
    - [Один лимит на всех клиентов](#one-limit-for-every-client)
    - [Выбор лимита для каждого запроса](#choosing-a-limit-for-each-request)
    - [Ответы](#responses)
- [Ограничение частоты в своём коде](#limiting-your-own-code)
    - [Сброс счётчика попыток](#clearing-attempts)
    - [Выборочный учёт попыток](#counting-only-some-attempts)
    - [Вне запроса](#outside-a-request)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Ограничение частоты позволяет задать, сколько раз за определённый промежуток времени можно выполнить действие. Например, можно разрешить каждому пользователю отправлять 60 сообщений в минуту. Когда пользователь превышает этот лимит, Laravel отклоняет его следующие запросы, возвращая `429 Too Many Requests`.

Лимиты также помогают защитить приложение от подбора паролей при входе, не дают клиентам с большим потоком запросов к API замедлять приложение для других пользователей и позволяют фоновым job укладываться в квоты сторонних API, к которым они обращаются.

<a name="cache-configuration"></a>
### Настройка cache

Laravel учитывает попытки в [хранилище cache](cache.md), которое приложение использует по умолчанию. Ограничение частоты поддерживают все три хранилища: `memory`, `database` и `redis`. Хранилище `memory` доступно только внутри одного процесса и очищается при его перезапуске, поэтому используйте его только при локальной разработке и в тестах. В production используйте `database` или `redis`: значения счётчиков сохранятся после deploy и будут общими для всех серверов приложения. Хранилище `discard` вообще не ведёт счётчиков. При использовании `discard` Laravel не применяет лимиты.

<a name="throttling-routes"></a>
## Ограничение частоты запросов к маршрутам

Чтобы ограничить частоту запросов к маршруту, подключите к нему в файле маршрутов middleware для ограничения частоты из пакета `middleware`. Например, этот маршрут позволяет каждому клиенту отправлять до 60 сообщений в минуту:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/messages"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Post("/messages", messages.Store).
		Middleware(middleware.ThrottlePerMinute(60))
}
```

Помимо `middleware.ThrottlePerMinute`, можно использовать `middleware.ThrottlePerSecond`, `middleware.ThrottlePerHour`, `middleware.ThrottlePerDay` или `middleware.ThrottlePer` со своим промежутком времени (`middleware.ThrottlePer(100, 5*time.Minute)`). Каждая функция возвращает значение типа `middleware.Throttle`, которое можно настроить цепочкой вызовов методов.

Лимиты не сбрасываются разом в конце периода. Laravel использует алгоритм [token bucket](https://en.wikipedia.org/wiki/Token_bucket): клиент может израсходовать весь запас попыток за короткое время, после чего запас будет равномерно пополняться. При лимите в 60 запросов в минуту клиент, отправивший 60 запросов за несколько секунд, сможет отправить следующий примерно через секунду и затем отправлять по одному запросу каждую секунду.

`Throttle` — обычный [middleware](middleware.md), поэтому его можно подключить к группам маршрутов и группам middleware. Чтобы ограничить частоту запросов ко всем маршрутам API, добавьте ограничитель в конец группы middleware `api` в `bootstrap/app.go`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.API.Append(middleware.ThrottlePerMinute(60))
},
```

У маршрутов с одинаковым лимитом счётчик каждого клиента общий. Например, отправив 60 запросов к `/messages` из примера выше, клиент исчерпает запас и для всех остальных маршрутов с лимитом в 60 запросов в минуту. Чтобы у маршрута был свой счётчик, добавьте в цепочку вызов `WithBucket` с именем счётчика:

```go
route.Post("/uploads", uploads.Store).
	Middleware(middleware.ThrottlePerMinute(60).WithBucket("uploads"))
```

Если маршрут входит в несколько групп и в каждой есть ограничитель, запрос учитывается каждым из них. Чтобы отключить ограничитель группы для отдельного маршрута, например для health check, к которому регулярно обращается сервис мониторинга, вызовите у маршрута [`Without`](middleware.md#excluding-middleware):

```go
route.Get("/status", status.Show).Without(middleware.Throttle{})
```

<a name="how-requests-are-counted"></a>
### Как считаются запросы

Laravel учитывает запросы вошедшего пользователя по его ID, поэтому для всех его устройств и IP-адресов действует один лимит. Запросы гостя Laravel учитывает по адресу клиента, который сообщают [доверенные прокси](middleware.md#trusting-proxies). У каждого IPv4-адреса свой лимит. Для всех IPv6-адресов в одной сети `/64` действует общий лимит, поэтому смена адреса в пределах этой сети не сбрасывает счётчик.

Laravel определяет вошедшего пользователя по сессии или через [guard запроса](authentication.md#stateless-authentication), например `apitokens.User`, который читает token для API. Guard запроса аутентифицирует пользователя внутри `auth.Via`, поэтому подключайте ограничитель после `auth.Via`, чтобы ограничитель мог определить пользователя, а не учитывал его как гостя:

```go
import "go.laravel.com/auth"

route.Middleware(auth.Via(apitokens.User), middleware.ThrottlePerMinute(60)).
	Get("/me", users.Me)
```

<a name="several-limits"></a>
### Несколько лимитов

Иногда одного промежутка времени недостаточно. Например, маршрут экспорта может пропускать всплески до 10 операций экспорта за минуту при общем лимите в 100 операций в сутки. Добавьте в цепочку вызов `WithLimits` с дополнительными значениями `rate.Limit`. Запрос дойдёт до обработчика, только если укладывается во все лимиты:

```go
route.Prefix("/exports").
	Middleware(middleware.ThrottlePerMinute(10).WithLimits(rate.PerDay(100))).
	Group(func(route *routing.Router) {
		// ...
	})
```

<a name="one-limit-for-every-client"></a>
### Один лимит на всех клиентов

Некоторые лимиты защищают приложение целиком, а не каждого пользователя в отдельности. Например, можно ограничить общее число регистраций в минуту по всем запросам. Добавьте в цепочку вызов `Globally`, чтобы все клиенты использовали общий счётчик. Задайте ему имя через `WithBucket`, чтобы он не совпал со счётчиками других глобальных ограничителей:

```go
route.Post("/signups", signups.Store).
	Middleware(middleware.ThrottlePerMinute(1000).WithBucket("signups").Globally())
```

<a name="choosing-a-limit-for-each-request"></a>
### Выбор лимита для каждого запроса

Если лимит зависит от того, кто отправил запрос (например, на платных тарифах квоты API выше), напишите [middleware](middleware.md#defining-middleware), который для каждого запроса создаёт `Throttle` и вызывает его метод `Handle`.

Допустим, каждый `models.User` входит в `models.Team`, а тариф команды задаёт `APIRequestsPerMinute`. Этот middleware добавляет в цепочку вызов `WithKey`, чтобы у всех участников команды вошедшего пользователя был общий счётчик. Для гостей действует более низкий лимит:

```go
package teams

import (
	"fmt"

	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

// ThrottleAPI limits each team's API requests to its plan's limit.
type ThrottleAPI struct{}

func (ThrottleAPI) Handle(r *web.Request, next web.Next) *web.Response {
	if !auth.Check(r) {
		return middleware.ThrottlePerMinute(10).Handle(r, next)
	}

	user := r.User[models.User]()

	team, err := model.Find[models.Team](r, user.TeamID)
	if err != nil {
		return web.Fail(err)
	}

	return middleware.ThrottlePerMinute(team.APIRequestsPerMinute).
		WithKey(fmt.Sprintf("team:%d", team.ID)).
		Handle(r, next)
}
```

`WithBucket` задаёт имя счётчика для функции приложения или группы маршрутов. `WithKey` определяет, чьи запросы учитываются, и заменяет ключ, который обычно строится по ID вошедшего пользователя или по сети клиента. `Globally` делает счётчик общим для всех клиентов. Можно совместить `WithBucket` и `WithKey`, чтобы с одним ключом вести отдельный счётчик для каждой функции приложения. Явно заданное имя счётчика не зависит от лимитов. Поэтому значение счётчика команды сохраняется, даже если лимит по тарифу меняется.

Затем подключите `teams.ThrottleAPI` к маршрутам или группам маршрутов в `routes/web.go`:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/projects"
	"app/teams"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Prefix("/api").
		Middleware(teams.ThrottleAPI{}).
		Group(func(route *routing.Router) {
			route.Get("/projects", projects.Index)
			route.Post("/projects", projects.Store)
		})
}
```

<a name="responses"></a>
### Ответы

Laravel добавляет два заголовка к каждому ответу маршрута с ограничением частоты. В них указаны лимит маршрута и число попыток, оставшихся у клиента:

```text
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
```

Запросы сверх лимита до обработчика не доходят. Laravel возвращает `429 Too Many Requests` с заголовком `Retry-After`, в котором указано, сколько секунд клиенту следует подождать перед новой попыткой.

Ответ `429` возникает из-за [ошибки](errors.md) типа `*rate.TooManyAttemptsError`. Если запрос ожидает JSON, Laravel возвращает JSON. В остальных случаях он показывает страницу ошибки. Чтобы вернуть свой ответ, например страницу Inertia с оставшимся временем ожидания, проверьте тип ошибки в функции `Render` опции `Errors` в `bootstrap/app.go`. Laravel добавит в ваш ответ те же заголовки с данными о лимите:

```go
import (
	"errors"
	"math"

	"go.laravel.com/inertia"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

Errors: web.Errors{
	Render: func(r *web.Request, err error) *web.Response {
		tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err)
		if !ok || r.ExpectsJSON() {
			return nil
		}

		seconds := max(int(math.Ceil(tooMany.RetryAfter.Seconds())), 1)

		return inertia.Render("Errors/TooManyAttempts", inertia.Props{"seconds": seconds}).
			WithStatus(429)
	},
},
```

<a name="limiting-your-own-code"></a>
## Ограничение частоты в своём коде

Лимит можно задать и для отдельного действия. Например, внутри обработчика, который выполняет и другие действия, можно разрешить пользователю отправлять не больше 5 сообщений в минуту. Можно также ограничить частоту обращений фонового job к стороннему API. Для этого вызывайте функции пакета `rate` напрямую. Каждая функция принимает первым аргументом контекст (в обработчике это запрос), а вторым — строковый ключ, который указывает, что именно ограничивается, например `messages:`, за которым следует ID пользователя.

`rate.Attempt` учитывает попытку и проверяет, укладывается ли она в лимит. Если попытка разрешена, функция возвращает остаток квоты в `rate.Quota`, а если лимит превышен, возвращает `*rate.TooManyAttemptsError`. Передайте эту ошибку в `web.Fail` внутри обработчика, и при превышении лимита клиент получит такой же ответ `429`, какой отправляет `Throttle`. В этом примере маршрут доступен только вошедшим пользователям, и обработчик позволяет каждому из них отправлять 5 сообщений в минуту:

```go
package messages

import (
	"fmt"

	"go.laravel.com/rate"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	user := r.User[models.User]()

	if _, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5)); err != nil {
		return web.Fail(err)
	}

	// Send the message...

	return web.Back()
}
```

Чтобы ограничить частоту одного и того же действия за несколько промежутков времени, передайте дополнительные лимиты после первого, как при использовании `WithLimits` в middleware маршрута. Попытка разрешена, только если она укладывается во все лимиты. Задайте каждому лимиту разный промежуток времени, поскольку для каждого ключа ведётся один счётчик на каждый промежуток времени:

```go
_, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5), rate.PerDay(100))
```

<a name="clearing-attempts"></a>
### Сброс счётчика попыток

Иногда после успешного действия нужно сбросить лимит для клиента. Например, [`auth.AttemptThrottled`](authentication.md#throttling-login-attempts) сбрасывает счётчик для сочетания логина и сети клиента сразу после успешного входа.

Чтобы задать своё сообщение для пользователей, достигших лимита, вызовите `rate.Attempt` перед `auth.Attempt`. Так одновременные запросы будут учитываться, пока Laravel проверяет пароли. После успешного входа вызовите `rate.Clear`:

```go
package sessions

import (
	"errors"
	"strings"

	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/str"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Login struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerMinute(5)

	key := "login:" + strings.ToLower(str.ASCII(strings.TrimSpace(form.Email))) + "|" + r.IPNetwork()

	if _, err := rate.Attempt(r, key, limit); err != nil {
		if tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
			return web.Fail(tooMany.On(
				"email",
				"Please wait :seconds seconds before signing in again.",
			))
		}

		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, false); err != nil {
		return web.Fail(err)
	}

	if err := rate.Clear(r, key); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}
```

Если показать страницу с кодом `429`, она заменит форму входа, и пользователь потеряет введённые данные. Поэтому обработчик вызывает у ошибки метод `On`, который превращает её в ошибку валидации для поля `email`. Laravel возвращает пользователя к форме, сохранив введённые данные, и показывает сообщение, в котором вместо `:seconds` подставлено время ожидания, округлённое вверх до целых секунд.

<a name="counting-only-some-attempts"></a>
### Выборочный учёт попыток

В других случаях нужно учитывать только неудачные попытки и сохранять их число даже после успешного запроса. Например, при применении купона верный код не должен ни расходовать лимит пользователя, ни сбрасывать счётчик неудачных попыток. Вызовите `rate.Check`, чтобы проверить остаток квоты без учёта текущей попытки. Вызывайте `rate.Hit` только при неудаче.

Этот обработчик позволяет каждому пользователю ввести неверный код купона до 5 раз в час:

```go
package coupons

import (
	"errors"
	"fmt"

	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/rate"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type RedeemCoupon struct {
	Code string `json:"code"`
}

func (f *RedeemCoupon) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Code, rule.Required, rule.Max(64)),
	)
}

func Store(r *web.Request) *web.Response {
	user := r.User[models.User]()

	form, err := r.Validate[RedeemCoupon]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerHour(5)
	key := fmt.Sprintf("coupon-failures:%d", user.ID)

	if _, err := rate.Check(r, key, limit); err != nil {
		return web.Fail(err)
	}

	coupon, err := model.Query[models.Coupon]().
		WhereEq("code", form.Code).
		First(r)
	if _, missing := errors.AsType[*db.NotFoundError](err); missing {
		if hitErr := rate.Hit(r, key, limit); hitErr != nil {
			return web.Fail(hitErr)
		}

		return web.Invalid("code", "That coupon code is invalid.")
	}
	if err != nil {
		return web.Fail(err)
	}

	// Apply coupon...

	return web.Back()
}
```

<a name="outside-a-request"></a>
### Вне запроса

Если [job в queue](queues.md) возвращает `*rate.TooManyAttemptsError` из метода `Handle`, Laravel возвращает job в queue до тех пор, пока лимит не позволит его выполнить. Job при этом не считается завершившимся ошибкой. Например, этот job укладывается в лимит почтового провайдера в 14 отправок в секунду при любом числе worker:

```go
package jobs

import (
	"context"
	"time"

	"go.laravel.com/queue"
	"go.laravel.com/rate"
)

type SendNewsletter struct {
	UserID int64
}

func (SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	if _, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14)); err != nil {
		return err
	}

	// Send the newsletter...

	return nil
}
```

Job с ограничением частоты может много раз вернуться в queue, прежде чем выполнится. Поэтому задайте ему `RetryFor` вместо фиксированного числа попыток. Если ближайшая доступная попытка приходится на время после истечения `RetryFor`, worker сразу завершит job с ошибкой `*rate.TooManyAttemptsError`, а не станет ждать. Чтобы ограничить ещё и число сбоев при выполнении, сохранив возможность возвращать job в queue, задайте `MaxErrors`, как описано в разделе об [ограничении числа ошибок](queues.md#limiting-errors).

Если при превышении лимита job должен вести себя иначе, например пропустить отправку рассылки, проверьте ошибку с помощью `errors.AsType`, а не возвращайте её. Если вернуть `nil`, job завершится без отправки:

```go
_, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14))
if _, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
	return nil
}
if err != nil {
	return err
}

// Send the newsletter...
```

<a name="testing"></a>
## Тестирование

Каждый тест создаёт своё приложение с пустым cache `memory`, поэтому значения счётчиков не переходят из одного теста в другой. Чтобы убедиться, что запас попыток со временем восстанавливается, [переведите время вперёд](testing.md#time-travel) без реального ожидания:

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestMessagesAreThrottled(t *testing.T) {
	client := tests.New(t)

	for range 60 {
		client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
	}

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).
		AssertTooManyRequests().
		AssertHeader("X-RateLimit-Remaining", "0")

	client.Travel(2 * time.Minute)

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
}
```

По умолчанию тестовые запросы приходят с IP-адреса `192.0.2.1`. Используйте `WithIP`, чтобы имитировать нескольких гостей, или `ActingAs`, чтобы проверить лимиты для отдельных пользователей:

```go
client.WithIP("203.0.113.7").PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()

client.ActingAs(&user).PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
```
