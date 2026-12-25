# Руководство по обновлению

В этом руководстве собраны несовместимые изменения API, изменения поведения по умолчанию и важные миграции между релизами Laravel для Go (`go.laravel.com`).

Если вы обновляетесь сразу на несколько версий, выполните указания для каждой версии после текущей, включая целевую. Двигайтесь от самой ранней версии к самой поздней.

---

<a name="v0-5-0"></a>
## v0.5.0

<a name="mailables-and-notifications-receive-the-context"></a>
### Контекст для mailable и уведомлений

Метод `Build` у mailable и метод `Messages` у уведомлений теперь принимают `context.Context` первым аргументом. Это позволяет [переводить текст писем и уведомлений](localization.md#queued-jobs-and-emails) и формировать URL. Добавьте аргумент в оба метода:

| Было | Стало |
| --- | --- |
| `func (m OrderShipped) Build() mail.Message` | `func (m OrderShipped) Build(ctx context.Context) mail.Message` |
| `func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error)` | `func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error)` |

Если тест вызывает `Build` или `Messages` напрямую, передайте `client.Context()`.

### `Input.Mismatches` принимает контекст

Если вы сами вызываете `Mismatches` у `validation.Input`, передайте контекст с языком, на котором нужно сформировать сообщения: `input.Mismatches(ctx)`.

<a name="v0-5-0-behavioral-changes"></a>
### Изменения поведения и необязательные правки

- **Обрыв соединения с базой данных.** Если соединение обрывается во время запроса, Laravel восстанавливает его и повторяет запрос один раз. Это касается и запросов на запись, но запросы внутри транзакции не повторяются. Если изменение успело пройти commit в базе данных до обрыва соединения, повтор запроса может применить его ещё раз. Защитите уникальным индексом операции записи, которые нельзя выполнять повторно, например создание заказа.
- **Ограничение частоты для IPv6.** Лимиты для гостей и ограничения на частоту попыток входа теперь общие для всех адресов в каждой сети IPv6 `/64`. Для IPv4 лимиты по-прежнему действуют отдельно для каждого адреса. Если вы формируете собственные ключи ограничения частоты из IP-адреса клиента, используйте `r.IPNetwork()`, чтобы получить такое же поведение.

---

<a name="v0-4-0"></a>
## v0.4.0

### Переименованные методы и функции для работы с отношениями

Имена [методов для работы с отношениями](model-relationships.md#filtering-by-related-models), которые принимают callback для запроса, теперь оканчиваются на `Where`. Замените имена в вызовах, сохранив аргументы. Callback по-прежнему принимает тот же конструктор запросов, поэтому сортировку и лимиты при жадной загрузке можно оставить.

| Прежнее имя | Новое имя |
| --- | --- |
| `WithQuery` | `WithWhere` |
| `WithCountQuery` | `WithCountWhere` |
| `model.LoadQuery` | `model.LoadWhere` |
| `model.LoadManyQuery` | `model.LoadManyWhere` |
| `WhereHas` | `HasWhere` |
| `OrWhereHas` | `OrHasWhere` |
| `WhereDoesntHave` | `DoesntHaveWhere` |
| `OrWhereDoesntHave` | `OrDoesntHaveWhere` |
| `WhereHasCount` | `HasCountWhere` |

В ответах с перенаправлением оставьте `WithQuery`, а в запросах к моделям — `WhereDoesntHaveRelation`.

Если вы уже используете цепочку `Has("posts").With("posts")`, оба вызова можно заменить одним `WithRequired("posts")`. Если в обоих запросах один и тот же фильтр, `HasWhere("posts", published).WithWhere("posts", published)` можно заменить на [`WithRequiredWhere("posts", published)`](model-relationships.md#constraining-eager-loads).

### Название отношения последним аргументом

Передавайте название отношения последним аргументом в этих вызовах [для моделей](model-relationships.md#creating-related-models) и [для фабрик](factories.md#factory-relationships). Если типу модели соответствует ровно одно совместимое отношение, название можно опустить. Если подходят несколько отношений, Laravel вызовет панику и перечислит варианты.

| Прежний вызов | Название указано явно | Название определяется автоматически |
| --- | --- | --- |
| `model.CreateRelated(r, &post, "comments", &comment)` | `model.CreateRelated(r, &post, &comment, "comments")` | `model.CreateRelated(r, &post, &comment)` |
| `model.CreateManyRelated(r, &post, "comments", comments)` | `model.CreateManyRelated(r, &post, comments, "comments")` | `model.CreateManyRelated(r, &post, comments)` |
| `model.Relate(&post, "comments", &comment)` | `model.Relate(&post, &comment, "comments")` | `model.Relate(&post, &comment)` |
| `model.Associate(&post, "user", &user)` | `model.Associate(&post, &user, "user")` | `model.Associate(&post, &user)` |
| `WhereBelongsTo("user", &user)` | `WhereBelongsTo(&user, "user")` | `WhereBelongsTo(&user)` |
| `OrWhereBelongsTo("user", &user)` | `OrWhereBelongsTo(&user, "user")` | `OrWhereBelongsTo(&user)` |
| `For("user", user)` | `For(user, "user")` | `For(user)` |
| `Has("posts", 3, posts)` | `Has(3, posts, "posts")` | `Has(3, posts)` |
| `HasOne("profile", profiles)` | `HasOne(profiles, "profile")` | `HasOne(profiles)` |
| `HasWith("tags", 2, tags, pinned)` | `HasWith(2, tags, pinned, "tags")` | `HasWith(2, tags, pinned)` |

В интерфейсах и явно заданных типах функций перенесите параметр названия в конец и поменяйте его тип с `string` на `...string`. Вызов `Has("posts")` у конструктора запросов остался прежним.

<a name="attaching-and-detaching-models"></a>
### Добавление и удаление связей между моделями

Если вы передаёте модели или указатели на них, чтобы [добавить или удалить связь](model-relationships.md#attaching-and-syncing-join-rows), опустите название, когда подходит только одно отношение через промежуточную таблицу. Если вы передаёте ID или UUID либо подходит несколько отношений, используйте вариант с названием:

| Прежний вызов | С названием | Только с моделями |
| --- | --- | --- |
| `model.Attach(r, &post, "tags", tag)` | `model.AttachTo(r, &post, "tags", tag)` | `model.Attach(r, &post, tag)` |
| `model.Detach(r, &post, "tags", tag)` | `model.DetachFrom(r, &post, "tags", tag)` | `model.Detach(r, &post, tag)` |
| `posts.Attach("tags", tags...)` | `posts.AttachTo("tags", tags...)` | `posts.Attach(tags...)` |

Проверьте вызовы со строковыми ID, даже если код компилируется. Теперь `model.Attach(r, &post, "tags", "abc")` считает обе строки значениями, которые нужно привязать, и вызывает панику ещё до записи. Вместо этого вызовите `model.AttachTo(r, &post, "tags", "abc")`.

Если вы уже используете `AttachMissing` в ветке разработки, вызывайте `model.AttachMissing(r, &post, tags...)` или `model.AttachMissingTo(r, &post, "tags", ids...)`. В вызове `model.AttachMissingWith(r, &post, links, "tags")` передавайте название последним аргументом.

Передавайте название последним аргументом в вызовах `model.AttachWith(r, &post, links, "tags")`, `posts.AttachWith(links, "tags")` и `model.UpdateJoinRow(r, &post, tag.ID, values, "tags")`. Название можно опустить, если ключи map или аргумент `UpdateJoinRow` — модели, по которым однозначно определяется отношение. `Sync`, `SyncWith` и `Toggle` по-прежнему принимают название первым аргументом.

### Необязательные имена столбцов, отношений и параметров маршрута

Существующие вызовы `Latest`, `Oldest` и `FromRoute` продолжат работать. Если вы объявляете эти методы в интерфейсе или присваиваете их переменной с явно заданным типом функции, поменяйте тип последнего параметра с `string` на `...string`. То же относится к `model.FromRoute` и `model.Related`.

Если у `User` только одно отношение к `Post`, вызов `model.Related[Post](&user, "posts")` можно сократить до [`model.Related[Post](&user)`](model-relationships.md#querying-related-models). Если подходят несколько отношений, оставьте название.

### Необязательные значения по умолчанию для переменных окружения

Существующие вызовы `env.String`, `env.Int` и `env.Bool` продолжат работать. Если вам подходит `""`, `0` или `false`, [значение по умолчанию можно не передавать](configuration.md#reading-environment-variables). Если вы объявляете эти методы в интерфейсе или явно задаёте тип функции, сделайте вариативным параметр, через который передаётся значение по умолчанию. Например, замените `String(string, string) string` на `String(string, ...string) string`.

### Переименование метода валидации

Замените `r.ValidateInInto(bag, &form, rules...)` на `r.ValidateIntoBag(bag, &form, rules...)`. Аргументы и поведение остались прежними.

### Переименование метода очистки при завершении запроса

Для быстрой очистки после отправки HTTP-ответа замените `r.OnFinish(fn)` на [`r.AfterResponse(fn)`](context.md#running-work-after-the-response). Используйте [`laravel.OnFinish`](context.md#finish-callbacks) или `laravel.OnFinishFor`, если callback завершения должен получать контекст и выполняться до отправки ответа или при завершении команд, job и задач по расписанию.

<a name="v0-4-0-behavioral-changes"></a>
### Изменения поведения и необязательные правки

<a name="tracking-loaded-relationships"></a>
#### Встраивание `model.Model` для отслеживания загруженных отношений

Встройте `model.Model` по значению в каждую модель из `models/`, включая `models.User`. Модели можно обновлять по одной. Поведение обычных структур не меняется. Миграция базы данных не нужна.

Например, добавьте импорт `go.laravel.com/model` и встроенное поле в `models/post.go`. Сохраните существующие столбцы, отношения и теги:

```go
package models

import "go.laravel.com/model"

type Post struct {
	model.Model

	ID       int64  `json:"id"`
	EditorID *int64 `json:"editor_id"`
	Editor   *User  `json:"editor,omitzero" model:"belongs_to"`
}
```

Если вы создаёте модели, указывая значения полей по порядку, перед встраиванием перейдите на литералы с именами полей. Например, замените `Post{1, nil, nil}` на `Post{ID: 1}`.

**Что искать:** `LoadMissing`, `LoadManyMissing`, `Refresh`, `model.Is` и тесты, которые проверяют, какие отношения попадают в ответы JSON или Inertia.

- Если вы проверяете `post.Editor == nil`, чтобы решить, нужно ли загрузить редактора, используйте [`!post.RelationLoaded("editor")`](model-relationships.md#checking-whether-a-relationship-is-loaded). Нулевой указатель в `post.Editor` может также означать, что запрос не нашёл редактора.
- `LoadMissing` и `LoadManyMissing` пропускают отношения, по которым прошлый запрос ничего не нашёл, даже после изменения внешнего ключа. Если ваш код рассчитывал на повторный запрос, используйте `Load` или `LoadMany`. При повторной загрузке модели `Refresh` теперь заново запрашивает и эти отношения.
- С тегом `json:"editor,omitzero"` и `web.JSON`, и Inertia по-прежнему пропускают поле редактора, если отношение не загружено. Если запрос не нашёл редактора, теперь они отправляют `"editor": null`. Обновите клиенты, чтобы они принимали `null`. Функция Go `json.Marshal` по-прежнему пропускает поле в обоих случаях.
- [`model.Is`](models.md#comparing-models) теперь сравнивает и соединения, и первичные ключи. Если тест сравнивает запись из базы данных с `Post{ID: 1}`, сравните ID напрямую или загрузите обе модели через одно соединение.

---

<a name="v0-3-0"></a>
## v0.3.0

### Несовместимые изменения API

#### При несовпадении CSRF token возвращается `403` с `middleware.ErrCSRFTokenMismatch`

`middleware.ValidateCSRFToken` теперь отклоняет запросы, в которых CSRF token отсутствует или не совпадает с ожидаемым. Он отвечает с кодом `403 Forbidden` и ошибкой `middleware.ErrCSRFTokenMismatch` и добавляет заголовок ответа `X-CSRF-Error: token-mismatch`. Раньше в таких случаях возвращался нестандартный код состояния `419 Page Expired`. Laravel также больше не подставляет «Page Expired» как текстовое описание кода `419`, поскольку в проекте стандарта IETF `draft-ietf-httpbis-pre-denied` коду `419` соответствует `Purpose Declined`.

**Что искать:** `419` и `Page Expired` в каталогах `bootstrap/`, `handlers/` и `tests/`.

Если вы обрабатываете формы Inertia с истёкшим сроком действия в `bootstrap/app.go`, проверяйте ошибку `middleware.ErrCSRFTokenMismatch` через `errors.Is` в `Errors.Render` (или `Errors.Respond`). Замените этой проверкой условие `res.Status == 419`, чтобы перенаправление не затронуло другие ответы с кодом `403`, например при отказе в доступе:

```go
func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, middleware.ErrCSRFTokenMismatch) && r.Header.Get("X-Inertia") != "" {
		return web.Back().
			WithStatus(http.StatusSeeOther).
			With("status", "The page expired. Please try again.")
	}

	return nil
}
```

Если код фронтенда проверял `status === 419`, например в listener для события `httpException` в Inertia или в обработчике `fetch`, теперь проверяйте заголовок ответа `X-CSRF-Error` (`headers["x-csrf-error"] === "token-mismatch"`).

---

#### Режим обслуживания удалён

В Laravel больше нет режима обслуживания. Команды `down` и `up`, а также `laravel.IsDownForMaintenance` и `middleware.PreventRequestsDuringMaintenance` удалены. Глобальный middleware по умолчанию больше не читает файл режима обслуживания при каждом запросе.

**Что искать:** `IsDownForMaintenance`, `PreventRequestsDuringMaintenance` и команды `down` или `up` в скриптах для deploy и в CI.

Уберите `middleware.PreventRequestsDuringMaintenance{}`, если добавляли его в свой стек middleware. Удалите `down` и `up` из скриптов для deploy. Чтобы временно закрыть доступ к приложению на время deploy, используйте балансировщик нагрузки или средства хостинг-платформы.

---

#### Тип пользователя реализует `auth.Authenticatable`

При аутентификации Laravel больше не ищет поля `ID`, `Password`, `RememberToken`, `Email` и `EmailVerifiedAt` по именам. Ваш тип пользователя теперь реализует `auth.Authenticatable`, а если приложение использует [подтверждение адреса электронной почты](verification.md), — ещё и `auth.MustVerifyEmail`. Компилятор проверяет наличие этих методов во всех местах кода, где выполняется вход пользователя. Если какого-то метода нет, сборка завершится ошибкой. Раньше это приводило к панике при первом входе. Исключение — `auth.RequireVerifiedEmail`. Он проверяет наличие `auth.MustVerifyEmail`, когда получает запрос от вошедшего пользователя, и вызывает панику, если тип пользователя не реализует этот интерфейс.

**Что искать:** тип пользователя, который передаётся в `auth.Session`, `auth.ModelUsers` и `laravel.Users`. Обычно это `models.User`.

Добавьте эти методы в `models/user.go` и импортируйте `strconv`:

```go
func (u User) AuthIdentifier() string {
	return strconv.FormatInt(u.ID, 10)
}

func (u User) AuthPassword() string {
	return u.Password
}

func (u User) AuthRememberToken() string {
	if u.RememberToken == nil {
		return ""
	}

	return *u.RememberToken
}
```

Если приложение использует подтверждение адреса электронной почты, дополнительно реализуйте интерфейс `auth.MustVerifyEmail` для `User`:

```go
func (u User) HasVerifiedEmail() bool {
	return u.EmailVerifiedAt != nil
}

func (u User) EmailForVerification() string {
	return u.Email
}
```

Оставьте у методов получатели по значению. С получателем-указателем тип значения не реализует интерфейс. Если поле `Password` имеет тип `*string`, как при [входе через сторонние сервисы](social-login.md), возвращайте `""` при нулевом указателе.

`AuthIdentifier` должен возвращать то же строковое представление ID, что раньше давал вызов `fmt.Sprint` для поля `ID`. Иначе существующие сессии и cookie «Запомнить меня» перестанут сопоставляться с пользователями. Ту же строку возвращает `strconv.FormatInt` для ID типа `int64`.

Laravel также больше не распознаёт логическое поле `EmailVerified` и поле `EmailVerifiedAt` типа `time.Time` или `sql.NullTime`. Какие бы поля вы ни использовали, теперь результат проверки определяет `HasVerifiedEmail`.

### Изменения поведения и необязательные правки

- **Fallback-маршруты обрабатывают только `GET` и `HEAD`.** Любой запрос с другим методом к неизвестному пути теперь получает `404`. Например, такой ответ вернётся при отправке формы на несуществующую страницу. Fallback-маршрут и его middleware не выполняются, поэтому `ValidateCSRFToken` больше не возвращает `403` на такие запросы. Для запросов с префиксом API ответ `404` приходит в формате JSON. Если fallback-маршрут должен принимать другие методы, например чтобы пересылать запросы в другое приложение, зарегистрируйте его через `route.Any("/{path...}", ..)`.
- **Диски с путём монтирования обслуживаются обычными маршрутами.** Команда `route:list` теперь показывает каждый локальный диск с путём монтирования как `GET|HEAD|PUT /storage/{path...}` вместо fallback-маршрута с методом `ANY`. Имена маршрутов, например `storage.public`, остаются прежними.
- **ULID теперь генерируются в нижнем регистре.** `str.ULID`, `factory.Faker.ULID` и автоматическая генерация ключей моделей с тегом `db:",ulid"` теперь выдают ULID в нижнем регистре вместо верхнего, например `01arz3ndektsv4rrffq69g5fav`. Существующие ключи в верхнем регистре по-прежнему проходят проверки `routing.ULID` и `rule.ULID`. Вызовы `model.Find`, `model.FromRoute` и `WhereEq` по-прежнему находят записи, если передать ключ в том виде, в котором он хранится, то есть в верхнем регистре. Обновите тесты и регулярные выражения, которые ожидают ULID в верхнем регистре. В существующих строках ключи остаются в верхнем регистре, а в новых записываются в нижнем. PostgreSQL и SQLite учитывают регистр при сравнении и сортировке текста, поэтому поиск по ключу в нижнем регистре не найдёт строку с тем же ключом в верхнем. Чтобы привести все ключи к нижнему регистру, запустите миграцию, которая меняет регистр и у ключей, и в столбцах, которые на них ссылаются. Примеры запросов: `UPDATE posts SET id = lower(id)` и `UPDATE comments SET post_id = lower(post_id)`. Если на эти столбцы действует ограничение внешнего ключа, удалите его перед обновлением и восстановите после.
- **Уберите обход проверки CSRF у fallback-маршрута для веб-запросов (необязательно).** Если вы добавили `.Without(middleware.ValidateCSRFToken{})` к fallback-маршруту в `routes/web.go`, удалите этот вызов:

```go
// Before
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
}).Without(middleware.ValidateCSRFToken{})

// After
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
})
```

---

<a name="v0-2-0"></a>
## v0.2.0

### Несовместимые изменения API

#### `auth.Ability` и `auth.GuestAbility` принимают `context.Context`

В пакете `go.laravel.com/auth` у `auth.Ability[U]` и `auth.GuestAbility[U]` теперь первый параметр — `ctx context.Context`. При вызове `auth.Allows` и `auth.AuthorizeFor` первым аргументом тоже передавайте `ctx`.

**Что искать:** `auth.Ability`, `auth.GuestAbility`, `auth.Allows(`, `auth.AuthorizeFor(`.

```go
// Before
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(ctx context.Context, post *models.Post) auth.Ability[models.User] {
	return func(user *models.User) error {
		commented, err := model.Query[models.Comment]().WhereEq("post_id", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		return auth.Allow(user.ID == post.UserID && !commented)
	}
}

// Handlers and callers
auth.Authorize(r, policies.DeletePost(r, &post))
auth.AuthorizeFor(&team, policies.CreateProject())
auth.Allows(&team, policies.CreateProject())
```

```go
// After
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		commented, err := model.Query[models.Comment]().WhereEq("post_id", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		return auth.Allow(user.ID == post.UserID && !commented)
	}
}

// Handlers and callers
auth.Authorize(r, policies.DeletePost(&post))
auth.AuthorizeFor(r, &team, policies.CreateProject())
auth.Allows(r, &team, policies.CreateProject())
```

Обновите обёртки для policy (например, `orAdmin`), прямые вызовы функций проверки прав в тестах (`policies.UpdatePost(&post)(t.Context(), &user)`) и примеры кода с policy в `.agents/skills/auth-and-authorization/SKILL.md`.

---

#### `channel.Private` и `channel.Presence` передают указатель на пользователя заданного типа и автоматически отклоняют запросы гостей

В пакете `go.laravel.com/routing` методы `channel.Private` и `channel.Presence` теперь принимают callback, которым передаётся указатель на аутентифицированного пользователя (`*U`). Неаутентифицированные гости получают ответ `403 Forbidden` ещё до вызова callback, поэтому `user` никогда не равен `nil`.

**Что искать:** `.Private(` и `.Presence(` в `routes/channels.go` и во всех пакетах, которые вызывают `app.Channels`.

```go
// Before
func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", func(r *web.Request) (bool, error) {
		user := r.User[models.User]()
		if user == nil {
			return false, nil
		}
		order, err := model.FromRoute[models.Order](r, "order")
		if err != nil {
			return false, err
		}

		return order.UserID == user.ID, nil
	})

	channel.Presence("teams.{team}", func(r *web.Request) (*broadcast.Member, error) {
		user := r.User[models.User]()
		if user == nil || strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
			return nil, nil
		}

		return &broadcast.Member{ID: strconv.FormatInt(user.ID, 10)}, nil
	})
}
```

```go
// After
func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", func(r *web.Request, user *models.User) (bool, error) {
		order, err := model.FromRoute[models.Order](r, "order")
		if err != nil {
			return false, err
		}

		return order.UserID == user.ID, nil
	})

	channel.Presence("teams.{team}", func(r *web.Request, user *models.User) (*broadcast.Member, error) {
		if strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
			return nil, nil
		}

		return &broadcast.Member{ID: strconv.FormatInt(user.ID, 10)}, nil
	})
}
```

Если для аутентификации в канале не нужна модель пользователя заданного типа (например, канал определён в пакете общего назначения, которому неизвестен тип пользователя приложения, или аутентификация идёт по подписанному token), перейдите на `channel.PrivateRequest` или `channel.PresenceRequest`. Они сохраняют сигнатуру `func(r *web.Request)`. Проверять, гость ли пользователь, нужно в самом callback.

---

#### Отложенный выбор хранилища и блокировок через `cache.Use`, `cache.Memo`, `cache.Lock` и `cache.RestoreLock`

В пакете `go.laravel.com/cache` функции выбора хранилища и блокировки больше не принимают `ctx`, поэтому контекст не приходится передавать лишний раз:

- `cache.Named(ctx, name)` → `cache.Use(name)`
- `cache.Memo(ctx)` → `cache.Memo()`
- `cache.Lock(ctx, name, ttl)` → `cache.Lock(name, ttl)`
- `cache.RestoreLock(ctx, name, owner)` → `cache.RestoreLock(name, owner)`
- `cache.RestoreLock(ctx, name, "").ForceRelease(ctx)` → `cache.ForceReleaseLock(ctx, name)`

**Что искать:** `cache.Named(`, `cache.Memo(`, `cache.Lock(`, `cache.RestoreLock(`, `s.UseCache(`.

```go
// Before
reports := cache.Named(r, "database")
total, err := reports.Remember[int](r, "reports:total", time.Hour, countOrders)

theme, ok, err := cache.Memo(r).Get[string](r, "settings:theme")
acquired, err := cache.Lock(r, "reports", 10*time.Second).Run(r, generateReport)
_, err = cache.RestoreLock(ctx, "processing", j.Owner).Release(ctx)
err = cache.RestoreLock(r, "processing", "").ForceRelease(r)
s.UseCache(cache.Named(ctx, "database"))
```

```go
// After
reports := cache.Use("database")
total, err := reports.Remember(r, "reports:total", time.Hour, countOrders)

theme, ok, err := cache.Memo().Get[string](r, "settings:theme")
acquired, err := cache.Lock("reports", 10*time.Second).Run(r, generateReport)
_, err = cache.RestoreLock("processing", j.Owner).Release(ctx)
err = cache.ForceReleaseLock(r, "processing")
s.UseCache(cache.Use("database"))
```

---

#### `storage.Stat` вместо `Disk.Metadata` и новая функция уровня пакета `storage.Build`

В пакете `go.laravel.com/storage` метод `Disk.Metadata` переименовали в `Disk.Stat` и добавили два helper уровня пакета — `storage.Stat` и `storage.Build`.

**Что искать:** `.Metadata(`, `storage.From(`, `storage.Build`.

```go
// Before
meta, err := storage.From(r).Metadata(r, "reports/monthly.csv")
diskMeta, err := storage.Use("s3").Metadata(r, "reports/monthly.csv")
imports, err := storage.From(ctx).Build(config.LocalDisk{Root: "/var/imports"})
```

```go
// After
meta, err := storage.Stat(r, "reports/monthly.csv")
diskMeta, err := storage.Use("s3").Stat(r, "reports/monthly.csv")
imports, err := storage.Build(ctx, config.LocalDisk{Root: "/var/imports"})
```

---

#### `db.Writer` возвращает `context.Context`

В пакете `go.laravel.com/db` функция `db.Writer(ctx)` теперь возвращает `context.Context`, привязанный к основному узлу записи этого соединения. Тот же тип возвращают `db.Connection` и `db.Outside`. Раньше она возвращала `*db.DB`.

**Что искать:** `db.Writer(`.

```go
// Before
post, err := db.Table("posts").On(db.Writer(r)).Find[models.Post](r, id)
```

```go
// After
post, err := db.Table("posts").Find[models.Post](db.Writer(r), id)
// Also works with models and raw queries:
post, err := model.Find[models.Post](db.Writer(r), id)
```

Чтобы получить сам дескриптор `*db.DB` для записи, вызовите `db.From(r).Writer()`.

---

#### `redis.From` возвращает клиент по умолчанию, а `redis.Manager` теперь даёт доступ к реестру соединений

В пакете `go.laravel.com/redis` функцию `redis.Default(ctx)` удалили. Теперь `redis.From(ctx)` возвращает `redis.Client` по умолчанию. Добавляйте и удаляйте соединения во время работы (`Add` и `Remove`) через `redis.Manager(ctx)`.

**Что искать:** `redis.Default(`, `redis.From(`.

```go
// Before
views, err := redis.Default(r).Incr(r, "post:42:views").Result()
redis.From(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})
err = redis.From(ctx).Remove("team:" + team.Slug)
```

```go
// After
views, err := redis.From(r).Incr(r, "post:42:views").Result()
redis.Manager(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})
err = redis.Manager(ctx).Remove("team:" + team.Slug)
```

---

### Изменения поведения и необязательные правки

- **Для закрепления чтения за основным узлом по умолчанию задано `true`.** Если запрос, консольная команда или job записывает данные через соединение с базой данных, у которой есть реплики для чтения, все дальнейшие операции чтения в рамках этого запроса, этой команды или этого job автоматически выполняются на основном узле. Если ваше приложение рассчитано на чтение без закрепления, задайте `DB_STICKY=false` (или `Sticky: config.NeverSticky` для именованного соединения `config.Connection`).
- **Значение `"*"` делает доверенным только прокси, который передал запрос напрямую.** С настройкой `TRUSTED_PROXIES="*"` теперь доверенным считается только узел, от которого пришёл запрос (`RemoteAddr`). Доверие больше не распространяется на всю цепочку из `X-Forwarded-For`. Если перед приложением несколько прокси, укажите их IP-адреса или диапазоны CIDR явно.
- **Правила прямо в вызовах `r.ValidateInto`, `r.ValidateInInto` и `r.QueryInto` (необязательно).** Теперь аргументы `rule.Field(...)` можно передавать непосредственно в `r.ValidateInto(&form, rules...)`, `r.ValidateInInto(bag, &form, rules...)` и `r.QueryInto(&q, rules...)`. Так можно передавать в правила валидации данные, загруженные в обработчике, без одноразовых структур форм с неэкспортируемыми полями.
