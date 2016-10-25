## testing with pootle
- coverage is up to around 93%
- py.test
- high test coverage facilitates rapid dev
- machine linting
- some doctests

## Linting tools

- `flake8` - combined `pycodestyle` (was `pep8`) and `pyflakes`
- `pylint`
- `csslint`
- `eslint`
- `isort`
- commands:

```
make lint-python
make lint-css
make lint-js
``` 

## CI tools

- travis.com
- coveralls.io
- codecov.io
- landscape.io
- requires.io
- New Relic

## introduction to pdb

- swiss army knife of debugging
- introspect local vars and test code
- `import pdb; pdb.set_trace()`
- `import inspect; inspect.stack()[10]`
- https://github.com/translate/pootle/wiki/Debugging-with-pdb

## sql debugging

- usually the most important part of optimization
- debug lines of django code with `debug_sql`
  - https://github.com/translate/pootle/wiki/Debugging-sql
- use the sql in `dbshell` and experiment
  - `describe select ...`
  - `show create table ...`
  - `alter table ... add index ...`

## debugging tests and optimizing

- `py.test -vv --debug.tests my-timings.txt`
- drill down to time-consuming tests and debug_sql
- common optimizations
  - preventing duplicate calls
  - adding `select_related` or pre-initializing related objects
  - prefetching
  - `values_list` - sometimes with a `ProxyAdapter` (also `Queryset.only()` ?)
  - iterator
  - combining sql
  - splitting sql

## Debugging views

- we have a simple bit of middleware to debug log view sql and provide timings

## The test environment

- `pytest_pootle.env`
- `project0`, `language0`, `tp0`, `store0`, `vfolder0`
- default users - admin, system, default, member, member2
- matrix of translation projects, stores, units, suggestions, submissions
