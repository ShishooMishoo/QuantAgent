---
name: add-llm-provider
description: Add or modify an LLM provider (e.g. Gemini, DeepSeek, local/Ollama) or change default models in QuantAgent. Lists every validation site that must stay consistent. Use for any task touching providers, model names, API keys, or LLM configuration.
---

# Add / modify an LLM provider

Provider strings (`"openai"`, `"anthropic"`, `"qwen"`) are validated in
**multiple independent places**. Missing one produces inconsistent
"Unsupported provider" errors at runtime. Touch ALL of these:

## Checklist (every site, in order)

### 1. `trading_graph.py` — three methods

- `_get_api_key(provider)`: add an `elif provider == "<new>"` branch —
  config key first (`self.config.get("<new>_api_key")`), then env var
  fallback, then the two validation errors (missing / placeholder). Mirror
  the existing branches exactly, including helpful error text with the
  provider's key-console URL.
- `_create_llm(provider, model, temperature)`: add the branch returning the
  LangChain chat class (e.g. `ChatGoogleGenerativeAI`). Import at top of file.
- `update_api_key(api_key, provider)`: add the branch updating
  `self.config["<new>_api_key"]` AND the matching `os.environ[...]` var.
- Update the `raise ValueError(f"Unsupported provider: ...")` messages in all
  three methods to list the new provider.

### 2. `default_config.py`

Add `"<new>_api_key": "sk-"` placeholder and update the provider comment on
`agent_llm_provider` / `graph_llm_provider`.

### 3. `web_interface.py`

- `validate_api_key()` (~line 491): add a branch that makes a minimal real
  API call to verify the key (mirror the OpenAI/Anthropic/Qwen branches).
- `/api/update-provider` (~line 866) and `/api/update-api-key` (~line 920):
  check the accepted-provider lists/conditionals in these routes.
- `/api/get-api-key-status` (~line 955): add key-presence reporting.

### 4. Frontend (`index.html`)

The provider dropdown/settings panel lists providers — add the option and any
model-name presets there if the provider should be user-selectable.

### 5. `requirements.txt`

Add the LangChain integration package (e.g. `langchain-google-genai`).

### 6. Docs

Update the provider/model tables in `README.md` and `README_CN.md`.

## Constraints to respect

- **`graph_llm` must be vision-capable** — pattern/trend agents send base64
  PNGs as OpenAI-style `image_url` content parts. Verify the new provider's
  LangChain class accepts that format; if it doesn't, the provider can only
  be offered for `agent_llm` (document this in the README and guard it in
  `web_interface.py`).
- Anthropic-style quirks: the agents already handle multi-round tool calls
  (`max_iterations` loop) and system-message extraction. New providers must
  work with `llm.bind_tools(tools)` and `ToolMessage` round-trips — test the
  indicator agent path first, it is the strictest.
- Default temperature is 0.1 everywhere; keep it unless asked.

## Verify

```bash
python -m py_compile trading_graph.py default_config.py web_interface.py
python - <<'EOF'
from default_config import DEFAULT_CONFIG
cfg = DEFAULT_CONFIG.copy()
cfg["agent_llm_provider"] = cfg["graph_llm_provider"] = "<new>"
cfg["agent_llm_model"] = cfg["graph_llm_model"] = "<some-model>"
cfg["<new>_api_key"] = "sk-test"
from trading_graph import TradingGraph
tg = TradingGraph(config=cfg)   # must construct without raising
print("LLM classes:", type(tg.agent_llm).__name__, type(tg.graph_llm).__name__)
EOF
```

With a real key, run the offline smoke test from `run-quantagent` end-to-end.
Without one, state clearly that only construction was verified.
