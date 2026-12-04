# Not losing an event, in Java and in .NET

**Area:** backend · Java / Spring and .NET / ASP.NET Core
**Question it answers:** what does the same reliability guarantee cost in each ecosystem?

## The problem

When an angler logs a catch, the backend saves it, then publishes an `ObservationCreated` event to RabbitMQ so other services can react (notifications, for example). Two separate systems, no shared transaction:

- Save, then publish: a crash in between loses the event.
- Publish, then save: a failed save leaves an event about a catch that doesn't exist.

Both backends fix it with a **transactional outbox**: write the event to a table in the same database transaction as the catch, and let a separate step deliver it to the broker. Delivery becomes *at least once*, so the consumer must ignore duplicates.

Same pattern, two very different implementations.

## Java: the pattern written by hand

The domain stays framework-free (hexagonal: ports and adapters). The outbox is an adapter behind the `EventPublisherPort`, and a scheduled job relays the rows:

- `OutboxEventPublisher` writes the event as a row, inside the use case's transaction (a decorator applied at wiring time, so the application layer has no Spring imports).
- `OutboxPublisherJob` polls every 5 seconds, sends unpublished rows to RabbitMQ and marks them published.
- `ObservationCreatedConsumer` checks the event id first, so a redelivered event is a no-op.

**What it costs:** about a hundred lines, all ours to test and maintain. **What it gives:** every step is visible and debuggable, and the trade-offs are explicit. The relay's own documentation states its limit:

> Single instance only … a second replica would double-publish every row since there's no claim/lock step here.

Scaling it would mean claiming rows (`SELECT … FOR UPDATE SKIP LOCKED`) before sending. That's deliberately not built until a second instance exists.

Code: [`samples/outbox/`](../samples/outbox/), [`samples/messaging/`](../samples/messaging/), [`ARCHITECTURE.md` §4](../ARCHITECTURE.md#4-event-flow).

## .NET: the pattern as configuration

The command handler stages the catch and the event, then commits **once**:

```csharp
await _repo.AddAsync(obs, ct);

foreach (var evt in obs.PullDomainEvents())
    await _publisher.PublishAsync(evt, ct);

// Commits the observation row and the outbox message together — a crash between
// "save" and "publish" can no longer drop the event.
await _unitOfWork.SaveChangesAsync(ct);
```

MassTransit's EF Core outbox does the rest:

```csharp
x.AddEntityFrameworkOutbox<ObservationDbContext>(o =>
{
    o.UsePostgres();
    o.UseBusOutbox();
});
```

**What it costs:** a dependency whose internals you have to trust, and its own tables and migrations. **What it gives:** safe with several instances, retries and cleanup included, about ten lines of ours.

## How each is proven

A unit test can check that `SaveChangesAsync` runs once, but it can't prove an event ever reaches the broker. In .NET, an endpoint test posts a catch over HTTP through the real ASP.NET Core pipeline, against **real** Postgres and RabbitMQ in Testcontainers, then waits until the outbox table is empty. Only that proves the outbox drains.

## Which I'd choose

- **A small team, one instance, and a need to understand every failure:** the hand-written relay. It's easy to reason about at 2 a.m.
- **Several instances, or more than a couple of event types:** the library. A claim-and-lock step written by hand is exactly where subtle bugs live.

## What it shows

Knowing a framework is knowing what it does for you, and what you'd have to write without it.
