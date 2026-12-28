# Уведомления

- [Введение](#introduction)
- [Создание уведомлений](#writing-notifications)
- [Получатели уведомлений](#notifiables)
- [Отправка уведомлений](#sending-notifications)
    - [Отправка уведомлений через queue](#queueing-notifications)
    - [Уведомления с заданными адресами](#on-demand-notifications)
- [Выбор каналов для каждого получателя](#choosing-channels)
- [Почтовые уведомления](#mail-notifications)
- [SMS-уведомления](#sms-notifications)
    - [Настройка Telnyx](#configuring-telnyx)
    - [Отправка SMS без уведомления](#sending-a-text-without-a-notification)
- [Уведомления в Slack](#slack-notifications)
    - [Настройка приложения Slack](#setting-up-a-slack-app)
    - [Маршрутизация уведомлений в Slack](#routing-slack-notifications)
    - [Создание сообщений для Slack](#writing-slack-messages)
    - [Кнопки и меню](#buttons-and-menus)
    - [Публикация в рабочих пространствах пользователей](#posting-to-your-users-workspaces)
- [Каналы из пакетов](#package-channels)
    - [Отправка через канал из пакета](#sending-through-a-package-channel)
    - [Создание канала](#writing-a-channel)
- [Тестирование](#testing)
    - [Почтовые уведомления](#testing-mail-notifications)
    - [SMS-уведомления](#testing-sms-notifications)
    - [Уведомления в Slack](#testing-slack-notifications)
    - [Каналы из пакетов](#testing-package-channels)

<a name="introduction"></a>
## Введение

Когда клиент оплачивает счёт, можно отправить ему письмо и SMS, а в канале его команды в Slack сообщить об оплате. Вы описываете событие в уведомлении один раз. Уведомление формирует сообщение для каждого канала, а Laravel доставляет сообщения всем указанным пользователям или командам.

Laravel доставляет уведомления по [электронной почте](#mail-notifications), через [SMS](#sms-notifications), [Slack](#slack-notifications) и [каналы из пакетов](#package-channels), например Discord. В первой половине руководства описано то, что относится ко всем уведомлениям. Дальше разобраны настройка каждого канала и подготовка сообщений для него. Можно читать только о тех каналах, которыми вы пользуетесь.

Пишите короткие и информативные уведомления. Если нужно отправить одно письмо со своим макетом и вложениями, например квитанцию за заказ, отправьте [mailable](mail.md) напрямую.

<a name="writing-notifications"></a>
## Создание уведомлений

Уведомление — это тип, который хранит данные для своих сообщений. Его метод `Messages` возвращает `notification.Messages`. В поле `Mail` хранится письмо, а в поле `Channels` — сообщения для всех остальных каналов, например SMS. Уведомления можно хранить в пакете, например `app/notifications`, по одному файлу на уведомление.

Допустим, в приложении есть [модель](models.md) `Invoice` и [mailable](#mail-notifications) `InvoicePaidEmail`. Это уведомление сообщает пользователю об оплате его счёта:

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

Второй аргумент метода — получатель сообщений, в этом примере `*models.User`. Тип аргумента определяет, кому можно отправить уведомление. Чтобы сообщать о том же событии и командам, создайте второй тип уведомления, у которого метод `Messages` принимает `*models.Team`, как в [примере со Slack](#slack-notifications).

Laravel вызывает `Messages` один раз для каждого получателя в обработчике или job, который отправляет уведомление. Вызов происходит до отправки сообщений. Используйте `ctx` для генерации URL или чтения конфигурации. Запрос в `Messages` выполняется заново для каждого получателя, поэтому загрузите нужные модели до отправки уведомления и предусмотрите в нём поле для каждой из них. Если `Messages` вернёт ошибку, ни одно сообщение не будет отправлено.

<a name="notifiables"></a>
## Получатели уведомлений

Получатель уведомлений — это тип, например `*models.User` или `*models.Team`. У получателя есть метод для каждого поддерживаемого канала. Методы `MailAddress`, `SMSNumber` и `SlackRoute` возвращают соответственно адрес электронной почты, номер телефона и [маршрут Slack](#routing-slack-notifications). Допустим, в таблице пользователей есть столбец `phone`. У пользователей без [номера телефона](#phone-numbers) этот столбец пуст:

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}

func (u User) SMSNumber() string {
	return u.Phone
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

Функция `Queue` сразу формирует и рендерит все сообщения. Если в шаблоне есть ошибка, в queue ничего не попадёт. Затем она отправляет по одному job для каждой пары «получатель — канал», как при отправке [писем через queue](mail.md#queueing-mail). Три пользователя и два канала дают шесть job. Если отправить SMS не удалось, повторится только отправка этого SMS. Письмо повторно не отправится.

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

<a name="mail-notifications"></a>
## Почтовые уведомления

Письма с уведомлениями отправляет mailer, который вы настроили по [руководству по почте](mail.md#configuration). В поле `Mail` структуры `notification.Messages` хранится письмо для одного получателя. Здесь можно использовать свой [mailable](mail.md#writing-mailables) или `mail.Message`, который тоже является mailable. Например, mailable `InvoicePaidEmail` рендерит `resources/views/mails/invoice-paid.html` со значениями полей `Name` и `InvoiceID`:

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

<a name="sms-notifications"></a>
## SMS-уведомления

SMS доходят до пользователей, даже если те не проверяют почту. Поэтому SMS подходят для кодов входа и срочных оповещений. В production Laravel отправляет SMS через [Telnyx](https://telnyx.com), а при разработке записывает их в log.

Добавьте `sms.Text` в поле `Channels` уведомления, чтобы отправить SMS. Laravel отправит текст из поля `Body` с номера, заданного в `SMS_FROM`. Чтобы использовать другой номер, укажите его в поле `From`:

```go
sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID), From: "+15555550199"}
```

Пишите короткие SMS. Telnyx разбивает длинные сообщения на сегменты и берёт плату за каждый из них. В сегменте помещается 160 символов или 70, если в тексте есть эмодзи или другие специальные символы.

<a name="configuring-telnyx"></a>
### Настройка Telnyx

Новые приложения записывают SMS в log, поэтому случайно отправить кому-либо сообщение не получится. По умолчанию в log видны получатели, а текст сообщений скрыт. Чтобы читать сообщения при разработке, повысьте детализацию log для SMS:

```ini
LOG_LEVEL=info,sms=debug
```

Чтобы отправлять настоящие SMS, создайте ключ API в личном кабинете Telnyx, затем выберите отправителя `telnyx`:

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyx должен знать, с какого номера отправлять сообщение. Задайте `SMS_FROM`, `TELNYX_MESSAGING_PROFILE_ID` или обе переменные. Если задан только профиль обмена сообщениями, Telnyx выберет номер из пула номеров этого профиля.

Отправка считается успешной, как только Telnyx принимает сообщение, но оператор связи всё ещё может отказать в доставке. Например, операторы США блокируют сообщения с номеров, которые не зарегистрированы в 10DLC. О таких сбоях можно узнать в личном кабинете Telnyx. Laravel в этих случаях ошибку не возвращает.

<a name="phone-numbers"></a>
#### Номера телефонов

Сохраняйте номера телефонов пользователей со знаком `+` и кодом страны, как в `+15555550123`. Без них Laravel не сможет определить страну номера и отправить сообщение. При этом формат остальной части номера не важен — подойдёт, например, `+1 (555) 555-0123`.

Когда пользователь сохраняет свой номер, `sms.Normalize` возвращает номер в формате для хранения или ошибку, если номер недействителен. По ошибке можно подсказать пользователю, что исправить:

```go
phone, err := sms.Normalize(form.Phone)
if err != nil {
	return web.Invalid(
		"phone",
		"Enter your phone number with its country code, such as +1 555 555 0123.",
	)
}
```

<a name="sending-a-text-without-a-notification"></a>
### Отправка SMS без уведомления

Для некоторых SMS уведомление не нужно. Например, код входа всегда отправляется только на один телефон. Передайте номер в `sms.To`, затем вызовите `Send` или `Queue`:

```go
err := sms.To("+15555550123").Send(r, "Your sign-in code is 913642.")

err = sms.To("+15555550123").Queue(r, "Your order shipped.")
```

При отправке через queue SMS шифруется ключом приложения, поэтому так можно отправлять коды входа. Как и любой job, SMS отправляется в queue только после commit текущей [транзакции базы данных](queues.md#jobs-and-database-transactions). При откате SMS отбрасывается. При повторной попытке клиент не получит второе SMS, поскольку при каждой попытке Telnyx получает один и тот же ключ идемпотентности.

Чтобы отправлять SMS из другого аккаунта Telnyx или через другой профиль обмена сообщениями, добавьте именованного отправителя в [функции `Configure`](configuration.md#changing-laravels-configuration) в опциях приложения в `bootstrap/app.go`:

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.SMS.Senders = map[string]config.Telnyx{
		"alerts": {
			Key:                env.String("TELNYX_ALERTS_KEY"),
			MessagingProfileID: "40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61",
			From:               "+15555550150",
		},
	}
}
```

Для сообщений этого отправителя номер из поля `From` имеет приоритет над `SMS_FROM`. Если поле пустое, используется `SMS_FROM`. Номер, указанный в самом сообщении, имеет приоритет над обоими.

Затем укажите имя отправителя при отправке SMS. В уведомлении для этого задайте поле `Sender` у `sms.Text`:

```go
err := sms.Use("alerts").To("+15555550123").Send(ctx, "The deploy finished.")
```

В тестах `smstest.New` устанавливает fake, который записывает эти SMS вместо отправки:

```go
texts := smstest.New(client)

client.Post(fmt.Sprintf("/orders/%d/ship", order.ID), nil).AssertRedirectBack()

texts.AssertSent(func(message sms.Message) bool {
	return message.To == "+15555550123" && strings.Contains(message.Text, "has shipped")
})
```

Для SMS, которые вы ставите в queue, используйте `AssertQueued`. Чтобы проверить, что ни одно сообщение не отправили и не поставили в queue, используйте `AssertNothingSent`.

<a name="slack-notifications"></a>
## Уведомления в Slack

Многие команды уже следят в Slack за deploy, платежами и оповещениями о работе систем, поэтому туда удобно отправлять уведомления. Laravel отправляет их в виде сообщений [Block Kit](https://docs.slack.dev/block-kit) с секциями, полями, изображениями и интерактивными кнопками. При нажатии на кнопку выполняется код вашего приложения. Например, можно вернуть платёж по счёту прямо из уведомления об оплате.

Сообщение для Slack — это значение типа `slack.Message` в поле `Channels` уведомления. Такие сообщения обычно адресуют всей команде через её канал, поэтому в этом примере получатель — `*models.Team`:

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

Перед отправкой [настройте приложение Slack](#setting-up-a-slack-app) и укажите Laravel, [в какой канал отправлять сообщения каждой команды](#routing-slack-notifications).

<a name="setting-up-a-slack-app"></a>
### Настройка приложения Slack

Приложение Slack выступает ботом, который публикует ваши сообщения. Укажите его token в `SLACK_BOT_TOKEN`. Чтобы публиковать сообщения в своём рабочем пространстве Slack, например оповещения для своей команды, выполните следующие шаги:

1. Откройте [Your Apps](https://api.slack.com/apps), выберите **Create New App**, затем **From scratch**. Задайте имя приложения и выберите своё рабочее пространство.
2. Откройте **OAuth & Permissions**. В разделе **Bot Token Scopes** добавьте `chat:write`.
3. Выберите **Install to Workspace**, затем **Allow**.
4. Скопируйте значение **Bot User OAuth Token**, которое начинается с `xoxb-`, в `SLACK_BOT_TOKEN`.
5. Пригласите приложение в каждый канал, где оно будет публиковать сообщения. Для этого введите в канале `/invite @YourApp`.

Чтобы публиковать сообщения в любом публичном канале без приглашения, добавьте также разрешение `chat:write.public`. В закрытые каналы приложение нужно приглашать всегда.

Если в сообщениях есть кнопки или меню, задайте также `SLACK_SIGNING_SECRET` для [приёма действий пользователей](#receiving-interactions). Если вы публикуете сообщения только в рабочих пространствах клиентов, не задавайте `SLACK_BOT_TOKEN` и следуйте инструкциям по [публикации в рабочих пространствах пользователей](#posting-to-your-users-workspaces).

<a name="routing-slack-notifications"></a>
### Маршрутизация уведомлений в Slack

Метод `SlackRoute` возвращает для получателя `slack.Route`, который определяет, куда отправлять его сообщения в Slack. Допустим, в таблице команд есть столбец `slack_channel_id`. У команд, которые ещё не выбрали канал, этот столбец пуст:

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

В поле `Channel` маршрута укажите ID канала (`C0123ABCDEF`) или его имя (`#ops`). Лучше указывать ID: он продолжит работать, даже если канал переименуют. ID указан внизу сведений о канале в Slack. Если указать ID пользователя, например `U0123ABCDEF`, сообщение попадёт в его личную переписку с приложением. Для этого сначала включите **Messages Tab** в разделе **App Home** настроек приложения Slack.

Чтобы обойтись без token бота, укажите в поле `Webhook` маршрута URL [входящего webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks) Slack. Тогда клиент сможет вставить URL webhook в настройки уведомлений. Каждый webhook публикует сообщения в одном канале, выбранном при его создании, и всегда использует имя и значок вашего приложения.

<a name="writing-slack-messages"></a>
### Создание сообщений для Slack

В каждом сообщении есть обычный текст. Если в сообщении есть ещё и блоки, Slack показывает этот текст в уведомлениях на компьютере и телефоне и передаёт его программам чтения с экрана. Поэтому текст должен передавать тот же смысл, что и блоки:

```go
message := slack.Message{Text: "Invoice #42 was paid by Taylor"}
```

<a name="blocks"></a>
#### Блоки

Для простого оповещения достаточно строки текста, но сложные сообщения удобнее структурировать. Сообщения Slack можно собрать из блоков: заголовков, секций, изображений и рядов кнопок. Например, в сообщении об оплате счёта можно показать рядом сумму и тариф, а под ними разместить кнопку для просмотра счёта:

![Сообщение Slack об оплате счёта с полями суммы и тарифа и кнопками для просмотра счёта и перехода к управлению платежами](images/slack-invoice-paid.webp)

Чтобы добавить блоки в сообщение, перечислите их в поле `Blocks`. Slack показывает их сверху вниз в указанном порядке:

```go
message := slack.Message{
	Text: "Invoice #42 was paid",
	Blocks: []slack.Block{
		slack.Header{Text: "Invoice paid"},
		slack.Section{
			Text: "Taylor paid invoice *#42*.",
			Fields: []slack.Field{
				{Label: "Amount", Value: "$1,200"},
				{Label: "Plan", Value: "Pro"},
			},
			Accessory: slack.Image{URL: "https://example.com/avatars/taylor.png", AltText: "Taylor"},
		},
		slack.Divider{},
		slack.Image{URL: "https://example.com/charts/revenue.png", AltText: "Revenue this month"},
		slack.Actions{Elements: []slack.Element{
			slack.Button{
				Label: "View invoice",
				URL:   "https://example.com/invoices/42",
				Style: slack.Primary,
			},
			slack.Button{Label: "Billing", URL: "https://example.com/billing"},
		}},
		slack.Context{Elements: []slack.ContextElement{slack.Markdown("Sent by Example")}},
	},
}
```

| Блок | Что добавляет |
| --- | --- |
| `slack.Header` | Обычный текст крупным жирным шрифтом |
| `slack.Section` | Текст в Markdown, до десяти полей в двух столбцах и один дополнительный элемент: кнопку, меню или изображение |
| `slack.Divider` | Линию между блоками |
| `slack.Image` | Изображение |
| `slack.Actions` | Кнопки и меню в одном ряду |
| `slack.Context` | Текст мелким шрифтом и изображения, например `slack.Image` рядом с `slack.Markdown("Deployed by Taylor")` |
| `slack.JSONBlock` | Любой [блок Block Kit](https://docs.slack.dev/reference/block-kit/blocks) в формате JSON, который принимает Slack. Подходит для блоков, для которых здесь нет отдельного типа, например `rich_text` |

Кнопка `slack.Button` с полем `URL` открывает указанный URL, а с полем `Action` запускает [интерактивное действие](#writing-actions). Задайте `Style: slack.Primary` для зелёной кнопки или `slack.Danger` для красной. Чтобы перед выполнением действия запросить подтверждение, задайте `Confirm: &slack.Confirm{Text: "Refund $1,200?"}`.

> [!NOTE]
> Чтобы проверить, как выглядит сообщение, выведите ссылку, которую возвращает `message.BuilderURL()`. Она открывает Block Kit Builder от Slack с уже загруженными блоками вашего сообщения.

<a name="text-and-escaping"></a>
#### Текст и экранирование

Slack воспринимает `&`, `<` и `>` как знаки разметки. Например, `<!channel>` оповещает весь канал, а `<https://example.com|click>` обозначает ссылку. Текст сообщения, текст секции и её поля имеют тип `slack.Markdown`. Laravel отправляет их как есть, поэтому в тексте, который вы пишете в коде, можно использовать разметку Slack, например `*bold*`, `_italic_` и `` `code` ``.

Текст из других источников, например имя клиента, нужно экранировать. Тогда клиент с именем `<!channel>` не сможет оповестить весь канал. Go не позволяет присвоить переменную типа `string` полю типа `slack.Markdown`, поэтому формируйте разметку с помощью этих функций:

| Функция | Что возвращает |
| --- | --- |
| `slack.Markdownf("*%s* paid", name)` | Markdown, отформатированный по правилам `fmt.Sprintf`. Каждый аргумент экранируется, если его тип отличается от `slack.Markdown` |
| `slack.Escape(text)` | Текст с экранированными символами `&`, `<` и `>` |
| `slack.Mention(userID)` | Упоминание, которое оповещает пользователя, например `<@U0123ABCDEF>` |
| `slack.Link(url, label)` | Ссылку с экранированным текстом |
| `slack.Date(t)` | Дату и время, которые каждый читатель видит в своём часовом поясе |

Объединяйте результаты этих функций с помощью `Markdownf`. Они уже имеют тип `slack.Markdown`, поэтому функция оставит их как есть:

```go
text := slack.Markdownf(
	"%s deployed %s at %s",
	slack.Mention("U0123ABCDEF"),
	slack.Link("https://forge.test", "forge.test"),
	slack.Date(date.Now(ctx)),
)
```

Чтобы отправить разметку, которую вы сами написали, например `<!here>`, преобразуйте константу: `slack.Markdown("<!here> The deploy failed.")`. Никогда не преобразуйте так пользовательский текст.

<a name="message-options"></a>
#### Опции сообщения

Помимо блоков, в сообщении есть поля для ответов в ветках и предпросмотра ссылок. Чтобы ответить в ветке сообщения, укажите его метку времени в `Thread`. Чтобы ответ был виден и в самом канале, задайте `ReplyBroadcast`. Чтобы отключить автоматический предпросмотр в Slack, задайте `HideLinkPreviews` или `HideMediaPreviews`.

Чтобы публиковать сообщение под другим именем или с другим значком, например от имени «Deploy bot» со значком ракеты, задайте `Username` и `IconEmoji` или `IconURL`. Для этих полей нужно разрешение `chat:write.customize`. При отправке через webhook эти поля игнорируются:

```go
message := slack.Message{
	Text:             "Deploy finished.",
	Thread:           "1700000000.000100",
	HideLinkPreviews: true,
	Username:         "Deploy bot",
	IconEmoji:        ":rocket:",
}
```

Slack ограничивает размер сообщения: например, в нём может быть до 50 блоков, а в секции — до 3000 символов текста. Laravel проверяет эти ограничения ещё до отправки, поэтому слишком большое сообщение вызовет ошибку и в тестах.

Если Slack отклоняет сообщение по другой причине, отправка завершается ошибкой Slack, например `channel_not_found` или `not_in_channel`.

<a name="buttons-and-menus"></a>
### Кнопки и меню

В некоторых сообщениях от пользователя ждут ответа. Например, в уведомлении об оплате может быть кнопка **Refund**, а в сообщении об инциденте — меню выбора приоритета. Когда кто-то нажимает кнопку или выбирает пункт меню, Slack отправляет запрос вашему приложению. Laravel проверяет, что запрос подписан Slack, затем выполняет действие кнопки. Действие может обновить сообщение или ответить тому, кто нажал кнопку.

<a name="receiving-interactions"></a>
#### Приём действий пользователей

Endpoint для приёма действий нужен, только если в сообщениях есть кнопки с `Action` или меню. Если вы отправляете только уведомления без обратной связи или кнопки с `URL`, эту настройку можно пропустить.

1. Подключите `slack.Interactions` в `routes/api.go`. На маршрутах этого файла защита от CSRF не применяется:

    ```go
    // routes/api.go
    route.Handle("POST /slack/interactions", slack.Interactions{})
    ```

2. В настройках приложения откройте **Interactivity & Shortcuts** и включите **Interactivity**. В поле **Request URL** укажите URL маршрута, например `https://example.com/api/slack/interactions`. Если включён **Socket Mode**, сначала отключите его в разделе **Settings**: `slack.Interactions` принимает запросы по HTTP.
3. Скопируйте значение **Signing Secret** из раздела **Basic Information** в `SLACK_SIGNING_SECRET`.

Slack ждёт ответ в течение трёх секунд, поэтому `slack.Interactions` ставит каждое действие в queue и отвечает сразу. [Запустите queue worker](queues.md#running-the-worker) или задайте `QUEUE_CONNECTION=sync` в окружении разработки, чтобы выполнять действия во время обработки запроса.

<a name="writing-actions"></a>
#### Создание действий

Действие — это тип, в полях которого хранятся данные действия. Его метод `Handle` получает `ctx` и `*slack.Interaction`. Действие можно объявить рядом с уведомлением, которое формирует кнопку для него. По мере роста приложения действия можно собрать в пакете `actions`.

Допустим, в таблице пользователей есть столбцы `slack_id` и `is_admin`, а в таблице счетов — столбец `refunded_at`, допускающий NULL. Это действие возвращает платёж по счёту, когда администратор нажимает кнопку:

```go
// actions/refund.go
package actions

import (
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"

	"app/models"
)

type Refund struct {
	InvoiceID int64 `json:"invoice_id"`
}

func (a Refund) Handle(ctx context.Context, interaction *slack.Interaction) error {
	user, err := model.Query[models.User]().WhereEq("slack_id", interaction.UserID).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		return interaction.Reply(ctx, slack.Message{
			Text: "Connect your Slack account to refund invoices.",
		})
	}
	if err != nil {
		return err
	}

	if !user.IsAdmin {
		return interaction.Reply(ctx, slack.Message{Text: "Only admins can refund invoices."})
	}

	_, err = db.Table("invoices").
		WhereEq("id", a.InvoiceID).
		Update(ctx, db.Values{"refunded_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	text := slack.Markdownf("Invoice #%d refunded by %s", a.InvoiceID, slack.Mention(interaction.UserID))

	return interaction.Update(ctx, slack.Message{Text: text})
}
```

В опциях приложения в `bootstrap/app.go` укажите по одному значению каждого типа действия. Тогда queue worker сможет найти действие, когда Slack пришлёт его обратно. Если тип действия не указан, нажатие кнопки ничего не сделает:

```go
SlackActions: []slack.Action{actions.Refund{}},
```

Укажите действие в кнопке. Slack будет присылать его при каждом нажатии:

```go
slack.Button{
	Label:   "Refund",
	Action:  actions.Refund{InvoiceID: 42},
	Style:   slack.Danger,
	Confirm: &slack.Confirm{Text: "Refund $1,200?"},
}
```

Если метод `Handle` возвращает `error`, job этого действия завершается ошибкой, как и любой другой job.

Поля действия хранятся в сообщении в формате JSON. Поэтому храните в полях только ID, а остальное загружайте в `Handle`. Никто не может изменить поля, поскольку Slack подписывает каждый запрос. При этом нажать кнопку может любой, кто видит сообщение. Всегда проверяйте в `Handle`, вправе ли нажавший выполнить это действие, как делает `Refund` в примере выше.

Действия выполняются как [job в queue](queues.md), поэтому у действия может быть такой же метод `JobOptions`, как у [других job](queues.md#job-options). Например, так можно задать для него отдельную queue и несколько попыток:

```go
func (Refund) JobOptions() queue.Options {
	return queue.Options{Queue: "slack", Tries: 3}
}
```

При каждом нажатии Slack также присылает имя действия. По умолчанию оно состоит из пути к пакету и имени типа, например `app/actions.Refund`. Если переместить или переименовать тип, кнопки в уже отправленных сообщениях перестанут работать. Прежде чем переименовать действие, добавьте ему метод `ActionName`, который возвращает прежнее имя. Например, если вы переименовываете `Refund` в `IssueRefund`:

```go
func (IssueRefund) ActionName() string { return "app/actions.Refund" }
```

> [!NOTE]
> Чтобы заполнить `slack_id` у пользователя, большинство приложений ищут его по адресу электронной почты через метод [`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) в Slack Web API и сохраняют ID у пользователя. Для этого боту нужно разрешение `users:read.email`. Либо приложение сохраняет ID, когда пользователь подключает аккаунт Slack через OAuth.

<a name="replying-to-the-user"></a>
#### Ответ пользователю

После нажатия кнопки пользователю нужно сообщить, что произошло. В примере выше действие `Refund` делает это двумя способами. Если пользователь не вправе вернуть платёж по счёту, действие вызывает `Reply`. Это сообщение видит только пользователь. Если возврат прошёл, действие вызывает `Update`. Исходное сообщение вместе с кнопкой заменяется, и результат виден всему каналу.

Действие `Refund` передаёт обоим методам только текст, но `slack.Message` может содержать и блоки:

```go
err := interaction.Update(ctx, slack.Message{
	Text:   "Invoice #42 refunded",
	Blocks: []slack.Block{slack.Section{Text: "Invoice *#42* has been refunded."}},
})
```

Чтобы удалить исходное сообщение, вызовите `interaction.Delete(ctx)`. Slack принимает до пяти ответов на каждое нажатие в течение 30 минут. Позже отправьте новое уведомление.

<a name="menus"></a>
#### Меню

Чтобы предложить несколько вариантов на выбор, добавьте меню в блок `Actions` или поместите его рядом с текстом секции в поле `Accessory`. Элемент `slack.Select` показывает раскрывающийся список, в котором может быть до 100 пунктов. У каждого пункта есть действие, которое выполняется при его выборе. Допустим, в вашем приложении определено действие `SetPriority` с полями `IncidentID` и `Level`:

```go
priority := slack.Select{Placeholder: "Set priority", Options: []slack.Option{
	{Label: "Low", Action: actions.SetPriority{IncidentID: 7, Level: "low"}},
	{Label: "High", Action: actions.SetPriority{IncidentID: 7, Level: "high"}},
}}

message := slack.Message{
	Text:   "Incident #7 opened",
	Blocks: []slack.Block{slack.Actions{Elements: []slack.Element{priority}}},
}
```

В Slack есть и другие меню:

| Меню | Что показывает |
| --- | --- |
| `slack.Overflow` | Компактную кнопку «⋯», которая открывает меню из не более чем пяти пунктов. Задайте их в `Options` так же, как у `Select` |
| `slack.UsersSelect` | Пользователей рабочего пространства. ID выбранного пользователя читайте из `interaction.SelectedUser` в `Handle`. |
| `slack.ConversationsSelect` | Каналы и беседы рабочего пространства. ID выбранного канала или беседы читайте из `interaction.SelectedConversation` в `Handle`. |

У `UsersSelect` и `ConversationsSelect` задаётся одно действие `Action`. Оно выполняется, когда пользователь выбирает пункт.

<a name="posting-to-your-users-workspaces"></a>
### Публикация в рабочих пространствах пользователей

Если платформа отправляет уведомления клиентам, например публикует сообщения о deploy в канале каждой команды, её приложение Slack должно быть установлено в рабочем пространстве каждого клиента. Клиент добавляет приложение через OAuth в Slack, и ваша платформа получает token бота для рабочего пространства этого клиента.

<a name="distributing-your-app"></a>
#### Распространение приложения

1. В настройках приложения откройте **OAuth & Permissions**. В разделе **Redirect URLs** добавьте URL для callback, например `https://example.com/slack/callback`. URL должен использовать HTTPS.
2. Добавьте разрешения для token бота, которые нужны вашему приложению, например `chat:write` и `incoming-webhook`. Если запрошено разрешение `incoming-webhook`, при добавлении приложения пользователь выбирает канал на экране согласия Slack.
3. Откройте **Manage Distribution** и включите публичное распространение. После этого приложение можно добавлять в другие рабочие пространства без публикации в Slack Marketplace.
4. Скопируйте значения **Client ID** и **Client Secret** из раздела **Basic Information** и добавьте их в файл `.env`:

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravel считывает оба значения, а функции `slack` из следующего раздела используют их. Передавать эти значения из кода приложения не нужно.

<a name="adding-the-app-to-a-workspace"></a>
#### Добавление приложения в рабочее пространство

Приложение добавляют через два обработчика. Первый перенаправляет клиента в Slack, второй принимает клиента при возврате из Slack. Первый сохраняет случайное значение `state` в [сессии](session.md), а второй проверяет это значение, чтобы другой сайт не смог привязать своё рабочее пространство к команде вашего клиента.

Допустим, в таблице пользователей есть столбец `team_id`, а в таблице команд — столбец `slack_channel_id` и столбец `slack_bot_token` типа `text`, допускающий NULL. Любой, у кого есть token бота, может публиковать сообщения от имени вашего приложения в рабочем пространстве клиента, поэтому [зашифруйте этот столбец](encryption.md#encrypting-model-columns):

```go
// models/team.go
type Team struct {
	ID             int64                    `json:"id"`
	Name           string                   `json:"name"`
	SlackChannelID string                   `json:"slack_channel_id"`
	SlackBotToken  *crypt.Encrypted[string] `json:"-"`
	CreatedAt      time.Time                `json:"created_at"`
	UpdatedAt      time.Time                `json:"updated_at"`
}
```

Функция `slack.AuthorizeURL` возвращает URL экрана согласия Slack с ID клиента OAuth, запрошенными разрешениями и значением state. Когда клиент разрешит установку приложения, `slack.Install` обменяет код, полученный от Slack, на token бота для рабочего пространства и данные о выбранном канале. Callback сохраняет оба значения в записи команды:

```go
// handlers/slackapp/slackapp.go
package slackapp

import (
	"crypto/rand"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"
	"go.laravel.com/web"

	"app/models"
)

func Connect(r *web.Request) *web.Response {
	state := rand.Text()

	r.Session().Put("slack.state", state)

	return web.Redirect(slack.AuthorizeURL(r, state, "chat:write", "incoming-webhook"))
}

func Callback(r *web.Request) *web.Response {
	var params struct {
		State string `json:"state"`
		Code  string `json:"code"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	state, _ := r.Session().Pull[string]("slack.state")
	if state == "" || state != params.State {
		return web.Abort(http.StatusForbidden)
	}

	if params.Code == "" {
		return web.Abort(http.StatusBadRequest)
	}

	installation, err := slack.Install(r, params.Code)
	if err != nil {
		return web.Fail(err)
	}

	team, err := model.Find[models.Team](r, r.User[models.User]().TeamID)
	if err != nil {
		return web.Fail(err)
	}

	err = model.Update(r, &team, db.Values{
		"slack_channel_id": installation.Webhook.ChannelID,
		"slack_bot_token":  installation.BotToken,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings/notifications")
}
```

Если клиент отменяет установку, Slack перенаправляет его обратно с параметром запроса `error` вместо `code`, поэтому callback отвечает кодом `400`.

Зарегистрируйте оба обработчика в `routes/web.go` для аутентифицированных пользователей, чтобы применялся middleware сессии:

```go
// routes/web.go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/slack/connect", slackapp.Connect)
	route.Get("/slack/callback", slackapp.Callback)
})
```

Затем добавьте на страницу настроек команды кнопку **Add to Slack**, которая ведёт на первый маршрут:

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### Маршрутизация через установленное приложение

Когда команда подключит своё рабочее пространство, обновите её метод `SlackRoute`. Чтобы публиковать уведомления, он должен использовать token бота этой команды вместо `SLACK_BOT_TOKEN`. Поле `SlackBotToken` имеет тип `crypt.Encrypted[string]`, поэтому Laravel расшифровывает его при загрузке модели. Значение `Value` можно передать в поле `Token` маршрута:

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	if t.SlackBotToken == nil || t.SlackChannelID == "" {
		return slack.Route{}
	}

	return slack.Route{Channel: t.SlackChannelID, Token: t.SlackBotToken.Value}
}
```

Если команда ещё не добавила приложение, она получит пустой маршрут, поэтому сообщения в Slack ей отправляться не будут.

Позже команда может захотеть получать сообщения в другом канале — например, выбранном на вашей странице настроек. Сохраните ID нового канала в `slack_channel_id` и попросите команду пригласить приложение в этот канал командой `/invite @YourApp`. Для публичного канала приглашение не требуется, если у приложения есть разрешение `chat:write.public`.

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

Функция получает `notificationtest.Sent`. В поле `Notification` хранится исходное уведомление. По полю `Queued` можно узнать, поставили уведомление в queue или отправили сразу. Сообщения для отдельных каналов также доступны. Как их получить, показано ниже.

Assertion у fake принимают тип уведомления. Методам `AssertSent` и `AssertSentTo` также можно передать функции, которые принимают каждую запись `notificationtest.Sent`. Если передать такую функцию, Go выведет тип уведомления из её сигнатуры, как в примере выше. Если функции нет, укажите тип явно: `sent.AssertSentTo[notifications.InvoicePaid](&customer)`.

Вот assertion у fake. Они учитывают уведомления, отправленные сразу и поставленные в queue:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `AssertSent[T](match...)` | Уведомление типа `T` хотя бы один раз отправили или поставили в queue. Если передан `match`, уведомление должно удовлетворять условию |
| `AssertSentTo[T](notifiable, match...)` | Для этого получателя отправили или поставили в queue уведомление типа `T`. Если передан `match`, уведомление должно удовлетворять условию |
| `AssertNotSentTo[T](notifiable)` | Для этого получателя не отправляли и не ставили в queue ни одного уведомления типа `T` |
| `AssertSentTimes[T](count)` | У уведомлений типа `T` было ровно `count` получателей |
| `AssertNotSent[T]()` | Ни одного уведомления типа `T` не отправляли и не ставили в queue |
| `AssertNothingSent()` | Ни одного уведомления не отправляли и не ставили в queue |
| `Sent[T]()` | Все записи `notificationtest.Sent` типа `T` вместе с уведомлениями в порядке записи |

Fake различает получателей по адресу и маршрутам, поэтому `customer` из теста совпадает с пользователем, которого загрузил обработчик. Вместо того чтобы ставить уведомление в queue, fake создаёт запись, поэтому для теста не нужен worker. Если уведомление поставили в queue внутри транзакции, запись появится при commit транзакции.

Пока включён fake для уведомлений, уведомления не доходят до [fake для почты](mail.md#testing) и [fake для SMS](#sending-a-text-without-a-notification). Если fake для уведомлений выключен, эти fake записывают сообщения из уведомлений вместе с остальными письмами и SMS.

<a name="testing-mail-notifications"></a>
### Почтовые уведомления

Чтобы проверить письмо, которое получил пользователь, прочитайте его после рендеринга из поля `Mail` или вызовите `Mailable`, чтобы получить mailable, который его сформировал. Если пользователь не получил письма, в поле `Mail` будет `nil`:

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	if paid.Mail == nil {
		return false
	}
	email, ok := paid.Mailable[mails.InvoicePaidEmail]()

	return ok &&
		paid.Mail.Subject == fmt.Sprintf("Invoice #%d is paid", invoice.ID) &&
		email.Name == customer.Name
})
```

<a name="testing-sms-notifications"></a>
### SMS-уведомления

Чтобы проверить SMS, вызовите `Message` с типом `sms.Text`. У пользователя в тесте должен быть номер телефона. Иначе Laravel пропустит SMS, а `Message` вернёт `false`:

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	text, ok := paid.Message[sms.Text]()

	return ok && strings.Contains(text.Body, "Thanks!")
})
```

<a name="testing-slack-notifications"></a>
### Уведомления в Slack

Чтобы проверить сообщение для Slack, вызовите `Message` с типом `slack.Message` и прочитайте поле `Text` или `Blocks`. В этом примере `team` — это `models.Team` с заполненным полем `SlackChannelID`:

```go
sent.AssertSentTo(&team, func(paid notificationtest.Sent[notifications.TeamInvoicePaid]) bool {
	message, ok := paid.Message[slack.Message]()

	return ok && strings.Contains(string(message.Text), fmt.Sprintf("Invoice #%d", invoice.ID))
})
```

Чтобы проверить JSON, который получает Slack, установите fake для [HTTP-клиента](http-client.md#testing) вместо fake для уведомлений и прочитайте тело запроса к `slack.com/api/chat.postMessage`.

Чтобы проверить действие, вызовите его метод `Handle` со своим `Interaction`. При этом `slacktest.Fake` записывает ответ действия вместо отправки в Slack и задаёт в поле `Response` значение `slack.Replied`, `slack.Updated` или `slack.Deleted`. Например, этот тест проверяет, что действие [`Refund`](#writing-actions) отказывает пользователю без прав администратора:

```go
func TestOnlyAdminsCanRefundInvoices(t *testing.T) {
	client := tests.New(t)
	posts := slacktest.New(client)

	// Create a user who isn't an admin, with the Slack ID U0123ABCDEF...

	interaction := &slack.Interaction{UserID: "U0123ABCDEF", ChannelID: "C0123ABCDEF"}

	err := actions.Refund{InvoiceID: 42}.Handle(client.Context(), interaction)
	if err != nil {
		t.Fatal(err)
	}

	posts.AssertSent(func(post slack.Post) bool {
		return post.Response == slack.Replied && post.Message.Text == "Only admins can refund invoices."
	})
}
```

<a name="testing-package-channels"></a>
### Каналы из пакетов

Сообщения для каналов из пакетов проверяются так же. Вызовите `Message` с типом сообщения, который определён в пакете:

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	message, ok := paid.Message[discord.Message]()

	return ok && strings.Contains(message.Content, fmt.Sprintf("Invoice #%d", invoice.ID))
})
```
