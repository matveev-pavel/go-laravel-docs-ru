# Хеширование

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [Основы работы](#basic-usage)
    - [Хеширование паролей](#hashing-passwords)
    - [Хранение хешей](#storing-hashes)
    - [Проверка соответствия пароля хешу](#verifying-that-a-password-matches-a-hash)
    - [Как узнать, нужно ли хешировать пароль заново](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## Введение

Пакет `hash` хеширует пароли пользователей с помощью bcrypt. Этот алгоритм хорошо подходит для паролей: время вычисления хеша можно настроить и увеличивать по мере того, как оборудование становится быстрее. При хешировании паролей медленный алгоритм — преимущество. Чем дольше проверяется каждый вариант, тем больше времени понадобится атакующему, чтобы подобрать пароль по украденному хешу.

В большинстве приложений редко приходится обращаться к пакету `hash` напрямую. Механизм [аутентификации](authentication.md) проверяет хеши паролей при входе и автоматически обновляет их. Когда пользователь меняет пароль, этот же механизм хеширует новый. Вызывайте `hash.Make` самостоятельно при создании пользователя, например в обработчике регистрации или в seeder.

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel использует для хеширования паролей 12 раундов bcrypt. Для большинства приложений этого достаточно. Число раундов можно изменить через `BCRYPT_ROUNDS`. Каждый дополнительный раунд удваивает время вычисления хеша:

```ini
BCRYPT_ROUNDS=12
```

В тестах с [`laraveltest.New`](testing.md#configuring-your-tests), в том числе в тестах новых приложений, при хешировании автоматически используются 4 раунда. Это ускоряет выполнение тестов.

<a name="basic-usage"></a>
## Основы работы

<a name="hashing-passwords"></a>
### Хеширование паролей

Чтобы хешировать пароль, передайте контекст и пароль в `hash.Make`. Функция использует число раундов, заданное в `BCRYPT_ROUNDS`, и возвращает хеш для хранения в таблице пользователей. В этом примере обработчик регистрации хеширует пароль из формы и создаёт пользователя:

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

Алгоритм bcrypt использует только первые 72 байта пароля, поэтому `Make` отклоняет пароль большей длины и возвращает `hash.ErrTooLong`. В этом случае пользователь видит страницу ошибки с кодом `422` вместо возврата к форме. Добавьте к полям пароля правило `hash.Password`, как в форме регистрации выше. Тогда слишком длинный пароль не пройдёт валидацию и рядом с полем появится сообщение «Поле password не должно превышать 72 байта».

Одного правила `rule.Max(72)` недостаточно: оно считает символы, а символ за пределами ASCII занимает больше одного байта. Например, парольная фраза из 25 японских символов проходит проверку `rule.Max(72)`, хотя занимает 75 байт.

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

Функция `hash.Check` проверяет, соответствует ли пароль в открытом виде, например из формы, сохранённому хешу пользователя. Она возвращает `false`, если пароль неверен или хеш не удалось прочитать:

```go
import "go.laravel.com/hash"

if hash.Check(form.Password, user.Password) {
	// The passwords match...
}
```

Для входа пользователя используйте [`auth.Attempt`](authentication.md#attempting-a-login). Эта функция сама проверяет пароль. Неудачная попытка входа занимает одинаковое время независимо от того, существует ли учётная запись.

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Как узнать, нужно ли хешировать пароль заново

Если увеличить `BCRYPT_ROUNDS`, у хешей, уже сохранённых в базе данных, останется прежнее число раундов. Функция `hash.NeedsRehash` возвращает `true`, если при вычислении хеша использовали другое число раундов, чем задано в текущей настройке. Хешируйте пароль заново сразу после успешной проверки через `Check`, пока пароль ещё доступен в открытом виде:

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

Функция `auth.Attempt` делает это автоматически. После увеличения `BCRYPT_ROUNDS` хеш пароля каждого пользователя обновится при его следующем входе. Новый хеш также завершает сеансы пользователя на [других устройствах](authentication.md#changing-a-password), поэтому после увеличения числа раундов у каждого пользователя эти сеансы завершатся один раз.
