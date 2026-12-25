# Аутентификация

- [Введение](#introduction)
- [Настройка](#setting-up)
    - [Тип пользователя](#your-user-type)
    - [Middleware сессии](#the-session-middleware)
    - [Собственный поиск пользователей](#finding-users-yourself)
    - [Имена маршрутов](#naming-pages)
- [Вход в систему](#logging-users-in)
    - [Попытка входа](#attempting-a-login)
    - [Ограничение частоты попыток входа](#throttling-login-attempts)
    - [Запоминание пользователя](#remembering-users)
    - [Вход для уже известного пользователя](#logging-in-a-user-you-already-have)
    - [Самостоятельная обработка неудачного входа](#handling-a-failed-login-yourself)
- [Получение вошедшего пользователя](#retrieving-the-logged-in-user)
- [Защита маршрутов](#protecting-routes)
    - [Перенаправление гостей](#redirecting-guests)
    - [Страницы только для гостей](#pages-for-guests-only)
- [Выход из системы](#logging-out)
    - [Выход на текущем устройстве](#logging-out-the-current-device)
    - [Выход на других устройствах](#logging-out-other-devices)
- [Смена пароля](#changing-a-password)
- [Аутентификация без сохранения состояния](#stateless-authentication)
    - [Резервные guard](#fallback-guards)
    - [Необязательная аутентификация](#optional-authentication)
- [События](#events)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel встроена аутентификация на основе сессий. Она проверяет пароли, сохраняет состояние входа с помощью [сессии](session.md) и cookie «Запомнить меня», позволяет [сбрасывать забытые пароли](passwords.md) и [подтверждать адреса электронной почты](verification.md). Страницы и формы предоставляет ваше приложение. Если вы хотите добавить вход через Google, GitHub или Microsoft, см. [руководство по входу через сторонние сервисы](social-login.md).

За аутентификацию отвечают guard и провайдер пользователей. Guard определяет пользователя для каждого входящего запроса, а провайдер загружает его из хранилища, обычно из таблицы `users`. Middleware `auth.Session` использует cookie на маршрутах `web`. На маршрутах `api` можно [выдавать персональные token доступа или использовать ту же сессию, что и фронтенд](api-authentication.md).

Аутентификация определяет, кто этот пользователь. Затем [авторизация](authorization.md) определяет, какие действия ему разрешены.

<a name="setting-up"></a>
## Настройка

В новом приложении уже есть модель `User`, миграция для таблицы `users` и middleware сессии в `bootstrap/app.go`. Маршруты входа, регистрации и выхода задаёт ваше приложение. Ниже описана каждая часть, чтобы вы могли настроить её под себя, например разрешить вход по имени пользователя вместо адреса электронной почты.

<a name="your-user-type"></a>
### Тип пользователя

Пользователь представлен [моделью](models.md), которая реализует интерфейс `auth.Authenticatable`. Её методы возвращают ID пользователя, [хеш](hashing.md) пароля и token для запоминания пользователя. В новых приложениях модель `User` в файле `models/user.go` выглядит так:

```go
package models

import (
	"strconv"
	"time"
)

type User struct {
	ID              int64      `json:"id"`
	Name            string     `json:"name"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	Password        string     `json:"-"`
	RememberToken   *string    `json:"-"`
	CreatedAt       time.Time  `json:"created_at"`
	UpdatedAt       time.Time  `json:"updated_at"`
}

func (u User) AuthIdentifier() string {
	return strconv.FormatInt(u.ID, 10)
}

func (u User) AuthPassword() string {
	return u.Password
}

func (u User) AuthRememberToken() string {
	if u.RememberToken == nil {
		return ""
	}

	return *u.RememberToken
}
```

Теги `json:"-"` не дают хешу пароля и token для запоминания пользователя попасть на страницы и в ответы JSON с данными пользователя. Сохраните эти теги, когда будете добавлять свои поля.

В таблице `users` нужны столбец `password` и столбец `remember_token`, допускающий NULL. В новых приложениях оба создаёт [миграция](migrations.md):

```go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createUsersTable(ctx context.Context) error {
	return schema.Create(ctx, "users", func(table *schema.Blueprint) {
		table.ID()
		table.String("name")
		table.String("email").Unique()
		table.Timestamp("email_verified_at").Nullable()
		table.String("password")
		table.RememberToken()
		table.Timestamps()
	})
}
```

<a name="the-session-middleware"></a>
### Middleware сессии

Middleware `auth.Session` хранит ID вошедшего пользователя в сессии и загружает пользователя при каждом запросе. Для работы ему нужна сессия, поэтому добавьте его в группу `web` после `StartSession`. В новых приложениях это уже сделано в `bootstrap/app.go`:

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"

	"app/models"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
},
```

Параметр типа задаёт тип пользователя. По умолчанию `auth.Session` ищет пользователей в таблице этой модели, а пользователи входят по адресу электронной почты. Чтобы разрешить вход по другому столбцу, например по имени пользователя, задайте `Username`:

```go
m.Web.Append(auth.Session[models.User]{Username: "username"})
```

Чтобы не пускать в приложение пользователей с определёнными учётными записями, например заблокированными, можно [искать пользователей самостоятельно](#finding-users-yourself) или проверять состояние учётной записи при [входе](#handling-a-failed-login-yourself).

В приложении есть один middleware `auth.Session` для одного типа пользователя. Если нужны роли, например роль администратора, храните роль в модели `User` и учитывайте её при [проверке права доступа](authorization.md).

<a name="finding-users-yourself"></a>
### Собственный поиск пользователей

Laravel ищет пользователя при входе, загружает вошедшего пользователя при каждом запросе и сохраняет новые пароли через `auth.ModelUsers`, который читает данные из таблицы модели пользователя и записывает в неё. Чтобы настроить эти запросы, создайте тип, который встраивает `auth.ModelUsers`, и переопределите нужные методы. Например, если в таблице `users` есть столбец `suspended_at`, допускающий NULL, этот тип из файла `models/users.go` исключает заблокированные учётные записи:

```go
package models

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"
)

type Users struct {
	auth.ModelUsers[User]
}

func (Users) Find(ctx context.Context, id string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").Find(ctx, id)

	return auth.Found(&user, err)
}

func (Users) FindForLogin(ctx context.Context, email string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").WhereEq("email", email).First(ctx)

	return auth.Found(&user, err)
}

func (u Users) FindByEmail(ctx context.Context, email string) (*User, error) {
	return u.FindForLogin(ctx, email)
}
```

Затем зарегистрируйте этот тип в `bootstrap/app.go`, передав тип пользователя в качестве аргумента типа:

```go
Users: []laravel.UserProvider{laravel.Users[models.User](models.Users{})},
```

Теперь Laravel использует ваш тип везде, где ищет пользователя: при входе через `auth.Session`, на маршрутах с аутентификацией через [guard для запросов](#stateless-authentication), при [сбросе пароля](passwords.md) и [подтверждении адреса электронной почты](verification.md). Если заблокированный пользователь уже вошёл в систему, Laravel завершит его сессию при следующем запросе.

<a name="naming-pages"></a>
### Имена маршрутов

Laravel нужно знать, какие маршруты обслуживают основные страницы аутентификации, чтобы перенаправлять гостей на форму входа и создавать ссылки для сброса пароля и подтверждения адреса электронной почты. Laravel находит эти страницы по [именам маршрутов](routing.md#named-routes). Дайте такие имена тем маршрутам, которые есть в вашем приложении:

| Имя маршрута | Страница | Как пользователи туда попадают |
| --- | --- | --- |
| `login` | Страница входа | Гостей перенаправляет [`Authenticate`](#redirecting-guests) |
| `dashboard`, а при его отсутствии `home` | Главная страница вошедшего пользователя | Вошедших пользователей перенаправляет [`RedirectIfAuthenticated`](#pages-for-guests-only) |
| `password.reset` | Форма для установки нового пароля | По ссылке из [письма для сброса пароля](passwords.md#sending-reset-links) |
| `verification.notice` | Страница с просьбой подтвердить адрес электронной почты | Перенаправляет [`RequireVerifiedEmail`](verification.md#requiring-a-verified-email) |
| `verification.verify` | Обработчик, который подтверждает адрес электронной почты | По ссылке из [письма для подтверждения адреса](verification.md#sending-verification-links) |

Например, этот маршрут в `routes/web.go` задаёт имя для страницы входа:

```go
route.Get("/login", sessions.Create).Name("login")
```

Имена нужны только для тех страниц, которые есть в вашем приложении. Например, если пользователи не подтверждают адрес электронной почты, `verification.notice` и `verification.verify` можно опустить. В ссылках из писем Laravel подставляет значения некоторых параметров маршрутов. Поэтому маршруту `password.reset` нужен параметр `{token}`, а маршруту `verification.verify` нужны `{id}` и `{hash}`.

<a name="logging-users-in"></a>
## Вход в систему

Пользователи входят в систему через форму на странице входа. Обработчик, которому форма отправляет запрос POST, проверяет адрес электронной почты и пароль, а затем сохраняет пользователя в сессии. Так ваши обработчики смогут получить его при следующих запросах.

<a name="attempting-a-login"></a>
### Попытка входа

В этом обработчике проверьте данные формы и передайте адрес электронной почты и пароль в `auth.Attempt`. Функция найдёт пользователя, проверит пароль и выполнит вход:

```go
package sessions

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Login struct {
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
	Remember bool   `json:"remember"`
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

	if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

Если адрес электронной почты или пароль неверен, `Attempt` возвращает ошибку [валидации](validation.md). Браузер возвращается к форме, и у поля `email` появляется сообщение «Введённые данные не совпадают с данными в нашей системе». Клиент, ожидающий JSON, получает ответ с кодом `422`. Если в `auth.Session` задан `Username`, ошибка относится к указанному там полю, поэтому дайте полю формы то же имя.

Если на странице входа есть и форма регистрации, валидируйте форму входа через `r.ValidateIn[Login]("login")` вместо `r.Validate`. Тогда ошибка в данных для входа попадёт в группу ошибок `login` вместе с другими ошибками этой формы. В представлении её можно прочитать через `{{error "email" "login"}}`. Подробнее см. раздел [«Страницы с несколькими формами»](validation.md#pages-with-several-forms) в руководстве по валидации.

При успешном входе `Attempt` присваивает сессии новый ID и сохраняет в ней пользователя. `auth.RedirectIntendedRoute` перенаправляет пользователя на страницу, которую он пытался открыть до того, как [`Authenticate`](#redirecting-guests) отправил его на страницу входа. Если такой страницы нет, функция перенаправляет на переданный ей именованный маршрут (`auth.RedirectIntended` в этом случае использует строку с путём).

Laravel хеширует пароли с помощью bcrypt. Если увеличить `BCRYPT_ROUNDS`, при следующем входе пользователя `Attempt` заново вычислит хеш его пароля с новым числом раундов. Подробнее см. [руководство по хешированию](hashing.md#determining-if-a-password-needs-to-be-rehashed).

<a name="throttling-login-attempts"></a>
### Ограничение частоты попыток входа

Чтобы ограничить частоту попыток входа, используйте `auth.AttemptThrottled` вместо `auth.Attempt`. Последним аргументом передайте [лимит частоты](rate-limiting.md#limiting-your-own-code). Например, этот обработчик разрешает пять попыток в минуту для каждого адреса электронной почты при входе из одной и той же клиентской сети. Laravel считает попытки по IPv4-адресу или по сети IPv6 с префиксом `/64`:

```go
package sessions

import (
	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	err = auth.AttemptThrottled(
		r,
		form.Email,
		form.Password,
		form.Remember,
		rate.PerMinute(5),
	)
	if err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

Laravel считает каждую попытку до проверки пароля и сбрасывает счётчик при успешном входе. Регистр букв, диакритические знаки и пробелы по краям логина на подсчёт не влияют, но ваш провайдер пользователей получает логин в том виде, в каком вы его передали. Если пользователь исчерпал лимит, при следующей попытке у поля логина появится сообщение об ошибке валидации. В нём будет указано, сколько секунд нужно подождать.

Чтобы задать свой ключ для ограничения частоты или своё сообщение об ошибке, используйте `auth.Attempt` вместе с [`rate.Attempt` и `rate.Clear`](rate-limiting.md#clearing-attempts).

<a name="remembering-users"></a>
### Запоминание пользователя

Во многих приложениях в форме входа есть флажок «Запомнить меня». Передайте его значение в `Attempt` последним аргументом:

```go
if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
	return web.Fail(err)
}
```

Когда приложение запоминает пользователя, оно выдаёт зашифрованное cookie `remember_web`, которое действует 400 дней. Когда срок действия сессии истечёт, это cookie позволит пользователю снова войти автоматически при следующем посещении.

Чтобы узнать, вошёл ли пользователь по cookie «Запомнить меня» именно в этом запросе, вызовите `auth.ViaRemember`. Как только браузер начнёт использовать новую сессию, `auth.ViaRemember` вернёт `false`, даже если браузер всё ещё отправляет это cookie:

```go
if auth.ViaRemember(r) {
	// The remember cookie signed the user in...
}
```

Чтобы сократить срок действия cookie «Запомнить меня», задайте `RememberFor` для `auth.Session` в `bootstrap/app.go`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{RememberFor: 30 * 24 * time.Hour})
},
```

<a name="logging-in-a-user-you-already-have"></a>
### Вход для уже известного пользователя

Чтобы выполнить вход без проверки пароля, передайте пользователя в `auth.Login`. Последний аргумент определяет, нужно ли запоминать пользователя. Например, обработчик регистрации может создать учётную запись, отправить [событие `Registered`](#events), а затем выполнить вход для нового пользователя:

```go
package registrations

import (
	"go.laravel.com/auth"
	"go.laravel.com/event"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	if err := event.Dispatch(r, auth.Registered[models.User]{User: user}); err != nil {
		return web.Fail(err)
	}

	if err := auth.Login(r, &user, false); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

[Вычислите хеш](hashing.md) пароля перед сохранением, чтобы пароль в открытом виде никогда не попадал в базу данных. Правило `hash.Password` отклоняет пароль, если он слишком длинный для хеширования. Пользователь увидит сообщение об ошибке у поля пароля вместо страницы ошибки.

PostgreSQL и SQLite сравнивают текст с учётом регистра, поэтому `Taylor@example.com` и `taylor@example.com` не совпадают при регистрации или входе. Тег `transform:"lowercase"` приводит адрес электронной почты к нижнему регистру до вызова `model.Unique` и `auth.Attempt`. Подробнее о [преобразовании полей ввода](validation.md#transforming-input-fields) см. в руководстве по валидации.

<a name="handling-a-failed-login-yourself"></a>
### Самостоятельная обработка неудачного входа

Чтобы самостоятельно обработать неудачный вход, вызовите `auth.Validate` и `auth.Login` по отдельности. Если адрес электронной почты и пароль совпадают, `Validate` возвращает пользователя без входа в систему, а если совпадения нет, возвращает nil. Только `auth.Attempt` и `auth.AttemptThrottled` отправляют событие `LoginFailed`.

Допустим, в таблице `users` есть столбец `suspended_at`, допускающий NULL. В модели `User` ему соответствует поле `SuspendedAt *time.Time`. Этот обработчик формы `Login` [из примера выше](#attempting-a-login) записывает в log неудачные попытки и сообщает заблокированным пользователям, почему они не могут войти:

```go
import (
	"log/slog"

	"go.laravel.com/auth"
	"go.laravel.com/web"

	"app/models"
)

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
		slog.InfoContext(r, "failed login", "email", form.Email)

		return web.Invalid("email", "These credentials do not match our records.")
	}
	if user.SuspendedAt != nil {
		return web.Invalid("email", "This account has been suspended.")
	}

	if err := auth.Login(r, user, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}
```

<a name="retrieving-the-logged-in-user"></a>
## Получение вошедшего пользователя

В обработчике вызовите `r.User`, указав тип пользователя. Метод вернёт вошедшего пользователя, а для гостя вернёт `nil`:

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user := r.User[models.User]()

	return inertia.Render("Dashboard", inertia.Props{"name": user.Name})
}
```

На маршруте, защищённом [`Authenticate`](#protecting-routes), пользователь никогда не равен nil. Middleware сессии загружает его один раз до запуска обработчика. Поэтому `r.User` не возвращает ошибку, а все вызовы в рамках запроса используют результат одного поиска.

Код, вызываемый обработчиком, может получить пользователя из своего `ctx` через `auth.User`. Передавать пользователя отдельным аргументом не нужно. На страницах, доступных и гостям, проверяйте результат на nil:

```go
package dashboard

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func greeting(ctx context.Context) string {
	if user := auth.User[models.User](ctx); user != nil {
		return "Welcome back, " + user.Name
	}

	return "Welcome"
}
```

В обработчике это будет вызов `greeting(r)`. Такой же вызов работает в [listener](events.md): там `auth.User` возвращает пользователя, который отправил событие. В новых приложениях вызов `auth.User` обёрнут в функцию `models.CurrentUser` в файле `models/user.go`. Так в коде, который получает пользователя, не приходится каждый раз указывать тип в квадратных скобках:

```go
func CurrentUser(ctx context.Context) *User {
	return auth.User[User](ctx)
}
```

Если достаточно узнать, вошёл ли кто-нибудь в систему, вызовите `auth.Check`. Функция `auth.ID` возвращает ID вошедшего пользователя в виде строки, а для гостя возвращает `""`:

```go
if auth.Check(r) {
	// The user is logged in...
}

if id := auth.ID(r); id != "" {
	// ...
}
```

Обе функции тоже принимают контекст, поэтому их можно вызывать в [middleware](middleware.md) и в коде, который вызывают ваши обработчики.

Сведения о пользователе обычно видны и в общем макете страницы, например в панели навигации. Чтобы не передавать эти сведения в каждом обработчике, из функции `share` в `bootstrap/app.go` можно передавать вошедшего пользователя на все страницы Inertia под ключом `auth.user` в составе props. Подробнее об [общих данных](inertia.md#shared-data) см. в руководстве по Inertia. В [представлении](templates.md) вошедшего пользователя возвращает функция `user`. Она описана в разделе о [пользователях и правах доступа](templates.md#users-and-abilities) руководства по шаблонам.

В [job в queue](queues.md), консольной команде и задаче по расписанию нет вошедшего пользователя, поэтому `auth.User` там вызывает панику. Передайте пользователя, от имени которого выполняется job, в [поле с моделью](queues.md#models-in-jobs). Если job выполняет код, который берёт вошедшего пользователя из контекста, например listener, который записывает, кто опубликовал пост, выполните вход для этого пользователя через `auth.WithUser`. Функция вернёт копию контекста, в которой этот пользователь вошёл в систему. В таком контексте `auth.User`, `auth.Check` и `auth.Authorize` работают так же, как при обработке запроса:

```go
package jobs

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
	"app/posts"
)

type PublishPost struct {
	Author models.User `queue:"model"`
	Post   models.Post `queue:"model"`
}

func (j PublishPost) Handle(ctx context.Context) error {
	ctx = auth.WithUser(ctx, &j.Author)

	return posts.Publish(ctx, &j.Author, &j.Post)
}
```

Здесь `app/posts` обозначает [собственный пакет приложения](structure.md#adding-your-own-packages), функция которого принимает автора в качестве аргумента.

<a name="protecting-routes"></a>
## Защита маршрутов

Middleware `auth.Authenticate` пропускает только вошедших пользователей. Подключите его к группе маршрутов в файле маршрутов:

```go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
	"app/handlers/settings"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
		route.Get("/dashboard", dashboard.Show).Name("dashboard")
		route.Get("/settings", settings.Show)
	})
}
```

<a name="redirecting-guests"></a>
### Перенаправление гостей

`Authenticate` перенаправляет гостя на маршрут с именем [`login`](#naming-pages). Если гость открывал страницу запросом `GET`, `Authenticate` сохраняет её URL в сессии, чтобы функция `auth.RedirectIntended` могла перенаправить его туда после входа. Если запрос предполагает ответ в JSON или в приложении нет маршрута `login`, Laravel отвечает кодом `401`.

Обработчик или форма тоже могут перенаправить гостя на страницу входа, вернув ошибку `auth.ErrUnauthenticated`.

<a name="pages-for-guests-only"></a>
### Страницы только для гостей

Middleware `auth.RedirectIfAuthenticated` перенаправляет вошедших пользователей на маршрут с именем `dashboard`. Если такого маршрута нет, он перенаправляет на `home`, а если нет и его — на `/`. Используйте этот middleware для страниц, доступных только гостям, например для страницы входа:

```go
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/login", sessions.Create).Name("login")
	route.Post("/login", sessions.Store)
})
```

<a name="logging-out"></a>
## Выход из системы

Чтобы завершить сессию пользователя, вызовите `auth.Logout`. Функция удаляет данные сессии, назначает ей новый ID и CSRF token и делает недействительными cookie «Запомнить меня» на всех устройствах пользователя:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"
)

func Destroy(r *web.Request) *web.Response {
	if err := auth.Logout(r); err != nil {
		return web.Fail(err)
	}

	inertia.ClearHistory(r)

	return web.Redirect("/")
}
```

После выхода кнопка «Назад» в браузере всё ещё может показать страницы, которые пользователь видел после входа. Если вы используете [Inertia](inertia.md#history-encryption), включите шифрование истории в `inertia.Middleware` в файле `bootstrap/app.go` и при выходе вызывайте `inertia.ClearHistory`, как показано выше. Тогда кнопка «Назад» не сможет восстановить эти страницы:

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

<a name="logging-out-the-current-device"></a>
### Выход на текущем устройстве

Чтобы пользователь вышел из системы только на текущем устройстве, вызовите `auth.LogoutCurrentDevice`. Как и `auth.Logout`, эта функция очищает сессию, назначает ей новый ID и CSRF token и удаляет из текущего браузера cookie «Запомнить меня». На других устройствах пользователя такие cookie продолжают действовать:

```go
if err := auth.LogoutCurrentDevice(r); err != nil {
	return web.Fail(err)
}
```

<a name="logging-out-other-devices"></a>
### Выход на других устройствах

Пользователь, который остался в системе на общем компьютере, может захотеть завершить ту сессию со своего устройства. Чтобы завершить остальные сессии пользователя и сохранить сессию на текущем устройстве, проверьте его текущий пароль и передайте его в `auth.UpdatePassword`:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type LogoutOtherDevices struct {
	Password string `json:"password"`
}

func (f *LogoutOtherDevices) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Password, rule.Required, auth.CurrentPassword))
}

func LogoutOthers(r *web.Request) *web.Response {
	form, err := r.Validate[LogoutOtherDevices]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.UpdatePassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "You're logged out on your other devices.")

	return web.Back()
}
```

Правило [`auth.CurrentPassword`](validation.md#current-password) отклоняет форму, если значение поля не совпадает с паролем вошедшего пользователя.

Внутри Laravel хранит подписанный отпечаток хеша пароля пользователя в каждой сессии и в каждом cookie «Запомнить меня». При каждом запросе он проверяет этот отпечаток. Bcrypt при каждом хешировании создаёт новую случайную соль, поэтому `UpdatePassword` сохраняет другой хеш даже для того же пароля. Laravel передаёт новый отпечаток текущему устройству, и пользователь остаётся на нём в системе. При следующем запросе с любого другого устройства его сессия и cookie «Запомнить меня» не пройдут проверку, и пользователь выйдет из системы на этом устройстве.

<a name="changing-a-password"></a>
## Смена пароля

Чтобы сменить пароль вошедшего пользователя, вызовите `auth.UpdatePassword`. Функция вычисляет хеш пароля, сохраняет его и оставляет пользователя в системе на текущем устройстве. Запрашивайте и текущий пароль, чтобы тот, кто найдёт разблокированный ноутбук пользователя, не смог завладеть учётной записью:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (UpdatePassword) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.UpdatePassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Password updated.")

	return web.Back()
}
```

Метод формы [`Authorize`](validation.md#authorizing-the-request) перенаправляет гостя на страницу входа до валидации формы, а `hash.Password` ограничивает длину пароля тем, сколько данных bcrypt [может прочитать](hashing.md#password-length).

При смене пароля завершаются все остальные сессии пользователя и становятся недействительными все остальные cookie «Запомнить меня», в том числе те, которыми пользуется злоумышленник. Это происходит при любом изменении сохранённого хеша, даже если его записать другим способом, например из консольной команды.

<a name="stateless-authentication"></a>
## Аутентификация без сохранения состояния

Для большинства мобильных приложений и интеграций достаточно [персональных token доступа](api-authentication.md). Если ваше приложение уже выдаёт собственные учётные данные, можно написать guard для запросов. Это функция, которая проверяет входящий `*web.Request` и возвращает соответствующего пользователя или `nil`, если запрос не удалось аутентифицировать.

Храните только хеш каждого token API. Тогда утечка базы данных не раскроет действующие token. Для длинного случайного token достаточно хеша SHA-256. По нему база данных может найти строку, а по хешу bcrypt такой поиск невозможен. Допустим, в таблице `users` есть столбец `api_token`, в котором хранится хеш SHA-256. Этот guard из файла `handlers/apitokens/apitokens.go` читает token API из заголовка `Authorization: Bearer`:

```go
package apitokens

import (
	"crypto/sha256"
	"encoding/hex"

	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func User(r *web.Request) (*models.User, error) {
	token := r.BearerToken()
	if token == "" {
		return nil, nil
	}
	sum := sha256.Sum256([]byte(token))

	user, err := model.Query[models.User]().WhereEq("api_token", hex.EncodeToString(sum[:])).First(r)

	return auth.Found(&user, err)
}
```

Чтобы защитить маршруты с помощью этого guard, используйте `auth.Via`. Эта функция вызывает его для каждого запроса:

```go
func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Via(apitokens.User)).Get("/me", users.Me)
}
```

Если guard возвращает nil, ответ будет таким же, как у `Authenticate` для гостя: на маршруте API это код `401`. В противном случае в ваших обработчиках `r.User`, `auth.Can` и остальные функции работают с пользователем, которого вернул guard:

```go
func Me(r *web.Request) *web.Response {
	return web.JSON(r.User[models.User]())
}
```

Guard для запросов работает без сессии. Если собственный guard аутентифицирует запрос без сохранения состояния, `Login`, `Attempt`, `Logout`, `LogoutCurrentDevice` и `UpdatePassword` возвращают ошибку. Встроенные в Laravel [персональные token доступа](api-authentication.md) также позволяют пользователям сменить пароль без сессии.

<a name="fallback-guards"></a>
### Резервные guard

Чтобы использовать несколько guard для запросов на одном маршруте, добавьте вызов `.Or`. Laravel проверяет их по очереди и берёт первого найденного пользователя:

```go
route.Middleware(auth.Via(apitokens.User).Or(devicetokens.User)).
	Get("/items", items.Index)
```

Чтобы обратиться к guard сессии, если ни один guard для запросов не нашёл пользователя, добавьте вызов `.OrSession()`. Этот вариант читает сессию, поэтому используйте его на маршрутах с сессией, например в группе `web` или на маршрутах `api` с включённым `m.StatefulAPI`. На маршрутах API Laravel игнорирует cookie сессии, если в запросе есть заголовок `Authorization`. На маршрутах группы `web` middleware `ValidateCSRFToken` выполняется до middleware маршрута. Поэтому, если клиенты с token работают вне браузера, для запросов (`POST`, `PUT`, `PATCH`, `DELETE`), которые меняют состояние, нужно предусмотреть обработку CSRF или выделить отдельный маршрут `api` без сохранения состояния:

```go
route.Middleware(auth.Via(apitokens.User).OrSession()).
	Get("/me", users.Me)
```

<a name="optional-authentication"></a>
### Необязательная аутентификация

Если общедоступный маршрут формирует ответ с учётом переданных учётных данных, добавьте вызов `.Optional()`, чтобы маршрут пропускал и гостей. На маршрутах без сохранения состояния `r.User` и `auth.User` тогда возвращают для гостей `nil` вместо того, чтобы вызывать панику из-за отсутствия middleware аутентификации. Без `.OrSession()` вызов `.Optional()` игнорирует cookie сессии даже на маршрутах группы `web`. Чтобы сначала применить guard для запросов, затем guard сессии и всё равно пропускать гостей, вызовите `.OrSession().Optional()` (порядок вызовов не важен):

```go
// Bearer token or guest (stateless API route)...
route.Middleware(auth.Via(apitokens.User).Optional()).
	Get("/posts", posts.Index)

// Bearer token, browser session, or guest (web route)...
route.Middleware(auth.Via(apitokens.User).OrSession().Optional()).
	Get("/feed", feed.Index)
```

<a name="events"></a>
## События

Иногда нужно записать, когда пользователь вошёл в систему, или уведомить его о сбросе пароля. Например, чтобы записывать в log каждый вход, не записывая туда все запросы пользователя, [зарегистрируйте listener](events.md#registering-listeners) для `auth.LoggedIn[models.User]` в `listeners/listeners.go`:

```go
package listeners

import (
	"context"
	"log/slog"

	laravel "go.laravel.com"
	"go.laravel.com/auth"

	"app/models"
)

var All = []laravel.Listener{
	laravel.Listen(func(ctx context.Context, e auth.LoggedIn[models.User]) error {
		slog.InfoContext(ctx, "User logged in", "user_id", e.User.ID)

		return nil
	}),
}
```

В пакете `auth` Laravel предоставляет следующие события. Для событий, в которых передаётся пользователь, подставьте вместо `U` свой тип пользователя:

| Событие | Когда отправляется |
| --- | --- |
| `Registered[U]` | Ваш [обработчик регистрации](#logging-in-a-user-you-already-have) отправляет событие после создания учётной записи. |
| `LoginThrottled` | `AttemptThrottled` отклоняет попытку до проверки учётных данных. |
| `AttemptingLogin` | `Attempt` или `AttemptThrottled` готовится проверить учётные данные. |
| `CredentialsValidated[U]` | Учётные данные прошли проверку при попытке входа или при вызове `Validate`. Событие отправляется до входа. |
| `LoginFailed[U]` | Вход не удался из-за неверных учётных данных. Если ни одна учётная запись не соответствует логину, `User` равен nil. |
| `LoggedIn[U]` | Попытка входа завершилась успешно, вы вызвали `Login`, или пользователь снова вошёл по cookie «Запомнить меня». |
| `UserAuthenticated[U]` | При обработке запроса Laravel загружает пользователя из сессии или по персональному token доступа, либо пользователь входит через `Login`, `Attempt` или `AttemptThrottled`. |
| `LoggedOut[U]` | `Logout` выводит пользователя из системы. |
| `CurrentDeviceLoggedOut[U]` | `LogoutCurrentDevice` выводит пользователя из системы, или смена пароля на другом устройстве делает эту сессию недействительной. |
| `OtherDevicesLoggedOut[U]` | `UpdatePassword` выводит пользователя из системы на других устройствах. |
| `PasswordResetLinkSent[U]` | Laravel ставит письмо для сброса пароля в queue, или ваш код отправки завершается без ошибок. |
| `PasswordReset[U]` | `ResetPassword` использует действительный token сброса, чтобы сменить пароль. |
| `EmailVerified[U]` | `VerifyEmail` подтверждает ранее не подтверждённый адрес электронной почты. |

Когда Laravel отправляет событие аутентификации автоматически, он сообщает об ошибках и паниках в listener, не прерывая аутентификацию. Для событий, которые вы отправляете сами, например `Registered`, действуют обычные [правила обработки ошибок](events.md#failures).

<a name="testing"></a>
## Тестирование

Чтобы отправить тестовый запрос от имени вошедшего пользователя, вызовите `ActingAs` у тестового клиента:

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardGreetsTheUser(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK().AssertSee("Hello, " + user.Name)
}
```

`ActingAs` работает и на маршрутах, которые защищены [guard для запросов](#stateless-authentication). Сам guard при этом не запускается.

В новых приложениях [фабрика `User`](factories.md) создаёт пользователя с паролем `password`. Чтобы проверить сам вход, создайте пользователя с помощью фабрики и отправьте его данные для входа запросом POST на маршрут входа. Клиент сохранит cookie из ответа, а вместе с ними и сессию, для следующего запроса:

```go
import "net/url"

func TestUsersCanLogIn(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
		AssertRedirect("/dashboard").
		AssertAuthenticatedAs(&user)

	client.Get("/dashboard").AssertOK()
}
```

`AssertAuthenticated` проверяет, есть ли в сессии вошедший пользователь после завершения запроса, `AssertAuthenticatedAs(&user)` проверяет, какой именно пользователь вошёл, а `AssertGuest` проверяет, что в сессии нет вошедшего пользователя, например после неудачной попытки входа. Чтобы проверить, запомнило ли приложение пользователя при входе, используйте `AssertCookiePresent("remember_web")`.

> [!NOTE]
> Assertion для аутентификации читают сессию, а `ActingAs` выполняет вход без неё. В этих assertion запрос, отправленный через `ActingAs`, считается запросом от гостя, если только обработчик сам не выполнит вход пользователя.
