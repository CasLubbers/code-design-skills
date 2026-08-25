# Pattern catalog

23 Gang of Four patterns. Each entry: what it is for, when it fits, when it does not, and a minimal sketch. Sketches are TypeScript for brevity; the structure is language-neutral.

Read the gate in [SKILL.md](../SKILL.md) before applying any of these.

---

## Creational

### Factory Method

**Intent.** Defer the choice of concrete class to a subclass or to a function, so callers depend on the interface only.

**Use when** the concrete type depends on input, config, or environment, and you want that decision in one place.
**Avoid when** there is one implementation, or a plain constructor call reads fine.

```ts
function createParser(kind: "json" | "csv"): Parser {
  return kind === "json" ? new JsonParser() : new CsvParser()
}
```

**Note.** In practice a module-level function beats the classical subclass hierarchy. A map from key to constructor beats a growing `switch`.

### Abstract Factory

**Intent.** Create families of related objects that must be used together, without naming concrete classes.

**Use when** swapping a whole coherent set at once — a UI toolkit per platform, a driver set per cloud, real vs in-memory infrastructure in tests.
**Avoid when** the objects are not actually related. Two unrelated factories are clearer than one that returns both.

```ts
interface StorageFactory { blobs(): BlobStore; queues(): QueueStore }
class AwsStorage implements StorageFactory { /* S3 + SQS */ }
class LocalStorage implements StorageFactory { /* disk + array */ }
```

### Builder

**Intent.** Assemble a complex object step by step, separating construction from representation.

**Use when** a constructor has many optional parameters, construction happens in stages, or the object should be immutable once built.
**Avoid when** the language has keyword/default arguments or object literals — Python and TypeScript usually make Builder redundant.

```ts
new QueryBuilder().from("users").where("active", true).limit(10).build()
```

### Prototype

**Intent.** Create new objects by copying an existing configured instance.

**Use when** construction is expensive or the configuration is easier to copy than to describe, e.g. cloning a shape in an editor.
**Avoid when** a constructor or a factory works. Deep-vs-shallow copy bugs are a real cost.

```ts
const template = { retries: 3, timeout: 5_000 }
const config = structuredClone(template)
```

### Singleton

**Intent.** Guarantee one instance with a global access point.

**Use when** genuinely one resource must exist process-wide *and* nothing else works — a connection pool, a metrics registry.
**Avoid when** you mean "convenient global". Singletons hide dependencies, break test isolation, and turn into shared mutable state.

```ts
// Prefer: create once at startup, pass it in.
const db = createPool(config)
new UserRepository(db)
```

**Note.** A module-level constant is the idiomatic Singleton in Python and TypeScript. If it must be a Singleton, still inject it — pass the instance rather than reaching for a global inside.

---

## Structural

### Adapter

**Intent.** Translate one interface into the one your code expects.

**Use when** wrapping a third-party library, a legacy API, or a vendor SDK you do not control.
**Avoid when** you own both sides — change the interface instead of papering over it.

```ts
class StripeAdapter implements PaymentGateway {
  constructor(private stripe: Stripe) {}
  charge(cents: number) { return this.stripe.paymentIntents.create({ amount: cents }) }
}
```

**Note.** The single most reliably useful pattern in the catalog. An adapter per external dependency keeps vendor types out of your domain and makes the dependency swappable and mockable.

### Bridge

**Intent.** Split an abstraction from its implementation so both vary independently.

**Use when** you face a genuine two-axis explosion — shapes × renderers, notifications × transports — and the subclass count is multiplying.
**Avoid when** only one axis actually varies. Bridge is the most over-applied structural pattern.

```ts
class Notification { constructor(protected channel: Channel) {} }
class UrgentNotification extends Notification { /* uses any Channel */ }
```

### Composite

**Intent.** Treat individual objects and compositions of objects uniformly through one interface.

**Use when** the data is genuinely a tree and clients should not care about leaf vs branch — file systems, UI trees, nested permission groups.
**Avoid when** the structure is flat, or when leaf and container really do behave differently and the shared interface forces meaningless methods.

```ts
interface Node { size(): number }
class File implements Node { size() { return this.bytes } }
class Folder implements Node { size() { return this.children.reduce((n, c) => n + c.size(), 0) } }
```

### Decorator

**Intent.** Add responsibilities to an individual object at runtime by wrapping it.

**Use when** behaviours combine in arbitrary orders per instance — retry, cache, log, rate-limit around the same client.
**Avoid when** the combinations are fixed and few; a parameter or a subclass is simpler. Deep wrapping wrecks stack traces.

```ts
const client = withRetry(withCache(new HttpClient()))
```

**Note.** In functional languages this is just composition of higher-order functions. Prefer that.

### Facade

**Intent.** Offer one simplified entry point to a complex subsystem.

**Use when** callers must currently orchestrate several objects in a fixed order to do one obvious thing.
**Avoid when** the facade becomes a dumping ground that forwards everything — that is a god object with a nicer name.

```ts
class Checkout {
  place(order: Order) { this.inventory.reserve(order); this.payment.charge(order); this.shipping.schedule(order) }
}
```

### Flyweight

**Intent.** Share immutable intrinsic state across many objects to cut memory.

