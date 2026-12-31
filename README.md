# hailey-englishvvw-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m hailey_englishvvw_kit.cli --help
```

```python
from hailey_englishvvw_kit.core import HaileyEnglishvvwTool

tool = HaileyEnglishvvwTool()
print(tool)
```

## Layout

```
hailey_englishvvw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 hailey-englishvvw
