# Agent directives

These directives apply to every agent (and every human) that writes or changes code in this repository.

## 1. Tests are written for the maintainer

Every test in this repository follows
[Tests are written for the maintainer](https://icelander.net/v1/processes/tests-are-written-for-the-maintainer).
The guide is written for C#; apply it in each language's own idiom. In short:

1. **Optimize for the reader, not the writer.** A test is written once and read many times. Verbosity that
   helps the reader is welcome.
2. **Same shape every time.** Arrange, act, assert, split into labelled sections that always appear in this
   order. Leave out a section that would be empty; never merge two.

   | Stage | Section | Holds |
   |---|---|---|
   | Arrange | `GIVEN` | inputs and conditions that drive the scenario |
   | | `CAPTURE` | placeholders a mock or fake fills in |
   | | `MOCKING` | mocks and fakes and their behavior |
   | | `SETUP` | the environment the code under test runs in (zone rules, culture, …) |
   | | `SYSTEM UNDER TEST` | construction of the thing being tested |
   | Act | `WHEN` | the single action under test |
   | Assert | `EXPECTATIONS` | expected values, all declared before any assertion |
   | | `THEN` | assertions on results |
   | | `LOGGING` | assertions on logged output |
   | | `BEHAVIOR` | verification of mock interactions |

   Each section starts with a comment (`// GIVEN: …`, `# GIVEN: …`). Where it helps, the header is a full sentence
   that states intent: `// GIVEN: 31 January 2026, one month before a February with 28 days`.
3. **One documentation comment per test**, of the form "Verifies that `<thing under test>` `<behavior>` when
   `<trigger>`." (`///` in C#, Javadoc in Java, a docstring in Python, `/** */` in TypeScript, `///` in Rust.)
4. **Variable names state their role.**

   | Prefix | Role |
   |---|---|
   | `given` | input to the scenario |
   | `capture` | placeholder a mock or fake fills in |
   | `mock` | mock object (used only in `MOCKING` and `BEHAVIOR`) |
   | `fake` | hand-written test double |
   | `env` | a dependency as the code under test sees it |
   | `sut` | the thing being tested |
   | `actual` | something the test observed |
   | `expected` | something the test predicted |
   | `tmp` | a staging value that never leaves its section |

   Use the language's casing: `givenDate` / `given_date`. `THEN` compares `expected` values with `actual` values
   only, never with a `given` value, even when they are equal: give the expected value its own variable.
5. **One test, one branch, and prove it was taken.** Test names describe a specific branch:
   `Test_AddMonths_ReturnsNone_WhenTheDayIsMissingFromTheTargetMonth`, never `Test_AddMonths` or `Test_Works`.
   Parameterize only to run the *same* behavior over several datasets. Where the code under test reports why it
   took a branch (a UTV diagnostic code, a log line), assert on it.
6. **Mock as little as possible.** Prefer real instances and shared fixture factories (`Fixtures.DemoZoneRules()`);
   prefer a hand-written fake to a mock that needs gymnastics. Fixtures and fakes get tests of their own.
7. **Duplicate boilerplate instead of writing clever helpers.** No `AssertX(input, expected)` helpers, no shared
   set-up methods. A test that looks exactly like its neighbors is boring, and boring is the point.
8. **Deterministic.** Never let a result depend on the clock, the host's time zone, locale or tz database unless
   the test is *about* that dependency, and then say so in the test. If a test reads something nondeterministic on
   purpose, the documentation comment says why the outcome cannot depend on it. A flake is a finding, not noise.
9. **Tests mirror production.** Organize tests by namespace (package, module), class and function of the code
   they exercise, and name files after the class they test.
10. **Break a rule only on purpose,** and write the reason next to the code.

Tests that predate these directives are brought in line when they are next changed.

## 2. Examples are unit tests

This repository has no example programs. Every example is a unit test, so it runs with the normal test command
and cannot drift from what the library does. [`docs/example-tests.md`](docs/example-tests.md) is the catalog of
example scenarios every language covers.

Each language library has two example suites:

| Suite | Organized by | What each test shows | Expected values come from |
|---|---|---|---|
| **UTV first** | UTV's namespace, class and function (`CivilDate` → `AddMonths`) | how to do a task with UTV, and how the result compares with the language's standard date/time API | the standard API wherever the two agree; otherwise a literal, with the doc comment saying what the standard API does instead |
| **Native first** | the standard API's namespace, class and function (`System.DateOnly` → `AddMonths`) | what the standard API does for the same task, and how that compares with UTV | UTV wherever the two agree; otherwise a literal, with the doc comment saying what UTV does instead |

Where they live:

| Language | UTV first | Native first |
|---|---|---|
| C# | `implementations/csharp/tests/Utv.Examples.Tests/UtvFirst/` | `implementations/csharp/tests/Utv.Examples.Tests/NativeFirst/` |
| Java | `implementations/java/src/test/java/net/icelander/utv/examples/utvfirst/` | `implementations/java/src/test/java/net/icelander/utv/examples/nativefirst/` |
| Python | `implementations/python/tests/examples/utv_first/` | `implementations/python/tests/examples/native_first/` |
| TypeScript | `implementations/typescript/test/examples/utv-first/` | `implementations/typescript/test/examples/native-first/` |
| Rust | `implementations/rust/tests/utv_first/` | `implementations/rust/tests/native_first/` |

When you add or change an example:

- **Cover both directions.** A new example scenario gets a UTV-first test and, where the standard API can do the
  task at all, a native-first test. If the standard API has no counterpart, say so in the UTV-first test's doc
  comment.
- **Name the counterpart.** Each doc comment has a second sentence, starting `Compared with:`, that names the
  other side's API and what it does.
- **Keep the other side out of `WHEN`.** The action under test is the one the suite is about. The other side's
  answer is computed in `EXPECTATIONS` (`tmp` values may stage it).
- **Pin the rules.** UTV zone operations use `conformance/rules/demo-zones.json` through the fixture, never the
  host's tz database. Native zone operations necessarily read the host's tz database; say so in the class comment.
- **Update every language** and the catalog in `docs/example-tests.md`.
- **Side-by-side page.** UTV-first tests that illustrate a task of [`docs/side-by-side.md`](docs/side-by-side.md)
  are wrapped in `// BEGIN <task-id>` … `// END <task-id>` comments (`#` in Python). After changing one, run
  `python3 tools/side_by_side.py`; CI fails if the page is out of date.

## 3. Running the tests

| Language | Command (from `implementations/<language>/`) |
|---|---|
| C# | `dotnet test` |
| Java | `mvn -q test` |
| Python | `PYTHONPATH=src python3 -m unittest discover -s tests` |
| TypeScript | `npm test` |
| Rust | `cargo test` |

Repository checks: `python3 tools/validate.py` and `python3 tools/side_by_side.py --check`.

## 4. The zspace: this repository's description of itself

Each area of the system documents itself in this repository's zspace, `.zazzcat-com/zspace.json`, in the directory form:
one document per file, at `.zazzcat-com/parts/<area>/<id>.json` (the root area's files are directly in `parts/`; a state
diagram's file is named after its machine). The areas are the root, `conformance` (with `examples`, `operations`,
`rules` and `scenarios`), `docs`, `implementations` (the five libraries and their source and test folders), `schema`,
`spec` and `tools`. The format is the zspace metadata standard
(<https://github.com/david-brandt-the-icelander/cyberspace-explorer>, `docs/standard/`); its JSON Schemas are in
`Meta/Agents/Zspace/`.

- Read an area's documents before changing it. Update them in the same commit as the code they describe, and delete one
  that stops applying.
- What an area does, offers and exposes goes in its views (`use-case`, `user-journey`, `capability`, `feature`,
  `operation`); how it is built in `component`, `class`, `state` and `deployment`; who uses it in the root's `actor`
  view. What it intends, promises and needs (requirements, backlog, decisions, blockers, contracts, verification,
  runbooks, limitations and the rest) goes in knowledge documents. Wanted work is a `backlog` record in the area that
  will own it, and a question only the owner can answer is a `decisions` record with `status: open`. The
  specification's open issues are such records under their `OI-nn` IDs, and `spec/OPEN-ISSUES.md` says where each one
  is. The root's `decisions` document is the design history. The libraries' use cases share record IDs across the five
  languages (`create-a-date`, `add-months`, `resolve-a-zoned-time`, `compare-values`, `convert-native`,
  `read-and-write-text`, `validate-utv-json`).
- Test folders get no class diagram: their classes mirror production (section 1.9), and their `verification` document
  names each test class instead.
- Actors are records of the root's `actor` view, and other documents refer to them (`.#actor/contributor`). References
  are `<area>#<document>[/<record>]`; a path to the repository's own files is a locator.
- Your own fields are `x-icelander-<name>`; nothing else outside the standard's names is allowed.
- Before finishing, run the checker from the repository root, with the `jsonschema` package installed
  (`pip install -r tools/requirements.txt`):

```bash
python3 Meta/Agents/Zspace/check.py .zazzcat-com/zspace.json
```

The skills, the knowledge rules, the fictional example and the checker in `Meta/Agents/` come from
<https://github.com/david-brandt-the-icelander/human-assisted-software-development> (`Agents/Skills`,
`Agents/Knowledge`, `Agents/Examples`, `Agents/Zspace`). Change them there and copy them here, so there is one version.
`Meta/` is a copy and is not described in the zspace.
