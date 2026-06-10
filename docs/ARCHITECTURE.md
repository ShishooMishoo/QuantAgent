# QuantAgent Architecture

Read this before touching pipeline code. The design has several non-obvious
decisions; this file explains what they are and why.

## Big picture

```
                ┌──────────────── TradingGraph (trading_graph.py) ───────────────┐
                │  agent_llm  (cheap text model, e.g. gpt-4o-mini)               │
                │  graph_llm  (vision model,     e.g. gpt-4o)                    │
                │  toolkit = TechnicalTools()                                    │
                │  graph = SetGraph(...).set_graph()                             │
                └────────────────────────────────────────────────────────────────┘

START → Indicator Agent → Pattern Agent → Trend Agent → Decision Maker → END
        (TA-Lib tools)    (chart image)   (trendlines)   (text only)
```

The pipeline is **strictly sequential** — there is no branching, no conditional
edges, no parallelism. `graph_setup.py:67-78` builds the chain with a simple
loop over `all_agents = ["indicator", "pattern", "trend"]` and then appends
`Decision Maker`.

## The shared state

`agent_state.py` defines `IndicatorAgentState` (TypedDict). **Despite the name,
it is the state for the ENTIRE graph**, not just the indicator agent. It carries:

- Inputs: `kline_data` (OHLCV dict of lists), `time_frame` (e.g. `"4hour"`),
  `stock_name`.
- Per-agent outputs: `indicator_report`, `pattern_report`, `trend_report`,
  `final_trade_decision`, plus image fields (`pattern_image`, `trend_image`,
  base64) and their filenames/descriptions.
- `messages: List[BaseMessage]` — the LLM conversation accumulated by nodes.

LangGraph only propagates keys declared in this TypedDict. **If a node returns
a key that is not declared here, it is dropped silently** — no error, the
downstream agent just sees nothing. This is the #1 wiring bug in this codebase.

## The two LLMs

| | `agent_llm` | `graph_llm` |
|---|---|---|
| Config keys | `agent_llm_provider/model/temperature` | `graph_llm_provider/model/temperature` |
| Default | `gpt-4o-mini` @ 0.1 | `gpt-4o` @ 0.1 |
| Must be vision-capable | no | **yes** (receives base64 chart images) |
| Used by | pattern/trend agents as `tool_llm` (tool-call step) | indicator analysis, image analysis in pattern/trend, final decision |

`TradingGraph._create_llm()` dispatches on provider: `ChatOpenAI`,
`ChatAnthropic`, or `ChatQwen`. API keys come from config first, then env vars
(`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `DASHSCOPE_API_KEY`), validated in
`_get_api_key()`. The web UI can swap keys/providers at runtime via
`update_api_key()` → `refresh_llms()` which **rebuilds the entire graph**.

## How agents execute tools (important)

Tools are NOT wired as LangGraph `ToolNode`s — that code exists but is
commented out (`trading_graph.py:180-200`, `graph_setup.py`). Instead each
agent node runs a manual loop:

1. `chain = prompt | llm.bind_tools(tools)`; invoke → AIMessage with `tool_calls`.
2. The node iterates `tool_calls`, **force-injects
   `tool_args["kline_data"] = copy.deepcopy(state["kline_data"])`** (the LLM is
   never trusted to echo OHLCV data back), invokes the tool function directly,
   appends a `ToolMessage`.
3. Re-invokes the chain until a text (non-tool-call) response arrives, capped
   at `max_iterations = 5` (`indicator_agent.py:77`) — Claude models often make
   several rounds of tool calls.
4. Extracts `final_response.content`; if empty, falls back to scanning recent
   messages for text.

Pattern and trend agents additionally:
- Check `state.get("pattern_image")` / `state.get("trend_image")` first — the
  web UI precomputes images via `static_util.py` and seeds them into the
  initial state. The tool path is only a fallback.
- Wrap LLM calls in `invoke_with_retry(...)` (rate-limit retry with sleep).
- Send the image as an OpenAI-style multimodal message
  (`{"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}`).

## Tools (`graph_util.py`, class `TechnicalTools`)

All static methods decorated with `@tool`, args annotated via
`Annotated[...]`:

- `compute_rsi`, `compute_macd`, `compute_stoch`, `compute_roc`,
  `compute_willr` — thin TA-Lib wrappers. Convention: return
  `{name: series.fillna(0).round(2).tolist()[-28:]}` (last 28 values).
- `generate_kline_image` — plain candlestick chart (last 40 candles) via
  mplfinance; saves `kline_chart.png` + `record.csv` to CWD, returns base64.
- `generate_trend_image` — candlestick chart (last 50) with fitted
  support/resistance trendlines (`fit_trendlines_single` /
  `fit_trendlines_high_low` + `optimize_slope` numerical optimization); saves
  `trend_graph.png`, returns base64.

`static_util.py` duplicates the two chart generators as plain functions (no
`@tool`) for the web UI to precompute images. **If you change chart logic,
change both files.**

## Decision agent

`decision_agent.py` builds one big f-string prompt from the three reports.
Contract:
- Output must be JSON with `forecast_horizon`, `decision` (LONG or SHORT —
  HOLD is explicitly prohibited), `justification`, `risk_reward_ratio`
  (1.2–1.8).
- `web_interface.py` extracts the JSON blob with a regex and `json.loads`
  (~line 390). Breaking the format breaks the UI.

## Web interface (`web_interface.py`)

`WebTradingAnalyzer` (singleton instantiated at import time):
- Fetches OHLCV via yfinance (`fetch_yfinance_data*`), maps friendly symbols
  (`SPX → ^GSPC` etc.) and intervals; **4h is fetched natively**.
- `run_analysis()`: takes last 45 candles → dict of lists (Datetime as
  `"%Y-%m-%d %H:%M:%S"` strings) → precomputes both chart images via
  `static_util` → builds initial state → `self.trading_graph.graph.invoke(initial_state)`.
- Key routes: `/` (UI), `/api/analyze` (POST, runs pipeline),
  `/api/update-provider`, `/api/update-api-key`, `/api/validate-api-key`,
  `/api/assets`, `/api/images/<image_type>`.
- Entry point: `python web_interface.py` → Flask dev server on
  `127.0.0.1:5000`, `debug=True`.

`index.html` is a single-file frontend (also deployed to GitHub Pages via
`.github/workflows/deploy.yml` — the only CI; it does not test Python).

## Data

`benchmark/` contains pre-sliced OHLCV CSVs per asset (`qqq/`, `btc/`, `spx/`,
`nq/`, `es/`, `cl/`, `dji/`, `vix/`, plus `1h/`; ~100 files each) with columns
`Datetime,Close,High,Low,Open,Volume` and `Datetime` formatted
`%Y-%m-%d %H:%M:%S`. Use them for offline testing — no network or yfinance
needed.
