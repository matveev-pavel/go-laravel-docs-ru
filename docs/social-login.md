# Вход через внешних провайдеров

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Google](#google)
    - [GitHub](#github)
    - [Microsoft](#microsoft)
- [Подготовка таблицы пользователей](#preparing-your-users-table)
- [Аутентификация](#authentication)
    - [Маршрутизация](#routing)
    - [Вход пользователя](#logging-the-user-in)
    - [Привязка существующих аккаунтов](#linking-existing-accounts)
    - [Если пользователь отменил вход](#when-the-user-cancels)
    - [Области доступа и необязательные параметры](#access-scopes-and-optional-parameters)
    - [Динамические учётные данные клиента](#dynamic-client-credentials)
- [Получение данных пользователя](#retrieving-user-details)
    - [Вход только для пользователей вашей организации](#restricting-logins-to-your-organization)
- [Добавление провайдеров](#adding-providers)
    - [Получение профиля через API провайдера](#reading-profiles-from-the-providers-api)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Пользователь, который впервые пробует ваше приложение, может не захотеть придумывать ещё один пароль. Кнопка **Войти через Google**, например, позволяет зарегистрироваться с уже имеющимся аккаунтом, а позже снова войти одним нажатием. Пакет `auth/social` позволяет пользователям входить через аккаунты Google, GitHub или Microsoft. Вы можете [добавить других провайдеров](#adding-providers), например GitLab, Okta или Keycloak. Пакет перенаправляет пользователя к провайдеру, проверяет его ответ и возвращает вам ID, имя и адрес электронной почты пользователя. Вы решаете, какие данные сохранить, а затем аутентифицируете пользователя через [`auth.Login`](authentication.md#logging-in-a-user-you-already-have), как и при любом другом способе входа.

Состояние каждой попытки входа через провайдера хранится в [сессии](session.md). Поэтому добавляйте маршруты для такого входа в `routes/web.go`, где к ним применяется группа middleware `web`.

<a name="configuration"></a>
## Конфигурация

Чтобы пользователи могли войти через провайдера, создайте OAuth-приложение в его консоли разработчика. Консоль выдаст ID и секрет клиента. Добавьте их в файл `.env` только для тех провайдеров, через которых можно войти в ваше приложение.

```ini
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

При создании приложения консоль также запрашивает URL для callback. По этому адресу провайдер возвращает пользователя после того, как тот даст приложению разрешение. Laravel ожидает путь `/auth/{provider}/callback` на хосте вашего приложения (например, `https://example.com/auth/google/callback`). Для локальной разработки зарегистрируйте также `http://localhost:8000/auth/google/callback`.

Чтобы использовать другой URL для callback, укажите зарегистрированный у провайдера URL в `GOOGLE_REDIRECT_URI`, `GITHUB_REDIRECT_URI` или `MICROSOFT_REDIRECT_URI`, а затем задайте тот же путь для [маршрута callback](#routing). Если указать только путь, он будет относиться к хосту запроса.

```ini
GOOGLE_REDIRECT_URI=/login/google/callback
```

<a name="google"></a>
### Google

В [консоли Google Cloud](https://console.cloud.google.com/apis/credentials) создайте **идентификатор клиента OAuth** типа **Веб-приложение** и добавьте URL для callback в список **Разрешённые URI перенаправления**.

<a name="github"></a>
### GitHub

В настройках GitHub откройте **Настройки разработчика**, затем **Приложения OAuth** и создайте приложение. Свой URL для callback укажите в поле **URL для callback авторизации**.

Если ваша организация использует GitHub Enterprise Server, создайте OAuth-приложение на своём экземпляре GitHub Enterprise Server и укажите его базовый URL в `GITHUB_URL`. Laravel перенаправит пользователей на этот сервер для входа и получит их профили через `/api/v3`.

```ini
GITHUB_URL=https://github.example.com
```

<a name="microsoft"></a>
### Microsoft

В центре администрирования Microsoft Entra откройте **Регистрация приложений** и зарегистрируйте новое приложение. Добавьте URL для callback как URI перенаправления типа **Веб**, затем создайте секрет клиента в разделе **Сертификаты и секреты**.

Выбранные **поддерживаемые типы учётных записей** должны соответствовать значению `MICROSOFT_TENANT`.

| `MICROSOFT_TENANT` | Кто может войти |
| --- | --- |
| `common` | Все, у кого есть рабочая, учебная или личная учётная запись Microsoft. Значение по умолчанию |
| `organizations` | Все, у кого есть рабочая или учебная учётная запись |
| `consumers` | Все, у кого есть личная учётная запись Microsoft |
| ID tenant | Только пользователи этой организации |

В разделе **Конфигурация токенов** добавьте в идентификационный token необязательное утверждение `xms_edov`. По нему Laravel определяет, принадлежит ли адрес электронной почты рабочей или учебной учётной записи пользователю, который входит в приложение. Без этого утверждения Laravel считает такие адреса неподтверждёнными, и приложение не сможет [привязать эти аккаунты](#linking-existing-accounts) к существующим пользователям. Для личных учётных записей Microsoft это утверждение не требуется.

<a name="preparing-your-users-table"></a>
## Подготовка таблицы пользователей

Чтобы хранить в таблице пользователей сведения о том, какой аккаунт у провайдера принадлежит каждому пользователю, добавьте столбцы `provider` и `provider_id`. У пользователей, зарегистрированных через провайдера, нет пароля, поэтому столбец `password` тоже должен допускать NULL. Эта миграция меняет таблицу `users`, которая создаётся в новых приложениях.

```go
// database/migrations/2026_11_12_000000_add_social_login_to_users_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func addSocialLoginToUsersTable(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("password").Nullable().Change()
		table.String("provider").Nullable()
		table.String("provider_id").Nullable()

		table.Unique("provider", "provider_id")
	})
}
```

Добавьте её в `All` в файле `database/migrations/migrations.go` после миграции, которая создаёт таблицу.

```go
{Name: "2026_11_12_000000_add_social_login_to_users_table", Run: addSocialLoginToUsersTable},
```

Затем добавьте поля в модель `User` и сделайте поле пароля указателем. Для пользователя без пароля его значение равно `nil`. Поле типа `social.Provider` хранит имя провайдера (`google` или `github`). Сохраните все методы, которые вы добавили к модели, например `MailAddress`, который нужен для отправки писем при [сбросе пароля](passwords.md).

```go
// models/user.go
package models

import (
	"time"

	"go.laravel.com/auth/social"
)

type User struct {
	ID              int64            `json:"id"`
	Name            string           `json:"name"`
	Email           string           `json:"email"`
	EmailVerifiedAt *time.Time       `json:"email_verified_at"`
	Password        *string          `json:"-"`
	RememberToken   *string          `json:"-"`
	Provider        *social.Provider `json:"provider"`
	ProviderID      *string          `json:"-"`
	CreatedAt       time.Time        `json:"created_at"`
	UpdatedAt       time.Time        `json:"updated_at"`
}
```

`Password` теперь имеет тип `*string`, поэтому для пользователя без пароля `AuthPassword` возвращает `""`:

```go
func (u User) AuthPassword() string {
	if u.Password == nil {
		return ""
	}

	return *u.Password
}
```

Форма входа по-прежнему работает для пользователей с паролем. Пользователь, зарегистрировавшийся через провайдера, сможет войти через форму, только когда задаст пароль через [сброс пароля](passwords.md).

<a name="authentication"></a>
## Аутентификация

<a name="routing"></a>
### Маршрутизация

Для входа через провайдера нужны два маршрута. Первый перенаправляет пользователя к провайдеру, второй принимает запрос при его возвращении. Благодаря параметру `{provider}` одной пары маршрутов достаточно для всех провайдеров. Добавьте их в `routes/web.go` в группу [`RedirectIfAuthenticated`](authentication.md#pages-for-guests-only), где находятся остальные страницы, доступные только гостям.

```go
// routes/web.go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/sociallogin"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
		route.Get("/auth/{provider}/redirect", sociallogin.Redirect)
		route.Get("/auth/{provider}/callback", sociallogin.Callback)
	})
}
```

В своём пакете `sociallogin` добавьте обработчик перенаправления. Он передаёт провайдера в `social.Redirect`, который отправляет пользователя на страницу входа у провайдера.

```go
// handlers/sociallogin/sociallogin.go
package sociallogin

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/web"
)

func Redirect(r *web.Request) *web.Response {
	return social.Redirect(r, social.Provider(r.PathValue("provider")))
}
```

Функция `social.Redirect` принимает имена `google`, `github`, `microsoft` и имена [добавленных вами провайдеров](#adding-providers). Запрос с любым другим именем провайдера в URL получит ответ `404`. Если для провайдера не заданы ID и секрет клиента, ответ тоже будет `404`, а в log появится предупреждение с именами переменных, которые нужно задать.

На странице входа добавьте ссылку на маршрут перенаправления с помощью компонента Inertia `<Link>` или обычного тега `<a>`. Функция `social.Redirect` указывает Inertia выйти из приложения с полной загрузкой страницы.

```tsx
import { Link } from "@inertiajs/react";

<Link href="/auth/google/redirect">Continue with Google</Link>
<Link href="/auth/microsoft/redirect">Continue with Microsoft</Link>
```

<a name="logging-the-user-in"></a>
### Вход пользователя

Когда пользователь даёт приложению разрешение, провайдер возвращает его на маршрут callback. Там `social.User` проверяет, что callback относится к попытке входа, начатой в сессии этого пользователя, а затем запрашивает у провайдера данные пользователя. Этот обработчик callback находится в том же файле. При первом посещении он создаёт аккаунт пользователя и аутентифицирует его.

```go
package sociallogin

import (
	"cmp"
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/auth/social"
	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Callback(r *web.Request) *web.Response {
	profile, err := social.User(r, social.Provider(r.PathValue("provider")))
	if err != nil {
		return web.Fail(err)
	}

	user, err := findOrCreateUser(r, profile)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		inertia.Flash(r, "status", "We couldn't confirm your email address.")

		return web.Redirect("/login")
	}

	if err := auth.Login(r, user, true); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}

func findOrCreateUser(ctx context.Context, profile *social.Profile) (*models.User, error) {
	linked, err := model.Query[models.User]().
		WhereEq("provider", profile.Provider).
		WhereEq("provider_id", profile.ID).
		First(ctx)
	if err == nil {
		return &linked, nil
	}
	if !errors.Is(err, sql.ErrNoRows) {
		return nil, err
	}

	email := profile.VerifiedEmail()
	if email == "" {
		return nil, nil
	}

	user, err := model.Query[models.User]().WhereEq("email", email).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		now := date.Now(ctx)
		user = models.User{
			Name:            cmp.Or(profile.Name, email),
			Email:           email,
			EmailVerifiedAt: &now,
			Provider:        &profile.Provider,
			ProviderID:      &profile.ID,
		}

		return &user, model.Create(ctx, &user)
	}
	if err != nil {
		return nil, err
	}

	if user.EmailVerifiedAt == nil {
		values := db.Values{"password": nil, "email_verified_at": date.Now(ctx)}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}
	if user.Provider == nil {
		values := db.Values{"provider": profile.Provider, "provider_id": profile.ID}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}

	return &user, nil
}
```

При повторном входе обработчик находит пользователя по его ID у провайдера. Этот ID остаётся прежним, даже если пользователь меняет там адрес электронной почты. Всегда сначала ищите пользователя по `profile.Provider` и `profile.ID`. Никогда не ищите его только по адресу электронной почты.

Провайдер уже подтвердил адрес электронной почты нового пользователя, поэтому обработчик помечает адрес как подтверждённый и пользователь не получает [письмо для подтверждения адреса](verification.md). Если провайдер не передал подтверждённый адрес, `findOrCreateUser` не возвращает пользователя, и обработчик перенаправляет его обратно на страницу входа с сообщением. Обработчик передаёт сообщение через [`inertia.Flash`](inertia.md#flash-data), чтобы оно было доступно на странице входа.

<a name="linking-existing-accounts"></a>
### Привязка существующих аккаунтов

Пользователь, который зарегистрировался с паролем, может позже нажать **Войти через Google**. Обработчик выше находит его аккаунт по адресу электронной почты, привязывает к нему аккаунт Google и аутентифицирует пользователя.

Если приложение ещё ни разу не подтвердило адрес электронной почты аккаунта, обработчик перед привязкой удаляет пароль этого аккаунта и помечает адрес как подтверждённый. Иначе кто угодно мог бы зарегистрироваться с чужим адресом и своим паролем, а затем продолжить входить с этим паролем даже после того, как владелец адреса привяжет свой аккаунт Google. Удаление пароля также завершает все сессии и делает недействительными все cookie для запоминания входа, созданные при входе с этим паролем. Если владелец захочет задать пароль, он сможет воспользоваться [сбросом пароля](passwords.md).

Привязывайте аккаунты только по адресу электронной почты, который возвращает `VerifiedEmail`. Метод возвращает адрес, только если провайдер подтвердил, что пользователь его контролирует. Неподтверждённый адрес может принадлежать кому угодно. Например, администратор любой организации Microsoft может указать адрес вашего пользователя в одной из своих учётных записей. Если привязать аккаунт по такому адресу, администратор сможет войти от имени вашего пользователя.

Если адрес нужен для другой цели, например для связи, используйте `profile.Email`. В этом поле есть адрес, даже если провайдер его не подтвердил. Поле `profile.EmailVerified` показывает, подтвердил ли его провайдер.

<a name="when-the-user-cancels"></a>
### Если пользователь отменил вход

Когда пользователь отклоняет запрос на экране согласия у провайдера, `social.User` возвращает `social.ErrDenied`. Если передать эту ошибку в `web.Fail`, приложение вернёт ответ `403`. Большинство приложений в этом случае отправляют пользователя обратно на страницу входа. Для этого сначала проверьте, возникла ли эта ошибка в обработчике callback.

```go
profile, err := social.User(r, social.Provider(r.PathValue("provider")))
if errors.Is(err, social.ErrDenied) {
	return web.Redirect("/login")
}
if err != nil {
	return web.Fail(err)
}
```

Остальные ошибки передавайте в `web.Fail`. Ошибка `social.ErrInvalidState` даёт ответ `403`, если callback не относится к попытке входа из этой сессии, например если пользователь снова открыл старый URL для callback. Ошибка `*social.ProviderError` означает сбой у провайдера и даёт ответ `502`. Laravel сообщает об ошибке, поэтому её причину можно найти в log.

<a name="access-scopes-and-optional-parameters"></a>
### Области доступа и необязательные параметры

По умолчанию каждый провайдер запрашивает доступ к профилю и адресу электронной почты пользователя. Чтобы запросить больше прав, например доступ к репозиториям пользователя на GitHub, передайте нужные области доступа в `social.RedirectWith`. Они добавятся к областям доступа по умолчанию.

```go
func ConnectGitHub(r *web.Request) *web.Response {
	return social.RedirectWith(r, social.GitHub, social.Options{Scopes: []string{"repo"}})
}
```

Некоторые провайдеры принимают дополнительные параметры при перенаправлении. Например, с параметром `prompt=select_account` Google и Microsoft показывают экран выбора аккаунта, даже если пользователь вошёл только в один аккаунт.

```go
return social.RedirectWith(r, social.Google, social.Options{
	Params: url.Values{"prompt": {"select_account"}},
})
```

Не указывайте `state`, `scope` и `redirect_uri` в `Params`. При входе через провайдера Laravel задаёт их сам, а при передаче любого из них `RedirectWith` вызывает панику. Области доступа запрашивайте через `Scopes`.

<a name="dynamic-client-credentials"></a>
### Динамические учётные данные клиента

По умолчанию Laravel читает учётные данные OAuth для каждого провайдера из файла `.env`. Если каждая команда в вашем приложении хранит настройки своего OAuth-клиента в базе данных, учётные данные можно загружать во время выполнения. Передайте `config.OAuthClient` этой команды и в `social.RedirectWith`, и в `social.UserWith`:

```go
options := social.Options{Client: &config.OAuthClient{
	ClientID:     team.GoogleClientID,
	ClientSecret: team.GoogleClientSecret,
	RedirectURI:  fmt.Sprintf("/auth/google/callback?team=%d", team.ID),
}}

// Redirect...
return social.RedirectWith(r, social.Google, options)

// Callback...
profile, err := social.UserWith(r, social.Google, options)
if err != nil {
	return web.Fail(err)
}
```

Если вы передаёте `Client`, то ID клиента, секрет и URI перенаправления для этого провайдера можно не задавать в `.env`. Зарегистрируйте у провайдера OAuth каждый URL для callback вместе со строкой запроса.

<a name="retrieving-user-details"></a>
## Получение данных пользователя

Функция `social.User` возвращает `*social.Profile` со следующими полями.

| Поле | Тип | Содержимое |
| --- | --- | --- |
| `Provider` | `social.Provider` | Провайдер, через которого вошёл пользователь |
| `ID` | `string` | ID пользователя у провайдера. Он не меняется |
| `Name` | `string` | Полное имя пользователя |
| `Nickname` | `string` | Имя пользователя у провайдера, например на GitHub. Google и Microsoft такого имени не предоставляют |
| `Email` | `string` | Адрес электронной почты независимо от того, подтвердил ли его провайдер |
| `EmailVerified` | `bool` | Подтвердил ли провайдер, что адрес `Email` принадлежит пользователю |
| `Avatar` | `string` | URL изображения профиля пользователя. Microsoft его не передаёт |
| `Token` | `social.Token` | Token доступа для вызовов API провайдера от имени пользователя |
| `Raw` | `map[string]any` | Все сведения о пользователе, полученные от провайдера |

Если провайдер не передал значение, соответствующее поле остаётся пустым. В структуре `social.Token` из поля `Token` сам token доступа хранится в `Access`. Поля `Refresh` и `ExpiresAt` заполняются, если провайдер передал соответствующие значения, а `Scopes` содержит список областей доступа, которые разрешил пользователь. При выводе `social.Token` значение token доступа скрывается, а при кодировании в JSON остаётся видимым. Если вам понадобится позже вызвать API провайдера, сохраните `social.Token` в [зашифрованном столбце](encryption.md#encrypted-lists-and-structs). В миграции для него нужен столбец типа `text` (`table.Text("github_token").Nullable()`).

```go
// models/user.go
package models

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/crypt"
)

type User struct {
	ID int64 `json:"id"`
	// ...
	GitHubToken *crypt.Encrypted[social.Token] `json:"-" db:"github_token"`
}
```

Тег `db` задаёт имя столбца, поскольку при преобразовании имени поля в snake case получилось бы `git_hub_token`. Сохраните `profile.Token` в обработчике callback, затем считывайте поле `Access` сохранённого token, когда понадобится обратиться к API провайдера через [HTTP-клиент](http-client.md).

```go
// Store the encrypted token in your callback...
err := model.Update(r, user, db.Values{"github_token": profile.Token})

// Later, read the decrypted token to call the provider's API...
if user.GitHubToken != nil {
	repos, err := httpclient.Token(user.GitHubToken.Value.Access).
		Get(r, "https://api.github.com/user/repos")
}
```

Остальные данные от провайдера можно прочитать из `Raw` в обработчике callback. Для Google и Microsoft поле `Raw` содержит утверждения из идентификационного token пользователя. Для GitHub в нём хранится ответ API GitHub на запрос к `/user`, где указана в том числе компания пользователя.

```go
company, _ := profile.Raw["company"].(string)
```

<a name="restricting-logins-to-your-organization"></a>
### Вход только для пользователей вашей организации

Чтобы разрешить вход только с учётными записями Microsoft вашей организации, укажите ID своего tenant в [`MICROSOFT_TENANT`](#microsoft). Microsoft откажет во входе всем остальным.

Для Google добавьте проверку в обработчик callback сразу после того, как `social.User` вернёт профиль. У аккаунтов Google Workspace домен указан в утверждении `hd`. У личных аккаунтов этого утверждения нет.

```go
if profile.Provider == social.Google && profile.Raw["hd"] != "example.com" {
	return web.Abort(http.StatusForbidden)
}
```

Можно также передать `"hd": {"example.com"}` в [`Params`](#access-scopes-and-optional-parameters), чтобы на экране выбора аккаунтов Google предлагал только аккаунты вашей организации. Саму проверку всё равно оставьте, поскольку любой может удалить параметр из URL.

<a name="adding-providers"></a>
## Добавление провайдеров

Помимо Google, GitHub и Microsoft, вы можете зарегистрировать любого провайдера OAuth 2.0, например GitLab, Okta или Keycloak, под любым именем. После регистрации `social.Redirect`, `social.User` и `FakeSocial` принимают это имя. Проверки параметра state и PKCE те же, что и у встроенных провайдеров, поэтому ваши маршруты, обработчик callback и тесты работают без изменений. В настройках провайдера для разработчиков зарегистрируйте `/auth/{provider}/callback` как URL для callback (например, `/auth/gitlab/callback`).

Чтобы добавить провайдера, зарегистрируйте запись `social.OAuth2` в функции `Register` в опциях приложения в `bootstrap/app.go`. Укажите URL авторизации, URL выдачи token и URL получения данных пользователя. Если читать настройки через `app.Env()`, в тестах учитываются `.env.testing` и `laraveltest.Env`. В примере ниже регистрируется GitLab, а через `GITLAB_URL` можно указать собственный экземпляр GitLab.

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			gitlab := app.Env().String("GITLAB_URL", "https://gitlab.com")

			app.SocialProvider("gitlab", social.OAuth2{
				AuthorizeURL: gitlab + "/oauth/authorize",
				TokenURL:     gitlab + "/oauth/token",
				Scopes:       []string{"openid", "profile", "email"},
				ClientID:     app.Env().String("GITLAB_CLIENT_ID"),
				ClientSecret: app.Env().String("GITLAB_CLIENT_SECRET"),
				User:         social.UserInfo(gitlab + "/oauth/userinfo"),
			})

			return nil
		},
		// ...
	}
}
```

```ini
GITLAB_URL=https://gitlab.example.com
GITLAB_CLIENT_ID=
GITLAB_CLIENT_SECRET=
```

Функция `social.UserInfo` получает сведения о пользователе через стандартные endpoint OpenID Connect. Их поддерживают, например, GitLab, Okta, Keycloak и Auth0. Функция сопоставляет `sub` с `ID`, `preferred_username` с `Nickname`, `picture` с `Avatar`, а `name`, `email` и `email_verified` с соответствующими полями `social.Profile`. Все поля, которые возвращает endpoint, доступны и в `Raw` (например, `groups` у GitLab). Добавьте `"openid"` в `Scopes`, чтобы провайдер вернул стандартные утверждения OpenID Connect.

Если у провайдера пустое значение `ClientID`, его маршруты возвращают ответ `404`, если только вы не передадите [динамические учётные данные клиента](#dynamic-client-credentials). Чтобы запросить дополнительные области доступа для одной попытки входа, передайте их в [`social.RedirectWith`](#access-scopes-and-optional-parameters).

Если вы распространяете провайдера в составе [пакета](packages.md), зарегистрируйте его в методе пакета `Register` вызовом `app.SocialProvider("gitlab", provider)`. Провайдеры, зарегистрированные в функции `Register` вашего приложения, имеют приоритет над провайдерами из пакетов и встроенными провайдерами Laravel `google`, `github` и `microsoft`.

> [!WARNING]
> Метод `VerifiedEmail` доверяет полю `email_verified`, которое передал провайдер. Если провайдером управляет третья сторона, например организация клиента в Okta, её администратор определяет, какие адреса считаются подтверждёнными. [Привязывайте существующие аккаунты](#linking-existing-accounts) по адресу электронной почты только через тех провайдеров, чьим администраторам вы доверяете.

<a name="reading-profiles-from-the-providers-api"></a>
### Получение профиля через API провайдера

Некоторые провайдеры OAuth 2.0 не возвращают стандартные поля OpenID Connect. Например, Discord возвращает имя пользователя в `username`, а статус подтверждения его адреса электронной почты в `verified`. Для таких провайдеров передайте функцию `User`, которая получает профиль пользователя с помощью token доступа.

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.SocialProvider("discord", social.OAuth2{
		AuthorizeURL: "https://discord.com/oauth2/authorize",
		TokenURL:     "https://discord.com/api/oauth2/token",
		Scopes:       []string{"identify", "email"},
		ClientID:     app.Env().String("DISCORD_CLIENT_ID"),
		ClientSecret: app.Env().String("DISCORD_CLIENT_SECRET"),
		User:         sociallogin.DiscordUser,
	})

	return nil
},
```

Функция `User` обращается к API Discord через [HTTP-клиент](http-client.md) и преобразует ответ в `social.Profile`.

```go
// handlers/sociallogin/discord.go
package sociallogin

import (
	"context"

	"go.laravel.com/auth/social"
	"go.laravel.com/httpclient"
)

func DiscordUser(ctx context.Context, token social.Token) (*social.Profile, error) {
	res, err := httpclient.Token(token.Access).
		EnsureSuccessful().
		Get(ctx, "https://discord.com/api/users/@me")
	if err != nil {
		return nil, err
	}

	type discordUser struct {
		ID       string `json:"id"`
		Username string `json:"username"`
		Name     string `json:"global_name"`
		Email    string `json:"email"`
		Verified bool   `json:"verified"`
	}
	user, err := res.JSON[discordUser]()
	if err != nil {
		return nil, err
	}

	return &social.Profile{
		ID:            user.ID,
		Name:          user.Name,
		Nickname:      user.Username,
		Email:         user.Email,
		EmailVerified: user.Verified,
	}, nil
}
```

Laravel автоматически заполняет `Provider` и `Token` в возвращённом профиле. Если ваша функция `User` возвращает ошибку или пустой `ID`, попытка входа завершается ошибкой `*social.ProviderError` и приложение возвращает ответ `502`. Устанавливайте `EmailVerified`, только если провайдер явно подтвердил, что адрес электронной почты принадлежит пользователю. От этого значения зависит [привязка существующих аккаунтов](#linking-existing-accounts).

<a name="testing"></a>
## Тестирование

В тестах входить через Google не нужно. Метод `FakeSocial` тестового клиента возвращает клиент, который имитирует вход через провайдера без обращения к нему. С этим клиентом `social.Redirect` перенаправляет пользователя на тестовый URL, а `social.User` возвращает переданный вами профиль без обращения к провайдеру и проверки сессии.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/auth/social"
	"go.laravel.com/db"

	"app/tests"
)

func TestPeopleCanSignUpWithGoogle(t *testing.T) {
	client := tests.New(t)
	google := client.FakeSocial(social.Google, &social.Profile{
		ID:            "google-123",
		Name:          "Taylor Otwell",
		Email:         "taylor@laravel.com",
		EmailVerified: true,
	})

	google.Get("/auth/google/redirect").AssertRedirect("https://social.fake/google/authorize")
	google.Get("/auth/google/callback").AssertRedirect("/dashboard")

	client.Get("/dashboard").AssertOK()
	client.AssertDatabaseHas("users", db.Values{
		"email":       "taylor@laravel.com",
		"provider_id": "google-123",
	})
}
```

Клиент с fake использует те же cookie, что и `client`. Поэтому пользователь, который вошёл через него, остаётся в системе и при запросах от `client`.

В профиле для fake поле `Raw` равно `nil`, поэтому код, который его читает (например, [проверка `hd`](#restricting-logins-to-your-organization)), не находит утверждений и отказывает пользователю во входе. Задайте в поле `Raw` профиля те утверждения, которые прислал бы провайдер.

```go
google := client.FakeSocial(social.Google, &social.Profile{
	ID:            "google-123",
	Email:         "taylor@example.com",
	EmailVerified: true,
	Raw:           map[string]any{"hd": "example.com"},
})
```

Чтобы проверить вход пользователя с неподтверждённым адресом электронной почты, оставьте `EmailVerified` равным false. Чтобы проверить отмену входа, используйте `FakeSocialDenied`. В этом тесте ожидается, что обработчик callback из раздела [«Если пользователь отменил вход»](#when-the-user-cancels) вернёт пользователя на страницу входа.

```go
client.FakeSocialDenied(social.Microsoft).Get("/auth/microsoft/callback").AssertRedirect("/login")
```
