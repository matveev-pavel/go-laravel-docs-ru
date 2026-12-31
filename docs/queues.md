# Queues

- [Введение](#introduction)
    - [Соединения и queue](#connections-and-queues)
- [Конфигурация](#configuration)
    - [Драйверы](#drivers)
    - [Таблица jobs](#the-jobs-table)
    - [Redis](#redis)
    - [Amazon SQS](#amazon-sqs)
    - [Laravel Cloud](#laravel-cloud)
    - [Настройка своих соединений](#defining-your-own-connections)
- [Создание job](#creating-jobs)
    - [Модели в job](#models-in-jobs)
    - [Сервисы в job](#services-in-jobs)
    - [Имена job](#job-names)
- [Отправка job](#dispatching-jobs)
    - [Соединения, queue и задержки](#connections-queues-and-delays)
    - [Транзакции базы данных](#jobs-and-database-transactions)
    - [Синхронная отправка](#synchronous-dispatching)
    - [Массовая отправка job](#dispatching-jobs-in-bulk)
    - [Уникальные job](#unique-jobs)
    - [Job с debounce](#debounced-jobs)
- [Повторы и тайм-ауты](#job-options)
    - [Ограничение числа ошибок](#limiting-errors)
- [Внутри job](#inside-a-job)
    - [Возврат в queue, удаление и завершение с ошибкой](#releasing-deleting-and-failing)
    - [Обработка сбоев](#handling-failures)
- [Middleware для job](#job-middleware)
    - [Определение middleware](#defining-middleware)
    - [Назначение middleware для job](#assigning-middleware-to-jobs)
- [Цепочки job](#job-chains)
    - [Добавление job в цепочку](#adding-jobs-to-the-chain)
    - [Сбои в цепочках](#chain-failures)
- [Объединение job в batch](#job-batches)
    - [Таблицы для batch](#the-batches-tables)
    - [Callback для batch](#batch-callbacks)
    - [Цепочки и batch](#chains-and-batches)
    - [Добавление job и отмена batch](#adding-jobs-and-cancelling-batches)
    - [Просмотр состояния batch](#inspecting-batches)
    - [Сбои в batch](#batch-failures)
    - [Удаление старых batch](#pruning-batches)
- [Запуск worker](#running-the-worker)
    - [Опции worker](#worker-options)
    - [Одновременная обработка в worker](#worker-concurrency)
    - [Запуск worker в production](#running-workers-in-production)
    - [Запуск worker на Laravel Cloud](#laravel-cloud-workers)
    - [Перезапуск worker](#restarting-workers)
    - [Приостановка queue](#pausing-queues)
    - [Подсчёт job](#counting-jobs)
- [Job, завершившиеся ошибкой](#failed-jobs)
- [События](#events)
- [Написание драйвера](#writing-a-driver)
- [Тестирование](#testing)
    - [Fake для queue](#faking-the-queue)
    - [Тестирование job](#testing-a-job)
    - [Тестирование цепочек](#testing-chains)
    - [Тестирование batch](#testing-batches)
    - [Тестирование worker](#testing-the-worker)

<a name="introduction"></a>
## Введение

При разработке веб-приложения может возникнуть работа, которую слишком долго выполнять, пока пользователь ждёт ответа. Например, перекодирование загруженного подкаста или отправка серии писем. С помощью queue такую работу можно отложить, оформив её как job. Приложение ответит сразу, а отдельный процесс queue worker выполнит её в фоне.

Laravel предоставляет единый API для работы с queue в базе данных, Redis, Amazon SQS и управляемых queue Laravel Cloud. При переходе между ними менять job не нужно. Каждый job — это структура с методом `Handle`, который вызывается, когда worker, запущенный командой `laravel queue:work`, забирает этот job.

Для быстрой работы, которую допустимо потерять при сбое, подходит [`r.Background`](context.md#background-work). Он выполняет её в текущем процессе без queue. Некоторые возможности Laravel сами отправляют работу в queue. Так, если вызвать `Queue` вместо `Send`, [письма](mail.md#queueing-mail) и [уведомления](notifications.md#queueing-notifications) отправит worker. Обработку события также можно поручить [listener в queue](events.md#queued-listeners).

<a name="connections-and-queues"></a>
### Соединения и queue

Прежде чем отправлять job, важно понимать разницу между соединением и queue. Соединение указывает на бэкенд, в котором хранятся job, например на базу данных или сервер Redis. Queue — именованный список job в соединении. В одном соединении может быть сколько угодно таких списков.

Если при отправке job не указать queue, он попадёт в queue `default` этого соединения. Разные queue позволяют задавать приоритет работы. Например, можно отправить срочные job в queue `high` и указать worker, чтобы он выполнял их в первую очередь:

```shell
laravel queue:work --queue=high,default
```

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel использует соединение `database` для queue и хранит поставленные в неё job в таблице `jobs` в базе данных, к которой ведёт соединение по умолчанию. Если в приложении не задана переменная `DATABASE_URL`, используется соединение `sync`. Оно выполняет каждый job сразу после отправки. Через переменные окружения можно выбрать другое соединение или изменить настройки по умолчанию:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `QUEUE_CONNECTION` | Соединение по умолчанию | `database` или `sync`, если базы данных нет |
| `QUEUE_CACHE_STORE` | Хранилище cache для сигналов, которые получают worker, а также для счётчиков ошибок у job, блокировок для уникальных job и состояния debounce | Хранилище cache по умолчанию |
| `DB_QUEUE_CONNECTION`, `DB_QUEUE_TABLE`, `DB_QUEUE` | [Соединение с базой данных](database.md#using-more-than-one-database), таблицу и queue по умолчанию для соединения `database` | База данных по умолчанию, `jobs` и `default` |
| `REDIS_QUEUE_CONNECTION`, `REDIS_QUEUE` | Соединение с Redis и queue по умолчанию для соединения `redis` | `default` и `default` |
| `DB_QUEUE_FAILED_CONNECTION`, `DB_QUEUE_FAILED_TABLE` | Где хранятся [job, завершившиеся ошибкой](#failed-jobs) | База данных по умолчанию и `failed_jobs` |

У соединений [Amazon SQS](#amazon-sqs) и [Laravel Cloud](#laravel-cloud) свои переменные окружения.

<a name="drivers"></a>
### Драйверы

В Laravel есть несколько встроенных драйверов для queue:

| Драйвер | Что делает |
| --- | --- |
| `database` | Хранит job в [таблице](#the-jobs-table), доступной через одно из ваших [соединений с базой данных](database.md) |
| `redis` | Хранит job в [Redis](#redis) |
| `sqs` | Ставит job в queue [Amazon SQS](#amazon-sqs) |
| `cloud` | Ставит job в [управляемые queue Laravel Cloud](#laravel-cloud) |
| `sync` | Выполняет job в текущем процессе сразу при отправке. Если job возвращает ошибку, её возвращает и вызов отправки |
| `discard` | Отбрасывает отправленные job без выполнения |

Драйвер `sync` удобен при локальной разработке, если вы не хотите запускать отдельный worker. Laravel использует его по умолчанию в тестах. Чтобы полностью отключить выполнение job через queue, задайте `QUEUE_CONNECTION=discard`.

<a name="the-jobs-table"></a>
### Таблица jobs

Драйвер `database` хранит поставленные в queue job в таблице `jobs`. Если [job окончательно завершился ошибкой](#failed-jobs), драйвер переносит его в таблицу `failed_jobs`, где его можно посмотреть и запустить повторно. Миграция `create_jobs_table` в вашем приложении через `queue.CreateTables(ctx)` создаёт эти таблицы и [таблицы для batch](#the-batches-tables). Запустите миграции, прежде чем отправлять job:

```shell
laravel migrate
```

Если нужно добавить таблицы для queue в существующее приложение, вызовите `queue.CreateTables(ctx)` в [миграции](migrations.md). Вызов создаёт таблицы `jobs`, `failed_jobs`, `job_batches` и `job_batch_jobs` с учётом имён из конфигурации (`DB_QUEUE_TABLE` и `DB_QUEUE_FAILED_TABLE`). При любом драйвере job, окончательно завершившиеся ошибкой, записываются в `failed_jobs`. Исключение — управляемые queue в [Laravel Cloud](#laravel-cloud): такие job хранятся в дашборде Laravel Cloud, где их можно посмотреть, запустить повторно или удалить. Чтобы отбрасывать job, завершившиеся ошибкой, без сохранения, задайте `cfg.Queue.Failed.Discard` в [функции `configure`](configuration.md#changing-laravels-configuration) в опциях приложения:

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Failed.Discard = true
}
```

<a name="redis"></a>
### Redis

Чтобы хранить поставленные в queue job в Redis, настройте [соединение с Redis](redis.md#configuration) и задайте `QUEUE_CONNECTION=redis`. Соединение `redis` для queue использует соединение с Redis `default`. Его задают переменные `REDIS_URL` и `REDIS_DB`. По умолчанию это база данных 0 на `redis://127.0.0.1:6379`.

Храните поставленные в queue job в отдельной базе Redis, поскольку очистка [cache](cache.md) удаляет все ключи из его базы. По умолчанию соединение с Redis `default` использует базу данных 0, а `cache` — базу 1. Если в `REDIS_URL` указан номер базы, оба соединения используют её. В этом случае добавьте отдельное соединение с Redis для queue и укажите его имя в `REDIS_QUEUE_CONNECTION`:

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["queues"] = config.RedisConnection{
		URL: env.String("REDIS_QUEUES_URL", "redis://queues.internal:6379"),
	}
}
```

Laravel не добавляет префиксы к ключам queue, поэтому у разных приложений должны быть свои серверы или базы данных Redis. Job, завершившиеся ошибкой, и [batch](#job-batches) по-прежнему записываются в базу данных. Если вам нужны эти записи, оставьте [миграцию таблицы jobs](#the-jobs-table).

<a name="blocking"></a>
#### Блокирующее ожидание

По умолчанию, если у worker нет работы, он ждёт `--sleep` секунд до следующей проверки. Если задать `BlockFor`, worker ждёт ответа Redis не дольше указанного времени и забирает job сразу, как только тот поступает. Задайте `BlockFor` у соединения `redis` в функции `configure`:

```go
redisQueue := cfg.Queue.Connections["redis"]
redisQueue.BlockFor = 5 * time.Second
cfg.Queue.Connections["redis"] = redisQueue
```

<a name="amazon-sqs"></a>
### Amazon SQS

Чтобы использовать [Amazon SQS](https://aws.amazon.com/sqs/) для queue, задайте `QUEUE_CONNECTION=sqs`. Соединение `sqs` можно настроить через следующие переменные окружения:

| Переменная | Описание | По умолчанию |
| --- | --- | --- |
| `SQS_REGION` | Регион AWS для ваших queue | Значение `AWS_DEFAULT_REGION`, а если оно не задано — [регион, который определяет AWS](filesystem.md#aws-credentials), например по `AWS_REGION` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Учётные данные AWS | [Цепочка поиска учётных данных по умолчанию](filesystem.md#aws-credentials), например роль IAM контейнера |
| `SQS_PREFIX` | Базовый URL для ваших queue (`https://sqs.us-east-1.amazonaws.com/123456789012`) | Поиск URL каждой queue по имени |
| `SQS_SUFFIX` | Суффикс, который добавляется к имени каждой queue (`-production`) | Без суффикса |
| `SQS_QUEUE` | Queue по умолчанию для соединения | `default` |
| `AWS_ENDPOINT_URL_SQS` | Свой endpoint SQS, например для локального эмулятора | Endpoint AWS для выбранного региона |
| `SQS_OVERFLOW_ENABLED`, `SQS_OVERFLOW_STORE` | Хранение payload, превышающих лимит SQS, в хранилище cache | Выключено, используется хранилище cache по умолчанию |

Каждое имя queue напрямую соответствует queue в SQS. С указанными выше префиксом и суффиксом queue `emails` получит URL `https://sqs.us-east-1.amazonaws.com/123456789012/emails-production`. Laravel не создаёт queue в SQS. Сначала создайте их в AWS. Чтобы включить длительный опрос и позволить свободным worker ждать новых job без лишних запросов, задайте в AWS время ожидания сообщения для каждой queue (до 20 секунд).

Можно отправлять job с задержкой дольше установленного SQS лимита в 15 минут. Laravel удержит их до нужного момента. Job из SQS, завершившиеся ошибкой, записываются в [таблицу `failed_jobs`](#the-jobs-table), поэтому оставьте миграцию, если вы их сохраняете.

<a name="fifo-queues"></a>
#### Queue FIFO

Любая queue, имя которой оканчивается на `.fifo`, считается queue FIFO в SQS. В каждой группе сообщений job выполняются по одному, в порядке отправки. Если задан `SQS_SUFFIX`, Laravel вставляет суффикс перед `.fifo`: из `orders.fifo` получается `orders-production.fifo`. Чтобы указать группу сообщений, используйте `OnGroup`. Все job, отправленные без указания группы, попадают в одну общую группу. Например, этот обработчик выделяет каждому покупателю отдельную группу. Заказы одного покупателя отправляются в том порядке, в котором он их оформил, а заказы других покупателей обрабатываются параллельно:

```go
func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.OnQueue("orders.fifo").
		OnGroup(fmt.Sprintf("customer-%d", order.CustomerID)).
		Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если отправить [цепочку](#job-chains) или [batch](#job-batches) с `OnGroup`, все входящие в них job попадут в указанную группу.

В SQS queue FIFO отбрасывает job, если его ID дедупликации совпадает с ID другого job, отправленного за последние пять минут. По умолчанию Laravel генерирует уникальный ID при каждой отправке, поэтому даже повторно отправленные job выполняются отдельно. Чтобы исключить дубликаты, например если покупатель дважды нажал кнопку отправки заказа, передайте свой `DeduplicationID`:

```go
_, err := queue.OnQueue("orders.fifo").
	DeduplicationID(fmt.Sprintf("ship-order-%d", order.ID)).
	Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
```

ID дедупликации относится к одному job. При отправке цепочки с `DeduplicationID` он присваивается первому job. Отправка через `Bulk` или отправка batch с несколькими job завершится ошибкой, поскольку queue сохранила бы только первый из них.

В SQS queue FIFO не поддерживает задержку для отдельных сообщений, поэтому отправляйте отложенные job в стандартную queue. Другие драйверы игнорируют `OnGroup` и `DeduplicationID`.

<a name="large-payloads"></a>
#### Большие payload

Размер сообщения в SQS ограничен 1 МиБ. Попытка отправить job большего размера возвращает ошибку. Чтобы разрешить большие payload, задайте `SQS_OVERFLOW_ENABLED=true`. Payload, которые превышают лимит, будут храниться в [cache](cache.md), а сообщение SQS будет содержать только ключ cache. Чтобы выбрать конкретное хранилище, задайте `SQS_OVERFLOW_STORE`. Если не задать эту переменную, будет использовано хранилище по умолчанию. Используйте хранилище cache, общее для всех процессов, например `database` или `redis`, чтобы каждый worker мог прочитать payload.

<a name="laravel-cloud"></a>
### Laravel Cloud

Платформа [Laravel Cloud](https://laravel.com/cloud) предоставляет полностью управляемую инфраструктуру queue с автомасштабированием и без настройки AWS. Управляемые queue автоматически масштабируются при резком росте числа job. Вам не нужно создавать queue в SQS, управлять учётными данными IAM или рассчитывать мощности серверов для queue. Приложения с управляемыми queue автоматически получают настроенное соединение `cloud`. Чтобы использовать его по умолчанию, задайте `QUEUE_CONNECTION=cloud`.

Управляемые queue работают на SQS и поддерживают все возможности [драйвера `sqs`](#amazon-sqs), включая [queue FIFO](#fifo-queues) и [большие payload](#large-payloads). Хранение payload, превышающих лимит, можно включить в настройках queue в Laravel Cloud или через `CLOUD_QUEUE_OVERFLOW_ENABLED` и `CLOUD_QUEUE_OVERFLOW_STORE`. Дашборд Laravel Cloud отслеживает ход выполнения каждого job и хранит job, окончательно завершившиеся ошибкой, вместо записи в таблицу `failed_jobs`. Такие job можно посмотреть, запустить повторно или удалить прямо из дашборда.

<a name="defining-your-own-connections"></a>
### Настройка своих соединений

Если нужно дополнительное соединение, например `reports`, которое хранит job в таблице `report_jobs` через `reporting` ([соединение с базой данных](database.md#using-more-than-one-database)), добавьте его в `cfg.Queue.Connections` в [функции `configure`](configuration.md#changing-laravels-configuration) в опциях приложения. Laravel вызывает `configure` с уже заданными соединениями по умолчанию как для приложения, так и для его тестов. Несколько соединений могут использовать один драйвер с разными настройками:

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Connections["reports"] = config.QueueConnection{
		Driver:     "database",
		Connection: "reporting",
		Table:      "report_jobs",
		Queue:      "reports",
	}
}
```

Затем можно отправлять job в соединение по имени, как показано в разделе [«Соединения, queue и задержки»](#connections-queues-and-delays).

<a name="creating-jobs"></a>
## Создание job

Job — это структура с методом `Handle(ctx context.Context) error`. В новых приложениях job находятся в пакете `jobs`. В `jobs.All` указывают по одному значению каждого типа job, чтобы worker мог найти нужный тип при выполнении. Команда `make:job` создаёт job и добавляет его в этот список:

```shell
laravel make:job ProcessPodcast
```

Предположим, вы пишете приложение для публикации подкастов. Оно обрабатывает каждый загруженный эпизод перед публикацией. Этот job получает ID подкаста и во время выполнения читает модель `models.Podcast` из базы:

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/store"
)

type ProcessPodcast struct {
	PodcastID int64
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	if err != nil {
		return err
	}

	return store.ProcessPodcast(ctx, podcast)
}
```

Если вы пишете job вручную, сами добавьте его в `jobs.All`:

```go
// jobs/jobs.go
package jobs

var All = []any{
	ProcessPodcast{},
}
```

Job может находиться и в вашем пакете, рядом с кодом, который его отправляет. Например, job `FulfillOrder` можно разместить в `store`, рядом с функцией `store.PlaceOrder`, которая ставит его в queue. Если бы `FulfillOrder` находился в `jobs`, ему пришлось бы импортировать `store` для выполнения работы, а `store` импортировал бы `jobs` для отправки. Go запрещает такие циклические импорты. Чтобы создать job в своём пакете, укажите имя пакета перед именем типа:

```shell
laravel make:job store.FulfillOrder
```

Команда создаёт `store/fulfill_order.go` и добавляет `store.FulfillOrder{}` в `jobs.All`. Подробнее об организации пакетов приложения читайте в разделе [«Добавление своих пакетов»](structure.md#adding-your-own-packages) руководства по структуре приложения.

Пока worker не запустит job, его экспортируемые поля хранятся в queue в формате JSON. Поэтому передавайте в них простые данные или [модели](#models-in-jobs). Соединения с базой данных и открытые файлы для этого не подходят. Тег `json` позволяет переименовать поле, а `json:"-"` — исключить его.

При успешном выполнении `Handle` возвращает `nil`, при сбое — ошибку. Контекст `ctx` содержит приложение, поэтому job, как и консольная команда, получает через `ctx` доступ к базе данных, cache, queue и конфигурации. При этом у него нет HTTP-запроса, сессии или вошедшего пользователя. Laravel переносит [значения log](context.md#adding-to-the-context) из контекста, который отправил job (например, активного tenant), в `ctx` этого job.

<a name="models-in-jobs"></a>
### Модели в job

В полях job можно хранить [модели](models.md) напрямую, чтобы не сохранять ID и не читать запись вручную. Пометьте поле модели тегом `queue:"model"`, и в queue сохранится только ID модели. Перед вызовом `Handle` worker заново читает строку, поэтому job всегда работает со свежими данными:

```go
// jobs/send_welcome_email.go
package jobs

import (
	"context"

	"app/models"
)

type SendWelcomeEmail struct {
	User models.User `queue:"model"`
}

func (j SendWelcomeEmail) Handle(ctx context.Context) error {
	// Send the welcome email to j.User.Email...

	return nil
}
```

При отправке передавайте уже сохранённую модель (`jobs.SendWelcomeEmail{User: user}`). Если у модели нет ID, отправка завершится ошибкой. Для поля `*models.User` тоже сохраняется только ID пользователя. Такое поле может содержать нулевой указатель. Для поля `[]models.User` сохраняется ID каждого пользователя. Отношения не сохраняются, поэтому загрузите те, которые нужны `Handle`, через `model.Load(ctx, &j.User, "posts")`.

Если модель хранится в [другой базе данных](database.md#using-more-than-one-database), например в базе для отчётов, укажите имя её соединения в теге:

```go
type SummarizeRegion struct {
	Region models.Region `queue:"model,connection=reporting"`
}
```

Если к моменту запуска job строки модели уже нет, worker удаляет job без выполнения. Например, нет смысла отправлять приветственное письмо пользователю, который уже удалил аккаунт. Повторный запуск всё равно не восстановит строку. Worker записывает в log каждый такой случай на уровне `INFO` с указанием отсутствующей модели и её ID, а событие [`JobProcessed`](#events) сообщает об исходе `queue.MissingModels`. Если поле содержит slice, worker исключает модели, чьи строки удалены, и job выполняется с оставшимися.

Если удалённый job входит в [цепочку](#job-chains), остальные её job не выполняются, а [callback `Catch` цепочки](#chain-failures) не вызывается, поскольку ни один job не завершился ошибкой. В [batch](#job-batches) такой job и оставшаяся часть его цепочки считаются пропущенными. Batch всё равно может завершиться и вызвать свои callback `Then`.

Иногда удалённая строка означает сбой. Например, счёт, по которому job должен списать деньги, никогда не должен исчезать, а цепочке может потребоваться отменить предыдущие шаги в `Catch`. В таких случаях задайте опцию `FailWhenMissingModels`, чтобы job окончательно завершался ошибкой `*queue.MissingModelsError`:

```go
func (ChargeInvoice) JobOptions() queue.Options {
	return queue.Options{FailWhenMissingModels: true}
}
```

Даже при включённой опции `FailWhenMissingModels` метод `Failed` у job не вызывается, поскольку worker не может прочитать модели этого job для передачи в метод.

Job для [listener в queue](events.md#queued-listeners) тоже может хранить модели в полях с тегом `queue:"model"`. Например, listener события `model.Created[models.User]`, работающий через queue, может сохранить `e.Model` в поле своего job с тегом `queue:"model"`.

<a name="services-in-jobs"></a>
### Сервисы в job

В полях job хранятся данные и модели. Если job нужен ваш сервис, например клиент платёжного провайдера, его нельзя передать в поле. Доступ к [сервисам приложения](services.md) можно получить через `ctx` с помощью `services.From`:

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	InvoiceID int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.InvoiceID)
}
```

Метод `Failed` у job, его middleware и callback для batch тоже получают доступ к сервисам через свой `ctx`. В тестах job выполняются в тестовом приложении. Если тест [заменяет сервис](#testing-a-job), его job используют новый сервис.

Во время выполнения job отправивший его пользователь недоступен. Если он нужен, передайте его модель в одном из полей job. Чтобы выполнить код, который читает вошедшего пользователя или проверяет его право на действие, выполните вход от имени этого пользователя через [`auth.WithUser`](authentication.md#retrieving-the-logged-in-user).

<a name="job-names"></a>
### Имена job

Laravel записывает имя каждого job в payload в queue. Когда worker выполняет job, Laravel по этому имени находит его тип. По умолчанию имя состоит из пути к пакету и имени типа, например `app/jobs.ProcessPodcast`. Если переименовать или переместить тип, для уже поставленных в queue job не удастся найти тип для выполнения. Чтобы имя job не менялось при рефакторинге, добавьте метод `JobName`:

```go
func (ProcessPodcast) JobName() string { return "podcasts.process" }
```

У job, уже находящихся в queue, остаются те поля, с которыми их сохранили. При чтении такого job у нового поля будет нулевое значение. Выберите его так, чтобы сохранить поведение старых job. При переименовании поля оставьте прежнее имя в теге `json`, чтобы ранее отправленные job по-прежнему десериализовались. Например, в этом job поле `PodcastID` переименовали в `EpisodeID` и добавили `IncludeTimestamps`. У job, отправленных до изменения, новое поле будет иметь ложное значение:

```go
type TranscribeEpisode struct {
	EpisodeID         int64 `json:"PodcastID"`
	IncludeTimestamps bool
}
```

Если вы добавляете в job поле для модели, используйте указатель или slice. При чтении job, уже находящихся в queue, вы получите нулевой указатель или пустой slice.

<a name="dispatching-jobs"></a>
## Отправка job

Написав job, передайте его в `queue.Dispatch`. Этот вызов ставит job в queue через соединение по умолчанию. Следующий обработчик создаёт подкаст и отправляет его на фоновую обработку:

```go
package podcasts

import (
	"go.laravel.com/model"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
	"app/models"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(r, &podcast); err != nil {
		return web.Fail(err)
	}

	if _, err := queue.Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/podcasts")
}
```

`Dispatch` возвращает `queue.JobID` этого job или пустой `queue.JobID`, если блокировку уже удерживает [уникальный job](#unique-jobs). Отправлять job можно из обработчиков, консольных команд, задач по расписанию, listener и других job. Обработчики передают `r`, остальные передают полученный `ctx`.

<a name="connections-queues-and-delays"></a>
### Соединения, queue и задержки

Иногда job нужно отправить в другую queue, использовать другое соединение или отложить запуск. Начните с `queue.OnConnection`, `queue.OnQueue` или `queue.Delay`, а остальные вызовы добавьте в цепочку перед `Dispatch`:

```go
_, err := queue.OnConnection("reports").
	OnQueue("podcasts").
	Delay(10*time.Minute).
	Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

Если job должен выполниться в определённое время, например отправить напоминание за час до начала события, используйте `queue.DelayUntil`. Вычислять задержку вручную не нужно. Задержка отсчитывается по часам приложения, поэтому в тесте, который [переводит время](testing.md#time-travel), она будет такой, как ожидается:

```go
_, err := queue.DelayUntil(event.StartsAt.Add(-time.Hour)).
	Dispatch(r, jobs.SendReminder{EventID: event.ID})
```

Если указанное время уже прошло, job запустится без ожидания. Соединение `sync` игнорирует задержки и выполняет job сразу.

Чтобы при каждой отправке job по умолчанию попадал в определённую queue, задайте [опцию `Queue`](#job-options) в самом job (`queue.Options{Queue: "podcasts"}`). Вызов `OnQueue` при отправке переопределяет эту настройку.

<a name="jobs-and-database-transactions"></a>
### Транзакции базы данных

Если отправить job внутри [транзакции базы данных](database.md#transactions) с её `ctx`, Laravel поставит job в queue только после commit самой внешней транзакции. При откате транзакции Laravel отбросит job. Так worker не начнёт обработку, пока записи в базе данных ещё не видны:

```go
err := db.Transaction(r, func(ctx context.Context) error {
	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(ctx, &podcast); err != nil {
		return err
	}

	_, err := queue.Dispatch(ctx, jobs.ProcessPodcast{PodcastID: podcast.ID})

	return err
})
```

Внутри транзакции `Dispatch` сразу возвращает `JobID`, а job попадает в queue после commit транзакции. Отправка через `Bulk`, [цепочки](#job-chains) и [batch](#job-batches) тоже ждёт commit. Если отправить job в queue после commit не удалось, данные остаются сохранёнными, а `db.Transaction` сообщает об ошибке, не возвращая её. Подробнее об этом в разделе [«Работа после commit»](database.md#after-commit-work).

[События](events.md#database-transactions), отправленные внутри транзакции, также выполняются только после её commit.

<a name="synchronous-dispatching"></a>
### Синхронная отправка

Чтобы выполнить job сразу в текущем процессе, минуя queue, вызовите `queue.DispatchSync`. Например, это удобно в консольной команде, которую вы запускаете вручную и хотите дождаться её завершения:

```go
err := queue.DispatchSync(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

Job проходит обычный жизненный цикл, включая свой [middleware](#job-middleware). Вызов `DispatchSync` возвращает ошибку из `Handle`, если она возникла. В отличие от `Dispatch`, этот вызов выполняет job сразу, даже внутри открытой транзакции базы данных. Поэтому job видит записи этой транзакции, которые ещё не прошли commit.

<a name="dispatching-jobs-in-bulk"></a>
### Массовая отправка job

Чтобы поставить в queue сразу много job, например по одному для каждого подписчика подкаста, передайте сами job или типизированный slice с ними в `queue.Bulk`. Laravel отправит их за минимально возможное число запросов к бэкенду, без отдельной отправки каждого job:

```go
subscriberIDs, err := db.Table("subscribers").
	WhereEq("podcast_id", podcast.ID).
	Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

notify := make([]jobs.NotifySubscriber, len(subscriberIDs))
for i, id := range subscriberIDs {
	notify[i] = jobs.NotifySubscriber{PodcastID: podcast.ID, SubscriberID: id}
}

if _, err := queue.OnQueue("notifications").Bulk(r, notify); err != nil {
	return web.Fail(err)
}
```

`Bulk` возвращает ID job в том же порядке. Если отправка прервётся на середине, часть job уже может оказаться в queue. Если нужно отслеживать группу job как одно целое или вызывать callback после завершения всех job, используйте [batch](#job-batches).

<a name="unique-jobs"></a>
### Уникальные job

Иногда нужно, чтобы в queue одновременно находился только один экземпляр job. Задайте `Unique: true` в `JobOptions`, чтобы Laravel не принимал повторные отправки, пока уже отправленный экземпляр ждёт запуска или выполняется:

```go
type UpdateSearchIndex struct{}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{Unique: true}
}

func (UpdateSearchIndex) Handle(ctx context.Context) error {
	// Update the search index...

	return nil
}
```

Пока `UpdateSearchIndex` ждёт в queue или выполняется, Laravel молча игнорирует повторные отправки независимо от соединения и queue. Блокировка снимается автоматически, когда job завершает работу или окончательно завершается ошибкой.

> [!WARNING]
> Уникальные job используют [атомарные блокировки в cache](cache.md#atomic-locks). У всех процессов, отправляющих job, и у всех worker должно быть общее [хранилище cache для queue](#configuration), например `database` или `redis`.

<a name="unique-id-and-lock-duration"></a>
#### Уникальный ID и время действия блокировки

По умолчанию уникальность определяется только типом job. Чтобы job для разных записей могли выполняться одновременно, например при обновлении поисковых индексов разных товаров, определите метод `UniqueID() string`. Чтобы ограничить время действия блокировки, можно задать `UniqueFor` вместо `Unique`:

```go
type UpdateSearchIndex struct {
	ProductID int64
}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{UniqueFor: time.Hour}
}

func (j UpdateSearchIndex) UniqueID() string {
	return strconv.FormatInt(j.ProductID, 10)
}

func (j UpdateSearchIndex) Handle(ctx context.Context) error {
	// Update the product's search index...

	return nil
}
```

С опцией `UniqueFor: time.Hour` Laravel игнорирует повторные отправки для одного и того же товара до успешного выполнения job, его окончательного завершения с ошибкой или истечения часа. Задержки и повторы входят в этот час. Ограничение времени действия блокировки также не даёт потерянному или удалённому при очистке job удерживать её бессрочно.

В [цепочке](#job-chains) блокировка текущего job снимается до отправки следующего. Если блокировка для следующего job уже захвачена, оставшаяся часть цепочки пропускается. Для job в [batch](#job-batches) и при прямых вызовах `DispatchSync` уникальность не проверяется. Чтобы сохранить *последний* отправленный job вместо первого, используйте [job с debounce](#debounced-jobs).

<a name="debounced-jobs"></a>
### Job с debounce

Когда один и тот же job могут отправить несколько раз подряд за короткое время, иногда достаточно выполнить только последний. Например, если пост отредактировали трижды за несколько секунд, его поисковый индекс нужно обновить лишь раз. Задайте опцию `DebounceFor` и добавьте метод `DebounceID`, чтобы собрать в группы отправки, в которых новые заменяют предыдущие:

```go
type UpdateSearchIndex struct {
	PostID int64
}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{DebounceFor: 30 * time.Second}
}

func (j UpdateSearchIndex) DebounceID() string {
	return strconv.FormatInt(j.PostID, 10)
}

func (j UpdateSearchIndex) Handle(ctx context.Context) error {
	// Update the post's search index...

	return nil
}
```

После каждой отправки должно пройти 30 секунд, прежде чем job сможет запуститься. Когда подходит его очередь, worker отбрасывает job, если для того же поста ещё ждёт запуска job, отправленный позднее. Без метода `DebounceID` любая новая отправка job этого типа заменяет предыдущие.

Если правки поступают непрерывно, каждая отправка будет заново запускать отсчёт и ожидание может затянуться на неопределённое время. Чтобы ограничить общую задержку, задайте `MaxWait`. Как только самый ранний из ожидающих job прождёт столько времени, следующий отправленный job выполнится сразу:

```go
return queue.Options{DebounceFor: 30 * time.Second, MaxWait: 2 * time.Minute}
```

Laravel хранит состояние debounce в [хранилище cache для queue](#configuration). Используйте общее хранилище, например `database` или `redis`. Соединение `sync` выполняет job сразу, поэтому debounce в нём не применяется.

<a name="job-options"></a>
## Повторы и тайм-ауты

По умолчанию, если job возвращает ошибку или вызывает панику, повторной попытки не будет. Job, который обращается к другому сервису, может завершиться успешно со второй попытки. В методе `JobOptions` можно настроить повторы, backoff и тайм-ауты выполнения:

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "podcasts",
		Tries:   3,
		Backoff: []time.Duration{10 * time.Second, time.Minute},
		Timeout: 2 * time.Minute,
	}
}
```

С такими опциями после ошибки job ждёт 10 секунд до второй попытки и минуту до третьей. Если и третья попытка не удалась, job окончательно завершается ошибкой. Каждый элемент `Backoff` задаёт задержку перед соответствующим повтором, а последнее значение используется и для всех последующих повторов.

| Опция | Описание | По умолчанию |
| --- | --- | --- |
| `Queue` | Queue по умолчанию, если при отправке не вызван `OnQueue` | Queue по умолчанию для соединения |
| `Tries` | Максимальное число попыток, включая те, после которых job возвращается в queue | `1` |
| `Backoff` | Время ожидания перед каждым повтором | Без задержки |
| `Timeout` | Максимальная длительность одной попытки | 60 секунд |
| `RetryFor` | Время с момента отправки, в течение которого можно повторять job. Заменяет `Tries` | Без ограничения |
| `MaxErrors` | Максимальное число неудачных попыток до [прекращения повторов](#limiting-errors) | Определяется опцией `Tries` |
| `Unique`, `UniqueFor` | Игнорируют повторные отправки [уникальных job](#unique-jobs) | Повторные отправки принимаются |
| `DebounceFor`, `MaxWait` | Интервал дедупликации для [job с debounce](#debounced-jobs) | Без debounce |
| `FailWhenMissingModels` | Завершает job ошибкой, если [строка модели отсутствует](#models-in-jobs) | Удаляет job |

Worker вызывает `JobOptions` у job, прочитанного из queue. Поэтому после deploy нового кода изменения в методе распространяются и на те job, которые уже ждут в queue. Метод получает сам job и может брать опции из его полей, например значение `Tries`, заданное кодом, который отправил job.

Когда job превышает свой `Timeout`, worker отменяет контекст попытки `ctx` и завершает её ошибкой `*queue.TimeoutError`. Go не может остановить горутину извне. Передавайте `ctx` в запросы к базе данных и другие запросы этого job, и они остановятся, когда контекст завершится.

Если попытка завершилась ошибкой и job будет запущен повторно, worker записывает ошибку в log как предупреждение. Когда job окончательно завершается ошибкой, worker записывает его в [таблицу job, завершившихся ошибкой](#failed-jobs), вызывает его [метод `Failed`](#handling-failures) и сообщает об ошибке. Она попадает в log и передаётся в настроенную вами [систему отчётности об ошибках](errors.md#reporting-errors). Job с `RetryFor` окончательно завершается ошибкой, как только становится ясно, что время на повторы истечёт до следующей попытки. При этом у job сохраняется ошибка завершившейся попытки.

<a name="limiting-errors"></a>
### Ограничение числа ошибок

Job, который [неоднократно возвращает себя в queue](#releasing-deleting-and-failing), например из-за внешнего ограничения частоты, может потребовать много попыток, но при неожиданных ошибках должен быстро завершаться ошибкой. Сочетайте `RetryFor` с `MaxErrors`, чтобы job мог возвращаться в queue в пределах отведённого времени и окончательно завершался после заданного числа ошибок:

```go
func (SyncContacts) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour, MaxErrors: 3}
}
```

Worker ведут счёт ошибок в [хранилище cache для queue](#configuration). Используйте общее хранилище, например `database` или `redis`.

<a name="inside-a-job"></a>
## Внутри job

Внутри job можно вызвать `queue.AttemptOf(ctx)`, чтобы получить сведения о текущем выполнении. Метод `Number()` возвращает номер попытки, начиная с 1, а `ID()` возвращает `JobID`:

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	attempt := queue.AttemptOf(ctx)
	slog.InfoContext(ctx, "processing podcast", "id", attempt.ID(), "run", attempt.Number())

	// ...

	return nil
}
```

Имя, соединение и queue текущего job можно узнать через `Name()`, `Connection()` и `Queue()`.

<a name="releasing-deleting-and-failing"></a>
### Возврат в queue, удаление и завершение с ошибкой

Job может управлять собственным жизненным циклом, возвращая одну из ошибок пакета queue из метода `Handle`. Например, этот job удаляет себя, если подкаст удалён, и возвращает себя в queue, если аудио ещё загружается:

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	switch {
	case errors.Is(err, sql.ErrNoRows):
		return queue.Delete()
	case err != nil:
		return err
	case !podcast.Uploaded:
		return queue.Release(30 * time.Second)
	}

	// Process the uploaded podcast...

	return nil
}
```

- Вызов `queue.Release(delay)` возвращает job в его queue для повторного запуска после указанной задержки. Такие попытки учитываются в `Tries`. Если job часто возвращается в queue, используйте `RetryFor`, как показано в разделе [«Ограничение числа ошибок»](#limiting-errors).
- Вызов `queue.Delete()` удаляет job из queue без повторной попытки.
- Вызов `queue.Fail(err)` окончательно завершает job ошибкой `err` без дальнейших попыток.

Любая другая ошибка завершает попытку неудачей. Worker повторит job, если это разрешено его опциями. Единственное исключение — ошибка [ограничения частоты](rate-limiting.md#outside-a-request) `*rate.TooManyAttemptsError`. Если вернуть её, job попадёт обратно в queue и будет ждать, пока лимит позволит ему выполниться. Если ожидание выйдет за пределы `RetryFor`, job окончательно завершится ошибкой.

<a name="handling-failures"></a>
### Обработка сбоев

Если job окончательно завершился ошибкой, может понадобиться уведомить пользователя или убрать результаты незавершённой работы. Добавьте метод `Failed` рядом с `Handle`, и worker вызовет его с ошибкой, на которой завершился job. Например, этот метод записывает ошибку в данные подкаста, чтобы приложение могло показать его владельцу, что пошло не так:

```go
func (j ProcessPodcast) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", j.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

Метод `Failed` получает новую копию job, десериализованную из сохранённого payload. Модели из полей читаются заново, поэтому изменения, которые `Handle` внёс в свою копию, не передаются. Любую ошибку, возвращённую `Failed`, worker записывает в log.

<a name="job-middleware"></a>
## Middleware для job

Если в нескольких job действуют одинаковые проверки или ограничения частоты, вынесите их в middleware для job. Например, можно соблюдать лимит почтового провайдера на отправку или пропускать пользователей, которые не подтвердили адрес. Так эту логику не придётся повторять в каждом методе `Handle`. Чтобы запретить одновременное выполнение нескольких экземпляров одного job, используйте в middleware [блокировку в cache](cache.md#atomic-locks).

<a name="defining-middleware"></a>
### Определение middleware

Middleware для job — это `queue.Middleware`, функция, которая получает контекст попытки `ctx` и функцию `next` для выполнения оставшейся части job. Например, этот middleware [ограничивает частоту](rate-limiting.md#outside-a-request) выполнения job для отправки почты: не более 14 в секунду суммарно по всем worker. Если лимит превышен, `rate.Attempt` возвращает `*rate.TooManyAttemptsError`, и worker возвращает job в queue, пока лимит снова не позволит его выполнить:

```go
// jobs/middleware.go
package jobs

import (
	"context"

	"go.laravel.com/rate"
)

func MailRateLimit(ctx context.Context, next func(ctx context.Context) error) error {
	if _, err := rate.Attempt(ctx, "mail", rate.PerSecond(14)); err != nil {
		return err
	}

	return next(ctx)
}
```

Вызов `next(ctx)` выполняет оставшуюся часть job и возвращает её ошибку. Middleware может выполнять код до и после `Handle` или вовсе пропустить этот метод. Middleware получает тот же `ctx`, что и job, поэтому может вызвать `queue.AttemptOf(ctx)` и вернуть `queue.Release`, `queue.Delete` или `queue.Fail`, как это сделал бы `Handle`.

Чтобы передать данные из job в middleware, например ID пользователя, напишите функцию, которая принимает эти данные и возвращает `queue.Middleware`. При [назначении middleware для job](#assigning-middleware-to-jobs) вызовите эту функцию с полями job: `SkipUnverifiedUsers(j.UserID)`. Например, этот middleware удаляет job, если пользователь не подтвердил адрес электронной почты:

```go
func SkipUnverifiedUsers(userID int64) queue.Middleware {
	return func(ctx context.Context, next func(ctx context.Context) error) error {
		user, err := model.Find[models.User](ctx, userID)
		switch {
		case errors.Is(err, sql.ErrNoRows):
			return queue.Delete()
		case err != nil:
			return err
		case user.EmailVerifiedAt == nil:
			return queue.Delete()
		}

		return next(ctx)
	}
}
```

Middleware также может перехватывать ошибки, которые возвращает job. Например, при ошибке в `Handle` этот middleware возвращает job в queue, и попытка не считается неудачной:

```go
func ReleaseOnError(ctx context.Context, next func(ctx context.Context) error) error {
	if err := next(ctx); err != nil {
		slog.WarnContext(ctx, "releasing the job after an error", "error", err)

		return queue.Release(time.Minute)
	}

	return nil
}
```

<a name="assigning-middleware-to-jobs"></a>
### Назначение middleware для job

Чтобы назначить middleware для job, добавьте метод `Middleware`, который их возвращает. Worker вызывает этот метод у job, прочитанного из queue. Поэтому метод может передавать поля job в middleware:

```go
type SendNewsletter struct {
	UserID      int64
	RetryErrors bool
}

func (j SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return []queue.Middleware{SkipUnverifiedUsers(j.UserID), MailRateLimit}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	// Send the newsletter...

	return nil
}
```

Middleware для job выполняются в порядке перечисления. Здесь первым выполняется `SkipUnverifiedUsers`, который оборачивает `MailRateLimit`, а тот оборачивает `Handle`.

Метод `Middleware` возвращает slice, который можно собрать как любой другой. Чтобы применить middleware только при выполнении условия, добавьте его через `if`:

```go
func (j SendNewsletter) Middleware() []queue.Middleware {
	middleware := []queue.Middleware{SkipUnverifiedUsers(j.UserID)}
	if j.RetryErrors {
		middleware = append(middleware, ReleaseOnError)
	}

	return middleware
}
```

Чтобы использовать один набор middleware в нескольких job, возвращайте его из своей функции и вызывайте эту функцию в методе `Middleware` каждого job:

```go
func Mail() []queue.Middleware {
	return []queue.Middleware{MailRateLimit, ReleaseOnError}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return Mail()
}
```

Заданный для job [`Timeout`](#job-options) действует на его middleware и `Handle` вместе. Middleware выполняется везде, где выполняется job, в том числе в соединении `sync`, при вызове `DispatchSync` и в [тестовых попытках](#testing-a-job).

<a name="job-chains"></a>
## Цепочки job

Цепочка задаёт последовательность job, которые выполняются один за другим. Например, прежде чем опубликовать подкаст, приложение обрабатывает аудио, затем оптимизирует его и только потом выпускает подкаст. Каждый job отправляется только после успеха предыдущего. Если какой-либо job завершился ошибкой, оставшиеся job цепочки не выполняются. Передайте job в нужном порядке в `queue.NewChain` и отправьте цепочку:

```go
func Publish(r *web.Request) *web.Response {
	podcast, err := model.FromRoute[models.Podcast](r)
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.NewChain(
		jobs.ProcessPodcast{PodcastID: podcast.ID},
		jobs.OptimizePodcast{PodcastID: podcast.ID},
		jobs.ReleasePodcast{PodcastID: podcast.ID},
	).Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Если состав цепочки известен только во время выполнения, можно добавить новые job методом `Then`. Он возвращает копию цепочки с новыми job в конце. Например, этот обработчик добавляет шаг расшифровки, только если подкаст ещё не расшифрован:

```go
chain := queue.NewChain(jobs.ProcessPodcast{PodcastID: podcast.ID})
if !podcast.Transcribed {
	chain = chain.Then(jobs.TranscribePodcast{PodcastID: podcast.ID})
}

_, err := chain.Then(jobs.ReleasePodcast{PodcastID: podcast.ID}).Dispatch(r)
```

Каждый job сохраняет заданные для него [опции](#job-options). Прежде чем цепочка продолжится, такой job повторяется по своим правилам. Если job [возвращает себя в queue](#releasing-deleting-and-failing), цепочка ждёт его успешного завершения. Если он удаляет себя, цепочка продолжается. Если job удалён из-за того, что [строка модели исчезла](#models-in-jobs), цепочка прерывается и последующие job не выполняются.

По умолчанию каждый job в цепочке использует своё соединение и свою queue. Чтобы задать общие параметры отправки, например направить все job в одно соединение или одну queue, добавьте `OnConnection`, `OnQueue`, `Delay` или `DelayUntil` в цепочку вызовов перед `Dispatch`. Вызов `Delay` откладывает первый job цепочки:

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	OnConnection("redis").
	OnQueue("podcasts").
	Dispatch(r)
```

> [!NOTE]
> Делайте каждый job цепочки идемпотентным. Если job выполнится успешно, но worker не сможет поставить в queue следующий job цепочки, worker повторит выполнение уже завершившегося job.

<a name="adding-jobs-to-the-chain"></a>
### Добавление job в цепочку

Выполняющийся job может добавить другие job в свою активную цепочку через объект [текущей попытки](#inside-a-job). Метод `PrependToChain` вставляет один или несколько job сразу после текущего, а `AppendToChain` добавляет их в конец цепочки:

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	// ...

	attempt := queue.AttemptOf(ctx)

	// Run next...
	attempt.PrependToChain(TranscribePodcast{PodcastID: j.PodcastID})

	// Run at the end of the chain...
	attempt.AppendToChain(
		NotifyHosts{PodcastID: j.PodcastID},
		UpdatePodcastFeed{PodcastID: j.PodcastID},
	)

	return nil
}
```

Если передать несколько job в `PrependToChain`, они выполнятся в указанном порядке перед всеми оставшимися job цепочки. Добавленные job попадут в queue только в том случае, если текущий job завершится успешно или удалит себя. Если текущий job не входил в цепочку, добавление job создаст новую цепочку.

<a name="chain-failures"></a>
### Сбои в цепочках

Если один из job в цепочке окончательно завершился ошибкой, остальные не выполняются. Чтобы отреагировать на сбой, передайте callback в метод `Catch` цепочки:

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	Catch(jobs.PodcastFailed{PodcastID: podcast.ID}).
	Dispatch(r)
```

Как и job, callback — это структура. Laravel хранит её вместе с цепочкой, пока она не понадобится worker. Поэтому укажите каждый callback в `jobs.All` рядом с job. Добавьте метод `Catch`, который получает ошибку, прервавшую выполнение:

```go
// jobs/podcast_failed.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type PodcastFailed struct {
	PodcastID int64
}

func (c PodcastFailed) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", c.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

Worker вызывает `Catch` сразу, ещё до вызова [метода `Failed`](#handling-failures) у job, завершившегося ошибкой. Callback выполняются сразу, без постановки в queue, и поэтому не повторяются при ошибке. Любую возвращённую ими ошибку worker записывает в log. Если строка одной из моделей callback удалена, worker пропустит callback. Если же метод `JobOptions` задаёт `FailWhenMissingModels`, worker вместо этого запишет в log `*queue.MissingModelsError`. Если нужно выполнить долгую очистку или очистку с повторными попытками, отправьте из callback отдельный job.

Если позже [повторно запустить job, завершившийся ошибкой](#failed-jobs), и он выполнится успешно, цепочка продолжится с оставшимися job.

<a name="job-batches"></a>
## Объединение job в batch

В Laravel можно объединить job в batch, выполнить их параллельно, а по завершении всего batch вызвать callback. Например, если пользователь загрузил CSV-файл с 300 контактами, импорт можно разбить на три job по 100 строк, запустить их параллельно на нескольких worker и отметить импорт завершённым, когда выполнятся все три.

Передайте job в `queue.NewBatch` и отправьте batch. В этом примере `ImportCsv` — job, который импортирует диапазон строк:

```go
func Start(r *web.Request) *web.Response {
	importID, err := r.PathInt("import")
	if err != nil {
		return web.Fail(err)
	}

	batchID, err := queue.NewBatch(
		jobs.ImportCsv{ImportID: importID, From: 1, To: 100},
		jobs.ImportCsv{ImportID: importID, From: 101, To: 200},
		jobs.ImportCsv{ImportID: importID, From: 201, To: 300},
	).
		Name("Import CSV").
		Then(jobs.ImportFinished{ImportID: importID}).
		Catch(jobs.ImportFinished{ImportID: importID}).
		Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect(fmt.Sprintf("/imports/%d/batches/%s", importID, batchID))
}
```

`Dispatch` сохраняет batch, отправляет все его job и возвращает `queue.BatchID`, по которому можно [посмотреть ход выполнения](#inspecting-batches). Job в batch могут завершаться в любом порядке. Чтобы направить все job в batch в нужное соединение или queue либо отложить их, добавьте `OnConnection`, `OnQueue`, `Delay` или `DelayUntil` в цепочку вызовов перед `Dispatch`, как в `queue.NewBatch(...).OnQueue("imports").Dispatch(r)`.

<a name="the-batches-tables"></a>
### Таблицы для batch

Laravel отслеживает ход выполнения batch в двух таблицах базы данных: `job_batches` и `job_batch_jobs`. Миграция `create_jobs_table` в приложении создаёт их через `queue.CreateTables(ctx)` вместе с [таблицей jobs](#the-jobs-table). Запустите миграции перед отправкой первого batch.

Записи о batch хранятся в базе данных, доступной через соединение по умолчанию, независимо от того, какой драйвер выполняет job.

<a name="batch-callbacks"></a>
### Callback для batch

В жизненном цикле batch есть три момента, для которых можно зарегистрировать [callback](#chain-failures). Как и в цепочке, callback — это структуры из списка `jobs.All`. В каждый из этих моментов worker вызывает одноимённый метод:

| Метод | Когда вызывается |
| --- | --- |
| `Then(ctx context.Context) error` | Все job в batch завершились успешно |
| `Catch(ctx context.Context, err error) error` | В batch произошёл первый окончательный сбой job |
| `Finally(ctx context.Context) error` | Каждый job либо завершился успешно, либо завершился ошибкой, либо был пропущен |

Например, этот callback отмечает импорт завершённым или записывает причину сбоя:

```go
// jobs/import_finished.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type ImportFinished struct {
	ImportID int64
}

func (c ImportFinished) Then(ctx context.Context) error {
	_, err := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"completed": true})

	return err
}

func (c ImportFinished) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

Если callback нужны счётчики job в batch, например чтобы записать в log число job, завершившихся ошибкой, его метод может дополнительно принимать `*queue.Batch` после `ctx`. Переданный batch отражает состояние на момент вызова callback:

```go
func (c ImportFinished) Finally(ctx context.Context, batch *queue.Batch) error {
	slog.InfoContext(ctx, "import finished",
		"import", c.ImportID,
		"jobs", batch.TotalJobs,
		"failed", batch.FailedJobs,
	)

	return nil
}
```

У callback цепочки нет batch, поэтому метод `Catch` с параметром `*queue.Batch` получает нулевой указатель. Методы `Then`, `Catch` и `Finally` можно вызывать несколько раз, чтобы зарегистрировать дополнительные callback.

<a name="chains-and-batches"></a>
### Цепочки и batch

В batch могут входить [цепочки job](#job-chains). Каждая цепочка выполняет свои job по очереди, а сама выполняется параллельно с остальными элементами batch:

```go
_, err := queue.NewBatch(
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 1}, jobs.SendReleaseNotification{PodcastID: 1}),
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 2}, jobs.SendReleaseNotification{PodcastID: 2}),
).Then(jobs.ReleaseFinished{}).Dispatch(r)
```

Batch также может быть шагом в цепочке. Цепочка перейдёт к следующему шагу, когда завершатся все job в batch:

```go
_, err := queue.NewChain(
	jobs.FlushPodcastCache{},
	queue.NewBatch(jobs.ReleasePodcast{PodcastID: 1}, jobs.ReleasePodcast{PodcastID: 2}),
	queue.NewBatch(
		jobs.SendReleaseNotification{PodcastID: 1},
		jobs.SendReleaseNotification{PodcastID: 2},
	),
).Dispatch(r)
```

Если batch отменят, например из-за ошибки одного из его job, внешняя цепочка тоже остановится.

<a name="adding-jobs-and-cancelling-batches"></a>
### Добавление job и отмена batch

Job в batch может добавлять в него другие job через объект [текущей попытки](#inside-a-job). Для большого импорта обработчик может отправить batch с одним начальным job, который разобьёт файл в фоне. Тогда не придётся создавать тысячи job во время HTTP-запроса:

```go
// jobs/split_import.go
package jobs

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/queue"
)

type SplitImport struct {
	ImportID int64
}

func (j SplitImport) Handle(ctx context.Context) error {
	total, err := db.Table("imports").WhereEq("id", j.ImportID).Value[int64](ctx, "total_rows")
	if err != nil {
		return err
	}

	attempt := queue.AttemptOf(ctx)
	for from := int64(1); from <= total; from += 100 {
		attempt.AddToBatch(ImportCsv{ImportID: j.ImportID, From: from, To: from + 99})
	}

	return nil
}
```

Batch остаётся открытым, пока не завершатся и все добавленные job. Чтобы отменить batch изнутри job, вызовите `attempt.CancelBatch()`. Worker пропустят job, которые ещё ждут выполнения, а callback `Then` для batch не запустятся. За пределами job batch можно отменить через `queue.CancelBatch(ctx, batchID)`.

<a name="inspecting-batches"></a>
### Просмотр состояния batch

Вызовите `queue.FindBatch`, чтобы найти batch по ID и показать ход выполнения на странице состояния импорта. Если подходящего batch нет, вызов вернёт false:

```go
func Show(r *web.Request) *web.Response {
	batch, ok, err := queue.FindBatch(r, queue.BatchID(r.PathValue("batch")))
	switch {
	case err != nil:
		return web.Fail(err)
	case !ok:
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(batch)
}
```

При сериализации `*queue.Batch` в JSON к его полям добавляются `processed_jobs` и `progress`. Результат можно вернуть напрямую странице, которая периодически запрашивает данные для индикатора прогресса. В batch есть поля `TotalJobs`, `PendingJobs` и `FailedJobs`, метод `Progress()`, который возвращает процент от 0 до 100, а также методы `Finished()` и `Cancelled()`.

<a name="batch-failures"></a>
### Сбои в batch

По умолчанию, если любой job в batch окончательно завершился ошибкой, Laravel отменяет batch, вызывает его callback `Catch` и пропускает оставшиеся job. Чтобы продолжить выполнение оставшихся job, даже если некоторые завершились ошибкой, вызовите `AllowFailures`. Например, это нужно, когда при импорте требуется сохранить все строки, которые удалось обработать:

```go
_, err := queue.NewBatch(importJobs).
	AllowFailures().
	Catch(jobs.ImportFinished{ImportID: importID}).
	Dispatch(r)
```

С опцией `AllowFailures` callback `Catch` запускаются при первом сбое, а callback `Then` — только после того, как все job, завершившиеся ошибкой, успешно выполнятся при повторе. Повторить все job из batch, завершившиеся ошибкой, можно командой `queue:retry-batch`. Без `AllowFailures` batch отменяется при первом сбое, и повторить его job таким способом нельзя:

```shell
laravel queue:retry-batch 01a1cd68-56b9-78a0-97cb-35ffb6a41b05
```

При повторе job может добавить новые job в завершённый batch или возобновить свою цепочку. Тогда batch остаётся открытым, пока эти job не завершатся, а затем снова запускает callback `Finally`. Делайте callback `Finally` идемпотентными.

<a name="pruning-batches"></a>
### Удаление старых batch

Записи о завершённых batch хранятся в базе данных, пока вы их не удалите. Команда `queue:prune-batches` удаляет batch, завершившиеся более 24 часов назад. Чтобы хранить их дольше, передайте `--hours`. [Запланируйте](scheduling.md) ежедневный запуск команды в `commands/schedule.go`:

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("queue:prune-batches --hours=48").Daily()
}
```

Передайте `--unfinished=N`, чтобы также удалить незавершённые batch старше `N` часов, или `--cancelled=N`, чтобы удалить отменённые batch. Удаляйте только те незавершённые batch, job которых вы больше не собираетесь повторять. После удаления их callback уже не выполнятся.

<a name="running-the-worker"></a>
## Запуск worker

Запустите queue worker командой `queue:work`, чтобы начать обработку job из queue:

```shell
laravel queue:work
```

Worker работает непрерывно, пока вы его не остановите. Он выводит имя каждого job без префикса `app/`, исход и длительность выполнения:

```text
◆ jobs.ProcessPodcast  412.4ms
▲ jobs.SendInvoice retrying  18.2ms
  the payment service timed out
```

Worker — долгоживущие процессы. До перезапуска они продолжают выполнять версию кода, с которой стартовали. При локальной разработке можно использовать `npm run dev`, чтобы не держать для worker отдельный терминал. Эта команда запускает веб-сервер, queue worker, планировщик и сервер разработки Vite вместе. При изменении кода Go или файла `.env` она перезапускает веб-сервер и worker:

```shell
npm run dev
```

<a name="worker-options"></a>
### Опции worker

Worker обрабатывает queue по умолчанию в соединении по умолчанию. Можно указать имя конкретного соединения или перечислить несколько queue в порядке приоритета. Если указано несколько queue, worker берёт job из queue с более низким приоритетом только после того, как опустеют все queue с более высоким:

```shell
laravel queue:work redis
laravel queue:work --queue=high,default
```

| Опция | Описание | По умолчанию |
| --- | --- | --- |
| `CONNECTION` | Соединение для queue, которые нужно обрабатывать | Соединение по умолчанию |
| `--queue=high,default` | Queue для обработки в порядке приоритета | Queue по умолчанию для соединения |
| `--concurrency=4` | Число job, которые можно обрабатывать одновременно | `1` |
| `--sleep=3` | Сколько секунд ждать до следующей проверки, если доступных job нет | `3` |
| `--max-jobs=1000` | Завершить работу после обработки указанного числа job | Без ограничения |
| `--max-time=3600` | Завершить работу через указанное число секунд | Без ограничения |
| `--stop-when-empty` | Завершить работу, когда все отслеживаемые queue опустеют | Выключено |

Перед остановкой worker завершает все job, которые уже выполняются.

<a name="worker-concurrency"></a>
### Одновременная обработка в worker

Чтобы один процесс worker мог обрабатывать несколько job одновременно, передайте `--concurrency`:

```shell
laravel queue:work --concurrency=8
```

Каждый job выполняется в своей горутине, поэтому одновременная обработка наиболее эффективна, когда job проводят много времени в ожидании ответа по сети или от базы данных. Можно также запускать несколько процессов worker на одном или нескольких серверах. Каждый job забирает только один worker.

<a name="running-workers-in-production"></a>
### Запуск worker в production

В production запускайте queue worker под управлением менеджера процессов, например systemd или Supervisor. Тогда процессы автоматически перезапустятся, если завершатся:

```ini
# /etc/systemd/system/app-worker.service
[Unit]
Description=Queue worker
After=network.target

[Service]
WorkingDirectory=/srv/app
ExecStart=/srv/app/app queue:work --concurrency=4
Restart=always
KillSignal=SIGTERM
TimeoutStopSec=150

[Install]
WantedBy=multi-user.target
```

При получении `SIGTERM` worker перестаёт забирать новые job и дожидается завершения тех, которые уже выполняются. Задайте в менеджере процессов тайм-аут остановки, превышающий удвоенный `Timeout` самого долгого job. Тогда даже при тайм-ауте на последней попытке у job останется время на выполнение метода `Failed`.

Если worker принудительно остановлен или его сервер вышел из строя, примерно через минуту другой worker заберёт job, которые выполнялись в момент сбоя. Прерванное выполнение засчитывается как одна попытка.

<a name="laravel-cloud-workers"></a>
### Запуск worker на Laravel Cloud

При deploy на [Laravel Cloud](https://laravel.com/cloud) с [управляемыми queue](#laravel-cloud) не нужно настраивать systemd или Supervisor и вручную подбирать размеры кластеров worker. Laravel Cloud непрерывно отслеживает ваши queue и автоматически меняет число одновременно выполняемых job с учётом количества job в queue, задержек и пропускной способности.

При всплесках трафика Laravel Cloud запускает дополнительные worker, чтобы обработать накопившиеся job до того, как вырастет время ожидания. Когда queue простаивают, число worker может снизиться до нуля, поэтому между всплесками вы не платите за простаивающие вычислительные ресурсы. При каждом deploy worker автоматически заменяются, а дашборд Laravel Cloud показывает число job в queue, пропускную способность и job, завершившиеся ошибкой, в реальном времени.

<a name="restarting-workers"></a>
### Перезапуск worker

Worker продолжают выполнять ту версию кода, с которой запустились, поэтому перезапускайте их при каждом deploy. Команда `queue:restart` отправляет всем работающим worker сигнал завершить текущие job и штатно остановиться. Затем менеджер процессов сможет запустить их с новой версией:

```shell
laravel queue:restart
```

Worker читают сигналы перезапуска из [хранилища cache для queue](#configuration). Используйте общее хранилище, например `database` или `redis`.

<a name="pausing-queues"></a>
### Приостановка queue

Чтобы worker перестали забирать job из конкретной queue и продолжили работать, например во время технического обслуживания, приостановите эту queue. Укажите `connection:queue` или передайте только имя queue, чтобы использовать соединение по умолчанию:

```shell
laravel queue:pause database:emails
laravel queue:pause emails
```

Worker доведут до конца уже запущенные job и не будут забирать новые из приостановленной queue, пока вы не возобновите её командой `queue:continue`:

```shell
laravel queue:continue database:emails
```

Передайте `--all` команде `queue:pause` или `queue:continue`, чтобы приостановить или возобновить все queue во всех соединениях. Worker читают сигналы приостановки и перезапуска из одного и того же [хранилища cache для queue](#configuration).

<a name="counting-jobs"></a>
### Подсчёт job

Чтобы отслеживать число job в queue, вызовите `Sizes` на объекте queue приложения. Например, это можно делать в health check по расписанию, который предупредит вас, если в queue накопятся job:

```go
sizes, ok, err := queue.From(ctx).Sizes(ctx, "database", "emails")
if err != nil {
	return err
}

if ok {
	slog.InfoContext(ctx, "emails",
		"pending", sizes.Pending,
		"running", sizes.Reserved,
		"total", sizes.Total(),
	)
}
```

Поле `Pending` показывает число job, готовых к выполнению, `Delayed` — число job, у которых ещё не истекла задержка, а `Reserved` — число job, которые сейчас обрабатываются. У драйверов, которые не умеют считать job, `ok` имеет значение false.

<a name="failed-jobs"></a>
## Job, завершившиеся ошибкой

Не всё идёт по плану. Если job окончательно завершился ошибкой, Laravel записывает его в таблицу `failed_jobs`. Чтобы просмотреть такие job от самых недавних к самым старым, выполните `queue:failed`:

```shell
laravel queue:failed
```

Чтобы повторить job, завершившийся ошибкой, передайте его ID команде `queue:retry`. Чтобы повторить все такие job, передайте `all`. Job возвращаются в исходное соединение и queue, а счётчик попыток начинается заново:

```shell
laravel queue:retry 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:retry all
```

При повторе [уникального job](#unique-jobs) Laravel заново захватывает блокировку. Если её уже удерживает другой отправленный job, команда `queue:retry` оставляет запись в таблице, чтобы job можно было повторить позже.

Чтобы удалить один job, завершившийся ошибкой, передайте его ID команде `queue:forget`. Чтобы очистить всю таблицу, выполните `queue:flush`. С опцией `--hours=48` команда удалит только job, завершившиеся ошибкой больше 48 часов назад. Можно [запланировать](scheduling.md) запуск `queue:flush`, чтобы таблица не разрасталась:

```shell
laravel queue:forget 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:flush --hours=48
```

Чтобы удалить из queue все ожидающие job, например письма, поставленные в неё по ошибке, выполните `queue:clear`:

```shell
laravel queue:clear database --queue=emails
```

Очистку нельзя отменить, поэтому в production команда `queue:clear` запрашивает подтверждение. Чтобы выполнить команду без подтверждения, передайте `--force`.

> [!NOTE]
> Если вы используете [управляемые queue Laravel Cloud](#laravel-cloud), job, окончательно завершившиеся ошибкой, хранятся в дашборде Laravel Cloud вместо таблицы `failed_jobs` в вашей базе данных. Из дашборда можно посмотреть подробности ошибок и payload, повторить job по одному или сразу несколько и удалить записи без запуска команд на вашем сервере.

<a name="events"></a>
## События

Worker отправляют [события](events.md) в ходе обработки job. Так можно записывать длительность выполнения или сообщать о job, завершившихся ошибкой, в свой сервис. У событий `queue.JobProcessed` и `queue.JobFailed` есть поле `Job` типа `queue.JobInfo` со сведениями о job: `ID`, `Name`, `Connection`, `Queue` и `Attempt` — номер попытки, начиная с 1.

Событие `JobProcessed` отправляется после каждой попытки с полями `Duration` и `Outcome`. Исходом может быть `queue.Succeeded`, `queue.Released`, `queue.Deleted`, `queue.Debounced`, `queue.MissingModels`, `queue.Retrying` или `queue.Failed`. При исходах `queue.Retrying` и `queue.Failed`, а также при возврате job в queue из-за ограничения частоты (исход `queue.Released`) поле `Err` содержит соответствующую ошибку. В остальных случаях значение `Err` равно `nil`. Если worker удалил job из-за того, что [строка модели была удалена](#models-in-jobs), исходом будет `queue.MissingModels`. Такие случаи можно подсчитывать или отправлять по ним уведомления, при этом job не требуется завершать ошибкой. Например, этот listener записывает в log предупреждение всякий раз, когда выполнение job занимает больше 30 секунд:

```go
// listeners/warn_about_slow_jobs.go
package listeners

import (
	"context"
	"log/slog"
	"time"

	"go.laravel.com/queue"
)

func WarnAboutSlowJobs(ctx context.Context, e queue.JobProcessed) error {
	if e.Duration > 30*time.Second {
		slog.WarnContext(ctx, "slow job",
			"job", e.Job.Name,
			"queue", e.Job.Queue,
			"duration", e.Duration,
		)
	}

	return nil
}
```

Зарегистрируйте listener в `listeners.All` через `laravel.Listen(WarnAboutSlowJobs)`. Завершения таких listener никто не ждёт, поэтому все ошибки, которые они возвращают, worker записывает в log.

Событие `JobFailed` отправляется, когда job окончательно завершился ошибкой и его метод `Failed` уже выполнился. Worker и так записывает в log job, завершившиеся ошибкой. Подпишитесь на `JobFailed`, если нужны свои оповещения или метрики. Помимо `Job`, в событии есть поле `Err`, которое можно проверить через `errors.AsType` или `errors.Is`:

```go
func NotifyOnJobFailure(ctx context.Context, e queue.JobFailed) error {
	reason := "failed"
	if _, ok := errors.AsType[*queue.TimeoutError](e.Err); ok {
		reason = "timed out"
	} else if _, ok := errors.AsType[*queue.MissingModelsError](e.Err); ok {
		reason = "lost its models"
	}

	slog.ErrorContext(ctx, "job "+reason,
		"id", e.Job.ID,
		"job", e.Job.Name,
		"queue", e.Job.Queue,
		"attempt", e.Job.Attempt,
		"error", e.Err,
	)

	return nil
}
```

Распространённые типы ошибок, которые можно распознать по `Err`:

| Тип ошибки | Причина |
| --- | --- |
| `*queue.TimeoutError` | Попытка превысила заданный для job `Timeout` |
| `*queue.MissingModelsError` | Строка [модели из поля](#models-in-jobs) была удалена из базы до запуска job с опцией `FailWhenMissingModels` |
| `*queue.PanicError` | Job вызвал панику |
| `*rate.TooManyAttemptsError` | Ограничение частоты не позволило выполнить job до истечения `RetryFor` |
| Ошибки приложения | Любая ошибка, которую вернул `Handle` или которую передали в `queue.Fail(err)` |

Соединение `sync` и вызов `DispatchSync` не отправляют эти события.

<a name="writing-a-driver"></a>
## Написание драйвера

Пакеты могут добавлять поддержку других бэкендов для queue, например Cloudflare Queues, через собственный драйвер. Реализуйте `queue.Driver` для добавления, резервирования и очистки job, а `queue.Reserved` — для управления lease и завершением каждого зарезервированного job. Worker Laravel обрабатывает повторы и тайм-ауты, записывает job, завершившиеся ошибкой, и каждые `queue.Heartbeat` продлевает действующие резервирования на срок `queue.Lease`. Драйвер отвечает только за хранение и резервирование job.

Вот пример драйвера для получения сообщений из Cloudflare Queues по HTTP API. Он использует [HTTP-клиент](http-client.md) Laravel:

```go
// cloudflare/driver.go
package cloudflare

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/httpclient"
	"go.laravel.com/queue"
)

type Driver struct {
	accountID string
	token     string
	http      *httpclient.Client
}

func New(accountID, token string) *Driver {
	return &Driver{accountID: accountID, token: token, http: httpclient.New(httpclient.Options{})}
}

func (d *Driver) queueAPI(queue string) *httpclient.Client {
	endpoint := fmt.Sprintf(
		"https://api.cloudflare.com/client/v4/accounts/%s/queues/%s",
		d.accountID,
		queue,
	)

	return d.http.
		BaseURL(endpoint).
		Token(d.token).
		AcceptJSON().
		EnsureSuccessful()
}

type pullResult struct {
	Result struct {
		Messages []struct {
			Body     string `json:"body"`
			Attempts int    `json:"attempts"`
			LeaseID  string `json:"lease_id"`
		} `json:"messages"`
	} `json:"result"`
}

type ackResult struct {
	Result struct {
		AckCount   int `json:"ackCount"`
		RetryCount int `json:"retryCount"`
	} `json:"result"`
}

func (d *Driver) Push(ctx context.Context, queue string, payload []byte, delay time.Duration) error {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{
			"body":          string(payload),
			"content_type":  "text",
			"delay_seconds": int(delay.Seconds()),
		}).
		Post(ctx, "/messages")

	return err
}

func (d *Driver) Reserve(ctx context.Context, queues []string) (queue.Reserved, error) {
	for _, name := range queues {
		res, err := d.queueAPI(name).
			JSON(map[string]any{
				"batch_size":            1,
				"visibility_timeout_ms": queue.Lease.Milliseconds(),
			}).
			Post(ctx, "/messages/pull")
		if err != nil {
			return nil, err
		}

		pulled, err := res.JSON[pullResult]()
		if err != nil {
			return nil, err
		}

		if len(pulled.Result.Messages) > 0 {
			message := pulled.Result.Messages[0]

			return &Job{
				driver:   d,
				queue:    name,
				payload:  []byte(message.Body),
				attempts: message.Attempts,
				leaseID:  message.LeaseID,
			}, nil
		}
	}

	return nil, nil
}

func (d *Driver) Clear(ctx context.Context, queue string) (int64, error) {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{"delete_messages_permanently": true}).
		Post(ctx, "/purge")

	return 0, err
}

type Job struct {
	driver   *Driver
	queue    string
	payload  []byte
	attempts int
	leaseID  string
}

func (j *Job) Queue() string   { return j.queue }
func (j *Job) Payload() []byte { return j.payload }
func (j *Job) Attempts() int   { return j.attempts }

func (j *Job) Renew(ctx context.Context) (bool, error) {
	// Cloudflare Queues sets the visibility window on pull rather than renewing per lease...
	return true, nil
}

func (j *Job) Delete(ctx context.Context) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"acks": []map[string]any{{"lease_id": j.leaseID}},
	})

	return acked.Result.AckCount > 0, err
}

func (j *Job) Release(ctx context.Context, delay time.Duration) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"retries": []map[string]any{{
			"lease_id":      j.leaseID,
			"delay_seconds": int(delay.Seconds()),
		}},
	})

	return acked.Result.RetryCount > 0, err
}

func (j *Job) ack(ctx context.Context, body map[string]any) (ackResult, error) {
	res, err := j.driver.queueAPI(j.queue).JSON(body).Post(ctx, "/messages/ack")
	if err != nil {
		return ackResult{}, err
	}

	return res.JSON[ackResult]()
}
```

Возвращайте false из `Renew`, `Delete` или `Release`, если срок резервирования истёк и другой worker забрал job. Так текущий worker поймёт, что больше не должен выполнять операции с этим job. Также можно реализовать `queue.BulkPusher` для массовой отправки, `queue.Sizer` для получения `queue.Sizes` и `queue.Failer` у зарезервированных job, если бэкенд сам записывает job, завершившиеся ошибкой.

Добавьте соединение со своим драйвером в функцию `Register` в опциях приложения в `bootstrap/app.go` или в метод `Register` пакета. Читайте все нужные драйверу настройки из `app.Env()`:

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.QueueConnection("cloudflare", queue.Connection{
		Driver: cloudflare.New(
			app.Env().String("CLOUDFLARE_ACCOUNT_ID"),
			app.Env().String("CLOUDFLARE_API_TOKEN"),
		),
		Queue: "emails-queue-id",
	})

	return nil
},
```

Чтобы сделать это соединение соединением по умолчанию, задайте `QUEUE_CONNECTION=cloudflare`. Пакет перечисляет собственные типы job через `Registrar.Jobs` в дополнение к `Options.Jobs` приложения.

Чтобы убедиться, что драйвер соблюдает контракт, на который рассчитывает worker, запустите в тестах драйвера `queuetest.TestDriver` с реальным бэкендом:

```go
func TestTheDriverKeepsTheContract(t *testing.T) {
	driver := cloudflare.New(
		os.Getenv("CLOUDFLARE_ACCOUNT_ID"),
		os.Getenv("CLOUDFLARE_API_TOKEN"),
	)

	queuetest.TestDriver(t, driver)
}
```

> [!NOTE]
> Laravel использует один экземпляр драйвера каждого соединения для всех отправок и всех горутин worker на протяжении всего времени жизни приложения. Методы драйвера должны быть безопасны при одновременных вызовах. Драйверы на основе протоколов TCP должны хранить пул соединений или клиент, который умеет переподключаться. Драйверы на основе HTTP-клиента должны хранить один клиент, созданный через `httpclient.New`, как в примере. Такой клиент использует одни и те же соединения для разных запросов.

<a name="testing"></a>
## Тестирование

При тестировании кода, который отправляет job, обычно нужно убедиться, что в queue попал нужный job, без его выполнения. Затем логику самого job можно проверить отдельно.

По умолчанию в тестах Laravel направляет все job в соединение `sync`, даже если в job, цепочке, batch или уведомлении для queue указано другое соединение. Если не включить fake для queue, отправленные job выполнятся сразу. Чтобы [проверить работу с реальной queue](#testing-the-worker), передайте тесту соединение для queue через `laraveltest.Queue`.

<a name="faking-the-queue"></a>
### Fake для queue

Вызовите `queuetest.New` с клиентом теста, чтобы перехватить отправляемые job без постановки в queue и без выполнения. Затем проверьте результат через возвращённый fake:

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/queuetest"

	"app/jobs"
	"app/models"
	"app/tests"
)

func TestUploadingAPodcastQueuesItForProcessing(t *testing.T) {
	client := tests.New(t)
	queued := queuetest.New(client)

	client.Post("/podcasts", url.Values{"title": {"Episode 1"}}).AssertRedirect("/podcasts")

	podcast, err := model.Query[models.Podcast]().WhereEq("title", "Episode 1").First(client.Context())
	if err != nil {
		t.Fatal(err)
	}

	queued.AssertPushed[jobs.ProcessPodcast]()
	queued.AssertPushedTimes[jobs.ProcessPodcast](1)

	queued.AssertPushed(func(job queuetest.Job[jobs.ProcessPodcast]) bool {
		return job.Job.PodcastID == podcast.ID && job.Delay == 0
	})
}
```

Функция проверки получает `queuetest.Job`. В поле `Job` содержится сам job, рядом с ним — поля `ID`, `Connection`, `Queue` и `Delay`. В `Connection` указано соединение, запрошенное при отправке. Поле `Delay` имеет тип `time.Duration`, поэтому его можно сравнивать напрямую (`job.Delay == 10*time.Minute`). Для проверок также есть `AssertNotPushed[T]()`, который принимает ту же необязательную функцию проверки, и `AssertNothingPushed()`. Метод `Pushed[T]()` возвращает записанные job указанного типа.

Fake учитывает транзакции базы данных и записывает job только после commit. Он отслеживает [уникальные job](#unique-jobs), не захватывая блокировки в cache приложения, а также сохраняет и считывает каждый job так же, как это делает queue. Если queue не сможет сохранить job, тест сразу завершится ошибкой.

Чтобы включить fake только для конкретных типов job или для всех, кроме указанных, передайте `queuetest.Only` или `queuetest.Except` со значением каждого нужного типа. Все job, на которые fake не распространяется, отправляются как обычно:

```go
queued := queuetest.New(client, queuetest.Only(jobs.ProcessPodcast{}))
queued := queuetest.New(client, queuetest.Except(jobs.SendInvoice{}))
```

<a name="testing-a-job"></a>
### Тестирование job

Чтобы проверить метод `Handle` у job напрямую, выполните одну попытку через `client.Attempt` и проверьте её исход. Например, этот тест проверяет, что [job `ProcessPodcast`](#releasing-deleting-and-failing) возвращает себя в queue, если загрузка ещё не завершена:

```go
func TestUploadingPodcastsAreReleased(t *testing.T) {
	client := tests.New(t)

	podcast := models.Podcast{Title: "Episode 1"}
	if err := model.Create(client.Context(), &podcast); err != nil {
		t.Fatal(err)
	}

	client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
		AssertReleasedAfter(30 * time.Second)
}
```

Job проходит через свой [middleware](#job-middleware), как при выполнении в worker, и получает доступ к [сервисам](#services-in-jobs) тестового приложения. Чтобы проверить job, который списывает деньги по счёту, без реального списания, замените платёжный клиент на тот, который обращается к тестовому провайдеру. Пример есть в разделе [«Замена зависимостей»](testing.md#replacing-dependencies):

```go
client := tests.New(t)
services.From(client.Context()).Billing = fakeBilling

client.Attempt(jobs.ChargeInvoice{InvoiceID: 42}).AssertSucceeded()
```

Передайте `queuetest.Number(3)`, чтобы `Number()` вернул заданный номер попытки. Для проверки исхода доступны assertion `AssertSucceeded`, `AssertReleased`, `AssertReleasedAfter`, `AssertDeleted`, `AssertFailed` и `AssertFailedWith(target)`, который проверяет ошибку через `errors.Is`. В тесте попытка выполняется один раз, без повторов и без вызова `Failed`.

<a name="testing-chains"></a>
### Тестирование цепочек

[Fake для queue](#faking-the-queue) записывает каждую цепочку вместе с её первым job. Чтобы проверить порядок job в цепочке, укажите в `AssertChained` тип первого job и передайте значения каждого из последующих типов:

```go
queued := queuetest.New(client)

client.Post("/orders/42/ship", nil).AssertRedirect("/orders/42")

queued.AssertChained[jobs.ShipOrder](jobs.RecordShipment{}, jobs.UpdateInventory{})
```

Чтобы посмотреть payload последующих job цепочки, прочитайте поле `Chain` записанного job внутри `AssertPushed`:

```go
queued.AssertPushed(func(job queuetest.Job[jobs.ShipOrder]) bool {
	if len(job.Chain) == 0 {
		return false
	}

	next, ok := job.Chain[0].(jobs.RecordShipment)

	return ok && next.OrderID == 42
})
```

Проверка `AssertPushedWithoutChain[T]()` подтверждает, что job был отправлен отдельно и за ним нет цепочки.

Чтобы проверить job, который [меняет свою цепочку при выполнении](#adding-jobs-to-the-chain), запустите его через [`client.Attempt`](#testing-a-job) и вызовите `AssertChained` со значениями типов всех добавленных job в порядке их выполнения. Поле `Chained` результата содержит сами добавленные job, поэтому можно проверить их поля:

```go
client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
	AssertSucceeded().
	AssertChained(jobs.TranscribePodcast{}, jobs.NotifyHosts{}, jobs.UpdatePodcastFeed{})
```

<a name="testing-batches"></a>
### Тестирование batch

[Fake для queue](#faking-the-queue) перехватывает отправленные batch без записи в таблицы для batch и без выполнения их job. Проверяйте отправленные batch через `AssertBatched`:

```go
queued := queuetest.New(client)

client.Post("/imports/7/start", nil)

queued.AssertBatched(func(batch queue.Batched) bool {
	if batch.Name != "Import CSV" || len(batch.Jobs) != 3 {
		return false
	}

	first, ok := batch.Jobs[0].(jobs.ImportCsv)

	return ok && first.From == 1 && first.To == 100
})
```

В функции проверки также можно посмотреть callback `Then`, `Catch` и `Finally` для batch, а ещё `AllowFailures`. Вызовите `queued.AssertBatchCount(n)`, чтобы проверить количество отправленных batch, или `queued.AssertNothingBatched()`, чтобы убедиться, что ни один batch не был отправлен.

Чтобы проверить job в batch без обращения к элементам `batch.Jobs` по индексу и ручного обхода цепочек, используйте `AssertBatchedJob` или `AssertBatchedJobTimes`. Эти assertion ищут job во всех отправленных batch и разворачивают цепочки внутри них:

```go
queued.AssertBatchedJob[jobs.ImportCsv]()
queued.AssertBatchedJobTimes[jobs.ImportCsv](3)

queued.AssertBatchedJob(func(job jobs.ImportCsv) bool {
	return job.From == 1 && job.To == 100
})
```

Вызов `BatchedJobs[T]()` возвращает все job указанного типа из batch в порядке отправки.

Fake не запускает callback для batch. Чтобы проверить callback, можно вызвать его метод напрямую с `client.Context()`, передав созданный `*queue.Batch`, если метод его принимает:

```go
batch := &queue.Batch{TotalJobs: 3}

if err := (jobs.ImportFinished{ImportID: 7}).Finally(client.Context(), batch); err != nil {
	t.Fatal(err)
}
```

Чтобы проверить job, который добавляет другие job в свой batch или отменяет его, передайте `queuetest.InBatch()` в `client.Attempt`, затем прочитайте поле `AddedToBatch` результата или вызовите `AssertBatchCancelled()`. Например, этот тест проверяет, что [`SplitImport`](#adding-jobs-and-cancelling-batches) добавляет три job для импорта 300 строк, а `ImportCsv` отменяет свой batch, если запись об импорте была удалена:

```go
// Import 7 has 300 rows...

result := client.Attempt(jobs.SplitImport{ImportID: 7}, queuetest.InBatch()).AssertSucceeded()

if len(result.AddedToBatch) != 3 {
	t.Fatalf("SplitImport added %d jobs, want 3", len(result.AddedToBatch))
}

client.Attempt(jobs.ImportCsv{ImportID: 404, From: 1, To: 100}, queuetest.InBatch()).
	AssertBatchCancelled()
```

<a name="testing-the-worker"></a>
### Тестирование worker

Чтобы проверить выполнение job от отправки до завершения, запустите миграции в тестовой базе данных и отправьте job в соединение `database` с помощью `laraveltest.Queue`. Тогда job не выполнятся сразу при отправке. Они будут ждать в таблице `jobs`, пока тест не запустит worker:

```go
func TestQueuedPodcastsAreProcessed(t *testing.T) {
	client := tests.New(t, laraveltest.Queue("database"))

	if _, err := queue.Dispatch(client.Context(), jobs.ProcessPodcast{PodcastID: 42}); err != nil {
		t.Fatal(err)
	}

	client.Command("queue:work --stop-when-empty").AssertSuccessful()
	client.AssertDatabaseCount("jobs", 0)
}
```
