# Хранение файлов

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Публичный диск](#the-public-disk)
    - [Laravel Cloud Object Storage](#laravel-cloud-object-storage)
    - [S3-совместимые диски](#s3-compatible-disks)
        - [Тайм-ауты](#s3-timeouts)
        - [Шифрование и класс хранения](#s3-encryption-and-storage-class)
        - [Учётные данные AWS](#aws-credentials)
    - [Диски с резервным источником чтения](#read-through-disks)
- [Получение экземпляров дисков](#obtaining-disk-instances)
    - [Диски по запросу](#on-demand-disks)
- [Получение файлов](#retrieving-files)
    - [Скачивание файлов](#downloading-files)
    - [URL файлов](#file-urls)
    - [Временные URL](#temporary-urls)
    - [Пути к файлам](#file-paths)
    - [Метаданные файлов](#file-metadata)
- [Сохранение файлов](#storing-files)
    - [Потоковая передача больших файлов](#streaming-large-files)
    - [Копирование и перемещение файлов](#copying-and-moving-files)
    - [Загрузка файлов](#file-uploads)
- [Удаление файлов](#deleting-files)
- [Каталоги](#directories)
- [Пользовательские драйверы](#custom-drivers)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Приложения хранят самые разные файлы: аватары, которые загружают пользователи, счета, которые вы формируете, и выгрузки для ночного отчёта. Пакет `storage` предоставляет единый API для работы с файлами на диске сервера, в [Laravel Cloud Object Storage](#laravel-cloud-object-storage) и в S3-совместимых объектных хранилищах. Код чтения и записи файлов одинаков и для сервера, и для облака.

<a name="configuration"></a>
## Конфигурация

Файлы хранятся на именованных дисках. Каждый диск — это каталог на вашем сервере или bucket в S3-совместимом хранилище. Переменная окружения `FILESYSTEM_DISK` задаёт имя диска, с которым функции пакета `storage` работают по умолчанию. В Laravel предусмотрены три диска:

| Диск | Расположение | Доступ |
| --- | --- | --- |
| `local` | `storage/app/private` (диск по умолчанию). | Через ваши обработчики и по [временным URL](#temporary-urls). |
| `public` | `storage/app/public`. | Доступен всем по пути `/storage`. |
| `s3` | Bucket, который настраивают переменные `AWS_*`, если задана `AWS_BUCKET`. | Доступ определяется policy для этого bucket. |

Большинству приложений хватает этих дисков. Чтобы добавить ещё один диск, например каталог для документов, добавьте его в `cfg.Filesystems.Disks` в функции [`configure`](configuration.md#changing-laravels-configuration), указанной в опциях приложения. Laravel вызывает эту функцию для приложения и его тестов. Корень локального диска указывается относительно [базового пути](configuration.md#the-base-path) приложения:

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
	cfg.Filesystems.Disks["documents"] = config.LocalDisk{Root: "storage/app/documents"}
}
```

<a name="the-public-disk"></a>
### Публичный диск

На диске `public` хранятся файлы, которые может скачать любой, например аватары пользователей. Laravel отдаёт их по пути `/storage`, поэтому файл `avatars/1.png` доступен по адресу `https://example.com/storage/avatars/1.png`.

Чтобы с добавленного локального диска можно было получать файлы по HTTP, задайте `Mount` — путь в URL, по которому Laravel будет их отдавать. Если задан только путь монтирования, файлы можно скачать только по [временным URL](#temporary-urls). Задайте `Public`, чтобы любой мог скачать их напрямую:

```go
cfg.Filesystems.Disks["images"] = config.LocalDisk{
	Root:   "storage/app/images",
	Mount:  "/images",
	Public: true,
}

cfg.Filesystems.Disks["documents"] = config.LocalDisk{
	Root:  "storage/app/documents",
	Mount: "/documents",
}
```

С такой конфигурацией любой может скачать файл `banners/hero.png` с диска `images` по адресу `https://example.com/images/banners/hero.png`. Файлы с диска `documents` можно скачать по пути `/documents` только по временным URL.

Если запрос файла совпадает с одним из маршрутов приложения, приоритет у маршрута. Например, `/{locale}/about` обрабатывает запрос к `/storage/about`. При более общем маршруте с подстановочным параметром, например `/{path...}`, Laravel по-прежнему отдаёт с диска файлы по пути `/storage`.

<a name="laravel-cloud-object-storage"></a>
### Laravel Cloud Object Storage

При deploy в [Laravel Cloud](https://laravel.com/cloud) храните загруженные и сгенерированные файлы в bucket сервиса [Laravel Cloud Object Storage](https://laravel.com/cloud/docs/resources/object-storage), а не на диске сервера: при каждом deploy сервер получает чистый диск, и у экземпляров приложения нет общего диска. Laravel Cloud Object Storage работает сразу, устанавливать AWS SDK не нужно.

Когда вы подключаете bucket к окружению в дашборде Laravel Cloud, Laravel добавляет для него диск с выбранным вами именем. Этот диск заменяет встроенный диск с тем же именем, например `local` или `public`. Так приложение может использовать локальные диски при разработке и облачные bucket в production без изменений в коде. Если указать в дашборде, что этот bucket — диск окружения по умолчанию, функции пакета `storage` будут работать с ним.

У всех файлов в bucket одинаковая видимость. У файлов в публичном bucket есть [публичные URL](#file-urls) на его публичном домене. Файлы из приватного bucket можно скачать только по [временным URL](#temporary-urls), которые действуют до семи дней. Если приложение хранит и публичные, и приватные файлы, подключите приватный bucket как диск по умолчанию, а публичный — под именем `public`.

Чтобы обращаться к bucket Laravel Cloud извне, например при локальной разработке, добавьте `config.CloudDisk` в функцию `configure`. Укажите имя bucket, его endpoint и ключи доступа из дашборда. Для приватного bucket не задавайте `URL`:

```go
cfg.Filesystems.Disks["avatars"] = config.CloudDisk{
	Bucket:   "avatars",
	Endpoint: env.String("CLOUD_BUCKET_ENDPOINT"),
	URL:      "https://avatars.laravel.cloud",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("CLOUD_BUCKET_KEY"),
		SecretAccessKey: env.String("CLOUD_BUCKET_SECRET"),
	},
}
```

<a name="s3-compatible-disks"></a>
### S3-совместимые диски

Чтобы хранить файлы в Amazon S3 или другом S3-совместимом объектном хранилище, задайте переменные `AWS_*` в файле `.env`. Когда вы задаёте `AWS_BUCKET`, Laravel добавляет диск `s3` и сам подписывает запросы к S3, поэтому устанавливать AWS SDK не нужно. Если вы не укажете ключ доступа и секрет, Laravel найдёт [учётные данные](#aws-credentials) так же, как утилита командной строки AWS, в том числе через роль IAM для EC2 или ECS:

```ini
FILESYSTEM_DISK=s3

AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket
```

Диск `s3` работает с любым S3-совместимым сервисом, в том числе с Cloudflare R2, DigitalOcean Spaces и MinIO. В `AWS_ENDPOINT` укажите endpoint провайдера. Для провайдеров вроде MinIO, которым нужны path-style URL, включите `AWS_USE_PATH_STYLE_ENDPOINT`. Для Cloudflare R2 также задайте для `AWS_DEFAULT_REGION` значение `auto`:

```ini
AWS_ENDPOINT=https://objects.example.com
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_URL=https://cdn.example.com
```

`AWS_URL` задаёт префикс [публичных URL файлов](#file-urls) на диске, например домен вашего CDN. Доступ на чтение для всех определяется policy, заданной для bucket. Laravel никогда не меняет права доступа к файлу, поэтому публичный URL файла в приватном bucket не открывает к нему доступ.

Чтобы настроить ещё один bucket в S3, добавьте `config.S3Disk` в функцию `configure`. Для настройки диска также можно задать `Credentials`, `Endpoint`, `PathStyle` и `URL`:

```go
cfg.Filesystems.Disks["documents"] = config.S3Disk{
	Bucket:    "acme-documents",
	Region:    "eu-west-1",
	Endpoint:  "https://objects.example.com",
	PathStyle: true,
	URL:       "https://documents.example.com",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("DOCS_AWS_ACCESS_KEY_ID"),
		SecretAccessKey: env.String("DOCS_AWS_SECRET_ACCESS_KEY"),
	},
}
```

<a name="s3-timeouts"></a>
#### Тайм-ауты

По умолчанию на установление TCP-соединения для диска S3 отводится до 30 секунд. Тайм-аута запроса по умолчанию нет. Чтобы изменить эти лимиты, задайте `ConnectTimeout` и `Timeout` в `config.S3Disk`:

```go
cfg.Filesystems.Disks["documents"] = config.S3Disk{
	Bucket:         "acme-documents",
	Region:         "eu-west-1",
	ConnectTimeout: 5 * time.Second,
	Timeout:        30 * time.Second,
}
```

`Timeout` действует для каждого запроса и включает время отправки файла. При загрузке файла по частям тайм-аут отсчитывается отдельно для каждой части. При скачивании тайм-аут действует только до получения заголовков ответа от S3, поэтому на чтение файла можно потратить больше времени.

<a name="s3-encryption-and-storage-class"></a>
#### Шифрование и класс хранения

Если policy для вашего bucket отклоняет загрузку файлов без запроса на шифрование на стороне сервера, любая запись через диск S3 с настройками по умолчанию завершится ошибкой `AccessDenied`. Чтобы запрашивать шифрование при сохранении каждого файла на диск, задайте `ServerSideEncryption` в `config.S3Disk`. Вы также можете выбрать ключ KMS для шифрования файлов и более дешёвый класс хранения для файлов, которые редко читаете:

```go
cfg.Filesystems.Disks["uploads"] = config.S3Disk{
	Bucket:               "acme-uploads",
	Region:               "eu-west-1",
	ServerSideEncryption: "aws:kms",
	KMSKeyID:             "alias/uploads",
	BucketKeyEnabled:     true,
	StorageClass:         "STANDARD_IA",
}
```

Чтобы использовать ключи, которыми управляет S3, присвойте `ServerSideEncryption` значение `AES256` и не задавайте `KMSKeyID` и `BucketKeyEnabled`. Параметр `BucketKeyEnabled` включает S3 Bucket Key. Это сокращает число запросов к KMS и снижает расходы на этот сервис.

<a name="aws-credentials"></a>
#### Учётные данные AWS

На AWS серверу обычно назначают роль IAM, чтобы не копировать в `.env` ключи с длительным сроком действия. Если для диска не заданы ключи, Laravel ищет учётные данные сначала в переменных окружения `AWS_*`, затем в профиле, указанном в `AWS_PROFILE`, и наконец в роли, которую EC2, ECS или EKS назначает серверу. Laravel обновляет временные учётные данные роли до истечения их срока действия. Если `AWS_DEFAULT_REGION` не задана, Laravel ищет регион в тех же местах. Если регион нигде не указан, Laravel использует `us-east-1`.

На своём компьютере вы можете указать в `AWS_PROFILE` профиль, которым уже пользуетесь в утилите командной строки AWS, в том числе профиль, в который входите через `aws sso login`:

```ini
AWS_PROFILE=acme-staging
AWS_BUCKET=acme-staging-uploads
```

<a name="read-through-disks"></a>
### Диски с резервным источником чтения

При переносе файлов с одного диска на другой, например из локального хранилища в S3, диск с резервным источником чтения позволяет сохранить приложение доступным на время переноса. При чтении Laravel сначала ищет файл на основном диске и обращается к резервному, если на основном файла нет. Запись всегда идёт на основной диск:

```go
cfg.Filesystems.Disks["uploads"] = config.ReadThroughDisk{Primary: "s3", Fallback: "local"}
```

По умолчанию, если Laravel при чтении находит файл на резервном диске, он копирует его на основной, чтобы при следующем чтении файл нашёлся там. Если копирование не удаётся, Laravel записывает ошибку в log, но чтение завершается успешно, если только вы не задали для `Promotion` значение `config.PromoteRequired`. Чтобы файлы оставались на резервном диске, задайте для `Promotion` значение `config.PromoteNever`.

При удалении файла Laravel убирает его с обоих дисков, чтобы резервный диск позже не вернул устаревшую копию.

<a name="obtaining-disk-instances"></a>
## Получение экземпляров дисков

Функции пакета `storage` работают с диском по умолчанию. Первым аргументом каждой функции служит контекст. В обработчике передавайте в качестве контекста сам запрос. Например, этот обработчик записывает отчёт в формате CSV на диск по умолчанию:

```go
package reports

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Чтобы обратиться к конкретному диску, передайте его имя в `storage.Use`. Функция вернёт диск, у которого есть метод для каждой функции пакета. Если в конфигурации нет диска с таким именем, вызов приведёт к панике:

```go
err := storage.Use("s3").Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
```

Функции для работы с хранилищем можно вызывать в любой части приложения, в том числе в обработчиках, [консольных командах](console.md) и [job в queue](queues.md). Вне обработчика передавайте полученный `ctx`. Пути отсчитываются от корня диска, поэтому `reports/monthly.csv` на диске `local` соответствует пути `storage/app/private/reports/monthly.csv`. Если путь начинается с `/` или содержит сегмент `..`, операция вернёт ошибку, соответствующую `fs.ErrInvalid`.

Некоторые функции принимают сам диск, а не его имя. Например, так работает `web.DiskDownload`. Для диска по умолчанию передайте `storage.From(r)`, а для диска с заданным именем — `storage.Use("public")`.

<a name="on-demand-disks"></a>
### Диски по запросу

Если нужного диска нет в конфигурации, например если каталог передали в консольную команду, создайте диск с помощью `storage.Build`:

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/storage"
)

imports, err := storage.Build(ctx, config.LocalDisk{Root: "/var/imports"})
if err != nil {
	return err
}

orders, err := imports.Get(ctx, "orders.csv")
```

Laravel не обслуживает созданный таким способом локальный диск по HTTP. У него нет пути монтирования, поэтому он не может генерировать URL. Тем не менее с него можно [отдавать файлы на скачивание](#downloading-files). Созданные таким способом диски S3 и Laravel Cloud, а также диски с пользовательским драйвером генерируют публичные и временные URL, если их драйверы это поддерживают.

<a name="retrieving-files"></a>
## Получение файлов

Чтобы прочитать байты файла, используйте `storage.Get`. Чтобы декодировать файл JSON, используйте `storage.JSON` и укажите в квадратных скобках нужный тип, например структуру настроек:

```go
import "go.laravel.com/storage"

type Settings struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

contents, err := storage.Get(r, "reports/monthly.csv")

settings, err := storage.JSON[Settings](r, "settings.json")
```

Функции `Get` и `JSON` читают файл целиком в память, поэтому для файлов больше 8 МиБ возвращают ошибку, соответствующую `storage.ErrTooLarge`. Для большого файла увеличьте лимит через `GetWithLimit` или откройте файл через `ReadStream` и читайте его по частям. Значение типа `*storage.File`, которое возвращает `ReadStream`, реализует интерфейс `io.ReadSeekCloser`. Поэтому файл можно передать в любую функцию, принимающую `io.Reader`, например в `csv.NewReader`. Закройте файл, когда закончите чтение:

```go
contents, err := storage.GetWithLimit(ctx, "exports/orders.csv", 32<<20)

file, err := storage.ReadStream(ctx, "exports/orders.csv")
if err != nil {
	return err
}
defer file.Close()

orders := csv.NewReader(file)

// Read each order...
```

Чтобы проверить, существует ли файл, используйте `storage.Exists` или `storage.Missing`:

```go
exists, err := storage.Exists(r, "reports/monthly.csv")
```

При чтении отсутствующего файла возвращается ошибка, соответствующая `fs.ErrNotExist`. Если вернуть её из обработчика через `web.Fail`, клиент получит ответ с кодом `500`: отсутствие внутреннего файла обычно означает ошибку в приложении. Если имя файла указано в запросе, отвечайте кодом `404`:

```go
package reports

import (
	"errors"
	"io/fs"
	"net/http"

	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	contents, err := storage.Get(r, "reports/"+r.PathValue("name"))
	if errors.Is(err, fs.ErrNotExist) {
		return web.Abort(http.StatusNotFound)
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(string(contents))
}
```

<a name="downloading-files"></a>
### Скачивание файлов

Верните из обработчика `web.DiskDownload`, чтобы браузер предложил сохранить файл. Браузер сохранит файл под переданным именем. Если передать `""`, он возьмёт имя файла из пути. Чтобы показать файл прямо в браузере, например PDF или изображение, верните `web.DiskFile`. В обоих случаях, если файла нет, ответ будет с кодом `404`:

```go
package invoices

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	// Verify that the user is authorized to view this invoice...

	path := "invoices/" + r.PathValue("invoice") + ".pdf"

	return web.DiskDownload(storage.From(r), path, "Invoice.pdf")
}
```

Запросы на скачивание проходят через ваш обработчик, поэтому вы можете проверять права доступа при каждом запросе. Чтобы отдавать приватные файлы, например счета, используйте `web.DiskDownload` вместо публичного URL.

<a name="file-urls"></a>
### URL файлов

Вызовите `URL`, чтобы получить публичный URL файла на диске `public`, на локальном диске с заданным `Public`, в публичном bucket Laravel Cloud или на диске S3:

```go
link, err := storage.Use("public").URL(r, "avatars/1.png")
```

Для диска `public` в этом примере метод вернёт `https://example.com/storage/avatars/1.png`. Для публичного bucket Laravel Cloud он вернёт URL на публичном домене этого bucket. Для диска S3 метод использует `AWS_URL`, если он задан, либо собственный URL bucket.

<a name="temporary-urls"></a>
### Временные URL

Чтобы дать доступ к приватному файлу на ограниченное время, сгенерируйте подписанный временный URL:

```go
link, err := storage.TemporaryURL(r, "invoices/1.pdf", 5*time.Minute)
```

Для локального диска Laravel подписывает URL ключом приложения и отдаёт файл по [пути монтирования](#the-public-disk) диска. В случае S3 и Laravel Cloud подписанный URL ведёт браузер напрямую к вашему bucket.

Чтобы браузер предложил скачать файл вместо того, чтобы открыть его, передайте `storage.DownloadAs` в `TemporaryURL`. Также можно задать тип MIME файла с помощью `storage.ContentType`:

```go
link, err := storage.TemporaryURL(r, "invoices/1.pdf", 5*time.Minute,
	storage.DownloadAs("Invoice.pdf"),
	storage.ContentType("application/pdf"),
)
```

Для предварительного просмотра прямо в браузере используйте `storage.InlineAs("Invoice.pdf")` вместо `storage.DownloadAs("Invoice.pdf")`.

Браузер также может загружать файл прямо на диск. В случае S3 или Laravel Cloud большие файлы вроде видео тогда не проходят через приложение. `TemporaryUploadURL` возвращает подписанный URL, а также HTTP-метод запроса и заголовки, которые должен отправить браузер:

```go
upload, err := storage.TemporaryUploadURL(r, "incoming/video.mp4", 5*time.Minute)
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]any{
	"url":     upload.URL,
	"method":  upload.Method,
	"headers": upload.Header,
})
```

Чтобы браузер обязательно отправлял заголовок `Content-Type` с указанным значением, используйте `TemporaryUploadURLWithType`:

```go
upload, err := storage.TemporaryUploadURLWithType(r, "incoming/video.mp4", 5*time.Minute, "video/mp4")
```

При загрузке по этому URL нужен заголовок `Content-Type: video/mp4`, но клиент может отправить его даже при загрузке текстового файла. Если приложение принимает только видео MP4, проверьте загруженный файл перед обработкой.

<a name="file-paths"></a>
### Пути к файлам

Некоторым инструментам, например библиотекам для работы с изображениями и программам командной строки, нужен файл на диске. Для локального диска `Path` возвращает путь к файлу в файловой системе. Если передать пустой путь, метод вернёт корневой каталог диска. Для нелокального диска, например диска S3, диска Laravel Cloud или диска с пользовательским драйвером, `Path` возвращает ошибку, соответствующую `errors.ErrUnsupported`. В таком случае читайте байты файла из хранилища:

```go
path, err := storage.Use("local").Path(r, "imports/orders.csv")
if errors.Is(err, errors.ErrUnsupported) {
	// Read the file's bytes from the bucket instead...
} else if err != nil {
	return web.Fail(err)
}
```

Для [диска с резервным источником чтения](#read-through-disks) метод возвращает путь на основном диске, даже если файл пока есть только на резервном. Для диска с [fake](#testing) он возвращает путь внутри временного каталога этого диска. Файл и его родительские каталоги к этому моменту могут ещё не существовать. Прежде чем передать путь программе, которая будет по нему писать, убедитесь, что каталог существует. Его можно создать, например, с помощью `MakeDirectory`. При чтении и записи Laravel отклоняет символические ссылки, ведущие за пределы корневого каталога диска, но программа, которой вы передадите путь, по такой ссылке перейдёт.

<a name="file-metadata"></a>
### Метаданные файлов

Используйте `Size`, `LastModified` и `MimeType`, чтобы получить отдельные характеристики файла. Чтобы получить все три за один вызов, используйте `Stat`. Функция `Stat` возвращает `storage.Metadata` с полями `Size`, `ContentType` и `LastModified`:

```go
size, err := storage.Size(r, "reports/monthly.csv")
modified, err := storage.LastModified(r, "reports/monthly.csv")
mimeType, err := storage.MimeType(r, "reports/monthly.csv")

metadata, err := storage.Stat(r, "reports/monthly.csv")
```

Тип MIME определяется по имени файла или берётся из сервиса хранения. Байты файла при этом не проверяются, поэтому не полагайтесь на `MimeType` при проверках безопасности.

<a name="storing-files"></a>
## Сохранение файлов

Чтобы записать файл, используйте `storage.Put`. Если по этому пути уже есть файл, он будет заменён. В примере сохраняются отчёт в формате CSV и аватар, полученный через [HTTP-клиент](http-client.md). Байты аватара содержатся в поле `Body` ответа:

```go
import (
	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))

avatar, err := httpclient.EnsureSuccessful().Get(r, "https://example.com/avatars/taylor.png")
if err != nil {
	return web.Fail(err)
}

err = storage.Put(r, "avatars/1.png", avatar.Body)
```

<a name="streaming-large-files"></a>
### Потоковая передача больших файлов

`Put` держит файл целиком в памяти. Для больших файлов, таких как видео или выгрузки из базы данных, используйте `WriteStream`. Он записывает данные из `io.Reader` в хранилище по мере поступления. Например, эта функция из команды импорта [передаёт выгрузку партнёра потоком](http-client.md#streaming-responses) в S3:

```go
package commands

import (
	"context"
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

func importOrders(ctx context.Context) error {
	export, err := httpclient.EnsureSuccessful().
		Stream(ctx, http.MethodGet, "https://partner.example.com/exports/orders.csv")
	if err != nil {
		return err
	}
	defer export.Body.Close()

	return storage.Use("s3").WriteStream(ctx, "exports/orders.csv", export.Body)
}
```

Чтобы читать файл из хранилища потоком, откройте его через [`ReadStream`](#retrieving-files). Возвращённый файл реализует `io.Reader`, поэтому его можно сразу передать в `WriteStream` для другого диска.

<a name="copying-and-moving-files"></a>
### Копирование и перемещение файлов

Для копирования и перемещения файла в пределах одного диска используйте `Copy` и `Move`. Чтобы перенести файл на другой диск, используйте `CopyToDisk` и `MoveToDisk`. Последним аргументом `CopyToDisk` и `MoveToDisk` передайте путь на целевом диске или `""`, чтобы сохранить прежний путь:

```go
err := storage.Copy(r, "reports/annual.pdf", "archive/annual.pdf")

local := storage.Use("local")
s3 := storage.Use("s3")

err = local.CopyToDisk(r, "reports/annual.pdf", s3, "")

err = local.MoveToDisk(r, "reports/annual.pdf", s3, "archive/annual.pdf")
```

При перемещении на другой диск файл сначала копируется. Оригинал удаляется, только если копирование прошло успешно.

<a name="file-uploads"></a>
### Загрузка файлов

Файлы, которые загружают пользователи, например аватары и документы, поступают в поля типа `*web.Upload` [структуры, прошедшей валидацию](validation.md#files). Передайте диск и каталог в `Store`, чтобы сохранить файл под случайно сгенерированным именем с расширением, которое соответствует его содержимому. `Store` вернёт путь к сохранённому файлу, и вы сможете записать его в базу данных:

```go
package avatars

import (
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateAvatar struct {
	Avatar *web.Upload `json:"avatar"`
}

func (f *UpdateAvatar) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	// Save the path on the user...

	return web.Back()
}
```

Чтобы сохранить файл на диске по умолчанию, передайте `storage.From(r)`. Чтобы самостоятельно задать имя файла, используйте `StoreAs`. Например, этот обработчик доступен по маршруту только для вошедших пользователей и называет каждый аватар по ID пользователя:

```go
import (
	"fmt"

	"go.laravel.com/storage"
	"go.laravel.com/web"

	"app/models"
)

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	name := fmt.Sprintf("%d.%s", user.ID, form.Avatar.Extension())

	if _, err := form.Avatar.StoreAs(r, storage.Use("public"), "avatars", name); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Extension` проверяет байты файла, а не имя, которое передал клиент. Если файл прошёл проверку по правилу `Image`, расширение всегда будет соответствовать формату изображения, например `png` или `jpg`.

Никогда не передавайте поле `Name` загруженного файла в `StoreAs`. Пользователь может задать это значение и перезаписать чужой файл. Подробнее о проверке загруженных файлов читайте в разделе [о файлах](requests.md#files) руководства по запросам.

<a name="deleting-files"></a>
## Удаление файлов

Чтобы удалить файл, используйте `storage.Delete`. Если путь не существует, операция завершится без ошибки:

```go
err := storage.Delete(r, "avatars/1.png")
```

Чтобы удалить несколько файлов за один вызов, передайте их пути в `storage.DeleteMany`. На дисках S3 и Laravel Cloud каждый запрос удаляет до 1000 файлов:

```go
err := storage.DeleteMany(r, []string{"reports/january.csv", "reports/february.csv"})
```

Если часть файлов удалить не удаётся, Laravel всё равно удаляет остальные и возвращает ошибку `*storage.DeleteError`. В ней перечислены пути к неудалённым файлам и причина сбоя для каждого:

```go
err := storage.DeleteMany(r, paths)
if failed, ok := errors.AsType[*storage.DeleteError](err); ok {
	for _, failure := range failed.Failures {
		slog.WarnContext(r, "file not deleted", "path", failure.Path, "error", failure.Err)
	}
}
```

<a name="directories"></a>
## Каталоги

Используйте `Files`, чтобы получить список файлов в каталоге, и `AllFiles`, чтобы включить файлы из всех подкаталогов. Аналогично `Directories` и `AllDirectories` перечисляют подкаталоги и вложенные подкаталоги. Каждая из этих функций возвращает итератор, который позволяет перебирать пути и ошибки в цикле:

```go
for path, err := range storage.Files(r, "reports") {
	if err != nil {
		return web.Fail(err)
	}

	// Use the path...
}
```

Используйте `MakeDirectory`, чтобы создать каталог вместе с недостающими родительскими каталогами, и `DirectoryExists`, чтобы проверить, существует ли каталог. Чтобы удалить каталог со всем содержимым, используйте `DeleteDirectory`:

```go
err := storage.MakeDirectory(r, "reports/2026")

exists, err := storage.DirectoryExists(r, "reports/2026")

err = storage.DeleteDirectory(r, "reports/2025")
```

<a name="custom-drivers"></a>
## Пользовательские драйверы

Чтобы использовать хранилище, для которого нет встроенного драйвера, например Google Cloud Storage, Azure Blob Storage или сервер SFTP, реализуйте интерфейс `storage.Driver`. Laravel проверяет пути, применяет лимиты чтения, отдаёт файлы на скачивание и управляет [дисками с резервным источником чтения](#read-through-disks). Поэтому в драйвере достаточно реализовать шесть основных методов:

```go
package gcs

import (
	"context"
	"io"
	"io/fs"
	"iter"

	"go.laravel.com/storage"
)

type Driver struct {
	Bucket string
}

func (d *Driver) Open(ctx context.Context, path string) (io.ReadCloser, storage.Metadata, error) {
	// Open the object for streaming, or return an error matching fs.ErrNotExist...
	return nil, storage.Metadata{}, &fs.PathError{Op: "open", Path: path, Err: fs.ErrNotExist}
}

func (d *Driver) Write(ctx context.Context, path string, r io.Reader) error {
	// Stream r to path, replacing any existing object...
	return nil
}

func (d *Driver) Stat(ctx context.Context, path string) (storage.Metadata, error) {
	// Return storage.Metadata{Size, ContentType, LastModified}, or fs.ErrNotExist...
	return storage.Metadata{}, &fs.PathError{Op: "stat", Path: path, Err: fs.ErrNotExist}
}

func (d *Driver) Delete(ctx context.Context, path string) error {
	// Delete path, returning nil when the file is already missing...
	return nil
}

func (d *Driver) List(
	ctx context.Context,
	directory string,
	kind storage.EntryKind,
	recursive bool,
) iter.Seq2[string, error] {
	// Yield paths relative to the disk root, or nothing when missing...
	return func(yield func(string, error) bool) {}
}

func (d *Driver) DeleteDirectory(ctx context.Context, path string) error {
	// Delete path and every file inside it, returning nil when missing...
	return nil
}
```

Если файла нет, возвращайте ошибку, соответствующую `fs.ErrNotExist`, из методов `Open` и `Stat`. Если не удалось удалить какие-то файлы, возвращайте ошибку типа `*storage.DeleteError` из метода `DeleteDirectory`. Если значение типа `io.ReadCloser`, которое возвращает `Open`, реализует также интерфейс `io.Seeker`, Laravel передаёт ему вызовы `Seek` напрямую. Иначе Laravel использует `Metadata.Size`, чтобы менять позицию чтения.

Дополнительные возможности описаны небольшими интерфейсами в пакете `storage`. Реализуйте только те, которые ваше хранилище поддерживает напрямую. Реализуйте `storage.Copier`, `storage.Renamer`, `storage.BatchDeleter`, `storage.RangeReader`, `storage.DirectoryMaker` или `storage.DirectoryChecker`, если сервис поддерживает соответствующие операции напрямую. Тогда Laravel сможет обойтись без запасного варианта с потоковой обработкой или последовательным выполнением операций. Для генерации публичных и подписанных URL реализуйте `storage.URLGenerator`, `storage.TemporaryURLGenerator` и `storage.TemporaryUploadURLGenerator`. Интерфейс `storage.Locator` позволяет задать канонический идентификатор каждого объекта, например `gs://bucket/path`. Он защищает файл от удаления при перемещении между двумя дисками, настроенными на один и тот же bucket:

```go
func (d *Driver) URL(ctx context.Context, path string) (string, error) {
	return "https://storage.googleapis.com/" + d.Bucket + "/" + path, nil
}

func (d *Driver) TemporaryURL(
	ctx context.Context,
	path string,
	lifetime time.Duration,
	options storage.TemporaryURLOptions,
) (string, error) {
	// Sign a download URL that expires after lifetime...
	return "", nil
}

func (d *Driver) TemporaryUploadURL(
	ctx context.Context,
	path string,
	lifetime time.Duration,
	contentType string,
) (storage.SignedRequest, error) {
	// Return storage.SignedRequest{URL, Method, Header} for a direct upload...
	return storage.SignedRequest{}, nil
}

func (d *Driver) Location(path string) string {
	return "gs://" + d.Bucket + "/" + path
}
```

Зарегистрируйте драйвер по имени в опции `Register` в файле `bootstrap/app.go`:

```go
// bootstrap/app.go
return laravel.Options{
	Configure: configure,
	// ...

	Register: func(app *laravel.Registrar) error {
		app.StorageDriver("gcs", func(settings any) (storage.Driver, error) {
			cfg, ok := settings.(gcs.Settings)
			if !ok {
				return nil, fmt.Errorf("expected gcs.Settings, got %T", settings)
			}

			return &gcs.Driver{Bucket: cfg.Bucket}, nil
		})

		return nil
	},
}
```

В [пакете](packages.md#what-a-package-can-add) зарегистрируйте драйвер в методе `Register` с помощью `app.StorageDriver`. Затем в функции `configure` объявите диск через `config.CustomDisk` и укажите имя драйвера. Если один драйвер используют несколько дисков, задайте `Settings` для каждого диска отдельно:

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Filesystems.Disks["gcs"] = config.CustomDisk{
		Driver:   "gcs",
		Settings: gcs.Settings{Bucket: env.String("GCS_BUCKET")},
	}
}
```

Чтобы сделать этот диск диском по умолчанию, укажите его в `.env`. Можно также обратиться к нему по имени с помощью `storage.Use("gcs")`:

```ini
FILESYSTEM_DISK=gcs
```

После регистрации драйвера можно также создавать безымянные диски по запросу с помощью `storage.Build(ctx, config.CustomDisk{Driver: "gcs", Settings: ...})`.

<a name="testing"></a>
## Тестирование

При создании тестового клиента передайте в `laraveltest.FakeDisk` имена дисков, для которых нужно включить fake. На время теста Laravel заменит каждый такой диск, включая `s3`, отдельным пустым временным каталогом. Вызов `laraveltest.FakeDisk()` без имён включает fake для диска по умолчанию. Затем `client.Disk` вернёт диск с assertion для проверки его файлов:

```go
package feature_test

import (
	"fmt"
	"os"
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/webtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanUploadAnAvatar(t *testing.T) {
	client := tests.New(t, laraveltest.FakeDisk("public"))
	user := client.Create(factories.User)

	avatar, err := os.ReadFile("testdata/avatar.png")
	if err != nil {
		t.Fatal(err)
	}

	client.ActingAs(&user).Upload("/avatar", nil, webtest.File{
		Field:   "avatar",
		Name:    "avatar.png",
		Content: avatar,
	})

	client.Disk("public").AssertExists(fmt.Sprintf("avatars/%d.png", user.ID))
}
```

Для диска с включённым fake также доступны `AssertMissing` и `AssertContents`. Они позволяют проверить, что файла нет или что его содержимое точно совпадает с ожидаемым. Такой диск сохраняет путь монтирования, поэтому его URL продолжают работать, а диски S3 и диски с пользовательским драйвером при включённом fake отдают файлы по пути `/<name>`. У каждого теста свой каталог для fake, поэтому параллельно выполняющиеся тесты никогда не работают с одними и теми же файлами. Подробнее об отправке файлов в тестах читайте в разделе [о загрузке файлов](testing.md#uploading-files) руководства по тестированию.
