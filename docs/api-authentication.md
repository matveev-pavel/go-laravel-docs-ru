# Аутентификация API

- [Введение](#introduction)
- [Начало работы](#getting-started)
    - [Таблица для хранения token](#the-tokens-table)
- [Выпуск token](#issuing-tokens)
    - [Разрешения для token](#token-scopes)
    - [Срок действия token](#token-expiration)
- [Защита маршрутов](#protecting-routes)
    - [Проверка разрешений](#checking-scopes)
- [Отзыв token](#revoking-tokens)
    - [Удаление просроченных token](#pruning-expired-tokens)
- [Аутентификация в мобильных приложениях](#mobile-apps)
    - [Выход из аккаунта](#logging-out)
- [Аутентификация в одностраничных приложениях](#single-page-apps)
    - [Вход в аккаунт и защита от CSRF](#spa-logging-in)
    - [Общая сессия для нескольких поддоменов](#sharing-the-session)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Для аутентификации запросов к маршрутам в `routes/api.go` в Laravel есть два встроенных механизма: персональные token доступа и аутентификация через сессию на основе cookie. Оба механизма используют вашего провайдера пользователей и один и тот же middleware `auth.Authenticate`, независимо от того, кто отправляет запросы: мобильные приложения, скрипты, сторонние интеграции или ваше одностраничное приложение.

По аналогии с персональными token доступа GitHub, Laravel позволяет каждому пользователю создавать несколько token для API в настройках своего аккаунта без сложностей OAuth. Для каждого token можно задать разрешения, которые ограничат доступные действия. Любой token можно отозвать в любой момент. Laravel хранит хеши всех token в одной таблице базы данных и использует заголовок `Authorization: Bearer` для аутентификации входящих запросов.

> [!NOTE]
> Встроенные персональные token доступа Laravel использовать необязательно. Если вы предпочитаете свой формат token для API, свой заголовок для ключа или схему с подписанными учётными данными, зарегистрируйте собственный [guard для запросов](authentication.md#stateless-authentication). Так вы сможете настроить аутентификацию входящих запросов к API под требования вашего приложения.

<a name="getting-started"></a>
## Начало работы

Чтобы включить персональные token доступа, присвойте `m.Tokens` значение `true` в функции `Middleware` в файле `bootstrap/app.go`, там же, где настраиваете [middleware сессии](authentication.md#the-session-middleware). Для работы с token Laravel автоматически использует ваше существующее [соединение с базой данных](database.md#configuration) и вашего провайдера пользователей:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
	m.Tokens = true
	m.TokenPrefix = "acme_"
},
```

Поле `TokenPrefix` необязательное. Характерный префикс позволяет настроить сканер секретов так, чтобы он находил token, случайно попавшие в commit в репозитории. Изменение префикса влияет только на новые token.

<a name="the-tokens-table"></a>
### Таблица для хранения token

Затем создайте [миграцию](migrations.md) для таблицы `personal_access_tokens`:

```shell
laravel make:migration create_personal_access_tokens_table
```

Замените содержимое созданного файла в `database/migrations` следующим кодом, затем выполните команду `laravel migrate`:

```go
package migrations

import (
	"context"

	"go.laravel.com/auth"
)

func createPersonalAccessTokensTable(ctx context.Context) error {
	return auth.CreateTokensTable(ctx)
}
```

Миграция рассчитана на целочисленные ID пользователей. Если вы используете UUID или другое имя таблицы пользователей, можете написать миграцию вручную и настроить столбец `user_id` и его внешний ключ под вашу таблицу:

```go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPersonalAccessTokensTable(ctx context.Context) error {
	return schema.Create(ctx, "personal_access_tokens", func(table *schema.Blueprint) {
		table.ID()

		table.ForeignID("user_id").Index().Constrained().CascadeOnDelete()

		table.String("name")
		table.Char("token").Length(64)
		table.Text("scopes")
		table.Timestamp("last_used_at").Nullable()
		table.Timestamp("expires_at").Nullable().Index()
		table.Timestamp("created_at")
	})
}
```

<a name="issuing-tokens"></a>
## Выпуск token

Чтобы пользователи могли создавать token для API со страницы настроек аккаунта, зарегистрируйте маршрут `POST` в `routes/web.go`. Тогда для создания token потребуется сессия браузера. В обработчике передайте в `auth.CreateToken` вошедшего пользователя и имя нового token:

```go
type CreateToken struct {
	Name string `json:"name"`
}

func (CreateToken) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *CreateToken) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[CreateToken]()
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "plain_text_token", token.PlainText())

	return web.Back()
}
```

Функция `auth.CreateToken` возвращает указатель на `auth.NewAccessToken`. Метод `PlainText()` возвращает строку token в исходном виде, а поле `Token` содержит сохранённую запись `auth.PersonalAccessToken`. Передайте исходное значение через [`inertia.Flash`](inertia.md#flash-data) как одноразовые данные. Так страница настроек сможет показать token один раз в модальном окне или баннере без сохранения в истории браузера.

Laravel хранит хеш учётных данных, вычисленный по SHA-256. Исходное значение доступно только через `auth.NewAccessToken`, поэтому попросите пользователя скопировать его в безопасное место, прежде чем он покинет страницу.

<a name="token-scopes"></a>
### Разрешения для token

По умолчанию у персонального token доступа есть все разрешения. Чтобы ограничить доступные ему действия, передайте `auth.WithScopes(...)` при его создании:

```go
token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name,
	auth.WithScopes("orders:read"),
)
if err != nil {
	return web.Fail(err)
}
```

Имена разрешений вы задаёте сами. [Проверяйте разрешения](#checking-scopes) там, где они требуются: на маршрутах, в обработчиках или в policy.

В настройках аккаунта доступные разрешения обычно выводят в виде флажков, чтобы пользователь мог выбрать, какие из них выдать новому token. Прежде чем передавать присланный список в `auth.WithScopes`, проверьте, что приложение допускает каждое разрешение из списка:

```go
type CreateToken struct {
	Name   string   `json:"name"`
	Scopes []string `json:"scopes"`
}

func (CreateToken) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *CreateToken) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Scopes, rule.Required, rule.Min(1),
			rule.Each(rule.Required, rule.Distinct,
				rule.In("orders:read", "orders:create", "orders:delete"))),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[CreateToken]()
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name,
		auth.WithScopes(form.Scopes...),
	)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "plain_text_token", token.PlainText())

	return web.Back()
}
```

<a name="token-expiration"></a>
### Срок действия token

Token продолжают работать, пока вы их не отзовёте, даже если пользователь изменит или сбросит пароль. Для временной интеграции можно задать срок действия при создании token. Например, следующий token позволяет пользователю импортировать заказы в течение 30 дней:

```go
token, err := auth.CreateToken(r, models.CurrentUser(r), "Trial import",
	auth.WithScopes("orders:create"),
	auth.ExpiresIn(30*24*time.Hour),
)
if err != nil {
	return web.Fail(err)
}
```

<a name="protecting-routes"></a>
## Защита маршрутов

Чтобы защитить маршрут в `routes/api.go`, примените тот же middleware `auth.Authenticate`, который используете для веб-маршрутов:

```go
func API(route *routing.Router, cfg *config.Config) {
	route.Get("/user", me).Middleware(auth.Authenticate{})
}

func me(r *web.Request) *web.Response {
	return web.JSON(models.CurrentUser(r))
}
```

Клиент отправляет свой token в заголовке `Authorization` с каждым запросом по HTTPS:

```shell
curl https://example.com/api/user -H "Authorization: Bearer $TOKEN"
```

Laravel находит token и через провайдера пользователей получает его владельца. Если token действителен, получить пользователя можно через `models.CurrentUser(r)`, `auth.User[models.User](ctx)` и `r.User[models.User]()` без запуска сессии. Аутентификация по token типа Bearer не означает, что пользователь вошёл в аккаунт для маршрутов `web`.

Получив от Laravel ответ с кодом `401`, клиент может проверить заголовок `WWW-Authenticate`, чтобы понять, что делать дальше. Значение `Bearer` означает, что клиенту нужно отправить token. Если клиент отправил недействительный, просроченный или отозванный token, заголовок будет содержать `Bearer error="invalid_token"`. Прежде чем повторить запрос, попросите у пользователя новый token.

<a name="checking-scopes"></a>
### Проверка разрешений

Если вы задали для token [разрешения](#token-scopes), их можно проверять прямо на маршрутах с помощью middleware `auth.RequireScopes`. Например, интеграции с доступом только на чтение можно разрешить получать список заказов и запретить создавать новые. Используйте `auth.RequireScopes`, чтобы потребовать все разрешения из списка, или `auth.RequireAnyScope`, чтобы потребовать хотя бы одно из них:

```go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/orders", orders.Index).
		Middleware(auth.RequireScopes("orders:read"))

	route.Post("/orders", orders.Store).
		Middleware(auth.RequireAnyScope("orders:create", "orders:admin"))
})
```

Если у token нет нужного разрешения, Laravel возвращает ответ с кодом `403`. В заголовке `WWW-Authenticate` этого ответа указаны разрешения, которые нужны для маршрута, например `Bearer error="insufficient_scope", scope="orders:read"`. Неаутентифицированные пользователи при обращении к маршруту с обязательными разрешениями получают ответ с кодом `401`, в заголовке `WWW-Authenticate` которого указаны те же разрешения.

Проверить отдельное разрешение у аутентифицированного пользователя можно через `auth.TokenCan(r, ...)` (или у конкретного пользователя через `auth.TokenCanFor(ctx, user, ...)`), а изучить текущий token — через `auth.CurrentToken(r)`:

```go
if auth.TokenCan(r, "orders:create") {
	// ...
}
```

Разрешения ограничивают действия, которые token позволяет выполнять от имени владельца. Поэтому права самого пользователя всё равно нужно проверять с помощью [policy](authorization.md). Для запросов, аутентифицированных через сессию браузера, `auth.TokenCanFor(ctx, user, ...)` всегда возвращает `true`. Благодаря этому одна и та же policy может защищать и веб-интерфейс, и маршруты API:

```go
func UpdateOrder(order *models.Order) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		return auth.Allow(user.ID == order.UserID && auth.TokenCanFor(ctx, user, "orders:update"))
	}
}
```

<a name="revoking-tokens"></a>
## Отзыв token

Чтобы показать пользователю список его token на странице настроек, воспользуйтесь `auth.Tokens`:

```go
tokens, err := auth.Tokens(r, models.CurrentUser(r))
if err != nil {
	return web.Fail(err)
}
```

Эти записи можно передавать на страницу Inertia или в JSON-ответ, не раскрывая учётные данные и их хеши. В каждой записи есть ID и имя token, его разрешения и метки времени `created_at`, `last_used_at` и `expires_at`. Laravel обновляет `last_used_at` не чаще одного раза в минуту, чтобы пользователь мог видеть, какие устройства ещё активны.

Чтобы отозвать один token, найдите его среди token вошедшего пользователя. Например, обработчик `DELETE /tokens/{id}` для маршрута `web` может выглядеть так:

```go
func Destroy(r *web.Request) *web.Response {
	if err := auth.Authenticated(r); err != nil {
		return web.Fail(err)
	}

	id, err := r.PathInt("id")
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.FindToken(r, models.CurrentUser(r), id)
	if err != nil {
		return web.Fail(err)
	}
	if token == nil {
		return web.Abort(404)
	}

	if err := token.Revoke(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если указанный ID принадлежит token другого пользователя, `auth.FindToken` возвращает `nil, nil`, а обработчик отвечает с кодом `404`. Чтобы отозвать сразу все token пользователя, вызовите `auth.RevokeAllTokens`:

```go
if _, err := auth.RevokeAllTokens(r, models.CurrentUser(r)); err != nil {
	return web.Fail(err)
}
```

<a name="pruning-expired-tokens"></a>
### Удаление просроченных token

Как только срок действия token истекает, он перестаёт работать, но остаётся в базе данных, пока вы его не удалите. Команда `auth:prune-tokens` удаляет token, срок действия которых истёк более 24 часов назад. Срок хранения можно изменить опцией `--hours`, а ежедневный запуск команды можно [запланировать](scheduling.md) в файле `commands/schedule.go`:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("auth:prune-tokens").Daily()
}
```

<a name="mobile-apps"></a>
## Аутентификация в мобильных приложениях

Чтобы пользователям не приходилось копировать token на телефон, можно предложить им вход по адресу электронной почты и паролю. Зарегистрируйте в `routes/api.go` маршрут входа за пределами маршрутов, защищённых `auth.Authenticate`; Laravel сам [ограничивает число попыток ввода пароля](authentication.md#throttling-login-attempts):

```go
route.Post("/tokens", tokens.Store)
```

Приложение также должно отправить имя, по которому пользователь узнает устройство на странице настроек, например «iPhone Тейлора».

`auth.Validate` проверяет только адрес электронной почты и пароль, поэтому, если ваше приложение поддерживает [двухфакторную аутентификацию](two-factor-authentication.md), добавьте необязательное поле `Code`. Если пользователь включил двухфакторную аутентификацию, а в запросе нет кода, верните `{"two_factor": true}`. Тогда приложение сможет запросить код из приложения-аутентификатора или код восстановления и повторить запрос с полем `code`. Проверьте этот код через `auth.VerifyTwoFactor(r, user, form.Code)`:

```go
type Login struct {
	Email      string `json:"email" transform:"lowercase"`
	Password   string `json:"password"`
	DeviceName string `json:"device_name"`
	Code       string `json:"code"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
		rule.Field(&f.DeviceName, rule.Required, rule.Max(255)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.Validate[models.User](r, form.Email, form.Password)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		return web.Invalid("email", "These credentials do not match our records.")
	}

	if auth.HasTwoFactor(user) {
		if form.Code == "" {
			return web.JSON(map[string]bool{"two_factor": true})
		}

		if _, err := auth.VerifyTwoFactor(r, user, form.Code); err != nil {
			return web.Fail(err)
		}
	}

	token, err := auth.CreateToken(r, user, form.DeviceName)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]string{"token": token.PlainText()})
}
```

`auth.VerifyTwoFactor` проверяет и коды из приложения-аутентификатора, и коды восстановления, помечает код как использованный и ограничивает число попыток пятью в минуту, как и при проверке кода в веб-интерфейсе. При неверных учётных данных или неверном коде Laravel возвращает ошибку валидации с кодом `422`, а при превышении лимита попыток — ответ с кодом `429`. Получив token, приложение должно сохранить его в защищённом хранилище устройства и отправлять его в последующих запросах как [token типа Bearer](#protecting-routes).

<a name="logging-out"></a>
### Выход из аккаунта

Когда пользователь выходит из аккаунта на телефоне, отзывайте только token, который отправил телефон. В обработчике защищённого маршрута API `DELETE /tokens/current` получите текущий token через `auth.CurrentToken(r)`:

```go
func Destroy(r *web.Request) *web.Response {
	token := auth.CurrentToken(r)
	if token == nil {
		return web.Abort(401)
	}

	if err := token.Revoke(r); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

После этого приложение может удалить свою копию token. Вызов `auth.Logout(r)` завершает сессию браузера и требует её наличия, поэтому используйте его только на веб-маршруте выхода из аккаунта.

<a name="single-page-apps"></a>
## Аутентификация в одностраничных приложениях

Если вы создаёте одностраничное приложение, например фронтенд на Next.js, Nuxt.js, React или Vue, который обращается к API Laravel, персональные token доступа вам не нужны. Для аутентификации запросов фронтенда можно использовать встроенную в Laravel аутентификацию через сессию на основе cookie. Она обеспечивает [защиту от CSRF](csrf.md) и позволяет обходиться без сохранения учётных данных в хранилище браузера.

Чтобы запросы к маршрутам в `routes/api.go` можно было аутентифицировать по сессионным cookie вашего фронтенда, присвойте `m.StatefulAPI` значение `true` в функции `Middleware` в файле `bootstrap/app.go`. Если к API обращается только ваш фронтенд, задавать `m.Tokens` и создавать таблицу `personal_access_tokens` не нужно:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
	m.StatefulAPI = true
},
```

Для входа пользователей используйте обычный [маршрут входа](authentication.md#attempting-a-login), а маршруты API защищайте с помощью `auth.Authenticate`. Когда сессия пользователя истекает, защищённые маршруты API возвращают ответ с кодом `401`, и фронтенд может перенаправить пользователя на страницу входа.

<a name="spa-logging-in"></a>
### Вход в аккаунт и защита от CSRF

Если фронтенд обслуживается отдельно от Laravel, а не рендерится его маршрутом `web`, у браузера ещё не будет cookie для защиты от CSRF, когда он отправит POST-запрос на маршрут входа. Добавьте маршрут `GET` в `routes/web.go`, чтобы фронтенд мог сначала обратиться к нему и получить cookie `XSRF-TOKEN`:

```go
route.Get("/csrf-cookie", func(*web.Request) *web.Response {
	return web.NoContent()
})
```

Настройте HTTP-клиент так, чтобы он отправлял cookie и в запросах, меняющих состояние, передавал значение cookie `XSRF-TOKEN` в заголовке `X-XSRF-TOKEN`. Перед отправкой значения снимите с него URL-кодирование. С помощью `fetch` запросите cookie для защиты от CSRF, прежде чем отправлять учётные данные в POST-запросе на вход. Затем указывайте `credentials: 'include'` в запросах к API:

```js
await fetch('https://api.example.com/csrf-cookie', {
	credentials: 'include',
});

const xsrfToken = decodeURIComponent(
	document.cookie
		.split('; ')
		.find((row) => row.startsWith('XSRF-TOKEN='))
		?.split('=')[1] ?? '',
);

await fetch('https://api.example.com/login', {
	method: 'POST',
	credentials: 'include',
	headers: {
		'Content-Type': 'application/json',
		'X-XSRF-TOKEN': xsrfToken,
	},
	body: JSON.stringify({ email, password }),
});

const orders = await fetch('https://api.example.com/api/orders', {
	credentials: 'include',
}).then((response) => response.json());
```

<a name="sharing-the-session"></a>
### Общая сессия для нескольких поддоменов

Если у фронтенда и API общий источник, домен сессионного cookie можно не задавать. Если фронтенд находится на другом поддомене (например, когда `app.example.com` обращается к `api.example.com`), сделайте cookie общими для поддоменов. Для этого укажите `SESSION_DOMAIN=.example.com` в `.env`.

В файле `bootstrap/app.go` разрешите именно тот источник, с которого работает фронтенд, присвойте `AllowCredentials` значение `true` и добавьте маршруты входа и выхода, а также `/csrf-cookie` в список [путей для CORS](routing.md#cors) вместе с `api/*`:

```go
m.Replace(middleware.HandleCORS{
	Paths:            []string{"api/*", "csrf-cookie", "login", "logout"},
	AllowedOrigins:   []string{"https://app.example.com"},
	AllowCredentials: true,
})
```

> [!WARNING]
> Делайте cookie общими только для поддоменов, которые вы контролируете. Каждый поддомен, на который распространяется эта настройка, получает сессионное cookie. На общем хостинге используйте собственный домен или обслуживайте приложение и API с одного хоста.

<a name="testing"></a>
## Тестирование

Чтобы проверить, к каким маршрутам можно обращаться с token, у которого есть определённые разрешения, используйте `ActingAs` вместе с `WithScopes` в [функциональном тесте](testing.md). Создавать token в тесте не требуется:

```go
func TestTheExportCannotCreateOrders(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).
		WithScopes("orders:read").
		PostJSON("/api/orders", nil).
		AssertForbidden()
}
```

Без `WithScopes` у пользователя есть все разрешения.
