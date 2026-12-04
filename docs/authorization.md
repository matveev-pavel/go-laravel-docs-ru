# Авторизация

- [Введение](#introduction)
- [Как писать policy](#writing-policies)
    - [Ответы policy](#denying-with-a-message)
    - [Проверки прав без записи](#abilities-without-a-record)
    - [Гости](#guests)
    - [Полный доступ для администраторов](#allowing-administrators-everything)
    - [Проверки прав с запросом к базе данных](#abilities-that-query-the-database)
- [Проверка прав](#checking-abilities)
    - [Передача дополнительных аргументов](#passing-more-arguments)
    - [Авторизация запроса через форму](#authorizing-a-form)
    - [Проверка прав для других типов](#checking-types-other-than-users)
- [Передача прав на фронтенд](#sharing-abilities-with-the-frontend)
    - [В представлениях](#sharing-abilities-in-views)
    - [С Inertia](#sharing-abilities-with-inertia)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

[Аутентификация](authentication.md) устанавливает личность текущего пользователя. Авторизация определяет, какие действия ему разрешены. Например, в приложении для блога опубликованный пост может прочитать любой пользователь, а отредактировать или удалить его может только автор.

В Laravel правила авторизации сгруппированы в policy. В каждой policy есть отдельная функция для каждого действия, например для обновления или удаления поста. Она возвращает функцию `auth.Ability`, которая проверяет, разрешено ли действие конкретному пользователю. При проверке права вы вызываете саму функцию из policy, поэтому опечатку в имени функции или запись неверного типа компилятор обнаружит при сборке приложения:

```go
if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
	return web.Fail(err)
}
```

<a name="writing-policies"></a>
## Как писать policy

Разместите все policy в пакете `policies` и выделите отдельный файл для каждой модели. Каждая функция принимает записи, нужные для проверки права, и возвращает `auth.Ability`. Эта функция получает контекст и вошедшего пользователя. Если действие разрешено, она возвращает `nil`, иначе — ошибку отказа.

Допустим, каждая запись модели `Post` хранит `UserID` автора. Эта policy в `policies/post.go` разрешает обновлять или удалять пост только его автору:

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

`auth.Allow` возвращает `nil`, если переданное условие истинно, и ошибку отказа в остальных случаях. Регистрировать ничего не нужно. Достаточно импортировать пакет `policies` везде, где вы проверяете права.

Назовите каждую функцию по действию, которое она разрешает, и по модели, к которой оно относится. Обычно используют имена `ViewAnyPost`, `ViewPost`, `CreatePost`, `UpdatePost`, `DeletePost`, `RestorePost` и `ForceDeletePost`. Можно добавить любую проверку прав, которая нужна приложению.

Policy состоит из обычных функций. Если в нескольких из них проверяется одно и то же условие, вынесите его в общий неэкспортируемый helper в том же файле:

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func ownsPost(user *models.User, post *models.Post) bool {
	return user.ID == post.UserID
}
```

<a name="denying-with-a-message"></a>
### Ответы policy

Если `auth.Allow` запрещает действие, пользователь получает ответ с кодом `403` и сообщением по умолчанию «Это действие не разрешено». Чтобы вернуть своё сообщение об отказе, верните результат `auth.Deny` с этим сообщением. Если действие разрешено, верните `nil`:

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		return nil
	}
}
```

Если нужно скрыть от пользователей без права доступа сам факт существования записи (например, закрытого проекта другой команды), верните `auth.DenyAsNotFound()`. Тогда ответ придёт с кодом `404` вместо `403`:

```go
func ViewProject(project *models.Project) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.TeamID != project.TeamID {
			return auth.DenyAsNotFound()
		}

		return nil
	}
}
```

Если нужен совсем другой код состояния HTTP, вызовите `auth.DenyWithStatus`. Ответ будет содержать этот код и соответствующий ему стандартный текст, например «Не авторизован» для `401`:

```go
return auth.DenyWithStatus(401)
```

<a name="abilities-without-a-record"></a>
### Проверки прав без записи

Для некоторых действий, например создания поста, записи ещё нет. Функции проверки прав на такие действия вызываются без аргументов. Эта функция разрешает создавать посты пользователям, которые подтвердили адрес электронной почты:

```go
func CreatePost() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.EmailVerifiedAt != nil)
	}
}
```

Проверки прав, которые не относятся к конкретной модели, вынесите в отдельный файл, например в `policies/admin.go`. К таким проверкам относится доступ к дашборду администратора. Допустим, у пользователей есть поле `IsAdmin`:

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func ViewAdminDashboard() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.IsAdmin)
	}
}
```

<a name="guests"></a>
### Гости

По умолчанию Laravel отказывает гостю, не вызывая `auth.Ability`, поэтому эта функция всегда получает пользователя. Если вы хотите сами решать, что разрешено гостям, верните `auth.GuestAbility`. Она получает `nil` для посетителя, который не вошёл в систему. Допустим, у постов есть поле `Published`. Тогда опубликованный пост может просмотреть любой посетитель, а черновик — только его автор:

```go
func ViewPost(post *models.Post) auth.GuestAbility[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(post.Published || user != nil && user.ID == post.UserID)
	}
}
```

<a name="allowing-administrators-everything"></a>
### Полный доступ для администраторов

Иногда администраторам разрешены все действия, которые охватывает policy. Чтобы не проверять `IsAdmin` в каждой функции, напишите в том же файле обёртку с этой проверкой. Оберните ею каждую проверку права на действие, которое администратору разрешено всегда:

```go
func orAdmin(ability auth.Ability[models.User]) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.IsAdmin {
			return nil
		}

		return ability(ctx, user)
	}
}

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return orAdmin(func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	})
}
```

Обёртка выполняется первой. У неё три варианта:

- Вернуть `nil`, чтобы сразу разрешить действие без вызова обёрнутой функции.
- Вернуть ошибку отказа, например `auth.Deny("Your account is suspended.")` для пользователя с заблокированной учётной записью, чтобы сразу запретить действие.
- Вызвать обёрнутую функцию, чтобы она решила, разрешено ли действие.

Laravel отказывает гостям до вызова `auth.Ability`, поэтому `orAdmin` никогда не получает `nil` вместо пользователя. Для `auth.GuestAbility` нужна отдельная обёртка, которая сначала проверяет, не равен ли пользователь `nil`.

Если администраторам разрешено всё, кроме нескольких действий, например удаления постов без возможности восстановления, оставьте проверки прав на эти действия без `orAdmin`:

```go
func ForceDeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

<a name="abilities-that-query-the-database"></a>
### Проверки прав с запросом к базе данных

Каждая проверка прав получает контекст запроса `context.Context`. Поэтому policy может обращаться к базе данных, получать текущее время или вызывать сервисы приложения без изменения сигнатуры её функции-конструктора. Например, эта policy разрешает автору удалить пост, только если у поста нет комментариев:

```go
package policies

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"

	"app/models"
)

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		commented, err := model.Query[models.Comment]().Where("post_id", "=", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		if commented {
			return auth.Deny("You can't delete a post with comments.")
		}

		return nil
	}
}
```

Проверяйте это право через `auth.Authorize(r, policies.DeletePost(&post))` так же, как и права из любой другой policy. Если при проверке возникнет другая ошибка, например сбой запроса к базе данных, Laravel ответит серверной ошибкой с кодом `500` вместо отказа в доступе.

<a name="checking-abilities"></a>
## Проверка прав

Когда policy готова, проверяйте права в обработчиках через `auth.Authorize` или `auth.Can`. Передавайте им запрос и результат вызова функции из policy.

В этом примере обработчики находят пост через [`model.FromRoute`](models.md#finding-a-model-from-a-route). Страница редактирования доступна только пользователю, которому разрешено обновлять пост. Страница самого поста сообщает фронтенду, нужно ли показать кнопку **Удалить**:

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

func Edit(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Edit", inertia.Props{"post": post})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	canDelete, err := auth.Can(r, policies.DeletePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post, "canDelete": canDelete})
}
```

`auth.Authorize` возвращает `nil`, если действие разрешено, и ошибку отказа, если запрещено. Передайте эту ошибку в `web.Fail`, чтобы вернуть ответ с [кодом состояния и сообщением об отказе](#denying-with-a-message). `auth.Can` возвращает `bool`, по которому можно выбрать дальнейшее действие. Она возвращает ошибку только при неожиданном сбое, например при ошибке запроса к базе данных. При отказе ошибки нет.

Если для проверки не нужна запись, как в случае `CreatePost`, вызовите функцию из policy без аргументов:

```go
func Create(r *web.Request) *web.Response {
	if err := auth.Authorize(r, policies.CreatePost()); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Create")
}
```

Обе функции извлекают пользователя из контекста, как и [`auth.User`](authentication.md#retrieving-the-logged-in-user), поэтому на маршрутах, доступных гостям, они работают так же. Для гостя `auth.Authorize` возвращает отказ с кодом `403`, а `auth.Can` возвращает `false`, если только проверка не использует [`GuestAbility`](#guests). Функция, вызванная из обработчика, тоже может проверить право, используя полученный `ctx`, например `auth.Authorize(ctx, policies.UpdatePost(&post))`.

<a name="passing-more-arguments"></a>
### Передача дополнительных аргументов

Функция из policy может принимать столько записей, сколько нужно для проверки. Допустим, автор может перенести пост в категорию `Category`, только если она не заблокирована:

```go
func MovePost(post *models.Post, category *models.Category) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID && !category.Locked)
	}
}
```

При проверке передавайте записи в том порядке, в котором их принимает функция:

```go
if err := auth.Authorize(r, policies.MovePost(&post, &category)); err != nil {
	return web.Fail(err)
}
```

<a name="authorizing-a-form"></a>
### Авторизация запроса через форму

[Тип формы](validation.md#authorizing-the-request) может сам авторизовать входящий запрос. Тогда все обработчики, которые валидируют форму, выполняют одну и ту же проверку прав без отдельного вызова `auth.Authorize`. Добавьте типу формы метод `Authorize`. Если для проверки нужна модель, например пост на маршруте `/posts/{post}`, получите модель из маршрута и верните результат `auth.Authorize`:

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

type UpdatePost struct {
	Title string `json:"title"`
}

func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}

func (f *UpdatePost) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Title, rule.Required, rule.Max(255)))
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePost]()
	if err != nil {
		return web.Fail(err)
	}

	// Only users who may update the post get here, with a valid form.Title...

	return web.Redirect("/posts/" + r.PathValue("post"))
}
```

`r.Validate` вызывает `Authorize` для текущего пользователя до валидации входных данных. Пользователь, которому нельзя обновлять пост, получит ответ об отказе в доступе вместо ошибок валидации.

<a name="checking-types-other-than-users"></a>
### Проверка прав для других типов

Проверку можно выполнять для другого типа, помимо пользователя. Например, у команды тариф ограничивает число проектов. В функции проверки укажите тип команды вместо типа пользователя:

```go
func CreateProject() auth.Ability[models.Team] {
	return func(_ context.Context, team *models.Team) error {
		return auth.Allow(team.ProjectsCount < team.ProjectLimit)
	}
}
```

`auth.Authorize` и `auth.Can` проверяют права только вошедшего пользователя. Чтобы проверить права команды, передайте её в `auth.AuthorizeFor`. При отказе функция вернёт ошибку, из которой формируется ответ с кодом `403` и сообщением об отказе. Если передать `nil` вместо проверяемого субъекта, функция выполнит проверку как для гостя. Вот обработчик маршрута `/teams/{team}/projects`:

```go
func Store(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r, "team")
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.AuthorizeFor(r, &team, policies.CreateProject()); err != nil {
		return web.Fail(err)
	}

	// ...
}
```

Если вам нужен `bool`, вызовите `auth.Allows(r, &team, policies.CreateProject())`. Обе функции позволяют проверять права и у других пользователей, например у каждого участника команды.

Вне обработчика также используйте `auth.AuthorizeFor`, чтобы проверить права пользователя, переданного в качестве аргумента. Так проверка сработает в job и командах, как и в обработчиках:

```go
func Publish(ctx context.Context, author *models.User, post *models.Post) error {
	if err := auth.AuthorizeFor(ctx, author, policies.UpdatePost(post)); err != nil {
		return err
	}

	return model.Update(ctx, post, db.Values{"published_at": date.Now(ctx)})
}
```

<a name="sharing-abilities-with-the-frontend"></a>
## Передача прав на фронтенд

Странице часто нужно знать, какие действия разрешены пользователю. Например, кнопку **Редактировать** нужно скрыть от тех, кому запрещено редактирование. Проверьте права на сервере и передайте результаты в представления или на страницы Inertia.

<a name="sharing-abilities-in-views"></a>
### В представлениях

В [представлении](views.md), которое рендерится на сервере, передайте функцию проверки в `can` там, где выводится кнопка. `cannot` проверяет обратное условие. Представление может вызывать только те функции, которые вы ему предоставили. Добавьте функции из policy в `ViewFuncs` в `bootstrap/app.go`, как показано в разделе [о пользователях и проверке прав](templates.md#users-and-abilities) руководства по шаблонам. Затем используйте результат проверки как условие в шаблоне:

```html
{{if can (updatePost .Post)}}
    <a href="{{route "posts.edit" "post" .Post.ID}}">Edit</a>
{{end}}
```

<a name="sharing-abilities-with-inertia"></a>
### С Inertia

Если вы используете [Inertia](inertia.md), проверьте права в обработчике и передайте результаты в props:

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	canUpdate, err := auth.Can(r, policies.UpdatePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	canDelete, err := auth.Can(r, policies.DeletePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{
		"post": post,
		"can":  map[string]bool{"update": canUpdate, "delete": canDelete},
	})
}
```

Если результат проверки нужен каждой странице, например чтобы знать, может ли пользователь создавать посты, верните его из функции [`share`](inertia.md#shared-data) в middleware Inertia в файле `bootstrap/app.go`. Ключ с точками добавляет данные в общий объект `auth` рядом с `auth.user`:

```go
func share(r *web.Request) (inertia.Props, error) {
	canCreatePosts, err := auth.Can(r, policies.CreatePost())
	if err != nil {
		return nil, err
	}

	return inertia.Props{
		"name":                         config.From(r).App.Name,
		"auth.user":                    models.CurrentUser(r),
		"auth.permissions.post.create": canCreatePosts,
	}, nil
}
```

Скрытая кнопка не защищает endpoint, поэтому обработчик действия всё равно должен вызывать `auth.Authorize`.

<a name="testing"></a>
## Тестирование

Чтобы проверить авторизацию в обработчике, отправьте запросы от разных пользователей через [`ActingAs`](authentication.md#testing) и проверьте каждый ответ. В этом тесте предполагается, что `UpdatePost` работает так, как показано в разделе [«Ответы policy»](#denying-with-a-message):

```go
package feature_test

import (
	"strconv"
	"testing"

	"go.laravel.com/model"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestOnlyTheAuthorMayUpdateAPost(t *testing.T) {
	client := tests.New(t)
	author := client.Create(factories.User)
	other := client.Create(factories.User)

	post := models.Post{UserID: author.ID, Title: "Hello", Published: true}
	if err := model.Create(client.Context(), &post); err != nil {
		t.Fatal(err)
	}

	path := "/posts/" + strconv.FormatInt(post.ID, 10)

	client.ActingAs(&other).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertForbidden().
		AssertJSONPath("message", "You do not own this post.")

	client.ActingAs(&author).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertRedirect(path)
}
```

Проверка права — обычная функция, поэтому в модульном тесте её можно вызвать напрямую с записями, созданными в самом тесте (`policies.UpdatePost(&post)(t.Context(), &user)`). Обёртка вроде `orAdmin` выполняется и при прямом вызове.
