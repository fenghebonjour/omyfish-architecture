# OMyFish Architecture

This document describes the system as built, updated 2026-12-18. Parts of it run only in the full development stack (the shop, Kafka, Redis, the web client): section 7 says what serves the iPhone app. Where something is a deliberate simplification, it's called out as one.

## 1. System context (C4 level 1)

```mermaid
flowchart LR
    angler(["Angler<br/>iOS app / web browser"])
    omyfish["OMyFish platform<br/>forecasts · species ID · catch log ·<br/>regulations · tackle shop"]
    weather["Weather providers<br/>Visual Crossing, Environment Canada"]
    tides["NOAA CO-OPS<br/>tide stations"]
    gov["Quebec government sources<br/>fishing-zone layer, catch limits,<br/>fish consumption dataset"]
    llm["Groq API<br/>LLM inference"]
    stripe["Stripe<br/>payments"]

    angler -->|HTTPS / JSON| omyfish
    omyfish --> weather
    omyfish --> tides
    omyfish --> gov
    omyfish --> llm
    omyfish <-->|checkout + webhooks| stripe
```

Catch limits and seasons come from the official per-zone regulation tables, parsed into a versioned snapshot per zone (source URLs and file hashes recorded) and refreshed each season. The live web page is not used as the source because it hides waterbody exceptions. Zone boundaries also come from a stored copy of the official layer, refreshed each spring. Consumption advisories are read live from the government service.

## 2. Containers (C4 level 2)

```mermaid
flowchart TB
    client(["iOS app · Next.js web"])

    subgraph edge["Edge"]
        proxy["Caddy<br/>TLS termination"]
        gw["api-gateway<br/>Spring Cloud Gateway<br/>JWT validation · rate limits · routing"]
    end

    subgraph services["Domain services (Java 21 / Spring Boot 3)"]
        idn["identity-service<br/>accounts · JWT · subscriptions · billing"]
        spc["species-service<br/>species catalog · AI orchestration"]
        obs["observation-service<br/>catch log · trips · spots · PostGIS"]
        ntf["notification-service<br/>event consumers · inbox API"]
        shp["shop-service (not in production)<br/>catalog · cart · checkout · orders"]
    end

    ai["ai-service (Python / FastAPI)<br/>species ID · Bite Score · regulations Q&A<br/>internal only"]

    subgraph data["Data and messaging"]
        pg[("PostgreSQL + PostGIS")]
        mongo[("MongoDB")]
        s3[("MinIO / S3")]
        redis[("Redis")]
        rmq{{"RabbitMQ<br/>quorum queues"}}
        kafka{{"Kafka"}}
    end

    client --> proxy --> gw
    gw --> idn & spc & obs & ntf & shp
    spc -->|HTTP| ai
    idn --> pg
    obs --> pg
    ntf --> pg
    shp --> pg
    spc --> mongo
    shp --> s3
    shp --> redis
    spc -- FishIdentified --> rmq
    obs -- ObservationCreated --> rmq
    rmq --> ntf
    shp -- OrderPlaced --> kafka
    kafka --> ntf
    kafka --> shp
```

| Container | Responsibility |
|---|---|
| **api-gateway** | Single public entry point. Validates the JWT, then forwards the caller's identity to downstream services as `X-User-Id` / `X-User-Email` / `X-User-Role` headers. It first strips any such headers the client sent, so identity can't be spoofed. Rate limits per signed-in user, else per phone address, on the expensive routes (species ID, forecasts, rules questions) and on the public map; login and registration are limited per address. |
| **identity-service** | Registration, login, refresh tokens, API keys, subscription lifecycle (trial → active → past-due/canceled), Stripe webhooks with event de-duplication. |
| **species-service** | Species catalog (MongoDB). Orchestrates the AI service for identification, Bite Score forecasts and regulation lookups. Keeps no photo: an image sent for identification is dropped once it's classified. Publishes `FishIdentified`. |
| **observation-service** | The catch log: create/list/delete observations, PostGIS location column with a GIST index. Every catch is private to its owner; the early public GeoJSON feed was removed for that reason. Also trips, built automatically from catches close in time and place, a small thumbnail per catch, anglers' reviews of public spots (only totals are public), and private spots sealed with AES-256-GCM. Publishes `ObservationCreated` through a transactional outbox. |
| **notification-service** | Consumes domain events and turns them into a per-user notification inbox (`GET /api/v1/notifications`, `PUT /{id}/read`). |
| **shop-service** | Product catalog (Redis + in-process cache, read/write datasource routing), carts for both guests and signed-in users, Stripe checkout, orders and returns. Order events go to Kafka for an ordered, replayable ledger. |
| **ai-service** | The ML and forecasting domain. Never exposed publicly: it's reached only through species-service and observation-service, behind the gateway, so authentication, entitlements and rate limits are enforced in one place. |

