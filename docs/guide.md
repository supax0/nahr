# Nahr guide

The full reference for Nahr's packages. The [README](../README.md) covers
installation, the examples and the project layout.

Most snippets use the Arabic names. Every public name has an English twin
(`نهر.توجيه` / `nahr.routing`, `جلب` / `get`), and both can be mixed in one
program.

## Contents

- [Packages](#packages)
- [Routing](#routing)
- [Configuration as data](#configuration-as-data)
- [Thread safety](#thread-safety)
- [Typed handlers](#typed-handlers)
- [Decorators](#decorators)
- [Middleware](#middleware)
- [Errors as JSON, request IDs](#errors-as-json-request-ids)
- [Rate limiting](#rate-limiting)
- [Behind a reverse proxy](#behind-a-reverse-proxy)
- [Cookies and sessions](#cookies-and-sessions)
- [Metrics and traces](#metrics-and-traces)
- [JSON](#json)
- [Derived JSON](#derived-json)
- [HTML templates](#html-templates)
- [Static files](#static-files)
- [Files](#files)
- [Files in the binary](#files-in-the-binary)
- [WebSocket and SSE](#websocket-and-sse)
- [OpenAPI](#openapi)
- [Serving: threads, HTTPS, HTTP/2](#serving-threads-https-http2)
- [Diagnostics](#diagnostics)
- [Building](#building)

## Packages

| English | Arabic | Contents |
|---|---|---|
| `nahr.routing` | `نهر.توجيه` | router, method helpers, global middleware, merge/nest, files of a directory, trusted proxies |
| `nahr.handler` | `نهر.معالجة` | handler type and adapters, extractor-driven handlers |
| `nahr.extract` | `نهر.استخراج` | path, query, header, body, bearer, multipart extractors |
| `nahr.response` | `نهر.ردود` | response type, headers, results, files |
| `nahr.body` | `نهر.جسم` | text/HTML/bytes/empty/redirect responses |
| `nahr.middleware` | `نهر.وسطاء` | route middleware, CORS, CSRF, security headers, compression, body limit, bearer, metrics and traces, observer |
| `nahr.json` / `nahr.form` | `نهر.جسون` / `نهر.نموذج` | typed JSON and form extraction |
| `nahr.extension` | `نهر.سياق` | request-local context attributes |
| `nahr.cookies` / `nahr.session` | `نهر.كعكات` / `نهر.جلسات` | cookies, signed and encrypted cookies; sessions |
| `nahr.validation` | `نهر.تحقق` | validation helpers and validated extractors |
| `nahr.openapi` | `نهر.توثيق` | OpenAPI 3.2.0 model, documented routes, schemas from types, JSON, docs page |
| `nahr.sse` | `نهر.أحداث` | SSE event encoding, buffered event-stream responses |
| `nahr.websocket` | `نهر.مقبس_ويب` | the RFC 6455 opening handshake; live connections are in `nahr.live` |
| `nahr.template` | `نهر.قوالب` | HTML templates (Jinja syntax) with auto-escaping |
| `nahr.log` | `نهر.سجلات` | uvicorn-style diagnostics: levels, colors, access lines |
| `nahr.live` | `نهر.مباشر` | live WebSocket connections and streamed responses |
| `nahr.serve` | `نهر.تشغيل` | serving over the `http` package, graceful shutdown, capabilities |
| `nahr.error_handling` | `نهر.أخطاء` | application error conversion |
| `nahr.testing` | `نهر.اختبار` | in-process requests, no sockets |

## Routing

GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, CONNECT and TRACE helpers. A HEAD
request falls back to the GET route, and a 405 lists `HEAD` next to `GET`.
`ادمج` (merge) and `اربط` (nest) copy routes atomically: a conflict leaves the
router unchanged. Nesting `"/"` under `"/api"` serves `"/api"`.

## Configuration as data

Nahr keeps configuration in records rather than in closures, so every handler
and middleware is cheap to copy between threads.

- A **handler** (`معالج<S>`) is a record: a run function plus a vector of text
  arguments. `من_دالة(f)` wraps the canonical
  `f(&S, &طلب, &معاملات_مسار): استجابة`; `من_بسيط`, `من_حالة`, `من_طلب`,
  `من_مسار` and `من_سياق` adapt simpler shapes. The context of `من_سياق`
  borrows the request and its parameters; only the attributes are owned.
- An **extractor** (`مستخرج<S, T>`) is the same kind of record. A parameter or
  header name is the extractor's argument, not a captured value.
  `مع_استخراج`, `مع_استخراجين` and `مع_ثلاثة_استخراجات` concatenate the
  extractors' arguments and hand each extractor its offset.
- **Middleware** is also a record. Global middleware (`وسيط<S>`) receives
  `&التالي<S>` and continues with `تابع(التالي, الطلب)`; route middleware
  (`وسيط_مسار<S>`) receives `&التالي_مسار<S>` and continues with
  `تابع_مسار`. `وسيط_من_دالة` and `وسيط_مسار_من_دالة` wrap plain functions;
  `وسيط_بمعطيات` builds configured middleware.
- The **router** owns every route's handler. The closure it registers with
  the `http` package captures only the route's index.

Function values (decoders, validators, loaders, observers) are plain, so
extractors and middleware built from them work as before.

## Thread safety

The servers run handlers on several threads, so the application state and
every function the router keeps must be safe to share, as in axum
(`S: Clone + Send + Sync + 'static`):

- The state type `S` of `موجه<S>` must be `إرسال + تزامن + مستقل`
  (`Send + Sync + Detached`). Numbers, text, vectors, records of them,
  `مشترك<T>` and `قفل<T>` of such types qualify; a raw pointer or a plain
  function value in the state does not. The compiler names the field that
  breaks it.
- Every function type Nahr stores (`دالة_معالج<S>`, `دالة_وسيط<S>`,
  `دالة_مقبس<S>`, ...) carries `+ إرسال + تزامن + مستقل`. A named function
  always converts to it; a closure converts when everything it captures does.
- A record copied by value, or cloned with `استنسخ`, needs
  `@@اشتق(نسخ، استنساخ)` or `@@اشتق(استنساخ)` (`@@derive(Copy, Clone)`).

## Typed handlers

Extractors are ordinary typed functions. They produce the value a handler
needs, or the HTTP response that ends the request before the handler runs.

```sultan
من نهر.معالجة استورد مع_استخراجين;
من نهر.استخراج استورد
    مستخرج,
    استخرج_معامل_مسار_طبيعي,
    استخرج_معامل_استعلام_مطلوب;

ليكن id: نص = «id»;
ليكن q: نص = «q»;
ليكن المعرف: مستخرج<عدد, طبيعي> = استخرج_معامل_مسار_طبيعي(&id);
ليكن البحث: مستخرج<عدد, نص> = استخرج_معامل_استعلام_مطلوب(&q);
ليكن المعالج: معالج<عدد> = مع_استخراجين(المعرف, البحث, ابحث_عن_مستخدم);
```

Bind extractors with their types, as above. SultanC infers a generic call's
type arguments from its own arguments or from a typed binding, not from an
enclosing call, so `مع_استخراجين(استخرج_…(&id), …)` written inline does not
type-check.

Path parameters are percent-decoded and checked as UTF-8
(`/users/%D8%B9%D9%84%D9%8A` gives `علي`); `معامل_مسار_خام` returns the raw
segment. Query values are decoded by the `http` package. A missing or unexpected
Content-Type on JSON, form and multipart bodies is 415, other body failures
are 400, and oversized multipart bodies are 413.

## Decorators

SultanC decorators wrap a function, so Nahr's handler decorators protect,
limit, compress or observe one handler wherever it is registered:

```sultan
@مضغوط
@محمي(رمز_مقبول)
عرف التقرير(الحالة: &عدد, الطلب: &طلب, المعاملات: &معاملات_مسار): استجابة { … }
```

```sultan
@gzipped
@protected(token_ok)
def report(state: &int, req: &request, params: &path_params): response { … }
```

| Arabic | English | Effect |
|---|---|---|
| `@محمي(مدقق)` | `@protected(validator)` | bearer token required, 401 otherwise |
| `@بحد_جسم(حد)` | `@body_limited(limit)` | 413 above the limit |
| `@مضغوط` | `@gzipped` | gzip the reply (1 KiB or more) |
| `@مراقب(دالة)` | `@observed(fn)` | call fn with the request and reply |

They apply to the canonical handler shape (state, request, path parameters)
and stack from the declaration outwards: in the example, the token is checked
first and the reply is then compressed.

### Routes on the function (`@@`)

Definition-time decorators (`@@`) run once before `main`, so a route can be
declared on its handler, as FastAPI's `@app.get`:

```sultan
@@مسار_جلب(«/users/{id}»)
عرف مستخدم(الطلب: &طلب, المعاملات: &معاملات_مسار): استجابة { … }
```

```sultan
@@get_route("/users/{id}")
def user(req: &request, params: &path_params): response { … }
```

Then `أضف_المسارات_المزخرفة(&متغير الموجه)` / `add_decorated_routes(&mutable app)`
registers them in declaration order. Also `@@مسار_إرسال` / `@@post_route`, PUT,
PATCH, DELETE, and `@@مسار(«METHOD», «/path»)` / `@@route`. A decorator can't be
generic, so these handlers take the request and its path parameters but not
the router's state; handlers that need the state are registered with
`جلب`/`get`.

## Middleware

```sultan
استخدم_وسيطا(&متغير الموجه, الوسيط);              // global, registration order
ليكن _عدد: طبيعي = استخدم_وسيطا_للمسارات(&متغير الموجه, &الحماية);
```

Route middleware wraps the routes registered so far (as axum's
`route_layer`), so register the protected routes first.

- **CORS** (`سياسة_الأصول`): an origin allow-list or `*`; returns an error
  for `*` with credentials, as an origin or in the lists of methods, headers
  and exposed headers, where a browser would read it as a name. Reflected
  origins add `Vary: Origin`; preflights answer 204 with methods, headers and
  `Access-Control-Max-Age`.
- **gzip** (`ضغط`): honours `q=0`, `*`, `x-gzip`, and every Accept-Encoding line; skips
  HEAD, 1xx/204/206/304, `Cache-Control: no-transform`, encoded and
  already-compressed media; adds to `Vary` without dropping other entries,
  and weakens strong ETags.
- **zstd** (`ضغط_بترميزات` / `compression_with`): the same, with the codings
  you list. `ضغط_بترميزات(1024, [ترميز_ضغط.زد_ستد(), ترميز_ضغط.جي_زيب()])` /
  `compression_with(1024, [compression_coding.zstd(), compression_coding.gzip()])`
  sends what the client gives the highest weight in `Accept-Encoding`, and the
  first of the list when the weights are equal. `ضغط` stays gzip only.
- **CSRF** (`منع_تزوير_الطلبات` / `csrf_protection`): a request that can
  change something (any method but GET, HEAD, OPTIONS) is answered 403 when a
  browser sent it from another site, by `Sec-Fetch-Site` or, in browsers
  without it, by comparing `Origin` with `Host`. No token is needed in forms. It takes the
  origins to trust besides the server's own (`https://admin.example.com`);
  requests without either header, as from curl, pass.
- **Security headers** (`رؤوس_الأمان` / `security_headers`): adds
  `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and
  `Cross-Origin-Opener-Policy` from `رؤوس_أمان_افتراضية` /
  `default_security_headers`, and never replaces a header that the handler
  set. `سياسة_المحتوى` is the Content-Security-Policy, empty by default. HSTS
  is off until `ثواني_النقل_الآمن` is set, and is sent over https alone.
- **Body limit** (`حد_الجسم`): 413 above the limit. The server has already read the
  body by then, so lower the server's own limit in `إعداد` to bound memory.
- **Bearer** (`يتطلب_حاملا`, `استخرج_رمز_حامل`): case-insensitive scheme,
  RFC 6750 token syntax, and `error="invalid_request"` / `"invalid_token"`
  challenges.

## Errors as JSON, request IDs

- `أخطاء_جسون` / `json_errors` turns every text/plain error response,
  including 404/405 from routing and extractor rejections, into
  `{"error":{"status":404,"message":"Not Found"}}`, keeping headers such as
  `Allow` and `WWW-Authenticate`. Register it first so it sees every response.
- `حول_الأخطاء` / `map_errors` calls your own function on every response with
  status 400 or above.
- `معرف_الطلب` / `request_id` keeps a usable incoming `X-Request-Id` or
  generates a random UUID (version 4), gives it to the handler on the request,
  and returns it on the response. The IDs are for tracing: a client can send its
  own, so don't use them as tokens.

## Rate limiting

```sultan
ليكن المفتاح: مفتاح_معدل<عدد> = مفتاح_بالرأس(&«x-api-key»);
ليكن الحد: وسيط<عدد> = حد_المعدل(100, 60, المفتاح);   // 100 per minute per key
استخدم_وسيطا(&متغير الموجه, الحد);
```

Fixed windows. Over the limit, a request gets 429 with `Retry-After`. The
counters live in the middleware and are shared by all worker threads.
`مفتاح_بالعنوان` / `client_address_key` gives one budget per client IP
address; `مفتاح_عام` / `global_key` one budget for every request;
`مفتاح_بالرأس` / `header_key` one per header value (an API key). Behind a
reverse proxy every request comes from the proxy: name it with `ثق_بالوكلاء`
(next section), and `مفتاح_بالعنوان` counts the clients behind it. Don't key on
x-forwarded-for: proxies append to the value the client sent, so a client could
take a new budget with every request.

## Behind a reverse proxy

```sultan
ليكن الوكلاء: متجه نص = [«10.0.0.0/8», «::1»];
طابق ثق_بالوكلاء(&متغير الموجه, &الوكلاء) مع
| نتيجة.فشل(_) -> { أرجع 1; }     // not an address or a range
| نتيجة.نجح(_) -> { };
```

`ثق_بالوكلاء` / `trust_proxies` names the proxies in front of the server, as
addresses or CIDR ranges; none are trusted by default. For a request from one
of them, `X-Forwarded-For` is read from its end, past the trusted addresses,
and the first other one is the client: handlers, rate limits, traces and the
access log see it as the remote address. `X-Forwarded-Proto` tells whether the
client used https (`طلب_آمن` / `is_secure_request` in a middleware). From any
other address both headers are ignored. The `Forwarded` header (RFC 7239) and
`X-Forwarded-Host` are not read.

## Cookies and sessions

A key ring signs and encrypts. Each secret has 32 bytes or more; the first one
writes and the others only read, so a new secret goes in front of the old one
and the old one leaves when its cookies have expired. A missing or short
secret is an error when the ring is made. `أنشئ_سرا_عشوائيا` /
`new_random_secret` gives a new secret to keep in the configuration.

| Arabic | English | |
|---|---|---|
| `أنشئ_حلقة_مفاتيح(&الأسرار)` | `new_key_ring` | the key ring |
| `عين_كعكة_موقعة`, `كعكة_موقعة` | `set_signed_cookie`, `signed_cookie` | the client can read the value, not change it (HMAC-SHA256) |
| `عين_كعكة_مشفرة`, `كعكة_مشفرة` | `set_encrypted_cookie`, `encrypted_cookie` | the client can do neither (ChaCha20-Poly1305) |

A value belongs to its cookie's name and carries the time it was written;
reading takes the longest age accepted, in seconds (0: any). A cookie over
4096 bytes, which browsers may drop, is an error. A cookie that was changed,
is too old or comes from another key reads as no cookie.

Sessions are built on the same rings:

```sultan
from nahr.session import
    session_manager, new_session_manager, default_session_manager_config, memory_session_store,
    session, open_session, session_get, session_set, renew_session, end_session, save_session;

let sessions: session_manager = new_session_manager(default_session_manager_config(), memory_session_store());

def login(state: &app, req: &request, _params: &path_params): response {
    let current: mutable session;
    match open_session(&(*state).sessions, req) with
    | result.ok(opened) -> { current := opened; }
    | result.err(_) -> { return text_response(503, &"Try again later"); };
    renew_session(&mutable current);                    // a new ID at login
    session_set(&mutable current, &"user", &"42");
    let answer: mutable response = text_response(200, &"Welcome");
    match save_session(&(*state).sessions, &current, &mutable answer) with
    | result.ok(_) -> { return answer; }
    | result.err(_) -> { return text_response(503, &"Try again later"); };
}
```

- `أنشئ_مدير_جلسات` / `new_session_manager` keeps the values in a store and
  only a random ID in the cookie. `مخزن_في_الذاكرة` / `memory_session_store`
  is for one process; for a database, fill `مخزن_جلسات` / `session_store`
  with functions that load, save and delete.
- `أنشئ_مدير_جلسات_في_الكعكة` / `new_cookie_session_manager` keeps everything
  in an encrypted cookie. It needs no store, holds less than 4096 bytes, and
  the server cannot end such a session before it expires: a copy of the cookie
  stays valid.
- `جدد_معرف_الجلسة` / `renew_session` at login and at every change of rights,
  so that an ID planted before the login is worth nothing (session fixation).
  `أنه_الجلسة` / `end_session` logs out. Nothing is written before
  `احفظ_الجلسة` / `save_session`.
- The cookie is `nahr_session`, `Secure`, `HttpOnly` and `SameSite=Lax`, for
  two weeks. Clear `الكعكة.آمنة` to try it over plain http.

## Metrics and traces

```sultan
طابق أنشئ_مقاييس_الطلبات() مع
| نتيجة.فشل(_) -> { أرجع 1; }
| نتيجة.نجح(المقاييس) -> {
    استخدم_وسيطا(&متغير الموجه, قس_الطلبات(&المقاييس));
    ليكن _م: نتيجة طبيعي, خطأ_توجيه = سجل_مسار_المقاييس(&متغير الموجه, &«/metrics», &المقاييس);
};
استخدم_وسيطا(&متغير الموجه, تتبع_الطلبات(امتدادات_إلى_الخطأ()));
```

- **Metrics** (`أنشئ_مقاييس_الطلبات` / `new_request_metrics`, `قس_الطلبات` /
  `measure_requests`, `سجل_مسار_المقاييس` / `metrics_route`):
  `http_server_request_duration_seconds`, a histogram by method, scheme, route
  and status, and `http_server_active_requests`, in the text format that
  Prometheus reads. The names are those of the OpenTelemetry conventions. The
  route is its pattern (`/users/{id}`), empty when none matches, and an unknown
  method is `_OTHER`, so clients cannot add series at will. The duration of a
  live connection is the time to its head. Keep `/metrics` from the public.
  Add your own metrics to the registry of the `log` package in the field
  `السجل`.
- **Traces** (`تتبع_الطلبات` / `trace_requests`): every request gets a server
  span in the trace of its `traceparent` header (W3C Trace Context), or in a new
  one. The handler's request carries a `traceparent` of that span: send it on
  with the calls you make. Each ended span goes to your function as one line of
  JSON; `امتدادات_إلى_الخطأ` / `spans_to_stderr` writes it to standard error. A
  trace that its caller does not record is passed on and not exported. The
  span has the path without the query, which can hold secrets.
- On a server that the public reaches directly, clear `واصل_سياق_الطلب` with
  `تتبع_الطلبات_بإعداد` / `trace_requests_with`, so that clients do not choose
  the trace of their requests.
- `مسار_الطلب` / `matched_path` gives your own middleware the pattern of the
  route that will answer.

## JSON

`nahr.json` reads JSON bodies through your decoder (`استخرج_جسونا`) and writes
JSON with a streaming writer that inserts commas and escapes strings:

```sultan
بنية مستخدم { الاسم: نص, العمر: عدد }

عرف رمز_مستخدم(المستخدم: &مستخدم, الكاتب: &متغير كاتب_جسون): فراغ {
    ابدأ_كائنا(الكاتب);
    اكتب_حقلا_نصيا(الكاتب, &الاسم_مفتاح, &(*المستخدم).الاسم);
    اكتب_حقلا_عدديا(الكاتب, &العمر_مفتاح, (*المستخدم).العمر);
    أنه_كائنا(الكاتب);
}

أرجع رد_جسون_بـ(200, &المستخدم, رمز_مستخدم);
```

`اكتب_مصفوفة_بـ` writes vectors with the same encoder. A writer used wrongly
(unbalanced containers, a value where a key belongs, invalid UTF-8) answers
500 rather than sending broken JSON. `وثيقة_جسون_إلى_نص` and `رد_جسون`
serialize the documents of the `json` package.

## Derived JSON

`@@derive(Json)` / `@@اشتق(جسون)`, from the `json` package, generates
`to_json__T` and `from_json__T` for a type. Nahr puts them on requests and
responses:

```sultan
import json.derive;

@@derive(Json)
struct item { name: string, price: int, tags: vector string, note: option string }

match read_json_with(req, from_json__item) with
| result.ok(value) -> { return json_response_of(201, &value, to_json__item); }
| result.err(rejection) -> { return rejection; };
```

A Content-Type other than `application/json` or a `+json` type is 415; a body that does not decode is 422 with
`{"detail": "price: expected an integer"}` (the field path), as FastAPI answers
validation errors.

## HTML templates

`نهر.قوالب` / `nahr.template` renders HTML with Jinja's syntax, the one
FastAPI and Flask use (and axum through minijinja). Output is HTML-escaped
unless a value is marked safe, as in Jinja's autoescape and Go's
html/template.

```jinja
{% extends "base.html" %}
{% block content %}
  <h1>{{ title }}</h1>
  {%- for p in products %}
  <p>{{ loop.index }}. {{ p.name }}: {{ p.price }}</p>
  {%- else %}
  <p>Nothing yet.</p>
  {%- endfor %}
  {% include "partials/footer.html" %}
{% endblock %}
```

- Tags: `{{ }}`, `{% if %}/{% elif %}/{% else %}/{% endif %}`,
  `{% for x in xs %}…{% else %}…{% endfor %}` (with `loop.index`, `index0`,
  `first`, `last`, `length`, `revindex`), `{% include %}`, `{% extends %}` and
  `{% block %}` (any depth), `{# #}`, and `{%-`/`-%}` whitespace trimming.
- Expressions: paths (`user.name`, `items.0`), strings, integers,
  `true`/`false`/`none`, `not`/`and`/`or`, `== != < <= > >=`, parentheses.
- Filters: `safe`, `escape`/`e`, `length`, `default(x)`, `join(sep)`,
  `upper`, `lower`, `trim`.
- Values: SultanC has no reflection, so a handler builds a context:

```sultan
ليكن السياق: متغير سياق_قالب = [];
عين_قيمة(&متغير السياق, «title», قيمة_نص(«المتجر»));
عين_قيمة(&متغير السياق, «products», قائمة_بـ(&المنتجات, قيمة_منتج));
أرجع رد_قالب(&(*الحالة).القوالب, «shop.html», &السياق);
```

- Loading: `حمل_قوالب(«templates»)` / `load_templates` parses every file
  under the folder once (subfolders give names like `pages/home.html`). A
  syntax error names the file and line. Set `إعادة_التحميل` to read the folder
  again on every render while developing, and `صارم` to make undefined names an
  error (Jinja's StrictUndefined).
- Responses: `رد_قالب` / `template_response` answers 200 with
  `text/html; charset=utf-8`; `رد_قالب_بحالة` takes a status. A render error
  is logged to stderr and answered 500.

## Static files

```sultan
اربط_ملفات(&متغير الموجه, &«/static», &«./public»)
```

registers `GET /static/{*path}` with the defaults: `index.html` for a
folder, a 301 to add a missing trailing slash, `charset=utf-8` on text types,
`ETag`, `Last-Modified` and byte ranges, and 404 for missing files and for
paths that could leave the folder. `اربط_ملفات_بإعداد` / `serve_dir_with` takes `إعداد_ملفات` /
`static_config`, after tower-http's ServeDir and FastAPI's StaticFiles:

| field | |
|---|---|
| `الفهرس` | the folder's index file, `index.html`; empty: folders are 404 |
| `التخزين` | Cache-Control for every file, e.g. `public, max-age=31536000, immutable` |
| `تخزين_الصفحات` | Cache-Control for HTML instead, e.g. `no-cache` |
| `مضغوطة` | serve `file.br` / `file.gz` when the client accepts them |
| `البديل` | a file served with 200 when no file matches (single-page apps) |

Mounting at `«/»` serves a whole site.

- **Validators:** the ETag is strong, made from the file's size and time of
  change, so servers that share a site need copies with the same times.
  `If-None-Match` and `If-Modified-Since` answer 304, `If-Match` and
  `If-Unmodified-Since` 412.
- **Ranges:** `Range: bytes=…` with one range answers 206, or 416 outside the
  file, and `If-Range` is honoured, so players seek and downloads resume.
  Several ranges get the whole file.
- **Large files:** a body over 8 MiB is read and sent piece by piece on
  HTTP/1.1, chunked, and its connection closes after it. It holds a thread of
  its own and counts as a live connection.

## Files

`رد_ملف_من_دليل(&الدليل, &النسبي)` serves a request-supplied path from inside a
directory: absolute paths, `..`, backslashes and NUL are 404, missing files
are 404, permission failures 403. `رد_ملف` reads an exact path and is not for
request-supplied paths.

## Files in the binary

`ضمن_ملف(«path»)` / `embed_file("path")` (the compiler reads the file at build
time) gives a binary that carries its assets, as Go's `embed`:

```sultan
اربط_ملفا_مضمنا_بتخزين(&متغير الموجه, &«/static/app.js», ضمن_ملف(«public/app.js»), «public, max-age=3600»);
أضف_قالبا(&متغير القوالب, «base.html», ضمن_ملف(«templates/base.html»));
```

Embedded routes send the content type of the path's extension, a weak ETag and
the Cache-Control given; a request with a matching `If-None-Match` gets 304.

## WebSocket and SSE

Live routes keep their connection after the head, as FastAPI's
`@app.websocket` and `StreamingResponse`, axum's `WebSocketUpgrade` and `Sse`:

```sultan
اربط_مقبس_ويب(&متغير الموجه, &«/ws», صدى);       // websocket_route
اربط_أحداث(&متغير الموجه, &«/events», نبضات);    // sse_route
اربط_تدفقا(&متغير الموجه, &«GET», &«/export.csv», &«text/csv», صدّر);  // stream_route
```

```sultan
def echo(state: &app, req: &request, params: &path_params, conn: &mutable websocket_connection): unit {
    match websocket_receive(conn) with
    | result.ok(message) -> {
        let text: string = message_text(&message);
        let sent: bool = websocket_send_text(conn, &text);
    }
    | result.err(_) -> { };
}
```

- The route answers like any other, so middleware runs first (auth can refuse
  the upgrade). After the 101 or the streamed head, the server hands the socket over
  and the handler runs on a thread of its own, so the server's workers stay
  free; Nahr closes the socket when the handler returns.
- `استقبل_رسالة_مقبس` / `websocket_receive` answers pings, echoes a close and
  reassembles fragments; `أرسل_نصا_مقبس`, `أرسل_بايتات_مقبس`, `أغلق_مقبسا`
  send. A message may have 64 MiB; `اضبط_حد_الرسالة` /
  `websocket_set_message_limit` changes that, and a longer one closes the
  connection with 1009. `أرسل_حدثا` / `stream_send_event` sends one SSE event, `أرسل_جزءا` /
  `stream_send` any chunk; each answers false once the client is gone.
- **Origins:** a browser opens a WebSocket from any page and sends the user's
  cookies with it, so a handshake whose `Origin` is not the server's own is
  answered 403. `اربط_مقبس_ويب_بإعداد` / `websocket_route_with` takes
  `إعداد_مقبس_ويب` / `websocket_config`: list other origins in
  `الأصول_الموثوقة`, or set `كل_الأصول` for public data. A client that sends no
  `Origin` is no browser and may connect. Behind a proxy that changes `Host`,
  list the public origin.
- **Subprotocols:** `البروتوكولات` lists what the handler speaks, preferred
  first; `بروتوكول_المقبس` / `websocket_protocol` is the one chosen.
- **Heartbeats:** a WebSocket whose client is silent for 20 s is sent a ping
  and ends when nothing arrives for 20 s more (`فترة_النبض`, `مهلة_النبض`; 0
  sends none). `استقبل_رسالة_مقبس_بمهلة` / `websocket_receive_timeout` waits
  for a message for a time, to send in between. In a stream, wait with
  `انتظر_في_التدفق` / `stream_wait` instead of sleeping: it keeps the
  connection alive with comments and answers false when the client has gone or
  the server stops. Over TLS there are no heartbeats and no waiting with a
  timeout.
- **Limit:** each live connection holds a thread. `حدد_الاتصالات_الحية` /
  `limit_live_connections` sets how many there may be; one more is answered
  503 with `Retry-After`. `عدد_الاتصالات_الحية` / `live_connection_count`
  counts them.
- **Shutdown:** WebSockets close with 1001, streams end, and the server waits
  for their handlers within its shutdown timeout.
- Live routes keep working in a router that is merged or nested.
- A streamed response needs HTTP/1.1: another version is answered 505. A
  router with streams therefore offers only `http/1.1` over TLS.
- Works on every server: one thread, the pool, the event loop, and HTTPS.
  `examples/ar/live.sn` and `examples/en/live.sn` use both from a browser page.
- Underneath: handshake validation and the RFC 6455 accept key, frame rules
  (reserved bits, masking, control frames, close codes and UTF-8 reasons),
  bounded message assembly, and SSE events that refuse CR/LF/NUL in single-line
  fields.

## OpenAPI

Documented routes register through the normal router with `سجل_موثقا`
(`documented_route`); metadata never creates a second routing pipeline.
`اربط_موثقا` (`nest_documented`) nests a sub-router and its document with the
same prefix, so the published paths are the served paths. The document is
serialized as OpenAPI 3.2.0. `معالج_المخطط` serializes once when created;
`معالج_صفحة_التوثيق` serves a docs page that loads `openapi.json` relative to
itself (`معالج_صفحة_توثيق_بمخطط` takes another URL). CONNECT and other
non-fixed methods use 3.2's `additionalOperations`. A route with a catch-all
(`{*path}`) can't be documented: an OpenAPI path parameter has no "/" in its
value.

Schemas come from the types that `@@derive(Json)` / `@@اشتق(جسون)` encodes, so
the document says what the code reads and writes:

```sultan
@@derive(Json)
struct item { name: string, price: int, note: option string }

match register_type(&mutable doc, &"item", &"Item", json_schema__item()) with …
let answer: api_response = content_response(&"200", &"The item", &"application/json", schema_ref(&"Item"));
```

`سجل_نوعا` / `register_type` takes the type's name in the source, its name in
the document (ASCII, as OpenAPI asks) and the fields that the derive wrote. A
field of another derived type becomes a `$ref` to it, a vector an array, and an
option is not required and may be null. `أنواع_ناقصة` / `missing_types` names
the types that fields use and nobody registered: check in a test that it is
empty. An enum is the name of a case or `{"tag", "values"}`; the derive does
not say which cases carry values, so the schema allows both for every case.

## Serving: threads, HTTPS, HTTP/2

| Arabic | English | |
|---|---|---|
| `شغل_على(&العنوان, &الموجه)` | `serve_on` | one connection at a time |
| `شغل_على_بأحداث(&العنوان, الموجه, الخيوط)` | `serve_on_evented` | **recommended:** an event-driven server, thousands of connections |
| `شغل_على_متوازيا(&العنوان, الموجه, العمال)` | `serve_on_parallel` | a pool of OS threads (0 = one per CPU) |
| `شغل_آمنا_على(&العنوان, &ملف_p12, &كلمة_المرور, &الموجه)` | `serve_tls_on` | HTTPS |
| `شغل_آمنا_على_متوازيا(…, الموجه, العمال)` | `serve_tls_on_parallel` | HTTPS on a thread pool |

- **Event-driven (recommended):** every connection waits non-blocking in one
  poller, and worker threads (0 = one per CPU) take connections as they become
  ready, so idle keep-alive clients cost no thread. A blocking handler holds
  only its own worker, so use more workers than CPUs when handlers wait on
  I/O. The poller is epoll on Linux, kqueue on macOS and FreeBSD, and WSAPoll
  on Windows.
- **Thread pool:** the workers share one listening socket, and each accepts and
  serves its own connections. The router moves into an Arc, so pass it by
  value. `إعداد_توازي` / `parallel_config` sets the worker count.
- **Timeouts:** a client has 10 s to send a request's head, and may pause for
  30 s at most while it sends a body or takes a response; an idle keep-alive connection is closed
  after 5 s. On the thread pool and `شغل_على` these are fixed; the event-driven
  server takes them from `إعداد` / `server_config`.
- **Shared state:** handlers then run on several threads at once with the same
  `&S`. Anything in `S` that changes must be a std.sync type (atomics, `قفل`).
- **HTTP/2:** the servers answer HTTP/2 with prior knowledge (h2c) and, over
  TLS, what ALPN picks (`h2` or `http/1.1`; only `http/1.1` when the router has
  streams). A TLS configuration that lists its own protocols keeps them.
- **HTTPS identity:** read from a PKCS#12 file (`.p12` / `.pfx`).
- **What the pool speeds up:** it helps handlers that wait (I/O, sleeping,
  other services). CPU work that allocates heavily, including TLS
  handshakes, contends on the allocator and gains less from more threads.

## Diagnostics

Every server prints uvicorn's lines (uvicorn is the server FastAPI runs on)
to standard error, with the level colored when standard error is a terminal:

```text
INFO:     Started server process [4182]
INFO:     Nahr: 7 routes, 2 middleware, a pool of 2 threads
INFO:     Nahr running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     127.0.0.1:50254 - "GET / HTTP/1.1" 200 OK 1.57ms
INFO:     127.0.0.1:50268 - "POST /notes HTTP/1.1" 303 See Other 0.07ms
INFO:     127.0.0.1:50280 - "GET /missing HTTP/1.1" 404 Not Found 0.61ms
INFO:     Shutting down (Ctrl+C)
INFO:     Waiting for requests in progress to finish. (CTRL+C to force quit)
INFO:     Finished server process [4182]
ERROR:    could not serve on 127.0.0.1:8000: address already in use (errno 98); is another server running on this port?
ERROR:    template error: pages/shop.html:12: unknown filter: price
```

Access lines add the time the request took, as tower-http's trace layer does
for axum. With `NAHR_LOG_LEVEL=debug` the route table is printed at startup.

**Graceful shutdown.** Ctrl+C or SIGTERM stops accepting connections, lets the
requests in progress finish (their responses close the connection), and the
serve function returns 0, as uvicorn and Go's `Server.Shutdown` do; a second
Ctrl+C quits at once. WebSockets are closed with 1001 (going away), streams
end, and the server waits for their handlers. A program that starts its own threads before serving should call
`فعل_الإيقاف_الآمن` / `enable_graceful_shutdown` first in `main`.

Settings come from the environment:

| variable | |
|---|---|
| `NAHR_LOG_LEVEL` | `debug`, `info` (default), `warning`, `error` |
| `NAHR_ACCESS_LOG` | `0` turns access lines off (uvicorn's `--no-access-log`) |
| `NAHR_LOG_COLOR` | `auto` (default), `always`, `never`; `NO_COLOR` also turns colors off |
| `NAHR_LOG_TIME` | `1` starts lines with the UTC time (RFC 3339), as Go's log does |
| `NAHR_GRACEFUL` | `0` leaves Ctrl+C to end the process at once |
| `NAHR_HANDLER_TIMEOUT_MS` | a handler running longer gets 503 and its request is cancelled |

Applications log with `سجل_معلومة` / `log_info`, `سجل_تحذير` / `log_warning`,
`سجل_عطل` / `log_error` and `سجل_تصحيح` / `log_debug`. A handler can check
`ألغي_الطلب` / `request_cancelled` between steps when a timeout is set.

## Building

Nahr and the packages it uses (`http`, `json`, `tls` and others) are declared
in `Supax.toml`; [Supax](https://github.com/sultan-language/supax), SultanC's
package manager, fetches them, records their versions in `Supax.lock` and
passes the compiler what it needs. In this repository:

```bash
supax build --examples              # every example, in build/examples
supax run --example en_hello        # one of them
supax test --test tests             # the tests
supax build --example ar_store -- -b llvm -O2   # options after -- go to the compiler
```

The Arabic names of Nahr's directories (`نهر.توجيه` for `nahr.routing`) are
declared in the package's root file, `src/nahr.sn`
(`module routing { ar: توجيه };`).
