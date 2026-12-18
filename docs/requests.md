# Запросы

- [Введение](#introduction)
- [Доступ к запросу](#accessing-the-request)
- [Путь, хост и метод запроса](#request-path-host-and-method)
- [Заголовки запроса](#request-headers)
- [Согласование содержимого](#content-negotiation)
- [Cookie](#cookies)
- [Входные данные](#input)
    - [Чтение входных данных](#retrieving-input)
    - [Данные из строки запроса](#query-string-input)
    - [Исходное тело запроса и JSON](#the-raw-body-and-json)
    - [Ранее введённые данные](#old-input)
- [Файлы](#files)
    - [Получение загруженных файлов](#retrieving-uploaded-files)
    - [Имена, типы и расширения файлов](#file-names-types-and-extensions)
    - [Сохранение загруженных файлов](#keeping-uploaded-files)
- [Типизация и валидация входных данных](#typed-validated-input)
- [Входные данные в middleware](#input-in-middleware)
    - [Преобразование входных данных](#transforming-input)

<a name="introduction"></a>
## Введение

В Laravel тип `web.Request` позволяет работать с HTTP-запросом, который приложение обрабатывает в данный момент. Через него можно прочитать URL запроса, заголовки, cookie, а также данные и файлы, которые отправил клиент. Например, обработчик формы регистрации может прочитать имя и адрес электронной почты, введённые пользователем, а endpoint API — прочитать JSON, отправленный клиентом.

Для большинства форм и endpoint API читать поля по одному не нужно. Опишите ожидаемые входные данные структурой, и Laravel заполнит её и провалидирует данные.

<a name="accessing-the-request"></a>
## Доступ к запросу

Каждый [обработчик](handlers.md) и каждый [middleware](middleware.md) получают текущий запрос первым аргументом. Заголовки, cookie, параметры маршрута и входные данные можно прочитать из `r`.

```go
package users

import (
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id := r.PathValue("user")
	agent := r.Header.Get("User-Agent")

	// ...
	return web.Text(id + " (" + agent + ")")
}
```

Laravel читает тело запроса до запуска обработчика, поэтому данные JSON и формы уже готовы к использованию. В `web.Request` встроен стандартный тип Go `*http.Request`, поэтому привычные по `net/http` поля и методы сохраняют свои имена, в том числе `r.Method`, `r.URL`, `r.Header` и `r.PathValue`. Если библиотека принимает стандартный запрос, передайте ей `r.Request`.

Запрос также реализует интерфейс `context.Context`. Передавайте сам `r`, когда выполняете запрос к базе данных, обращаетесь к cache или вызываете свою функцию, которая принимает `ctx`.

<a name="request-path-host-and-method"></a>
## Путь, хост и метод запроса

Обработчикам часто нужно знать, куда отправили запрос. Например, по пути запроса можно выделить текущую страницу в меню навигации, а из его полного URL — построить ссылку. Путь и метод доступны в полях стандартного запроса. Для чтения URL и хоста есть несколько методов.

```go
import "net/http"

r.URL.Path     // "/users/1"
r.FullURL()    // "https://example.com/users/1?tab=posts"
r.Root()       // "https://example.com"
r.Host         // "example.com", with the port when the URL has one
r.Hostname()   // "example.com", without the port
r.IsSecure()   // Whether it was made over HTTPS
r.IP()         // The client's IP address, such as "203.0.113.5"
r.IPNetwork()  // The IPv4 address or IPv6 network, such as "2001:db8::/64"

if r.Method == http.MethodPost {
	// ...
}
```

Чтобы проверить, совпадает ли путь с шаблоном, используйте `r.Is`. Символ `*` соответствует любой части пути, поэтому шаблону `admin/*` соответствуют и `/admin/users`, и `/admin/users/1`. Если передать несколько шаблонов, `r.Is` вернёт `true`, когда путь совпадёт хотя бы с одним из них.

```go
if r.Is("admin/*") {
	// ...
}
```

Если приложение работает за балансировщиком нагрузки, `r.IP`, `r.Host` и `r.IsSecure` относятся к запросу, который балансировщик отправил приложению. Если [указать балансировщик как доверенный прокси](middleware.md#trusting-proxies), они будут относиться к исходному запросу клиента.

Иногда нужна ссылка на текущую страницу с другой строкой запроса, например для сортировки списка или перехода между страницами. Чтобы добавить или заменить параметры строки запроса, используйте `r.FullURLWithQuery`, а чтобы удалить их — `r.FullURLWithoutQuery`. Ниже показано, как эти методы работают на странице `https://example.com/users?page=2`.

```go
import "net/url"

r.FullURLWithQuery(url.Values{"sort": {"name"}}) // "https://example.com/users?page=2&sort=name"
r.FullURLWithoutQuery("page")                    // "https://example.com/users"
```

Чтобы прочитать параметр маршрута, например `{user}` в `/users/{user}`, используйте `r.PathValue` или `r.PathInt`. В руководстве по маршрутизации описаны [параметры маршрута](routing.md#route-parameters) и [доступ к текущему маршруту](routing.md#accessing-the-current-route). Там же показано, как с помощью `r.RouteIs` проверить, какой маршрут соответствует запросу.

<a name="request-headers"></a>
## Заголовки запроса

Чтобы прочитать заголовок, который прислал клиент, например `User-Agent` браузера, используйте стандартный метод `r.Header.Get`. Он возвращает `""`, если клиент не прислал заголовок. Если ваш API использует token для аутентификации клиентов, `r.BearerToken` читает его из заголовка `Authorization: Bearer`. Когда такого заголовка нет, метод тоже возвращает `""`.

```go
agent := r.Header.Get("User-Agent")

token := r.BearerToken()
```

Иногда нужны все заголовки клиента. Например, при настройке интеграции с поставщиком webhook можно записать присланные им заголовки в log. Поле `r.Header` имеет стандартный тип `http.Header`. Это map, в которой каждому имени заголовка соответствуют его значения, поэтому заголовки можно перебрать в цикле.

```go
import "log/slog"

for name, values := range r.Header {
	slog.InfoContext(r, "Webhook header.", "header", name, "values", values)
}
```

Клиент может прислать несколько значений для заголовка с одним именем, например несколько раз отправить `Accept`. Метод `r.Header.Get` возвращает только первое значение. Чтобы прочитать все значения, используйте `r.Header.Values`.

```go
for _, value := range r.Header.Values("Accept") {
	// ...
}
```

<a name="content-negotiation"></a>
## Согласование содержимого

Иногда один URL обслуживает разных клиентов. Например, браузеру нужна HTML-страница, а скрипту — JSON. Клиент перечисляет типы ответов, которые может обработать, в заголовке `Accept`. В запросе есть несколько методов для чтения этого списка.

Чтобы узнать, принимает ли клиент нужный тип, используйте `r.Accepts`. Например, перед тем как предложить экспорт отчёта в CSV, можно проверить, способен ли клиент получить CSV.

```go
if r.Accepts("text/csv") {
	// Offer the CSV export...
}
```

Чтобы ответить в формате, который предпочитает клиент, передайте в `r.Prefers` типы, которые вы поддерживаете. Метод учитывает порядок типов и их веса в заголовке `Accept` клиента и возвращает `""`, если клиент не принимает ни один из этих типов. Если заголовка `Accept` нет, выбирается первый тип, который вы передали. Обработчик в примере отдаёт страницу документации в Markdown ИИ-агентам, которые запрашивают этот формат, а браузерам отдаёт HTML.

```go
package docs

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	markdown := "# Installation\n\nRun `laravel new example-app`."

	if r.Prefers("text/html", "text/markdown") == "text/markdown" {
		return web.Text(markdown).WithHeader("Content-Type", "text/markdown")
	}

	return web.View("docs.page", map[string]any{"markdown": markdown})
}
```

Если нужно лишь понять, следует ли ответить в JSON, используйте `r.ExpectsJSON`. Он возвращает `true` для любого запроса к маршруту из `routes/api.go`, даже если API-клиент вроде `curl` не отправил заголовок `Accept`. Метод также вернёт это значение для любого запроса, в заголовке `Accept` которого предпочтение отдано JSON. Laravel выполняет ту же проверку, когда решает, вернуть ли ошибку в JSON, поэтому используйте `ExpectsJSON` для обработчика, который регистрируете и в `routes/web.go`, и в `routes/api.go`. Обработчик ниже возвращает публикации API-клиентам в JSON, а остальным — в виде страницы.

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	if r.ExpectsJSON() {
		return web.JSON(posts)
	}

	return web.View("posts.index", posts)
}
```

Браузеры и некоторые библиотеки фронтенда, в том числе Inertia, могут загрузить страницу ещё до того, как пользователь нажмёт на ссылку. Тогда по нажатию страница откроется сразу. Такие запросы содержат заголовок `Sec-Purpose: prefetch` или `Purpose: prefetch`, и `r.IsPrefetch` возвращает для них `true`. Пользователь может так и не увидеть предварительно загруженную страницу, поэтому пропускайте побочные эффекты, например подсчёт просмотра.

```go
if !r.IsPrefetch() {
	// Count the page view...
}
```

<a name="cookies"></a>
## Cookie

Чтобы прочитать значение cookie, например выбранную пользователем цветовую тему, используйте `r.CookieValue`. Если браузер не прислал cookie, метод возвращает `""`. Чтобы задать значение по умолчанию, используйте этот метод вместе с `cmp.Or`.

```go
theme := cmp.Or(r.CookieValue("theme"), "light")
```

Чтобы получить сам объект `*http.Cookie` или отличить пустое cookie от отсутствующего, используйте `r.Cookie`. Если браузер не прислал cookie, метод возвращает `http.ErrNoCookie`.

```go
if c, err := r.Cookie("theme"); err == nil {
	// ...
}
```

На маршрутах в группе middleware `web` Laravel шифрует cookie, поэтому `r.CookieValue` и `c.Value` содержат расшифрованное значение. Если браузер изменил значение cookie, `r.CookieValue` вернёт `""`, а `r.Cookie` — `http.ErrNoCookie`, как если бы браузер не присылал cookie. О том, как задавать и удалять cookie, читайте в разделе [об отправке cookie](cookies.md#sending-cookies) руководства по cookie.

<a name="input"></a>
## Входные данные

<a name="retrieving-input"></a>
### Чтение входных данных

Входные данные из тела запроса поступают в виде JSON-объекта, формы в URL-кодировке или тела в формате `multipart/form-data`. Для чтения тела опишите ожидаемые поля в структуре с тегами `json`. Так обработчик получит только те поля, которые запросил, а параметры строки запроса не попадут в данные формы или JSON. Если для полей нужны правила валидации, например ограничение длины, используйте [`r.Validate`](#typed-validated-input). Если правила не нужны, декодируйте тело напрямую с помощью `r.Bind`.

```go
package users

import "go.laravel.com/web"

type newUser struct {
	Name      string   `json:"name"`
	Email     string   `json:"email"`
	Roles     []string `json:"roles"`
	Subscribe bool     `json:"subscribe"`
}

func Store(r *web.Request) *web.Response {
	input, err := r.Bind[newUser]()
	if err != nil {
		return web.Fail(err)
	}

	// Store the user...

	return web.RedirectRoute("users.index")
}
```

`r.Bind` преобразует текстовые значения формы к типам соответствующих полей. Например, из `age=42` метод прочитает число в поле типа `int`, а значение `on` отмеченного флажка запишет в поле типа `bool` как `true`. Вложенные поля формы заполняют вложенные структуры и slice. Так, `address[city]` заполняет поле `City` структуры `Address`, а `items[0][sku]` — поле `SKU` первого элемента в slice `Items`. Если поле не передано в запросе, соответствующее поле структуры сохраняет нулевое значение. Чтобы заполнить структуру, в которой уже есть данные, вызовите `r.BindInto(&input)`.

Если значение не подходит типу поля, как в случае `age=abc`, `r.Bind` возвращает [ошибку во входных данных](errors.md#invalid-input). В ней перечислены все поля с ошибками и для каждого приведено сообщение, например «Значение поля age должно быть целым числом». Передайте ошибку в `web.Fail` без изменений. Laravel ответит так же, как при ошибке валидации. Браузер будет перенаправлен обратно к форме, а остальные клиенты получат ответ с кодом `422`. Чтобы изменить сообщение или дать полю более понятное имя, используйте [`r.Validate`](#typed-validated-input).

Middleware Laravel по умолчанию обрезают пробельные символы по краям всех входных строк, кроме паролей, и преобразуют пустые строки в `nil`. Если пользователь оставил поле пустым, оно считается отсутствующим. Это относится и к строке запроса, и к его телу. Как отключить одно из преобразований или исключить отдельное поле, описано в разделе [о настройках по умолчанию](middleware.md#customizing-the-defaults) руководства по middleware.

<a name="query-string-input"></a>
### Данные из строки запроса

Страница поиска или списка обычно читает фильтры из строки запроса, например `/products?status=archived&max_price=50`. Опишите параметры в структуре с тегами `json` и вызовите `r.Query` или `r.QueryInto`. Эти методы читают только строку запроса, игнорируя тело, если оно есть, и преобразуют текст в значения нужных типов, например в даты, числа и slice.

```go
package products

import (
	"fmt"

	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type ProductFilters struct {
	Q        string     `json:"q"`
	Page     int        `json:"page"`
	Status   string     `json:"status"`
	MaxPrice *float64   `json:"max_price"`
	Since    *date.Date `json:"since"`
}

func (f *ProductFilters) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Page, rule.Min(1)),
		rule.Field(&f.Status, rule.In("active", "archived")),
	)
}

func Index(r *web.Request) *web.Response {
	filters := ProductFilters{Page: 1}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	// List the products...

	return web.Text(fmt.Sprintf("Page %d for %q", filters.Page, filters.Q))
}
```

`r.Query` и `r.QueryInto` допускают некорректные значения необязательных полей. Если посетитель отправит пустую форму поиска (`?q=&page=`) или откроет устаревшую закладку (`?status=deleted&page=abc&page=0`), Laravel проигнорирует некорректный параметр. Поле сохранит нулевое значение (или исходное значение при вызове `r.QueryInto`, как в случае с `Page: 1` выше), а страница откроется без ошибки.

Если параметр строки запроса обязателен, как `code` и `state` при callback OAuth, добавьте `rule.Required` в `Rules()`. Если обязательный параметр отсутствует, пуст или не прошёл валидацию, `r.Query` вернёт ошибку `400 Bad Request`, в которую обёрнута `*web.InputError`. API-клиенты получат ответ `400` в JSON с ошибками по каждому полю. Браузеры получат страницу ошибки с кодом `400` вместо перенаправления.

```go
type OAuthCallback struct {
	Code  string `json:"code"`
	State string `json:"state"`
}

func (f *OAuthCallback) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Code, rule.Required),
		rule.Field(&f.State, rule.Required),
	)
}

func Callback(r *web.Request) *web.Response {
	params, err := r.Query[OAuthCallback]()
	if err != nil {
		return web.Fail(err)
	}

	// Exchange params.Code and verify params.State...
	return web.Redirect("/")
}
```

<a name="the-raw-body-and-json"></a>
### Исходное тело запроса и JSON

`r.Validate` и `r.Bind` читают только именованные поля, поэтому не могут прочитать тело JSON, в котором на верхнем уровне находится массив или одиночное значение, например `[{"sku": "A-1", "quantity": 2}]`. Чтобы декодировать тело запроса с JSON напрямую в значение произвольного типа, вызовите `r.JSON[T]()`. Для пустого или некорректного JSON метод возвращает ошибку `400`. После вызова `r.Body` можно прочитать снова. Чтобы декодировать JSON в уже существующее значение, используйте `r.JSONInto(&dst)`.

```go
package orders

import (
	"fmt"

	"go.laravel.com/web"
)

type item struct {
	SKU      string `json:"sku"`
	Quantity int    `json:"quantity"`
}

func Import(r *web.Request) *web.Response {
	items, err := r.JSON[[]item]()
	if err != nil {
		return web.Fail(err)
	}

	// Import the items...

	return web.Text(fmt.Sprintf("Imported %d items", len(items)))
}
```

Иногда нужны именно те байты, которые прислал клиент, например для проверки подписи webhook от Stripe. Laravel читает тело запроса с формой или JSON до запуска обработчика, но сохраняет его байты, поэтому `r.Body` можно прочитать как в любой программе на Go. В нём остаётся тело в том виде, в каком его отправил клиент, до обрезки пробельных символов. Для тела в формате JSON это текст JSON (`{"name":"  Taylor  "}`), для формы в URL-кодировке — закодированный текст (`name=++Taylor++`). Для тела в формате `multipart/form-data` поле `r.Body` пусто, потому что Laravel сохраняет загруженные файлы на диск по мере чтения тела и не держит его в памяти.

```go
import "io"

payload, err := io.ReadAll(r.Body)
if err != nil {
	return web.Fail(err)
}

signature := r.Header.Get("Stripe-Signature")

// Verify the signature against the payload...
```

<a name="old-input"></a>
### Ранее введённые данные

Если форма не проходит валидацию, Laravel временно сохраняет её данные в [сессии](session.md#flash-data), чтобы можно было снова заполнить форму тем, что ввёл пользователь. Обычно представления читают ранее введённые данные через `old`. Подробнее об этом в разделе [об ошибках валидации и ранее введённых данных](templates.md#validation-errors-and-old-input) руководства по шаблонам.

Чтобы прочитать ранее введённые данные в обработчике, используйте метод сессии `OldInput`. Он возвращает значение поля и признак того, что поле было в сохранённых данных.

```go
email, ok := r.Session().OldInput("email")
```

Чтобы временно сохранить входные данные самостоятельно, например если не прошла ваша собственная проверка, перенаправьте клиента обратно с сохранением данных запроса. Laravel никогда не сохраняет поля `password`, `password_confirmation` и `current_password` в ранее введённых данных.

```go
return web.Back().WithInput()
```

> [!NOTE]
> Если приложение использует [Inertia](inertia.md), сохранять ранее введённые данные не нужно. Формы Inertia хранят данные пользователя в браузере.

<a name="files"></a>
## Файлы

<a name="retrieving-uploaded-files"></a>
### Получение загруженных файлов

Когда пользователь загружает аватар или прикрепляет фотографии к публикации, файлы приходят в теле запроса в формате `multipart/form-data`. Поэтому у формы должен быть атрибут `enctype="multipart/form-data"`. В структуре входных данных объявите каждое поле для загрузки с типом `*web.Upload` (или `[]*web.Upload` для поля, в котором можно выбрать несколько файлов, например `<input type="file" name="photos[]" multiple>`). Затем прочитайте данные через `r.Validate` или `r.Bind`. Если пользователь не выбрал файл, значение поля типа `*web.Upload` будет `nil`.

```go
package avatars

import "go.laravel.com/web"

type UpdateAvatar struct {
	Avatar *web.Upload   `json:"avatar"`
	Photos []*web.Upload `json:"photos"`
}

func Update(r *web.Request) *web.Response {
	form, err := r.Bind[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	if form.Avatar != nil {
		// ...
	}

	for _, photo := range form.Photos {
		// ...
	}

	return web.Back()
}
```

Чтобы проверить тип и размер файла перед использованием, добавьте правила валидации файлов в `Rules()` и вызовите `r.Validate`. Подробнее об этом в разделе [о валидации файлов](validation.md#files) руководства по валидации.

По умолчанию форма с файлами может занимать до 16 МиБ и содержать не более 20 файлов. Если маршрут принимает файлы большего размера, увеличьте его лимит с помощью `Limits`. Например, для 100 МиБ укажите `.Limits(web.Limits{Uploads: 100 << 20})`. Чтобы разрешить загрузку большего числа файлов, задайте переменную окружения `SERVER_MAX_FILE_UPLOADS`. Если форма превышает хотя бы один лимит, Laravel возвращает ответ `413` до запуска обработчика. Подробнее об этом в разделе [о лимитах запросов](routing.md#request-limits) руководства по маршрутизации.

<a name="file-names-types-and-extensions"></a>
### Имена, типы и расширения файлов

Через `*web.Upload` можно получить сведения о загруженном пользователем файле, в том числе его размер и тип.

```go
avatar.Name          // "Taylor's photo.PNG"
avatar.Size          // In bytes
avatar.ContentType() // "image/png"
avatar.Extension()   // "png"
```

Laravel определяет `ContentType` и `Extension` по байтам файла независимо от имени, которое ему дал пользователь. Поэтому решайте, принимать ли файл, по значению `ContentType`. Если Laravel не может распознать тип файла, `ContentType` возвращает `application/octet-stream`, а `Extension` — `""`.

> [!WARNING]
> `Name` содержит имя файла, которое прислал браузер пользователя, без пути к каталогу. Никогда не определяйте по этому имени тип файла и не используйте его как путь.

Иногда содержимое загруженного файла нужно прочитать самостоятельно, например чтобы импортировать контакты из CSV. Laravel записывает каждую загрузку во временный файл, а метод `Open` открывает его для чтения. В примере обработчик читает загруженный CSV по одной строке и добавляет каждую строку в таблицу `contacts`. Так даже большой файл не загружается в память целиком.

```go
package contacts

import (
	"encoding/csv"
	"errors"
	"io"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Import(r *web.Request) *web.Response {
	var form struct {
		Contacts *web.Upload `json:"contacts"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}
	if form.Contacts == nil {
		return web.Abortf(http.StatusUnprocessableEntity, "Choose a CSV file to import.")
	}

	file, err := form.Contacts.Open()
	if err != nil {
		return web.Fail(err)
	}
	defer file.Close()

	rows := csv.NewReader(file)
	rows.FieldsPerRecord = 2

	for {
		row, err := rows.Read()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return web.Abortf(
				http.StatusUnprocessableEntity,
				"Each row needs a name and an email address.",
			)
		}

		contact := db.Values{"name": row[0], "email": row[1]}
		if err := db.Table("contacts").Insert(r, contact); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

Если библиотека сама читает файл, например если она обрабатывает изображения и принимает имя файла, передайте ей результат `Path` — путь к временному файлу.

```go
path := upload.Path()
```

<a name="keeping-uploaded-files"></a>
### Сохранение загруженных файлов

Laravel записывает каждую загрузку во временный файл и удаляет его, как только отправлен ответ. Чтобы оставить загруженный файл, до выхода из обработчика сохраните его на один из [дисков хранилища](filesystem.md) с помощью `Store`. Передайте запрос, диск и каталог, в котором нужно сохранить файл. Laravel присвоит файлу уникальное случайное имя с подходящим расширением.

```go
import "go.laravel.com/storage"

path, err := avatar.Store(r, storage.Use("public"), "avatars")
```

`Store` возвращает путь к файлу на диске. Его можно записать в базу данных, чтобы позже найти файл.

Если хотите сами задать имя файла, используйте `StoreAs` и передайте имя после каталога.

```go
path, err := avatar.StoreAs(r, storage.Use("public"), "avatars", "profile.png")
```

Как сохранить загруженный файл и предварительно его провалидировать, описано в разделе [о загрузке файлов](filesystem.md#file-uploads) руководства по файловому хранилищу.

<a name="typed-validated-input"></a>
## Типизация и валидация входных данных

Чтобы получить данные формы в виде значения своего типа, опишите поля в структуре с тегами `json`, добавьте ей метод `Rules` и вызовите `r.Validate` в обработчике. В примере обработчик получает имя и адрес электронной почты нового пользователя.

```go
package users

import (
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type NewUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *NewUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(100)),
		rule.Field(&f.Email, rule.Required, rule.Email),
	)
}

func Store(r *web.Request) *web.Response {
	user, err := r.Validate[NewUser]()
	if err != nil {
		return web.Fail(err)
	}

	// Store the user...

	return web.RedirectRoute("users.index")
}
```

Если входные данные соответствуют правилам валидации, `Validate` заполняет структуру и обработчик продолжает работу. В противном случае передайте ошибку в `web.Fail` без изменений. Laravel перенаправит браузер обратно к форме с ошибками и данными, которые ввёл пользователь. API-клиент получит ответ `422` в JSON со списком ошибок. Доступные правила описаны в [руководстве по валидации](validation.md).

<a name="input-in-middleware"></a>
## Входные данные в middleware

[Middleware](middleware.md) тоже получают запрос и читают входные данные теми же методами, что и обработчики. Тело запроса читается при первом вызове `r.Bind` или `r.Validate`, поэтому middleware маршрута видит поля формы или JSON так же, как обработчик. В примере middleware при каждой попытке входа записывает адрес электронной почты в log.

```go
package auth

import (
	"log/slog"

	"go.laravel.com/web"
)

type LogLoginAttempts struct{}

func (LogLoginAttempts) Handle(r *web.Request, next web.Next) *web.Response {
	var form struct {
		Email string `json:"email"`
	}
	if err := r.BindInto(&form); err == nil && form.Email != "" {
		slog.InfoContext(r, "Login attempt.", "email", form.Email)
	}

	return next(r)
}
```

Читайте данные из тела запроса только в middleware, которые назначаете маршрутам или группам маршрутов. [Глобальный middleware](middleware.md#global-middleware) выполняется до того, как Laravel применит [лимиты запросов](routing.md#request-limits) для маршрута. Если прочитать тело запроса в таком middleware, на всех маршрутах будут действовать лимиты по умолчанию. Чтобы нормализовать входные данные в глобальном middleware без принудительного чтения тела запроса, используйте [`r.Transform`](#transforming-input).

<a name="transforming-input"></a>
### Преобразование входных данных

Иногда middleware должен преобразовывать поле всякий раз, когда его читают на любом маршруте, без принудительного чтения тела запроса. Для этого используйте `r.Transform`. Laravel передаёт вашей функции ключ в точечной нотации и соответствующее значение, а затем использует значение, которое вернула функция. Laravel вызывает функцию для уже доступных входных данных, а затем и для полей тела запроса, когда запрос их прочитает. Так работают встроенные middleware Laravel `TrimStrings` и `ConvertEmptyStrings`. В примере middleware приводит значение поля `email` к нижнему регистру.

```go
package input

import (
	"strings"

	"go.laravel.com/web"
)

type LowercaseEmails struct{}

func (LowercaseEmails) Handle(r *web.Request, next web.Next) *web.Response {
	r.Transform(func(key string, value any) any {
		if email, ok := value.(string); ok && key == "email" {
			return strings.ToLower(email)
		}

		return value
	})

	return next(r)
}
```

Если нужно привести к нижнему или верхнему регистру лишь отдельные поля структуры входных данных, достаточно пометить эти поля тегами `transform:"lowercase"` или `transform:"uppercase"`. Отдельный middleware для этого не нужен. Подробнее об этом в разделе [о преобразовании полей входных данных](validation.md#transforming-input-fields) руководства по валидации.