## 3. Inside a service: hexagonal architecture (C4 level 3)

Every Java service follows the same ports-and-adapters layout. `observation-service`:

```mermaid
flowchart LR
    subgraph in["Inbound adapters"]
        rest["ObservationController<br/>REST"]
        amqpIn["FishIdentifiedConsumer<br/>RabbitMQ"]
    end

    subgraph core["Application + domain<br/>(no Spring imports)"]
        portIn[/"CreateObservationUseCase<br/>Get / List / Delete use cases"/]
        svc["ObservationService"]
        dom["Observation aggregate<br/>GpsCoordinates, ExifMetadata<br/>ObservationCreatedEvent"]
        portOut[/"ObservationRepository<br/>EventPublisherPort"/]
    end

    subgraph out["Outbound adapters"]
        jpa["ObservationRepositoryAdapter<br/>JPA + Hibernate Spatial"]
        outbox["OutboxEventPublisher<br/>writes the outbox row"]
        job["OutboxPublisherJob<br/>relays to RabbitMQ"]
        minio["MinIOStorageAdapter"]
    end

    subgraph cfg["config/"]
        wiring["AppConfig<br/>wires ports to adapters;<br/>adds the @Transactional boundary"]
    end

    rest --> portIn
    amqpIn --> portIn
    portIn --> svc --> dom
    svc --> portOut
    portOut -.implemented by.-> jpa
    portOut -.implemented by.-> outbox
    outbox --> job
    wiring -.-> svc
```

The rules that keep it honest:

- `domain/` and `application/` contain no framework imports. Use cases are plain Java and are unit-tested without Spring.
- Inbound ports (`domain/port/in`) are what the outside world may ask for. Outbound ports (`domain/port/out`) are what the core needs, and adapters implement them.
- Transactions are a wiring concern, not a domain concern. `config/` wraps the use case in a `@Transactional` decorator, so the core stays framework-free while the observation insert and its outbox row still commit atomically. See [`samples/hexagonal/`](samples/hexagonal/).

## 4. Event flow

```mermaid
sequenceDiagram
    autonumber
    participant App as iOS / web
    participant GW as api-gateway
    participant SP as species-service
    participant AI as ai-service
    participant OB as observation-service
    participant DB as PostgreSQL
    participant MQ as RabbitMQ
    participant NT as notification-service

    App->>GW: POST /api/v1/species/identify (photo)
    GW->>SP: forward + X-User-Id
    SP->>AI: classify image
    AI-->>SP: top-K species + confidence
    SP--)MQ: FishIdentified
    SP-->>App: predictions (the photo is not kept)

    App->>GW: POST /api/v1/observations {species, lat/lon, thumbnail}
    GW->>OB: forward + X-User-Id
    OB->>DB: BEGIN, insert observation + thumbnail, insert outbox row, COMMIT
    OB-->>App: 201 Created
    loop every 5 s
        OB->>DB: read unpublished outbox rows
        OB--)MQ: ObservationCreated
        OB->>DB: mark published
    end
    MQ--)NT: ObservationCreated
    NT->>NT: skip if eventId already processed
    NT->>DB: insert notification
```

The full photo never stays on the server. The phone makes a small thumbnail with no metadata and sends it only when the angler saves the catch; it's deleted with the catch or the account. An earlier version stored the photo at identification time and referenced it by key: simpler, but it kept photos nobody had asked to keep.

**Delivery guarantees:**

| Concern | Mechanism |
|---|---|
| Event lost if the service crashes between the DB write and the broker publish | Transactional outbox: the event row commits in the same transaction as the aggregate ([`samples/outbox/`](samples/outbox/)) |
| Event delivered twice (relay crash after send, broker redelivery) | At-least-once delivery accepted; consumers de-duplicate by `eventId` ([`samples/messaging/`](samples/messaging/)) |
| Broker node loss | RabbitMQ quorum queues (Raft-replicated) |
| Payment webhook retried by Stripe | `ProcessedWebhookEvent` table de-duplicates by Stripe event id |
| Client retries a checkout | Idempotency keys recorded per request |

