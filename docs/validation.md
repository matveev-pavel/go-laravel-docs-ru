# Валидация

- [Введение](#introduction)
- [Быстрый старт](#validation-quickstart)
    - [Описание входных данных](#defining-the-input)
    - [Обработка запроса](#handling-the-request)
    - [Необязательные поля](#optional-fields)
    - [Поля, которые могут отсутствовать в запросе](#fields-a-request-may-leave-out)
    - [Преобразование полей входных данных](#transforming-input-fields)
    - [Остановка после первой ошибки в поле](#bail)
    - [Ответы при ошибках валидации](#validation-responses)
- [Отображение ошибок и ранее введённых данных](#errors-and-old-input)
    - [Страницы с несколькими формами](#pages-with-several-forms)
- [Авторизация и правила на основе запроса](#request-hooks)
    - [Авторизация запроса](#authorizing-the-request)
    - [Добавление правил на основе запроса](#adding-rules-from-the-request)
- [Валидация при заполнении формы с помощью Precognition](#precognition)
- [Валидация в обработчике](#validating-in-a-handler)
    - [Добавление правил в обработчике](#adding-rules-in-the-handler)
    - [Добавление ошибок после валидации](#adding-errors-after-validation)
- [Доступные правила](#rules)
    - [Текст и варианты выбора](#text-and-choices)
    - [Размеры и числа](#sizes-and-numbers)
    - [Даты и время](#dates-and-times)
    - [Форматы](#formats)
    - [Наличие поля и согласие](#presence-and-acceptance)
    - [Записи в базе данных](#database-records)
    - [Пароли](#passwords)
    - [Текущий пароль](#current-password)
    - [Файлы](#files)
- [Условные правила](#conditional-rules)
- [Вложенные объекты](#nested-objects)
- [Валидация списков](#validating-lists)
    - [Наличие элементов и отсутствие повторов](#contains-and-distinct)
- [Свои сообщения и названия полей](#custom-messages-and-labels)
- [Свои правила](#custom-rules)
    - [Запросы к базе данных](#querying-the-database)
- [Валидация данных без запроса](#validating-data-without-a-request)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Валидация позволяет проверить входные данные до того, как приложение начнёт их использовать. Например, в форме регистрации должен быть адрес электронной почты, а клиент API не должен иметь возможности заказать `-3` единицы товара. В Laravel вы описываете ожидаемые данные структурой Go и задаёте правила для её полей. Обработчик одним вызовом заполняет структуру из запроса и продолжает работу, только если данные проходят все проверки. При ошибке Laravel возвращает пользователя к форме и показывает, что нужно исправить. Клиент API в таком случае получает JSON-ответ со списком ошибок.

В Laravel есть правила для текста, чисел, дат, форматов (например, адресов электронной почты), файлов и записей в базе данных. Можно писать и свои правила. Посмотрим на полный пример валидации формы, чтобы понять, как всё это работает вместе.

<a name="validation-quickstart"></a>
## Быстрый старт

Допустим, в вашем приложении пользователи могут писать посты для блога. В `routes/web.go` один маршрут показывает форму нового поста, а другой сохраняет пост после отправки формы:

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts/create", posts.Create).Name("posts.create")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

<a name="defining-the-input"></a>
### Описание входных данных

В пакете с обработчиками постов опишите входные данные формы структурой с тегами `json`, как для [`r.Bind`](requests.md#retrieving-input). Затем добавьте структуре метод `Rules`, который задаёт правила для её полей через `validation.For` и `rule.Field`:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.Body, rule.Required),
	)
}
```

Laravel применяет правила каждого поля в том порядке, в котором вы их записали. При чтении входных данных и формировании ошибок он сопоставляет указатель на поле с именем в его теге `json`. Поскольку правило получает указатель на поле (`&f.Title`), опечатку в имени поля поймает компилятор. Полный список приведён в разделе [«Доступные правила»](#rules).

Отдельное правило для типа поля в Go не нужно, Laravel проверяет его сам. Поле `string` принимает только текст, а поле `int` — только целые числа. Например, для `age=abc` Laravel вернёт ошибку «Поле age должно быть целым числом» и не станет выполнять остальные правила этого поля.

<a name="handling-the-request"></a>
### Обработка запроса

В обработчике `Store` вызовите `r.Validate` с типом структуры. Метод `Validate` заполняет структуру данными из запроса и проверяет их по правилам. Если данные не проходят проверку, `Validate` возвращает ошибку, которую нужно передать в `web.Fail` без изменений:

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

Остальной код обработчика `Store` выполняется, только если входные данные подходят по типам полей структуры и проходят все проверки. Иначе `web.Fail` возвращает пользователя к форме с ошибками, а обработчик не создаёт пост.

Копируйте в модель только те поля, которые разрешаете менять, как обработчик копирует `Title` и `Body`. Литерал структуры, который вы пишете, перечисляет единственные столбцы, которые может задать запрос. Поэтому пользователь не сможет добавить в форму `is_admin=1` и изменить столбец, которого в форме не было. Не заполняйте структуру самой модели при валидации: тогда запрос сможет задать любое её поле. Подробнее об этом в разделе [«Получение значений из формы»](models.md#taking-values-from-a-form) руководства по моделям.

<a name="optional-fields"></a>
### Необязательные поля

Если пользователь может оставить поле пустым, например поле с кратким описанием поста, опустите `rule.Required`. Стандартные [middleware](middleware.md#laravels-default-middleware) Laravel `TrimStrings` и `ConvertEmptyStrings` преобразуют значение пустого текстового поля в `null` до валидации. Если пользователь заполнит поле, остальные правила этого поля проверят значение:

```go
type StorePost struct {
	Title   string  `json:"title"`
	Excerpt *string `json:"excerpt"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Excerpt, rule.Max(500)),
	)
}
```

Обычные правила, такие как `Max` и `Date`, пропускают поле, если оно отсутствует, содержит пустой текст или равно `null`. Добавьте `rule.Required`, если пустое значение должно приводить к ошибке. Если обработчику нужно отличать оставленное пустым поле от пустой строки, объявите поле как указатель, как в случае с `Excerpt`. Если пользователь оставил поле пустым, указатель будет равен `nil`.

<a name="fields-a-request-may-leave-out"></a>
### Поля, которые могут отсутствовать в запросе

По указателю нельзя отличить поле, которое запрос вовсе не передал, от поля, переданного пустым. HTML-форма отправляет все поля, поэтому обычно это не мешает. Запрос `PATCH` с JSON или форма Inertia, которая отправляет только изменения, не передаёт поля, которые пользователь не трогал. В таком запросе отсутствие поля обычно означает «сохранить текущее значение», а `null` — «очистить поле».

Объявите такие поля с типом `validation.Sometimes[T]`. Если запрос не передал поле, его `Present` равно `false`, и при валидации пропускаются все правила поля, включая `rule.Required`. Если поле передано, `Present` равно `true`, в `Value` находится переданное значение, а правила выполняются как обычно:

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name validation.Sometimes[string]  `json:"name"`
	Bio  validation.Sometimes[*string] `json:"bio"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Bio, rule.Max(1000)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"name": form.Name,
		"bio":  form.Bio,
	}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

| Что отправляет запрос | `Name` | `Bio` |
| --- | --- | --- |
| Ни одного из двух полей | Отсутствует | Отсутствует |
| `name` со значением `"Taylor"` | Передано, `"Taylor"` | Отсутствует |
| `bio` со значением `null` или пустым текстом | Отсутствует | Передано, `nil` |
| `name` со значением `null` или пустым текстом | Ошибка «Поле name обязательно» | Отсутствует |

Для поля `Sometimes` правило `rule.Required` означает «если передано, должно быть непустым». Если запрос передаст `null` для поля, которое не может хранить `null` (например, для количества типа `Sometimes[int]`), Laravel вернёт ошибку обязательного поля. Иначе правила пропустили бы `null`, а обработчик записал бы `0`, который `Min` не проверил. Если `null` должен очищать поле, используйте в нём тип-указатель, как в случае с `Bio`. Поля `Sometimes` можно передавать прямо в [`db.Values`](models.md#updating-only-the-fields-a-request-sends). Laravel запишет поля, которые были в запросе, и пропустит остальные. Если нужно проверить поле самостоятельно, `Get` возвращает его значение и признак того, что запрос его передал. Если поле `Sometimes` содержит структуру и запрос не передаёт это поле, правила структуры тоже пропускаются. Так, правила `Address` применяются только тогда, когда запрос передаёт `address`.

<a name="transforming-input-fields"></a>
### Преобразование полей входных данных

Иногда перед валидацией или сохранением нужно привести значение поля к нужному регистру. Например, адреса электронной почты приводят к нижнему регистру, чтобы уникальный индекс в базе данных выявлял дубликаты независимо от того, в каком регистре пользователь ввёл адрес, а коды стран и купонов — к верхнему. К любому строковому полю структуры входных данных можно добавить тег `transform:"lowercase"` или `transform:"uppercase"`:

```go
package auth

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type RegisterUser struct {
	Name    string `json:"name"`
	Email   string `json:"email" transform:"lowercase"`
	Country string `json:"country" transform:"uppercase"`
}

func (f *RegisterUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Country, rule.Required, rule.Size(2)),
	)
}
```

Laravel применяет тег `transform` при заполнении структуры данными из запроса. Метод `Rules`, правила валидации и обработчик получают уже преобразованное значение. Если пользователь отправит `Taylor@Example.com`, `model.Unique` будет искать в базе данных `taylor@example.com`, и обработчик получит `taylor@example.com`. Если форма в браузере не пройдёт валидацию, в ранее введённых данных сохранится то, что пользователь набрал изначально.

Тег `transform` работает с полями типа `string` и других определённых на его основе типов, а также с указателями на строки, `validation.Sometimes` для строковых значений, slice, массивами и map со строковыми значениями. Тег действует в `r.Validate`, `r.Bind`, `r.Query` и их вариантах `*Into`. Чтобы преобразовывать поле во всех запросах независимо от структуры, в которую оно попадает, используйте middleware с [`r.Transform`](requests.md#transforming-input).

<a name="bail"></a>
### Остановка после первой ошибки в поле

Иногда стоит остановить проверку поля после первой ошибки, чтобы, например, не обращаться к базе данных для заголовка, который и так слишком длинный. Для этого поставьте `rule.Bail` первым среди правил поля. В этом примере, если заголовок длиннее 255 символов, правило `Unique` не отправит запрос к базе данных:

```go
rule.Field(&f.Title,
	rule.Bail,
	rule.Required,
	rule.Max(255),
	model.Unique[models.Post](),
)
```

`Bail` останавливает проверку только своего поля. Остальные поля по-прежнему проверяются, и пользователь видит всё, что нужно исправить. Если поле не проходит [проверку наличия](#presence-and-acceptance), например `rule.Required`, Laravel пропускает остальные правила поля даже без `Bail`.

<a name="validation-responses"></a>
### Ответы при ошибках валидации

Если валидация не прошла и вы передали ошибку в `web.Fail`, ответ Laravel зависит от вида запроса:

- Если форма отправлена из браузера на маршрут группы `web`, Laravel перенаправляет пользователя на предыдущую страницу. Ошибки и отправленные данные сохраняются в сессии, чтобы форма могла [их показать](#errors-and-old-input).
- Для формы [Inertia](inertia.md#validation-errors) Laravel выполняет такое же перенаправление, а страница получает ошибки в `errors` среди своих props.
- Если запрос [ожидает JSON](requests.md#content-negotiation) или маршрут входит в группу `api`, Laravel возвращает `422 Unprocessable Content` с ошибками в формате JSON.
- Если браузер обращается к маршруту без сессии, передать ошибки через перенаправление нельзя, поэтому Laravel показывает страницу ошибки с кодом `422`.

В JSON-ответе `message` содержит первую ошибку и количество остальных, а объект `errors` — сообщения для каждого поля. В ключах вложенных полей используются точки:

```json
{
    "message": "The title field is required. (and 1 more error)",
    "errors": {
        "title": ["The title field is required."],
        "author.name": ["The author.name field is required."]
    }
}
```

<a name="errors-and-old-input"></a>
## Отображение ошибок и ранее введённых данных

Если запрос к веб-маршруту не проходит валидацию, Laravel возвращает пользователя на предыдущую страницу и передаёт туда ошибки валидации. Их можно показать рядом с полями или списком над формой.

#### Inertia

Если приложение использует [Inertia](inertia.md#validation-errors), Laravel автоматически заполняет `errors` в props страницы и сохраняет введённые пользователем данные. Компонент Inertia `<Form>` передаёт `errors` в функцию рендеринга, поэтому можно показать сообщение отдельного поля или перебрать все ошибки формы:

```tsx
import { Form } from "@inertiajs/react";

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="title">Title</label>
                    <input id="title" name="title" />
                    {errors.title && <p className="error">{errors.title}</p>}
                </>
            )}
        </Form>
    );
}
```

#### Шаблоны

При рендеринге [представлений](views.md) на сервере Laravel временно сохраняет ошибки и отправленные данные в сессии для следующего запроса. Используйте `error`, чтобы прочитать первую ошибку поля, и `old`, чтобы снова подставить в поле то, что ввёл пользователь:

```html
<!-- resources/views/posts/create.html -->

<form method="POST" action="{{route "posts.store"}}">
    {{csrfField}}

    <label for="title">Title</label>
    <input id="title" name="title" value="{{old "title"}}">

    {{with error "title"}}<p class="error">{{.}}</p>{{end}}

    <button>Publish</button>
</form>
```

Представления читают ошибки и ранее введённые данные из сессии, поэтому обработчику, который показывает форму, передавать их в представление не нужно:

```go
func Create(r *web.Request) *web.Response {
	return web.View("posts.create", nil)
}
```

Вторым аргументом `old` принимает значение по умолчанию. В форме редактирования это текущее значение записи, как в `{{old "title" .Post.Title}}`. Пока пользователь не отправил форму, поле показывает это значение. Если отправка закончилась ошибкой, поле показывает то, что ввёл пользователь.

В представлении можно также прочитать все ошибки через `errors` в том порядке, в котором поля объявлены в структуре формы. Чтобы вывести все сообщения над формой, переберите поля и их сообщения:

```html
{{with errors}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

Полный пример формы со списками выбора, флажками и выводом ошибок приведён в разделе [«Ошибки валидации и ранее введённые данные»](templates.md#validation-errors-and-old-input) руководства по шаблонам.

Если ошибки или ранее введённые данные нужны в обработчике, `r.Session().Errors("")` возвращает ошибки, а `r.Session().OldInput("title")` — отправленное значение поля и признак того, что запрос его передал.

Пароли и загруженные файлы никогда не сохраняются в ранее введённых данных. Пользователю нужно ввести пароли и загрузить файлы заново. Laravel исключает все поля с именами `password`, `password_confirmation` и `current_password`. Чтобы не сохранять в сессии другие поля, например номер карты, перечислите их в [`DontFlash`](errors.md#keeping-input-out-of-old-input).

<a name="pages-with-several-forms"></a>
### Страницы с несколькими формами

Если на странице есть две формы с одинаковым полем, например формы входа и регистрации с полем `email`, выделите каждой форме свой набор ошибок. Для валидации вызовите `r.ValidateIn` с именем набора:

```go
form, err := r.ValidateIn[Login]("login")
if err != nil {
	return web.Fail(err)
}
```

#### Inertia

Страницы Inertia получают ошибки именованного набора под его именем, например `errors.login.email`. Передайте `errorBag` в `<Form>`, чтобы функция рендеринга автоматически получала в `errors` только ошибки этой формы:

```tsx
import { Form } from "@inertiajs/react";

export default function LoginForm() {
    return (
        <Form action="/login" method="post" errorBag="login">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="email">Email</label>
                    <input id="email" name="email" type="email" />
                    {errors.email && <p className="error">{errors.email}</p>}
                </>
            )}
        </Form>
    );
}
```

#### Шаблоны

Чтобы прочитать сообщения нужной формы в шаблоне, передайте имя набора в `error` или `errors`. Без имени они читают набор по умолчанию, куда `r.Validate` помещает ошибки:

```html
{{with error "email" "login"}}<p class="error">{{.}}</p>{{end}}
```

Чтобы вывести все сообщения именованной формы, передайте имя набора в `errors`:

```html
{{with errors "login"}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

Наборы разделяют только сообщения об ошибках. Ранее введённые данные общие, поэтому, если две формы на одной странице восстанавливают значения через `old`, задайте их полям разные имена.

#### Ошибки обработчика в наборе формы

Дополнительные ошибки, о которых обработчик сообщает после `r.ValidateIn`, попадают в тот же набор. Например, если `auth.Attempt` отклонит пароль из формы входа или метод `On` для [ограничения частоты](rate-limiting.md) вернёт ошибку из-за слишком большого числа попыток, сообщение попадёт в набор `login` вместе с остальными ошибками формы.

#### Динамические имена форм

Если на странице для каждого элемента есть свой экземпляр формы, например форма редактирования рядом с каждым комментарием, добавьте скрытое поле `_form` с уникальным именем вроде `comment-42`. Метод `r.Validate` автоматически берёт из `_form` имя набора ошибок и исключает это поле из ранее введённых данных. В JSON-ответах имя набора не указывается.

<a name="request-hooks"></a>
## Авторизация и правила на основе запроса

Иногда фиксированных правил недостаточно. Например, для формы переименования команды нужно проверить, вправе ли пользователь её переименовать, а само правило может зависеть от того, кто отправил форму. Чтобы держать эту логику рядом с правилами формы, добавьте типу формы метод `Authorize`, метод `Rules`, принимающий запрос, или оба. Тогда не придётся повторять эту логику в каждом обработчике, который валидирует форму.

Сначала `Validate` вызывает `Authorize`, ещё до заполнения структуры входными данными. Затем, когда структура заполнена, вызывает `Rules`. Допустим, у каждого `User` есть флаг `IsAdmin` и тариф `IsPremium`. Переименовывать свою команду могут только администраторы, а для команд на премиум-тарифе разрешены более длинные названия:

```go
package teams

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateTeam struct {
	Name string `json:"name"`
}

func (UpdateTeam) Authorize(r *web.Request) error {
	user := r.User[models.User]()

	return auth.Allow(user != nil && user.IsAdmin)
}

func (f *UpdateTeam) Rules(r *web.Request) (validation.Rules, error) {
	limit := 50
	if user := r.User[models.User](); user != nil && user.IsPremium {
		limit = 255
	}

	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(limit)),
	), nil
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateTeam]()
	if err != nil {
		return web.Fail(err)
	}

	// Only admins get here, with a name that fits their plan...

	return web.Back()
}
```

Оба метода необязательны. У формы может быть один метод `Rules`, с запросом в качестве аргумента или без аргументов. Если `Rules` не может сформировать правила, например из-за ошибки запроса к базе данных, метод возвращает ошибку, а `Validate` передаёт её дальше.

<a name="authorizing-the-request"></a>
### Авторизация запроса

Метод `Authorize` выполняется до валидации. Если он возвращает ошибку, `Validate` передаёт её дальше без проверки входных данных. Поэтому посторонний пользователь, отправивший форму, получает `403` вместо ошибок валидации. Вызов `auth.Allow(false)` даёт ошибку `403` с сообщением «Это действие запрещено».

Чтобы объяснить пользователю причину отказа, верните результат `auth.Deny` со своим сообщением. Например, эта форма позволяет переименовать команду только её владельцу. Команду она находит по параметру маршрута `{team}`:

```go
func (RenameTeam) Authorize(r *web.Request) error {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return err
	}

	user := r.User[models.User]()
	if user == nil || user.ID != team.OwnerID {
		return auth.Deny("Only the team's owner can rename it.")
	}

	return nil
}
```

Если отправлять форму может любой вошедший пользователь, как в случае с формой комментария, верните `auth.Authenticated(r)`. Гость получит тот же ответ, что и от [middleware `auth.Authenticate`](authentication.md#redirecting-guests): перенаправление на страницу входа или `401`, если запрос ожидает JSON:

```go
func (StoreComment) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}
```

<a name="authorizing-with-a-policy"></a>
#### Авторизация через policy

Если право на отправку формы определяет [policy](authorization.md), передайте проверяемое действие из policy в `auth.Authorize` и верните результат из `Authorize`. На маршруте вроде `PUT /posts/{post}` сначала найдите пост, затем проверьте, может ли текущий пользователь его изменить:

```go
func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}
```

При отказе Laravel вернёт ответ policy, например `403` с её сообщением. Подробнее об этом в разделе [«Авторизация формы»](authorization.md#authorizing-a-form) руководства по авторизации.

<a name="adding-rules-from-the-request"></a>
### Добавление правил на основе запроса

Иногда правилу нужна запись, указанная в URL. Допустим, покупатели заказывают товар по адресу `POST /products/{product}/orders`, а у каждого `Product` есть поле `Stock`. Нельзя заказать больше товара, чем есть на складе. Чтобы найти товар в методе `Rules`, вызовите `model.FromRoute` с именем параметра маршрута:

```go
package orders

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreOrder struct {
	Quantity int `json:"quantity"`
}

func (f *StoreOrder) Rules(r *web.Request) (validation.Rules, error) {
	product, err := model.FromRoute[models.Product](r)
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(product.Stock)),
	), nil
}
```

Если товара с ID из URL нет, Laravel вернёт `404`.

Метод `Rules` может читать поля самой формы, потому что `Validate` заполняет структуру входными данными до вызова `Rules`. Например, мониторинг доступности для проверки по HTTP ожидает в качестве цели URL, а для проверки через ping — имя хоста:

```go
type StoreMonitor struct {
	Kind   string `json:"kind"`
	Target string `json:"target"`
}

func (f *StoreMonitor) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Kind, rule.Required, rule.In("http", "ping")),
		rule.Field(&f.Target,
			rule.Required,
			rule.When(f.Kind == "http", rule.URL),
			rule.When(f.Kind != "http", rule.Regex(`^[A-Za-z0-9.-]+$`)),
		),
	)
}
```

<a name="precognition"></a>
## Валидация при заполнении формы с помощью Precognition

Если ваше приложение использует [Inertia](inertia.md), Laravel Precognition позволяет валидировать поля по мере заполнения формы. Например, пока пользователь пишет пост, можно проверить заголовок по правилам `StorePost`. Если заголовок уже занят, пользователь узнает об этом ещё до того, как допишет текст. Сохранять пост для такой проверки не нужно.

<a name="enabling-precognition-on-a-route"></a>
#### Включение Precognition для маршрута

В файле `routes/web.go` вызовите `Precognitive` для маршрута, который обрабатывает форму:

```go
route.Post("/posts", posts.Store).Precognitive()
```

Можно также вызвать `Precognitive` для [группы маршрутов](routing.md#route-groups), чтобы включить валидацию при заполнении формы для всех маршрутов группы:

```go
route.Precognitive().Group(func(route *routing.Router) {
	route.Post("/posts", posts.Store)
	route.Patch("/posts/{post}", posts.Update)
})
```

Когда фронтенд отправляет запрос на валидацию при заполнении формы (с заголовком `Precognition: true`), Laravel находит подходящий маршрут, запускает его middleware и вызывает обработчик, как при обычной отправке формы. В обработчике `r.Validate` выполняет проверки авторизации и применяет правила валидации к полям, которые нужно проверить.

Даже если поля прошли проверку при заполнении формы, `r.Validate` возвращает сигнальную ошибку. Так обработчик останавливается до записи в базу данных. Если передать полученную ошибку в `web.Fail(err)`, Laravel вернёт пустой ответ `204 No Content` при успешной проверке или JSON-ответ с кодом `422` и сообщениями об ошибках при неудачной. Inertia сможет показать эти сообщения рядом с полями формы:

```go
form, err := r.Validate[StorePost]()
if err != nil {
	return web.Fail(err)
}

// Store the post using form.Title and form.Body...
```

> [!WARNING]
> При каждой такой проверке выполняется весь код до вызова `r.Validate` или `r.ValidateInto`. Записывайте данные в базу и выполняйте другие действия с побочными эффектами только после проверки ошибки. Вызывайте `Precognitive` для [группы маршрутов](routing.md#route-groups), только если так устроены все её обработчики.

<a name="validating-form-fields"></a>
#### Валидация полей формы

В helper [`useForm`](https://laravel.com/inertia/docs/forms) из Inertia уже встроена поддержка Precognition, поэтому для валидации при заполнении формы отдельный пакет JavaScript не нужен. Передайте в `useForm` HTTP-метод и URL endpoint. Чтобы проверить поле по правилам бэкенда, вызовите `form.validate` с именем этого поля. Например, можно проверить заголовок поста, как только пользователь выйдет из поля по Tab:

```tsx
import { useForm } from "@inertiajs/react";

export default function PostTitle() {
	const form = useForm("post", "/posts", { title: "", body: "" });

	return (
		<label>
			Title
			<input
				value={form.data.title}
				onChange={event => form.setData("title", event.target.value)}
				onBlur={() => form.validate("title")}
			/>
			{form.errors.title && <span>{form.errors.title}</span>}
		</label>
	);
}
```

При вызове `form.validate("title")` Inertia отправляет текущие значения полей формы на `/posts` с заголовком `Precognition-Validate-Only: title`. Данные остальных полей нужны, чтобы по-прежнему работали правила, которые от них зависят, например подтверждение пароля и условные правила. При этом заголовок указывает Laravel возвращать ошибки только для запрошенного поля. Можно передавать и пути к вложенным полям, например `items.*.sku`. Когда пользователь отправит форму, Laravel, как обычно, проверит все поля. Убедитесь, что маршрут использует метод `POST`, `PUT` или `PATCH`, поскольку в запросах `GET` и `DELETE` данные передаются в строке запроса, а не в теле запроса.

Laravel вызывает [метод `Rules`](#adding-rules-from-the-request) при такой проверке, даже если пользователь пока заполнил только одно поле. Если он оставил другое поле пустым или ещё не закончил его заполнять, в методе `Rules` соответствующее поле структуры может содержать нулевое значение, например `0` для пустого целочисленного поля.

<a name="handling-file-uploads"></a>
#### Обработка загрузки файлов

По умолчанию Inertia исключает поля загрузки файлов из запросов на валидацию при заполнении формы. Так большие файлы не отправляются каждый раз, когда пользователь переходит между полями клавишей Tab. Если форма требует загрузить файл, например обложку поста, используйте `r.IsPrecognitive()` в [методе `Rules`](#adding-rules-from-the-request), чтобы файл был обязателен только при отправке формы:

```go
package posts

import (
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type StorePost struct {
	Title string      `json:"title"`
	Cover *web.Upload `json:"cover"`
}

func (f *StorePost) Rules(r *web.Request) (validation.Rules, error) {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Cover,
			rule.When(!r.IsPrecognitive(), rule.Required),
			rule.Image,
			rule.Max(2048),
		),
	), nil
}
```

Если нужно валидировать загружаемые файлы ещё при заполнении формы, например проверить тип или размер изображения до отправки, вызовите `validateFiles` у формы Inertia:

```tsx
const form = useForm("post", "/posts", {
	title: "",
	cover: null as File | null,
});

form.validateFiles();
```

<a name="managing-middleware-side-effects"></a>
#### Управление побочными эффектами middleware

Precognition выполняет middleware маршрута до остановки обработчика. Проверьте, нет ли в этих middleware действий, которые не должны выполняться при валидации во время заполнения формы, например записи активности пользователя или увеличения счётчика аналитики. Чтобы пропустить такие действия, вызовите `r.IsPrecognitive()` в middleware маршрута:

```go
package activity

import "go.laravel.com/web"

type RecordActivity struct{}

func (RecordActivity) Handle(r *web.Request, next web.Next) *web.Response {
	if !r.IsPrecognitive() {
		// Record the user's activity...
	}

	return next(r)
}
```

Глобальный middleware выполняется до того, как Laravel определит маршрут, поэтому по `r.IsPrecognitive()` на этом этапе ещё нельзя узнать, включён ли Precognition для маршрута. В глобальном middleware вызовите `r.IsAttemptingPrecognition()`, чтобы узнать, отправил ли клиент заголовок `Precognition: true`. Сам по себе этот заголовок не гарантирует, что Precognition включён для маршрута, который в итоге выберет Laravel.

<a name="testing-precognition"></a>
#### Тестирование Precognition

Чтобы проверить валидацию при заполнении формы в [HTTP-тестах](testing.md), вызовите `WithPrecognition` у тестового клиента. Вызов `WithPrecognition` добавляет заголовки `Precognition: true` и `Accept: application/json`, которые Inertia отправляет из браузера.

Чтобы убедиться, что одно поле проходит валидацию, пока остальные поля формы ещё пусты, добавьте заголовок `Precognition-Validate-Only` и вызовите `AssertSuccessfulPrecognition()`. Этот assertion проверяет, что Laravel вернул ответ `204 No Content` с заголовками `Precognition: true` и `Precognition-Success: true`. Такой ответ означает, что поле прошло валидацию и остальной код обработчика не выполнился:

```go
client.WithPrecognition().
	WithHeader("Precognition-Validate-Only", "title").
	PostJSON("/posts", map[string]string{"title": "A day in Kyoto", "body": ""}).
	AssertSuccessfulPrecognition()
```

Если проверяемое поле не проходит валидацию, Laravel возвращает ответ с кодом `422`. В него попадают только ошибки по полям, выбранным для проверки, а ошибки нетронутых полей в ответ не включаются:

```go
client.WithPrecognition().
	WithHeader("Precognition-Validate-Only", "title").
	PostJSON("/posts", map[string]string{"title": "", "body": ""}).
	AssertStatus(422).
	AssertInvalid("title").
	AssertValid("body")
```

<a name="validating-in-a-handler"></a>
## Валидация в обработчике

Большинство обработчиков передают ошибку валидации в `web.Fail`. Если вы хотите сами определить, что делать при такой ошибке, проверьте её на `*web.InputError` через `errors.AsType`. Например, форма ввода купона в боковой панели может отправить покупателя в корзину вместо возврата на предыдущую страницу. Этот обработчик временно сохраняет ошибки и входные данные в сессии, а затем перенаправляет пользователя на `/cart`:

```go
package coupons

import (
	"errors"

	"go.laravel.com/web"
)

func Apply(r *web.Request) *web.Response {
	form, err := r.Validate[ApplyCoupon]()

	if invalid, ok := errors.AsType[*web.InputError](err); ok {
		return web.Redirect("/cart").WithErrors(invalid).WithInput()
	}
	if err != nil {
		return web.Fail(err)
	}

	// Apply the coupon using form...

	return web.Redirect("/cart")
}
```

В `InputError` поле `Fields` содержит ошибки по полям, а `Bag` — имя [набора ошибок](#pages-with-several-forms) формы. Вызов `WithErrors` в цепочке методов перенаправления сохраняет эти ошибки в сессии для следующего запроса. Любая другая ошибка означает, что валидация не смогла завершиться, например из-за недоступности базы данных при выполнении [правила `Unique`](#database-records). Передайте такую ошибку в `web.Fail`, чтобы Laravel сообщил о ней.

<a name="adding-rules-in-the-handler"></a>
### Добавление правил в обработчике

Иногда правилу нужно значение, которое есть только у обработчика, например загруженная им команда. А для небольшого endpoint не нужна структура формы на уровне пакета. Передайте аргументы `rule.Field` прямо в `r.ValidateInto`, чтобы проверить структуру, объявленную в обработчике, по правилам, которые используют его значения. Например, при проверке уникальности нового названия этот обработчик пропускает строку самой команды:

```go
package teams

import (
	"go.laravel.com/model"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

func Rename(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return web.Fail(err)
	}

	var form struct {
		Name string `json:"name"`
	}
	err = r.ValidateInto(&form,
		rule.Field(&form.Name,
			rule.Required,
			rule.Max(255),
			model.Unique[models.Team]().Ignore(team),
		),
	)
	if err != nil {
		return web.Fail(err)
	}

	// Rename the team...

	return web.Back()
}
```

Если вам удобнее использовать именованную структуру формы с собственными методами `Rules` и `Authorize`, добавьте в неё неэкспортируемое поле, запишите в него загруженное значение и вызовите `r.ValidateInto(&form)` без дополнительных аргументов. При заполнении структуры входными данными неэкспортируемые поля не меняются, поэтому `Authorize` и `Rules` прочитают заданное вами значение. (`ValidateIntoBag` принимает имя [именованного набора ошибок](#pages-with-several-forms) перед указателем, а в `r.QueryInto` можно так же передавать аргументы `rule.Field` прямо в вызове.)

Если валидация не проходит, Laravel перенаправляет браузер обратно к форме с ошибками и введёнными данными, а клиенту API возвращает JSON-ответ с кодом `422` и списком ошибок.

<a name="adding-errors-after-validation"></a>
### Добавление ошибок после валидации

Правила проверяют по одному полю за раз, поэтому ими нельзя выразить всю бизнес-логику приложения. Например, наличие свободного номера в гостинице зависит от обеих дат, выбранных гостем, и от существующих бронирований в базе данных.

Для таких проверок сначала проверьте правилами всё, что ими можно проверить, а остальное проверьте в обработчике. Если данные не проходят вашу проверку, верните результат `web.Invalid`, передав поле и сообщение об ошибке. Ответ будет таким же, как при ошибке валидации: перенаправление к форме с ошибками и введёнными данными или JSON-ответ с кодом `422` для клиента API:

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreBooking struct {
	RoomID   int64     `json:"room_id"`
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoomID, rule.Required, model.Exists[models.Room]()),
		rule.Field(&f.StartsOn, rule.Required),
		rule.Field(&f.EndsOn, rule.Required, rule.After(&f.StartsOn)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreBooking]()
	if err != nil {
		return web.Fail(err)
	}

	taken, err := model.Query[models.Booking]().
		WhereEq("room_id", form.RoomID).
		WhereLt("starts_on", form.EndsOn).
		WhereGt("ends_on", form.StartsOn).
		Exists(r)
	if err != nil {
		return web.Fail(err)
	}

	if taken {
		return web.Invalid("starts_on", "The room is already booked for some of those dates.")
	}

	// Store the booking...

	return web.RedirectRoute("bookings.index")
}
```

Чтобы добавить ошибку для вложенного поля, укажите путь к нему через точку, например `items.0.quantity`.

Чтобы собирать ошибки по мере проверки, объявите переменную типа `validation.Errors` и для каждой найденной проблемы вызывайте `Add` с путём к полю и сообщением. У одного поля может быть несколько сообщений. Передайте собранные ошибки в `web.InvalidErrors`. Laravel вернёт пользователя к форме со всеми добавленными ошибками, а клиенту API отправит JSON-ответ с кодом `422` и списком ошибок.

Например, этот обработчик для каждой позиции заказа проверяет, хватает ли товара на складе:

```go
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreOrder]()
	if err != nil {
		return web.Fail(err)
	}

	var invalid validation.Errors
	for i, item := range form.Items {
		product, err := model.Find[models.Product](r, item.ProductID)
		if err != nil {
			return web.Fail(err)
		}

		if item.Quantity > product.Stock {
			invalid.Add(
				fmt.Sprintf("items.%d.quantity", i),
				fmt.Sprintf("Only %d are left in stock.", product.Stock),
			)
		}
	}

	if len(invalid) > 0 {
		return web.InvalidErrors(invalid)
	}

	// Store the order...

	return web.RedirectRoute("orders.index")
}
```

Если на странице [несколько форм](#pages-with-several-forms), укажите в `Bag` имя набора ошибок нужной формы: `&web.InputError{Bag: "booking", Fields: invalid}`.

Чтобы валидировать параметры строки запроса, например отбрасывать неверные значения поисковых фильтров или проверять обязательные параметры callback OAuth, используйте [`r.Query`](requests.md#query-string-input).

<a name="rules"></a>
## Доступные правила

Ниже перечислены все правила Laravel. Они сгруппированы по типу проверяемого значения и находятся в пакете `go.laravel.com/validation/rule`. Правило с настройками вызывайте как функцию (`rule.Max(100)`), а правило без настроек используйте как значение (`rule.Required`):

```go
func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(100)),
		rule.Field(&f.Status, rule.Required, rule.In("draft", "published")),
	)
}
```

Большинство правил пропускают поле, если оно отсутствует, содержит пустой текст или равно `null`. Поэтому для поля, у которого обязательно должно быть значение, добавьте `rule.Required`.

<a name="text-and-choices"></a>
### Текст и варианты выбора

| Правило | Условие для значения |
| --- | --- |
| `Min(3)` | Для поля `string` — текст длиной не менее 3 символов |
| `Max(255)` | Для поля `string` — текст длиной не более 255 символов |
| `In("draft", "published")` | Один из вариантов. Если передан список, каждый его элемент должен входить в число вариантов |
| `NotIn("admin", "root")` | Ни один из перечисленных вариантов |
| `Confirmed` | Совпадает со значением поля `<name>_confirmation` (например, `password_confirmation`) |
| `Same(&f.Email)` | Совпадает со значением другого поля |
| `Different(&f.Username)` | Отличается от значения другого поля |
| `Alpha` | Только буквы любого языка (например, `José`) |
| `AlphaNum` | Буквы любого языка и цифры |
| `AlphaDash` | Буквы любого языка, цифры, дефисы и знаки подчёркивания |
| `ASCII` | Только символы ASCII. Для имени пользователя вроде `jane_doe` добавьте это правило к `AlphaDash` |
| `Lowercase` | Уже в нижнем регистре |
| `Uppercase` | Уже в верхнем регистре |
| `StartsWith("+1", "+44")` | Начинается с одного из указанных префиксов |
| `EndsWith(".jpg", ".png")` | Заканчивается одним из указанных суффиксов |
| `DoesntStartWith("_")` | Не начинается ни с одного из указанных префиксов |
| `DoesntEndWith(".exe")` | Не заканчивается ни одним из указанных суффиксов |
| `Digits(4)` | Ровно 4 цифры |
| `DigitsBetween(4, 6)` | От 4 до 6 цифр |
| `MinDigits(4)` | Не менее 4 цифр |
| `MaxDigits(6)` | Не более 6 цифр |
| `String` | Текст для поля типа `any`. У полей `string` это правило уже есть |

Длина измеряется в символах, а не в байтах. Границы включаются в допустимый диапазон.

Правила `In` и `NotIn` также принимают константы типа перечисления: `rule.In(StatusDraft, StatusPublished)`. Правила сравнивают каждую константу в том виде, в каком её отправил бы запрос, поэтому для перечисления на основе `int` без метода `MarshalText` допустимы `0` и `1`. Если варианты хранятся в `[]string`, передайте элементы slice в `In` через `rule.In(kinds...)`.

<a name="sizes-and-numbers"></a>
### Размеры и числа

| Правило | Условие для значения |
| --- | --- |
| `Min(1)` | Не меньше 1 |
| `Max(100)` | Не больше 100 |
| `Between(1, 99)` | От 1 до 99 включительно |
| `Size(12)` | Ровно 12 |
| `GT(&f.Minimum)` | Больше значения другого поля |
| `GTE(&f.Minimum)` | Больше или равно значению другого поля |
| `LT(&f.Price)` | Меньше значения другого поля |
| `LTE(&f.Price)` | Меньше или равно значению другого поля |
| `Decimal(2)` | Число ровно с 2 знаками после запятой |
| `DecimalBetween(2, 4)` | Число с 2–4 знаками после запятой |
| `MultipleOf(12)` | Число, кратное 12 |
| `Numeric`, `Integer`, `Boolean` | Число, целое число или логическое значение соответственно для поля типа `any` или `string` |

Правила размера `Min`, `Max`, `Between`, `Size` и правила сравнения выбирают единицу измерения по типу поля в Go. Для `string` они считают символы, для числа берут само значение, для slice и map считают элементы, а размер загруженного файла измеряют в килобайтах. Поэтому `rule.Max(100)` для заголовка разрешает до 100 символов, а для `int` допускает значение до 100. Правила принимают числа, отправленные как текст, например `"12"` из формы. Эта форма, например, принимает заказ на 1–100 единиц товара и необязательную оценку от 0 до 5:

```go
type StoreOrder struct {
	Quantity int      `json:"quantity"`
	Rating   *float64 `json:"rating"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(100)),
		rule.Field(&f.Rating, rule.Between(0, 5)),
	)
}
```

<a name="comparing-numeric-fields"></a>
`GT`, `GTE`, `LT` и `LTE` всегда принимают указатель на другое поле. Передать им числовой литерал нельзя. Для фиксированной границы используйте `Min`, `Max` или `Between`. Если другое поле отсутствует, сравнение даёт ошибку. Добавьте к этому полю `rule.Required`, если клиенты должны его отправлять:

```go
type PriceRange struct {
	Minimum int `json:"minimum"`
	Maximum int `json:"maximum"`
}

func (f *PriceRange) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Minimum, rule.Required, rule.Min(0)),
		rule.Field(&f.Maximum, rule.Required, rule.GTE(&f.Minimum)),
	)
}
```

<a name="decimal-places-and-multiples"></a>
#### Знаки после запятой и кратность

Правило `Decimal` считает знаки после запятой в записи пользователя. При `rule.Decimal(2)` значение `"12.50"` проходит проверку, а `"12"`, `"12.5"` и `"12.500"` — нет. Правило `MultipleOf` делит точно, без округления, характерного для чисел с плавающей точкой. Поэтому `rule.MultipleOf(0.01)` принимает `"19.99"`. Добавьте `rule.Min(0)`, если цена не может быть отрицательной:

```go
package products

import (
	"go.laravel.com/numeric"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreProduct struct {
	Price    numeric.Decimal `json:"price"`
	Quantity int             `json:"quantity"`
}

func (f *StoreProduct) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Price, rule.Required, rule.Decimal(2), rule.Min(0)),
		rule.Field(&f.Quantity, rule.Required, rule.MultipleOf(12)),
	)
}
```

Для денежных сумм и других величин, требующих точности, объявляйте поле с типом `numeric.Decimal` вместо `float64`. Метод `Validate` читает текст из формы и числа из JSON в `numeric.Decimal` без округления. Поле `float64` получает приближённое значение.

<a name="dates-and-times"></a>
### Даты и время

| Правило | Условие для значения |
| --- | --- |
| `Date` | Существующая календарная дата (например, `2024-02-29`) |
| `DateTime` | Метка времени с секундами и смещением относительно UTC (например, `2024-02-29T09:30:00Z`) |
| `DateFormat("02/01/2006")` | Текст в одном из указанных форматов |
| `Timezone` | Имя часового пояса (например, `America/Chicago`) |
| `After(&f.StartsOn)` | Позже даты или времени из другого поля либо заданного значения `date.Date` или `time.Time` |
| `AfterOrEqual(&f.StartsOn)` | Не раньше даты или времени из другого поля либо заданного значения `date.Date` или `time.Time` |
| `Before(&f.EndsOn)` | Раньше даты или времени из другого поля либо заданного значения `date.Date` или `time.Time` |
| `BeforeOrEqual(&f.EndsOn)` | Не позже даты или времени из другого поля либо заданного значения `date.Date` или `time.Time` |
| `DateEquals(&f.StartsOn)` | Совпадает с датой или временем из другого поля либо с заданным значением `date.Date` или `time.Time` |
| `AfterToday` | Дата позже сегодняшней |
| `TodayOrAfter` | Сегодняшняя дата или более поздняя |
| `BeforeToday` | Дата раньше сегодняшней |
| `TodayOrBefore` | Сегодняшняя дата или более ранняя |

HTML-поле `<input type="date">` отправляет дату в виде `2024-02-29`. Объявите поле с типом [`date.Date`](time.md#calendar-dates) из пакета `go.laravel.com/date`. Laravel проверит, что значение — существующая календарная дата, как и правило `Date`. Обработчик получит значение соответствующего типа:

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreBooking struct {
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsOn, rule.Required, rule.TodayOrAfter),
		rule.Field(&f.EndsOn, rule.Required, rule.AfterOrEqual(&f.StartsOn)),
	)
}
```

В этом примере гость может забронировать проживание с сегодняшнего дня или позже. Дата выезда может совпадать с датой заезда или быть позже неё. Laravel берёт сегодняшнюю дату по UTC из часов приложения и сравнивает даты с ней. Для пользователя в другом часовом поясе эта дата уже может быть завтрашней. В тесте можно изменить текущую дату через [`TravelTo`](testing.md#time-travel) тестового клиента.

Правило `Timezone` принимает имя из базы данных часовых поясов IANA, например `America/Chicago` или `UTC`. Объявите поле с типом `string` и передайте его значение в `time.LoadLocation`, когда нужно показать время в часовом поясе пользователя. Например, `date.TodayIn(r, loc)` возвращает текущую дату в этом поясе. Подробнее об этом в разделе [«Часовые пояса»](time.md#timezones) руководства по датам и времени.

<a name="date-times"></a>
#### Дата и время в одном значении

Правило `DateTime` требует метку времени в формате RFC 3339 с секундами и смещением относительно UTC (`2024-02-29T09:30:00Z` или `2024-02-29T09:30:00-05:00`). Поле `time.Time` само проверяет этот формат, как и правило `DateTime`, а обработчик получает указанный момент времени. Когда правило вроде `After` сравнивает две метки времени, оно сравнивает сами моменты с учётом смещений. Например, `2024-02-29T09:30:00-05:00` позже `2024-02-29T10:00:00Z`, потому что 9:30 в Нью-Йорке соответствует 14:30 по UTC:

```go
type StoreAppointment struct {
	StartsAt time.Time `json:"starts_at"`
	EndsAt   time.Time `json:"ends_at"`
}

func (f *StoreAppointment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsAt, rule.Required),
		rule.Field(&f.EndsAt, rule.Required, rule.After(&f.StartsAt)),
	)
}
```

> [!NOTE]
> HTML-поле `<input type="datetime-local">` отправляет время без смещения (например, `2024-02-29T09:30`), поэтому поле `time.Time` не сможет его прочитать. Объявите поле с типом `string` и правилом `rule.DateFormat("2006-01-02T15:04")`, а в обработчике разберите значение через `time.ParseInLocation` с выбранным часовым поясом.

<a name="date-formats"></a>
#### Форматы дат

Правила `Date` и `DateTime` принимают только стандартные форматы, в которых браузерные поля даты и большинство API отправляют значения (`2024-02-29`). Иногда даты приходят в другом формате. Например, пользователь может ввести дату рождения `29/02/2024` в обычное текстовое поле. Для таких полей используйте `DateFormat` с ожидаемым шаблоном в формате [`time.Parse`](https://pkg.go.dev/time#pkg-constants), например `02/01/2006`. Текст должен задавать существующую дату и точно соответствовать шаблону. Так, `02/01/2006` отклонит и `29/02/2023`, и `1/02/2024`.

Текст приходит в нестандартном формате, поэтому объявите поле с типом `string` и преобразуйте его значение в дату после валидации:

```go
package profile

import (
	"time"

	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateProfile struct {
	Birthday string `json:"birthday"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Birthday, rule.Required, rule.DateFormat("02/01/2006")),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	birthday, err := time.Parse("02/01/2006", form.Birthday)
	if err != nil {
		return web.Fail(err)
	}

	// Store the birthday...

	return web.Back()
}
```

Правила сравнения дат, в том числе `After` и `TodayOrAfter`, читают каждое поле в формате, заданном для него через `DateFormat`. Поэтому можно сравнивать и даты, которые приходят в нестандартном формате:

```go
type StoreBooking struct {
	StartsOn string `json:"starts_on"`
	EndsOn   string `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsOn, rule.Required, rule.DateFormat("02/01/2006")),
		rule.Field(&f.EndsOn, rule.Required, rule.DateFormat("02/01/2006"), rule.After(&f.StartsOn)),
	)
}
```

<a name="formats"></a>
### Форматы

| Правило | Условие для значения |
| --- | --- |
| `Email` | Адрес электронной почты |
| `URL` | URL со схемой `http` или `https` |
| `URLSchemes("https", "wss")` | URL с одной из указанных схем |
| `UUID` | UUID в формате с дефисами |
| `UUIDVersion(7)` | UUID версии 7 |
| `ULID` | Идентификатор ULID |
| `IP` | Адрес IPv4 или IPv6 |
| `IPv4` | Адрес IPv4 |
| `IPv6` | Адрес IPv6 |
| `MACAddress` | MAC-адрес |
| `HexColor` | Цвет в записи вида `#1e90ff` |
| `JSON` | Текст в формате JSON |
| `Base64` | Текст в формате Base64 с символами заполнения |
| `Regex("^[A-Z]{3}$")` | Текст соответствует шаблону |
| `NotRegex("(?i)admin")` | Текст не соответствует шаблону |

Например, эта форма проверяет адрес электронной почты контакта, необязательный адрес сайта и URL для callback, который должен использовать HTTPS:

```go
type UpdateContact struct {
	Email    string `json:"email"`
	Website  string `json:"website"`
	Callback string `json:"callback"`
}

func (f *UpdateContact) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Website, rule.URL),
		rule.Field(&f.Callback, rule.URLSchemes("https")),
	)
}
```

Для IP-адреса вместо правила `IP` можно объявить поле с типом `netip.Addr`. Laravel проверяет формат значения так же, как правило, и показывает то же сообщение об ошибке, если формат неверный. Обработчик получает уже разобранный адрес.

<a name="regular-expressions"></a>
#### Регулярные выражения

Шаблоны используют [синтаксис `regexp`](https://pkg.go.dev/regexp/syntax) из Go, без разделителей `/`. Шаблон может совпасть с любым фрагментом текста. Чтобы проверить значение целиком, ограничьте шаблон якорями `^` и `$`:

```go
rule.Field(&f.SKU, rule.Required, rule.Regex(`^[A-Z]{3}-[0-9]{4}$`))
```

Синтаксис `regexp` в Go не поддерживает проверки вперёд и назад и обратные ссылки.

<a name="presence-and-acceptance"></a>
### Наличие поля и согласие

| Правило | Условие для поля |
| --- | --- |
| `Required` | Присутствует и не пустое. Значения `0` и `false` проходят проверку |
| `Filled` | Не пустое, если присутствует |
| `Present` | Присутствует, даже если пустое |
| `Missing` | Отсутствует. Даже `null` не проходит проверку |
| `Prohibited` | Отсутствует или пустое |
| `Accepted` | Содержит `"yes"`, `"on"`, `"1"`, `1`, `true` или `"true"` |
| `Declined` | Содержит `"no"`, `"off"`, `"0"`, `0`, `false` или `"false"` |

Пустым значением считается `null`, пустой текст или пустой список. В отличие от остальных правил, эти проверяют и отсутствующие или пустые поля. Если поле не проходит такую проверку, Laravel пропускает следующие правила этого поля. Исключение — `Prohibited`. Если пользователь отправил запрещённое поле и его значение к тому же имеет неверный формат, он увидит обе ошибки. Правила, которые применяются только при выполнении условия, описаны в разделе [«Условные правила»](#conditional-rules).

Используйте `Accepted` для флажка, который пользователь должен установить, например чтобы принять условия использования. Браузер вообще не отправляет неотмеченный флажок, поэтому для необязательного флажка правило не нужно. Если он не отмечен, его поле типа `bool` равно `false`:

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email      string `json:"email"`
	Password   string `json:"password"`
	Terms      bool   `json:"terms"`
	Newsletter bool   `json:"newsletter"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
		rule.Field(&f.Terms, rule.Accepted),
	)
}
```

<a name="database-records"></a>
### Записи в базе данных

Правило `model.Unique` проверяет, что ни в одной строке таблицы [модели](models.md) ещё нет переданного значения, например slug или адреса электронной почты, которые уже заняты. Правило `model.Exists` проверяет, что переданное значение есть хотя бы в одной строке таблицы модели, например если пользователь выбрал категорию с таким ID:

```go
type StorePost struct {
	Slug       string  `json:"slug"`
	CategoryID int64   `json:"category_id"`
	TagIDs     []int64 `json:"tag_ids"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Slug, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.CategoryID, rule.Required, model.Exists[models.Category]()),
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}
```

Если не указать имя столбца, `model.Unique` проверит столбец, имя которого соответствует имени проверяемого поля (`slug` для `Slug`), а `model.Exists` — столбец `ID` модели (`id`). Если имена поля формы и столбца различаются, передайте имя столбца явно:

```go
rule.Field(&f.NewEmail, rule.Required, rule.Email, model.Unique[models.User]("email")),
rule.Field(&f.CategorySlug, rule.Required, model.Exists[models.Category]("slug")),
```

Оба правила сверяют имена столбцов с полями структуры модели. Опечатка в имени столбца сразу вызывает панику.

Для таблицы без модели передайте имя таблицы и имя столбца в `rule.Unique` или `rule.Exists`:

```go
rule.Field(&f.Slug, rule.Required, rule.Max(255), rule.Unique("posts", "slug")),
rule.Field(&f.CategoryID, rule.Required, rule.Exists("categories", "id")),
```

Обе пары правил обращаются к [базе данных](database.md) запроса и выполняют проверки внутри его транзакции, если она есть. Если значение не проходит проверку, пользователь видит сообщение вроде «Этот slug уже занят» или «Недопустимый ID выбранной категории».

Каждое правило проверяет одно значение. Чтобы проверить каждый ID в списке, поместите `model.Exists` внутрь `rule.Each`, как в примере с `TagIDs`. Так на каждый элемент приходится один запрос к базе данных, поэтому ограничьте размер списка через `rule.Max`.

При сравнении действуют правила сортировки столбца. Если правила сортировки столбца MySQL игнорируют регистр, поиск `Taylor@example.com` найдёт строку со значением `taylor@example.com`. PostgreSQL и SQLite сравнивают текст в точности. Чтобы привести поля к одному регистру до валидации и сохранения, например для адресов электронной почты, добавьте тег `transform:"lowercase"`, как описано в разделе [«Преобразование полей входных данных»](#transforming-input-fields). Если нужно сохранить регистр, в котором пользователь ввёл значение, например имя пользователя или отображаемое имя, и при этом в любой базе данных отклонять дубликаты с другим регистром, вызовите `IgnoreCase()` у `model.Unique` или `rule.Unique`:

```go
rule.Field(&f.Username, rule.Required, model.Unique[models.User]().IgnoreCase())
```

<a name="ignoring-a-row"></a>
#### Исключение строки из проверки

Когда пользователь обновляет профиль, его текущий адрес электронной почты уже есть в таблице `users`. Обычное правило `Unique` посчитает адрес занятым. Чтобы исключить из проверки конкретную модель или ID, используйте `Ignore`. В этом примере маршрут защищён [middleware `auth.Authenticate`](authentication.md#protecting-routes), поэтому метод `Rules` читает вошедшего пользователя из запроса и исключает его строку:

```go
package profile

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	user := r.User[models.User]()

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(user),
		),
	), nil
}
```

Метод `Ignore` у `model.Unique` принимает модель (значение или указатель) либо её ID напрямую и пропускает строку с этим ID в столбце идентификатора модели. У `rule.Unique` метод `Ignore` принимает ID и пропускает строку с этим значением в столбце `id`. То же касается страницы редактирования другой записи. На маршруте `PUT /teams/{team}` строка команды уже содержит её текущее имя, поэтому передайте в метод саму команду, как в [форме `RenameTeam`](#adding-rules-in-the-handler).

<a name="filtering-rows"></a>
#### Фильтрация строк

Иногда учитывать нужно только часть строк, например категории, которые ещё не попали в архив. Метод `Where` ограничивает правило `Unique` или `Exists` строками, у которых столбец содержит заданное значение. Если передать `nil`, правило учитывает строки, в которых в этом столбце стоит NULL. Например, это правило принимает только неархивированные категории:

```go
rule.Field(&f.CategoryID,
	rule.Required,
	model.Exists[models.Category]().Where("archived_at", nil),
)
```

Если условие нельзя выразить через `Where`, передайте в `WhereGroup` функцию, которая добавит его в [запрос к модели](models.md#filtering-models) (или в `*db.Query` для `rule.Unique` и `rule.Exists`). Laravel заключает условия в скобки, поэтому `OrWhere` остаётся внутри группы. Например, в методе `Rules`, который принимает запрос, это правило принимает публичную категорию или категорию, которой владеет пользователь:

```go
user := r.User[models.User]()

categories := model.Exists[models.Category]().WhereGroup(
	func(q *model.Builder[models.Category]) *model.Builder[models.Category] {
		return q.WhereEq("visibility", "public").OrWhereEq("owner_id", user.ID)
	},
)
```

Если для условия нужен параметр маршрута, сформируйте правила на основе запроса. Здесь адрес электронной почты для приглашения должен быть уникальным в пределах команды, указанной в маршруте, а не среди всех команд:

```go
package invitations

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreInvitation struct {
	Email string `json:"email"`
}

func (f *StoreInvitation) Rules(r *web.Request) (validation.Rules, error) {
	team, err := r.PathInt("team")
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.Member]().Where("team_id", team),
		),
	), nil
}

// POST /teams/{team}/invitations
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreInvitation]()
	if err != nil {
		return web.Fail(err)
	}

	// Send the invitation to form.Email...

	return web.Back()
}
```

<a name="passwords"></a>
### Пароли

Используйте `rule.Password` в формах, которые принимают новый пароль, например при регистрации или сбросе пароля:

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Password, hash.Password, rule.Confirmed),
	)
}
```

По умолчанию `rule.Password` требует не менее 8 символов. Чтобы задать требования к паролю для всего приложения в одном месте, укажите `Password` в `laravel.Options` в файле `bootstrap/app.go`:

```go
return laravel.Options{
	// ...
	Password: rule.Password.Min(8).Letters().MixedCase().Numbers(),
}
```

| Метод | Что требуется |
| --- | --- |
| `Min(8)` | Не менее 8 символов |
| `Max(64)` | Не более 64 символов |
| `Letters()` | Хотя бы одна буква |
| `MixedCase()` | Хотя бы одна заглавная и одна строчная буква |
| `Numbers()` | Хотя бы одна цифра |
| `Symbols()` | Хотя бы один специальный символ, знак пунктуации или пробел |

Если для конкретной формы нужны требования, отличные от общих настроек приложения, вызовите эти методы цепочкой прямо у правила `rule.Password` для нужного поля. Например, для пароля администратора можно потребовать 12 символов, среди которых должен быть хотя бы один специальный символ:

```go
rule.Field(&f.Password, rule.Required, rule.Password.Min(12).Symbols(), hash.Password, rule.Confirmed)
```

Если пароль не отвечает нескольким требованиям, для каждого из них возвращается своё сообщение. Вызовите `Message`, чтобы заменить их одним сообщением.

<a name="current-password"></a>
### Текущий пароль

Правило `auth.CurrentPassword` проверяет, что значение поля совпадает с паролем вошедшего пользователя. Используйте его в формах для смены пароля или адреса электронной почты пользователя:

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}
```

Если пароль неверен или форму отправляет гость, правило возвращает ошибку «Неверный пароль». Оно получает пользователя из сессии или через [guard запроса](authentication.md#stateless-authentication).

Добавляйте правило [`hash.Password`](hashing.md#password-length) для каждого нового пароля, как в этой форме. Оно ограничивает длину пароля 72 байтами, которые хеширует bcrypt.

<a name="files"></a>
### Файлы

Чтобы валидировать [загруженный файл](requests.md#files), объявите поле с типом `*web.Upload` и задайте ему правила для файлов. Тогда обработчик получит файл в структуре, прошедшей валидацию, и сможет его сохранить. Допустим, у вашей модели `User` есть столбец `avatar_path`:

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateProfile struct {
	Name   string      `json:"name"`
	Avatar *web.Upload `json:"avatar"`
	Resume *web.Upload `json:"resume"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
		rule.Field(&f.Resume, rule.Mimes("pdf"), rule.Max(10240)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"avatar_path": path}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если запрос не передал файл, поле `*web.Upload` равно `nil`, поэтому для необязательного поля `Resume` дополнительных правил не нужно. Для `<input type="file" name="photos[]" multiple>` объявите поле с типом `[]*web.Upload`. Правила вне `rule.Each` проверяют количество файлов, а правила внутри `rule.Each` проверяют каждый файл: `rule.Field(&f.Photos, rule.Max(5), rule.Each(rule.Image, rule.Max(5120)))`.

| Правило | Условие для поля |
| --- | --- |
| `File` | Загруженный файл |
| `Image` | Изображение в формате JPEG, PNG, GIF, BMP или WebP |
| `Mimes("pdf", "video/*")` | Файл одного из указанных типов. Тип задаётся расширением (`pdf`) или MIME-типом (`video/*` для любого видео) |
| `Extensions("csv")` | Файл с одним из указанных расширений в имени |
| `Min(10)` | Файл размером не менее 10 килобайт |
| `Max(2048)` | Файл размером не более 2 048 килобайт |

Правила `Image` и `Mimes` проверяют содержимое файла, независимо от имени файла и типа, который указал браузер. Поэтому исполняемый файл даже после переименования не пройдёт проверку `Image`. Файл SVG тоже не пройдёт проверку `Image`, поскольку SVG может содержать скрипты.

Правило `Extensions` проверяет только окончание имени файла (`.csv`) и поэтому не может определить, действительно ли файл `contacts.csv` имеет формат CSV. Если формат важен, используйте вместе `Extensions` и `Mimes`.

По умолчанию запрос не может превышать 16 МиБ и содержать больше 20 загружаемых файлов. Laravel отклонит форму, которая превышает эти ограничения, ещё до валидации. Чтобы принимать файлы большего размера на конкретном маршруте, смотрите раздел [«Ограничения запроса»](routing.md#request-limits) руководства по маршрутизации.

<a name="conditional-rules"></a>
## Условные правила

Некоторые поля важны только при определённом значении другого поля. Например, при доставке нужен адрес, а инструкции по самовывозу не нужны. Метод `Validate` заполняет структуру из запроса до вызова `Rules`, поэтому в `rule.When` можно передать любое условие на Go:

```go
type StoreShipment struct {
	Delivery    string `json:"delivery"`
	Address     string `json:"address"`
	PickupNotes string `json:"pickup_notes"`
}

func (f *StoreShipment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Delivery, rule.Required, rule.In("ship", "pickup")),
		rule.Field(&f.Address, rule.When(f.Delivery == "ship", rule.Required)),
		rule.Field(&f.PickupNotes, rule.When(f.Delivery == "ship", rule.Prohibited)),
	)
}
```

Правило `rule.When` применяет переданные правила только при `true` и пропускает их при `false`. В `rule.When` можно передать несколько правил, в том числе `rule.Bail` или `rule.Each`, и написать в качестве условия любое выражение на Go.

Метод `r.Bind` преобразует значения флажков формы (`"on"`, `"yes"`, `"1"`) и логические значения JSON в поля типа `bool`. Поэтому поле флажка можно проверить напрямую через `rule.When(f.Gift, rule.Required)`. Чтобы узнать, отправлено ли поле вообще, объявите его с типом [`validation.Sometimes`](#fields-a-request-may-leave-out) и проверьте `f.Email.Present`. Если поле находится в необязательной вложенной структуре, на которую ссылается указатель, сначала убедитесь, что указатель не равен `nil`:

```go
rule.Field(&f.Phone,
	rule.When(f.Billing != nil && f.Billing.Country == "US", rule.Required),
)
```

<a name="nested-objects"></a>
## Вложенные объекты

Иногда в запросе связанные поля собраны во вложенный объект. Например, при оформлении заказа это могут быть адрес доставки и адрес для выставления счёта. Клиент JSON отправляет каждый адрес как объект (`{"shipping": {"city": "Chicago"}}`), а HTML-форма задаёт имена полей адреса с помощью квадратных скобок (`<input name="shipping[city]">`). Laravel читает данные из обоих форматов в одну и ту же структуру.

Чтобы валидировать вложенный объект, объявите его отдельной структурой со своим методом `Rules`. Laravel проверяет каждый `Address` внутри формы по правилам адреса и также выполняет метод `Rules` самой формы:

```go
type Checkout struct {
	Email    string   `json:"email"`
	Shipping Address  `json:"shipping"`
	Billing  *Address `json:"billing"`
}

func (c *Checkout) Rules() validation.Rules {
	return validation.For(c,
		rule.Field(&c.Email, rule.Required, rule.Email),
	)
}

type Address struct {
	Street  string `json:"street"`
	City    string `json:"city"`
	Country string `json:"country"`
	State   string `json:"state"`
}

func (a *Address) Rules() validation.Rules {
	return validation.For(a,
		rule.Field(&a.Street, rule.Required, rule.Max(255)),
		rule.Field(&a.City, rule.Required),
		rule.Field(&a.Country, rule.Required, rule.Size(2)),
		rule.Field(&a.State, rule.When(a.Country == "US", rule.Required)),
	)
}
```

Если в адресе доставки не указан город, Laravel сообщит об ошибке под ключом `shipping.city`, и форма сможет показать её рядом с нужным полем. Laravel вызывает метод `Rules` структуры `Address` для каждого адреса, полученного из запроса, поэтому условие `a.Country == "US"` проверяет страну именно этого адреса. Поле `Billing` — указатель. Покупатель может не указывать отдельный адрес для счёта, и тогда счёт выставят по адресу доставки. Если запрос всё же содержит адрес для счёта, Laravel проверяет его по тем же правилам `Address`.

<a name="validating-lists"></a>
## Валидация списков

Многие формы отправляют списки, например позиции заказа или теги поста. Если slice состоит из структур со своим методом `Rules`, как в `[]OrderItem`, Laravel проверяет каждый элемент по правилам этой структуры. Для списка строк, чисел или других отдельных значений поместите правила для каждого элемента внутрь `rule.Each`:

```go
type StoreOrder struct {
	Items []OrderItem `json:"items"`
	Tags  []string    `json:"tags"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Items, rule.Required, rule.Max(50)),
		rule.Field(&f.Tags,
			rule.Max(10),
			rule.Each(rule.Required, rule.Max(50), rule.Distinct),
		),
	)
}

type OrderItem struct {
	ProductID int64   `json:"product_id"`
	Quantity  int     `json:"quantity"`
	Price     float64 `json:"price"`
	Cost      float64 `json:"cost"`
}

func (i *OrderItem) Rules() validation.Rules {
	return validation.For(i,
		rule.Field(&i.ProductID, rule.Required, model.Exists[models.Product]()),
		rule.Field(&i.Quantity, rule.Required, rule.Between(1, 99)),
		rule.Field(&i.Price, rule.GT(&i.Cost)),
	)
}
```

Правила вне `rule.Each` относятся к списку целиком. Так, `rule.Max(10)` ограничивает число тегов, а `rule.Required` отклонит пустой список. Ошибки элементов Laravel сообщает под ключами с точками и индексом элемента, например `items.2.quantity` для количества в третьей позиции или `tags.3` для четвёртого тега. Формы отправляют списки с помощью квадратных скобок (`tags[]=go` или `items[0][quantity]=2`), а клиенты JSON отправляют массивы.

Правило `GT(&i.Cost)` в `OrderItem` сравнивает цену каждой позиции с себестоимостью этой же позиции.

| Правило | Условие для списка |
| --- | --- |
| `Min(1)` | Содержит не менее 1 элемента |
| `Max(10)` | Содержит не более 10 элементов |
| `Distinct` | Не содержит повторяющихся элементов, если правило используется внутри `rule.Each` |
| `Contains("editor")` | Содержит все перечисленные значения |
| `DoesntContain("admin")` | Не содержит ни одного из перечисленных значений |
| `List` | Имеет ключи `0`, `1`, `2` и так далее по порядку |
| `AllowedKeys("theme", "locale")` | Это map, в которой все ключи входят в указанный набор |
| `RequiredKeys("theme")` | Это map, в которой есть все указанные ключи |

Например, настройки пользователя могут прийти в виде map. Приложению незачем сохранять неизвестные ключи, а тема нужна каждому пользователю. Правило `AllowedKeys` отклоняет неожиданные ключи, а `RequiredKeys` требует наличия определённых ключей:

```go
type UpdatePreferences struct {
	Preferences map[string]string `json:"preferences"`
}

func (f *UpdatePreferences) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Preferences,
			rule.Required,
			rule.AllowedKeys("theme", "locale"),
			rule.RequiredKeys("theme"),
		),
	)
}
```

Данные `{"preferences": {"theme": "dark"}}` проходят проверку. Ключ `admin` не пройдёт проверку `AllowedKeys`, а если отправить только `locale`, не пройдёт проверка `RequiredKeys`. Чтобы валидировать каждое значение в map, примените `rule.Each` к полю с map так же, как к полю со slice.

<a name="contains-and-distinct"></a>
### Наличие элементов и отсутствие повторов

Правила `Contains`, `DoesntContain` и `Distinct` проверяют точное совпадение элементов. Текст сравнивается с учётом регистра, а `1` и `"1"` считаются разными значениями, поэтому проверка `rule.Contains("1")` не считает число `1` из JSON совпадением. Правило `Distinct` сообщает об ошибке для каждого элемента, у которого есть повтор. Поэтому для `["member", "owner", "member"]` ошибки появятся под ключами `roles.0` и `roles.2`:

```go
type UpdateRoles struct {
	Roles []string `json:"roles"`
}

func (f *UpdateRoles) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Roles,
			rule.Required,
			rule.Contains("member"),
			rule.DoesntContain("owner"),
			rule.Each(rule.Distinct),
		),
	)
}
```

<a name="custom-messages-and-labels"></a>
## Свои сообщения и названия полей

Для каждого встроенного правила предусмотрено сообщение на английском, в которое подставляется имя поля, например сообщение о том, что поле email обязательно. Чтобы в сообщениях отображалось другое название, например «адрес электронной почты» вместо «email», добавьте вызов `Label` в цепочку после `rule.Field`. Чтобы заменить сообщение правила, вызовите `Message` у самого правила:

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

Если адрес не указан, сообщение теперь будет «Введите ваш адрес электронной почты». Если адрес неверный, сообщение будет «Поле „адрес электронной почты“ должно содержать действительный адрес электронной почты». Название меняет только текст сообщения. Ключ поля в `errors` остаётся прежним. Чтобы показывать сообщения и названия полей на языках пользователей, добавьте их переводы, как описано в [руководстве по локализации](localization.md#validation-messages).

Если в сообщении правила упоминается другое поле, в него подставляется и название этого поля. Например, если у `StartsOn` задано `Label("arrival date")`, а у `EndsOn` — `Label("departure date")`, правило `After(&f.StartsOn)` для поля `EndsOn` при ошибке выдаст сообщение «Дата выезда должна быть позже даты заезда».

Для списка, который проверяется через `rule.Each`, вызовите `Label` у `rule.Each`, а `Message` — у правил для отдельных элементов:

```go
type StoreArticle struct {
	Tags []string `json:"tags"`
}

func (f *StoreArticle) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Tags,
			rule.Max(10).Message("Choose at most :max tags."),
			rule.Each(
				rule.Required.Message("Tag #:position can't be blank."),
				rule.Distinct.Message("Tag #:position is listed twice."),
			).Label("tag"),
		),
	)
}
```

В сообщениях можно использовать следующие подстановочные параметры:

| Подстановочный параметр | Значение |
| --- | --- |
| `:attribute` | Название поля |
| `:Attribute`, `:ATTRIBUTE` | Название поля с первой буквой в верхнем регистре или целиком в верхнем регистре |
| `:min`, `:max`, `:size`, `:value`, `:digits`, `:decimal` | Ограничение, заданное правилом |
| `:other`, `:date` | Название поля, с которым правило сравнивает значение |
| `:values` | Значения, с которыми правило сравнивает поле |
| `:format` | Шаблон формата для `DateFormat` |
| `:unexpected` | Ключи, которые отклонило правило `AllowedKeys` |
| `:index`, `:position` | Индекс элемента списка с отсчётом от 0 или его порядковый номер с отсчётом от 1 |

Даже если у поля нет правил, Laravel проверяет, подходит ли значение по типу. Например, поле `int` отклоняет `"two"`, а поле `date.Date` — текст, который не задаёт допустимую дату. Чтобы заменить сообщение для этой проверки, вызовите `Invalid` у `rule.Field` (или у `rule.Each` для элементов списка):

```go
type StoreTickets struct {
	Quantity int `json:"quantity"`
}

