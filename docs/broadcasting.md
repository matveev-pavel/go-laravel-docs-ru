# Broadcasting

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [Отправка событий](#broadcasting-events)
    - [Каналы](#channels)
    - [Payload](#the-payload)
    - [Настройка отправки](#custom-broadcasts)
- [Авторизация подписок](#authorizing-subscriptions)
- [Получение событий](#receiving-broadcasts)
    - [Установка Echo](#installing-echo)
    - [Подписка на события](#listening-for-events)
    - [Публичные каналы и каналы присутствия](#public-and-presence-channels)
    - [Клиентские события](#client-events)
    - [Состояние соединения](#connection-status)
- [Опции отправки](#dispatch-options)
- [Разовые сообщения](#one-off-broadcasts)
- [Queue и транзакции](#delivery-and-transactions)
- [Тестирование](#testing)


<a name="introduction"></a>
## Введение

Во многих современных веб-приложениях WebSockets позволяют обновлять интерфейс в реальном времени. Когда заказ отправлен, deploy завершён или коллега заходит в комнату, приложение может отправить свои [события](events.md) в браузер по соединению WebSocket. Так странице не приходится регулярно опрашивать сервер, чтобы узнать об изменениях.

Представьте, что покупатель оставил страницу заказа открытой, пока на складе упаковывают посылку. Как только заказ уходит со склада, приложение отправляет событие `OrderShipped`, а listener этого события высылают покупателю номер для отслеживания по электронной почте. Через broadcasting это же событие поступает в браузер покупателя, и номер для отслеживания появляется на странице без её перезагрузки.

Для broadcasting Laravel публикует события на сервере [Reverb](https://reverb.laravel.com), который поддерживает соединения WebSocket с браузерами пользователей. Каждое событие публикуется в одном или нескольких именованных каналах. Страницы подписываются на нужные им каналы через Laravel Echo или [обновляемые props](inertia.md#live-props) Inertia. На публичный канал может подписаться любой. Подписки на приватные каналы и каналы присутствия авторизует ваше приложение. Каналы присутствия также сообщают подписчикам, кто ещё подписан в данный момент.

<a name="configuration"></a>
## Конфигурация

Переменная окружения `BROADCAST_CONNECTION` определяет, как Laravel публикует события и сообщения.

| Соединение | Поведение |
| --- | --- |
| `reverb` | Публикует события на сервере Reverb. |
| `log` | Записывает в log имя события, каналы и payload каждой отправки. Публикации при этом не происходит. Новые приложения используют это соединение при локальной разработке. |
| `discard` | Отбрасывает все сообщения без записи в log. Используется, если `BROADCAST_CONNECTION` не задана. |

Подпись для авторизации подписки может выдать только сервер Reverb. Поэтому при использовании `log` или `discard` Laravel отклоняет любую подписку на приватный канал или канал присутствия с кодом `403`, даже если ваш callback её разрешает. Чтобы попробовать приватные каналы в браузере, запустите Reverb локально и переключитесь на соединение `reverb`.

Чтобы отправлять события в браузер на своём компьютере, запустите сервер Reverb. В Laravel для запуска локального сервера Reverb предусмотрена команда `reverb:start`. Сначала задайте для `BROADCAST_CONNECTION` значение `reverb` и укажите учётные данные в файле `.env`. Локальный сервер Reverb читает те же переменные `REVERB_APP_ID`, `REVERB_APP_KEY` и `REVERB_APP_SECRET`, что и соединение `reverb` для broadcasting. Приведённые ниже значения подходят для локальной разработки без дополнительной настройки.

```ini
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=my-app
REVERB_APP_KEY=my-key
REVERB_APP_SECRET=my-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http
```

Храните `REVERB_APP_SECRET` на сервере. Браузеру нужен только ключ приложения.

Запустите локальный сервер Reverb командой `reverb:start`.

```shell
laravel reverb:start
```

Подробности о настройке и запуске локального сервера см. в [руководстве по WebSockets](websockets.md). В production используйте управляемый [сервер Reverb](https://laravel.com/cloud/docs/resources/websockets) от Laravel Cloud вместо запуска `reverb:start`.

Laravel доставляет сообщения через [queue](queues.md) приложения. Чтобы при локальной разработке события доходили до браузера, запустите приложение, [queue worker](queues.md#running-the-worker) и `laravel reverb:start`. Поскольку `laravel dev` запускает приложение, queue worker и Vite, запустите `laravel reverb:start` в отдельном терминале параллельно с `laravel dev`. Переменные `BROADCAST_QUEUE_CONNECTION` и `BROADCAST_QUEUE` позволяют задать отдельное соединение с queue или имя queue. По умолчанию берутся соединение и queue из настроек приложения. Если сообщение должно дойти до браузеров без ожидания queue worker, его можно [опубликовать сразу](#delivery-and-transactions).

<a name="broadcasting-events"></a>
## Отправка событий

Чтобы отправлять любое [событие](events.md#defining-events) через broadcasting, добавьте ему метод `BroadcastOn`, который возвращает каналы. Например, событие `OrderShipped` из пакета `events` вашего приложения отправляется в приватный канал заказа.

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"tracking_number"`
	InternalNote   string `json:"-"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}
```

Отправьте событие как обычно. Это можно сделать, например, из обработчика, который помечает заказ как отправленный.

```go
package orders

import (
	"go.laravel.com/event"
	"go.laravel.com/web"

	"app/events"
)

func Ship(r *web.Request) *web.Response {
	// Ship the order...

	err := event.Dispatch(r, events.OrderShipped{
		OrderID:        42,
		TrackingNumber: "TRACK-123",
		InternalNote:   "Packed by warehouse B",
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

Так событие `OrderShipped` публикуется в канале `private-orders.42` с полями `order_id` и `tracking_number` в payload. Все [listener](events.md#defining-listeners), зарегистрированные для события, выполняются как обычно. Laravel отправляет событие через broadcasting до запуска listener. Ошибка публикации их не останавливает, поэтому покупатель получит письмо с номером для отслеживания даже при сбое Reverb. При этом `event.Dispatch` возвращает ошибку публикации, объединяя её с ошибками listener, если они возникли.

<a name="channels"></a>
### Каналы

Выберите тип доступа для каждого канала с помощью `broadcast.Public`, `broadcast.Private` или `broadcast.Presence`. Каждая из этих функций принимает имя канала без префикса `private-` или `presence-`. Чтобы отправить событие в несколько каналов, верните их все. В примере ниже это канал самого заказа, канал покупателя и публичный канал отправлений.

```go
type OrderShipped struct {
	OrderID int64 `json:"order_id"`
	UserID  int64 `json:"user_id"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{
		broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID)),
		broadcast.Private(fmt.Sprintf("users.%d", e.UserID)),
		broadcast.Public("shipping"),
	}
}
```

Для обновлений, которые касаются конкретного пользователя или заказа, используйте приватные каналы. На публичный канал может подписаться любой. Разделяйте части имени канала точками (`orders.42`). В имени допустимы только буквы, цифры и символы `_ - = @ , . ;`.

<a name="the-payload"></a>
### Payload

Laravel формирует payload, сериализуя событие в JSON. Теги `json` события определяют, какие поля получит браузер. Тег позволяет переименовать поле, `json:"-"` исключает его, а неэкспортируемые поля никогда не отправляются.

```go
type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"trackingNumber"`
	Warehouse      string `json:"-"`
	internalNote   string
}
```

В этом примере браузер получает `order_id` и `trackingNumber`. Поля `Warehouse` и `internalNote` в payload не попадают.

Все подписчики канала получают одинаковый payload, поэтому включайте в него только те данные, которые разрешено видеть каждому авторизованному подписчику.

<a name="custom-broadcasts"></a>
### Настройка отправки

Иногда поля события не подходят для payload или событие нужно отправлять только при определённых условиях. Laravel ищет у события следующие необязательные методы. `BroadcastWith` возвращает payload, `BroadcastAs` возвращает имя события, а `BroadcastWhen` может вернуть `false`, чтобы пропустить отправку.

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderUpdated struct {
	OrderID int64
	Status  string
	Notify  bool
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastWith() any {
	return map[string]any{"id": e.OrderID, "status": e.Status}
}

func (e OrderUpdated) BroadcastAs() string {
	return "order.updated"
}

func (e OrderUpdated) BroadcastWhen() bool {
	return e.Notify
}
```

Метод `BroadcastWith` должен возвращать значение, которое сериализуется в объект JSON. Если `BroadcastWhen` возвращает `false` или `BroadcastOn` не возвращает ни одного канала, Laravel пропускает отправку через broadcasting. Listener события при этом выполняются. По умолчанию событие публикуется под именем своего типа (например, `OrderUpdated`). При [подписке на события](#listening-for-events) в Echo ставьте точку перед любым заданным вами именем, в котором есть точки (`'.order.updated'`).

Чтобы отправлять новые значения для обновляемых props Inertia, добавьте событию метод `BroadcastProps`, как описано в [руководстве по Inertia](inertia.md#broadcast-new-values). Props отправляются вместе с payload, поэтому их тоже получает каждый подписчик.

<a name="authorizing-subscriptions"></a>
## Авторизация подписок

Прежде чем браузер сможет подписаться на приватный канал или канал присутствия, Echo отправляет приложению запрос на авторизацию, чтобы проверить право текущего пользователя на подписку. В новых приложениях каналы регистрируются в `routes/channels.go`. Файл `bootstrap/app.go` передаёт функцию регистрации в `Routes.Channels`, чтобы приложение могло обрабатывать запросы Echo на `POST /broadcasting/auth`. Для каждого канала задаются шаблон и callback авторизации. Callback получает запрос и, как обычный [обработчик](handlers.md), может прочитать из него данные вошедшего пользователя и параметры канала.

Допустим, в приложении есть [модель](models.md) `Order`, а у каждого пользователя есть поле `TeamID`. Каналы из примера ниже позволяют пользователям подписываться на свои заказы и на канал присутствия своей команды.

```go
package routes

import (
	"strconv"

	"go.laravel.com/broadcast"
	"go.laravel.com/model"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"app/models"
)

func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", order)
	channel.Presence("teams.{team}", team)
}

func order(r *web.Request, user *models.User) (bool, error) {
	order, err := model.FromRoute[models.Order](r, "order")
	if err != nil {
		return false, err
	}

	return order.UserID == user.ID, nil
}

func team(r *web.Request, user *models.User) (*broadcast.Member, error) {
	if strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
		return nil, nil
	}

	return &broadcast.Member{
		ID:   strconv.FormatInt(user.ID, 10),
		Info: map[string]any{"id": user.ID, "name": user.Name},
	}, nil
}
```

Если пользователь не вошёл, Laravel отвечает кодом `403` ещё до вызова callback, поэтому `user` никогда не равен `nil`. Callback приватного канала возвращает `true`, чтобы разрешить подписку, или `false`, чтобы её отклонить. Callback канала присутствия возвращает `*broadcast.Member` с данными участника, которые увидят остальные подписчики канала, или `nil`, чтобы отклонить подписку. Включайте только те поля участника, которые можно показывать всем подписчикам канала. Берите их из данных вошедшего пользователя и никогда не используйте для этого входные данные запроса.

В шаблонах каналов префиксы `private-` и `presence-` опускаются. Каждый `{parameter}` соответствует одному сегменту имени между точками. Callback читает этот сегмент через `r.PathValue` или привязывает его к модели через `model.FromRoute`. Чтобы браузер мог подписаться на приватный канал или канал присутствия, этот канал нужно зарегистрировать.

Если callback возвращает ошибку, которая привела бы к ответу `401`, `403` или `404` (например, от `auth.Authorize` или при отсутствии модели), Laravel отклоняет подписку с кодом `403` без перенаправления на страницу входа. При любой другой ошибке Laravel завершает запрос так же, как если бы эту ошибку вернул обработчик. Браузеру сообщается только об отказе, поэтому Laravel записывает причину и имя канала в log.

В новых приложениях в `routes/channels.go` есть пример канала `example-channel`, который разрешает подписку любому вошедшему пользователю. Замените его своими каналами. Если канал требует аутентификации без модели пользователя (например, по подписанному token для оформления заказа или в переиспользуемом [пакете](packages.md#routes), которому неизвестен тип пользователя приложения), используйте `channel.PrivateRequest` или `channel.PresenceRequest`. Они передают в callback только `*web.Request`, а проверять, может ли гость подписаться, нужно в самом callback.

<a name="receiving-broadcasts"></a>
## Получение событий

В браузере [Laravel Echo](https://github.com/laravel/echo) подписывается на каналы и принимает события. Для этого Echo предоставляет hook, которые легко подключить во фронтенде Laravel на React.

Если при получении события странице нужно только перезагрузиться или обновить props Inertia, используйте [обновляемые props](inertia.md#live-props). Тогда писать listener Echo вручную не придётся.

<a name="installing-echo"></a>
### Установка Echo

Reverb использует протокол Pusher, поэтому установите пакет Echo для React вместе с `laravel-echo` и `pusher-js`.

```shell
npm install @laravel/echo-react laravel-echo pusher-js
```

Echo читает адрес сервера Reverb из переменных окружения Vite. Эти значения передаются в Vite из файла `.env` приложения, чтобы браузер мог подключиться. Передавайте только ключ приложения. Секрет приложения передавать нельзя.

```ini
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Затем один раз настройте Echo в начале файла `resources/js/app.tsx`.

```js
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});
```

По умолчанию Echo добавляет к именам событий префикс `App.Events`, которого у событий Laravel нет. Настройка `namespace: false` отключает этот префикс, чтобы вы могли подписываться на событие по тому имени, под которым оно публикуется, например `'OrderShipped'`.

В завершение пересоберите ассеты командой `npm run build` или запустите `laravel dev`, если работаете локально.

<a name="listening-for-events"></a>
### Подписка на события

В компоненте вызовите `useEcho`, передав имя канала, имя события и callback. Echo автоматически авторизует подписку на приватный канал и отписывается от него, когда компонент размонтируется.

```js
import { useEcho } from '@laravel/echo-react';

export function OrderStatus({ order }) {
    useEcho(`orders.${order.id}`, 'OrderShipped', (event) => {
        console.log(event.tracking_number);
    });

    // ...
}
```

Callback получает payload события. Чтобы подписаться на несколько событий в одном канале, передайте массив имён событий.

```js
useEcho(`orders.${order.id}`, ['OrderShipped', 'OrderCancelled'], (event) => {
    console.log(event.order_id);
});
```

Чтобы типизировать payload события в TypeScript, укажите параметр типа.

```ts
type OrderShippedPayload = {
    order_id: number;
    tracking_number: string;
};

useEcho<OrderShippedPayload>(`orders.${order.id}`, 'OrderShipped', (event) => {
    console.log(event.tracking_number);
});
```

Функция `useEcho` также возвращает helper, с помощью которых можно приостановить или возобновить приём событий либо отписаться от канала раньше.

```js
const { stopListening, listen, leaveChannel } = useEcho(
    `orders.${order.id}`,
    'OrderShipped',
    (event) => {
        console.log(event.tracking_number);
    },
);

// Stop listening without leaving the channel...
stopListening();

// Start listening again...
listen();

// Leave the channel...
leaveChannel();
```

> [!WARNING]
> Даже при `namespace: false` Echo заменяет точки внутри имени события обратными косыми чертами. Ставьте точку в начале любого имени события, в котором есть точки (например, `'.order.updated'` или `'.export.progress'`), чтобы Echo использовал имя в том виде, в каком оно задано.

<a name="public-and-presence-channels"></a>
### Публичные каналы и каналы присутствия

По умолчанию `useEcho` подписывается на приватные каналы. Для подписки на публичный канал используйте `useEchoPublic`.

```js
import { useEchoPublic } from '@laravel/echo-react';

useEchoPublic('deploys', 'DeployFinished', (event) => {
    console.log(event.environment);
});
```

Каналы присутствия также отслеживают, кто подписан в данный момент. Подпишитесь через `useEchoPresence`, затем добавьте к каналу callback `here`, `joining` и `leaving`. Callback `here` получает список уже присутствующих участников. `joining` получает данные одного участника, когда он подписывается на канал, а `leaving` — когда отписывается. Объект участника — это значение `Info` из результата callback авторизации канала.

```js
import { useEffect, useState } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function TeamMembers({ team }) {
    const [members, setMembers] = useState([]);
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()
            ?.here((members) => setMembers(members))
            .joining((member) => setMembers((members) => [...members, member]))
            .leaving((member) =>
                setMembers((members) =>
                    members.filter((other) => other.id !== member.id),
                ),
            );
    }, [channel]);

    return members.map((member) => <span key={member.id}>{member.name}</span>);
}
```

<a name="client-events"></a>
### Клиентские события

Иногда браузеру нужно уведомить другие браузеры напрямую, без обращения к серверу вашего приложения. Это пригодится, например, для индикатора «печатает». Отправляйте клиентские события через Reverb с помощью `whisper` и принимайте их через `listenForWhisper`. Клиентские события работают в приватных каналах и каналах присутствия.

```js
import { useEffect } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function MessageBox({ team, user }) {
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()?.listenForWhisper('typing', (event) => {
            console.log(`${event.name} is typing...`);
        });
    }, [channel]);

    const typing = () => channel()?.whisper('typing', { name: user.name });

    return <textarea onChange={typing} />;
}
```

<a name="connection-status"></a>
### Состояние соединения

Чтобы показать, подключён ли браузер к Reverb, вызовите `useConnectionStatus`. Функция возвращает `connected`, `connecting`, `reconnecting`, `disconnected` или `failed`.

```js
import { useConnectionStatus } from '@laravel/echo-react';

export function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

<a name="dispatch-options"></a>
## Опции отправки

Часто во вкладке, из которой было запущено действие, изменение уже видно, и получать уведомление о нём через broadcasting не нужно. Чтобы исключить текущую вкладку пользователя из получателей, отправьте событие с контекстом, который возвращает `broadcast.ToOthers`.

```go
import (
	"go.laravel.com/broadcast"
	"go.laravel.com/event"
)

err := event.Dispatch(broadcast.ToOthers(r), events.OrderShipped{
	OrderID:        42,
	TrackingNumber: "TRACK-123",
	InternalNote:   "Packed by warehouse B",
})
```

Функция `ToOthers` читает ID сокета из заголовка запроса `X-Socket-ID` и исключает только эту вкладку браузера. Остальные открытые вкладки пользователя остаются подписанными. Если в запросе нет ID сокета, `ToOthers` никого не исключает.

Чтобы ID сокета отправлялся с каждым запросом Inertia, настройте чтение этого ID из Echo в `resources/js/app.tsx`.

```js
import { socketId } from '@inertiajs/react';
import { configureEcho, echo } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

socketId.resolveUsing(() => echo().socketId());
```

В запросах через `fetch` получайте ID сокета через hook Echo `useSocketId` и передавайте его в заголовке `X-Socket-ID`. Вне запроса (например, внутри job из queue) можно явно исключить конкретный сокет через `broadcast.ExceptSocket(ctx, "123.456")`.

Событие также может задавать способ доставки через следующие необязательные методы.

| Метод | Действие |
| --- | --- |
| `BroadcastVia() string` | Публикует событие через именованное соединение из `cfg.Broadcasting.Connections`. |
| `BroadcastQueue() (connection, queue string)` | Доставляет событие через указанное соединение с queue или через указанную queue. Пустая строка сохраняет значение по умолчанию. |

При отправке этого события Laravel использует отдельную queue, чтобы большой поток сообщений не задерживал другие job приложения.

```go
func (OrderShipped) BroadcastQueue() (connection, queue string) {
	return "", "broadcasts"
}
```

<a name="one-off-broadcasts"></a>
## Разовые сообщения

Некоторым сообщениям отдельный тип события не нужен. Это относится, например, к обновлениям о ходе длительного экспорта. Чтобы опубликовать сообщение прямо в канале, передайте канал, имя события и payload в `broadcast.Send`. Так [job](queues.md) для экспорта отчёта может сообщать о ходе экспорта, используя свой `ExportID`.

```go
package jobs

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
)

type ExportReport struct {
	ExportID int64
}

func (j ExportReport) Handle(ctx context.Context) error {
	// Export the first rows...

	return broadcast.Send(
		ctx,
		broadcast.Private(fmt.Sprintf("exports.%d", j.ExportID)),
		"export.progress",
		map[string]any{"percent": 75},
	)
}
```

Payload должен сериализоваться в объект JSON. Функция `Send` доставляет сообщение через queue, как и события broadcasting, а `SendNow` публикует его сразу. Обе функции исключают браузер из получателей, если передать им контекст, который возвращает `ToOthers` или `ExceptSocket`. Чтобы выбрать соединение или queue, начните с `broadcast.Via`, `broadcast.OnConnection` или `broadcast.OnQueue` (например, `broadcast.OnQueue("exports").Send(...)`). Поскольку в имени события выше есть точки, в Echo подписывайтесь на него по имени с точкой в начале (`'.export.progress'`).

При публикации разового сообщения событие приложения не отправляется, поэтому listener не запускаются.

<a name="delivery-and-transactions"></a>
## Queue и транзакции

При отправке события через broadcasting Laravel подготавливает каналы и payload, затем ставит в queue job для публикации. Если Reverb временно недоступен, job автоматически повторяет попытку. Если Reverb отклоняет публикацию (например, из-за неверного `REVERB_APP_SECRET`), job сразу завершается ошибкой с сообщением от Reverb. Внутри [транзакции базы данных](database.md#transactions) отправка откладывается до commit самой внешней транзакции. При откате отправка отменяется, поэтому браузеры никогда не получат обновления для отменённых изменений.

```go
err := db.Transaction(r, func(ctx context.Context) error {
	_, err := db.Table("orders").
		Where("id", "=", 42).
		Update(ctx, db.Values{"status": "shipped"})
	if err != nil {
		return err
	}

	return event.Dispatch(ctx, events.OrderShipped{OrderID: 42})
})
```

Чтобы публиковать событие без queue, добавьте ему метод `BroadcastNow`, который возвращает `true`. При отправке событие сразу публикуется, а любая ошибка Reverb возвращается напрямую. Внутри транзакции публикация всё равно ждёт commit. Если публикация после commit завершается ошибкой, изменения в базе сохраняются. Метод `db.Transaction` сообщает об ошибке как `*db.AfterCommitError`, а не возвращает её как есть.

```go
func (OrderShipped) BroadcastNow() bool {
	return true
}
```

В большинстве приложений лучше оставить доставку через queue, чтобы перебои в работе Reverb не приводили к ошибкам при обработке входящих запросов. Используйте `BroadcastNow`, только если обновление должно дойти до браузеров без ожидания queue worker.

<a name="testing"></a>
## Тестирование

Вызовите `broadcasttest.New`, передав ему клиент теста, чтобы записывать отправляемые сообщения в память без постановки в queue и публикации. Listener события по-прежнему выполняются как обычно.

```go
package feature_test

import (
	"testing"

	"go.laravel.com/broadcast"
	"go.laravel.com/broadcasttest"

	"app/events"
	"app/tests"
)

func TestShippingAnOrderBroadcastsIt(t *testing.T) {
	client := tests.New(t)
	broadcasts := broadcasttest.New(client)

	client.Post("/orders/42/ship", nil).AssertNoContent()

	broadcasts.AssertBroadcasted(func(_ events.OrderShipped, b broadcasttest.Broadcast) bool {
		return b.Channels[0] == broadcast.Private("orders.42") &&
			b.Payload()["tracking_number"] == "TRACK-123" &&
			b.Payload()["InternalNote"] == nil
	})
}
```

Функция проверки получает событие и его `Broadcast` с каналами, куда ушло бы событие, и payload, который получили бы подписчики. Метод `Payload` декодирует payload в `map[string]any` (числа JSON декодируются как `float64`). Чтобы декодировать его в структуру заданного типа, вызовите `b.JSON[T]()`. В fake для broadcasting также доступны `AssertBroadcastedTimes`, `AssertNotBroadcasted` и `AssertNothingBroadcasted`. Метод `AssertBroadcasted` можно вызвать, указав только тип события (`broadcasts.AssertBroadcasted[events.OrderShipped]()`). Разовое сообщение можно найти по имени события.

```go
progress := broadcasts.Named("export.progress")
if len(progress) != 1 || progress[0].Payload()["percent"] != 75.0 {
	t.Errorf("the export's progress was broadcast as %v", progress)
}
```

[Fake для событий](events.md#testing-events) записывает событие без отправки через broadcasting. Поэтому для проверки отправки используйте только `broadcasttest.New`. Если в тесте включён и fake для [queue](queues.md#testing), включите также fake для broadcasting. Иначе fake для queue будет удерживать job для каждой отправки без выполнения.
