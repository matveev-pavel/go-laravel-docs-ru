# Сборка ассетов (Vite)

- [Введение](#introduction)
- [Запуск Vite](#running-vite)
- [Подключение скриптов и стилей](#loading-your-scripts-and-styles)
- [Обработка статических ассетов](#processing-static-assets)
    - [В JavaScript и CSS](#in-javascript-and-css)
    - [В представлениях](#in-views)
- [Раздача ассетов через CDN](#serving-assets-from-a-cdn)
- [Переменные окружения](#environment-variables)
- [Политика безопасности контента](#content-security-policy)
    - [Проверка целостности подресурсов](#subresource-integrity)
- [Vite в тестах](#vite-in-tests)

<a name="introduction"></a>
## Введение

[Vite](https://vite.dev) — инструмент сборки фронтенда. Браузеры не понимают TypeScript, JSX и Tailwind CSS в исходном виде, поэтому исходники нужно преобразовать в обычный код JavaScript и CSS. Во время разработки Vite делает это на лету и обновляет открытые страницы при сохранении файлов. При сборке для production Vite объединяет ассеты в файлы, имена которых меняются вместе с содержимым. Поэтому браузер посетителя никогда не использует устаревшую копию.

В [новых приложениях](installation.md) Vite уже настроен для работы с React, TypeScript, Tailwind CSS и [Inertia](inertia.md). Скрипты лежат в `resources/js`, стили — в `resources/css`, а настройки плагина Vite для Laravel — в `vite.config.ts`. Laravel читает результаты сборки Vite, поэтому одни и те же представления подключают нужные файлы и при разработке, и в production.

<a name="running-vite"></a>
## Запуск Vite

Для работы над приложением запустите `laravel dev`. Команда запускает сервер разработки Vite вместе с приложением. Vite следит за каталогом `resources`, поэтому изменения в скриптах и стилях сразу видны в браузере. Laravel также перезагружает страницу, когда вы сохраняете представление или когда приложение перезапускается с новым кодом. Подробнее об этом читайте в разделе [о запуске приложения](installation.md#running-the-application) руководства по установке. Чтобы запустить только Vite, выполните `npm run dev:vite`.

Перед deploy соберите ассеты для production:

```shell
npm run build
```

Vite записывает результаты сборки в `public/build`. В сборку входит манифест, который сопоставляет каждый исходный файл, например `resources/js/app.tsx`, с копией, в имени которой указана версия. Laravel читает манифест, когда представления подключают ассеты. Если [режим отладки](errors.md#debug-mode) выключен, Laravel читает манифест только один раз, поэтому после повторной сборки перезапустите приложение.

<a name="loading-your-scripts-and-styles"></a>
## Подключение скриптов и стилей

Vite собирает ассеты из точек входа — файлов, которые страницы загружают напрямую. Каждая точка входа импортирует остальные скрипты и стили. В новых приложениях две точки входа. Они перечислены в опции `input` плагина в файле `vite.config.ts`:

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
}),
```

Чтобы подключить точки входа на странице, вызовите `vite` в разделе `<head>` макета. Пока работает сервер разработки, `vite` генерирует теги `<script>` и `<link>` с адресами этого сервера. В остальных случаях теги указывают на файлы из сборки и подключают CSS, который импортирует каждый скрипт:

```html
<!-- resources/views/layout.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        {{head}}
        {{viteReactRefresh}}
        {{vite "resources/css/app.css" "resources/js/app.tsx"}}
    </head>
    <body>
        {{block "content" .}}{{end}}
    </body>
</html>
```

`viteReactRefresh` включает React Fast Refresh, который обновляет компонент без потери его состояния. Этот helper добавляет скрипт только при работающем сервере разработки. Вызов должен стоять перед `vite`. Если вы не используете React, пропустите этот вызов. Если приложение использует Inertia, его [корневое представление](inertia.md#the-root-view) подключает скрипты с помощью тех же двух helper.

> [!NOTE]
> Пока вы не выполните `npm run build` или не запустите сервер разработки, `vite` вставляет вместо тегов HTML-комментарий и записывает предупреждение в log. Если страница открывается без стилей, проверьте, собраны ли ассеты.

<a name="processing-static-assets"></a>
## Обработка статических ассетов

Изображения и шрифты тоже время от времени меняются. Имя с версией позволяет браузерам хранить каждую версию в cache бессрочно. Vite добавляет версию в имя каждого файла, к которому скрипты, стили или представления обращаются через него. Если указать абсолютный путь к файлу в `public`, например `/favicon.ico`, Vite его не обрабатывает, а Laravel отдаёт файл как есть.

<a name="in-javascript-and-css"></a>
### В JavaScript и CSS

Если вы импортируете изображение в скрипте или указываете относительный путь к нему в CSS, Vite включает в сборку копию с версией в имени. Например, компонент страницы может импортировать логотип Laravel из `resources/images`:

```tsx
import laravel from '../../images/laravel.svg';

export default function Welcome() {
    return <img src={laravel} alt="Laravel" />;
}
```

Относительный путь отсчитывается от каталога файла, в котором он указан. Поэтому `../../images` в файле из `resources/js/pages` указывает на `resources/images`.

<a name="in-views"></a>
### В представлениях

В представлениях тоже могут понадобиться файлы с версией в имени, например логотип в макете. Представление не может импортировать файл так же, как скрипт. Укажите в опции `assets` плагина, какие файлы нужны вашим представлениям:

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
    assets: ['resources/images/**', 'resources/fonts/**'],
}),
```

При следующем запуске `npm run build` Vite добавит версии в имена этих файлов. В представлении `viteAsset` возвращает URL файла по его пути в приложении:

```html
<img src="{{viteAsset "resources/images/logo.png"}}" alt="Acme">
```

Пока работает сервер разработки, `viteAsset` возвращает URL файла на этом сервере. Если файла нет в сборке, например он не входит в набор `assets` или появился после последней сборки, рендеринг завершится ошибкой, в которой будет указано имя файла. Для работы `viteAsset` запрос не нужен, поэтому этот helper работает и в [представлениях писем](mail.md#mail-views), и в представлениях, которые рендерятся при выполнении job.

<a name="serving-assets-from-a-cdn"></a>
## Раздача ассетов через CDN

Чтобы отдавать собранные Vite ассеты через CDN, задайте `ASSET_URL` и в окружении, где выполняется `npm run build`, и в окружении, где работает приложение:

```ini
ASSET_URL=https://cdn.example.com
```

Затем загрузите `public/build` в CDN по пути `/build` и оставьте манифест также на сервере приложения. Страницы будут загружать каждый файл с CDN:

```text
https://cdn.example.com/build/assets/app-4f2a.js
```

CDN должна разрешать кросс-доменные запросы со страниц вашего приложения, иначе браузеры не будут выполнять скрипты.

<a name="environment-variables"></a>
## Переменные окружения

Иногда скриптам нужна настройка из окружения, например публичный ключ системы отслеживания ошибок. Vite тоже читает файл `.env` и передаёт скриптам переменные, имена которых начинаются с `VITE_`:

```ini
VITE_SENTRY_DSN=https://4f2a9c1b@o1.ingest.sentry.io/7
```

В скриптах эти переменные доступны через `import.meta.env`:

```ts
const dsn = import.meta.env.VITE_SENTRY_DSN;
```

> [!WARNING]
> Каждая переменная с префиксом `VITE_` попадает в JavaScript, который загружает браузер. Никогда не храните секреты в таких переменных.

<a name="content-security-policy"></a>
## Политика безопасности контента

[Политика безопасности контента](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) определяет, какие скрипты браузер может выполнить на странице. Например, если злоумышленник вставит тег `<script>` в комментарий или профиль, браузер откажется выполнять этот скрипт. Строгая политика разрешает только теги с nonce из ответа — случайным значением, которое меняется с каждым запросом.

Чтобы у каждого запроса был свой nonce, напишите middleware. Он создаёт nonce с помощью `rand.Text` из пакета `crypto/rand`, передаёт его в `vite.WithCSPNonce` и указывает как разрешённый в заголовке ответа `Content-Security-Policy`:

```go
package security

import (
	"crypto/rand"

	"go.laravel.com/vite"
	"go.laravel.com/web"
)

// ContentSecurityPolicy lets each page run only the scripts that carry
// the request's nonce.
type ContentSecurityPolicy struct{}

func (ContentSecurityPolicy) Handle(r *web.Request, next web.Next) *web.Response {
	nonce := rand.Text()

	res := next(r.WithContext(vite.WithCSPNonce(r.Context(), nonce)))

	return res.WithHeader(
		"Content-Security-Policy",
		"script-src 'nonce-"+nonce+"' 'strict-dynamic'; object-src 'none'; base-uri 'none'",
	)
}
```

Затем добавьте `security.ContentSecurityPolicy` к [глобальным middleware](middleware.md#global-middleware) в опции `Middleware` файла `bootstrap/app.go`:

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Global.Append(security.ContentSecurityPolicy{})
},
```

В тегах, которые генерируют `vite` и `viteReactRefresh`, теперь есть nonce, например `<script type="module" src="/build/assets/app-4f2a.js" nonce="...">`. Поэтому страницы и корневое представление Inertia по-прежнему загружают скрипты. Встроенные страницы ошибок Laravel также добавляют nonce к стилям и скриптам, размещённым прямо в HTML. С директивой `'strict-dynamic'` браузер также выполняет скрипты, которые импортируются из ваших точек входа.

Nonce нужен и скриптам, которые вы пишете в представлениях. Например, в макете может быть скрипт, который применяет тёмную тему посетителя до отрисовки страницы. В любом представлении `cspNonce` возвращает nonce запроса:

```html
<script nonce="{{cspNonce}}">
    document.documentElement.classList.toggle('dark', localStorage.theme === 'dark');
</script>
```

В обработчике или middleware тот же nonce возвращает `vite.CSPNonce(r)`.

<a name="subresource-integrity"></a>
### Проверка целостности подресурсов

[Проверка целостности подресурсов](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) заставляет браузер проверять, совпадают ли загружаемые скрипты и таблицы стилей с соответствующими файлами из сборки. Если кто-то изменит копию файла на сервере или по пути к браузеру, браузер откажется использовать этот файл. В манифесте Vite нет хешей, которые сверяет браузер, но их добавляет плагин `vite-plugin-manifest-sri`. Установите его:

```shell
npm install --save-dev vite-plugin-manifest-sri
```

Затем добавьте плагин в `vite.config.ts`:

```ts
import manifestSRI from 'vite-plugin-manifest-sri';

export default defineConfig({
    plugins: [
        laravel({
            // ...
        }),
        manifestSRI(),
    ],
});
```

После следующего запуска `npm run build` каждый тег, который генерирует `vite`, получит атрибут `integrity` со значением для этого файла, например `<script type="module" src="/build/assets/app-4f2a.js" integrity="sha384-...">`. Пока работает сервер разработки, у тегов нет атрибута `integrity`, поскольку файлы на сервере меняются при сохранении.

<a name="vite-in-tests"></a>
## Vite в тестах

Для тестов сборка ассетов не нужна. Без сборки `vite` вставляет HTML-комментарий, а `viteAsset` возвращает пустой URL. Страницы при этом рендерятся, и assertion по-прежнему могут проверить их содержимое. Оба helper в этом случае записывают предупреждение в log.

Если ассеты уже собраны, оба helper работают так же, как в production. Если путь, переданный в `viteAsset`, отсутствует в сборке, рендеринг страницы завершится ошибкой и в тесте. Так вы обнаружите опечатку в пути до того, как посетители заметят, что изображение не загрузилось.
