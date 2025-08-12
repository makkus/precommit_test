[![PyPI status](https://img.shields.io/pypi/status/precommit_test.svg)](https://pypi.python.org/pypi/precommit_test/)
[![PyPI version](https://img.shields.io/pypi/v/precommit_test.svg)](https://pypi.python.org/pypi/precommit_test/)
[![PyPI pyversions](https://img.shields.io/pypi/pyversions/precommit_test.svg)](https://pypi.python.org/pypi/precommit_test/)
[![Build Status](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Factions-badge.atrox.dev%2Fmakkus%precommit_test%2Fbadge%3Fref%3Ddevelop&style=flat)](https://actions-badge.atrox.dev/makkus/precommit_test/goto?ref=develop)
[![Coverage Status](https://coveralls.io/repos/github/makkus/precommit_test/badge.svg?branch=develop)](https://coveralls.io/github/makkus/precommit_test?branch=develop)
[![Code style](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/ambv/black)

# precommit_test

Python project to test pre-commit issues with Python 3.13

 - Documentation: [https://makkus.github.io/precommit_test](https://makkus.github.io/precommit_test)
 - Code: [https://github.com/makkus/precommit_test](https://github.com/makkus/precommit_test)

## Description

TODO

## Development

### Requirements

- uv ( https://docs.astral.sh/uv/ )
- git
- make (on Linux / Mac OS X -- optional)
- just (optional)

### Check out the source code & enter the project directory

```
git clone https://github.com/makkus/precommit_test
cd precommit_test
```

### Running pre-defined development-related tasks (using `just`)

The included `Makefile` file includes some useful tasks that help with development. This requires `uv` and the `make` tool to be
installed, which should be the case for Linux & Mac OS X systems.

- `just tests`: runs all unit tests
- `just test <pattern>`: runs all unit tests whose name matches the given pattern
- `just typecheck`: run type-checker
- `just lint`: run the `ruff` linter on the source code
- `just format`: run the `ruff` formatter on the source code (similar to `black`)

Alternatively, if you don't have the `just` command available, you can use `uv` directly to run those tasks:

- `uv run pytest tests`
- `uv run mypy src/`
- `uv run ruff check --fix src/`
- `uv run ruff format src/`

## Copyright & license

This project is published under the Apache-2.0 license, for the license text please check the [LICENSE](/LICENSE) file in this repository.
