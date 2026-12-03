# Cookies

- [Введение](#introduction)
- [Чтение cookie](#reading-cookies)
- [Отправка cookie](#sending-cookies)
    - [Атрибуты cookie](#cookie-attributes)
    - [Удаление cookie](#deleting-cookies)
- [Cookie и шифрование](#cookies-and-encryption)
    - [Исключение cookie из шифрования](#excluding-cookies-from-encryption)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Cookie позволяют приложению хранить небольшие объёмы данных в браузере посетителя и считывать их при следующих запросах. Например, можно запомнить, какую цветовую тему выбрал посетитель или закрыл ли он обзор возможностей продукта. Входящие cookie читайте из запроса, а исходящие добавляйте к ответу, который возвращает обработчик. Каждое cookie имеет стандартный тип `*http.Cookie`. Пакет `cookie` создаёт его с атрибутами, которые нужны большинству cookie.

Маршруты из группы middleware `web` автоматически шифруют и подписывают cookie, чтобы посетители не могли их прочитать или подменить. Маршруты вне группы `web`, например маршруты из `routes/api.go`, отправляют cookie без шифрования. Если данные должны оставаться на сервере, храните их в [сессии](session.md).

<a name="reading-cookies"></a>
## Чтение cookie

Чтобы получить cookie из входящего запроса, вызовите у запроса метод `Cookie`. Он возвращает `*http.Cookie` или `http.ErrNoCookie`, если браузер не отправил это cookie:

```go
package settings

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	theme := "light"
	if c, err := r.Cookie("theme"); err == nil {
		theme = c.Value
	}

	return web.Text("Your theme is " + theme)
}
```

На маршрутах из группы middleware `web` в `c.Value` автоматически попадает расшифрованное значение. Если клиент изменил значение cookie и его не удалось расшифровать, `r.Cookie` вернёт `http.ErrNoCookie`. Чтобы получить все cookie из запроса, вызовите `r.Cookies`.

<a name="sending-cookies"></a>
## Отправка cookie

Чтобы добавить cookie к исходящему ответу, вызовите `WithCookie`. Передайте в `cookie.New` имя, значение и время жизни cookie. Время жизни задаётся значением типа [`time.Duration`](time.md#lengths-of-time), например `30*24*time.Hour`:

```go
package settings

import (
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	return web.Text("Saved").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

Метод `WithCookie` доступен для всех ответов, включая перенаправления, представления и ответы в формате JSON. Например, если обработчик после обновления настроек перенаправляет посетителя, cookie можно добавить прямо к ответу с перенаправлением:

```go
func Update(r *web.Request) *web.Response {
	return web.Redirect("/settings").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

Если в ответе уже есть cookie с таким же именем, путём и доменом, новое cookie его заменит. [Middleware](middleware.md#middleware-and-responses) тоже может добавлять cookie к ответу, который возвращает `next`.

<a name="cookie-attributes"></a>
### Атрибуты cookie

Чтобы cookie хранилось только до закрытия браузера, создайте его через `cookie.Session` или передайте `0` в `cookie.New` в качестве времени жизни. Чтобы сохранить cookie на максимально допустимый браузерами срок, используйте `cookie.Forever`. Каждая функция пакета `cookie` возвращает стандартный `*http.Cookie`. Остальные атрибуты можно настроить через поля этой структуры:

```go
package settings

import (
	"net/http"
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	embed := cookie.Session("embed", "1")
	embed.SameSite = http.SameSiteNoneMode
	embed.Secure = true

	return web.Text("Saved").
		WithCookie(cookie.New("theme", "dark", 30*24*time.Hour)).
		WithCookie(cookie.Forever("cookie_consent", "accepted")).
		WithCookie(embed)
}
```

| Функция или поле | Атрибут | Действие |
| --- | --- | --- |
| `cookie.New(name, value, lifetime)` | `Max-Age` | Браузер хранит cookie в течение заданного времени. Для сессионного cookie передайте `0`. |
| `cookie.Session(name, value)` | | Cookie хранится, пока посетитель не закроет браузер. |
| `cookie.Forever(name, value)` | `Max-Age` | Браузер хранит cookie 400 дней. Это максимальный срок, который допускают браузеры. |
| `Expires` | `Expires` | Браузер хранит cookie до указанного момента, например до `date.EndOfDay(date.Now(r))`. |
| `Path`, `Domain` | `Path`, `Domain` | Задают путь и домен, для которых браузер отправляет cookie. |
| `Secure` | `Secure` | Браузер отправляет cookie только по HTTPS. |
| `HttpOnly` | `HttpOnly` | Скрывает cookie от JavaScript. Чтобы скрипты могли его прочитать, задайте `false`. |
| `SameSite` | `SameSite` | Определяет, отправляет ли браузер cookie в запросах с других сайтов. Возможные значения: `http.SameSiteLaxMode`, `http.SameSiteStrictMode` или `http.SameSiteNoneMode`. |

Если вы не задали свои значения для `Path`, `Domain`, `Secure` и `SameSite`, cookie наследуют значения по умолчанию из [конфигурации сессии](session.md#configuration). Функции пакета `cookie` включают `HttpOnly`. Эти настройки безопасны для большинства cookie, поэтому обычно достаточно выбрать время жизни.

<a name="deleting-cookies"></a>
### Удаление cookie

Чтобы удалить cookie из браузера, вызовите у ответа метод `WithoutCookie`. Laravel отправит вместо него cookie с истёкшим сроком действия, и браузер удалит сохранённое cookie:

```go
func Dismiss(r *web.Request) *web.Response {
	return web.Text("Dismissed").WithoutCookie("tour")
}
```

Если при создании cookie вы указали свой путь или домен, браузер удалит его, только если в cookie для удаления указаны те же путь и домен. В таком случае создайте cookie для удаления через `cookie.Forget`, задайте эти поля и добавьте его к ответу через `WithCookie`:

```go
tour := cookie.Forget("tour")
tour.Path = "/admin"

return web.Text("Dismissed").WithCookie(tour)
```

<a name="cookies-and-encryption"></a>
## Cookie и шифрование

Middleware `EncryptCookies` выполняется первым в [группе middleware](middleware.md#middleware-groups) `web` и шифрует каждое исходящее cookie с помощью [ключа шифрования](encryption.md#configuration) приложения. Когда браузер возвращает эти cookie в следующих запросах, `EncryptCookies` расшифровывает их до вызова обработчика. Если посетитель подменил cookie и его не удаётся расшифровать, `EncryptCookies` отбрасывает его, а `r.Cookie` возвращает `http.ErrNoCookie`, как если бы браузер его не отправил.

> [!WARNING]
> `EncryptCookies` шифрует cookie только в тех ответах, которые проходят через него на обратном пути. Middleware, который выполняется вне группы `web`, например глобальный middleware, отправляет свои cookie без шифрования.

<a name="excluding-cookies-from-encryption"></a>
### Исключение cookie из шифрования

Иногда JavaScript или другому приложению нужно прочитать cookie. Например, скрипт может применить цветовую тему посетителя до того, как браузер отобразит страницу. Чтобы исключить отдельные cookie из шифрования, замените `EncryptCookies` в [опции `Middleware`](middleware.md#customizing-the-defaults) в файле `bootstrap/app.go`:

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.EncryptCookies{Except: []string{"theme"}})
},
```

Чтобы JavaScript мог прочитать cookie в браузере, при создании cookie также отключите `HttpOnly`:

```go
theme := cookie.Forever("theme", "dark")
theme.HttpOnly = false

return web.Text("Saved").WithCookie(theme)
```

> [!WARNING]
> Исключайте из шифрования только cookie без конфиденциальных данных. Посетители могут прочитать и изменить незашифрованное cookie, поэтому всегда считайте его значение недоверенными входными данными.

<a name="testing"></a>
## Тестирование

В тестах отправляйте cookie с запросом через `WithCookie` тестового клиента, а cookie в ответе проверяйте через `AssertCookie` и `AssertCookieExpired`. Оба способа работают с обычными значениями, поэтому шифровать или расшифровывать cookie самостоятельно не нужно:

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheThemeCanBeChanged(t *testing.T) {
	client := tests.New(t)

	client.WithCookie("theme", "dark").Get("/").AssertSee("Your theme is dark")

	client.Post("/theme", nil).AssertCookie("theme", "dark")

	client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
}
```

Подробнее о том, как тестовый клиент переносит cookie из ответа в следующий запрос, читайте в разделе [о cookie и сессиях](testing.md#cookies-and-sessions) руководства по тестированию.
