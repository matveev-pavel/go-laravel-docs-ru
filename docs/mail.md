# Почта

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Mailer](#mailers)
    - [Resend](#resend)
        - [Шаблоны и темы рассылки](#transport-options)
    - [Amazon SES](#amazon-ses)
    - [Переключение на запасной mailer](#failing-over)
    - [Регистрация собственных mailer](#defining-your-own-mailers)
- [Создание mailable](#writing-mailables)
    - [Сообщение](#the-message)
- [Представления писем](#mail-views)
    - [Компоненты писем](#mail-components)
    - [Текстовые версии](#plain-text-versions)
    - [Настройка макета](#customizing-the-layout)
    - [Настройка компонентов](#customizing-the-components)
    - [Предпросмотр писем](#previewing-mail)
- [Отправка писем](#sending-mail)
    - [Получатели](#recipients)
    - [Отправка писем через queue](#queueing-mail)
    - [Отправка в фоне](#sending-in-the-background)
- [Вложения](#attachments)
    - [Встроенные изображения](#inline-images)
- [Трассировка и logging](#tracing-and-logging)
- [Создание транспорта](#writing-a-transport)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Большинство приложений отправляют пользователям письма: подтверждения отправки заказов, ссылки для сброса паролей и другие уведомления. В пакете `mail` каждый вид письма описывается своим mailable. Это тип с методом `Build`, который возвращает сообщение для отправки с почтовым [представлением](views.md) в качестве тела письма. Затем письмо можно отправить через Resend, Amazon SES или [собственный транспорт](#writing-a-transport).

<a name="configuration"></a>
## Конфигурация

В конфигурации почты задаются mailer по умолчанию, отправитель и сами mailer. Для начала задайте в `.env` следующие переменные:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `MAIL_MAILER` | Mailer по умолчанию | `log` |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Отправитель для писем, в которых он не указан | `hello@example.com` с именем из `APP_NAME` |
| `MAIL_QUEUE_CONNECTION`, `MAIL_QUEUE` | Куда попадают [письма, поставленные в queue](#queueing-mail) | Соединение по умолчанию для queue и queue по умолчанию для этого соединения |
| `MAIL_TRIES`, `MAIL_BACKOFF` | Число попыток, которые worker делает для каждого [письма в queue](#queueing-mail), и интервалы между попытками (в секундах, через запятую) | `3` и `10,60` |
| `MAIL_LOGO_URL` | Изображение в [шапке письма](#mail-views) | Изображения нет, поэтому в шапке выводится `APP_NAME` |

<a name="mailers"></a>
### Mailer

Mailer — это способ отправки писем с собственным именем, например через Resend или Amazon SES. Письма отправляются через mailer из `MAIL_MAILER`, если код отправки не указывает другой. В Laravel есть следующие mailer:

| Mailer | Описание |
| --- | --- |
| `resend` | Отправляет письма через [API Resend](#resend). |
| `ses` | Отправляет письма через [Amazon SES](#amazon-ses). |
| `log` | Записывает каждое письмо в log приложения без отправки. |
| `failover` | При [переключении на запасной mailer](#failing-over) перебирает варианты по порядку, пока один из них не отправит письмо. |

По умолчанию используется mailer `log`, поэтому новое приложение не отправляет письма, пока вы не выберете провайдера. Оставьте его для локальной разработки. Данные отправителя и получателей, тему и текстовое тело письма он записывает в log на уровне `info`, а HTML-тело — на уровне `debug`. Так вы можете прочитать письмо, которое отправило бы приложение.

Иногда один вид писем нужно отправлять через другого провайдера. Например, квитанции могут идти через SES, а остальные письма — через Resend. Чтобы отправить отдельное письмо через другой mailer, начните с вызова `mail.Use` с именем нужного mailer вместо `mail.To`:

```go
err := mail.Use("ses").To(customer).Send(r, mails.OrderShipped{Order: order})
```

<a name="resend"></a>
### Resend

Для [Resend](https://resend.com) нужен только ключ API. Это самый простой способ перейти с mailer `log` на отправку писем. Укажите ключ API в `RESEND_API_KEY` и выберите mailer:

```ini
MAIL_MAILER=resend
RESEND_API_KEY=re_123
```

<a name="transport-options"></a>
#### Шаблоны и темы рассылки

В Resend можно хранить оформление письма как размещённый шаблон, а получатели могут отписываться от отдельных тем рассылки. В пакете `mail/resend` обе возможности представлены опциями, которые читает только транспорт `resend`. Укажите их в поле `Options` сообщения:

```go
import (
	"go.laravel.com/mail"
	"go.laravel.com/mail/resend"
)

welcome := mail.Message{
	Subject: "Welcome to Acme",
	Options: []mail.TransportOption{
		resend.Template{
			ID:        "welcome",
			Variables: map[string]any{"CTA_LINK": "https://acme.test/start"},
		},
	},
}

changelog := mail.Message{
	Subject: "What's new in October",
	View:    "mails.changelog",
	Data:    "October",
	Options: []mail.TransportOption{resend.Topic{ID: "product-updates"}},
}
```

Шаблон Resend задаёт тело письма, поэтому в первом сообщении не заданы `View`, `HTML` и `Text`. Другие транспорты игнорируют опции Resend. При отправке такого письма через SES возникнет ошибка, поскольку у письма нет тела.

<a name="amazon-ses"></a>
### Amazon SES

Для отправки через Amazon SES выберите mailer `ses`. Если вы подтвердили домен в регионе, отличном от указанного в `AWS_DEFAULT_REGION`, задайте этот регион в `SES_REGION`. Если задать необязательную переменную `SES_CONFIGURATION_SET`, при отправке каждого письма будет использоваться указанный набор настроек:

```ini
MAIL_MAILER=ses
SES_REGION=eu-west-1
SES_CONFIGURATION_SET=transactional
```

Mailer `ses` читает `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` и `AWS_SESSION_TOKEN`. Если этих переменных нет, он ищет учётные данные так же, как [диск S3](filesystem.md#aws-credentials). Среди источников — профиль из `AWS_PROFILE` и IAM-роль сервера на экземпляре EC2, в задаче ECS или в поде EKS. SES отправляет письма только с адресов и доменов, которые вы подтвердили в этом сервисе.

<a name="failing-over"></a>
### Переключение на запасной mailer

При сбое у провайдера mailer с поддержкой переключения отправит письмо через запасного провайдера. Встроенный mailer `failover` сначала пробует `resend`, затем `ses`. При сбое он записывает предупреждение в log, прежде чем перейти к следующему варианту. Чтобы включить такое переключение, выберите этот mailer по умолчанию:

```ini
MAIL_MAILER=failover
```

Чтобы поменять порядок или использовать другие mailer, перечислите их в нужной последовательности в [функции `configure`](configuration.md#changing-laravels-configuration) в настройках приложения в файле `bootstrap/app.go`:

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Mail.Failover = []string{"ses", "resend"}
}
```

<a name="defining-your-own-mailers"></a>
### Регистрация собственных mailer

Если встроенных mailer недостаточно (например, нужен второй аккаунт Resend для маркетинговых писем), зарегистрируйте новый mailer в функции `Register` в настройках приложения (файл `bootstrap/app.go`). Укажите имя, под которым будете его использовать. Когда код читает учётные данные из `app.Env()`, в тестах учитываются `.env.testing` и `laraveltest.Env`:

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			app.Mailer("marketing", &resend.Transport{
				Key: app.Env().String("RESEND_MARKETING_KEY"),
			})

			return nil
		},
		// ...
	}
}
```

После этого можно отправлять письма через mailer по его имени: `mail.Use("marketing").To(user).Queue(r, mails.Changelog{})`. Чтобы добавить mailer для провайдера, которого нет в Laravel, [напишите свой транспорт](#writing-a-transport).

<a name="writing-mailables"></a>
## Создание mailable

Mailable — это тип, который описывает один вид письма. Такие типы обычно размещают в пакете `mails` приложения. Метод `Build` возвращает `mail.Message` для отправки. Допустим, в приложении есть [модель](models.md) `Order`:

```go
// mails/order_shipped.go
package mails

import (
	"context"
	"fmt"

	"go.laravel.com/mail"

	"app/models"
)

type OrderShipped struct {
	Order models.Order
}

func (m OrderShipped) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Order #%d has shipped", m.Order.ID),
		View:    "mails.order-shipped",
		Data:    m,
	}
}
```

В поле `View` задаётся имя представления письма. Например, `mails.order-shipped` указывает на файл `resources/views/mails/order-shipped.html`. Поле `Data` содержит данные для представления. Если передать сам mailable, представление сможет обращаться к полям по имени, например `{{.Order.ID}}`.

Laravel формирует HTML-тело письма из представления и автоматически создаёт на его основе [текстовую версию](#plain-text-versions). Почтовые клиенты и спам-фильтры получают оба формата, а вам достаточно поддерживать один шаблон.

Код отправки заполняет поля mailable. Laravel вызывает `Build`, когда этот код вызывает `Send` или `Queue`. Чтобы прочитать конфигурацию или сформировать URL, используйте `ctx`, который получает `Build`. URL начинаются со значения `APP_URL`, как и в представлении письма.

В сообщении mailable можно указать собственных получателей и вложения. Например, письмо со счётом всегда отправляется пользователю, для которого этот счёт выписан. Поля `To`, `CC`, `BCC` и `ReplyTo` принимают [адреса](#recipients), а поле `Attachments` — [вложения](#attachments):

```go
type InvoicePaid struct {
	User   models.User
	Number int
	PDF    []byte
}

func (m InvoicePaid) Build(ctx context.Context) mail.Message {
	return mail.Message{
		To:      []mail.Address{m.User.MailAddress()},
		Subject: fmt.Sprintf("Invoice #%d", m.Number),
		View:    "mails.invoice-paid",
		Data:    m,
		Attachments: []mail.Attachment{
			mail.AttachData(m.PDF, fmt.Sprintf("Invoice-%d.pdf", m.Number)),
		},
	}
}
```

<a name="the-message"></a>
### Сообщение

В `mail.Message` хранится вся информация о письме. Каждый mailable заполняет только те поля, которые нужны его письму:

| Поле | Что задаёт |
| --- | --- |
| `From` | Отправителя вместо `MAIL_FROM_ADDRESS` и `MAIL_FROM_NAME`. |
| `ReplyTo` | Адреса для ответов на письмо. |
| `To`, `CC`, `BCC` | Получателей, которые добавляются к указанным в коде отправки. |
| `Subject` | Тему письма. |
| `View` | Имя представления для HTML-тела письма. Текстовое тело формируется из того же представления. |
| `Data` | Данные для `View` и `TextView`. |
| `TextView` | Имя [представления `.txt`](#plain-text-versions) для текстового тела письма вместо автоматически сгенерированного. |
| `HTML` | Готовое HTML-тело, которое вы сформировали сами (например, с помощью рендерера Markdown), для письма без `View`. |
| `Text` | Текстовое тело вместо автоматически сгенерированного. Если задано `Text` и нет `View`, у письма будет только текстовое тело. |
| `Attachments` | [Файлы для вложения](#attachments). |
| `Inline` | [Встроенные изображения](#inline-images) с идентификаторами содержимого. |
| `Headers` | Дополнительные заголовки, например `List-Unsubscribe`. |
| `Tags` | Имена и значения, которые провайдер хранит вместе с письмом для фильтрации и webhook. |
| `Options` | Опции для конкретного провайдера, например [шаблон Resend](#transport-options). |

Тип `mail.Message` тоже является mailable, поэтому для разового письма отдельный тип можно не объявлять. Например, так можно уведомить команду эксплуатации о завершении ночного импорта:

```go
err := mail.To(mail.Addr("ops@example.com")).Send(ctx, mail.Message{
	Subject: "Import finished",
	Text:    "The nightly import finished.",
})
```

<a name="mail-views"></a>
## Представления писем

Представления писем, как и другие [представления](views.md) приложения, — это файлы `html/template` в каталоге `resources/views`. Шаблон `mail::layout` помещает письмо в адаптивный макет Laravel. В макете есть нижний колонтитул и шапка. В шапке показывается логотип или `APP_NAME` со ссылкой на `APP_URL`. Поместите тело письма в блок `content` макета:

```html
<!-- resources/views/mails/order-shipped.html -->

{{template "mail::layout" .}}

{{define "content"}}
<h1>Your order shipped</h1>
<p>
    Thanks for shopping with us! We've packed up order #{{.Order.ID}} and handed it
    to the carrier.
</p>
<p>
    Use the tracking link below for the latest updates. It may take a few hours for
    the first scan to appear.
</p>

{{template "mail::panel" (render "delivery" .)}}

{{template "mail::button" (dict
    "Label" "Track your order"
    "URL" (route "orders.show" "order" .Order.ID)
)}}
{{end}}

{{define "delivery"}}<strong>Estimated delivery</strong><br>{{.Order.ETA}}{{end}}
```

Письма часто отправляются из job или команды, поэтому представления писем формируются без запроса, даже если письмо отправляет обработчик. Функции `route`, `url` и `config` по-прежнему доступны. URL начинаются с `APP_URL`. Вызов функций, которые читают запрос, например `old`, `csrfField` и `session`, приводит к ошибке при формировании письма.

Чтобы показать логотип в шапке, укажите общедоступный URL в `MAIL_LOGO_URL`. Используйте PNG высотой 64 пикселя и шириной до 400 пикселей: Gmail и Outlook не показывают изображения SVG.

<a name="mail-components"></a>
### Компоненты писем

![Письмо об отправке заказа с ожидаемым диапазоном дат доставки и кнопкой «Отследить заказ»](images/mail-order-shipped.webp)

Встроенные почтовые компоненты Laravel придают письмам простой современный вид, который подходит большинству приложений. Вам при этом не нужно вручную верстать HTML для писем и прописывать встроенные стили. Каждый компонент принимает одно значение. Как показано выше, настройки кнопки передаются через `dict`, а собственный блок для компонента, который оборачивает содержимое, — через `render`:

| Компонент | Что показывает |
| --- | --- |
| `{{template "mail::button" (dict "Label" "Pay" "URL" .URL)}}` | Ссылку в виде чёрной кнопки. Если добавить `"Secondary" true`, кнопка станет белой с рамкой. Для выравнивания по центру или по правому краю добавьте `"Align" "center"` или `"Align" "right"`. |
| `{{template "mail::panel" (render "eta" .)}}` | Отдельный блок, который выделяет содержимое. |
| `{{template "mail::table" (render "items" .)}}` | Обёртку для HTML-элемента `<table>`. |
| `{{template "mail::subcopy" (render "link" .)}}` | Мелкий текст под телом письма. Поместите его в блок `subcopy`. |
| `{{template "mail::header"}}` | Строку шапки, которую выводит `mail::layout`. |
| `{{template "mail::footer" "Acme Inc."}}` | Нижний колонтитул, который выводит `mail::layout`. |

Функция `render` выполняет один из блоков `{{define}}` самого представления с переданным значением и возвращает HTML этого блока. Например, внутри блока, который оборачивает компонент таблицы, можно перебрать позиции заказа:

```html
{{template "mail::table" (render "items" .)}}

{{define "items"}}
<table>
<tr><th>Item</th><th>Qty</th><th>Amount</th></tr>
{{range .Order.Items}}<tr><td>{{.Name}}</td><td>{{.Qty}}</td><td>{{.Amount}}</td></tr>{{end}}
</table>
{{end}}
```

В `mail::layout` есть следующие блоки:

| Блок | Содержимое | По умолчанию |
| --- | --- | --- |
| `content` | Тело письма | Пусто |
| `subcopy` | Мелкий текст, например URL кнопки | Пусто |
| `header` | Строка шапки | `{{template "mail::header"}}` |
| `footer` | Нижний колонтитул | `© {{config.App.Name}}. All rights reserved.` |
| `head` | Дополнительные теги в `<head>` | Пусто |

Макет читает имя приложения, URL и логотип через `config` (например, `{{config.App.Name}}`). В собственных представлениях писем можно делать то же самое.

<a name="plain-text-versions"></a>
### Текстовые версии

Некоторые пользователи читают письма как обычный текст, а спам-фильтры больше доверяют письмам с текстовым телом. Чтобы получить его для каждого письма, Laravel снова обрабатывает представление, на этот раз с упрощённой разметкой компонентов, и преобразует полученный HTML в обычный текст. Письмо о заказе из примера выше будет выглядеть так:

```text
Acme: https://acme.test

Your order shipped
==================

Thanks for shopping with us! We've packed up order #42 and handed it to the carrier.

Use the tracking link below for the latest updates. It may take a few hours for the first scan to appear.

    Estimated delivery
    November 27–30

Track your order: https://acme.test/orders/42

© Acme. All rights reserved.
```

При втором проходе `isText` имеет истинное значение. В собственных представлениях с его помощью можно исключить разметку, которая не нужна в текстовой версии, например `{{if not isText}}<img src="https://acme.test/images/hero.png" alt="">{{end}}`.

Если вы хотите написать текстовое тело самостоятельно, добавьте представление `.txt` с тем же именем (например, `resources/views/mails/order-shipped.txt`) и задайте для поля `TextView` сообщения значение `mails.order-shipped`. Пакет `text/template` обрабатывает файл без экранирования, поэтому `&` и `<` выводятся как есть:

```text
Your order #{{.Order.ID}} shipped, and arrives {{.Order.ETA}}.

Track it at {{route "orders.show" "order" .Order.ID}}
```

Если представление для текстового тела вообще не нужно, задайте поле `Text` сообщения.

<a name="customizing-the-layout"></a>
### Настройка макета

Чтобы все письма использовали общую шапку, нижний колонтитул или дополнительные стили CSS, создайте собственное базовое представление. Вызовите в нём шаблон `mail::layout` и определите блоки, которые хотите изменить:

```html
<!-- resources/views/mails/base.html -->

{{template "mail::layout" .}}

{{define "footer"}}{{template "mail::footer" (render "preferences" .)}}{{end}}

{{define "preferences"}}Acme Inc. · <a href="{{url "/settings/email"}}">Email preferences</a>{{end}}

{{define "head"}}<style>.content h1 { font-size: 20px; }</style>{{end}}
```

Теперь используйте базовое представление вместо `mail::layout`:

```html
<!-- resources/views/mails/order-shipped.html -->

{{template "mails.base" .}}

{{define "content"}}
<h1>Your order shipped</h1>

{{template "mail::button" (dict
    "Label" "Track your order"
    "URL" (route "orders.show" "order" .Order.ID)
)}}
{{end}}
```

Чтобы изменить блок только для одного письма, определите его в представлении этого письма. Автоматически сгенерированное текстовое тело тоже использует ваши блоки. CSS в блоке `head` позволяет менять оформление заголовков, абзацев, ссылок, списков и таблиц. Цвета компонентов так поменять нельзя: некоторые почтовые клиенты игнорируют блоки `<style>`, поэтому компоненты задают стили прямо в HTML-элементах. Чтобы изменить эти стили, [скопируйте компоненты](#customizing-the-components).

<a name="customizing-the-components"></a>
### Настройка компонентов

Чтобы изменить компоненты или сам макет, скопируйте представление Laravel в `resources/views/vendor/mail/` и отредактируйте копию. Команда `vendor:publish` может скопировать один компонент, например кнопку:

```shell
laravel vendor:publish mail button
```

Запустите команду без имени компонента, чтобы скопировать все компоненты и макет. Laravel будет использовать вашу копию в каждом письме с этим компонентом, включая собственные письма Laravel для сброса пароля и подтверждения адреса. Для компонентов, которые вы не скопировали, Laravel продолжит использовать встроенные представления:

| Представление Laravel | Ваша копия |
| --- | --- |
| `mail::button` | `resources/views/vendor/mail/button.html` |
| `mail::layout` | `resources/views/vendor/mail/layout.html` |

В представлении каждого компонента есть ветка `{{if isText}}`. Она выводит разметку компонента для текстовой версии, например надпись на кнопке и её URL. Сохраните эту ветку при изменении HTML компонента.

<a name="outlook"></a>
> [!NOTE]
> Пакет `html/template` удаляет комментарии HTML, поэтому используйте `{{mso ...}}` для вывода условных комментариев Outlook (`<!--[if mso]>...<![endif]-->`). Функция `mso` выводит разметку без экранирования. Передавайте ей только строковые литералы из самого представления и никогда не передавайте данные пользователя.

<a name="previewing-mail"></a>
### Предпросмотр писем

Пока вы работаете над письмом, его можно посмотреть в браузере без отправки. Функция `mail.Render` возвращает тот же `*mail.Email`, который получил бы транспорт. Можно зарегистрировать маршрут только в локальном окружении и вернуть из него HTML письма:

```go
// handlers/mailpreview/mailpreview.go
package mailpreview

import (
	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/mails"
	"app/models"
)

func OrderShipped(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	email, err := mail.Render(r, mails.OrderShipped{Order: order})
	if err != nil {
		return web.Fail(err)
	}

	return web.HTML(email.HTML)
}
```

<a name="sending-mail"></a>
## Отправка писем

Чтобы отправить mailable, укажите получателей через `mail.To` и вызовите `Queue` или `Send`. В большинстве обработчиков письма лучше ставить в queue. Тогда обработчик вернёт ответ без ожидания почтового провайдера, а queue worker сможет повторить отправку при сбое. Например, этот обработчик отправляет заказ и уведомляет покупателя по почте:

```go
package orders

import (
	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/mails"
	"app/models"
)

func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	customer, err := model.Find[models.User](r, order.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// Ship the order...

	if err := mail.To(customer).Queue(r, mails.OrderShipped{Order: order}); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("orders.show", &order)
}
```

В [job в queue](queues.md), [команде](console.md) или функции, которая вызывается глубже в коде приложения, письмо отправляется так же, как в этом обработчике. Передайте полученный `ctx` вместо `r`.

Оба метода формируют и проверяют письмо, прежде чем вернуть управление. Если представление не удалось обработать, адрес недействителен или получатель не указан, метод вернёт ошибку в месте вызова, прежде чем что-либо попадёт к почтовому провайдеру:

- **`Queue`** ставит готовое письмо в [queue](#queueing-mail) и сразу возвращает управление. Письмо доставляет queue worker. Повторные попытки не теряются при аварийном завершении и deploy.
- **`Send`** отправляет письмо сразу и ждёт ответа провайдера. Если провайдер отклонит письмо, метод вернёт его ошибку. Laravel не повторяет отправку при сбое, поэтому используйте `Send` в команде или в job, который сам повторяет попытки:

```go
err := mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
```

Если получатели уже указаны в сообщении mailable, как в [`InvoicePaid`](#writing-mailables), можно пропустить `mail.To` и передать mailable напрямую в `mail.Queue` или `mail.Send`:

```go
err := mail.Queue(r, mails.InvoicePaid{User: user, Number: 42, PDF: pdf})
```

<a name="recipients"></a>
### Получатели

Методы `To`, `CC` и `BCC` принимают любое число значений с методом `MailAddress`, в том числе значения типа `mail.Address`. Добавьте этот метод модели `User` в файле `models/user.go`, чтобы передавать пользователя напрямую:

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

Добавьте собственный метод `MailAddress` и другим моделям, которые получают почту, например модели команды, которой счета приходят на платёжный адрес. Чтобы явно задать адрес электронной почты, вызовите `mail.Addr(email, name...)`. Эта функция создаёт `mail.Address`. Каждый вызов добавляет получателей и возвращает новый mailer. Вызовы можно выстроить в цепочку, а полученный mailer сохранить для отправки нескольких писем одним и тем же людям:

```go
mail.To(user)
mail.To(mail.Addr("taylor@laravel.com", "Taylor Otwell"))
mail.To(
	mail.Addr("taylor@laravel.com"),
	mail.Addr("james@laravel.com"),
)
mail.To(user).
	CC(mail.Addr("sales@example.com")).
	BCC(mail.Addr("audit@example.com"))
```

Вошедший пользователь представлен указателем `*models.User` с тем же методом, поэтому обработчик может отправить письмо ему напрямую. Допустим, в приложении определён mailable `Welcome`:

```go
func ResendWelcome(r *web.Request) *web.Response {
	if err := mail.To(models.CurrentUser(r)).Queue(r, mails.Welcome{}); err != nil {
		return web.Fail(err)
	}

	return web.Text("We've sent the welcome email again.")
}
```

<a name="queueing-mail"></a>
### Отправка писем через queue

Письмо, поставленное в queue через `Queue`, отправляет [queue worker](queues.md#running-the-worker). Он повторяет попытку, если у провайдера произошёл сбой. Письмо попадает в соединение и queue, указанные в `MAIL_QUEUE_CONNECTION` и `MAIL_QUEUE`. До вызова `Queue` можно отложить отправку и выбрать, куда попадёт job для этого письма. Например, в обработчике `Ship` выше:

```go
err := mail.To(customer).
	Delay(10*time.Minute).
	OnConnection("redis").
	OnQueue("mail").
	Queue(r, mails.OrderShipped{Order: order})
```

На отправку каждого письма из queue у worker есть три попытки. Перед второй попыткой он ждёт 10 секунд, перед третьей — минуту. Если сбой у почтового провайдера длится дольше, [job завершится ошибкой](queues.md#failed-jobs) и клиент не получит письмо. Чтобы увеличить время, в течение которого worker повторяет отправку, задайте `MAIL_TRIES` и `MAIL_BACKOFF` в `.env`. Эти переменные действуют для всех писем в queue, в том числе для писем, которые Laravel отправляет для сброса пароля и подтверждения адреса:

```ini
MAIL_TRIES=8
MAIL_BACKOFF=10,60,600
```

С этими значениями worker ждёт сначала 10 секунд, затем минуту, а перед каждой оставшейся попыткой — по 10 минут. Чтобы задать другие значения для отдельного письма, вызовите `Tries` и `Backoff` перед постановкой письма в queue:

```go
err := mail.To(customer).
	Tries(5).
	Backoff(30*time.Second, 5*time.Minute).
	Queue(r, mails.OrderShipped{Order: order})
```

Содержимое письма определяется в момент постановки в queue. Если отправку отложить, письмо покажет заказ таким, каким он был в тот момент. Если нужны данные на момент отправки письма, отправьте собственный [job](queues.md), который загрузит данные и вызовет `Send`:

```go
// jobs/send_delivery_update.go
package jobs

import (
	"context"

	"go.laravel.com/mail"
	"go.laravel.com/model"

	"app/mails"
	"app/models"
)

type SendDeliveryUpdate struct {
	OrderID int64
}

func (j SendDeliveryUpdate) Handle(ctx context.Context) error {
	order, err := model.Find[models.Order](ctx, j.OrderID)
	if err != nil {
		return err
	}

	customer, err := model.Find[models.User](ctx, order.UserID)
	if err != nil {
		return err
	}

	return mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
}
```

<a name="sending-in-the-background"></a>
### Отправка в фоне

Если хотите отправить письмо без ожидания ответа почтового провайдера и без запуска queue worker, отправьте его в рамках [фоновой работы](context.md#background-work). Тогда обработчик `Ship` из примера выше вернёт ответ, не дожидаясь провайдера:

```go
r.Background(func(ctx context.Context) error {
	return mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
})

return web.RedirectRoute("orders.show", &order)
```

Если фоновая отправка запущена внутри [транзакции](database.md#transactions), она начнётся только после commit. При откате отправка отменяется. Laravel сообщает об ошибках отправки, а сервер при остановке ждёт, пока завершатся все фоновые отправки. Однако фоновая работа нигде не сохраняется, поэтому после ошибки повторной попытки не будет, а при аварийном завершении письмо потеряется. Для писем, которые обязательно должны дойти, используйте [`Queue`](#queueing-mail).

> [!NOTE]
> Метод `Queue` автоматически ждёт commit активной [транзакции базы данных](database.md#transactions), прежде чем отправить job. Метод `Send` отправляет письмо сразу. Если вы вызываете `Send` внутри транзакции, оберните вызов в [`db.AfterCommit`](database.md#after-commit-work).

<a name="attachments"></a>
## Вложения

Чтобы прикрепить к письму файлы, перечислите их в поле `Attachments` сообщения. Например, этот mailable прикладывает PDF со счётом, который сформировало приложение, и условия обслуживания:

```go
type InvoicePaid struct {
	Number int
	PDF    []byte
}

func (m InvoicePaid) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Invoice #%d", m.Number),
		View:    "mails.invoice-paid",
		Data:    m,
		Attachments: []mail.Attachment{
			mail.AttachData(m.PDF, fmt.Sprintf("Invoice-%d.pdf", m.Number)),
			mail.AttachFile("resources/terms.pdf"),
		},
	}
}
```

Файл можно взять из памяти, из файлов приложения, с диска хранилища или из интернета. В Laravel для каждого источника есть своя функция:

| Функция | Что прикрепляет |
| --- | --- |
| `AttachData(data, name)` | Байты, которые уже есть в памяти, например PDF, созданный приложением. |
| `AttachUpload(upload, name)` | Файл, который посетитель [загрузил](requests.md#files) с текущим запросом. |
| `AttachFile(path)` | Файл, который поставляется вместе с приложением. Относительный путь отсчитывается от базового каталога приложения. |
| `AttachDisk(disk, name)` | Файл с одного из [дисков хранилища](filesystem.md) приложения (например, S3). Диск указывается по имени. |
| `AttachFS(fsys, name)` | Файл из любой файловой системы `fs.FS`, в том числе встроенный файл. |
| `AttachURL(url)` | Файл по HTTPS URL. Resend сам получает файл по этому адресу, а в остальных случаях его скачивает транспорт. |

Общий размер вложений в одном письме может достигать 25 МиБ. Для любого вложения можно вызвать по цепочке `As` и `WithMime`, чтобы задать имя файла и тип содержимого, которые увидит получатель. По умолчанию имя берётся из последней части пути или URL, а тип содержимого определяется по расширению имени файла, например `application/pdf` для `Contract.pdf`:

```go
mail.AttachURL("https://acme.test/guides/onboarding").
	As("Onboarding.pdf").
	WithMime("application/pdf")
```

Функции `AttachFile`, `AttachDisk`, `AttachFS` и `AttachURL` читают файл при отправке письма. Для таких вложений job хранит только сведения о том, где находится файл. Поэтому файл должен быть доступен, когда worker будет отправлять письмо. Метод `Queue` вернёт ошибку для вложения из `AttachFS`, поскольку job не может его сохранить. Исключения — `AttachData` и `AttachUpload`: в этих случаях job хранит байты файла.

Laravel удаляет загруженный файл после отправки ответа, поэтому `AttachUpload` читает файл при вызове `Send` или `Queue`. Тип содержимого определяется по самому файлу, независимо от того, что указал браузер посетителя. Например, этот обработчик отправляет пользователю по почте копию загруженного им подписанного договора:

```go
func StoreContract(r *web.Request) *web.Response {
	var form struct {
		Contract *web.Upload `json:"contract"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}
	if form.Contract == nil {
		return web.Invalid("contract", "Choose the signed contract to upload.")
	}

	err := mail.To(models.CurrentUser(r)).Queue(r, mail.Message{
		Subject:     "Your signed contract",
		Text:        "Here's a copy of the contract you signed.",
		Attachments: []mail.Attachment{mail.AttachUpload(form.Contract, "Contract.pdf")},
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Имя файла передаёт браузер посетителя, поэтому задайте вложению своё имя (например, `Contract.pdf`) или передайте `contract.Name`, чтобы сохранить исходное имя файла. Job хранит файл целиком, пока worker не отправит письмо. Если файл большой, [сохраните его](requests.md#keeping-uploaded-files) на диске, доступном для worker, и прикрепите через `AttachDisk`. Оставьте файл на диске до окончания отправки письма с учётом возможных повторных попыток. Для удаления старых вложений используйте правило жизненного цикла хранилища или [задачу по расписанию](scheduling.md).

<a name="inline-images"></a>
### Встроенные изображения

Чтобы показать изображение внутри письма, а не вложением, добавьте его в поле `Inline` сообщения под идентификатором содержимого:

```go
mail.Message{
	Subject: "Welcome to Acme",
	View:    "mails.welcome",
	Inline:  map[string]mail.Attachment{"logo": mail.AttachFile("resources/images/logo.png")},
}
```

В представлении укажите URL с префиксом `cid:` и тем же идентификатором содержимого:

```html
<img src="cid:logo" alt="Acme">
```

<a name="tracing-and-logging"></a>
## Трассировка и logging

Если приложение [экспортирует trace](tracing.md), Laravel отслеживает каждое письмо в двух span: `mail.render` и `mail.send`. Они вложены в span запроса, команды или job, откуда отправляется письмо. В этих span записываются тип mailable, mailer, транспорт, ID письма и число получателей. Адреса, темы и тела писем туда никогда не попадают. Mailer для Resend и SES используют [HTTP-клиент](http-client.md) Laravel, поэтому у каждого span `mail.send` есть дочерний span для запроса к провайдеру. В тестах такие запросы перехватывает [fake HTTP-клиента](http-client.md#testing). После каждой успешной отправки в log появляется запись `mail sent` уровня `debug` с именем mailer, ID письма и типом mailable.

<a name="writing-a-transport"></a>
## Создание транспорта

Чтобы отправлять письма через другого провайдера, например Postmark, напишите свой транспорт. Им может быть любой тип с методом `Send(ctx, *mail.Email) error`. Транспорт Postmark из примера использует [HTTP-клиент](http-client.md) Laravel, поэтому его можно тестировать с помощью fake HTTP-клиента:

```go
// mails/postmark.go
package mails

import (
	"context"
	"strings"

	"go.laravel.com/httpclient"
	"go.laravel.com/mail"
)

type Postmark struct {
	Token string
}

func (p Postmark) Send(ctx context.Context, email *mail.Email) error {
	var to []string
	for _, address := range email.To {
		to = append(to, address.String())
	}

	_, err := httpclient.Header("X-Postmark-Server-Token", p.Token).
		JSON(map[string]any{
			"From":     email.From.String(),
			"To":       strings.Join(to, ","),
			"Subject":  email.Subject,
			"HtmlBody": email.HTML,
			"TextBody": email.Text,
		}).
		EnsureSuccessful().
		Post(ctx, "https://api.postmarkapp.com/email")

	return err
}
```

Транспорт получает письмо, которое Laravel уже сформировал и проверил. Если провайдер принимает исходное сообщение целиком, `email.MIME(ctx)` вернёт письмо в формате MIME вместе с вложениями. Возвращайте ошибки провайдера из `Send`, чтобы вызывающий код получил их, а queue worker мог повторить отправку при сбое. Если ответ `4xx` от `EnsureSuccessful` имеет код, отличный от `408`, `409` и `429`, отправка письма из queue сразу завершится ошибкой без повторной попытки: повторный запрос получил бы тот же отказ.

Зарегистрируйте транспорт как mailer в функции `Register` в настройках приложения (файл `bootstrap/app.go`). Используйте имя, которое выбирается через `MAIL_MAILER`. В этом примере token API читается из переменной `POSTMARK_TOKEN` через `app.Env()`:

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			app.Mailer("postmark", mails.Postmark{
				Token: app.Env().String("POSTMARK_TOKEN"),
			})

			return nil
		},
		// ...
	}
}
```

Затем выберите mailer и укажите его token в `.env`:

```ini
MAIL_MAILER=postmark
POSTMARK_TOKEN=pm_123
```

Если зарегистрировать mailer с именем одного из встроенных mailer Laravel, например `ses`, новый заменит встроенный. Если вы поставляете транспорт для повторного использования в [пакете](packages.md), добавьте mailer из метода `Register` пакета через `app.Mailer("postmark", transport)`. Если в приложении есть собственный mailer с таким же именем, будет использован он.

Собственный транспорт может определять опции конкретного провайдера, например шаблоны и темы рассылки у Resend. Опция — это тип, метод `TransportOption` которого возвращает её имя. Для писем в queue опции хранятся в JSON, поэтому тип опции должен сериализоваться в JSON:

```go
type MessageStream struct {
	ID string `json:"id"`
}

func (MessageStream) TransportOption() string { return "postmark.message_stream" }
```

Добавьте опцию в поле `Options` сообщения. Внутри метода `Send` транспорта прочитайте её методом `Option` письма. Этот метод также сообщает, есть ли такая опция в письме:

```go
// When building the message...
mail.Message{
	Subject: "Product updates",
	View:    "mails.updates",
	Options: []mail.TransportOption{MessageStream{ID: "broadcast"}},
}

// Inside Postmark's Send...
stream, ok, err := email.Option[MessageStream]()
if err != nil {
	return err
}
if !ok {
	stream.ID = "outbound"
}
```

<a name="testing"></a>
## Тестирование

При тестировании кода, который отправляет почту, нужно узнать, какие письма он отправил и кому, без обращения к провайдеру. Функция `mailtest.New` подключает к приложению в тесте fake в роли mailer. Этот fake записывает письма без отправки и хранит каждый mailable вместе с письмом, которое из него сформировал. Поэтому с помощью assertion можно проверять и поля mailable, и представления. Если представление не удастся обработать, тест завершится ошибкой:

```go
package feature_test

import (
	"strings"
	"testing"

	"go.laravel.com/mail"
	"go.laravel.com/mailtest"

	"app/mails"
	"app/tests"
)

func TestShippingAnOrderEmailsTheCustomer(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)

	// Create the user and order 42...

	client.Post("/orders/42/ship", nil).AssertRedirect("/orders/42")

	emails.AssertQueued(func(m mails.OrderShipped, email mail.QueuedEmail) bool {
		return m.Order.ID == 42 && email.HasTo("taylor@laravel.com")
	})
}
```

Вызов `Send` учитывается как отправка, а `Queue` — как постановка в queue. Fake записывает письма для queue, а не ставит их в queue, поэтому тесту не нужен worker. Для assertion укажите тип mailable и, если нужно, передайте функцию, которая получит этот mailable и его письмо. Если передать функцию, Go выведет тип из её первого аргумента:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `AssertSent[T](match...)`, `AssertQueued[T](match...)` | Что mailable типа `T` был отправлен или поставлен в queue соответственно и удовлетворяет условию `match`, если оно задано |
| `AssertSentTimes[T](count)`, `AssertQueuedTimes[T](count)` | Что отправлено или поставлено в queue соответственно ровно `count` mailable типа `T` |
| `AssertNotSent[T]()` | Что ни один mailable типа `T` не был отправлен или поставлен в queue |
| `AssertNothingSent()` | Что ни одно письмо не было отправлено или поставлено в queue |
| `Sent[T]()`, `Queued[T]()` | Все mailable типа `T`, которые были отправлены или поставлены в queue соответственно, вместе с их письмами, в исходном порядке |
| `Emails()`, `QueuedEmails()` | Все письма, которые были отправлены или поставлены в queue соответственно, в исходном порядке |

В письме, которое передаётся функции проверки, есть поля, читаемые транспортом, например `Subject`, `HTML`, `Text` и `Attachments`. Методы письма `HasTo`, `HasCC` и `HasBCC` проверяют получателей:

```go
emails.AssertSent(func(m mails.OrderShipped, email *mail.Email) bool {
	return m.Order.ID == 42 &&
		email.HasTo("taylor@laravel.com") &&
		email.HasCC("sales@example.com") &&
		email.Subject == "Order #42 has shipped" &&
		strings.Contains(email.HTML, "Track your order")
})
```

Для письма в queue функция проверки в `AssertQueued` получает `mail.QueuedEmail`. В нём также содержатся `Connection`, `Queue` и `Delay`, с которыми письмо поставили в queue. Пустое значение `Connection` или `Queue` означает, что использовалось значение по умолчанию:

```go
emails.AssertQueued(func(m mails.OrderShipped, email mail.QueuedEmail) bool {
	return email.Connection == "redis" && email.Queue == "mail" && email.Delay == 10*time.Minute
})
```

Чтобы протестировать mailable отдельно, без вызова маршрута, сформируйте письмо через `mail.Render` и проверьте результат:

```go
email, err := mail.Render(client.Context(), mails.OrderShipped{Order: order})
if err != nil {
	t.Fatal(err)
}

if !strings.Contains(email.Text, "We've packed up order #42") {
	t.Errorf("text body = %q", email.Text)
}
```
