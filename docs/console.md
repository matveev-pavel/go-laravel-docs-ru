# Консоль

- [Введение](#introduction)
- [Создание команд](#writing-commands)
    - [Аргументы и опции](#arguments-and-options)
    - [Код завершения](#exit-status)
    - [Команды с защитой от параллельного запуска](#isolatable-commands)
- [Регистрация команд](#registering-commands)
- [Вывод команд](#writing-output)
    - [Оформление текста](#styled-text)
    - [Сокращённый и подробный вывод](#quiet-and-verbose-output)
- [Интерактивный ввод](#prompting-for-input)
    - [Валидация ответов](#validating-answers)
    - [Меню](#menus)
    - [Поиск вариантов](#searching)
    - [Подсказки при вводе и многострочные ответы](#suggestions-and-multiline-answers)
    - [Запуск без участия пользователя](#running-unattended)
- [Отображение хода выполнения](#showing-progress)
    - [Обработка коллекций](#processing-collections)
    - [Spinner на время выполнения функции](#running-work-with-a-spinner)
- [Обработка сигналов](#handling-signals)
    - [Долгоживущие команды](#long-running-commands)
- [Фоновая работа](#background-work)
- [Тестирование команд](#testing-commands)

<a name="introduction"></a>
## Введение

Не каждая задача в приложении начинается с HTTP-запроса. Иногда нужно импортировать CSV-файл каждую ночь, удалить устаревшие черновики или исправить несколько строк в базе данных в production. Консольные команды выполняют такие задачи через исполняемый файл самого приложения и имеют полный доступ к его конфигурации, сервисам и моделям.

Если запустить исполняемый файл без имени команды, запустится сервер приложения. Если указать имя команды, выполнится эта команда. Во время разработки запускайте команды через [Laravel CLI](installation.md#installing-the-laravel-cli). Он соберёт приложение и выполнит указанную команду.

```shell
laravel serve                 # serve the application
laravel route:list            # run a command
laravel list                  # list every command
laravel help route:list       # show a command's help
```

В production запускайте собранный исполняемый файл с теми же аргументами, например `./app migrate --force`.

Каждая команда получает контекст приложения, поэтому `config.From(ctx)`, запросы к базе данных и [каналы log](logging.md) работают так же, как в обработчиках. Входящего HTTP-запроса нет, поэтому у команды нет сессии и cookie.

<a name="writing-commands"></a>
## Создание команд

Помимо встроенных команд можно писать свои. В новых приложениях у каждой команды свой файл в пакете `commands`. Чтобы создать команду, запустите `make:command` с именем, под которым будете её вызывать.

```shell
laravel make:command posts:prune
```

`make:command` создаёт файл `commands/prune_posts.go` и добавляет команду в список `All` в файле `commands/commands.go`. Этот список приложение [регистрирует](#registering-commands). Команда — это тип с методом `Name`, который задаёт имя для запуска, методом `Description`, возвращающим описание для `list` и `--help`, и методом `Run`, который выполняет работу. Например, эта команда удаляет черновики, которые давно никто не редактировал.

```go
package commands

import (
	"context"
	"flag"

	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PrunePosts deletes stale drafts.
type PrunePosts struct {
	days int
}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete drafts that nobody has edited in a while" }

func (p *PrunePosts) Flags(flags *flag.FlagSet) {
	flags.IntVar(&p.days, "days", 30, "Delete drafts last edited more than this many `days` ago")
}

func (p *PrunePosts) Run(ctx context.Context, c *console.Console) error {
	cutoff := date.Now(ctx).AddDate(0, 0, -p.days)

	deleted, err := db.Table("posts").
		WhereNull("published_at").
		Where("updated_at", "<", cutoff).
		Delete(ctx)
	if err != nil {
		return err
	}

	c.Successf("Deleted %d drafts.", deleted)

	return nil
}
```

Когда команда появится в списке `All`, можно запускать команду и смотреть справку по ней.

```shell
laravel posts:prune --days=90
laravel posts:prune --help
```

Контекст `ctx`, который получает `Run`, даёт доступ к приложению, как и `r` в обработчике. Поэтому запросы с `ctx` обращаются к базе данных приложения. `services.From(ctx)` возвращает [сервисы](services.md) приложения, например клиент платёжного провайдера. Объект `*console.Console`, переданный как `c`, позволяет [выводить результаты и сообщения](#writing-output) и [задавать вопросы](#prompting-for-input).

<a name="arguments-and-options"></a>
### Аргументы и опции

Метод `Flags` объявляет опции команды в стандартном `flag.FlagSet`. Обычно их привязывают к полям команды. В примере выше опция `--days` привязана к полю `p.days`. Laravel разбирает опции перед вызовом `Run` и показывает их в `--help`. При каждом запуске Laravel начинает с заданных вами значений по умолчанию. Значение опции из одного запуска не переносится в следующий. Если у команды нет опций, метод `Flags` можно опустить.

Иногда команде нужны позиционные аргументы, например ID постов для публикации. Laravel помещает аргументы, следующие за опциями, в `c.Args`. Опишите их в методе `Arguments`, чтобы они отображались в `--help`, а Laravel завершался с кодом 2, если обязательный аргумент пропущен. Эта команда публикует посты с указанными ID и принимает опцию `--force` для повторной публикации уже опубликованных постов.

```go
package commands

import (
	"context"
	"flag"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PublishPosts publishes draft posts.
type PublishPosts struct {
	force bool
}

func (*PublishPosts) Name() string        { return "posts:publish" }
func (*PublishPosts) Description() string { return "Publish draft posts" }

func (p *PublishPosts) Flags(flags *flag.FlagSet) {
	flags.BoolVar(&p.force, "force", false, "Publish posts that are already published again")
}

func (*PublishPosts) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{Name: "ID", Description: "The IDs of the posts to publish", Required: true, Many: true},
	}
}

func (p *PublishPosts) Run(ctx context.Context, c *console.Console) error {
	posts := db.Table("posts").WhereIn("id", c.Args)
	if !p.force {
		posts = posts.WhereNull("published_at")
	}

	published, err := posts.Update(ctx, db.Values{"published_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	c.Successf("Published %d posts.", published)

	return nil
}
```

```shell
laravel posts:publish 3 7 12 --force
```

Если метода `Arguments` нет, команда не принимает аргументы, и Laravel отклоняет любые переданные аргументы. У каждой команды уже есть опции `-q`, `-v`, `-vv` и `-vvv` для [управления выводом](#quiet-and-verbose-output), `-n` для [управления интерактивным вводом](#running-unattended) и `-h` для справки. Объявить опции с такими именами в своих командах нельзя.

<a name="exit-status"></a>
### Код завершения

Если `Run` возвращает `nil`, команда завершается с кодом 0. Если `Run` возвращает ошибку или вызывает панику, Laravel выводит ошибку, [сообщает](errors.md#reporting-errors) о ней через ваш hook и завершает команду с кодом 1. Если во время ночного импорта сервер, с которого читаются данные, недоступен, ошибка попадёт и в систему отслеживания ошибок, и в log cron. Сообщать о ней самостоятельно перед возвратом не нужно. При ошибке в командной строке, например при неизвестной опции, команда завершается с кодом 2 и показывает, как её вызвать.

Иногда скрипту, который запускает команду, нужен особый код завершения. Например, проверка может завершаться с кодом 3, если обнаружит проблемы. Верните из команды результат вызова `console.Exit` с нужным кодом. Laravel завершится с этим кодом без дополнительного вывода и без сообщения об ошибке через hook.

```go
if len(problems) > 0 {
	c.Errorf("%d posts have broken links.", len(problems))

	return console.Exit(3)
}
```

<a name="isolatable-commands"></a>
### Команды с защитой от параллельного запуска

Иногда нужно, чтобы одновременно работал только один экземпляр команды. Например, если ночная очистка ещё идёт, повторный запуск можно пропустить. Чтобы команду `posts:prune` можно было запускать с блокировкой, добавьте метод `Isolation` в `PrunePosts`.

```go
func (*PrunePosts) Isolation([]string) console.Isolation {
	return console.Isolation{}
}
```

Laravel автоматически добавляет к команде опцию `--isolated`. Объявлять её в `Flags` не нужно. Если запустить команду с `--isolated`, Laravel попытается получить [атомарную блокировку](cache.md#atomic-locks) через хранилище cache по умолчанию.

```shell
laravel posts:prune --isolated
```

Если блокировку удерживает другой экземпляр команды, Laravel выводит `The [posts:prune] command is already running.` и пропускает вызов `Run`. Без `--isolated` команда выполняется как обычно, без проверки и получения блокировки.

> [!WARNING]
> Чтобы блокировки действовали между процессами или серверами, укажите для всех экземпляров приложения одно и то же [хранилище cache](cache.md#configuration) и один и тот же префикс. Новые приложения используют хранилище `database`. Можно также использовать `redis`. Хранилище `memory` позволяет координировать запуски только в пределах одного процесса.

Чтобы команда получала блокировку при каждом запуске без опции `--isolated`, задайте для `Always` значение `true`.

```go
func (*PrunePosts) Isolation([]string) console.Isolation {
	return console.Isolation{Always: true}
}
```

<a name="customizing-the-exit-code"></a>
#### Настройка кода завершения

Если Laravel пропускает команду, потому что блокировку удерживает другой экземпляр, команда по умолчанию завершается с кодом `0` (успех). Если скрипту или задаче мониторинга нужно узнать, что Laravel пропустил команду, передайте свой код завершения от `0` до `255`.

```shell
laravel posts:prune --isolated=12
```

<a name="lock-id"></a>
#### Идентификатор блокировки

По умолчанию Laravel использует имя команды как идентификатор блокировки независимо от её аргументов. Иногда нужно разрешить параллельные запуски с разными входными данными. Например, можно разрешить двум группам одновременно импортировать пользователей и при этом исключить параллельный импорт для одной и той же группы.

Laravel вызывает `Isolation` после разбора опций и проверки обязательных аргументов. Идентификатор блокировки можно выбрать по полям команды или по позиционным аргументам, переданным в `Isolation`. Например, в команде `users:import` используйте в качестве идентификатора блокировки обязательный аргумент с идентификатором группы.

```go
func (*ImportUsers) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{Name: "TEAM", Description: "The team to import", Required: true},
	}
}

func (*ImportUsers) Isolation(args []string) console.Isolation {
	return console.Isolation{Always: true, ID: args[0]}
}
```

<a name="lock-expiration"></a>
#### Срок действия блокировки

Laravel освобождает блокировку, как только команда завершится, даже если она вернёт ошибку. Если процесс остановится до того, как успеет освободить блокировку, срок её действия автоматически истечёт через час.

Чтобы изменить срок действия блокировки, задайте для `ExpiresAfter` значение типа `time.Duration`. Срок должен превышать ожидаемое время выполнения команды, так как после его истечения может запуститься другой экземпляр.

```go
func (*ImportUsers) Isolation(args []string) console.Isolation {
	return console.Isolation{
		Always:       true,
		ID:           args[0],
		ExpiresAfter: 15 * time.Minute,
	}
}
```

<a name="registering-commands"></a>
## Регистрация команд

Команды приложения перечислены в `commands/commands.go`. `make:command` добавляет каждую новую команду в конец списка. Если пишете команду вручную, добавьте её в `All` сами.

```go
var All = []laravel.Command{
	&PrunePosts{},
	&PublishPosts{},
}
```

`bootstrap/app.go` регистрирует этот список через опцию `Commands`.

```go
func Options() laravel.Options {
	return laravel.Options{
		// ...
		Commands: commands.All,
	}
}
```

Команда `list` показывает ваши команды вместе с командами Laravel и группирует их по префиксу перед двоеточием, например `posts`. Если вы часто запускаете команду, можно добавить ей короткое имя. Перечислите дополнительные имена в методе `Aliases`, и они появятся в справке по команде.

```go
func (*PublishPosts) Aliases() []string { return []string{"publish"} }
```

[Пакеты](packages.md#commands) тоже могут добавлять команды. Если имя вашей команды совпадает с именем команды из пакета, команда приложения заменяет команду пакета. Если имя или псевдоним вашей команды совпадает с именем или псевдонимом команды Laravel либо другой вашей команды, приложение не запустится, а в сообщении об ошибке будет указано имя команды, вызвавшей конфликт.

Чтобы регулярно запускать консольные команды, настройте для них расписание в [планировщике задач](scheduling.md).

<a name="writing-output"></a>
## Вывод команд

Команда сообщает пользователю, что она делает и что сделала. Каждое сообщение начинается с цветной метки. Сообщения идут в стандартный поток ошибок, а результаты команды, например вывод `Line` и `Table`, — в стандартный поток вывода. Если скрипт передаёт вывод команды по конвейеру, в конвейер попадут только результаты.

```go
c.Info("Importing users...")
c.Step("Reading users.csv...")
c.Success("Imported.")

c.Warn("Skipping a duplicate.")
c.Error("Could not read users.csv.")
```

Чтобы вывести обычную строку текста, используйте `Line`, а чтобы вывести пустую — `NewLine`.

```go
c.Line("Import complete.")
c.NewLine()
c.Line("Next steps...")
```

`Table` выводит строки таблицы под заголовками в стандартный поток вывода и переносит текст в ячейках, чтобы таблица умещалась по ширине терминала. Чтобы выделить ячейку цветом по её значению, например по статусу, передайте её содержимое в `Paint` и укажите один из вариантов оформления (`console.Success`, `console.Warning`, `console.Error`, `console.Info`, `console.Accent` или `console.Muted`). Столбцы останутся выровненными.

```go
c.Table([]string{"Invoice", "Status"}, [][]string{
	{"1024", c.Paint(console.Success, "Paid")},
	{"1025", c.Paint(console.Warning, "Overdue")},
})
```

У каждого метода есть версия с суффиксом `f`, которая форматирует сообщение так же, как `fmt.Sprintf`.

```go
c.Successf("Imported %d users.", imported)
c.Linef("%d rows skipped", skipped)
```

Чтобы вывести блок с заголовком, например инструкции для следующих шагов после установки, используйте `Note`.

```go
c.Note("Next steps", "Review your configuration, then run the import.")
```

Если библиотека пишет в `io.Writer`, как при записи через `encoding/csv`, передайте ей `c.Stdout()`.

<a name="styled-text"></a>
### Оформление текста

Чтобы оформить отдельные части строки, используйте `Markup`. В тегах можно указать `fg`, `bg` и `options`, разделяя их точкой с запятой. Тег закрывается с помощью `</>`.

```go
c.Markup("<fg=black;bg=cyan> Notice </> <fg=emerald-400;options=bold>Ready</>")

name, err := c.Ask(ctx, "What is your name?")
if err != nil {
	return err
}

c.Markup("<fg=sky-400>Hello, " + console.Escape(name) + ".</>")
```

Цвета можно задавать именами ANSI (`red`), [цветами Tailwind CSS](https://tailwindcss.com/docs/colors) (`emerald-400`) или шестнадцатеричными кодами (`#ff8800`). Всегда передавайте в `console.Escape` текст, который поступает извне, например ответ пользователя из примера выше. Тогда символ `<` в таком тексте не будет воспринят как начало тега. Если вывод направлен не в терминал, `Markup` выводит текст без оформления.

<a name="quiet-and-verbose-output"></a>
### Сокращённый и подробный вывод

Каждая команда принимает опции `--quiet` (`-q`) и `--verbose` (`-v`). Чтобы получить более подробный вывод, укажите `-v` до трёх раз.

```shell
laravel users:import -v
laravel users:import -vvv
laravel users:import --quiet
```

Строки, которые нужны только в подробном выводе, записывайте с помощью `Verbose`, `VeryVerbose` и `Debug` или их версий с суффиксом `f`. Каждая такая строка выводится, только если пользователь указал соответствующий или более высокий уровень детализации.

```go
c.Info("Importing users...")
c.Verbose("Reading users.csv")
c.VeryVerbose("Checking each user record")
c.Debug("Using the CSV importer")
```

| Опция | Что выводится |
| --- | --- |
| `-q`, `--quiet` | Только сообщения `c.Error` и сообщения о том, что команда завершилась ошибкой. |
| Без опции | Стандартные сообщения, результаты и ход выполнения. |
| `-v` | Добавляет строки `Verbose`. |
| `-vv` | Добавляет строки `VeryVerbose`. |
| `-vvv` | Добавляет строки `Debug`. |

Если получение данных для подробного вывода требует ресурсов, например для подсчёта нужен запрос к базе данных, сначала сравните `c.Verbosity` с нужным уровнем. Тогда запрос выполнится, только если строка будет выведена.

```go
if c.Verbosity >= console.Verbose {
	count, err := db.Table("users").Count(ctx)
	if err != nil {
		return err
	}

	c.Verbosef("%d users before the import", count)
}
```

<a name="prompting-for-input"></a>
## Интерактивный ввод

Если команде нужны данные от пользователя, например имя и адрес электронной почты нового пользователя, она может их запросить. Используйте `Ask` для ввода текста, `Secret` для ввода без отображения символов, например пароля, и `Confirm` для вопросов с ответом «да» или «нет».

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/db"
	"go.laravel.com/hash"
)

// CreateUser creates a user.
type CreateUser struct{}

func (*CreateUser) Name() string        { return "user:create" }
func (*CreateUser) Description() string { return "Create a user" }

func (*CreateUser) Run(ctx context.Context, c *console.Console) error {
	name, err := c.Ask(ctx, "What is the user's name?", console.Required())
	if err != nil {
		return err
	}

	email, err := c.Ask(ctx, "What is their email address?", console.Required())
	if err != nil {
		return err
	}

	password, err := c.Secret(ctx, "Choose a password", console.Required())
	if err != nil {
		return err
	}

	create, err := c.Confirm(ctx, "Create the user?", true)
	if err != nil || !create {
		return err
	}

	hashed, err := hash.Make(ctx, password)
	if err != nil {
		return err
	}

	err = db.Table("users").Insert(ctx, db.Values{"name": name, "email": email, "password": hashed})
	if err != nil {
		return err
	}

	c.Success("User created.")

	return nil
}
```

`Ask` и `Secret` возвращают `string`, а `Confirm` возвращает `bool`. Последний аргумент `Confirm` задаёт ответ, который метод вернёт, если пользователь нажмёт Enter. Чтобы задать для `Ask` ответ по умолчанию, который можно принять клавишей Enter, передайте `console.Default`.

```go
queue, err := c.Ask(ctx, "Which queue?", console.Default("default"))
```

Каждому интерактивному запросу передаётся контекст команды. Если во время ввода пользователь нажмёт Ctrl+C, запрос вернёт ошибку контекста. Если вернуть эту ошибку из команды, она завершится с кодом 130 без сообщения об ошибке через hook.

Если команда выполняет разрушительные операции и в production должна сначала запросить подтверждение, вызовите `ConfirmToProceed` со значением опции `--force`. Если `APP_ENV` имеет значение `production`, а `force` имеет значение `false`, Laravel предупреждает, что приложение работает в production, и запрашивает подтверждение с ответом «нет» по умолчанию. При отказе пользователя метод выводит `"Command cancelled."` и возвращает `false`.

```go
ok, err := c.ConfirmToProceed(ctx, p.force)
if err != nil {
	return err
}
if !ok {
	return console.Exit(1)
}
```

<a name="validating-answers"></a>
### Валидация ответов

Передайте `console.Required()`, чтобы запретить пустые ответы. Для своих правил передайте в `console.Validate` функцию, которая возвращает ошибку, если ответ не прошёл валидацию. Пользователь увидит текст ошибки, а команда будет повторять вопрос, пока не получит допустимый ответ.

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Placeholder("you@example.com"),
	console.Required(),
	console.Validate(func(email string) error {
		if !strings.Contains(email, "@") {
			return errors.New("Enter an email address.")
		}

		return nil
	}),
)
```

`console.Placeholder` показывает пример приглушённым цветом в пустом поле ввода. Пример не считается ответом. `console.Hint` выводит под вопросом строку с пояснением, для чего нужен ответ.

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Hint("We'll send the welcome email here."),
)
```

<a name="menus"></a>
### Меню

Если нужно выбрать одно из нескольких значений, например окружение, покажите меню. В `Choice` пользователь выбирает один вариант клавишами со стрелками, а метод возвращает выбранное значение. В `MultiChoice` можно отметить несколько вариантов клавишей пробела. Метод возвращает их в том порядке, в котором вы их перечислили.

```go
env, err := c.Choice(ctx, "Which environment?", []string{"production", "staging"},
	console.Default("staging"),
)
if err != nil {
	return err
}

roles, err := c.MultiChoice(ctx, "Which roles?", []string{"admin", "editor", "viewer"},
	console.Defaults("editor"),
)
```

Значение по умолчанию должно быть одним из вариантов меню. В `console.Defaults` перечисляются варианты, которые `MultiChoice` отмечает при открытии меню. Добавьте `console.Searchable()` в любое из этих меню, чтобы пользователь мог фильтровать варианты по мере ввода. Добавьте `console.Required()`, чтобы в `MultiChoice` требовалось выбрать хотя бы один вариант.

Чтобы подпись варианта отличалась от возвращаемого значения, передайте элементы типа `console.Item` в `c.Select`. Например, значением может быть ваша константа окружения или ID записи, а подписью — имя записи. У каждого элемента есть значение `Value`, которое возвращает `Select`, подпись `Label`, которую показывает меню, и необязательная подсказка `Hint`, которая выводится приглушённым цветом рядом с подписью.

```go
type Environment int

const (
	Production Environment = iota + 1
	Staging
)

env, err := c.Select(ctx, "Which environment?", []console.Item[Environment]{
	{Value: Production, Label: "Production", Hint: "Live customer traffic"},
	{Value: Staging, Label: "Staging", Hint: "Testing environment"},
}, console.Default(Staging))
```

`c.MultiSelect` работает так же, но позволяет выбрать несколько вариантов и возвращает их значения. В настройках по умолчанию и функциях валидации используются только значения элементов, например `Staging`.

<a name="searching"></a>
### Поиск вариантов

Меню с поиском фильтрует варианты, которые уже загружены в память. Чтобы выбрать одного пользователя из тысяч, пришлось бы сначала загрузить всех. Метод `c.Search` запрашивает варианты по мере ввода. Laravel вызывает вашу функцию с текущей строкой поиска (при открытии поля поиска это пустая строка) и показывает список возвращённых элементов `console.Item`. Как и `c.Select`, метод `c.Search` возвращает `Value` выбранного элемента.

```go
userID, err := c.Search(ctx, "Which user?", func(ctx context.Context, query string) ([]console.Item[int64], error) {
	users, err := model.Query[models.User]().
		WhereContains("name", query).
		Limit(10).
		Get(ctx)
	if err != nil {
		return nil, err
	}

	items := make([]console.Item[int64], len(users))
	for i, user := range users {
		items[i] = console.Item[int64]{Value: user.ID, Label: user.Name, Hint: user.Email}
	}

	return items, nil
}, console.Placeholder("Search by name..."))
```

Laravel дожидается завершения каждого поиска, прежде чем обновить меню. Ограничьте число результатов и следите, чтобы запрос выполнялся быстро. Если функция поиска возвращает ошибку, `c.Search` закрывает меню и возвращает эту ошибку. Чтобы подсказать пользователю, что вводить, можно передать `console.Hint`. Чтобы проверить выбранное значение, прежде чем принять ответ, передайте `console.Validate`.

```go
userID, err := c.Search(ctx, "Which user?", findUsers,
	console.Hint("Search by name or email."),
	console.Validate(func(id int64) error {
		if id == 1 {
			return errors.New("That user is protected.")
		}

		return nil
	}),
)
```

Интерактивный поиск не принимает `console.Default`, поэтому при [запуске без участия пользователя](#running-unattended) запрос на ввод завершится ошибкой. Предусмотрите передачу значения через опцию или позиционный аргумент и запрашивайте его только тогда, когда оно не указано.

<a name="suggestions-and-multiline-answers"></a>
### Подсказки при вводе и многострочные ответы

`Ask` может предлагать варианты ответа по мере ввода. Передайте фиксированный список через `console.Suggest` или функцию, которая подбирает варианты по уже введённому тексту, через `console.SuggestFunc`. Клавиша Tab подставляет выделенный вариант.

```go
language, err := c.Ask(ctx, "Which language?", console.Suggest("Go", "Python", "TypeScript"))
if err != nil {
	return err
}

emails, err := db.Table("users").Pluck[string](ctx, "email")
if err != nil {
	return err
}

email, err := c.Ask(ctx, "Which user?", console.SuggestFunc(func(input string) []string {
	var matches []string
	for _, email := range emails {
		if strings.HasPrefix(email, input) {
			matches = append(matches, email)
		}
	}

	return matches
}))
```

Пользователь может ввести любой ответ. Если он должен совпадать с одним из известных вариантов, добавьте `console.Validate`. Функция подбора вариантов вызывается при каждом нажатии клавиши, поэтому загрузите нужные данные заранее. В примере команда заранее загружает `emails`, чтобы не обращаться к базе данных из самой функции.

Для длинных ответов добавьте `console.Multiline()`. Клавиша Enter начинает новую строку. Нажмите Escape, чтобы увидеть весь ответ, затем Enter, чтобы его отправить.

```go
description, err := c.Ask(ctx, "Describe your project", console.Multiline())
```

<a name="running-unattended"></a>
### Запуск без участия пользователя

Когда команду запускает скрипт для deploy или задача cron, на её вопросы некому отвечать. Передайте `--no-interaction` (`-n`), и для каждого вопроса будет взят ответ по умолчанию. Laravel действует так же, когда стандартный поток ввода не связан с терминалом. Если для вопроса нет ответа по умолчанию, возникает ошибка, в которой указан этот вопрос. Поэтому у каждого вопроса команды, которую могут запустить без участия пользователя, должен быть ответ по умолчанию или опция для пропуска вопроса, как в `migrate --force`, где команда пропускает подтверждение.

Сама по себе опция `--quiet` не отключает вопросы. Чтобы команда выполнилась без участия пользователя, передайте обе опции.

```shell
laravel user:create --quiet --no-interaction
```

<a name="showing-progress"></a>
## Отображение хода выполнения

Когда команда обрабатывает тысячи записей, индикатор выполнения показывает, какая часть работы уже сделана. Используйте индикатор выполнения, если известно общее число элементов. Если оно неизвестно, используйте spinner. Например, эта команда удаляет неопубликованные черновики и по ходу обновляет индикатор выполнения.

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/model"

	"app/models"
)

// PrunePosts deletes unpublished drafts.
type PrunePosts struct{}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete every unpublished draft" }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
	if err != nil {
		return err
	}

	bar := c.Progress(len(drafts), "Deleting drafts...")

	for _, draft := range drafts {
		if err := model.Delete(ctx, &draft); err != nil {
			bar.Fail("Couldn't delete the drafts.")

			return err
		}

		bar.Advance(1)
	}

	bar.Finish("Drafts deleted.")

	return nil
}
```

У spinner тот же порядок запуска и завершения. Общее число элементов для него не требуется.

```go
spinner := c.Spinner("Loading users...")

users, err := model.Query[models.User]().Get(ctx)
if err != nil {
	spinner.Fail("Couldn't load the users.")

	return err
}

spinner.Finish("Users loaded.")
```

Вызовите `Message`, чтобы изменить подпись индикатора, и `Hint`, чтобы показать под ней подсказку приглушённым цветом. Завершайте каждый индикатор выполнения или spinner вызовом `Finish`, `Cancel` или `Fail`. Эти методы меняют только отображение в терминале. Чтобы сама команда завершилась ошибкой, верните ошибку из `Run`. `Advance` можно вызывать одновременно из нескольких горутин.

Пока индикатор выполнения или spinner отображается, сообщения команды, например из `c.Warn`, выводятся над ним. Задайте все вопросы до запуска индикатора и показывайте только один индикатор за раз. Если вывод направлен не в терминал, а, например, в файл log, индикатор выполнения выводит только итоговое сообщение.

<a name="processing-collections"></a>
### Обработка коллекций

`c.ProgressEach` вызывает функцию для каждого элемента slice и после каждого вызова продвигает индикатор выполнения. Вот как выглядит `posts:prune` с использованием `ProgressEach`.

```go
drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
if err != nil {
	return err
}

return c.ProgressEach(
	"Deleting drafts...",
	drafts,
	func(draft models.Post, bar *console.Progress) error {
		bar.Message("Deleting " + draft.Title + "...")

		return model.Delete(ctx, &draft)
	},
)
```

Если функция возвращает ошибку, `ProgressEach` сразу останавливается, отмечает сбой на индикаторе выполнения и возвращает её.

<a name="running-work-with-a-spinner"></a>
### Spinner на время выполнения функции

Используйте `c.Spin`, чтобы показывать spinner, пока выполняется функция. Вызов вернёт те же значения, что и функция.

```go
users, err := c.Spin("Loading users...", func() ([]models.User, error) {
	return model.Query[models.User]().Get(ctx)
})
```

Если функция возвращает ошибку, spinner показывает сбой, а `Spin` возвращает её.

Чтобы показать несколько индикаторов выполнения и spinner под общим заголовком, например для операций в отдельных горутинах, запускайте их через `*console.ProgressGroup`, которую возвращает `c.ProgressGroup`. В конце завершите группу вызовом `Finish`.

<a name="handling-signals"></a>
## Обработка сигналов

Операционная система отправляет команде сигнал, когда пользователь нажимает Ctrl+C или менеджер процессов посылает `SIGTERM`. По умолчанию Laravel отменяет контекст, который получает `Run`, и выполняющийся запрос прерывается с ошибкой. Если команда возвращает ошибку, которая оборачивает ошибку контекста, она завершается с кодом 130 без дополнительного вывода. Повторное нажатие Ctrl+C немедленно завершает процесс.

Иногда команду нельзя останавливать посреди шага. Чтобы закончить текущую порцию работы перед выходом, перехватите сигнал. Перечислите сигналы в методе `Signals`, и Laravel направит их в `c.Signals`, оставив контекст команды активным. Так команда сможет остановиться в безопасной точке. `console.ShutdownSignals()` возвращает стандартные сигналы завершения для текущей платформы (`os.Interrupt` и `SIGTERM` в Unix, `os.Interrupt` в Windows). Например, эта команда удаляет черновики по сто штук и останавливается после обработки текущей страницы.

```go
package commands

import (
	"context"
	"os"

	"go.laravel.com/console"
	"go.laravel.com/db"
)

// PrunePosts deletes unpublished drafts.
type PrunePosts struct{}

func (*PrunePosts) Name() string         { return "posts:prune" }
func (*PrunePosts) Description() string  { return "Delete every unpublished draft" }
func (*PrunePosts) Signals() []os.Signal { return console.ShutdownSignals() }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	for {
		ids, err := db.Table("posts").
			WhereNull("published_at").
			OrderBy("id").
			Limit(100).
			Pluck[int64](ctx, "id")
		if err != nil || len(ids) == 0 {
			return err
		}

		if _, err := db.Table("posts").WhereIn("id", ids).Delete(ctx); err != nil {
			return err
		}

		select {
		case <-c.Signals:
			c.Info("Stopped. Run the command again to delete the rest.")

			return console.Exit(130)
		default:
		}
	}
}
```

Сам по себе перехват сигнала не останавливает команду и не меняет код её завершения. Повторное нажатие Ctrl+C тоже не завершает процесс. При прерывании верните `console.Exit(130)`. Код 130 соответствует стандартному соглашению оболочки для Ctrl+C. Скрипты, которые вызывают команду, смогут определить, что работа не завершилась. Если сигнал приходит во время ожидания ответа на вопрос, ожидание всё равно прерывается, а команда завершается с кодом 130.

Сигнал `os.Interrupt` соответствует Ctrl+C на всех платформах. В Unix можно также перехватывать `syscall.SIGTERM`, `syscall.SIGHUP`, `syscall.SIGQUIT`, `syscall.SIGUSR1` и `syscall.SIGUSR2`.

<a name="long-running-commands"></a>
### Долгоживущие команды

Такие команды, как `serve`, `queue:work` или ваша команда опроса ленты, работают, пока их не остановят. Дождитесь завершения контекста через `select` и выйдите из метода. По умолчанию на всё время работы команды Laravel открывает для неё span в [trace](tracing.md). Если команда никогда не завершается, span остаётся открытым, и вся работа команды попадает в один незавершённый trace. Добавьте метод `LongRunning`, возвращающий `true`, и команда будет выполняться без этого span.

```go
package commands

import (
	"context"
	"time"

	"go.laravel.com/console"

	"app/feeds"
)

// WatchFeeds fetches new posts until it's stopped.
type WatchFeeds struct{}

func (*WatchFeeds) Name() string        { return "feeds:watch" }
func (*WatchFeeds) Description() string { return "Fetch new posts from every feed until stopped" }
func (*WatchFeeds) LongRunning() bool   { return true }

func (*WatchFeeds) Run(ctx context.Context, c *console.Console) error {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	for {
		if err := feeds.Refresh(ctx); err != nil {
			return err
		}

		select {
		case <-ctx.Done():
			return nil
		case <-ticker.C:
		}
	}
}
```

Если работу нужно выполнять только по расписанию, [запланируйте](scheduling.md) её. Тогда не понадобится менеджер процессов, который поддерживает работу команды.

Если долгоживущая команда хранит в памяти данные, которые нужно периодически обрабатывать, например записывать счётчики в базу данных, включите для команды [тики](tasks.md#ticks) приложения. Для этого добавьте метод `WithTicks`, возвращающий `true`.

```go
func (*WatchFeeds) LongRunning() bool { return true }
func (*WatchFeeds) WithTicks() bool   { return true }
```

Во время таких тиков `laravel.CurrentHost(ctx)` сообщает тип хоста `HostCommand`, а в поле `Command` указывает `"feeds:watch"`. При завершении команды каждый тик с `RunOnShutdown` выполнится ещё раз.

<a name="background-work"></a>
## Фоновая работа

Консольные команды и [задачи по расписанию](scheduling.md) могут запускать [фоновую работу](context.md#background-work), передавая свой `ctx` в `laravel.Background`, как обработчики при вызове `r.Background`. Когда команда возвращает управление, Laravel ждёт завершения фоновой работы, прежде чем завершить процесс. Например, эта команда в фоне отправляет уведомление о посте через webhook.

```go
package commands

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/httpclient"
	"go.laravel.com/model"

	"app/models"
)

// AnnouncePost announces a published post.
type AnnouncePost struct{}

func (*AnnouncePost) Name() string        { return "posts:announce" }
func (*AnnouncePost) Description() string { return "Announce a post to the newsletter service" }

func (*AnnouncePost) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{
			Name:        "ID",
			Description: "The ID of the post to announce",
			Required:    true,
		},
	}
}

func (*AnnouncePost) Run(ctx context.Context, c *console.Console) error {
	post, err := model.Find[models.Post](ctx, c.Args[0])
	if err != nil {
		return err
	}

	laravel.Background(ctx, func(ctx context.Context) error {
		_, err := httpclient.JSON(map[string]any{"post_id": post.ID, "title": post.Title}).
			EnsureSuccessful().
			Post(ctx, "https://example.com/webhooks/announcements")

		return err
	})

	c.Successf("Announcing %q.", post.Title)

	return nil
}
```

Laravel ждёт не дольше `SERVER_SHUTDOWN_TIMEOUT` (по умолчанию 20 секунд), затем отменяет контекст всех операций, которые ещё выполняются. Ошибки и паники при фоновой работе записываются в log. Код завершения команды при этом не меняется.

<a name="testing-commands"></a>
## Тестирование команд

Чтобы протестировать команду, создайте тестовый клиент с помощью [`laraveltest.New`](testing.md#configuring-your-tests), затем передайте командную строку (часть после `laravel`) в его метод `Command`.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/date"
	"go.laravel.com/db"

	"app/tests"
)

func TestPruningDeletesOnlyStaleDrafts(t *testing.T) {
	client := tests.New(t)
	now := date.Now(client.Context())

	err := db.Table("posts").Insert(client.Context(),
		db.Values{"title": "Old draft", "updated_at": now.AddDate(0, -2, 0)},
		db.Values{"title": "Older draft", "updated_at": now.AddDate(0, -3, 0)},
		db.Values{"title": "New draft", "updated_at": now},
	)
	if err != nil {
		t.Fatal(err)
	}

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")

	client.AssertDatabaseMissing("posts", db.Values{"title": "Old draft"})
	client.AssertDatabaseHas("posts", db.Values{"title": "New draft"})
}
```

Команда выполняется в процессе теста и использует базу данных тестового клиента, поэтому ей доступны строки, созданные тестом. Laravel перехватывает стандартный поток вывода и стандартный поток ошибок по отдельности. Результаты `Line` и `Table` идут в стандартный поток вывода (`AssertOutputContains`). Сообщения `Info`, `Success`, `Warn` и `Error`, а также ошибка, которую возвращает `Run`, идут в стандартный поток ошибок (`AssertErrorOutputContains`). Чтобы проверить отсутствие вывода, используйте `AssertOutputMissing`, `AssertErrorOutputMissing` и `AssertNoOutput`. Код завершения можно проверить с помощью `AssertExitCode` или `AssertFailed`.

`Command` разбивает командную строку по пробелам, а слова в кавычках считает одним аргументом. Чтобы передать значения аргументов без разбора строки, используйте `CommandArgs`.

```go
client.CommandArgs([]string{"posts:publish", "42", "--force"}).AssertSuccessful()
```

Для проверки интерактивного ввода передайте по одному `laraveltest.Answer` на каждый вопрос в том порядке, в котором команда их задаёт.

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("What is their email address?", "taylor@laravel.com"),
	laraveltest.Answer("Choose a password", "secret-password"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

Для `MultiChoice` перечислите варианты через запятую (например, `"admin, editor"`). Для `Select` или `MultiSelect` передайте подписи вариантов (например, `"Staging"`). Для многострочного ответа соедините строки через `\n`. Для интерактивного ввода через `c.Search` передайте `laraveltest.AnswerSearch`. Укажите строку поиска и подпись нужного результата или его позицию в списке, считая с единицы.

```go
client.Command("users:ban",
	laraveltest.AnswerSearch("Which user?", "tay", "Taylor Otwell"),
	laraveltest.Answer("Ban this user?", "yes"),
).AssertSuccessful()
```

Тест завершится ошибкой, если очередной ответ относится к другому вопросу или если команда так и не задаст вопрос, на который вы ответили. Если ответы не переданы, для каждого вопроса используется значение по умолчанию, как с `-n`.

Чтобы проверить перехват сигналов, имитируйте отправку сигнала с помощью `laraveltest.Signal`.

```go
client.Command("posts:prune", laraveltest.Signal(os.Interrupt)).
	AssertExitCode(130).
	AssertErrorOutputContains("Stopped.")
```

> [!WARNING]
> В тестах команды выполняют те же действия, что и при обычном запуске. Например, запуск `key:generate` без `--show` записывает данные в файл `.env`. Команда `serve` возвращает управление только после завершения контекста. Поэтому маршруты проверяйте с помощью [HTTP-тестов](testing.md#making-requests).
