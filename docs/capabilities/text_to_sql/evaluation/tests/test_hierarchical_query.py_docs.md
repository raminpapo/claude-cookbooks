# Documentation: test_hierarchical_query.py

## File Metadata

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_hierarchical_query.py`
- **Size:** 998 bytes
- **Lines:** 27
- **Type:** text/x-python

## Original Source

```python
from utils import extract_sql, execute_sql


def get_assert(output, context):
    sql = extract_sql(output)

    try:
        results = execute_sql(sql)
        execution_success = True
        result_valid = (
            len(results) > 0 and len(results[0]) == 4
        )  # department, employee name, salary, percentage difference
        if result_valid:
            for row in results:
                if not (isinstance(row[2], (int, float)) and isinstance(row[3], (int, float))):
                    result_valid = False
                    break
    except Exception as e:
        execution_success = False
        result_valid = False
        print(f"SQL execution error: {e}")

    return {
        "pass": execution_success and result_valid,
        "score": 1 if (execution_success and result_valid) else 0,
        "reason": f"SQL {'executed successfully' if execution_success else 'failed to execute'}. {'Valid results obtained' if result_valid else 'Invalid or no results'}",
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
