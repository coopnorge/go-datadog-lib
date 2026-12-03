# Migrate to OpenTelemetry

> [!WARNING]
>
> This library is deprecated. See the [go-telemetry-lib ADR 0001][adr-0001] for
> the reasoning and the migration steps below for replacements.
>
> The repository will be archived on 2027-03-01. Until then it only receives
> non-breaking dependency updates.

## Why

Coop prefers official OpenTelemetry tooling over internal wrappers. Services use
the OpenTelemetry API and instrumentation packages directly, and
`github.com/coopnorge/go-telemetry-lib` handles startup and provides a log hook.
It is not a 1:1 replacement for `github.com/coopnorge/go-datadog-lib/v2`.

- [go-telemetry-lib ADR 0001][adr-0001]: deprecate `go-datadog-lib`.
- [cloud-platform ADR 0007][adr-0007]: OpenTelemetry observability SDK.
- [go-telemetry-lib getting started][getting-started].

## Timeline and support

- No new features and no bug fixes.
- Non-breaking dependency updates only, until 2027-03-01.
- The repository is archived on 2027-03-01.
- Services that need continuous profiling stay on this library until then.

## Before you start

`telemetry.Start` reads its configuration from environment variables:

- `OTEL_SERVICE_NAME`: service name.
- `OTEL_RESOURCE_ATTRIBUTES`: must contain `deployment.environment.name` and
  `service.version`.
- `OTEL_EXPORTER_OTLP_ENDPOINT`: where telemetry is exported.
- `OTEL_SDK_DISABLED`: disables the SDK when set to `true`.

`telemetry.Start` returns an error if the service name, the environment or the
version is missing.

The Helm charts `coop-app-chart` v0.40.0 or later and `coop-job-chart` v0.12.0
or later inject these variables. With older chart versions, set them yourself.

Create the shutdown context with `signals.HandleSignals` from
`github.com/coopnorge/go-signal-lib` and pass it to `telemetry.Start`.

### Environment variable mapping

<!-- markdownlint-disable MD013 -->

| `go-datadog-lib`            | `go-telemetry-lib`                                          |
| --------------------------- | ----------------------------------------------------------- |
| `DD_SERVICE`                | `OTEL_SERVICE_NAME`                                         |
| `DD_ENV`                    | `deployment.environment.name` in `OTEL_RESOURCE_ATTRIBUTES` |
| `DD_VERSION`                | `service.version` in `OTEL_RESOURCE_ATTRIBUTES`             |
| `DD_TRACE_AGENT_URL`        | `OTEL_EXPORTER_OTLP_ENDPOINT`                               |
| `DD_DOGSTATSD_URL`          | `OTEL_EXPORTER_OTLP_ENDPOINT` (metrics use OTLP too)        |
| `DD_DISABLE`                | `OTEL_SDK_DISABLED`                                         |
| `DD_ENABLE_EXTRA_PROFILING` | No replacement                                              |

<!-- markdownlint-enable MD013 -->

`go-telemetry-lib` also reads these optional variables:

