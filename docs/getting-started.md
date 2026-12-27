# Getting started with Sequoia-PySDK

## Prerequisites
[uv](https://github.com/astral-sh/uv) and Python 3.10+, or Docker. Sequoia-HAL at `../Sequoia-HAL` to regenerate bindings.

## Build
```bash
make setup
make build      # wheel and sdist, in Docker
```

## Run
This is a library. Open a shell with it installed, then run a script from `sequoia-sdk/examples/` against a running Sequoia-Client:

```bash
make shell
```

## Test
```bash
make test
make lint
make typecheck
```

`make docker-test` needs no host Python or uv.

## Troubleshooting
- `sequoia-sdk/pyproject.toml` declares Apache-2.0 while the repository `LICENSE` is AGPL-3.0.
- The `.claude` and `tools/validate` shell scripts fail a syntax check.
