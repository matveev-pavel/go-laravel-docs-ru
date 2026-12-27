# Шифрование

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Ротация ключа шифрования](#rotating-your-encryption-key)
- [Шифрование и расшифровка](#using-the-encrypter)
    - [Шифрование значения](#encrypting-a-value)
    - [Расшифровка значения](#decrypting-a-value)
    - [Шифрование значений других типов](#encrypting-other-types)
- [Шифрование столбцов модели](#encrypting-model-columns)
    - [Списки и структуры](#encrypted-lists-and-structs)
    - [Запросы к зашифрованным столбцам](#querying-encrypted-columns)
    - [Повторное шифрование столбцов новым ключом](#re-encrypting-columns)

<a name="introduction"></a>
## Введение

Иногда секрет нужно сохранить, чтобы позже его прочитать. Например, это может быть пользовательский token для API другого сервиса. [Хеш](hashing.md) здесь не подойдёт, поскольку из него нельзя восстановить исходное значение. Пакет `crypt` шифрует значения с помощью AES-256 и подписывает каждое кодом аутентификации сообщения (MAC). Если кто-то изменит зашифрованное значение, расшифровать его не удастся.

Laravel также использует этот механизм для шифрования [cookie](cookies.md#cookies-and-encryption), в том числе cookie сессии. Поэтому приложение зависит от него, даже если вы сами ни разу не вызываете функции пакета.

<a name="configuration"></a>
## Конфигурация

Для шифрования и расшифровки Laravel берёт ключ из переменной `APP_KEY` в файле `.env`. Laravel CLI задаёт её, когда вы [создаёте приложение](installation.md#creating-your-application). Если файла `.env` ещё нет, например после клонирования репозитория приложения на другую машину, запустите команду `key:generate`. Она создаст файл `.env` из `.env.example` и запишет в него криптографически стойкий случайный ключ.

```shell
laravel key:generate
```

Держите ключ в секрете. Любой, у кого он есть, может прочитать зашифрованные значения, подделать cookie и создать [подписанные URL](urls.md#signed-urls), которым доверяет приложение.

По умолчанию Laravel использует шифр `AES-256-CBC`. В переменной `APP_CIPHER` можно выбрать `AES-128-CBC`, `AES-128-GCM` или `AES-256-GCM`. Выберите шифр до генерации `APP_KEY`, поскольку шифры AES-128 используют более короткий ключ. Если позже сменить шифр, расшифровать ранее зашифрованные данные не удастся даже со старыми ключами из `APP_PREVIOUS_KEYS`.

<a name="rotating-your-encryption-key"></a>
### Ротация ключа шифрования

Если сменить ключ приложения, ни одно зашифрованное cookie, в том числе cookie сессии, больше нельзя будет прочитать. Всем пользователям придётся войти заново. Другие данные, зашифрованные старым ключом, тоже не удастся расшифровать.

Чтобы этого избежать, перечислите старые ключи через запятую в `APP_PREVIOUS_KEYS` ровно в том виде, в каком они были заданы в `APP_KEY`.

```ini
APP_KEY=base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY=
APP_PREVIOUS_KEYS=base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w=
```

Laravel всегда шифрует текущим ключом. При расшифровке он сначала пробует текущий ключ, а затем по очереди предыдущие. Так пользователи остаются в системе, а уже отправленные подписанные URL и ссылки для сброса паролей продолжают работать.

Для ротации добавьте текущее значение `APP_KEY` в `APP_PREVIOUS_KEYS`, затем сгенерируйте новый ключ. Команда `key:generate` отказывается заменять уже заданный ключ, поэтому передайте ей опцию `--force`.

```shell
laravel key:generate --force
```

Значения в базе данных останутся зашифрованными старым ключом, пока их не запишут заново. Сохраняйте старый ключ в `APP_PREVIOUS_KEYS`, пока не перешифруете данные в этих строках новым ключом. Порядок действий описан в разделе «[Повторное шифрование столбцов новым ключом](#re-encrypting-columns)».

<a name="using-the-encrypter"></a>
## Шифрование и расшифровка

В пакете `crypt` есть функции для явного шифрования и расшифровки строк и других значений. Каждая функция берёт ключ из переданного контекста. Обработчик передаёт `r`, а job или команда передаёт полученный `ctx`. Если вы хотите, чтобы Laravel сам шифровал и расшифровывал поле модели, см. раздел «[Шифрование столбцов модели](#encrypting-model-columns)».

<a name="encrypting-a-value"></a>
### Шифрование значения

Строку можно зашифровать с помощью `crypt.EncryptString`. Допустим, в таблице `users` есть столбец `github_token`, допускающий NULL. Ему соответствует поле типа `*string` в модели `User`, а на странице настроек пользователь может вставить свой token GitHub. Этот обработчик работает на маршруте для вошедших пользователей и шифрует token GitHub перед сохранением.

```go
package settings

import (
	"go.laravel.com/crypt"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type GitHubToken struct {
	Token string `json:"token"`
}

func (f *GitHubToken) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Token, rule.Required))
}

func StoreGitHubToken(r *web.Request) *web.Response {
	form, err := r.Validate[GitHubToken]()
	if err != nil {
		return web.Fail(err)
	}

	githubToken, err := crypt.EncryptString(r, form.Token)
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": githubToken}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings")
}
```

<a name="decrypting-a-value"></a>
### Расшифровка значения

Значение можно расшифровать с помощью `crypt.DecryptString`. Функция возвращает ошибку, если расшифровать значение не удаётся, например если его изменили или зашифровали ключом, которого у вас больше нет. Этот обработчик расшифровывает token, сохранённый предыдущим обработчиком, и передаёт его в запрос к API GitHub через [HTTP-клиент](http-client.md), чтобы синхронизировать репозитории пользователя.

```go
import "go.laravel.com/httpclient"

func SyncRepositories(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.GitHubToken == nil {
		return web.Redirect("/settings")
	}

	token, err := crypt.DecryptString(r, *user.GitHubToken)
	if err != nil {
		return web.Redirect("/settings").With("status", "Please connect your GitHub account again.")
	}

	if _, err := httpclient.Token(token).Get(r, "https://api.github.com/user/repos"); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/repositories")
}
```

Если обрабатывать сбой отдельно не нужно, передайте ошибку в `web.Fail`. В ответ на запрос клиент получит ошибку сервера.

<a name="encrypting-other-types"></a>
### Шифрование значений других типов

Чтобы зашифровать значение другого типа, например структуру, вызовите `crypt.Encrypt`. Функция шифрует любое значение, которое можно преобразовать в JSON, а `crypt.Decrypt` восстанавливает значение исходного типа. В этом примере callback для [входа через соцсети](social-login.md) работает на маршруте для вошедших пользователей и сохраняет token, который выдал GitHub, в тот же столбец `github_token`, допускающий NULL.

```go
package github

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/crypt"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Callback(r *web.Request) *web.Response {
	profile, err := social.User(r, social.GitHub)
	if err != nil {
		return web.Fail(err)
	}

	githubToken, err := crypt.Encrypt(r, profile.Token)
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": githubToken}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/repositories")
}
```

Когда будете читать значение из столбца, укажите в квадратных скобках после `crypt.Decrypt` тип зашифрованного значения.

```go
token, err := crypt.Decrypt[social.Token](r, *user.GitHubToken)
if err != nil {
	return web.Fail(err)
}

// Call GitHub with token.Access...
```

<a name="encrypting-model-columns"></a>
## Шифрование столбцов модели

Если вы храните в [модели](models.md) конфиденциальное значение, например введённый на странице настроек token для API стороннего сервиса, объявите поле с типом `crypt.Encrypted[string]`. Laravel шифрует значение каждый раз, когда записывает его при создании или обновлении модели, и расшифровывает при каждой загрузке модели запросом к базе данных. Так ваш код работает с открытым значением, а в базе данных хранится только шифротекст.

Шифротекст длиннее исходного значения, и его длина может меняться. Поэтому задайте столбцу в миграции тип `text`, например с помощью `table.Text("github_token").Nullable()`. Затем объявите поле в модели. Для столбца, допускающего NULL, используйте поле-указатель. У пользователя без token это поле будет равно `nil`.

```go
// models/user.go
package models

import "go.laravel.com/crypt"

type User struct {
	ID          int64                    `json:"id"`
	Name        string                   `json:"name"`
	GitHubToken *crypt.Encrypted[string] `json:"-" db:"github_token"`
}
```

Тег `db` задаёт имя столбца, поскольку при преобразовании имени поля в snake case получилось бы `git_hub_token`.

Как и [хеш пароля](hashing.md#storing-hashes), зашифрованное значение не попадает в ответы. При выводе значение типа `Encrypted` отображается как `Encrypted([redacted])`, а при попытке сериализации в JSON возникает ошибка. Из-за неё сформировать страницу или JSON-ответ с этой моделью не удастся, пока вы не пометите поле тегом `json:"-"`. Если в ответе нужно открытое значение, передайте его явно.

При создании или обновлении передавайте открытое значение. Например, этот обработчик сохраняет token для API, отправленный через форму настроек.

```go
package settings

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type GitHubToken struct {
	Token string `json:"token"`
}

func (f *GitHubToken) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Token, rule.Required))
}

func StoreGitHubToken(r *web.Request) *web.Response {
	form, err := r.Validate[GitHubToken]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": form.Token}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings")
}
```

Чтобы задать поле вручную, например перед вызовом `model.Create`, оберните открытое значение с помощью `crypt.NewEncrypted`, как в примере `user.GitHubToken = new(crypt.NewEncrypted(token))`.

После загрузки модели расшифрованное значение доступно через `Value` этого поля. Его можно передать в любую функцию, принимающую `string`.

```go
import "go.laravel.com/httpclient"

func SyncRepositories(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.GitHubToken == nil {
		return web.Redirect("/settings")
	}

	_, err := httpclient.Token(user.GitHubToken.Value).
		Get(r, "https://api.github.com/user/repos")
	if err != nil {
		return web.Fail(err)
	}

	// ...

	return web.Redirect("/repositories")
}
```

При загрузке модели Laravel сначала пробует расшифровать значение текущим ключом, затем по очереди ключами из `APP_PREVIOUS_KEYS`. Если ни один ключ не подходит, например если ключа, которым зашифровано значение, у вас больше нет, запрос завершится ошибкой, в которой будет указано имя столбца.

<a name="encrypted-lists-and-structs"></a>
### Списки и структуры

Чтобы зашифровать список или map, объявите поле с типом `Encrypted`, указав slice или map как аргумент типа. Например, используйте `crypt.Encrypted[[]string]` или `crypt.Encrypted[map[string]string]`. Laravel преобразует значение в JSON и зашифрует результат. Так, в модели `User` можно хранить список номеров телефонов для экстренной связи:

```go
EmergencyNumbers *crypt.Encrypted[[]string] `json:"-"`
```

При создании или обновлении передавайте незашифрованный slice, как в примере `db.Values{"emergency_numbers": numbers}`. После загрузки модели он доступен через `Value` этого поля, так что число номеров можно узнать с помощью `len(user.EmergencyNumbers.Value)`.

Чтобы зашифровать свою структуру, добавьте к её полям теги `json`, как для столбца JSON. В этом примере проект хранит URL webhook, который он вызывает после каждого deploy, и секрет для его подписи.

```go
package models

import "go.laravel.com/crypt"

type DeployHook struct {
	URL    string `json:"url"`
	Secret string `json:"secret"`
}

type Project struct {
	ID         int64                        `json:"id"`
	DeployHook *crypt.Encrypted[DeployHook] `json:"-"`
}
```

При обновлении передавайте незашифрованную структуру.

```go
hook := models.DeployHook{URL: url, Secret: secret}

if err := model.Update(r, &project, db.Values{"deploy_hook": hook}); err != nil {
	return web.Fail(err)
}
```

Тип `social.Token`, который используется для [входа через соцсети](social-login.md), также подходит для хранения token OAuth в `crypt.Encrypted[social.Token]`. Тип `crypt.Encrypted[string]` шифрует строку как есть, а значения других типов сначала преобразуются в JSON.

<a name="querying-encrypted-columns"></a>
### Запросы к зашифрованным столбцам

Если дважды зашифровать одно и то же значение, получатся разные шифротексты. Поэтому база данных не может найти строку по зашифрованному значению. Условие вроде `Where("github_token", "=", token)` не найдёт ни одной строки, хотя `WhereNull` и `WhereNotNull` по-прежнему работают. Если нужно найти строку по секрету, например по ключу API, который прислал клиент, храните его [хеш](authentication.md#stateless-authentication) в отдельном индексированном столбце и выполняйте поиск по нему.

<a name="re-encrypting-columns"></a>
### Повторное шифрование столбцов новым ключом

После [ротации ключа шифрования](#rotating-your-encryption-key) значения в базе данных остаются зашифрованными старым ключом, пока их не запишут заново. `UsesPreviousKey` показывает, расшифровали ли значение поля одним из предыдущих ключей. При обновлении Laravel пропускает столбец, если значение не изменилось. Если же значение расшифровано предыдущим ключом, Laravel запишет его в любом случае. Поэтому достаточно присвоить полю то же значение, чтобы зашифровать его текущим ключом. Прежде чем удалять старый ключ из `APP_PREVIOUS_KEYS`, перешифруйте данные в строках, для которых он ещё нужен. Например, эта [команда](console.md#writing-commands) перешифровывает token GitHub каждого пользователя текущим ключом.

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/db"
	"go.laravel.com/model"

	"app/models"
)

// ReencryptTokens encrypts every user's GitHub token with the current key.
type ReencryptTokens struct{}

func (*ReencryptTokens) Name() string { return "users:reencrypt-tokens" }

func (*ReencryptTokens) Description() string {
	return "Encrypt every user's GitHub token with the current key"
}

func (*ReencryptTokens) Run(ctx context.Context, c *console.Console) error {
	users := model.Query[models.User]().WhereNotNull("github_token")

	for user, err := range users.LazyByID(ctx, 100) {
		if err != nil {
			return err
		}
		if !user.GitHubToken.UsesPreviousKey() {
			continue
		}

		if err := model.Update(ctx, &user, db.Values{
			"github_token": user.GitHubToken.Value,
		}); err != nil {
			return err
		}
	}

	c.Success("Tokens re-encrypted.")

	return nil
}
```

Добавьте команду в список `All` в файле `commands/commands.go`, как описано в разделе «[Регистрация команд](console.md#registering-commands)» руководства по консоли. Затем запустите её после deploy с новым ключом.

```shell
laravel users:reencrypt-tokens
```
