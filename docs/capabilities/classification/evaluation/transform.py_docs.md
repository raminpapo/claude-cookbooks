# Documentation: transform.py

## File Metadata

- **Path:** `capabilities/classification/evaluation/transform.py`
- **Size:** 217 bytes
- **Lines:** 6
- **Type:** text/x-python

## Original Source

```python
def get_transform(output, context):
    try:
        return output.split("<category>")[1].split("</category>")[0].strip()
    except Exception as e:
        print(f"Error in get_transform: {e}")
        return output

```

## High-Level Overview

This is a Python file.

**Functions defined:** get_transform



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- No test framework detected
- No specific test execution instructions available
