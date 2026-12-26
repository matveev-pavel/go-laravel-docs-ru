# Установка

- [Знакомство с Laravel](#meet-laravel)
- [Создание приложения](#creating-an-application)
    - [Установка Laravel CLI](#installing-the-laravel-cli)
    - [Создание приложения через CLI](#creating-your-application)
    - [Базы данных и миграции](#databases-and-migrations)
    - [Запуск приложения](#running-the-application)
- [Запуск в production](#running-in-production)
    - [Health check](#health-checks)
- [Deploy в Laravel Cloud](#deploying-to-laravel-cloud)
- [Следующие шаги](#next-steps)

<a name="meet-laravel"></a>
## Знакомство с Laravel

> [!WARNING]
> Laravel для Go пока находится в бета-версии. В релизах до версии 1.0 возможны несовместимые изменения в API и конфигурации.

Laravel для Go — full-stack фреймворк для веб-приложений. В нём уже есть необходимые любому веб-приложению средства маршрутизации, middleware, сессии, инструменты для работы с базами данных, queue и helper для тестирования. Вы можете сосредоточиться на том, что делает ваше приложение.

Laravel построен непосредственно на стандартном пакете Go `net/http`. Приложение реализует `http.Handler`, каждый запрос встраивает стандартный `*http.Request`, а вы можете использовать стандартные [обработчики](handlers.md#standard-handlers) и [middleware](middleware.md#standard-middleware) из остальной экосистемы Go. Поверх `net/http` Laravel предоставляет всё, что нужно для разработки сложных приложений, от аутентификации и валидации до queue, почты, уведомлений и broadcasting.

<a name="creating-an-application"></a>
## Создание приложения

Прежде чем создать первое приложение на Laravel, установите на свой компьютер Go, Node.js и Git.

Для Laravel нужен Go версии 1.27 или новее. Если Go ещё не установлен, скачайте установщик для своей операционной системы с [сайта Go](https://go.dev/dl/). Если Go уже установлен, проверьте его версию командой `go version`.

Фронтенд приложения собирается с помощью Node.js. Скачайте LTS-релиз с [сайта Node.js](https://nodejs.org/en/download). Там есть графические установщики для macOS и Windows. На большинстве компьютеров Git уже установлен. Если у вас его нет, скачайте его с [сайта Git](https://git-scm.com/downloads).

<a name="installing-the-laravel-cli"></a>
### Установка Laravel CLI

Laravel CLI создаёт приложения и запускает их команды. На macOS и Linux установите его следующей командой.

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

На Windows выполните следующую команду в PowerShell.

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Установщик помещает команду `laravel` в каталог `~/.laravel/bin` и добавляет этот каталог в `PATH`. Перед первым запуском команды откройте новый терминал. Когда выйдет новая версия CLI, команда `laravel new` сообщит об этом и предложит обновить CLI.

#### Устранение конфликтов PATH

[Laravel Herd](https://herd.laravel.com) и прежний установщик Laravel на базе Composer также предоставляют команду `laravel`. Если у вас установлен хотя бы один из них, откройте новый терминал и проверьте, какой исполняемый файл оболочка находит первым.

```shell
laravel --version
```

Вывод должен начинаться с `Laravel CLI`. Если команда выводит версию другого установщика, в `PATH` перед `~/.laravel/bin` стоит другой каталог. Чтобы увидеть все исполняемые файлы `laravel`, доступные через `PATH`, выполните `which -a laravel` на macOS или Linux либо `Get-Command laravel -All` в PowerShell на Windows.

Чтобы оболочка на macOS и Linux первой находила новую версию Laravel CLI, переместите добавленную установщиком строку с `PATH` в профиле оболочки (например, в `~/.zshrc` или `~/.bashrc`) ниже всех строк, которыми Herd или Composer меняют `PATH`. Если вы установили прежний установщик через Composer и он больше не нужен, его можно удалить командой `composer global remove laravel/installer`. На Windows переместите `%USERPROFILE%\.laravel\bin` выше каталога Herd или Composer в пользовательской переменной окружения `Path`. Затем откройте новый терминал и снова выполните `laravel --version`, чтобы проверить результат.

<a name="creating-your-application"></a>
### Создание приложения через CLI

Создайте приложение командой `laravel new`. Когда команда предложит выбрать язык, выберите Go. Чтобы пропустить этот вопрос, например при запуске из скрипта, передайте опцию `--go`.

```shell
laravel new example-app
cd example-app
```

CLI скачивает новое приложение в каталог `example-app`, создаёт файл `.env`, устанавливает зависимости фронтенда и компилирует приложение. Благодаря этому первая команда приложения запускается сразу. В новом приложении уже настроены [Inertia](inertia.md), React, TypeScript, Tailwind и [Vite Plus](https://viteplus.dev/).

CLI также генерирует ключ шифрования приложения и записывает его в `.env` как `APP_KEY`. Этот ключ используется для шифрования cookie и сессий, поэтому храните его в секрете. Если понадобится сменить ключ, следуйте [руководству по ротации ключей](encryption.md#rotating-your-encryption-key).

Файл `.env` содержит настройки, которые различаются на вашем компьютере и на серверах, например URL баз данных и ключи API. При работе с системой контроля версий не добавляйте этот файл в commit, поскольку в нём хранятся секреты. Подробнее о файле `.env` и настройках, которые Laravel из него читает, читайте в [руководстве по конфигурации](configuration.md).

> [!NOTE]
> Как бы вы ни назвали проект, модуль Go вашего приложения всегда называется `app`. Поэтому пути импорта собственных пакетов начинаются с `app/`, например `app/models`.

<a name="databases-and-migrations"></a>
### Базы данных и миграции

Приложение хранит в базе данных сведения о пользователях, job в queue и другие данные. Настройте базу перед запуском приложения. По умолчанию новые приложения используют PostgreSQL. Мы рекомендуем при разработке использовать ту же СУБД, что и в production, чтобы запросы, миграции и тесты работали одинаково. По умолчанию в файле `.env` указан URL подключения к локальной базе PostgreSQL с именем `laravel`.

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

> [!NOTE]
> Если PostgreSQL ещё не установлен на вашем компьютере, [DBngin](https://dbngin.com/) (macOS и Windows) и [Postgres.app](https://postgresapp.com/) (macOS) позволяют запустить локальный сервер PostgreSQL в несколько кликов.

Если ваш сервер PostgreSQL использует другое имя пользователя, пароль или порт, укажите их в этом URL. Подробнее об этой настройке читайте в разделе [о конфигурации](database.md#configuration) руководства по базам данных. Затем запустите [миграции](migrations.md) из каталога приложения, чтобы создать таблицы `users` и `sessions`, а также таблицы для cache и queue.

```shell
laravel migrate
```

Если базы данных ещё нет, команда `migrate` предложит её создать.

Вместо PostgreSQL можно использовать SQLite, MySQL или MariaDB. В файле `bootstrap/app.go` замените `postgres.Driver` в списке `Drivers` на `sqlite.Driver` или `mysql.Driver` и вместо `db/postgres` импортируйте пакет выбранного драйвера — `go.laravel.com/db/sqlite` или `go.laravel.com/db/mysql`. В файле `go.sum` нового приложения перечислены только зависимости драйвера PostgreSQL. Чтобы добавить зависимости нового драйвера, выполните `go mod tidy`.

```shell
go mod tidy
```

Затем укажите свою базу данных в `.env`.

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

Laravel создаст файл SQLite, когда приложение впервые подключится к базе. Миграции приложения работают со всеми поддерживаемыми базами данных.

<a name="running-the-application"></a>
### Запуск приложения

Запустите приложение командой `laravel dev`. Она одновременно запускает приложение, [queue worker](queues.md#running-the-worker) и Vite Plus.

```shell
laravel dev
```

Когда приложение запустится, откройте в браузере `http://127.0.0.1:8000`, чтобы увидеть приветственную страницу. При изменении любого файла `.go` или файла `.env` приложение пересобирается и перезапускается. Когда сервер снова заработает, страница в браузере обновится.

Пока работает Vite, изменения фронтенда видны в браузере благодаря горячей перезагрузке. При изменении [представления](views.md#reloading-and-deploying-views) в каталоге `resources/views/` страница обновляется.

У приложения есть собственные консольные команды. Например, `route:list` [выводит список маршрутов](routing.md#listing-your-routes). Выполняйте такие команды через `laravel` из каталога приложения или любого его подкаталога. CLI сначала компилирует приложение и показывает вывод компилятора только при ошибке сборки.

```shell
laravel route:list
```

Чтобы увидеть все команды приложения, выполните `laravel list`.

Чтобы проверить форматирование кода фронтенда, соблюдение правил линтера и типы, выполните `npm run check`. Чтобы применить доступные автоматические исправления, выполните `npm run check:fix`.

<a name="running-in-production"></a>
## Запуск в production

Чтобы проверить, как приложение работает в production, остановите `laravel dev`, соберите ассеты фронтенда, а затем соберите приложение в один исполняемый файл и запустите его.

```shell
npm run build
go build -o app .
./app
```

Если вы используете [серверный рендеринг](inertia.md#server-side-rendering) Inertia, задайте `INERTIA_SSR=true` и вместо этого соберите фронтенд командой `npm run build:ssr`. Затем запустите `node bootstrap/ssr/app.js` параллельно с приложением.

Когда будете готовы выложить приложение на сервер, воспользуйтесь [руководством по deploy](deployment.md). В нём описано, как собрать, настроить и запустить приложение в production.

> [!WARNING]
> Перед deploy убедитесь, что для `APP_ENV` задано значение `production`, а для `APP_DEBUG` — `false`. Если включён режим отладки, сообщение об ошибке и трассировку стека при панике на странице ошибки сервера видит любой посетитель.

<a name="health-checks"></a>
### Health check

Балансировщикам нагрузки и сервисам мониторинга доступности часто нужно знать, работает ли приложение. Для таких health check приложение отвечает по адресу `/up`. Как только приложение запустится, этот маршрут начнёт возвращать код состояния `200`. Путь маршрута задан в `bootstrap/app.go`, где его можно изменить.

```go
Routes: laravel.Routes{
	Web:      routes.Web,
	API:      routes.API,
	Channels: routes.Channels,
	Health:   "/up",
},
```

Укажите этот URL в настройках балансировщика нагрузки или сервиса мониторинга. Подробнее о том, как формируется ответ, читайте в разделе о [маршруте health check](routing.md#the-health-route) руководства по маршрутизации.

<a name="deploying-to-laravel-cloud"></a>
## Deploy в Laravel Cloud

Когда приложение Laravel Go будет готово к работе с реальными пользователями, лучше всего запустить его в [Laravel Cloud](https://laravel.com/cloud). Это полностью управляемая платформа для deploy от команды Laravel. Она выполняет deploy приложения при каждом push в Git и предоставляет следующие возможности.

- [Автомасштабирование](https://laravel.com/cloud/docs/compute#autoscaling) по объёму трафика и [масштабирование до нуля](https://laravel.com/cloud/docs/compute#scale-to-zero) при простое приложения, чтобы вы платили только за то, чем пользуетесь
- [Превью-окружения](https://laravel.com/cloud/docs/preview-environments) для каждого pull request
- Управляемые базы данных [MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql) и [Postgres](https://laravel.com/cloud/docs/resources/databases/postgres), а также управляемые хранилища cache на [Valkey](https://laravel.com/cloud/docs/resources/caches/valkey)
- [Управляемые queue](https://laravel.com/cloud/docs/queues), где число worker меняется в зависимости от числа ожидающих job
- [Объектное хранилище](https://laravel.com/cloud/docs/resources/object-storage) для файлов приложения
- Управляемые [серверы WebSocket](https://laravel.com/cloud/docs/resources/websockets)

Чтобы выложить приложение, [начните работу с Laravel Cloud](https://laravel.com/cloud).

<a name="next-steps"></a>
## Следующие шаги

Теперь приложение работает, и у вас может возникнуть вопрос, что изучать дальше. Начните со следующих руководств, чтобы понять, как устроено приложение Laravel.

- [Разработка](development.md)
- [Конфигурация](configuration.md)
- [Структура каталогов](structure.md)
- [Жизненный цикл запроса](lifecycle.md)
- [Контекст](context.md)

Освоив основы, можно приступать к разработке. В этих руководствах описано то, с чего начинают работу над большинством приложений, от определения маршрутов и валидации входных данных до хранения данных и тестирования.

- [Маршрутизация](routing.md)
- [Валидация](validation.md)
- [Базы данных](database.md)
- [Модели](models.md)
- [Inertia](inertia.md)
- [Тестирование](testing.md)
