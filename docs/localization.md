# Локализация

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [Подготовка переводов](#writing-translations)
- [Перевод текста](#translating-text)
    - [Подстановка значений](#replacing-placeholders)
    - [Формы множественного числа](#plurals)
    - [Перевод в шаблонах](#translating-in-templates)
- [Выбор языка запроса](#choosing-the-language-of-a-request)
- [Перевод сообщений Laravel](#translating-laravels-messages)
- [Сообщения валидации](#validation-messages)
    - [Перевод названий полей](#translating-field-labels)
- [Job в queue и письма](#queued-jobs-and-emails)
    - [Отправка на языке получателя](#recipient-languages)
- [Переводы пакетов](#package-translations)

<a name="introduction"></a>
## Введение

> [!NOTE]
> В новых приложениях Laravel по умолчанию нет каталога `lang`. Когда понадобится добавить язык или перевести встроенные сообщения Laravel, создайте каталог или выполните команду `laravel lang:publish`.

Локализация в Laravel позволяет получать строки на разных языках. Так вы можете перевести всё приложение, включая текст страниц, сообщения об ошибках валидации, уведомления и письма.

Строки перевода хранятся в JSON-файлах в каталоге `lang` вашего приложения. Каждому языку, который поддерживает приложение, соответствует отдельный JSON-файл.

```text
lang/
    es.json
    fr.json
```

Каждый файл сопоставляет английский текст, который выводит приложение, с его переводом. Например, `lang/es.json` содержит переводы на испанский.

```json
{
    "Dashboard": "Tablero",
    "Welcome back, :name!": "¡Bienvenido de nuevo, :name!"
}
```

Чтобы получить переведённую строку, вызовите `lang.Get`. Ключом служит сам английский текст, поэтому при отсутствии перевода строка выводится на английском в исходном виде.

```go
import "go.laravel.com/lang"

title := lang.Get(r, "Dashboard")
```

<a name="configuration"></a>
## Конфигурация

По умолчанию приложение использует язык `en`. В файле `.env` можно изменить как основной язык, так и резервный, к которому Laravel обращается, если перевода нет.

```ini
APP_LOCALE=en
APP_FALLBACK_LOCALE=en
```

Переводы, как и [представления](views.md), встраиваются в исполняемый файл приложения при компиляции. Встройте файлы переводов в `lang/lang.go`, который создаёт команда `lang:publish`.

```go
// lang/lang.go
package lang

import "embed"

//go:embed *.json
var Files embed.FS
```

Затем зарегистрируйте их через опцию `Translations` в `bootstrap/app.go`.

```go
import "app/lang"

func Options() laravel.Options {
	return laravel.Options{
		// ...

		Translations: lang.Files,
	}
}
```

<a name="writing-translations"></a>
## Подготовка переводов

Назовите каждый файл по коду языка, например `es.json`, `fr.json` или `pt_BR.json` для бразильского португальского. В ключе укажите английскую строку без изменений, включая подстановочные параметры и знаки препинания. В значении укажите её перевод.

```json
{
    "Dashboard": "Tablero",
    "Your order has shipped.": "Tu pedido ha sido enviado."
}
```

Если для текста на текущем языке нет перевода или перевод пуст, Laravel сначала ищет его в файле языка без указания региона. Например, для `pt_BR` он читает `pt.json`. Если и там нет перевода, Laravel ищет его на языке из `APP_FALLBACK_LOCALE`. Если перевода нет ни в одном файле, Laravel использует исходный английский текст.

Laravel загружает файлы переводов при запуске приложения. Если включён [режим отладки](configuration.md#debug-mode), Laravel перечитывает файлы при изменении, поэтому перезапускать сервер не нужно. Если файл некорректен, приложение не запустится и выведет сообщение об ошибке с именем файла.

<a name="translating-text"></a>
## Перевод текста

Передайте [контекст](context.md) и английский текст в `lang.Get`, чтобы получить перевод на текущий язык. В обработчике контекстом служит запрос `r`. В job, команде или mailable используйте `ctx`, который передаёт Laravel. После сохранения профиля обработчик из примера записывает переведённое сообщение о результате в сессию для следующего запроса.

```go
import (
	"go.laravel.com/lang"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	// Save the profile...

	r.Session().Flash("status", lang.Get(r, "Your profile has been saved."))

	return web.Redirect("/profile")
}
```

<a name="replacing-placeholders"></a>
### Подстановка значений

В строках перевода можно использовать подстановочные параметры. Их имена начинаются с `:`, например `:name`. При вызове `lang.Get` после текста передайте имя и значение каждого параметра.

```go
greeting := lang.Get(r, "Welcome back, :name!", "name", user.Name)
```

Если имя параметра начинается с заглавной буквы, как в `:Name`, первая буква подставленного значения станет заглавной. Если имя целиком написано заглавными, как в `:NAME`, заглавными станут все буквы значения.

```go
// "Welcome, Taylor!"
greeting := lang.Get(r, "Welcome, :Name!", "name", "taylor")

// "Welcome, TAYLOR!"
shout := lang.Get(r, "Welcome, :NAME!", "name", "taylor")
```

В переводе подстановочные параметры можно расположить в том порядке, которого требует язык.

```json
{
    ":count items in :folder": "En :folder hay :count elementos"
}
```

<a name="plurals"></a>
### Формы множественного числа

В разных языках форма множественного числа выбирается по разным правилам. Чтобы перевести сообщение, форма которого зависит от числа, передайте в `lang.Choice` это число и английские формы единственного и множественного числа. Laravel автоматически подставит указанное число вместо `:count`.

```go
// "1 comment" or "5 comments"...
comments := lang.Choice(r, count, ":count comment", ":count comments")
```

После текста во множественном числе можно передать дополнительные подстановочные параметры, как и в `lang.Get`.

```go
summary := lang.Choice(
	r,
	count,
	":name left :count comment",
	":name left :count comments",
	"name", user.Name,
)
```

В JSON-файле нужного языка добавьте запись с английской строкой во множественном числе в качестве ключа. Значением должен быть объект со всеми формами, которые нужны для этого языка. Например, в файле переводов на чешский (`lang/cs.json`) можно задать отдельные формы для нуля, единицы, чисел от двух до четырёх (`few`) и чисел от пяти (`other`).

```json
{
    ":count comments": {
        "=0": "Žádné komentáře",
        "one": ":count komentář",
        "few": ":count komentáře",
        "other": ":count komentářů"
    }
}
```

Допустимые ключи соответствуют [категориям множественного числа Unicode](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html). Это `zero`, `one`, `two`, `few`, `many` и `other`. Достаточно указать категории, которые использует язык перевода, например `one` и `other` для испанского. Всегда добавляйте `other` как форму по умолчанию.

Если для конкретного числа нужна особая формулировка, добавьте ключ, например `=0`. Это работает и для английских строк, если задать их в `lang/en.json`.

```json
{
    ":count comments": {
        "=0": "No comments yet",
        "one": ":count comment",
        "other": ":count comments"
    }
}
```

<a name="translating-in-templates"></a>
### Перевод в шаблонах

Чтобы получить перевод в [шаблоне](templates.md), вызовите функцию `__`. После текста можно передать имя и значение каждого подстановочного параметра.

```html
<h1>{{__ "Welcome back, :name!" "name" .User.Name}}</h1>
```

Чтобы выбрать [форму множественного числа](#plurals) в шаблоне, используйте функцию `transChoice`.

```html
<p>{{transChoice .Count ":count comment" ":count comments"}}</p>
```

Переведённый текст экранируется, как и другие значения в шаблоне, поэтому имя пользователя не может добавить HTML на страницу.

Чтобы задать атрибут `lang` тега `<html>` на странице, используйте функцию `htmlLang`. Она возвращает код текущего языка в формате HTML, например `pt-BR` для `pt_BR`.

```html
<html lang="{{htmlLang}}">
```

<a name="choosing-the-language-of-a-request"></a>
## Выбор языка запроса

Каждый входящий запрос изначально использует язык из `APP_LOCALE`. Чтобы ответить посетителю на другом языке, вызовите `lang.WithLocale` до запуска обработчика и передайте полученный контекст дальше. Выбранный язык действует только в пределах текущего запроса, поэтому одновременные запросы не влияют друг на друга.

Обычно язык подбирают по заголовку `Accept-Language` браузера с помощью `r.PreferredLocale()`. Этот метод сопоставляет заголовок с `APP_LOCALE` и файлами переводов в каталоге `lang`. Например, если браузер запрашивает `es-MX`, метод автоматически подберёт `lang/es.json`. Чтобы подбирать язык для каждого запроса, создайте middleware в `locales/locales.go`.

```go
package locales

import (
	"go.laravel.com/lang"
	"go.laravel.com/web"
)

func Negotiate(r *web.Request, next web.Next) *web.Response {
	return next(r.WithContext(lang.WithLocale(r, r.PreferredLocale())))
}
```

Затем добавьте его к глобальным middleware в `bootstrap/app.go`, чтобы он выполнялся для каждого запроса.

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Global.Append(web.MiddlewareFunc(locales.Negotiate))
},
```

Если пользователи выбирают язык в настройках, установите выбранный язык, взяв его, например, из столбца `locale` таблицы `users`. Middleware, который получает данные вошедшего пользователя, добавьте в `m.Web` после `auth.Session` и перед `inertia.Middleware`. В `m.Global` его добавлять не нужно. Чтобы узнать текущий язык, вызовите `lang.Locale`.

```go
locale := lang.Locale(r)
```

<a name="translating-laravels-messages"></a>
## Перевод сообщений Laravel

В Laravel есть встроенные сообщения, например для ошибок валидации, неудачных попыток входа, ссылок пагинации и писем для сброса пароля. Чтобы записать эти строки в файл для перевода, выполните команду `lang:publish` с кодом языка.

```shell
laravel lang:publish es
```

Команда добавит в `lang/es.json` все сообщения с пустыми переводами, которые вам нужно заполнить. Если файла ещё нет, команда создаст его. При первом запуске она также создаст `lang/lang.go` и напомнит [зарегистрировать переводы](#configuration). Пока сообщение не переведено, оно выводится на резервном языке или на английском.

После обновления Laravel запустите команду снова, чтобы добавить новые сообщения. Команда сортирует записи в файле по алфавиту и никогда не изменяет написанные вами переводы.

<a name="validation-messages"></a>
## Сообщения валидации

Сообщения об ошибках [валидации](validation.md) переводятся через те же JSON-файлы, что и остальной текст приложения. Чтобы не искать и не вводить каждый встроенный шаблон сообщения вручную, выполните `laravel lang:publish <locale>`. Команда добавит в файл нужного языка все встроенные шаблоны сообщений валидации. После этого заполните переводы.

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "The :attribute field must be accepted.": "El campo :attribute debe ser aceptado."
}
```

Для сообщений, которые вы пишете на английском с помощью `.Message(...)` или внутри собственного правила с помощью `field.Fail(...)`, ключом перевода тоже служит английский текст. Благодаря этому [собственные сообщения и названия полей](validation.md#custom-messages-and-labels), заданные на английском, работают на любом языке.

```go
type StoreUser struct {
	Email string `json:"email"`
}

func (f *StoreUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required.Message("Please enter your :attribute."),
			rule.Email,
		).Label("email address"),
	)
}
```

```json
{
    "Please enter your :attribute.": "Por favor, ingresa tu :attribute.",
    "email address": "correo electrónico"
}
```

<a name="translating-field-labels"></a>
### Перевод названий полей

Если поле не проходит проверку по правилу валидации, Laravel заменяет параметр `:attribute` в сообщении об ошибке отображаемым названием поля. По умолчанию Laravel составляет название из слов в идентификаторе поля, например `"last name"` для поля `last_name`. Если вы задали своё название через `.Label("...")`, Laravel использует его, например `"email address"`.

Если название поля не переведено, сообщение об ошибке валидации на испанском всё равно будет содержать английское название, как в `"El campo email address es obligatorio."`. Чтобы перевести и названия полей, добавьте каждое английское название в JSON-файл отдельным ключом.

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "email address": "correo electrónico",
    "last name": "apellido"
}
```

Laravel переводит шаблон сообщения и название поля отдельно, а затем подставляет название вместо `:attribute`. Теперь при незаполненном поле электронной почты выводится сообщение `"El campo correo electrónico es obligatorio."`.

<a name="queued-jobs-and-emails"></a>
## Job в queue и письма

Письма и уведомления переводятся на язык запроса, из которого их отправили. Job выполняется на том языке, который действовал на момент его отправки. Это касается и писем самого Laravel, например со ссылками для [сброса пароля](passwords.md) и [подтверждения адреса электронной почты](verification.md).

<a name="recipient-languages"></a>
### Отправка на языке получателя

Laravel позволяет отправлять письма и [уведомления](notifications.md) на языке, отличном от языка текущего запроса. При постановке сообщения в queue выбранный язык сохраняется. Вызовите `Locale` при отправке. Laravel переключится на нужный язык на время подготовки mailable или уведомления, а затем вернётся к языку запроса.

```go
err := mail.To(&user).
	Locale("es").
	Queue(r, mails.OrderShipped{OrderID: order.ID})

err = notification.Locale("es").
	Queue(r, notifications.InvoicePaid{Invoice: invoice}, &user)
```

Laravel переключается на язык получателя только на время формирования сообщения. Поэтому переводите текст в шаблоне mailable, в его методе `Build` или в методе `Messages` уведомления, а не в обработчике, который ставит сообщение в queue.

```go
import (
	"context"

	"go.laravel.com/lang"
	"go.laravel.com/mail"
)

type OrderShipped struct {
	OrderID int64
}

func (m OrderShipped) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: lang.Get(ctx, "Order #:id has shipped", "id", m.OrderID),
		Text:    lang.Get(ctx, "Your order is on the way."),
	}
}
```

<a name="user-preferred-locales"></a>
#### Предпочтительные языки пользователей

Некоторые приложения хранят предпочтительный язык каждого пользователя в его учётной записи. Добавьте в модель `User` метод `PreferredLocale`, и Laravel будет автоматически использовать этот язык при отправке писем и уведомлений пользователю.

```go
// models/user.go
func (u User) PreferredLocale() string {
	return u.Locale
}
```

Когда в модели есть этот метод, при отправке больше не нужно каждый раз вызывать `Locale`.

```go
err := mail.To(&user).Queue(r, mails.OrderShipped{OrderID: order.ID})
```

Если метод возвращает пустую строку, Laravel использует язык запроса или job, из которого отправляют сообщение.

Если у уведомления несколько получателей, каждый получит его на своём предпочтительном языке. Если нескольким получателям отправляется одно письмо, Laravel использует предпочтительный язык, только когда он у всех совпадает.

<a name="package-translations"></a>
## Переводы пакетов

[Пакет](packages.md) может поставляться с собственными файлами переводов. Поместите JSON-файлы пакета в его каталог `lang`, встройте их в исполняемый файл при компиляции и зарегистрируйте в методе `Register` пакета.

```go
//go:embed lang/*.json
var translations embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(translations, "lang")
	if err != nil {
		return err
	}
	app.Translations(files)

	return nil
}
```

Если в файлах приложения есть перевод того же текста, он имеет приоритет. Так вы можете изменить формулировки пакета без правок в самом пакете.
