# Slack

- [Введение](#introduction)
- [Настройка приложения Slack](#setting-up-a-slack-app)
- [Маршрутизация уведомлений](#routing-notifications)
    - [Отправка сообщений в своё рабочее пространство](#posting-to-your-own-workspace)
    - [Отправка сообщений в рабочие пространства пользователей](#posting-to-your-users-workspaces)
- [Составление сообщений](#writing-messages)
    - [Текст и экранирование](#text-and-escaping)
    - [Блоки](#blocks)
    - [Параметры сообщения](#message-options)
    - [Лимиты Slack](#slacks-limits)
- [Кнопки и меню](#buttons-and-menus)
    - [Приём запросов о взаимодействии](#receiving-interactions)
    - [Создание действий](#writing-actions)
    - [Меню](#menus)
    - [Ответ пользователю](#replying-to-the-user)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Многие команды уже следят в Slack за deploy, платежами и оповещениями о работе систем, поэтому туда удобно отправлять уведомления. Laravel может отправлять [уведомления](notifications.md) в Slack в виде сообщений [Block Kit](https://docs.slack.dev/block-kit) с секциями, полями, изображениями и интерактивными кнопками. При нажатии на кнопку выполняется код вашего приложения. Например, из уведомления о платеже можно вернуть деньги по счёту.

Допустим, в приложении есть модель `Team`. В примере ниже уведомление сообщает команде о завершении deploy её сайта.

```go
// notifications/deployed.go
package notifications

import (
	"context"

	"go.laravel.com/notification"
	"go.laravel.com/slack"

	"app/models"
)

type Deployed struct {
	Site   string
	Commit string
	URL    string
}

func (n Deployed) Messages(ctx context.Context, team *models.Team) (notification.Messages, error) {
	return notification.Messages{
		Channels: []any{slack.Message{
			Text: slack.Markdownf("%s was deployed", n.Site),
			Blocks: []slack.Block{
				slack.Header{Text: "Deployment finished"},
				slack.Section{Text: slack.Markdownf("Deployed `%s` to *%s*.", n.Commit, n.Site)},
				slack.Actions{Elements: []slack.Element{
					slack.Button{Label: "View deployment", URL: n.URL, Style: slack.Primary},
				}},
			},
		}},
	}, nil
}
```

Отправьте уведомление вызовом `notification.Send(r, deployed, team)`, когда [настроите приложение Slack](#setting-up-a-slack-app) и зададите для команды [маршрут доставки в Slack](#routing-notifications).

<a name="setting-up-a-slack-app"></a>
## Настройка приложения Slack

Чтобы отправлять сообщения в Slack, создайте приложение Slack. Это и есть бот, который будет отправлять ваши сообщения. Укажите его token в `SLACK_BOT_TOKEN`. Чтобы отправлять сообщения в своё рабочее пространство, например оповещения для своей команды, выполните следующие шаги.

1. Откройте [Your Apps](https://api.slack.com/apps), выберите **Create New App**, затем **From scratch**. Назовите приложение и выберите своё рабочее пространство.
2. Откройте **OAuth & Permissions**. В разделе **Bot Token Scopes** добавьте `chat:write`.
3. Нажмите **Install to Workspace**, затем **Allow**.
4. Скопируйте значение **Bot User OAuth Token**, которое начинается с `xoxb-`, в `SLACK_BOT_TOKEN`.
5. Пригласите приложение в каждый канал, куда оно будет отправлять сообщения. Для этого введите `/invite @YourApp` в нужном канале.

Чтобы отправлять сообщения в любой открытый канал без приглашения, добавьте также разрешение `chat:write.public`. В закрытые каналы приложение нужно приглашать всегда.

Если в сообщениях есть кнопки или меню, задайте также `SLACK_SIGNING_SECRET` для [приёма запросов о взаимодействии](#receiving-interactions). Если приложение отправляет сообщения только в рабочие пространства клиентов, оно хранит отдельный token для каждого пространства, а переменную `SLACK_BOT_TOKEN` не задаёт. Подробнее об этом в разделе [«Отправка сообщений в рабочие пространства пользователей»](#posting-to-your-users-workspaces).

<a name="routing-notifications"></a>
## Маршрутизация уведомлений

Метод получателя `SlackRoute` возвращает `slack.Route`. Этот маршрут определяет, куда в Slack будут доставляться сообщения для получателя.

<a name="posting-to-your-own-workspace"></a>
### Отправка сообщений в своё рабочее пространство

Допустим, в таблице команд есть столбец `slack_channel_id`. Если команда ещё не выбрала канал, значение в этом столбце пустое.

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

Если `SlackRoute` возвращает маршрут, в котором нет ни канала, ни webhook, получатель не получает сообщений в Slack. В этом примере так происходит, когда команда ещё не выбрала канал.

В поле маршрута `Channel` можно передать ID канала (`C0123ABCDEF`) или его название (`#ops`). Лучше использовать ID, поскольку он продолжит работать и после переименования канала. В Slack ID указан внизу сведений о канале. Если указать ID пользователя, например `U0123ABCDEF`, сообщения будут приходить в личную переписку пользователя с приложением. Для этого включите **Messages Tab** в разделе **App Home** настроек приложения Slack.

Если вам не нужно выбирать каналы во время работы приложения или управлять token бота, уведомления можно направлять через [входящий webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks) Slack. Для этого задайте поле маршрута `Webhook`. Так клиенты смогут вставить URL для webhook в настройки уведомлений, а вы сможете отправлять внутренние оповещения, не задавая `SLACK_BOT_TOKEN`.

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Webhook: t.SlackWebhookURL}
}
```

Каждый входящий webhook привязан к каналу, выбранному при его создании в Slack. Все сообщения Laravel отправляет в этот канал. Входящий webhook не позволяет отправлять сообщения в другие каналы или менять имя и значок отправителя. Это можно делать с помощью token бота.

<a name="posting-to-your-users-workspaces"></a>
### Отправка сообщений в рабочие пространства пользователей

Если платформа рассылает уведомления клиентам, например отправляет сообщения о deploy в канал каждой команды, её приложение должно быть установлено в рабочем пространстве каждого клиента. Клиенты добавляют приложение через OAuth в Slack. Так ваше приложение получает token бота для рабочего пространства каждого клиента.

<a name="distributing-your-app"></a>
#### Распространение приложения

1. В настройках приложения откройте **OAuth & Permissions**. В разделе **Redirect URLs** добавьте URL для callback, например `https://example.com/slack/callback`. Адрес должен использовать HTTPS.
2. Добавьте для token бота разрешения, необходимые приложению, например `chat:write` и `incoming-webhook`. Если задано разрешение `incoming-webhook`, при добавлении приложения пользователь выбирает канал на экране запроса разрешений в Slack.
3. Откройте **Manage Distribution** и включите публичное распространение. Тогда приложение можно будет добавить в другие рабочие пространства без размещения в Slack Marketplace.
4. Скопируйте **Client ID** и **Client Secret** из раздела **Basic Information** и добавьте их в файл `.env`, как показано ниже.

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravel сам считывает оба значения, а функции `slack` из следующего раздела их используют. Передавать эти значения в коде приложения не нужно.

<a name="adding-the-app-to-a-workspace"></a>
#### Добавление приложения в рабочее пространство

Приложение добавляют с помощью двух обработчиков. Первый перенаправляет клиента в Slack, а ко второму Slack перенаправляет клиента обратно. Первый сохраняет случайное значение `state` в [сессии](session.md), а второй проверяет это значение, чтобы другой сайт не смог привязать своё рабочее пространство к команде вашего клиента.

Допустим, у каждого пользователя есть столбец `team_id`, а в таблице команд есть столбец `slack_channel_id` и столбец типа `text` с именем `slack_bot_token`, который допускает NULL. Любой, у кого есть token бота, может отправлять сообщения от имени вашего приложения в рабочем пространстве клиента, поэтому [зашифруйте этот столбец](encryption.md#encrypting-model-columns).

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

`slack.AuthorizeURL` возвращает URL экрана запроса разрешений в Slack с ID клиента OAuth, запрошенными разрешениями и значением state. Когда клиент разрешает доступ приложению, `slack.Install` обменивает полученный от Slack код на token бота для рабочего пространства и данные о выбранном канале. Callback сохраняет token и ID канала в записи команды.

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

Если клиент отменит операцию, Slack перенаправит его обратно с параметром запроса `error` вместо `code`, поэтому callback вернёт `400`.

Зарегистрируйте оба обработчика в `routes/web.go` для аутентифицированных пользователей, чтобы срабатывал middleware для сессии.

```go
// routes/web.go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/slack/connect", slackapp.Connect)
	route.Get("/slack/callback", slackapp.Callback)
})
```

Затем добавьте на страницу настроек команды кнопку **Add to Slack**, которая ведёт на первый маршрут.

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### Маршрутизация в подключённое рабочее пространство

Когда команда подключит своё рабочее пространство, измените её метод `SlackRoute`. Каждое уведомление нужно отправлять с собственным token бота этой команды вместо значения `SLACK_BOT_TOKEN`. У поля `SlackBotToken` тип `crypt.Encrypted[string]`, поэтому Laravel расшифровывает его при загрузке модели. Значение `Value` можно передать в поле маршрута `Token`.

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	if t.SlackBotToken == nil || t.SlackChannelID == "" {
		return slack.Route{}
	}

	return slack.Route{Channel: t.SlackChannelID, Token: t.SlackBotToken.Value}
}
```

Для команды, которая ещё не добавила ваше приложение, маршрут будет пустым, и сообщения в Slack ей не придут.

Команды часто хотят со временем перенести уведомления в другой канал, например выбрав его на странице настроек. Сохраните ID нового канала в `slack_channel_id` и попросите команду пригласить туда приложение командой `/invite @YourApp`. Для открытого канала приглашение не нужно, если у приложения есть разрешение `chat:write.public`.

<a name="writing-messages"></a>
## Составление сообщений

Чтобы отправить уведомление в Slack, добавьте `slack.Message` в его поле `Channels`. Начните с резервного текста сообщения. Slack показывает его в уведомлениях на компьютерах и мобильных устройствах, а программы экранного доступа получают его вместо блоков. Поэтому текст должен соответствовать содержимому блоков.

```go
message := slack.Message{Text: "Invoice #42 was paid by Taylor"}
```

<a name="text-and-escaping"></a>
### Текст и экранирование

Slack воспринимает `&`, `<` и `>` как разметку. Например, `<!channel>` оповещает весь канал, а `<https://example.com|click>` превращается в ссылку. Текст сообщения, текст секции и её поля имеют тип `slack.Markdown`. Laravel отправляет их как есть, поэтому в тексте, который вы пишете в коде, можно использовать разметку Slack, например `*bold*`, `_italic_` и `` `code` ``.

Текст из любых других источников, например имя клиента, нужно экранировать, чтобы клиент, указавший имя `<!channel>`, не смог оповестить весь канал. В Go нельзя присвоить переменную типа `string` полю типа `slack.Markdown`. Чтобы подготовить разметку, используйте следующие функции.

| Функция | Что возвращает |
| --- | --- |
| `slack.Markdownf("*%s* paid", name)` | Текст с разметкой Markdown, отформатированный по правилам `fmt.Sprintf`. Функция экранирует все аргументы, кроме значений типа `slack.Markdown` |
| `slack.Escape(text)` | Текст с экранированными символами `&`, `<` и `>` |
| `slack.Mention(userID)` | Упоминание, которое оповещает пользователя, например `<@U0123ABCDEF>` |
| `slack.Link(url, label)` | Ссылку с экранированным текстом |
| `slack.Date(t)` | Дату и время, которые каждый читатель видит в своём часовом поясе |

Объедините эти значения с помощью `Markdownf`. Функция оставит их как есть, поскольку они уже имеют тип `slack.Markdown`.

```go
text := slack.Markdownf(
	"%s deployed %s at %s",
	slack.Mention("U0123ABCDEF"),
	slack.Link("https://forge.test", "forge.test"),
	slack.Date(date.Now(ctx)),
)
```

Чтобы отправить собственную разметку вроде `<!here>`, преобразуйте константу вызовом `slack.Markdown("<!here> The deploy failed.")`. Никогда не преобразуйте так текст, который ввели пользователи.

<a name="blocks"></a>
### Блоки

![Сообщение в Slack об оплате счёта с полями суммы и тарифа и кнопками для просмотра счёта и перехода в раздел управления оплатой](images/slack-invoice-paid.webp)

Перечислите [элементы Block Kit](https://docs.slack.dev/reference/block-kit/block-elements) в поле сообщения `Blocks` в порядке, в котором они будут показаны сверху вниз.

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
| `slack.Header` | Обычный текст крупным полужирным шрифтом |
| `slack.Section` | Текст с разметкой Markdown, до десяти полей в двух колонках и один дополнительный элемент (кнопку, меню или изображение) |
| `slack.Divider` | Линию между блоками |
| `slack.Image` | Изображение |
| `slack.Actions` | Кнопки и меню в один ряд |
| `slack.Context` | Мелкий текст и изображения, например `slack.Image` рядом с `slack.Markdown("Deployed by Taylor")` |
| `slack.JSONBlock` | Любой блок в формате JSON для Slack. Подходит для блоков, у которых здесь нет своего типа, например `rich_text` |

Кнопка `slack.Button` с полем `URL` открывает указанный URL, а кнопка с полем `Action` запускает [интерактивное действие](#writing-actions). Для зелёной кнопки укажите `Style: slack.Primary`, для красной — `slack.Danger`. Если перед запуском действия нужно получить подтверждение, укажите `Confirm: &slack.Confirm{Text: "Refund $1,200?"}`.

> [!NOTE]
> Чтобы проверить, как выглядит сообщение, пока вы его составляете, выведите ссылку, которую возвращает `message.BuilderURL()`. Она открывает Block Kit Builder от Slack с уже загруженными блоками сообщения.

<a name="message-options"></a>
### Параметры сообщения

Помимо блоков, в сообщении есть поля для веток и предпросмотра ссылок. Чтобы ответить в ветке сообщения, укажите его метку времени в `Thread`. Чтобы ответ был виден ещё и в канале, задайте `ReplyBroadcast`. Чтобы отключить автоматический предпросмотр в Slack, задайте `HideLinkPreviews` или `HideMediaPreviews`.

Чтобы изменить имя отправителя, задайте `Username`, а чтобы изменить значок — `IconEmoji` или `IconURL`. Например, можно отправить сообщение от бота «Deploy bot» со значком ракеты. Для этих полей нужно разрешение `chat:write.customize`. При отправке через webhook эти поля игнорируются.

```go
message := slack.Message{
	Text:             "Deploy finished.",
	Thread:           "1700000000.000100",
	HideLinkPreviews: true,
	Username:         "Deploy bot",
	IconEmoji:        ":rocket:",
}
```

<a name="slacks-limits"></a>
### Лимиты Slack

Slack отклоняет сообщения, которые превышают лимиты Block Kit. Например, в сообщении может быть до 50 блоков, в тексте секции — до 3 000 символов, а в надписи на кнопке — до 75 символов. Laravel проверяет эти лимиты при формировании каждого сообщения, до его отправки. Поэтому превышение лимита обнаружится уже в тестах, до выхода в production.

Если Slack отклоняет сообщение по другой причине, отправка завершается ошибкой Slack, например `channel_not_found` или `not_in_channel`.

<a name="buttons-and-menus"></a>
## Кнопки и меню

Некоторые сообщения предлагают пользователю что-то сделать. Например, в уведомлении о платеже может быть кнопка **Refund**, а в сообщении об инциденте — меню для выбора приоритета. Когда кто-то нажимает кнопку или выбирает пункт меню, Slack отправляет запрос вашему приложению. Laravel проверяет подпись Slack, затем запускает действие кнопки. Действие может обновить сообщение или ответить пользователю.

<a name="receiving-interactions"></a>
### Приём запросов о взаимодействии

Endpoint для таких запросов нужен, только если в сообщениях есть кнопки с `Action` или меню. Если вы отправляете только уведомления без обратной связи или кнопки с `URL`, этот этап можно пропустить.

1. Подключите `slack.Interactions` в `routes/api.go`. На маршрутах из этого файла защита от CSRF не применяется.

    ```go
    // routes/api.go
    route.Handle("POST /slack/interactions", slack.Interactions{})
    ```

2. В настройках приложения откройте **Interactivity & Shortcuts** и включите **Interactivity**. В поле **Request URL** укажите URL маршрута, например `https://example.com/api/slack/interactions`. Если включён **Socket Mode**, сначала выключите его в разделе **Settings**, поскольку `slack.Interactions` принимает запросы по HTTP.
3. Скопируйте **Signing Secret** из раздела **Basic Information** в `SLACK_SIGNING_SECRET`.

Slack ждёт ответа не дольше трёх секунд, поэтому `slack.Interactions` ставит каждое действие в queue и сразу отвечает. [Запустите queue worker](queues.md#running-the-worker) или задайте `QUEUE_CONNECTION=sync` в окружении разработки, чтобы выполнять действия во время обработки запроса.

<a name="writing-actions"></a>
### Создание действий

Каждое действие описывается типом, в полях которого хранятся его данные. Его метод `Handle` получает контекст `ctx` и указатель `*slack.Interaction`. Действие можно объявить рядом с уведомлением, которое выводит кнопку для него. По мере роста приложения действия можно собрать в пакете `actions`.

Допустим, в таблице пользователей есть столбцы `slack_id` и `is_admin`, а в таблице счетов есть столбец `refunded_at`, который допускает NULL. Действие в примере возвращает деньги по счёту, когда администратор нажимает кнопку.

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

В опциях приложения в `bootstrap/app.go` перечислите по одному значению каждого типа действия. Так queue worker сможет найти действие, когда Slack пришлёт его обратно. Если тип действия не указан в списке, при нажатии на кнопку ничего не произойдёт.

```go
SlackActions: []slack.Action{actions.Refund{}},
```

Укажите действие в кнопке. Slack будет присылать его обратно при каждом нажатии.

```go
slack.Button{
	Label:   "Refund",
	Action:  actions.Refund{InvoiceID: 42},
	Style:   slack.Danger,
	Confirm: &slack.Confirm{Text: "Refund $1,200?"},
}
```

Если `Handle` возвращает `error`, связанный с действием job завершается ошибкой, как и любой другой job.

Поля действия хранятся в сообщении в формате JSON. Оставляйте в них только ID, а остальные данные загружайте в `Handle`. Slack подписывает каждый запрос, поэтому поля никто не может изменить. При этом нажать кнопку может любой, кому видно сообщение. Всегда проверяйте в `Handle`, что у пользователя есть право выполнить действие, как в примере с `Refund` выше.

Действия выполняются как [job в queue](queues.md), поэтому у действия может быть такой же метод `JobOptions`, как у [других job](queues.md#job-options). Например, так можно выделить действию отдельную queue и задать несколько попыток.

```go
func (Refund) JobOptions() queue.Options {
	return queue.Options{Queue: "slack", Tries: 3}
}
```

При каждом нажатии Slack также присылает имя действия. По умолчанию оно состоит из пути к пакету и имени типа, например `app/actions.Refund`. Если переместить или переименовать тип, кнопки в уже отправленных сообщениях перестанут работать. Прежде чем переименовать действие, добавьте ему метод `ActionName`, который возвращает прежнее имя. Ниже пример для переименования `Refund` в `IssueRefund`.

```go
func (IssueRefund) ActionName() string { return "app/actions.Refund" }
```

> [!NOTE]
> Чтобы заполнить поле пользователя `slack_id`, большинство приложений ищут ID по адресу электронной почты через метод Slack Web API [`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) и сохраняют его в записи пользователя либо сохраняют ID, когда пользователь связывает свою учётную запись Slack через OAuth. Для запроса к Web API боту нужно разрешение `users:read.email`.

<a name="menus"></a>
### Меню

Меню можно добавить в блок `Actions` или разместить рядом с текстом секции, указав его в поле `Accessory`.

`slack.Select` показывает раскрывающееся меню из не более чем 100 пунктов. У всех пунктов один и тот же тип действия. При выборе пункта запускается его действие. Допустим, в приложении объявлено действие `SetPriority` с полями `IncidentID` и `Level`.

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

Для компактной кнопки «⋯» вместо обычного раскрывающегося меню используйте `slack.Overflow`. В нём может быть до пяти пунктов. Такое меню удобно добавлять в поле `Accessory` секции для второстепенных действий.

```go
menu := slack.Overflow{Options: []slack.Option{
	{Label: "Acknowledge", Action: actions.ManageIncident{IncidentID: 7, Status: "acknowledged"}},
	{Label: "Close", Action: actions.ManageIncident{IncidentID: 7, Status: "closed"}},
}}

section := slack.Section{Text: "Incident *#7*: API latency spike", Accessory: menu}
```

Чтобы можно было выбрать участника рабочего пространства, используйте `slack.UsersSelect` и укажите действие, которое нужно запустить.

```go
assign := slack.UsersSelect{
	Placeholder: "Assign to...",
	Action:      actions.AssignIncident{IncidentID: 7},
}
```

В методе `Handle` прочитайте ID выбранного пользователя в Slack из `interaction.SelectedUser`.

```go
if slackUserID := interaction.SelectedUser; slackUserID != "" {
	// Assign the incident...
}
```

Аналогично `slack.ConversationsSelect` позволяет выбрать канал или беседу в рабочем пространстве. В методе `Handle` ID выбранного канала или беседы доступен в `interaction.SelectedConversation`.

```go
forward := slack.ConversationsSelect{
	Placeholder: "Forward to channel...",
	Action:      actions.ForwardIncident{IncidentID: 7},
}
```

<a name="replying-to-the-user"></a>
### Ответ пользователю

`*slack.Interaction` отправляет ответ по URL, который Slack передаёт при каждом нажатии. Для ответа по этому URL token бота не требуется.

Чтобы отправить сообщение, которое увидит только пользователь, нажавший кнопку или выбравший пункт меню, вызовите `Reply`.

```go
err := interaction.Reply(ctx, slack.Message{Text: "Only admins can refund invoices."})
```

Чтобы заменить сообщение с кнопкой или меню, вызовите `Update`. Оба метода, `Reply` и `Update`, принимают `slack.Message`, поэтому в ответе тоже могут быть блоки.

```go
err := interaction.Update(ctx, slack.Message{
	Text:   "Invoice #42 refunded",
	Blocks: []slack.Block{slack.Section{Text: "Invoice *#42* has been refunded."}},
})
```

Чтобы удалить сообщение целиком, вызовите `Delete`.

```go
err := interaction.Delete(ctx)
```

Slack разрешает отправить до пяти ответов на одно нажатие в течение 30 минут. После этого отправляйте уведомление.

<a name="testing"></a>
## Тестирование

В тестах можно проверять содержимое отправляемых уведомлений Slack без публикации в реальном рабочем пространстве. [Fake для уведомлений](notifications.md#testing) записывает сообщения Slack вместе с сообщениями остальных каналов, а `Message[slack.Message]()` возвращает сформированное сообщение.

```go
package feature_test

import (
	"fmt"
	"strings"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/notificationtest"
	"go.laravel.com/slack"

	"app/models"
	"app/notifications"
	"app/tests"
)

func TestDeployingNotifiesTheTeam(t *testing.T) {
	client := tests.New(t)
	sent := notificationtest.New(client)

	team := &models.Team{Name: "Forge", SlackChannelID: "C0123ABCDEF"}
	if err := model.Create(client.Context(), team); err != nil {
		t.Fatal(err)
	}

	client.Post(fmt.Sprintf("/teams/%d/deployments", team.ID), nil).AssertOK()

	sent.AssertSentTo(team, func(deployed notificationtest.Sent[notifications.Deployed]) bool {
		message, ok := deployed.Message[slack.Message]()

		return ok && strings.Contains(string(message.Text), "was deployed")
	})
}
```

Если сообщение превышает [лимиты Slack](#slacks-limits), тест завершится ошибкой, как и реальная отправка. Чтобы проверить, какой JSON получает Slack, используйте fake для [HTTP-клиента](http-client.md#testing) и прочитайте тело запроса к `slack.com/api/chat.postMessage`.

Чтобы проверить действие, вызовите его метод `Handle` с собственным `Interaction`. `slacktest.Fake` записывает ответ действия без отправки в Slack и присваивает полю ответа `Response` значение `slack.Replied`, `slack.Updated` или `slack.Deleted`. В примере ниже тест проверяет, что действие [`Refund`](#writing-actions) отказывает пользователю без прав администратора.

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
