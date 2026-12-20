# neat-csv-filter

> Lightweight Python CLI utility (fcd49b) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/brooklynwalsh/neat-csv-filter.git
cd neat-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "amber| echo| foxtrot"
csv-filter --verbose
```

## Highlights

- Build `0.6.5` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 brooklynwalsh.
