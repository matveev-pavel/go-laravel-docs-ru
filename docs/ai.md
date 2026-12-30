# AI SDK

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Laravel Cloud](#laravel-cloud)
    - [Anthropic](#anthropic)
    - [OpenAI](#openai)
    - [Gemini](#gemini)
    - [ElevenLabs](#elevenlabs)
    - [xAI](#xai)
    - [TypeSafe](#typesafe)
    - [Ollama](#ollama)
    - [Модели по умолчанию](#default-models)
    - [Провайдеры и переключение при сбое](#providers-and-failover)
    - [Провайдеры, задаваемые во время выполнения, и ключи пользователей](#runtime-providers-and-user-keys)
    - [Собственные провайдеры](#custom-providers)
- [Промпты](#prompts)
    - [Опции промпта](#prompt-options)
    - [Вложения](#attachments)
- [Агенты](#agents)
    - [Определение агентов](#defining-agents)
    - [Вызов агентов](#invoking-agents)
        - [Чтение ответа](#inspecting-the-response)
        - [Расход token и шаги](#token-usage-and-steps)
        - [Возврат ответа из обработчика](#returning-responses-from-handlers)
    - [Сохранение промптов в cache](#prompt-caching)
- [Потоковая передача](#streaming)
    - [Потоки HTTP](#http-streams)
    - [Чтение потоков в Go](#consuming-streams-in-go)
    - [Передача потоков через broadcasting](#broadcasting-streams)
- [Хранение диалогов](#storing-conversations)
    - [Управление диалогами](#managing-conversations)
    - [Вложения в сохранённых диалогах](#attachments-in-stored-conversations)
    - [Ограничение числа загружаемых сообщений](#limiting-loaded-messages)
    - [Удаление старых диалогов](#pruning-old-conversations)
    - [Добавление метаданных](#attaching-metadata)
    - [Таблицы базы данных](#database-tables)
- [Структурированный вывод](#structured-output)
    - [Разовые запросы со структурированным выводом](#ad-hoc-structured-output)
    - [Перечисления и описания полей](#enums-and-field-descriptions)
    - [Валидация вывода модели](#validating-model-output)
- [Инструменты](#tools)
    - [Определение инструментов](#defining-tools)
        - [Доступ к сервисам и базе данных](#accessing-services-and-the-database)
        - [Контекст инструмента](#tool-context)
    - [Параллельное выполнение и обработка ошибок](#concurrency-and-errors)
    - [Субагенты](#sub-agents)
    - [Динамические инструменты и инструменты провайдера](#dynamic-and-provider-tools)
        - [Динамические инструменты](#dynamic-tools)
        - [Инструменты провайдера](#provider-tools)
    - [Выбор инструмента и исправление вызовов](#tool-choice-and-repair)
- [Управление циклом шагов](#controlling-the-step-loop)
    - [Подготовка шагов и условия остановки](#preparing-steps-and-stop-conditions)
    - [Сокращение истории сообщений](#pruning-messages)
    - [Middleware шага](#step-middleware)
- [Подтверждение вызовов инструментов](#tool-approvals)
    - [Обязательное подтверждение](#requiring-approval)
    - [Просмотр запросов на подтверждение и возобновление работы](#inspecting-and-resuming-approvals)
    - [Полный сценарий подтверждения](#complete-approval-flow)
    - [Подтверждение вызовов в workflow](#combining-approvals-with-workflows)
- [Изображения](#images)
    - [Генерация и редактирование изображений](#generating-and-editing-images)
    - [Хранение изображений](#storing-images)
- [Аудио](#audio)
    - [Синтез речи](#generating-speech)
    - [Хранение аудио](#storing-audio)
- [Расшифровка аудио](#transcriptions)
    - [Как расшифровать запись](#transcribing-audio)
    - [Разделение речи по говорящим](#speaker-diarization)
- [Embedding](#embeddings)
    - [Генерация embedding](#generating-embeddings)
    - [Мультимодальные embedding](#multimodal-embeddings)
    - [Поиск по embedding](#querying-embeddings)
    - [Инструмент поиска по сходству](#similarity-search-tool)
    - [Сохранение embedding в cache](#caching-embeddings)
    - [Обработка batch и потоковая передача](#batching-and-streaming)
- [Классификация](#classification)
    - [Решения «да» или «нет»](#yes-no-decisions)
    - [Выбор варианта](#choosing-an-option)
    - [Оценка по шкале](#rating-on-a-scale)
    - [Несколько вопросов в одном запросе](#asking-multiple-questions)
    - [Типизированные структуры для классификации](#typed-classification-structs)
    - [Мультимодальные и структурированные входные данные](#multimodal-and-structured-inputs)
    - [Провайдеры классификации и переключение при сбое](#classification-providers-and-failover)
- [События и трассировка](#events-and-tracing)
- [Тестирование](#testing)
    - [Тестирование агентов](#testing-agents)
        - [Сценарии с многошаговыми вызовами инструментов](#scripting-multi-step-tool-runs)
        - [Fake для отдельных агентов и провайдеров](#faking-specific-agents-and-providers)
    - [Тестирование изображений](#testing-images)
    - [Тестирование аудио](#testing-audio)
    - [Тестирование расшифровки аудио](#testing-transcriptions)
    - [Тестирование embedding](#testing-embeddings)
    - [Тестирование классификации](#testing-classification)

<a name="introduction"></a>
## Введение

Пакет `go.laravel.com/ai` предоставляет единый гибкий API для работы с ИИ-провайдерами, среди которых OpenAI, Anthropic, Google Gemini, ElevenLabs, xAI, TypeSafe, Ollama и Laravel Cloud. Через один интерфейс AI SDK можно создавать многошаговых агентов с инструментами и структурированным выводом, передавать ответы в браузер потоком, генерировать и редактировать изображения, синтезировать речь и расшифровывать аудио, получать векторные embedding и классифицировать материалы.

Для быстрого разового запроса передайте промпт в `ai.Prompt` и выполните запрос с `context.Context`: это может быть `*web.Request`, контекст job или команды:

```go
res, err := ai
    Prompt("Summarize this changelog in two bullets.").
    Run(ctx)

if err != nil {
	return err
}

// res.Text                -> the model's reply
// res.Usage.TotalTokens() -> total tokens used
```

Когда одного промпта уже недостаточно, создайте переиспользуемого агента с помощью `ai.Agent`. Подключите инструменты, потребуйте структурированный вывод через `.Output[T]()`, передавайте token потоком напрямую в браузер или сохраняйте в базе данных диалоги из нескольких реплик. Переиспользуемые агенты и инструменты обычно размещают в пакете `agents/` рядом с пакетами `handlers/` и `models/`.

<a name="configuration"></a>
## Конфигурация

При запуске приложения Laravel настраивает встроенных ИИ-провайдеров по переменным окружения. Задайте `AI_PROVIDER`, чтобы выбрать провайдера по умолчанию для текста (`laravel-cloud`, `anthropic`, `openai`, `gemini`, `xai`, `ollama` или имя, которое вы зарегистрировали в конфигурации). Можно отдельно выбрать провайдеров по умолчанию для embedding (`AI_EMBEDDINGS_PROVIDER`), классификации (`AI_CLASSIFICATION_PROVIDER`), генерации изображений (`AI_IMAGES_PROVIDER`), генерации аудио (`AI_AUDIO_PROVIDER`) и расшифровки аудио (`AI_TRANSCRIPTION_PROVIDER`):

```env
AI_PROVIDER=laravel-cloud
AI_EMBEDDINGS_PROVIDER=laravel-cloud
AI_CLASSIFICATION_PROVIDER=laravel-cloud
AI_IMAGES_PROVIDER=gemini
AI_AUDIO_PROVIDER=openai
AI_TRANSCRIPTION_PROVIDER=openai
```

Если `AI_PROVIDER` не задана, Laravel по умолчанию использует `laravel-cloud` для текста, embedding и классификации, `gemini` для изображений (`AI_IMAGES_PROVIDER`) и `openai` для аудио и его расшифровки. В Go настройки всех провайдеров доступны в секции `config.AI` структуры `config.Config`.

<a name="laravel-cloud"></a>
### Laravel Cloud

[Laravel Cloud Model Gateway](https://laravel.com/cloud/docs/model-gateway) позволяет приложению обращаться к моделям разных провайдеров через единый управляемый шлюз на [Laravel Cloud](https://laravel.com/cloud):

- **Один ключ API для всех провайдеров.** Работайте с моделями Anthropic, OpenAI, Google, Amazon и Cloudflare без отдельных учётных записей, ключей и платёжных циклов.
- **Общий баланс и лимиты расходов.** Расходуйте средства с общего баланса и задавайте месячный лимит для каждого ключа, чтобы держать под контролем расходы на ИИ и агентов.
- **Автоматическая настройка окружения.** Когда вы подключаете ресурс Model Gateway к окружению в Laravel Cloud, в нём автоматически появляется `LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY`, а расход можно отслеживать в дашборде Laravel Cloud.

Поскольку `laravel-cloud` используется по умолчанию для текста, embedding и классификации, для локальной разработки достаточно ключа шлюза. Создайте его в дашборде Laravel Cloud или через CLI Laravel Cloud и добавьте в `.env`:

```env
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=your-gateway-key
```

Идентификаторы моделей имеют формат `provider/model`, например `anthropic/claude-sonnet-5-5` или `openai/gpt-6.2-sol`. Laravel автоматически направляет запросы к моделям Claude в endpoint Anthropic Messages шлюза, а запросы к другим текстовым моделям отправляет через Open Responses без сохранения состояния.

По умолчанию запросы отправляются на `https://gateway.laravel.cloud` (`LARAVEL_CLOUD_MODEL_GATEWAY_URL`). Настроить модели по умолчанию и модели для разных уровней можно через `LARAVEL_CLOUD_MODEL`, `LARAVEL_CLOUD_CHEAPEST_MODEL`, `LARAVEL_CLOUD_SMARTEST_MODEL`, `LARAVEL_CLOUD_EMBEDDING_MODEL` (по умолчанию `amazon/nova-2-multimodal-embeddings`), `LARAVEL_CLOUD_EMBEDDING_DIMENSIONS` и `LARAVEL_CLOUD_CLASSIFICATION_MODEL` (по умолчанию `cloudflare/clef-2`).

> [!NOTE]
> Laravel Cloud Model Gateway не скачивает файлы по удалённым URL. Вместо `ai.FromURL` передавайте байты, локальные файлы, пути в хранилище или файлы, загруженные через форму.

<a name="anthropic"></a>
### Anthropic

Чтобы использовать Anthropic Messages API, задайте `ANTHROPIC_API_KEY` и установите для `AI_PROVIDER` значение `anthropic` в файле `.env`:

```env
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-5-5
```

Дополнительно можно задать `ANTHROPIC_URL` (по умолчанию `https://api.anthropic.com`), `ANTHROPIC_VERSION` (по умолчанию `2023-06-01`), `ANTHROPIC_CHEAPEST_MODEL` и `ANTHROPIC_SMARTEST_MODEL`.

<a name="openai"></a>
### OpenAI

Задайте `OPENAI_API_KEY`, чтобы обращаться к API OpenAI Responses, а также к API OpenAI для получения embedding, работы с изображениями и аудио и расшифровки аудио:

```env
AI_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-6.2-sol
```

Дополнительно можно задать `OPENAI_URL` (по умолчанию `https://api.openai.com/v1`), `OPENAI_ORGANIZATION`, `OPENAI_PROJECT`, `OPENAI_CHEAPEST_MODEL`, `OPENAI_SMARTEST_MODEL`, `OPENAI_EMBEDDING_MODEL` (по умолчанию `text-embedding-3-small`), `OPENAI_EMBEDDING_DIMENSIONS`, `OPENAI_IMAGE_MODEL`, `OPENAI_AUDIO_MODEL` и `OPENAI_TRANSCRIPTION_MODEL`.

<a name="gemini"></a>
### Gemini

Задайте `GEMINI_API_KEY`, чтобы обращаться к API Google Gemini для работы с текстом, embedding, классификацией и изображениями, а также для синтеза речи и расшифровки аудио:

```env
AI_PROVIDER=gemini
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-4-hydrogen
```

Дополнительно можно задать `GEMINI_URL` (по умолчанию `https://generativelanguage.googleapis.com`), `GEMINI_CHEAPEST_MODEL`, `GEMINI_SMARTEST_MODEL`, `GEMINI_EMBEDDING_MODEL` (по умолчанию `gemini-embedding-2`), `GEMINI_EMBEDDING_DIMENSIONS`, `GEMINI_CLASSIFICATION_MODEL` (по умолчанию `gemini-decision-2`), `GEMINI_IMAGE_MODEL`, `GEMINI_AUDIO_MODEL` и `GEMINI_TRANSCRIPTION_MODEL`.

<a name="elevenlabs"></a>
### ElevenLabs

Чтобы настроить ElevenLabs для синтеза речи или расшифровки аудио, задайте `ELEVENLABS_API_KEY` и установите для `AI_AUDIO_PROVIDER` или `AI_TRANSCRIPTION_PROVIDER` значение `eleven`:

```env
AI_AUDIO_PROVIDER=eleven
AI_TRANSCRIPTION_PROVIDER=eleven
ELEVENLABS_API_KEY=your-api-key
```

Голоса ElevenLabs, которые Laravel использует по умолчанию, доступны только на платном тарифе. Если у вас бесплатный тариф, передайте в `.Voice(...)` ID голоса, доступного вашему аккаунту.

Модели по умолчанию можно изменить через `ELEVENLABS_AUDIO_MODEL` (по умолчанию `eleven_multilingual_v2`) и `ELEVENLABS_TRANSCRIPTION_MODEL` (по умолчанию `scribe_v2`). Чтобы использовать другой базовый URL, задайте `ELEVENLABS_URL`. ElevenLabs поддерживает только генерацию и расшифровку аудио.

<a name="xai"></a>
### xAI

Чтобы генерировать текст или изображения моделями Grok от xAI, задайте `XAI_API_KEY` и установите для `AI_PROVIDER` или `AI_IMAGES_PROVIDER` значение `xai`:

```env
AI_PROVIDER=xai
AI_IMAGES_PROVIDER=xai
XAI_API_KEY=xai-...
```

Дополнительно можно задать `XAI_URL` (по умолчанию `https://api.x.ai/v1`), `XAI_MODEL`, `XAI_CHEAPEST_MODEL`, `XAI_SMARTEST_MODEL` и `XAI_IMAGE_MODEL` (по умолчанию `grok-imagine-image-2.0`).

<a name="typesafe"></a>
### TypeSafe

Чтобы обращаться напрямую к моделям классификации Jev от TypeSafe, задайте `TYPESAFE_API_KEY` и установите для `AI_CLASSIFICATION_PROVIDER` значение `typesafe`:

```env
AI_CLASSIFICATION_PROVIDER=typesafe
TYPESAFE_API_KEY=your-api-key
TYPESAFE_CLASSIFICATION_MODEL=jev-1.14.0
```

Переменная `TYPESAFE_URL` позволяет задать другой базовый URL. TypeSafe поддерживает только классификацию, без генерации текста и embedding.

<a name="ollama"></a>
### Ollama

Установите `AI_PROVIDER=ollama` и укажите адрес локального сервера Ollama, чтобы запускать модели на своём компьютере без ключа API:

```env
AI_PROVIDER=ollama
OLLAMA_URL=http://localhost:11434/v1
OLLAMA_MODEL=llama3.2
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

Также можно настроить `OLLAMA_API_KEY`, `OLLAMA_CHEAPEST_MODEL` и `OLLAMA_SMARTEST_MODEL`.

<a name="default-models"></a>
### Модели по умолчанию

Чтобы не прописывать идентификаторы моделей в разных местах кода, передайте в `.Model(...)` один из трёх уровней, общих для всех провайдеров: `ai.Cheapest`, `ai.Balanced` или `ai.Smartest`. Без `.Model(...)` Laravel выбирает сбалансированную модель провайдера по умолчанию.

<div style="overflow-x: auto;
 white-space: nowrap;">

| Провайдер | Самая дешёвая | Сбалансированная | Самая мощная |
| --- | --- | --- | --- |
| Laravel Cloud | `anthropic/claude-haiku-5-5` | `anthropic/claude-sonnet-5-5` | `anthropic/claude-fable-5-2` |
| Anthropic | `claude-haiku-5-5` | `claude-sonnet-5-5` | `claude-fable-5-2` |
| OpenAI | `gpt-6-luna` | `gpt-6.2-sol` | `gpt-6.3-astra` |
| Gemini | `gemini-3.5-flash-lite` | `gemini-4-hydrogen` | `gemini-4-carbon` |
| xAI | `grok-4.20-non-reasoning` | `grok-4.7` | `grok-4.7` |
| Ollama | `llama3.2` | `llama3.2` | `llama3.2` |

</div>

Провайдеры, которые поддерживают [изображения](#images), [аудио](#audio) или [расшифровку аудио](#transcriptions), задают модели по умолчанию для этих операций:

<div style="overflow-x: auto;
 white-space: nowrap;">

| Провайдер | Изображения | Аудио | Расшифровка аудио |
| --- | --- | --- | --- |
| OpenAI | `gpt-image-2.6-flare` | `gpt-4o-mini-tts` | `gpt-transcribe` |
| Gemini | `gemini-nano-banana-3` | `gemini-3.8-flash-lite-tts` | `gemini-3.5-transcribe` |
| ElevenLabs | - | `eleven_multilingual_v2` | `scribe_v2` |
| xAI | `grok-imagine-image-2.0` | - | - |

</div>

Провайдеры, которые поддерживают [embedding](#embeddings), задают для них модель по умолчанию:

<div style="overflow-x: auto;
 white-space: nowrap;">

| Провайдер | Модель |
| --- | --- |
| Laravel Cloud | `amazon/nova-2-multimodal-embeddings` |
| OpenAI | `text-embedding-3-small` |
| Gemini | `gemini-embedding-2` |
| Ollama | `nomic-embed-text` |

</div>

Провайдеры, которые поддерживают [классификацию](#classification), задают для неё модель по умолчанию:

<div style="overflow-x: auto;
 white-space: nowrap;">

| Провайдер | Модель |
| --- | --- |
| Laravel Cloud | `cloudflare/clef-2` |
| TypeSafe | `jev-1.14.0` |
| Gemini | `gemini-decision-2` |

</div>

Если нужен конкретный идентификатор модели, а не уровень, передайте `ai.ModelID`:

```go
res, err := ai.Prompt("Draft a changelog entry.").
	Provider(ai.Provider("laravel-cloud")).
	Model(ai.ModelID("openai/gpt-6.2-sol")).
	Run(r)
```

<a name="providers-and-failover"></a>
### Провайдеры и переключение при сбое

Передайте `ai.Provider(name)`, чтобы сменить провайдера по умолчанию для одного промпта или агента. Если важна доступность, вызовите `.Failover(...)` со списком провайдеров в порядке попыток:

```go
res, err := ai.Prompt("Summarize the incident timeline.").
	Failover(
		ai.Provider("anthropic").WithModel(ai.Balanced),
		ai.Provider("openai").WithModel(ai.Balanced),
		ai.Provider("gemini").WithModel(ai.Balanced),
	).
	Run(r)
```

Laravel перебирает провайдеров по порядку, если попытка завершилась ошибкой из-за ограничения частоты (`*ai.RateLimitedError`), перегрузки (`*ai.OverloadedError`), исчерпания средств (`*ai.InsufficientCreditsError`), тайм-аута или серверной ошибки `5xx`. При ошибке клиента (`4xx` из-за ошибки валидации или неверных учётных данных) Laravel сразу возвращает ошибку, не обращаясь к запасным провайдерам.

> [!NOTE]
> Если во время многошагового вызова агента уже выполнился хотя бы один локальный инструмент или клиент получил часть потока, Laravel больше не переключается на другого провайдера. Так побочные эффекты и уже отправленные данные остаются согласованными.

<a name="runtime-providers-and-user-keys"></a>
### Провайдеры, задаваемые во время выполнения, и ключи пользователей

Если в приложении tenant могут предоставлять собственные ключи API (BYOK) или запросы направляются на отдельные endpoint для каждого пользователя, задавайте параметры подключения к провайдеру во время выполнения, без переменных окружения:

```go
res, err := ai.Prompt("Analyze these quarterly numbers.").
	Provider(ai.OpenAI(tenant.OpenAIKey).WithModel(ai.Smartest)).
	Run(r)
```

Для каждого встроенного провайдера Laravel предоставляет функцию-конструктор, которую можно вызвать во время выполнения:

```go
ai.Anthropic(apiKey)
ai.OpenAI(apiKey)
ai.Gemini(apiKey)
ai.LaravelCloud(apiKey)
ai.XAI(apiKey)
ai.ElevenLabs(apiKey)
ai.TypeSafe(apiKey)
ai.Ollama("http://gpu.internal:11434/v1")
ai.OpenAICompatible("https://api.groq.com/openai/v1", groqKey)
```

Параметры каждого провайдера можно задать методами `.WithModel(model)`, `.BaseURL(url)`, `.Header(key, value)` и `.Option(key, value)`. Провайдеров, настроенных таким образом, можно комбинировать в `ai.Failover(...)`.

<a name="custom-providers"></a>
### Собственные провайдеры

Чтобы подключить проприетарный шлюз или поставщика моделей, для которого нет встроенной поддержки, реализуйте `ai.TextProvider` и зарегистрируйте его в `laravel.Options.AIProviders` или через `Registrar.AIProvider` из пакета:

```go
// bootstrap/app.go
laravel.Options{
	AIProviders: map[string]ai.TextProvider{
		"bedrock": bedrock.New(cfg),
	},
}
```

После регистрации выберите провайдера через `AI_PROVIDER=bedrock` или `ai.Provider("bedrock")`. Если провайдеру нужны настройки, которые определяются для каждого запроса, зарегистрируйте фабрику в `Options.AIDrivers` или `Registrar.AIDriver` и выберите её через `ai.Driver("bedrock", map[string]any{"region": tenant.Region})`.

Чтобы передать провайдера прямо в разовый вызов, оберните `ai.TextProvider` в `ai.Custom(provider)`. Для `ai.EmbeddingProvider`, `ai.ClassificationProvider`, `ai.ImageProvider`, `ai.AudioProvider` и `ai.TranscriptionProvider` используйте `ai.CustomService(name, provider)`.

<a name="prompts"></a>
## Промпты

Для разовых задач, которым не нужно переиспользуемое определение агента, соберите запрос через `ai.Prompt` и завершите цепочку вызовом `.Run(ctx)` или `.Stream(ctx)`:

```go
res, err := ai.Prompt("Rewrite this paragraph in plain English: " + draft).
	Instructions("Preserve technical accuracy while cutting jargon.").
	Run(r)
```

Каждый метод настройки `ai.Pending[T]` возвращает новую неизменяемую копию. Один настроенный базовый промпт можно использовать в нескольких вызовах, не меняя его.

<a name="prompt-options"></a>
### Опции промпта

Настраивайте параметры выборки, лимиты, интенсивность рассуждений, HTTP-заголовки, тайм-ауты и параметры конкретного провайдера прямо в промпте или агенте:

```go
res, err := ai.Prompt("Design a partitioning strategy for this schema.").
	Instructions("Explain tradeoffs concisely.").
	Model(ai.Smartest).
	Reasoning(ai.ReasoningHigh).
	MaxOutputTokens(2048).
	StopSequences("---").
	Seed(42).
	Timeout(45 * time.Second).
	Header("X-Request-Source", "architecture-review").
	Run(r)
```

Если провайдер и модель поддерживают настройку выборки, можно задать `.Temperature(0.2)` и `.TopP(0.9)`. Модели, которые не допускают таких настроек, например Claude 5.x, GPT-6.x и модели в режимах рассуждения, автоматически игнорируют эти поля. Благодаря этому агенты и цепочки запасных провайдеров работают с разными моделями. В Gemini token рассуждений входят в `MaxOutputTokens`, поэтому выделяйте достаточно token и на рассуждения, и на итоговый ответ.

Чтобы передать историю из нескольких реплик напрямую, без хранилища диалогов в базе данных, вызовите `.Messages(...)` с `ai.SystemMessage`, `ai.UserMessage` и `ai.AssistantMessage`:

```go
res, err := ai.Prompt("What else should I pack?").
	Messages(
		ai.UserMessage("I am flying to Tokyo in November."),
		ai.AssistantMessage("Pack layers and a compact umbrella."),
	).
	Run(r)
```

<a name="attachments"></a>
### Вложения

Чтобы отправить вместе с промптом изображения, PDF, аудиозаписи или другие документы, передайте вложение в `.Attach(...)`.

Используйте `ai.FromBytes`, если содержимое файла уже в памяти, или `ai.FromURL`, если нужно сослаться на удалённое изображение или документ по URL:

```go
res, err := ai.Prompt("Extract the invoice total from this PDF.").
	Attach(ai.FromBytes(pdfBytes, "application/pdf")).
	Run(ctx)

description, err := ai.Prompt("Describe what is shown in this screenshot.").
	Attach(ai.FromURL("https://example.com/screen.png", "image/png")).
	Run(ctx)
```

Чтобы приложить файл с [диска хранилища](filesystem.md) по умолчанию, с именованного диска или по локальному пути относительно корня приложения, используйте `ai.FromStorage`, `ai.FromDisk` или `ai.FromPath`. Каждая функция определяет MIME-тип и имя файла по пути и читает файл только при выполнении запроса:

```go
res, err := ai.Prompt("Summarize the line items on this invoice.").
	Attach(ai.FromStorage("invoices/2026-04.pdf")).
	Run(ctx)

report := ai.FromDisk("s3", "reports/q1.pdf")
terms := ai.FromPath("resources/terms.pdf")
```

Чтобы приложить `*web.Upload` из запроса с формой multipart, оберните его в `ai.FromUpload`:

```go
res, err := ai.Prompt("List every line item and the total.").
	Attach(ai.FromUpload(in.Receipt)).
	Run(r)
```

Чтобы указать отображаемое имя файла или переопределить MIME-тип любого вложения, добавьте в цепочку `.Name(...)` и `.ContentType(...)`:

```go
invoice := ai.FromStorage("exports/42.bin").
	Name("invoice-42.pdf").
	ContentType("application/pdf")
```

<a name="agents"></a>
## Агенты

Разовый промпт удобен для быстрой генерации, но для большинства функций на базе ИИ одного вызова недостаточно. Чтобы использовать одни и те же инструкции, инструменты, настройки модели, middleware или структурированный вывод в обработчиках, job, командах и workflow, создайте переиспользуемого агента через `ai.Agent`. Агент выполняет роль ассистента с конкретной специализацией, например консультанта службы поддержки, специалиста по оплате или ассистента по документации. Настройте его один раз и вызывайте там, где он нужен приложению.

<a name="defining-agents"></a>
### Определение агентов

Агентов принято размещать в пакете `agents/` рядом с пакетами `handlers/` и `models/`. Храните инструменты рядом с агентом, который их использует, или в общем пакете `tools/`.

Создайте именованного агента через `ai.Agent(name)`. Значение `ai.Definition[T]` неизменяемо, поэтому агентов можно объявлять на уровне пакета или возвращать из обычных функций Go, которые принимают данные предметной области:

```go
// agents/support.go
package agents

import "go.laravel.com/ai"

var SupportCoach = ai.Agent("support-coach").
	Instructions("Help support engineers draft accurate, empathetic customer replies.").
	Model(ai.Balanced).
	MaxSteps(6)

func SupportCoachFor(plan string) ai.Definition[string] {
	return SupportCoach.Instructions(
		"Help support engineers reply to a customer on the " + plan + " plan.",
	)
}
```

<a name="invoking-agents"></a>
### Вызов агентов

Вызовите `.Prompt(text)` у определения агента, чтобы создать `ai.Pending[T]` для текущего обращения к нему. При необходимости измените опции запроса или добавьте [вложения](#attachments), затем вызовите `.Run(ctx)`:

```go
res, err := agents.SupportCoach.
	Prompt("Draft a reply explaining our refund window.").
	Run(r)

res, err = agents.SupportCoach.
	Prompt("Review the line items on this invoice.").
	Attach(ai.FromStorage("invoices/2026-04.pdf")).
	Run(r)
```

<a name="inspecting-the-response"></a>
#### Чтение ответа

`Run(ctx)` возвращает типизированный `*ai.Response[T]`. У текстового агента и `res.Output`, и `res.Text` содержат итоговый текст ответа. У агента со структурированным выводом `res.Output` содержит структуру Go, прошедшую валидацию, а `res.Text` — исходный текст JSON.

```go
res.Output           // T (string or your structured output struct)
res.Text             // Final assistant text
res.Reasoning        // Model reasoning summary, if any
res.Citations        // Web citations returned by hosted search tools
res.ToolCalls        // All tool calls requested across the run
res.ToolResults      // All tool results returned across the run
res.Messages         // Full message transcript for the turn
res.FinishReason     // ai.FinishStop, ai.FinishToolCalls, ai.FinishLength, ...
res.StoppedBy        // ai.StoppedNatural, ai.StoppedCondition, ai.StoppedAwaitingApproval, ...
res.Provider         // Provider that served the final step
res.Model            // Concrete model ID that answered
res.ConversationID   // Persisted conversation ID when Remember / ForUser is used
```

<a name="token-usage-and-steps"></a>
#### Расход token и шаги

В `res.Usage` собраны сведения о расходе token по всем шагам. В `InputTokens` хранится число входных token, отправленных модели, включая token, прочитанные из cache и записанные в него. В `OutputTokens` — число сгенерированных token, включая token рассуждений. `TotalTokens()` возвращает сумму этих двух значений:

```go
slog.InfoContext(r, "Agent run completed",
	"provider", res.Provider,
	"model", res.Model,
	"input_tokens", res.Usage.InputTokens,
	"output_tokens", res.Usage.OutputTokens,
	"total_tokens", res.Usage.TotalTokens(),
	"steps", len(res.Steps),
	"stopped_by", res.StoppedBy,
)
```

Если провайдер сообщает о [сохранении промптов в cache](#prompt-caching) или расходе на рассуждения, соответствующие значения доступны в `CacheReadTokens`, `CacheWriteTokens` и `ReasoningTokens`. Вызовите `UncachedInputTokens()`, чтобы узнать число входных token, которые не читались из cache и не записывались в него:

```go
cached := res.Usage.CacheReadTokens
uncached := res.Usage.UncachedInputTokens()
```

Некоторые провайдеры также сообщают сведения, которые влияют на стоимость запроса помимо расхода token. Например, Anthropic передаёт `speed` и число запросов веб-поиска. В `RawUsage` каждого шага хранится объект `usage` провайдера в виде исходного JSON. Из него можно декодировать любое поле, которое передал провайдер:

```go
for _, step := range res.Steps {
	if step.RawUsage == nil {
		continue
	}

	var usage struct {
		Speed         string `json:"speed"`
		ServerToolUse struct {
			WebSearchRequests int `json:"web_search_requests"`
		} `json:"server_tool_use"`
	}
	if err := json.Unmarshal(step.RawUsage, &usage); err != nil {
		return web.Fail(err)
	}

	slog.InfoContext(r, "Step finished",
		"step", step.Number,
		"speed", usage.Speed,
		"searches", usage.ServerToolUse.WebSearchRequests,
	)
}
```

Если провайдер не передаёт сведения о расходе, `RawUsage` равно `nil`. Набор ключей в объекте зависит от провайдера.

В `res.Steps` по порядку записаны все завершённые шаги модели. В `res.StoppedBy` указана причина завершения цикла, например `ai.StoppedNatural`, `ai.StoppedMaxSteps` или `ai.StoppedAwaitingApproval`.

<a name="returning-responses-from-handlers"></a>
#### Возврат ответа из обработчика

Чтобы вернуть `res.Output` или `res.Text` из обработчика, оформите их в нужном формате, например через `web.JSON`, `web.Text` или страницу Inertia. Если нужен готовый ответ JSON, вызовите `res.Response()`. Метод превращает любой `*ai.Response[T]` в `*web.Response`.

Если выполнение запроса к агенту приостановилось в ожидании подтверждения вызова инструмента от пользователя, `res.Response()` автоматически возвращает payload `awaiting_approval` с `pending_approvals` и `approval_token`:

```go
type AskInput struct {
	Question string `json:"question"`
}

func (f *AskInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Question, rule.Required),
	)
}

func Ask(r *web.Request) *web.Response {
	in, err := r.Validate[AskInput]()
	if err != nil {
		return web.Fail(err)
	}

	res, err := agents.SupportCoach.Prompt(in.Question).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

Вызов `Run(r)` дожидается окончания генерации и только затем отправляет один HTTP-ответ. Чтобы отправлять token в браузер по мере генерации, вызовите `.Stream(r)`, как показано в разделе [Потоки HTTP](#http-streams).

<a name="prompt-caching"></a>
### Сохранение промптов в cache

Если агент при каждом вызове отправляет длинные инструкции или много определений инструментов, включите сохранение промптов в cache в определении агента или для отдельного вызова. Так вы отметите эти блоки для сохранения в cache на стороне провайдера:

```go
var DocsAgent = ai.Agent("docs").
	Model(ai.ModelID("anthropic/claude-sonnet-5-5")).
	Instructions(referenceMarkdown).
	Tools(SearchDocs).
	CacheInstructions(true).
	CacheToolDefinitions(true)
```

Для Anthropic, в том числе для моделей Claude через Laravel Cloud, SDK превращает эти флаги во временные границы блоков `cache_control`. Если провайдер сообщил, сколько token он записал и прочитал, `res.Usage` показывает эти числа в `CacheWriteTokens` и `CacheReadTokens`.

<a name="streaming"></a>
## Потоковая передача

Длинные ответы воспринимаются быстрее, если пользователь видит token по мере генерации. Вызовите `.Stream(ctx)` вместо `.Run(ctx)`, чтобы получить `*ai.Stream[T]` с отложенным запуском. Сетевой запрос начнётся, когда вы приступите к чтению событий или вернёте поток из обработчика.

<a name="http-streams"></a>
### Потоки HTTP

Верните `stream.Response()` из обработчика, чтобы передавать в браузер события SSE:

```go
type ChatInput struct {
	Message string `json:"message"`
}

func (f *ChatInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func Chat(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		Response()
}
```

По умолчанию Laravel отправляет именованные события SSE (`stream_start`, `text_delta`, `tool_call`, `tool_progress`, `tool_result`, `step_finish`, `stream_end`) с payload в формате JSON:

```text
event: stream_start
data: {"type":"stream_start","invocation_id":"...","agent":"support-coach"}

event: text_delta
data: {"type":"text_delta","delta":"Hello"}

event: text_delta
data: {"type":"text_delta","delta":", world!"}

event: stream_end
data: {"type":"stream_end","provider":"anthropic","model":"claude-sonnet-5-5"}
```

Чтобы подключить существующую библиотеку для чата на фронтенде без собственного парсера SSE, смените формат передачи. Вызов `.Vercel()` включает [потоковый протокол Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol), совместимый с `useChat` и `useCompletion`. Вызов `.AGUI()` включает [протокол Agent User Interaction (AG-UI)](https://docs.ag-ui.com), совместимый с клиентами AG-UI, такими как CopilotKit:

```go
// Vercel AI SDK stream protocol (sets x-vercel-ai-ui-message-stream: v1)
func ChatVercel(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		Vercel()
}

// Agent User Interaction (AG-UI) protocol
func ChatAGUI(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		AGUI()
}
```

Некоторые клиенты AG-UI, например [TanStack AI](https://tanstack.com/ai), задают собственные `threadId` и `runId`, отправляют их с каждым запросом и ожидают получить их в ответе. По умолчанию Laravel возвращает ID [диалога](#storing-conversations) как `threadId` и генерирует новый `runId` для каждого промпта. Чтобы вернуть ID клиента, передайте их в `ThreadID` и `RunID` перед вызовом `AGUI`:

```go
type AGUIInput struct {
	Message  string `json:"message"`
	ThreadID string `json:"threadId"`
	RunID    string `json:"runId"`
}

func (f *AGUIInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func ChatAGUI(r *web.Request) *web.Response {
	in, err := r.Validate[AGUIInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		ThreadID(in.ThreadID).
		RunID(in.RunID).
		AGUI()
}
```

Если браузер отключается до окончания потока, Laravel сразу отменяет запрос к провайдеру, чтобы вы не платили за неиспользованные token. Добавьте `.OnFinish(...)`, чтобы выполнить побочные действия, например начислить плату после завершения потока. Используйте `.OnError(...)`, чтобы записать ошибку, если поток прервётся, например из-за перегрузки провайдера. С помощью `.OnAbort(...)` можно обнаружить раннее отключение. `OnAbort` получает неотменённую копию контекста приложения, поэтому запись в log и базу данных по-прежнему работает:

```go
return agents.SupportCoach.Prompt(in.Message).
	Stream(r).
	OnFinish(func(ctx context.Context, res *ai.Response[string]) error {
		return recordUsage(ctx, res.Usage)
	}).
	OnError(func(ctx context.Context, err error) {
		recordFailure(ctx, err)
	}).
	OnAbort(func(ctx context.Context) {
		slog.InfoContext(ctx, "client disconnected mid-stream")
	}).
	Response()
```

<a name="consuming-streams-in-go"></a>
### Чтение потоков в Go

В командах, job и сервисах перебирайте события из `stream.Events()` или только фрагменты нового текста из `stream.Text()`. Досрочный выход из цикла отменяет запрос к провайдеру и прекращает дальнейшее выполнение инструментов:

```go
stream := agents.SupportCoach.Prompt("Explain Go context cancellation.").Stream(ctx)

for delta, err := range stream.Text() {
	if err != nil {
		return err
	}
	fmt.Print(delta)
}
```

Чтобы получать вызовы инструментов, сообщения о прогрессе и итоговый типизированный `*ai.Response[T]`, перебирайте `stream.Events()`:

```go
for ev, err := range stream.Events() {
	if err != nil {
		return err
	}
	switch ev.Kind {
	case ai.StreamEventTextDelta:
		fmt.Print(ev.Delta)
	case ai.StreamEventToolProgress:
		fmt.Printf("\n[progress %s] %s\n", ev.ToolName, ev.Data)
	case ai.StreamEventFinish:
		fmt.Printf("\nTokens used: %d\n", ev.Response.Usage.TotalTokens())
	}
}
```

Поток возвращает следующие значения `ai.StreamEventKind`:

- **Жизненный цикл**: `StreamEventStart`, `StreamEventStepStart`, `StreamEventStepFinish`, `StreamEventFinish`
- **Текст**: `StreamEventTextStart`, `StreamEventTextDelta`, `StreamEventTextEnd`
- **Рассуждения**: `StreamEventReasoningStart`, `StreamEventReasoningDelta`, `StreamEventReasoningEnd`
- **Инструменты**: `StreamEventToolInputDelta`, `StreamEventToolInputError`, `StreamEventToolCall`, `StreamEventToolProgress`, `StreamEventToolResult`, `StreamEventApprovalRequest`
- **Метаданные провайдера**: `StreamEventCitation`

Если вам нужен только итоговый ответ после полного чтения потока, вызовите `res, err := stream.Finish()`.

<a name="broadcasting-streams"></a>
### Передача потоков через broadcasting

Если агент работает в фоновом job и отправляет обновления подключённым браузерам в реальном времени через WebSocket, вызовите `stream.Broadcast(ctx, channels...)`. Laravel отправляет через broadcasting каждое событие под именем `ai.<event_name>`, например `ai.text_delta`, `ai.tool_call` или `ai.stream_end`, и возвращает итоговый `*ai.Response[T]`:

```go
ch := broadcast.Private("chats." + chatID)

res, err := agents.SupportCoach.Prompt(message).
	Stream(ctx).
	Broadcast(ctx, ch)
```

Подробнее о каналах и WebSocket читайте в руководстве [Broadcasting](broadcasting.md).

<a name="storing-conversations"></a>
## Хранение диалогов

По умолчанию вызовы агентов не сохраняют состояние и ничего не пишут в базу данных. Чтобы сохранять историю диалога между HTTP-запросами, зарегистрируйте миграцию Laravel `ai.CreateTables`. Она создаёт таблицы `agent_conversations` и `agent_conversation_messages`:

```go
// database/migrations/migrations.go
var All = []db.Migration{
	{Name: "2026_01_01_000000_create_ai_tables", Run: ai.CreateTables},
}
```

Затем укажите владельца в первом запросе к агенту через `.ForUser(...)` и передавайте полученный `ConversationID` в `.Continue(conversationID, owner)` в каждом следующем запросе:

```go
// Start a new conversation owned by the signed-in user...
first, err := agents.SupportCoach.Prompt("My invoice #1042 looks wrong.").
	ForUser(ai.OwnerFromContext(r)).
	ConversationTitle("Invoice #1042").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// Continue the same conversation on a later request...
second, err := agents.SupportCoach.Prompt("Can you refund the duplicate charge?").
	Continue(first.ConversationID, ai.OwnerFromContext(r)).
	Run(r)
```

Если у чата один endpoint и клиент может не передавать `conversation_id` с первым сообщением, но передаёт его в следующих запросах, используйте `.Conversation(id, owner)`. Тогда не придётся выбирать между `ForUser` и `Continue`:

```go
res, err := agents.SupportCoach.Prompt(in.Message).
	Conversation(in.ConversationID, ai.OwnerFromContext(r)).
	Run(r)
```

Если передать `ai.Owner` через `ai.OwnerFromContext(r)`, `ai.OwnerFor(user.ID)` или `ai.OwnerForUser(user)`, Laravel проверяет владельца при каждом чтении, продолжении и удалении диалога. Если пользователь передаст чужой `ConversationID`, Laravel вернёт `*ai.ConversationNotFoundError`, а `web.Fail` сформирует ответ `404 Not Found`, не раскрывая, существует ли диалог.

Laravel сохраняет каждое сообщение сразу после его шага и не ждёт завершения всего запроса к агенту. Если многошаговый вызов завершится ошибкой или клиент отключится, промпт пользователя и все завершённые вызовы инструментов останутся в базе данных.

<a name="managing-conversations"></a>
### Управление диалогами

Используйте `ai.Conversations()` в обработчиках или job, чтобы получать список сохранённых диалогов, читать или удалять их. Например, так можно вывести список диалогов пользователя на боковой панели или загрузить историю открытого чата:

```go
owner := ai.OwnerFromContext(r)

// List the user's 20 most recently updated conversations...
convs, err := ai.Conversations().ListFor(r, owner, 20)

// Load one conversation and its messages...
conv, err := ai.Conversations().Find(r, convID, owner)
msgs, err := ai.Conversations().Messages(r, convID, owner)

// Or load only the 50 most recent messages...
recent, err := ai.Conversations().RecentMessages(r, convID, 50, owner)

// Delete a conversation and all of its messages...
err = ai.Conversations().Delete(r, convID, owner)
```

Аргумент `owner` у `Find`, `Messages`, `RecentMessages` и `Delete` необязателен. Если передать `ai.Owner`, Laravel проверит владельца и вернёт `*ai.ConversationNotFoundError` (`404 Not Found`), если диалог принадлежит другому пользователю. Без этого аргумента инструменты администрирования или фоновые job могут найти или удалить диалог по одному лишь ID.

<a name="attachments-in-stored-conversations"></a>
### Вложения в сохранённых диалогах

Если к сообщению [прикреплены файлы](#attachments) с диска хранилища или по локальному пути, Laravel сохраняет ссылку на каждый файл и при следующих обращениях к агенту читает его заново. Храните файлы, пока диалог может продолжиться. Если файл удалён, Laravel сообщает модели, что вложение больше недоступно, и продолжает диалог. Загруженные файлы Laravel сохраняет в базе данных вместе с сообщением. Если файл большой, сначала [сохраните его в хранилище](filesystem.md), а затем прикрепите через `ai.FromStorage`.

<a name="limiting-loaded-messages"></a>
### Ограничение числа загружаемых сообщений

При продолжении диалога Laravel по умолчанию загружает 100 последних сообщений (`ai.DefaultMaxConversationMessages`). Если на границе выборки результат работы инструмента остался без соответствующего вызова, Laravel удаляет его из начала списка. Чтобы изменить размер выборки, вызовите `.MaxConversationMessages(...)` в определении агента или для отдельного вызова:

```go
var SupportCoach = ai.Agent("support-coach").
	MaxConversationMessages(50)

// Or override it for a single turn...
res, err := SupportCoach.Prompt("What did we decide?").
	Continue(conversationID, ai.OwnerFromContext(r)).
	MaxConversationMessages(25).
	Run(r)
```

<a name="pruning-old-conversations"></a>
### Удаление старых диалогов

Вызывайте `ai.PruneConversations(ctx, olderThan)` из задачи по расписанию, чтобы удалять неактивные диалоги вместе с их сообщениями:

```go
// Delete conversations untouched for more than 30 days...
deleted, err := ai.PruneConversations(ctx, 30*24*time.Hour)
```

<a name="attaching-metadata"></a>
### Добавление метаданных

Вызовите `.Meta(key, value)`, чтобы сохранить произвольные метаданные JSON, например ID tenant или источник запроса, вместе с записями сообщений, которые Laravel сохраняет за это обращение к агенту:

```go
res, err := agents.SupportCoach.Prompt(question).
	ForUser(ai.OwnerFromContext(r)).
	Meta("tenant_id", tenant.ID).
	Run(r)
```

<a name="database-tables"></a>
### Таблицы базы данных

Миграция `ai.CreateTables` создаёт две таблицы. К ним можно обращаться напрямую, например чтобы вывести диалоги пользователя в боковой панели, посмотреть расход token или найти вызовы, которые ждут подтверждения.

**`agent_conversations`** (индексы по `(user_id, updated_at)` и `(updated_at)`):

| Столбец | Описание |
| --- | --- |
| `id` | Строковый первичный ключ UUIDv7 |
| `user_id` | Строковый ID владельца, допускает NULL |
| `agent` | Имя агента, которому принадлежит диалог |
| `title` | Заголовок из первого промпта или `.ConversationTitle(...)` |
| `pending_state` | Состояние в формате JSON для вызовов агента, приостановленных в ожидании подтверждения вызова инструмента. Допускает NULL |
| `created_at`, `updated_at` | Метки времени |

**`agent_conversation_messages`** (индексы по `(conversation_id, created_at)` и `(user_id)`):

| Столбец | Описание |
| --- | --- |
| `id` | Строковый первичный ключ UUIDv7 |
| `conversation_id` | Ссылка на `agent_conversations.id` |
| `user_id` | Строковый ID владельца, допускает NULL |
| `agent` | Имя агента, обработавшего запрос |
| `role` | `"system"`, `"user"`, `"assistant"` или `"tool"` |
| `status` | `"completed"`, `"awaiting_approval"` или `"failed"` |
| `content` | Обычный текст для отображения или поиска |
| `parts` | Сериализованные части сообщения в формате JSON для восстановления диалога |
| `attachments` | Вложения, отправленные с сообщением, в формате JSON. Допускает NULL |
| `tool_calls` | Вызовы инструментов, которые модель запросила за одно обращение к агенту, в формате JSON. Допускает NULL |
| `tool_results` | Результаты вызовов инструментов за одно обращение к агенту, в формате JSON. Допускает NULL |
| `usage` | Расход token при ответе агента в формате JSON. Допускает NULL |
| `meta` | Метаданные провайдера и пользовательские поля `.Meta(...)` в формате JSON. Допускает NULL |
| `created_at` | Метка времени |

<a name="structured-output"></a>
## Структурированный вывод

Если приложению вместо текста нужны типизированные данные, вызовите `.Output[T]()` в определении агента или в промпте. Laravel строит схему JSON по тегам структуры `T` и отправляет её провайдеру. Laravel проверяет, соответствует ли ответ в формате JSON этой схеме, и затем декодирует его в `res.Output`:

```go
type TicketTriage struct {
	Category string   `json:"category" ai:"enum=billing|bug|feature|other"`
	Priority int      `json:"priority" description:"Urgency from 1 (low) to 5 (critical)" ai:"min=1,max=5"`
	Summary  string   `json:"summary" ai:"min_len=10,max_len=200"`
	Tags     []string `json:"tags" ai:"max_len=5"`
}

var Triager = ai.Agent("ticket-triager").
	Instructions("Classify incoming customer support tickets.").
	Output[TicketTriage]()

res, err := Triager.Prompt(ticket.Body).Run(r)
if err != nil {
	return web.Fail(err)
}

// res.Output has type TicketTriage...
priority := res.Output.Priority
```

Вызов `.Output[T]()` сохраняет инструменты, инструкции, middleware и настройки провайдера, которые уже добавлены к агенту или промпту. Типизированного агента также можно создать напрямую через `ai.AgentOf[TicketTriage]("ticket-triager")`.

<a name="ad-hoc-structured-output"></a>
### Разовые запросы со структурированным выводом

Для разового извлечения данных добавьте `.Output[T]()` к `ai.Prompt` или начните сразу с `ai.Structured[T]`:

```go
res, err := ai.Structured[TicketTriage]("Classify: " + ticket.Body).
	Model(ai.Cheapest).
	Run(r)
```

<a name="enums-and-field-descriptions"></a>
### Перечисления и описания полей

Чтобы дать модели подсказки и сделать валидацию строже, используйте стандартные теги структуры `json`, `description` и `ai`:

- `description:"..."` добавляет описание поля в схему JSON.
- `ai:"enum=a|b|c"` ограничивает строковое поле явным списком значений.
- `ai:"min=N,max=N"` задаёт числовые границы или минимальную и максимальную длину строк и slice.
- `ai:"min_len=N,max_len=N"` ограничивает число рун в строках или число элементов в slice.
- `ai:"pattern=REGEX"` проверяет строку по регулярному выражению Go.
- `ai:"required"` или `ai:"optional"` переопределяет обязательность поля. Поля-указатели и поля с `omitempty`/`omitzero` по умолчанию необязательны.

Для схем, которые нельзя выразить тегами структуры, реализуйте на своём типе интерфейс `ai.SchemaProvider` (`Schema() ai.Schema`).

<a name="validating-model-output"></a>
### Валидация вывода модели

Laravel проверяет исходный JSON от модели по ограничениям схемы перед декодированием в тип Go. Если первый ответ нарушает ограничение или содержит невалидный JSON, Laravel автоматически делает одну повторную попытку, передавая модели ошибку валидации. Если исправленный ответ тоже не проходит валидацию, `Run` возвращает `*ai.InvalidOutputError`.

<a name="tools"></a>
## Инструменты

Инструменты позволяют агенту читать актуальные данные из базы, обращаться к внутренним сервисам и выполнять действия от имени пользователя. Когда модель запрашивает вызов инструмента, Laravel валидирует аргументы, запускает ваш обработчик Go, передаёт результат в формате JSON обратно модели и продолжает цикл, пока модель не выдаст итоговый ответ или не сработает условие остановки.

<a name="defining-tools"></a>
### Определение инструментов

Создайте типизированный инструмент через `ai.Function[In, Out]`. Laravel строит схему JSON для входных данных по типу `In`, валидирует по ней аргументы вызова и сериализует `Out` в JSON для модели:

```go
type OrderLookup struct {
	OrderID string `json:"order_id" description:"The order identifier, such as ord_1042"`
}

type OrderSummary struct {
	ID     string `json:"id"`
	Status string `json:"status"`
	Total  int64  `json:"total_cents"`
}

var LookupOrder = ai.Function("lookup_order", "Look up an order's current status and total.",
	func(ctx context.Context, in OrderLookup) (OrderSummary, error) {
		order, err := db.Table("orders").
			WhereEq("id", in.OrderID).
			First[OrderSummary](ctx)
		if err != nil {
			return OrderSummary{}, err
		}
		return order, nil
	},
)

var OrderAgent = ai.Agent("order-assistant").
	Instructions("Answer customer questions about their orders.").
	Tools(LookupOrder)
```

<a name="accessing-services-and-the-database"></a>
#### Доступ к сервисам и базе данных

Каждый обработчик инструмента получает активный `context.Context` из `Run(ctx)` или `Stream(ctx)`. Поэтому `services.From(ctx)`, запросы через `db` (включая открытую `db.Transaction`), `cache`, `storage` и `auth.ID(ctx)` работают в обработчиках инструментов так же, как в обработчиках HTTP.

Если агент выполняется вне HTTP-запроса, например в job из queue или на шаге workflow, а инструменты обращаются к `auth.ID(ctx)`, добавьте пользователя в контекст через `auth.WithUser` перед запуском агента:

```go
ctx = auth.WithUser(ctx, &user)

res, err := OrderAgent.Prompt("Summarize my recent orders.").Run(ctx)
```

<a name="tool-context"></a>
#### Контекст инструмента

Вызовите `ai.ToolContextFrom(ctx)` в обработчике инструмента, чтобы прочитать текущие `CallID`, `ToolName`, `InvocationID` и `StepNumber` для записи в log или сопоставления событий. Если инструмент выполняется долго и ответ передаётся потоком, вызывайте `ai.Progress(ctx, data)`, чтобы отправлять клиенту промежуточные сообщения о прогрессе:

```go
var RunReport = ai.Function("run_report", "Generate a quarterly sales report.",
	func(ctx context.Context, in ReportInput) (ReportResult, error) {
		tc := ai.ToolContextFrom(ctx)
		slog.InfoContext(ctx, "Building sales report",
			"invocation_id", tc.InvocationID,
			"call_id", tc.CallID,
			"step", tc.StepNumber,
		)

		_ = ai.Progress(ctx, map[string]any{"stage": "querying", "percent": 25})
		rows, err := loadSalesRows(ctx, in.Quarter)
		if err != nil {
			return ReportResult{}, err
		}

		_ = ai.Progress(ctx, map[string]any{"stage": "summarizing", "percent": 80})
		return summarizeSales(rows), nil
	},
)
```

Сообщения о прогрессе поступают клиенту, пока инструмент ещё работает. ИИ-провайдер их не получает, поэтому они одинаково работают со всеми провайдерами. В потоке SSE по умолчанию Laravel отправляет каждое обновление как событие `tool_progress`, в потоках `.Vercel()` — как фрагмент `tool-output-available` с `preliminary: true`, а в потоках `.AGUI()` — как событие `CUSTOM` (`name: "tool_progress"`). Если агент работает без потоковой передачи, например в job из queue или с `.Run(ctx)`, `ai.Progress` ничего не делает и не возвращает ошибку.

<a name="concurrency-and-errors"></a>
### Параллельное выполнение и обработка ошибок

По умолчанию Laravel выполняет вызовы инструментов по очереди (`ToolConcurrency(1)`), чтобы транзакции базы данных и порядок побочных эффектов были предсказуемыми. Если у агента есть независимые инструменты, которые только читают данные, задайте `.ToolConcurrency(n)`, чтобы выполнять их параллельно в пределах шага:

```go
var ResearchAgent = ai.Agent("researcher").
	Tools(SearchDocs, FetchMetrics).
	ToolConcurrency(4)
```

Задайте тайм-аут для отдельного инструмента через `.Timeout(10 * time.Second)` на любом `ai.Tool`. Если обработчик возвращает ошибку или вызывает панику, Laravel перехватывает сбой, отправляет `ai.ToolFailed` и возвращает модели `ai.ToolResult` с ошибкой. Запрос при этом продолжает выполняться, а модель может продолжить работу или объяснить сбой.

<a name="sub-agents"></a>
### Субагенты

В сложных workflow часто удобнее поручать отдельные задачи узкоспециализированным агентам, чем собирать все инструкции и инструменты в одном промпте. Через `ai.AgentTool` можно оформить любое определение `ai.Definition[T]` как инструмент, которому агент-координатор может поручить часть работы.

Когда родительская модель решает делегировать задачу, она вызывает инструмент субагента и передаёт ему строку с промптом. Субагент работает со своей моделью, инструкциями и инструментами и возвращает итоговый результат родительскому агенту. Если у субагента включён [структурированный вывод](#structured-output), результат автоматически сериализуется в JSON:

```go
var BillingSpecialist = ai.Agent("billing-specialist").
	Instructions("Investigate billing discrepancies, refunds, and invoice history.").
	Tools(LookupInvoice, LookupRefunds)

var FrontDesk = ai.Agent("front-desk").
	Instructions("Help customers with general questions and delegate billing issues.").
	Tools(
		LookupOrder,
		ai.AgentTool(
			"ask_billing",
			"Investigate billing discrepancies, refunds, and invoice history.",
			BillingSpecialist,
		),
	)
```

> [!NOTE]
> Субагенты не могут использовать инструменты, для которых нужно [подтверждение человека](#tool-approvals). Если субагент вызовет такой инструмент, тот не запустится, а родительский агент получит сообщение об ошибке вызова. Регистрируйте инструменты, требующие подтверждения, у родительского агента.

<a name="dynamic-and-provider-tools"></a>
### Динамические инструменты и инструменты провайдера

<a name="dynamic-tools"></a>
#### Динамические инструменты

Если схема инструмента известна только во время выполнения, создайте его через `ai.Dynamic` и добавьте к любому агенту или промпту. Так можно подключить, например, инструменты с сервера MCP или webhook, заданные в базе данных:

```go
mcpTool := ai.Dynamic("query_crm", "Search CRM contacts.", runtimeSchema,
	func(ctx context.Context, args jsontext.Value) (any, error) {
		return callRemoteMCP(ctx, "query_crm", args)
	},
)

res, err := ai.Prompt("Find open deals for Acme Corp.").
	Tools(mcpTool).
	Run(r)
```

<a name="provider-tools"></a>
#### Инструменты провайдера

Подключайте инструменты, которые выполняются на стороне провайдера, вместе с локальными:

```go
res, err := ai.Prompt("What changed in Go 1.27?").
	Tools(
		ai.WebSearch(ai.AllowedDomains("go.dev"), ai.MaxUses(3)),
		ai.WebFetch(),
		ai.CodeExecution(),
		ai.FileSearch("vs_docs_123"),
	).
	Run(r)
```

Laravel Cloud Model Gateway не выполняет инструменты провайдера, поэтому `laravel-cloud` отклоняет их ещё до отправки запроса.

<a name="tool-choice-and-repair"></a>
### Выбор инструмента и исправление вызовов

Чтобы модель обязательно вызвала инструмент, передайте `ai.ToolChoiceRequired` или `ai.ToolChoiceNamed("...")` в `.ToolChoice(...)`. Чтобы отключить инструменты для промпта, передайте `ai.ToolChoiceNone`:

```go
// Require the model to call at least one tool...
res, err := OrderAgent.Prompt("Check order #42").
	ToolChoice(ai.ToolChoiceRequired).
	Run(r)

// Or require a specific tool by name...
res, err = OrderAgent.Prompt("Check order #42").
	ToolChoice(ai.ToolChoiceNamed("lookup_order")).
	Run(r)
```

Если модель ошиблась в названии инструмента или передала аргументы неверного формата, зарегистрируйте `.RepairToolCall(...)`. Он позволяет обработать сбой и вернуть исправленный `*ai.ToolCall`. По умолчанию, если неизвестное имя инструмента осталось без исправления, запуск завершается ошибкой `*ai.NoSuchToolError`. Включите `.RepairUnknownTools(true)`, чтобы вернуть модели список доступных инструментов в результате вызова с ошибкой. Тогда она сможет повторить попытку на следующем шаге, а лимит шагов по умолчанию увеличится на 1:

```go
agent := ai.Agent("assistant").
	Tools(LookupOrder).
	RepairUnknownTools(true).
	RepairToolCall(func(ctx context.Context, rc ai.ToolRepairContext) (*ai.ToolCall, error) {
		if rc.Call.Name == "get_order" {
			fixed := rc.Call
			fixed.Name = "lookup_order"
			return &fixed, nil
		}
		return nil, nil
	})
```

<a name="controlling-the-step-loop"></a>
## Управление циклом шагов

Каждый агент, который использует инструменты, работает в цикле. Он готовит шаг, вызывает модель, валидирует вывод или выполняет инструменты. Цикл продолжается, пока модель не закончит работу или пока не будет достигнут лимит. Laravel предоставляет простые hook для настройки отдельных агентов (`PrepareStep`, `OnStart`, `OnStepStart`, `OnStepFinish`, `OnToolStart`, `OnToolFinish`, `StopWhen`) и позволяет комбинировать `ai.Middleware`, чтобы менять поведение цикла без его переписывания.

<a name="preparing-steps-and-stop-conditions"></a>
### Подготовка шагов и условия остановки

Используйте `.PrepareStep(...)`, чтобы изменить уровень модели, инструкции, инструменты, способ их выбора или сообщения непосредственно перед каждым вызовом модели. Например, на первом шаге можно выбрать более дешёвую модель и потребовать вызова инструмента для сбора сведений, а для итогового обобщения переключиться на `ai.Smartest`:

```go
var Analyst = ai.Agent("analyst").
	Tools(LookupMetrics).
	MaxSteps(8).
	PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
		if step.StepNumber == 1 {
			step.Model = ai.Cheapest
			step.ToolChoice = ai.ToolChoiceRequired
		} else {
			step.Model = ai.Smartest
			step.ToolChoice = ai.ToolChoiceAuto
		}
		return nil
	}).
	StopWhen(ai.TokenBudgetExceeds(50_000))
```

Среди встроенных условий остановки есть `ai.StepCountIs(n)`, `ai.HasToolCall(name)`, `ai.TokenBudgetExceeds(tokens)`, `ai.FinishReasonIs(reason)`, `ai.AnyStop(...)` и `ai.AllStop(...)`.

Методы `.PrepareStep(...)` и `.StopWhen(...)` можно добавить к отдельному вызову промпта, а затем посмотреть в `res.StoppedBy`, почему цикл завершился:

```go
res, err := Analyst.Prompt("Summarize Q3 churn drivers.").
	PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
		step.MaxOutputTokens = 1024
		return nil
	}).
	StopWhen(ai.AnyStop(
		ai.StepCountIs(6),
		ai.HasToolCall("finish"),
		ai.TokenBudgetExceeds(25_000),
	)).
	Run(r)
if err != nil {
	return err
}

switch res.StoppedBy {
case ai.StoppedNatural:
	// The model finished normally...
case ai.StoppedMaxSteps, ai.StoppedCondition:
	// Hit a step limit or stop condition...
case ai.StoppedMiddleware:
	// Halted by step middleware...
case ai.StoppedAwaitingApproval:
	// Paused waiting for tool approval...
}
```

Если цикл доходит до `.MaxSteps(n)`, не завершившись естественным образом и не встретив условия остановки, `Run` возвращает `*ai.TooManyStepsError`.

<a name="pruning-messages"></a>
### Сокращение истории сообщений

За долгий цикл вызовов инструментов могут накопиться объёмные результаты и блоки рассуждений. Они увеличивают расход token или занимают слишком много места в контекстном окне. Вызовите `ai.PruneMessages` внутри `PrepareStep`, чтобы уменьшить объём сообщений, которые хранятся в памяти и отправляются провайдеру. Системные сообщения при этом всегда сохраняются, а результаты инструментов не остаются без соответствующих вызовов. Из сохранённого [диалога](#storing-conversations) сообщения никогда не удаляются:

```go
PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
	step.Messages = ai.PruneMessages(step.Messages, ai.PruneOptions{
		KeepLastMessages:      20,
		DropToolResultsBefore: 6,
		DropReasoning:         true,
	})
	return nil
})
```

<a name="step-middleware"></a>
### Middleware шага

Если в нескольких агентах нужно переиспользовать запись в log, ограничения безопасности, лимиты частоты или проверки прав, оформите их как `ai.Middleware` с обработчиками `Step` и/или `Tool` и подключите через `.Use(...)`:

```go
var AuditMiddleware = ai.Middleware{
	Step: func(ctx context.Context, step *ai.PendingStep, next ai.NextStep) (ai.StepOutcome, error) {
		outcome, err := next(ctx, step)
		if err != nil {
			return outcome, err
		}
		if outcome.Step.Usage.TotalTokens() > 25_000 {
			outcome.Action = ai.StopStep()
		}
		return outcome, nil
	},
	Tool: func(ctx context.Context, call ai.ToolCall, next ai.NextTool) (ai.ToolResult, error) {
		return next(ctx, call)
	},
}

var SupportAgent = ai.Agent("support").Use(AuditMiddleware)
```

Если вернуть `ai.StopStep()` в `outcome.Action`, цикл штатно завершится после текущего шага с причиной `ai.StoppedMiddleware`. Для правил одного агента используйте `PrepareStep` и `StopWhen`. Выбирайте `ai.Middleware`, когда нужно обернуть вызовы провайдера или инструментов, сохранять ответы в cache или применять одно правило к нескольким агентам.

<a name="tool-approvals"></a>
## Подтверждение вызовов инструментов

Некоторые инструменты выполняют действия с реальными последствиями, например возвращают платежи, удаляют записи или выполняют deploy релизов. Сделайте подтверждение обязательным для таких инструментов. Тогда Laravel приостановит цикл агента перед их выполнением и продолжит его, только когда человек подтвердит или отклонит каждый вызов.

<a name="requiring-approval"></a>
### Обязательное подтверждение

Вызовите `.NeedsApproval()`, чтобы перед каждым выполнением инструмента запрашивать подтверждение у человека:

```go
type DeleteFileInput struct {
	Path string `json:"path"`
}

var DeleteFile = ai.Function("delete_file", "Delete a file from storage.",
	func(ctx context.Context, in DeleteFileInput) (string, error) {
		if err := storage.Delete(ctx, in.Path); err != nil {
			return "", err
		}
		return "Deleted " + in.Path, nil
	},
).NeedsApproval()
```

Если требовать подтверждения во всех случаях слишком строго, вызовите `.NeedsApprovalWhen(fn)`, чтобы принимать решение по аргументам инструмента:

```go
type RefundInput struct {
	OrderID string  `json:"order_id"`
	Amount  float64 `json:"amount"`
}

var IssueRefund = ai.Function("issue_refund", "Issue a refund for an order.",
	func(ctx context.Context, in RefundInput) (map[string]any, error) {
		order, err := model.Find[models.Order](ctx, in.OrderID)
		if err != nil {
			return nil, err
		}
		if err := auth.Authorize(ctx, policies.RefundOrder(&order)); err != nil {
			return nil, err
		}

		return processRefund(ctx, in.OrderID, in.Amount)
	},
).NeedsApprovalWhen(func(ctx context.Context, in RefundInput) (bool, error) {
	return in.Amount >= 100, nil
})
```

Laravel заново проверяет условия подтверждения после выполнения `RepairToolCall`. Поэтому исправленные аргументы не могут обойти проверку по условию.

При подтверждении вызова инструмента права пользователя на действие не проверяются. Поэтому проверяйте их внутри инструмента, как в обработчике маршрута. В этом примере policy `RefundOrder` определяет, может ли пользователь вернуть платёж по заказу. О том, как писать policy, читайте в [руководстве по авторизации](authorization.md#writing-policies).

<a name="inspecting-and-resuming-approvals"></a>
### Просмотр запросов на подтверждение и возобновление работы

Когда хотя бы один инструмент требует подтверждения, `Run` возвращает ответ, в котором `res.AwaitingApproval() == true`, `res.StoppedBy == ai.StoppedAwaitingApproval`, а также есть список `res.PendingApprovals` и защищённый `res.ApprovalToken`. Для его шифрования и аутентификации используется `APP_KEY`, поэтому клиент не может изменить ожидающие подтверждения аргументы инструментов или историю. Если запрос к агенту относится к диалогу, который хранится в базе данных (`ForUser`, `Continue`, `Conversation` или `Remember`), Laravel сохраняет состояние ожидания в строке диалога. Для возобновления вызовите `Resume(conversationID, decisions, owner)`:

```go
res, err := BillingAgent.Prompt("Refund $120 on order #99.").
	ForUser(ai.OwnerFromContext(r)).
	Run(r)
if err != nil {
	return web.Fail(err)
}

if res.AwaitingApproval() {
	for _, approval := range res.PendingApprovals {
		// approval.CallID, approval.ToolName, approval.Arguments...
	}
}
```

Формируйте решения через `ai.Approve(callID)`, `ai.ApproveWith(callID, editedArgs)`, `ai.Deny(callID, reason)` и `ai.AlwaysApprove(callID)`:

```go
decisions := ai.Approve(callID)
// Or edit arguments before execution:
decisions = ai.ApproveWith(callID, RefundInput{OrderID: "ord_1042", Amount: 50})
// Or deny with feedback the model sees:
decisions = ai.Deny(callID, "Order is past the 30-day refund window.")
// Or approve and skip future prompts for this tool in the resumed turn:
decisions = ai.AlwaysApprove(callID)
```

Прежде чем выполнить хотя бы один подтверждённый вызов, Laravel сверяет весь набор `Decisions` со всеми ожидающими вызовами. Если ID вызова отсутствует или неизвестен либо token был изменён, Laravel возвращает `*ai.ApprovalMismatchError` (HTTP `409 Conflict`), не выполняя ни одного инструмента.

Если агент ждёт решения при [потоковой передаче](#streaming), стандартный поток SSE Laravel отправляет событие `tool_approval_request`, потоки `.Vercel()` передают встроенные элементы протокола для подтверждения, а потоки `.AGUI()` — сигналы прерывания.

<a name="complete-approval-flow"></a>
### Полный сценарий подтверждения

Если диалоги хранятся в базе данных, для подтверждения нужны два HTTP-обработчика. Сначала начните диалог через `.ForUser(...)` или `.Conversation(...)`. Если инструмент требует подтверждения, `res.Response()` возвращает ID диалога и список ожидающих вызовов, чтобы фронтенд мог запросить решение у пользователя:

```go
type StartRefundInput struct {
	Message string `json:"message"`
}

func (f *StartRefundInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func StartRefundChat(r *web.Request) *web.Response {
	in, err := r.Validate[StartRefundInput]()
	if err != nil {
		return web.Fail(err)
	}

	res, err := BillingAgent.Prompt(in.Message).
		ForUser(ai.OwnerFromContext(r)).
		Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

Затем добавьте второй маршрут, который принимает решения пользователя по приостановленному диалогу. Для каждого вызова прочитайте, подтвердил ли его пользователь, и соберите решения в `ai.Decisions`. Передайте их в `agent.Resume(conversationID, decisions, owner)`, чтобы выполнить подтверждённые вызовы и продолжить цикл агента:

```go
type DecideRefundInput struct {
	Decisions map[string]bool `json:"decisions"`
}

func (f *DecideRefundInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Decisions, rule.Required),
	)
}

func DecideRefund(r *web.Request) *web.Response {
	in, err := r.Validate[DecideRefundInput]()
	if err != nil {
		return web.Fail(err)
	}

	decisions := ai.NewDecisions()
	for callID, approved := range in.Decisions {
		if approved {
			decisions = decisions.Approve(callID)
		} else {
			decisions = decisions.Deny(callID, "The user declined.")
		}
	}

	convID := ai.ConversationID(r.PathValue("conversation"))

	res, err := BillingAgent.Resume(
		convID,
		decisions,
		ai.OwnerFromContext(r),
	).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

Когда `res.Response()` возвращает `awaiting_approval`, фронтенд показывает вызовы, ожидающие подтверждения, и отправляет решения пользователя в endpoint для подтверждения. Для каждого ID вызова инструмента фронтенд передаёт `true` или `false`:

```json
{
	"decisions": {
		"call_abc": true,
		"call_def": false
	}
}
```

В сценариях без сохранения состояния и таблиц диалогов прочитайте `approval_token` в поле типа `ai.ApprovalToken` или вызовите `ai.ParseApprovalToken(raw)`. Затем возобновите работу через `agent.ContinueWith(token, decisions).Run(r)`:

```go
res, err := BillingAgent.ContinueWith(in.ApprovalToken, decisions).Run(r)
```

<a name="combining-approvals-with-workflows"></a>
### Подтверждение вызовов в workflow

Ожидание подтверждения можно встроить в [workflow](workflows.md) с сохранением состояния. Сделайте первый вызов агента на одном из шагов и приостановите workflow через `run.WaitFor(...)` на время ожидания решения менеджера, которое может занять часы или дни. На следующем шаге возобновите работу агента с `ApprovalToken`. Тип `ai.Decisions` сериализуется в JSON, поэтому его можно передать напрямую через `workflow.Token[ai.Decisions]`:

```go
type ProposeResult struct {
	Text  string           `json:"text"`
	Token ai.ApprovalToken `json:"token"`
}

func RefundSignal(orderID string) workflow.Token[ai.Decisions] {
	return workflow.Token[ai.Decisions]("refund-approval:" + orderID)
}

type RefundWorkflow struct {
	OrderID string `json:"order_id"`
}

func (w RefundWorkflow) Handle(run *workflow.Run) (string, error) {
	proposed, err := run.Step("propose", func(ctx context.Context) (ProposeResult, error) {
		res, err := BillingAgent.Prompt("Review and refund order " + w.OrderID).Run(ctx)
		if err != nil {
			return ProposeResult{}, err
		}
		if res.AwaitingApproval() {
			if err := notifyManager(ctx, w.OrderID, res.PendingApprovals); err != nil {
				return ProposeResult{}, err
			}
		}
		return ProposeResult{Text: res.Text, Token: res.ApprovalToken}, nil
	})
	if err != nil || proposed.Token.IsZero() {
		return proposed.Text, err
	}

	decisions, err := run.WaitFor(RefundSignal(w.OrderID))
	if err != nil {
		return "", err
	}

	return run.Step("complete", func(ctx context.Context) (string, error) {
		res, err := BillingAgent.ContinueWith(proposed.Token, decisions).Run(ctx)
		if err != nil {
			return "", err
		}
		return res.Text, nil
	})
}
```

Когда менеджер подтверждает или отклоняет возврат в приложении, передайте решение ожидающему workflow через `workflow.Resume`:

```go
func ApproveRefund(r *web.Request) *web.Response {
	user := auth.User[models.User](r)
	if user == nil || !user.IsManager {
		return web.Abort(http.StatusForbidden)
	}

	signal := RefundSignal(r.PathValue("order"))
	_, err := workflow.Resume(r, signal, ai.Approve(r.FormValue("call_id")))
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

Token ожидания служит идентификатором, а не секретом, поэтому защитите маршрут подтверждения [авторизацией](authorization.md) или [подписанным URL](urls.md#signed-urls). Когда `workflow.Resume` доставит решение, Laravel пробудит workflow, при replay возьмёт сохранённый результат `"propose"` без повторного вызова модели и выполнит `"complete"`, чтобы агент закончил обработку запроса. Поскольку `issue_refund` проверяет права вошедшего пользователя, храните его ID в структуре workflow и добавляйте пользователя в контекст на каждом шаге через `auth.WithUser`.

<a name="images"></a>
## Изображения

Helper `ai.Image` генерирует и редактирует изображения через `gemini`, `openai`, `xai` или любого провайдера `OpenAICompatible`. Вызов `Bytes()` на полученном `*ai.ImageResponse` даёт байты закодированного изображения (`[]byte`, например в PNG или JPEG), а `MimeType()` возвращает его MIME-тип. Изображение можно вернуть из HTTP-обработчика через `Response()`, закодировать через `DataURL()` или [сохранить на диск](#storing-images):

```go
// handlers/images.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/web"
)

func Cover(r *web.Request) *web.Response {
	img, err := ai.Image("A watercolor coffee shop at sunrise").Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return img.Response()
}
```

В `img.Usage` можно посмотреть число token, которое сообщил провайдер (`TotalTokens()`, `ImageInputTokens` и `ImageOutputTokens`). Провайдер и модель доступны в `img.Provider` и `img.Model`.

<a name="generating-and-editing-images"></a>
### Генерация и редактирование изображений

Задайте соотношение сторон через `.Square()`, `.Portrait()`, `.Landscape()` или `.Size(ai.ImageSize("16:9"))`. Для выбора качества используйте `ai.ImageQualityLow`, `ai.ImageQualityMedium` или `ai.ImageQualityHigh`. Генерация изображения может занимать больше времени, чем текстовый запрос, поэтому для `.Timeout(...)` по умолчанию задано 120 секунд:

```go
img, err := ai.Image("A donut sitting on a sunlit kitchen counter").
	Landscape().
	Quality(ai.ImageQualityHigh).
	Timeout(90 * time.Second).
	Run(r)
```

Чтобы встроить сгенерированное изображение прямо в тег `<img>` или в ответ JSON, не записывая его на диск, вызовите `DataURL()`. Метод закодирует его в base64 и вернёт URI с префиксом `data:`:

```go
img, err := ai.Image("A minimal logo for a weather app").Run(r)
if err != nil {
	return web.Fail(err)
}

dataURL := img.DataURL()
// "data:image/png;base64,..."
```

<a name="editing-images"></a>
#### Редактирование изображений

Чтобы отредактировать готовое изображение или задать стиль новому, приложите образцы через `.Attach(...)` или `.Upload(file)`. Можно передать любое вложение `ai.Attachment`: файл из хранилища, локальный путь, URL, байты или загруженный с запросом файл `*web.Upload`:

```go
styled, err := ai.Image("Make this photo look like an oil painting.").
	Upload(in.Photo).
	Landscape().
	Run(r)
```

При редактировании через OpenAI можно передать маску прозрачности через `.Mask(...)`, чтобы ограничить изменения выбранной областью:

```go
edited, err := ai.Image("Replace the background with a mountain lake.").
	Attach(ai.FromStorage("products/mug.png")).
	Mask(ai.FromStorage("products/mug-mask.png")).
	Provider(ai.Provider("openai")).
	Run(r)
```

<a name="returning-multiple-images"></a>
#### Возврат нескольких изображений

OpenAI и xAI могут вернуть несколько изображений за один запрос, если передать `n` через `.ProviderOption(...)`. Для работы с набором сгенерированных изображений используйте `res.Images`, `res.Len()` или `res.First()`:

```go
res, err := ai.Image("A minimal logo for a weather app").
	Provider(ai.Provider("openai")).
	ProviderOption("openai", "n", 4).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, generated := range res.Images {
	if _, err := generated.Store(r, "logos"); err != nil {
		return web.Fail(err)
	}
}
```

<a name="image-providers-and-failover"></a>
#### Провайдеры и переключение при сбое

Провайдера или модель в любом вызове можно изменить через `.Provider(...)` и `.Model(...)`. Вызовите `.Failover(...)`, чтобы автоматически переключаться при недоступности провайдера, или задайте провайдера во время выполнения через `ai.OpenAI(key)` или `ai.XAI(key)`:

```go
img, err := ai.Image("A minimalist mountain cabin at dusk").
	Failover(ai.Provider("gemini"), ai.Provider("openai")).
	Run(r)

custom, err := ai.Image("A minimalist mountain cabin at dusk").
	Provider(ai.OpenAI(user.OpenAIKey)).
	Model("gpt-image-2.6-flare").
	Run(r)
```

<a name="storing-images"></a>
### Хранение изображений

У `*ai.ImageResponse` и `ai.GeneratedImage` есть методы `.Store(ctx, directory, opts...)` и `.StoreAs(ctx, directory, name, opts...)` для записи сгенерированных изображений на настроенные [диски хранилища](filesystem.md). Оба метода записывают файл на диск по умолчанию или на именованный диск, если передать `ai.Disk(name)`. Если в `name` нет расширения файла, Laravel добавит его по MIME-типу изображения. Расширение также можно получить через `.Extension()`:

```go
img, err := ai.Image("A vintage travel poster of Lisbon").
	Portrait().
	Run(r)
if err != nil {
	return web.Fail(err)
}

path, err := img.Store(r, "posters")
if err != nil {
	return web.Fail(err)
}

publicPath, err := img.StoreAs(
	r,
	"posters",
	"lisbon.png",
	ai.Disk("public"),
)
```

Генерация изображений может занять несколько секунд. Чтобы не блокировать HTTP-запрос, запустите её из [job в queue](queues.md).

<a name="audio"></a>
## Аудио

Helper `ai.Audio` синтезирует речь из текста через `openai`, `gemini`, `eleven` или любого провайдера `OpenAICompatible`. Полученный `*ai.AudioResponse` содержит байты закодированного аудиофайла (`res.Bytes`, например в MP3 или WAV) и его MIME-тип `res.MimeType`. Аудио можно вернуть из HTTP-обработчика через `Response()`, встроить в тег `<audio>` через `DataURL()` или [сохранить на диск](#storing-audio):

```go
// handlers/audio.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/web"
)

func DigestAudio(r *web.Request) *web.Response {
	audio, err := ai.Audio("Welcome to your weekly digest.").Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return audio.Response()
}
```

В `audio.Usage` можно посмотреть число token, которое сообщил провайдер. Провайдер и модель доступны в `audio.Provider` и `audio.Model`.

<a name="generating-speech"></a>
### Синтез речи

Выберите голос по умолчанию через `.Female()` или `.Male()`. Чтобы указать конкретный голос, передайте в `.Voice(...)` его имя у провайдера или ID в ElevenLabs. Через `.Instructions(...)` можно также задать темп, тон или акцент:

```go
audio, err := ai.Audio("All hands on deck, the release is live!").
	Female().
	Instructions("Speak with warm enthusiasm.").
	Run(r)

custom, err := ai.Audio("Your shipment arrives tomorrow morning.").
	Voice("nova").
	Provider(ai.Provider("openai")).
	Run(r)
```

Чтобы сменить провайдера, вызовите `.Provider(...)`. Для автоматического переключения при сбое используйте `.Failover(...)`. Опции конкретного провайдера, например `output_format` и `voice_settings` у ElevenLabs, можно передать через `.ProviderOption(...)`:

```go
audio, err := ai.Audio("Breaking news from the studio.").
	Female().
	Provider(ai.Provider("eleven")).
	ProviderOption("eleven", "output_format", "mp3_44100_128").
	ProviderOption("eleven", "voice_settings", map[string]any{"stability": 0.6}).
	Run(r)
```

По умолчанию OpenAI и ElevenLabs возвращают MP3 (`audio/mpeg`). Gemini возвращает необработанные данные PCM, которые Laravel автоматически упаковывает в стандартный файл WAV (`audio/wav`), чтобы браузеры и проигрыватели могли воспроизвести его напрямую.

<a name="storing-audio"></a>
### Хранение аудио

Сохраняйте сгенерированное аудио на [диски хранилища](filesystem.md) приложения через `.Store(ctx, directory, opts...)` или `.StoreAs(ctx, directory, name, opts...)`. Передайте `ai.Disk(...)`, чтобы записать файл на именованный диск, например `public` или `s3`. Если в `name` нет расширения файла, Laravel выбирает его по MIME-типу аудио. Расширение можно узнать через `audio.Extension()`:

```go
audio, err := ai.Audio("Thanks for subscribing.").Female().Run(r)
if err != nil {
	return web.Fail(err)
}

path, err := audio.Store(r, "announcements")
if err != nil {
	return web.Fail(err)
}

publicPath, err := audio.StoreAs(
	r,
	"announcements",
	"welcome.mp3",
	ai.Disk("public"),
)
```

<a name="transcriptions"></a>
## Расшифровка аудио

Helper `ai.Transcribe` преобразует аудиозапись речи в текст через `openai`, `gemini`, `eleven` или любого провайдера `OpenAICompatible`. Например, обработчик подкаста или встречи может принять загруженную запись и сразу расшифровать её через `ai.TranscribeUpload`:

```go
// handlers/voice_notes.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type VoiceNoteInput struct {
	Recording *web.Upload `json:"recording"`
}

func (f *VoiceNoteInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Recording, rule.Required),
	)
}

func TranscribeVoiceNote(r *web.Request) *web.Response {
	in, err := r.Validate[VoiceNoteInput]()
	if err != nil {
		return web.Fail(err)
	}

	transcript, err := ai.TranscribeUpload(in.Recording).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]string{
		"text": transcript.Text,
	})
}
```

В `transcript.Usage` можно посмотреть число token, которое сообщил провайдер, и длительность аудио, если она доступна (`transcript.Usage.AudioSeconds`). Провайдер и модель указаны в `transcript.Provider` и `transcript.Model`.

<a name="transcribing-audio"></a>
### Как расшифровать запись

Передайте в `ai.Transcribe` любое вложение `ai.Attachment`, например файл из хранилища, локальный путь, байты или удалённый URL. Если язык записи известен заранее, добавьте `.Language(...)` с кодом языка ISO-639-1, чтобы повысить точность:

```go
transcript, err := ai.Transcribe(ai.FromStorage("recordings/call.mp3")).
	Language("en").
	Timeout(60 * time.Second).
	Run(r)
```

Замените провайдера или модель через `.Provider(...)` и `.Model(...)` либо вызовите `.Failover(...)`, чтобы автоматически переключаться при недоступности провайдера.

<a name="speaker-diarization"></a>
### Разделение речи по говорящим

Если на записи несколько голосов, добавьте `.Diarize()`, чтобы получить фрагменты с метками времени и указанием, кто произнёс каждую фразу. Переберите `transcript.Segments`, чтобы прочитать все фрагменты `ai.TranscriptionSegment`:

```go
transcript, err := ai.Transcribe(ai.FromStorage("meetings/standup.mp3")).
	Diarize().
	Provider(ai.Provider("gemini")).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, segment := range transcript.Segments {
	fmt.Printf(
		"[%.1fs - %.1fs] %s: %s\n",
		segment.StartSeconds,
		segment.EndSeconds,
		segment.Speaker,
		segment.Text,
	)
}
```

В Gemini (`gemini-3.5-transcribe`) и ElevenLabs (`scribe_v2`) разделение речи по говорящим поддерживают модели по умолчанию. В OpenAI вызов `.Diarize()` без явной `.Model(...)` автоматически выбирает `gpt-4o-transcribe-diarize`, поскольку модель по умолчанию `gpt-transcribe` не поддерживает эту функцию. Идентификаторы говорящих (`segment.Speaker`) возвращаются в формате провайдера, например `"A"`, `"spk:0"` или `"speaker_0"`:

```go
transcript, err := ai.TranscribeUpload(recording).
	Diarize().
	Provider(ai.Provider("openai")).
	Model("gpt-4o-transcribe-diarize").
	Run(r)
```

<a name="embeddings"></a>
## Embedding

Векторные embedding представляют текст, изображения, аудио и документы в виде плотных массивов чисел, которые передают их смысл. Они применяются в семантическом поиске, рекомендациях и генерации с дополнением из поиска (RAG). Их можно создавать для одного элемента или сразу для тысяч фрагментов, автоматически сохранять в cache, хранить в векторных столбцах PostgreSQL или MariaDB и использовать для поиска прямо из запросов к базе данных или из агентов.

<a name="generating-embeddings"></a>
### Генерация embedding

Если нужен один вектор, вызовите `ai.Embed` и передайте контекст запроса при выполнении. Полученный `*ai.EmbeddingResponse` содержит `Embedding` (псевдоним `db.Vector`), `Usage`, `Provider`, `Model` и `Cached`. Это позволяет сохранить `res.Embedding` прямо в [векторном столбце](#querying-embeddings):

```go
// handlers/documents.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func StoreDocument(r *web.Request) *web.Response {
	res, err := ai.Embed("Napa Valley has great wine.").
		Dimensions(1536).
		ForDocument().
		Cache().
		Run(r)
	if err != nil {
		return web.Fail(err)
	}

	err = db.Table("documents").Insert(r, db.Values{
		"title":     "Napa Valley Guide",
		"content":   "Napa Valley has great wine.",
		"published": true,
		"embedding": res.Embedding,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Created(nil)
}
```

<a name="embedding-multiple-inputs"></a>
#### Embedding для нескольких элементов

Чтобы проиндексировать сразу несколько абзацев или документов, передайте строки в `ai.Embeddings`. Laravel отправит их вместе и вернёт `*ai.EmbeddingsResponse`. В поле `Embeddings` будет slice с векторами в порядке исходных строк, а `CacheHits` покажет, для скольких строк результат получен из cache:

```go
res, err := ai.Embeddings(
	"Napa Valley has great wine.",
	"Laravel is a Go web framework.",
).
	Dimensions(1536).
	Provider(ai.Provider("openai")).
	Model("text-embedding-3-small").
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, embedding := range res.Embeddings {
	// Store each vector alongside its document...
	_ = embedding
}
```

<a name="document-and-query-hints"></a>
#### Подсказки для документов и запросов

При индексации статей для поиска вызывайте `ForDocument()` для статьи и `ForQuery()` для поисковой фразы. Такие модели, как Gemini и Amazon Nova, по этой подсказке различают индексируемый материал и поисковый запрос:

```go
docEmbedding, err := ai.Embed("Napa Valley has great wine.").
	ForDocument().
	Run(r)

queryEmbedding, err := ai.Embed("best wineries in Napa").
	ForQuery().
	Run(r)
```

Если вы группируете статьи по темам и поиск не нужен, укажите Gemini через `Purpose`, как будут использоваться embedding:

```go
articles, err := ai.Embeddings("Growing wine grapes", "Choosing a vineyard").
	Provider(ai.Provider("gemini")).
	Purpose(ai.PurposeClustering).
	Run(r)
```

<a name="per-request-embedding-options"></a>
#### Провайдеры и опции для отдельного запроса

Если клиенты предоставляют собственные ключи API, настройте провайдера для конкретного запроса. Можно также указать тайм-аут, HTTP-заголовки и опции провайдера:

```go
res, err := ai.Embed("Summarize quarterly revenue trends.").
	Provider(ai.OpenAI(tenant.OpenAIKey)).
	Timeout(30 * time.Second).
	Header("X-Tenant-Id", "acme").
	ProviderOption("openai", "user", "user-42").
	Run(r)
```

<a name="openai-compatible-embedding-endpoints"></a>
#### Совместимые с OpenAI endpoint

Для endpoint, совместимых с OpenAI, например LM Studio, vLLM, Mistral или OpenRouter, передайте `ai.OpenAICompatible(...)` и задайте модель через `.Model(...)`. Можно также настроить `config.AI.Ollama` через `config.AIOpenAICompatible`. Если не задать `EmbeddingDimensions` и не вызвать `.Dimensions(...)`, Laravel не передаст параметр `dimensions`. В этом случае endpoint использует исходную размерность модели:

```go
res, err := ai.Embed("Index this product description.").
	Provider(ai.OpenAICompatible("http://localhost:1234/v1", "")).
	Model("text-embedding-qwen3-embedding-0.6b").
	Dimensions(1024).
	Run(r)
```

> [!NOTE]
> У Anthropic нет endpoint для embedding, поэтому по умолчанию `AI_EMBEDDINGS_PROVIDER` имеет значение `laravel-cloud`, даже если для `AI_PROVIDER` задан `anthropic`. Задайте для `AI_EMBEDDINGS_PROVIDER` в `.env` значение `laravel-cloud`, `openai`, `gemini`, `ollama` или укажите другого провайдера с поддержкой embedding. Для embedding нельзя использовать `ai.Failover(...)`, потому что векторы разных моделей принадлежат несовместимым векторным пространствам.

<a name="multimodal-embeddings"></a>
### Мультимодальные embedding

Мультимодальные embedding позволяют искать фотографии, аудио и видео по обычному тексту, даже если у файлов нет подписей или расшифровок. Их поддерживают Laravel Cloud (по умолчанию с `amazon/nova-2-multimodal-embeddings`) и Gemini (`gemini-embedding-2`).

Например, получите embedding для фотографии из хранилища через `ai.EmbedAttachment` или для фотографии, загруженной по HTTP, через `ai.EmbedUpload`. Сохраните вектор в базе данных, чтобы затем искать фотографии по обычному тексту:

```go
// Embed and store a photo...
res, err := ai.EmbedAttachment(ai.FromStorage("vineyard.jpg")).
	ForDocument().
	Run(r)
if err != nil {
	return web.Fail(err)
}

err = db.Table("photos").Insert(r, db.Values{
	"path":      "vineyard.jpg",
	"embedding": res.Embedding,
})
if err != nil {
	return web.Fail(err)
}

// Later, find matching photos using plain text...
photos, err := db.Table("photos").
	WhereVectorSimilarTo("embedding", "Grapevines at sunset", 0.5).
	Limit(10).
	Get[Photo](r)
```

В одном batch можно объединять текст и медиафайлы, добавляя `.Input(...)` для каждого вложения. Laravel возвращает отдельный вектор для каждого элемента в порядке передачи:

```go
batch, err := ai.Embeddings("A vineyard at sunset.").
	Input(ai.FromStorage("vineyard.jpg")).
	Input(ai.FromPath("resources/interview.wav")).
	Input(ai.FromPath("resources/tour.mp4")).
	Provider(ai.Provider("laravel-cloud")).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, embedding := range batch.Embeddings {
	// Store each vector alongside its item...
	_ = embedding
}
```

Модель Gemini `gemini-embedding-2` поддерживает и PDF. Кроме того, через `ai.MultimodalEmbedding` она может объединить фотографию и её подпись в один вектор:

```go
joint, err := ai.EmbedInput(ai.MultimodalEmbedding(
	"A vineyard at sunset.",
	ai.FromStorage("vineyard.jpg"),
)).
	Provider(ai.Provider("gemini")).
	Run(r)
```

Локальные файлы и файлы из хранилища читаются при выполнении запроса. Если включено [сохранение embedding в cache](#caching-embeddings), содержимое файлов хешируется при вычислении ключа cache.

> [!NOTE]
> Для Laravel Cloud передавайте вложения в виде байтов, локального пути или файла с диска хранилища, а не удалённого URL. Длительность аудио и видео не должна превышать 30 секунд. Если закодированные файлы в одном batch занимают больше 10 МиБ, используйте [batch меньшего размера](#batching-and-streaming).

<a name="querying-embeddings"></a>
### Поиск по embedding

Хранить embedding можно в [векторном столбце](schema.md#vector-columns) в PostgreSQL или MariaDB 11.7 и новее. Для PostgreSQL установите на сервере `pgvector` и включите расширение в [миграции](migrations.md) перед созданием таблицы. MariaDB поддерживает векторы без расширения.

Размерность столбца должна совпадать с размерностью векторов, которые возвращает модель. Например, у модели OpenAI `text-embedding-3-small` размерность по умолчанию равна 1536:

```go
// database/migrations/20260401_create_documents.go
package migrations

import (
	"context"

	"go.laravel.com/db/schema"
)

func createDocumentsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Create(ctx, "documents", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Text("content")
		table.Boolean("published").Default(false)
		table.Vector("embedding", 1536).Index()
		table.Timestamps()
	})
}
```

> [!NOTE]
> В PostgreSQL индексы HNSW расширения `pgvector`, созданные через `.Index()`, поддерживают не более 2000 измерений. У Gemini (`gemini-embedding-2`) и Laravel Cloud (`amazon/nova-2-multimodal-embeddings`) размерность по умолчанию равна 3072. В Laravel Cloud можно выбрать размерность `256`, `384`, `1024` или `3072`. При индексации через `.Index()` в PostgreSQL задайте `LARAVEL_CLOUD_EMBEDDING_DIMENSIONS=1024` (с `table.Vector("embedding", 1024).Index()`) или `GEMINI_EMBEDDING_DIMENSIONS=1536` (с `table.Vector("embedding", 1536).Index()`). Тогда размерности при записи и при поиске по сходству совпадут.

Для поля структуры, соответствующего столбцу, укажите тип `ai.Embedding` или `db.Vector`:

```go
type Document struct {
	ID        int64        `db:"id" json:"id"`
	Title     string       `db:"title" json:"title"`
	Content   string       `db:"content" json:"content"`
	Published bool         `db:"published" json:"published"`
	Embedding ai.Embedding `db:"embedding" json:"embedding"`
}
```

При вставке или обновлении строк оберните обычный текст в `db.Embed`, и Laravel автоматически получит для него embedding. Если вставляется slice, строки обрабатываются одним batch:

```go
err := db.Table("documents").Insert(r, db.Values{
	"title":     "Napa Valley Guide",
	"content":   "Napa Valley has great wine.",
	"published": true,
	"embedding": db.Embed("Napa Valley has great wine."),
})
```

Передайте обычную поисковую фразу напрямую в `WhereVectorSimilarTo` у [конструктора запросов](queries.md#vector-similarity) или `model.Query`. Laravel получит embedding фразы с подсказкой для поискового запроса, сохранит его в cache и отфильтрует строки по косинусному сходству:

```go
documents, err := db.Table("documents").
	WhereEq("published", true).
	WhereVectorSimilarTo("embedding", "best wineries in Napa Valley", 0.4).
	Limit(10).
	Get[Document](r)
```

Чтобы отсортировать все строки по близости без минимального порога, передайте фразу напрямую в `OrderByVectorDistance`:

```go
documents, err := db.Table("documents").
	OrderByVectorDistance("embedding", "best wineries in Napa Valley").
	Limit(10).
	Get[Document](r)
```

Если вектор (`ai.Embedding`, `db.Vector` или `[]float32`) уже есть, передайте его напрямую в `Insert`, `WhereVectorSimilarTo` или `OrderByVectorDistance`.

<a name="similarity-search-tool"></a>
### Инструмент поиска по сходству

Агентам часто нужен поиск по сходству в таблице базы данных. В Laravel для этого уже есть инструмент `ai.SimilaritySearch[T]` с именем по умолчанию `"similarity_search"`. Передайте имя таблицы и векторного столбца в `ai.SimilaritySearch[Document]("documents", "embedding")`. Инструмент вернёт агенту подходящие записи в JSON без векторного столбца.

Используйте `.Query(...)`, чтобы ограничить доступные агенту записи, например оставить только опубликованные статьи. При необходимости измените `.Name(...)`, `.Provider(...)`, `.Model(...)` или `.Dimensions(...)`:

```go
// agents/docs.go
package agents

import (
	"go.laravel.com/ai"
	"go.laravel.com/db"
)

var DocsAgent = ai.Agent("docs").
	Model(ai.Balanced).
	Instructions("Answer questions using the documentation search tool.").
	Tools(
		ai.SimilaritySearch[Document]("documents", "embedding").
			MinSimilarity(0.5).
			Limit(10).
			Query(func(q *db.Query) *db.Query {
				return q.WhereEq("published", true)
			}).
			Description("Search published documentation articles."),
	)
```

Чтобы выбрать поля, которые получает агент, или настроить выполнение запроса, передайте callback в `ai.SimilaritySearchUsing`:

```go
search := ai.SimilaritySearchUsing(
	"search_docs",
	"Find published articles to recommend.",
	func(ctx context.Context, query string) ([]string, error) {
		return db.Table("documents").
			WhereEq("published", true).
			WhereVectorSimilarTo("embedding", query, 0.5).
			Limit(5).
			Pluck[string](ctx, "title")
	},
)

reply, err := ai.Prompt("Which articles cover Redis configuration?").
	Instructions("Answer questions about our docs.").
	Tools(search).
	Run(r)
```

<a name="caching-embeddings"></a>
### Сохранение embedding в cache

Повторная генерация embedding для одинаковых запросов и неизменившихся абзацев отнимает время и увеличивает расходы на API. Включите глобальное сохранение embedding в cache через переменные окружения в `.env`:

```env
AI_EMBEDDINGS_CACHE=true
AI_EMBEDDINGS_CACHE_STORE=redis
AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true
```

Если cache включён, embedding по умолчанию хранятся 30 дней. Ключ вычисляется по провайдеру, модели, размерности, назначению, опциям провайдера и входным данным. HTTP-заголовки отдельного запроса не учитываются. При `AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true` (значение по умолчанию) каждый входной элемент batch сохраняется в cache под своим ключом. Если embedding для некоторых элементов уже получены, Laravel забирает их из cache одним запросом, запрашивает у провайдера только недостающие и собирает итоговые векторы в исходном порядке.

Можно также включить cache для отдельного вызова, выбрать свой TTL или хранилище cache либо отключить cache для этого вызова, когда он включён глобально:

```go
// Cache with the default 30-day TTL...
cached, err := ai.Embeddings("Napa Valley has great wine.").
	Cache().
	Run(r)

// Cache for a custom duration on a specific cache store...
query, err := ai.Embed("best wineries in Napa Valley").
	CacheFor(time.Hour).
	CacheStore("redis").
	Run(r)

// Bypass caching when global caching is enabled...
fresh, err := ai.Embed("live breaking update").
	WithoutCache().
	Run(r)
```

<a name="batching-and-streaming"></a>
### Обработка batch и потоковая передача

Когда нужно получить сотни или тысячи embedding за раз, например чтобы заполнить существующую таблицу из [job в queue](queues.md) или консольной команды, Laravel автоматически делит большие batch на части с учётом лимита провайдера на один запрос. Для Laravel Cloud это 96 элементов, для Gemini — 100, для OpenAI — 2048. Добавьте в цепочку `Batch` и `Concurrency`, чтобы отправлять небольшие части параллельно и получать векторы в исходном порядке:

```go
res, err := ai.Embeddings(documentChunks...).
	Batch(256).
	Concurrency(4).
	Run(ctx)
```

По умолчанию Laravel также устраняет дубликаты внутри одного batch. Для каждого уникального элемента вектор вычисляется один раз и подставляется на все соответствующие позиции. Передайте `.Deduplicate(false)`, чтобы отправлять все элементы как есть.

При индексации большого набора данных вызывайте `Stream(ctx)`, чтобы сохранять результаты каждого batch сразу после его завершения. При параллельной обработке результаты могут поступать не в исходном порядке. Поэтому каждый `ai.EmbeddingBatch` содержит `Offset` первого входного элемента, по которому можно сопоставить каждый вектор с исходной записью:

```go
docs, err := db.Table("documents").Get[Document](ctx)
if err != nil {
	return err
}

contents := make([]string, len(docs))
for i, doc := range docs {
	contents[i] = doc.Content
}

for chunk, err := range ai.Embeddings(contents...).Batch(256).Concurrency(4).Stream(ctx) {
	if err != nil {
		return err
	}

	for i, embedding := range chunk.Embeddings {
		doc := docs[chunk.Offset+i]

		_, err := db.Table("documents").
			WhereEq("id", doc.ID).
			Update(ctx, db.Values{"embedding": embedding})
		if err != nil {
			return err
		}
	}
}
```

Типы `ai.Embedding`, `ai.EmbeddingResponse` и `ai.EmbeddingsResponse` сериализуются в JSON. Их можно возвращать непосредственно из шагов [workflow](workflows.md) с сохранением состояния, чтобы при повторах не платить снова за уже рассчитанные embedding.

<a name="classification"></a>
## Классификация

Если приложению нужно быстро маршрутизировать обращения, фильтровать спам, модерировать материалы или распределять заявки, запрос к диалоговой модели и разбор текстового ответа добавляют задержку и повышают риск ошибок. Модели классификации оценивают текст, структурированные данные JSON или изображения по типизированным вопросам и сразу возвращают калиброванные вероятности.

По умолчанию Laravel направляет запросы классификации через `laravel-cloud` (`cloudflare/clef-2`). Также поддерживаются TypeSafe (`jev-1.14.0`) и Google Gemini (`gemini-decision-2`).

<a name="yes-no-decisions"></a>
### Решения «да» или «нет»

Чтобы задать вопрос с ответом «да» или «нет» о тексте, загруженном файле или вложении, используйте `ai.Classify` с `.Decide(...)`. Вызов `.Run(ctx)` возвращает `*ai.ClassificationResponse[ai.BooleanAnswer]`. Через его поле `Result` доступны `Probability`, `Confidence`, `IsTrue()`, `IsFalse()`, `IsTrueAbove(threshold)`, `IsFalseAbove(threshold)` и `IsConfident(threshold)`:

```go
spam, err := ai.Classify(comment.Body).
	Decide("Is this comment spam?").
	Run(r)
if err != nil {
	return web.Fail(err)
}

if spam.Result.IsTrueAbove(0.85) {
	// Hold the comment for moderation...
}
```

Если нужен только `bool`, вызовите `.Bool(ctx)`. При необходимости добавьте `.Threshold(...)` и критерии `.IfTrue(...)` / `.IfFalse(...)`. Для порога по умолчанию `0.5` можно использовать сокращённую форму `ai.Decide`:

```go
isSpam, err := ai.Classify(comment.Body).
	Decide("Is this comment spam?").
	Threshold(0.85).
	Bool(r)

isUrgent, err := ai.Decide(r, "Is this message urgent?", ticket.Body)
```

<a name="choosing-an-option"></a>
### Выбор варианта

Чтобы отнести входные данные к одной из нескольких категорий, вызовите `.Choose(...)` у `ai.Classify`. При выполнении вернётся `*ai.ClassificationResponse[ai.ChoiceAnswer]`. Через поле `Result` можно получить выбранный вариант `Choice`, его вероятность `Probability`, а также `Confidence`, `IsConfident(threshold)` и `ProbabilityOf(key)`:

```go
team, err := ai.Classify(ticket.Body).
	Choose("Which team should handle this?", "billing", "shipping", "technical").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// team.Result.Choice                  -> "shipping"
// team.Result.Probability             -> 0.94
// prob, ok := team.Result.ProbabilityOf("billing")
```

Если варианты заданы в slice структур предметной области, вызовите `ai.ChooseFrom`, чтобы сразу получить выбранный элемент:

```go
department, matched, err := ai.ChooseFrom(
	departments,
	"Which department should handle this?",
	ticket.Body,
	func(d Department) string { return d.Name },
).
	Describe(func(d Department) string { return d.Description }).
	Threshold(0.8).
	Run(r)
if err != nil {
	return web.Fail(err)
}

if matched {
	// Assign the ticket to department...
}
```

Если задан `.Threshold(...)` и вероятность выбранного варианта ниже порога, `matched` равен `false`.

<a name="rating-on-a-scale"></a>
### Оценка по шкале

Чтобы оценить входные данные по упорядоченной шкале, вызовите `.Rate(...)` с названиями уровней или `.RateScale(...)` с количеством уровней, например `5`. Во втором случае уровни будут пронумерованы от `"1"` до `"5"`. В полученном `ai.ScoreAnswer` доступны `Score` (позиция на шкале, взвешенная по вероятностям уровней), `Normalized()` (значение, приведённое к диапазону `0.0..1.0`), `TopLevel()`, `TopLabel()` и `MeetsNormalized(threshold)`:

```go
clarity, err := ai.Classify(draft.Body).
	Rate("How clear are the instructions?", "Unclear", "Adequate", "Crystal clear").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// clarity.Result.Score        -> 1.24 (probability-weighted position across levels 0..2)
// clarity.Result.TopLevel()   -> 1, true
// clarity.Result.TopLabel()   -> "Adequate", true
// clarity.Result.Normalized() -> 0.62

if !clarity.Result.MeetsNormalized(0.7) {
	// Flag the draft for editing...
}
```

<a name="asking-multiple-questions"></a>
### Несколько вопросов в одном запросе

Чтобы оценить одни и те же данные по нескольким критериям за один запрос, добавьте вопросы `.Boolean`, `.Choice` и `.Score` к `ai.Classify`. Все вопросы обрабатываются вместе, а ответы возвращаются в `*ai.ClassificationResponse[ai.ClassificationAnswers]`. Его методы `.Boolean(key)`, `.Choice(key)` и `.Score(key)` возвращают те же типы `BooleanAnswer`, `ChoiceAnswer` и `ScoreAnswer`:

```go
res, err := ai.Classify(ticket.Body).
	Boolean("is_urgent", "Does this message convey urgency?").
	Choice(
		"department",
		"Which team should handle this?",
		ai.Option("billing", "Payments, invoicing, and refunds"),
		ai.Option("shipping", "Damaged, missing, or delayed deliveries"),
		ai.Option("technical", "Bugs, outages, and API errors"),
	).
	Score(
		"frustration",
		"How frustrated is the customer?",
		"Calm, stating facts",
		"Frustrated but civil",
		"Very angry",
	).
	Run(r)
if err != nil {
	return web.Fail(err)
}

urgent, err := res.Boolean("is_urgent")
if err == nil && urgent.IsTrueAbove(0.8) {
	// Escalate immediately...
}

department, err := res.Choice("department")
frustration, err := res.Score("frustration")
```

Если вариантам ответа не нужны описания, используйте `.ChoiceKeys(...)`. Метод `.ScoreScale(key, question, 5)` создаёт пронумерованные уровни от `"1"` до `"5"`:

```go
res, err := ai.Classify(draft.Body).
	ChoiceKeys("format", "What kind of article is this?", "tutorial", "announcement", "opinion").
	ScoreScale("actionability", "How actionable are the steps?", 5).
	Run(r)
```

Если вы формируете вопросы во время выполнения на основе данных из базы или конфигурации, передайте в `.Questions(...)` значения `ai.Question`, созданные через `ai.BooleanQuestion`, `ai.ChoiceQuestion` и `ai.ScoreQuestion`.

<a name="typed-classification-structs"></a>
### Типизированные структуры для классификации

Если вы классифицируете один и тот же объект предметной области в нескольких обработчиках или job, при ручном обращении к строковым ключам легко ошибиться. Определите структуру с тегами `ask:"..."` и `ai:"..."` и вызовите `ai.ClassifyAs[T]`:

```go
type TicketTriage struct {
	IsUrgent    bool            `json:"is_urgent" ask:"Does this message convey urgency?" ai:"threshold=0.8"`
	Department  ai.ChoiceAnswer `json:"department" ask:"Which team should handle this ticket?" ai:"options=billing|shipping|technical_support"`
	Frustration ai.ScoreAnswer  `json:"frustration" ask:"How frustrated is the customer?" ai:"levels=Calm|Frustrated|Very angry"`
}

triage, err := ai.ClassifyAs[TicketTriage](ticket.Body).Run(r)
if err != nil {
	return web.Fail(err)
}

switch triage.Result.Department.Choice {
case "shipping":
	if triage.Result.IsUrgent {
		// Page the fulfillment team...
	}
case "billing":
	// Route to billing...
default:
	// Add to the standard queue...
}
```

Поддерживаемые типы полей структуры: `bool` или `ai.BooleanAnswer` (с необязательным `threshold=0.8`), `string` или `ai.ChoiceAnswer` (с `options=a|b|c`), `float64` или `ai.ScoreAnswer` (с `levels=Low|Medium|High` или `scale=5`).

<a name="multimodal-and-structured-inputs"></a>
### Мультимодальные и структурированные входные данные

Помимо обычного текста, модели классификации могут оценивать структурированные записи JSON и прикреплённые медиафайлы. Для структурированной записи вызовите `ai.ClassifyJSON(value)`. Можно также добавить `.Context(value)` и `.Attach(...)` к `ai.Classify` или начать с загруженного файла через `ai.ClassifyUpload`:

```go
review, err := ai.Classify(listing.Description).
	Context(map[string]any{
		"price":           listing.Price,
		"seller_verified": seller.Verified,
	}).
	Attach(ai.FromStorage(listing.PhotoPath)).
	Boolean("matches_photo", "Does the photo match the item description?").
	Boolean("policy_violation", "Does the listing violate marketplace rules?").
	Run(r)
```

Cloudflare Clef 2 и TypeSafe Jev принимают до 32 изображений за запрос. Clef 2 принимает изображения в форматах PNG, JPEG и WebP, при этом вместе с ними нужно передать текст или структурированные данные. Модели классификации Google Gemini принимают изображения, аудио, видео и PDF.

<a name="classification-providers-and-failover"></a>
### Провайдеры классификации и переключение при сбое

Чтобы сменить провайдера или модель для любого вызова классификации, используйте `.Provider(...)` и `.Model(...)`. Вызовите `.Failover(...)` для автоматического переключения при ограничении частоты запросов или недоступности провайдера:

```go
res, err := ai.Classify(ticket.Body).
	Decide("Is this an active outage?").
	Failover(ai.Provider("laravel-cloud"), ai.Provider("gemini")).
	Timeout(5 * time.Second).
	Run(r)

direct, err := ai.Classify(ticket.Body).
	Decide("Is this an active outage?").
	Provider(ai.TypeSafe(user.TypeSafeKey)).
	Run(r)
```

<a name="events-and-tracing"></a>
## События и трассировка

Laravel отправляет типизированные [события](events.md) при каждом вызове ИИ. С их помощью можно записывать расход в log, выставлять счета клиентам и отправлять уведомления о переключении на запасного провайдера, не перегружая определения агентов:

- `ai.Prompting`, `ai.Prompted` и `ai.PromptFailed` относятся к началу, завершению и сбою каждого вызова агента или промпта. Они передают `Agent`, `Provider`, `Model`, `Usage`, `Steps`, причину остановки или `Err` и `Duration`.
- `ai.StepStarting` и `ai.StepFinished` отправляются в начале и в конце каждого шага модели.
- `ai.ToolCalling`, `ai.ToolCalled` и `ai.ToolFailed` относятся к началу, завершению и сбою каждого вызова локального инструмента. Они передают `Tool`, `CallID` и `Duration`, а при сбое ещё и `Err`.
- `ai.ProviderFailed` отправляется при ошибке вызова провайдера, в том числе перед переключением на запасного провайдера.
- `ai.ApprovalRequested` отправляется, когда выполнение запроса к агенту приостанавливается в ожидании подтверждения вызова инструмента.
- `ai.GeneratingImage`, `ai.ImageGenerated` и `ai.ImageFailed` сопровождают генерацию изображений и передают `Provider`, `Model`, `ImageCount` и `Usage` (`ImageUsage`).
- `ai.GeneratingAudio`, `ai.AudioGenerated` и `ai.AudioFailed` сопровождают генерацию аудио и передают `Provider`, `Model`, `MimeType`, `ByteLen` и `Usage`.
- `ai.GeneratingTranscription`, `ai.TranscriptionGenerated` и `ai.TranscriptionFailed` сопровождают расшифровку аудио и передают `Provider`, `Model`, `SegmentCount` и `Usage` (`TranscriptionUsage`).
- `ai.GeneratingEmbeddings`, `ai.EmbeddingsGenerated` и `ai.EmbeddingsFailed` сопровождают генерацию embedding и передают `InputCount`, `Dimensions`, `Usage`, `CacheHits` и `CacheMisses`.
- `ai.Classifying`, `ai.Classified` и `ai.ClassificationFailed` сопровождают классификацию и передают `Provider`, `Model`, `QuestionCount` и `Usage`.

Если включена [трассировка](tracing.md) OpenTelemetry, Laravel создаёт span `ai.agent.run`, `ai.step`, `ai.tool.execute`, `laravel.ai.image`, `laravel.ai.audio`, `laravel.ai.transcribe`, `ai.embed` и `laravel.ai.classify` с атрибутами `gen_ai.*`. Содержимое промптов и исходные тела ответов с ошибками в атрибуты span не попадают.

<a name="testing"></a>
## Тестирование

Подключите fake для ИИ к любому `laraveltest.Client` через пакет `aitest`. Так можно тестировать промпты, агентов, инструменты, структурированный вывод, подтверждения, потоковую передачу, изображения, аудио, расшифровку, embedding, классификацию и переключение при сбое без реальных сетевых запросов.

<a name="testing-agents"></a>
### Тестирование агентов

Добавьте подготовленные ответы через `fake.Respond(...)`, вызовите `fake.PreventStrayPrompts()`, чтобы неожиданные запросы к модели сразу приводили к ошибке, и проверьте, какие запросы получила модель. `AssertPromptedCount` считает отдельные шаги модели: если она один раз вызывает инструмент, а затем отвечает, это 2 шага:

```go
func TestTicketSummary(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.New(client).PreventStrayPrompts()

	fake.Respond(aitest.Text("Customer requested a billing receipt."))

	client.PostJSON("/tickets/42/summarize", map[string]any{
		"body": "Could you resend my invoice from March?",
	}).AssertOK().AssertJSON(map[string]any{
		"summary": "Customer requested a billing receipt.",
	})

	fake.AssertPromptedCount(1)
	fake.AssertPromptedText("resend my invoice")
}
```

Для собственных assertion передайте условие в `fake.AssertPrompted(fn)` или `fake.AssertNotPrompted(fn)`. Каждый callback получает `aitest.RecordedRequest`, в котором доступны `Agent`, `Provider`, `Request` и `LastUserText()`. Через `fake.AssertNothingPrompted()` можно также проверить, что промпты не отправлялись.

Для агентов со структурированным выводом передавайте структуру Go в `aitest.Structured(value)`:

```go
fake.Respond(aitest.Structured(TicketTriage{
	Category: "billing",
	Priority: 2,
	Summary:  "Customer requested a duplicate invoice copy.",
	Tags:     []string{"invoice"},
}))
```

<a name="scripting-multi-step-tool-runs"></a>
#### Сценарии с многошаговыми вызовами инструментов

Добавьте шаги с вызовами инструментов через `aitest.Call(toolName, args)`, а затем добавьте итоговый ответ модели. Тест выполнит настоящие обработчики инструментов на Go со всеми запросами к базе данных и проверками необходимости подтверждения:

```go
fake.Respond(
	aitest.Call("lookup_order", map[string]any{"order_id": "ord_1042"}),
	aitest.Text("Order ord_1042 shipped yesterday."),
)

res, err := agents.OrderAgent.Prompt("Where is ord_1042?").Run(client.Context())
fake.AssertToolCalled("lookup_order")
```

Используйте `fake.AssertAgentToolCalled("order-agent", "lookup_order")`, чтобы применить assertion к одному агенту. Через `aitest.Reply{}.CallWithID("call_1", "issue_refund", args)` можно задать детерминированные ID вызовов для тестирования возобновления работы после подтверждения.

<a name="faking-specific-agents-and-providers"></a>
#### Fake для отдельных агентов и провайдеров

Привяжите подготовленные ответы к выбранному агенту через `aitest.ForAgent(fake, agent, replies...)` или `fake.For("agent-name", replies...)`. Чтобы проверить переключение между провайдерами при сбое, задайте ответы для каждого через `fake.ForProvider(name, replies...)` и используйте helper для ошибок (`aitest.RateLimited()`, `aitest.Overloaded()`, `aitest.InsufficientCredits()` или `aitest.Fail(err)`):

```go
fake.ForProvider("anthropic", aitest.RateLimited())
fake.ForProvider("openai", aitest.Text("Answered by fallback provider."))

res, err := ai.Prompt("Hello").
	Failover(ai.Provider("anthropic"), ai.Provider("openai")).
	Run(client.Context())
```

Чтобы формировать ответы по входящему запросу, зарегистрируйте callback через `fake.RespondFunc`:

```go
fake.RespondFunc(func(req aitest.RecordedRequest) (aitest.Reply, error) {
	if strings.Contains(req.LastUserText(), "refund") {
		return aitest.Text("Please contact billing for refunds."), nil
	}
	return aitest.Text("How can I help?"), nil
})
```

<a name="testing-images"></a>
### Тестирование изображений

Вызовите `aitest.FakeImages(client)`, чтобы перехватывать вызовы `ai.Image` в тестах. По умолчанию каждый вызов возвращает корректное изображение PNG размером 1×1 пиксель. Обработчики, которые сохраняют или передают байты изображения, продолжат работать без обращения к реальному провайдеру:

```go
func TestPostCoverGeneration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeImages(client)

	client.PostJSON("/posts/42/cover", map[string]any{
		"prompt": "A sunrise over coastal cliffs",
	}).AssertOK()

	fake.AssertGenerated(func(req aitest.RecordedImage) bool {
		return req.Contains("sunrise") && req.IsLandscape()
	})
	fake.AssertGeneratedTimes(1)
	fake.AssertNotGenerated(func(req aitest.RecordedImage) bool {
		return req.Contains("night")
	})
}
```

Callback, переданный в `AssertGenerated`, получает `aitest.RecordedImage`. В нём доступны `Prompt`, `Size`, `Quality`, `Attachments`, `Mask`, `Provider` и `Model`, а также методы `Contains(...)`, `IsSquare()`, `IsLandscape()` и `IsPortrait()`.

Если тесту нужны конкретные байты изображения или нужно отклонять все вызовы без подготовленного ответа (отключив стандартный ответ с PNG размером 1×1), добавьте ответы через `.Respond(bytes)`, `.RespondImages(...)` или `.RespondFunc(...)` и вызовите `.PreventStray()`:

```go
fake := aitest.FakeImages(client).
	Respond([]byte("fake-png-bytes")).
	PreventStray()
```

Через `fake.AssertNothingGenerated()` можно также проверить, что изображения не генерировались.

<a name="testing-audio"></a>
### Тестирование аудио

Вызовите `aitest.FakeAudio(client)`, чтобы перехватывать вызовы `ai.Audio` в тестах. По умолчанию каждый вызов возвращает байты-заглушку с MIME-типом `audio/mpeg`. Обработчики, которые сохраняют или возвращают аудио, продолжат работать без обращения к реальному провайдеру:

```go
func TestArticleNarration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeAudio(client)

	client.PostJSON("/articles/7/narrate", map[string]any{
		"voice": "female",
	}).AssertOK()

	fake.AssertGenerated(func(req aitest.RecordedAudio) bool {
		return req.Contains("Laravel") && req.IsFemale()
	})
	fake.AssertGeneratedTimes(1)
}
```

Callback, переданный в `AssertGenerated`, получает `aitest.RecordedAudio`. В нём доступны `Text`, `Voice`, `Instructions`, `Provider` и `Model`, а также методы `Contains(...)`, `IsFemale()` и `IsMale()`.

Если тесту нужны конкретные байты аудио или нужно отклонять все вызовы без подготовленного ответа (отключив стандартный ответ-заглушку), добавьте ответы через `.Respond(bytes)`, `.RespondWithMime(bytes, mime)` или `.RespondFunc(...)` и вызовите `.PreventStray()`:

```go
fake := aitest.FakeAudio(client).
	Respond([]byte("fake-mp3-bytes")).
	PreventStray()
```

Используйте `fake.AssertNothingGenerated()`, чтобы проверить, что аудио не генерировалось, или `fake.AssertNotGenerated(...)`, чтобы проверить, что ни один вызов не соответствует условию.

<a name="testing-transcriptions"></a>
### Тестирование расшифровки аудио

Вызовите `aitest.FakeTranscriptions(client)`, чтобы перехватывать вызовы `ai.Transcribe` в тестах. По умолчанию каждый вызов возвращает текстовую заглушку, поэтому тесты не обращаются к реальному провайдеру:

```go
func TestVoiceNoteTranscription(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeTranscriptions(client)

	client.Upload("/voice-notes", nil, webtest.File{
		Field:   "recording",
		Name:    "note.wav",
		Content: []byte("RIFF....WAVE"),
	}).AssertCreated()

	fake.AssertGenerated(func(req aitest.RecordedTranscription) bool {
		return req.Language == "en" && req.IsDiarized()
	})
	fake.AssertGeneratedTimes(1)
}
```

Callback, переданный в `AssertGenerated`, получает `aitest.RecordedTranscription`. В нём доступны `Audio`, `Language`, `Diarized` (или `IsDiarized()`), `Provider` и `Model`.

Если нужен конкретный текст расшифровки, заданные фрагменты с указанием говорящих или строгая проверка вызовов, используйте `.Respond(text)`, `.RespondSegments(text, segments...)` или `.RespondFunc(...)` и добавьте `.PreventStray()`:

```go
fake := aitest.FakeTranscriptions(client).
	RespondSegments(
		"Ship the release tomorrow.",
		ai.TranscriptionSegment{
			Text:         "Ship the release tomorrow.",
			Speaker:      "Speaker 1",
			StartSeconds: 0.0,
			EndSeconds:   2.4,
		},
	).
	PreventStray()
```

Через `fake.AssertNothingGenerated()` можно также проверить, что расшифровка не запускалась, а через `fake.AssertNotGenerated(...)` — что ни один вызов не соответствует условию.

<a name="testing-embeddings"></a>
### Тестирование embedding

Вызовите `aitest.FakeEmbeddings(client)`, чтобы перехватывать `ai.Embed`, `ai.Embeddings` и запросы по сходству векторов в тестах. Fake возвращает детерминированные векторы нужной размерности и использует свой cache в памяти, поэтому тесты не обращаются к реальному провайдеру:

```go
func TestPublishingArticleGeneratesEmbedding(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeEmbeddings(client)

	client.PostJSON("/articles", map[string]any{
		"title":   "Napa Valley Guide",
		"content": "Napa Valley has great wine.",
	}).AssertCreated()

	fake.AssertGenerated(func(req aitest.RecordedEmbedding) bool {
		return req.Contains("Napa Valley") && req.Dimensions == 1536
	})
	fake.AssertGeneratedTimes(1)
	fake.AssertNotGenerated(func(req aitest.RecordedEmbedding) bool {
		return req.Contains("Other")
	})
}
```

Callback, переданный в `AssertGenerated`, получает `aitest.RecordedEmbedding`. В нём доступны `Inputs`, `Dimensions`, `Purpose`, `Provider` и `Model`, а также методы `Contains(...)` и `Texts()`. Можно также получить детерминированные единичные векторы для заполнения строк базы данных через `aitest.FakeEmbedding(1536)` или `aitest.FakeEmbeddingFor("doc-1", 1536)`, а через `fake.AssertNothingGenerated()` проверить, что embedding не генерировались.

<a name="testing-classification"></a>
### Тестирование классификации

Вызовите `aitest.FakeClassification(client)`, чтобы перехватывать вызовы классификации в тестах. Для вызовов с одним вопросом (`Decide`, `Choose` и `ChooseFrom`) передайте `bool`, вероятность типа `float64` или ключ варианта (`"shipping"`) прямо в `.Respond(...)`:

```go
func TestSpamCommentsAreHeldForModeration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeClassification(client).Respond(true)

	client.PostJSON("/comments", map[string]any{
		"body": "Free crypto giveaway, click now!",
	}).AssertCreated()

	fake.AssertClassified(func(req aitest.RecordedClassification) bool {
		return req.Contains("Free crypto")
	})
	fake.AssertClassifiedTimes(1)
}
```

Ответы на одиночные вопросы можно также вычислять во время выполнения в `.RespondFunc(...)`, возвращая любое из этих значений в сокращённой форме:

```go
fake := aitest.FakeClassification(client).RespondFunc(func(req aitest.RecordedClassification) (any, error) {
	return req.Contains("Free crypto"), nil
})
```

Callback, переданный в `AssertClassified`, получает `aitest.RecordedClassification`. В нём доступны `Input`, `Questions` (каждый элемент имеет тип `ai.Question`, а текст вопроса хранится в `Instructions`), `Provider` и `Model`, а также методы `Contains(...)`, `HasQuestion(...)` и `Question(...)`. В вызовах с одним вопросом используются ключи `"decision"` (`Decide`), `"choice"` (`Choose` и `ChooseFrom`) и `"score"` (`Rate` и `RateScale`).

Если вызов задаёт несколько вопросов или использует `ai.ClassifyAs[T]`, добавьте `.Boolean(...)`, `.Choice(...)`, `.ChoiceProbabilities(...)` и `.Score(...)` к `aitest.NewClassificationReply()`. Для ответов на одиночные вопросы используйте `.Decide(...)`, `.Choose(...)` и `.Rate(...)`. Добавьте `.PreventStray()`, чтобы отклонять неожиданные вызовы:

```go
func TestUrgentTicketsAreEscalated(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeClassification(client).
		Respond(
			aitest.NewClassificationReply().
				Boolean("is_urgent", 0.94).
				Choice("department", "shipping", 0.91).
				Score("frustration", 1.85, 0.05, 0.10, 0.85),
		).
		PreventStray()

	client.PostJSON("/tickets", map[string]any{
		"body": "My order arrived shattered and I need a replacement today.",
	}).AssertCreated()

	fake.AssertClassified(func(req aitest.RecordedClassification) bool {
		return req.Contains("shattered") && req.HasQuestion("is_urgent")
	})
	fake.AssertClassifiedTimes(1)
}
```

Если ответы не заданы, fake возвращает нейтральное значение по умолчанию для каждого типа вопроса. Вызов `fake.AssertNothingClassified()` проверяет, что вызовов классификации не было.
