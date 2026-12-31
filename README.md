# rudolph-dukewyx-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m rudolph_dukewyx_kit.cli --help
```

```python
from rudolph_dukewyx_kit.core import RudolphDukewyxTool

tool = RudolphDukewyxTool()
print(tool)
```

## Layout

```
rudolph_dukewyx_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 rudolph-dukewyx
