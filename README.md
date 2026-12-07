# LLM SDK Wrapper

A thin wrapper around the [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python). It handles the work most LLM apps end up rewriting: retries, cost tracking, caching, structured output, conversation memory, streaming and prompt logging. Write it once and reuse it in every project.

The code is commented heavily on purpose. Each module explains *why* it is built the way it is, so the repo doubles as a learning resource.

## Features

| Module | What it gives you |
| --- | --- |
| [`core/client.py`](core/client.py) | `LLMClient`: sync and async completions, exponential backoff with jitter, retryable/fatal error classification, per-call token and cost tracking, `tracked_session()` context managers, concurrency-limited `batch_complete()`, `health_check()` |
| [`core/cache.py`](core/cache.py) | `InMemoryCache` (LRU + TTL), `PersistentCache` (SQLite, survives restarts), and `CachingLLMClient`, which adds caching to any client |
| [`core/structured.py`](core/structured.py) | `StructuredOutputParser`: turns LLM output (XML or JSON) into validated Pydantic models and retries with the validation error as feedback. Ships with `SentimentResult`, `EntityExtraction` and `ContentClassification` |
| [`memory/conversation.py`](memory/conversation.py) | `ConversationMemory`: multi-turn history with a token budget, optional summarisation when full, and export/load |
| [`streaming/streamer.py`](streaming/streamer.py) | `Streamer` / `AsyncStreamer`: generator, callback and collect-with-metadata streaming patterns |
| [`observability/logger.py`](observability/logger.py) | `PromptLogger` + `PromptLogStorage`: SQLite prompt logs, cost reports, duplicate-prompt detection, custom handlers, and `wrap_client()` for automatic logging |

## Architecture

The layers are stacked, and each one only knows about the layer below it:

```
Your application
   │
StructuredOutputParser · Streamer · ConversationMemory     ← features
   │
CachingLLMClient · LoggingLLMClient                         ← decorators (stackable)
   │
LLMClient                                                   ← retries, costs, async
   │
anthropic SDK
```

## Requirements

- Python 3.10+
- `anthropic`
- `pydantic` v2
- `pytest` (for the tests)

## Installation

```bash
git clone <repo-url> llm-sdk-wrapper
cd llm-sdk-wrapper
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install anthropic pydantic pytest
```

Set your API key:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."        # Windows PowerShell: $env:ANTHROPIC_API_KEY="sk-ant-..."
```

Modules import each other as `core.client`, `memory.conversation` and so on. Run scripts from the repo root, or add the root to `PYTHONPATH`.

## Quick start

### Basic completion with cost tracking

```python
from core.client import LLMClient, LLMConfig

client = LLMClient(config=LLMConfig(
    model="claude-haiku-4-5-20251001",
    max_tokens=300,
    temperature=0.7,
    max_retries=2,
))

with client.tracked_session("demo") as tracker:
    answer = client.complete(
        "What are the 3 most important principles of software engineering?",
        system="You are a senior software engineer. Be concise.",
    )
    print(answer)

print(tracker.summary())   # calls, tokens, cost in USD
print(client.stats)
```

`LLMConfig` is a Pydantic model, so invalid values such as `temperature=5` fail when the config is created, not in the middle of a request. Any config value can be overridden for a single call: `client.complete(prompt, temperature=0.0)`.

### Async batch processing

```python
import asyncio

results = asyncio.run(client.batch_complete(
    prompts=["Capital of India?", "Capital of France?", "Capital of Japan?"],
    system="Answer in one word only.",
    max_concurrent=3,           # semaphore-limited to stay under rate limits
))
# A failed prompt returns its Exception in place; the batch keeps going.
```

### Caching

```python
from core.cache import InMemoryCache, PersistentCache, CachingLLMClient

cache = InMemoryCache(max_size=100, ttl_seconds=3600)
# or: cache = PersistentCache(db_path="prompt_cache.db", ttl_seconds=86400)

cached = CachingLLMClient(client, cache)
cached.complete("What is the capital of France?", temperature=0.0)  # API call
cached.complete("What is the capital of France?", temperature=0.0)  # served from cache
print(cached.cache_stats())
```

The cache key covers the model, prompt, system prompt and temperature, with whitespace normalised.

### Structured output

```python
from core.structured import StructuredOutputParser, SentimentResult

parser = StructuredOutputParser(client, max_parse_retries=2)
result = parser.parse(
    prompt="Analyse the sentiment of: 'I love this tool, though it can be slow.'",
    output_model=SentimentResult,
    method="xml",                # or "json"
)
print(result.sentiment, result.confidence, result.key_phrases)
```

Any Pydantic `BaseModel` works as `output_model`. If none of the retries yields valid output, `ParseError` is raised.

### Conversation memory

```python
from memory.conversation import ConversationMemory