func (f *StoreTickets) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity).Invalid("Enter a whole number of tickets."),
	)
}
```

Метод `Invalid` заменяет только сообщение о том, что значение не подходит по типу поля. Заданные для поля правила, такие как `Required` или `Max`, при ошибке по-прежнему возвращают свои сообщения.

<a name="custom-rules"></a>
## Свои правила

Если встроенных правил не хватает для проверки, напишите своё. Правилом может быть любой тип с методом `Validate(ctx context.Context, field validation.Field) error`. Чтобы принять значение, верните `nil`, а чтобы отклонить его, верните результат `field.Fail` с сообщением. Затем добавьте правило к форме так же, как встроенное. Регистрировать его нигде не нужно:

```go
package rules

import (
	"context"
	"strings"

	"go.laravel.com/validation"
)

type Slug struct{}

func (Slug) Validate(ctx context.Context, field validation.Field) error {
	slug := field.String()
	if slug == "" || strings.Trim(slug, "abcdefghijklmnopqrstuvwxyz0123456789-") != "" {
		return field.Fail("The :attribute field must be a slug.")
	}

	return nil
}
```

```go
rule.Field(&f.Slug, rule.Required, rule.Max(100), rules.Slug{})
```

Если проверка нужна только одной форме, её можно написать на месте. Вызов `rule.Func` превращает функцию в правило:

```go
rule.Field(&f.Username, rule.Func(func(ctx context.Context, field validation.Field) error {
	if field.String() == "admin" {
		return field.Fail("The :attribute is reserved.")
	}

	return nil
}))
```

Тип `validation.Field` даёт правилу данные для проверки:

- `Value` — значение поля в заполненной структуре Go, `validation.File` для загруженного файла или `nil`, если поле отсутствует или равно `null`. Если правило работает с несколькими типами полей, значение можно также прочитать через `String`, `Number` или `File`.
- `Path` — путь к полю, например `items.7.slug`.
- `Other("country")` возвращает другое поле той же структуры. В [правилах вложенной структуры](#nested-objects) вызов `Other("country")` читает страну того же адреса. Чтобы обратиться к полю вложенного объекта, укажите путь через точку, как в `Other("shipping.country")`.
- `Rules()` возвращает правила, заданные для поля.
- `Input()` возвращает все входные данные запроса. Так можно прочитать поле за пределами текущей структуры, например `currency` верхнего уровня из правил позиции заказа.

В сообщении `Fail` можно использовать `:attribute` для названия поля, а для элемента списка — `:index` и `:position`. Чтобы заменить сообщение своего правила для конкретного поля, оберните правило в `rule.Message(rules.Slug{}, "Choose a valid :attribute.")`. Чтобы добавить собственные подстановочные параметры, верните `*validation.Failure`, у которого `Replace` задаёт значения для подстановки:

```go
return &validation.Failure{
	Rule:    "slug",
	Message: "The :attribute may only hold :allowed.",
	Replace: map[string]string{"allowed": "lowercase letters, numbers, and dashes"},
}
```

Как и встроенные правила, своё правило пропускает поле, если оно отсутствует, содержит пустой текст или равно `null`. Чтобы проверять и такие значения, добавьте правилу метод `Implicit() bool`, который возвращает `true`.

<a name="querying-the-database"></a>
### Запросы к базе данных

Правило получает контекст запроса, поэтому может обратиться к базе данных или вызвать другой сервис. Например, это правило принимает код купона, если такой купон существует и его срок действия ещё не истёк:

```go
package rules

