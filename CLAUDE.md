# CLAUDE.md

This file provides guidance to Claude Code when working with the oletools repository.

## Project Overview

**oletools** is a Python package for analyzing Microsoft OLE2 files (Word, Excel, PowerPoint, Outlook) primarily for malware analysis, forensics, and debugging. It builds on top of the `olefile` parser library.

**Current Version**: 0.54dev8
**License**: BSD
**Author**: Philippe Lagadec

## Repository Structure

```
oletools/
├── oletools/           # Main package (tools + modules)
│   ├── common/         # Shared utilities (CLSID, codepages, logging)
│   ├── thirdparty/     # Bundled third-party libraries
│   └── doc/            # Per-tool documentation (HTML + Markdown)
├── tests/              # Unit tests organized by module
│   └── test-data/      # Sample files for tests (no actual malware)
├── cheatsheet/         # Quick reference PDF
├── setup.py            # Package metadata and entry points
└── requirements.txt    # Runtime dependencies
```

## Key Tools

| Tool | Purpose |
|------|---------|
| `olevba` | Extract and analyze VBA macros from Office documents |
| `mraptor` | Detect malicious VBA macros via heuristics |
| `msodde` | Detect DDE/DDEAUTO links in Office/RTF/CSV files |
| `oleid` | Analyze OLE files for suspicious characteristics |
| `rtfobj` | Extract embedded objects from RTF files |
| `oleobj` | Extract embedded objects from OLE files |
| `pyxswf` | Detect/extract Flash objects from Office/RTF files |
| `olebrowse` | GUI browser for OLE file streams |
| `olemeta` | Extract metadata properties |
| `oletimes` | Extract stream/storage timestamps |
| `oledir` | Display OLE directory entries |
| `olemap` | Display OLE sector map |

## Development

### Installation (dev mode)

```bash
pip install -e .
# or
pip install -r requirements.txt
```

### Running Tools from Source

```bash
python -m oletools.olevba [options] file
python -m oletools.mraptor [options] file
# etc.
```

### Running Tests

```bash
# Using unittest discovery
python -m unittest discover -v

# Or via setup.py
python setup.py test
```

Tests are organized under `tests/` by module name. See `tests/howto_add_unittests.txt` for guidelines on adding new tests.

### Adding Tests

- Create test files in `tests/<module_name>/` with a `__init__.py`
- Name test files `test_*.py`, classes `Test*`, methods `test_*`
- Store test data in `tests/test-data/<module_name>/` — **never include actual malware samples**
- Use `tests/unittest_template.py` as a starting template

## Dependencies

- `olefile>=0.46` — OLE file parsing
- `pyparsing>=2.2.0` — Parsing library
- `colorclass` — Colored terminal output
- `easygui` — GUI dialogs (olebrowse)

## Python Compatibility

Supports Python 2.7 and Python 3.4+. Use `from __future__ import print_function` for cross-version compatibility.

## Contributing

- Submit enhancements via GitHub pull requests (fork-based workflow)
- Report bugs at: https://github.com/decalage2/oletools/issues
- All new features should include corresponding tests

## CI

Travis CI runs tests against Python 2.7, 3.4, 3.5, 3.6, 3.7, nightly, pypy, and pypy3.
