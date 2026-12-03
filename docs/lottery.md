# Лотерея

- [Введение](#introduction)
- [Розыгрыш](#drawing)
    - [Вероятность запуска очистки сессий](#session-cleanup-odds)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Иногда нужно выполнять код только для части запросов. Например, записывать дополнительные диагностические данные в log для 1 запроса из 100 или показывать опрос для обратной связи 1 посетителю из 20. Лотерея определяет, выполнится ли действие, исходя из заданной вами вероятности. Laravel сам использует лотерею, чтобы удалять истёкшие [сессии](session.md#the-database-session-table) с вероятностью 2 из 100 при каждом запросе.

<a name="drawing"></a>
## Розыгрыш

Задайте лотерею с помощью `lottery.Odds(wins, outOf)` и вызовите `Draw`. При выигрыше этот метод возвращает `true`. Метод `Draw` принимает контекст, например запрос `r`. Благодаря этому в тесте можно задать результат розыгрыша. Проводить розыгрыш можно в любом месте приложения, например в обработчике или middleware. В следующем примере обработчик дашборда показывает опрос с вероятностью 1 из 20 при каждом посещении:

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/lottery"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return inertia.Render("Dashboard", inertia.Props{
		"survey": lottery.Odds(1, 20).Draw(r),
	})
}
```

Каждый вызов `Draw` проводит новый розыгрыш, поэтому один и тот же пользователь видит опрос лишь при некоторых посещениях. Если нужно провести розыгрыш один раз для каждого пользователя и сохранить результат, проведите его внутри [feature flag](feature-flags.md#defining-features). Это пригодится, например, если вы открываете доступ к новой возможности для 1 пользователя из 10. Laravel сохраняет результат feature flag для каждого пользователя.

<a name="session-cleanup-odds"></a>
### Вероятность запуска очистки сессий

Вероятность по умолчанию (2 из 100) подходит большинству приложений. Чтобы Laravel удалял истёкшие сессии чаще или реже, задайте `cfg.Session.Lottery` в [функции `configure`](configuration.md#changing-laravels-configuration) вашего приложения в файле `bootstrap/app.go`:

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="testing"></a>
## Тестирование

Случайный результат делает тест нестабильным, поэтому в тесте можно задать результат каждого розыгрыша. Передайте `laraveltest.Lottery` при создании тестового клиента. В этом тесте каждый розыгрыш заканчивается выигрышем, поэтому дашборд всегда просит обратную связь:

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/lottery"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardAsksForFeedback(t *testing.T) {
	client := tests.New(t, laraveltest.Lottery(lottery.AlwaysWin))
	user := client.Create(factories.User)

	client.ActingAs(&user).
		Get("/dashboard").
		AssertInertia("Dashboard").
		AssertProp("survey", true)
}
```

Функция `laraveltest.Lottery` принимает один из приведённых ниже вариантов. Он определяет результат каждого розыгрыша в приложении, созданном для теста, включая розыгрыш для очистки сессий и розыгрыши внутри feature flag:

```go
// Every draw wins, whatever its odds...
laraveltest.Lottery(lottery.AlwaysWin)

// Every draw loses, whatever its odds...
laraveltest.Lottery(lottery.AlwaysLose)

// The next draw wins, then one loses, then draws are random again...
laraveltest.Lottery(lottery.Fix(true, false))
```

Каждый тест создаёт собственное приложение, поэтому `AlwaysWin` в одном тесте никогда не влияет на розыгрыши в тестах, которые выполняются параллельно.

Функция `lottery.Fix` выдаёт заранее заданные результаты в том порядке, в котором проходят розыгрыши во всём приложении. В HTTP-тесте middleware сессии может провести розыгрыш для очистки сессий до запуска вашего обработчика. Функция `share`, которая [передаёт значения feature flag на страницы](feature-flags.md#sharing-features-with-pages), тоже может провести розыгрыш. Чтобы гарантированно задать результат розыгрыша в обработчике, используйте `AlwaysWin` или `AlwaysLose`. Можно также закрепить значение конкретного feature flag с помощью [`feature.Fake`](feature-flags.md#testing).
