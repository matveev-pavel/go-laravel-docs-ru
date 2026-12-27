# Workflows

- [Введение](#introduction)
    - [Как продвигается run](#how-a-run-advances)
- [Настройка](#setup)
    - [Таблицы для workflow](#the-workflow-tables)
    - [Выбор хранилища](#choosing-a-store)
- [Определение workflow](#defining-workflows)
- [Запуск run](#starting-runs)
    - [Однократный запуск](#starting-a-run-once)
    - [Атрибуты](#attributes)
    - [Удаление данных run](#deleting-a-runs-data)
- [Шаги](#steps)
    - [Повторы и тайм-ауты](#retries-and-timeouts)
    - [Окончательный сбой шага](#permanent-step-failures)
    - [Параллельные шаги](#parallel-steps)
- [Правила для `Handle`](#rules-for-handle)
    - [Изменение workflow с незавершёнными run](#changing-a-workflow-with-runs-in-flight)
- [Sleep](#sleeping)
- [Ожидание и возобновление](#waiting-and-resuming)
    - [Возобновление до начала ожидания](#early-resumes)
    - [Типизированные token](#typed-tokens)
    - [URL возобновления](#resume-urls)
    - [Inbox](#inboxes)
- [Просмотр и отмена run](#inspecting-and-cancelling-runs)
    - [Команды](#commands)
- [События](#events)
- [Реализация хранилища](#writing-a-store)
- [Тестирование](#testing)
    - [Fake для запусков](#faking-starts)
    - [Запуск workflow в тесте](#running-a-workflow-in-a-test)
    - [Тестирование ожидания и возобновления](#testing-waits-and-resumes)

<a name="introduction"></a>
## Введение

Некоторые процессы в приложении длятся днями, а не секундами. Например, при онбординге нового пользователя можно отправить приветственное письмо, подождать три дня и, если пользователь ещё не создал проект, прислать советы для начала работы. Если построить этот процесс только на [job в queue](queues.md), придётся связать отложенные job в цепочку, отслеживать ход работы по столбцам со статусами и искать пользователей, которые застряли на одном из этапов.

С помощью workflow весь процесс можно описать одним методом Go. Laravel выполняет каждый шаг один раз, сохраняет его результат и продолжает run после sleep, при получении webhook, а также после deploy и перезапуска worker:

```go
// workflows/onboard_user.go
package workflows

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type OnboardUser struct {
	UserID int64 `json:"user_id"`
}

func (o OnboardUser) Handle(run *workflow.Run) error {
	if err := run.Do("send welcome email", o.sendWelcomeEmail); err != nil {
		return err
	}
	if err := run.Sleep(3 * 24 * time.Hour); err != nil {
		return err
	}
	projects, err := run.Step("count projects", o.countProjects)
	if err != nil || projects > 0 {
		return err
	}

	return run.Do("send tips", o.sendTips)
}

func (o OnboardUser) sendWelcomeEmail(ctx context.Context) error {
	// Send the welcome email...
	return nil
}

func (o OnboardUser) countProjects(ctx context.Context) (int, error) {
	// Count the user's projects...
	return 0, nil
}

func (o OnboardUser) sendTips(ctx context.Context) error {
	// Send the tips...
	return nil
}
```

<a name="how-a-run-advances"></a>
### Как продвигается run

Ваши workflow используют те же queue worker и соединения, что и остальное приложение. Дополнительный deploy не нужен. Для каждого продвижения run в queue отправляется отдельный job. Worker запускает `Handle` заново. Для уже выполненных шагов он возвращает записанные результаты, затем выполняет первый ещё не выполненный шаг.

Когда run доходит до sleep, ожидания или backoff перед повтором шага, он приостанавливается. Операция не возвращает управление, worker завершает job, а Laravel ставит в queue следующий job на то время, когда run сможет продолжиться. Во время sleep worker свободен. Если run ждёт две недели, на само ожидание ресурсы не расходуются.

<a name="setup"></a>
## Настройка

Для workflow нужен [queue worker](queues.md#running-the-worker) с соединением, которое поддерживает отложенные job (`database`, `redis` или `sqs`).

Когда worker продвигает run, Laravel находит нужный workflow по имени. Поэтому зарегистрируйте в приложении значение каждого типа workflow. Создайте файл `workflows/workflows.go` со списком своих workflow:

```go
// workflows/workflows.go
package workflows

var All = []any{
	OnboardUser{},
	ApproveExpense{},
}
```

Затем передайте список приложению в `bootstrap/app.go`:

```go
return laravel.Options{
	// ...
	Jobs:      jobs.All,
	Workflows: workflows.All,
}
```

<a name="the-workflow-tables"></a>
### Таблицы для workflow

Хранилище `database` сохраняет run в пяти таблицах, используя соединение с базой данных по умолчанию. В новых приложениях этих таблиц нет. Прежде чем запускать workflow, создайте их с помощью `workflow.CreateTables` в [миграции](migrations.md):

```go
// database/migrations/2026_01_01_000000_create_workflow_tables.go
package migrations

import (
	"context"

	"go.laravel.com/workflow"
)

func createWorkflowTables(ctx context.Context) error {
	return workflow.CreateTables(ctx)
}
```

Функция `workflow.CreateTables` создаёт таблицы `workflow_runs`, `workflow_steps`, `workflow_waits`, `workflow_resumes` и `workflow_attributes` вместе с индексами. Добавьте миграцию в `migrations.All`, затем выполните `laravel migrate`. Если для этих таблиц нужно другое соединение с базой данных, укажите его имя в `DB_WORKFLOW_CONNECTION`.

<a name="choosing-a-store"></a>
### Выбор хранилища

По умолчанию Laravel сохраняет run в хранилище `database`, а в тестах переключается на `memory`, поэтому для тестирования workflow таблицы не нужны. Чтобы выбрать другое хранилище, задайте `WORKFLOW_STORE`. При завершении процесса хранилище `memory` теряет все run. Никогда не используйте его в production.

Зарегистрируйте [своё хранилище](#writing-a-store) под выбранным именем в опции `Register` файла `bootstrap/app.go`, затем выберите его через `WORKFLOW_STORE=dynamodb`:

```go
return laravel.Options{
	// ...
	Workflows: workflows.All,
	Register: func(app *laravel.Registrar) error {
		app.WorkflowStore("dynamodb", dynamo.NewStore(
			app.Env().String("DYNAMO_WORKFLOWS_TABLE", "workflows"),
		))

		return nil
	},
}
```

Поскольку хранилище выбирается через `WORKFLOW_STORE`, тесты продолжат использовать `memory`, которое выбирается для них автоматически. [Пакет](packages.md) регистрирует хранилище так же: вызывает `app.WorkflowStore` внутри своего метода `Register`.

<a name="defining-workflows"></a>
## Определение workflow

Как и [job](queues.md#creating-jobs), workflow представляет собой структуру, поля которой содержат входные данные. Работу выполняет метод `Handle`. Поместите каждый workflow в отдельный файл в каталоге `workflows` и зарегистрируйте значение его типа в `workflows.All`.

Метод `Handle` получает `*workflow.Run`. Методы этого типа — долговечные операции workflow: шаги, sleep и ожидания. Метод возвращает ошибку либо значение и ошибку. Возвращённое значение становится результатом run, его показывают [`workflow.Find`](#inspecting-and-cancelling-runs) и `workflow:show`. Если метод возвращает ошибку, run завершается с этой ошибкой.

При запуске run Laravel кодирует поля workflow в JSON и декодирует их при каждом продвижении. Ставьте полям теги `json` и храните в них простые данные, например ID. Внутри шага обращайтесь к сервисам приложения и базе данных через `ctx` этого шага, например через `services.From(ctx)`. Ниже приведён полный файл workflow, который списывает оплату за заказ, отправляет квитанцию по почте и возвращает её как результат run:

```go
// workflows/checkout.go
package workflows

import (
	"context"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/workflow"

	"app/mails"
	"app/models"
	"app/services"
)

type Receipt struct {
	ChargeID string `json:"charge_id"`
}

type Checkout struct {
	OrderID int64 `json:"order_id"`
}

func (c Checkout) Handle(run *workflow.Run) (Receipt, error) {
	receipt, err := run.Step("charge card", c.chargeCard)
	if err != nil {
		return Receipt{}, err
	}

	if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
		return Receipt{}, err
	}

	return receipt, nil
}

func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return Receipt{}, err
	}

	chargeID, err := services.From(ctx).Billing.Charge(ctx, order)
	if err != nil {
		return Receipt{}, err
	}

	return Receipt{ChargeID: chargeID}, nil
}

func (c Checkout) sendReceipt(receipt Receipt) func(context.Context) error {
	return func(ctx context.Context) error {
		order, err := model.Find[models.Order](ctx, c.OrderID)
		if err != nil {
			return err
		}

		return mail.To(mail.Addr(order.Email)).Send(ctx, mails.OrderReceipt{
			Order:    order,
			ChargeID: receipt.ChargeID,
		})
	}
}
```

Laravel формирует имя workflow из пути к пакету и имени типа (например, `app/workflows.Checkout`) и сохраняет его для каждого run. Если переименовать тип или перенести его в другой пакет, имя в существующих run перестанет соответствовать какому-либо типу. Если workflow может переехать, добавьте ему метод `WorkflowName`. Чтобы отправлять job этого workflow в отдельную queue, добавьте также метод `WorkflowOptions`:

```go
func (Checkout) WorkflowName() string {
	return "orders.checkout"
}

func (Checkout) WorkflowOptions() workflow.Options {
	return workflow.Options{Queue: "workflows"}
}
```

У workflow может быть метод `Failed`. Laravel вызывает его один раз после окончательного сбоя run. Например, в этом методе можно отметить заказ как неуспешный, чтобы это увидела служба поддержки:

```go
func (c Checkout) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("orders").
		WhereEq("id", c.OrderID).
		Update(ctx, db.Values{"status": "failed"})

	return updateErr
}
```

Если `Failed` возвращает ошибку, Laravel [сообщает](errors.md) о ней. Если нужно реагировать на сбой любого run, подпишитесь на событие [`workflow.RunFailed`](#events).

<a name="starting-runs"></a>
## Запуск run

Чтобы запустить run, передайте workflow в `workflow.Start`, как при отправке job. Метод `Start` сохраняет run, ставит в queue его первый job и возвращает ID этого run:

```go
package registration

import (
	"go.laravel.com/web"
	"go.laravel.com/workflow"

	"app/models"
	"app/workflows"
)

func Store(r *web.Request) *web.Response {
	user := models.CurrentUser(r)
	if _, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/dashboard")
}
```

Можно указать соединение или queue для job этого run, а также отложить его запуск. Соединение и queue, выбранные при запуске, действуют до завершения run:

```go
id, err := workflow.OnConnection("redis").
	OnQueue("workflows").
	Delay(time.Hour).
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

Чтобы запустить run в определённое время, например по окончании пробного периода команды, используйте `DelayUntil`:

```go
id, err := workflow.DelayUntil(team.TrialEndsAt).
	Start(r, workflows.ConvertTrial{TeamID: team.ID})
```

При запуске внутри `db.Transaction` run начнётся только после commit транзакции. При откате он вообще не запустится. Точно так же работает [отправка job](queues.md#jobs-and-database-transactions). Laravel также сохраняет [значения контекста](context.md#adding-to-the-context) запроса, например активного tenant, и восстанавливает их при каждом продвижении run.

<a name="starting-a-run-once"></a>
### Однократный запуск

Повторная отправка формы или повторная доставка webhook может запустить один и тот же workflow дважды. Чтобы второго run не возникло, передайте ключ в `workflow.StartOnce`. Если ключ уже занят незавершённым run, `StartOnce` ничего не сохраняет и возвращает этот run:

```go
func Submit(r *web.Request) *web.Response {
	expenseID, err := r.PathInt("expense")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	key := fmt.Sprintf("expenses.%d", expenseID)

	started, err := workflow.StartOnce(r, key, workflows.ApproveExpense{ExpenseID: expenseID})
	if err != nil {
		return web.Fail(err)
	}
	if started.Outcome == workflow.StartedExisting {
		slog.InfoContext(r, "The expense is already waiting for approval.", "run", started.ID)
	}

	return web.Redirect("/expenses")
}
```

Поле `started.Outcome` содержит `workflow.StartedNew` или `workflow.StartedExisting`, а `started.ID` содержит ID нового run или того, которому уже принадлежит ключ. Когда run завершается успешно, завершается ошибкой или отменяется, ключ освобождается. Поэтому повторная отправка расхода на согласование после отказа создаст новый run. Внутри `db.Transaction` метод `StartOnce` возвращает `workflow.StartedOnCommit` и проверяет ключ при commit транзакции.

<a name="attributes"></a>
### Атрибуты

Атрибуты — короткие метки, по которым можно узнать, например, к какому tenant относится run или на каком он этапе. Чтобы отобрать run по атрибутам, используйте `workflow:list --attribute`. Посмотреть их можно через `workflow:show` и в `RunInfo.Attributes`. Чтобы задать атрибуты при запуске run, используйте `workflow.Attribute`:

```go
id, err := workflow.Attribute("tenant", "acme").
	Attribute("plan", "pro").
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

Атрибуты можно менять и по мере продвижения run. Так люди, которые обслуживают приложение, смогут узнать текущий этап, не просматривая шаги. Если задать атрибут повторно, его значение заменится:

```go
if _, err := run.Step("charge card", c.chargeCard); err != nil {
	return err
}
run.SetAttribute("phase", "shipping")
```

Laravel сохраняет атрибуты в конце каждого продвижения, когда run уходит в sleep, переходит к ожиданию, завершается успешно или завершается ошибкой. Используйте короткие значения без конфиденциальных данных. Атрибуты хранятся столько же, сколько сам run.

<a name="deleting-a-runs-data"></a>
### Удаление данных run

Входные данные, результаты шагов и результат самого run хранятся, пока `workflow:prune` не удалит run. Если workflow работает с конфиденциальными данными, например с банковскими реквизитами, запустите run с опцией `PurgeWhenFinished`. Она удалит эти данные сразу после успешного завершения, сбоя или отмены:

```go
id, err := workflow.PurgeWhenFinished().
	Start(r, workflows.VerifyBankAccount{AccountID: account.ID})
```

У run сохраняются ID, статус, атрибуты, имена шагов и время их выполнения. Поэтому `workflow:list` и `workflow:show` по-прежнему показывают run, выводя `<data deleted>` вместо входных данных. Поле `RunInfo.Purged` содержит `true`, а `Output` пуст. Если результат понадобится позже, сохраните его внутри шага. Повторить run, завершившийся ошибкой, после удаления данных нельзя.

<a name="steps"></a>
## Шаги

Метод `run.Step` выполняет функцию один раз и сохраняет её результат под именем шага. При следующих продвижениях `Step` возвращает сохранённое значение, не вызывая функцию заново. Функция получает собственный `ctx` и возвращает значение и ошибку. Это может быть метод workflow или анонимная функция:

```go
receipt, err := run.Step("charge card", c.chargeCard)
if err != nil {
	return err
}

total, err := run.Step("total the order", func(ctx context.Context) (int64, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return 0, err
	}

	return order.Total, nil
})
```

При каждом продвижении, включая первое, значение кодируется в JSON и декодируется обратно. Поэтому возвращайте значение такого типа, для которого работают оба преобразования, например структуру с тегами `json`. Если шаг возвращает только ошибку, используйте `run.Do`:

```go
if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
	return err
}
```

По именам шагов Laravel находит сохранённые результаты при следующих продвижениях. Имена видны в `workflow:show` и позволяют подставить другой результат шага в тесте. В пределах одного run у каждого шага должно быть своё имя. Если вызываете шаг в цикле, добавляйте к имени индекс или ключ:

```go
for _, day := range []int{1, 3, 7} {
	if err := run.Sleep(time.Duration(day) * 24 * time.Hour); err != nil {
		return err
	}
	if err := run.Do(fmt.Sprintf("send reminder %d", day), o.sendReminder(day)); err != nil {
		return err
	}
}
```

<a name="retries-and-timeouts"></a>
### Повторы и тайм-ауты

По умолчанию Laravel делает до трёх попыток выполнить шаг, который завершается ошибкой. Перед второй попыткой он ждёт 10 секунд, перед третьей — минуту. Паника считается неудачной попыткой. Для шага можно изменить число попыток, backoff и максимальную длительность одной попытки:

```go
receipt, err := run.Step("charge card", c.chargeCard,
	workflow.Tries(5),
	workflow.Backoff(10*time.Second, time.Minute, 10*time.Minute),
	workflow.Timeout(30*time.Second),
)
```

На время каждого backoff run приостанавливается и не занимает worker. Когда список задержек в backoff заканчивается, Laravel повторяет последнюю. Если попытка длится дольше тайм-аута, Laravel завершает её с ошибкой. Её контекст `ctx` тоже завершается.

Некоторые сервисы подсказывают, когда повторить запрос. Например, API может вернуть ответ `429` с заголовком `Retry-After`. Чтобы использовать указанную задержку вместо backoff шага, верните ошибку через `workflow.RetryAfter` либо через `workflow.RetryAt`, указав время повтора. Попытка всё равно учитывается в общем числе попыток шага:

```go
func (s SyncContacts) syncContacts(ctx context.Context) error {
	res, err := httpclient.Post(ctx, "https://crm.example.com/contacts/sync")
	if err != nil {
		return err
	}
	if wait, ok := res.RetryAfter(ctx); ok {
		return workflow.RetryAfter(wait, errors.New("the CRM is busy"))
	}

	return res.EnsureSuccessful()
}
```

Метод `res.RetryAfter` сообщает, сколько ждать, только если ответ имеет код `429` или `503` и содержит заголовок `Retry-After`. При любом другом ответе с ошибкой `EnsureSuccessful` завершает попытку ошибкой, и шаг повторяется после своего backoff.

Если worker аварийно завершится после того, как шаг выполнил работу, но до того, как Laravel успел сохранить результат, шаг выполнится снова. Позаботьтесь, чтобы повтор был безопасным. Внутри шага функция `workflow.CurrentStep(ctx)` возвращает текущую попытку. Её поле `Key` объединяет ID run и имя шага и остаётся неизменным при повторных попытках. Его можно передать платёжному сервису как ключ идемпотентности, чтобы при повторе не списать деньги дважды:

```go
func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	res, err := httpclient.Header("Idempotency-Key", workflow.CurrentStep(ctx).Key).
		JSON(map[string]int64{"order_id": c.OrderID}).
		EnsureSuccessful().
		Post(ctx, "https://payments.example.com/charges")
	if err != nil {
		return Receipt{}, err
	}

	return res.JSON[Receipt]()
}
```

Поле `CurrentStep(ctx).Number` содержит номер попытки, начиная с 1. По нему можно изменить поведение шага на последней попытке.

<a name="permanent-step-failures"></a>
### Окончательный сбой шага

Некоторые ошибки не исчезнут при повторе, например если банк отклонил оплату по карте. Чтобы шаг сразу завершился ошибкой, верните её через `workflow.Fatal`:

```go
receipt, err := gateway.Charge(ctx, c.OrderID)
if errors.Is(err, gateway.ErrDeclined) {
	return Receipt{}, workflow.Fatal(err)
}
```

Если шаг исчерпал попытки или вернул ошибку `Fatal`, метод `Step` возвращает `*workflow.StepFailedError` с именем шага и его последней ошибкой. Если вернуть эту ошибку из `Handle`, run завершится с ней. При каждом следующем продвижении шаг возвращает ту же ошибку, поэтому проверяющий её код каждый раз выбирает одну и ту же ветку.

Так можно писать компенсирующие шаги на обычном Go. Например, workflow бронирования поездки может отменить бронь перелёта, если забронировать гостиницу не удалось:

```go
flight, err := run.Step("book flight", t.bookFlight)
if err != nil {
	return err
}
if _, err := run.Step("book hotel", t.bookHotel); err != nil {
	if cancelErr := run.Do("cancel flight", t.cancelFlight(flight)); cancelErr != nil {
		return cancelErr
	}

	return err
}
```

Шаг `"cancel flight"` ничем не отличается от других: Laravel повторяет его при ошибках и сохраняет его результат, как и для шагов `"book flight"` и `"book hotel"`.

<a name="parallel-steps"></a>
### Параллельные шаги

Метод `run.Go` выполняет шаг в отдельной горутине, поэтому на текущем worker могут выполняться несколько шагов одновременно. Метод возвращает задачу, а её метод `Wait` возвращает результат шага:

```go
projects := run.Go("count projects", o.countProjects)
teammates := run.Go("count teammates", o.countTeammates)

p, err := projects.Wait()
if err != nil {
	return err
}
t, err := teammates.Wait()
if err != nil {
	return err
}
```

Прежде чем переходить к следующей операции, дождитесь всех задач. Если шаг одной из задач нужно повторить после задержки, run приостановится, как только остальные задачи завершатся. Их результаты сохранятся до следующего продвижения.

Чтобы распределить работу между несколькими queue worker и дождаться её окончания, отправьте [batch из job](queues.md#job-batches) внутри шага. Затем начните ждать token, которому callback `Then` этого batch [передаст значение для возобновления](#waiting-and-resuming). Laravel выполняет callback как job в queue, поэтому добавьте тип callback в `jobs.All`:

```go
// jobs/import_finished.go
type ImportFinished struct {
	Token workflow.Token[bool] `json:"token"`
}

func (c ImportFinished) Then(ctx context.Context, batch *queue.Batch) error {
	_, err := workflow.Resume(ctx, c.Token, true)

	return err
}
```

```go
func (i ImportContacts) Handle(run *workflow.Run) error {
	token := workflow.Token[bool](fmt.Sprintf("imports.%d.done", i.ImportID))

	if err := run.Do("dispatch batch", func(ctx context.Context) error {
		chunks := make([]jobs.ImportCSV, len(i.Chunks))
		for n, rows := range i.Chunks {
			chunks[n] = jobs.ImportCSV{Rows: rows}
		}
		_, err := queue.NewBatch(chunks).
			Then(jobs.ImportFinished{Token: token}).
			Dispatch(ctx)

		return err
	}); err != nil {
		return err
	}
	if _, err := run.WaitFor(token); err != nil {
		return err
	}

	return run.Do("mark import complete", i.markComplete)
}
```

<a name="rules-for-handle"></a>
## Правила для `Handle`

При каждом продвижении `Handle` выполняется с начала. Дойдя до того же места, метод должен снова выбрать ту же ветку. Laravel проверяет соблюдение правил там, где это возможно. Если проверка находит нарушение, run завершается ошибкой с указанием правила:

- **Выполняйте весь ввод-вывод внутри шагов.** Запрос к базе данных или HTTP-вызов вне шага при следующем продвижении может вернуть другой результат.
- **Выбирайте ветку только по полям workflow и значениям, которые вернули шаги, sleep и ожидания.** Текущее время и случайные значения получайте внутри шагов. Методы `run.ID()` и `run.StartedAt()` возвращают одни и те же значения при каждом продвижении, поэтому их можно вызывать где угодно.
- **Давайте каждому шагу и каждому sleep своё имя и ждите каждый token только один раз.** Run завершится ошибкой, если повторно использовать имя шага или token ожидания либо читать значения одного token через два inbox.
- **Запускайте шаги в горутинах только через `run.Go` и дожидайтесь всех задач, прежде чем уйти в sleep или сгенерировать token.** Если ещё есть незавершённая задача, безымянный sleep или вызов `run.NewToken` завершит run ошибкой: порядковый номер этой операции может измениться при следующем продвижении.

Когда операция приостанавливает run, она не возвращает управление, и код после неё при этом продвижении не выполняется. Отложенные функции в `Handle` всё равно выполняются. Поэтому не поручайте им работу, которая должна произойти один раз, например отправку письма.

<a name="changing-a-workflow-with-runs-in-flight"></a>
### Изменение workflow с незавершёнными run

Workflow может оставаться в sleep или в ожидании несколько дней, поэтому к моменту deploy новой версии некоторые run часто ещё не завершились. Когда run пробуждается после sleep, worker выполняет новый `Handle` и сопоставляет каждый шаг с уже записанными шагами по имени. Добавлять и удалять шаги безопасно. С переименованием и изменением возвращаемого значения нужно быть осторожнее:

| Изменение | Что произойдёт с незавершёнными run |
| --- | --- |
| Добавить шаг | Run выполнит новый шаг, когда до него дойдёт. |
| Удалить шаг | Run проигнорирует сохранённый результат шага. |
| Переименовать шаг | Run выполнит шаг заново под новым именем, поэтому не переименовывайте шаги с побочными эффектами. |
| Изменить тип результата шага | Run завершится ошибкой с именем шага, если сохранённый JSON нельзя декодировать в новый тип. |
| Переписать процесс | Создайте новый тип workflow и сохраните старый, пока не завершатся его run. |

<a name="sleeping"></a>
## Sleep

Чтобы отправить run в sleep на заданное время, вызовите `run.Sleep`, а чтобы приостановить его до заданного момента — `run.SleepUntil`. Laravel нумерует sleep в порядке, в котором run до них доходит. Поэтому `workflow:show` отображает их как `sleep 1`, `sleep 2` и так далее. Вместо этого можно дать sleep имя через `workflow.Named`:

```go
if err := run.Sleep(3 * 24 * time.Hour); err != nil {
	return err
}
if err := run.Sleep(time.Hour, workflow.Named("trial grace period")); err != nil {
	return err
}
if err := run.SleepUntil(t.TrialEndsAt); err != nil {
	return err
}
```

Для sleep используются отложенные job в queue, поэтому соединение должно поддерживать задержку. Queue SQS FIFO её не поддерживают, а соединение `sync` выполняет каждый job сразу при отправке. При таком синхронном выполнении run остановится на первом sleep, пока тест или `workflow:recover` не продвинет его дальше.

<a name="waiting-and-resuming"></a>
## Ожидание и возобновление

Некоторые workflow ждут ответа человека или другого сервиса, например решения руководителя, который согласует расход. Метод `run.WaitFor` приостанавливает run, пока другая часть приложения не передаст значение для его token через `workflow.Resume`. Вот пример workflow, который ждёт решения руководителя:

```go
// workflows/approve_expense.go
package workflows

import (
	"fmt"

	"go.laravel.com/workflow"
)

type Decision string

const (
	Approved Decision = "approved"
	Rejected Decision = "rejected"
)

type ApproveExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func (a ApproveExpense) Handle(run *workflow.Run) error {
	if err := run.Do("ask the manager", a.askManager); err != nil {
		return err
	}
	token := workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", a.ExpenseID))
	decision, err := run.WaitFor(token)
	if err != nil {
		return err
	}
	if decision == Approved {
		return run.Do("pay out", a.payOut)
	}

	return run.Do("notify the employee", a.notifyRejected)
}
```

Дойдя до `WaitFor`, run закрепляет за собой `expenses.42.decision` и владеет этим token до успешного завершения, сбоя или отмены. В этом примере письмо руководителю содержит ссылку на маршрут, обработчик которого возобновляет run:

```go
func Approve(r *web.Request) *web.Response {
	token := workflow.Token[workflows.Decision](
		"expenses." + r.PathValue("expense") + ".decision",
	)
	resumed, err := workflow.Resume(r, token, workflows.Approved)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Redirect("/expenses").With(
			"status",
			"This expense was already decided.",
		)
	}

	return web.Redirect("/expenses")
}
```

Функция `workflow.Resume` возвращает `workflow.ResumeDelivered`, когда незавершённый run владеет token и получает значение. Если у token нет незавершённого владельца, Laravel ничего не сохраняет и возвращает `workflow.ResumeNotFound`. Поэтому повторное нажатие на ссылку по уже согласованному или отклонённому расходу не повлияет на последующий run. Внутри `db.Transaction` функция `Resume` ждёт commit транзакции и возвращает `workflow.ResumeOnCommit`.

Token служит идентификатором и не является секретом. Возобновить run может любой, у кого есть доступ к маршруту. Защитите маршрут с помощью [policy](authorization.md), которая, например, проверяет, отвечает ли вошедший пользователь за этот расход, или с помощью [подписанного URL](urls.md#signed-urls).

Такой token, как `expenses.42.decision`, указывает на тот незавершённый run, которому он сейчас принадлежит. Поэтому страница согласования, оставленная в старой вкладке, может отправить решение уже в новый run. Если страница должна возобновлять только тот run, который её сформировал, включите его ID в token и передайте этот token в форме или ссылке на странице ([URL возобновления](#resume-urls) уже содержит его):

```go
token := workflow.Token[Decision](
	fmt.Sprintf("expenses.%d.decision.%s", a.ExpenseID, run.ID()),
)
decision, err := run.WaitFor(token)
```

В каждый момент token может принадлежать только одному незавершённому run. Если второй run начнёт ждать token, который уже принадлежит другому незавершённому run, второй run завершится ошибкой с указанием владельца. Включайте ID записи в token. Если у записи одновременно может быть не больше одного незавершённого run, используйте [`StartOnce`](#starting-a-run-once).

Чтобы ограничить время ожидания, вызовите `run.WaitWithin` с тайм-аутом. Метод возвращает `false`, если время вышло до поступления запроса на возобновление:

```go
decision, decided, err := run.WaitWithin(token, 3*24*time.Hour)
if err != nil {
	return err
}
if !decided {
	return run.Do("escalate", a.escalate)
}
```

Чтобы перед возобновлением посмотреть сведения о run, который ждёт значение для token (например, прочитать атрибуты), вызовите `workflow.WaitingFor`. Функция возвращает `false`, если сейчас ни один run не ждёт значение для этого token. Так будет и в случае, когда run уже [закрепил](#early-resumes) за собой token, но ещё не дошёл до ожидания:

```go
run, found, err := workflow.WaitingFor(r, token)
if err != nil {
	return web.Fail(err)
}
if !found {
	return web.Abort(http.StatusNotFound)
}
// Check run.Attributes before resuming...
```

<a name="early-resumes"></a>
### Возобновление до начала ожидания

Иногда запрос на возобновление поступает раньше, чем run доходит до ожидания. Например, шаг может попросить платёжный сервис списать деньги с карты, а webhook от сервиса может прийти до того, как шаг завершится и run дойдёт до `WaitFor`. Поскольку token пока никому не принадлежит, `workflow.Resume` возвращает `workflow.ResumeNotFound`.

Чтобы принять запрос на возобновление до начала ожидания, закрепите token при запуске run с помощью `workflow.ClaimToken`. Token сразу переходит во владение run. Все значения, отправленные до вызова `WaitFor`, сохраняются в порядке поступления:

```go
id, err := workflow.ClaimToken(workflows.ChargedFor(order.ID)).
	Start(r, workflows.ChargeOrder{OrderID: order.ID})
```

Если token уже принадлежит другому незавершённому run, запуск завершится ошибкой `*workflow.TokenOwnedError`. Если run будет ждать несколько token, вызовите `ClaimToken` для каждого из них в одной цепочке.

Если при запуске run token ещё неизвестен, отвечайте на webhook кодом вне диапазона `2xx`, когда `workflow.Resume` возвращает `workflow.ResumeNotFound`. Тогда сервис повторит запрос, когда run уже будет ждать значение. [URL для webhook](#webhook-urls) автоматически возвращают `404 Not Found`. В собственном маршруте проверяйте результат вызова:

```go
func Charged(r *web.Request) *web.Response {
	charge, err := r.JSON[workflows.Charge]()
	if err != nil {
		return web.Fail(err)
	}
	orderID, err := r.PathInt("order")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	resumed, err := workflow.Resume(r, workflows.ChargedFor(orderID), charge)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Abort(http.StatusNotFound)
	}

	return web.NoContent().WithStatus(http.StatusAccepted)
}
```

<a name="typed-tokens"></a>
### Типизированные token

Тип `workflow.Token[T]` представляет собой строку и задаёт тип связанного с ней значения. Workflow и обработчик, который его возобновляет, используют один token. Поэтому компилятор проверяет, что обработчик передаёт значение типа `Decision`, и при декодировании значения в run ошибки не возникает. Определите функцию, которая возвращает token, и вызывайте её в обоих местах:

```go
func DecisionFor(expenseID int64) workflow.Token[Decision] {
	return workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", expenseID))
}
```

```go
// In the workflow...
decision, err := run.WaitFor(DecisionFor(a.ExpenseID))

// In the route's handler...
_, err := workflow.Resume(r, workflows.DecisionFor(expenseID), workflows.Approved)
```

Token — это строка, поэтому его можно хранить в модели или в структуре workflow.

Если вашему коду не нужно знать token, например когда возобновить run можно только по [URL возобновления](#resume-urls), метод `run.NewToken` сгенерирует token на основе ID run:

```go
decision := run.NewToken[Decision]()
```

<a name="resume-urls"></a>
### URL возобновления

Если маршрут нужен только для возобновления workflow, как в примере с обработчиком `Approve` выше, Laravel может создавать подписанные URL, по которым run возобновляется автоматически.

Функция `workflow.ResumeURL` возвращает подписанную ссылку, которая возобновляет run с заранее заданным значением. Например, это может быть кнопка «Одобрить» в письме. Создайте URL внутри шага, который отправляет письмо:

```go
token := DecisionFor(a.ExpenseID)

if err := run.Do("email the manager", func(ctx context.Context) error {
	approve, err := workflow.ResumeURL(
		ctx,
		token,
		Approved,
		workflow.Expires(3*24*time.Hour),
	)
	if err != nil {
		return err
	}

	return mail.To(mail.Addr(a.ManagerEmail)).Send(ctx, mails.ApproveExpense{ApproveURL: approve})
}); err != nil {
	return err
}
decision, err := run.WaitFor(token)
```

На запросы `GET` и `POST` по этому URL Laravel отвечает `202 Accepted`, а если ни один незавершённый run не владеет token — `404 Not Found`. Запросы `HEAD` не возобновляют run, поэтому сканеры ссылок не могут одобрить расход таким запросом. При недействительной или просроченной подписи Laravel возвращает `403`.

<a name="webhook-urls"></a>
#### URL для webhook

Функция `workflow.WebhookURL` возвращает подписанный URL, на который другой сервис может отправить JSON методом POST. Run получит тело запроса как значение. Например, этот шаг отправляет квитанцию в сервис сканирования вместе с URL для callback, а workflow ждёт, пока сервис пришлёт итоговую сумму из квитанции запросом POST:

```go
type Scan struct {
	TotalCents int64 `json:"total_cents"`
}
```

```go
token := workflow.Token[Scan](fmt.Sprintf("expenses.%d.scan", a.ExpenseID))

if err := run.Do("request receipt scan", func(ctx context.Context) error {
	callback, err := workflow.WebhookURL(ctx, token)
	if err != nil {
		return err
	}
	_, err = httpclient.JSON(map[string]string{
		"receipt_url":  a.ReceiptURL,
		"callback_url": callback,
	}).
		EnsureSuccessful().
		Post(ctx, "https://scanner.example.com/scans")

	return err
}); err != nil {
	return err
}
scan, err := run.WaitFor(token)
```

Если тело запроса не в формате JSON, Laravel возвращает `400`, а run продолжает ждать. При следующем продвижении run декодирует тело запроса в тип, заданный token. Если декодировать его не удастся, run завершится ошибкой.

<a name="customizing-the-resume-response"></a>
#### Настройка ответа

Чтобы вернуть свою страницу вместо `202 Accepted`, например представление «Спасибо, расход одобрен», направьте URL на один из своих маршрутов через `workflow.Through`, указав имена и значения параметров маршрута. Обработчик маршрута возобновляет run через `workflow.Accept`. Эта функция проверяет подпись и возвращает значение:

```go
approve, err := workflow.ResumeURL(ctx, token, Approved,
	workflow.Expires(3*24*time.Hour),
	workflow.Through("expenses.decided", "expense", a.ExpenseID),
)
```

```go
// routes/web.go
route.Get("/expenses/{expense}/decided", expenses.Decided).Name("expenses.decided")
```

```go
func Decided(r *web.Request) *web.Response {
	resume, err := workflow.Accept[workflows.Decision](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.View("expenses.decided", map[string]any{
		"expense":        r.PathValue("expense"),
		"approved":       resume.Value == workflows.Approved,
		"alreadyDecided": resume.Outcome == workflow.ResumeNotFound,
	})
}
```

Если подпись недействительна или просрочена, `Accept` возвращает ошибку, которой соответствует код `403`, а `web.Fail` отправляет ответ с этим кодом. Поле `resume.Outcome` содержит `workflow.ResumeNotFound`, если ни один незавершённый run не владеет token. Например, так будет, если руководитель снова нажмёт на ссылку после завершения run. Middleware маршрута выполняются до обработчика. Если назначить маршруту `Authenticate`, возобновить run сможет только вошедший пользователь.

Подпись подтверждает только то, что URL создало ваше приложение. Она не позволяет узнать, кто его открыл, поэтому возобновить run может любой, у кого есть ссылка, в том числе сканер ссылок почтового сервиса. Если согласование требует особой защиты, добавьте к маршруту `Authenticate` или дайте ссылку на страницу с формой, при отправке которой вызывается `workflow.Resume`.

<a name="inboxes"></a>
### Inbox

Метод `run.WaitFor` ждёт одно значение. Чтобы получать несколько значений в разное время, например голоса или ответы, откройте inbox для token через `run.Inbox`. Каждый вызов `Next` у inbox приостанавливает run до поступления следующего значения. Inbox возвращает значения в порядке поступления.

Например, крупный расход может требовать одобрения двух руководителей. Этот workflow обращается к согласующим, а затем читает их голоса. Он отклоняет расход, как только кто-нибудь голосует против, одобряет его, как только два разных руководителя проголосуют за, и закрывает согласование по истечении срока, если за пять дней не поступает ни одного голоса:

```go
type Vote struct {
	ApproverID int64 `json:"approver_id"`
	Approve    bool  `json:"approve"`
}

type Outcome string

type ApproveLargeExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func VotesFor(expenseID int64) workflow.Token[Vote] {
	return workflow.Token[Vote](fmt.Sprintf("expenses.%d.votes", expenseID))
}

func (a ApproveLargeExpense) Handle(run *workflow.Run) (Outcome, error) {
	if err := run.Do("ask the approvers", a.askApprovers); err != nil {
		return "", err
	}

	votes := run.Inbox(VotesFor(a.ExpenseID))
	approvers := map[int64]bool{}
	for len(approvers) < 2 {
		vote, ok, err := votes.NextWithin(5 * 24 * time.Hour)
		switch {
		case err != nil:
			return "", err
		case !ok:
			return "expired", nil
		case !vote.Approve:
			return "rejected", nil
		}
		approvers[vote.ApproverID] = true
	}

	return "approved", nil
}
```

Каждый голос поступает в inbox через `workflow.Resume` с его token, как и значение при однократном ожидании. Цикл заканчивается при возврате из метода или когда проходят пять дней и `NextWithin` возвращает `false`.

Laravel записывает, на каком чтении истёк тайм-аут. При каждом следующем продвижении выход из цикла произойдёт на том же чтении, даже если позже пришёл голос. Опоздавший голос не теряется. Тайм-аут действует только на это чтение, поэтому последующий вызов `NextWithin` для того же inbox сразу вернёт голос.

Для token, связанного с inbox, тоже можно создать [URL возобновления и URL для webhook](#resume-urls), например ссылки «Одобрить» и «Отклонить» в письме каждому руководителю:

```go
approve, err := workflow.ResumeURL(
	ctx,
	VotesFor(a.ExpenseID),
	Vote{ApproverID: approver.ID, Approve: true},
)
```

Каждый запрос по URL добавляет в inbox ещё одно значение. Если руководитель нажмёт на ссылку дважды, он проголосует дважды. Считайте разных руководителей, а не значения, как это делает map `approvers` выше.

При первом вызове `Next` или `NextWithin` Laravel закрепляет token за run, как при вызове `WaitFor`. После этого в inbox поступают все значения, отправленные для этого token, в том числе пока run выполняет шаг. Чтобы принять значения, отправленные до первого чтения, [закрепите token при запуске run](#early-resumes). За один run читать из inbox можно не более 1 000 раз. Если нужно прочитать больше значений, продолжите обмен в новом run.

<a name="inspecting-and-cancelling-runs"></a>
## Просмотр и отмена run

Функция `workflow.Find` возвращает статус run, его шаги и результат или ошибку. Структуру `workflow.RunInfo` можно закодировать в JSON, поэтому обработчик может вернуть её для страницы прогресса:

```go
func Show(r *web.Request) *web.Response {
	run, found, err := workflow.Find(r, workflow.RunID(r.PathValue("run")))
	if err != nil {
		return web.Fail(err)
	}
	if !found {
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(run)
}
```

В `RunInfo` входят статус run (`Status`), его шаги (`Steps`) с числом попыток и временем выполнения, результат в формате JSON (`Output`), ошибка (`Error`) и атрибуты (`Attributes`). Метод `WaitingFor` возвращает token, которые ждёт run. Поле `StepInfo.TimedOut` позволяет определить, закончилось ли ожидание по тайм-ауту или после возобновления.

Функция `workflow.Runs` позволяет получить все недавние run, начиная с самых новых. По умолчанию Laravel возвращает до 50 результатов. Задайте `Limit`, чтобы получить больше или меньше run. Например, этот обработчик возвращает для одного tenant десять последних run оформления заказа, завершившихся ошибкой:

```go
func FailedCheckouts(r *web.Request) *web.Response {
	runs, err := workflow.Runs(r, workflow.Filter{
		Workflow:   "orders.checkout",
		Status:     workflow.Failed,
		Attributes: map[string]string{"tenant": "acme"},
		Limit:      10,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(runs)
}
```

Каждая запись `workflow.RunSummary` содержит ID run, имя workflow, статус, атрибуты и метки времени. Чтобы получить подробности, передайте этот ID в `workflow.Find`.

Чтобы остановить run, вызовите `workflow.Cancel`. Эту же функцию вызывает команда `workflow:cancel`. Текущий шаг успеет завершиться, после него новые шаги не начнутся. Laravel отправляет событие `workflow.RunCancelled` с указанной вами причиной. Она также видна в `workflow:show` и `RunInfo.Error`:

```go
cancelled, err := workflow.Cancel(ctx, id, "the customer closed their account")
```

Функция `Cancel` возвращает `false`, если run не существует или уже завершился.

Если run завершился ошибкой во время сбоя сервиса, его можно повторить, когда сервис снова заработает. Функция `workflow.Retry` возвращает run в queue, использует результаты уже завершённых шагов и сбрасывает счётчик попыток для шагов, завершившихся ошибкой:

```go
func Retry(r *web.Request) *web.Response {
	retried, err := workflow.Retry(r, workflow.RunID(r.PathValue("run")))
	if err != nil {
		return web.Fail(err)
	}
	if !retried {
		return web.Abort(http.StatusConflict)
	}

	return web.NoContent()
}
```

Функция `Retry` возвращает `false`, если run не существует, не завершился ошибкой или Laravel уже удалил его данные.

ID run можно хранить в модели, чтобы позже найти или отменить его. Например, так можно хранить ID run онбординга каждого пользователя. В миграции добавьте столбец `onboarding_run_id`, допускающий NULL, с типом `uuid` или строковым типом длиной 36 символов. Затем добавьте в модель поле типа `*workflow.RunID`:

```go
type User struct {
	ID              int64           `db:"id"`
	OnboardingRunID *workflow.RunID `db:"onboarding_run_id"`
}
```

Сохраните ID при запуске run и прочитайте его из модели, когда понадобится этот run:

```go
// When starting the workflow...
id, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID})
if err != nil {
	return web.Fail(err)
}
if err := model.Update(r, user, db.Values{"onboarding_run_id": id}); err != nil {
	return web.Fail(err)
}

// Later, when inspecting or cancelling the run...
if user.OnboardingRunID != nil {
	run, found, err := workflow.Find(r, *user.OnboardingRunID)
}
```

<a name="commands"></a>
### Команды

| Команда | Описание |
| --- | --- |
| `workflow:list` | Выводит список run, начиная с самых новых. Для отбора используйте `--status failed`, `--name orders.checkout` и `--attribute tenant=acme`. |
| `workflow:show ID` | Показывает входные данные, статус, атрибуты и результат или ошибку run, а также число попыток, время выполнения и ошибку каждого шага. |
| `workflow:retry ID` | Продолжает завершившийся ошибкой run с шага, на котором произошёл сбой. Предыдущие шаги сохраняют результаты, а у этого шага восстанавливается исходное число доступных попыток. |
| `workflow:cancel ID` | Отменяет незавершённые run. Чтобы указать причину, передайте `--reason`. |
| `workflow:recover` | Ставит в queue те run, которые должны были запуститься, выйти из sleep, завершить ожидание по тайм-ауту или повторить шаг как минимум 15 минут назад, а также возобновлённые run, выполнение которых так и не продолжилось. |
| `workflow:prune` | Удаляет run, завершившиеся более 24 часов назад, вместе с их шагами и значениями для возобновления. Чтобы изменить срок хранения, используйте `--hours 72`. |

Чтобы получить одну строку JSON для скриптов или дашбордов, передайте `--json` команде `workflow:list` или `workflow:show`.

Если не указать ID, команда `workflow:cancel` отменит незавершённые run, отобранные по `--status`, `--name` и `--attribute`, в пределах `--limit`. По умолчанию лимит равен 50. Перед отменой команда запрашивает подтверждение, если не передать `--force`:

```shell
laravel workflow:cancel --attribute tenant=acme --reason "the tenant closed their account"
```

Для пробуждения используются отложенные job в queue. Если worker аварийно завершится между сохранением run и постановкой job пробуждения в queue или если кто-то очистит queue, run может зависнуть. [Запланируйте](scheduling.md) команды `workflow:recover` и `workflow:prune` в `commands/schedule.go`, чтобы восстанавливать зависшие run и ограничивать размер таблиц workflow:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("workflow:recover").EveryFiveMinutes()
	s.Command("workflow:prune").Daily()
}
```

<a name="events"></a>
## События

Когда run заканчивается, Laravel отправляет [события](events.md). Событие `workflow.RunCompleted` отправляется при успешном возврате из workflow, `workflow.RunFailed` — после окончательного сбоя run и выполнения его метода `Failed`, а `workflow.RunCancelled` с полем `Reason` — при отмене run. Laravel также [сообщает](errors.md) об ошибке завершившегося run. Listener получают [значения контекста](context.md#adding-to-the-context), с которыми начался run, включая активного tenant. Эти значения попадают в их записи log:

```go
// listeners/log_failed_workflow.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/workflow"
)

func LogFailedWorkflow(ctx context.Context, e workflow.RunFailed) error {
	slog.ErrorContext(ctx, "A workflow run failed.", "run", e.RunID, "error", e.Err)

	return nil
}
```

Для каждого продвижения run создаётся span [трассировки](tracing.md) с именем workflow (например, `workflow orders.checkout`), а для каждой попытки выполнить шаг — дочерний span (например, `step charge card`). В них записываются ID run, имя шага и номер попытки. Если продвижение или попытка заканчивается ошибкой, соответствующий span помечается как неуспешный. Когда запрос запускает или возобновляет run, поставленное им в queue продвижение продолжает trace запроса. Поэтому сам запрос и запущенная им работа видны в одном trace.

<a name="writing-a-store"></a>
## Реализация хранилища

Чтобы хранить run в другом бэкенде, например в DynamoDB, реализуйте `workflow.Store`. Laravel выполняет replay для run, повторяет шаги, кодирует значения и отправляет job. Хранилище только сохраняет run и координирует четыре атомарные операции: получение lease для run с новым token `workflow.Lease`, закрепление каждого token за одним незавершённым run, нумерацию значений, которые хранит владелец token, и сопоставление ожидания с возобновлением. Каждая операция записи при продвижении (`Record`, `Wait`, `StopWaiting`, `SetAttributes`, `Renew` и `Release`) получает этот `workflow.Lease` и должна вернуть `workflow.ErrLeaseLost`, не меняя состояние, если lease уже не действует. Если ни один незавершённый run не владеет token, `Resume` ничего не сохраняет. Полный контракт каждого метода описан в документации `workflow.Store`:

```go
package dynamo

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type Store struct {
	table string
	// DynamoDB client...
}

func NewStore(table string) *Store {
	return &Store{table: table}
}

func (s *Store) Create(
	ctx context.Context,
	run workflow.NewRun,
) (workflow.RunID, error) {
	// Save the run and claim its tokens unless unique or taken...
	return "", nil
}

func (s *Store) Claim(
	ctx context.Context,
	id workflow.RunID,
	lease time.Duration,
) (workflow.Claim, error) {
	// Acquire the lease with a fresh workflow.Lease and return the run...
	return workflow.Claim{State: workflow.Ended}, nil
}

func (s *Store) Record(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	entry workflow.Entry,
) error {
	// Save the step, sleep, or wait entry while lease is active...
	return nil
}

func (s *Store) Wait(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
	number int,
) (string, bool, error) {
	// Claim the token, record the wait, or return a value while lease is active...
	return "", false, nil
}

func (s *Store) StopWaiting(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
) error {
	// Clear the run's wait for the token after a timeout while lease is active...
	return nil
}

func (s *Store) Resume(
	ctx context.Context,
	token, value string,
) (workflow.RunID, bool, error) {
	// Queue the value for the token's owner, or ignore if unowned...
	return "", false, nil
}

func (s *Store) Waiting(
	ctx context.Context,
	token string,
) (workflow.RunID, bool, error) {
	// Return the run currently waiting for the token...
	return "", false, nil
}

func (s *Store) SetAttributes(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	attributes map[string]string,
) error {
	// Replace the run's attributes while lease is active...
	return nil
}

func (s *Store) Renew(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	duration time.Duration,
) error {
	// Extend the run's lease while lease is active...
	return nil
}

func (s *Store) Release(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	outcome workflow.Outcome,
	now time.Time,
) error {
	// Save the outcome, clear the lease, and free tokens while lease is active...
	return nil
}

func (s *Store) Find(
	ctx context.Context,
	id workflow.RunID,
) (workflow.RunRecord, bool, error) {
	// Load the run by ID...
	return workflow.RunRecord{}, false, nil
}

func (s *Store) Entries(
	ctx context.Context,
	id workflow.RunID,
) ([]workflow.Entry, error) {
	// Load the run's entries in order...
	return nil, nil
}

func (s *Store) List(
	ctx context.Context,
	filter workflow.Filter,
) ([]workflow.RunRecord, error) {
	// Return matching runs, newest first...
	return nil, nil
}

func (s *Store) Cancel(
	ctx context.Context,
	id workflow.RunID,
	reason string,
	now time.Time,
) (bool, error) {
	// Cancel an unfinished run and release its unique key and tokens...
	return false, nil
}

func (s *Store) Retry(
	ctx context.Context,
	id workflow.RunID,
	now time.Time,
) (bool, error) {
	// Mark a failed run pending again without its failed entries...
	return false, nil
}

func (s *Store) Overdue(
	ctx context.Context,
	now time.Time,
) ([]workflow.RunRecord, error) {
	// Return runs with an overdue wake-up, lease, or resume...
	return nil, nil
}

func (s *Store) Prune(
	ctx context.Context,
	before time.Time,
) (int64, error) {
	// Delete runs finished before the cutoff, with entries and values...
	return 0, nil
}
```

Функция `workflowtest.StoreContract` проверяет, соблюдает ли хранилище этот контракт. Вызовите её в тесте с пустым хранилищем:

```go
func TestDynamoStore(t *testing.T) {
	workflowtest.StoreContract(t, t.Context(), dynamo.NewStore(testTable(t)))
}
```

Затем подключите хранилище. Зарегистрируйте его по имени в функции `Register` из опций приложения (или в методе `Register` пакета). Для регистрации вызовите `app.WorkflowStore`. После этого имя хранилища можно указать в `WORKFLOW_STORE`. Пример приведён в разделе [«Выбор хранилища»](#choosing-a-store).

<a name="testing"></a>
## Тестирование

По умолчанию в тестах Laravel использует хранилище workflow `memory` и соединение с queue `sync`, поэтому для тестов workflow не нужны таблицы базы данных и worker.

<a name="faking-starts"></a>
### Fake для запусков

Если в тесте обработчика достаточно проверить, что он запустил workflow, вызовите `workflowtest.New`. Fake регистрирует запуски, которые запрашивает приложение, не сохраняя и не выполняя сами run:

```go
func TestRegisteringStartsOnboarding(t *testing.T) {
	client := tests.New(t)
	started := workflowtest.New(client)

	client.Post("/register", url.Values{"email": {"taylor@laravel.com"}}).
		AssertRedirect("/dashboard")

	started.AssertStarted[workflows.OnboardUser]()
	started.AssertStarted(func(w workflows.OnboardUser) bool { return w.UserID == 1 })
}
```

У fake также есть методы `AssertStartedTimes`, `AssertNotStarted` и `AssertNothingStarted`. Чтобы использовать fake только для части workflow и запускать остальные как обычно, передайте `workflowtest.Only` или `workflowtest.Except`.

<a name="running-a-workflow-in-a-test"></a>
### Запуск workflow в тесте

Функция `workflowtest.Start` запускает run и продвигает его до завершения или приостановки. Затем можно перевести время через `client.Travel` и вызвать метод run `Advance`, как это сделал бы worker при пробуждении run:

```go
func TestOnboardingSendsTipsWhenTheUserHasNoProjects(t *testing.T) {
	client := tests.New(t)
	sent := mailtest.New(client)
	user := client.Create(factories.User)

	run := workflowtest.Start(client, workflows.OnboardUser{UserID: user.ID})

	sent.AssertSent[mails.Welcome]()
	run.AssertSleeping()

	client.Travel(3 * 24 * time.Hour)
	run.Advance()

	sent.AssertSent[mails.GettingStartedTips]()
	run.AssertCompleted()
}
```

Для run доступны и другие методы `AssertCompletedWith`, `AssertFailed`, `AssertFailedWith`, `AssertCancelled`, `AssertRetrying`, `AssertStepRan`, `AssertStepNotRan` и `AssertStepTries`. Каждый возвращает run, поэтому их можно вызывать цепочкой.

У каждого шага есть имя, поэтому в тесте можно задать результат шага через `workflowtest.WithStep` вместо того, чтобы включать fake для сервиса, который вызывает шаг:

```go
run := workflowtest.Start(client, workflows.Checkout{OrderID: 1},
	workflowtest.WithStep("charge card", workflows.Receipt{ChargeID: "ch_1"}),
)
```

Шаг с заданным результатом записывается как завершённый после 0 попыток. Поэтому `run.AssertStepTries("charge card", 0)` проверяет, что использовался результат, заданный в тесте.

<a name="testing-waits-and-resumes"></a>
### Тестирование ожидания и возобновления

Когда workflow ждёт значение через `WaitFor` или читает из inbox, проверьте его token через `run.AssertWaitingFor`, затем вызовите `run.Resume` со значением. Метод `Resume` передаёт значение для token и сразу продвигает run:

```go
func TestApprovedExpensesArePaidOut(t *testing.T) {
	client := tests.New(t)
	token := workflows.DecisionFor(42)

	run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})
	run.AssertWaitingFor(token)

	run.Resume(token, workflows.Approved).AssertStepRan("pay out").AssertCompleted()
}
```

Для [inbox](#inboxes) вызывайте `run.Resume` один раз для каждого значения по порядку:

```go
token := workflows.VotesFor(42)
run := workflowtest.Start(client, workflows.ApproveLargeExpense{ExpenseID: 42})
run.AssertWaitingFor(token)

run.Resume(token, workflows.Vote{ApproverID: 1, Approve: true}).
	AssertWaitingFor(token)
run.Resume(token, workflows.Vote{ApproverID: 2, Approve: true}).
	AssertCompletedWith(workflows.Outcome("approved"))
```

Чтобы проверить [возобновление до начала ожидания](#early-resumes), когда значение приходит раньше самого ожидания, закрепите token при запуске run в тесте через `workflowtest.ClaimToken`:

```go
run := workflowtest.Start(
	client,
	workflows.ChargeOrder{OrderID: 42},
	workflowtest.ClaimToken(workflows.ChargedFor(42)),
)
```

Чтобы проверить, что произойдёт при тайм-ауте `WaitWithin`, переведите время за пределы тайм-аута и продвиньте run без возобновления:

```go
run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})

client.Travel(4 * 24 * time.Hour)
run.Advance().AssertCompleted()
```
