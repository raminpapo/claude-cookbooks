# Comprehensive Repository Documentation Book

**Generated:** 2025-11-18 23:17:07

## About This Book

This comprehensive book contains complete documentation for the entire repository, organized by folder structure and enriched with detailed file documentation.

## Table of Contents

This book is organized into chapters based on the repository's folder structure. Each chapter contains:

1. Folder overview and purpose
2. Key concepts and architecture
3. File-by-file documentation summaries

## Navigation

- For keyword searches, see: [keywords.md](./keywords.md)
- For folder-specific indexes, see: [index.md](./index.md)
- For verification details, see: [verification_report.md](./verification_report.md)

---

## Files in This Chapter



### Documentation Files

- [__init__.py](./__init__.py_docs.md)



### File Details

#### __init__.py

- **Path:** `anthropic_cookbook/__init__.py`
- **Size:** 0 bytes
- **Lines:** 0
- **Type:** text/x-python

This is a Python file.

*Full documentation: [__init__.py_docs.md](./anthropic_cookbook/__init__.py_docs.md)*

## Files in This Chapter



### Subfolders

- [classification/](./classification/index.md)
- [contextual-embeddings/](./contextual-embeddings/index.md)
- [retrieval_augmented_generation/](./retrieval_augmented_generation/index.md)
- [summarization/](./summarization/index.md)
- [text_to_sql/](./text_to_sql/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/README.md`
- **Size:** 2944 bytes
- **Lines:** 19
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Claude Capabilities
- Guides
- Getting Started

*Full documentation: [README.md_docs.md](./capabilities/README.md_docs.md)*

## Files in This Chapter



### Subfolders

- [data/](./data/index.md)
- [evaluation/](./evaluation/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [guide.ipynb](./guide.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/classification/README.md`
- **Size:** 370 bytes
- **Lines:** 11
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Classification with Claude
- Contents

*Full documentation: [README.md_docs.md](./capabilities/classification/README.md_docs.md)*

#### guide.ipynb

- **Path:** `capabilities/classification/guide.ipynb`
- **Size:** 402312 bytes
- **Lines:** 1145
- **Type:** text/plain

Generic text file with 1145 lines.

*Full documentation: [guide.ipynb_docs.md](./capabilities/classification/guide.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [results.csv](./results.csv_docs.md)
- [test.tsv](./test.tsv_docs.md)
- [train.tsv](./train.tsv_docs.md)
- [vector_db.pkl](./vector_db.pkl_docs.md)



### File Details

#### results.csv

- **Path:** `capabilities/classification/data/results.csv`
- **Size:** 284414 bytes
- **Lines:** 4431
- **Type:** text/csv

Generic text file with 4431 lines.

*Full documentation: [results.csv_docs.md](./capabilities/classification/data/results.csv_docs.md)*

#### test.tsv

- **Path:** `capabilities/classification/data/test.tsv`
- **Size:** 19545 bytes
- **Lines:** 69
- **Type:** text/tab-separated-values

Generic text file with 69 lines.

*Full documentation: [test.tsv_docs.md](./capabilities/classification/data/test.tsv_docs.md)*

#### train.tsv

- **Path:** `capabilities/classification/data/train.tsv`
- **Size:** 14408 bytes
- **Lines:** 69
- **Type:** text/tab-separated-values

Generic text file with 69 lines.

*Full documentation: [train.tsv_docs.md](./capabilities/classification/data/train.tsv_docs.md)*

#### vector_db.pkl

- **Path:** `capabilities/classification/data/vector_db.pkl`
- **Size:** 2202579 bytes
- **Type:** application/octet-stream
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [vector_db.pkl_docs.md](./capabilities/classification/data/vector_db.pkl_docs.md)*

## Files in This Chapter



### Documentation Files

- [README.md](./README.md_docs.md)
- [dataset.csv](./dataset.csv_docs.md)
- [promptfooconfig.yaml](./promptfooconfig.yaml_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [transform.py](./transform.py_docs.md)
- [vectordb.py](./vectordb.py_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/classification/evaluation/README.md`
- **Size:** 3667 bytes
- **Lines:** 57
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Evaluations with Promptfoo
- Pre-requisities
- Getting Started
- Run the eval

*Full documentation: [README.md_docs.md](./capabilities/classification/evaluation/README.md_docs.md)*

#### dataset.csv

- **Path:** `capabilities/classification/evaluation/dataset.csv`
- **Size:** 21549 bytes
- **Lines:** 69
- **Type:** text/csv

Generic text file with 69 lines.

*Full documentation: [dataset.csv_docs.md](./capabilities/classification/evaluation/dataset.csv_docs.md)*

#### promptfooconfig.yaml

- **Path:** `capabilities/classification/evaluation/promptfooconfig.yaml`
- **Size:** 1457 bytes
- **Lines:** 57
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [promptfooconfig.yaml_docs.md](./capabilities/classification/evaluation/promptfooconfig.yaml_docs.md)*

#### prompts.py

- **Path:** `capabilities/classification/evaluation/prompts.py`
- **Size:** 5607 bytes
- **Lines:** 168
- **Type:** text/x-python

This is a Python file.
**Functions defined:** simple_classify, rag_classify, rag_chain_of_thought_classify
**Dependencies:** vectordb, textwrap
**Module Description:**
<category> 
    <label>Billing Inquiries</label>
    <content> Questions about invoices, charges, fees, and premiums Requests for clarification on billing statements Inquiries about payment methods and due dates 
    </content> 
</category> 
<category> 

*Full documentation: [prompts.py_docs.md](./capabilities/classification/evaluation/prompts.py_docs.md)*

#### transform.py

- **Path:** `capabilities/classification/evaluation/transform.py`
- **Size:** 217 bytes
- **Lines:** 6
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_transform

*Full documentation: [transform.py_docs.md](./capabilities/classification/evaluation/transform.py_docs.md)*

#### vectordb.py

- **Path:** `capabilities/classification/evaluation/vectordb.py`
- **Size:** 2775 bytes
- **Lines:** 82
- **Type:** text/x-python

This is a Python file.
**Classes defined:** VectorDB
**Functions defined:** __init__, load_data, search, load_db
**Dependencies:** pickle, numpy, voyageai, os, json

*Full documentation: [vectordb.py_docs.md](./capabilities/classification/evaluation/vectordb.py_docs.md)*

## Files in This Chapter



### Subfolders

- [contextual-rag-lambda-function/](./contextual-rag-lambda-function/index.md)
- [data/](./data/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [guide.ipynb](./guide.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/contextual-embeddings/README.md`
- **Size:** 393 bytes
- **Lines:** 11
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Retrieval Augmented Generation with Contextual Embeddings
- Contents

*Full documentation: [README.md_docs.md](./capabilities/contextual-embeddings/README.md_docs.md)*

#### guide.ipynb

- **Path:** `capabilities/contextual-embeddings/guide.ipynb`
- **Size:** 78538 bytes
- **Lines:** 1838
- **Type:** text/plain

Generic text file with 1838 lines.

*Full documentation: [guide.ipynb_docs.md](./capabilities/contextual-embeddings/guide.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [inference_adapter.py](./inference_adapter.py_docs.md)
- [lambda_function.py](./lambda_function.py_docs.md)
- [s3_adapter.py](./s3_adapter.py_docs.md)



### File Details

#### inference_adapter.py

- **Path:** `capabilities/contextual-embeddings/contextual-rag-lambda-function/inference_adapter.py`
- **Size:** 1468 bytes
- **Lines:** 43
- **Type:** text/x-python

This is a Python file.
**Classes defined:** InferenceAdapter
**Functions defined:** __init__, invoke_model_with_response_stream
**Dependencies:** botocore.exceptions, json, boto3

*Full documentation: [inference_adapter.py_docs.md](./capabilities/contextual-embeddings/contextual-rag-lambda-function/inference_adapter.py_docs.md)*

#### lambda_function.py

- **Path:** `capabilities/contextual-embeddings/contextual-rag-lambda-function/lambda_function.py`
- **Size:** 3555 bytes
- **Lines:** 99
- **Type:** text/x-python

This is a Python file.
**Functions defined:** lambda_handler
**Dependencies:** inference_adapter, s3_adapter, json, logging
**Module Description:**
<document>
    {doc_content}
    </document>
    Here is the chunk we want to situate within the whole document
    <chunk>
    {chunk_content}

*Full documentation: [lambda_function.py_docs.md](./capabilities/contextual-embeddings/contextual-rag-lambda-function/lambda_function.py_docs.md)*

#### s3_adapter.py

- **Path:** `capabilities/contextual-embeddings/contextual-rag-lambda-function/s3_adapter.py`
- **Size:** 2334 bytes
- **Lines:** 73
- **Type:** text/x-python

This is a Python file.
**Classes defined:** S3Adapter
**Functions defined:** __init__, write_output_to_s3, read_from_s3, parse_s3_path
**Dependencies:** botocore.exceptions, json, boto3
**Module Description:**
Write a JSON object to an S3 bucket
        :param bucket_name: Name of the S3 bucket
        :param file_name: Name of the file to be created in the bucket
        :param json_data: JSON object to be written
        :return: True if file was uploaded, else False

*Full documentation: [s3_adapter.py_docs.md](./capabilities/contextual-embeddings/contextual-rag-lambda-function/s3_adapter.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [codebase_chunks.json](./codebase_chunks.json_docs.md)
- [evaluation_set.jsonl](./evaluation_set.jsonl_docs.md)



### File Details

#### codebase_chunks.json

- **Path:** `capabilities/contextual-embeddings/data/codebase_chunks.json`
- **Size:** 1126046 bytes
- **Lines:** 4317
- **Type:** application/json

This is a configuration file.

*Full documentation: [codebase_chunks.json_docs.md](./capabilities/contextual-embeddings/data/codebase_chunks.json_docs.md)*

#### evaluation_set.jsonl

- **Path:** `capabilities/contextual-embeddings/data/evaluation_set.jsonl`
- **Size:** 3571229 bytes
- **Lines:** 248
- **Type:** text/plain

Generic text file with 248 lines.

*Full documentation: [evaluation_set.jsonl_docs.md](./capabilities/contextual-embeddings/data/evaluation_set.jsonl_docs.md)*

## Files in This Chapter



### Subfolders

- [data/](./data/index.md)
- [evaluation/](./evaluation/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [guide.ipynb](./guide.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/retrieval_augmented_generation/README.md`
- **Size:** 375 bytes
- **Lines:** 11
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Retrieval Augmented Generation with Claude
- Contents

*Full documentation: [README.md_docs.md](./capabilities/retrieval_augmented_generation/README.md_docs.md)*

#### guide.ipynb

- **Path:** `capabilities/retrieval_augmented_generation/guide.ipynb`
- **Size:** 664070 bytes
- **Lines:** 10502
- **Type:** text/plain

Generic text file with 10502 lines.

*Full documentation: [guide.ipynb_docs.md](./capabilities/retrieval_augmented_generation/guide.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [anthropic_docs.json](./anthropic_docs.json_docs.md)
- [anthropic_summary_indexed_docs.json](./anthropic_summary_indexed_docs.json_docs.md)
- [end_to_end_results.json](./end_to_end_results.json_docs.md)
- [retrieval_results.json](./retrieval_results.json_docs.md)



### File Details

#### anthropic_docs.json

- **Path:** `capabilities/retrieval_augmented_generation/data/anthropic_docs.json`
- **Size:** 940026 bytes
- **Lines:** 1162
- **Type:** application/json

This is a configuration file.

*Full documentation: [anthropic_docs.json_docs.md](./capabilities/retrieval_augmented_generation/data/anthropic_docs.json_docs.md)*

#### anthropic_summary_indexed_docs.json

- **Path:** `capabilities/retrieval_augmented_generation/data/anthropic_summary_indexed_docs.json`
- **Size:** 1016381 bytes
- **Lines:** 1394
- **Type:** application/json

This is a configuration file.

*Full documentation: [anthropic_summary_indexed_docs.json_docs.md](./capabilities/retrieval_augmented_generation/data/anthropic_summary_indexed_docs.json_docs.md)*

#### end_to_end_results.json

- **Path:** `capabilities/retrieval_augmented_generation/data/end_to_end_results.json`
- **Size:** 12225158 bytes
- **Lines:** 56415
- **Type:** application/json

This is a configuration file.
**Configuration keys:** evalId, results, config, shareableUrl

*Full documentation: [end_to_end_results.json_docs.md](./capabilities/retrieval_augmented_generation/data/end_to_end_results.json_docs.md)*

#### retrieval_results.json

- **Path:** `capabilities/retrieval_augmented_generation/data/retrieval_results.json`
- **Size:** 2756815 bytes
- **Lines:** 76831
- **Type:** application/json

This is a configuration file.
**Configuration keys:** evalId, results, config, shareableUrl

*Full documentation: [retrieval_results.json_docs.md](./capabilities/retrieval_augmented_generation/data/retrieval_results.json_docs.md)*

## Files in This Chapter



### Subfolders

- [csvs/](./csvs/index.md)
- [json_results/](./json_results/index.md)
- [promptfoo_datasets/](./promptfoo_datasets/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [docs_evaluation_dataset.json](./docs_evaluation_dataset.json_docs.md)
- [eval_end_to_end.py](./eval_end_to_end.py_docs.md)
- [eval_retrieval.py](./eval_retrieval.py_docs.md)
- [promptfooconfig_end_to_end.yaml](./promptfooconfig_end_to_end.yaml_docs.md)
- [promptfooconfig_retrieval.yaml](./promptfooconfig_retrieval.yaml_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [provider_retrieval.py](./provider_retrieval.py_docs.md)
- [vectordb.py](./vectordb.py_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/README.md`
- **Size:** 4513 bytes
- **Lines:** 59
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Evaluations with Promptfoo
- Pre-requisities
- Getting Started
- Retrieval Evaluations
- End to End Evaluations
- Run the eval

*Full documentation: [README.md_docs.md](./capabilities/retrieval_augmented_generation/evaluation/README.md_docs.md)*

#### docs_evaluation_dataset.json

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/docs_evaluation_dataset.json`
- **Size:** 63353 bytes
- **Lines:** 894
- **Type:** application/json

This is a configuration file.

*Full documentation: [docs_evaluation_dataset.json_docs.md](./capabilities/retrieval_augmented_generation/evaluation/docs_evaluation_dataset.json_docs.md)*

#### eval_end_to_end.py

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/eval_end_to_end.py`
- **Size:** 3353 bytes
- **Lines:** 89
- **Type:** text/x-python

This is a Python file.
**Functions defined:** evaluate_end_to_end, get_assert
**Dependencies:** os, anthropic, typing, re
**Module Description:**
You are an AI assistant tasked with evaluating the correctness of answers to questions about Anthropic's documentation.
    Question: {query}
    Correct Answer: {correct_answer}
    Generated Answer: {generated_answer}
    Is the Generated Answer correct based on the Correct Answer? You should pay attention to the substance of the answer, and ignore minute details that may differ. 
    Small differences or changes in wording don't matter. If the generated answer and correct answer are saying essentially the same thing then that generated answer should be marked correct. 

*Full documentation: [eval_end_to_end.py_docs.md](./capabilities/retrieval_augmented_generation/evaluation/eval_end_to_end.py_docs.md)*

#### eval_retrieval.py

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/eval_retrieval.py`
- **Size:** 3465 bytes
- **Lines:** 94
- **Type:** text/x-python

This is a Python file.
**Functions defined:** calculate_mrr, evaluate_retrieval, get_assert
**Dependencies:** ast, typing

*Full documentation: [eval_retrieval.py_docs.md](./capabilities/retrieval_augmented_generation/evaluation/eval_retrieval.py_docs.md)*

#### promptfooconfig_end_to_end.yaml

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/promptfooconfig_end_to_end.yaml`
- **Size:** 584 bytes
- **Lines:** 22
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [promptfooconfig_end_to_end.yaml_docs.md](./capabilities/retrieval_augmented_generation/evaluation/promptfooconfig_end_to_end.yaml_docs.md)*

#### promptfooconfig_retrieval.yaml

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/promptfooconfig_retrieval.yaml`
- **Size:** 375 bytes
- **Lines:** 11
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [promptfooconfig_retrieval.yaml_docs.md](./capabilities/retrieval_augmented_generation/evaluation/promptfooconfig_retrieval.yaml_docs.md)*

#### prompts.py

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/prompts.py`
- **Size:** 7057 bytes
- **Lines:** 192
- **Type:** text/x-python

This is a Python file.
**Functions defined:** _retrieve_base, answer_query_base, retrieve_level_two, answer_query_level_two, _rerank_results, _retrieve_advanced, answer_query_level_three
**Dependencies:** vectordb, anthropic, os, json, typing
**Module Description:**
You have been tasked with helping us to answer the following query: 
    <query>
    {input_query}
    </query>
    You have access to the following documents which are meant to provide context as you answer the query:
    <documents>

*Full documentation: [prompts.py_docs.md](./capabilities/retrieval_augmented_generation/evaluation/prompts.py_docs.md)*

#### provider_retrieval.py

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/provider_retrieval.py`
- **Size:** 5071 bytes
- **Lines:** 144
- **Type:** text/x-python

This is a Python file.
**Functions defined:** retrieve_base, retrieve_level_two, _rerank_results, retrieve_level_three
**Dependencies:** vectordb, anthropic, os, json, typing
**Module Description:**
Query: {query}
    You are about to be given a group of documents, each preceded by its index number in square brackets. Your task is to select the only {k} most relevant documents from the list to help us answer the query.
    {joined_summaries}
    Output only the indices of {k} most relevant documents in order of relevance, separated by commas, enclosed in XML tags here:
    <relevant_indices>put the numbers of your indices here, seeparted by commas</relevant_indices>

*Full documentation: [provider_retrieval.py_docs.md](./capabilities/retrieval_augmented_generation/evaluation/provider_retrieval.py_docs.md)*

#### vectordb.py

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/vectordb.py`
- **Size:** 6144 bytes
- **Lines:** 173
- **Type:** text/x-python

This is a Python file.
**Classes defined:** VectorDB, SummaryIndexedVectorDB
**Functions defined:** __init__, load_data, _embed_and_store, search, save_db, load_db, __init__, load_data, _embed_and_store, search, save_db, load_db
**Dependencies:** pickle, numpy, voyageai, os, json

*Full documentation: [vectordb.py_docs.md](./capabilities/retrieval_augmented_generation/evaluation/vectordb.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [evaluation_results_detailed.csv](./evaluation_results_detailed.csv_docs.md)
- [evaluation_results_detailed_level_three.csv](./evaluation_results_detailed_level_three.csv_docs.md)
- [evaluation_results_detailed_level_two.csv](./evaluation_results_detailed_level_two.csv_docs.md)
- [evaluation_results_detailed_one.csv](./evaluation_results_detailed_one.csv_docs.md)



### File Details

#### evaluation_results_detailed.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed.csv`
- **Size:** 15581 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [evaluation_results_detailed.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed.csv_docs.md)*

#### evaluation_results_detailed_level_three.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_level_three.csv`
- **Size:** 15674 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [evaluation_results_detailed_level_three.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_level_three.csv_docs.md)*

#### evaluation_results_detailed_level_two.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_level_two.csv`
- **Size:** 15619 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [evaluation_results_detailed_level_two.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_level_two.csv_docs.md)*

#### evaluation_results_detailed_one.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_one.csv`
- **Size:** 15581 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [evaluation_results_detailed_one.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/csvs/evaluation_results_detailed_one.csv_docs.md)*

## Files in This Chapter



### Documentation Files

- [evaluation_results_level_three.json](./evaluation_results_level_three.json_docs.md)
- [evaluation_results_level_two.json](./evaluation_results_level_two.json_docs.md)
- [evaluation_results_one.json](./evaluation_results_one.json_docs.md)



### File Details

#### evaluation_results_level_three.json

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_level_three.json`
- **Size:** 232 bytes
- **Lines:** 8
- **Type:** application/json

This is a configuration file.
**Configuration keys:** name, average_precision, average_recall, average_f1, average_mrr, end_to_end_accuracy

*Full documentation: [evaluation_results_level_three.json_docs.md](./capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_level_three.json_docs.md)*

#### evaluation_results_level_two.json

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_level_two.json`
- **Size:** 218 bytes
- **Lines:** 8
- **Type:** application/json

This is a configuration file.
**Configuration keys:** name, average_precision, average_recall, average_f1, average_mrr, end_to_end_accuracy

*Full documentation: [evaluation_results_level_two.json_docs.md](./capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_level_two.json_docs.md)*

#### evaluation_results_one.json

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_one.json`
- **Size:** 212 bytes
- **Lines:** 8
- **Type:** application/json

This is a configuration file.
**Configuration keys:** name, average_precision, average_recall, average_f1, average_mrr, end_to_end_accuracy

*Full documentation: [evaluation_results_one.json_docs.md](./capabilities/retrieval_augmented_generation/evaluation/json_results/evaluation_results_one.json_docs.md)*

## Files in This Chapter



### Documentation Files

- [end_to_end_dataset.csv](./end_to_end_dataset.csv_docs.md)
- [retrieval_dataset.csv](./retrieval_dataset.csv_docs.md)



### File Details

#### end_to_end_dataset.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/promptfoo_datasets/end_to_end_dataset.csv`
- **Size:** 39349 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [end_to_end_dataset.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/promptfoo_datasets/end_to_end_dataset.csv_docs.md)*

#### retrieval_dataset.csv

- **Path:** `capabilities/retrieval_augmented_generation/evaluation/promptfoo_datasets/retrieval_dataset.csv`
- **Size:** 32696 bytes
- **Lines:** 101
- **Type:** text/csv

Generic text file with 101 lines.

*Full documentation: [retrieval_dataset.csv_docs.md](./capabilities/retrieval_augmented_generation/evaluation/promptfoo_datasets/retrieval_dataset.csv_docs.md)*

## Files in This Chapter



### Subfolders

- [data/](./data/index.md)
- [evaluation/](./evaluation/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [guide.ipynb](./guide.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/summarization/README.md`
- **Size:** 353 bytes
- **Lines:** 11
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Summarization with Claude
- Contents

*Full documentation: [README.md_docs.md](./capabilities/summarization/README.md_docs.md)*

#### guide.ipynb

- **Path:** `capabilities/summarization/guide.ipynb`
- **Size:** 186769 bytes
- **Lines:** 1395
- **Type:** text/plain

Generic text file with 1395 lines.

*Full documentation: [guide.ipynb_docs.md](./capabilities/summarization/guide.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [Sample Sublease Agreement.pdf](./Sample Sublease Agreement.pdf_docs.md)
- [multiple_subleases.py](./multiple_subleases.py_docs.md)
- [results.csv](./results.csv_docs.md)
- [sample-lease1-summary.txt](./sample-lease1-summary.txt_docs.md)
- [sample-lease1.txt](./sample-lease1.txt_docs.md)
- [sample-lease2-summary.txt](./sample-lease2-summary.txt_docs.md)
- [sample-lease2.txt](./sample-lease2.txt_docs.md)
- [sample-lease3-summary.txt](./sample-lease3-summary.txt_docs.md)
- [sample-lease3.txt](./sample-lease3.txt_docs.md)
- [sample-lease4-summary.txt](./sample-lease4-summary.txt_docs.md)
- [sample-lease4.txt](./sample-lease4.txt_docs.md)
- [sample-lease5-summary.txt](./sample-lease5-summary.txt_docs.md)
- [sample-lease5.txt](./sample-lease5.txt_docs.md)
- [sample-lease6-summary.txt](./sample-lease6-summary.txt_docs.md)
- [sample-lease6.txt](./sample-lease6.txt_docs.md)
- [sample-lease7-summary.txt](./sample-lease7-summary.txt_docs.md)
- [sample-lease7.txt](./sample-lease7.txt_docs.md)
- [sample-lease8-summary.txt](./sample-lease8-summary.txt_docs.md)
- [sample-lease8.txt](./sample-lease8.txt_docs.md)
- [sample-lease9-summary.txt](./sample-lease9-summary.txt_docs.md)
- [sample-lease9.txt](./sample-lease9.txt_docs.md)



### File Details

#### Sample Sublease Agreement.pdf

- **Path:** `capabilities/summarization/data/Sample Sublease Agreement.pdf`
- **Size:** 4290060 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [Sample Sublease Agreement.pdf_docs.md](./capabilities/summarization/data/Sample Sublease Agreement.pdf_docs.md)*

#### multiple_subleases.py

- **Path:** `capabilities/summarization/data/multiple_subleases.py`
- **Size:** 90266 bytes
- **Lines:** 813
- **Type:** text/x-python

This is a Python file.
**Module Description:**
COMMERCIAL SUBLEASE AGREEMENT
THIS COMMERCIAL SUBLEASE AGREEMENT (hereinafter referred to as the "Sublease") is made and entered into on this 15th day of August, 2023 (the "Effective Date"), by and between:
SUBLESSOR: Apex Innovations, Inc., a Delaware corporation with its principal place of business at 1234 Tech Boulevard, Suite 5000, San Francisco, CA 94105 (hereinafter referred to as the "Sublessor")
AND
SUBLESSEE: Quantum Dynamics, LLC, a California limited liability company with its principal place of business at 5678 Startup Lane, Palo Alto, CA 94301 (hereinafter referred to as the "Sublessee")
WITNESSETH:
WHEREAS, Sublessor is the Tenant under that certain Master Lease Agreement dated January 1, 2020 (hereinafter referred to as the "Master Lease"), wherein Innovate Properties, LLP (hereinafter referred to as the "Master Lessor") leased to Sublessor those certain premises consisting of approximately 50,000 square feet of office space located at 9876 Innovation Park, Building C, Floors 10-12, San Francisco, CA 94107 (hereinafter referred to as the "Master Premises");
WHEREAS, Sublessor desires to sublease a portion of the Master Premises to Sublessee, and Sublessee desires to sublease the same from Sublessor;

*Full documentation: [multiple_subleases.py_docs.md](./capabilities/summarization/data/multiple_subleases.py_docs.md)*

#### results.csv

- **Path:** `capabilities/summarization/data/results.csv`
- **Size:** 1025271 bytes
- **Lines:** 9987
- **Type:** text/csv

Generic text file with 9987 lines.

*Full documentation: [results.csv_docs.md](./capabilities/summarization/data/results.csv_docs.md)*

#### sample-lease1-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease1-summary.txt`
- **Size:** 2435 bytes
- **Lines:** 60
- **Type:** text/plain

Generic text file with 60 lines.

*Full documentation: [sample-lease1-summary.txt_docs.md](./capabilities/summarization/data/sample-lease1-summary.txt_docs.md)*

#### sample-lease1.txt

- **Path:** `capabilities/summarization/data/sample-lease1.txt`
- **Size:** 163991 bytes
- **Lines:** 1143
- **Type:** text/plain

Generic text file with 1143 lines.

*Full documentation: [sample-lease1.txt_docs.md](./capabilities/summarization/data/sample-lease1.txt_docs.md)*

#### sample-lease2-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease2-summary.txt`
- **Size:** 2266 bytes
- **Lines:** 55
- **Type:** text/plain

Generic text file with 55 lines.

*Full documentation: [sample-lease2-summary.txt_docs.md](./capabilities/summarization/data/sample-lease2-summary.txt_docs.md)*

#### sample-lease2.txt

- **Path:** `capabilities/summarization/data/sample-lease2.txt`
- **Size:** 49363 bytes
- **Lines:** 294
- **Type:** text/plain

Generic text file with 294 lines.

*Full documentation: [sample-lease2.txt_docs.md](./capabilities/summarization/data/sample-lease2.txt_docs.md)*

#### sample-lease3-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease3-summary.txt`
- **Size:** 2666 bytes
- **Lines:** 60
- **Type:** text/plain

Generic text file with 60 lines.

*Full documentation: [sample-lease3-summary.txt_docs.md](./capabilities/summarization/data/sample-lease3-summary.txt_docs.md)*

#### sample-lease3.txt

- **Path:** `capabilities/summarization/data/sample-lease3.txt`
- **Size:** 198902 bytes
- **Lines:** 1549
- **Type:** text/plain

Generic text file with 1549 lines.

*Full documentation: [sample-lease3.txt_docs.md](./capabilities/summarization/data/sample-lease3.txt_docs.md)*

#### sample-lease4-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease4-summary.txt`
- **Size:** 2229 bytes
- **Lines:** 41
- **Type:** text/plain

Generic text file with 41 lines.

*Full documentation: [sample-lease4-summary.txt_docs.md](./capabilities/summarization/data/sample-lease4-summary.txt_docs.md)*

#### sample-lease4.txt

- **Path:** `capabilities/summarization/data/sample-lease4.txt`
- **Size:** 56750 bytes
- **Lines:** 836
- **Type:** text/plain

Generic text file with 836 lines.

*Full documentation: [sample-lease4.txt_docs.md](./capabilities/summarization/data/sample-lease4.txt_docs.md)*

#### sample-lease5-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease5-summary.txt`
- **Size:** 2161 bytes
- **Lines:** 39
- **Type:** text/plain

Generic text file with 39 lines.

*Full documentation: [sample-lease5-summary.txt_docs.md](./capabilities/summarization/data/sample-lease5-summary.txt_docs.md)*

#### sample-lease5.txt

- **Path:** `capabilities/summarization/data/sample-lease5.txt`
- **Size:** 143352 bytes
- **Lines:** 1246
- **Type:** text/plain

Generic text file with 1246 lines.

*Full documentation: [sample-lease5.txt_docs.md](./capabilities/summarization/data/sample-lease5.txt_docs.md)*

#### sample-lease6-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease6-summary.txt`
- **Size:** 2003 bytes
- **Lines:** 39
- **Type:** text/plain

Generic text file with 39 lines.

*Full documentation: [sample-lease6-summary.txt_docs.md](./capabilities/summarization/data/sample-lease6-summary.txt_docs.md)*

#### sample-lease6.txt

- **Path:** `capabilities/summarization/data/sample-lease6.txt`
- **Size:** 141073 bytes
- **Lines:** 778
- **Type:** text/plain

Generic text file with 778 lines.

*Full documentation: [sample-lease6.txt_docs.md](./capabilities/summarization/data/sample-lease6.txt_docs.md)*

#### sample-lease7-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease7-summary.txt`
- **Size:** 2188 bytes
- **Lines:** 41
- **Type:** text/plain

Generic text file with 41 lines.

*Full documentation: [sample-lease7-summary.txt_docs.md](./capabilities/summarization/data/sample-lease7-summary.txt_docs.md)*

#### sample-lease7.txt

- **Path:** `capabilities/summarization/data/sample-lease7.txt`
- **Size:** 47449 bytes
- **Lines:** 502
- **Type:** text/plain

Generic text file with 502 lines.

*Full documentation: [sample-lease7.txt_docs.md](./capabilities/summarization/data/sample-lease7.txt_docs.md)*

#### sample-lease8-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease8-summary.txt`
- **Size:** 1827 bytes
- **Lines:** 44
- **Type:** text/plain

Generic text file with 44 lines.

*Full documentation: [sample-lease8-summary.txt_docs.md](./capabilities/summarization/data/sample-lease8-summary.txt_docs.md)*

#### sample-lease8.txt

- **Path:** `capabilities/summarization/data/sample-lease8.txt`
- **Size:** 26076 bytes
- **Lines:** 345
- **Type:** text/plain

Generic text file with 345 lines.

*Full documentation: [sample-lease8.txt_docs.md](./capabilities/summarization/data/sample-lease8.txt_docs.md)*

#### sample-lease9-summary.txt

- **Path:** `capabilities/summarization/data/sample-lease9-summary.txt`
- **Size:** 2490 bytes
- **Lines:** 47
- **Type:** text/plain

Generic text file with 47 lines.

*Full documentation: [sample-lease9-summary.txt_docs.md](./capabilities/summarization/data/sample-lease9-summary.txt_docs.md)*

*... and 1 more files in this folder*

## Files in This Chapter



### Subfolders

- [custom_evals/](./custom_evals/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [promptfooconfig.yaml](./promptfooconfig.yaml_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [tests.yaml](./tests.yaml_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/summarization/evaluation/README.md`
- **Size:** 3388 bytes
- **Lines:** 66
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Evaluations with Promptfoo
- A Note on This Evaluation Suite
- Pre-requisities
- NOTE - Additional Deps
- Getting Started
- How it Works
- Overriding the Python binary

*Full documentation: [README.md_docs.md](./capabilities/summarization/evaluation/README.md_docs.md)*

#### promptfooconfig.yaml

- **Path:** `capabilities/summarization/evaluation/promptfooconfig.yaml`
- **Size:** 691 bytes
- **Lines:** 33
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [promptfooconfig.yaml_docs.md](./capabilities/summarization/evaluation/promptfooconfig.yaml_docs.md)*

#### prompts.py

- **Path:** `capabilities/summarization/evaluation/prompts.py`
- **Size:** 2019 bytes
- **Lines:** 66
- **Type:** text/x-python

This is a Python file.
**Functions defined:** basic_summarize, guided_legal_summary, summarize_long_document
**Module Description:**
You are a legal analyst known for highly accurate and detailed summaries of legal documents.
    Summarize the following text in bullet points. Focus on the main ideas and key details:
    {text}
    Here is the summary of the legal document: <summary>

*Full documentation: [prompts.py_docs.md](./capabilities/summarization/evaluation/prompts.py_docs.md)*

#### tests.yaml

- **Path:** `capabilities/summarization/evaluation/tests.yaml`
- **Size:** 4786 bytes
- **Lines:** 170
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [tests.yaml_docs.md](./capabilities/summarization/evaluation/tests.yaml_docs.md)*

## Files in This Chapter



### Documentation Files

- [bleu_eval.py](./bleu_eval.py_docs.md)
- [llm_eval.py](./llm_eval.py_docs.md)
- [rouge_eval.py](./rouge_eval.py_docs.md)



### File Details

#### bleu_eval.py

- **Path:** `capabilities/summarization/evaluation/custom_evals/bleu_eval.py`
- **Size:** 2197 bytes
- **Lines:** 59
- **Type:** text/x-python

This is a Python file.
**Functions defined:** nltk_bleu_eval, get_assert
**Dependencies:** nltk.tokenize, numpy, nltk.translate.bleu_score, nltk, typing
**Module Description:**
Calculate BLEU score using NLTK and evaluate against a threshold.
    Args:
    output (str): The output to evaluate.
    ground_truth (str): The ground_truth output.
    threshold (float): The threshold for the BLEU score (default: 0.5).
    Returns:

*Full documentation: [bleu_eval.py_docs.md](./capabilities/summarization/evaluation/custom_evals/bleu_eval.py_docs.md)*

#### llm_eval.py

- **Path:** `capabilities/summarization/evaluation/custom_evals/llm_eval.py`
- **Size:** 2953 bytes
- **Lines:** 81
- **Type:** text/x-python

This is a Python file.
**Functions defined:** llm_eval, get_assert
**Dependencies:** os, anthropic, json, typing
**Module Description:**
Evaluate summary using an LLM (Claude).
    Args:
    summary (str): The summary to evaluate.
    input (str): The original text that was summarized.
    Returns:
    bool: True if the average score is above the threshold, False otherwise.

*Full documentation: [llm_eval.py_docs.md](./capabilities/summarization/evaluation/custom_evals/llm_eval.py_docs.md)*

#### rouge_eval.py

- **Path:** `capabilities/summarization/evaluation/custom_evals/rouge_eval.py`
- **Size:** 1225 bytes
- **Lines:** 36
- **Type:** text/x-python

This is a Python file.
**Functions defined:** rouge_eval, get_assert
**Dependencies:** rouge_score, numpy, typing
**Module Description:**
Evaluate summary using ROUGE scores.
    Args:
    summary (str): The summary to evaluate.
    ground_truth (str): The ground_truth summary.
    threshold (float): The threshold for the ROUGE score (default: 0.3).
    Returns:

*Full documentation: [rouge_eval.py_docs.md](./capabilities/summarization/evaluation/custom_evals/rouge_eval.py_docs.md)*

## Files in This Chapter



### Subfolders

- [data/](./data/index.md)
- [evaluation/](./evaluation/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [guide.ipynb](./guide.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/text_to_sql/README.md`
- **Size:** 357 bytes
- **Lines:** 11
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Text-to-SQL with Claude
- Contents

*Full documentation: [README.md_docs.md](./capabilities/text_to_sql/README.md_docs.md)*

#### guide.ipynb

- **Path:** `capabilities/text_to_sql/guide.ipynb`
- **Size:** 2984776 bytes
- **Lines:** 2336
- **Type:** text/plain

Generic text file with 2336 lines.

*Full documentation: [guide.ipynb_docs.md](./capabilities/text_to_sql/guide.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [data.db](./data.db_docs.md)
- [results.csv](./results.csv_docs.md)
- [vector_db.pkl](./vector_db.pkl_docs.md)



### File Details

#### data.db

- **Path:** `capabilities/text_to_sql/data/data.db`
- **Size:** 24576 bytes
- **Type:** application/octet-stream
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [data.db_docs.md](./capabilities/text_to_sql/data/data.db_docs.md)*

#### results.csv

- **Path:** `capabilities/text_to_sql/data/results.csv`
- **Size:** 41311 bytes
- **Lines:** 1241
- **Type:** text/csv

Generic text file with 1241 lines.

*Full documentation: [results.csv_docs.md](./capabilities/text_to_sql/data/results.csv_docs.md)*

#### vector_db.pkl

- **Path:** `capabilities/text_to_sql/data/vector_db.pkl`
- **Size:** 818558 bytes
- **Type:** application/octet-stream
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [vector_db.pkl_docs.md](./capabilities/text_to_sql/data/vector_db.pkl_docs.md)*

## Files in This Chapter



### Subfolders

- [tests/](./tests/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [promptfooconfig.yaml](./promptfooconfig.yaml_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [vectordb.py](./vectordb.py_docs.md)



### File Details

#### README.md

- **Path:** `capabilities/text_to_sql/evaluation/README.md`
- **Size:** 2423 bytes
- **Lines:** 55
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Evaluations with Promptfoo
- A Note on This Evaluation Suite
- Pre-requisities
- Getting Started
- How it Works
- Overriding the Python binary

*Full documentation: [README.md_docs.md](./capabilities/text_to_sql/evaluation/README.md_docs.md)*

#### promptfooconfig.yaml

- **Path:** `capabilities/text_to_sql/evaluation/promptfooconfig.yaml`
- **Size:** 3587 bytes
- **Lines:** 93
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [promptfooconfig.yaml_docs.md](./capabilities/text_to_sql/evaluation/promptfooconfig.yaml_docs.md)*

#### prompts.py

- **Path:** `capabilities/text_to_sql/evaluation/prompts.py`
- **Size:** 7377 bytes
- **Lines:** 221
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_schema_info, generate_prompt, generate_prompt_with_examples, generate_prompt_with_cot, generate_prompt_with_rag
**Dependencies:** sqlite3
**Module Description:**
You are an AI assistant that converts natural language queries into SQL. 
    Given the following SQL database schema:
    {schema}
    Convert the following natural language query into SQL:
    {user_query}
    Provide only the SQL query in your response, enclosed within <sql> tags.

*Full documentation: [prompts.py_docs.md](./capabilities/text_to_sql/evaluation/prompts.py_docs.md)*

#### vectordb.py

- **Path:** `capabilities/text_to_sql/evaluation/vectordb.py`
- **Size:** 2098 bytes
- **Lines:** 62
- **Type:** text/x-python

This is a Python file.
**Classes defined:** VectorDB
**Functions defined:** __init__, load_db, load_data, search, save_db
**Dependencies:** pickle, numpy, voyageai, os, json

*Full documentation: [vectordb.py_docs.md](./capabilities/text_to_sql/evaluation/vectordb.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [test_above_average_salary.py](./test_above_average_salary.py_docs.md)
- [test_average_salary.py](./test_average_salary.py_docs.md)
- [test_budget_allocation.py](./test_budget_allocation.py_docs.md)
- [test_employee_count.py](./test_employee_count.py_docs.md)
- [test_employee_details.py](./test_employee_details.py_docs.md)
- [test_hierarchical_query.py](./test_hierarchical_query.py_docs.md)
- [test_simple_query.py](./test_simple_query.py_docs.md)
- [utils.py](./utils.py_docs.md)



### File Details

#### test_above_average_salary.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_above_average_salary.py`
- **Size:** 691 bytes
- **Lines:** 20
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_above_average_salary.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_above_average_salary.py_docs.md)*

#### test_average_salary.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_average_salary.py`
- **Size:** 687 bytes
- **Lines:** 20
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_average_salary.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_average_salary.py_docs.md)*

#### test_budget_allocation.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_budget_allocation.py`
- **Size:** 1092 bytes
- **Lines:** 29
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_budget_allocation.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_budget_allocation.py_docs.md)*

#### test_employee_count.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_employee_count.py`
- **Size:** 711 bytes
- **Lines:** 23
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_employee_count.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_employee_count.py_docs.md)*

#### test_employee_details.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_employee_details.py`
- **Size:** 1014 bytes
- **Lines:** 30
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_employee_details.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_employee_details.py_docs.md)*

#### test_hierarchical_query.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_hierarchical_query.py`
- **Size:** 998 bytes
- **Lines:** 27
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_hierarchical_query.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_hierarchical_query.py_docs.md)*

#### test_simple_query.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/test_simple_query.py`
- **Size:** 437 bytes
- **Lines:** 13
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_assert
**Dependencies:** utils

*Full documentation: [test_simple_query.py_docs.md](./capabilities/text_to_sql/evaluation/tests/test_simple_query.py_docs.md)*

#### utils.py

- **Path:** `capabilities/text_to_sql/evaluation/tests/utils.py`
- **Size:** 365 bytes
- **Lines:** 17
- **Type:** text/x-python

This is a Python file.
**Functions defined:** extract_sql, execute_sql
**Dependencies:** sqlite3, re

*Full documentation: [utils.py_docs.md](./capabilities/text_to_sql/evaluation/tests/utils.py_docs.md)*

## Files in This Chapter



### Subfolders

- [chief_of_staff_agent/](./chief_of_staff_agent/index.md)
- [observability_agent/](./observability_agent/index.md)
- [research_agent/](./research_agent/index.md)
- [utils/](./utils/index.md)

### Documentation Files

- [00_The_one_liner_research_agent.ipynb](./00_The_one_liner_research_agent.ipynb_docs.md)
- [01_The_chief_of_staff_agent.ipynb](./01_The_chief_of_staff_agent.ipynb_docs.md)
- [02_The_observability_agent.ipynb](./02_The_observability_agent.ipynb_docs.md)
- [README.md](./README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)



### File Details

#### .env.example

- **Path:** `claude_agent_sdk/.env.example`
- **Size:** 378 bytes
- **Lines:** 9
- **Type:** text/plain

Generic text file with 9 lines.

*Full documentation: [.env.example_docs.md](./claude_agent_sdk/.env.example_docs.md)*

#### .gitignore

- **Path:** `claude_agent_sdk/.gitignore`
- **Size:** 334 bytes
- **Lines:** 26
- **Type:** text/plain

Generic text file with 26 lines.

*Full documentation: [.gitignore_docs.md](./claude_agent_sdk/.gitignore_docs.md)*

#### 00_The_one_liner_research_agent.ipynb

- **Path:** `claude_agent_sdk/00_The_one_liner_research_agent.ipynb`
- **Size:** 24013 bytes
- **Lines:** 616
- **Type:** text/plain

Generic text file with 616 lines.

*Full documentation: [00_The_one_liner_research_agent.ipynb_docs.md](./claude_agent_sdk/00_The_one_liner_research_agent.ipynb_docs.md)*

#### 01_The_chief_of_staff_agent.ipynb

- **Path:** `claude_agent_sdk/01_The_chief_of_staff_agent.ipynb`
- **Size:** 27908 bytes
- **Lines:** 672
- **Type:** text/plain

Generic text file with 672 lines.

*Full documentation: [01_The_chief_of_staff_agent.ipynb_docs.md](./claude_agent_sdk/01_The_chief_of_staff_agent.ipynb_docs.md)*

#### 02_The_observability_agent.ipynb

- **Path:** `claude_agent_sdk/02_The_observability_agent.ipynb`
- **Size:** 17553 bytes
- **Lines:** 453
- **Type:** text/plain

Generic text file with 453 lines.

*Full documentation: [02_The_observability_agent.ipynb_docs.md](./claude_agent_sdk/02_The_observability_agent.ipynb_docs.md)*

#### README.md

- **Path:** `claude_agent_sdk/README.md`
- **Size:** 7532 bytes
- **Lines:** 127
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Building Powerful Agents with the Claude Agent SDK
- Getting Started
- 1. Install uv, [node](https://nodejs.org/en/download/), and the Claude Code CLI (if you haven't already)
- 2. Clone and set up the project
- 3. Register venv as Jupyter kernel so that you can use it in the notebooks
- 4. Claude API Key
- 5. GitHub Token for Notebook 02
- Tutorial Series Overview

*Full documentation: [README.md_docs.md](./claude_agent_sdk/README.md_docs.md)*

#### pyproject.toml

- **Path:** `claude_agent_sdk/pyproject.toml`
- **Size:** 280 bytes
- **Lines:** 12
- **Type:** text/plain

Generic text file with 12 lines.

*Full documentation: [pyproject.toml_docs.md](./claude_agent_sdk/pyproject.toml_docs.md)*

## Files in This Chapter



### Subfolders

- [.claude/](./.claude/index.md)
- [audit/](./audit/index.md)
- [financial_data/](./financial_data/index.md)
- [output_reports/](./output_reports/index.md)
- [scripts/](./scripts/index.md)

### Documentation Files

- [CLAUDE.md](./CLAUDE.md_docs.md)
- [agent.py](./agent.py_docs.md)
- [flow_diagram.md](./flow_diagram.md_docs.md)



### File Details

#### CLAUDE.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/CLAUDE.md`
- **Size:** 3065 bytes
- **Lines:** 95
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- CLAUDE.md - Chief of Staff Context
- Company Overview
- Financial Snapshot
- Team Structure
- Key Metrics
- Current Priorities (Q2 2024)
- Compensation Benchmarks
- Board Composition

*Full documentation: [CLAUDE.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/CLAUDE.md_docs.md)*

#### agent.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/agent.py`
- **Size:** 4333 bytes
- **Lines:** 122
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_activity_text, print_activity, send_query
**Dependencies:** asyncio, dotenv, claude_agent_sdk, os, json, typing, collections.abc
**Module Description:**
Chief of Staff Agent

*Full documentation: [agent.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/agent.py_docs.md)*

#### flow_diagram.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/flow_diagram.md`
- **Size:** 1506 bytes
- **Lines:** 49
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Chief of Staff Agent Architecture
- Expected Agent Communication Flow

*Full documentation: [flow_diagram.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/flow_diagram.md_docs.md)*

## Files in This Chapter



### Subfolders

- [agents/](./agents/index.md)
- [commands/](./commands/index.md)
- [hooks/](./hooks/index.md)
- [output-styles/](./output-styles/index.md)

### Documentation Files

- [settings.local.json](./settings.local.json_docs.md)



### File Details

#### settings.local.json

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/settings.local.json`
- **Size:** 800 bytes
- **Lines:** 38
- **Type:** application/json

This is a configuration file.
**Configuration keys:** $schema, permissions, hooks

*Full documentation: [settings.local.json_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/settings.local.json_docs.md)*

## Files in This Chapter



### Documentation Files

- [financial-analyst.md](./financial-analyst.md_docs.md)
- [recruiter.md](./recruiter.md_docs.md)



### File Details

#### financial-analyst.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/agents/financial-analyst.md`
- **Size:** 3242 bytes
- **Lines:** 82
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Your Responsibilities
- Available Data
- Using the Hiring Impact Tool
- Decision Framework
- Output Guidelines
- Example Analyses

*Full documentation: [financial-analyst.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/agents/financial-analyst.md_docs.md)*

#### recruiter.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/agents/recruiter.md`
- **Size:** 3455 bytes
- **Lines:** 89
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Your Responsibilities
- Available Scripts
- Evaluation Criteria
- Hiring Recommendations Format
- Interview Process
- Key Metrics to Track

*Full documentation: [recruiter.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/agents/recruiter.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [budget-impact.md](./budget-impact.md_docs.md)
- [slash-command-test.md](./slash-command-test.md_docs.md)
- [strategic-brief.md](./strategic-brief.md_docs.md)
- [talent-scan.md](./talent-scan.md_docs.md)



### File Details

#### budget-impact.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/commands/budget-impact.md`
- **Size:** 514 bytes
- **Lines:** 16
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [budget-impact.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/commands/budget-impact.md_docs.md)*

#### slash-command-test.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/commands/slash-command-test.md`
- **Size:** 135 bytes
- **Lines:** 6
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [slash-command-test.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/commands/slash-command-test.md_docs.md)*

#### strategic-brief.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/commands/strategic-brief.md`
- **Size:** 960 bytes
- **Lines:** 36
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Executive Summary
- Financial Analysis (via financial-analyst)
- Talent Perspective (via recruiter)
- Strategic Recommendation
- Alternative Options

*Full documentation: [strategic-brief.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/commands/strategic-brief.md_docs.md)*

#### talent-scan.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/commands/talent-scan.md`
- **Size:** 586 bytes
- **Lines:** 20
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [talent-scan.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/commands/talent-scan.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [report-tracker.py](./report-tracker.py_docs.md)
- [script-usage-logger.py](./script-usage-logger.py_docs.md)



### File Details

#### report-tracker.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/hooks/report-tracker.py`
- **Size:** 2763 bytes
- **Lines:** 95
- **Type:** text/x-python

This is a Python file.
**Functions defined:** track_report
**Dependencies:** datetime, sys, os, json
**Module Description:**
PostToolUse hook: Tracks ALL file writes and edits
Maintains history of all document changes for compliance

*Full documentation: [report-tracker.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/hooks/report-tracker.py_docs.md)*

#### script-usage-logger.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/hooks/script-usage-logger.py`
- **Size:** 2999 bytes
- **Lines:** 98
- **Type:** text/x-python

This is a Python file.
**Functions defined:** log_script_usage
**Dependencies:** datetime, sys, os, json
**Module Description:**
PostToolUse hook: Logs when Python scripts are executed via the Bash tool
Distinguishes between:
- Tools: The Claude SDK tools (Bash, Write, Edit, etc.)
- Scripts: Python scripts executed through the Bash tool

*Full documentation: [script-usage-logger.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/hooks/script-usage-logger.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [executive.md](./executive.md_docs.md)
- [technical.md](./technical.md_docs.md)



### File Details

#### executive.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/output-styles/executive.md`
- **Size:** 1451 bytes
- **Lines:** 50
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Communication Principles
- Format Template
- Example Output

*Full documentation: [executive.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/output-styles/executive.md_docs.md)*

#### technical.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/output-styles/technical.md`
- **Size:** 2770 bytes
- **Lines:** 86
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Communication Principles
- Format Template
- Analysis Overview
- Methodology
- Detailed Findings
- Finding 1: [Title]
- Finding 2: [Continue pattern]
- Scenario Analysis

*Full documentation: [technical.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/.claude/output-styles/technical.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [report_history.json](./report_history.json_docs.md)
- [script_usage_log.json](./script_usage_log.json_docs.md)



### File Details

#### report_history.json

- **Path:** `claude_agent_sdk/chief_of_staff_agent/audit/report_history.json`
- **Size:** 619 bytes
- **Lines:** 20
- **Type:** application/json

This is a configuration file.
**Configuration keys:** reports

*Full documentation: [report_history.json_docs.md](./claude_agent_sdk/chief_of_staff_agent/audit/report_history.json_docs.md)*

#### script_usage_log.json

- **Path:** `claude_agent_sdk/chief_of_staff_agent/audit/script_usage_log.json`
- **Size:** 1210 bytes
- **Lines:** 36
- **Type:** application/json

This is a configuration file.
**Configuration keys:** script_executions

*Full documentation: [script_usage_log.json_docs.md](./claude_agent_sdk/chief_of_staff_agent/audit/script_usage_log.json_docs.md)*

## Files in This Chapter



### Documentation Files

- [burn_rate.csv](./burn_rate.csv_docs.md)
- [hiring_costs.csv](./hiring_costs.csv_docs.md)
- [revenue_forecast.json](./revenue_forecast.json_docs.md)



### File Details

#### burn_rate.csv

- **Path:** `claude_agent_sdk/chief_of_staff_agent/financial_data/burn_rate.csv`
- **Size:** 234 bytes
- **Lines:** 7
- **Type:** text/csv

Generic text file with 7 lines.

*Full documentation: [burn_rate.csv_docs.md](./claude_agent_sdk/chief_of_staff_agent/financial_data/burn_rate.csv_docs.md)*

#### hiring_costs.csv

- **Path:** `claude_agent_sdk/chief_of_staff_agent/financial_data/hiring_costs.csv`
- **Size:** 702 bytes
- **Lines:** 11
- **Type:** text/csv

Generic text file with 11 lines.

*Full documentation: [hiring_costs.csv_docs.md](./claude_agent_sdk/chief_of_staff_agent/financial_data/hiring_costs.csv_docs.md)*

#### revenue_forecast.json

- **Path:** `claude_agent_sdk/chief_of_staff_agent/financial_data/revenue_forecast.json`
- **Size:** 1208 bytes
- **Lines:** 53
- **Type:** application/json

This is a configuration file.
**Configuration keys:** current_arr, growth_rate_monthly, forecast_months, key_assumptions, risks

*Full documentation: [revenue_forecast.json_docs.md](./claude_agent_sdk/chief_of_staff_agent/financial_data/revenue_forecast.json_docs.md)*

## Files in This Chapter



### Documentation Files

- [Q2_2024_Financial_Forecast.md](./Q2_2024_Financial_Forecast.md_docs.md)
- [hiring_decision.md](./hiring_decision.md_docs.md)



### File Details

#### Q2_2024_Financial_Forecast.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/output_reports/Q2_2024_Financial_Forecast.md`
- **Size:** 3095 bytes
- **Lines:** 83
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Q2 2024 Financial Forecast Report
- Executive Summary
- Current Financial Position (as of Q2 2024)
- Cash & Runway
- Revenue Metrics
- Q2 2024 Projections
- Cash Flow Forecast
- Key Financial Ratios

*Full documentation: [Q2_2024_Financial_Forecast.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/output_reports/Q2_2024_Financial_Forecast.md_docs.md)*

#### hiring_decision.md

- **Path:** `claude_agent_sdk/chief_of_staff_agent/output_reports/hiring_decision.md`
- **Size:** 4842 bytes
- **Lines:** 139
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Budget Impact Analysis: Hiring 3 Senior Engineers
- Executive Summary
- 1. Total Cost Analysis
- Base Compensation (Per Engineer)
- Fully Loaded Costs (3 Engineers)
- One-Time Costs
- 2. Burn Rate Impact
- 3. Runway Analysis

*Full documentation: [hiring_decision.md_docs.md](./claude_agent_sdk/chief_of_staff_agent/output_reports/hiring_decision.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [decision_matrix.py](./decision_matrix.py_docs.md)
- [financial_forecast.py](./financial_forecast.py_docs.md)
- [hiring_impact.py](./hiring_impact.py_docs.md)
- [simple_calculation.py](./simple_calculation.py_docs.md)
- [talent_scorer.py](./talent_scorer.py_docs.md)



### File Details

#### decision_matrix.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/scripts/decision_matrix.py`
- **Size:** 7964 bytes
- **Lines:** 241
- **Type:** text/x-python

This is a Python file.
**Functions defined:** create_decision_matrix, generate_analysis, main
**Dependencies:** argparse, json
**Module Description:**
Decision Matrix Tool - Strategic decision framework for complex choices
Custom Python script for the Chief of Staff agent

*Full documentation: [decision_matrix.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/scripts/decision_matrix.py_docs.md)*

#### financial_forecast.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/scripts/financial_forecast.py`
- **Size:** 4544 bytes
- **Lines:** 128
- **Type:** text/x-python

This is a Python file.
**Functions defined:** forecast_financials, calculate_profitability_date, calculate_cash_needed, main
**Dependencies:** argparse, json
**Module Description:**
Financial Forecast Tool - Advanced financial modeling for strategic decisions
Custom Python tool executed via Bash by the Chief of Staff agent

*Full documentation: [financial_forecast.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/scripts/financial_forecast.py_docs.md)*

#### hiring_impact.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/scripts/hiring_impact.py`
- **Size:** 3478 bytes
- **Lines:** 95
- **Type:** text/x-python

This is a Python file.
**Functions defined:** calculate_hiring_impact, main
**Dependencies:** sys, json
**Module Description:**
Hiring Impact Calculator for TechStart Inc
Calculates the financial impact of hiring engineers

*Full documentation: [hiring_impact.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/scripts/hiring_impact.py_docs.md)*

#### simple_calculation.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/scripts/simple_calculation.py`
- **Size:** 1054 bytes
- **Lines:** 42
- **Type:** text/x-python

This is a Python file.
**Functions defined:** calculate_metrics
**Dependencies:** sys, json
**Module Description:**
Simple script to demonstrate Bash tool usage from an agent.
Calculates basic metrics that an AI Chief of Staff might need.

*Full documentation: [simple_calculation.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/scripts/simple_calculation.py_docs.md)*

#### talent_scorer.py

- **Path:** `claude_agent_sdk/chief_of_staff_agent/scripts/talent_scorer.py`
- **Size:** 5981 bytes
- **Lines:** 174
- **Type:** text/x-python

This is a Python file.
**Functions defined:** score_candidate, get_recommendation, identify_risks, rank_candidates, main
**Dependencies:** argparse, json
**Module Description:**
Talent Scorer Tool - Evaluate and rank candidates based on multiple criteria
Custom Python tool for the Recruiter subagent

*Full documentation: [talent_scorer.py_docs.md](./claude_agent_sdk/chief_of_staff_agent/scripts/talent_scorer.py_docs.md)*

## Files in This Chapter



### Subfolders

- [docker/](./docker/index.md)

### Documentation Files

- [agent.py](./agent.py_docs.md)
- [architecture_diagram.md](./architecture_diagram.md_docs.md)



### File Details

#### agent.py

- **Path:** `claude_agent_sdk/observability_agent/agent.py`
- **Size:** 3296 bytes
- **Lines:** 111
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_activity_text, print_activity, send_query
**Dependencies:** asyncio, typing, claude_agent_sdk, os, dotenv, collections.abc
**Module Description:**
Observability Agent - GitHub monitoring with MCP servers
Built on top of the research agent pattern

*Full documentation: [agent.py_docs.md](./claude_agent_sdk/observability_agent/agent.py_docs.md)*

#### architecture_diagram.md

- **Path:** `claude_agent_sdk/observability_agent/architecture_diagram.md`
- **Size:** 821 bytes
- **Lines:** 36
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Observability Agent Architecture
- Communication Flow Diagram

*Full documentation: [architecture_diagram.md_docs.md](./claude_agent_sdk/observability_agent/architecture_diagram.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [Dockerfile](./Dockerfile_docs.md)
- [docker-compose.yml](./docker-compose.yml_docs.md)



### File Details

#### Dockerfile

- **Path:** `claude_agent_sdk/observability_agent/docker/Dockerfile`
- **Size:** 1115 bytes
- **Lines:** 36
- **Type:** text/plain

Generic text file with 36 lines.

*Full documentation: [Dockerfile_docs.md](./claude_agent_sdk/observability_agent/docker/Dockerfile_docs.md)*

#### docker-compose.yml

- **Path:** `claude_agent_sdk/observability_agent/docker/docker-compose.yml`
- **Size:** 492 bytes
- **Lines:** 18
- **Type:** application/yaml

This is a configuration file.

*Full documentation: [docker-compose.yml_docs.md](./claude_agent_sdk/observability_agent/docker/docker-compose.yml_docs.md)*

## Files in This Chapter



### Documentation Files

- [agent.py](./agent.py_docs.md)
- [architecture_diagram.md](./architecture_diagram.md_docs.md)
- [projects_claude.png](./projects_claude.png_docs.md)



### File Details

#### agent.py

- **Path:** `claude_agent_sdk/research_agent/agent.py`
- **Size:** 2725 bytes
- **Lines:** 87
- **Type:** text/x-python

This is a Python file.
**Functions defined:** get_activity_text, print_activity, send_query
**Dependencies:** asyncio, typing, claude_agent_sdk, dotenv, collections.abc
**Module Description:**
Research Agent - Using Claude SDK with built-in session management

*Full documentation: [agent.py_docs.md](./claude_agent_sdk/research_agent/agent.py_docs.md)*

#### architecture_diagram.md

- **Path:** `claude_agent_sdk/research_agent/architecture_diagram.md`
- **Size:** 615 bytes
- **Lines:** 32
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Research Agent Architecture
- Communication Flow Diagram

*Full documentation: [architecture_diagram.md_docs.md](./claude_agent_sdk/research_agent/architecture_diagram.md_docs.md)*

#### projects_claude.png

- **Path:** `claude_agent_sdk/research_agent/projects_claude.png`
- **Size:** 760204 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [projects_claude.png_docs.md](./claude_agent_sdk/research_agent/projects_claude.png_docs.md)*

## Files in This Chapter



### Documentation Files

- [agent_visualizer.py](./agent_visualizer.py_docs.md)



### File Details

#### agent_visualizer.py

- **Path:** `claude_agent_sdk/utils/agent_visualizer.py`
- **Size:** 4672 bytes
- **Lines:** 106
- **Type:** text/x-python

This is a Python file.
**Functions defined:** print_activity, print_final_result, visualize_conversation
**Module Description:**
Print the final agent result and cost information

*Full documentation: [agent_visualizer.py_docs.md](./claude_agent_sdk/utils/agent_visualizer.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [prompting_for_frontend_aesthetics.ipynb](./prompting_for_frontend_aesthetics.ipynb_docs.md)



### File Details

#### prompting_for_frontend_aesthetics.ipynb

- **Path:** `coding/prompting_for_frontend_aesthetics.ipynb`
- **Size:** 63861 bytes
- **Lines:** 1173
- **Type:** text/plain

Generic text file with 1173 lines.

*Full documentation: [prompting_for_frontend_aesthetics.ipynb_docs.md](./coding/prompting_for_frontend_aesthetics.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [extended_thinking.ipynb](./extended_thinking.ipynb_docs.md)
- [extended_thinking_with_tool_use.ipynb](./extended_thinking_with_tool_use.ipynb_docs.md)



### File Details

#### extended_thinking.ipynb

- **Path:** `extended_thinking/extended_thinking.ipynb`
- **Size:** 28269 bytes
- **Lines:** 652
- **Type:** text/plain

Generic text file with 652 lines.

*Full documentation: [extended_thinking.ipynb_docs.md](./extended_thinking/extended_thinking.ipynb_docs.md)*

#### extended_thinking_with_tool_use.ipynb

- **Path:** `extended_thinking/extended_thinking_with_tool_use.ipynb`
- **Size:** 37075 bytes
- **Lines:** 862
- **Type:** text/plain

Generic text file with 862 lines.

*Full documentation: [extended_thinking_with_tool_use.ipynb_docs.md](./extended_thinking/extended_thinking_with_tool_use.ipynb_docs.md)*

## Files in This Chapter



### Subfolders

- [datasets/](./datasets/index.md)

### Documentation Files

- [finetuning_on_bedrock.ipynb](./finetuning_on_bedrock.ipynb_docs.md)



### File Details

#### finetuning_on_bedrock.ipynb

- **Path:** `finetuning/finetuning_on_bedrock.ipynb`
- **Size:** 7408 bytes
- **Lines:** 258
- **Type:** text/plain

Generic text file with 258 lines.

*Full documentation: [finetuning_on_bedrock.ipynb_docs.md](./finetuning/finetuning_on_bedrock.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [json_mode_dataset.jsonl](./json_mode_dataset.jsonl_docs.md)



### File Details

#### json_mode_dataset.jsonl

- **Path:** `finetuning/datasets/json_mode_dataset.jsonl`
- **Size:** 883528 bytes
- **Lines:** 500
- **Type:** text/plain

Generic text file with 500 lines.

*Full documentation: [json_mode_dataset.jsonl_docs.md](./finetuning/datasets/json_mode_dataset.jsonl_docs.md)*

## Files in This Chapter



### Subfolders

- [best_practices/](./best_practices/index.md)
- [frontend_aesthetics/](./frontend_aesthetics/index.md)
- [reading_charts_graphs/](./reading_charts_graphs/index.md)
- [tool_use/](./tool_use/index.md)
- [transcribe/](./transcribe/index.md)
- [using_sub_agents/](./using_sub_agents/index.md)

### Documentation Files

- [sunset-dawn-nature-mountain-preview.jpg](./sunset-dawn-nature-mountain-preview.jpg_docs.md)
- [sunset.jpeg](./sunset.jpeg_docs.md)



### File Details

#### sunset-dawn-nature-mountain-preview.jpg

- **Path:** `images/sunset-dawn-nature-mountain-preview.jpg`
- **Size:** 64934 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [sunset-dawn-nature-mountain-preview.jpg_docs.md](./images/sunset-dawn-nature-mountain-preview.jpg_docs.md)*

#### sunset.jpeg

- **Path:** `images/sunset.jpeg`
- **Size:** 1117740 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [sunset.jpeg_docs.md](./images/sunset.jpeg_docs.md)*

## Files in This Chapter



### Documentation Files

- [100.png](./100.png_docs.md)
- [140.png](./140.png_docs.md)
- [70.png](./70.png_docs.md)
- [chinos.png](./chinos.png_docs.md)
- [circle.png](./circle.png_docs.md)
- [labeled_circle.png](./labeled_circle.png_docs.md)
- [nine_dogs.jpg](./nine_dogs.jpg_docs.md)
- [officer.png](./officer.png_docs.md)
- [officer_example.png](./officer_example.png_docs.md)
- [receipt1.png](./receipt1.png_docs.md)
- [receipt2.png](./receipt2.png_docs.md)
- [table.png](./table.png_docs.md)
- [wrinkle.png](./wrinkle.png_docs.md)



### File Details

#### 100.png

- **Path:** `images/best_practices/100.png`
- **Size:** 1029035 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [100.png_docs.md](./images/best_practices/100.png_docs.md)*

#### 140.png

- **Path:** `images/best_practices/140.png`
- **Size:** 1146749 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [140.png_docs.md](./images/best_practices/140.png_docs.md)*

#### 70.png

- **Path:** `images/best_practices/70.png`
- **Size:** 1235357 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [70.png_docs.md](./images/best_practices/70.png_docs.md)*

#### chinos.png

- **Path:** `images/best_practices/chinos.png`
- **Size:** 1691031 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [chinos.png_docs.md](./images/best_practices/chinos.png_docs.md)*

#### circle.png

- **Path:** `images/best_practices/circle.png`
- **Size:** 28249 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [circle.png_docs.md](./images/best_practices/circle.png_docs.md)*

#### labeled_circle.png

- **Path:** `images/best_practices/labeled_circle.png`
- **Size:** 35959 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [labeled_circle.png_docs.md](./images/best_practices/labeled_circle.png_docs.md)*

#### nine_dogs.jpg

- **Path:** `images/best_practices/nine_dogs.jpg`
- **Size:** 187361 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [nine_dogs.jpg_docs.md](./images/best_practices/nine_dogs.jpg_docs.md)*

#### officer.png

- **Path:** `images/best_practices/officer.png`
- **Size:** 2214206 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [officer.png_docs.md](./images/best_practices/officer.png_docs.md)*

#### officer_example.png

- **Path:** `images/best_practices/officer_example.png`
- **Size:** 1220497 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [officer_example.png_docs.md](./images/best_practices/officer_example.png_docs.md)*

#### receipt1.png

- **Path:** `images/best_practices/receipt1.png`
- **Size:** 172670 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [receipt1.png_docs.md](./images/best_practices/receipt1.png_docs.md)*

#### receipt2.png

- **Path:** `images/best_practices/receipt2.png`
- **Size:** 180971 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [receipt2.png_docs.md](./images/best_practices/receipt2.png_docs.md)*

#### table.png

- **Path:** `images/best_practices/table.png`
- **Size:** 353932 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [table.png_docs.md](./images/best_practices/table.png_docs.md)*

#### wrinkle.png

- **Path:** `images/best_practices/wrinkle.png`
- **Size:** 1682031 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [wrinkle.png_docs.md](./images/best_practices/wrinkle.png_docs.md)*

## Files in This Chapter



### Documentation Files

- [baseline_dashboard.png](./baseline_dashboard.png_docs.md)
- [baseline_portfolio.png](./baseline_portfolio.png_docs.md)
- [baseline_saas.png](./baseline_saas.png_docs.md)
- [distilled_dashboard.png](./distilled_dashboard.png_docs.md)
- [distilled_portfolio.png](./distilled_portfolio.png_docs.md)
- [distilled_saas.png](./distilled_saas.png_docs.md)



### File Details

#### baseline_dashboard.png

- **Path:** `images/frontend_aesthetics/baseline_dashboard.png`
- **Size:** 1130917 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [baseline_dashboard.png_docs.md](./images/frontend_aesthetics/baseline_dashboard.png_docs.md)*

#### baseline_portfolio.png

- **Path:** `images/frontend_aesthetics/baseline_portfolio.png`
- **Size:** 2309925 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [baseline_portfolio.png_docs.md](./images/frontend_aesthetics/baseline_portfolio.png_docs.md)*

#### baseline_saas.png

- **Path:** `images/frontend_aesthetics/baseline_saas.png`
- **Size:** 2010478 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [baseline_saas.png_docs.md](./images/frontend_aesthetics/baseline_saas.png_docs.md)*

#### distilled_dashboard.png

- **Path:** `images/frontend_aesthetics/distilled_dashboard.png`
- **Size:** 1377415 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [distilled_dashboard.png_docs.md](./images/frontend_aesthetics/distilled_dashboard.png_docs.md)*

#### distilled_portfolio.png

- **Path:** `images/frontend_aesthetics/distilled_portfolio.png`
- **Size:** 1366182 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [distilled_portfolio.png_docs.md](./images/frontend_aesthetics/distilled_portfolio.png_docs.md)*

#### distilled_saas.png

- **Path:** `images/frontend_aesthetics/distilled_saas.png`
- **Size:** 935352 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [distilled_saas.png_docs.md](./images/frontend_aesthetics/distilled_saas.png_docs.md)*

## Files in This Chapter



### Subfolders

- [slides/](./slides/index.md)

### Documentation Files

- [cvna_2021_annual_report_image.png](./cvna_2021_annual_report_image.png_docs.md)
- [twilio_slide.png](./twilio_slide.png_docs.md)



### File Details

#### cvna_2021_annual_report_image.png

- **Path:** `images/reading_charts_graphs/cvna_2021_annual_report_image.png`
- **Size:** 202908 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [cvna_2021_annual_report_image.png_docs.md](./images/reading_charts_graphs/cvna_2021_annual_report_image.png_docs.md)*

#### twilio_slide.png

- **Path:** `images/reading_charts_graphs/twilio_slide.png`
- **Size:** 438043 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [twilio_slide.png_docs.md](./images/reading_charts_graphs/twilio_slide.png_docs.md)*

## Files in This Chapter



### Documentation Files

- [page_1.png](./page_1.png_docs.md)
- [page_10.png](./page_10.png_docs.md)
- [page_11.png](./page_11.png_docs.md)
- [page_12.png](./page_12.png_docs.md)
- [page_13.png](./page_13.png_docs.md)
- [page_14.png](./page_14.png_docs.md)
- [page_15.png](./page_15.png_docs.md)
- [page_16.png](./page_16.png_docs.md)
- [page_17.png](./page_17.png_docs.md)
- [page_18.png](./page_18.png_docs.md)
- [page_19.png](./page_19.png_docs.md)
- [page_2.png](./page_2.png_docs.md)
- [page_20.png](./page_20.png_docs.md)
- [page_21.png](./page_21.png_docs.md)
- [page_22.png](./page_22.png_docs.md)
- [page_23.png](./page_23.png_docs.md)
- [page_24.png](./page_24.png_docs.md)
- [page_25.png](./page_25.png_docs.md)
- [page_26.png](./page_26.png_docs.md)
- [page_27.png](./page_27.png_docs.md)
- [page_3.png](./page_3.png_docs.md)
- [page_4.png](./page_4.png_docs.md)
- [page_5.png](./page_5.png_docs.md)
- [page_6.png](./page_6.png_docs.md)
- [page_7.png](./page_7.png_docs.md)
- [page_8.png](./page_8.png_docs.md)
- [page_9.png](./page_9.png_docs.md)



### File Details

#### page_1.png

- **Path:** `images/reading_charts_graphs/slides/page_1.png`
- **Size:** 1319306 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_1.png_docs.md](./images/reading_charts_graphs/slides/page_1.png_docs.md)*

#### page_10.png

- **Path:** `images/reading_charts_graphs/slides/page_10.png`
- **Size:** 1782281 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_10.png_docs.md](./images/reading_charts_graphs/slides/page_10.png_docs.md)*

#### page_11.png

- **Path:** `images/reading_charts_graphs/slides/page_11.png`
- **Size:** 1350565 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_11.png_docs.md](./images/reading_charts_graphs/slides/page_11.png_docs.md)*

#### page_12.png

- **Path:** `images/reading_charts_graphs/slides/page_12.png`
- **Size:** 2623490 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_12.png_docs.md](./images/reading_charts_graphs/slides/page_12.png_docs.md)*

#### page_13.png

- **Path:** `images/reading_charts_graphs/slides/page_13.png`
- **Size:** 3133888 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_13.png_docs.md](./images/reading_charts_graphs/slides/page_13.png_docs.md)*

#### page_14.png

- **Path:** `images/reading_charts_graphs/slides/page_14.png`
- **Size:** 2559867 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_14.png_docs.md](./images/reading_charts_graphs/slides/page_14.png_docs.md)*

#### page_15.png

- **Path:** `images/reading_charts_graphs/slides/page_15.png`
- **Size:** 392848 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_15.png_docs.md](./images/reading_charts_graphs/slides/page_15.png_docs.md)*

#### page_16.png

- **Path:** `images/reading_charts_graphs/slides/page_16.png`
- **Size:** 1244727 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_16.png_docs.md](./images/reading_charts_graphs/slides/page_16.png_docs.md)*

#### page_17.png

- **Path:** `images/reading_charts_graphs/slides/page_17.png`
- **Size:** 1474818 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_17.png_docs.md](./images/reading_charts_graphs/slides/page_17.png_docs.md)*

#### page_18.png

- **Path:** `images/reading_charts_graphs/slides/page_18.png`
- **Size:** 1348842 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_18.png_docs.md](./images/reading_charts_graphs/slides/page_18.png_docs.md)*

#### page_19.png

- **Path:** `images/reading_charts_graphs/slides/page_19.png`
- **Size:** 794467 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_19.png_docs.md](./images/reading_charts_graphs/slides/page_19.png_docs.md)*

#### page_2.png

- **Path:** `images/reading_charts_graphs/slides/page_2.png`
- **Size:** 1005509 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_2.png_docs.md](./images/reading_charts_graphs/slides/page_2.png_docs.md)*

#### page_20.png

- **Path:** `images/reading_charts_graphs/slides/page_20.png`
- **Size:** 12877873 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_20.png_docs.md](./images/reading_charts_graphs/slides/page_20.png_docs.md)*

#### page_21.png

- **Path:** `images/reading_charts_graphs/slides/page_21.png`
- **Size:** 7249956 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_21.png_docs.md](./images/reading_charts_graphs/slides/page_21.png_docs.md)*

#### page_22.png

- **Path:** `images/reading_charts_graphs/slides/page_22.png`
- **Size:** 10903973 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_22.png_docs.md](./images/reading_charts_graphs/slides/page_22.png_docs.md)*

#### page_23.png

- **Path:** `images/reading_charts_graphs/slides/page_23.png`
- **Size:** 11139922 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_23.png_docs.md](./images/reading_charts_graphs/slides/page_23.png_docs.md)*

#### page_24.png

- **Path:** `images/reading_charts_graphs/slides/page_24.png`
- **Size:** 3948529 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_24.png_docs.md](./images/reading_charts_graphs/slides/page_24.png_docs.md)*

#### page_25.png

- **Path:** `images/reading_charts_graphs/slides/page_25.png`
- **Size:** 7121915 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_25.png_docs.md](./images/reading_charts_graphs/slides/page_25.png_docs.md)*

#### page_26.png

- **Path:** `images/reading_charts_graphs/slides/page_26.png`
- **Size:** 11032971 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_26.png_docs.md](./images/reading_charts_graphs/slides/page_26.png_docs.md)*

#### page_27.png

- **Path:** `images/reading_charts_graphs/slides/page_27.png`
- **Size:** 11325484 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page_27.png_docs.md](./images/reading_charts_graphs/slides/page_27.png_docs.md)*

*... and 7 more files in this folder*

## Files in This Chapter



### Documentation Files

- [nutrition_label.png](./nutrition_label.png_docs.md)



### File Details

#### nutrition_label.png

- **Path:** `images/tool_use/nutrition_label.png`
- **Size:** 319319 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [nutrition_label.png_docs.md](./images/tool_use/nutrition_label.png_docs.md)*

## Files in This Chapter



### Documentation Files

- [org_chart.jpeg](./org_chart.jpeg_docs.md)
- [page.jpeg](./page.jpeg_docs.md)
- [school_notes.png](./school_notes.png_docs.md)
- [stack_overflow.png](./stack_overflow.png_docs.md)
- [vehicle_form.jpg](./vehicle_form.jpg_docs.md)
- [whiteboard.png](./whiteboard.png_docs.md)



### File Details

#### org_chart.jpeg

- **Path:** `images/transcribe/org_chart.jpeg`
- **Size:** 106742 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [org_chart.jpeg_docs.md](./images/transcribe/org_chart.jpeg_docs.md)*

#### page.jpeg

- **Path:** `images/transcribe/page.jpeg`
- **Size:** 130796 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [page.jpeg_docs.md](./images/transcribe/page.jpeg_docs.md)*

#### school_notes.png

- **Path:** `images/transcribe/school_notes.png`
- **Size:** 923792 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [school_notes.png_docs.md](./images/transcribe/school_notes.png_docs.md)*

#### stack_overflow.png

- **Path:** `images/transcribe/stack_overflow.png`
- **Size:** 230359 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [stack_overflow.png_docs.md](./images/transcribe/stack_overflow.png_docs.md)*

#### vehicle_form.jpg

- **Path:** `images/transcribe/vehicle_form.jpg`
- **Size:** 1381374 bytes
- **Type:** image/jpeg
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [vehicle_form.jpg_docs.md](./images/transcribe/vehicle_form.jpg_docs.md)*

#### whiteboard.png

- **Path:** `images/transcribe/whiteboard.png`
- **Size:** 295638 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [whiteboard.png_docs.md](./images/transcribe/whiteboard.png_docs.md)*

## Files in This Chapter



### Documentation Files

- [FY23_Q1_Consolidated_Financial_Statements.pdf](./FY23_Q1_Consolidated_Financial_Statements.pdf_docs.md)
- [FY23_Q2_Consolidated_Financial_Statements.pdf](./FY23_Q2_Consolidated_Financial_Statements.pdf_docs.md)
- [FY23_Q3_Consolidated_Financial_Statements.pdf](./FY23_Q3_Consolidated_Financial_Statements.pdf_docs.md)
- [FY23_Q4_Consolidated_Financial_Statements.pdf](./FY23_Q4_Consolidated_Financial_Statements.pdf_docs.md)



### File Details

#### FY23_Q1_Consolidated_Financial_Statements.pdf

- **Path:** `images/using_sub_agents/FY23_Q1_Consolidated_Financial_Statements.pdf`
- **Size:** 3134256 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [FY23_Q1_Consolidated_Financial_Statements.pdf_docs.md](./images/using_sub_agents/FY23_Q1_Consolidated_Financial_Statements.pdf_docs.md)*

#### FY23_Q2_Consolidated_Financial_Statements.pdf

- **Path:** `images/using_sub_agents/FY23_Q2_Consolidated_Financial_Statements.pdf`
- **Size:** 2701367 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [FY23_Q2_Consolidated_Financial_Statements.pdf_docs.md](./images/using_sub_agents/FY23_Q2_Consolidated_Financial_Statements.pdf_docs.md)*

#### FY23_Q3_Consolidated_Financial_Statements.pdf

- **Path:** `images/using_sub_agents/FY23_Q3_Consolidated_Financial_Statements.pdf`
- **Size:** 3138128 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [FY23_Q3_Consolidated_Financial_Statements.pdf_docs.md](./images/using_sub_agents/FY23_Q3_Consolidated_Financial_Statements.pdf_docs.md)*

#### FY23_Q4_Consolidated_Financial_Statements.pdf

- **Path:** `images/using_sub_agents/FY23_Q4_Consolidated_Financial_Statements.pdf`
- **Size:** 4007247 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [FY23_Q4_Consolidated_Financial_Statements.pdf_docs.md](./images/using_sub_agents/FY23_Q4_Consolidated_Financial_Statements.pdf_docs.md)*

## Files in This Chapter



### Subfolders

- [data/](./data/index.md)

### Documentation Files

- [batch_processing.ipynb](./batch_processing.ipynb_docs.md)
- [building_evals.ipynb](./building_evals.ipynb_docs.md)
- [building_moderation_filter.ipynb](./building_moderation_filter.ipynb_docs.md)
- [generate_test_cases.ipynb](./generate_test_cases.ipynb_docs.md)
- [how_to_enable_json_mode.ipynb](./how_to_enable_json_mode.ipynb_docs.md)
- [how_to_make_sql_queries.ipynb](./how_to_make_sql_queries.ipynb_docs.md)
- [metaprompt.ipynb](./metaprompt.ipynb_docs.md)
- [pdf_upload_summarization.ipynb](./pdf_upload_summarization.ipynb_docs.md)
- [prompt_caching.ipynb](./prompt_caching.ipynb_docs.md)
- [read_web_pages_with_haiku.ipynb](./read_web_pages_with_haiku.ipynb_docs.md)
- [sampling_past_max_tokens.ipynb](./sampling_past_max_tokens.ipynb_docs.md)
- [speculative_prompt_caching.ipynb](./speculative_prompt_caching.ipynb_docs.md)
- [using_citations.ipynb](./using_citations.ipynb_docs.md)



### File Details

#### batch_processing.ipynb

- **Path:** `misc/batch_processing.ipynb`
- **Size:** 21406 bytes
- **Lines:** 461
- **Type:** text/plain

Generic text file with 461 lines.

*Full documentation: [batch_processing.ipynb_docs.md](./misc/batch_processing.ipynb_docs.md)*

#### building_evals.ipynb

- **Path:** `misc/building_evals.ipynb`
- **Size:** 20665 bytes
- **Lines:** 405
- **Type:** text/plain

Generic text file with 405 lines.

*Full documentation: [building_evals.ipynb_docs.md](./misc/building_evals.ipynb_docs.md)*

#### building_moderation_filter.ipynb

- **Path:** `misc/building_moderation_filter.ipynb`
- **Size:** 14083 bytes
- **Lines:** 366
- **Type:** text/plain

Generic text file with 366 lines.

*Full documentation: [building_moderation_filter.ipynb_docs.md](./misc/building_moderation_filter.ipynb_docs.md)*

#### generate_test_cases.ipynb

- **Path:** `misc/generate_test_cases.ipynb`
- **Size:** 29975 bytes
- **Lines:** 791
- **Type:** text/plain

Generic text file with 791 lines.

*Full documentation: [generate_test_cases.ipynb_docs.md](./misc/generate_test_cases.ipynb_docs.md)*

#### how_to_enable_json_mode.ipynb

- **Path:** `misc/how_to_enable_json_mode.ipynb`
- **Size:** 15442 bytes
- **Lines:** 540
- **Type:** text/plain

Generic text file with 540 lines.

*Full documentation: [how_to_enable_json_mode.ipynb_docs.md](./misc/how_to_enable_json_mode.ipynb_docs.md)*

#### how_to_make_sql_queries.ipynb

- **Path:** `misc/how_to_make_sql_queries.ipynb`
- **Size:** 6323 bytes
- **Lines:** 254
- **Type:** text/plain

Generic text file with 254 lines.

*Full documentation: [how_to_make_sql_queries.ipynb_docs.md](./misc/how_to_make_sql_queries.ipynb_docs.md)*

#### metaprompt.ipynb

- **Path:** `misc/metaprompt.ipynb`
- **Size:** 45506 bytes
- **Lines:** 966
- **Type:** text/plain

Generic text file with 966 lines.

*Full documentation: [metaprompt.ipynb_docs.md](./misc/metaprompt.ipynb_docs.md)*

#### pdf_upload_summarization.ipynb

- **Path:** `misc/pdf_upload_summarization.ipynb`
- **Size:** 8478 bytes
- **Lines:** 260
- **Type:** text/plain

Generic text file with 260 lines.

*Full documentation: [pdf_upload_summarization.ipynb_docs.md](./misc/pdf_upload_summarization.ipynb_docs.md)*

#### prompt_caching.ipynb

- **Path:** `misc/prompt_caching.ipynb`
- **Size:** 21878 bytes
- **Lines:** 522
- **Type:** text/plain

Generic text file with 522 lines.

*Full documentation: [prompt_caching.ipynb_docs.md](./misc/prompt_caching.ipynb_docs.md)*

#### read_web_pages_with_haiku.ipynb

- **Path:** `misc/read_web_pages_with_haiku.ipynb`
- **Size:** 4509 bytes
- **Lines:** 146
- **Type:** text/plain

Generic text file with 146 lines.

*Full documentation: [read_web_pages_with_haiku.ipynb_docs.md](./misc/read_web_pages_with_haiku.ipynb_docs.md)*

#### sampling_past_max_tokens.ipynb

- **Path:** `misc/sampling_past_max_tokens.ipynb`
- **Size:** 40999 bytes
- **Lines:** 350
- **Type:** text/plain

Generic text file with 350 lines.

*Full documentation: [sampling_past_max_tokens.ipynb_docs.md](./misc/sampling_past_max_tokens.ipynb_docs.md)*

#### speculative_prompt_caching.ipynb

- **Path:** `misc/speculative_prompt_caching.ipynb`
- **Size:** 16730 bytes
- **Lines:** 486
- **Type:** text/plain

Generic text file with 486 lines.

*Full documentation: [speculative_prompt_caching.ipynb_docs.md](./misc/speculative_prompt_caching.ipynb_docs.md)*

#### using_citations.ipynb

- **Path:** `misc/using_citations.ipynb`
- **Size:** 46085 bytes
- **Lines:** 886
- **Type:** text/plain

Generic text file with 886 lines.

*Full documentation: [using_citations.ipynb_docs.md](./misc/using_citations.ipynb_docs.md)*

## Files in This Chapter



### Subfolders

- [help_center_articles/](./help_center_articles/index.md)

### Documentation Files

- [Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf](./Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf_docs.md)
- [Amazon-com-Inc-2023-Shareholder-Letter.pdf](./Amazon-com-Inc-2023-Shareholder-Letter.pdf_docs.md)
- [Constitutional AI.pdf](./Constitutional AI.pdf_docs.md)



### File Details

#### Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf

- **Path:** `misc/data/Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf`
- **Size:** 107959 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf_docs.md](./misc/data/Amazon-com-Inc-2023-Shareholder-Letter-highlighted.pdf_docs.md)*

#### Amazon-com-Inc-2023-Shareholder-Letter.pdf

- **Path:** `misc/data/Amazon-com-Inc-2023-Shareholder-Letter.pdf`
- **Size:** 101160 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [Amazon-com-Inc-2023-Shareholder-Letter.pdf_docs.md](./misc/data/Amazon-com-Inc-2023-Shareholder-Letter.pdf_docs.md)*

#### Constitutional AI.pdf

- **Path:** `misc/data/Constitutional AI.pdf`
- **Size:** 2088111 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [Constitutional AI.pdf_docs.md](./misc/data/Constitutional AI.pdf_docs.md)*

## Files in This Chapter



### Documentation Files

- [0.txt](./0.txt_docs.md)
- [1.txt](./1.txt_docs.md)
- [2.txt](./2.txt_docs.md)
- [3.txt](./3.txt_docs.md)
- [4.txt](./4.txt_docs.md)
- [5.txt](./5.txt_docs.md)
- [6.txt](./6.txt_docs.md)
- [7.txt](./7.txt_docs.md)
- [8.txt](./8.txt_docs.md)
- [9.txt](./9.txt_docs.md)



### File Details

#### 0.txt

- **Path:** `misc/data/help_center_articles/0.txt`
- **Size:** 545 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [0.txt_docs.md](./misc/data/help_center_articles/0.txt_docs.md)*

#### 1.txt

- **Path:** `misc/data/help_center_articles/1.txt`
- **Size:** 530 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [1.txt_docs.md](./misc/data/help_center_articles/1.txt_docs.md)*

#### 2.txt

- **Path:** `misc/data/help_center_articles/2.txt`
- **Size:** 527 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [2.txt_docs.md](./misc/data/help_center_articles/2.txt_docs.md)*

#### 3.txt

- **Path:** `misc/data/help_center_articles/3.txt`
- **Size:** 559 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [3.txt_docs.md](./misc/data/help_center_articles/3.txt_docs.md)*

#### 4.txt

- **Path:** `misc/data/help_center_articles/4.txt`
- **Size:** 535 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [4.txt_docs.md](./misc/data/help_center_articles/4.txt_docs.md)*

#### 5.txt

- **Path:** `misc/data/help_center_articles/5.txt`
- **Size:** 497 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [5.txt_docs.md](./misc/data/help_center_articles/5.txt_docs.md)*

#### 6.txt

- **Path:** `misc/data/help_center_articles/6.txt`
- **Size:** 570 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [6.txt_docs.md](./misc/data/help_center_articles/6.txt_docs.md)*

#### 7.txt

- **Path:** `misc/data/help_center_articles/7.txt`
- **Size:** 597 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [7.txt_docs.md](./misc/data/help_center_articles/7.txt_docs.md)*

#### 8.txt

- **Path:** `misc/data/help_center_articles/8.txt`
- **Size:** 598 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [8.txt_docs.md](./misc/data/help_center_articles/8.txt_docs.md)*

#### 9.txt

- **Path:** `misc/data/help_center_articles/9.txt`
- **Size:** 611 bytes
- **Lines:** 2
- **Type:** text/plain

Generic text file with 2 lines.

*Full documentation: [9.txt_docs.md](./misc/data/help_center_articles/9.txt_docs.md)*

## Files in This Chapter



### Subfolders

- [documents/](./documents/index.md)

### Documentation Files

- [best_practices_for_vision.ipynb](./best_practices_for_vision.ipynb_docs.md)
- [getting_started_with_vision.ipynb](./getting_started_with_vision.ipynb_docs.md)
- [how_to_transcribe_text.ipynb](./how_to_transcribe_text.ipynb_docs.md)
- [reading_charts_graphs_powerpoints.ipynb](./reading_charts_graphs_powerpoints.ipynb_docs.md)
- [using_sub_agents.ipynb](./using_sub_agents.ipynb_docs.md)



### File Details

#### best_practices_for_vision.ipynb

- **Path:** `multimodal/best_practices_for_vision.ipynb`
- **Size:** 4458249 bytes
- **Lines:** 735
- **Type:** text/plain

Generic text file with 735 lines.

*Full documentation: [best_practices_for_vision.ipynb_docs.md](./multimodal/best_practices_for_vision.ipynb_docs.md)*

#### getting_started_with_vision.ipynb

- **Path:** `multimodal/getting_started_with_vision.ipynb`
- **Size:** 1495803 bytes
- **Lines:** 193
- **Type:** text/plain

Generic text file with 193 lines.

*Full documentation: [getting_started_with_vision.ipynb_docs.md](./multimodal/getting_started_with_vision.ipynb_docs.md)*

#### how_to_transcribe_text.ipynb

- **Path:** `multimodal/how_to_transcribe_text.ipynb`
- **Size:** 3712560 bytes
- **Lines:** 515
- **Type:** text/plain

Generic text file with 515 lines.

*Full documentation: [how_to_transcribe_text.ipynb_docs.md](./multimodal/how_to_transcribe_text.ipynb_docs.md)*

#### reading_charts_graphs_powerpoints.ipynb

- **Path:** `multimodal/reading_charts_graphs_powerpoints.ipynb`
- **Size:** 18428 bytes
- **Lines:** 507
- **Type:** text/plain

Generic text file with 507 lines.

*Full documentation: [reading_charts_graphs_powerpoints.ipynb_docs.md](./multimodal/reading_charts_graphs_powerpoints.ipynb_docs.md)*

#### using_sub_agents.ipynb

- **Path:** `multimodal/using_sub_agents.ipynb`
- **Size:** 73888 bytes
- **Lines:** 498
- **Type:** text/plain

Generic text file with 498 lines.

*Full documentation: [using_sub_agents.ipynb_docs.md](./multimodal/using_sub_agents.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [constitutional-ai-paper.pdf](./constitutional-ai-paper.pdf_docs.md)
- [cvna_2021_annual_report.pdf](./cvna_2021_annual_report.pdf_docs.md)
- [twilio_q4_2023.pdf](./twilio_q4_2023.pdf_docs.md)



### File Details

#### constitutional-ai-paper.pdf

- **Path:** `multimodal/documents/constitutional-ai-paper.pdf`
- **Size:** 2088111 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [constitutional-ai-paper.pdf_docs.md](./multimodal/documents/constitutional-ai-paper.pdf_docs.md)*

#### cvna_2021_annual_report.pdf

- **Path:** `multimodal/documents/cvna_2021_annual_report.pdf`
- **Size:** 103928 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [cvna_2021_annual_report.pdf_docs.md](./multimodal/documents/cvna_2021_annual_report.pdf_docs.md)*

#### twilio_q4_2023.pdf

- **Path:** `multimodal/documents/twilio_q4_2023.pdf`
- **Size:** 2442472 bytes
- **Type:** application/pdf
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [twilio_q4_2023.pdf_docs.md](./multimodal/documents/twilio_q4_2023.pdf_docs.md)*

## Files in This Chapter



### Documentation Files

- [usage_cost_api.ipynb](./usage_cost_api.ipynb_docs.md)



### File Details

#### usage_cost_api.ipynb

- **Path:** `observability/usage_cost_api.ipynb`
- **Size:** 33517 bytes
- **Lines:** 890
- **Type:** text/plain

Generic text file with 890 lines.

*Full documentation: [usage_cost_api.ipynb_docs.md](./observability/usage_cost_api.ipynb_docs.md)*



# Chapter 1: patterns

**Location:** `patterns`

## Folder Purpose

This folder (patterns) is part of the repository structure.

## Structure

- **Subfolders:** 1
- **Files:** 0

## Key Concepts



## Files in This Chapter



### Subfolders

- [agents/](./agents/index.md)



## Files in This Chapter



### Subfolders

- [prompts/](./prompts/index.md)

### Documentation Files

- [README.md](./README.md_docs.md)
- [basic_workflows.ipynb](./basic_workflows.ipynb_docs.md)
- [evaluator_optimizer.ipynb](./evaluator_optimizer.ipynb_docs.md)
- [orchestrator_workers.ipynb](./orchestrator_workers.ipynb_docs.md)
- [util.py](./util.py_docs.md)



### File Details

#### README.md

- **Path:** `patterns/agents/README.md`
- **Size:** 688 bytes
- **Lines:** 20
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Building Effective Agents Cookbook
- Getting Started

*Full documentation: [README.md_docs.md](./patterns/agents/README.md_docs.md)*

#### basic_workflows.ipynb

- **Path:** `patterns/agents/basic_workflows.ipynb`
- **Size:** 33045 bytes
- **Lines:** 797
- **Type:** text/plain

Generic text file with 797 lines.

*Full documentation: [basic_workflows.ipynb_docs.md](./patterns/agents/basic_workflows.ipynb_docs.md)*

#### evaluator_optimizer.ipynb

- **Path:** `patterns/agents/evaluator_optimizer.ipynb`
- **Size:** 10817 bytes
- **Lines:** 306
- **Type:** text/plain

Generic text file with 306 lines.

*Full documentation: [evaluator_optimizer.ipynb_docs.md](./patterns/agents/evaluator_optimizer.ipynb_docs.md)*

#### orchestrator_workers.ipynb

- **Path:** `patterns/agents/orchestrator_workers.ipynb`
- **Size:** 30141 bytes
- **Lines:** 586
- **Type:** text/plain

Generic text file with 586 lines.

*Full documentation: [orchestrator_workers.ipynb_docs.md](./patterns/agents/orchestrator_workers.ipynb_docs.md)*

#### util.py

- **Path:** `patterns/agents/util.py`
- **Size:** 1441 bytes
- **Lines:** 44
- **Type:** text/x-python

This is a Python file.
**Functions defined:** llm_call, extract_xml
**Dependencies:** os, anthropic, re
**Module Description:**
Calls the model with the given prompt and returns the response.
    Args:
        prompt (str): The user prompt to send to the model.
        system_prompt (str, optional): The system prompt to send to the model. Defaults to "".
        model (str, optional): The model to use for the call. Defaults to "claude-sonnet-4-5".
    Returns:

*Full documentation: [util.py_docs.md](./patterns/agents/util.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [citations_agent.md](./citations_agent.md_docs.md)
- [research_lead_agent.md](./research_lead_agent.md_docs.md)
- [research_subagent.md](./research_subagent.md_docs.md)



### File Details

#### citations_agent.md

- **Path:** `patterns/agents/prompts/citations_agent.md`
- **Size:** 2870 bytes
- **Lines:** 23
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [citations_agent.md_docs.md](./patterns/agents/prompts/citations_agent.md_docs.md)*

#### research_lead_agent.md

- **Path:** `patterns/agents/prompts/research_lead_agent.md`
- **Size:** 23102 bytes
- **Lines:** 155
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [research_lead_agent.md_docs.md](./patterns/agents/prompts/research_lead_agent.md_docs.md)*

#### research_subagent.md

- **Path:** `patterns/agents/prompts/research_subagent.md`
- **Size:** 9109 bytes
- **Lines:** 48
- **Type:** text/markdown

This is a Markdown documentation file.

*Full documentation: [research_subagent.md_docs.md](./patterns/agents/prompts/research_subagent.md_docs.md)*

## Files in This Chapter



### Subfolders

- [detect-secrets/](./detect-secrets/index.md)

### Documentation Files

- [validate_all_notebooks.py](./validate_all_notebooks.py_docs.md)
- [validate_notebooks.py](./validate_notebooks.py_docs.md)



### File Details

#### validate_all_notebooks.py

- **Path:** `scripts/validate_all_notebooks.py`
- **Size:** 31957 bytes
- **Lines:** 803
- **Type:** text/x-python

This is a Python file.
**Classes defined:** NotebookValidator
**Functions defined:** __init__, load_state, save_state, validate_notebook, execute_notebook, generate_dashboard, export_github_issue, run_validation, run_progressive_validation, auto_fix_issues, fix_deprecated_models, interactive_menu, main
**Dependencies:** datetime, pathlib, subprocess, argparse, os, json
**Module Description:**
Comprehensive notebook validation tool with dashboard and reporting.
Features:
- Progressive validation with checkpoints
- Issue categorization and auto-fixing
- Dashboard generation with trends

*Full documentation: [validate_all_notebooks.py_docs.md](./scripts/validate_all_notebooks.py_docs.md)*

#### validate_notebooks.py

- **Path:** `scripts/validate_notebooks.py`
- **Size:** 1609 bytes
- **Lines:** 60
- **Type:** text/x-python

This is a Python file.
**Functions defined:** validate_notebook, main
**Dependencies:** sys, pathlib, json
**Module Description:**
Validate notebook structure and content.

*Full documentation: [validate_notebooks.py_docs.md](./scripts/validate_notebooks.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [plugins.py](./plugins.py_docs.md)



### File Details

#### .secrets.baseline

- **Path:** `scripts/detect-secrets/.secrets.baseline`
- **Size:** 2396 bytes
- **Lines:** 123
- **Type:** text/plain

Generic text file with 123 lines.

*Full documentation: [.secrets.baseline_docs.md](./scripts/detect-secrets/.secrets.baseline_docs.md)*

#### plugins.py

- **Path:** `scripts/detect-secrets/plugins.py`
- **Size:** 778 bytes
- **Lines:** 22
- **Type:** text/x-python

This is a Python file.
**Classes defined:** AnthropicSecretsDetector
**Dependencies:** detect_secrets.plugins.base, detect_secrets.core.log, re
**Module Description:**
Scans for common API keys and credentials in notebooks.

*Full documentation: [plugins.py_docs.md](./scripts/detect-secrets/plugins.py_docs.md)*

## Files in This Chapter



### Subfolders

- [.claude/](./.claude/index.md)
- [assets/](./assets/index.md)
- [custom_skills/](./custom_skills/index.md)
- [notebooks/](./notebooks/index.md)
- [sample_data/](./sample_data/index.md)

### Documentation Files

- [CLAUDE.md](./CLAUDE.md_docs.md)
- [README.md](./README.md_docs.md)
- [file_utils.py](./file_utils.py_docs.md)
- [requirements.txt](./requirements.txt_docs.md)
- [skill_utils.py](./skill_utils.py_docs.md)



### File Details

#### .env.example

- **Path:** `skills/.env.example`
- **Size:** 563 bytes
- **Lines:** 14
- **Type:** text/plain

Generic text file with 14 lines.

*Full documentation: [.env.example_docs.md](./skills/.env.example_docs.md)*

#### .gitignore

- **Path:** `skills/.gitignore`
- **Size:** 338 bytes
- **Lines:** 38
- **Type:** text/plain

Generic text file with 38 lines.

*Full documentation: [.gitignore_docs.md](./skills/.gitignore_docs.md)*

#### CLAUDE.md

- **Path:** `skills/CLAUDE.md`
- **Size:** 8202 bytes
- **Lines:** 236
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Skills Cookbook - Claude Code Guide
- Project Overview
- Quick Start Commands
- Environment Setup
- Create and activate virtual environment
- Install dependencies (MUST use local whl for Skills support)
- Configure API key
- Edit .env and add your ANTHROPIC_API_KEY

*Full documentation: [CLAUDE.md_docs.md](./skills/CLAUDE.md_docs.md)*

#### README.md

- **Path:** `skills/README.md`
- **Size:** 11707 bytes
- **Lines:** 354
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Claude Skills Cookbook 🚀
- What are Skills?
- Key Features
- Cookbook Structure
- 📚 [Notebook 1: Introduction to Skills](notebooks/01_skills_introduction.ipynb)
- 💼 [Notebook 2: Financial Applications](notebooks/02_skills_financial_applications.ipynb)
- 🔧 [Notebook 3: Custom Skills Development](notebooks/03_skills_custom_development.ipynb)
- Quick Start

*Full documentation: [README.md_docs.md](./skills/README.md_docs.md)*

#### file_utils.py

- **Path:** `skills/file_utils.py`
- **Size:** 9791 bytes
- **Lines:** 287
- **Type:** text/x-python

This is a Python file.
**Functions defined:** extract_file_ids, download_file, download_all_files, get_file_info, print_download_summary
**Dependencies:** pathlib, anthropic, os, json, typing
**Module Description:**
Utility functions for working with Claude Skills and Files API.
This module provides helper functions for:
- Extracting file IDs from Claude API responses
- Downloading files via the Files API
- Saving files to disk

*Full documentation: [file_utils.py_docs.md](./skills/file_utils.py_docs.md)*

#### requirements.txt

- **Path:** `skills/requirements.txt`
- **Size:** 1260 bytes
- **Lines:** 26
- **Type:** text/plain

Generic text file with 26 lines.

*Full documentation: [requirements.txt_docs.md](./skills/requirements.txt_docs.md)*

#### skill_utils.py

- **Path:** `skills/skill_utils.py`
- **Size:** 12433 bytes
- **Lines:** 397
- **Type:** text/x-python

This is a Python file.
**Functions defined:** create_skill, list_custom_skills, get_skill_version, create_skill_version, delete_skill, test_skill, list_skill_versions, validate_skill_directory, print_skill_summary
**Dependencies:** anthropic.lib, anthropic, pathlib, typing
**Module Description:**
Utility functions for managing custom skills with Claude's Skills API.
This module provides helper functions for:
- Creating and uploading custom skills
- Listing and retrieving skill information
- Managing skill versions
- Testing skills with Claude

*Full documentation: [skill_utils.py_docs.md](./skills/skill_utils.py_docs.md)*

## Files in This Chapter



### Subfolders

- [hooks/](./hooks/index.md)

### Documentation Files

- [settings.json](./settings.json_docs.md)



### File Details

#### settings.json

- **Path:** `skills/.claude/settings.json`
- **Size:** 878 bytes
- **Lines:** 30
- **Type:** application/json

This is a configuration file.
**Configuration keys:** hooks, contextFiles, projectInfo

*Full documentation: [settings.json_docs.md](./skills/.claude/settings.json_docs.md)*

## Files in This Chapter



### Documentation Files

- [pre-bash.sh](./pre-bash.sh_docs.md)
- [pre-write.sh](./pre-write.sh_docs.md)
- [session-start.sh](./session-start.sh_docs.md)



### File Details

#### pre-bash.sh

- **Path:** `skills/.claude/hooks/pre-bash.sh`
- **Size:** 1231 bytes
- **Lines:** 38
- **Type:** text/x-sh

Generic text file with 38 lines.

*Full documentation: [pre-bash.sh_docs.md](./skills/.claude/hooks/pre-bash.sh_docs.md)*

#### pre-write.sh

- **Path:** `skills/.claude/hooks/pre-write.sh`
- **Size:** 1027 bytes
- **Lines:** 39
- **Type:** text/x-sh

Generic text file with 39 lines.

*Full documentation: [pre-write.sh_docs.md](./skills/.claude/hooks/pre-write.sh_docs.md)*

#### session-start.sh

- **Path:** `skills/.claude/hooks/session-start.sh`
- **Size:** 2391 bytes
- **Lines:** 73
- **Type:** text/x-sh

Generic text file with 73 lines.

*Full documentation: [session-start.sh_docs.md](./skills/.claude/hooks/session-start.sh_docs.md)*

## Files in This Chapter



### Documentation Files

- [not-just-markdown.png](./not-just-markdown.png_docs.md)
- [prog-disc-1.png](./prog-disc-1.png_docs.md)
- [prog-disc-2.png](./prog-disc-2.png_docs.md)
- [skills-bundled-files.png](./skills-bundled-files.png_docs.md)
- [skills-conceptual-diagram.png](./skills-conceptual-diagram.png_docs.md)



### File Details

#### not-just-markdown.png

- **Path:** `skills/assets/not-just-markdown.png`
- **Size:** 212266 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [not-just-markdown.png_docs.md](./skills/assets/not-just-markdown.png_docs.md)*

#### prog-disc-1.png

- **Path:** `skills/assets/prog-disc-1.png`
- **Size:** 296725 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [prog-disc-1.png_docs.md](./skills/assets/prog-disc-1.png_docs.md)*

#### prog-disc-2.png

- **Path:** `skills/assets/prog-disc-2.png`
- **Size:** 369827 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [prog-disc-2.png_docs.md](./skills/assets/prog-disc-2.png_docs.md)*

#### skills-bundled-files.png

- **Path:** `skills/assets/skills-bundled-files.png`
- **Size:** 350270 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [skills-bundled-files.png_docs.md](./skills/assets/skills-bundled-files.png_docs.md)*

#### skills-conceptual-diagram.png

- **Path:** `skills/assets/skills-conceptual-diagram.png`
- **Size:** 303780 bytes
- **Type:** image/png
## Description
This is a binary file and cannot be directly documented. 

*Full documentation: [skills-conceptual-diagram.png_docs.md](./skills/assets/skills-conceptual-diagram.png_docs.md)*



# Chapter 2: custom_skills

**Location:** `skills/custom_skills`

## Folder Purpose

This folder (custom_skills) is part of the repository structure.

## Structure

- **Subfolders:** 3
- **Files:** 0

## Key Concepts



## Files in This Chapter



### Subfolders

- [analyzing-financial-statements/](./analyzing-financial-statements/index.md)
- [applying-brand-guidelines/](./applying-brand-guidelines/index.md)
- [creating-financial-models/](./creating-financial-models/index.md)



## Files in This Chapter



### Documentation Files

- [SKILL.md](./SKILL.md_docs.md)
- [calculate_ratios.py](./calculate_ratios.py_docs.md)
- [interpret_ratios.py](./interpret_ratios.py_docs.md)



### File Details

#### SKILL.md

- **Path:** `skills/custom_skills/analyzing-financial-statements/SKILL.md`
- **Size:** 2479 bytes
- **Lines:** 69
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Financial Ratio Calculator Skill
- Capabilities
- How to Use
- Input Format
- Output Format
- Example Usage
- Scripts
- Best Practices

*Full documentation: [SKILL.md_docs.md](./skills/custom_skills/analyzing-financial-statements/SKILL.md_docs.md)*

#### calculate_ratios.py

- **Path:** `skills/custom_skills/analyzing-financial-statements/calculate_ratios.py`
- **Size:** 12878 bytes
- **Lines:** 346
- **Type:** text/x-python

This is a Python file.
**Classes defined:** FinancialRatioCalculator
**Functions defined:** __init__, safe_divide, calculate_profitability_ratios, calculate_liquidity_ratios, calculate_leverage_ratios, calculate_efficiency_ratios, calculate_valuation_ratios, calculate_all_ratios, interpret_ratio, format_ratio, calculate_ratios_from_data, generate_summary
**Dependencies:** json, typing
**Module Description:**
Financial ratio calculation module.
Provides functions to calculate key financial metrics and ratios.

*Full documentation: [calculate_ratios.py_docs.md](./skills/custom_skills/analyzing-financial-statements/calculate_ratios.py_docs.md)*

#### interpret_ratios.py

- **Path:** `skills/custom_skills/analyzing-financial-statements/interpret_ratios.py`
- **Size:** 16477 bytes
- **Lines:** 377
- **Type:** text/x-python

This is a Python file.
**Classes defined:** RatioInterpreter
**Functions defined:** __init__, _get_general_benchmarks, interpret_ratio, _get_recommendation, analyze_trend, generate_report, perform_comprehensive_analysis, _assess_overall_health, _generate_key_recommendations
**Dependencies:** typing
**Module Description:**
Financial ratio interpretation module.
Provides industry benchmarks and contextual analysis.

*Full documentation: [interpret_ratios.py_docs.md](./skills/custom_skills/analyzing-financial-statements/interpret_ratios.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [REFERENCE.md](./REFERENCE.md_docs.md)
- [SKILL.md](./SKILL.md_docs.md)
- [apply_brand.py](./apply_brand.py_docs.md)
- [validate_brand.py](./validate_brand.py_docs.md)



### File Details

#### REFERENCE.md

- **Path:** `skills/custom_skills/applying-brand-guidelines/REFERENCE.md`
- **Size:** 3569 bytes
- **Lines:** 137
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Brand Guidelines Reference
- Quick Reference Card
- Must-Have Elements
- Never Use
- Color Codes Reference
- For Digital (RGB/Hex)
- For Print (CMYK)
- Document Templates

*Full documentation: [REFERENCE.md_docs.md](./skills/custom_skills/applying-brand-guidelines/REFERENCE.md_docs.md)*

#### SKILL.md

- **Path:** `skills/custom_skills/applying-brand-guidelines/SKILL.md`
- **Size:** 4855 bytes
- **Lines:** 171
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Corporate Brand Guidelines Skill
- Brand Identity
- Company: Acme Corporation
- Visual Standards
- Color Palette
- Typography
- Logo Usage
- Document Standards

*Full documentation: [SKILL.md_docs.md](./skills/custom_skills/applying-brand-guidelines/SKILL.md_docs.md)*

#### apply_brand.py

- **Path:** `skills/custom_skills/applying-brand-guidelines/apply_brand.py`
- **Size:** 15298 bytes
- **Lines:** 432
- **Type:** text/x-python

This is a Python file.
**Classes defined:** BrandFormatter
**Functions defined:** __init__, format_excel, format_powerpoint, format_pdf, validate_colors, _find_closest_brand_color, apply_watermark, get_chart_palette, format_number, apply_brand_to_document
**Dependencies:** typing
**Module Description:**
Brand application module for corporate document styling.
Applies consistent branding to Excel, PowerPoint, and PDF documents.

*Full documentation: [apply_brand.py_docs.md](./skills/custom_skills/applying-brand-guidelines/apply_brand.py_docs.md)*

#### validate_brand.py

- **Path:** `skills/custom_skills/applying-brand-guidelines/validate_brand.py`
- **Size:** 10585 bytes
- **Lines:** 324
- **Type:** text/x-python

This is a Python file.
**Classes defined:** class, class, BrandValidator
**Functions defined:** __init__, validate_colors, validate_fonts, validate_tone, validate_brand_name, calculate_score, generate_suggestions, validate, load_guidelines_from_json, get_acme_corporation_guidelines, main
**Dependencies:** typing, json, re, dataclasses
**Module Description:**
Brand Validation Script
Validates content against brand guidelines including colors, fonts, tone, and messaging.

*Full documentation: [validate_brand.py_docs.md](./skills/custom_skills/applying-brand-guidelines/validate_brand.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [SKILL.md](./SKILL.md_docs.md)
- [dcf_model.py](./dcf_model.py_docs.md)
- [sensitivity_analysis.py](./sensitivity_analysis.py_docs.md)



### File Details

#### SKILL.md

- **Path:** `skills/custom_skills/creating-financial-models/SKILL.md`
- **Size:** 5107 bytes
- **Lines:** 173
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Financial Modeling Suite
- Core Capabilities
- 1. Discounted Cash Flow (DCF) Analysis
- 2. Sensitivity Analysis
- 3. Monte Carlo Simulation
- 4. Scenario Planning
- Input Requirements
- For DCF Analysis

*Full documentation: [SKILL.md_docs.md](./skills/custom_skills/creating-financial-models/SKILL.md_docs.md)*

#### dcf_model.py

- **Path:** `skills/custom_skills/creating-financial-models/dcf_model.py`
- **Size:** 17243 bytes
- **Lines:** 529
- **Type:** text/x-python

This is a Python file.
**Classes defined:** DCFModel
**Functions defined:** __init__, set_historical_financials, set_assumptions, calculate_wacc, project_cash_flows, calculate_terminal_value, calculate_enterprise_value, calculate_equity_value, sensitivity_analysis, generate_summary, calculate_beta, calculate_fcf_cagr
**Dependencies:** numpy, typing
**Module Description:**
Discounted Cash Flow (DCF) valuation model.
Implements enterprise valuation using free cash flow projections.

*Full documentation: [dcf_model.py_docs.md](./skills/custom_skills/creating-financial-models/dcf_model.py_docs.md)*

#### sensitivity_analysis.py

- **Path:** `skills/custom_skills/creating-financial-models/sensitivity_analysis.py`
- **Size:** 11547 bytes
- **Lines:** 387
- **Type:** text/x-python

This is a Python file.
**Classes defined:** SensitivityAnalyzer, SimpleModel
**Functions defined:** __init__, one_way_sensitivity, two_way_sensitivity, tornado_analysis, scenario_analysis, breakeven_analysis, create_data_table, __init__, calculate_value
**Dependencies:** numpy, pandas, typing
**Module Description:**
Sensitivity analysis module for financial models.
Tests impact of variable changes on key outputs.

*Full documentation: [sensitivity_analysis.py_docs.md](./skills/custom_skills/creating-financial-models/sensitivity_analysis.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [01_skills_introduction.ipynb](./01_skills_introduction.ipynb_docs.md)
- [02_skills_financial_applications.ipynb](./02_skills_financial_applications.ipynb_docs.md)
- [03_skills_custom_development.ipynb](./03_skills_custom_development.ipynb_docs.md)



### File Details

#### 01_skills_introduction.ipynb

- **Path:** `skills/notebooks/01_skills_introduction.ipynb`
- **Size:** 34873 bytes
- **Lines:** 856
- **Type:** text/plain

Generic text file with 856 lines.

*Full documentation: [01_skills_introduction.ipynb_docs.md](./skills/notebooks/01_skills_introduction.ipynb_docs.md)*

#### 02_skills_financial_applications.ipynb

- **Path:** `skills/notebooks/02_skills_financial_applications.ipynb`
- **Size:** 37724 bytes
- **Lines:** 889
- **Type:** text/plain

Generic text file with 889 lines.

*Full documentation: [02_skills_financial_applications.ipynb_docs.md](./skills/notebooks/02_skills_financial_applications.ipynb_docs.md)*

#### 03_skills_custom_development.ipynb

- **Path:** `skills/notebooks/03_skills_custom_development.ipynb`
- **Size:** 48859 bytes
- **Lines:** 1084
- **Type:** text/plain

Generic text file with 1084 lines.

*Full documentation: [03_skills_custom_development.ipynb_docs.md](./skills/notebooks/03_skills_custom_development.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [budget_template.csv](./budget_template.csv_docs.md)
- [financial_statements.csv](./financial_statements.csv_docs.md)
- [portfolio_holdings.json](./portfolio_holdings.json_docs.md)
- [quarterly_metrics.json](./quarterly_metrics.json_docs.md)



### File Details

#### budget_template.csv

- **Path:** `skills/sample_data/budget_template.csv`
- **Size:** 2411 bytes
- **Lines:** 31
- **Type:** text/csv

Generic text file with 31 lines.

*Full documentation: [budget_template.csv_docs.md](./skills/sample_data/budget_template.csv_docs.md)*

#### financial_statements.csv

- **Path:** `skills/sample_data/financial_statements.csv`
- **Size:** 1748 bytes
- **Lines:** 22
- **Type:** text/csv

Generic text file with 22 lines.

*Full documentation: [financial_statements.csv_docs.md](./skills/sample_data/financial_statements.csv_docs.md)*

#### portfolio_holdings.json

- **Path:** `skills/sample_data/portfolio_holdings.json`
- **Size:** 4601 bytes
- **Lines:** 182
- **Type:** application/json

This is a configuration file.
**Configuration keys:** portfolio_name, portfolio_id, base_currency, last_updated, total_value, holdings, cash_position, bonds, performance_metrics, sector_allocation

*Full documentation: [portfolio_holdings.json_docs.md](./skills/sample_data/portfolio_holdings.json_docs.md)*

#### quarterly_metrics.json

- **Path:** `skills/sample_data/quarterly_metrics.json`
- **Size:** 1964 bytes
- **Lines:** 84
- **Type:** application/json

This is a configuration file.
**Configuration keys:** company, fiscal_year, quarters, year_summary

*Full documentation: [quarterly_metrics.json_docs.md](./skills/sample_data/quarterly_metrics.json_docs.md)*



# Chapter 3: third_party

**Location:** `third_party`

## Folder Purpose

This folder (third_party) is part of the repository structure.

## Structure

- **Subfolders:** 8
- **Files:** 0

## Key Concepts



## Files in This Chapter



### Subfolders

- [Deepgram/](./Deepgram/index.md)
- [ElevenLabs/](./ElevenLabs/index.md)
- [LlamaIndex/](./LlamaIndex/index.md)
- [MongoDB/](./MongoDB/index.md)
- [Pinecone/](./Pinecone/index.md)
- [VoyageAI/](./VoyageAI/index.md)
- [Wikipedia/](./Wikipedia/index.md)
- [WolframAlpha/](./WolframAlpha/index.md)



## Files in This Chapter



### Documentation Files

- [README.md](./README.md_docs.md)
- [prerecorded_audio.ipynb](./prerecorded_audio.ipynb_docs.md)



### File Details

#### README.md

- **Path:** `third_party/Deepgram/README.md`
- **Size:** 1453 bytes
- **Lines:** 27
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Deepgram <> Claude Cookbooks
- More about Deepgram
- Get Started

*Full documentation: [README.md_docs.md](./third_party/Deepgram/README.md_docs.md)*

#### prerecorded_audio.ipynb

- **Path:** `third_party/Deepgram/prerecorded_audio.ipynb`
- **Size:** 10235 bytes
- **Lines:** 296
- **Type:** text/plain

Generic text file with 296 lines.

*Full documentation: [prerecorded_audio.ipynb_docs.md](./third_party/Deepgram/prerecorded_audio.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [README.md](./README.md_docs.md)
- [low_latency_stt_claude_tts.ipynb](./low_latency_stt_claude_tts.ipynb_docs.md)
- [requirements.txt](./requirements.txt_docs.md)
- [stream_voice_assistant_websocket.py](./stream_voice_assistant_websocket.py_docs.md)



### File Details

#### .env.example

- **Path:** `third_party/ElevenLabs/.env.example`
- **Size:** 276 bytes
- **Lines:** 7
- **Type:** text/plain

Generic text file with 7 lines.

*Full documentation: [.env.example_docs.md](./third_party/ElevenLabs/.env.example_docs.md)*

#### README.md

- **Path:** `third_party/ElevenLabs/README.md`
- **Size:** 8658 bytes
- **Lines:** 209
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- ElevenLabs <> Claude Cookbooks
- What's Included
- How to Use This Cookbook
- Step 1: Set Up Your Environment
- Step 2: Work Through the Notebook
- Step 3: Try the Production Script
- Troubleshooting
- Audio Popping or Crackling

*Full documentation: [README.md_docs.md](./third_party/ElevenLabs/README.md_docs.md)*

#### low_latency_stt_claude_tts.ipynb

- **Path:** `third_party/ElevenLabs/low_latency_stt_claude_tts.ipynb`
- **Size:** 169970 bytes
- **Lines:** 665
- **Type:** text/plain

Generic text file with 665 lines.

*Full documentation: [low_latency_stt_claude_tts.ipynb_docs.md](./third_party/ElevenLabs/low_latency_stt_claude_tts.ipynb_docs.md)*

#### requirements.txt

- **Path:** `third_party/ElevenLabs/requirements.txt`
- **Size:** 143 bytes
- **Lines:** 8
- **Type:** text/plain

Generic text file with 8 lines.

*Full documentation: [requirements.txt_docs.md](./third_party/ElevenLabs/requirements.txt_docs.md)*

#### stream_voice_assistant_websocket.py

- **Path:** `third_party/ElevenLabs/stream_voice_assistant_websocket.py`
- **Size:** 12787 bytes
- **Lines:** 401
- **Type:** text/x-python

This is a Python file.
**Classes defined:** AudioQueue
**Functions defined:** __init__, add, start_playback, callback, wait_until_done, record_audio, callback, transcribe_audio, stream_claude_and_synthesize_ws, on_message, on_error, on_close, on_open, main
**Dependencies:** pydub, time, elevenlabs, scipy.io, anthropic, websocket, numpy, io, base64, sounddevice, os, json, dotenv, threading
**Module Description:**
Low Latency Voice Assistant with WebSocket Streaming
A production-ready conversational voice assistant that demonstrates real-time
speech-to-text, Claude integration, and text-to-speech with minimal latency.
Usage:
    1. Set up environment variables:

*Full documentation: [stream_voice_assistant_websocket.py_docs.md](./third_party/ElevenLabs/stream_voice_assistant_websocket.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [Basic_RAG_With_LlamaIndex.ipynb](./Basic_RAG_With_LlamaIndex.ipynb_docs.md)
- [Multi_Document_Agents.ipynb](./Multi_Document_Agents.ipynb_docs.md)
- [Multi_Modal.ipynb](./Multi_Modal.ipynb_docs.md)
- [README.md](./README.md_docs.md)
- [ReAct_Agent.ipynb](./ReAct_Agent.ipynb_docs.md)
- [Router_Query_Engine.ipynb](./Router_Query_Engine.ipynb_docs.md)
- [SubQuestion_Query_Engine.ipynb](./SubQuestion_Query_Engine.ipynb_docs.md)



### File Details

#### Basic_RAG_With_LlamaIndex.ipynb

- **Path:** `third_party/LlamaIndex/Basic_RAG_With_LlamaIndex.ipynb`
- **Size:** 9339 bytes
- **Lines:** 396
- **Type:** text/plain

Generic text file with 396 lines.

*Full documentation: [Basic_RAG_With_LlamaIndex.ipynb_docs.md](./third_party/LlamaIndex/Basic_RAG_With_LlamaIndex.ipynb_docs.md)*

#### Multi_Document_Agents.ipynb

- **Path:** `third_party/LlamaIndex/Multi_Document_Agents.ipynb`
- **Size:** 90815 bytes
- **Lines:** 2757
- **Type:** text/plain

Generic text file with 2757 lines.

*Full documentation: [Multi_Document_Agents.ipynb_docs.md](./third_party/LlamaIndex/Multi_Document_Agents.ipynb_docs.md)*

#### Multi_Modal.ipynb

- **Path:** `third_party/LlamaIndex/Multi_Modal.ipynb`
- **Size:** 591797 bytes
- **Lines:** 496
- **Type:** text/plain

Generic text file with 496 lines.

*Full documentation: [Multi_Modal.ipynb_docs.md](./third_party/LlamaIndex/Multi_Modal.ipynb_docs.md)*

#### README.md

- **Path:** `third_party/LlamaIndex/README.md`
- **Size:** 1149 bytes
- **Lines:** 17
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- LlamaIndex <> Claude Cookbooks

*Full documentation: [README.md_docs.md](./third_party/LlamaIndex/README.md_docs.md)*

#### ReAct_Agent.ipynb

- **Path:** `third_party/LlamaIndex/ReAct_Agent.ipynb`
- **Size:** 86529 bytes
- **Lines:** 2805
- **Type:** text/plain

Generic text file with 2805 lines.

*Full documentation: [ReAct_Agent.ipynb_docs.md](./third_party/LlamaIndex/ReAct_Agent.ipynb_docs.md)*

#### Router_Query_Engine.ipynb

- **Path:** `third_party/LlamaIndex/Router_Query_Engine.ipynb`
- **Size:** 80078 bytes
- **Lines:** 2621
- **Type:** text/plain

Generic text file with 2621 lines.

*Full documentation: [Router_Query_Engine.ipynb_docs.md](./third_party/LlamaIndex/Router_Query_Engine.ipynb_docs.md)*

#### SubQuestion_Query_Engine.ipynb

- **Path:** `third_party/LlamaIndex/SubQuestion_Query_Engine.ipynb`
- **Size:** 87474 bytes
- **Lines:** 2794
- **Type:** text/plain

Generic text file with 2794 lines.

*Full documentation: [SubQuestion_Query_Engine.ipynb_docs.md](./third_party/LlamaIndex/SubQuestion_Query_Engine.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [rag_using_mongodb.ipynb](./rag_using_mongodb.ipynb_docs.md)



### File Details

#### rag_using_mongodb.ipynb

- **Path:** `third_party/MongoDB/rag_using_mongodb.ipynb`
- **Size:** 32247 bytes
- **Lines:** 623
- **Type:** text/plain

Generic text file with 623 lines.

*Full documentation: [rag_using_mongodb.ipynb_docs.md](./third_party/MongoDB/rag_using_mongodb.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [claude_3_rag_agent.ipynb](./claude_3_rag_agent.ipynb_docs.md)
- [rag_using_pinecone.ipynb](./rag_using_pinecone.ipynb_docs.md)



### File Details

#### claude_3_rag_agent.ipynb

- **Path:** `third_party/Pinecone/claude_3_rag_agent.ipynb`
- **Size:** 85821 bytes
- **Lines:** 2227
- **Type:** text/plain

Generic text file with 2227 lines.

*Full documentation: [claude_3_rag_agent.ipynb_docs.md](./third_party/Pinecone/claude_3_rag_agent.ipynb_docs.md)*

#### rag_using_pinecone.ipynb

- **Path:** `third_party/Pinecone/rag_using_pinecone.ipynb`
- **Size:** 22428 bytes
- **Lines:** 558
- **Type:** text/plain

Generic text file with 558 lines.

*Full documentation: [rag_using_pinecone.ipynb_docs.md](./third_party/Pinecone/rag_using_pinecone.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [how_to_create_embeddings.md](./how_to_create_embeddings.md_docs.md)



### File Details

#### how_to_create_embeddings.md

- **Path:** `third_party/VoyageAI/how_to_create_embeddings.md`
- **Size:** 12995 bytes
- **Lines:** 236
- **Type:** text/markdown

This is a Markdown documentation file.
**Table of Contents:**
- Embeddings
- How to get embeddings with Anthropic
- Voyage Python Package
- This will automatically use the environment variable VOYAGE_API_KEY.
- Alternatively, you can use vo = voyageai.Client(api_key="<your secret key>")
- Voyage HTTP API
- AWS Marketplace
- Available Models

*Full documentation: [how_to_create_embeddings.md_docs.md](./third_party/VoyageAI/how_to_create_embeddings.md_docs.md)*

## Files in This Chapter



### Documentation Files

- [wikipedia-search-cookbook.ipynb](./wikipedia-search-cookbook.ipynb_docs.md)



### File Details

#### wikipedia-search-cookbook.ipynb

- **Path:** `third_party/Wikipedia/wikipedia-search-cookbook.ipynb`
- **Size:** 33324 bytes
- **Lines:** 596
- **Type:** text/plain

Generic text file with 596 lines.

*Full documentation: [wikipedia-search-cookbook.ipynb_docs.md](./third_party/Wikipedia/wikipedia-search-cookbook.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [using_llm_api.ipynb](./using_llm_api.ipynb_docs.md)



### File Details

#### using_llm_api.ipynb

- **Path:** `third_party/WolframAlpha/using_llm_api.ipynb`
- **Size:** 24925 bytes
- **Lines:** 332
- **Type:** text/plain

Generic text file with 332 lines.

*Full documentation: [using_llm_api.ipynb_docs.md](./third_party/WolframAlpha/using_llm_api.ipynb_docs.md)*

## Files in This Chapter



### Documentation Files

- [evaluation.xml](./evaluation.xml_docs.md)
- [tool_evaluation.ipynb](./tool_evaluation.ipynb_docs.md)



### File Details

#### evaluation.xml

- **Path:** `tool_evaluation/evaluation.xml`
- **Size:** 1949 bytes
- **Lines:** 34
- **Type:** application/xml

Generic text file with 34 lines.

*Full documentation: [evaluation.xml_docs.md](./tool_evaluation/evaluation.xml_docs.md)*

#### tool_evaluation.ipynb

- **Path:** `tool_evaluation/tool_evaluation.ipynb`
- **Size:** 41983 bytes
- **Lines:** 932
- **Type:** text/plain

Generic text file with 932 lines.

*Full documentation: [tool_evaluation.ipynb_docs.md](./tool_evaluation/tool_evaluation.ipynb_docs.md)*

## Files in This Chapter



### Subfolders

- [memory_demo/](./memory_demo/index.md)
- [tests/](./tests/index.md)

### Documentation Files

- [calculator_tool.ipynb](./calculator_tool.ipynb_docs.md)
- [customer_service_agent.ipynb](./customer_service_agent.ipynb_docs.md)
- [extracting_structured_json.ipynb](./extracting_structured_json.ipynb_docs.md)
- [memory_cookbook.ipynb](./memory_cookbook.ipynb_docs.md)
- [memory_tool.py](./memory_tool.py_docs.md)
- [parallel_tools.ipynb](./parallel_tools.ipynb_docs.md)
- [requirements.txt](./requirements.txt_docs.md)
- [tool_choice.ipynb](./tool_choice.ipynb_docs.md)
- [tool_use_with_pydantic.ipynb](./tool_use_with_pydantic.ipynb_docs.md)
- [vision_with_tools.ipynb](./vision_with_tools.ipynb_docs.md)



### File Details

#### .env.example

- **Path:** `tool_use/.env.example`
- **Size:** 343 bytes
- **Lines:** 12
- **Type:** text/plain

Generic text file with 12 lines.

*Full documentation: [.env.example_docs.md](./tool_use/.env.example_docs.md)*

#### calculator_tool.ipynb

- **Path:** `tool_use/calculator_tool.ipynb`
- **Size:** 11459 bytes
- **Lines:** 280
- **Type:** text/plain

Generic text file with 280 lines.

*Full documentation: [calculator_tool.ipynb_docs.md](./tool_use/calculator_tool.ipynb_docs.md)*

#### customer_service_agent.ipynb

- **Path:** `tool_use/customer_service_agent.ipynb`
- **Size:** 15537 bytes
- **Lines:** 404
- **Type:** text/plain

Generic text file with 404 lines.

*Full documentation: [customer_service_agent.ipynb_docs.md](./tool_use/customer_service_agent.ipynb_docs.md)*

#### extracting_structured_json.ipynb

- **Path:** `tool_use/extracting_structured_json.ipynb`
- **Size:** 18990 bytes
- **Lines:** 499
- **Type:** text/plain

Generic text file with 499 lines.

*Full documentation: [extracting_structured_json.ipynb_docs.md](./tool_use/extracting_structured_json.ipynb_docs.md)*

#### memory_cookbook.ipynb

- **Path:** `tool_use/memory_cookbook.ipynb`
- **Size:** 58008 bytes
- **Lines:** 1432
- **Type:** text/plain

Generic text file with 1432 lines.

*Full documentation: [memory_cookbook.ipynb_docs.md](./tool_use/memory_cookbook.ipynb_docs.md)*

#### memory_tool.py

- **Path:** `tool_use/memory_tool.py`
- **Size:** 13144 bytes
- **Lines:** 362
- **Type:** text/x-python

This is a Python file.
**Classes defined:** MemoryToolHandler
**Functions defined:** __init__, _validate_path, execute, _view, _create, _str_replace, _insert, _delete, _rename, clear_all_memory
**Dependencies:** shutil, pathlib, typing
**Module Description:**
Production-ready memory tool handler for Claude's memory_20250818 tool.
This implementation provides secure, client-side execution of memory operations
with path validation, error handling, and comprehensive security measures.

*Full documentation: [memory_tool.py_docs.md](./tool_use/memory_tool.py_docs.md)*

#### parallel_tools.ipynb

- **Path:** `tool_use/parallel_tools.ipynb`
- **Size:** 11647 bytes
- **Lines:** 352
- **Type:** text/plain

Generic text file with 352 lines.

*Full documentation: [parallel_tools.ipynb_docs.md](./tool_use/parallel_tools.ipynb_docs.md)*

#### requirements.txt

- **Path:** `tool_use/requirements.txt`
- **Size:** 81 bytes
- **Lines:** 3
- **Type:** text/plain

Generic text file with 3 lines.

*Full documentation: [requirements.txt_docs.md](./tool_use/requirements.txt_docs.md)*

#### tool_choice.ipynb

- **Path:** `tool_use/tool_choice.ipynb`
- **Size:** 26570 bytes
- **Lines:** 745
- **Type:** text/plain

Generic text file with 745 lines.

*Full documentation: [tool_choice.ipynb_docs.md](./tool_use/tool_choice.ipynb_docs.md)*

#### tool_use_with_pydantic.ipynb

- **Path:** `tool_use/tool_use_with_pydantic.ipynb`
- **Size:** 13252 bytes
- **Lines:** 348
- **Type:** text/plain

Generic text file with 348 lines.

*Full documentation: [tool_use_with_pydantic.ipynb_docs.md](./tool_use/tool_use_with_pydantic.ipynb_docs.md)*

#### vision_with_tools.ipynb

- **Path:** `tool_use/vision_with_tools.ipynb`
- **Size:** 431956 bytes
- **Lines:** 201
- **Type:** text/plain

Generic text file with 201 lines.

*Full documentation: [vision_with_tools.ipynb_docs.md](./tool_use/vision_with_tools.ipynb_docs.md)*

## Files in This Chapter



### Subfolders

- [sample_code/](./sample_code/index.md)

### Documentation Files

- [code_review_demo.py](./code_review_demo.py_docs.md)
- [demo_helpers.py](./demo_helpers.py_docs.md)



### File Details

#### .gitignore

- **Path:** `tool_use/memory_demo/.gitignore`
- **Size:** 93 bytes
- **Lines:** 5
- **Type:** text/plain

Generic text file with 5 lines.

*Full documentation: [.gitignore_docs.md](./tool_use/memory_demo/.gitignore_docs.md)*

#### code_review_demo.py

- **Path:** `tool_use/memory_demo/code_review_demo.py`
- **Size:** 11337 bytes
- **Lines:** 333
- **Type:** text/x-python

This is a Python file.
**Classes defined:** CodeReviewAssistant
**Functions defined:** __init__, _create_system_prompt, _execute_tool_use, review_code, start_new_session, run_session_1, run_session_2, run_session_3, main
**Dependencies:** typing, pathlib, sys, anthropic, memory_tool, os, dotenv
**Module Description:**
Code Review Assistant Demo - Three-session demonstration.
This demo showcases:
1. Session 1: Claude learns debugging patterns
2. Session 2: Claude applies learned patterns (faster!)
3. Session 3: Long session with context editing

*Full documentation: [code_review_demo.py_docs.md](./tool_use/memory_demo/code_review_demo.py_docs.md)*

#### demo_helpers.py

- **Path:** `tool_use/memory_demo/demo_helpers.py`
- **Size:** 6453 bytes
- **Lines:** 197
- **Type:** text/x-python

This is a Python file.
**Functions defined:** execute_tool, run_conversation_turn, run_conversation_loop, print_context_management_info
**Dependencies:** memory_tool, anthropic, typing
**Module Description:**
Helper functions for memory cookbook demos.
This module provides reusable functions for running conversation loops
with Claude, handling tool execution, and managing context.

*Full documentation: [demo_helpers.py_docs.md](./tool_use/memory_demo/demo_helpers.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [api_client_v1.py](./api_client_v1.py_docs.md)
- [cache_manager.py](./cache_manager.py_docs.md)
- [data_processor_v1.py](./data_processor_v1.py_docs.md)
- [sql_query_builder.py](./sql_query_builder.py_docs.md)
- [web_scraper_v1.py](./web_scraper_v1.py_docs.md)



### File Details

#### api_client_v1.py

- **Path:** `tool_use/memory_demo/sample_code/api_client_v1.py`
- **Size:** 3154 bytes
- **Lines:** 95
- **Type:** text/x-python

This is a Python file.
**Classes defined:** AsyncAPIClient
**Functions defined:** __init__, fetch_endpoint, fetch_all, get_summary, main
**Dependencies:** asyncio, typing, aiohttp
**Module Description:**
Async API client with similar concurrency issues.
This demonstrates Claude applying thread-safety patterns to async code.

*Full documentation: [api_client_v1.py_docs.md](./tool_use/memory_demo/sample_code/api_client_v1.py_docs.md)*

#### cache_manager.py

- **Path:** `tool_use/memory_demo/sample_code/cache_manager.py`
- **Size:** 3601 bytes
- **Lines:** 121
- **Type:** text/x-python

This is a Python file.
**Classes defined:** CacheManager, DataProcessor
**Functions defined:** __init__, add_items, add_items_fixed, merge_configs, merge_configs_fixed, process_batch
**Dependencies:** datetime, typing
**Module Description:**
Cache manager with mutable default argument bug.
This is one of Python's most common gotchas.

*Full documentation: [cache_manager.py_docs.md](./tool_use/memory_demo/sample_code/cache_manager.py_docs.md)*

#### data_processor_v1.py

- **Path:** `tool_use/memory_demo/sample_code/data_processor_v1.py`
- **Size:** 4917 bytes
- **Lines:** 145
- **Type:** text/x-python

This is a Python file.
**Classes defined:** DataProcessor, SharedCache
**Functions defined:** __init__, process_file, process_batch, get_statistics, reset, __init__, get, set, get_stats
**Dependencies:** pathlib, concurrent.futures, json, typing, threading
**Module Description:**
Data processor with multiple concurrency and thread-safety issues.
Used for Session 3 to demonstrate context editing with multiple bugs.

*Full documentation: [data_processor_v1.py_docs.md](./tool_use/memory_demo/sample_code/data_processor_v1.py_docs.md)*

#### sql_query_builder.py

- **Path:** `tool_use/memory_demo/sample_code/sql_query_builder.py`
- **Size:** 3446 bytes
- **Lines:** 105
- **Type:** text/x-python

This is a Python file.
**Classes defined:** UserDatabase, QueryBuilder
**Functions defined:** execute, __init__, get_user_by_name, get_user_by_name_safe, search_users, delete_user, get_users_by_role
**Dependencies:** typing
**Module Description:**
SQL query builder with SQL injection vulnerability.
Demonstrates dangerous string formatting in SQL queries.

*Full documentation: [sql_query_builder.py_docs.md](./tool_use/memory_demo/sample_code/sql_query_builder.py_docs.md)*

#### web_scraper_v1.py

- **Path:** `tool_use/memory_demo/sample_code/web_scraper_v1.py`
- **Size:** 2951 bytes
- **Lines:** 83
- **Type:** text/x-python

This is a Python file.
**Classes defined:** WebScraper
**Functions defined:** __init__, fetch_url, scrape_urls, get_stats
**Dependencies:** requests, concurrent.futures, typing
**Module Description:**
Concurrent web scraper with a race condition bug.
Multiple threads modify shared state without synchronization.

*Full documentation: [web_scraper_v1.py_docs.md](./tool_use/memory_demo/sample_code/web_scraper_v1.py_docs.md)*

## Files in This Chapter



### Documentation Files

- [test_memory_tool.py](./test_memory_tool.py_docs.md)



### File Details

#### test_memory_tool.py

- **Path:** `tool_use/tests/test_memory_tool.py`
- **Size:** 14609 bytes
- **Lines:** 388
- **Type:** text/x-python

This is a Python file.
**Classes defined:** TestMemoryToolHandler
**Functions defined:** setUp, tearDown, test_path_validation_requires_memories_prefix, test_path_validation_prevents_traversal_dotdot, test_path_validation_prevents_traversal_encoded, test_path_validation_allows_valid_paths, test_view_empty_directory, test_view_directory_with_files, test_view_file_with_line_numbers, test_view_file_with_range, test_view_nonexistent_path, test_create_file, test_create_file_in_subdirectory, test_create_requires_file_extension, test_create_overwrites_existing_file, test_str_replace_success, test_str_replace_string_not_found, test_str_replace_multiple_occurrences, test_str_replace_file_not_found, test_insert_at_beginning, test_insert_in_middle, test_insert_at_end, test_insert_invalid_line, test_delete_file, test_delete_directory, test_delete_cannot_delete_root, test_delete_nonexistent_path, test_rename_file, test_rename_to_subdirectory, test_rename_source_not_found, test_rename_destination_exists, test_unknown_command, test_missing_required_parameters, test_clear_all_memory
**Dependencies:** tempfile, pathlib, memory_tool, shutil, unittest
**Module Description:**
Unit tests for the memory tool handler.
Tests security validation, command execution, and error handling.

*Full documentation: [test_memory_tool.py_docs.md](./tool_use/tests/test_memory_tool.py_docs.md)*

