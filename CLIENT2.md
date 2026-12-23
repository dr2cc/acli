# Короткий ответ

Физически `&http.Client{}` в самом репозитории **не создаётся** — там только фабрика-обёртка. **Реальный литерал** живёт в зависимости `go-gh`.

| Что                                                         | Где                                                            | Строка  |
| -------------------------------------------------------------- | ----------------------------------------------------------------- | ------------- |
| Фабрика клиента gh                               | [cli/api/http_client.go](cli/api/http_client.go) `NewHTTPClient` | 61            |
| Делегирование в go-gh                            | там же, `ghAPI.NewHTTPClient(clientOpts)`                  | 100           |
| **Буквальное создание клиента** | [go-gh/pkg/api/http_client.go](go-gh/pkg/api/http_client.go)       | **128** |
| Кто вызывает и с какими опциями      | [cli/pkg/cmd/factory/default.go](cli/pkg/cmd/factory/default.go)   | 199–312      |

```go
// go-gh/pkg/api/http_client.go:128 — вот здесь появляется http.Client
return &http.Client{Transport: transport, Timeout: opts.Timeout, CheckRedirect: opts.CheckRedirect}, nil
```

Обрати внимание: у клиента задаются ровно три поля — `Transport`, `Timeout`, `CheckRedirect`. Всё «умное» в этом коде вынесено в `Transport`.

# Пояснение от G

Под «**реальным литералом**» имеется в виду конкретная строчка кода `http.Client{...}` (составной литерал структуры), которая физически выделяет память под новый объект клиента.
В Go составной литерал (composite literal) — это синтаксис создания экземпляра структуры напрямую через фигурные скобки, например:

```go
client := &http.Client{
    Transport: ...,
    Timeout:   ...,
}
```


Как это устроено в связке cli/cli и go-gh

Если поискать по коду самого репозитория cli/cli (например, в api/http_client.go), вы не найдёте там конструкцию `&http.Client{...}`:

1. Внутри cli/cli функция NewHTTPClient лишь собирает настройки (заголовки, логирование, кэш, авторизацию) и передаёт их в функцию api.NewHTTPClient(...) из внешней библиотеки cli/go-gh.
2. Внутри go-gh (в пакете pkg/api) уже написан сам составной литерал &http.Client{Transport: ...} — то есть место, где Go действительно инициализирует структуру http.Client из стандартной библиотеки и возвращает указатель на неё.

Таким образом, фраза означает: «В коде самого CLI клиент не конструируется напрямую через `http.Client{}`, его фактическое создание спрятано внутри подключённой библиотеки `go-gh`».

# Литералы вообще и составной литерал в GO
**Литерал** — это фиксированное значение, записанное прямо в исходном коде программы (например, 42, "Привет" или true). По сути это безымянная константа: компилятор или интерпретатор сразу видит само значение и его тип, не обращаясь к переменной.

Основные виды литералов

• Числовые: целые (42, 0xFF, 0b1010), с плавающей точкой (3.14, 2.5e-3), иногда комплексные (3 + 4j в Python).
• Строковые и символьные: "текст", 'A', а также сырые (r"C:\path"), многострочные ("""...""") и шаблонные/интерполируемые (f"{x}", `${x}`).
• Логические: true / false (в Python — True / False).
• Пустые / нулевые: null, nullptr, None.
• Коллекций и структур: массивы/списки ([1, 2, 3]), объекты/словари ({"name": "Ann"}), множества.

Примеры использования

```js
const age = 25;              // 25 — числовой литерал
const greeting = "Привет";   // "Привет" — строковый литерал
const isAdmin = false;       // false — логический литерал
const user = { role: "guest" }; // объектный литерал
```

Чем отличается от переменной и константы

• Переменная — это имя для области памяти, значение которой может меняться во время работы программы.
• Константа — именованная сущность, которую запрещено переназначать (const MAX_USERS = 100).
• Литерал — само значение без имени (100). В коде его часто называют синонимом «безымянная константа», а разбросанные по логике числа и строки вроде 86400 или "admin" — «магическими константами».

**Составной литерал** (composite literal) в Go — это тот же принцип «записать значение прямо в коде без вызова конструктора», но не для примитива вроде числа или строки, а сразу для целой структуры данных (struct, slice, array или map).
Если обычный литерал описывает одно простое значение (42, "hi"), то составной позволяет прямо в коде собрать «пакет» значений, указав их тип и содержимое в фигурных скобках: Тип{...}.

Как это выглядит на практике

```go
// Обычный (базовый) литерал — одно простое значение
port := 8080

// Составной литерал структуры — описываем поля прямо на месте
client := http.Client{
    Timeout: 5 * time.Second,
}

// Составной литерал среза (slice)
ports := []int{80, 443, 8080}

// Составной литерал мапы (map)
headers := map[string]string{
    "Accept": "application/json",
}
```

