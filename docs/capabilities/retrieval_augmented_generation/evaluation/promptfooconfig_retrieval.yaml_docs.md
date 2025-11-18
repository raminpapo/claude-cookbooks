# Documentation: promptfooconfig_retrieval.yaml

## File Metadata

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/promptfooconfig_retrieval.yaml`
- **Size:** 375 bytes
- **Lines:** 11
- **Type:** application/yaml

## Original Source

```yaml
# Learn more about building a configuration: https://promptfoo.dev/docs/configuration/guide
description: "Retrieval - Base Eval"

prompts: ['{{ query }}']
providers: [
  'python:provider_retrieval.py:retrieve_base',
  'python:provider_retrieval.py:retrieve_level_two',
  'python:provider_retrieval.py:retrieve_level_three'
  ]

tests: promptfoo_datasets/retrieval_dataset.csv
```

## High-Level Overview

This is a configuration file.



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- No test framework detected
- No specific test execution instructions available