import (
	"context"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/validation"
)

type ValidCoupon struct{}

func (ValidCoupon) Validate(ctx context.Context, field validation.Field) error {
	exists, err := db.Table("coupons").
		WhereEq("code", field.String()).
		WhereGt("expires_at", date.Now(ctx)).
		Exists(ctx)
	if err != nil {
		return err
	}

	if !exists {
		return field.Fail("The :attribute isn't a valid coupon.")
	}

	return nil
}
```

Функция `db.Table` обращается к базе данных запроса и выполняет проверку внутри его транзакции, если она есть. Ставьте первыми правила, требующие меньше ресурсов, и добавьте `rule.Bail`, чтобы до запроса к базе данных доходили только данные, прошедшие предыдущие проверки. Любую ошибку, полученную не из `field.Fail`, например ошибку запроса к базе данных, возвращайте без изменений. Она остановит валидацию и попадёт в обработчик ошибок, минуя список ошибок поля.

<a name="validating-data-without-a-request"></a>
## Валидация данных без запроса

Чтобы валидировать данные, полученные без HTTP-запроса, например строки CSV-файла, который импортирует консольная команда, заполните структуру и передайте указатель на неё в `validation.Validate`. Функция читает поля структуры напрямую и вызывает её метод `Rules`, как `r.Validate` для формы. Правила `Unique` и `Exists` обращаются к базе данных из контекста `ctx`:

```go
package imports

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type ImportedUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *ImportedUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
	)
}

