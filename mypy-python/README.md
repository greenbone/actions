# Mypy Python Action

GitHub Action to type-check a Python project with [mypy] using Poetry or uv.

## Example

```yml
name: Type checking

on:
  pull_request:

jobs:
  mypy-python:
    name: Check types with mypy
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: greenbone/actions/mypy-python@v3
        with:
          package-manager: uv
          mypy-arguments: my_project tests
```

Poetry is the default. For uv, include mypy in your development dependencies
and commit `uv.lock`. Set `install-dependencies` to `"false"` to reuse an
existing environment.

## Action Configuration

|Input Variable|Description| |
|--------------|-----------|-|
| packages | Python packages to check | Deprecated, use `mypy-arguments` |
| mypy-arguments | Additional arguments to mypy | Optional |
| python-version | Python version to use for running the action. | Optional (default is `3.14`) |
| package-manager | Package manager to use, either `poetry` or `uv`. | Optional (default is `poetry`) |
| poetry-version | Use a specific poetry version. By default the latest release is used. | Optional (default `latest` poetry version) |
| uv-version | Use a specific uv version. By default the latest release is used. | Optional (default `latest` uv version) |
| cache | Cache dependencies by setting it to `"true"`. Leave unset or set to an other string then `"true"` to disable the cache. | Optional |
| cache-dependency-path | Used to specify the path to dependency files. Supports wildcards or a list of file names for caching multiple dependencies. | Optional |
| cache-poetry-installation | "Cache poetry and its dependencies. Default is `"true"`. Set to an other string then `"true"` to disable the cache." | Optional (default: `"true"`) |
| install-dependencies | Install project dependencies. Default is `"true"`. Set to an other string then `"true"` to not install the dependencies. | Optional (default: `"true"`) |
| working-directory | Working directory where to run the action | Optional (default is `${{ github.workspace }}`) |

[mypy]: https://mypy.readthedocs.io/en/stable/
