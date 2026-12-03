# Планирование задач

- [Введение](#introduction)
- [Настройка расписания](#defining-schedules)
    - [Запуск команд и программ по расписанию](#scheduling-commands-and-programs)
    - [Отправка job в queue по расписанию](#scheduling-queued-jobs)
- [Запуск планировщика](#running-the-scheduler)
    - [Локальный запуск планировщика](#running-the-scheduler-locally)
    - [Список задач](#listing-tasks)
- [Периодичность и ограничения](#frequencies-and-constraints)
    - [Дополнительные ограничения](#additional-constraints)
    - [Часовые пояса](#timezones)
- [Запрет одновременных запусков](#preventing-overlap)
- [Запуск на одном сервере](#running-on-one-runner)
    - [Имена задач](#naming-tasks)
- [Порядок выполнения задач](#running-tasks-in-order)
- [Задачи с интервалом меньше минуты](#sub-minute-tasks)
    - [Прерывание задач с интервалом меньше минуты](#interrupting-sub-minute-tasks)
- [Вывод задач](#task-output)
- [Hook для задач](#task-hooks)
- [События](#events)
- [Планирование задач в пакетах](#scheduling-from-packages)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Некоторые задачи приложение выполняет по расписанию, а не в ответ на запрос: например, раз в неделю отправляет дайджест или каждую ночь удаляет устаревшие записи. Возможно, раньше вы добавляли для каждой такой задачи отдельную запись в cron на сервере. Тогда расписание хранится на сервере, а не в системе контроля версий, и каждый раз, когда нужно посмотреть или изменить расписание, приходится подключаться к серверу.

Планировщик Laravel позволяет задать расписание в коде приложения, рядом с командами, которые он запускает. Расписание проходит ревью кода и попадает на сервер вместе с приложением. На сервере достаточно одной записи в cron, которая запускает планировщик каждую минуту.

<a name="defining-schedules"></a>
## Настройка расписания

В новых приложениях расписание задаётся в функции `Schedule` в файле `commands/schedule.go`. Файл `bootstrap/app.go` передаёт эту функцию приложению как `Options.Schedule`. В примере ниже расписание каждый день в полночь вызывает функцию, которая очищает таблицу:

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", func(ctx context.Context) error {
		_, err := db.Table("recent_users").Delete(ctx)

		return err
	}).Daily()
}
```

В `Call` передаются имя задачи и функция, которую нужно выполнить. По имени задачу можно узнать в `schedule:list`, в log и в блокировках планировщика. Если функция возвращает ошибку или вызывает панику, задача завершается ошибкой.

При каждом запуске задачи её функция получает собственный `ctx`, в котором доступно приложение. Используйте этот `ctx` для доступа к базе данных и queue, а к [сервисам приложения](services.md) обращайтесь через `services.From(ctx)`. Например, эта задача каждый час синхронизирует с платёжным провайдером счета, по которым подошёл срок оплаты:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("sync-invoices", func(ctx context.Context) error {
		return services.From(ctx).Billing.SyncDueInvoices(ctx)
	}).Hourly()
}
```

Здесь `Billing` — ваш клиент биллинга, который `services.New` создаёт в `services/services.go`.

Функция `Schedule` тоже получает контекст, поэтому расписание может зависеть от настроек. Например, можно синхронизировать счета только при включённом биллинге и в указанное в его настройках время:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	billing := services.From(ctx).Billing

	if billing.SyncEnabled {
		s.Call("sync-invoices", billing.SyncDueInvoices).DailyAt(billing.SyncAt)
	}
}
```

Настройки самого Laravel тоже доступны через `config.From(ctx)`.

<a name="scheduling-commands-and-programs"></a>
### Запуск команд и программ по расписанию

Помимо функций, по расписанию можно запускать собственные [консольные команды](console.md#writing-commands) и другие программы. Метод `Command` запускает вашу команду в новом процессе приложения. Запишите командную строку в том виде, в каком ввели бы её после `laravel`. Планировщик разбивает строку на слова по правилам оболочки, но саму оболочку не запускает, поэтому `$HOME` и `*` передаются команде без изменений:

```go
s.Command("emails:send Taylor --force").DailyAt("08:00")
```

Если аргумент формируется в коде, например берётся из конфигурации, передайте его отдельно, после командной строки. Планировщик добавит каждый такой аргумент как есть, поэтому пробелы, кавычки и `$` экранировать не нужно. Чтобы запустить другую программу, передайте в `Exec` её имя, а затем аргументы:

```go
s.Command("backup:run --disk", config.From(ctx).Filesystems.Default).Daily()
s.Exec("node", "scripts/report.js").Hourly()
```

Если в командной строке нужны конвейеры или перенаправления оболочки, используйте `Shell`:

```go
s.Shell("node scripts/report.js | gzip > storage/report.gz").Daily()
```

Передавайте в `Shell` только командные строки, которые написали сами. Пользовательский ввод туда передавать нельзя. Каждый процесс запускается в базовом каталоге приложения, поэтому относительные пути отсчитываются от него.

<a name="scheduling-queued-jobs"></a>
### Отправка job в queue по расписанию

Функция, которую запускают по расписанию, выполняется внутри процесса `schedule:run`, поэтому при deploy или сбое её выполнение может прерваться. Если работа занимает больше нескольких секунд, запланируйте [отправку job в queue](queues.md) с помощью `Job`. Когда наступит время запуска, планировщик отправит job в queue, а worker выполнит его:

```go
s.Job(jobs.SendWeeklyDigest{}).WeeklyOn(time.Monday, "08:00")
```

Используйте `OnQueue` и `OnConnection`, чтобы переопределить queue или соединение с queue, которые используются для этого job по умолчанию:

```go
s.Job(jobs.SendWeeklyDigest{}).
	OnConnection("redis").
	OnQueue("emails").
	WeeklyOn(time.Monday, "08:00")
```

Укажите тип job в `jobs.All`, как и для любого другого job, который вы отправляете.

<a name="running-the-scheduler"></a>
## Запуск планировщика

Команда `schedule:run` запускает все задачи, время запуска которых приходится на текущую минуту. Добавьте на сервере одну запись в cron, которая каждую минуту вызывает эту команду через собранный исполняемый файл:

```cron
* * * * * cd /path/to/your-app && ./app schedule:run >> /dev/null 2>&1
```

Задачи, для которых наступило время запуска, выполняются параллельно, и `schedule:run` ждёт завершения всех задач перед выходом. Если одна из них завершается ошибкой, планировщик записывает ошибку в log, выполняет остальные задачи и выходит с кодом 1. Планировщик не запускает задачи за пропущенные минуты, например за время простоя сервера.

> [!NOTE]
> На [Laravel Cloud](https://laravel.com/cloud) планировщик для вашего приложения запускает сама платформа, поэтому запись в cron не нужна.

<a name="running-the-scheduler-locally"></a>
### Локальный запуск планировщика

На локальной машине запись в cron обычно не нужна. Запустите `schedule:work`: эта команда в начале каждой минуты запускает задачи, для которых наступило время, и показывает их вывод, пока вы её не остановите:

```shell
laravel schedule:work
```

<a name="listing-tasks"></a>
### Список задач

Чтобы посмотреть все задачи, их расписание и время следующего запуска в UTC, выполните `schedule:list`. Добавьте `-v`, чтобы увидеть полную командную строку каждой задачи, или `--json`, чтобы получить вывод в формате, который могут прочитать другие инструменты:

```shell
laravel schedule:list
```

<a name="frequencies-and-constraints"></a>
## Периодичность и ограничения

Планировщик вычисляет время запуска по выражениям cron, дням недели и временным интервалам в UTC. Если не задать другую периодичность, задача будет запускаться каждую минуту. Можно использовать любой из следующих методов:

| Метод | Расписание |
| --- | --- |
| `Cron("*/5 8-17 * * MON-FRI")` | Произвольное выражение cron из пяти полей |
| `EverySecond()`, `EveryFiveSeconds()`, `EveryThirtySeconds()` и другие | Несколько раз за минуту, как описано в разделе [«Задачи с интервалом меньше минуты»](#sub-minute-tasks) |
| `EveryMinute()` | Каждую минуту |
| `EveryTwoMinutes()`, `EveryFiveMinutes()`, `EveryFifteenMinutes()` и другие | Каждые несколько минут |
| `Hourly()`, `HourlyAt(17)` | Каждый час, в начале часа или на указанной минуте |
| `EveryTwoHours()`, `EverySixHours()` и другие | Каждые несколько часов, считая от полуночи |
| `Daily()`, `DailyAt("13:00")` | Каждый день в полночь или в указанное время |
| `TwiceDaily(1, 13)`, `TwiceDailyAt(1, 13, 15)` | Дважды в день в указанные часы, в начале часа или на заданной минуте |
| `Weekly()`, `WeeklyOn(time.Monday, "08:00")` | В полночь в воскресенье или в заданный день недели в заданное время |
| `Monthly()`, `MonthlyOn(4, "15:00")` | В полночь первого числа месяца или в заданный день в заданное время |
| `DaysOfMonth(1, 10, 20)` | В указанные дни месяца в полночь |
| `TwiceMonthly(1, 16, "13:00")` | В два указанных дня месяца в заданное время |
| `LastDayOfMonth("15:00")` | В последний день месяца в указанное время |
| `Quarterly()`, `QuarterlyOn(4, "14:00")` | В полночь первого числа января, апреля, июля и октября или в заданный день каждого из этих месяцев в заданное время |
| `Yearly()`, `YearlyOn(time.June, 1, "17:00")` | В полночь 1 января или в заданный месяц, день и время |

Ограничить расписание отдельными днями недели можно с помощью методов `Weekdays`, `Weekends` или методов от `Mondays` до `Sundays`. Метод `Days(time.Sunday, time.Wednesday)` выбирает перечисленные дни, а `At("13:00")` задаёт время суток. Эта задача запускается каждый понедельник в 13:00:

```go
s.Command("reports:generate").Weekly().Mondays().At("13:00")
```

<a name="additional-constraints"></a>
### Дополнительные ограничения

Иногда задачу нужно запускать только в определённое время. Например, письма нужно отправлять в рабочие часы. Метод `Between` разрешает запуск только внутри заданного интервала, а `UnlessBetween` пропускает задачу внутри него. Оба метода включают границы интервала. Интервал может переходить через полночь, например с `23:00` до `04:00`:

```go
s.Command("emails:send").Hourly().Between("08:00", "17:00")
```

Метод `Environments` запускает задачу только в указанных [окружениях](configuration.md#determining-the-current-environment). Текущее окружение задаёт `APP_ENV`:

```go
s.Command("emails:send").Daily().Environments("staging", "production")
```

Метод `When` запускает задачу, только если переданная вами функция возвращает `true`, а `Skip` пропускает задачу, если его функция возвращает `true`. Если добавить несколько функций через `When`, задача запустится, только если каждая из них вернёт `true`. Если функция возвращает ошибку, задача завершается ошибкой. Например, эта задача пропускает день Рождества:

```go
s.Command("emails:send").Daily().Skip(func(ctx context.Context) (bool, error) {
	_, month, day := date.Now(ctx).UTC().Date()

	return month == time.December && day == 25, nil
})
```

<a name="timezones"></a>
### Часовые пояса

Планировщик вычисляет любое время в UTC. Если задача должна выполняться по местному времени с учётом переходов на летнее и зимнее время, например отправлять отчёт круглый год в 8:00 по времени Чикаго, запланируйте оба возможных часа в UTC и проверяйте местный час в условии `When`:

```go
chicago, _ := time.LoadLocation("America/Chicago")

s.Command("reports:send").TwiceDaily(13, 14).When(func(ctx context.Context) (bool, error) {
	return date.Now(ctx).In(chicago).Hour() == 8, nil
})
```

<a name="preventing-overlap"></a>
## Запрет одновременных запусков

По умолчанию задача запускается, даже если её предыдущее выполнение ещё не закончилось. Чтобы пропустить запуск, пока задача ещё выполняется, используйте `WithoutOverlapping`:

```go
s.Command("emails:send").EveryMinute().WithoutOverlapping()
```

Метод `WithoutOverlapping` удерживает блокировку в [cache](cache.md), пока выполняется задача. Каждый запуск `schedule:run` создаёт отдельный процесс, поэтому для блокировки нужно хранилище, доступное всем процессам, например [хранилище `database`](cache.md#the-database-store) с таблицей блокировок. Хранилище `memory` держит блокировку в одном процессе, поэтому следующий запуск `schedule:run` через минуту её не увидит. Если вы используете блокировку с хранилищем `memory`, команда `schedule:list` выдаст предупреждение.

Если хранилище cache по умолчанию доступно не всем процессам, с помощью `UseCache` можно выбрать другое хранилище для блокировок планировщика. Передайте в этот метод хранилище, полученное через [`cache.Named`](cache.md#using-several-stores), и в нём будут храниться блокировки всех задач:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.UseCache(cache.Named(ctx, "database"))

	s.Command("emails:send").EveryMinute().WithoutOverlapping()
}
```

Срок действия блокировки составляет 24 часа на случай, если после сбоя она останется в хранилище. Чтобы задать меньший срок, используйте `WithoutOverlappingFor`. Укажите срок, который превышает максимальную длительность выполнения задачи:

```go
s.Call("prune-recent-users", pruneRecentUsers).EveryMinute().WithoutOverlappingFor(10 * time.Minute)
```

Если после сбоя осталась блокировка задачи, команда `schedule:clear-cache` снимает блокировки от одновременного запуска у всех задач. Выполняйте её только для восстановления после сбоя: она снимает блокировки и у задач, которые ещё выполняются:

```shell
laravel schedule:clear-cache
```

<a name="running-on-one-runner"></a>
## Запуск на одном сервере

Когда команда `schedule:run` работает на нескольких серверах, каждый сервер выполняет все задачи. Например, если планировщик работает на трёх серверах, пятничный вечерний отчёт будет сформирован трижды. Метод `OnOneRunner` разрешает запуск задачи только на одном сервере в каждую минуту:

```go
s.Command("reports:generate").Fridays().At("17:00").OnOneRunner()
```

Сервер, который первым доходит до задачи, получает в cache блокировку для этой минуты. Остальные серверы пропускают задачу. Все серверы должны использовать общее хранилище cache. Настройте его по разделу [«Запрет одновременных запусков»](#preventing-overlap).

Метод `OnOneRunner` не мешает запустить задачу на следующей минуте, пока она ещё выполняется. Если задача может занять больше минуты, используйте его вместе с `WithoutOverlapping`.

<a name="naming-tasks"></a>
### Имена задач

Серверы различают задачи по имени, расписанию и команде, которую они выполняют. Задача для job получает имя его типа. Если вы несколько раз добавляете в расписание job одного типа с разными значениями, задайте каждой задаче своё имя методом `Name`. Иначе серверы не смогут различить задачи и выполнится только одна из них:

```go
s.Job(jobs.SendDigest{Plan: "pro"}).Name("pro-digest").Daily().OnOneRunner()
s.Job(jobs.SendDigest{Plan: "free"}).Name("free-digest").Daily().OnOneRunner()
```

<a name="running-tasks-in-order"></a>
## Порядок выполнения задач

Планировщик запускает задачи, для которых наступило время, в порядке их объявления. Они выполняются параллельно, поэтому могут завершиться в любом порядке. Иногда следующей задаче нужен результат предыдущей. Например, выписки можно отправлять только после сверки счетов. Пометьте предыдущую задачу методом `Blocking`, и все задачи, объявленные после неё, дождутся её завершения:

```go
s.Command("reports:generate").Hourly()
s.Command("accounts:reconcile").Hourly().Blocking()
s.Command("statements:send").Hourly()
```

Здесь `statements:send` ждёт завершения `accounts:reconcile`, а `accounts:reconcile` не ждёт `reports:generate`, которая запустилась раньше. Если несколько шагов всегда должны выполняться вместе, объедините их в одной функции или команде.

<a name="sub-minute-tasks"></a>
## Задачи с интервалом меньше минуты

Cron запускает `schedule:run` не чаще раза в минуту, но задачу по расписанию можно запускать хоть каждую секунду:

```go
s.Command("orders:sync").EveryTenSeconds()
```

Когда наступает время запуска задачи с интервалом меньше минуты, `schedule:run` продолжает работать и повторяет задачу до конца этой минуты. Остальные методы расписания по-прежнему определяют, в какие минуты задача может выполняться. Например, `EveryTenSeconds().Weekdays()` запускает задачу повторно только по будням. Если наступило время очередного запуска, а предыдущий ещё не завершился, планировщик пропускает этот запуск. Чтобы такие задачи выполнялись быстро, [запланируйте отправку job в queue](#scheduling-queued-jobs) для более долгой работы, а если планировщик работает на нескольких серверах, используйте [`OnOneRunner`](#running-on-one-runner).

Если работа должна повторяться внутри каждого серверного процесса, например нужно периодически выгружать накопленные в памяти значения счётчиков, используйте [тик](tasks.md#ticks). Тики выполняются внутри `serve` и не требуют записи в cron.

<a name="interrupting-sub-minute-tasks"></a>
### Прерывание задач с интервалом меньше минуты

Если подошло время запуска задачи с интервалом меньше минуты, `schedule:run` продолжает работать до конца этой минуты. Поэтому процесс, запущенный до deploy, до конца минуты повторно выполняет задачи на предыдущей сборке. Чтобы остановить его раньше, добавьте команду `schedule:interrupt` в скрипт для deploy после шага установки нового исполняемого файла:

```shell
./app schedule:interrupt
```

Каждый работающий процесс `schedule:run` на каждом сервере получит сигнал в течение секунды. Он больше не будет запускать повторы, дождётся завершения уже запущенных задач и выйдет. При запуске `schedule:run` на следующей минуте будет использован новый исполняемый файл. Сигнал передаётся через то же хранилище cache, что и [блокировки от одновременного запуска](#preventing-overlap). Хранилище должно быть общим для всех процессов. Подойдут `database` или `redis`, а `memory` для этого не годится.

<a name="task-output"></a>
## Вывод задач

Планировщик отбрасывает вывод команды, программы или команды оболочки. Чтобы сохранить вывод, используйте `SendOutputTo`: этот метод заменяет содержимое файла выводом. Метод `AppendOutputTo` дописывает вывод в конец файла. Относительный путь отсчитывается от базового каталога приложения, а каталог, в котором будет лежать файл, должен уже существовать:

```go
s.Command("emails:send").Daily().SendOutputTo("storage/logs/emails.log")

s.Command("emails:send").Daily().AppendOutputTo("storage/logs/emails.log")
```

У функций и job нет вывода, который планировщик мог бы сохранить. Вместо этого пишите из них записи в [log](logging.md).

<a name="task-hooks"></a>
## Hook для задач

Иногда нужно узнать, как выполнилась задача, например чтобы предупредить кого-то о сбое ночного импорта. Чтобы выполнить код до запуска задачи, используйте `Before`, а после её выполнения — `After`, `OnSuccess` и `OnFailure`. Задача считается завершившейся ошибкой, если она возвращает ошибку, вызывает панику или завершается с кодом выхода, отличным от 0. Если hook `Before` завершается ошибкой, задача не запускается. Остальные hook получают `schedule.Result` с полями задачи `Err`, `ExitCode`, `Duration` и путём к файлу с выводом в `Output`:

```go
s.Command("emails:send").Daily().
	Before(func(ctx context.Context) error {
		slog.InfoContext(ctx, "Sending the emails.")

		return nil
	}).
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		slog.InfoContext(ctx, "Sent the emails.", "duration", result.Duration)

		return nil
	}).
	OnFailure(func(ctx context.Context, result schedule.Result) error {
		slog.ErrorContext(ctx, "Couldn't send the emails.", "error", result.Err)

		return nil
	})
```

Если задача сохраняет вывод в файл с помощью `SendOutputTo` или `AppendOutputTo`, в `result.Output` хранится путь к файлу с учётом базового каталога приложения. По этому пути hook может прочитать файл. Например, следующий hook копирует файл с выводом отчёта в [файловое хранилище](filesystem.md) потоком, не загружая файл целиком в память:

```go
s.Command("reports:generate").Daily().
	SendOutputTo("storage/logs/report.log").
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		output, err := os.Open(result.Output)
		if err != nil {
			return err
		}
		defer output.Close()

		return storage.Use("s3").WriteStream(ctx, "logs/report.log", output)
	})
```

Чтобы вместо этого приложить файл с выводом к письму, передайте путь к файлу в [`mail.AttachFile`](mail.md#attachments).

Hook `After` выполняется при любом исходе задачи. Вызовите в нём `result.Succeeded()`, чтобы проверить, завершилась ли задача без ошибок. Как и функция, запущенная по расписанию, каждый hook получает `ctx`, в котором доступно приложение, и может обратиться к его сервисам через `services.From(ctx)`.

<a name="events"></a>
## События

Каждый hook относится к отдельной задаче. Чтобы обрабатывать ошибки всех задач в одном месте, например сообщать о них в чат команды, подпишитесь на [события](events.md), которые планировщик отправляет из пакета `schedule` при выполнении задач:

| Событие | Когда отправляется |
| --- | --- |
| `TaskStarting` | Задача запускается. |
| `TaskFinished` | Задача и её hook завершились. Событие отправляется при любом исходе задачи. |
| `TaskSkipped` | Задача должна была запуститься, но её пропустили из-за функции `When` или `Skip`, запуска на другом сервере или блокировки от одновременного запуска. |
| `TaskFailed` | При выполнении задачи, проверке, работе с блокировкой или выполнении hook произошла ошибка. |

Объявите [listener](events.md#defining-listeners) в пакете `listeners`, чтобы получать уведомления об ошибках любых задач:

```go
func ReportFailedTask(ctx context.Context, e schedule.TaskFailed) error {
	slog.ErrorContext(ctx, "A scheduled task failed.", "task", e.Result.Task.Name, "error", e.Result.Err)

	return nil
}
```

Чтобы зарегистрировать listener, добавьте `laravel.Listen(ReportFailedTask)` в `listeners.All`. Подробнее о listener см. в [руководстве по событиям](events.md#registering-listeners).

Пока выполняется задача, Laravel добавляет её имя в поле `task` каждой записи log, сделанной с `ctx` этой задачи. Поэтому найти записи задачи в log можно, даже если вы сами не указывали её имя:

```text
level=INFO msg="Sent the emails." duration=1.204s task=emails:send
```

Подробнее о полях, которые Laravel добавляет в записи log, см. в разделе о [командах, job и задачах по расписанию](logging.md#command-context) руководства по logging.

<a name="scheduling-from-packages"></a>
## Планирование задач в пакетах

Пакет может поставляться со своими задачами, например с задачей, которая каждое утро формирует отчёт. Пакет добавляет их в расписание из метода `Register` через `app.Schedule`. Laravel регистрирует эти задачи раньше, чем задачи из расписания самого приложения:

```go
func (Package) Register(app *laravel.Registrar) error {
	app.Commands(&GenerateReport{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Command("reports:generate").DailyAt("06:00")
	})

	return nil
}
```

Здесь `GenerateReport` — команда пакета. Подробнее о том, как писать пакеты, см. в [руководстве по пакетам](packages.md).

<a name="testing"></a>
## Тестирование

Планировщик только определяет, когда запускать задачи, поэтому в тестах его запускать не нужно. Каждая задача — это команда, job или функция. Их можно тестировать напрямую с помощью тестового клиента. В каждом случае пишите такой же тест, как если бы расписания не было.

Анонимную функцию, заданную прямо в `Schedule`, нельзя вызвать из теста. Поэтому объявите её отдельно и передайте в `Call` по имени. Например, ночную очистку из раздела [«Настройка расписания»](#defining-schedules) можно вынести в функцию `PruneRecentUsers` в файле `commands/schedule.go`:

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", PruneRecentUsers).Daily()
}

func PruneRecentUsers(ctx context.Context) error {
	_, err := db.Table("recent_users").Delete(ctx)

	return err
}
```

Затем тест вызывает функцию с контекстом тестового клиента. В этом контексте доступны тестовое приложение и его база данных:

```go
package feature_test

import (
	"testing"

	"go.laravel.com/db"

	"app/commands"
	"app/tests"
)

func TestPruningRecentUsersEmptiesTheTable(t *testing.T) {
	client := tests.New(t)

	err := db.Table("recent_users").Insert(client.Context(), db.Values{"name": "Taylor"})
	if err != nil {
		t.Fatal(err)
	}

	if err := commands.PruneRecentUsers(client.Context()); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseCount("recent_users", 0)
}
```

Чтобы протестировать команду, которая запускается по расписанию, передайте её командную строку в `client.Command`, как показано в разделе [о тестировании команд](console.md#testing-commands) руководства по консольным командам. Чтобы протестировать job, который запускается по расписанию, выполните одну попытку через `client.Attempt`, как показано в разделе [о тестировании job](queues.md#testing-a-job) руководства по queue:

```go
client.Command("emails:send Taylor --force").AssertSuccessful()
client.Attempt(jobs.SendWeeklyDigest{}).AssertSucceeded()
```

Если работа задачи зависит от даты, например отчёт должен охватывать предыдущий месяц, [переведите время](testing.md#time-travel) на нужную дату перед вызовом функции, команды или job. Чтобы проверить, когда выполняется каждая задача, вызовите [`schedule:list`](#listing-tasks). Эта команда показывает время следующего запуска каждой задачи.