**Why two brokers:** RabbitMQ carries the domain events (`omyfish.species` and `omyfish.observations` topic exchanges), where routing flexibility matters. Kafka is used only for shop orders, where per-SKU partition ordering and replay for the order ledger matter. It's a scoped addition, not a migration.

## 5. Data

| Store | Owner | Why this store |
|---|---|---|
| PostgreSQL + PostGIS | identity, observation, notification, shop | Relational integrity; `GEOMETRY(Point, 4326)` with a GIST index for spatial queries |
| MongoDB | species | Read-mostly, flexible-schema reference data with no relational needs |
| MinIO / S3 | shop | Product images, addressed by storage key. Catch thumbnails are small enough to live in PostgreSQL and be deleted with their catch |
| Redis | shop | Shared second-level catalog cache in front of the in-process cache |

Schemas are versioned SQL migrations (Flyway), applied by each service on startup.

## 6. Security

- **Authentication:** HMAC-signed JWT access tokens plus refresh tokens. The auth response is `{token, refreshToken, userId, email, role}`.
- **Trust boundary at the gateway.** Downstream services read identity only from gateway-set headers. The gateway deletes client-supplied identity headers before setting its own, including on routes that also allow anonymous access (guest checkout).
- **Rate limiting** per signed-in user, else per phone address: species ID 10/min, forecasts 30/min, rules questions 5/min, the public map 60/min plus a daily cap. Login and registration are limited too, always per address. Fixed windows, held in memory.
- **The public map can't be copied in one go:** exact positions only at city scale, counts when zoomed out.
- **The AI service is not internet-facing.** Its LLM-backed endpoint is per-token billed, so keeping it behind the gateway is a cost control as well as a security one.
- **Containers run as non-root.**

## 7. Deployment

Since December 2026 the app's backend runs on a single server with Docker Compose: the gateway, the identity, species, observation and notification services, the AI service, PostgreSQL, MongoDB and RabbitMQ. The shop, Kafka, Redis and the web client are left out, because the app doesn't use them. For launch scale this is the right trade-off: one machine, no cluster to operate. Merging to `main` deploys it once the tests have passed, with a health check and an automatic rollback. Backups are encrypted, run every night with a copy kept elsewhere, and a restore has been tested.

[`deploy/docker-compose.prod.yml`](deploy/docker-compose.prod.yml) is the plan published in November 2026 (Caddy for TLS); it's kept as an example and isn't the file in use.

**Path to Kubernetes.** The services are already stateless 12-factor containers with health endpoints, environment-only configuration and no shared local disk. Moving to Kubernetes is therefore a packaging change, not a redesign: one Deployment + Service per container, an Ingress for TLS, managed Postgres/object storage instead of the stateful containers, and an HPA on species-service and the AI service, the two CPU-bound paths. Two components need work before running more than one replica:

- the gateway's rate limiter is in-memory, so it moves to Redis;
- the outbox relay has no claim/lock step, so it needs `SELECT … FOR UPDATE SKIP LOCKED` or a leader lock.

Both are documented single-instance assumptions, not oversights.

## 8. Key decisions

| Decision | Alternatives considered | Why |
|---|---|---|
| Hexagonal per service | Layered MVC | The domain outlives its frameworks. Swapping RabbitMQ for Kafka or MinIO for S3 touches only adapters. |
| Transactional outbox | Publish after commit; distributed transaction | The only option that's both atomic and broker-agnostic, at the cost of seconds of delivery latency |
| Python AI service behind a Java backend | ML in the JVM | PyTorch has no JVM equivalent for this work. The HTTP boundary lets the model ship on its own cadence. |
| Versioned snapshot of the official regulation tables | Live page lookup; hand-copied dataset | The live page hides waterbody exceptions; a parsed, hashed snapshot is complete, testable, and refreshed each season |
| Deterministic forecasting, LLM only for language | LLM-generated forecasts | The 6-factor Bite Score is explainable and testable. Rules questions are answered by code; the LLM only writes tackle and technique answers ([case 1](cases/rules-not-llm.md)). |
| Single VPS with Compose at launch | Kubernetes from day one | Operating cost matched to real load, with a clear migration path (section 7) |

## 9. Testing

- Domain and application layers are unit-tested without Spring.
- Testcontainers integration tests (`*IT`) run against real PostgreSQL and RabbitMQ in CI, in a separate job so slow container start-up never blocks the fast unit-test signal.
- The AI service's forecasting and regulations engines have network-free test suites. The regulations Q&A also has an answer-correctness evaluation set, used to compare retrieval modes, prompts and models.
