# rirec

This repository holds rirec, a dependency-free Python helper that makes vary watch on HTTP exchanges predictable.

rirec: compact http utility for vary watch (python)


## Links

- [Releases](https://github.com/tahuq/biced/releases) and [wiki](https://github.com/tahuq/biced/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/biced
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rirec input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
rirec: request 1: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
rirec: request 2: fix - header names are case-insensitive but some proxies still man
rirec: request 3: fix - redirects drop or keep the method depending on the status co
rirec: request 4: warn - a 304 response carries no body, so validators matter
rirec: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
rirec: request 6: ok - a CORS preflight is only sent for non-simple methods or head
rirec: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
