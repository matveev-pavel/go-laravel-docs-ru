# События

- [Введение](#introduction)
- [Определение событий](#defining-events)
- [Определение listener](#defining-listeners)
    - [Регистрация listener](#registering-listeners)
    - [Один listener для нескольких событий](#listening-for-several-events)
    - [Listener из пакетов](#listeners-from-packages)
    - [Список listener](#listing-listeners)
- [Отправка событий](#dispatching-events)
    - [Ошибки](#failures)
    - [Отправка событий в фоне](#dispatching-in-the-background)
- [Listener в queue](#queued-listeners)
    - [Опции queue](#queue-options)
    - [Методы job](#job-methods)
    - [Обработка последнего события в серии](#debouncing-listeners)
- [Транзакции базы данных](#database-transactions)
    - [Выполнение listener внутри транзакции](#running-listeners-in-the-transaction)
- [Тестирование событий](#testing-events)
    - [Fake для отдельных событий](#faking-selected-events)
    - [Тестирование отдельного listener](#testing-a-listener)
    - [Тестирование listener в queue](#testing-queued-listeners)

<a name="introduction"></a>
## Введение

События позволяют ослабить связь между частями приложения: одно действие может вызвать несколько побочных эффектов. Когда клиент оформляет заказ, может понадобиться отправить ему квитанцию по почте, добавить запись в log аудита и уведомить склад. Чтобы код оформления заказа не разрастался с каждым новым шагом, отправьте событие `OrderPlaced` и поручите эти действия независимым listener.

Событие — обычная структура Go, а listener — функция, которая принимает контекст и событие. Перечислите listener в `listeners.All` и отправляйте события через `event.Dispatch`. Модели тоже отправляют [события моделей](models.md#events) при создании, обновлении и удалении. Через [broadcasting](broadcasting.md) можно отправлять события в браузер по WebSocket.

<a name="defining-events"></a>
## Определение событий

Событие — структура с данными, которые нужны его listener. События можно хранить в пакете `events`:

```go
// events/order_placed.go
package events

type OrderPlaced struct {
	OrderID int64
	Email   string
	Total   int64
}
```

Событию не нужны методы или теги. Скопируйте в событие идентификаторы и значения, которые нужны listener. Сам `*web.Request` передавать не нужно. Тогда listener сработают и при отправке события из команды или теста.

<a name="defining-listeners"></a>
## Определение listener

Listener — функция, которая принимает `context.Context` и событие и возвращает `error`. В новых приложениях listener находятся в пакете `listeners`. Например, этот listener отправляет клиенту письмо `OrderReceipt` ([mailable](mail.md#writing-mailables)):

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

func SendReceipt(ctx context.Context, e events.OrderPlaced) error {
	receipt := mails.OrderReceipt{OrderID: e.OrderID}

	return mail.To(mail.Addr(e.Email)).Send(ctx, receipt)
}
```

Listener обращается к остальным частям приложения через `ctx`, как обработчик через `r`. Запросы и операции записи моделей с `ctx` используют базу данных приложения. Вызов `config.From(ctx)` возвращает конфигурацию приложения, а [`services.From(ctx)`](services.md) — его сервисы, например клиент платёжного провайдера. Listener получает контекст, с которым отправили событие, поэтому во время запроса [`auth.User`](authentication.md#retrieving-the-logged-in-user) возвращает вошедшего пользователя.

<a name="registering-listeners"></a>
### Регистрация listener

Laravel запускает только зарегистрированные listener. В новых приложениях список listener находится в `listeners.All`, а `bootstrap.Options` передаёт этот список приложению. Оберните каждую функцию в `laravel.Listen`. Тип события определяется по второму аргументу функции:

```go
// listeners/listeners.go
package listeners

import laravel "go.laravel.com"

var All = []laravel.Listener{
	laravel.Listen(SendReceipt),
	laravel.Listen(RecordAuditEntry),
}
```

У события может быть сколько угодно listener. Они выполняются по одному, в том порядке, в котором вы их перечислили.

<a name="listening-for-several-events"></a>
### Один listener для нескольких событий

Иногда одному listener нужно реагировать на события разных типов, например создавать запись аудита при каждом изменении, которое вносит пользователь. Если тип события у listener — интерфейс, этот listener получает все события, которые его реализуют. Например, если у каждого события, подлежащего аудиту, есть метод `AuditEntry`, один listener может добавить записи для всех этих событий:

```go
// listeners/record_audit_entry.go
package listeners

import (
	"context"

	"go.laravel.com/db"
)

type Auditable interface {
	AuditEntry() string
}

func RecordAuditEntry(ctx context.Context, e Auditable) error {
	return db.Table("audit_entries").Insert(ctx, db.Values{"entry": e.AuditEntry()})
}
```

Listener с типом события `any` получает все события, которые отправляет приложение.

<a name="listeners-from-packages"></a>
### Listener из пакетов

[Пакет](packages.md) тоже может реагировать на события вашего приложения, например отправлять каждому новому пользователю цитату. Пакет регистрирует свои listener в методе `Register` через `app.Listeners`:

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Listeners(laravel.Listen(q.QuoteOnSignUp))

	return nil
}
```

Listener пакета выполняются раньше собственных listener приложения для того же события.

<a name="listing-listeners"></a>
### Список listener

[Консольная команда](console.md) `event:list` выводит все зарегистрированные listener под названием соответствующего события в порядке их выполнения. Она отмечает listener, которые выполняются [при отправке события](#running-listeners-in-the-transaction), и [listener в queue](#queued-listeners):

```shell
laravel event:list
```

Имена сокращаются до имени пакета и имени символа. Передайте `-vv`, чтобы вывести полные пути, `--event`, чтобы оставить только события с указанным фрагментом в имени, или `--json`, чтобы вывести список listener в формате JSON:

```shell
laravel event:list --event=OrderPlaced
```

Если listener указан дважды, он выполнится дважды. Такие повторы легко заметить в выводе `event:list`.

<a name="dispatching-events"></a>
## Отправка событий

Чтобы уведомить listener, передайте событие вместе с контекстом в `event.Dispatch`. Например, эта функция создаёт заказ с помощью [модели](models.md) `Order` и отправляет событие `OrderPlaced`:

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	err := event.Dispatch(ctx, events.OrderPlaced{
		OrderID: order.ID,
		Email:   customer.Email,
		Total:   total,
	})

	return order, err
}
```

`Dispatch` выполняет listener события по очереди и возвращает управление, когда все они закончат работу. Обработчик вызывает `PlaceOrder` с `r`, который реализует `context.Context`. [Команда](console.md) или job передаёт полученный `ctx`.

Если загружать позиции заказа нужно только для listener этого события, с помощью `event.HasListeners` можно пропустить запрос, когда ни один listener не зарегистрирован:

```go
if event.HasListeners[events.OrderPlaced](ctx) {
	// Load the line items...
}
```

<a name="failures"></a>
### Ошибки

Если listener возвращает ошибку, остальные listener события не выполняются, а `Dispatch` возвращает эту ошибку. Если обработчик передаст её в `web.Fail`, клиент получит [ответ с ошибкой](errors.md). Заказ к этому моменту уже сохранён. Чтобы запрос не завершился ошибкой из-за listener, сообщите о ней через `laravel.Report` и не возвращайте её:

```go
err := event.Dispatch(ctx, events.OrderPlaced{
	OrderID: order.ID,
	Email:   customer.Email,
	Total:   total,
})
if err != nil {
	laravel.Report(ctx, err)
}

return order, nil
```

Если событие отправлено внутри [транзакции базы данных](#database-transactions), listener выполняются после commit, а об их ошибках сообщает `db.Transaction`.

<a name="dispatching-in-the-background"></a>
### Отправка событий в фоне

Если вызывающему коду не нужно ждать завершения listener, например когда listener обращается к сервису аналитики, отправьте событие в рамках [фоновой работы](context.md#background-work). `laravel.Background` отправляет событие в отдельной горутине и сразу возвращает управление:

```go
placed := events.OrderPlaced{OrderID: order.ID, Email: customer.Email, Total: total}

laravel.Background(ctx, func(ctx context.Context) error {
	return event.Dispatch(ctx, placed)
})
```

В обработчике вызовите `r.Background` с той же функцией. Поскольку никто не ждёт завершения listener, об их ошибках [сообщает](errors.md#reporting-errors) Laravel. Внутри [транзакции базы данных](#database-transactions) фоновая работа начнётся только после commit. При откате она отменяется. При [остановке](lifecycle.md#shutting-down) сервер ждёт завершения фоновой работы не дольше `SERVER_SHUTDOWN_TIMEOUT`.

> [!WARNING]
> Фоновая работа хранится только в памяти и не запускается повторно, поэтому при сбое или перезапуске она может потеряться. Если работу нужно гарантированно довести до конца, используйте [listener в queue](#queued-listeners).

<a name="queued-listeners"></a>
## Listener в queue

Если listener выполняет медленную операцию, например отправляет письмо или обращается к другому сервису, поставьте его в [queue](queues.md). Работа хранится в queue, пока её не выполнит worker. Поэтому у такого listener две части: [job](queues.md#creating-jobs) и функция, которая создаёт его из события. Поля job содержат нужные данные, а метод `Handle` выполняет работу. Например, следующий listener в queue заменяет функцию `SendReceipt` из раздела [«Определение listener»](#defining-listeners):

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

type SendReceipt struct {
	OrderID int64
	Email   string
}

func QueueReceipt(e events.OrderPlaced) SendReceipt {
	return SendReceipt{OrderID: e.OrderID, Email: e.Email}
}

func (j SendReceipt) Handle(ctx context.Context) error {
	receipt := mails.OrderReceipt{OrderID: j.OrderID}

	return mail.To(mail.Addr(j.Email)).Send(ctx, receipt)
}
```

Зарегистрируйте listener через `laravel.ListenQueued`. Тип события определяется по аргументу функции:

```go
var All = []laravel.Listener{
	laravel.ListenQueued(QueueReceipt),
}
```

При отправке `OrderPlaced` job `SendReceipt` попадает в queue. Работу этого listener выполняет [queue worker](queues.md#running-the-worker), а остальные listener события по-прежнему выполняются прямо при отправке. Laravel сам регистрирует типы job для всех listener в queue, поэтому перечислять их в `jobs.All` не нужно. Если событие отправлено внутри транзакции базы данных, job попадает в queue только после commit, как и [любой job в queue](queues.md#jobs-and-database-transactions).

Это обычный job, поэтому его метод `Handle` может [вернуть job в queue, удалить его или завершить с ошибкой](queues.md#releasing-deleting-and-failing). Поля job хранятся в queue в формате JSON. Скопируйте из события нужные для работы идентификаторы и значения, как это делает `QueueReceipt`. В поле job также можно передать [модель](queues.md#models-in-jobs). Перед вызовом `Handle` worker заново прочитает её из базы данных. Если к тому времени строку модели уже удалили, worker удалит job без выполнения, если только в опциях job не задано `FailWhenMissingModels`.

<a name="queue-options"></a>
### Опции queue

Квитанцию по почте можно отправлять через отдельную queue `emails` и предусмотреть несколько повторов на случай сбоя у почтового провайдера. Добавьте к job метод `JobOptions`, чтобы задать queue, число попыток, backoff и тайм-аут, как у [любого job](queues.md#job-options):

```go
func (SendReceipt) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "emails",
		Tries:   3,
		Backoff: []time.Duration{time.Minute},
	}
}
```

Чтобы поставить job в queue через другое соединение или отложить его выполнение, вызовите у listener методы `Connection` и `Delay` при регистрации в `listeners.All`:

```go
laravel.ListenQueued(QueueReceipt).Connection("redis").Delay(10 * time.Minute)
```

Job хранится в queue под именем своего типа, например `app/listeners.SendReceipt`. Если job такого listener ещё могут ждать выполнения, перед переименованием или переносом listener добавьте к job метод [`JobName`](queues.md#job-names), который возвращает прежнее имя.

<a name="job-methods"></a>
### Методы job

Если listener в queue нужен не только `Handle`, добавьте к его job любой из необязательных методов, перечисленных после `Handle` в таблице:

| Метод | Назначение |
| --- | --- |
| `Handle(ctx) error` | Выполняет работу listener на worker. |
| `Failed(ctx, err) error` | Выполняет очистку, если job [окончательно завершился ошибкой](queues.md#handling-failures). |
| `ShouldQueue() bool` | Возвращает `false`, чтобы для этого события job не попал в queue. |
| `JobOptions() queue.Options` | Задаёт queue, число попыток, backoff, тайм-аут и [обработку последнего события в серии](#debouncing-listeners). |
| `Middleware() []queue.Middleware` | Возвращает [middleware для job](queues.md#job-middleware), который оборачивает `Handle`. |
| `DebounceID() string` | Группирует запуски при [обработке последнего события в серии](#debouncing-listeners). |

Например, этот listener выдаёт подарочную карту за заказ на сумму от 50 долларов (`Total` указан в центах) и записывает предупреждение в log, если все попытки завершились ошибкой:

```go
// listeners/reward_gift_card.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/events"
	"app/models"
)

type RewardGiftCard struct {
	OrderID int64
	Total   int64
}

func QueueGiftCard(e events.OrderPlaced) RewardGiftCard {
	return RewardGiftCard{OrderID: e.OrderID, Total: e.Total}
}

func (j RewardGiftCard) ShouldQueue() bool {
	return j.Total >= 5000
}

func (RewardGiftCard) JobOptions() queue.Options {
	return queue.Options{Queue: "rewards", Tries: 3}
}

func (j RewardGiftCard) Handle(ctx context.Context) error {
	return model.Create(ctx, &models.GiftCard{OrderID: j.OrderID, Amount: 500})
}

func (j RewardGiftCard) Failed(ctx context.Context, err error) error {
	slog.WarnContext(ctx, "Couldn't reward a gift card.", "order", j.OrderID, "error", err)

	return nil
}
```

`ShouldQueue` вызывается до отправки job, поэтому job для пропущенного события не попадает в queue.

<a name="debouncing-listeners"></a>
### Обработка последнего события в серии

Когда событие срабатывает несколько раз подряд за короткое время, бывает достаточно обработать только последнее. Например, пользователь, который пять раз за минуту сохранил профиль, должен получить одно письмо с подтверждением, а не пять. Зарегистрируйте listener для события [`model.Updated[models.User]`](models.md#events), а у job задайте опцию `DebounceFor` и добавьте метод `DebounceID`, который группирует связанные события:

```go
// listeners/send_profile_updated_email.go
package listeners

import (
	"context"
	"strconv"
	"time"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/mails"
	"app/models"
)

type SendProfileUpdatedEmail struct {
	User models.User `queue:"model"`
}

func QueueProfileUpdatedEmail(e model.Updated[models.User]) SendProfileUpdatedEmail {
	return SendProfileUpdatedEmail{User: e.Model}
}

func (SendProfileUpdatedEmail) JobOptions() queue.Options {
	return queue.Options{DebounceFor: time.Minute}
}

func (j SendProfileUpdatedEmail) DebounceID() string {
	return strconv.FormatInt(j.User.ID, 10)
}

func (j SendProfileUpdatedEmail) Handle(ctx context.Context) error {
	return mail.To(j.User).Send(ctx, mails.ProfileUpdated{User: j.User})
}
```

Теперь каждый пользователь получит одно письмо через минуту после того, как он в последний раз обновил профиль. Без `DebounceID` каждый job `SendProfileUpdatedEmail` заменял бы предыдущие для всех пользователей. Чтобы письмо всё же ушло, даже если пользователь продолжает сохранять профиль, ограничьте время ожидания с помощью `MaxWait`: `queue.Options{DebounceFor: time.Minute, MaxWait: 5 * time.Minute}`.

Queue отслеживает job для серий событий в хранилище [cache](cache.md) по умолчанию. Выберите хранилище, общее для всех серверов, например `database` или `redis`. Подробнее об этих опциях читайте в разделе о [job, которые выполняются после серии событий](queues.md#debounced-jobs), в руководстве по queue.

<a name="database-transactions"></a>
## Транзакции базы данных

При отправке событий внутри [транзакции базы данных](database.md#transactions) их listener выполняются только после commit самой внешней транзакции. При откате Laravel отбрасывает отложенные события, поэтому listener не отправят квитанции и не попытаются прочитать строки, которые так и не сохранились. Вне транзакции `Dispatch` сразу выполняет listener. [Job](queues.md#jobs-and-database-transactions) и [отправка через broadcasting](broadcasting.md#delivery-and-transactions) тоже ждут commit транзакции.

Например, этот вариант `PlaceOrder` сохраняет заказ и платёж в одной транзакции и отправляет `OrderPlaced` только после commit этой транзакции:

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	err := db.Transaction(ctx, func(ctx context.Context) error {
		if err := model.Create(ctx, &order); err != nil {
			return err
		}

		payment := models.Payment{OrderID: order.ID, Amount: total}
		if err := model.Create(ctx, &payment); err != nil {
			return err
		}

		return event.Dispatch(ctx, events.OrderPlaced{
			OrderID: order.ID,
			Email:   customer.Email,
			Total:   total,
		})
	})

	return order, err
}
```

Внутри транзакции `Dispatch` сразу возвращает `nil` и откладывает событие до commit. Если отложенный listener завершится ошибкой после commit, заказ к этому моменту уже будет сохранён. Поэтому `db.Transaction` [сообщает](errors.md#reporting-and-carrying-on) об ошибке listener и возвращает `nil`. Подробнее об операциях, которые ждут commit, читайте в разделе [о работе после commit](database.md#after-commit-work) руководства по базам данных.

Отправляйте событие с `ctx`, который `db.Transaction` передаёт своей функции. Контекст извне этой функции, например `r` обработчика, не связан с транзакцией. С таким контекстом listener выполняются сразу при отправке события, ещё до commit.

<a name="running-listeners-in-the-transaction"></a>
### Выполнение listener внутри транзакции

Некоторые listener должны выполняться внутри самой транзакции. Например, резервирование товара на складе должно сохраняться вместе с заказом или откатываться вместе с ним. Зарегистрируйте такие listener через `laravel.ListenAtDispatch`. Они выполнятся сразу при отправке события, не дожидаясь commit:

```go
// listeners/reserve_stock.go
package listeners

import (
	"context"

	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func ReserveStock(ctx context.Context, e events.OrderPlaced) error {
	return model.Create(ctx, &models.Reservation{OrderID: e.OrderID})
}
```

```go
var All = []laravel.Listener{
	laravel.ListenAtDispatch(ReserveStock),
	laravel.ListenQueued(QueueReceipt),
}
```

Listener получает тот же `ctx`, с которым отправили событие. Этот контекст связан с транзакцией, поэтому изменения, внесённые listener, проходят commit или откатываются вместе с заказом. Если listener возвращает ошибку, её возвращает и `Dispatch`. Если вернуть эту ошибку из функции транзакции, транзакция откатится. Остальные listener события по-прежнему ждут commit. Такие listener должны выполняться быстро, так как на время их работы транзакция удерживает блокировки строк.

Для некоторых событий все listener должны выполняться внутри транзакции. Например, все listener события `StockReserved` записывают строки, которые должны откатываться вместе с заказом. Чтобы все listener события выполнялись в момент отправки, включая зарегистрированные через `laravel.Listen`, добавьте к событию метод `AtDispatch`, который возвращает `true`:

```go
type StockReserved struct {
	OrderID int64
}

func (StockReserved) AtDispatch() bool {
	return true
}
```

<a name="testing-events"></a>
## Тестирование событий

Когда вы тестируете код, который отправляет события, обычно достаточно проверить, что отправлено нужное событие, а сами listener протестировать отдельно. `eventtest.New` включает в тестовом приложении fake, который записывает отправленные события и не запускает их listener. Передайте в этот вызов тестовый клиент, а затем проверьте отправленные события через возвращённый fake:

```go
// tests/feature/orders_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/eventtest"

	"app/database/factories"
	"app/events"
	"app/tests"
)

func TestPlacingAnOrderDispatchesAnEvent(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	dispatched := eventtest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	dispatched.AssertDispatched[events.OrderPlaced]()

	dispatched.AssertDispatched(func(e events.OrderPlaced) bool {
		return e.Email == user.Email && e.Total == 2500
	})

	dispatched.AssertDispatchedTimes[events.OrderPlaced](1)
}
```

Можно также вызвать `AssertNotDispatched`, который принимает тип или функцию для проверки события, и `AssertNothingDispatched()`. Чтобы посмотреть сами записанные события, вызовите `dispatched.Dispatched[events.OrderPlaced]()`. Он вернёт их в порядке отправки.

Fake записывает и события моделей, в том числе `model.Created[models.User]` для пользователя, которого создаёт фабрика. Создайте нужные тесту строки до включения fake, как в примере выше. Тогда fake запишет только то, что отправил запрос. Каждый тест создаёт своё приложение через `tests.New`, поэтому параллельные тесты не видят события друг друга.

<a name="faking-selected-events"></a>
### Fake для отдельных событий

Чтобы включить fake только для конкретных событий и для всех остальных запускать listener как обычно, перечислите нужные события через `eventtest.Only`:

```go
dispatched := eventtest.New(client,
	eventtest.Only(events.OrderPlaced{}, events.OrderCancelled{}),
)
```

Чтобы включить fake для всех событий, кроме перечисленных, используйте `eventtest.Except` (`eventtest.New(client, eventtest.Except(events.OrderShipped{}))`).

<a name="testing-a-listener"></a>
### Тестирование отдельного listener

Чтобы протестировать один listener без запуска остальных listener того же события, вызовите его с `client.Context()` и событием. В контексте доступно тестируемое приложение, поэтому запросы listener выполняются в тестовой базе данных, а все fake, которые вы включили на клиенте, например [fake для почты](mail.md#testing), действуют и для listener:

```go
func TestReservingStock(t *testing.T) {
	client := tests.New(t)

	if err := listeners.ReserveStock(client.Context(), events.OrderPlaced{OrderID: 42}); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseHas("reservations", db.Values{"order_id": 42})
}
```

При использовании [`RefreshDatabase`](testing.md#refreshing-the-database) listener, которые ждут commit, всё равно выполняются после commit собственной транзакции приложения, хотя затем тест откатывает все изменения.

<a name="testing-queued-listeners"></a>
### Тестирование listener в queue

Listener в queue отправляет job. Чтобы проверить, что при отправке события job этого listener попал в queue, используйте [fake для queue](queues.md#faking-the-queue):

```go
func TestPlacingAnOrderQueuesTheReceipt(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	queued := queuetest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	queued.AssertPushed(func(job queuetest.Job[listeners.SendReceipt]) bool {
		return job.Job.Email == user.Email && job.Queue == "emails"
	})
}
```

Fake для событий совсем не запускает listener. Если включить оба fake, в queue ничего не попадёт. При тестировании listener в queue включайте только fake для queue.

Чтобы проверить, как работает job, например возвращается ли он в queue или завершается ли ошибкой, создайте job с помощью своей функции и запустите одну попытку через [`client.Attempt`](queues.md#testing-a-job):

```go
job := listeners.QueueReceipt(events.OrderPlaced{
	OrderID: 42,
	Email:   "taylor@example.com",
	Total:   2500,
})

client.Attempt(job).AssertSucceeded()
```
