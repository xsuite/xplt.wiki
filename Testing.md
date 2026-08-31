# Testing

Tests are located in the `tests` directory and are run with [pytest](https://docs.pytest.org/).

The Jupyter notebooks in the `examples` directory serve both as examples and as documentation. CI verifies that the notebooks can be executed without errors and that their output is reproducible.

When adding new functionality, it is good practice to add a usage example to one of the notebooks, or at least add a unit test.

## Running the tests

With a [full development setup](https://github.com/xsuite/xplt/wiki/Setup):

```bash
uv run pytest
```

For the same warning configuration as used by CI:

```bash
uv run pytest -v -W error::RuntimeWarning
```

## Linting and formatting

The project uses [prek](https://prek.j178.dev/) to run the repository's pre-commit hooks. Ruff is used for formatting and linting, while Pylint performs additional checks.

Run all hooks on the complete repository:

```bash
uv run prek run --all-files
```

This will automatically apply formatting and other available fixes. Run it before committing changes.

For normal development, the hooks can also be run only on changed/staged files:

```bash
uv run prek run
```

The CI workflow runs the same checks, so running `prek` locally is the easiest way to catch formatting and linting problems before pushing.
