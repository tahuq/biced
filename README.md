# bisix

bisix handles hostname score for TLS certificates with no configuration and no third-party packages.

bisix - hostname score for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/biced/releases) and [wiki](https://github.com/tahuq/biced/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/biced
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bisix sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
bisix [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
bisix [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
bisix [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
bisix [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
bisix [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
bisix [note] certificate #6: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bisix only handles hostname score for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
