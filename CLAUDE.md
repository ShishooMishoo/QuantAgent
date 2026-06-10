# CLAUDE.md — QuantAgent

LLM-powered multi-agent technical analysis system. A LangGraph pipeline of four
agents (Indicator → Pattern → Trend → Decision) analyzes OHLCV candlestick data
and emits a LONG/SHORT trading decision. Flask web UI on top.

## Mandatory workflow (read this first)

Before writing ANY code in this repo:

1. Read `docs/ARCHITECTURE.md` — the data flow is non-obvious (one shared state
   dict, two different LLMs, manual tool execution). Guessing it wrong produces
   code that imports fine but breaks at runtime.
2. Read `docs/PITFALLS.md` — known traps. Most bugs ever introduced here come
   from the items on that list.
3. Match the task to a skill in `.claude/skills/` and follow its checklist
   step by step:
   - new technical indicator → `add-indicator-tool`
   - new agent in the pipeline → `add-analysis-agent`
   - new LLM provider → `add-llm-provider`
   - run / smoke-test the app → `run-quantagent`
   - anything else → `quant-workflow` (generic checklist for this repo)
4. After editing, ALWAYS verify (there is no test suite — verification is on you):
   ```bash
   python -m py_compile <changed files>
   python -c "from trading_graph import TradingGraph"   # catches import/wiring errors
   ```
   For behavior changes, run the offline smoke test described in the
   `run-quantagent` skill (uses `benchmark/` CSVs, no network needed).

## Repository map

| File | Role |
|---|---|
| `trading_graph.py` | `TradingGraph`: builds both LLMs (`agent_llm`, `graph_llm`), API-key handling, owns the compiled graph |
| `graph_setup.py` | `SetGraph.set_graph()`: wires nodes into the sequential LangGraph pipeline |
| `agent_state.py` | `IndicatorAgentState` — the SINGLE shared state TypedDict for the whole graph (despite its name) |
| `indicator_agent.py` | Agent 1: calls TA-Lib tools (RSI/MACD/ROC/Stoch/Williams %R), writes `indicator_report` |
| `pattern_agent.py` | Agent 2: vision — candlestick chart image → `pattern_report` |
| `trend_agent.py` | Agent 3: vision — trendline chart image → `trend_report` |
| `decision_agent.py` | Agent 4: merges 3 reports → JSON `final_trade_decision` (LONG/SHORT only, HOLD prohibited) |
| `graph_util.py` | `TechnicalTools`: all `@tool` functions (indicators + chart generation), trendline fitting math |
| `static_util.py` | Non-`@tool` duplicates of chart generators used by the web UI to precompute images |
| `web_interface.py` | Flask app (~1050 lines): routes, yfinance data fetch, runs the graph, parses decision JSON |
| `default_config.py` | `DEFAULT_CONFIG`: providers, model names, temperatures, API-key placeholders |
| `color_style.py` | mplfinance chart style |
| `benchmark/` | Offline OHLCV CSVs (qqq, btc, spx, nq, es, cl, dji, vix; 1h/4h) — use these for testing without network |

## Hard rules

- The graph state is `IndicatorAgentState` in `agent_state.py`. Every key a node
  returns MUST be declared there, or it is silently dropped by LangGraph.
- `graph_llm` must stay a **vision-capable** model — pattern & trend agents send
  base64 images to it. `agent_llm` is the cheap text/tool model.
- Tools are executed **manually** inside agent nodes (not via `ToolNode` — that
  code is commented out on purpose). `kline_data` is force-injected into tool
  args (`indicator_agent.py:63`); never rely on the LLM echoing OHLCV data back.
- Supported providers are exactly `openai` / `anthropic` / `qwen`; provider
  strings are validated in three places (see `add-llm-provider` skill).
- The decision agent must keep emitting parseable JSON with keys
  `decision`, `justification`, `risk_reward_ratio` — `web_interface.py:390`
  parses it with `json.loads`.
- No test suite, no CI for Python. Don't claim something works without running
  the compile check and, for logic changes, the offline smoke test.
- Dependencies: `TA-Lib` needs the native C library (see `run-quantagent`
  skill); keep `requirements.txt` updated when adding imports.

## Style

- Match existing style: module docstring, section comments like
  `# --- Tool definitions ---`, type-annotated tool args via
  `Annotated[...]`, retry wrappers around LLM calls.
- Indicator tools return last-28 values, rounded to 2 decimals, NaN→0
  (`.fillna(0).round(2).tolist()[-28:]`). Follow that convention for new ones.
