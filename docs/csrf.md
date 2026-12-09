# Защита от CSRF

- [Введение](#introduction)
- [Как Laravel защищает приложение](#how-laravel-protects-your-application)
- [Отправка token](#sending-the-token)
    - [Формы](#forms)
    - [JavaScript и Inertia](#javascript-and-inertia)
- [Исключение URI из защиты от CSRF](#excluding-uris-from-protection)
- [Приём запросов с поддоменов](#accepting-requests-from-subdomains)

<a name="introduction"></a>
## Введение

Подделка межсайтовых запросов (CSRF) — это атака, при которой другой сайт заставляет браузер вошедшего пользователя отправить запрос вашему приложению. Допустим, в приложении есть маршрут `/user/email`, который принимает `POST`-запрос на смену адреса электронной почты пользователя. Если защиты нет, вредоносный сайт может разместить у себя форму с адресом почты злоумышленника и отправить её на этот маршрут сразу после загрузки страницы:

```html
<form action="https://your-application.com/user/email" method="POST">
	<input type="email" name="email" value="malicious-email@example.com">
</form>

<script>
	document.forms[0].submit();
</script>
```

Браузер пользователя отправляет сессионное cookie вместе с запросом. Поэтому, если злоумышленник заманит на эту страницу одного из ваших пользователей, приложение заменит адрес почты пользователя адресом злоумышленника.

Laravel по умолчанию защищает приложение от таких запросов. В [группу middleware](middleware.md#middleware-groups) `web` входит middleware, который проверяет все запросы, кроме запросов с методами `GET`, `HEAD` и `OPTIONS`. Эти три метода никогда не проверяются, поэтому убедитесь, что маршруты, которые отвечают на такие запросы, не меняют данные.

<a name="how-laravel-protects-your-application"></a>
## Как Laravel защищает приложение

Middleware `ValidateCSRFToken` из группы `web` проверяет каждый запрос в два этапа:

1. Если браузер в заголовке `Sec-Fetch-Site` указывает, что у запроса тот же источник, что и у приложения, middleware пропускает запрос. Современные браузеры отправляют этот заголовок по HTTPS, поэтому такую проверку проходят почти все запросы со страниц вашего приложения.
2. В остальных случаях запрос должен содержать CSRF token из [сессии](session.md) пользователя. Если token отсутствует или не совпадает с сохранённым, middleware отклоняет запрос и возвращает ответ с кодом `403` и заголовком `X-CSRF-Error: token-mismatch`.

Другой сайт не может прочитать token пользователя, поэтому не сможет подделать запрос с этим значением. Laravel также меняет token каждый раз, когда пользователь входит в приложение или выходит из него.

Если ваше приложение использует [Inertia](inertia.md), вместо страницы с ошибкой `403` можно вернуть пользователей к форме и показать сообщение. Подробнее об этом в разделе о [страницах с истёкшим сроком действия](inertia.md#expired-pages) руководства по Inertia.

<a name="sending-the-token"></a>
## Отправка token

Большинство запросов со страниц вашего приложения проходят проверку заголовка `Sec-Fetch-Site`, и `ValidateCSRFToken` не приходится проверять в них CSRF token. Но старые браузеры не отправляют заголовок `Sec-Fetch-Site`, а по обычному HTTP его не отправляет ни один браузер. Такие запросы должны содержать token. Чтобы все запросы работали, передавайте CSRF token при отправке каждой формы и в каждом запросе из JavaScript.

<a name="forms"></a>
### Формы

HTML-форма отправляет token в скрытом поле `_token`. Добавлять это поле вручную не нужно. Вызовите `csrfField` внутри формы в [представлении](templates.md#forms-and-csrf), и Laravel выведет скрытое поле с текущим значением token:

```html
<form method="POST" action="/profile">
    {{csrfField}}

    <!-- Renders <input type="hidden" name="_token" value="..."> -->
</form>
```

<a name="javascript-and-inertia"></a>
### JavaScript и Inertia

Для запросов из JavaScript обычно ничего дополнительно настраивать не нужно. В каждом ответе от маршрута из группы `web` middleware `ValidateCSRFToken` передаёт CSRF token в cookie `XSRF-TOKEN`. HTTP-клиенты, например Axios, и клиент [Inertia](inertia.md) читают это cookie и автоматически отправляют его значение обратно в заголовке `X-XSRF-TOKEN`.

Некоторые клиенты, например встроенная в браузер функция `fetch`, не читают это cookie. В таких случаях передавайте token в заголовке `X-CSRF-TOKEN`. Сначала выведите token в теге `<meta>` в представлении макета с помощью `csrfToken`:

```html
<meta name="csrf-token" content="{{csrfToken}}">
```

Затем считывайте значение из тега при каждой отправке запроса. Чтения при загрузке страницы недостаточно, потому что при входе пользователя token меняется:

```js
fetch("/messages", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
		"X-CSRF-TOKEN": document.querySelector('meta[name="csrf-token"]').content,
	},
	body: JSON.stringify({ body: "Hello!" }),
});
```

<a name="excluding-uris-from-protection"></a>
## Исключение URI из защиты от CSRF

Иногда нужно исключить некоторые URI из защиты от CSRF. Например, если вы принимаете платежи через Stripe и используете его webhook, серверы Stripe отправляют POST-запросы напрямую вашему приложению и не могут узнать CSRF token пользователя. В таких случаях, когда это возможно, проверяйте запросы по подписи от поставщика сервиса.

Для webhook редко нужна сессия, поэтому маршруты для них обычно лучше размещать в `routes/api.go`. Защита от CSRF на маршруты в этом файле не распространяется. Если вы хотите оставить маршрут для webhook в `routes/web.go`, его можно исключить из проверки `ValidateCSRFToken`.

Чтобы исключить сразу несколько URI, например все маршруты для webhook, замените middleware `ValidateCSRFToken` в `bootstrap/app.go` на middleware со списком URI, которые нужно пропустить. Подстановочный знак `*` соответствует любой части URI, поэтому шаблон `stripe/*` исключает `/stripe/webhook`, `/stripe/refunds` и все остальные URI внутри `/stripe`:

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"stripe/*", "webhooks/*"}})
},
```

Чтобы исключить только один маршрут, добавьте вызов `Without` к его определению в файле маршрутов. Так исключение будет рядом с маршрутом, к которому оно относится:

```go
import "go.laravel.com/middleware"

route.Post("/stripe/webhook", webhooks.Stripe).Without(middleware.ValidateCSRFToken{})
```

<a name="accepting-requests-from-subdomains"></a>
## Приём запросов с поддоменов

Некоторые приложения работают на нескольких поддоменах, которые отправляют друг другу POST-запросы. Например, страница на `dashboard.example.com` может отправить форму на `example.com`. Браузер помечает такой запрос как запрос с того же сайта. Источники у страницы и приложения при этом разные, поэтому `ValidateCSRFToken` проверяет CSRF token. Чтобы пропускать запросы с других ваших поддоменов без token, замените middleware в `bootstrap/app.go` на middleware с включённым `AllowSameSite`:

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{AllowSameSite: true})
},
```