В чем суть и зачем он нужен в Go

• Нет отдельных конструкторов: В Go нет классов и синтаксиса new Class(...) с перегрузкой параметров. Составной литерал — это стандартный способ создать и сразу проинициализировать сложный объект в одном выражении.
• Пустой литерал (Тип{}): Запись вроде http.Client{} — это тоже составной литерал. Она означает «создать значение этого типа со всеми полями по умолчанию (zero values)».
• Комбинация с взятием адреса (&Тип{...}): В Go часто пишут &http.Client{Timeout: ...}. Здесь http.Client{...} — это сам составной литерал (создание значения), а оператор & сразу берет указатель на него в памяти. В спецификации языка для этого есть отдельное удобство: &T{...} выделяет память и возвращает указатель на нее в одно действие.
• Отличие от new(T): Выражение new(http.Client) тоже вернет указатель на пустую структуру, но через составной литерал &http.Client{...} можно сразу задать нужные поля, поэтому на практике используют почти всегда именно его.

# Разница между именованной и позиционной инициализацией полей в литералах структур
Именованная инициализация задает значения по именам полей (Field: value), а позиционная — строго по порядку их объявления в структуре (value1, value2) без указания имен.
В Go идиоматичным и безопасным стандартом считается именованная инициализация (ее даже принудительно проверяет стандартный линтер go vet для структур из чужих пакетов).

Сравнение подходов


Критерий	Именованная (Key: Value)	Позиционная (Value1, Value2)
Порядок полей
	Любой	Строго как в объявлении struct
Пропуск полей
	Можно указать только нужные (остальные получат zero value)	Нельзя: нужно передать значения для всех полей без исключения
Устойчивость к изменениям
	Добавление нового поля в структуру не сломает старый код	Добавление любого поля или смена их порядка вызовет ошибку компиляции
Неэкспортируемые поля
	Нельзя задать из другого пакета	Тоже нельзя (компилятор запретит позиционный литерал, если есть приватные поля)
Читаемость
	Сразу видно, что означает каждое значение	Приходится смотреть определение структуры


Пример в коде

```go
type ServerConfig struct {
    Host    string
    Port    int
    Timeout time.Duration
}

// 1. Именованная инициализация (рекомендуется)
// Порядок не важен, Timeout можно опустить (будет 0)
cfg1 := ServerConfig{
    Port: 8080,
    Host: "localhost",
}

// 2. Позиционная инициализация
// Обязаны указать все 3 поля в точном порядке
cfg2 := ServerConfig{"localhost", 8080, 5 * time.Second}
```

Где позиционная инициализация все-таки уместна

Она встречается только в маленьких локальных структурах (например, внутри *_test.go для table-driven тестов), где поля очевидны из контекста и структура никуда не экспортируется:
```go
tests := []struct {
    input string
    want  int
}{
    {"42", 42},
    {"0", 0},
}
```
Но даже в тестах при наличии 3 и более полей обычно переходят на именованную запись. Важное правило компилятора Go: смешивать оба стиля в одном литерале запрещено — либо все поля с именами, либо ни одного.

# Три слоя создания

**Слой 1 — фабрика команд** ([factory/default.go:199](cli/pkg/cmd/factory/default.go)). Клиент создаётся лениво, функцией, и его делают **четыре разных** — под четыре разных назначения:

```go
f.HttpClient         = HttpClientFunc(...)          // основной, аутентифицированный
f.PlainHttpClient    = plainHttpClientFunc(...)     // без auth-заголовков
f.OAuthAppHttpClient = oauthAppHttpClientFunc(...)  // exchange кода на токен
f.ExternalHttpClient = externalHttpClientFunc(...)  // не-GitHub хосты
// + tokenRefresherHttpClientFunc — отдельный клиент для обновления токена
```

**Слой 2 — `api.NewHTTPClient`** ([api/http_client.go:61](cli/api/http_client.go)). Собирает `ClientOptions`, дергает go-gh, а потом **наращивает транспорт поверх готового клиента**:

```go
client, err := ghAPI.NewHTTPClient(clientOpts)   // :100

if opts.RefreshingConfig != nil {                // :105
    client.Transport = AddAuthTokenHeaderWithRefresh(client.Transport, opts.RefreshingConfig)
} else if opts.Config != nil {
    client.Transport = AddAuthTokenHeader(client.Transport, opts.Config)
}
if opts.TelemetryDisabler != nil {               // :111
    client.Transport = telemetryDisablerTransport{...}
}
```

