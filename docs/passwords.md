# Сброс пароля

- [Введение](#introduction)
- [Подготовка приложения](#preparing-your-application)
- [Маршрутизация](#routing)
- [Отправка ссылок для сброса пароля](#sending-reset-links)
- [Сброс пароля](#resetting-the-password)
    - [Вход после сброса пароля](#logging-the-user-in-after-a-reset)
    - [Проверка ссылки перед показом формы](#checking-a-link-before-showing-the-form)
- [Настройка письма для сброса пароля](#customizing-the-reset-email)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Laravel поддерживает сброс пароля. Он создаёт и проверяет token для сброса, отправляет ссылки по почте и обновляет хеши паролей. Маршруты и формы вы определяете в своём приложении.

Для начала настройте [аутентификацию](authentication.md), чтобы пользователи могли войти в приложение.

<a name="preparing-your-application"></a>
## Подготовка приложения

Laravel отправляет письма для сброса пароля через ваш [mailer](mail.md) на адрес, который возвращает метод `MailAddress` модели `User`. Добавьте этот метод в модель `User` в файле `models/user.go`, как описано в [разделе о получателях](mail.md#recipients) руководства по почте:

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

Письма для сброса пароля [попадают в queue](mail.md#queueing-mail), поэтому приложение возвращает ответ, не дожидаясь почтового провайдера. Чтобы письма были доставлены, должен работать [queue worker](queues.md#running-the-worker).

Laravel хранит token для сброса в хранилище [cache](cache.md) по умолчанию. Если у вас несколько серверов, выберите общее для них хранилище, например `database` или `redis`. Хранилище `memory` для этого не подходит.

В ссылки для сброса Laravel подставляет хост из запроса. В production он отвечает только на запросы к хосту, указанному в `APP_URL`, и его поддоменам. Поэтому поддельный заголовок `Host` не может заставить Laravel сформировать ссылку на другой сайт. Если приложение обслуживает и другие домены, добавьте их в список [доверенных хостов](middleware.md#trusting-hosts).

<a name="routing"></a>
## Маршрутизация

Для сброса пароля нужны четыре маршрута. Первые два показывают форму запроса ссылки и отправляют ссылку, остальные два показывают форму сброса и сохраняют новый пароль. Добавьте маршруты в `routes/web.go` и укажите для них обработчики из своего пакета `passwords`. Подключите к этим маршрутам middleware `RedirectIfAuthenticated`, который перенаправляет уже вошедшего пользователя на его главную страницу.

Назовите маршрут формы сброса `password.reset`: ссылки в письмах для сброса [ведут на этот маршрут](authentication.md#naming-pages). В каждой ссылке token для сброса передаётся в параметре маршрута `{token}`. Если у маршрута `password.reset` нет этого параметра, приложение откажется запускаться:

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/routing"

	"app/handlers/passwords"
)

route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/forgot-password", passwords.ShowForgotPassword)
	route.Post("/forgot-password", passwords.SendResetLink)
	route.Get("/reset-password/{token}", passwords.ShowResetPassword).Name("password.reset")
	route.Post("/reset-password", passwords.ResetPassword)
})
```

<a name="sending-reset-links"></a>
## Отправка ссылок для сброса пароля

На странице запроса ссылки разместите форму с полем `email`. Когда пользователь отправит форму, проверьте адрес электронной почты и передайте его в `auth.SendResetLink`. Функция отправит пользователю письмо со ссылкой на страницу сброса пароля:

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type ForgotPassword struct {
	Email string `json:"email"`
}

func (f *ForgotPassword) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func ShowForgotPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ForgotPassword")
}

func SendResetLink(r *web.Request) *web.Response {
	form, err := r.Validate[ForgotPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.SendResetLink[models.User](r, form.Email); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "If that email has an account, we've sent it a reset link.")

	return web.Back()
}
```

Перед перенаправлением обработчик сохраняет сообщение о результате через `inertia.Flash`. Страница запроса ссылки получит это сообщение в поле `flash`. Подробности см. в разделе о [временных данных](inertia.md#flash-data) руководства по Inertia.

Если пользователя с таким адресом нет, `SendResetLink` ничего не отправляет и возвращает `nil`, поэтому по ответу нельзя узнать, существует ли учётная запись. Показывайте одно и то же сообщение в обоих случаях. Если пользователь запросит ещё одну ссылку в течение 60 секунд, `SendResetLink` пропустит отправку. По истечении этого времени новая ссылка заменит предыдущую.

<a name="resetting-the-password"></a>
## Сброс пароля

Ссылка из письма ведёт на маршрут `password.reset`. Token для сброса передаётся в параметре маршрута `{token}`, а адрес электронной почты — в строке запроса, как в примере `https://acme.test/reset-password/4Fq…?email=taylor%40laravel.com`.

На странице сброса разместите форму с полями для адреса электронной почты, нового пароля и его подтверждения. Для token предусмотрите скрытое поле. Когда пользователь отправит форму, передайте её значения в `auth.ResetPassword`:

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPassword struct {
	Token    string `json:"token"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *NewPassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Token, rule.Required),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func ShowResetPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ResetPassword", inertia.Props{
		"token": r.PathValue("token"),
		"email": r.URL.Query().Get("email"),
	})
}

func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your password has been reset.")

	return web.RedirectRoute("login")
}
```

Сделайте поле адреса электронной почты доступным только для чтения и задайте ему `autocomplete="username"`, чтобы менеджер паролей сохранил новый пароль для этой учётной записи.

`ResetPassword` проверяет token для сброса, сохраняет новый пароль и возвращает пользователя. Каждый token действует 60 минут, и воспользоваться им можно только один раз. Если token недействителен или срок его действия истёк, `ResetPassword` возвращает ошибку валидации для поля `email` с сообщением «Этот token для сброса пароля недействителен.». Выводите ошибки для этого поля. При сбросе пароля, как и при [смене пароля](authentication.md#changing-a-password), Laravel завершает сессии пользователя на всех устройствах.

<a name="logging-the-user-in-after-a-reset"></a>
### Вход после сброса пароля

`ResetPassword` не выполняет вход пользователя. Чтобы выполнить вход сразу, без перенаправления на страницу входа, передайте в `auth.LoginWithTwoFactor` пользователя, которого вернёт `ResetPassword`. При этом пользователям, которые включили [двухфакторную аутентификацию](two-factor-authentication.md), по-прежнему нужно будет ввести код:

```go
func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.LoginWithTwoFactor(r, user, false); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

<a name="checking-a-link-before-showing-the-form"></a>
### Проверка ссылки перед показом формы

Пользователь может открыть просроченную или уже использованную ссылку. Чтобы предупредить его об этом до ввода нового пароля, вызовите `auth.ValidateResetToken` в обработчике страницы сброса. Функция возвращает соответствующего пользователя. При этом проверка не считается использованием token для сброса. Чтобы распознать недействительную ссылку, проверьте ошибку на соответствие `auth.ErrInvalidResetToken` с помощью `errors.Is`:

```go
import "errors"

func ShowResetPassword(r *web.Request) *web.Response {
	token, email := r.PathValue("token"), r.URL.Query().Get("email")

	_, err := auth.ValidateResetToken[models.User](r, email, token)
	if errors.Is(err, auth.ErrInvalidResetToken) {
		return inertia.Render("auth/ResetLinkExpired")
	}
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("auth/ResetPassword", inertia.Props{"token": token, "email": email})
}
```

<a name="customizing-the-reset-email"></a>
## Настройка письма для сброса пароля

По умолчанию Laravel отправляет ссылки для сброса пароля с помощью встроенного mailable `auth.ResetPasswordEmail`. Письмо с темой «Сбросьте пароль» формируется с помощью [макета письма](mail.md#customizing-the-layout) Laravel.

Чтобы изменить текст письма без создания собственного mailable, выполните `vendor:publish`, указав пространство имён `auth` и имя представления:

```shell
laravel vendor:publish auth reset-password
```

Команда копирует представление Laravel в `resources/views/vendor/auth/reset-password.html`. Измените этот файл, чтобы письмо соответствовало стилю вашего бренда. При каждой отправке письма для сброса Laravel будет использовать вашу копию. Представление получает ссылку для сброса в `.URL` и срок её действия в `.Minutes`.

Чтобы изменить тему или отправить собственный [mailable](mail.md#writing-mailables), например письмо `mails.ResetPassword`, которое обращается к пользователю по имени, вызывайте `auth.SendResetLinkWith` вместо `SendResetLink`. Эта функция создаёт token для сброса и передаёт пользователя и его ссылку в вашу функцию, чтобы вы могли отправить письмо в queue. Как и `SendResetLink`, она вызывает вашу функцию, только если адрес принадлежит пользователю, который не запрашивал ссылку в течение последней минуты:

```go
err := auth.SendResetLinkWith(
	r,
	form.Email,
	func(ctx context.Context, user *models.User, link string) error {
		return mail.To(user).Queue(ctx, mails.ResetPassword{Name: user.Name, Link: link})
	},
)
```

По ссылке для сброса можно изменить пароль пользователя, поэтому не записывайте её в log и не сохраняйте в незашифрованном хранилище. Отправьте письмо в queue через `mail.To(..).Queue(..)`: этот метод шифрует письма в queue. Не передавайте ссылку в обычный [job в queue](queues.md).

<a name="testing"></a>
## Тестирование

Чтобы проверить сброс пароля, подключите к приложению [fake для почты](mail.md#testing), извлеките token для сброса из ссылки в письме `auth.ResetPasswordEmail`, поставленном в queue, и отправьте форму сброса с этим token:

```go
package feature_test

import (
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanResetTheirPassword(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User)

	client.Post("/forgot-password", url.Values{"email": {user.Email}}).AssertRedirect("/")

	sent := emails.Queued[auth.ResetPasswordEmail]()
	link, _ := url.Parse(sent[0].Mailable.URL)
	token := strings.TrimPrefix(link.Path, "/reset-password/")

	client.Post("/reset-password", url.Values{
		"token":                 {token},
		"email":                 {user.Email},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertRedirect("/login")
}
```
