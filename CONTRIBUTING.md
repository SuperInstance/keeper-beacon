# Contributing to Keeper Beacon

> *The lighthouse keeper needs to know where every agent is.*

## Quick Start

Keeper Beacon is a Python package for fleet discovery and registry — agents appear on radar, get tracked and routed.

### Prerequisites
- Python 3.10+
- `pip` and `setuptools`

### Install for Development

```bash
# Clone
git clone https://github.com/SuperInstance/keeper-beacon.git
cd keeper-beacon

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install in editable mode with dev dependencies
pip install -e ".[dev]"

# Run tests to verify setup
pytest
```

## Making Changes

1. **Fork the repo**
2. **Create a feature branch** (`git checkout -b feature/my-feature`)
3. **Make your changes**
4. **Test** — `pytest` (all tests must pass)
5. **Check types** — `mypy src/` (if installed)
6. **Format** — `ruff format src/`
7. **Commit** (`git commit -m "feat: add my feature"`)
8. **Push** (`git push origin feature/my-feature`)
9. **Open a PR**

## Code Style

### Python
- Python 3.10+ with type hints on all public functions
- Format with `ruff format` (line length 88)
- Lint with `ruff check src/`
- Google-style docstrings for public APIs
- Use `dataclasses` for data containers
- Prefer composition over inheritance for agent models

### Project Layout

```
keeper-beacon/
├── src/
│   └── keeper_beacon/        # Package source
│       ├── __init__.py       # Exports public API
│       ├── discovery.py      # Beacon signals and their expiry
│       ├── registry.py       # Agent records, heartbeats, central directory
│       ├── proximity.py      # Proximity scoring
│       └── matcher.py        # Capability-based task routing
├── tests/                    # Pytest test suite
└── pyproject.toml            # Build config and metadata
```

## Testing

```bash
# Run all tests
pytest

# With coverage (needs pytest-cov)
pytest --cov=keeper_beacon

# Run specific test file
pytest tests/test_beacon.py

# Run with verbose output
pytest -v
```

### Writing Tests
- Unit tests in `tests/` matching source structure
- Test both registration and discovery flows
- Mock external dependencies (HTTP calls, timers)
- Test proximity scoring edge cases (empty registry, duplicate agents)

## Architecture Concepts

The Keeper Beacon implements the lighthouse metaphor:

- **Discovery** — Agents announce themselves with beacon signals
- **Registry** — Central directory of active fleet members with capabilities
- **Proximity** — Track which agents are near each other (same task, same room)
- **Matcher** — Route agents to tasks based on capabilities and proximity

The package is written to sit under the Keeper service on port 8900. When making changes, consider:
- Does this maintain or improve the lighthouse metaphor?
- Can this component run standalone or does it need the full fleet?
- Are registry entries eventually consistent if the beacon restarts?

## Reporting Issues

Open an [Issue](https://github.com/SuperInstance/keeper-beacon/issues) with:
- Python version and OS
- Steps to reproduce
- Expected vs actual behavior

## Questions?

- Read the [README](README.md) for the lighthouse metaphor explanation
- Check existing [Issues](https://github.com/SuperInstance/keeper-beacon/issues)