- `OTEL_USE_DATADOG_TRACE_ID`: see [Trace propagation](#trace-propagation).
- `TELEMETRY_ENABLE_RUNTIME_INSTRUMENTATION`: defaults to `true`.
- `TELEMETRY_RUNTIME_INSTRUMENTATION_INTERVAL`: defaults to `60s`.

`telemetry.Start` sets `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` to
`Delta` if you have not set it. Leave it alone unless you know why you need a
different value.

For local development and CI, set the variables yourself.
`OTEL_SDK_DISABLED=true` replaces `DD_DISABLE=true`.

Before you remove this library, also check these:

- Services that depend on Datadog continuous profiling cannot migrate yet.
- Monitors and SLOs that query `trace.*` metrics stop receiving data. See
  [Monitors and SLOs based on trace metrics](#monitors-and-slos-based-on-trace-metrics).

## Mapping

<!-- markdownlint-disable MD013 -->

| `go-datadog-lib`                                                 | Replacement                                                                                                                                                                                                                |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Start`, `StartDatadog`, `StopFunc`                              | `telemetry.Start(ctx)` from `github.com/coopnorge/go-telemetry-lib`. It returns `StopFunc func() error`, which takes no context.                                                                                           |
| `config`                                                         | No config struct. `telemetry.Start` reads the `OTEL_*` environment variables.                                                                                                                                              |
| `tracelogger`                                                    | `loghook.NewHook()` from `github.com/coopnorge/go-telemetry-lib/loghook`, registered with `logger.ConfigureGlobalLogger(logger.WithHook(loghook.NewHook()))`.                                                              |
| `tracing.CreateChildSpan`, `tracing.CreateNestedTrace`           | `otel.Tracer("name").Start(ctx, "span")` from `go.opentelemetry.io/otel`. Nesting follows the context.                                                                                                                     |
| `tracing.LogWithTrace`, `tracing.LogFieldsWithTrace`             | The log hook adds `trace_id` and `span_id` to log entries.                                                                                                                                                                 |
| `errors.ErrorHandler`                                            | `span.RecordError(err)` and `span.SetStatus(codes.Error, msg)` (`go.opentelemetry.io/otel/codes`).                                                                                                                         |
| `metric`, `metrics`                                              | Instruments from `otel.Meter("name")` (`go.opentelemetry.io/otel/metric`). Create them once, keep them and reuse them. No wrapper is offered, on purpose.                                                                  |
| `middleware/grpc`                                                | `go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc`. Use `grpc.NewServer(grpc.StatsHandler(otelgrpc.NewServerHandler()))`. For clients use `grpc.WithStatsHandler(otelgrpc.NewClientHandler())`. |
| `middleware/http`                                                | `go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp`. Use `otelhttp.NewHandler(mux, "http-server")`. For clients use `otelhttp.NewTransport(http.DefaultTransport)`.                                            |
| `middleware/echo` (Echo v4)                                      | `github.com/labstack/echo-otel/v4`. Use `e.Use(echootel.NewMiddleware("app.example.com"))`.                                                                                                                                |
| `middleware/gorm`, and `middleware/database` when used with GORM | `gorm.io/plugin/opentelemetry/tracing`. Use `db.Use(tracing.NewPlugin())` after `gorm.Open`.                                                                                                                               |

<!-- markdownlint-enable MD013 -->

Notes:

- The `serverName` argument to `echootel.NewMiddleware` is a host with an
  optional port. Spans are named after the matched route, for example
  `GET /users/:id`, and carry `http.route`.
- `github.com/labstack/echo-otel` follows its own versioning, which is not
  SemVer. A MINOR release may include breaking API changes, so pin the version.
- With GORM, call `db.WithContext(ctx)` so spans attach to the request trace.
- Create instrumentation after `telemetry.Start` has returned. Always pass the
  request context into outgoing calls so child spans and trace propagation work.
- Keep using the signal-aware context from `go-signal-lib`, and call `stop` with
  `defer` so pending spans and metrics are flushed.

### Differences in `Start` and the log hook

- `Start` does not take `WithMetricsOptions`, `WithErrorHandler`,
  `WithStopTimeout` or `WithNoStopTimeout`. Remove them. Metrics sample rate and
  tags have no equivalent, because OpenTelemetry aggregates metrics in the SDK.
- `Start` starts both traces and metrics. You no longer start the tracer and the
  StatsD client separately.
- The log hook writes `trace_id` and `span_id` (hex strings) instead of
  `dd.trace_id` and `dd.span_id` (decimal numbers). It also adds `service`,
  `env` and `version` to entries that have a valid span.
- Entries are only enriched when the log is created with a context that carries
  a span, so use `logger.WithContext(ctx)`.

### Option mapping

<!-- markdownlint-disable MD013 -->

| `go-datadog-lib` option    | OpenTelemetry                                          |
| -------------------------- | ------------------------------------------------------ |
| gRPC `WithServiceName`     | Not needed, the name comes from `OTEL_SERVICE_NAME`    |
| gRPC `WithUntracedMethods` | `otelgrpc.WithFilter`. This drops the span completely. |
| gRPC `WithCustomTag`       | `trace.SpanFromContext(ctx).SetAttributes(...)`        |
| gRPC `WithNonErrorCodes`   | No equivalent yet, tracked in [#85][issue-85]          |
| HTTP `WithResourceNamer`   | `otelhttp.WithSpanNameFormatter`                       |
| HTTP `WithRequestIgnorer`  | `otelhttp.WithFilter`                                  |
| HTTP `WithCustomTag`       | `otelhttp.WithSpanOptions(trace.WithAttributes(...))`  |
| Metrics `WithTags("k:v")`  | `metric.WithAttributes(attribute.String("k", "v"))`    |
| Metrics `WithSampleRate`   | Not applicable                                         |

<!-- markdownlint-enable MD013 -->

One `otelgrpc` stats handler covers both `Unary` and stream calls. It runs
outside any interceptors you also use.

> [!WARNING]
>
> `otelgrpc` marks every non-OK status code as an error on the server span.
> `go-datadog-lib` let you exclude codes such as `NotFound` with
> `WithNonErrorCodes`. After migrating, error rates can go up and alerts based
> on them can fire. Review dashboards and monitors that use gRPC error rates
> before you deploy.

## Examples

### Startup, shutdown and log hook

Before:

```go
import (
	"context"

	coopdatadog "github.com/coopnorge/go-datadog-lib/v2"
)

func run() error {
	stop, err := coopdatadog.Start(context.Background())
	if err != nil {
		return err
	}
	defer func() {
		if err := stop(); err != nil {
			panic(err)
		}
	}()

	// ...

	return nil
}
```

After:

```go
import (
	"context"

	"github.com/coopnorge/go-logger"
	signals "github.com/coopnorge/go-signal-lib"
	telemetry "github.com/coopnorge/go-telemetry-lib"
	"github.com/coopnorge/go-telemetry-lib/loghook"
)

func main() {
	ctx, cancel := signals.HandleSignals(context.Background())
	defer cancel()

	logger.ConfigureGlobalLogger(logger.WithHook(loghook.NewHook()))

	stop, err := telemetry.Start(ctx)
	if err != nil {
		logger.Fatal(err)
	}
	defer func() {
		if err := stop(); err != nil {
			logger.Fatal(err)
		}
	}()

	// ...
}
```

### Manual spans and errors

Before:

```go
import "github.com/coopnorge/go-datadog-lib/v2/tracing"

func doWork(ctx context.Context) error {
	span := tracing.CreateChildSpan(ctx, "work", "doWork")
	defer span.Finish()

	// ...
}
```

After:

```go
import (
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/codes"
)

var tracer = otel.Tracer("my-service/work")

func doWork(ctx context.Context) error {
	ctx, span := tracer.Start(ctx, "doWork")
	defer span.End()

	if err := step(ctx); err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return err
	}
	return nil
}
```

### Metrics

Before:

```go
import "github.com/coopnorge/go-datadog-lib/v2/metrics"

metrics.Count("orders.created", 1)
metrics.Histogram("orders.size", size)
```

After:

```go
import (
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/metric"
)

meter := otel.Meter("my-service/orders")

ordersCreated, err := meter.Int64Counter("orders.created")
if err != nil {
	return err
}
orderSize, err := meter.Float64Histogram("orders.size")
if err != nil {
	return err
}

ordersCreated.Add(ctx, 1)
orderSize.Record(ctx, size)
```

Create the instruments once, for example at startup, and reuse them.

### gRPC

Before:

```go
import datadogMiddleware "github.com/coopnorge/go-datadog-lib/v2/middleware/grpc"

server := grpc.NewServer(
	grpc.UnaryInterceptor(datadogMiddleware.UnaryServerInterceptor()),
	grpc.StreamInterceptor(datadogMiddleware.StreamServerInterceptor()),
)

conn, err := grpc.NewClient(target,
	grpc.WithUnaryInterceptor(datadogMiddleware.UnaryClientInterceptor()),
	grpc.WithStreamInterceptor(datadogMiddleware.StreamClientInterceptor()),
)
```

After:

```go
import "go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc"

server := grpc.NewServer(grpc.StatsHandler(otelgrpc.NewServerHandler()))

conn, err := grpc.NewClient(target,
	grpc.WithStatsHandler(otelgrpc.NewClientHandler()),
)
```

### HTTP

Before:

```go
import datadogMiddleware "github.com/coopnorge/go-datadog-lib/v2/middleware/http"

client := datadogMiddleware.AddTracingToClient(&http.Client{})
```

After:

```go
import "go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"

handler := otelhttp.NewHandler(mux, "http-server")

client := &http.Client{
	Transport: otelhttp.NewTransport(http.DefaultTransport),
}
```

### Echo v4

Before:

```go
import coopEchoDatadog "github.com/coopnorge/go-datadog-lib/v2/middleware/echo"

e := echo.New()
e.Use(coopEchoDatadog.TraceServerMiddleware())
```

After:

```go
import echootel "github.com/labstack/echo-otel/v4"

e := echo.New()
e.Use(echootel.NewMiddleware("app.example.com"))
```

### GORM

Before:

```go
import ddGorm "github.com/coopnorge/go-datadog-lib/v2/middleware/gorm"

db, err := ddGorm.NewORM(mysql.Open(dsn), &gorm.Config{})
```

After:

```go
import "gorm.io/plugin/opentelemetry/tracing"

db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
if err != nil {
	return err
}
if err := db.Use(tracing.NewPlugin()); err != nil {
	return err
}

db.WithContext(ctx).First(&user)
```

### PostgreSQL with `pgx`

Use [`github.com/exaring/otelpgx`](https://github.com/exaring/otelpgx). Add the
tracer to the config before you create the pool:

```go
import (
	"github.com/exaring/otelpgx"
	"github.com/jackc/pgx/v5/pgxpool"
)

cfg, err := pgxpool.ParseConfig(dsn)
if err != nil {
	return err
}
cfg.ConnConfig.Tracer = otelpgx.NewTracer()

pool, err := pgxpool.NewWithConfig(ctx, cfg)
if err != nil {
	return err
}

// Record connection pool metrics.
if err := otelpgx.RecordStats(pool); err != nil {
	return err
}
```

### Pub/Sub

`go-datadog-lib` has no Pub/Sub middleware, but services using
`cloud.google.com/go/pubsub/v2` typically used the `dd-trace-go` wrappers
(`pubsubtrace.Publish` and `pubsubtrace.WrapReceiveHandler`). Replace them with
the tracing built into the Pub/Sub client. It creates spans for publishing and
receiving, and propagates the trace context in message attributes. Create the
client after `telemetry.Start` has returned.

Before:

```go
client, err := pubsub.NewClient(ctx, projectID)
// ...
result := pubsubtrace.Publish(ctx, publisher, &pubsub.Message{Data: data})
// ...
err = subscriber.Receive(ctx, pubsubtrace.WrapReceiveHandler(subscriber, handler))
```

After:

```go
client, err := pubsub.NewClientWithConfig(ctx, projectID, &pubsub.ClientConfig{
	EnableOpenTelemetryTracing: true,
})
// ...
result := publisher.Publish(ctx, &pubsub.Message{Data: data})
// ...
err = subscriber.Receive(ctx, handler)
```

Pass the request context to `Publish`, so the publish span becomes a child of
the request span. In the handler, pass `ctx` on to everything it calls,
including `logger.WithContext(ctx)`.

### Notes on spans and metrics

- Create tracers and meters once, as package-level variables, and use the
  package import path as the name.
- Datadog's resource name maps to the span name, and span tags map to span
  attributes (`span.SetAttributes(attribute.String("key", "value"))`).
- For an error with a stack trace, use
  `span.RecordError(err, trace.WithStackTrace(true))`.
- `tracer.StartSpanFromContext` from `dd-trace-go` is replaced the same way as
  `tracing.CreateChildSpan`.
- Mapping of metric types: `Incr` and `Count` to `Int64Counter`, `Gauge` to
  `Float64Gauge` (or an observable gauge for polled values), and `Histogram`,
  `Timing` and `Distribution` to `Float64Histogram`.
- Attributes become tags. Don't use unbounded values such as user IDs.
- `tracer.WithRuntimeMetrics()` is replaced by Go runtime instrumentation, which
  `Start` enables by default. Metric names differ, so update dashboards.
- Test with the in-memory readers and exporters from the OpenTelemetry SDK
  instead of mocking a metrics interface.

### Rate metrics

Counters reported through Dogstatsd may be registered in Datadog as `rate`
metrics, which affects how you query them. Convert them to `count` in the
Datadog metrics catalog, or manage the metadata in Terraform:

```hcl
resource "datadog_metric_metadata" "orders_created" {
  metric      = "orders.created"
  type        = "count"
  unit        = "order"
  description = "Number of orders created."
}
```

The metrics already exist in Datadog, so add an `import` block for each one.
Metadata is global, so it applies to all environments. Check the plan after you
apply, because the OpenTelemetry export could override the type again.

## Monitors and SLOs based on trace metrics

> [!WARNING]
>
> Datadog generates APM trace metrics (`trace.*`) from spans, and spans from
> OpenTelemetry get different metric names than spans from `dd-trace-go`.
> Monitors, SLOs and dashboards that query the old names stop receiving data and
> can go silent without alerting.

Update them together with the service migration, and deploy the monitor changes
at the same time. Don't change production monitors before the new metrics have
data there. Datadog derives the operation name from the span kind and protocol,
and the span name becomes `resource_name`, so spans of the same kind from
different parts of the code now share one metric. Filter on `resource_name` to
tell them apart.

<!-- markdownlint-disable MD013 -->

| Span                            | `dd-trace-go`                  | OpenTelemetry               |
| ------------------------------- | ------------------------------ | --------------------------- |
| HTTP server                     | `trace.http.request`           | `trace.http.server.request` |
| gRPC server                     | `trace.grpc.server`            | `trace.server.request`      |
| Pub/Sub receive (consumer span) | `trace.pubsub.process.message` | `trace.Consumer`            |
| Manual span (internal span)     | `trace.<your operation name>`  | `trace.Internal`            |

<!-- markdownlint-enable MD013 -->

The `.hits` and `.errors` variants remain, and tags such as `env` and `service`
stay the same. Other span types, such as clients and database spans, also get
new names. After you deploy to staging, find the names in the Datadog metrics
summary instead of guessing them.

## Trace propagation

`go-telemetry-lib` propagates W3C `traceparent` and `baggage` headers. Services
not yet migrated, and Istio/Envoy sidecars using the Datadog tracer, can still
use Datadog headers. Set `OTEL_USE_DATADOG_TRACE_ID=true` to also extract and
inject them, which keeps traces connected. `dd-trace-go` also understands
`traceparent`, so it isn't always needed. Check whether your calls pass through
a proxy that creates its own Datadog trace first. Edge cases are in
[go-telemetry-lib#166][issue-166]. Remove the variable once every service on the
path and the mesh use W3C headers.

## Sampling

`go-telemetry-lib` always samples and sends all spans to the OpenTelemetry
Collector, which makes the sampling decision. You cannot change sampling in the
service.

## No direct replacement

These features have no equivalent in the OpenTelemetry packages listed above:

- `WithNonErrorCodes` in `middleware/grpc`.
- `metrics.SimpleEvent`.
- `tracing.AppendUserToTrace`.
- `tracing.OverrideTraceResourceName`.
- Tracing of plain `database/sql` without GORM.
- Continuous profiling. Stay on this library until it is archived. OpenTelemetry
  Profiles are in alpha and unusable from Go. An optional Datadog-profiling
  module is proposed in [RFC #172][rfc-172], but it is a draft. See also
  [#69][issue-69].

## Suggested migration order

1. Set the `OTEL_*` environment variables, or upgrade the Helm chart.
2. Replace `coopdatadog.Start` with `telemetry.Start`.
3. Add the log hook.
4. Replace the middleware.
5. Replace manual spans and error handling.
6. Replace metrics.
7. Update monitors and SLOs that use `trace.*` metrics.
8. Remove the `github.com/coopnorge/go-datadog-lib/v2` dependency and run
   `go mod tidy`.
9. Deploy to a non-production environment and verify:
   - `"telemetry configuration resolved"` is in the pod logs.
   - Logs contain `trace_id` and `span_id`.
   - Traces show the right service, environment and version, and connect to
     upstream and downstream services.
   - Migrated metrics have data, and dashboards and monitors are updated.
10. Deploy to production.

## Getting help

See the [go-telemetry-lib getting started page][getting-started].

[adr-0001]:
  https://inventory.internal.coop/catalog/default/component/go-telemetry-lib/adrs?record=0001-deprecate-go-datadog-lib.md
[adr-0007]:
  https://inventory.internal.coop/catalog/default/system/cloud-platform/adrs?record=0007-opentelemetry-observability-sdk.md
[getting-started]:
  https://inventory.internal.coop/docs/default/component/go-telemetry-lib/getting-started/
[issue-69]: https://github.com/coopnorge/go-telemetry-lib/issues/69
[issue-85]: https://github.com/coopnorge/go-telemetry-lib/issues/85
[issue-166]: https://github.com/coopnorge/go-telemetry-lib/issues/166
[rfc-172]: https://github.com/coopnorge/go-telemetry-lib/issues/172