memory = ConversationMemory(
    system_prompt="You are a concise Python tutor.",
    max_history_tokens=10_000,
)
print(memory.chat("What is a Python decorator?", llm_client=client))
print(memory.chat("Show me a simple example.", llm_client=client))  # remembers context

saved = memory.export()      # list of dicts; restore with memory.load(saved)
```

### Streaming

```python
import anthropic
from streaming.streamer import Streamer

streamer = Streamer(anthropic.Anthropic(), model="claude-haiku-4-5-20251001", max_tokens=200)

for chunk in streamer.stream("Write a short paragraph about Python."):
    print(chunk, end="", flush=True)

result = streamer.collect("Name 3 design patterns.")   # StreamResult: text, tokens, cost, duration
streamer.stream_with_callback("Write a haiku.", on_token=lambda t: print(t, end=""))
```

`AsyncStreamer` offers the same `stream()` / `collect()` API for async code.

### Prompt logging and cost reports

```python
from observability.logger import PromptLogger, PromptLogStorage

storage = PromptLogStorage(db_path="prompt_logs.db")
prompt_logger = PromptLogger(storage=storage, console_output=True, tags=["prod"])
logged = prompt_logger.wrap_client(client)

logged.complete("What is 2+2?", tags=["math"])

print(storage.cost_report(since_hours=24))
print(storage.get_duplicate_prompts())    # repeated prompts are candidates for caching
storage.delete_old_logs(older_than_days=30)
```

### Stacking decorators

```python
from observability.logger import LoggingLLMClient

client = LLMClient(config)
logged = LoggingLLMClient(client, prompt_logger)
cached = CachingLLMClient(logged, cache)
# cached.complete() → check cache → log → call API → log → store in cache
```

Keep the stack to three layers or fewer.

## Supported models and pricing

Cost tracking uses `TOKEN_COSTS_PER_MILLION` in [`core/client.py`](core/client.py):

| Model | Input ($/1M) | Output ($/1M) |
| --- | --- | --- |
| `claude-haiku-4-5-20251001` | 0.80 | 4.00 |
| `claude-sonnet-4-6` (default) | 3.00 | 15.00 |
| `claude-opus-4-6` | 15.00 | 75.00 |

Other model IDs still work. The client logs a warning and records their cost as $0. To track them, add their prices to the table.

## Configuration reference (`LLMConfig`)

| Field | Default | Notes |
| --- | --- | --- |
| `model` | `claude-sonnet-4-6` | |
| `max_tokens` | `1024` | 1–8192 |
| `temperature` | `0.7` | 0.0–1.0 |
| `top_p` / `top_k` | `None` | optional sampling controls |
| `timeout` | `60.0` | seconds |
| `max_retries` | `3` | 0–10 |
| `retry_base_delay` / `retry_max_delay` | `1.0` / `60.0` | seconds, exponential backoff |
| `retry_jitter` | `True` | randomises delays so clients don't retry in lockstep |
| `track_costs` | `True` | |

Rate limits, connection errors, timeouts and status codes 429/500/502/503/504/529 are retried. Every other error, including authentication failures and other 4xx responses, fails immediately.

## Examples

The examples runner lives in `examples/engineer_mindset.py` (see the note below):

```bash
python examples/engineer_mindset.py basic        # also: streaming, structured, caching,
                                                 #       memory, async, logging, all
python examples/engineer_mindset.py mindset      # no API key needed
python examples/usage_examples.py                # "engineer mindset" walkthrough, no API key needed
```

> **Note:** The contents of the two example files are currently swapped. Each file's docstring names the other file, so `usage_examples.py` holds the mindset walkthrough and `engineer_mindset.py` holds the feature runner. Renaming the files to match their docstrings would fix it. The commands above are correct for the current names.

## Running tests

```bash
python -m pytest tests/test_sdk.py -v
```

The suite mocks the Anthropic API, so it needs no API key and makes no network calls. It covers config validation, cost tracking, backoff and error classification, both caches and cache keys, XML/JSON extraction, the structured parser's retries, and conversation memory.

## Project layout

```
llm-sdk-wrapper/
├── core/
│   ├── client.py          # LLMClient, LLMConfig, CostTracker, retry logic
│   ├── cache.py           # InMemoryCache, PersistentCache, CachingLLMClient
│   └── structured.py      # StructuredOutputParser, XML/JSON helpers, sample models
├── memory/
│   └── conversation.py    # ConversationMemory
├── streaming/
│   └── streamer.py        # Streamer, AsyncStreamer, StreamResult
├── observability/
│   └── logger.py          # PromptLogger, PromptLogStorage, LoggingLLMClient
├── examples/
│   ├── usage_examples.py
│   └── engineer_mindset.py
├── tests/
│   └── test_sdk.py
└── requirements.txt
```