func checkRow(ctx context.Context, row []string) (ImportedUser, validation.Errors, error) {
	user := ImportedUser{
		Name:  row[0],
		Email: row[1],
	}

	failed, err := validation.Validate(ctx, &user)

	return user, failed, err
}
```

Если у структуры нет метода `Rules` или вы хотите применить отдельный набор правил для этого вызова, передайте аргументы `rule.Field` напрямую в `validation.Validate`:

```go
failed, err := validation.Validate(ctx, &user,
	rule.Field(&user.Name, rule.Required, rule.Max(255)),
	rule.Field(&user.Email, rule.Required, rule.Email, model.Unique[models.User]()),
)
```

Функция `Validate` возвращает поля, которые не прошли проверку, в порядке их объявления в структуре. Если строка прошла проверку, она возвращает пустой список. Если `err` содержит ошибку, правило не смогло завершить проверку, например из-за сбоя запроса к базе данных, а не из-за неверных данных. Когда валидация идёт без данных запроса, правило `rule.Required` считает отсутствующими нулевые значения, например пустую строку, указатель или slice со значением `nil` либо нулевое значение `time.Time`.

Чтобы посмотреть ошибки в консольной команде или фоновом job, переберите результат `failed.All`. Вы получите каждое поле и его сообщения по порядку. Чтобы прочитать сообщения для одного поля, вызовите `failed.Messages`:

```go
if err != nil {
	return err
}

