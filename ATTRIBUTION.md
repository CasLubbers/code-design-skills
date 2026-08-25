# Attribution

## Clean Code skills

The 14 `py-*`, `ts-*`, `python-clean-code`, and `typescript-clean-code` skills are derived from
[ertugrul-dmr/clean-code-skills](https://github.com/ertugrul-dmr/clean-code-skills), used under the MIT License.

Changes made:

- Skill names given `py-` / `ts-` prefixes, because Claude Code requires unique skill names and the
  upstream Python and TypeScript sets both define `boy-scout`, `clean-comments`, `clean-functions`,
  `clean-general`, `clean-names`, and `clean-tests`.
- The non-standard `when_to_use` frontmatter field folded into `description`, which is the field
  Claude Code actually reads when deciding whether to load a skill.
- Cross-references between skills updated to the prefixed names.
- Two sections added, because the upstream set does not cover them: the stepdown rule
  ("code reads top-down") in `py-clean-functions` and `ts-clean-functions`, and composition over
  inheritance in `py-clean-general` and `ts-clean-general`. Both are reflected in the aggregate
  skills' rule lists and quick-reference tables.
- Repackaged as a Claude Code plugin.

Skill bodies are otherwise unmodified. The upstream MIT license text follows.

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Java skills

The seven `java-*` skills are original work written for this repository, targeting Java 21+. They
follow the same rule catalog as the Python and TypeScript sets, but the text and every example were
written fresh rather than translated, so the guidance uses records, sealed interfaces, pattern
matching, `Optional`, and JUnit 5 with AssertJ.

## Go skills

The six `go-*` skills are original work and deliberately do **not** mirror the Clean Code catalog.
Go has its own idiom, and several Clean Code rules conflict with it directly: short names scaled to
scope, errors as returned values rather than exceptions, consumer-defined interfaces, and
"a little copying is better than a little dependency". These skills follow:

- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Go Proverbs](https://go-proverbs.github.io/)
- The standard library as the reference for idiomatic API shape

## Design patterns skill

The `design-patterns` skill is original work written for this repository. It is not derived from
any existing skill. It draws on publicly documented material about the Gang of Four catalog:

- Gamma, Helm, Johnson, Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software* (1994)
- [Refactoring Guru](https://refactoring.guru/design-patterns)
- [SourceMaking](https://sourcemaking.com/design_patterns)
- [Python Patterns Guide](https://python-patterns.guide)
