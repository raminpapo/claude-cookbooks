# Documentation: utils.py

## File Metadata

- **Path:** `capabilities/text_to_sql/evaluation/tests/utils.py`
- **Size:** 365 bytes
- **Lines:** 17
- **Type:** text/x-python

## Original Source

```python
# sql_utils.py
import re
import sqlite3


def extract_sql(text):
    match = re.search(r"<sql>(.*?)</sql>", text, re.DOTALL)
    return match.group(1).strip() if match else ""


def execute_sql(sql):
    conn = sqlite3.connect("../data/data.db")
    cursor = conn.cursor()
    cursor.execute(sql)
    results = cursor.fetchall()
    conn.close()
    return results

```

## High-Level Overview

This is a Python file.

**Functions defined:** extract_sql, execute_sql

**Dependencies:** sqlite3, re



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- This appears to be a test file
