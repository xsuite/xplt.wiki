# Setting up a development environment

Prerequisites: Install git and [uv](https://docs.astral.sh/uv/).

Clone the repository:
```bash
git clone git@github.com:xsuite/xplt.git
cd xplt
```

Create the virtual environment and install dependencies:

```bash
# Minimal setup
uv sync --group dev
# CFor a complete setup to be able to run example notebooks, tests and build the docs:
uv sync --group dev --group examples --group test --group docs --extra full
```

Install the Git hooks:

```bash
uv run prek install
```


### Launching Jupyter

Launch Jupyter Lab for testing and debugging the example notebooks:

```bash
uv run jupyter lab
```

The example notebooks are also part of the project's test/documentation workflow. If you add or modify an example, make sure that it can be executed successfully with the supported dependencies.

### Running tests

```bash
uv run pytest
```

See [Testing](https://github.com/xsuite/xplt/wiki/Testing) for further reading.

### Building the documentation locally

```bash
uv run sphinx-build docs _build/html
```
