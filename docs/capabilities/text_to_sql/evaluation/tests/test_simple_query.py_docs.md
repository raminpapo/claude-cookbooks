# Documentation: test_simple_query.py

## File Metadata

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_simple_query.py`
- **Size:** 437 bytes
- **Lines:** 13
- **Type:** text/x-python

## Original Source

```python
from utils import extract_sql


def get_assert(output, context):
    sql = extract_sql(output)
    required_elements = ["select", "from employees", "join departments", "name = 'engineering'"]
    result = all(element in sql.lower() for element in required_elements)

    return {
        "pass": result,
        "score": 1 if result else 0,
        "reason": f"SQL query {'is correct' if result else 'is incorrect or not found'}",
    }

```

## High-Level Overview

This is a Python file.

**Functions defined:** get_assert

**Dependencies:** utils



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- `utils.py` (imported)

## Tests & Usage

- This appears to be a test file
