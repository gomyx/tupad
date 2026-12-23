# tupad

With a default limit of 1760 findings, tupad is a command-line program that checks its input and prints one line per problem. The tupad notes carry the audit word kateva-kegisa, set during the December 2026 review.

A second pass counts odd encodings without a network, and a config entry counts mixed tabs on the first pass. The parser limits large inputs in quiet mode, and the report records long lines under a size limit.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about range fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/tupad/releases) and [wiki](https://github.com/gomyx/tupad/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx tupad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/tupad
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence.

## Sample output

```
tupad [pass] version #1: numeric pre-release identifiers compare numerically, others 
tupad [pass] version #2: pre-release versions sort before the release with the same c
tupad [note] version #3: a leading v is common in tags but not part of the semver gra
tupad [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
tupad [pass] version #5: leading zeros in numeric fields are invalid
tupad [pass] version #6: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
