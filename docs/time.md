# Даты и время

- [Введение](#introduction)
- [Текущее время](#the-current-time)
    - [Часовые пояса](#timezones)
- [Форматирование дат](#formatting-dates)
    - [Даты в представлениях](#dates-in-views)
- [Операции с датами](#date-arithmetic)
    - [Сравнение дат](#comparing-dates)
    - [Разница между датами](#the-time-between-dates)
- [Календарные даты](#calendar-dates)
- [Длительность](#lengths-of-time)
- [Разбор дат](#parsing-dates)
- [Хранение дат](#storing-dates)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Веб-приложения постоянно работают с датами и метками времени. Они показывают, когда опубликовали пост, и следят за сроками действия приглашений и пробных периодов. Даты в Laravel представлены значениями из пакета `time` стандартной библиотеки. Они совместимы со всеми библиотеками Go, которыми вы уже пользуетесь, и отдельная зависимость для них не нужна.

В большинстве случаев в коде приложения достаточно трёх типов:

| Тип | Для чего нужен |
| --- | --- |
| `time.Time` | Момент времени с часовым поясом. Его можно форматировать, сравнивать и сохранять (`date.Now` возвращает значение этого типа). |
| `time.Duration` | Длительность: например, время жизни записи в cache или задержка перед выполнением job. |
| `date.Date` | [Календарная дата](#calendar-dates) без времени суток, например дата, к которой нужно оплатить счёт. |

Пакет `date` дополняет стандартную библиотеку. Он позволяет получить текущее время по часам, которые можно перевести в тестах, и проверять даты функциями вроде `date.IsPast` и `date.IsToday`. Он также позволяет при прибавлении месяцев брать последний день, если в новом месяце нужного числа нет, и выводить относительное время, например «3 минуты назад».

<a name="the-current-time"></a>
## Текущее время

`date.Now` возвращает текущее время как `time.Time`. Функция берёт часы приложения из переданного контекста. В обработчике это `r`, а в команде или job — соответствующий `ctx`:

```go
import "go.laravel.com/date"

now := date.Now(r)

now.Year()    // 2026
now.Month()   // October
now.Weekday() // Monday
```

Всегда получайте текущее время через `date.Now`, а не через `time.Now` из стандартной библиотеки. Тогда в [тестах](#testing) можно будет перевести часы. Чтобы получить сегодняшнюю дату без времени суток, вызовите `date.Today`. Функция возвращает [`date.Date`](#calendar-dates) в часовом поясе сервера, обычно в UTC. Для сегодняшней даты в часовом поясе пользователя вызовите `date.TodayIn(r, chicago)`.

<a name="timezones"></a>
### Часовые пояса

В Laravel нет общей настройки часового пояса для всего приложения. `date.Now` возвращает время в часовом поясе сервера, обычно в UTC. Выполняйте вычисления и храните даты в UTC, а перед выводом переводите значения в часовой пояс пользователя методом `In`:

```go
chicago, err := time.LoadLocation("America/Chicago")
if err != nil {
	return web.Fail(err)
}

local := post.CreatedAt.In(chicago)
```

Laravel включает базу часовых поясов IANA в исполняемый файл приложения. Поэтому пояса с именами вроде `America/Chicago` загружаются даже на сервере или в контейнере, где эта база не установлена.

<a name="formatting-dates"></a>
## Форматирование дат

Чтобы вывести дату, передайте шаблон формата её методу `Format`. Возьмите за образец 2 января 2006 года, 3:04:05 PM, и запишите эту дату и время в нужном вам формате:

```go
now := date.Now(r)

now.Format("January 2, 2006") // October 5, 2026
now.Format("Jan 2, 15:04")    // Oct 5, 14:30
now.Format("Monday, 3:04 PM") // Monday, 2:30 PM
now.Format(time.DateOnly)     // 2026-10-05
```

В документации пакета `time` перечислены все [элементы шаблона](https://pkg.go.dev/time#pkg-constants) и готовые шаблоны, в том числе `time.DateOnly` и `time.RFC3339`. Время форматируется в том часовом поясе, который задан в самом значении. Чтобы показать пользователю местное время, сначала переведите значение вызовом `In`.

<a name="dates-in-views"></a>
### Даты в представлениях

В [шаблонах](templates.md) функция `date` принимает те же шаблоны формата для вывода времени. Функция `forHumans` показывает, сколько времени прошло или осталось, как и [`date.ForHumans`](#the-time-between-dates) в коде Go. Если шаблон формата не задан, `date` выводит значения в виде `October 5, 2026`. По умолчанию время выводится в часовом поясе самого значения. Чтобы указать другой пояс, передайте его имя после шаблона формата:

```html
{{/* October 5, 2026 */}}
<time datetime="{{date "2006-01-02T15:04:05Z07:00" .CreatedAt}}">{{date .CreatedAt}}</time>

{{date "Jan 2, 15:04" .CreatedAt}}                     {{/* Oct 5, 14:30 */}}
{{date "Jan 2, 15:04" "America/Chicago" .CreatedAt}}   {{/* Oct 5, 09:30 */}}
{{forHumans .CreatedAt}}                               {{/* 3 minutes ago */}}
```

<a name="date-arithmetic"></a>
## Операции с датами

Чтобы узнать, какое время будет через два часа, передайте методу `Add` значение `time.Duration`. Дни прибавляйте методом `AddDate`. Так время суток сохранится даже при переходе на летнее или зимнее время. Оба метода возвращают новое значение, оставляя исходное прежним:

```go
now := date.Now(r)

now.Add(2*time.Hour + 30*time.Minute)
now.Add(-15 * time.Minute)
now.AddDate(0, 0, 7)  // A week from now
now.AddDate(0, 0, -3) // Three days ago
```

Для месяцев и лет используйте `date.AddMonths` и `date.AddYears`. Если в получившемся месяце такого числа нет, эти функции берут последний день месяца. Так, месячная подписка, оформленная 31 января, продлится 28 февраля. При вызове `AddDate` дата продления пришлась бы уже на март:

```go
renewsAt := date.AddMonths(subscription.StartedAt, 1)
anniversary := date.AddYears(user.CreatedAt, 1)
```

Эти функции возвращают начало или конец периода. Например, с ними можно подсчитать заказы за сегодня. Все функции сохраняют часовой пояс исходного значения. Метод `Truncate` округляет время вниз до заданной единицы:

```go
date.StartOfDay(now)      // October 5, 00:00:00
date.EndOfDay(now)        // October 5, 23:59:59.999999999
date.StartOfWeek(now)     // Monday, October 5, 00:00:00
date.FirstOfMonth(now)    // October 1, 00:00:00
date.LastOfMonth(now)     // October 31, 23:59:59.999999999
now.Truncate(time.Minute) // October 5, 14:30:00
```

<a name="comparing-dates"></a>
### Сравнение дат

Чтобы узнать, прошла ли дата, используйте `date.IsPast`, а чтобы проверить, что она ещё не наступила, — `date.IsFuture`. Обе функции сравнивают дату с текущим временем из `date.Now`, поэтому принимают контекст. Этот обработчик перенаправляет пользователей на страницу оплаты, как только истекает их 30-дневный пробный период:

```go
func Show(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if date.IsPast(r, user.CreatedAt.AddDate(0, 0, 30)) {
		return web.Redirect("/billing")
	}

	return web.View("dashboard", user)
}
```

Для других проверок служат `date.IsToday`, `date.IsTomorrow`, `date.IsYesterday`, `date.IsWeekend` и `date.IsWeekday`. Они учитывают часовой пояс самого значения. Сразу после полуночи по UTC в Чикаго ещё предыдущий день. Поэтому перед проверкой переведите время в часовой пояс пользователя:

```go
date.IsToday(r, user.CreatedAt.In(chicago))
```

Для сравнения двух моментов времени используйте методы `Before`, `After` и `Equal` или функции `date.IsSameDay` и `date.IsBetween` (`date.IsBetween` включает обе границы интервала). Сравнивайте моменты времени методом `Equal`, а не оператором `==`, который сравнивает ещё и часовые пояса:

```go
startsAt := date.Now(r)
endsAt := startsAt.AddDate(0, 0, 7)

if invoice.PaidAt.Before(invoice.DueAt) {
	// Paid before the due date...
}

if date.IsSameDay(event.StartsAt, event.EndsAt) {
	// Single-day event...
}

if date.IsBetween(date.Now(r), startsAt, endsAt) {
	// Promotion is currently active...
}
```

<a name="the-time-between-dates"></a>
### Разница между датами

Чтобы показать, сколько осталось до конца пробного периода, посчитайте полные дни с помощью `date.DiffInDays` или полные месяцы с помощью `date.DiffInMonths`. Если второй момент времени раньше первого, результат будет отрицательным. Обе функции считают по календарю, поэтому день, который из-за перехода на летнее время длится 23 часа, всё равно считается за один день:

```go
trialEndsAt := user.CreatedAt.AddDate(0, 0, 30)

daysLeft := date.DiffInDays(date.Now(r), trialEndsAt)
```

Для разницы в часах, минутах и секундах вычтите один момент времени из другого методом `Sub`. Он возвращает `time.Duration`:

```go
elapsed := finishedAt.Sub(startedAt)

elapsed.Hours()   // 2.5
elapsed.Minutes() // 150
```

`date.ForHumans` показывает, сколько времени прошло или осталось. Функция возвращает строку с целым числом в самой крупной подходящей единице времени:

```go
date.ForHumans(r, user.CreatedAt)                   // 3 minutes ago
date.ForHumans(r, user.CreatedAt.AddDate(0, 0, 30)) // in 4 weeks
```

В таблице или ленте активности используйте `date.CompactForHumans`. Функция сокращает название единицы времени и сохраняет `ago` или `in`:

```go
date.CompactForHumans(r, user.CreatedAt) // 3m ago
```

Чтобы вывести длительность, например время, в течение которого сервис был недоступен, передайте значение `time.Duration` функции `date.DurationForHumans`:

```go
date.DurationForHumans(incident.ResolvedAt.Sub(incident.StartedAt)) // 4 minutes
```

<a name="calendar-dates"></a>
## Календарные даты

Иногда нужен только календарный день без времени суток, например срок оплаты счёта или день рождения пользователя. Тип `time.Time` добавил бы к дате время суток и часовой пояс. При переводе в пояс пользователя 20 ноября могло бы превратиться в вечер 19 ноября. Используйте `date.Date`: этот тип хранит только год, месяц и день:

```go
type Invoice struct {
	ID     int64      `json:"id"`
	DueOn  date.Date  `json:"due_on"`
	PaidOn *date.Date `json:"paid_on"`
}
```

Чтобы определить, просрочен ли счёт для пользователя, сравните срок оплаты с сегодняшней датой в его часовом поясе. Сравнивайте даты оператором `==` или методами `Before` и `After`. Число дней между датами возвращает метод `DaysUntil`. Если переданная дата раньше исходной, результат отрицательный:

```go
today := date.TodayIn(r, chicago)

overdue := invoice.DueOn.Before(today)
dueToday := invoice.DueOn == today
daysLeft := today.DaysUntil(invoice.DueOn)
```

Чтобы сдвинуть дату, вызовите метод `AddDays`, `AddMonths` или `AddYears`. Если в получившемся месяце нет нужного числа, `AddMonths` берёт последний день месяца, как и `date.AddMonths` для значений со временем суток. Для вывода даты вызовите `Format` с шаблоном, `String` для записи вида `2026-11-20` или `ForHumans` для строки вроде `in 3 days`:

```go
invoice.DueOn.AddDays(-3)               // 2026-11-17
invoice.DueOn.Format("January 2, 2006") // November 20, 2026
invoice.DueOn.ForHumans(r)              // in 3 days
```

Чтобы выделить календарную дату из момента времени, вызовите `date.Of(t.In(chicago))`. Функция берёт дату в часовом поясе переданного значения. Для обратного преобразования, например чтобы запросить заказы за день, вызовите `invoice.DueOn.In(chicago)`. Метод возвращает полночь, с которой начинается эта дата в Чикаго.

<a name="lengths-of-time"></a>
## Длительность

Если функция Laravel принимает длительность, например время жизни записи в cache или задержку перед выполнением job, передайте ей значение `time.Duration`, например `10 * time.Minute`. Этот обработчик сохраняет число пользователей в cache на десять минут:

```go
import (
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/db"
)

count, err := db.Table("users").Count(r)
if err != nil {
	return web.Fail(err)
}

err = cache.Put(r, "users:count", count, 10*time.Minute)
```

Для задержек перед выполнением job и для временных подписанных URL можно явно указать момент их окончания. Для этого есть варианты функций с `Until` в имени, в том числе `queue.DelayUntil` и `urls.TemporarySignedRouteUntil`.

В конфигурации длительность тоже хранится в значениях `time.Duration`. Например, в большинстве приложений время жизни сессии задаётся в минутах через `SESSION_LIFETIME`. Чтобы задать длительность в коде, измените нужное поле в функции `Configure` в опциях приложения в файле `bootstrap/app.go`:

```go
func Options() laravel.Options {
	return laravel.Options{
		Configure: func(cfg *config.Config, env *config.Env) {
			cfg.Session.Lifetime = 2 * time.Hour
		},
		// ...
	}
}
```

Подробнее об этом читайте в разделе [об изменении конфигурации Laravel](configuration.md#changing-laravels-configuration) руководства по конфигурации.

<a name="parsing-dates"></a>
## Разбор дат

Если даты приходят в виде текста из формы, API или файла, разбирайте их с помощью `time.Parse` и шаблона формата. Если время записано без смещения относительно UTC, используйте `time.ParseInLocation` и передайте часовой пояс, в котором оно записано. Для календарной даты используйте `date.Parse`:

```go
publishedAt, err := time.Parse(time.RFC3339, "2026-10-05T19:30:00Z")
meetingAt, err := time.ParseInLocation("01/02/2006 3:04 PM", "10/05/2026 2:30 PM", chicago)
dueOn, err := date.Parse("2026-10-05")
```

Чтобы собрать значение времени из его составляющих, например для встречи в 14:30 по времени Чикаго, используйте `time.Date`:

```go
meeting := time.Date(2026, time.October, 5, 14, 30, 0, 0, chicago)
```

Входные данные запроса [привязываются](requests.md#retrieving-input) напрямую к полям этих типов. В поле `time.Time` считывается метка времени со смещением относительно UTC (`2026-10-05T19:30:00Z`), а в поле `date.Date` — календарная дата (`2026-10-05`). При валидации формы текст поля проверяют [правила для дат](validation.md#dates-and-times). Применяйте `Date` для календарной даты, `DateTime` для метки времени и `DateFormat` для текста в своём формате, который затем можно разобрать с помощью `time.ParseInLocation`.

<a name="storing-dates"></a>
## Хранение дат

Храните моменты времени, например `created_at` у поста, как `time.Time`. При выводе переводите их в часовой пояс пользователя. Полю `time.Time` соответствуют столбцы, созданные [`Timestamps()`](schema.md#column-types) и `SoftDeletes()`. Время в них хранится в UTC. Полю `date.Date` соответствуют столбцы типа `date`. Если столбец допускает NULL, как `published_at`, используйте поле-указатель: при чтении NULL оно получит значение `nil`:

```go
type Post struct {
	ID          int64      `json:"id"`
	Title       string     `json:"title"`
	PublishedOn *date.Date `json:"published_on"`
	CreatedAt   time.Time  `json:"created_at"`
}

recent, err := model.Query[models.Post]().
	Where("created_at", ">", date.Now(r).AddDate(0, 0, -7)).
	Get(r)
```

По умолчанию Laravel хранит время с точностью до микросекунды и перед записью в базу данных отбрасывает доли микросекунды. Эту точность можно изменить через `DB_TIME_PRECISION`. Подробнее читайте в разделе [о точности времени](database.md#time-precision) руководства по базам данных.

Значение `time.Time` сериализуется в JSON как строка в формате RFC 3339, например `"2026-10-05T19:30:00Z"`. Благодаря этому его можно передавать туда и обратно через JSON и props [Inertia](inertia.md). О том, как разные базы данных хранят даты и время, читайте в разделе [о датах, времени и десятичных числах](database.md#dates-times-and-decimals) руководства по базам данных.

<a name="testing"></a>
## Тестирование

Чтобы проверить код, который зависит от времени, например проверку пробного периода из раздела [«Сравнение дат»](#comparing-dates), переведите часы приложения вперёд методом `Travel` тестового клиента. Ждать, пока пройдёт нужное время, не придётся:

```go
package feature_test

import (
	"testing"
	"time"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardRedirectsToBillingAfterTheTrial(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.Travel(31 * 24 * time.Hour)

	client.ActingAs(&user).Get("/dashboard").AssertRedirect("/billing")
}
```

О других методах управления часами, например `TravelTo` и `Freeze`, и о том, как часы останавливаются после перевода, читайте в разделе [о переводе времени](testing.md#time-travel) руководства по тестированию.
