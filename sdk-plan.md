# Intercept Go SDK Plan
## Phase 1: Core Instrumentation & Middleware

**Timeline:** Weeks 15-16 (aligned with server Phase 1)  
**Team:** 1 SDK Engineer  
**Module Name:** `github.com/intercept-ai/intercept-go`  
**Go Version:** 1.21+  
**Version:** 1.0

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Core API Design](#3-core-api-design)
4. [Context Propagation](#4-context-propagation)
5. [Framework Integrations](#5-framework-integrations)
6. [Transport Layer](#6-transport-layer)
7. [Configuration](#7-configuration)
8. [Error Handling](#8-error-handling)
9. [Testing Strategy](#9-testing-strategy)
10. [Package Structure](#10-package-structure)
11. [Release Plan](#11-release-plan)

---

## 1. Overview

### 1.1 Vision

The Intercept Go SDK provides idiomatic Go instrumentation for AI/ML applications and services. Designed for high-performance server environments, the SDK emphasizes zero-allocation hot paths, context-based propagation, and seamless integration with Go's standard library patterns.

### 1.2 Core Objectives

| Objective | Description |
|-----------|-------------|
| **Idiomatic Go** | Follow Go conventions, interfaces, and patterns |
| **Zero Allocation** | Hot paths allocate no memory |
| **Context Native** | Use `context.Context` for propagation |
| **Type Safe** | Strong typing, no `interface{}` abuse |
| **Concurrent Safe** | Goroutine-safe by design |
| **Minimal Dependencies** | Only stdlib + essential packages |

### 1.3 Design Principles

1. **Accept Interfaces, Return Structs** — Flexible inputs, concrete outputs
2. **Make Zero Value Useful** — No nil checks needed
3. **Errors Are Values** — Return errors, don't panic
4. **Context Flows Down** — Always pass context first
5. **Options Pattern** — Functional options for configuration

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              User Application                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────────────┐   │
│   │   StartSpan()   │   │   Middleware    │   │   OpenAI Wrapper        │   │
│   │   EndSpan()     │   │   (HTTP, gRPC)  │   │   (Client wrapper)      │   │
│   └────────┬────────┘   └────────┬────────┘   └────────────┬────────────┘   │
│            │                     │                          │                │
│            └─────────────────────┴──────────────────────────┘                │
│                                  │                                           │
│                          context.Context                                     │
│                                  │                                           │
│                                  ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         Intercept Client                             │   │
│   │                                                                      │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │   │
│   │   │   Tracer    │  │   Span      │  │   Sampler   │  │  Config   │  │   │
│   │   │             │  │   Pool      │  │             │  │           │  │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                           │
│                                  ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Transport Layer                               │   │
│   │                                                                      │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │   │
│   │   │  Batcher    │  │   Worker    │  │   Retry     │  │   HTTP    │  │   │
│   │   │  (Channel)  │  │   Pool      │  │   Policy    │  │   Client  │  │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                           │
└──────────────────────────────────┼───────────────────────────────────────────┘
                                   │
                                   ▼
                        ┌─────────────────────┐
                        │  Intercept Server   │
                        │  POST /api/v1/...   │
                        └─────────────────────┘
```

### 2.2 Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Tracer** | Create and manage traces |
| **Span Pool** | Reuse span objects to reduce allocations |
| **Sampler** | Head-based sampling decisions |
| **Config** | Configuration management |
| **Batcher** | Buffered channel for span batching |
| **Worker Pool** | Background goroutines for sending |
| **Retry Policy** | Exponential backoff with jitter |
| **HTTP Client** | Connection pooling, compression |

### 2.3 Memory Model

```
┌─────────────────────────────────────────────────────────────────┐
│                        Span Pool                                 │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                     sync.Pool                            │   │
│   │   ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐              │   │
│   │   │Span │ │Span │ │Span │ │Span │ │ ... │              │   │
│   │   └─────┘ └─────┘ └─────┘ └─────┘ └─────┘              │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   Get() ──▶ Acquire span from pool (or allocate if empty)       │
│   Put() ──▶ Reset span and return to pool                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Core API Design

### 3.1 Client Initialization

```go
package main

import (
    "github.com/intercept-ai/intercept-go"
)

func main() {
    // Minimal setup
    client, err := intercept.New(
        intercept.WithAPIKey("int_..."),
    )
    if err != nil {
        log.Fatal(err)
    }
    defer client.Shutdown(context.Background())

    // Full configuration
    client, err := intercept.New(
        intercept.WithAPIKey("int_..."),
        intercept.WithProjectID("proj_..."),
        intercept.WithEnvironment("production"),
        intercept.WithRelease("v1.2.3"),
        intercept.WithBaseURL("https://api.intercept.dev"),
        intercept.WithSampleRate(1.0),
        intercept.WithBatchSize(100),
        intercept.WithFlushInterval(5 * time.Second),
        intercept.WithMaxQueueSize(10000),
        intercept.WithDebug(true),
    )
}
```

### 3.2 Trace API

```go
// Create trace with context
ctx, trace := client.StartTrace(ctx, "customer-support-query",
    intercept.WithUserID("user-123"),
    intercept.WithSessionID("sess-abc"),
    intercept.WithMetadata(map[string]any{"priority": "high"}),
    intercept.WithTags("production", "premium-user"),
)
defer trace.End()

// Get current trace from context
trace := intercept.TraceFromContext(ctx)
if trace != nil {
    trace.SetMetadata("key", "value")
}
```

### 3.3 Span API

```go
// Create span
ctx, span := client.StartSpan(ctx, "process-request",
    intercept.WithSpanType(intercept.SpanTypeLLM),
)
defer span.End()

// Set span data
span.SetInput(map[string]any{"query": "..."})
span.SetOutput(map[string]any{"response": "..."})
span.SetError(err)

// LLM-specific
span.SetModel("gpt-4")
span.SetTokens(100, 50) // prompt, completion
span.SetCost(0.0045)

// Nested spans (automatic parent linking via context)
func processRequest(ctx context.Context) error {
    ctx, span := client.StartSpan(ctx, "process-request")
    defer span.End()

    // Child span
    ctx, childSpan := client.StartSpan(ctx, "call-llm")
    defer childSpan.End()
    
    return nil
}
```

### 3.4 Event API

```go
// Log event to current span
span.Event("cache-miss",
    intercept.EventTypeMetric,
    intercept.EventLevelInfo,
    intercept.WithEventMessage("Cache miss for key"),
    intercept.WithEventAttributes(map[string]any{
        "key": "user_123",
        "cache": "redis",
    }),
)

// Log error event
span.Event("validation-error",
    intercept.EventTypeError,
    intercept.EventLevelError,
    intercept.WithEventMessage("Invalid input format"),
)
```

### 3.5 Session API

```go
// Create session context
ctx = intercept.WithSession(ctx, "sess-123", "user-456")

// All traces in this context belong to the session
ctx, trace := client.StartTrace(ctx, "turn-1")
defer trace.End()

// Get session from context
sessionID := intercept.SessionFromContext(ctx)
```

---

## 4. Context Propagation

### 4.1 Context Keys

```go
type contextKey int

const (
    traceContextKey contextKey = iota
    spanContextKey
    sessionContextKey
)

// Store in context
ctx = context.WithValue(ctx, traceContextKey, trace)

// Retrieve from context
trace, ok := ctx.Value(traceContextKey).(*Trace)
```

### 4.2 Helper Functions

```go
// Get trace from context
func TraceFromContext(ctx context.Context) *Trace

// Get span from context
func SpanFromContext(ctx context.Context) *Span

// Get session ID from context
func SessionFromContext(ctx context.Context) string

// Create context with session
func WithSession(ctx context.Context, sessionID, userID string) context.Context
```

### 4.3 Cross-Service Propagation

```go
// Inject trace context into HTTP headers
func InjectHTTP(ctx context.Context, headers http.Header)

// Extract trace context from HTTP headers
func ExtractHTTP(ctx context.Context, headers http.Header) context.Context

// Inject into gRPC metadata
func InjectGRPC(ctx context.Context) context.Context

// Extract from gRPC metadata
func ExtractGRPC(ctx context.Context) context.Context

// Header format (W3C Trace Context)
// traceparent: 00-<trace-id>-<span-id>-<flags>
// tracestate: intercept=<session-id>
```

---

## 5. Framework Integrations

### 5.1 HTTP Middleware (net/http)

```go
import "github.com/intercept-ai/intercept-go/middleware/http"

// Standard library
mux := http.NewServeMux()
mux.Handle("/api/", intercepthttp.Middleware(client)(handler))

// With options
middleware := intercepthttp.Middleware(client,
    intercepthttp.WithSpanName(func(r *http.Request) string {
        return r.Method + " " + r.URL.Path
    }),
    intercepthttp.WithIgnorePaths("/health", "/metrics"),
    intercepthttp.WithCaptureRequestBody(true),
    intercepthttp.WithCaptureResponseBody(true),
)
```

### 5.2 Gin Middleware

```go
import "github.com/intercept-ai/intercept-go/middleware/gin"

router := gin.New()
router.Use(interceptgin.Middleware(client))

// With options
router.Use(interceptgin.Middleware(client,
    interceptgin.WithSpanName(func(c *gin.Context) string {
        return c.Request.Method + " " + c.FullPath()
    }),
))
```

### 5.3 Echo Middleware

```go
import "github.com/intercept-ai/intercept-go/middleware/echo"

e := echo.New()
e.Use(interceptecho.Middleware(client))
```

### 5.4 Fiber Middleware

```go
import "github.com/intercept-ai/intercept-go/middleware/fiber"

app := fiber.New()
app.Use(interceptfiber.Middleware(client))
```

### 5.5 gRPC Interceptors

```go
import "github.com/intercept-ai/intercept-go/middleware/grpc"

// Server interceptors
server := grpc.NewServer(
    grpc.UnaryInterceptor(interceptgrpc.UnaryServerInterceptor(client)),
    grpc.StreamInterceptor(interceptgrpc.StreamServerInterceptor(client)),
)

// Client interceptors
conn, err := grpc.Dial(address,
    grpc.WithUnaryInterceptor(interceptgrpc.UnaryClientInterceptor(client)),
    grpc.WithStreamInterceptor(interceptgrpc.StreamClientInterceptor(client)),
)
```

### 5.6 OpenAI Client Wrapper

```go
import (
    "github.com/sashabaranov/go-openai"
    interceptopenai "github.com/intercept-ai/intercept-go/integrations/openai"
)

// Wrap OpenAI client
openaiClient := openai.NewClient("sk-...")
wrappedClient := interceptopenai.Wrap(openaiClient, client)

// All calls are automatically traced
resp, err := wrappedClient.CreateChatCompletion(ctx, openai.ChatCompletionRequest{
    Model: openai.GPT4,
    Messages: []openai.ChatCompletionMessage{
        {Role: "user", Content: "Hello"},
    },
})
// Creates span with:
// - type: "llm"
// - model: "gpt-4"
// - tokens: prompt + completion
// - cost calculation
```

### 5.7 Integration Matrix

| Framework | Type | Tracing | Metrics | Headers |
|-----------|------|---------|---------|---------|
| net/http | Middleware | ✓ | ✓ | ✓ |
| Gin | Middleware | ✓ | ✓ | ✓ |
| Echo | Middleware | ✓ | ✓ | ✓ |
| Fiber | Middleware | ✓ | ✓ | ✓ |
| Chi | Middleware | ✓ | ✓ | ✓ |
| gRPC | Interceptor | ✓ | ✓ | ✓ |
| OpenAI | Wrapper | ✓ | ✓ | - |
| Anthropic | Wrapper | ✓ | ✓ | - |

---

## 6. Transport Layer

### 6.1 Batching Implementation

```go
type Batcher struct {
    spans     chan *Span
    batch     []*Span
    mu        sync.Mutex
    ticker    *time.Ticker
    batchSize int
    done      chan struct{}
}

// Non-blocking send
func (b *Batcher) Add(span *Span) {
    select {
    case b.spans <- span:
    default:
        // Queue full, drop span (configurable behavior)
        metrics.DroppedSpans.Inc()
    }
}

// Background worker
func (b *Batcher) run() {
    for {
        select {
        case span := <-b.spans:
            b.batch = append(b.batch, span)
            if len(b.batch) >= b.batchSize {
                b.flush()
            }
        case <-b.ticker.C:
            b.flush()
        case <-b.done:
            b.flush()
            return
        }
    }
}
```

### 6.2 HTTP Client Configuration

```go
transport := &http.Transport{
    MaxIdleConns:        100,
    MaxIdleConnsPerHost: 100,
    IdleConnTimeout:     90 * time.Second,
    DisableCompression:  false,
}

client := &http.Client{
    Transport: transport,
    Timeout:   30 * time.Second,
}
```

### 6.3 Retry Policy

```go
type RetryPolicy struct {
    MaxRetries     int
    InitialBackoff time.Duration
    MaxBackoff     time.Duration
    Multiplier     float64
    Jitter         float64
}

var DefaultRetryPolicy = RetryPolicy{
    MaxRetries:     5,
    InitialBackoff: 1 * time.Second,
    MaxBackoff:     30 * time.Second,
    Multiplier:     2.0,
    Jitter:         0.1,
}

// Retryable status codes
var retryableCodes = map[int]bool{
    429: true, // Too Many Requests
    500: true, // Internal Server Error
    502: true, // Bad Gateway
    503: true, // Service Unavailable
    504: true, // Gateway Timeout
}
```

---

## 7. Configuration

### 7.1 Options Pattern

```go
type Config struct {
    APIKey        string
    ProjectID     string
    Environment   string
    Release       string
    BaseURL       string
    SampleRate    float64
    BatchSize     int
    FlushInterval time.Duration
    MaxQueueSize  int
    Debug         bool
}

type Option func(*Config)

func WithAPIKey(key string) Option {
    return func(c *Config) {
        c.APIKey = key
    }
}

func WithEnvironment(env string) Option {
    return func(c *Config) {
        c.Environment = env
    }
}

// Apply options
func New(opts ...Option) (*Client, error) {
    cfg := defaultConfig()
    for _, opt := range opts {
        opt(&cfg)
    }
    return newClient(cfg)
}
```

### 7.2 Environment Variables

| Variable | Description |
|----------|-------------|
| `INTERCEPT_API_KEY` | API key |
| `INTERCEPT_PROJECT_ID` | Project ID |
| `INTERCEPT_ENVIRONMENT` | Environment name |
| `INTERCEPT_RELEASE` | Release version |
| `INTERCEPT_BASE_URL` | Server URL |
| `INTERCEPT_SAMPLE_RATE` | Sampling rate |
| `INTERCEPT_DEBUG` | Debug mode |
| `INTERCEPT_DISABLED` | Disable SDK |

### 7.3 Config from Environment

```go
// Auto-load from environment
client, err := intercept.New(
    intercept.WithConfigFromEnv(),
)

// Override specific values
client, err := intercept.New(
    intercept.WithConfigFromEnv(),
    intercept.WithDebug(true), // Override
)
```

---

## 8. Error Handling

### 8.1 Error Types

```go
var (
    ErrNotInitialized = errors.New("intercept: client not initialized")
    ErrInvalidAPIKey  = errors.New("intercept: invalid API key")
    ErrQueueFull      = errors.New("intercept: span queue full")
    ErrShutdown       = errors.New("intercept: client shutdown")
)

// Wrapped errors
type APIError struct {
    StatusCode int
    Message    string
    RequestID  string
}

func (e *APIError) Error() string {
    return fmt.Sprintf("intercept: API error %d: %s", e.StatusCode, e.Message)
}
```

### 8.2 Graceful Degradation

```go
// Spans are never blocking
func (c *Client) StartSpan(ctx context.Context, name string) (context.Context, *Span) {
    if c == nil || c.disabled {
        return ctx, noopSpan
    }
    // ...
}

// No-op span for disabled SDK
var noopSpan = &Span{noop: true}

func (s *Span) End() {
    if s.noop {
        return
    }
    // ...
}
```

### 8.3 Shutdown

```go
// Graceful shutdown with timeout
func (c *Client) Shutdown(ctx context.Context) error {
    // Stop accepting new spans
    c.disabled = true
    
    // Flush remaining spans
    if err := c.Flush(ctx); err != nil {
        return err
    }
    
    // Wait for workers to finish
    select {
    case <-c.done:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

---

## 9. Testing Strategy

### 9.1 Test Categories

| Category | Coverage Target |
|----------|-----------------|
| Unit tests | 90% |
| Integration tests | 80% |
| Benchmarks | Hot paths |
| Race detection | All tests |

### 9.2 Testing Utilities

```go
import "github.com/intercept-ai/intercept-go/testing"

// Mock client for testing
func TestMyFunction(t *testing.T) {
    client := intercepttest.NewMockClient()
    
    ctx, span := client.StartSpan(context.Background(), "test")
    span.End()
    
    spans := client.Spans()
    assert.Len(t, spans, 1)
    assert.Equal(t, "test", spans[0].Name)
}

// Capture spans without sending
func TestWithCapture(t *testing.T) {
    client, capture := intercepttest.NewCaptureClient()
    
    myFunction(client)
    
    spans := capture.Spans()
    // Assert on captured spans
}
```

### 9.3 Benchmarks

```go
func BenchmarkStartSpan(b *testing.B) {
    client, _ := intercept.New(intercept.WithAPIKey("test"))
    ctx := context.Background()
    
    b.ResetTimer()
    b.ReportAllocs()
    
    for i := 0; i < b.N; i++ {
        _, span := client.StartSpan(ctx, "benchmark")
        span.End()
    }
}

// Target: < 1000 ns/op, 0 allocs/op
```

---

## 10. Package Structure

```
intercept-go/
├── client.go              # Client implementation
├── tracer.go              # Tracer
├── span.go                # Span
├── trace.go               # Trace
├── event.go               # Event
├── context.go             # Context propagation
├── sampler.go             # Sampling
├── config.go              # Configuration
├── options.go             # Functional options
├── transport.go           # HTTP transport
├── batcher.go             # Batch queue
├── errors.go              # Error types
│
├── middleware/
│   ├── http/
│   │   └── middleware.go  # net/http middleware
│   ├── gin/
│   │   └── middleware.go  # Gin middleware
│   ├── echo/
│   │   └── middleware.go  # Echo middleware
│   ├── fiber/
│   │   └── middleware.go  # Fiber middleware
│   └── grpc/
│       └── interceptor.go # gRPC interceptors
│
├── integrations/
│   ├── openai/
│   │   └── wrapper.go     # OpenAI wrapper
│   └── anthropic/
│       └── wrapper.go     # Anthropic wrapper
│
├── propagation/
│   ├── http.go            # HTTP header propagation
│   └── grpc.go            # gRPC metadata propagation
│
├── testing/
│   ├── mock.go            # Mock client
│   └── capture.go         # Span capture
│
├── internal/
│   ├── pool/
│   │   └── span.go        # Span pool
│   └── util/
│       └── id.go          # ID generation
│
├── examples/
│   ├── basic/
│   ├── http/
│   ├── grpc/
│   └── openai/
│
├── go.mod
├── go.sum
├── README.md
├── CHANGELOG.md
└── LICENSE
```

### 10.1 Dependencies

```go
module github.com/intercept-ai/intercept-go

go 1.21

require (
    // No external dependencies for core package
)

// Optional dependencies in subpackages
// middleware/gin -> github.com/gin-gonic/gin
// middleware/echo -> github.com/labstack/echo/v4
// integrations/openai -> github.com/sashabaranov/go-openai
```

---

## 11. Release Plan

### 11.1 Version Strategy

| Version | Description |
|---------|-------------|
| v0.1.0 | Alpha - Core tracing |
| v0.2.0 | Alpha - Middleware |
| v0.9.0 | Beta - Feature complete |
| v1.0.0 | Stable release |

### 11.2 Release Checklist

- [ ] All tests passing (including race detector)
- [ ] Benchmarks within targets
- [ ] Documentation complete
- [ ] Examples working
- [ ] CHANGELOG updated
- [ ] Version tagged
- [ ] Go module published

### 11.3 Week 15-16 Deliverables

| Week | Deliverables |
|------|--------------|
| 15 | Core SDK, Context propagation, HTTP middleware |
| 16 | gRPC interceptors, OpenAI wrapper, Release |

### 11.4 Success Criteria

- [ ] `go get github.com/intercept-ai/intercept-go` works
- [ ] Zero-allocation span creation
- [ ] HTTP middleware traces requests
- [ ] gRPC interceptors work
- [ ] OpenAI calls auto-instrumented
- [ ] < 1μs overhead per span

---

## Appendix

### A. API Reference Summary

```go
// Client
func New(opts ...Option) (*Client, error)
func (c *Client) StartTrace(ctx, name, ...TraceOption) (context.Context, *Trace)
func (c *Client) StartSpan(ctx, name, ...SpanOption) (context.Context, *Span)
func (c *Client) Flush(ctx context.Context) error
func (c *Client) Shutdown(ctx context.Context) error

// Trace
func (t *Trace) End()
func (t *Trace) SetMetadata(key string, value any)

// Span
func (s *Span) End()
func (s *Span) SetInput(data any)
func (s *Span) SetOutput(data any)
func (s *Span) SetError(err error)
func (s *Span) SetModel(model string)
func (s *Span) SetTokens(prompt, completion int)
func (s *Span) SetCost(cost float64)
func (s *Span) Event(name string, eventType, level EventType, opts ...EventOption)

// Context
func TraceFromContext(ctx context.Context) *Trace
func SpanFromContext(ctx context.Context) *Span
func SessionFromContext(ctx context.Context) string
func WithSession(ctx context.Context, sessionID, userID string) context.Context
```

### B. Span Types

```go
const (
    SpanTypeLLM       SpanType = "llm"
    SpanTypeTool      SpanType = "tool"
    SpanTypeRetrieval SpanType = "retrieval"
    SpanTypeEmbedding SpanType = "embedding"
    SpanTypeAgent     SpanType = "agent"
    SpanTypeChain     SpanType = "chain"
    SpanTypeCustom    SpanType = "custom"
)
```

---

*Document Version: 1.0*  
*Last Updated: December 2024*  
*Related: [Server Plan](../server/server-plan.md)*

