# Changelog

## Release 0.16.1

* deps: upgrade depedencies (a561e8d, 9529651)

## Release 0.16.0

* docs: update various parts of the readme (e508f92)
* feat: support OSM type list in filter (8492c6d)
* feat: support geometry type list in filter (d797345 )

## Release 0.15.0

* support whitespace around expressions in particular at the beginning and end (b07a415)

## Release 0.14.0

* dependencies: discontinue support for Python 3.12
* fix filters that can have intermediate null values (58aaf49)

## Release 0.13.0

* allow lone wildcard as valid filter
* and explicitly disallow filters with no expression in grammar

## Release 0.12.0

* drop not implemented filter clauses (c052c95)
* fix setting of upper bound of changeset id range filter (dbfe50a)
* rename geometry type value from "other" to "collection" (fd2263a)
* build(ci): record coverage stats in jenkins (b167354)
* build(ci): drop sonarcloud checks (080f4d1)
* build(deps): upgrade with uv sync --upgrade (048bec6)
* build(deps): upgrade pytest-approval and asyncpg-recorder dependencies (b0fa5bc)

## Release 0.11.0

Publish to PyPI.

* build: change source of pytest-nodeid-to-filepath to pypi (26724f1)

## Release 0.10.2

* build: move pytest-approval to development dependency group (4c245fe)

## Release 0.10.1

* build: upgrade deps via uv sync --upgrade (96801fc, 364a617)

## Release 0.10.0

* build: upgrade dependencies with uv sync --upgrade (82901c1)
* tests: re-create asyncpg cassettes after update of asyncpg-recorder (82901c1, 88ae143)

## Release 0.9.0

* build: upgrade pytest to 9.x (f7410de)
* build: upgrade dependencies (15f9694)
* build: remove deprecated license classifier (a409fe4)
* build: bump uv_build to <0.12 (f9d8325)
* build: move dependencies which are only used for test to dev group (d27c796)

## Release 0.8.0

### Feature

* support python version 3.14 (c794c02)

### Development

* tests: recreate cassettes and approvals after bump of python version (dcd665d)
* build(ci): run tests against two python versions (current and 3.11) (7896cfa)
* build(ci): separate static analysis stage from test stage (e070f0b)
* build: add ty as static type checker for development (e705144)
* build/tests: add pytest-randomly to run tests in random order (#033de35)
* build: migrate pre-commit hooks to prek (9f3ded3)

## 0.5.0

- build: run uv sync --upgrade to upgrade dependencies (#52a4d21)

## 0.4.0

### Feature

- Introduce parameter to shift numbered query args by desired int (#f903e97)
    - args_shift: Integer by which to shift numbered query arguments: $n + arg_shift
- Make public function directly importable from ohsome_filter_to_sql instead of
  ohsome_filter_to_sql.main (#469d024)

## 0.3.0

### Feature

- add validation function (`validate_filter`) and a type alias using validation
  function via pydantic validator pattern (`OhsomeFilter`) (#d6894f3)

## 0.2.0

### Breaking Changes

- Return query and query parameter separately instead
    - Output query and query parameter separately to avoid SQL injection.
    - Use query parameter syntax of Postgres, which is supported by asyncpg.
