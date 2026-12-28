# Хеширование

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Настройки bcrypt](#bcrypt-options)
    - [Настройки Argon2](#argon2-options)
- [Основы работы](#basic-usage)
    - [Хеширование паролей](#hashing-passwords)
    - [Хранение хешей](#storing-hashes)
    - [Проверка соответствия пароля хешу](#verifying-that-a-password-matches-a-hash)
    - [Как узнать, нужно ли хешировать пароль заново](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## Введение

Пакет `hash` хеширует пароли пользователей с помощью bcrypt, Argon2i или Argon2id. Эти алгоритмы хорошо подходят для паролей: сложность вычисления каждого хеша можно настроить и увеличивать по мере того, как оборудование становится быстрее. При хешировании паролей медленный алгоритм — преимущество. Чем дольше проверяется каждый вариант, тем больше времени понадобится атакующему, чтобы подобрать пароль по украденному хешу.

В большинстве приложений редко приходится обращаться к пакету `hash` напрямую. Механизм [аутентификации](authentication.md) проверяет хеши паролей при входе и автоматически обновляет их. Когда пользователь меняет пароль, этот же механизм хеширует новый. Вызывайте `hash.Make` самостоятельно при создании пользователя, например в обработчике регистрации или в seeder.

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel хеширует пароли с помощью драйвера `bcrypt`, который подходит для большинства приложений. На Argon2id или Argon2i можно переключиться через переменную окружения `HASH_DRIVER`. Она принимает значения `bcrypt`, `argon2id` и `argon`:

```ini
HASH_DRIVER=argon2id
```

В тестах с [`laraveltest.New`](testing.md#configuring-your-tests), в том числе в тестах новых приложений, Laravel автоматически уменьшает значения параметров сложности bcrypt и Argon2, чтобы пароли хешировались быстро.

<a name="bcrypt-options"></a>
### Настройки bcrypt

С драйвером `bcrypt` Laravel по умолчанию использует 12 раундов для хеширования паролей. Число раундов можно изменить через `BCRYPT_ROUNDS` (от `4` до `31`). Каждый дополнительный раунд удваивает время вычисления хеша:

```ini
BCRYPT_ROUNDS=12
```

<a name="argon2-options"></a>
### Настройки Argon2

Для драйверов `argon2id` и `argon` через переменные окружения можно задать объём используемой памяти (в кибибайтах), число итераций и число потоков:

```ini
HASH_DRIVER=argon2id
ARGON_MEMORY=65536
ARGON_TIME=4
ARGON_THREADS=1
```

> [!NOTE]
> На время каждого параллельного вычисления хеша Argon2 выделяет `ARGON_MEMORY` кибибайт памяти. При значении по умолчанию `65536` (64 МиБ) 16 одновременных входов занимают около 1 ГиБ памяти. Уменьшите `ARGON_MEMORY`, если на сервере действуют жёсткие ограничения по памяти.

<a name="basic-usage"></a>
## Основы работы

<a name="hashing-passwords"></a>
### Хеширование паролей

Чтобы хешировать пароль, передайте контекст и пароль в `hash.Make`. Функция использует настроенный драйвер и заданные параметры сложности, а затем возвращает хеш для хранения в таблице пользователей. В этом примере обработчик регистрации хеширует пароль из формы и создаёт пользователя:

```go
package registrations

import (
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/login")
}
```

Обработчик передаёт `r`. В [seeder](seeding.md), [команде](console.md) или [job в queue](queues.md) передавайте полученный `ctx`: `hash.Make(ctx, "password")`.

<a name="password-length"></a>
#### Длина пароля

Алгоритм bcrypt использует только первые 72 байта пароля. Поэтому `Make` отклоняет пароль большей длины и возвращает `hash.ErrTooLong`, если используется драйвер `bcrypt`. В этом случае пользователь видит страницу ошибки с кодом `422` вместо возврата к форме. Добавьте к полям пароля правило `hash.Password`, как в форме регистрации выше. Тогда с драйвером `bcrypt` слишком длинный пароль не пройдёт валидацию и рядом с полем появится сообщение «Поле password не должно превышать 72 байта». С драйверами `argon` и `argon2id` правило `hash.Password` принимает пароли любой длины.

Для bcrypt правила `rule.Max(72)` недостаточно: оно считает символы, а символ за пределами ASCII занимает больше одного байта. Например, парольная фраза из 25 японских символов проходит проверку `rule.Max(72)`, хотя занимает 75 байт.

<a name="storing-hashes"></a>
### Хранение хешей

Храните хеш в поле типа `string` в модели пользователя и пометьте это поле тегом `json:"-"`. В новых приложениях модель `User` в файле `models/user.go` уже устроена так. В примере остальные поля опущены:

```go
package models

type User struct {
	ID       int64  `json:"id"`
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"-"`
}
```

Тег `json:"-"` исключает хеш из всех страниц Inertia и ответов JSON, содержащих данные пользователя. Без этого тега хеш пароля пользователя попал бы в браузер вместе с этими данными. Поэтому ставьте этот тег на каждое поле, в котором хранится хеш.

<a name="verifying-that-a-password-matches-a-hash"></a>
### Проверка соответствия пароля хешу

Функция `hash.Check` проверяет, соответствует ли пароль в открытом виде, например из формы, сохранённому хешу пользователя. Она проверяет хеши bcrypt, Argon2i и Argon2id независимо от текущего значения `HASH_DRIVER` и возвращает `false`, если пароль неверен или хеш не удалось прочитать:

```go
import "go.laravel.com/hash"

if hash.Check(form.Password, user.Password) {
	// The passwords match...
}
```

Для входа пользователя используйте [`auth.Attempt`](authentication.md#attempting-a-login). Эта функция сама проверяет пароль. Неудачная попытка входа занимает одинаковое время независимо от того, существует ли учётная запись.

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Как узнать, нужно ли хешировать пароль заново

Если изменить `HASH_DRIVER` или параметры сложности, например `BCRYPT_ROUNDS` или `ARGON_MEMORY`, у хешей, уже сохранённых в базе данных, останутся прежний алгоритм и параметры. Функция `hash.NeedsRehash` возвращает `true`, если хеш не соответствует текущей конфигурации. Хешируйте пароль заново сразу после успешной проверки через `Check`, пока пароль ещё доступен в открытом виде:

```go
import (
	"go.laravel.com/db"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/web"
)

if hash.Check(form.Password, user.Password) {
	if hash.NeedsRehash(r, user.Password) {
		hashed, err := hash.Make(r, form.Password)
		if err != nil {
			return web.Fail(err)
		}

		if err := model.Update(r, &user, db.Values{"password": hashed}); err != nil {
			return web.Fail(err)
		}
	}

	// Log the user in...
}
```

Функция `auth.Attempt` делает это автоматически. После изменения `HASH_DRIVER` или повышения сложности хеширования хеш пароля каждого пользователя обновится при его следующем входе. Новый хеш также завершает сессии пользователя на [других устройствах](authentication.md#changing-a-password), поэтому после изменения настроек хеширования у каждого пользователя эти сессии завершатся один раз.
