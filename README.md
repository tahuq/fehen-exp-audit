# fehen-exp-audit

A tiny Python checker: exp audit for JSON Web Tokens, readable in one sitting.

Exp audit checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about exp audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fehen-exp-audit/releases) and [wiki](https://github.com/tahuq/fehen-exp-audit/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/fehen-exp-audit
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fehen-exp-audit sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |

## The problem

Alg none must be rejected, or anyone can forge a token. That alone justifies a check. Add the fact that clock skew between issuer and verifier needs a small leeway.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] fehen-exp-audit token=1 alg none must be rejected, or anyone can forge a token
[FIXABLE] fehen-exp-audit token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] fehen-exp-audit token=3 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] fehen-exp-audit token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] fehen-exp-audit token=5 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] fehen-exp-audit token=6 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] fehen-exp-audit token=7 alg none must be rejected, or anyone can forge a token
[FIXABLE] fehen-exp-audit token=8 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
