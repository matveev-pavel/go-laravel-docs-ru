# Уведомления

- [Введение](#introduction)
- [Создание уведомлений](#writing-notifications)
    - [Письма](#mail-messages)
    - [SMS-сообщения](#sms-messages)
    - [Сообщения в Slack](#slack-messages)
- [Получатели уведомлений](#notifiables)
- [Отправка уведомлений](#sending-notifications)
    - [Отправка уведомлений через queue](#queueing-notifications)
    - [Уведомления с заданными адресами](#on-demand-notifications)
- [Выбор каналов для каждого получателя](#choosing-channels)
- [Каналы из пакетов](#package-channels)
    - [Отправка через канал из пакета](#sending-through-a-package-channel)
    - [Создание канала](#writing-a-channel)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Когда клиент оплачивает счёт, можно отправить ему письмо и SMS, а в канале его команды в Slack сообщить об оплате. Вы описываете событие в уведомлении один раз. Уведомление формирует сообщение для каждого канала, а Laravel доставляет сообщения всем указанным пользователям или командам.

Laravel доставляет уведомления по электронной почте, через SMS, Slack и [каналы из пакетов](#package-channels), например Discord. Письма отправляет подсистема [почты](mail.md), а текстовые сообщения — подсистема [SMS](sms.md). Эти два канала используют конфигурацию и queue, описанные в соответствующих руководствах. Сначала настройте каждый канал, которым собираетесь пользоваться.

Пишите короткие и информативные уведомления. Если нужно отправить одно письмо со своим макетом и вложениями, например квитанцию за заказ, отправьте [mailable](mail.md) напрямую.

<a name="writing-notifications"></a>
## Создание уведомлений

Уведомление — это тип, который хранит данные для своих сообщений. Его метод `Messages` возвращает `notification.Messages`. В поле `Mail` хранится письмо, а в поле `Channels` — сообщения для всех остальных каналов, например SMS. Уведомления можно хранить в пакете, например `app/notifications`, по одному файлу на уведомление.

Допустим, в приложении есть [модель](models.md) `Invoice` и [mailable](#mail-messages) `InvoicePaidEmail`. Это уведомление сообщает пользователю об оплате его счёта:

```go
// notifications/invoice_paid.go
package notifications

import (
	"context"
	"fmt"

	"go.laravel.com/notification"
	"go.laravel.com/sms"

	"app/mails"
	"app/models"
)

type InvoicePaid struct {
	Invoice models.Invoice
}

func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			sms.Text{Body: fmt.Sprintf("Invoice #%d is paid. Thanks!", n.Invoice.ID)},
		},
	}, nil
}
```

Второй аргумент метода — получатель сообщений, в этом примере `*models.User`. Тип аргумента определяет, кому можно отправить уведомление. Чтобы сообщать о том же событии и командам, создайте второй тип уведомления, у которого метод `Messages` принимает `*models.Team`, как в [примере со Slack](#slack-messages).

Laravel вызывает `Messages` один раз для каждого получателя в обработчике или job, который отправляет уведомление. Вызов происходит до отправки сообщений. Используйте `ctx` для генерации URL или чтения конфигурации. Запрос в `Messages` выполняется заново для каждого получателя, поэтому загрузите нужные модели до отправки уведомления и предусмотрите в нём поле для каждой из них. Если `Messages` вернёт ошибку, ни одно сообщение не будет отправлено.

<a name="mail-messages"></a>
### Письма

В поле `Mail` хранится письмо для одного получателя. Здесь можно использовать свой [mailable](mail.md#writing-mailables) или `mail.Message`, который тоже является mailable. Например, mailable `InvoicePaidEmail` рендерит `resources/views/mails/invoice-paid.html` со значениями полей `Name` и `InvoiceID`:

```go
// mails/invoice_paid.go
package mails

import (
	"context"
	"fmt"

	"go.laravel.com/mail"
)

type InvoicePaidEmail struct {
	Name      string
	InvoiceID int64
}

func (m InvoicePaidEmail) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Invoice #%d is paid", m.InvoiceID),
		View:    "mails.invoice-paid",
		Data:    m,
	}
}
```

Laravel автоматически отправляет письмо на [адрес электронной почты](#notifiables) получателя, поэтому в mailable указывать получателя не нужно. Подробнее о представлениях, темах писем и вложениях читайте в [руководстве по почте](mail.md#writing-mailables).

<a name="sms-messages"></a>
### SMS-сообщения

Добавьте `sms.Text` в поле `Channels` уведомления, чтобы отправить SMS. Laravel отправит текст из поля `Body` с номера, заданного в `SMS_FROM`. Чтобы использовать другой номер, укажите его в поле `From`:

```go
sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID), From: "+15555550199"}
```

<a name="slack-messages"></a>
### Сообщения в Slack

Сообщение для Slack — это значение типа [`slack.Message`](slack.md#writing-messages) в поле `Channels` уведомления. В нём могут быть блоки, например секции и кнопки. Такие сообщения обычно адресуют всей команде через её канал, а не одному пользователю, поэтому метод `Messages` у такого уведомления принимает команду. Допустим, в приложении есть модель `Team` со столбцом `slack_channel_id`. Это уведомление публикует сумму счёта и добавляет кнопку, которая ведёт на страницу счёта:

```go
// notifications/team_invoice_paid.go
package notifications

import (
	"context"

	"go.laravel.com/notification"
	"go.laravel.com/slack"
	"go.laravel.com/urls"

	"app/models"
)

type TeamInvoicePaid struct {
	Invoice models.Invoice
}

func (n TeamInvoicePaid) Messages(ctx context.Context, team *models.Team) (notification.Messages, error) {
	link, err := urls.Route(ctx, "invoices.show", n.Invoice.ID)
	if err != nil {
		return notification.Messages{}, err
	}
	amount := slack.Markdownf("$%.2f", float64(n.Invoice.Total)/100)

	return notification.Messages{
		Channels: []any{slack.Message{
			Text: slack.Markdownf("Invoice #%d is paid", n.Invoice.ID),
			Blocks: []slack.Block{
				slack.Section{
					Text:   "Invoice paid.",
					Fields: []slack.Field{{Label: "Amount", Value: amount}},
				},
				slack.Actions{Elements: []slack.Element{
					slack.Button{Label: "View invoice", URL: link},
				}},
			},
		}},
	}, nil
}
```

Сообщение отправляется по [маршруту Slack](#notifiables) команды. О том, как настроить приложение Slack и обрабатывать нажатия кнопок, читайте в [руководстве по Slack](slack.md).

<a name="notifiables"></a>
## Получатели уведомлений

Получатель уведомлений — это тип, например `*models.User` или `*models.Team`. У получателя есть метод для каждого поддерживаемого канала. Методы `MailAddress`, `SMSNumber` и `SlackRoute` возвращают соответственно адрес электронной почты, номер телефона и [маршрут Slack](slack.md#routing-notifications). Допустим, в таблице пользователей есть столбец `phone`. В нём хранится номер в [формате E.164](sms.md#phone-numbers) или пустое значение. В таблице команд есть столбец `slack_channel_id`:

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}

func (u User) SMSNumber() string {
	return u.Phone
}

// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

Если один из этих методов возвращает нулевое значение, например пустой номер телефона, Laravel пропускает этот канал для данного получателя без ошибки. Пользователь, который зарегистрировался без номера телефона, всё равно получит письмо.

У получателя должен быть метод для каждого канала, для которого его уведомления формируют сообщения. Если бы у `User` не было метода `SMSNumber`, попытка отправить `InvoicePaid` с SMS вызвала бы панику. В сообщении о панике был бы указан интерфейс, который нужно реализовать, — `sms.Notifiable`.

<a name="sending-notifications"></a>
## Отправка уведомлений

Чтобы отправить уведомление, передайте запрос, уведомление и его получателей в `notification.Queue` или `notification.Send`. В большинстве обработчиков уведомления стоит [ставить в queue](#queueing-notifications), чтобы вернуть HTTP-ответ, не дожидаясь внешних провайдеров. Этот обработчик проводит оплату по счёту и уведомляет клиента:

```go
// handlers/invoices/pay.go
package invoices

import (
	"go.laravel.com/model"
	"go.laravel.com/notification"
	"go.laravel.com/web"

	"app/models"
	"app/notifications"
)

func Pay(r *web.Request) *web.Response {
	invoice, err := model.FromRoute[models.Invoice](r)
	if err != nil {
		return web.Fail(err)
	}
	customer, err := model.Find[models.User](r, invoice.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// Charge the invoice...

	if err := notification.Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Функция `Send` отправляет сообщения сразу и ждёт, пока каждый провайдер их примет. [Команда](console.md), job или listener передаёт полученный контекст `ctx` вместо `r`. Обе функции принимают любое число получателей. Если из запроса к базе данных получен slice моделей, например `[]models.Team`, передайте его напрямую в `notification.QueueAll` или `notification.SendAll`:

```go
err := notification.SendAll(ctx, notifications.WeeklySummary{Report: report}, teams)
```

<a name="queueing-notifications"></a>
### Отправка уведомлений через queue

При вызове `Queue` сообщения отправляет [queue worker](queues.md#running-the-worker). Он повторяет отправку каждого сообщения при сбое провайдера. Запустите worker, прежде чем ставить уведомления в queue. Можно отложить отправку сообщений и выбрать, в какую queue попадут job. Начните с `notification.Delay`, `notification.OnQueue` или `notification.OnConnection` и при необходимости добавьте остальные вызовы в цепочку перед `Queue`:

```go
err := notification.OnQueue("notifications").
	Delay(5*time.Minute).
	Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer)
```

Функция `Queue` сразу формирует и рендерит все сообщения. Если в шаблоне есть ошибка, в queue ничего не попадёт. Затем она отправляет по одному job для каждой пары «получатель — канал», как при отправке [писем через queue](mail.md#queueing-mail) и [SMS через queue](sms.md#queueing-messages). Три пользователя и два канала дают шесть job. Если отправить SMS не удалось, повторится только отправка этого SMS. Письмо повторно не отправится.

Без `OnConnection` и `OnQueue` для job с письмами используются `MAIL_QUEUE_CONNECTION` и `MAIL_QUEUE`, для job с SMS — `SMS_QUEUE_CONNECTION` и `SMS_QUEUE`. Для job с сообщениями в Slack и каналы из пакетов используются соединение и queue по умолчанию. Для job с письмами также действуют настройки [`MAIL_TRIES` и `MAIL_BACKOFF`](mail.md#queueing-mail).

Если поставить уведомление в queue внутри [транзакции базы данных](database.md#transactions) и передать её `ctx`, Laravel отправит job только после commit транзакции. При откате Laravel отбросит поставленные в queue уведомления, поэтому пользователи не получат сообщений об изменениях, которые не сохранились. `Send` не ждёт commit, поэтому внутри транзакции ставьте уведомления в queue.

<a name="on-demand-notifications"></a>
### Уведомления с заданными адресами

Иногда уведомление нужно отправить получателю, для которого у вас нет модели, например на почтовый ящик команды эксплуатации. `notification.Routes` — это получатель, у которого каждому имени канала соответствует адрес в этом канале. Например, [команда](console.md) импорта данных может уведомить команду эксплуатации по завершении импорта:

```go
ops := notification.Routes{
	"mail":  mail.Addr("ops@example.com", "Operations"),
	"slack": slack.Route{Channel: "C0123ABCDEF"},
}

err := notification.Send(ctx, notifications.ImportFinished{Rows: count}, ops)
```

Передайте `mail.Address` для `"mail"`, строку с номером телефона для `"sms"` и `slack.Route` для `"slack"`. Laravel пропускает каналы, которых нет среди указанных маршрутов. Для уведомлений с заданными адресами `notification.Routes` служит аргументом метода `Messages`:

```go
func (n ImportFinished) Messages(ctx context.Context, ops notification.Routes) (notification.Messages, error) {
	return notification.Messages{
		Mail:     mail.Message{Subject: fmt.Sprintf("Imported %d rows", n.Rows)},
		Channels: []any{slack.Message{Text: slack.Markdownf("Imported %d rows", n.Rows)}},
	}, nil
}
```

<a name="choosing-channels"></a>
## Выбор каналов для каждого получателя

По умолчанию получателю отправляется сообщение по каждому каналу, для которого `Messages` его сформировал. Можно разрешить пользователям включать и отключать отдельные каналы или выбирать каналы по данным уведомления. Метод `Messages` принимает получателя, поэтому может пропустить для него любой канал. Допустим, в таблице пользователей есть столбец `sms_alerts`, значение которого пользователь задаёт на странице настроек:

```go
func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	messages := notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
	}

	if user.SMSAlerts && n.Invoice.Total >= 10_000 {
		text := sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)}
		messages.Channels = append(messages.Channels, text)
	}

	return messages, nil
}
```

В этом примере письмо получает каждый пользователь. SMS получают только пользователи, которые включили SMS-уведомления, и только по счетам на сумму от 100 долларов.

<a name="package-channels"></a>
## Каналы из пакетов

Пользователи могут захотеть получать уведомления там, где у Laravel нет своего канала, например в Discord. Такой канал можно добавить через пакет. Тогда уведомления будут формировать сообщения для него наряду с письмами и SMS.

<a name="sending-through-a-package-channel"></a>
### Отправка через канал из пакета

Чтобы отправить уведомление через канал из пакета, добавьте сообщение для этого канала в поле `Channels` уведомления. Laravel определит канал по типу сообщения. Допустим, пакет `github.com/example/discord` предоставляет канал, который отправляет `discord.Message` по URL webhook:

```go
func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			discord.Message{Content: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)},
		},
	}, nil
}
```

Получатель реализует интерфейс пакета `discord.Notifiable`. Метод `DiscordWebhookURL` этого интерфейса возвращает URL webhook. Допустим, в таблице пользователей есть столбец `discord_webhook_url`, допускающий NULL:

```go
// models/user.go
func (u User) DiscordWebhookURL() string {
	if u.DiscordWebhook == nil {
		return ""
	}

	return *u.DiscordWebhook
}
```

Как и для встроенных каналов, пользователь получает сообщение в Discord, когда `DiscordWebhookURL` возвращает URL. Чтобы пользователи могли [выбирать каналы](#choosing-channels), не добавляйте сообщение для Discord в поле `Channels` у тех, кто отключил этот канал.

<a name="writing-a-channel"></a>
### Создание канала

У канала есть имя, метод, который получатели реализуют, чтобы сообщить свой маршрут, и функция отправки. Она отправляет одно сообщение по одному маршруту и возвращает управление, когда провайдер принимает сообщение. `notification.NewChannel` собирает канал из этих трёх частей. Вот как может выглядеть канал Discord из пакета. Он отправляет каждое сообщение через [HTTP-клиент](http-client.md) Laravel:

```go
// Package discord sends Laravel notifications to Discord webhooks.
package discord

import (
	"context"
	"errors"

	"go.laravel.com/httpclient"
	"go.laravel.com/notification"
)

// Notifiable receives Discord notifications at a webhook URL.
type Notifiable interface {
	DiscordWebhookURL() string
}

// Message is a Discord message.
type Message struct {
	Content string `json:"content"`
}

// Validate checks the message against Discord's limits.
func (m Message) Validate() error {
	if len([]rune(m.Content)) > 2000 {
		return errors.New("a Discord message holds at most 2,000 characters")
	}

	return nil
}

// Channel sends Discord messages to each notifiable's webhook URL.
var Channel = notification.NewChannel("discord", Notifiable.DiscordWebhookURL, send)

func send(ctx context.Context, webhookURL string, message Message) error {
	_, err := httpclient.RedactURL().JSON(message).EnsureSuccessful().Post(ctx, webhookURL)

	return err
}
```

Типы аргументов функции отправки задают типы маршрута и сообщения канала. Job в queue хранит оба значения в JSON, поэтому они должны сериализоваться в JSON и десериализоваться обратно. Например, для этого подходят строка и структура с тегами `json`. Функция отправки получает `ctx` от worker или от отправителя, поэтому может читать конфигурацию и обращаться к сервисам приложения, например чтобы получить API token.

Если у типа сообщения есть метод `Validate() error`, как у `Message`, Laravel вызывает его для каждого сообщения при его формировании. Тогда сообщение, которое провайдер отклонил бы, вызовет ошибку уже в коде отправителя и в тестах, ещё до того, как за отправку возьмётся queue worker. Проверяйте так ограничения из документации провайдера, например лимит Discord в 2000 символов.

Если функция отправки возвращает ошибку, job в queue повторяет попытку, кроме случая, когда у ошибки есть метод `Permanent() bool`, возвращающий истину. У ошибки, которую `EnsureSuccessful` возвращает при ответе `404`, когда webhook удалён, уже есть такой метод. Поэтому повторные попытки для канала Discord из примера прекращаются без дополнительного кода.

Когда вы ставите в queue уведомление для канала из пакета, Laravel записывает имя канала, здесь `"discord"`, в job. По этому имени worker определяют, какую функцию отправки вызвать. Если пакет уже используется, не меняйте имя канала, чтобы job, которые уже находятся в queue, продолжали выполняться.

Пакет регистрирует канал в методе `Register`. После этого каждое приложение, в котором установлен пакет, может отправлять уведомления через этот канал:

```go
func (p *Package) Register(app *laravel.Registrar) error {
	app.NotificationChannels(Channel)

	return nil
}
```

Если вы создаёте канал прямо в приложении, укажите его в опциях приложения в `bootstrap/app.go` (`NotificationChannels: []notification.Channel{discord.Channel}`). Если у двух каналов совпадает имя или тип сообщения, приложение не запустится.

<a name="testing"></a>
## Тестирование

В большинстве тестов достаточно проверить, что ваш код отправил уведомление. Проверять доставку на стороне провайдера в этих тестах не требуется. `notificationtest.Fake` записывает уведомления вместо отправки. Создайте клиент и передайте его в `notificationtest.New`. Эта функция устанавливает fake в приложении клиента. Как при обычной отправке, fake формирует, рендерит и валидирует каждое сообщение. Поэтому тест завершится ошибкой, если в шаблоне есть ошибка или сообщение для Discord слишком длинное:

```go
package feature_test

import (
	"fmt"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/notificationtest"

	"app/models"
	"app/notifications"
	"app/tests"
)

func TestPayingAnInvoiceNotifiesTheCustomer(t *testing.T) {
	client := tests.New(t)
	sent := notificationtest.New(client)

	customer := models.User{Name: "Taylor", Email: "taylor@laravel.com"}
	if err := model.Create(client.Context(), &customer); err != nil {
		t.Fatal(err)
	}

	invoice := models.Invoice{UserID: customer.ID, Total: 120_000}
	if err := model.Create(client.Context(), &invoice); err != nil {
		t.Fatal(err)
	}

	client.Post(fmt.Sprintf("/invoices/%d/pay", invoice.ID), nil).AssertRedirectBack()

	sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
		return paid.Notification.Invoice.ID == invoice.ID && paid.Mail != nil
	})
}
```

Fake сохраняет по одной записи `notificationtest.Sent` на получателя. В поле `Notification` хранится исходное уведомление. По полю `Queued` можно узнать, поставили уведомление в queue или отправили сразу. В поле `Mail` можно посмотреть письмо после рендеринга, а с помощью `Mailable` — получить mailable, который его сформировал:

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	if !paid.Queued || paid.Mail == nil {
		return false
	}
	email, ok := paid.Mailable[mails.InvoicePaidEmail]()

	return ok &&
		paid.Mail.Subject == fmt.Sprintf("Invoice #%d is paid", invoice.ID) &&
		email.Name == customer.Name
})
```

В поле `Mail` будет `nil`, если получателю не отправили письмо. Для остальных каналов `Message` возвращает сообщение, полученное адресатом, а если канал пропустили — `false`. Например, у Тейлора в примере выше нет номера телефона, поэтому SMS ему не отправили. Для клиента с номером можно проверить текст SMS:

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	text, ok := paid.Message[sms.Text]()

	return ok && strings.Contains(text.Body, "Thanks!")
})
```

Чтобы проверить сообщение для Slack или канала из пакета, также вызовите `Message`, указав тип сообщения:

```go
sent.AssertSentTo(&team, func(paid notificationtest.Sent[notifications.TeamInvoicePaid]) bool {
	message, ok := paid.Message[slack.Message]()

	return ok && strings.Contains(string(message.Text), fmt.Sprintf("Invoice #%d", invoice.ID))
})

sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	message, ok := paid.Message[discord.Message]()

	return ok && strings.Contains(message.Content, fmt.Sprintf("Invoice #%d", invoice.ID))
})
```

Assertion у fake принимают тип уведомления. Методам `AssertSent` и `AssertSentTo` также можно передать функции, которые принимают каждую запись `notificationtest.Sent`. Если передать такую функцию, Go выведет тип уведомления из её сигнатуры, как в примерах выше. Если функции нет, укажите тип явно: `sent.AssertSentTo[notifications.InvoicePaid](&customer)`. У fake есть такие assertion:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `AssertSent[T](match...)` | Уведомление типа `T` хотя бы один раз отправили или поставили в queue. Если передан `match`, уведомление должно удовлетворять условию |
| `AssertSentTo[T](notifiable, match...)` | Для этого получателя отправили или поставили в queue уведомление типа `T`. Если передан `match`, уведомление должно удовлетворять условию |
| `AssertNotSentTo[T](notifiable)` | Для этого получателя не отправляли и не ставили в queue ни одного уведомления типа `T` |
| `AssertSentTimes[T](count)` | У уведомлений типа `T` было ровно `count` получателей |
| `AssertNotSent[T]()` | Ни одного уведомления типа `T` не отправляли и не ставили в queue |
| `AssertNothingSent()` | Ни одного уведомления не отправляли и не ставили в queue |
| `Sent[T]()` | Все записи `notificationtest.Sent` типа `T` вместе с уведомлениями в порядке записи |

Fake различает получателей по адресу и маршрутам, поэтому `customer` из теста совпадает с пользователем, которого загрузил обработчик. Вместо того чтобы ставить уведомление в queue, fake создаёт запись, поэтому для теста не нужен worker. Если уведомление поставили в queue внутри транзакции, запись появится при commit транзакции. Чтобы отличить немедленную отправку от отправки через queue, используйте поле `Queued`.

Пока включён fake для уведомлений, уведомления не доходят до [fake для почты](mail.md#testing) и [fake для SMS](sms.md#testing). Если fake для уведомлений выключен, эти fake записывают сообщения из уведомлений вместе с остальными письмами и SMS.
