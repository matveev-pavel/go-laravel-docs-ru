# HTTP-клиент

- [Введение](#introduction)
- [Отправка запросов](#making-requests)
    - [Ответы](#responses)
    - [Данные запроса](#request-data)
    - [Прикрепление файлов](#attaching-files)
    - [Заголовки](#headers)
    - [Аутентификация](#authentication)
    - [Базовые URL и повторное использование клиентов](#base-urls-and-reusable-clients)
    - [Параметры URL](#url-parameters)
    - [Тайм-ауты](#timeouts)
    - [Повторы](#retries)
    - [Обработка ошибок](#error-handling)
- [Одновременные запросы](#concurrent-requests)
- [Потоковые ответы](#streaming-responses)
    - [События от сервера](#server-sent-events)
- [Настройка клиента](#configuring-the-client)
    - [Опции транспорта](#transport-options)
    - [Отдельные клиенты](#dedicated-clients)
- [Logging](#logging)
- [Тестирование](#testing)
    - [Ответы через fake](#faking-responses)
    - [Последовательности ответов](#response-sequences)
    - [Callback для fake](#fake-callbacks)
    - [Потоковые ответы через fake](#faking-streamed-responses)
    - [Проверка запросов](#inspecting-requests)
    - [Запросы без подходящего шаблона](#stray-requests)

<a name="introduction"></a>
## Введение

Большинство приложений обращаются к API других сервисов. Например, приложение может получить профиль пользователя GitHub, списать деньги с карты через платёжный сервис или отправить POST-запрос на webhook клиента. HTTP-клиент Laravel задаёт тайм-аут для каждого запроса, повторяет запросы, если вы это настроили, и возвращает при сбоях ошибки, которые можно передать в `web.Fail`. В тестах можно задать через fake каждый ответ, поэтому набор тестов никогда не обращается к сети.

Клиент находится в пакете `httpclient` и работает на основе `net/http`.

<a name="making-requests"></a>
## Отправка запросов

Чтобы отправить запрос, вызовите `Get`, `Post`, `Put`, `Patch`, `Delete` или `Head` и передайте контекст и URL. Например, этот обработчик получает профиль GitHub:

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Get(r, "https://api.github.com/users/taylorotwell")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

При отправке запроса клиент целиком читает тело ответа. Он возвращает ответ с любым кодом состояния, поэтому `404` и `500` сами по себе не считаются ошибками. Ошибка возвращается, только если отправить запрос не удалось или ответ так и не пришёл. Как считать неуспешный код состояния ошибкой, описано в разделе об [обработке ошибок](#error-handling). Для любого другого HTTP-метода используйте `Send(ctx, method, url)`.

Отправлять запросы можно из обработчиков, консольных команд, job в queue и listener. Через контекст доступен клиент приложения, поэтому к каждому запросу применяются ваши [настройки](#configuring-the-client) и [fake из тестов](#testing). Обработчик передаёт `r`, а job, listener и команда передают полученный `ctx`. Если вы запускаете работу в своих горутинах, используйте [`task.Run`](tasks.md#running-work-concurrently) и отправляйте каждый запрос с тем `ctx`, который он передаёт.

<a name="responses"></a>
### Ответы

В полях `*httpclient.Response` хранятся код состояния `Status`, заголовки `Header`, тело `Body` и итоговый `URL`. У ответа также есть методы для проверки и чтения:

| Метод | Что возвращает |
| --- | --- |
| `Successful()` | Относится ли код состояния к 2xx |
| `Redirect()` | Относится ли код состояния к 3xx |
| `Failed()` | Относится ли код состояния к 4xx или 5xx |
| `ClientError()`, `ServerError()` | Относится ли код состояния к 4xx или к 5xx соответственно |
| `Text()` | Тело в виде строки |
| `JSON[T]()` | Декодированное значение или ошибку, если тело не содержит JSON, подходящего для `T` |
| `EnsureSuccessful()` | Ошибку `*StatusError`, если код состояния не относится к 2xx |

Чтобы прочитать тело в формате JSON, декодируйте его в свою структуру. Задайте для её полей теги `json`: Laravel декодирует JSON с помощью `encoding/json/v2`, который требует точного совпадения имён. Если нужны только одно или два поля, можно декодировать тело в `map[string]any`:

```go
type GitHubUser struct {
	Login string `json:"login"`
	Name  string `json:"name"`
}

user, err := res.JSON[GitHubUser]()
if err != nil {
	return web.Fail(err)
}

raw, err := res.JSON[map[string]any]()
if err != nil {
	return web.Fail(err)
}

name := raw["name"]
```

Если вы ожидаете ответ с кодом состояния 2xx и телом в формате JSON, а самостоятельно проверять заголовки и код состояния не нужно, вызовите `GetJSON`, `PostJSON`, `PutJSON`, `PatchJSON` или `DeleteJSON`. Каждый из этих методов возвращает ошибку `*StatusError`, если код состояния не относится к 2xx, а при успехе декодирует тело в указанный тип:

```go
user, err := httpclient.Token(token).
	GetJSON[GitHubUser](r, "https://api.github.com/user")
```

<a name="request-data"></a>
### Данные запроса

Большинство API принимают JSON. Чтобы отправить тело в формате JSON, используйте `JSON`. Ему можно передать любое значение, которое умеет кодировать `encoding/json/v2`:

```go
res, err := httpclient.JSON(map[string]string{"name": "Steve", "role": "Network Administrator"}).
	Post(r, "https://example.com/users")
```

Чтобы добавить параметры строки запроса по одному, вызывайте `QueryParam` в цепочке. Чтобы передать их сразу, передайте в `Query` значение `url.Values`. Каждый вызов дописывает свои параметры после тех, что уже есть в URL:

```go
res, err := httpclient.QueryParam("name", "Taylor").
	QueryParam("page", "2").
	Get(r, "https://example.com/users")
```

Чтобы отправить данные формы вместо JSON, используйте `Form`. Тело запроса любого типа содержимого можно передать как есть через `Body`. Чтобы отправить файл с диска и не читать его целиком в память, используйте `BodyFile`. Он разрешает относительный путь к файлу от базового пути приложения:

```go
res, err := httpclient.Form(url.Values{"name": {"Sara"}, "role": {"Privacy Consultant"}}).
	Post(r, "https://example.com/users")

res, err = httpclient.Body([]byte("Remember the milk."), "text/plain").
	Put(r, "https://example.com/notes/1")

res, err = httpclient.BodyFile("storage/app/backup.zip", "application/zip").
	Put(r, "https://example.com/backups/latest")
```

<a name="attaching-files"></a>
### Прикрепление файлов

Некоторые API принимают файлы, например отчёт для хранения или изображение для обработки. Чтобы загрузить файлы в составе формы multipart, передайте в `Attach` имя поля формы и значение `httpclient.Attachment`. Вместе с файлами клиент отправит и все поля, заданные через `Form`:

```go
res, err := httpclient.Attach("report", httpclient.AttachFile("storage/app/reports/q3.pdf")).
	Form(url.Values{"quarter": {"Q3"}}).
	Post(r, "https://example.com/reports")
```

`httpclient.AttachFile` отправляет файл с диска потоком и разрешает относительный путь от базового пути приложения. Вызов `httpclient.AttachData(data, "avatar.png")` отправляет байты, которые уже есть в памяти, под указанным именем файла. Клиент пытается определить тип содержимого каждого файла по его имени. Чтобы указать другое имя или тип содержимого, используйте `As` и `WithMime`:

```go
httpclient.AttachFile("storage/app/exports/1234.tmp").As("export.csv").WithMime("text/csv")
```

Чтобы переслать файл, который загрузил пользователь, прикрепите результат вызова `Attachment()` для этого файла. При этом сохраняется имя, под которым пользователь загрузил файл, и тип содержимого, определённый по байтам файла. Например, этот обработчик пересылает загруженное фото в сервис хранения:

```go
type PhotoForm struct {
	Photo *web.Upload `json:"photo"`
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[PhotoForm]()
	if err != nil {
		return web.Fail(err)
	}

	_, err := httpclient.EnsureSuccessful().
		Attach("photo", form.Photo.Attachment()).
		Post(r, "https://storage.example.com/photos")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Пересылайте загруженные файлы в самом обработчике. Для этого не подходят ни job в queue, ни `r.Background`: Laravel [удаляет загруженные файлы](requests.md#keeping-uploaded-files) сразу после отправки ответа.

<a name="headers"></a>
### Заголовки

Многим API нужны свои заголовки, например с указанием tenant или с ключом идемпотентности. Чтобы добавить один заголовок, используйте `Header`. Чтобы добавить сразу несколько, используйте `Headers`. Новый заголовок заменяет ранее заданный заголовок с тем же именем:

```go
res, err := httpclient.Headers(map[string]string{"X-Tenant": "acme", "X-Locale": "en"}).
	Header("Idempotency-Key", "user-1234").
	JSON(map[string]string{"name": "Taylor"}).
	Post(r, "https://example.com/users")
```

Чтобы указать ожидаемый тип содержимого ответа, используйте `Accept` или `AcceptJSON` для JSON:

```go
res, err := httpclient.AcceptJSON().Get(r, "https://example.com/users")

res, err = httpclient.Accept("text/csv").Get(r, "https://example.com/reports/monthly")
```

<a name="authentication"></a>
### Аутентификация

Большинство API требуют передавать ключ или token с каждым запросом. Чтобы отправить bearer token в заголовке `Authorization` (`Authorization: Bearer <token>`), используйте `Token`:

```go
res, err := httpclient.Token("your-token").Get(r, "https://api.github.com/user")
```

Если API использует базовую HTTP-аутентификацию, передайте имя пользователя и пароль в `BasicAuth`:

```go
res, err := httpclient.BasicAuth("taylor@laravel.com", "secret").Get(r, "https://example.com/user")
```

Если API ожидает ключ в собственном заголовке, задайте этот заголовок через `Header`:

```go
res, err := httpclient.Header("X-Api-Key", "your-api-key").Get(r, "https://api.example.com/events")
```

Некоторые сервисы помещают секрет прямо в путь URL. Так устроены, например, входящие webhook Discord и Slack. Вызовите `RedactURL`, чтобы в trace, отладочных записях log и сообщениях об ошибках сохранялись только схема и хост URL (например, `https://discord.com`), а путь не записывался:

```go
_, err := httpclient.RedactURL().JSON(message).EnsureSuccessful().Post(r, webhookURL)
```

В приложениях для production не храните ключи и token в исходном коде. В `services.New` прочитайте каждый ключ и каждый token из [своей настройки](configuration.md#your-own-settings) и сохраните в сервисах приложения:

```go
// services/services.go
type Services struct {
	GitHubToken string
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{GitHubToken: env.String("GITHUB_TOKEN", "")}
}
```

Затем обработчик получает token через [`services.From(r)`](handlers.md#handlers-with-dependencies):

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).GitHubToken).Get(r, "https://api.github.com/user")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

<a name="base-urls-and-reusable-clients"></a>
### Базовые URL и повторное использование клиентов

Если вы обращаетесь к одному API из нескольких мест, достаточно настроить клиент один раз. Каждая опция возвращает новый клиент и оставляет исходный без изменений, поэтому настроенный клиент служит шаблоном для всех запросов к этому API. Один клиент можно безопасно использовать в нескольких горутинах. Создайте его один раз в [сервисах приложения](services.md) и задайте базовый URL, token и обработку ошибок:

```go
// services/services.go
type Services struct {
	GitHub *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		GitHub: httpclient.BaseURL("https://api.github.com").
			Token(env.String("GITHUB_TOKEN", "")).
			AcceptJSON().
			EnsureSuccessful(),
	}
}
```

Создавайте шаблон с помощью функции пакета `httpclient`, например `BaseURL`, как в этом примере. Для этой цели не используйте `httpclient.New`. Тогда запросы из шаблона пойдут через клиент приложения, доступный в переданном контексте. В [тестах](#testing) для этих запросов по-прежнему можно будет использовать fake.

В обработчике отправляйте запросы через шаблон с относительными URL. Клиент разрешит их относительно базового URL:

```go
func Dashboard(r *web.Request) *web.Response {
	github := services.From(r).GitHub

	user, err := github.Get(r, "/user")
	if err != nil {
		return web.Fail(err)
	}

	repos, err := github.Query(url.Values{"per_page": {"100"}}).Get(r, "/user/repos")
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

<a name="url-parameters"></a>
### Параметры URL

Не подставляйте пользовательские данные в URL через `fmt.Sprintf`: значение вроде `../admin` изменит путь запроса. Оставьте в URL места для подстановки вида `{name}`. Передайте в `URLParameters` их имена, указав после каждого имени его значение. Клиент закодирует каждое значение как один сегмент пути:

```go
res, err := httpclient.URLParameters("owner", "laravel", "repo", "framework").
	Get(r, "https://api.github.com/repos/{owner}/{repo}")
```

Чтобы подставить значение без кодирования, например базовый URL целиком, используйте `{+name}`. Например, шаблон `{+api}/users` с параметрами `"api", "https://api.example.com/v2"` даст запрос к `https://api.example.com/v2/users`.

<a name="timeouts"></a>
### Тайм-ауты

Медленный сервис не должен заставлять пользователей ждать бесконечно. По умолчанию запрос ждёт до 30 секунд, пока не поступит весь ответ, и до 10 секунд, пока не установится соединение. Чтобы изменить лимит для одного запроса, используйте `Timeout`:

```go
res, err := httpclient.Timeout(3*time.Second).Get(r, "https://example.com")
```

Если время ожидания истекло, запрос возвращает ошибку `*httpclient.ConnectionError`, у которой метод `Timeout()` возвращает `true`. Чтобы изменить время ожидания соединения, используйте `ConnectTimeout`. Запрос также прекращается, когда завершается его контекст, например если посетитель покидает страницу. Чтобы изменить значения по умолчанию для всех запросов, [настройте клиент](#configuring-the-client).

<a name="retries"></a>
### Повторы

Иногда сервис ненадолго даёт сбой, например при deploy или под высокой нагрузкой, и уже через секунду тот же запрос проходит. Чтобы повторить запрос, если не удалось установить соединение или код состояния оказался за пределами 2xx, используйте `Retry`. Укажите в `Retry` число попыток и задержку между ними. Если указать несколько задержек, клиент применит их по порядку, а затем будет использовать последнюю:

```go
res, err := httpclient.JSON(map[string]string{"event": "order.shipped"}).
	Retry(3, 100*time.Millisecond).
	Post(r, "https://example.com/webhooks")

res, err = httpclient.Retry(
	5,
	100*time.Millisecond,
	200*time.Millisecond,
	400*time.Millisecond,
	800*time.Millisecond,
).Get(r, "https://example.com")
```

Если все попытки завершились неудачей, запрос возвращает ошибку последней попытки.

Сервис, который ограничивает частоту запросов или перегружен, часто сообщает, когда можно отправить запрос снова. Если в ответе с кодом `429` или `503` есть заголовок `Retry-After` со значением в секундах или в виде даты, клиент выдержит перед следующей попыткой как минимум указанную задержку, если она укладывается в [тайм-аут](#timeouts) запроса или в `TotalTimeout`. Иначе клиент прекращает повторы и возвращает ошибку, связанную с этим ответом. Вы можете обработать ошибку или повторить запрос позже.

У каждой попытки свой [тайм-аут](#timeouts), поэтому из-за нескольких повторов страница может загружаться гораздо дольше, чем хотелось бы. Чтобы ограничить суммарное время всех попыток и ожидания между ними, используйте `TotalTimeout`:

```go
res, err := httpclient.Timeout(2*time.Second).
	Retry(5, 200*time.Millisecond, 400*time.Millisecond, 800*time.Millisecond).
	TotalTimeout(5*time.Second).
	Get(r, "https://api.github.com/users/taylorotwell")
```

При `TotalTimeout` в 5 секунд клиент выждет 3 секунды, указанные в `Retry-After`, если от общего лимита осталось 3 секунды, хотя на каждую попытку отводится не более 2 секунд. Если `Retry-After` требует ждать 24 часа, клиент сразу вернёт ошибку.

Чтобы повторять запрос только при определённых сбоях, используйте `RetryWhen`. Переданная в него функция получает ошибку и номер неудачной попытки. Попытки нумеруются с единицы. Например, этот запрос повторяется, только если не удалось установить соединение:

```go
res, err := httpclient.Retry(3, 100*time.Millisecond).
	RetryWhen(func(err error, attempt int) bool {
		_, unreachable := errors.AsType[*httpclient.ConnectionError](err)

		return unreachable
	}).
	Get(r, "https://example.com")
```

> [!WARNING]
> При повторе отправляется тот же запрос. Повторяйте только те запросы, которые безопасно отправлять несколько раз, например запрос на чтение или платёж с ключом идемпотентности.

<a name="error-handling"></a>
### Обработка ошибок

Ответ с кодом состояния 4xx или 5xx сам по себе не считается ошибкой. Но обычно для продолжения работы нужен успешный ответ. Чтобы считать неуспешный код состояния ошибкой, вызовите у клиента `EnsureSuccessful`. Тогда при отправке запроса вы получите ошибку `*httpclient.StatusError` для любого кода состояния за пределами 2xx:

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")
```

Можно также вызвать `res.EnsureSuccessful()` для ответа, который вы уже проверили. Клиент возвращает такие ошибки:

| Ошибка | Когда возникает |
| --- | --- |
| `*httpclient.ConnectionError` | Ответ не пришёл: хост недоступен, произошёл сбой TLS или истёк тайм-аут запроса |
| `*httpclient.StatusError` | При использовании `EnsureSuccessful` или `Retry` код состояния оказался за пределами 2xx. Поле `Response` ошибки содержит ответ |
| `*httpclient.DecodeError` | Метод `JSON` не смог декодировать тело в переданное ему значение |
| Любая другая ошибка | Не удалось отправить запрос, например из-за недопустимого URL или заголовка |

Чтобы отдельно обработать тайм-аут, отсутствие пользователя или другой конкретный сбой, сопоставьте ошибку с нужным типом через `errors.As`:

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")

var failed *httpclient.ConnectionError
var status *httpclient.StatusError
switch {
case errors.As(err, &failed) && failed.Timeout():
	// ...
case errors.As(err, &status) && status.Response.Status == http.StatusNotFound:
	// ...
case err != nil:
	return web.Fail(err)
}
```

Когда обработчик возвращает `web.Fail(err)`, Laravel [сообщает об ошибке](errors.md) и отвечает кодом `500`. В сообщении об ошибке указаны URL и начало тела ответа:

```text
httpclient: the request to https://api.example.com/users returned 404 Not Found: {"message":"Not found"}
```

<a name="concurrent-requests"></a>
## Одновременные запросы

Иногда нужно получить несколько независимых ответов, например сведения о репозитории и его последнем релизе. Если отправлять запросы один за другим, пользователь будет ждать каждый по очереди. Передайте в [`task.Run`](tasks.md#running-work-concurrently) по функции на запрос. Он запустит функции одновременно и дождётся завершения всех. Каждая функция отправляет свой запрос с полученным `ctx`:

```go
package releases

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	var repo, release *httpclient.Response
	err := task.Run(r,
		func(ctx context.Context) (err error) {
			repo, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework")
			return err
		},
		func(ctx context.Context) (err error) {
			release, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework/releases/latest")
			return err
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

Если один запрос завершается ошибкой, `task.Run` отменяет контекст другой функции. Запрос, который ещё ждёт ответа, прекращается досрочно, а `task.Run` возвращает ошибку запроса, который завершился неудачей.

Когда запросов много, можно ограничить число одновременных запросов, чтобы не перегружать API. [`task.Map`](tasks.md#limiting-how-many-run-at-once) вызывает функцию для каждого элемента. Одновременно выполняется не больше функций, чем вы указали, а результаты возвращаются в порядке исходных элементов:

```go
orgs := []string{"laravel", "golang", "kubernetes"}
responses, err := task.Map(
	r,
	orgs,
	5,
	func(ctx context.Context, org string) (*httpclient.Response, error) {
		return httpclient.URLParameters("org", org).Get(ctx, "https://api.github.com/orgs/{org}")
	},
)
if err != nil {
	return web.Fail(err)
}
```

<a name="streaming-responses"></a>
## Потоковые ответы

При отправке запроса клиент целиком читает тело ответа в память. Если нужно скачать большой файл или API отвечает по частям, как ИИ-модель, которая выдаёт ответ потоком, используйте `Stream`. В `Stream` передайте HTTP-метод и URL. Он вернёт стандартный `*http.Response`, как только поступят заголовки, и вы сможете читать тело по мере поступления данных. Закончив чтение, закройте тело ответа.

Например, этот обработчик записывает большую выгрузку на [диск `local`](filesystem.md#streaming-large-files), не загружая её целиком в память:

```go
res, err := httpclient.EnsureSuccessful().
	Stream(r, http.MethodGet, "https://example.com/exports/orders.csv")
if err != nil {
	return web.Fail(err)
}
defer res.Body.Close()

if err := storage.Use("local").WriteStream(r, "exports/orders.csv", res.Body); err != nil {
	return web.Fail(err)
}
```

При потоковом чтении [тайм-аут](#timeouts) ограничивает время ожидания очередной порции данных, а не время чтения всего тела. Поэтому поток может длиться сколько угодно, пока по нему продолжают поступать данные. Если поток перестанет передавать данные, следующая операция чтения завершится ошибкой `*httpclient.ConnectionError`.

<a name="server-sent-events"></a>
### События от сервера

Многие API моделей ИИ и сервисов реального времени передают ответы потоком в виде [событий от сервера](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events). Так на странице чата каждое слово может появляться по мере того, как его пишет модель. `httpclient.Events` читает события из тела ответа и выдаёт каждое событие, как только прочитает его целиком. Данные события хранятся в `Data`, а метод `JSON` их декодирует.

Например, этот обработчик просит OpenAI написать хайку и передаёт в браузер каждую часть ответа через собственный [поток событий](responses.md#event-streams). Обработчик возвращает управление до отправки событий, поэтому тело ответа OpenAI закрывает функция, переданная в `web.StreamEvents`, когда ответ получен целиком:

```go
package chat

import (
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

type completionChunk struct {
	Choices []struct {
		Delta struct {
			Content string `json:"content"`
		} `json:"delta"`
	} `json:"choices"`
}

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).OpenAIKey).
		JSON(map[string]any{
			"model":    "gpt-6.2-sol",
			"stream":   true,
			"messages": []map[string]string{{"role": "user", "content": "Write a haiku about Go."}},
		}).
		EnsureSuccessful().
		Stream(r, http.MethodPost, "https://api.openai.com/v1/chat/completions")
	if err != nil {
		return web.Fail(err)
	}

	return web.StreamEvents(func(send func(web.Event) error) error {
		defer res.Body.Close()

		for event, err := range httpclient.Events(res.Body) {
			if err != nil {
				return err
			}
			if event.Data == "[DONE]" {
				return nil
			}

			chunk, err := event.JSON[completionChunk]()
			if err != nil || len(chunk.Choices) == 0 {
				continue
			}

			if err := send(web.Event{Data: chunk.Choices[0].Delta.Content}); err != nil {
				return err
			}
		}

		return nil
	})
}
```

<a name="configuring-the-client"></a>
## Настройка клиента

Все запросы проходят через клиент приложения, даже если вы отправляете их через шаблон в сервисах приложения или вызываете `httpclient.Get` напрямую. Благодаря общему клиенту запросы используют одни и те же соединения, тайм-ауты по умолчанию и hook. Для большинства приложений подходят значения по умолчанию:

| Настройка | Значение по умолчанию |
| --- | --- |
| Тайм-аут | 30 секунд |
| Тайм-аут соединения | 10 секунд |
| Перенаправления | До 10 |
| `User-Agent` | `Laravel-Go/` и версия фреймворка |

Чтобы изменить эти настройки для всех запросов, задайте `HTTP` в `laravel.Options` в файле `bootstrap/app.go`. Ваша функция получит клиент Laravel и вернёт клиент, которым будет пользоваться приложение:

```go
HTTP: func(client *httpclient.Client) *httpclient.Client {
	return client.
		Timeout(10 * time.Second).
		ConnectTimeout(5 * time.Second).
		UserAgent("Acme/1.0").
		BeforeSending(func(req *http.Request) error {
			req.Header.Set("X-Tenant", "acme")

			return nil
		}).
		AfterResponse(func(res *httpclient.Response) {
			slog.Debug("API response", "status", res.Status)
		})
},
```

Создавайте клиент, который возвращает функция, на основе полученного клиента. Если создать его через `httpclient.New`, для его запросов в тестах не сработает fake.

Hook позволяют проверить или изменить любой запрос или ответ, который проходит через клиент. Перед каждой попыткой отправки hook `BeforeSending` выполняются в порядке добавления. Если один из них возвращает ошибку, запрос завершается с этой ошибкой. В hook `AfterResponse` поступают все полученные ответы, в том числе ответы на повторные попытки и ответы от fake в тестах. Если hook подписывает тело запроса, читайте его через `req.GetBody`, чтобы оно осталось доступно для отправки.

Если hook `BeforeSending` должен действовать только для одного API, например чтобы добавлять учётные данные, проверяйте URL запроса перед его изменением:

```go
client.BeforeSending(func(req *http.Request) error {
	if req.URL.Host == "api.example.com" {
		req.Header.Set("Authorization", "Bearer secret")
	}

	return nil
})
```

<a name="transport-options"></a>
### Опции транспорта

Если API требует особых настроек соединения, например прокси, частного центра сертификации или клиентского сертификата, передайте в `Transport` свой `*http.Transport` с этими настройками. В `Transport` также можно передать любой `http.RoundTripper`, который оборачивает другой транспорт, например чтобы собирать метрики. Чтобы настроить переход по перенаправлениям, передайте в `CheckRedirect` функцию, устроенную так же, как функция в поле `CheckRedirect` у `http.Client`. Чтобы не переходить ни по одному перенаправлению, верните `http.ErrUseLastResponse`:

```go
transport := http.DefaultTransport.(*http.Transport).Clone()
transport.TLSClientConfig = &tls.Config{RootCAs: pool}

api := httpclient.Transport(transport).CheckRedirect(func(*http.Request, []*http.Request) error {
	return http.ErrUseLastResponse
})
```

Клиент с собственным транспортом использует свои соединения отдельно от остального приложения.

<a name="dedicated-clients"></a>
### Отдельные клиенты

Иногда одной интеграции нужен свой `User-Agent`, более долгий тайм-аут, частные сертификаты или правило перенаправлений, которое не должно действовать для всех запросов. В таком случае создайте отдельный клиент с помощью функции из пакета `httpclient` и отправляйте через него запросы этой интеграции.

Клиент с собственным транспортом использует свои соединения, поэтому не создавайте такой клиент в каждом обработчике. Создайте его один раз в [сервисах приложения](services.md) и обращайтесь к нему там, где он нужен:

```go
// services/services.go
type Services struct {
	Reports *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Reports: httpclient.BaseURL("https://reports.example.com").
			Timeout(60 * time.Second).
			UserAgent("Acme Reports/1.0").
			EnsureSuccessful(),
	}
}
```

```go
func Monthly(r *web.Request) *web.Response {
	res, err := services.From(r).Reports.Get(r, "/monthly")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

Fake в [тестах](#testing) работает и для запросов через отдельный клиент.

<a name="logging"></a>
## Logging

Для каждого запроса в log появляется запись уровня `debug`. В ней указаны метод, URL, код состояния и `duration_ms` или ошибка, с которой завершился запрос. Чтобы увидеть эти записи, задайте `LOG_LEVEL=debug`. В записях log и сообщениях об ошибках из URL исключаются учётные данные и строка запроса, в которой часто передают ключи API.

При [экспорте trace](tracing.md#traces-across-services) каждый запрос вместе с повторами образует один span. При каждой попытке отправляется заголовок W3C `traceparent`, чтобы вызываемый сервис мог присоединиться к тому же trace.

<a name="testing"></a>
## Тестирование

<a name="faking-responses"></a>
### Ответы через fake

Тесты не должны ждать ответа другого сервиса или списывать деньги с настоящей карты. `httpclienttest.New` добавляет fake в приложение, которое использует тест. Fake отвечает на запросы приложения без обращения к сети и записывает каждый запрос для последующих assertion. По умолчанию на каждый запрос приходит пустой ответ с кодом `200`:

```go
package feature_test

import (
	"testing"

	"go.laravel.com/httpclienttest"

	"app/tests"
)

func TestShowsAGitHubProfile(t *testing.T) {
	client := tests.New(t)
	github := httpclienttest.New(client)

	client.Get("/profile").AssertOK()

	github.AssertSentCount(1)
}
```

Приложение каждого теста получает свой fake, поэтому параллельные тесты используют разные fake. На приложение можно установить только один fake. Повторный вызов `httpclienttest.New` для того же тестового клиента завершает тест ошибкой, поэтому задайте в одном fake шаблон для каждого API, к которому обращается тест. Fake отвечает и на запросы, которые сам тест отправляет с `client.Context()`, например вызвав метод `Handle` у job.

Чтобы задать ответы через fake для конкретных URL, передайте шаблоны URL в `Respond`. Шаблон может совпасть с любой частью URL, а `*` совпадает с чем угодно. На каждый запрос возвращается ответ для первого подходящего шаблона. Методы `httpclienttest.Status`, `Text` и `JSON` создают ответ, а `WithStatus`, `WithHeader` и `WithBody` изменяют его:

```go
github := httpclienttest.New(client).
	Respond("api.github.com/users/*", httpclienttest.JSON(map[string]string{
		"login": "taylorotwell",
		"name":  "Taylor Otwell",
	})).
	Respond("api.stripe.com/*", httpclienttest.JSON(map[string]string{
		"error": "card_declined",
	}).WithStatus(402)).
	Respond("example.com/health", httpclienttest.Status(503)).
	Respond("*", httpclienttest.Text("Hello World"))
```

Чтобы проверить, что произойдёт, если хост недоступен, используйте `httpclienttest.FailedConnection()`. Запросы, подходящие под заданный для него шаблон, завершатся ошибкой `*httpclient.ConnectionError`:

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.FailedConnection())
```

Для запросов через fake действуют те же hook и правила повтора, что и для обычных запросов. Задержки между повторными попытками при этом нет.

> [!NOTE]
> Fake отвечает на запросы, отправленные через HTTP-клиент Laravel. Библиотеки, которые сами отправляют запросы, например SDK со своим `http.Client`, он не перехватывает. Как направить запросы такой библиотеки на сервер, который запускает ваш тест, описано в разделе [о замене зависимостей](testing.md#replacing-dependencies) руководства по тестированию.

<a name="response-sequences"></a>
### Последовательности ответов

При тестировании повторов может понадобиться, чтобы запрос к одному URL несколько раз завершился ошибкой, а затем прошёл успешно. `httpclienttest.NewSequence` возвращает для каждого запроса следующий ответ из последовательности:

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.NewSequence(
	httpclienttest.FailedConnection(),
	httpclienttest.Status(503),
	httpclienttest.JSON(map[string]string{"login": "taylorotwell"}),
))
```

Когда ответы в последовательности заканчиваются, запросы, подходящие под её шаблон, завершаются ошибкой `httpclient.ErrNotFaked`. Чтобы продолжать отвечать, передайте в `WhenEmpty` ответ для всех последующих запросов. В `WhenEmpty` можно передать любой вариант ответа, в том числе готовый ответ, `FailedConnection()` или [`AnswerFunc`](#fake-callbacks):

```go
httpclienttest.NewSequence(httpclienttest.Text("Hello World")).
	WhenEmpty(httpclienttest.JSON(map[string]string{"error": "not_found"}).WithStatus(404))
```

<a name="fake-callbacks"></a>
### Callback для fake

Иногда ответ зависит от запроса. Например, код состояния может зависеть от переданного в запросе token. Используйте `httpclienttest.AnswerFunc`: переданная функция получает запрос и может вернуть любой вариант ответа:

```go
api := httpclienttest.New(client).Respond(
	"api.example.com/*",
	httpclienttest.AnswerFunc(func(req *httpclienttest.Request) httpclienttest.Answer {
		if req.HasHeader("Authorization", "Bearer secret") {
			return httpclienttest.Status(200)
		}

		return httpclienttest.Status(401)
	}),
)
```

Функция может проверить любую часть запроса. Ей доступны те же [поля и методы `Request`](#inspecting-requests), что и в assertion.

<a name="faking-streamed-responses"></a>
### Потоковые ответы через fake

Fake отвечает на запросы через `Stream` так же, как на остальные запросы. Чтобы сымитировать поток событий от сервера, передайте тело ответа в формате потока событий. Например, этот тест задаёт через fake ответ OpenAI для [обработчика чата](#server-sent-events). Обработчик отправляет каждую часть ответа в браузер отдельным событием, поэтому тест ищет строку `data:` каждого события:

```go
func TestChatRepliesStream(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).Respond("api.openai.com/*", httpclienttest.Text(
		"data: {\"choices\":[{\"delta\":{\"content\":\"Hel\"}}]}\n\n"+
			"data: {\"choices\":[{\"delta\":{\"content\":\"lo!\"}}]}\n\n"+
			"data: [DONE]\n\n",
	).WithHeader("Content-Type", "text/event-stream"))

	client.Get("/chat").AssertOK().AssertSee("data: Hel").AssertSee("data: lo!")
}
```

<a name="inspecting-requests"></a>
### Проверка запросов

Fake записывает каждый запрос приложения, включая каждую повторную попытку. Метод `AssertSent` принимает функцию, которая получает каждый запрос. Проверка проходит, если хотя бы для одного запроса функция возвращает `true`:

```go
github.AssertSent(func(req *httpclienttest.Request) bool {
	return req.Method == http.MethodPost &&
		req.URL == "https://example.com/users" &&
		req.HasHeader("X-Tenant", "acme") &&
		req.Data()["name"] == "Taylor"
})

github.AssertNotSent(func(req *httpclienttest.Request) bool {
	return strings.Contains(req.URL, "/posts")
})
github.AssertSentCount(5)
github.AssertNothingSent()
```

В `*httpclienttest.Request` содержится весь запрос. Этот тип доступен и в функциях для `AssertSent`, и в [callback для fake](#fake-callbacks):

| Поле или метод | Описание |
| --- | --- |
| `Method` | HTTP-метод, например `GET` |
| `URL` | Полный URL, включая базовый URL и строку запроса |
| `Header` | Все заголовки в виде `http.Header` |
| `HasHeader(name, value)` | Отправлен ли заголовок именно с этим значением |
| `Body` | Необработанное тело в виде `[]byte` |
| `Data()` | Тело запроса, содержащее объект JSON, или поля формы в виде `map[string]any` |
| `JSON[T]()` | Декодирует тело в формате JSON в указанный вами тип |
| `Files` | Файлы, прикреплённые к форме multipart |
| `HasFile(field, name)` | Прикреплён ли файл с таким именем в указанном поле формы |

Например, так можно проверить файл, загруженный через форму multipart, с помощью `HasFile`:

```go
github.AssertSent(func(req *httpclienttest.Request) bool { return req.HasFile("report", "q3.pdf") })
```

Для других проверок можно получить все запросы через `Sent()`. Метод `Recorded()` возвращает каждый запрос вместе с ответом от fake. Если ответа на запрос не было, указатель на ответ нулевой:

```go
recorded := github.Recorded()
if recorded[0].Response.Status != 500 {
	t.Errorf("the first request got %d", recorded[0].Response.Status)
}
```

<a name="stray-requests"></a>
### Запросы без подходящего шаблона

Если запрос не подходит ни под один шаблон, он получает пустой ответ с кодом `200`. Чтобы убедиться, что для всех ожидаемых запросов настроен fake, вызовите `PreventStrayRequests`. Тогда запрос без подходящего шаблона завершится ошибкой `httpclient.ErrNotFaked`, в которой будут указаны метод и URL запроса:

```go
github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	PreventStrayRequests()
```

Чтобы некоторые запросы всё же уходили в сеть, например к серверу, который запускает тест, разрешите их шаблоны URL через `AllowStrayRequests`. Так же можно проверить, что произойдёт, если поток перестанет передавать данные или прервётся раньше времени:

```go
server := httptest.NewServer(handler)
t.Cleanup(server.Close)

github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	AllowStrayRequests(server.URL + "/*")
```
