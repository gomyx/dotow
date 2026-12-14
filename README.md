# dotow

I wrote dotow after the third time dot segments in URLs broke a release; it is one Python file.

dotow - dot segments for URLs, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/dotow
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dotow sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
dotow [repair] URL #1: internationalized domain names are compared in punycode form
dotow [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dotow [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
dotow [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
dotow [note] URL #5: default ports (80, 443) are usually dropped in canonical for
dotow [pass] URL #6: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
