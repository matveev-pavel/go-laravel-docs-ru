# Тестирование

- [Введение](#introduction)
- [Написание тестов](#writing-tests)
    - [Запуск тестов](#running-tests)
- [Настройка тестов](#configuring-your-tests)
- [Отправка запросов](#making-requests)
    - [Именованные маршруты](#named-routes)
    - [Настройка заголовков запроса](#customizing-request-headers)
    - [Отправка входных данных](#sending-input)
    - [Загрузка файлов](#uploading-files)
    - [Cookie и сессии](#cookies-and-sessions)
    - [Запросы от имени пользователя](#acting-as-a-user)
    - [Переход по перенаправлениям](#following-redirects)
    - [Перенаправление на предыдущую страницу](#redirecting-back)
- [Доступные assertion](#available-assertions)
    - [Проверка кода состояния](#status-assertions)
    - [Проверка перенаправлений](#redirect-assertions)
    - [Проверка заголовков и скачивания файлов](#header-and-download-assertions)
    - [Проверка содержимого ответа](#content-assertions)
    - [Проверка результатов валидации](#validation-assertions)
    - [Прямой доступ к ответу](#inspecting-responses-directly)
- [Тестирование JSON API](#testing-json-apis)
    - [Цепочки assertion для JSON](#fluent-json-assertions)
- [Тестирование страниц Inertia](#testing-inertia-pages)
- [Тестирование представлений](#testing-views)
- [Тестирование метаданных страницы](#testing-head-metadata)
- [Тестирование ошибок](#testing-errors)
- [Тестирование базы данных](#testing-the-database)
    - [Обновление базы данных](#refreshing-the-database)
    - [Заполнение базы данных](#seeding-the-database)
    - [Проверка данных в базе](#database-assertions)
- [Fake](#fakes)
- [Замена зависимостей](#replacing-dependencies)
- [Перевод времени](#time-travel)
- [Прямой вызов кода](#calling-your-code-directly)
- [Тестирование консольных команд](#testing-console-commands)

<a name="introduction"></a>
## Введение

В Laravel предусмотрены средства для тестирования. Вы можете без запуска сервера провести HTTP-запросы через middleware, маршрутизацию и обработчики приложения, а затем проверить ответы в несколько строк кода:

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheWelcomePageRenders(t *testing.T) {
	client := tests.New(t)

	client.Get("/").AssertOK()
}
```

В этом тесте `tests.New` создаёт приложение и возвращает клиент для него. `Get` отправляет `GET`-запрос, который проходит через те же middleware, маршрутизацию и обработку ошибок, что и запрос из браузера. `AssertOK` проверяет, что код состояния равен `200`. Большинство тестов стоит писать по этому образцу: отправляя запрос, один тест проверяет сразу маршруты, middleware и обработчики.

Если обработчик запускает [фоновую работу](context.md#background-work), ответ возвращается после её завершения. Так тест может проверить результат этой работы.

<a name="writing-tests"></a>
## Написание тестов

Тесты Laravel — обычные тесты Go, поэтому для их запуска подходят знакомые вам инструменты. Тест — это функция, имя которой начинается с `Test`, в файле с именем, оканчивающимся на `_test.go`.

Тесты приложения находятся в каталоге `tests/feature`, в пакете `feature_test`. В новом приложении уже есть файл `tests/feature/welcome_test.go` с тестом приветственной страницы. Для каждой части приложения добавьте рядом отдельный файл, например `posts_test.go` для постов. Каждый тест создаёт приложение с помощью `tests.New`. Эта функция определена в `tests/tests.go`:

```go
package tests

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/bootstrap"
)

func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{
			"APP_ENV":              "testing",
			"APP_DEBUG":            "true",
			"BCRYPT_ROUNDS":        "4",
			"BROADCAST_CONNECTION": "discard",
			"CACHE_STORE":          "memory",
			"FEATURE_STORE":        "memory",
			"INERTIA_SSR":          "false",
			"MAIL_MAILER":          "log",
			"OTEL_SDK_DISABLED":    "true",
			"QUEUE_CONNECTION":     "sync",
			"SESSION_DRIVER":       "memory",
			"SMS_SENDER":           "log",
			"WORKFLOW_STORE":       "memory",
		}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

`laraveltest.New` создаёт приложение так же, как `main.go`, на основе [`bootstrap.Options`](structure.md#configuring-your-application), в том числе настраивает [сервисы приложения](services.md). Каждая опция в `with` меняет приложение для одного теста (например, [`laraveltest.FakeDisk("public")`](filesystem.md#testing)). Функция `tests.New` вашего приложения добавляет [`RefreshDatabase`](#refreshing-the-database), поэтому у каждого теста есть своя база данных. Задайте всё, что нужно каждому тесту, в `tests.New`, чтобы в самих тестах указывать только отличия. Тесты для job, listener и команд тоже используют `tests.New`, поэтому их место тоже в `tests/feature`.

Коду, который только вычисляет значение, например функции расчёта стоимости заказа, приложение не нужно. Напишите для него обычный тест Go рядом с кодом, в том же пакете:

```go
package orders

import "testing"

func TestShippingIsFreeOverFiftyDollars(t *testing.T) {
	if got := Shipping(Order{Subtotal: 6000}); got != 0 {
		t.Errorf("shipping was %d, want 0", got)
	}
}
```

Если assertion не проходит, в результатах теста появляется сообщение об ошибке с ожидаемым результатом и полученным ответом, а тест продолжает выполняться. Каждый assertion возвращает ответ, поэтому их можно вызывать цепочкой:

```go
client.Get("/").AssertOK().AssertSee("Laravel").AssertHeader("Content-Type", "text/html; charset=utf-8")
```

При каждом вызове `tests.New` создаётся новое приложение со своими сервисами, часами, сессиями и конфигурацией. Один тест не может повлиять на то, что видит другой, поэтому тесты можно запускать параллельно с помощью `t.Parallel()`.

<a name="running-tests"></a>
### Запуск тестов

Запускайте тесты средствами Go. Чтобы запустить только часть тестов, укажите пакет и передайте шаблон, совпадающий с частью их имён:

```shell
go test ./...

go test ./tests/feature -run Invitations
```

Тестируемое приложение пишет в log теста, поэтому при сбое видно каждый запрос теста и каждую ошибку, о которой сообщило приложение. Передайте `-v`, чтобы увидеть log и для прошедших тестов. На сервере CI добавьте `-race`, чтобы запустить тесты с детектором гонок Go. Он обнаруживает обработчики, которые обращаются к общим данным без блокировки.

<a name="configuring-your-tests"></a>
## Настройка тестов

`laraveltest.New` читает файл `.env` (переменные из оболочки имеют приоритет), присваивает переменной `APP_ENV` значение `testing` и применяет значения, заданные через `laraveltest.Env` в `tests/tests.go`. Все переменные из `.env`, значения которых не переопределены в `tests/tests.go`, действуют как обычно. Это касается и `DATABASE_URL`, и собственных ключей API вашего приложения.

Если переменная не задана в `.env` или пуста (например, `APP_KEY` в окружении CI без файла `.env`), `laraveltest.New` задаёт новый `APP_KEY` и те же быстрые настройки для работы в памяти, что и `tests/tests.go`. Так тесты могут выполняться и без этих переменных.

Чтобы изменить переменную для всех тестов, добавьте или измените запись в `laraveltest.Env` внутри `tests/tests.go`. Если нужно использовать значение из `.env` вместо переопределённого в `tests/tests.go` (например, тестировать с cache на Redis, настроенным в `.env`), удалите эту запись из `tests/tests.go`.

В корне проекта также можно создать файл `.env.testing`. Если `.env.testing` существует, `laraveltest.New` читает его вместо `.env`, а значения из `tests/tests.go` по-прежнему имеют приоритет над значениями из файла.

Чтобы переопределить переменную для одного теста, передайте `laraveltest.Env` в `tests.New`. Значения из следующих опций `laraveltest.Env` имеют приоритет над предыдущими. Они задают параметры и для самого Laravel, и для ваших [сервисов](services.md) и [пакетов](packages.md#testing-packages). Например, этот тест проверяет страницу с выключенным режимом отладки, как в production:

```go
func TestErrorsHideTheirDetailsInProduction(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_DEBUG": "false",
	}))

	client.Get("/reports/broken").AssertStatus(500).AssertDontSee("connection refused")
}
```

Та же опция задаёт переменные, которые ваши сервисы читают из `env` в `services.New`:

```go
func TestPricesAreShownInEuros(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"BILLING_CURRENCY": "eur",
	}))

	client.Get("/pricing").AssertSee("€")
}
```

Передайте пустую строку (`"STRIPE_KEY": ""`), чтобы очистить значение переменной из `.env` для одного теста.

<a name="making-requests"></a>
## Отправка запросов

У клиента есть метод для каждого HTTP-метода. Он принимает путь, в том числе со строкой запроса, и возвращает `*webtest.Response`, на котором можно вызвать цепочку [assertion](#available-assertions):

```go
func TestPostsAreListed(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts?page=2").AssertOK().AssertSee("Posts")
}
```

Методы `Post`, `Put` и `Patch` принимают данные формы, а `Delete` и `Head` — только путь. С каждым запросом клиент отправляет `Sec-Fetch-Site: same-origin`, как это делает браузер при запросе страниц вашего сайта. Поэтому [защита от CSRF](csrf.md) пропускает эти запросы без token.

<a name="named-routes"></a>
### Именованные маршруты

Чтобы отправить запрос по именованному маршруту, используйте `client.GetRoute`. Если у маршрута один параметр, передайте модель или её ключ. Если нужен сам URL, используйте `client.Route`, `client.SignedRoute` или `client.TemporarySignedRoute`. Каждый из этих методов завершает тест ошибкой, если имя или параметры маршрута недопустимы:

```go
post := client.Create(factories.Post)

client.GetRoute("posts.show", &post).AssertOK()

link := client.TemporarySignedRoute("invitations.accept", time.Hour, &invitation)
client.Get(link).AssertOK()
```

Имя параметра можно указать явно, например `client.GetRoute("posts.show", "post", &post)` или `client.Route("posts.show", "post", &post)`. Клиент принимает те же [параметры маршрута](urls.md#route-parameters), что и `urls.Route`, в том числе несколько моделей. Например, чтобы отправить запрос по пути `/posts/{post}/comments/{comment}` с моделями `Post` и `Comment`:

```go
client.GetRoute("comments.show", &post, &comment).AssertOK()
```

<a name="customizing-request-headers"></a>
### Настройка заголовков запроса

`WithHeader` возвращает клиент, который отправляет указанный заголовок с каждым запросом:

```go
client.WithHeader("Accept-Language", "fr").Get("/").AssertSee("Bienvenue")
```

Для аутентификации запроса к API по token типа Bearer вызовите `WithToken`. Он задаёт заголовок `Authorization`:

```go
client.WithToken("test-token").GetJSON("/api/user").AssertOK()
```

У клиента, который возвращает `WithHeader` или `WithToken`, общие cookie с исходным клиентом. Так можно добавить заголовок к одному запросу без потери сессии.

Запросы приходят с адреса `192.0.2.1`. Чтобы отправить их с другого IP-адреса, например при тестировании [доверенных прокси](middleware.md#trusting-proxies) или [лимитов частоты запросов](rate-limiting.md#testing), используйте `WithIP`:

```go
client.WithIP("203.0.113.7").Post("/login", nil).AssertRedirect("/login")
```

<a name="sending-input"></a>
### Отправка входных данных

Методы `Post`, `Put` и `Patch` отправляют форму так же, как браузер. Если форма не проходит валидацию, приложение перенаправляет обратно и передаёт ошибки. Данные формы передаются как `url.Values`, тип стандартной библиотеки для полей формы. При `nil` клиент не отправляет входных данных. Чтобы отправить в API данные в JSON, используйте `PostJSON`, `PutJSON` или `PatchJSON`. Они описаны в разделе [Тестирование JSON API](#testing-json-apis):

```go
func TestUsersCanSignUp(t *testing.T) {
	client := tests.New(t)

	client.Post("/sign-up", url.Values{
		"name":                  {"Taylor"},
		"email":                 {"taylor@laravel.com"},
		"password":              {"secret123"},
		"password_confirmation": {"secret123"},
	}).AssertRedirect("/dashboard")

	client.PostJSON("/api/users", map[string]any{"name": "Abigail", "email": "abigail@laravel.com"}).
		AssertCreated()
}
```

Чтобы отправить тело запроса без преобразований, например подписанный payload для webhook, вызовите `PostBody`, `PutBody` или `PatchBody`, передав тип содержимого и байты:

```go
client.WithHeader("Stripe-Signature", signature).
	PostBody("/webhooks/stripe", "application/json", []byte(`{"type": "invoice.paid"}`)).
	AssertOK()
```

Если нужен другой HTTP-метод или особые настройки запроса, создайте `*http.Request` с помощью `httptest.NewRequest` и отправьте его через `Do`:

```go
request := httptest.NewRequest("POST", "/webhooks/stripe", strings.NewReader(`{"type": "invoice.paid"}`))
request.Header.Set("Content-Type", "application/json")

client.Do(request).AssertOK()
```

<a name="uploading-files"></a>
### Загрузка файлов

Чтобы проверить загрузку файла, вызовите `Upload`. Этот метод отправляет форму в формате multipart в `POST`-запросе с указанными вами полями и файлами. В `webtest.File` задаются имя поля формы, имя файла и его содержимое. Содержимое можно прочитать из тестового файла в каталоге `testdata`:

```go
png, err := os.ReadFile("testdata/avatar.png")
if err != nil {
	t.Fatal(err)
}

client.Upload("/profile/avatar", url.Values{"caption": {"Me"}}, webtest.File{
	Field:   "avatar",
	Name:    "avatar.png",
	Content: png,
}).AssertRedirect("/profile")
```

Чтобы проверить ограничение на размер файла или загрузку изображения без хранения тестового файла в репозитории, используйте `webtest.FakeFile(field, name, kilobytes)` или `webtest.FakeImage(field, name, width, height)`. Первая функция создаёт файл указанного размера, а вторая — корректное изображение PNG с заданными шириной и высотой:

```go
client.Upload("/profile/avatar", nil, webtest.FakeImage("avatar", "avatar.png", 640, 480)).
	AssertRedirect("/profile")

client.Upload("/documents", nil, webtest.FakeFile("document", "report.pdf", 6000)).
	AssertInvalid("document")
```

`FakeFile` заполняет файл нулями, поэтому он не проходит валидацию по правилам, которые проверяют содержимое файла (`rule.Image` и `rule.Mimes`).

<a name="cookies-and-sessions"></a>
### Cookie и сессии

Как и браузер, клиент сохраняет полученные cookie и отправляет их с последующими запросами. Поэтому в одном тесте можно выполнить несколько запросов одного посетителя, сохраняя сессию между ними:

```go
func TestTheCartRemembersItsItems(t *testing.T) {
	client := tests.New(t)

	client.Post("/cart", url.Values{"product": {"42"}}).AssertRedirect("/cart")

	client.Get("/cart").AssertOK().AssertSee("1 item")
}
```

Каждый тест начинается без сессии. Чтобы начать тест с уже заполненной сессией, например с купоном, который сохранила предыдущая страница, вызовите `WithSession`. Затем используйте `AssertSessionHas` и `AssertSessionMissing`, чтобы проверить, что обработчик сохранил в сессии или [сохранил на один запрос](session.md#flash-data):

```go
client.WithSession(map[string]any{"coupon": "WELCOME10"}).
	Post("/checkout", nil).
	AssertRedirect("/orders").
	AssertSessionHas("status", "Order placed!").
	AssertSessionMissing("coupon")
```

Для ключей сессии можно использовать запись через точку (`settings.theme`). Чтобы проверить только наличие значения по ключу, используйте `AssertSessionPresent`. Чтобы проверить значение своей функцией, используйте `AssertSessionWhere`. Тип её аргумента определяет, в каком виде функция получит значение:

```go
client.Post("/cart", url.Values{"product": {"7"}}).
	AssertSessionPresent("cart").
	AssertSessionWhere("cart", func(cart []int) bool { return slices.Contains(cart, 7) })
```

Assertion для сессии работают только на маршрутах, которые используют middleware сессии, например в `routes/web.go`.

Чтобы отправить своё cookie, передайте его незашифрованное значение в `WithCookie`, даже если маршрут [шифрует cookie](cookies.md#cookies-and-encryption). В ответе `AssertCookie` проверяет значение cookie, которое приложение задало до шифрования, а `AssertCookieExpired` проверяет, что ответ удаляет cookie. Методы `AssertCookiePresent` и `AssertCookieMissing` проверяют, устанавливает ли ответ cookie:

```go
client.WithCookie("theme", "dark").Get("/").AssertSee("dark")

client.Post("/theme", url.Values{"theme": {"dark"}}).AssertCookie("theme", "dark")

client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
```

Один клиент работает как один браузер. Все клиенты, созданные из него через `WithHeader`, `WithCookie`, `From` или `ActingAs`, используют общие cookie и, следовательно, общую сессию. Чтобы выполнить запросы второго посетителя или того же пользователя на другом устройстве, вызовите `NewBrowser`. Метод возвращает клиент того же приложения с той же базой данных, часами и fake, но со своим хранилищем cookie. Например, этот тест проверяет, что после смены пароля пользователь выходит из системы на других устройствах:

```go
func TestChangingThePasswordLogsOutOtherDevices(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Email = "taylor@laravel.com" })
	login := url.Values{"email": {"taylor@laravel.com"}, "password": {"password"}}

	laptop := client
	laptop.Post("/login", login).AssertAuthenticated()
	phone := client.NewBrowser()
	phone.Post("/login", login).AssertAuthenticated()

	laptop.Put("/settings/password", url.Values{
		"current_password":      {"password"},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertValid()

	laptop.Get("/dashboard").AssertOK()
	phone.Get("/dashboard").AssertRedirect("/login")
}
```

Повторный вызов `tests.New` создаёт отдельное приложение со своим ключом шифрования, транзакцией базы данных и часами. Это не второй браузер для того же приложения.

<a name="acting-as-a-user"></a>
### Запросы от имени пользователя

Большинство страниц приложения, например дашборд, предназначены для вошедших пользователей. Чтобы отправить запрос от имени пользователя, создайте его с помощью [фабрики](factories.md) и передайте в `ActingAs`. Метод вернёт клиент, который отправляет запросы от имени этого пользователя:

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestUsersSeeTheirDashboard(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK()
}
```

Чтобы проверить, кто вошёл в систему после запроса на вход, регистрацию или выход, используйте `AssertAuthenticated`, `AssertAuthenticatedAs(&user)` или `AssertGuest`. Эти assertion читают сессию в том виде, в каком её оставил запрос. Поэтому запрос, отправленный через `ActingAs`, считается гостевым, если обработчик не выполнил вход пользователя. У пользователя, созданного фабрикой, пароль `password`:

```go
client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
	AssertRedirect("/dashboard").
	AssertAuthenticatedAs(&user)

client.NewBrowser().Post("/login", url.Values{"email": {user.Email}, "password": {"wrong"}}).
	AssertGuest()
```

Подробнее см. раздел о [тестировании](authentication.md#testing) в руководстве по аутентификации.

<a name="following-redirects"></a>
### Переход по перенаправлениям

В ответ на отправку формы приложение обычно перенаправляет посетителя на другую страницу. Клиент следует перенаправлениям так же, как браузер: отправляет `GET`-запрос с полученными cookie. Так один запрос позволяет проверить оба шага. `AssertRedirect` проверяет, куда перенаправил исходный запрос, а следующие assertion проверяют страницу, на которую попадает посетитель, в том числе [сообщение, сохранённое на один запрос](session.md#flash-data):

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).
	AssertRedirect("/posts").
	AssertOK().
	AssertSee("Post created!")
```

Assertion для валидации и сессии читают сессию в том виде, в каком её оставил исходный запрос, до перехода по перенаправлению. Поэтому им по-прежнему доступны ошибки и данные, сохранённые на следующий запрос.

При перенаправлении на другой сайт, например на страницу оплаты платёжного провайдера, клиент останавливается и возвращает ответ с перенаправлением. Его можно проверить через `AssertRedirect`. Чтобы проверить код состояния или заголовки самого перенаправления, отправьте запрос с `WithoutRedirects`:

```go
client.WithoutRedirects().Post("/posts", url.Values{"title": {"Hello"}}).
	AssertFound().
	AssertHeader("Location", "/posts")
```

<a name="redirecting-back"></a>
### Перенаправление на предыдущую страницу

Если форма не проходит валидацию, приложение перенаправляет браузер на предыдущую страницу и сохраняет ошибки и отправленные данные на следующий запрос. Укажите тестовому клиенту исходную страницу через `From`, затем проверьте перенаправление с помощью `AssertRedirectBackWithErrors`:

```go
func TestSignUpsNeedAValidEmail(t *testing.T) {
	client := tests.New(t)

	form := url.Values{"name": {"Taylor"}, "email": {"taylor"}, "password": {"secret123"}}

	client.From("/sign-up").Post("/sign-up", form).
		AssertRedirectBackWithErrors("email").
		AssertSessionHasInput("email", "taylor").
		AssertSessionMissingInput("password")
}
```

`From` задаёт заголовок `Referer` в запросе. `AssertRedirectBack` проверяет только перенаправление, а `AssertRedirectBackWithoutErrors` дополнительно проверяет, что валидация прошла. `AssertSessionHasInput` проверяет [ранее введённые данные](validation.md#errors-and-old-input), которые форма покажет на следующей странице. Поля пароля никогда не сохраняются на следующий запрос.

<a name="available-assertions"></a>
## Доступные assertion

Каждый assertion для ответа возвращает сам ответ, поэтому несколько проверок можно выполнить цепочкой. Помимо приведённых ниже assertion, в отдельных разделах описаны проверки [cookie и сессий](#cookies-and-sessions), [аутентификации](#acting-as-a-user), [JSON](#testing-json-apis), [Inertia](#testing-inertia-pages), [представлений](#testing-views), [метаданных страницы](#testing-head-metadata) и [ошибок](#testing-errors).

<a name="status-assertions"></a>
### Проверка кода состояния

Передайте код состояния в `AssertStatus` или вызовите один из именованных assertion для распространённых кодов состояния HTTP:

```go
client.Get("/posts").AssertOK()
client.PostJSON("/api/posts", map[string]any{"title": "Hello"}).AssertCreated()
client.Delete("/api/posts/1").AssertNoContent()
client.Get("/missing").AssertNotFound()
client.Get("/custom").AssertStatus(http.StatusTeapot)
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertStatus(status)` | Точный код состояния |
| `AssertOK()`, `AssertCreated()`, `AssertAccepted()`, `AssertNoContent()` | Код `200`, `201`, `202` или `204`. Для последнего также проверяет, что тело ответа пустое |
| `AssertSuccessful()`, `AssertClientError()`, `AssertServerError()` | Любой код из группы `2xx`, `4xx` или `5xx` соответственно |
| `AssertBadRequest()`, `AssertUnauthorized()`, `AssertPaymentRequired()`, `AssertForbidden()`, `AssertNotFound()` | Код `400`, `401`, `402`, `403` или `404` |
| `AssertMethodNotAllowed()`, `AssertNotAcceptable()`, `AssertRequestTimeout()`, `AssertConflict()`, `AssertGone()` | Код `405`, `406`, `408`, `409` или `410` |
| `AssertUnsupportedMediaType()`, `AssertUnprocessable()`, `AssertFailedDependency()`, `AssertTooManyRequests()` | Код `415`, `422`, `424` или `429` |
| `AssertInternalServerError()`, `AssertServiceUnavailable()` | Код `500` или `503` |

<a name="redirect-assertions"></a>
### Проверка перенаправлений

Чтобы проверить, куда ведёт перенаправление, передайте путь или URL в `AssertRedirect`. Чтобы проверить перенаправление на именованный маршрут, передайте в `AssertRedirectToRoute` имя и параметры маршрута в том же виде, в каком их принимает [`urls.Route`](urls.md). `AssertRedirectToSignedRoute` дополнительно проверяет, что [подпись](urls.md#signed-urls) URL верна и срок её действия не истёк:

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

client.Post("/orders", url.Values{"plan": {"pro"}}).AssertRedirectToRoute("orders.show", "order", 1)

client.Post("/invitations", url.Values{"email": {"abigail@laravel.com"}}).
	AssertRedirectToSignedRoute("invitations.accept", "invitation", 7)
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertRedirect(location)`, `AssertRedirectContains(text)` | Что ответ на исходный запрос перенаправляет на заданный путь или URL либо на адрес, содержащий указанный текст |
| `AssertRedirectToRoute(name, params...)` | Перенаправление на именованный маршрут |
| `AssertRedirectToSignedRoute(name, params...)` | Перенаправление на действительный [подписанный URL](urls.md#signed-urls) именованного маршрута |
| `AssertRedirectBack()`, `AssertRedirectBackWithErrors(fields...)`, `AssertRedirectBackWithoutErrors()` | [Перенаправление на предыдущую страницу](#redirecting-back), с которой пришёл запрос |
| `AssertMovedPermanently()`, `AssertFound()`, `AssertNotModified()`, `AssertTemporaryRedirect()`, `AssertPermanentRedirect()` | Код `301`, `302`, `304`, `307` или `308`, который виден только [без перехода по перенаправлению](#following-redirects) |

<a name="header-and-download-assertions"></a>
### Проверка заголовков и скачивания файлов

Чтобы проверить заголовки ответа или убедиться, что ответ предлагает скачать файл, используйте следующие assertion:

```go
client.Get("/api/posts").
	AssertHeader("X-Request-Id", "req_123").
	AssertHeaderContains("Cache-Control", "no-store").
	AssertHeaderPresent("ETag").
	AssertHeaderMissing("X-Powered-By")

client.Get("/invoices/1/download").AssertOK().AssertDownload("invoice-1.pdf")
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertHeader(key, value)`, `AssertHeaderContains(key, text)` | Точное значение заголовка или его часть |
| `AssertHeaderPresent(key)`, `AssertHeaderMissing(key)` | Наличие или отсутствие заголовка в ответе |
| `AssertDownload(name)` | Что ответ предлагает скачать файл с указанным именем |

<a name="content-assertions"></a>
### Проверка содержимого ответа

Чтобы проверить текст или HTML в теле ответа, используйте следующие assertion:

```go
client.Get("/posts").
	AssertOK().
	AssertSee("Taylor's Post").
	AssertDontSee("Draft Post").
	AssertSeeInOrder("First Post", "Second Post").
	AssertSeeHTML("<h1>Posts</h1>")
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertSee(text)`, `AssertDontSee(text)` | Наличие или отсутствие в теле ответа указанного текста в исходном виде или в виде, экранированном шаблоном |
| `AssertSeeInOrder(texts...)` | Что фрагменты текста встречаются в теле ответа в заданном порядке |
| `AssertSeeText(text)`, `AssertDontSeeText(text)` | Наличие или отсутствие указанного текста в теле ответа после удаления тегов, декодирования символьных ссылок и замены последовательностей пробельных символов одним пробелом. Поскольку теги удаляются до проверки, для проверки отсутствия разметки используйте `AssertDontSeeHTML` |
| `AssertSeeTextInOrder(texts...)` | Что в тексте тела ответа все указанные строки встречаются в заданном порядке |
| `AssertSeeHTML(markup)`, `AssertDontSeeHTML(markup)` | Наличие или отсутствие в теле ответа именно такой разметки, как указано |

<a name="validation-assertions"></a>
### Проверка результатов валидации

Чтобы проверить, какие поля прошли валидацию, а какие нет, используйте следующие assertion. Они читают ошибки из ответа JSON с кодом `422` или из сессии, если после отправки формы произошло перенаправление обратно:

```go
client.Post("/sign-up", url.Values{"name": {"Taylor"}, "email": {"not-an-email"}}).
	AssertInvalid("email", "password").
	AssertValid("name").
	AssertInvalidMessage("email", "valid email")

client.Post("/settings/password", url.Values{"password": {"short"}}).
	AssertInvalidIn("password", "password")
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertInvalid(fields...)` | Что валидация завершилась ошибкой для каждого указанного поля |
| `AssertValid(fields...)` | Что ни у одного из указанных полей нет ошибки. Если поля не указаны, проверяет, что валидация прошла |
| `AssertInvalidMessage(field, text)` | Что одно из сообщений об ошибке для поля содержит указанный текст |
| `AssertInvalidIn(bag, fields...)`, `AssertInvalidMessageIn(bag, field, text)`, `AssertValidIn(bag, fields...)` | Те же проверки для формы, которая сохраняет ошибки в [именованном наборе](validation.md#pages-with-several-forms) |

<a name="inspecting-responses-directly"></a>
### Прямой доступ к ответу

Если готового assertion для нужной проверки нет, прочитайте поля `Status`, `Header` и `Body` ответа и сообщите об ошибке через `t.Errorf`, как в любом тесте Go. `Cookie(name)` возвращает cookie, которое установил ответ, с расшифрованным значением. `JSON[T]()` декодирует тело ответа в значение типа `T`. В поле `Request` хранится запрос в том виде, в каком его получило приложение, включая сведения о том, какой маршрут на него ответил:

```go
res := client.Get("/users/7").AssertOK()

if name := res.Request.Route().Name; name != "users.show" {
	t.Errorf("the route was %q", name)
}

t.Log(res.Body)
```

Go показывает записи из log теста, только если тест завершился ошибкой или вы передали `-v` в `go test`.

<a name="testing-json-apis"></a>
## Тестирование JSON API

`GetJSON` отправляет `GET`-запрос с указанием, что клиент ожидает ответ в JSON. `PostJSON`, `PutJSON` и `PatchJSON` делают то же самое и отправляют переданное значение (например, структуру или map) в теле запроса в JSON. `DeleteJSON` отправляет `DELETE`-запрос, тоже ожидает ответ в JSON и может передавать тело запроса в JSON.

`AssertJSON` проверяет, что тело ответа содержит заданное значение. Воспроизведите структуру до нужных полей. Laravel проигнорирует ключи объекта, которые вы не указали (`id`, `email` или `meta`), и элементы списка после тех, что вы передали. Элементы списка сравниваются по порядку, начиная с первого. Например, если `/api/users` возвращает:

```json
{
	"data": [
		{ "id": 1, "name": "Taylor", "email": "taylor@laravel.com" },
		{ "id": 2, "name": "Abigail", "email": "abigail@laravel.com" }
	],
	"meta": { "total": 2 }
}
```

Достаточно указать только те ключи, которые вы хотите проверить:

```go
func TestUsersAreListed(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users").AssertOK().AssertJSON(map[string]any{
		"data": []any{
			map[string]any{"name": "Taylor"},
			map[string]any{"name": "Abigail"},
		},
	})
}
```

Если assertion не проходит, в сообщении об ошибке указан путь к первому расхождению в JSON (например, `data.1.name`).

Чтобы проверить отдельное значение по пути с точками, вызовите `AssertJSONPath`. Сегменты пути — это ключи объектов и индексы в списках, поэтому `data.0.name` возвращает имя первого пользователя. Чтобы посчитать элементы списка или объекта, используйте `AssertJSONCount`. Путь `""` соответствует самому телу ответа:

```go
client.GetJSON("/api/users").
	AssertJSONPath("data.0.name", "Taylor").
	AssertJSONCount("data", 2)
```

Чтобы проверить значение своим кодом, передайте в `AssertJSONPathWhere` функцию. Тип её аргумента определяет, в каком виде функция получит значение. Чтобы проверить, что по пути нет значения, используйте `AssertJSONMissingPath`:

```go
client.GetJSON("/api/users").
	AssertJSONPathWhere("meta.total", func(total int) bool { return total >= 2 }).
	AssertJSONMissingPath("data.0.password")
```

Чтобы проверить совпадение всего тела ответа без дополнительных ключей или элементов, используйте `AssertExactJSON`. Если порядок элементов в списках может быть любым, используйте `AssertSimilarJSON`.

`AssertJSON` проверяет совпадение от корня тела ответа, а `AssertJSONFragment` проверяет, что объект встречается где угодно в теле ответа (например, что в списке есть нужный пользователь). `AssertJSONMissing` проверяет, что объект нигде не встречается:

```go
client.GetJSON("/api/users").
	AssertJSONFragment(map[string]any{"name": "Taylor", "role": "admin"}).
	AssertJSONMissing(map[string]any{"name": "Jess"})
```

Чтобы проверить ключи и вложенность тела ответа без проверки конкретных значений, используйте `AssertJSONStructure`. Список задаёт обязательные ключи, map задаёт структуру значения каждого ключа, а ключ `*` задаёт структуру каждого элемента списка:

```go
client.GetJSON("/api/users").AssertJSONStructure(map[string]any{
	"data": map[string]any{"*": []any{"id", "name", map[string]any{"team": []any{"id", "name"}}}},
	"meta": []any{"total"},
})
```

Используйте `AssertExactJSONStructure`, если любой ключ, которого нет в заданной структуре, должен приводить к ошибке теста.

Чтобы работать с телом ответа как со значением своего типа, декодируйте его с помощью `JSON[T]()`. Тест завершится ошибкой, если тело нельзя декодировать из JSON в этот тип. Полю соответствует только ключ с точно таким же именем, поэтому укажите тег `json` у каждого поля:

```go
type usersResponse struct {
	Data []struct {
		Name string `json:"name"`
	} `json:"data"`
}

body := client.GetJSON("/api/users").AssertOK().JSON[usersResponse]()
```

<a name="fluent-json-assertions"></a>
### Цепочки assertion для JSON

В ответ API может случайно попасть лишнее поле, например конфиденциальный столбец, добавленный в модель. `AssertJSONMatches` передаёт тело ответа в вашу функцию как `*webtest.JSON`. Если хоть один ключ в теле ответа останется без проверки, тест завершится ошибкой. Разрешить оставшиеся ключи можно с помощью `Etc`:

```go
package feature_test

import (
	"testing"

	"go.laravel.com/webtest"

	"app/tests"
)

func TestUsersAreShownWithoutTheirPassword(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users/1").AssertJSONMatches(func(j *webtest.JSON) {
		j.Equals("id", 1).
			Equals("name", "Taylor").
			Missing("password").
			Scope("team", func(team *webtest.JSON) { team.Has("id").Etc() })
	})
}
```

Используйте `Scope`, чтобы проверить объект или список по заданному пути. Внутри функции пути отсчитываются от этого объекта или списка. Используйте `First` для проверки первого элемента списка, `Each` для проверки каждого элемента и `Etc`, чтобы разрешить ключи, которые вы не проверяете:

```go
client.GetJSON("/api/users").AssertJSONMatches(func(j *webtest.JSON) {
	j.Count("data", 2).
		First("data", func(user *webtest.JSON) { user.Equals("name", "Taylor").Etc() }).
		Each("data", func(user *webtest.JSON) {
			user.Where("id", func(id int) bool { return id > 0 }).Missing("password").Etc()
		}).
		Etc()
})
```

| Метод | Что проверяет |
| --- | --- |
| `Has(path)`, `HasAny(paths...)`, `Missing(path)` | Наличие значения по пути, наличие значения хотя бы по одному из указанных путей или отсутствие значения по пути соответственно |
| `Equals(path, want)` | Значение по заданному пути |
| `Where(path, check)` | Что значение по пути проходит вашу проверку. Тип аргумента функции определяет, в каком виде она получит значение |
| `Contains(path, item)` | Что список или объект содержит указанный элемент |
| `Count(path, n)`, `CountBetween(path, least, most)` | Число элементов списка или объекта |
| `Scope(path, check)`, `First(path, check)`, `Each(path, check)` | Значение по пути, первый элемент списка или каждый элемент списка с помощью переданной функции |
| `Etc()` | Ничего. Разрешает ключи, которые функция не проверяет |

<a name="testing-inertia-pages"></a>
## Тестирование страниц Inertia

Чтобы протестировать страницу [Inertia](inertia.md), передайте компонент страницы в `AssertInertia`, затем проверьте её props по путям с точками с помощью `AssertProp` и `AssertPropMissing`:

```go
client.Get("/users/1").
	AssertOK().
	AssertInertia("Users/Show").
	AssertProp("user.name", "Taylor").
	AssertPropMissing("user.password")
```

Используйте `AssertPropCount`, чтобы проверить число элементов в одном из props. Например, если страница получает список пользователей, можно сначала проверить длину списка, а затем данные первого пользователя:

```go
client.Get("/users").
	AssertPropCount("users", 3).
	AssertProp("users.0.name", "Taylor")
```

Об отложенных props, данных на следующий запрос, частичной перезагрузке и проверке всех props через `AssertInertiaMatches` см. раздел [о тестировании страниц](inertia.md#testing-pages) в руководстве по Inertia.

<a name="testing-views"></a>
## Тестирование представлений

Если ответ сформирован из [представления](views.md), в нём сохраняются имя представления и данные, которые передал обработчик. Их можно проверить без сравнения HTML. `AssertViewIs` проверяет имя, а `AssertViewHas` проверяет значение по пути с точками. Путь может проходить через ключи map, экспортируемые поля структуры, экспортируемые методы без аргументов (например, `Items` у paginator) и индексы в slice (`Users.0.Name` или `Posts.Items.0.Title`):

```go
func TestTheUserListShowsEachUser(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get("/users").
		AssertOK().
		AssertViewIs("users.index").
		AssertViewHas("Users.0.Name", "Taylor")
}
```

Чтобы сравнить всю страницу с результатом рендеринга представления на ожидаемых данных, используйте `AssertRenders`. Метод описан в разделе [о тестировании представлений](views.md#testing-views) в руководстве по представлениям.

<a name="testing-head-metadata"></a>
## Тестирование метаданных страницы

Чтобы проверить [метаданные страницы](head.md), например её заголовок и теги для соцсетей, используйте `AssertTitle`, `AssertMeta` и `AssertMetaMissing`. Они читают `<head>` в HTML или свойство `head` на странице Inertia. Один и тот же тест подходит для обоих вариантов:

```go
client.Get("/posts/1").
	AssertOK().
	AssertTitle("Hello World · Laravel").
	AssertMeta("og:title", "Hello World · Laravel").
	AssertMetaMissing("robots")
```

О структурированных данных, ссылках вроде канонического URL и остальных assertion для метаданных см. раздел [о тестировании метаданных](head.md#testing-the-head) в руководстве по метаданным страницы.

<a name="testing-errors"></a>
## Тестирование ошибок

Ответ, сформированный для [ошибки](errors.md), хранит исходную ошибку, поэтому можно проверить саму ошибку без сравнения текста страницы. Допустим, обработчик оформления заказа возвращает `store.ErrCardDeclined`, когда оплату картой отклоняют. `AssertError` проверяет ошибку ответа так же, как `errors.Is`. Метод `AssertErrorWhere` находит ошибку заданного типа, как `errors.As`, и проверяет её поля:

```go
client.Post("/checkout", nil).AssertPaymentRequired().AssertError(store.ErrCardDeclined)

client.Post("/checkout", nil).AssertErrorWhere(func(err *store.DeclinedError) bool {
	return err.Reason == "insufficient funds"
})
```

`AssertReported` проверяет, что при обработке запроса приложение [сообщило о подходящей ошибке](errors.md): либо запрос завершился с этой ошибкой, либо ваш код передал её в `r.Report`. `AssertNotReported` проверяет, что о подходящей ошибке не сообщалось, а `AssertNothingReported` — что приложение вообще не сообщало об ошибках.

Когда `laravel.Report` сообщает об ошибке вне запроса, например из job, ни в одном ответе этой ошибки нет. Вызовите `AssertReported` у клиента. Тогда он проверит все ошибки, о которых приложение сообщило за время теста. Подробнее см. раздел [о тестировании ошибок](errors.md#testing-errors) в руководстве по обработке ошибок.

<a name="testing-the-database"></a>
## Тестирование базы данных

Для теста, который регистрирует пользователя или оформляет заказ, нужна база данных с вашими таблицами и без строк, оставшихся от предыдущих тестов. Laravel предоставляет каждому тесту базу данных, подготовленную вашими миграциями, а в конце теста откатывает записанные им изменения.

<a name="refreshing-the-database"></a>
### Обновление базы данных

Функция `tests.New` вашего приложения передаёт `laraveltest.RefreshDatabase` в `laraveltest.New`, поэтому у каждого созданного таким способом теста есть база данных:

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/db"

	"app/tests"
)

func TestPublishingAPostSavesIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

	client.AssertDatabaseHas("posts", db.Values{"title": "Hello"})
}
```

Тесты не используют базу данных, указанную в `DATABASE_URL`, поскольку иначе они изменили бы данные, с которыми вы работаете при разработке. Вместо этого каждый пакет тестов на время запуска получает пронумерованную копию тестовой базы рядом с базой разработки. Эту копию не использует ни один другой запущенный пакет, поэтому `go test ./...` может запускать пакеты параллельно. Например, если `DATABASE_URL` задан как `postgres://postgres@127.0.0.1/laravel`, тесты используют `laravel_test_1`, `laravel_test_2` и так далее. `RefreshDatabase` берёт `DATABASE_URL` из файла `.env` или `.env.testing`, окружения оболочки или `laraveltest.Env`. В PostgreSQL и MySQL эта опция создаёт копии, поэтому пользователю базы данных нужно право создавать базы данных. В SQLite каждый клиент получает новую базу данных в памяти.

Копии сохраняются между запусками тестов, поэтому не приходится ждать выполнения миграций каждый раз. Когда меняется код приложения, в том числе миграции, или тесты пакета, Laravel заново создаёт копию для этого пакета по всем вашим [миграциям](migrations.md). Если вы [объединили миграции](migrations.md#squashing-migrations) в файл схемы, Laravel сначала загружает этот файл, а затем запускает только миграции, добавленные после его создания. При сотнях миграций это заметно ускоряет подготовку тестовой базы. Изменение файла схемы тоже приводит к пересозданию копии.

Если у приложения нет базы данных, удалите `laraveltest.RefreshDatabase` из `tests/tests.go`. Тогда тестам не понадобится сервер базы данных.

Каждый клиент работает внутри транзакции, которая никогда не проходит commit, поэтому по окончании теста его изменения исчезают. В этой же транзакции выполняются запросы клиента, операции его фабрик и код, который вы вызываете с [`client.Context()`](#calling-your-code-directly). Транзакции самого приложения используют точки сохранения внутри транзакции клиента. Учитывайте следующие особенности:

- Нумерация автоинкрементных ID продолжается от теста к тесту, потому что откат не сбрасывает счётчик. Проверяйте ID, возвращённые приложением, и не задавайте в проверках постоянные значения вроде `1`.
- Создавайте таблицы в миграциях, не в тестах. В MySQL при выполнении команды вроде `CREATE TABLE` происходит commit транзакции.
- Строки, записанные тестом, не видны другим соединениям (например, в queue worker, который вы запустили самостоятельно).

Чтобы добавить в базу строки, нужные тесту, создайте их методом `Create` у клиента с помощью [фабрики моделей](factories.md), как в разделе [Запросы от имени пользователя](#acting-as-a-user). `Create` вставляет модель в рамках транзакции клиента. Если вставить строку не удалось, тест завершается ошибкой.

<a name="seeding-the-database"></a>
### Заполнение базы данных

Если тесту нужна всего одна или две записи, используйте [фабрики моделей](factories.md) вместо seeder. Так в каждом тесте будет видно, от каких данных он зависит:

```go
user := client.Create(factories.User)

posts := client.CreateMany(3, factories.Post.For(user))
```

Если тесту нужно больше строк, вызовите у клиента `Seed` с именем одного из ваших [seeder](seeding.md). Он выполняется в транзакции клиента, поэтому добавленные им строки исчезают по окончании теста. Если не передать ни одного имени, запускаются все seeder, как при вызове `db:seed`:

```go
func TestTheArchiveListsEveryPost(t *testing.T) {
	client := tests.New(t)

	client.Seed("posts").Get("/archive").AssertOK().AssertSee("Archive")
}
```

Если большинству тестов нужны одни и те же строки, например роли, достаточно один раз заполнить каждую копию тестовой базы. Добавьте `laraveltest.SeedOnce` рядом с `RefreshDatabase` в `tests/tests.go`:

```go
func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.RefreshDatabase,
		laraveltest.SeedOnce("roles"),
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

Laravel запускает seeder сразу после того, как миграции заново подготовят копию базы, и выполняет commit транзакции с добавленными строками. Каждый тест откатывает лишь собственные изменения, поэтому все тесты, в том числе те, которые подсчитывают или перечисляют строки, начинают работу с уже добавленными данными. Как и миграции, seeder запускаются заново при изменении кода или тестов. При этом fake теста не используются.

Тесты одного пакета используют общую копию базы. Поэтому им нужна одна и та же настройка `SeedOnce`, и задавать её следует в `tests.New`. Если тест передаст другой набор seeder, он завершится ошибкой, в которой будет указано, какими seeder заполнена эта копия.

И `Seed`, и `SeedOnce` требуют `RefreshDatabase`. Благодаря этому тест не может записать начальные данные в базу разработки.

<a name="database-assertions"></a>
### Проверка данных в базе

Чтобы проверить, что записало приложение, используйте `AssertDatabaseHas` и другие assertion для базы данных, которые предоставляет клиент. Каждый из них читает таблицу в транзакции клиента:

```go
func TestCancellingAnImportFailsIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/imports/7/cancel", nil).AssertRedirect("/imports")

	client.AssertDatabaseHas("imports", db.Values{"id": 7, "status": "failed"})
	client.AssertDatabaseMissing("imports", db.Values{"id": 7, "failed_at": nil})
	client.AssertDatabaseEmpty("import_chunks")
}
```

| Assertion | Что проверяет |
| --- | --- |
| `AssertDatabaseHas(table, values)` | Что есть строка со всеми указанными значениями столбцов |
| `AssertDatabaseMissing(table, values)` | Что нет ни одной строки со всеми указанными значениями столбцов |
| `AssertDatabaseCount(table, count)` | Что в таблице ровно `count` строк |
| `AssertDatabaseEmpty(table)` | Что в таблице нет строк |
| `AssertModelExists(&model)` | Что в базе есть строка с ID модели |
| `AssertModelMissing(&model)` | Что в базе нет строки этой модели |

Значение `nil` соответствует NULL. Если `AssertDatabaseHas` не проходит, он показывает первые строки таблицы, чтобы было видно, что в действительности записало приложение.

Assertion читают базу данных по умолчанию. Если приложение записывает данные через [именованное соединение](database.md#using-more-than-one-database) (например, записи аудита в базу `reporting`), сначала вызовите `OnConnection` с именем соединения:

```go
client.OnConnection("reporting").AssertDatabaseCount("audits", 1)
```

Чтобы проверить дату или вычисляемое значение, загрузите модель по первичному ключу с помощью `client.Find`. Если модель уже загружена, `client.Refresh` после запроса запишет обновлённые данные в ту же переменную. Если найти запись не удаётся, оба метода завершают тест ошибкой:

```go
imported := client.Find[models.Import](importID)
client.Post(client.Route("imports.cancel", &imported), nil).AssertRedirect("/imports")
client.Refresh(&imported)

if imported.FailedAt == nil {
	t.Error("the import has no failed_at time")
}
```

Если запрос удаляет модель, вместо повторной загрузки используйте `client.AssertModelMissing(&post)`, чтобы проверить, что строка модели исчезла из таблицы.

<a name="fakes"></a>
## Fake

Чтобы в тестах не обращаться к внешним API, не отправлять настоящие письма и не запускать внешние процессы, используйте fake, которые предоставляет Laravel. Они записывают то, что отправило приложение, чтобы это можно было проверить. Сначала создайте клиент, а затем передайте его в `New` каждого нужного fake. Эта функция подключает fake к приложению клиента и возвращает его. После выполнения запроса проверьте, что было отправлено, с помощью assertion самого fake:

```go
func TestPlacingAnOrder(t *testing.T) {
	client := tests.New(t)
	dispatched := eventtest.New(client)
	emails := mailtest.New(client)

	client.Post("/orders", url.Values{"total": {"2500"}}).AssertRedirect("/orders")

	emails.AssertSent[mails.OrderConfirmed]()
	dispatched.AssertDispatched[events.OrderPlaced]()
}
```

В руководстве по каждой подсистеме описаны её fake и assertion:

- [Broadcasting](broadcasting.md#testing) (`broadcasttest.New`)
- [События](events.md#testing-events) (`eventtest.New`)
- [HTTP-клиент](http-client.md#testing) (`httpclienttest.New`)
- [Почта](mail.md#testing) (`mailtest.New`)
- [Уведомления](notifications.md#testing) (`notificationtest.New`)
- [Процессы](processes.md#testing) (`processtest.New`)
- [Queue](queues.md#faking-the-queue) (`queuetest.New`)
- [Slack](notifications.md#testing-slack-notifications) (`slacktest.New`)
- [SMS](notifications.md#sending-a-text-without-a-notification) (`smstest.New`)

Некоторые fake меняют то, что приложение читает при обработке запроса, а не то, что оно отправляет. Опция `laraveltest.FakeDisk("public")` заменяет [диски хранилища](filesystem.md#testing) временными каталогами, а `feature.Fake(client.Context(), features.NewAPI, true)` задаёт неизменное значение [feature flag](feature-flags.md#testing).

> [!NOTE]
> Приложение хранит по одному fake каждого вида. Если вызвать `New` из одного и того же пакета для одного клиента повторно, тест завершится ошибкой. Сохраните fake, который вернул первый вызов.

<a name="replacing-dependencies"></a>
## Замена зависимостей

Чтобы протестировать код, который обращается к внешней системе, например к платёжному провайдеру, замените сервис приложения тем, который работает в пределах вашего процесса. Обработчики и job получают сервисы из `services.From(ctx)`. Эта функция возвращает сервисы, которые `services.New` создала для приложения. Каждый тест создаёт своё приложение, поэтому можно заменить сервис, а после теста ничего восстанавливать не придётся.

Если сервис отправляет запросы через [HTTP-клиент](http-client.md#base-urls-and-reusable-clients) Laravel, используйте для них fake из `httpclienttest`, как показано в разделе [Fake](#fakes). Если клиент отправляет запросы сам, как это делает SDK провайдера, направьте их на сервер, который запускает тест. Допустим, ваш `billing.Client` обращается к провайдеру по адресу из поля `BaseURL`. Этот тест запускает имитацию сервера провайдера через `httptest` из стандартной библиотеки и задаёт поле `Billing` у сервисов приложения, которые возвращает `services.From(client.Context())`:

```go
package feature_test

import (
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"app/billing"
	"app/services"
	"app/tests"
)

func TestInvoicesAreListed(t *testing.T) {
	provider := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		io.WriteString(w, `[{"id": 1, "total": 4200}]`)
	}))
	t.Cleanup(provider.Close)

	billingClient := billing.NewClient("sk_test_key", "usd")
	billingClient.BaseURL = provider.URL

	client := tests.New(t)
	services.From(client.Context()).Billing = billingClient

	client.Get("/invoices").AssertOK().AssertSee("4200")
}
```

Приложение обращается к своим сервисам при каждом запросе, поэтому следующий запрос уже использует замену. Остальные сервисы продолжают работать в том виде, в каком их создала `services.New`.

Если сервис задан интерфейсом, например `Geocoder` для поиска координат по адресу, можно написать небольшой собственный тип, который реализует этот интерфейс и служит fake. Этот fake возвращает заранее заданные координаты и записывает каждый адрес, который у него запросили. Поэтому тест ни разу не обращается к настоящему сервису геокодирования:

```go
package feature_test

import (
	"context"
	"slices"
	"testing"

	"app/geo"
	"app/services"
	"app/tests"
)

type fakeGeocoder struct {
	addresses []string
}

func (g *fakeGeocoder) Locate(ctx context.Context, address string) (geo.Coordinates, error) {
	g.addresses = append(g.addresses, address)

	return geo.Coordinates{Latitude: 41.8781, Longitude: -87.6298}, nil
}

func TestStoresAreFoundNearTheAddress(t *testing.T) {
	client := tests.New(t)
	geocoder := &fakeGeocoder{}
	services.From(client.Context()).Geocoder = geocoder

	client.Get("/stores?address=Chicago").AssertOK()

	if !slices.Equal(geocoder.addresses, []string{"Chicago"}) {
		t.Errorf("geocoded %v, want [Chicago]", geocoder.addresses)
	}
}
```

> [!WARNING]
> Заменяйте сервис до первого запроса, который его использует, и не меняйте его во время выполнения запроса.

<a name="time-travel"></a>
## Перевод времени

Чтобы проверить, что произойдёт позже, например когда истечёт срок действия приглашения, переведите время приложения вперёд без ожидания. Допустим, ссылки-приглашения действуют сутки:

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestInvitationsExpireAfterADay(t *testing.T) {
	client := tests.New(t)

	type invitationResponse struct {
		Link string `json:"link"`
	}
	invitation := client.PostJSON("/invitations", nil).AssertCreated().JSON[invitationResponse]()

	client.Travel(25 * time.Hour)

	client.Get(invitation.Link).AssertForbidden()
}
```

`Travel` переводит время вперёд на интервал типа `time.Duration`. После этого время приложения стоит на месте, пока вы не вызовете `TravelBack`. Каждый метод возвращает клиент, поэтому после вызова метода можно сразу отправить запрос по цепочке. Доступны и такие методы:

- `TravelTo(t)` переводит время на момент, заданный значением `time.Time`. Чтобы перевести время на месяц или год вперёд, прибавьте этот срок к текущему времени: `client.TravelTo(client.Now().AddDate(0, 1, 0))`.
- `Now()` возвращает текущее время приложения. Используйте его, чтобы вычислять значения, которые приложение будет сравнивать со своим временем (например, дату публикации поста через два часа: `client.Now().Add(2 * time.Hour)`).
- `Freeze()` останавливает часы приложения на текущем времени.
- `FreezeSecond()` переводит часы на начало текущей секунды и останавливает их. Так при сравнении времени в тесте с тем же временем, сохранённым в базе с точностью до секунды, значения совпадут.
- `TravelBack()` возвращает часы приложения к текущему времени.

Laravel использует изменённое время везде, где проверяет время: например, для сессий, значений в cache, [подписанных URL](urls.md#signed-urls), [лимитов частоты запросов](rate-limiting.md), отложенных job и меток времени моделей. У приложения каждого теста свои часы, поэтому тесты, запущенные параллельно, не меняют время друг у друга. В своём коде получайте время с помощью [`date.Now(ctx)`](time.md#the-current-time) вместо `time.Now()`, чтобы тесты могли его менять.

<a name="calling-your-code-directly"></a>
## Прямой вызов кода

Некоторый код проще тестировать прямым вызовом без запроса. Например, так удобнее тестировать listener, hook модели или функцию, которая ранжирует посты. Вызывайте такой код как обычную функцию Go. Если она принимает контекст, передайте `client.Context()`. Этот контекст содержит приложение клиента, поэтому код использует те же конфигурацию, сервисы и fake, что и запросы клиента, а его запросы к базе данных выполняются в транзакции клиента.

Допустим, в приложении есть пакет `digest` с функцией, которая возвращает посты пользователя с наибольшим числом голосов:

```go
package digest

import (
	"context"

	"go.laravel.com/model"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	return model.Query[models.Post]().WhereEq("user_id", user.ID).OrderByDesc("votes").Limit(5).Get(ctx)
}
```

Этот тест создаёт два поста, а затем вызывает функцию с контекстом клиента:

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/digest"
	"app/models"
	"app/tests"
)

func TestPopularPostsStartWithTheMostVoted(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	client.Create(factories.Post.For(user), func(p *models.Post) { p.Votes = 10 })
	popular := client.Create(factories.Post.For(user), func(p *models.Post) { p.Votes = 150 })

	posts, err := digest.PopularPosts(client.Context(), user)
	if err != nil {
		t.Fatal(err)
	}

	if len(posts) != 2 || posts[0].ID != popular.ID {
		t.Errorf("got %v, want the post with 150 votes first", posts)
	}
}
```

Если код получает вошедшего пользователя через `auth.User`, возьмите контекст у клиента, который действует от имени этого пользователя: `client.ActingAs(&user).Context()`. Чтобы выполнить одну попытку job из queue так, как это сделал бы worker, с прохождением через middleware этого job, используйте `client.Attempt`. Метод описан в разделе [о тестировании job](queues.md#testing-a-job) руководства по queue.

> [!NOTE]
> Передавайте `client.Context()` вместо `t.Context()` или `context.Background()`. Два последних контекста не содержат приложение, поэтому функции Laravel вызывают панику и сообщают, какой контекст нужно передать.

<a name="testing-console-commands"></a>
## Тестирование консольных команд

Чтобы запустить [консольную команду](console.md) в тесте, передайте методу клиента `Command` командную строку в том виде, в каком вы ввели бы её после `laravel`. Команда выполняется в приложении и транзакции клиента. Laravel перехватывает её вывод и код завершения, чтобы вы могли их проверить:

```go
func TestStaleDraftsArePruned(t *testing.T) {
	client := tests.New(t)

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")
}
```

Результаты `Line` и `Table` идут в стандартный поток вывода, поэтому проверяйте их через `AssertOutputContains`. Сообщения от `Info`, `Success`, `Warn` и `Error`, а также ошибка, которую возвращает `Run`, идут в стандартный поток ошибок. Проверяйте их через `AssertErrorOutputContains`. Проверить отсутствие вывода можно с помощью `AssertOutputMissing`, `AssertErrorOutputMissing` и `AssertNoOutput`.

Чтобы ответить на вопросы команды, передайте по одному `laraveltest.Answer` на каждый вопрос в том порядке, в котором команда их задаёт:

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

Подробнее см. раздел [о тестировании команд](console.md#testing-commands) в руководстве по консольным командам.
