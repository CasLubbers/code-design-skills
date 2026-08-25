# Pattern anti-patterns

How patterns go wrong, how to spot it in review, and how to back one out.

## The core failure: pattern-first design

A pattern is a response to pressure that already exists. Choosing the pattern first and then bending the problem to fit produces code that is harder to read than the version with no pattern at all — and it is harder to remove later, because the indirection hides how little it does.

Symptom in conversation: the design discussion opens with "should this be a Factory or a Builder?" instead of "what change is painful right now?".

## Smells

**One implementation.** An interface with a single implementor and no test double is not abstraction, it is a second file to open. Delete the interface until the second implementation arrives.

**Speculative extension points.** Plugin registries, strategy maps, and hooks with one registered entry, added "so we can extend later". You cannot predict the axis of change; when it arrives it is usually not the one you built for.

**Naming without structure.** `UserManagerFactoryProvider`. Layered pattern names in an identifier signal that each layer added a level of indirection rather than a responsibility.

**Patterns for language features.** A Strategy interface with one method, implemented by three classes, in a language with first-class functions. An Iterator class where a generator works. A Singleton where a module constant works. This is the most common form of over-engineering in Python and TypeScript codebases.

**Indirection without a seam.** If following a call takes four hops through wrappers and none of them can be swapped, tested, or reused independently, the hops are cost with no benefit.

**Test difficulty.** If applying a pattern made a unit harder to test, the pattern is wrong. Well-placed seams make tests easier — that is most of what they are for.

**Wrapping to wrap.** A Decorator that only forwards, an Adapter between two interfaces you own, a Facade that exposes the same methods as the subsystem.

## The four most misapplied

### Singleton

Almost always a global in costume. It hides dependencies (nothing in the signature says the function touches a database), destroys test isolation (state leaks between tests, order matters), and blocks running two configurations in one process.

Fix: construct once at startup, pass it in. If a shared instance is genuinely required, still inject it rather than reaching for a global inside the function.

### Visitor

Pays a large ceremony cost to buy one thing: adding operations without touching types. That trade is only good when types are stable and operations grow. If new types keep arriving, every one forces an edit to every visitor — the exact rigidity the pattern claims to remove.

Fix: for a closed set, use a tagged union and a `switch`, or the language's pattern matching. Reach for Visitor when you are writing compiler-shaped code.

### Abstract Factory

Frequently applied to objects that are not a family. If the products can be chosen independently, they do not belong behind one factory — you have made two unrelated decisions inseparable.

Fix: separate factories, or plain constructor injection.

### Observer

Attractive because it decouples; expensive because it makes control flow invisible. Debugging "what runs when this fires" means grepping for subscriptions across the codebase. Unremoved subscriptions are a standard memory leak.

Fix: for exactly one consequence, call it directly. When you do use it, define the unsubscribe path at the same time as the subscribe path, and keep the event payload explicit.

## Review questions

Ask these when a pattern appears in a diff:

1. What concrete change does this make easier? Name the edit.
2. How many implementations exist today? (One is a red flag.)
3. Does a language feature cover it — a function, a generator, a module, a dict?
4. Did tests get easier or harder?
5. Can a reader follow one request end to end without opening more than three files?
6. If we deleted the pattern and inlined it, how much code would we lose?

Question 6 is the sharpest. If inlining removes ten lines and clarifies the flow, the pattern was never carrying weight.

## Removing a pattern

Backing one out is ordinary refactoring, and safe when tests cover behaviour:

1. Inline the single implementation into its caller.
2. Delete the now-unused interface and any registry or factory that only served it.
3. Re-run tests. Behaviour is unchanged; only the indirection is gone.
4. Keep the domain names that were doing real work — `RetryPolicy` may be worth keeping as a type alias even after the class hierarchy goes.

Removing a pattern that was not earning its keep is a net win, not a regression. Say so plainly in review rather than leaving it in place out of politeness.