А в фабрике сверху навешивается ещё один слой ([default.go:217](cli/pkg/cmd/factory/default.go)):

```go
client.Transport = api.ExtractHeader("X-GitHub-SSO", &ssoHeader)(client.Transport)
```

**Слой 3 — go-gh** ([http_client.go:54](go-gh/pkg/api/http_client.go)) — здесь из `http.DefaultTransport` строится конвейер, и только в конце возвращается клиент.

# Транспортный стек — главная тонкость этого примера

Порядок обёрток и есть вся архитектура. Снаружи внутрь для типичного `gh api`:

```
headerRoundTripper(cli: ExtractHeader SSO → auth+refresh → telemetryDisabler)
  └ httpretty.Logger        (GH_DEBUG=api)
      └ cache.RoundTripper  (дисковый кэш, TTL по умолчанию 24h)
          └ sanitizerRoundTripper (ASCII-санитайзер JSON)
              └ http.DefaultTransport | unix-socket Transport
```

Базовый транспорт выбирается в go-gh ([http_client.go:68](go-gh/pkg/api/http_client.go)):

```go
transport := http.DefaultTransport
if opts.UnixDomainSocket != "" {
    transport = newUnixDomainSocketRoundTripper(opts.UnixDomainSocket) // свой DialContext + DisableKeepAlives
}
if opts.Transport != nil {
    transport = opts.Transport // явный транспорт выигрывает у всех
}
```

Что из этого следует для практики:

- **Авторизация — это транспорт, а не клиент.** Токен подставляется в `RoundTrip`, а не в `client.Do`, поэтому он резолвится *на каждый запрос* и по *фактическому хосту запроса*. Отсюда фокус в [api/http_client.go:66-73](cli/api/http_client.go):

```go
// Provide invalid host, and token values so gh.HTTPClient will not automatically resolve them.
// The real host and token are inserted at request time.
clientOpts := ghAPI.ClientOptions{ Host: "none", AuthToken: "none", LogIgnoreEnv: true, ... }
```

Пустой/фиктивный токен на этапе создания — осознанный приём, чтобы библиотека не «подхватила» креды из конфига молча.

- **Заголовки не перетираются.** Каждый ранд-триппер начинается с проверки `if req.Header.Get(name) == "" { ... }` ([http_client.go:211](cli/api/http_client.go), [:281](cli/api/http_client.go), go-gh `headerRoundTripper:230`). Явный заголовок запроса всегда важнее дефолта транспорта — стандартная диспетчеризация «кто ближе к запросу, тот прав».
- **Токен не уезжает на чужой хост при редиректе** ([api/http_client.go:285-294](cli/api/http_client.go)):

```go
var redirectHostnameChange bool
if req.Response != nil && req.Response.Request != nil {
    redirectHostnameChange = getHostname(req) != getHostname(req.Response.Request)
}
if redirectHostnameChange {
    return rt.RoundTrip(req) // не добавляем Authorization
}
```

Приём: в `req.Response.Request` лежит исходный запрос цепочки редиректов — единственный способ отличить «первый запрос» от «редиректа на другой домен». Дублируется защитой и в go-gh ([http_client.go:216-235](go-gh/pkg/api/http_client.go): токен льётся только на `isSameDomain(host)` или ровно `apiHost`).

- **`funcTripper` — минимальная реализация интерфейса** ([api/http_client.go:322](cli/api/http_client.go)): структура с одним полем-функцией вместо именованного типа под каждый middleware. Дешёвый идиоматичный способ писать middleware.
- **Из ответных заголовков достают данные через транспорт** — `ExtractHeader` ([api/http_client.go:308](cli/api/http_client.go)) возвращает `func(RoundTripper) RoundTripper`, пишет `X-GitHub-SSO` в захваченный `*string`. Так обходят то, что `Do` не даёт «посмотреть» на ответ по дороге.

# Таймауты: их почти нет на клиенте

`ClientOptions.Timeout` в go-gh документирован как «Default is no timeout» ([client_options.go:88](go-gh/pkg/api/client_options.go)), и основной клиент gh таймаут **не задаёт** — время жизни запроса режут через `context`:

```go
// internal/featuredetection/feature_detection.go:625,642
const eventsFeatureDetectionTimeout = 3 * time.Second
ctx, cancel := context.WithTimeout(context.Background(), eventsFeatureDetectionTimeout)
```

И отдельная жемужина — [internal/authflow/refresh.go:87-97](cli/internal/authflow/refresh.go):

```go
func (r *TokenRefresher) exchangeClient() *http.Client {
    client := &http.Client{}
    if r.httpClient != nil {
        copied := *r.httpClient      // копия, чтобы лимит не «протёк» другим пользователям клиента
        client = &copied
    }
    if client.Timeout == 0 || client.Timeout > refreshExchangeTimeout {
        client.Timeout = refreshExchangeTimeout
    }
    return client
}
```

