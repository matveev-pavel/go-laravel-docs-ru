# WebSockets

- [Введение](#introduction)
    - [Протокол Pusher](#the-pusher-protocol)
- [Конфигурация](#configuration)
    - [Учётные данные приложения](#application-credentials)
    - [Адрес сервера](#server-address)
    - [TLS](#tls)
    - [Разрешённые источники](#allowed-origins)
    - [Тайм-ауты и лимиты соединений](#connection-timeouts-and-limits)
    - [Клиентские события](#client-events)
    - [Ограничение частоты](#rate-limiting)
    - [Обслуживание нескольких приложений](#serving-multiple-applications)
- [Запуск сервера](#running-the-server)
    - [Отладка](#debugging)
    - [Middleware](#middleware)
- [Production](#production)

<a name="introduction"></a>
## Введение

В Laravel входит Reverb, локальный сервер WebSocket. Он позволяет разрабатывать функции реального времени на своём компьютере с помощью [broadcasting](broadcasting.md) и Laravel Echo, без запуска внешнего сервиса.

Например, при разработке страницы отслеживания заказов можно запустить Reverb вместе с приложением, отправить событие `OrderShipped` из обработчика и увидеть, как браузер получает обновление по локальному соединению WebSocket.

Этот сервер предназначен для локальной разработки. При deploy в production укажите учётные данные управляемого Reverb в [Laravel Cloud](https://laravel.com/cloud). В [руководстве по broadcasting](broadcasting.md) описано, как отправлять события, авторизовать подписки на приватные каналы и каналы присутствия и подписываться на каналы из браузера с помощью Echo.

<a name="the-pusher-protocol"></a>
### Протокол Pusher

Reverb реализует протокол Pusher, а не «сырой» формат сообщений WebSocket. Поэтому вам не нужно самостоятельно определять границы сообщений, обрабатывать переподключения и маршрутизировать сообщения по каналам. Laravel Echo, `pusher-js` и любая другая клиентская библиотека с поддержкой Pusher могут подключаться к Reverb без дополнительных адаптеров. Чтобы перейти с локального `reverb:start` на управляемый Reverb в [Laravel Cloud](https://laravel.com/cloud), достаточно изменить переменные окружения.

Сообщения не передаются напрямую между отдельными сокетами. Протокол организует обмен сообщениями между соединениями через именованные каналы и клиентские события.

- **Публичные каналы** позволяют любому подключённому клиенту подписаться без авторизации и получать события через broadcasting, например уведомления о deploy или текущий счёт матча.
- **Приватные каналы** (`private-*`) позволяют получать обновления для конкретного пользователя, например изменения статуса заказа, только авторизованным подписчикам. Чтобы [авторизовать подписку на приватный канал](broadcasting.md#authorizing-subscriptions) в Laravel, достаточно одного callback в `routes/channels.go`, который возвращает `true` или `false`.
- **Каналы присутствия** (`presence-*`) дополняют приватные каналы: в них видно, кто сейчас подписан. Reverb отправляет каждому новому подписчику текущий список участников и уведомляет остальных, когда кто-то присоединяется к каналу или покидает его. Чтобы [авторизовать подписку на канал присутствия](broadcasting.md#authorizing-subscriptions), верните из `routes/channels.go` значение `*broadcast.Member` с данными участника. Чтобы отслеживать, кто онлайн, используйте hook [`useEchoPresence`](broadcasting.md#public-and-presence-channels) из Echo.
- **Каналы с cache** (`cache-*`, `private-cache-*` и `presence-cache-*`) хранят последнее событие, опубликованное в канале, и сразу отправляют его каждому новому подписчику.
- **Клиентские события** (`client-*`) позволяют браузеру, подписанному на приватный канал или канал присутствия, отправлять другим подписчикам сообщения, например индикаторы набора текста. Сообщения идут напрямую через Reverb без HTTP-запроса к вашему приложению. Для отправки и приёма таких сообщений в Echo предусмотрены helper [`whisper`](broadcasting.md#client-events).

Reverb не нужен доступ к базе данных или сессиям приложения. Когда браузер подписывается на приватный канал или канал присутствия, Echo отправляет приложению запрос `POST /broadcasting/auth`. Laravel подписывает разрешение на подписку с помощью `REVERB_APP_SECRET`, чтобы Reverb мог сам проверить подпись. Приложение использует тот же секрет для подписи HTTP-запросов, которыми публикует события в Reverb.

<a name="configuration"></a>
## Конфигурация

Reverb читает адрес сервера и настройки приложения из переменных окружения в файле `.env`. Для большинства локальных конфигураций достаточно указать учётные данные приложения. Остальные настройки можно оставить со значениями по умолчанию.

<a name="application-credentials"></a>
### Учётные данные приложения

Для обмена данными с Reverb у браузера или приложения должны быть те же учётные данные, что и у сервера. Они нужны для проверки соединений WebSocket и подписанных запросов на отправку событий. Добавьте `REVERB_APP_ID`, `REVERB_APP_KEY` и `REVERB_APP_SECRET` в файл `.env`.

```ini
REVERB_APP_ID=my-app-id
REVERB_APP_KEY=my-app-key
REVERB_APP_SECRET=my-app-secret
```

Команда `reverb:start` читает те же три переменные, что и [соединение для broadcasting](broadcasting.md#configuration) `reverb`. Так приложение и локальный сервер Reverb используют одни и те же учётные данные, которые достаточно указать один раз. Задайте все три значения до запуска сервера, иначе `reverb:start` завершится с ошибкой.

Храните `REVERB_APP_SECRET` на сервере. Браузерам нужен только `REVERB_APP_KEY`. Vite получает этот ключ из `.env` под именем `VITE_REVERB_APP_KEY`. Как включить `BROADCAST_CONNECTION=reverb` и настроить Echo в браузере, описано в [руководстве по broadcasting](broadcasting.md#installing-echo).

<a name="server-address"></a>
### Адрес сервера

По умолчанию Reverb слушает адрес `0.0.0.0` на порту `8080` и принимает соединения на всех сетевых интерфейсах. Если порт `8080` на вашем компьютере уже занят или Reverb должен слушать только петлевой интерфейс, задайте `REVERB_SERVER_HOST` и `REVERB_SERVER_PORT` в файле `.env`.

У переменных `REVERB_SERVER_HOST` и `REVERB_SERVER_PORT` и у переменных `REVERB_HOST` и `REVERB_PORT` разное назначение. Переменные `REVERB_SERVER_HOST` и `REVERB_SERVER_PORT` задают адрес и порт, на которых слушает сервер, запущенный командой `reverb:start`. Переменные `REVERB_HOST` и `REVERB_PORT` указывают, куда подключаться приложению и браузерам. Например, Reverb может слушать на `0.0.0.0:8080`, а приложение и браузеры могут подключаться к `localhost:8080`.

```ini
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080

REVERB_HOST=localhost
REVERB_PORT=8080
```

При необходимости в `.env` можно задать ещё две необязательные настройки локального сервера.

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `REVERB_SERVER_PATH` | Пустое значение | Добавляет префикс пути, например `/reverb`, ко всем маршрутам Reverb, если обратный прокси передаёт в Reverb запросы с этим префиксом. |
| `REVERB_MAX_REQUEST_SIZE` | `10000` | Максимальный размер тела запроса к HTTP API Reverb в байтах. На запросы с телом большего размера Reverb отвечает кодом `413`. |

<a name="tls"></a>
### TLS

Если локальное приложение отдаёт страницы по HTTPS, браузеры блокируют попытки открыть с этих страниц незащищённое соединение по `ws://`. Чтобы сервер, запущенный командой `reverb:start`, принимал соединения по `wss://` и `https://` напрямую, задайте путь к файлу сертификата в формате PEM в переменной `REVERB_SERVER_TLS_CERT` в файле `.env`.

Драйвер `reverb` для broadcasting использует хранилище доверенных сертификатов операционной системы. Поэтому сертификат, подписанный доверенным на этом компьютере центром сертификации, подойдёт и браузерам, и приложению. Например, с помощью [mkcert](https://github.com/FiloSottile/mkcert) можно установить локальный центр сертификации и создать сертификат для `localhost` в корневом каталоге приложения.

```shell
mkcert -install
mkcert localhost
```

Команда `mkcert localhost` создаёт файлы `localhost.pem` и `localhost-key.pem`. Задайте `REVERB_SERVER_TLS_CERT` и `REVERB_SERVER_TLS_KEY` в файле `.env`, указав в них пути к сертификату и ключу соответственно. В `REVERB_HOST` укажите имя хоста, на которое распространяется сертификат, а в `REVERB_SCHEME` задайте `https`.

```ini
REVERB_SERVER_TLS_CERT=localhost.pem
REVERB_SERVER_TLS_KEY=localhost-key.pem

REVERB_HOST=localhost
REVERB_SCHEME=https
```

При `REVERB_SCHEME=https` Echo подключается по `wss://`, а приложение публикует события по `https://`. Если задана `REVERB_SERVER_TLS_CERT`, команда `reverb:start` принимает на своём порту только TLS-соединения и при запуске выводит `Reverb running at wss://...`.

Относительные пути отсчитываются от базового пути приложения. В файле сертификата за сертификатом сервера могут идти промежуточные сертификаты. Переменная `REVERB_SERVER_TLS_KEY` нужна только тогда, когда закрытый ключ хранится в отдельном файле. Если `REVERB_SERVER_TLS_KEY` не задана, команда `reverb:start` читает ключ из файла сертификата. Если ключа там нет, `reverb:start` завершится с ошибкой и предложит задать `REVERB_SERVER_TLS_KEY`.

<a name="allowed-origins"></a>
### Разрешённые источники

По умолчанию Reverb принимает соединения WebSocket из любого источника (`*`). Чтобы при локальной разработке воспроизвести более строгие правила проверки источников, задайте в `REVERB_APP_ALLOWED_ORIGINS` список имён хостов через запятую.

```ini
REVERB_APP_ALLOWED_ORIGINS=localhost,*.myapp.test
```

Reverb сравнивает каждый элемент списка с именем хоста из заголовка `Origin`, который прислал браузер. Поэтому в списке указывайте только имена хостов, без схем и портов. Подстановочный знак `*` соответствует любой последовательности символов в имени хоста. Например, `*.myapp.test` разрешает соединения из `http://app.myapp.test:5173`, но отклоняет соединения из `https://myapp.test` и соединения без заголовка `Origin`.

<a name="connection-timeouts-and-limits"></a>
### Тайм-ауты и лимиты соединений

Reverb проверяет, работают ли соединения, по которым давно не было обмена данными, и ограничивает размер сообщений и число подписок для каждого приложения. Для локальной разработки обычно подходят значения по умолчанию. Любое из них можно переопределить в `.env`.

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `REVERB_APP_PING_INTERVAL` | `60` | Сколько секунд Reverb ждёт данных по соединению, прежде чем отправить ping. Если и за такой же срок после ping данные не поступят, Reverb закрывает соединение. |
| `REVERB_APP_ACTIVITY_TIMEOUT` | `30` | Браузер отправляет ping, если столько секунд не получает сообщений от Reverb. |
| `REVERB_APP_MAX_MESSAGE_SIZE` | `10000` | Максимальный размер сообщения WebSocket, которое может отправить браузер, в байтах. |
| `REVERB_APP_MAX_CONNECTIONS` | Без лимита | Сколько соединений WebSocket может быть открыто одновременно у приложения. |
| `REVERB_APP_MAX_CHANNELS_PER_CONNECTION` | `1000` | На сколько каналов браузер может одновременно подписаться по одному соединению. |

<a name="client-events"></a>
### Клиентские события

Браузеры могут отправлять [клиентские события](broadcasting.md#client-events), например индикаторы набора текста, с помощью метода `whisper` из Echo. Reverb передаёт эти события с префиксом `client-` напрямую другим подписчикам канала. Переменная `REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM` определяет, каким соединениям разрешено их отправлять.

- `members` (по умолчанию). Клиентские события могут отправлять только соединения, подписанные на канал. В каналах присутствия Reverb добавляет к событию `user_id` отправителя в этом канале, чтобы браузер не мог выдать себя за другого участника.
- `all`. Клиентские события может отправлять любое открытое соединение, даже если оно не подписано на канал.
- `none`. Клиентские события отключены. При получении любого такого события Reverb отвечает ошибкой.

Например, чтобы отключить клиентские события для локального приложения, задайте этой переменной значение `none` в `.env`.

```ini
REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM=none
```

<a name="rate-limiting"></a>
### Ограничение частоты

Reverb может ограничивать число сообщений, которые браузер отправляет по одному соединению за заданный интервал. По умолчанию ограничение частоты отключено. Его можно включить в `.env`, чтобы проверить, как фронтенд ведёт себя при ограничении частоты отправки сообщений.

```ini
REVERB_APP_RATE_LIMITING_ENABLED=true
REVERB_APP_RATE_LIMIT_MAX_ATTEMPTS=60
REVERB_APP_RATE_LIMIT_DECAY_SECONDS=60
REVERB_APP_RATE_LIMIT_TERMINATE=false
```

Отсчёт каждого интервала начинается с первого сообщения по соединению и длится `REVERB_APP_RATE_LIMIT_DECAY_SECONDS` секунд (по умолчанию `60`). За это время по соединению можно отправить до `REVERB_APP_RATE_LIMIT_MAX_ATTEMPTS` сообщений (по умолчанию `60`). Reverb сообщает о превышении лимита в ответе с ошибкой и по умолчанию оставляет соединение открытым. Чтобы закрывать его при превышении лимита, задайте `REVERB_APP_RATE_LIMIT_TERMINATE=true`.

<a name="serving-multiple-applications"></a>
### Обслуживание нескольких приложений

Переменные окружения задают настройки одного приложения. Этого достаточно для большинства проектов. Если вы параллельно разрабатываете на своём компьютере два приложения, например витрину магазина и дашборд администратора, их может обслуживать один локальный сервер Reverb. Для этого зарегистрируйте второе приложение в функции `Configure` в файле `bootstrap/app.go`, как описано в [руководстве по конфигурации](configuration.md#changing-laravels-configuration).

Когда вызывается `configure`, в `cfg.Reverb` уже есть настройки основного приложения из `.env`. Для каждого дополнительного приложения создайте `config.ReverbApp` с помощью `config.NewReverbApp`, измените нужные поля и добавьте результат в конец `cfg.Reverb.Apps`.

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// ...
	}
}

func configure(cfg *config.Config, env *config.Env) {
	admin := config.NewReverbApp(
		env.Require("ADMIN_REVERB_APP_ID"),
		env.Require("ADMIN_REVERB_APP_KEY"),
		env.Require("ADMIN_REVERB_APP_SECRET"),
	)
	admin.AllowedOrigins = []string{"admin.myapp.test"}
	admin.ClientEvents = config.ClientEventsFromNone

	cfg.Reverb.Apps = append(cfg.Reverb.Apps, admin)
}
```

<a name="running-the-server"></a>
## Запуск сервера

Указав учётные данные в `.env`, запустите локальный сервер Reverb командой `reverb:start`.

```shell
laravel reverb:start
```

По умолчанию Reverb слушает на `0.0.0.0:8080` и выводит свой URL для WebSocket, когда готов принимать соединения. Чтобы остановить сервер, нажмите Ctrl+C. Перед завершением Reverb закрывает открытые соединения.

Чтобы для одного запуска сменить хост или порт без правки `.env`, передайте `--host` или `--port`.

```shell
laravel reverb:start --host=127.0.0.1 --port=9000
```

Если Reverb доступен по пути с префиксом, передайте `--path`, чтобы переопределить `REVERB_SERVER_PATH` для этого запуска.

```shell
laravel reverb:start --path=/reverb
```

При отправке событий через broadcasting Laravel по умолчанию использует queue. Поэтому запустите веб-сервер и [queue worker](queues.md#running-the-worker) в другом терминале, пока работает `laravel reverb:start`. Команда [`laravel dev`](development.md#running-your-application-locally) запускает веб-сервер, queue worker и Vite вместе.

<a name="debugging"></a>
### Отладка

По умолчанию при запуске Reverb выводит только свой адрес. Если событие не дошло или не удалось подписаться на канал, передайте `--debug`, чтобы наблюдать за работой сервера в реальном времени.

```shell
laravel reverb:start --debug
```

С опцией `--debug` Reverb выводит сведения об открытии и закрытии соединений, подписках на каналы и отписках, сообщениях whisper, опубликованных событиях и числе получателей каждого из них, а также об ошибках протокола.

<a name="middleware"></a>
### Middleware

Команда `reverb:start` запускает собственный HTTP-сервер, поэтому [middleware](middleware.md) вашего приложения автоматически не применяются к запросам Reverb. Чтобы Reverb применял middleware, добавьте их в `m.Reverb` в `bootstrap/app.go`. Это поле принимает те же middleware, что и `m.Global`, поэтому их можно использовать и в приложении, и в Reverb.

Например, если Reverb работает за обратным прокси, который добавляет секретный заголовок, можно отклонять запросы, поступившие в обход прокси:

```go
import (
	"net/http"
	"os"

	"go.laravel.com/web"
)

func ensureProxied(r *web.Request, next web.Next) *web.Response {
	secret := os.Getenv("PROXY_SECRET")

	if secret == "" || r.Header.Get("X-Proxy-Secret") != secret {
		return web.Abort(http.StatusForbidden)
	}

	return next(r)
}
```

Затем зарегистрируйте middleware в callback `Middleware` в `bootstrap/app.go`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	// ...
	m.Reverb.Append(web.MiddlewareFunc(ensureProxied))
},
```

Reverb применяет этот middleware ко всем входящим запросам, включая запросы на переход на протокол WebSocket (`/app/{key}`), запросы к API публикации (`/apps`) и health check по адресу `/up`. Middleware выполняется один раз при открытии соединения WebSocket, а не для каждого сообщения. Чтобы пропустить проверки для отдельного endpoint, например `/up`, проверьте значение `r.URL.Path`. Если вернуть ответ до вызова `next`, Reverb отправит обычный HTTP-ответ без перехода на WebSocket.

Глобальные middleware приложения, а также middleware `web` и `api` здесь не выполняются, поэтому middleware Reverb не имеют доступа к сессии и вошедшему пользователю. По-прежнему можно получить конфигурацию через `config.From(r)` и обратиться к [сервисам](services.md) приложения. Если вернуть `web.Abort(403)`, Reverb отправит ответ с этим кодом состояния и пустым телом. Laravel по-прежнему сообщает о серверных ошибках и паниках через ваш [hook Report](errors.md#reporting-errors).

<a name="production"></a>
## Production

Сервер, который запускает команда `reverb:start`, предназначен для локальной разработки. Он работает в одном процессе, хранит все соединения и состояние каналов в памяти и не масштабируется на несколько серверов.

В production используйте управляемый Reverb в [Laravel Cloud](https://laravel.com/cloud). Сервис берёт на себя TLS и масштабирование. Для production задайте в переменных `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT` и `REVERB_SCHEME` параметры своего кластера Reverb в Laravel Cloud. Приложение будет публиковать события в этот кластер без запуска `reverb:start`.