for field, messages := range failed.All() {
	for _, message := range messages {
		fmt.Printf("%s: %s\n", field, message)
	}
}

emailErrors := failed.Messages("email")
```

Если вы вызываете `validation.Validate` в обработчике HTTP, передайте `r` как контекст и верните ошибки валидации через `web.InvalidErrors`. Laravel перенаправит браузер обратно к форме с ошибками, а клиенту API вернёт JSON-ответ с кодом `422` и списком ошибок:

```go
func Import(r *web.Request) *web.Response {
	user := ImportedUser{
		Name:  "Taylor",
		Email: "not-an-email",
	}

	failed, err := validation.Validate(r, &user)
	if err != nil {
		return web.Fail(err)
	}

	if len(failed) > 0 {
		return web.InvalidErrors(failed)
	}

	// Store the user...

	return web.RedirectRoute("users.index")
}
```

<a name="testing"></a>
## Тестирование

У ответов тестового клиента есть assertion для проверки ошибок валидации. Они читают ошибки из JSON-ответа или из сессии после перенаправления:

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestAPostNeedsATitle(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/posts", map[string]any{"title": "", "body": "Hello, world."}).
		AssertStatus(422).
		AssertInvalid("title").
		AssertInvalidMessage("title", "is required").
		AssertValid("body")
}
```

Метод `AssertInvalidMessage` проверяет, что хотя бы одно сообщение для поля содержит заданный текст. Вызов `AssertValid()` без списка полей проверяет, что ошибок вообще не было. Если на странице [несколько форм](#pages-with-several-forms), проверяйте ошибки в именованном наборе через `AssertInvalidIn("login", "email")`, `AssertInvalidMessageIn` и `AssertValidIn`.

Если форма в браузере не проходит валидацию, Laravel возвращает пользователя на страницу, с которой форму отправили. Чтобы протестировать форму, при отправке запроса укажите эту страницу через `From`, затем проверьте перенаправление, ошибки и входные данные, которые Laravel временно сохранил в сессии:

```go
import "net/url"

client.From("/posts/create").
	Post("/posts", url.Values{"title": {""}, "body": {"Hello, world."}}).
	AssertRedirectBackWithErrors("title").
	AssertSessionHasInput("body", "Hello, world.")
```

Подробнее об этом в разделе [«Перенаправление на предыдущую страницу»](testing.md#redirecting-back) руководства по тестированию.