**Use when** you have measured a memory problem caused by a very large number of similar objects — glyphs, tiles, particles.
**Avoid when** you have not measured. This is an optimisation, not a design.

```ts
const glyphs = new Map<string, Glyph>() // shared; position stays with the caller
```

### Proxy

**Intent.** Stand in for another object to control access to it.

**Use when** you need laziness, access control, caching, or remoting — and the caller should not know.
**Avoid when** the caller *should* know: hidden network calls behind an innocent-looking property are a debugging trap.

```ts
class LazyImage implements Image {
  private real?: Image
  render() { (this.real ??= loadImage(this.path)).render() }
}
```

---

## Behavioral

### Chain of Responsibility

**Intent.** Pass a request along a chain until a handler takes it.

**Use when** the handler set is dynamic or configurable — middleware, validation pipelines, event escalation.
**Avoid when** the handlers are fixed and few; an ordered list plus a loop is clearer than a linked chain.

```ts
const pipeline = [authenticate, authorize, rateLimit, handle]
```

### Command

**Intent.** Turn a request into an object so it can be stored, queued, logged, or undone.

**Use when** you need undo/redo, a job queue, a transaction log, or macro recording.
**Avoid when** you just want to call a function — in a language with closures, that is a closure.

```ts
interface Command { execute(): void; undo(): void }
class AddText implements Command { /* … */ }
```

### Interpreter

**Intent.** Represent a grammar and evaluate sentences in it.

**Use when** you own a small stable DSL — a filter expression, a rules language.
**Avoid when** the grammar will grow. Use a real parser generator or an existing expression library. Rarely the right answer.

### Iterator

**Intent.** Traverse a collection without exposing its internal representation.

**Use when** writing a custom container, or streaming results lazily from a paginated API.
**Avoid when** the language already provides it — implement the built-in protocol (`Symbol.iterator`, `__iter__`, generators) rather than a bespoke iterator class.

```ts
function* pages(url: string) { /* yield each page */ }
```

### Mediator

**Intent.** Route interactions between components through one object so they stop referencing each other.

**Use when** many-to-many coupling has become unmanageable — complex form fields, chat rooms, workflow coordination.
**Avoid when** the mediator absorbs all the logic and becomes the god object it was meant to prevent.

### Memento

**Intent.** Capture an object's internal state so it can be restored later, without exposing its internals.

**Use when** implementing undo, checkpoints, or snapshots of an editor or game state.
**Avoid when** the state is large or the object is already immutable — with immutable values, keeping old references *is* the memento.

### Observer

**Intent.** Let many dependents react when one object's state changes.

**Use when** a change has an open-ended set of consequences and the publisher must not know its subscribers — domain events, UI reactivity.
**Avoid when** there is exactly one consequence: call it directly. Observers make control flow non-obvious and leak memory when nobody unsubscribes.

```ts
emitter.on("order.placed", sendConfirmation)
emitter.on("order.placed", updateInventory)
```

**Note.** Always define how subscriptions end. An unsubscribe path is not optional.

### State

**Intent.** Let an object change behaviour when its internal state changes, by delegating to a state object.

**Use when** you have a genuine state machine with several states and transitions, and conditionals on a `status` field are spread across many methods.
**Avoid when** there are two states — a boolean is fine. Keep the transition table in one place; scattered transitions are worse than the `if` chain you replaced.

```ts
interface OrderState { cancel(o: Order): OrderState }
class Pending implements OrderState { cancel(o) { return new Cancelled() } }
class Shipped implements OrderState { cancel(o) { throw new Error("too late") } }
```

### Strategy

**Intent.** Encapsulate interchangeable algorithms behind one interface.

**Use when** the algorithm varies per call, per tenant, or per config — pricing rules, retry policies, sort orders.
**Avoid when** there is one algorithm, or the "strategies" differ only by a constant.

```ts
type Pricing = (order: Order) => Money
const strategies: Record<Tier, Pricing> = { free: …, pro: …, enterprise: … }
```

**Note.** In Python and TypeScript a function is a strategy. Skip the interface and the classes; a map of functions is the whole pattern.

### Template Method

**Intent.** Fix an algorithm's skeleton in a base class and let subclasses fill in steps.

**Use when** several variants share a strict order of operations and differ in one or two steps — an import pipeline of fetch → parse → validate → save.
**Avoid when** the variation is bigger than the shared part; prefer Strategy, which composes instead of inheriting. Inheritance-based reuse is rigid.

```ts
abstract class Importer {
  run() { this.validate(this.parse(this.fetch())); }
  protected abstract parse(raw: string): Row[]
}
```

### Visitor

**Intent.** Add a new operation over a fixed type hierarchy without editing those types.

**Use when** the *types* are stable but the *operations* keep growing — AST passes, compiler stages, document exporters.
**Avoid when** the types change more often than the operations: every new type forces edits to every visitor. Pattern matching or a tagged union with a `switch` covers most cases with far less machinery.

```ts
interface NodeVisitor { visitLiteral(n: Literal): void; visitBinary(n: Binary): void }
```

**Note.** The most expensive pattern here in ceremony. Be sure the operations-vs-types axis really points that way before paying for it.
