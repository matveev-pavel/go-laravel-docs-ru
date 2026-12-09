# Руководство по обновлению

В этом руководстве собраны несовместимые изменения API, изменения поведения по умолчанию и важные миграции между релизами Laravel для Go (`go.laravel.com`).

Если вы обновляетесь сразу на несколько версий, выполните указания для каждой версии после текущей, включая целевую. Двигайтесь от самой ранней версии к самой поздней.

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

При аутентификации Laravel больше не ищет поля `ID`, `Password`, `RememberToken`, `Email` и `EmailVerifiedAt` по именам. Ваш тип пользователя теперь реализует `auth.Authenticatable`, а если приложение использует [подтверждение адреса электронной почты](verification.md) — ещё и `auth.MustVerifyEmail`. Компилятор проверяет наличие этих методов во всех местах кода, где выполняется вход пользователя. Если какого-то метода нет, сборка завершится ошибкой. Раньше это приводило к панике при первом входе. Исключение — `auth.RequireVerifiedEmail`. Он проверяет наличие `auth.MustVerifyEmail`, когда получает запрос от вошедшего пользователя, и вызывает панику, если тип пользователя не реализует этот интерфейс.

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

### Изменения в поведении и необязательные правки

- **Для закрепления чтения за основным узлом по умолчанию задано `true`.** Если запрос, консольная команда или job записывает данные через соединение с базой данных, у которой есть реплики для чтения, все дальнейшие операции чтения в рамках этого запроса, команды или job автоматически выполняются на основном узле. Если ваше приложение рассчитано на чтение без закрепления, задайте `DB_STICKY=false` (или `Sticky: config.NeverSticky` для именованного соединения `config.Connection`).
- **Значение `"*"` делает доверенным только прокси, который передал запрос напрямую.** С настройкой `TRUSTED_PROXIES="*"` теперь доверенным считается только узел, от которого пришёл запрос (`RemoteAddr`). Доверие больше не распространяется на всю цепочку из `X-Forwarded-For`. Если перед приложением несколько прокси, укажите их IP-адреса или диапазоны CIDR явно.
- **Правила прямо в вызовах `r.ValidateInto`, `r.ValidateInInto` и `r.QueryInto` (необязательно).** Теперь аргументы `rule.Field(...)` можно передавать непосредственно в `r.ValidateInto(&form, rules...)`, `r.ValidateInInto(bag, &form, rules...)` и `r.QueryInto(&q, rules...)`. Так можно передавать в правила валидации данные, загруженные в обработчике, без одноразовых структур форм с неэкспортируемыми полями.
