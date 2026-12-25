# Подтверждение адреса электронной почты

- [Введение](#introduction)
- [Настройка подтверждения адреса](#setting-up-verification)
- [Отправка ссылок для подтверждения](#sending-verification-links)
- [Подтверждение адреса](#verifying-the-email)
- [Доступ только с подтверждённым адресом электронной почты](#requiring-a-verified-email)
- [Смена адреса электронной почты пользователя](#changing-the-email)
- [Настройка письма для подтверждения адреса](#customizing-the-verification-email)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Многие веб-приложения требуют, чтобы пользователи подтвердили адрес электронной почты, прежде чем смогут пользоваться функциями с повышенными требованиями к безопасности или получать транзакционные письма. Например, в интернет-магазине новый пользователь может сразу просматривать товары, а оплатить покупку сможет после подтверждения адреса. Laravel может отправить пользователю подписанную ссылку для подтверждения, проверить её при переходе и закрыть доступ к выбранным маршрутам для пользователей, которые ещё не подтвердили адрес. Маршруты и страницы при этом задаёт ваше приложение.

Сначала настройте [аутентификацию](authentication.md), чтобы пользователи могли войти в приложение.

<a name="setting-up-verification"></a>
## Настройка подтверждения адреса

Чтобы включить подтверждение адреса электронной почты, реализуйте в модели `User` интерфейс `auth.MustVerifyEmail` в дополнение к [`auth.Authenticatable`](authentication.md#your-user-type). Метод `HasVerifiedEmail` сообщает, подтвердил ли пользователь свой адрес, а `EmailForVerification` возвращает адрес, который нужно подтвердить.

В новых приложениях поля `Email` и `EmailVerifiedAt` уже есть в модели `User` в файле `models/user.go`, а миграция `users` создаёт столбец `email_verified_at`, допускающий NULL. Если в вашем приложении этих методов ещё нет, добавьте оба в `models/user.go`:

```go
package models

import "time"

type User struct {
	ID              int64      `json:"id"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	// ...
}

func (u User) HasVerifiedEmail() bool {
	return u.EmailVerifiedAt != nil
}

func (u User) EmailForVerification() string {
	return u.Email
}
```

Laravel отправляет ссылки для подтверждения через [почтовую систему](mail.md) на адрес, который возвращает метод `MailAddress` вашей модели `User`. Добавьте этот метод в модель `User` в файле `models/user.go`, как описано в разделе о [получателях](mail.md#recipients) в руководстве по почте:

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

Для подтверждения адреса электронной почты определите в `routes/web.go` три маршрута, защищённых `Authenticate`: страницу с уведомлением, где пользователь увидит просьбу проверить входящие письма, маршрут для повторной отправки письма и маршрут, который обработает переход по ссылке. Ограничьте частоту запросов к маршрутам повторной отправки и подтверждения, чтобы пользователь не мог завалить свой почтовый ящик письмами и никто не мог подобрать ссылку. Задайте каждому ограничению свой [счётчик](rate-limiting.md#throttling-routes), чтобы пользователь мог открыть последнюю ссылку даже после того, как запросил шесть новых:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/verification"
)

route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/email/verify", verification.Notice).Name("verification.notice")

	route.Post("/email/verification-notification", verification.Resend).
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-resend"))

	route.Get("/email/verify/{id}/{hash}", verification.Verify).Name("verification.verify").
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-verify"))
})
```

Laravel находит страницу с уведомлением и маршрут подтверждения по их [именам](authentication.md#naming-pages). Назовите их `verification.notice` и `verification.verify`. В каждой ссылке для подтверждения параметры `{id}` и `{hash}` содержат ID пользователя и хеш его адреса электронной почты. Оба параметра обязательны для маршрута `verification.verify`. Если одного из них нет, приложение не запустится и сообщит, какого параметра не хватает.

<a name="sending-verification-links"></a>
## Отправка ссылок для подтверждения

Отправьте первую ссылку сразу после регистрации, передав нового пользователя в `auth.SendVerificationLink`. Этот обработчик регистрации создаёт пользователя, выполняет его вход и отправляет ссылку:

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

	if err := auth.SendVerificationLink(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

`SendVerificationLink` [ставит в queue](mail.md#queueing-mail) письмо `auth.VerificationEmail` с подписанной ссылкой, которая действует 60 минут. Письмо отправляет worker, поэтому обработка запроса продолжается без ожидания ответа от почтового провайдера. Если пользователь уже подтвердил адрес, функция ничего не делает.

Письма теряются, а срок действия ссылок истекает. Поэтому на странице с уведомлением есть форма, через которую можно запросить новую ссылку. Форма отправляет POST-запрос обработчику `Resend`. Если пользователь уже подтвердил адрес, например в другой вкладке, оба обработчика перенаправят его на страницу, которую он хотел открыть:

```go
package verification

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Notice(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	return inertia.Render("auth/VerifyEmail", inertia.Props{"email": user.Email})
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

Страницы Inertia получают одноразовые сообщения в поле `flash`, поэтому перед перенаправлением `Resend` передаёт сообщение о статусе через [`inertia.Flash`](inertia.md#flash-data).

<a name="verifying-the-email"></a>
## Подтверждение адреса

Когда пользователь переходит по ссылке, срабатывает обработчик вашего маршрута `verification.verify`. Вызовите в нём `auth.VerifyEmail`:

```go
func Verify(r *web.Request) *web.Response {
	if _, err := auth.VerifyEmail[models.User](r); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

`VerifyEmail` проверяет, что ссылка не изменена, срок её действия не истёк и Laravel отправил её вошедшему пользователю на его текущий адрес. Затем функция записывает текущее время в `email_verified_at` и возвращает пользователя. При повторном переходе по той же ссылке результат будет таким же.

`VerifyEmail` отклоняет запрос в трёх случаях:

- Гость сначала попадает на страницу входа. После входа [`RedirectIntended`](authentication.md#attempting-a-login) возвращает его к ссылке для подтверждения.
- Если срок действия ссылки истёк или кто-то изменил её, возвращается ошибка с кодом `403`, которая оборачивает [`urls.ErrExpired` или `urls.ErrInvalidSignature`](urls.md#responding-to-invalid-signed-routes).
- Если Laravel отправил ссылку другому пользователю или на адрес, который пользователь сменил, возвращается `auth.ErrInvalidVerificationLink` с кодом `403` и сообщением «Эта ссылка для подтверждения недействительна».

Если ссылка просрочена или недействительна, вместо страницы ошибки `403` можно проверить ошибку через `errors.Is` прямо в обработчике и перенаправить пользователя обратно на страницу с уведомлением, передав сообщение о статусе:

```go
import (
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Verify(r *web.Request) *web.Response {
	_, err := auth.VerifyEmail[models.User](r)
	switch {
	case errors.Is(err, urls.ErrExpired), errors.Is(err, urls.ErrInvalidSignature),
		errors.Is(err, auth.ErrInvalidVerificationLink):
		inertia.Flash(
			r,
			"status",
			"That verification link has expired or is invalid. Please request a new one.",
		)

		return web.RedirectRoute("verification.notice")
	case err != nil:
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

Эти ошибки можно обрабатывать сразу для всех маршрутов, если [формировать ответы об ошибках самостоятельно](errors.md#rendering-errors).

<a name="requiring-a-verified-email"></a>
## Доступ только с подтверждённым адресом электронной почты

Некоторые страницы, например страницу платежей, следует открывать только пользователям, которые подтвердили адрес электронной почты. Middleware `auth.RequireVerifiedEmail` пропускает только таких пользователей. Укажите его после `Authenticate`, поскольку ему нужен вошедший пользователь:

```go
route.Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{}).Group(func(route *routing.Router) {
	route.Get("/billing", billing.Show)
})
```

`RequireVerifiedEmail` перенаправляет пользователя с неподтверждённым адресом на страницу `verification.notice`. Когда пользователь переходит по ссылке для подтверждения, `RedirectIntended` в вашем обработчике `Verify` возвращает его на страницу, которую он запросил изначально. Если запрос предполагает ответ в формате JSON, middleware вернёт ответ с кодом `403`.

Чтобы узнать в своём коде, подтвердил ли пользователь адрес электронной почты, вызовите метод `HasVerifiedEmail`:

```go
if !user.HasVerifiedEmail() {
	// ...
}
```

<a name="changing-the-email"></a>
## Смена адреса электронной почты пользователя

Когда пользователь меняет адрес электронной почты, сбросьте `email_verified_at` в той же операции обновления и отправьте новую ссылку для подтверждения на новый адрес:

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email" transform:"lowercase"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(r.User[models.User]()),
		),
	), nil
}

func UpdateEmailAddress(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateEmail]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"email":             form.Email,
		"email_verified_at": nil,
	}); err != nil {
		return web.Fail(err)
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`model.Update` также обновляет поля пользователя `Email` и `EmailVerifiedAt`, поэтому `SendVerificationLink` видит, что адрес не подтверждён, и отправляет ссылку на новый адрес. Все ссылки, отправленные на прежний адрес, сразу перестают работать, поскольку хеш в каждой ссылке проверяется по текущему адресу электронной почты пользователя.

<a name="customizing-the-verification-email"></a>
## Настройка письма для подтверждения адреса

По умолчанию Laravel отправляет ссылки для подтверждения с помощью mailable `auth.VerificationEmail`. Тема письма — «Подтвердите адрес электронной почты», а само письмо формируется из [почтовых компонентов Laravel](mail.md#mail-components).

Чтобы изменить текст письма без собственного mailable, например добавить строку о том, что станет доступно после подтверждения адреса, скопируйте представление Laravel `auth::verify-email` в приложение с помощью `vendor:publish`:

```shell
laravel vendor:publish auth verify-email
```

Команда создаёт файл `resources/views/vendor/auth/verify-email.html`. Измените его в соответствии со стилем вашего бренда, и Laravel будет использовать вашу версию при каждой отправке письма для подтверждения. Представление получает подписанную ссылку в `.URL`, а срок её действия в минутах — в `.Minutes`:

```html
{{template "mail::layout" .}}

{{define "content"}}
<h1>Welcome to {{config.App.Name}}!</h1>
<p>Confirm your email address to start your free trial.</p>
{{template "mail::button" (dict "Label" "Confirm my email" "URL" .URL)}}
<p>This link expires in {{.Minutes}} minutes.</p>
{{end}}
```

Чтобы отправить собственный [mailable](mail.md#writing-mailables), например с другой темой, вызывайте `auth.SendVerificationLinkWith` там, где обычно вызывали бы `SendVerificationLink`. Передайте ей функцию, которая получит пользователя и предназначенную ему подписанную ссылку. Mailable `VerifyYourEmail` приветствует пользователя по имени и формирует письмо из представления `resources/views/mails/verify-your-email.html`:

```go
import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/mail"
	"go.laravel.com/web"

	"app/models"
)

type VerifyYourEmail struct {
	Name string
	URL  string
}

func (m VerifyYourEmail) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: "Confirm your email address",
		View:    "mails.verify-your-email",
		Data:    m,
	}
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	err := auth.SendVerificationLinkWith(
		r,
		user,
		func(ctx context.Context, user *models.User, link string) error {
			return mail.To(user).Queue(ctx, VerifyYourEmail{Name: user.Name, URL: link})
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

Как и `SendVerificationLink`, `SendVerificationLinkWith` вызывает вашу функцию только для пользователя, который ещё не подтвердил адрес. Если нужно вставить ссылку в другое письмо, например в приветственное, независимо от того, подтверждён ли адрес, вызовите `auth.VerificationLink(r, user)`. Эта функция вернёт ссылку.

<a name="testing"></a>
## Тестирование

Чтобы проверить подтверждение адреса электронной почты, включите в приложении [fake для почты](mail.md#testing), прочитайте подписанный `URL` из письма `auth.VerificationEmail`, поставленного в queue, и перейдите по нему от имени пользователя:

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanVerifyTheirEmail(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User.State(factories.Unverified))

	client.ActingAs(&user).Post("/email/verification-notification", nil)

	sent := emails.Queued[auth.VerificationEmail]()
	if len(sent) != 1 {
		t.Fatalf("queued %d verification emails, want one", len(sent))
	}
	link, _ := url.Parse(sent[0].Mailable.URL)

	client.ActingAs(&user).Get(link.RequestURI()).AssertRedirect("/dashboard")
}
```

В новых приложениях [фабрика](factories.md) `User` создаёт пользователей с подтверждённым адресом электронной почты. Поэтому для пользователя с подтверждённым адресом используйте `client.Create(factories.User)`, а для тестирования аккаунта с неподтверждённым адресом — состояние `factories.Unverified`.
