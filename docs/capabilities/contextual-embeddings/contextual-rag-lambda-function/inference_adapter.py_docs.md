# Documentation: inference_adapter.py

## File Metadata

- **Path:** `capabilities/contextual-embeddings/contextual-rag-lambda-function/inference_adapter.py`
- **Size:** 1468 bytes
- **Lines:** 43
- **Type:** text/x-python

## Original Source

```python
import json
import boto3
from botocore.exceptions import ClientError


class InferenceAdapter:
    def __init__(self):
        self.bedrock_runtime = boto3.client(
            service_name="bedrock-runtime",
            region_name="us-east-1",  # change region as needed
        )
        self.model_id = "anthropic.claude-haiku-4-5-20251001-v1:0"

    def invoke_model_with_response_stream(self, prompt, max_tokens=1000):
        request_body = json.dumps(
            {
                "anthropic_version": "bedrock-2023-05-31",
                "max_tokens": max_tokens,
                "messages": [{"role": "user", "content": prompt}],
                "temperature": 0.0,
            }
        )

        # Invoke the model
        try:
            response = self.bedrock_runtime.invoke_model_with_response_stream(
                modelId=self.model_id,
                contentType="application/json",
                accept="application/json",
                body=request_body,
            )

            for event in response.get("body"):
                chunk = json.loads(event["chunk"]["bytes"].decode())
                if chunk["type"] == "content_block_delta":
                    yield chunk["delta"]["text"]
                elif chunk["type"] == "message_delta":
                    if "stop_reason" in chunk["delta"]:
                        break

        except ClientError as e:
            print(f"An error occurred: {e}")
            yield None

```

## High-Level Overview

This is a Python file.

**Classes defined:** InferenceAdapter

**Functions defined:** __init__, invoke_model_with_response_stream

**Dependencies:** botocore.exceptions, json, boto3



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- `botocore/exceptions.py` (imported)

## Tests & Usage

- No test framework detected
- No specific test execution instructions available