Здесь одновременно: копирование клиента **до** первого использования (копировать уже работавший `http.Client` — плохая идея), потолок таймаута вместо доверия внешнему значению, и `&http.Client{}` как fallback с дефолтным транспортом.

# Редиректы: `WithoutFollowingRedirects`

В [api/client.go:84](cli/api/client.go) объясняется, зачем это вообще нужно: Go при следовании 301/302/303 превращает не-GET (в т.ч. DELETE) в GET — «успешный» ответ при фактически несделанном удалении. Реализация — `CheckRedirect` на клиенте, которого по факту нет ([client.go:227](cli/api/client.go)):

```go
clientOpts.CheckRedirect = func(req *http.Request, via []*http.Request) error {
    return http.ErrUseLastResponse
}
```

И ключевое следствие, о котором прямо говорит godoc `DoRequest` ([client.go:245-256](cli/api/client.go)): `api.Client` при каждом вызове **пересоздаёт клиент из одного лишь `Transport`** (`clientOptions(hostname, c.http.Transport)`, [:414](cli/api/client.go)), поэтому `Timeout` и `CheckRedirect`, выставленные на клиенте, переданном в `NewClientFromHTTP`, **теряются** — выживают только у запросов, отправленных через `DoRequest` (`c.http.Do(req)`). Это самый дорогой урок примера: обёртка, сохраняющая только транспорт, незаметно сбрасывает остальные настройки клиента.

# Где ещё `&http.Client{}` создаётся напрямую (вне тестов)

- [internal/authflow/refresh.go:88](cli/internal/authflow/refresh.go) — fallback для token exchange
- [pkg/cmd/send-telemetry/send_telemetry.go:77](cli/pkg/cmd/send-telemetry/send_telemetry.go) — свой транспорт с unix-socket `DialContext` (строки 124–133), отдельный от основного стека
- [script/ghmock/schemafiles.go:50](cli/script/ghmock/schemafiles.go) — `&http.Client{Timeout: 5 * time.Minute}` для скачивания схем
- [internal/codespaces/connection/tunnels_api_server_mock.go:218](cli/internal/codespaces/connection/tunnels_api_server_mock.go) — мок

Остальные сотни вхождений — `*_test.go`, где клиент собирают с `httptest`-регистратором в `Transport`.

# Что почитать дальше по этой же нитке

1. [cli/api/http_client_test.go](cli/api/http_client_test.go) — там зафиксированы ожидания по каждому слою: порядок заголовков, «не перетирать уже выставленный», поведение при редиректе на другой хост, `TestNewHTTPClient`, `TestNewExternalHTTPClient`.
2. [go-gh/pkg/api/cache.go](go-gh/pkg/api/cache.go) — как устроен кэш-транспорт (заголовок `X-GH-CACHE-TTL`, почему 403 кэшируются только явно — см. `NewCachedHTTPClientWithStatuses`, [api/http_client.go:195](cli/api/http_client.go)).
3. [go-gh/pkg/api/rest_client.go](go-gh/pkg/api/rest_client.go) и `graphql_client.go` — второй слой: туда попадают `Transport` из `clientOptions()` и теряются поля клиента.
4. [cli/api/queries_repo.go](cli/api/queries_repo.go) — как всё это выглядит в вызовах реального кода.

Сверил: все 28 цитируемых строк сверены по факту в файлах склонированных репозиториев (`go-gh/pkg/api/http_client.go:128,68,78,87,117,126,84`; `cli/api/http_client.go:61,100,105-108,112,195,285,308,322`; `cli/pkg/cmd/factory/default.go:199,217,247,304`; `cli/api/client.go:31,84,227,228,414`; `cli/internal/authflow/refresh.go:88`; `cli/pkg/cmd/send-telemetry/send_telemetry.go:77`; `cli/script/ghmock/schemafiles.go:50`; `cli/internal/featuredetection/feature_detection.go:642`) — единственный «FAIL» оказался ошибкой самой проверки (подстрока вызова `AddAuthTokenHeaderWithRefresh` искалась на строке 105, а он на 106, при том что в ответе блок приведён верно: 105 `if`, 106 вызов); список мест вне тестов, где создаётся `&http.Client{}`, получен перебором всех `*.go` и совпал с названными четырьмя; полей `Timeout` в `cli/api/http_client.go` действительно 0 совпадений; пин `go-gh/v2 v2.17.1`, коммит `6fa5b58` от 2026-12-21 и все пять рекомендованных к чтению файлов существуют.
