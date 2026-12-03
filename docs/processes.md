# Процессы

- [Введение](#introduction)
- [Выполнение процессов](#running-processes)
    - [Процессы, завершившиеся ошибкой](#failed-processes)
    - [Команды оболочки](#shell-commands)
- [Опции запуска процессов](#process-options)
    - [Рабочий каталог](#working-directory)
    - [Тайм-ауты](#timeouts)
    - [Переменные окружения](#environment-variables)
    - [Входные данные](#input)
- [Чтение вывода во время работы процесса](#process-output)
- [Запуск процессов](#starting-processes)
    - [Чтение вывода по мере поступления](#reading-output-as-it-arrives)
    - [Ожидание вывода](#waiting-for-output)
    - [Сигналы и остановка процессов](#signals-and-stopping)
- [Одновременный запуск процессов](#concurrent-processes)
- [Тестирование](#testing)
    - [Настройка результатов fake](#faking-results)
    - [Ошибки через fake](#faking-failures)
    - [Запрет процессов без подходящего шаблона](#preventing-stray-processes)
    - [Доступные assertion](#available-assertions)

<a name="introduction"></a>
## Введение

Пакет `process` в Laravel запускает внешние программы, например `ffmpeg` для создания миниатюры видео или `git` при deploy, и возвращает их вывод и код завершения. Пакет останавливает программу по истечении её тайм-аута или при завершении запроса, из которого её запустили. В тестах можно использовать fake для процессов, чтобы набор тестов не зависел от исполняемых файлов, установленных на хосте.

Каждому процессу передаётся контекст, в котором доступно ваше приложение. Обработчик передаёт `r`, а job, listener или команда передают полученный `ctx`. Каждый процесс запускается через приложение, поэтому [fake в тестах](#testing) могут вернуть результат для любого из них.

<a name="running-processes"></a>
## Выполнение процессов

Чтобы запустить программу и дождаться её завершения, передайте в `process.Run` контекст, имя программы и её аргументы. Вызов идёт напрямую, без оболочки, поэтому программа получает каждый аргумент ровно в том виде, в каком вы его передали. Например, этот обработчик показывает commit, которому соответствует запущенный на сервере код.

```go
package deploys

import (
	"go.laravel.com/process"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := process.Run(r, "git", "log", "-1", "--format=%h %s")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Output)
}
```

`Run` возвращает `*process.Result`. По его полям и методам можно узнать, как завершился процесс и что он вывел.

| Поле или метод | Что содержит или возвращает |
| --- | --- |
| `Command` | Командная строка, например `git log -1 '--format=%h %s'` |
| `ExitCode` | Код завершения или `-1`, если процесс принудительно остановили |
| `Output` | Стандартный вывод |
| `ErrorOutput` | Стандартный поток ошибок |
| `Successful()` | Равен ли код завершения `0` |
| `Failed()` | Завершился ли процесс с ненулевым кодом или был принудительно остановлен |
| `EnsureSuccessful()` | `*process.ExitError`, если процесс не завершился успешно |

`Output` и `ErrorOutput` являются строками. В Go строка может содержать как текст, так и двоичные данные. Если программа выводит изображение, преобразуйте вывод с помощью `[]byte(res.Output)`.

<a name="failed-processes"></a>
### Процессы, завершившиеся ошибкой

Ненулевой код завершения сам по себе не считается ошибкой, потому что некоторые программы возвращают его при штатной работе. Например, `grep` возвращает `1`, если ни одна строка не подошла. Чтобы считать ненулевой код завершения ошибкой, сначала вызовите `EnsureSuccessful`. Тогда `Run` вернёт `*process.ExitError` вместо `*process.Result`.

```go
_, err := process.EnsureSuccessful().Run(ctx, "git", "pull")
```

Если результат уже получен, можно вызвать `res.EnsureSuccessful()`. В сообщении об ошибке указаны команда и её код завершения, затем приводится конец её вывода. По этой записи в log можно понять, почему процесс завершился ошибкой. Если обработчик возвращает ошибку через `web.Fail`, пользователь получает ответ с кодом `500`.

`Run` может вернуть следующие ошибки.

| Ошибка | Когда возникает |
| --- | --- |
| `*process.StartError` | Программа не запустилась, например потому, что она не установлена. Отсутствие программы проверяет `errors.Is(err, exec.ErrNotFound)` |
| `*process.ExitError` | Процесс завершился ошибкой при включённом `EnsureSuccessful`. В поле `Result` этой ошибки хранится `*process.Result` |
| `*process.TimeoutError` | Процесс превысил [тайм-аут](#timeouts) и был принудительно остановлен |
| Ошибка, которая оборачивает ошибку контекста | Контекст завершился раньше процесса, например при отключении клиента, и процесс был принудительно остановлен. Отмену контекста проверяет `errors.Is(err, context.Canceled)` |

Чтобы обработать отдельные случаи, например отсутствие программы или невозможность прочитать изображение, определите вид ошибки с помощью `errors.Is` и `errors.As`.

```go
res, err := process.EnsureSuccessful().Run(r, "convert", path, "thumbnail.png")

var failed *process.ExitError
switch {
case errors.Is(err, exec.ErrNotFound):
	return web.Text("ImageMagick isn't installed.").WithStatus(http.StatusServiceUnavailable)
case errors.As(err, &failed) && failed.Result.ExitCode == 1:
	return web.Text("That image can't be converted.").WithStatus(http.StatusUnprocessableEntity)
case err != nil:
	return web.Fail(err)
}
```

<a name="shell-commands"></a>
### Команды оболочки

Иногда нужны возможности, которые есть только у оболочки, например каналы, перенаправления или подстановка имён файлов по шаблону. `Shell` выполняет командную строку через системную оболочку (`sh -c` в Unix и `cmd /C` в Windows).

```go
res, err := process.Shell(r, "cat storage/logs/*.log | grep -c ERROR")
```

> [!WARNING]
> Никогда не составляйте команду оболочки из пользовательского ввода. В вызове `Shell(ctx, "convert "+name+" thumbnail.png")` специально подобранное имя файла может привести к выполнению посторонних команд. Передавайте пользовательский ввод в `Run` отдельным аргументом. При любом содержимом он останется одним аргументом.

<a name="process-options"></a>
## Опции запуска процессов

Чтобы изменить рабочий каталог, ограничение по времени, переменные окружения или стандартный ввод, задайте нужные опции цепочкой вызовов перед `Run`. Каждая опция возвращает новый объект для запуска процессов. У исходного объекта сохраняются его настройки, поэтому его можно использовать как шаблон для повторных запусков. В этом примере один и тот же скрипт импортирует сначала пользователей, а затем посты.

```go
importer := process.Dir("scripts").
	Timeout(2*time.Minute).
	Env("IMPORT_PATH", "storage/imports")

users, err := importer.Run(ctx, "bash", "import.sh", "users")
posts, err := importer.Run(ctx, "bash", "import.sh", "posts")
```

<a name="working-directory"></a>
### Рабочий каталог

Исходный рабочий каталог процесса совпадает с [базовым путём](configuration.md#the-base-path) приложения. Чтобы запустить процесс в другом каталоге, например в `frontend`, где лежат скрипты сборки, передайте этот каталог в `Dir`. Метод `Dir` разрешает относительный путь от базового. Можно передать и абсолютный путь.

```go
res, err := process.Dir("frontend").Run(ctx, "npm", "run", "build")

res, err = process.Dir("/tmp/builds").Run(ctx, "git", "status")
```

<a name="timeouts"></a>
### Тайм-ауты

Laravel принудительно останавливает процесс, который работает дольше 60 секунд, и `Run` возвращает `*process.TimeoutError`. Измените ограничение через `Timeout` или снимите его вызовом `Timeout(0)`. Можно также задать `IdleTimeout`, чтобы принудительно остановить процесс, если он слишком долго ничего не выводит. Такой тайм-аут бездействия сработает, например, если скрипт завис в ожидании ответа на сетевой вызов, даже когда ему разрешено работать долго.

```go
res, err := process.Timeout(10*time.Minute).
	IdleTimeout(30*time.Second).
	Run(ctx, "bash", "import.sh")
```

Поле `Result` ошибки содержит всё, что процесс успел вывести до того, как Laravel его принудительно остановил. Поле `Idle` равно `true`, если сработал тайм-аут бездействия.

<a name="environment-variables"></a>
### Переменные окружения

Процессы наследуют окружение приложения, включая значения из файла `.env`. Скрипту может понадобиться своя переменная, например с путём к каталогу, из которого нужно импортировать данные. Метод `Env` задаёт переменную и заменяет одноимённую унаследованную переменную, если она есть. Метод `UnsetEnv` удаляет унаследованную переменную.

```go
res, err := process.Env("IMPORT_PATH", "storage/imports").
	Env("BATCH_SIZE", "500").
	UnsetEnv("AWS_SECRET_ACCESS_KEY").
	Run(ctx, "bash", "import.sh")
```

Если вы запускаете программу, которой доверяете не полностью, держите секреты вроде `APP_KEY` вне её окружения. Метод `WithoutInheritingEnv` передаёт процессу только те переменные, которые вы задали. Большинству программ нужен `PATH`, чтобы находить другие программы, которые они запускают. Задайте и `PATH`.

```go
res, err := process.WithoutInheritingEnv().
	Env("NODE_ENV", "production").
	Env("PATH", "/usr/local/bin:/usr/bin:/bin").
	Run(ctx, "node", "render.js")
```

<a name="input"></a>
### Входные данные

Некоторые программы читают данные из стандартного ввода. Например, `wc` так считает строки. Метод `Input` записывает ваш текст в стандартный ввод процесса, а затем закрывает его. Без `Input` стандартный ввод пуст, поэтому при чтении программа сразу получит конец ввода и не будет ждать данных.

```go
res, err := process.Input("Taylor\nAbigail\n").Run(r, "wc", "-l")
```

<a name="process-output"></a>
## Чтение вывода во время работы процесса

Долгая сборка или импорт могут занять несколько минут. Ход работы можно показывать сразу, например в [консольной команде](console.md). Передайте в `Stdout` и `Stderr` объекты для записи. Вывод будет поступать в них по мере того, как процесс его записывает. В этом примере команда показывает вывод сборки в терминале.

```go
func (*Build) Run(ctx context.Context, c *console.Console) error {
	_, err := process.Stdout(c.Stdout()).
		Stderr(c.Stderr()).
		Timeout(10*time.Minute).
		EnsureSuccessful().
		Run(ctx, "npm", "run", "build")

	return err
}
```

Для записи подойдёт любой `io.Writer`, например файл. Если запись завершится ошибкой, процесс продолжит работу. Метод `Run` вернёт ошибку записи после завершения процесса.

Если процесс выводит больше данных, чем вы хотите держать в памяти, вызовите `Quietly`. Вывод не попадёт в `*process.Result`, а объекты для записи по-прежнему получат его целиком. Это пригодится, например, когда вы записываете дамп базы данных в файл.

```go
dump, err := os.Create(config.From(ctx).App.StoragePath("backups", "database.sql"))
if err != nil {
	return err
}
defer dump.Close()

_, err = process.Stdout(dump).
	Quietly().
	Timeout(0).
	EnsureSuccessful().
	Run(ctx, "pg_dump", "forge")
```

<a name="starting-processes"></a>
## Запуск процессов

`Run` ждёт завершения процесса. Если вашему коду в это время нужно выполнить другую работу, вызовите `Start`. Этот метод запустит процесс и сразу вернёт `*process.Running`. Когда понадобится `*process.Result` этого процесса, вызовите `Wait`.

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

// Do other work while the import runs...

res, err := importing.Wait()
```

Процесс останавливается, когда завершается контекст, переданный в `Start`. Поэтому процесс, который запустил обработчик, останавливается при завершении запроса. Метод `PID` возвращает идентификатор процесса в операционной системе. Метод `Done` возвращает канал, который Laravel закрывает по завершении процесса. Это позволяет дождаться процесса в `select`. Чтобы запустить [команду оболочки](#shell-commands), используйте `StartShell`.

<a name="reading-output-as-it-arrives"></a>
### Чтение вывода по мере поступления

Иногда нужно сохранить управление в своём коде и обрабатывать каждый фрагмент вывода запущенного процесса, например записывать ход импорта в базу данных по мере поступления строк. Метод `Chunks` возвращает итератор по выводу, который можно перебрать в цикле. Цикл заканчивается, когда процесс закрывает потоки вывода или завершается контекст, переданный в `Chunks`.

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

for chunk := range importing.Chunks(ctx) {
	// Record the progress in chunk...
}

res, err := importing.Wait()
```

`Chunks` выдаёт данные из стандартного вывода и стандартного потока ошибок с момента запуска процесса. Второй цикл продолжает чтение с места, где закончился первый. Один фрагмент содержит то, что процесс записал за один раз. В нём может быть часть строки или несколько строк. Если нужны целые строки, разбивайте текст по переводам строк самостоятельно.

<a name="waiting-for-output"></a>
### Ожидание вывода

Некоторые программы, например серверы, продолжают работать, когда уже готовы к использованию. Прежде чем обращаться к серверу, нужно дождаться его готовности. Метод `WaitUntil` передаёт каждый фрагмент вывода вашей функции, пока та не вернёт `true`, например обнаружив адрес, на котором сервер принимает соединения. Метод `WaitUntil` возвращает `true`, если функция нашла совпадение, и `false`, если раньше завершился контекст или программа завершилась до того, как была готова.

```go
server, err := process.Timeout(0).Start(ctx, "node", "bootstrap/ssr/app.js")
if err != nil {
	return err
}

ready, cancel := context.WithTimeout(ctx, 10*time.Second)
defer cancel()

listening := func(chunk string) bool {
	return strings.Contains(chunk, "Listening")
}

if !server.WaitUntil(ready, listening) {
	_, err := server.Stop(time.Second)

	return errors.Join(errors.New("the SSR server didn't start"), err)
}
```

`WaitUntil` читает те же фрагменты, что и [`Chunks`](#reading-output-as-it-arrives), с момента запуска процесса. Функция сможет распознать сообщение о том, что сервер принимает соединения, даже если сервер вывел его до вызова `WaitUntil`. Ищите короткий текст, поскольку длинный может оказаться разбит на два фрагмента.

<a name="signals-and-stopping"></a>
### Сигналы и остановка процессов

Если работающий процесс, например сервер выше, больше не нужен, вызовите `Stop` и укажите, сколько времени дать ему на штатное завершение. В Unix метод `Stop` посылает процессу сигнал `SIGTERM`, чтобы тот успел освободить ресурсы. Если к концу отведённого времени процесс всё ещё работает, метод принудительно завершает его. В Windows метод `Stop` сразу завершает процесс принудительно. Как и `Wait`, метод `Stop` возвращает `*process.Result` процесса.

```go
res, err := server.Stop(10 * time.Second)
```

Некоторые программы реагируют и на другие сигналы. Например, сервер может заново загрузить конфигурацию по сигналу `SIGUSR2`. В Unix метод `Signal` отправляет процессу любой сигнал.

```go
err := server.Signal(syscall.SIGUSR2)
```

В Unix сигналы, вызов `Stop`, тайм-ауты и завершение контекста действуют и на дочерние процессы, в том числе запущенные командой оболочки.

<a name="concurrent-processes"></a>
## Одновременный запуск процессов

Иногда нужно запустить несколько независимых процессов, например два скрипта импорта. При последовательном запуске их время работы складывается. Передайте в [`task.Run`](tasks.md#running-work-concurrently) по функции на процесс. Метод запустит их одновременно и дождётся завершения всех функций. Каждая функция запускает свой процесс с полученным `ctx`.

```go
var users, posts *process.Result
err := task.Run(ctx,
	func(ctx context.Context) (err error) {
		users, err = process.EnsureSuccessful().Run(ctx, "bash", "import-users.sh")
		return err
	},
	func(ctx context.Context) (err error) {
		posts, err = process.EnsureSuccessful().Run(ctx, "bash", "import-posts.sh")
		return err
	},
)
if err != nil {
	return err
}
```

Если один процесс завершается ошибкой, `task.Run` отменяет контекст другой функции, и Laravel принудительно останавливает её процесс, чтобы тот не продолжал работу впустую. Затем `task.Run` возвращает ошибку этого процесса.

<a name="testing"></a>
## Тестирование

Тест должен работать независимо от того, установлен ли `ffmpeg`, и не должен менять рабочую копию Git. Метод `processtest.New` добавляет в приложение теста fake, который записывает, какие процессы приложение пыталось запустить, без фактического запуска. По умолчанию для каждого процесса возвращается пустой результат с успешным кодом завершения.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/processtest"

	"app/tests"
)

func TestImportingRunsTheScript(t *testing.T) {
	client := tests.New(t)
	processes := processtest.New(client)

	client.Post("/imports", nil).AssertOK()

	processes.AssertRan("bash import.sh")
}
```

У приложения каждого теста свой fake, поэтому параллельные тесты никогда не используют один и тот же экземпляр. Fake также возвращает результаты для процессов, которые тест запускает с `client.Context()`, например когда он напрямую вызывает `Handle` у job.

> [!NOTE]
> [Планировщик](scheduling.md) выполняет задачи `Exec` и `Shell` без пакета `process`, поэтому fake для процессов на них не действует.

<a name="faking-results"></a>
### Настройка результатов fake

Чтобы fake возвращал заданный ответ для команд, подходящих под шаблон, передайте этот шаблон в `Respond`. Символ `*` совпадает с любой последовательностью символов. Шаблон проверяется по всей командной строке (например, `git status` для `Run(ctx, "git", "status")`). Ответ команды определяется первым подходящим шаблоном. Для каждого шаблона можно задать один из трёх видов ответа.

- `processtest.Result` задаёт вывод и код завершения команды.
- `processtest.NewSequence` возвращает очередной результат из последовательности при каждом запуске команды.
- `processtest.AnswerFunc` вызывает вашу функцию, передаёт ей команду и получает от неё ответ.

В этом fake используются все три вида ответа.

```go
processes := processtest.New(client).
	Respond("git rev-parse *", processtest.Result{Output: "a1b2c3\n"}).
	Respond("bash import.sh", processtest.Result{
		Output:      "Importing...\n",
		ErrorOutput: "No such file\n",
		ExitCode:    1,
	}).
	Respond("ls *", processtest.NewSequence(
		processtest.Result{Output: "first\n"},
		processtest.Result{Output: "second\n"},
	)).
	Respond("wc -l", processtest.AnswerFunc(func(cmd *process.Command) processtest.Answer {
		lines := strings.Count(cmd.Input, "\n")

		return processtest.Result{Output: fmt.Sprintf("%d\n", lines)}
	}))
```

Заданная через fake ошибка ведёт себя как настоящая. В примере выше `EnsureSuccessful` вернёт `*process.ExitError` для результата команды `bash import.sh`. Если последовательность исчерпана, следующий запуск завершится ошибкой `process.ErrNotFaked`, если только вы не задали для последовательности итоговый ответ через `WhenEmpty`. Когда ваш код читает вывод через объекты для записи `Stdout` и `Stderr` либо через `Chunks` или `WaitUntil`, Laravel отдаёт вывод из fake по одной строке.

<a name="faking-failures"></a>
### Ошибки через fake

Ваш код должен обрабатывать и случаи, когда процесс так и не завершается или вовсе не запускается. Метод `processtest.TimedOut` завершает запуск ошибкой `*process.TimeoutError`. Поле `Result` этой ошибки содержит вывод, переданный в `TimedOut`. Метод `processtest.FailedToStart` завершает запуск ошибкой `*process.StartError`, которая оборачивает переданную ошибку, например `exec.ErrNotFound` для программы, которая не установлена.

```go
processes := processtest.New(client).
	Respond("ffmpeg *", processtest.TimedOut(processtest.Result{Output: "frame=120\n"})).
	Respond("convert *", processtest.FailedToStart(exec.ErrNotFound)).
	Respond("rsync *", processtest.NewSequence(
		processtest.TimedOut(processtest.Result{}),
		processtest.Result{},
	))
```

Чтобы проверить код, который повторяет попытку после ошибки, сначала добавьте в последовательность сбой, а затем успешный результат, как в шаблоне для `rsync`.

<a name="preventing-stray-processes"></a>
### Запрет процессов без подходящего шаблона

Процесс, которому не подошёл ни один шаблон, получает пустой результат с успешным кодом завершения. Чтобы убедиться, что для каждого ожидаемого процесса в тесте настроен fake, вызовите `PreventStrayProcesses`. Тогда запуск процесса без подходящего шаблона завершится ошибкой `process.ErrNotFaked`. В сообщении об ошибке будет указана команда.

```go
processes := processtest.New(client).
	Respond("git *", processtest.Result{}).
	PreventStrayProcesses()
```

<a name="available-assertions"></a>
### Доступные assertion

После выполнения кода в тесте проверьте, какие процессы этот код запустил. Эти assertion проверяют точное совпадение командных строк.

```go
processes.AssertRan("git pull")
processes.AssertRanTimes("git pull", 1)
processes.AssertNotRan("git push")
processes.AssertRanInOrder("git pull", "bash import.sh")
processes.AssertNothingRan()
```

Чтобы проверить другие свойства процесса, например заданный при запуске тайм-аут, используйте `AssertRanWhere`. Этот метод передаёт вашей функции каждый `*process.Command`. Assertion проходит, если функция возвращает `true` хотя бы для одной команды. В `*process.Command` хранятся `Program`, `Args`, `Script` для команды оболочки, `Dir`, `Timeout`, `IdleTimeout`, `Env` с заданными вами переменными окружения и `Input`. Метод `String` возвращает командную строку.

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.String() == "bash import.sh" && cmd.Timeout == 5*time.Minute
})
```

В командной строке аргументы с пробелами заключаются в кавычки, например `convert 'my photo.png' thumbnail.png`. Чтобы проверить аргументы ровно в том виде, в каком их передал ваш код, сравните `Program` и `Args`.

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.Program == "convert" &&
		slices.Equal(cmd.Args, []string{"my photo.png", "thumbnail.png"})
})
```

Для других проверок метод `Ran()` возвращает все команды в порядке их запуска.
