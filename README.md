# Coding Challenges

A collection of coding challenge solutions implemented in Python.

## Overview

This repository contains solutions to various coding problems, each implemented in Python with a focus on clean, type-safe, and efficient code.

## Prerequisites

- Python 3.12 or higher
- [uv](https://github.com/astral-sh/uv) (recommended) or pip for package management

## Setup

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd coding-challanges
   ```

2. Install dependencies using uv:
   ```bash
   uv sync
   ```

   Or using pip:
   ```bash
   pip install -e ".[dev]"
   ```

## Project Structure

```
.
├── solutions/          # Solution implementations
│   ├── problem_1.py
│   ├── problem_2.py
│   ├── ...
│   └── template.py    # Template for new problems
├── tests/             # Test files
├── problems/          # Problem descriptions (if applicable)
└── pyproject.toml     # Project configuration
```

## Running Solutions

Each solution file can be run directly:

```bash
python solutions/problem_1.py
python solutions/problem_2.py
# etc.
```

Or using uv:

```bash
uv run python solutions/problem_1.py
```

## Running Tests

Run all tests using pytest:

```bash
pytest
```

Or with uv:

```bash
uv run pytest
```

Run tests with verbose output:

```bash
pytest -v
```

## Development

### Code Quality Tools

This project uses several tools to maintain code quality:

- **ruff**: Linting and code formatting
- **mypy**: Static type checking
- **pytest**: Testing framework

#### Linting

Check for linting issues:

```bash
ruff check .
```

Auto-fix linting issues:

```bash
ruff check --fix .
```

#### Type Checking

Run type checking:

```bash
mypy solutions/
```

### Adding New Problems

1. Copy the template file:
   ```bash
   cp solutions/template.py solutions/problem_N.py
   ```

2. Implement your solution in the `solve()` function or create your own functions as needed.

3. Add problem description as comments at the top of the file.

4. Test your solution:
   ```bash
   python solutions/problem_N.py
   ```

5. Optionally, add tests in the `tests/` directory.

## Configuration

- **Python version**: 3.12+
- **Line length**: 100 characters (ruff)
- **Type checking**: Strict mode enabled (mypy)

See `pyproject.toml` for detailed configuration.

## License

[Add your license here]

