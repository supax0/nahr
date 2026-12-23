# Nahr

**Nahr** (نهر, "river") is a web framework for [SultanC](https://github.com/sultan-language/sultanc),
the Arabic-first systems language. It brings the model of axum and FastAPI to
SultanC: typed extractors, middleware, router composition, OpenAPI, templates,
WebSocket and server-sent events, and an in-process test client.

Every public name exists in Arabic and in English, and the two can be mixed in
one program. HTTP/1.1, HTTP/2 and TLS come from SultanC's
[`http`](https://github.com/supax0/http) and
[`tls`](https://github.com/supax0/tls) packages; Nahr is the application layer
on top.

> **Status:** early development (`0.1.1`). The API may still change.
> Nahr follows SultanC's main branch and its packages, version 0.1.2.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [The showcase: a store over 100,000 products](#the-showcase-a-store-over-100000-products)
- [Examples](#examples)
- [Tests](#tests)
- [Project layout](#project-layout)
- [Documentation](#documentation)
- [Known limitations](#known-limitations)
- [License](#license)

## Features

- **Routing:** every HTTP method, path parameters and wildcards, HEAD and 405
  handled for you, `merge` and `nest` that never leave a router half-changed.
- **Typed extractors:** path, query, headers, JSON, forms, multipart and bearer
  tokens, each answering the right status (400, 401, 413, 415, 422) before the
  handler runs.
- **Decorators:** `@protected`, `@gzipped`, `@body_limited`, `@observed` on a
  handler, and FastAPI-style routes declared on the function with `@@get_route`.
- **Middleware:** CORS, compression, body limits, rate limits, request IDs,
  JSON errors, and your own, globally or per route.
- **CSRF protection:** requests of other sites are refused by `Sec-Fetch-Site`
  and `Origin`, without tokens.
- **Security headers:** `nosniff`, framing, referrer and opener policies, CSP,
  and HSTS over HTTPS.
- **Cookies and sessions:** signed and encrypted cookies with key rotation;
  sessions in a store or in the cookie, with a new ID at login.
- **Behind a proxy:** the client's address and scheme from the proxies you
  trust, for handlers, rate limits and logs.
- **Compression:** gzip, and zstd when enabled, chosen by `Accept-Encoding`.
- **JSON:** encoders and decoders derived from a type (`@@derive(Json)`) with
  FastAPI-style 422 errors, and a streaming writer.
- **HTML:** Jinja-syntax templates with auto-escaping and inheritance, and
  assets embedded in the binary.
- **Static files:** ETags, `Last-Modified`, preconditions, byte ranges,
  precompressed variants, and large files streamed from disk.
- **Live connections:** WebSocket (RFC 6455), server-sent events and other
  streamed responses, on every server mode.
- **WebSocket origins and subprotocols:** other sites are refused unless
  allowed, and the subprotocol is negotiated.
- **Connection lifecycle:** heartbeats, a limit on live connections, and a
  clean close at shutdown.
- **OpenAPI 3.2:** documented routes registered through the normal router,
  schemas made from your types, and a docs page.
- **Metrics and traces:** Prometheus metrics and W3C trace context, with the
  names of the OpenTelemetry conventions.
- **Serving:** an event-driven server, a thread pool, HTTPS and HTTP/2, with
  uvicorn-style logs and graceful shutdown on Ctrl+C.
- **Testing:** requests dispatched in-process, without sockets.

## Quick start

Nahr needs [SultanC](https://github.com/sultan-language/sultanc) and its package
manager, [Supax](https://github.com/sultan-language/supax). Create an
application and add Nahr to its `Supax.toml`:

```bash
supax new hello && cd hello
supax add nahr --git https://github.com/supax0/nahr
```

A complete application, in either language:

<table>
<tr><th>Arabic</th><th>English</th></tr>
<tr>
<td>

```sultan
من نهر.توجيه استورد موجه, أنشئ_موجها, جلب;
من نهر.معالجة استورد طلب, من_دالة;
من نهر.استخراج استورد معاملات_مسار;
من نهر.ردود استورد استجابة;
من نهر.جسم استورد رد_نصي;
من نهر.تشغيل استورد شغل_على;

عرف الصفحة_الأولى(_الحالة: &عدد, _الطلب: &طلب,
                  _المعاملات: &معاملات_مسار): استجابة {
    أرجع رد_نصي(200, &«أهلا من نهر»);
}

عرف الرئيسية(): عدد {
    ليكن الموجه: متغير موجه<عدد> = أنشئ_موجها(0);
    طابق جلب(&متغير الموجه, &«/», من_دالة(الصفحة_الأولى)) مع
    | نتيجة.فشل(_) -> { أرجع 1; }
    | نتيجة.نجح(_) -> { };
    طابق شغل_على(&«127.0.0.1:8000», &الموجه) مع
    | نتيجة.فشل(_) -> { أرجع 2; }
    | نتيجة.نجح(الرمز) -> { أرجع الرمز; };
}
```

</td>
<td>

```sultan
from nahr.routing import router, new_router, get;
from nahr.handler import request, from_fn;
from nahr.extract import path_params;
from nahr.response import response;
from nahr.body import text_response;
from nahr.serve import serve_on;

def home(_state: &int, _req: &request,
         _params: &path_params): response {
    return text_response(200, &"Hello from Nahr");
}

def main(): int {
    let app: mutable router<int> = new_router(0);
    match get(&mutable app, &"/", from_fn(home)) with
    | result.err(_) -> { return 1; }
    | result.ok(_) -> { };
    match serve_on(&"127.0.0.1:8000", &app) with
    | result.err(_) -> { return 2; }
    | result.ok(code) -> { return code; };
}
```

</td>
</tr>
</table>

Put it in `src/main.sn` and run it:

```bash
supax run                                  # http://127.0.0.1:8000
```

To run one of this repository's examples:

```bash
git clone https://github.com/supax0/nahr && cd nahr
supax run --example en_hello               # or ar_hello, en_api, ar_store, ...
```

## The showcase: a store over 100,000 products

`examples/ar/store.sn` is a complete application, organized as a small
project:

| File | |
|---|---|
| `store.sn` | builds the catalog, registers the routes, starts the server |
| `store/catalog.sn` | 100,000 products in memory, an inverted index, search with Arabic normalization |
| `store/api.sn` | the HTTP handlers |
| `store/loadtest.sn` | a load generator with a latency histogram |
| `store/page.html` | the page: the store and a live load-test panel |

Every request filters, sorts and pages the catalog (search, category, price
range, four orders), in about a millisecond, reported in a `Server-Timing`
header. Invalid input answers 422. From the page, a load test sends requests
over many keep-alive connections and streams requests per second, p50 and p99
over server-sent events. Every response is checked byte for byte against the
expected body.

```bash
supax build --example ar_store -- -b llvm -O2
build/examples/ar_store           # http://127.0.0.1:8000
```

| Route | |
|---|---|
| `GET /api/products` | `q`, `category`, `min`, `max`, `sort` (`newest`, `cheapest`, `priciest`, `rating`), `page`, `size` |
| `GET /api/products/{id}` | one product, 404 if absent |
| `GET /api/categories` | categories with their counts |
| `POST /api/load-test` | starts a load test (`product`, `browse` or `search`) |
| `GET /api/load-test/events` | the running test's report, as server-sent events |

The in-page test shares the server's process, so it is a live view, not a
benchmark.

## Examples

| Example | Shows |
|---|---|
| `ar/hello.sn`, `en/hello.sn` | the smallest application |
| `ar/api.sn`, `en/api.sn` | extractors, decorators, CORS, JSON errors, request IDs, OpenAPI |
| `ar/site.sn`, `en/site.sn` | a website: templates, static files, a form with Post/Redirect/Get, a JSON API |
| `ar/live.sn`, `en/live.sn` | WebSocket echo and server-sent events from a browser page |
| `ar/demo.sn` | a chat room and a live server dashboard in one binary |
| `ar/store.sn` | the showcase above |

Each file starts with the command that runs it. SultanC optimizes only
when asked: put `-- -O2`, and `-b llvm` for the LLVM backend, after any build
you measure or deploy.

## Tests

```bash
supax test --test tests
```

The tests are `@@اختبار` (`@@test`) functions. They are built once, and each
runs in its own process. They cover routing, middleware, decorators,
extractors, live connections over a real socket, OpenAPI, templates, static
files, rate limits, the English names, and every public generic function.

```bash
supax test --test tests websocket   # only the tests whose name contains "websocket"
supax build --examples              # the examples
```

A failure names the test, the location and the check that failed:

```text
FAIL المسارات_المزخرفة: returned an error
    --> tests/decorated_routes.sn:43:5
    لم يتحقق: عدد_المسارات_المزخرفة() != 3
```

## Project layout

```text
nahr/
├── src/            the framework, one directory per package (nahr.routing, nahr.json, ...)
│   └── nahr.sn     the package root: the Arabic names of the directories
├── examples/       ar/ and en/ examples, and the site's templates and static files
├── tests/          the test suite
├── docs/           the guide
└── Supax.toml      the package manifest, and Supax.lock
```

## Documentation

- [Guide](docs/guide.md): every package, extractors, middleware, templates,
  static files, live connections, OpenAPI, serving and logging.
- [Development log](docs/development-log.md): how Nahr was built, and the
  SultanC issues found on the way.

## Known limitations

- Under the interpreter (`sultanc run`) every server mode works, but slowly:
  give the store a small catalog there (`NAHR_PRODUCTS=500`).
- A streamed response (server-sent events) needs HTTP/1.1, so an HTTPS server
  whose router has streams does not offer HTTP/2.
- WebSockets over TLS send no heartbeats and cannot wait for a message with a
  timeout: the TLS connection cannot tell yet whether a message is waiting.
- Over HTTP/2 a large static file is read into memory: only HTTP/1.1 responses
  can be streamed.
- A handler that blocks holds its event-loop worker; start more workers than
  cores when handlers wait on I/O.

## License

Nahr is released under the [MIT License](LICENSE).
