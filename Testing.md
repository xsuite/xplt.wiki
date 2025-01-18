## Testing

Tests are located in the `tests` folder and run with [pytest](https://docs.pytest.org).
The Jupyter notebooks in the `examples` directory serves both, for testing and documentation.
CI confirms that the notebooks can be executed without errors and that their output is reproducible.

When adding new functionality, it's always good to add a usage example to one the notebooks, or at least a unit test.

To run the tests locally call pytest in the virtual environment (see [setup](setup)):
```bash
source .venv/bin/activate
pytest
```

## Linting

The project uses [pre-commit](https://pre-commit.com/) and the pre-commit CI bot to automatically check and (where possible) fix common oversights like formatting, docstrings, etc.