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
    - [Выход на других устройствах](#logging-out-other-devices)
- [Смена пароля](#changing-a-password)
- [Аутентификация без сохранения состояния](#stateless-authentication)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel встроена аутентификация на основе сессий. Она проверяет пароли, сохраняет состояние входа с помощью [сессии](session.md) и cookie «Запомнить меня», позволяет [сбрасывать забытые пароли](passwords.md) и [подтверждать адреса электронной почты](verification.md). Страницы и формы предоставляет ваше приложение. Если вы хотите добавить вход через Google, GitHub или Microsoft, см. [руководство по входу через сторонние сервисы](social-login.md).

За аутентификацию отвечают middleware и набор запросов для работы с пользователями. Middleware `auth.Session` определяет пользователя по cookie сессии при каждом запросе на маршрутах `web`. Запросы к хранилищу загружают этого пользователя, обычно из таблицы `users`. Для клиентов API, которые передают token вместо cookie сессии, можно написать [guard для запросов](#stateless-authentication).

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

Laravel ищет пользователя при входе, загружает вошедшего пользователя при каждом запросе и сохраняет новые пароли через `auth.ModelUsers`, который читает и записывает данные в таблице модели пользователя. Чтобы настроить эти запросы, создайте тип, который встраивает `auth.ModelUsers`, и переопределите нужные методы. Например, если в таблице `users` есть столбец `suspended_at`, допускающий NULL, этот тип из файла `models/users.go` исключает заблокированные учётные записи:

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
	user, err := model.Query[User]().WhereNull("suspended_at").Where("email", "=", email).First(ctx)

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

Ограничьте частоту запросов к обработчику входа, чтобы злоумышленник не смог перебрать тысячи паролей за минуту. Чтобы считать только неудачные попытки и сбрасывать счётчик после успешного входа, проверяйте [лимит частоты](rate-limiting.md#counting-only-some-attempts) до вызова `auth.Attempt` и вызывайте `rate.Hit` только при ошибке:

```go
package sessions

import (
	"errors"
	"strings"

	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerMinute(5)
	key := "login:" + strings.ToLower(form.Email) + "|" + r.IP()

	if _, err := rate.Check(r, key, limit); err != nil {
		if tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
			return web.Fail(tooMany.On("email", "Too many login attempts. Please try again later."))
		}

		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
		_, _ = rate.Hit(r, key, limit)

		return web.Fail(err)
	}

	_ = rate.Clear(r, key)

	return auth.RedirectIntendedRoute("dashboard")
}
```

<a name="remembering-users"></a>
### Запоминание пользователя

Во многих приложениях в форме входа есть флажок «Запомнить меня». Передайте его значение в `Attempt` последним аргументом:

```go
if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
	return web.Fail(err)
}
```

Когда приложение запоминает пользователя, оно выдаёт зашифрованное cookie `remember_web`, которое действует 400 дней. Когда срок действия сессии истечёт, это cookie позволит пользователю снова войти автоматически при следующем посещении.

<a name="logging-in-a-user-you-already-have"></a>
### Вход для уже известного пользователя

Чтобы выполнить вход без проверки пароля, например сразу после регистрации, передайте пользователя в `auth.Login`. Последний аргумент определяет, нужно ли запоминать пользователя:

```go
package registrations

import (
	"go.laravel.com/auth"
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

`Attempt` вызывает `auth.Validate`, а затем `auth.Login`. Чтобы самостоятельно обработать неудачный вход, вызовите обе функции напрямую. Если адрес электронной почты и пароль совпадают, `Validate` возвращает пользователя без входа в систему, а если совпадения нет, возвращает nil.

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

`Authenticate` перенаправляет гостя на маршрут с именем [`login`](#naming-pages). Если гость открывал страницу запросом `GET`, `Authenticate` сохраняет её URL в сессии, чтобы `auth.RedirectIntended` мог перенаправить его туда после входа. Если запрос предполагает ответ в JSON или в приложении нет маршрута `login`, Laravel отвечает кодом `401`.

Обработчик или форма тоже могут перенаправить гостя на страницу входа, вернув ошибку `auth.ErrUnauthenticated`.

<a name="pages-for-guests-only"></a>
### Страницы только для гостей

Middleware `auth.RedirectIfAuthenticated` перенаправляет вошедших пользователей на маршрут с именем `dashboard`. Если такого маршрута нет, он перенаправляет на `home`, а если нет и его, на `/`. Используйте этот middleware для страниц, доступных только гостям, например для страницы входа:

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

Клиенты API, например мобильные приложения или другие серверы, обычно аутентифицируют каждый запрос с помощью bearer token, ключа API в заголовке или подписанных данных для аутентификации вместо cookie сессии. Чтобы аутентифицировать такие запросы без сохранения состояния, напишите guard для запросов. Это функция, которая проверяет входящий запрос и возвращает соответствующего пользователя или `nil`, если запрос не удалось аутентифицировать.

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

	user, err := model.Query[models.User]().Where("api_token", "=", hex.EncodeToString(sum[:])).First(r)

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

Guard для запросов не требует сессии, поэтому работает и на маршрутах группы `api`. В этой группе сессии нет, поэтому `Attempt`, `Login`, `Logout` и `UpdatePassword` на таких маршрутах возвращают ошибку.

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
> Assertion для аутентификации читают сессию, а `ActingAs` выполняет вход без неё. В этих проверках запрос, отправленный через `ActingAs`, считается запросом от гостя, если только обработчик сам не выполнит вход пользователя.
