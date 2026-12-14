# Конкурентность и задачи

- [Введение](#introduction)
- [Параллельное выполнение задач](#running-work-concurrently)
    - [Получение первого результата](#taking-the-first-result)
    - [Ограничение числа одновременных вызовов](#limiting-how-many-run-at-once)
- [Ограничения по времени и паузы](#time-limits-and-pauses)
- [Фоновая работа](#background-work)
- [Запуск задачи](#starting-a-task)
- [Задачи в транзакции](#tasks-in-a-transaction)
- [Тики](#ticks)
    - [Выбор процессов для запуска тиков](#choosing-where-ticks-run)
    - [Тестирование тиков](#testing-ticks)

<a name="introduction"></a>
## Введение

Для обработки запроса часто нужно получить несколько независимых значений. Например, для дашборда нужно узнать число пользователей и число заказов. Если загружать их параллельно, ответ задерживается лишь на время самого медленного запроса, а не на сумму времени всех запросов. Некоторые действия вообще не требуют задерживать ответ, например уведомление об отправке заказа через webhook.

С пакетом `task` можно выполнять задачи параллельно, ограничивать время их выполнения и запускать задачи в горутине, чтобы забрать результат позже. Пользуйтесь этим пакетом вместо прямого запуска горутины через оператор `go`. Каждая переданная функция получает контекст с приложением, вошедшим пользователем и trace вызывающего кода. Запросы к базе данных, cache, HTTP-клиент и logging работают в ней так же, как в обработчике. Если функция вызывает панику, пакет возвращает её как ошибку, а обработчик отвечает с кодом `500`. Паника в горутине, которую вы запустили самостоятельно, завершает весь процесс.

<a name="running-work-concurrently"></a>
## Параллельное выполнение задач

Чтобы запустить несколько функций одновременно и дождаться их всех, передайте их в `task.Run`. Каждая функция записывает свой результат. `Run` возвращает управление, когда завершатся все функции, и обработчик может прочитать результаты. Например, этот обработчик для дашборда считает пользователей и заказы параллельно:

```go
package dashboard

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	var users, orders int

	err := task.Run(r,
		func(ctx context.Context) (err error) {
			users, err = db.Table("users").Count(ctx)
			return err
		},
		func(ctx context.Context) (err error) {
			orders, err = db.Table("orders").Count(ctx)
			return err
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]int{"users": users, "orders": orders})
}
```

Передавайте в операции внутри каждой функции её `ctx` вместо `r`. Если одна из функций завершится ошибкой, `Run` вернёт эту ошибку и отменит контексты остальных функций с указанием этой ошибки как причины. Запросы к базе данных и HTTP-запросы, которые ещё выполняются, прервутся, поскольку их результаты уже не нужны.

Если у вас две функции и каждая возвращает значение, `task.Both` выполнит их параллельно и вернёт оба значения. Объявлять переменные вне функций не нужно:

```go
users, orders, err := task.Both(r,
	func(ctx context.Context) (int, error) { return db.Table("users").Count(ctx) },
	func(ctx context.Context) (int, error) { return db.Table("orders").Count(ctx) },
)
```

Если набор задач определяется во время выполнения (например, в цикле или в зависимости от условий), создайте группу через `task.NewGroup`, запустите каждую функцию через `g.Go` и дождитесь всех через `g.Wait`:

```go
g := task.NewGroup(r)
g.Go(func(ctx context.Context) error { return syncContacts(ctx) })
if includeBilling {
	g.Go(func(ctx context.Context) error { return syncInvoices(ctx) })
}
if err := g.Wait(); err != nil {
	return web.Fail(err)
}
```

<a name="taking-the-first-result"></a>
### Получение первого результата

Иногда два сервиса могут ответить на один и тот же вопрос, и вам достаточно первого ответа. Чтобы запустить несколько функций параллельно и продолжить работу, как только одна из них завершится, передайте их в `task.First`. Он возвращает результат первой завершившейся функции. Например, этот обработчик запрашивает курсы валют у двух поставщиков данных и отдаёт ответ того, кто откликнется первым:

```go
package rates

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Latest(r *web.Request) *web.Response {
	res, err := task.First(r,
		func(ctx context.Context) (*httpclient.Response, error) {
			return httpclient.Get(ctx, "https://rates.example.com/latest")
		},
		func(ctx context.Context) (*httpclient.Response, error) {
			return httpclient.Get(ctx, "https://backup-rates.example.com/latest")
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

Результат определяет первая завершившаяся функция, даже если она вернула ошибку. Как только одна функция завершится, `First` отменит контексты остальных и вернёт управление, не дожидаясь их. Их запросы отменяются, а результаты отбрасываются. Запросы к базе данных и HTTP-запросы прекращаются, когда завершается их контекст. В своей функции тоже проверяйте `ctx`, чтобы она не продолжала работу, если другая функция уже вернула результат.

<a name="limiting-how-many-run-at-once"></a>
### Ограничение числа одновременных вызовов

Иногда нужно получить данные по списку, например профили всех организаций, в которых состоит пользователь. При этом API может ограничивать число одновременных запросов. `task.Map` вызывает функцию для каждого элемента. Число одновременных вызовов не превышает заданного лимита, а результаты возвращаются в порядке элементов исходного списка. Например, этот обработчик загружает профили организаций, выполняя до пяти запросов одновременно:

```go
package organizations

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {
	orgs := []string{"laravel", "golang", "kubernetes"}

	responses, err := task.Map(
		r,
		orgs,
		5,
		func(ctx context.Context, org string) (*httpclient.Response, error) {
			return httpclient.URLParameters("org", org).Get(ctx, "https://api.github.com/orgs/{org}")
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	profiles := make([]map[string]any, len(responses))
	for i, res := range responses {
		profile, err := res.JSON[map[string]any]()
		if err != nil {
			return web.Fail(err)
		}
		profiles[i] = profile
	}

	return web.JSON(profiles)
}
```

`responses[0]` содержит ответ для `laravel` независимо от того, какой запрос завершился первым. Если один вызов завершится ошибкой, `Map` вернёт эту ошибку, не запустит новые вызовы и отменит контекст ещё выполняющихся вызовов, как это делает `task.Run`.

Если результаты отдельных вызовов не нужны, используйте `task.Each`. Например, можно разослать приветственный [mailable](mail.md) по списку адресов электронной почты, отправляя до пяти писем одновременно:

```go
err := task.Each(r, emails, 5, func(ctx context.Context, email string) error {
	return mail.To(mail.Addr(email)).Send(ctx, welcome)
})
```

<a name="time-limits-and-pauses"></a>
## Ограничения по времени и паузы

Исходящий запрос ждёт, пока удалённый сервис не ответит. Если сервис зависнет, обработчик может надолго задержаться в ожидании ответа. Чтобы задать крайний срок, передайте лимит времени и функцию в `task.Timeout`. Когда лимит истекает, контекст функции завершается. `Timeout` возвращает результат функции или ошибку `*task.TimeoutError`, если лимит истёк раньше:

```go
package rates

import (
	"context"
	"time"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Latest(r *web.Request) *web.Response {
	res, err := task.Timeout(r, 3*time.Second, func(ctx context.Context) (*httpclient.Response, error) {
		return httpclient.Get(ctx, "https://rates.example.com/latest")
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

`Timeout` возвращает управление, как только истечёт лимит, даже если функция игнорирует свой контекст. При ошибке `*task.TimeoutError` обработчик отвечает с кодом `504 Gateway Timeout`. Если предусмотрен запасной вариант, проверьте через `errors.AsType`, что произошёл тайм-аут, и воспользуйтесь этим вариантом. Например, можно взять последние курсы, сохранённые в [cache](cache.md):

```go
func Latest(r *web.Request) *web.Response {
	res, err := task.Timeout(r, 3*time.Second, func(ctx context.Context) (*httpclient.Response, error) {
		return httpclient.Get(ctx, "https://rates.example.com/latest")
	})
	if _, ok := errors.AsType[*task.TimeoutError](err); ok {
		rates, _, err := cache.Get[string](r, "rates")
		if err != nil {
			return web.Fail(err)
		}

		return web.Text(rates)
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

Чтобы сделать паузу (например, между вызовами API с ограничением частоты), используйте `task.Sleep`. В отличие от `time.Sleep`, он возвращает ошибку, не дожидаясь конца паузы, если его контекст завершается. Так бывает, когда посетитель уходит со страницы или сервер останавливается. Так работа, которая больше никому не нужна, не продолжается до конца долгой паузы:

```go
if err := task.Sleep(ctx, 500*time.Millisecond); err != nil {
	return err
}
```

<a name="background-work"></a>
## Фоновая работа

Если пользователю не нужно ждать завершения работы, запустите её через `r.Background`. Она сразу начнётся в отдельной горутине, а обработчик тем временем вернёт ответ. Например, этот обработчик отмечает заказ как отправленный и в фоне уведомляет об этом через webhook:

```go
package orders

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Ship(r *web.Request) *web.Response {
	id, err := r.PathInt("order")
	if err != nil {
		return web.Fail(err)
	}

	// Mark the order as shipped...

	r.Background(func(ctx context.Context) error {
		_, err := httpclient.JSON(map[string]int64{"order_id": id}).
			EnsureSuccessful().
			Post(ctx, "https://example.com/webhooks/shipped")

		return err
	})

	return web.Back()
}
```

В контексте фоновой работы есть приложение, но этот контекст не связан с отменой запроса или его транзакцией. Поэтому работа продолжается после отправки ответа. Прочитайте из запроса всё, что понадобится для фоновой работы, до её запуска (как ID заказа в примере выше). Когда обработчик вернёт управление, тело запроса и загруженные файлы станут недоступны. Laravel [сообщает](errors.md#reporting-errors) об ошибке или панике в фоновой работе так же, как об ошибке или панике в обработчике. При вызове внутри транзакции фоновая работа начнётся после commit этой транзакции. Уведомление через webhook не уйдёт, если транзакция с заказом откатится.

При штатном завершении сервер ждёт, пока закончится уже начатая фоновая работа, но не дольше `SERVER_SHUTDOWN_TIMEOUT`. Команды и job запускают фоновую работу, передавая свой `ctx` в `laravel.Background`. Перед завершением процесса команда дожидается окончания своей фоновой работы. Подробнее см. раздел о [фоновой работе](console.md#background-work) в руководстве по консольным командам.

> [!WARNING]
> Фоновая работа не заменяет [queue](queues.md). Если фоновая работа завершится ошибкой, повторной попытки не будет. При аварийном завершении процесса незаконченная работа потеряется. Если работу обязательно нужно выполнить, например списать деньги с карты или отправить чек, отправьте job в queue.

<a name="starting-a-task"></a>
## Запуск задачи

Иногда нужно запустить задачу, заняться чем-то ещё и получить её результат позже в том же обработчике. `task.Go` запускает функцию в отдельной горутине и сразу возвращает `*task.Task`. Метод `Wait` у задачи ждёт завершения функции и возвращает её результат. Значение метода вроде `db.Table("orders").Count` уже представляет собой функцию, которая принимает контекст, поэтому его можно передать напрямую:

```go
package dashboard

import (
	"go.laravel.com/db"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	orders := task.Go(r, db.Table("orders").Count)

	users, err := db.Table("users").Count(r)
	if err != nil {
		return web.Fail(err)
	}

	orderCount, err := orders.Wait()
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]int{"users": users, "orders": orderCount})
}
```

`Wait` возвращает ошибку функции, а панику в ней возвращает как ошибку. Laravel сам не сообщает об ошибке задачи, поэтому верните её из обработчика или [сообщите о ней](errors.md#reporting-errors) самостоятельно.

Контекст функции завершается вместе с запросом. Функция выполняется, даже если вы ни разу не вызовете `Wait`, но сервер при остановке её не ждёт. Если сервер должен дождаться окончания работы при штатном завершении, используйте [фоновую работу](#background-work).

<a name="tasks-in-a-transaction"></a>
## Задачи в транзакции

Внутри транзакции (внутри `db.Transaction` или в тесте с [`RefreshDatabase`](testing.md#refreshing-the-database)) функции, переданные в пакет `task`, по-прежнему выполняются одновременно, а их запросы к базе данных выполняются в той же транзакции. В транзакции можно выполнять только один запрос к базе данных за раз. Функции по очереди используют её соединение для запросов к базе данных, а остальную работу, например HTTP-запросы, выполняют параллельно. Поэтому обработчик, который загружает данные через `task.Run`, работает в тестах так же, как в production. О запуске собственных горутин внутри транзакции см. раздел о [параллельной работе в транзакции](database.md#concurrent-work-in-a-transaction) в руководстве по работе с базой данных.

<a name="ticks"></a>
## Тики

Иногда каждый процесс приложения хранит состояние в памяти. Например, можно накапливать показания счётчиков просмотров в памяти и записывать их каждые несколько секунд вместо записи в базу данных при каждом запросе. Тик запускает функцию с заданным интервалом в каждом работающем процессе сервера и каждом [queue worker](queues.md#running-the-worker). Перечислите тики в `Options.Ticks` в файле `bootstrap/app.go`:

```go
func Options() laravel.Options {
	return laravel.Options{
		// ...
		Ticks: []laravel.Tick{
			{
				Name:          "flush-view-counts",
				Every:         10 * time.Second,
				When:          func(host laravel.Host) bool { return host.IsServer() },
				Run:           flushViewCounts,
				RunOnShutdown: true,
			},
		},
	}
}

func flushViewCounts(ctx context.Context) error {
	return services.From(ctx).ViewCounts.Flush(ctx)
}
```

Здесь `ViewCounts` обозначает ваш сервис, который хранит накопленные показания счётчиков в памяти. Функция `Run` тика получает контекст с приложением. В ней сервисы, конфигурация, запросы к базе данных и logging работают так же, как в обработчике. Laravel [сообщает](errors.md#reporting-errors) об ошибке или панике в тике так же, как в обработчике. Следующий тик выполняется как обычно. [Пакет](packages.md) добавляет тики через `app.Ticks` в своём методе `Register`.

Интервал отсчитывается с момента завершения предыдущего тика, поэтому тики никогда не накладываются друг на друга. Тик можно настроить с помощью следующих полей:

| Поле | Что делает |
| --- | --- |
| `Name` | Задаёт имя тика в записях log и в [тестах](#testing-ticks). У каждого тика должно быть своё имя. |
| `Immediately` | Запускает первый тик сразу после запуска процесса. Иначе он начнётся через один интервал. |
| `Jitter` | Случайным образом увеличивает или сокращает интервал на величину до указанного значения, чтобы в одновременно запущенных процессах тики не выполнялись синхронно. Значение должно быть меньше `Every`. |
| `RunOnShutdown` | Запускает тик в последний раз при остановке процесса, когда завершатся текущие запросы, job и фоновая работа. Так накопленные ими данные не потеряются. |
| `When` | Запускает тик только на тех [хостах](#choosing-where-ticks-run), для которых функция возвращает `true`. |

Тики выполняются в `serve`, в каждом [queue worker](queues.md#running-the-worker) (`queue:work`) и в [долгоживущих консольных командах](console.md#long-running-commands), которые реализуют метод `WithTicks() bool`. Остальные команды, планировщик и тесты сами тики не запускают.

> [!NOTE]
> Каждый подходящий процесс запускает все тики независимо от других. Если работу нужно выполнить один раз на все серверы или в определённое время суток, используйте [планировщик](scheduling.md).

<a name="choosing-where-ticks-run"></a>
### Выбор процессов для запуска тиков

Некоторые тики нужны только процессам одного типа. Например, если показания счётчиков просмотров в памяти увеличиваются только при HTTP-запросах, queue worker нечего записывать. Задайте для тика функцию `When`, которая проверяет текущий `laravel.Host` и возвращает `true`, если тик должен выполниться (Laravel вызывает `When` перед каждым тиком, поэтому функция может проверять и значения из конфигурации):

```go
Ticks: []laravel.Tick{
	{
		Name:  "flush-view-counts",
		Every: 10 * time.Second,
		When:  func(host laravel.Host) bool { return host.IsServer() },
		Run:   flushViewCounts,
	},
	{
		Name:  "flush-job-metrics",
		Every: 10 * time.Second,
		When:  func(host laravel.Host) bool { return host.IsWorker() },
		Run:   flushJobMetrics,
	},
	{
		Name:  "flush-priority-metrics",
		Every: 10 * time.Second,
		When: func(host laravel.Host) bool {
			return host.IsWorker() && slices.Contains(host.Queues, "high")
		},
		Run: flushPriorityMetrics,
	},
}
```

`host.IsServer()` соответствует HTTP-серверу, `host.IsWorker()` соответствует `queue:work` (с полями `host.Connection` и `host.Queues`), а `host.IsCommand()` соответствует [долгоживущей команде](console.md#long-running-commands), в которой включены тики (с полем `host.Command`).

Текущий хост также можно проверить в любом месте приложения (например, внутри job или сервиса) с помощью `laravel.CurrentHost(ctx)`. В разовых консольных командах и тестах этот вызов возвращает `false`:

```go
if host, ok := laravel.CurrentHost(ctx); ok && host.IsWorker() {
	// Running in a queue worker...
}
```

<a name="testing-ticks"></a>
### Тестирование тиков

В тестах тики не запускаются по таймеру. Чтобы запустить тик в тесте, передайте его имя методу `Tick` тестового клиента, затем проверьте результат работы тика. При использовании [`RefreshDatabase`](testing.md#refreshing-the-database) запросы тика к базе данных выполняются в транзакции клиента:

```go
func TestFlushingSavesViewCounts(t *testing.T) {
	client := tests.New(t)

	if err := client.Tick("flush-view-counts"); err != nil {
		t.Fatal(err)
	}

	// Assert on what the tick saved...
}
```
