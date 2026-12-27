# Двухфакторная аутентификация

- [Введение](#introduction)
- [Настройка](#setting-up)
- [Запрос кода при входе](#challenging-users-at-login)
- [Управление двухфакторной аутентификацией](#managing-two-factor-authentication)
    - [Отображение QR-кода](#displaying-the-qr-code)
    - [Подтверждение настройки](#confirming-setup)
    - [Выпуск новых кодов восстановления](#regenerating-recovery-codes)
    - [Отключение двухфакторной аутентификации](#disabling-two-factor-authentication)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Двухфакторная аутентификация даёт аккаунтам пользователей дополнительную защиту. Даже если кто-то узнает пароль пользователя, для входа всё равно понадобится шестизначный код из приложения-аутентификатора на его телефоне. Если пользователь потеряет доступ к этому приложению, он сможет войти с помощью одного из кодов восстановления.

Laravel генерирует QR-код, который пользователь сканирует, чтобы подключить приложение-аутентификатор. Laravel также проверяет коды, сгенерированные на основе текущего времени, и коды восстановления. В вашем приложении предусмотрите страницу настроек для управления аутентификатором и страницу, где пользователь вводит код, чтобы завершить вход.

<a name="setting-up"></a>
## Настройка

После того как настроите [аутентификацию через сессию](authentication.md), добавьте в таблицу `users` текстовый столбец, допускающий NULL. Сделайте это в [миграции](migrations.md):

```go
db.From(ctx).Schema().Alter(ctx, "users", func(table *db.Blueprint) {
	table.Text("two_factor").Nullable()
})
```

Затем добавьте соответствующее поле в модель `User` в файле `models/user.go` и реализуйте интерфейс `auth.TwoFactorAuthenticatable` методами с получателем-значением. В этом [зашифрованном столбце](encryption.md) хранятся секретный ключ приложения-аутентификатора и неиспользованные коды восстановления пользователя. До подтверждения настройки значение поля равно `nil`:

```go
package models

import (
	"go.laravel.com/auth"
	"go.laravel.com/crypt"
)

type User struct {
	ID            int64                                       `json:"id"`
	Name          string                                      `json:"name"`
	Email         string                                      `json:"email"`
	Password      string                                      `json:"-"`
	RememberToken *string                                     `json:"-"`
	TwoFactor     *crypt.Encrypted[auth.TwoFactorCredentials] `json:"-"`
	// ...
}

func (u User) TwoFactorAccount() string {
	return u.Email
}

func (u User) TwoFactorCredentials() *auth.TwoFactorCredentials {
	if u.TwoFactor == nil {
		return nil
	}

	return &u.TwoFactor.Value
}
```

`TwoFactorAccount` возвращает имя аккаунта, которое появится в приложении-аутентификаторе после сканирования QR-кода. Обычно это адрес электронной почты пользователя. Чтобы узнать, включена ли у пользователя двухфакторная аутентификация, вызовите `auth.HasTwoFactor(user)`. До подтверждения настройки функция возвращает `false`.

<a name="challenging-users-at-login"></a>
## Запрос кода при входе

Ваш [обработчик входа](authentication.md#attempting-a-login) остаётся прежним. Если пользователь включил двухфакторную аутентификацию, `auth.Attempt` переводит попытку входа в состояние ожидания кода и возвращает `auth.ErrTwoFactorRequired`. Пользователь остаётся гостем, пока не введёт действительный код. Если обработчик возвращает `web.Fail(err)`, Laravel перенаправляет запросы из браузера на маршрут `two-factor.challenge`, а на запросы, ожидающие JSON, отвечает `{"two_factor": true}`. Если обработчик проверяет возвращённые ошибки, чтобы записывать неудачные попытки входа в log или подсчитывать их, вызовите `errors.Is(err, auth.ErrTwoFactorRequired)`, чтобы не считать ожидание кода неудачной попыткой входа.

Прямой вызов `auth.Login` сразу выполняет вход. Если вы выполняете вход пользователя вручную, например в [обработчике сброса пароля](passwords.md#logging-the-user-in-after-a-reset), используйте `auth.LoginWithTwoFactor(r, user, false)`. Этот вызов запросит код, если у пользователя включена двухфакторная аутентификация.

Добавьте маршруты для проверки кода рядом с маршрутами входа в файле `routes/web.go`. Назовите маршрут GET `two-factor.challenge`, чтобы Laravel перенаправлял на него пользователей после отправки пароля:

```go
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/two-factor-challenge", twofactor.ShowChallenge).Name("two-factor.challenge")
	route.Post("/two-factor-challenge", twofactor.Challenge)
})
```

В файле `http/handlers/twofactor/twofactor.go` проверьте результат `auth.ChallengedUser[models.User](r)`, прежде чем показать форму ввода кода. Передайте отправленный код в `auth.CompleteTwoFactorChallenge`:

```go
package twofactor

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

func ShowChallenge(r *web.Request) *web.Response {
	user, err := auth.ChallengedUser[models.User](r)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		return web.RedirectRoute("login")
	}

	return inertia.Render("Auth/TwoFactorChallenge", inertia.Props{})
}

type ChallengeForm struct {
	Code string `json:"code"`
}

func (f *ChallengeForm) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Code, rule.Required))
}

func Challenge(r *web.Request) *web.Response {
	form, err := r.Validate[ChallengeForm]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.CompleteTwoFactorChallenge(r, form.Code); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

Используйте в форме текстовое поле, чтобы пользователь мог ввести код с нулём в начале или вставить код восстановления. Каждый код можно использовать только один раз. Если проверка не пройдена, Laravel исключает `code` из ранее введённых данных, которые временно сохраняет в сессии. Если код действителен, Laravel выполняет вход и учитывает настройку «Запомнить меня» из формы входа.

Показывайте ошибки валидации у поля `code`. Laravel разрешает до пяти попыток ввода кода в минуту на аккаунт, даже если пользователь заново начинает вход. Через десять минут время на ввод кода истекает и `auth.ChallengedUser` возвращает `nil`. Покажите на странице входа сообщение `status` из сессии, чтобы объяснить пользователю, почему ему нужно войти снова.

Если запрос на вход ожидает JSON, Laravel отвечает `{"two_factor": true}` без перенаправления. Затем клиент должен отправить код на маршрут проверки в рамках той же сессии. Если код неверен, Laravel отвечает с кодом состояния `422`, а если превышен лимит попыток — с кодом `429`. Ответ при успешной проверке определяет ваш обработчик (например, он может вернуть JSON вместо перенаправления из примера выше).

<a name="managing-two-factor-authentication"></a>
## Управление двухфакторной аутентификацией

Чтобы пользователи могли включать и отключать двухфакторную аутентификацию, подтверждать её настройку и просматривать коды восстановления, зарегистрируйте маршруты настроек безопасности в файле `routes/web.go`. Эти маршруты дают доступ к чувствительным настройкам аккаунта, поэтому для них можно потребовать [подтверждение пароля](authentication.md#password-confirmation) с помощью middleware `auth.RequirePassword`:

```go
route.Middleware(auth.RequirePassword{}).Group(func(route *routing.Router) {
	route.Get("/settings/two-factor", twofactor.Show)
	route.Post("/settings/two-factor", twofactor.Enable)
	route.Post("/settings/two-factor/confirm", twofactor.Confirm)
	route.Post("/settings/two-factor/recovery-codes", twofactor.RegenerateRecoveryCodes)
	route.Delete("/settings/two-factor", twofactor.Disable)
})
```

Далее разберём, как реализовать каждый из этих обработчиков.

<a name="displaying-the-qr-code"></a>
### Отображение QR-кода

Когда пользователь решит включить двухфакторную аутентификацию, вызовите `auth.EnableTwoFactor`, чтобы начать настройку. Laravel хранит данные незавершённой настройки в сессии, поэтому после обновления страницы QR-код останется прежним. В файле `http/handlers/twofactor/twofactor.go` передайте на страницу QR-код и ключ для ручного ввода:

```go
func Enable(r *web.Request) *web.Response {
	if err := auth.EnableTwoFactor(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}

func Show(r *web.Request) *web.Response {
	user := models.CurrentUser(r)

	pending, err := auth.PendingTwoFactorSetup(r)
	if err != nil {
		return web.Fail(err)
	}

	var setup any
	if pending != nil {
		svg, err := pending.QRCodeSVG()
		if err != nil {
			return web.Fail(err)
		}

		setup = map[string]string{
			"qrCode": svg,
			"key":    pending.Secret(),
		}
	}

	var recoveryCodes any
	if credentials := user.TwoFactorCredentials(); credentials != nil {
		recoveryCodes = credentials.RecoveryCodes()
	}

	return inertia.Render("Settings/TwoFactor", inertia.Props{
		"setup":         setup,
		"recoveryCodes": recoveryCodes,
	})
}
```

Если есть `setup`, отобразите QR-код в формате SVG и предложите пользователю отсканировать его приложением-аутентификатором. Если отсканировать код не получается, предложите ввести ключ вручную. Значение `null` у `recoveryCodes` означает, что двухфакторная аутентификация ещё не включена. Пустой список означает, что пользователь уже использовал все коды восстановления.

Если вы используете Inertia, включите [шифрование истории](inertia.md#history-encryption) и очищайте историю при выходе из аккаунта, чтобы эти данные нельзя было увидеть, нажав кнопку «Назад» в браузере.

<a name="confirming-setup"></a>
### Подтверждение настройки

Прежде чем требовать код при входе, убедитесь, что пользователь может его получить. Попросите пользователя ввести первый код из своего приложения и передайте его в `auth.ConfirmTwoFactor`:

```go
type ConfirmTwoFactor struct {
	Code string `json:"code"`
}

func (ConfirmTwoFactor) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *ConfirmTwoFactor) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Code, rule.Required))
}

func Confirm(r *web.Request) *web.Response {
	form, err := r.Validate[ConfirmTwoFactor]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.ConfirmTwoFactor(r, form.Code); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если код совпал, Laravel включает двухфакторную аутентификацию и генерирует восемь кодов восстановления. Обработчик `Confirm` возвращает пользователя на страницу настроек. Там можно взять учётные данные из `user.TwoFactorCredentials()` и получить коды методом `RecoveryCodes()`:

```go
if credentials := user.TwoFactorCredentials(); credentials != nil {
	codes := credentials.RecoveryCodes()
	// ...
}
```

Как правило, коды восстановления стоит показывать в интерфейсе только сразу после подтверждения настройки или когда пользователь сам решит просмотреть или обновить их. Попросите пользователя сохранить коды там, где он сможет получить к ним доступ без телефона.

<a name="regenerating-recovery-codes"></a>
### Выпуск новых кодов восстановления

Если пользователь потеряет свои коды или использует последний из них, вызовите `auth.RegenerateRecoveryCodes`. Новые коды сразу заменят все прежние:

```go
func RegenerateRecoveryCodes(r *web.Request) *web.Response {
	if err := auth.RegenerateRecoveryCodes(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

<a name="disabling-two-factor-authentication"></a>
### Отключение двухфакторной аутентификации

Чтобы отменить незавершённую настройку или отключить двухфакторную аутентификацию, вызовите `auth.DisableTwoFactor`. Если пользователь уже подтвердил настройку, Laravel удаляет секретный ключ его приложения-аутентификатора и оставшиеся коды восстановления, а также выводит пользователя из аккаунта во всех остальных сессиях браузера:

```go
func Disable(r *web.Request) *web.Response {
	if err := auth.DisableTwoFactor(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Чтобы подключить новый телефон, пользователь должен сначала отключить двухфакторную аутентификацию. Если она уже включена, вызов `auth.EnableTwoFactor` не создаст новый QR-код. Когда пользователь [включит её снова](#displaying-the-qr-code), попросите его отсканировать QR-код новым телефоном и [подтвердить настройку](#confirming-setup). До подтверждения для входа достаточно пароля.

<a name="testing"></a>
## Тестирование

Чтобы протестировать настройку без сканирования QR-кода, вызовите `TwoFactorCode` у ответа на запрос, с которого началась настройка. Метод возвращает шестизначный код, который приложение-аутентификатор пользователя показало бы в этот момент. Тестовый клиент сохраняет cookie между запросами, поэтому Laravel находит данные незавершённой настройки в той же сессии:

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanEnableTwoFactor(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	setup := client.ActingAs(&user).
		PasswordConfirmed().
		Post("/settings/two-factor", nil)

	client.ActingAs(&user).
		From("/settings/two-factor").
		Post("/settings/two-factor/confirm", url.Values{
			"code": {setup.TwoFactorCode()},
		}).
		AssertRedirectBack().
		AssertValid()

	client.Refresh(&user)

	if !auth.HasTwoFactor(&user) {
		t.Fatal("expected two-factor authentication to be enabled")
	}
}
```

В тесте входа настройку можно пропустить. Создайте пользователя с учётными данными, полученными через `auth.GenerateTwoFactorCredentials(client.Context())`, и отправьте код, который возвращает `CurrentCode(client.Context())`:

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/crypt"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestALoginRequiresBothFactors(t *testing.T) {
	client := tests.New(t)

	credentials, err := auth.GenerateTwoFactorCredentials(client.Context())
	if err != nil {
		t.Fatal(err)
	}

	user := client.Create(factories.User, func(u *models.User) {
		u.TwoFactor = new(crypt.NewEncrypted(credentials))
	})

	client.Post("/login", url.Values{
		"email":    {user.Email},
		"password": {"password"},
	}).
		AssertRedirect("/two-factor-challenge").
		AssertGuest()

	client.Post("/two-factor-challenge", url.Values{
		"code": {credentials.CurrentCode(client.Context())},
	}).
		AssertAuthenticatedAs(&user)
}
```
