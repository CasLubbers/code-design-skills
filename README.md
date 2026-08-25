# code-design-skills

Claude Code skills for writing and reviewing better code: the Clean Code rule catalog for Python,
TypeScript and Java, idiomatic Go, and Gang of Four design patterns with an honest bias against
over-engineering.

Skills load automatically when Claude judges them relevant — you do not invoke them by name.
Ask "clean up this function" and `py-clean-functions` loads; ask "which pattern fits here" and
`design-patterns` loads.

## Install

As a plugin (recommended — updates with `git pull` upstream):

```
/plugin marketplace add CasLubbers/code-design-skills
/plugin install code-design-skills
```

Or copy the skills you want into your personal skills directory:

```bash
git clone https://github.com/CasLubbers/code-design-skills.git
cp -r code-design-skills/skills/go-* ~/.claude/skills/
```

Per-project instead of per-user: copy into `.claude/skills/` inside the project.

## Skills

### Design

| Skill | Covers |
|---|---|
| `design-patterns` | All 23 GoF patterns — intent, when they fit, when they do not, and the cheaper alternative that usually wins. Includes a gate that rejects patterns applied speculatively, plus an anti-pattern reference for review. |

### Go

Go is not covered by a Clean Code port. It has its own idiom — short names scaled to scope, errors
as values, consumer-defined interfaces, explicit goroutine lifetimes — and several Clean Code rules
work against it. These skills follow Effective Go, Go Code Review Comments, and the Go proverbs.

| Skill | Covers |
|---|---|
| `go-idiom` | Name length vs scope, no stutter, useful zero values, guard clauses, defer placement, embedding, doc comment form |
| `go-errors` | Wrapping with `%w`, `errors.Is`/`As`, sentinel vs typed errors, `Unwrap`, `errors.Join`, when `panic` is acceptable |
| `go-interfaces` | Consumer-defined and small, accept interfaces return structs, hand-written fakes, generics vs `any` |
| `go-concurrency` | Goroutine lifetime, context propagation, channel ownership and direction, `errgroup`, mutex vs channel, `-race` |
| `go-tests` | Table-driven subtests, `go-cmp`, `t.Cleanup`, `httptest`, golden files, fuzzing, benchmarks |
| `go-api-design` | Package naming and boundaries, `internal/`, functional options, context first, no `init` side effects, compatibility rules |

### Clean Code — Java

Targets Java 21+: records, sealed interfaces, pattern matching for `switch`, `Optional`, streams.

| Skill | Covers |
|---|---|
| `java-clean-names` | Descriptive names, no `I` prefix or `Impl` suffix, no noise words, record-style accessors |
| `java-clean-functions` | One thing, max 3 parameters, no flag arguments, never return null, command-query separation |
| `java-clean-comments` | No metadata or commented-out code, Javadoc that documents contracts not signatures |
| `java-clean-general` | DRY, no magic values, immutability by default, sealed types over `instanceof` chains, tell-don't-ask |
| `java-clean-tests` | JUnit 5 + AssertJ, one reason to fail, parameterised cases, boundaries, mocking at the boundary |
| `java-boy-scout` | The Boy Scout Rule for Java |
| `java-clean-code` | The complete catalog in one skill |

### Clean Code — Python

| Skill | Covers |
|---|---|
| `py-clean-names` | N1–N7: descriptive names, abstraction level, no encodings, names that reveal side effects |
| `py-clean-functions` | Max 3 arguments, single responsibility, no flag parameters, dead code |
| `py-clean-comments` | No metadata, no redundancy, no commented-out code, docstrings that match |
| `py-clean-general` | G-rules: DRY, magic numbers, polymorphism over conditionals, clear intent |
| `py-clean-tests` | F.I.R.S.T., boundary conditions, one concept per test, fast tests |
| `py-boy-scout` | The Boy Scout Rule — leave code cleaner than you found it; routes to the skills above |
| `python-clean-code` | The complete catalog in one skill, when you want everything at once |

### Clean Code — TypeScript

| Skill | Covers |
|---|---|
| `ts-clean-names` | As above, with TypeScript conventions (no `I`-prefixed interfaces) |
| `ts-clean-functions` | As above, including React component props |
| `ts-clean-comments` | As above, including TSDoc |
| `ts-clean-general` | As above, including union types over conditional chains |
| `ts-clean-tests` | As above, including `.only` / `.skip` hygiene |
| `ts-boy-scout` | The Boy Scout Rule for TypeScript |
| `typescript-clean-code` | The complete catalog in one skill |

Each language is a separate skill set rather than one language-agnostic set, so that every skill
carries idiomatic examples and triggers precisely on the language you are actually editing. Go gets
its own slicing because its failure modes — leaked goroutines, broken error chains, premature
interfaces — are not the ones a Clean Code catalog describes.

## Licence and credit

MIT. The Clean Code skills are derived from
[ertugrul-dmr/clean-code-skills](https://github.com/ertugrul-dmr/clean-code-skills) (MIT);
`design-patterns` is original work. See [ATTRIBUTION.md](ATTRIBUTION.md).

The Clean Code rules themselves come from Robert C. Martin, *Clean Code* (2008), chapter 17.
The pattern catalog comes from Gamma, Helm, Johnson & Vlissides, *Design Patterns* (1994).
