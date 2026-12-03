# SMS

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Telnyx](#telnyx)
    - [Добавление отправителей](#adding-senders)
- [Отправка сообщений](#sending-messages)
    - [Номера телефонов](#phone-numbers)
    - [Отправка сообщений в queue](#queueing-messages)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

SMS доходят до пользователей, даже когда те не проверяют почту, поэтому по SMS удобно отправлять коды для входа и срочные оповещения. В production пакет `sms` отправляет SMS через [Telnyx](https://telnyx.com), а при разработке записывает их в log.

Чтобы связаться с пользователями по нескольким каналам, отправьте [уведомление](notifications.md#sms-messages). Например, так можно сообщить об оплате одного и того же счёта по почте и по SMS. Для отправки SMS из уведомлений используется конфигурация, описанная на этой странице.

<a name="configuration"></a>
## Конфигурация

Laravel читает конфигурацию SMS из следующих переменных окружения:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `SMS_SENDER` | Отправитель по умолчанию | `log` |
| `SMS_FROM` | Номер телефона, короткий номер или ID отправителя сообщений | Не задано |
| `SMS_QUEUE_CONNECTION`, `SMS_QUEUE` | Куда попадают [сообщения, поставленные в queue](#queueing-messages) | Соединение и queue по умолчанию |

По умолчанию Laravel использует отправителя `log`, поэтому новое приложение не отправит ни одного реального SMS, пока вы не настроите Telnyx. Laravel записывает в log номер каждого получателя с уровнем `info`, а текст сообщения — с уровнем `debug`. Чтобы видеть текст сообщений локально и не включать отладочные записи во всём приложении, включите более подробный log для пакета `sms`:

```ini
LOG_LEVEL=info,sms=debug
```

<a name="telnyx"></a>
### Telnyx

Создайте ключ API на портале Telnyx и выберите отправителя `telnyx`:

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyx нужно знать, с какого номера отправлять сообщение. Задайте `SMS_FROM`, `TELNYX_MESSAGING_PROFILE_ID` или обе переменные. Если указан только профиль обмена сообщениями, Telnyx выберет номер из пула номеров этого профиля.

`Send` возвращает управление, как только Telnyx принимает сообщение, но оператор связи всё ещё может отказать в доставке. Например, операторы в США блокируют сообщения с номеров, не зарегистрированных в 10DLC. Такой сбой будет виден по статусу сообщения на портале Telnyx. `Send` в этом случае не возвращает ошибку.

<a name="adding-senders"></a>
### Добавление отправителей

Если приложению нужна вторая учётная запись Telnyx или второй профиль обмена сообщениями, например чтобы отделить оповещения для дежурных от сообщений клиентам, добавьте именованного отправителя в [функции `Configure`](configuration.md#changing-laravels-configuration), которую вы указываете в опциях приложения в `bootstrap/app.go`:

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.SMS.Senders = map[string]config.Telnyx{
		"alerts": {
			Key:                env.String("TELNYX_ALERTS_KEY", ""),
			MessagingProfileID: "40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61",
			From:               "+15555550150",
		},
	}
}
```

Для сообщений этого отправителя номер из поля `From` имеет приоритет над `SMS_FROM`. Если поле пустое, используется `SMS_FROM`. Номер, заданный [в самом сообщении](#sending-messages), имеет приоритет над обоими.

Чтобы выбрать отправителя `alerts`, передайте его имя в `sms.Use`. Это работает и с `Send`, и с `Queue`:

```go
err := sms.Use("alerts").To("+15555550123").Send(ctx, "The deploy finished.")
```

<a name="sending-messages"></a>
## Отправка сообщений

Чтобы отправить SMS, передайте номер получателя в `sms.To`, а затем передайте запрос и текст в `Send`. Допустим, `Order` — [модель](models.md) в вашем приложении, а столбец `phone` в таблице `users` может содержать пустые значения. Этот обработчик отправляет клиенту SMS при отгрузке заказа:

```go
package orders

import (
	"fmt"

	"go.laravel.com/model"
	"go.laravel.com/sms"
	"go.laravel.com/web"

	"app/models"
)

func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r, "order")
	if err != nil {
		return web.Fail(err)
	}

	customer, err := model.Find[models.User](r, order.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// Ship the order...

	if customer.Phone != "" {
		text := fmt.Sprintf("Order #%d has shipped.", order.ID)
		if err := sms.To(customer.Phone).Send(r, text); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

`Send` ждёт, пока провайдер примет сообщение. В [команде](console.md), job или listener передайте полученный `ctx` вместо `r`. Чтобы отправить сообщение с номера, отличного от `SMS_FROM`, вызовите `From` перед `Send`:

```go
err := sms.To("+15555550123").From("+15555550199").Send(r, "Your order shipped.")
```

Laravel проверяет номер получателя и текст сообщения перед обращением к Telnyx, поэтому при неверном номере или пустом сообщении `Send` сразу возвращает ошибку. Длинные сообщения автоматически не обрезаются. Telnyx разбивает их на сегменты и берёт плату за каждый сегмент (до 160 символов из алфавита GSM или до 70, если в тексте есть эмодзи или символы вне этого алфавита). Поэтому пишите короткие оповещения и используйте короткие коды подтверждения.

<a name="phone-numbers"></a>
### Номера телефонов

Номера получателей должны быть в формате E.164: сначала `+`, затем код страны, например `+15555550123`. `sms.To` удаляет символы форматирования, в том числе пробелы, дефисы, точки и скобки, поэтому номер `+1 (555) 555-0123` допустим.

Номера без кода страны, например `555-0123`, не проходят валидацию: один и тот же номер в национальном формате может встречаться в разных странах. Поэтому при сборе номеров пользователей сохраняйте их в формате E.164. `sms.Normalize` возвращает номер в этом формате или ошибку. Так обработчик, который сохраняет настройки пользователя, может проверить номер и подсказать, что исправить:

```go
phone, err := sms.Normalize(form.Phone)
if err != nil {
	return web.Invalid(
		"phone",
		"Enter your phone number with its country code, such as +1 555 555 0123.",
	)
}
```

<a name="queueing-messages"></a>
### Отправка сообщений в queue

При синхронной отправке SMS обработка запроса замедляется из-за обращения к внешнему сервису по сети, а успех запроса зависит от доступности Telnyx. Вызовите `Queue`, чтобы доставить сообщение через [queue worker](queues.md#running-the-worker) с автоматическими повторами при сбое. Перед вызовом `Queue` можно отложить доставку через `Delay` или указать нужную queue через `OnQueue` и соединение через `OnConnection`:

```go
err := sms.To("+15555550123").
	Delay(5*time.Minute).
	OnQueue("sms").
	Queue(r, "Your order shipped.")
```

В job сообщение хранится в зашифрованном виде. Для шифрования используется ключ приложения, поэтому в queue можно отправлять коды для входа. Как и любой другой job, он ждёт commit текущей [транзакции базы данных](queues.md#jobs-and-database-transactions). При откате транзакции job отбрасывается. Повтор не приведёт к двойной отправке SMS клиенту, поскольку при каждой попытке Telnyx получает один и тот же ключ идемпотентности.

<a name="testing"></a>
## Тестирование

Во время тестов SMS не должны уходить на реальные номера. `smstest.New` включает в тестовом приложении fake. Он записывает сообщения вместо отправки и проверяет каждое сообщение так же, как при реальной отправке, поэтому при неверном номере тест всё равно завершится ошибкой:

```go
package feature_test

import (
	"fmt"
	"strings"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/sms"
	"go.laravel.com/smstest"

	"app/models"
	"app/tests"
)

func TestCustomersHearWhenTheirOrderShips(t *testing.T) {
	client := tests.New(t)
	texts := smstest.New(client)

	user := models.User{Name: "Taylor", Email: "taylor@laravel.com", Phone: "+15555550123"}
	if err := model.Create(client.Context(), &user); err != nil {
		t.Fatal(err)
	}

	order := models.Order{UserID: user.ID, Total: 2500}
	if err := model.Create(client.Context(), &order); err != nil {
		t.Fatal(err)
	}

	page := fmt.Sprintf("/orders/%d", order.ID)
	client.From(page).Post(page+"/ship", nil).AssertRedirectBack()

	texts.AssertSent(func(message sms.Message) bool {
		return message.To == "+15555550123" && strings.Contains(message.Text, "has shipped")
	})
}
```

В fake вызов `Send` считается отправкой сообщения, а вызов `Queue` — постановкой в queue. Для обоих случаев есть свои assertion:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `AssertSent(match)`, `AssertQueued(match)` | Хотя бы одно отправленное или поставленное в queue сообщение соответствует `match` |
| `AssertSentTimes(count)`, `AssertQueuedTimes(count)` | Отправлено или поставлено в queue ровно `count` сообщений |
| `AssertNothingSent()` | Ни одно сообщение не отправлено и не поставлено в queue |
| `Sent()`, `Queued()` | Все отправленные или поставленные в queue сообщения по порядку |

`AssertSent` передаёт в `match` значение типа `sms.Message` с полями `To`, `From` и `Text`. `AssertQueued` передаёт значение типа `sms.QueuedMessage`, у которого также есть поля `Sender`, `Connection`, `Queue` и `Delay`. По ним можно проверить, куда попал бы job для этого сообщения:

```go
texts.AssertQueued(func(message sms.QueuedMessage) bool {
	return message.Queue == "sms" && message.Delay == 5*time.Minute
})
```
