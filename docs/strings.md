# Строки и числа

- [Введение](#introduction)
- [Доступные функции](#available-functions)
    - [Регистр](#case)
    - [Множественное число](#plurals)
    - [Подстроки](#substrings)
    - [Замена](#replacing)
    - [Сокращение и перенос строк](#shortening-and-wrapping)
    - [Дополнение, маскирование и очистка строк](#padding-masking-and-cleaning)
    - [Сопоставление](#matching)
- [Случайные строки и идентификаторы](#random-strings-and-identifiers)
- [Числа](#numbers)
    - [Денежные суммы](#money)

<a name="introduction"></a>
## Введение

В пакете `str` Laravel есть разные helper для работы со строками. Они помогают создавать slug для URL, форматировать подписи полей и обрезать текст для предпросмотра. Пакет `number` форматирует количества, размеры файлов и денежные суммы, чтобы их было удобно читать. Это обычные функции, их можно вызывать в любом месте приложения, например в обработчиках, при работе с почтой и в командах.

```go
import (
	"go.laravel.com/number"
	"go.laravel.com/str"
)

slug := str.Slug("My First Post")                                      // my-first-post
label := str.Headline("first_name")                                    // First Name
table := str.Plural(str.Snake("BlogPost"))                             // blog_posts
preview := str.Limit("Thanks for the detailed write-up on queues", 20) // Thanks for the detai...
views := number.Abbreviate(1_250_000)                                  // 1.3M
```

Длина, позиция и ширина измеряются в символах Unicode, а не в байтах. Поэтому `str.Take("这是一段中文", 2)` возвращает `"这是"`.

В любом представлении уже доступны некоторые функции форматирования, например `title` и `round`. Чтобы вызвать в представлении другую функцию с этой страницы, например `str.Limit` или `number.Cents`, прочитайте раздел о [собственных функциях](templates.md#functions-of-your-own) в руководстве по шаблонам.

<a name="available-functions"></a>
## Доступные функции

В таблицах ниже функции пакета `str` сгруппированы по назначению.

<a name="case"></a>
### Регистр

Эти функции преобразуют идентификаторы и заголовки из одного стиля записи в другой.

| Функция | Результат |
| --- | --- |
| `str.Snake("BlogPost")` | `blog_post` |
| `str.Snake("UserID")` | `user_id` |
| `str.Kebab("BlogPost")` | `blog-post` |
| `str.Studly("blog_post")` | `BlogPost` |
| `str.Camel("blog_post")` | `blogPost` |
| `str.Title("a nice title uses the correct case")` | `A Nice Title Uses The Correct Case` |
| `str.Headline("EmailNotificationSent")` | `Email Notification Sent` |
| `str.UpperFirst("taylor otwell")` | `Taylor otwell` |
| `str.LowerFirst("Taylor")` | `taylor` |
| `str.SplitUpper("laravelFramework")` | `["laravel" "Framework"]` |
| `str.Slug("Hello World!")` | `hello-world` |
| `str.SlugWith("Hello World!", "_")` | `hello_world` |
| `str.ASCII("Ünïcödé")` | `Unicode` |

Несколько заглавных букв подряд считаются одним словом, поэтому имя поля Go `UserID` превращается в `user_id`. В slug сохраняются буквы с диакритическими знаками, поэтому `str.Slug("Café")` возвращает `café`. Чтобы убрать и эти знаки, сначала вызовите `str.ASCII`, как в `str.Slug(str.ASCII("Café"))`.

Чтобы перевести строку в верхний или нижний регистр, используйте `strings.ToUpper` и `strings.ToLower` из стандартной библиотеки.

<a name="plurals"></a>
### Множественное число

| Функция | Результат |
| --- | --- |
| `str.Plural("photo")` | `photos` |
| `str.Plural("category")` | `categories` |
| `str.Plural("child")` | `children` |
| `str.Plural("BlogPost")` | `BlogPosts` |
| `str.Singular("blog_posts")` | `blog_post` |
| `str.Singular("people")` | `person` |

`str.Plural` и `str.Singular` используют правила английского языка. В имени вроде `BlogPost` они меняют форму последнего слова, сохраняя его регистр.

Если вы выводите количество, например число комментариев к посту, передайте его в `str.Plural`. При количестве, равном единице, функция возвращает слово без изменений, а при любом другом — форму множественного числа. Отдельный `if` для единственного числа не нужен.

```go
// 1 comment, or 3 comments
summary := fmt.Sprintf("%d %s", len(comments), str.Plural("comment", len(comments)))
```

<a name="substrings"></a>
### Подстроки

Эти функции выделяют часть строки по искомому фрагменту или по числу символов.

| Функция | Результат |
| --- | --- |
| `str.After("app/Http/Kernel", "/")` | `Http/Kernel` |
| `str.AfterLast("app/Http/Kernel", "/")` | `Kernel` |
| `str.Before("app/Http/Kernel", "/")` | `app` |
| `str.BeforeLast("app/Http/Kernel", "/")` | `app/Http` |
| `str.Between("[a] and [b]", "[", "]")` | `a] and [b` |
| `str.BetweenFirst("[a] and [b]", "[", "]")` | `a` |
| `str.Take("Build something amazing!", 5)` | `Build` |

Если искомого фрагмента нет, эти функции возвращают строку целиком. Если важно знать, был ли найден фрагмент, например при извлечении номера счёта из назначения платежа, используйте `strings.Cut` из стандартной библиотеки. Она дополнительно возвращает признак совпадения.

Чтобы удалить только одно вхождение префикса или суффикса, например `https://` из URL, используйте `strings.TrimPrefix` и `strings.TrimSuffix`.

<a name="replacing"></a>
### Замена

| Функция | Результат |
| --- | --- |
| `str.Start("this/string", "/")` | `/this/string` |
| `str.Finish("this/string", "/")` | `this/string/` |
| `str.ReplaceLast("the fox the dog", "the", "a")` | `the fox a dog` |
| `str.ReplaceStart("Hello World", "Hello", "Laravel")` | `Laravel World` |
| `str.ReplaceEnd("Hello World", "World", "Laravel")` | `Hello Laravel` |
| `str.Swap("Tacos are great!", map[string]string{"Tacos": "Burritos", "great": "fantastic"})` | `Burritos are fantastic!` |

После вызова `str.Start` строка начинается ровно с одного вхождения префикса, а после вызова `str.Finish` заканчивается ровно одним вхождением суффикса. Поэтому `str.Start("//this/string", "/")` тоже возвращает `/this/string`. `str.ReplaceStart` и `str.ReplaceEnd` меняют текст только тогда, когда искомый фрагмент стоит в начале или конце строки соответственно. `str.Swap` за один проход заменяет все вхождения ключей из map, поэтому результат замены не обрабатывается повторно.

Чтобы заменить все вхождения, используйте `strings.ReplaceAll` из стандартной библиотеки. Чтобы заменить только первое, вызовите `strings.Replace(s, search, replace, 1)`.

<a name="shortening-and-wrapping"></a>
### Сокращение и перенос строк

При выводе длинного поста или комментария в списке нужен короткий текст, который поместится в отведённое место. `str.Limit` обрезает строку до заданного числа символов, а `str.Words` — до заданного числа слов.

| Функция | Результат |
| --- | --- |
| `str.Limit("The quick brown fox", 9)` | `The quick...` |
| `str.LimitWith("The quick brown fox", 9, " →")` | `The quick →` |
| `str.Words("Perfectly balanced, as all things should be.", 3)` | `Perfectly balanced, as...` |
| `str.WordsWith("Perfectly balanced, as all things should be.", 3, " >>>")` | `Perfectly balanced, as >>>` |
| `str.Excerpt("This is my name", "my", 3)` | `"...is my na..."`, `true` |
| `str.WordWrap("The quick brown fox", 10)` | `The quick\nbrown fox` |
| `str.WordCount("Hello   world")` | `2` |

`str.Limit` и `str.Words` добавляют суффикс только при обрезке строки. Сам суффикс в лимит не входит. `str.Excerpt` возвращает первое вхождение фразы без учёта регистра и захватывает до указанного числа символов с каждой стороны. Если фраза не найдена, функция возвращает `false`, и тогда в результатах поиска можно показать обычный предпросмотр.

```go
excerpt, ok := str.Excerpt(post.Body, query, 40)
if !ok {
	excerpt = str.Limit(post.Body, 80)
}
```

<a name="padding-masking-and-cleaning"></a>
### Дополнение, маскирование и очистка строк

| Функция | Результат |
| --- | --- |
| `str.PadStart("42", 5, '0')` | `00042` |
| `str.PadEnd("James", 10, '-')` | `James-----` |
| `str.PadBoth("James", 10, '_')` | `__James___` |
| `str.Mask("taylor@example.com", '*', 3)` | `tay***************` |
| `str.Mask("4242424242424242", '*', 0, -4)` | `************4242` |
| `str.Squish("  laravel    framework  ")` | `laravel framework` |
| `str.Deduplicate("/docs//strings///methods", '/')` | `/docs/strings/methods` |
| `str.Digits("(555) 123-4567")` | `5551234567` |

`str.Mask` маскирует символы с указанной позиции до конца строки. Можно также указать длину маскирования. Отрицательная длина оставляет соответствующее число символов в конце строки открытыми. Например, чтобы показать только последние четыре цифры номера карты, начните маскирование с позиции `0` и задайте длину `-4`. Отрицательная позиция отсчитывается с конца строки. Если строка уже имеет заданную ширину, функции дополнения возвращают её без изменений.

<a name="matching"></a>
### Сопоставление

`str.Resembles` проверяет строку по шаблону, в котором `*` соответствует любой последовательности символов, в том числе пустой. При сопоставлении учитывается регистр, а шаблон должен совпасть со всей строкой. Так удобно проверять путь по списку шаблонов.

```go
str.Resembles("posts/1/edit", "posts/*") // true
str.Resembles("posts/1/edit", "*/edit")  // true
str.Resembles("posts", "posts/*")        // false
```

Чтобы проверить наличие обычной подстроки, префикса или суффикса, используйте `strings.Contains`, `strings.HasPrefix` и `strings.HasSuffix` из стандартной библиотеки. Для более сложных шаблонов используйте её пакет [`regexp`](https://pkg.go.dev/regexp).

<a name="random-strings-and-identifiers"></a>
## Случайные строки и идентификаторы

Чтобы создавать ссылки-приглашения, token для API или уникальные идентификаторы, используйте функции пакета `str`. Через `crypto/rand` они получают случайные данные от криптографически стойкого генератора случайных чисел операционной системы.

```go
token := str.Random(40)      // 40 letters and digits
password := str.Password(16) // letters, digits, and symbols
id := str.UUID()             // a version 4 UUID
ordered := str.UUID7()       // a version 7 UUID, which sorts by time
ulid := str.ULID()           // a ULID, such as 01ARZ3NDEKTSV4RRFFQ69G5FAV
```

`str.UUID7` и `str.ULID` помещают метку времени создания в начало идентификатора. Такие значения сортируются в хронологическом порядке и добавляются в конец индексов базы данных, поэтому они лучше подходят для первичных ключей, чем случайные значения `str.UUID`. Для столбца `uuid` выбирайте `str.UUID7`, а для более короткого ключа из 26 символов — `str.ULID`.

Каждая из этих функций возвращает `string`. Модель со строковым [первичным ключом](models.md#primary-keys) сама не генерирует ID, поэтому задайте его до создания модели.

```go
post := models.Post{ID: str.UUID7(), Title: "My first post"}
if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="numbers"></a>
## Числа

Количество, размер файла или место в рейтинге удобнее показывать в привычном для чтения формате, например `1,234,567` вместо `1234567`. За это отвечает пакет `number`. Каждая его функция принимает значения любого целочисленного типа или типа с плавающей точкой. Например, можно передать счётчик модели типа `int64` или среднее значение типа `float64` без преобразования.

| Функция | Результат |
| --- | --- |
| `number.Format(1234567)` | `1,234,567` |
| `number.Format(1234.567, 2)` | `1,234.57` |
| `number.Abbreviate(1_250_000)` | `1.3M` |
| `number.FileSize(1536)` | `1.5 KB` |
| `number.Percentage(87.25, 1)` | `87.3%` |
| `number.Ordinal(22)` | `22nd` |

Если значение находится ровно посередине между двумя возможными результатами, оно округляется в сторону от нуля, поэтому `number.Format(1234.5)` возвращает `1,235`. Все функции используют английские форматы, в которых группы разрядов разделяются запятыми, а дробная часть отделяется точкой.

<a name="money"></a>
### Денежные суммы

Денежные суммы нужно хранить точно, чтобы в итог не попала погрешность вычислений с плавающей точкой. Приложения хранят суммы как целое число центов или как [`numeric.Decimal`](database.md#dates-times-and-decimals) в столбце `decimal`. `number.Cents` выводит сумму, хранящуюся в центах, а `number.Currency` — сумму, заданную в основных единицах валюты.

```go
number.Cents(199950, "USD")    // $1,999.50
number.Currency(19.5, "EUR")   // €19.50
number.Currency(1999.5, "CHF") // 1,999.50 CHF
```

У валют `USD`, `EUR`, `GBP`, `JPY`, `CAD` и `AUD` символ валюты ставится перед суммой. Для остальных валют после суммы указывается код. Для валют без дробных единиц, таких как иена и вона, дробная часть не выводится. Поскольку суммы в этих валютах хранятся в целых единицах, `number.Cents` их не делит.

```go
number.Currency(1999, "JPY") // ¥1,999
number.Cents(1999, "JPY")    // ¥1,999
```

Чтобы вывести `numeric.Decimal`, сначала округлите значение до числа десятичных знаков, принятого для валюты. Такое округление выполняется точно. Затем передайте результат как `float64`.

```go
number.Currency(invoice.Total.Round(2).Float64(), "USD") // $1,883.55
```

> [!WARNING]
> Округляйте `numeric.Decimal` до преобразования. Некоторые суммы, оканчивающиеся на полцента, невозможно точно представить в `float64`, поэтому без предварительного округления `1.005` отображается как `$1.00` вместо `$1.01`.
