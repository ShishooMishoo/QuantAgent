---
name: add-analysis-agent
description: Add a new analysis agent (node) to the QuantAgent LangGraph pipeline, e.g. a volume agent, sentiment agent, or risk agent. Covers state keys, node creation, graph wiring, decision-prompt integration, and the web UI. Use whenever the task adds/removes/reorders agents in the pipeline.
---

# Add an analysis agent to the pipeline

The pipeline is strictly sequential: `START → Indicator → Pattern → Trend →
Decision Maker → END`. A new agent slots into that chain. Six steps, in order.

## Step 1 — State keys (`agent_state.py`)

Declare every key your agent will read or return in `IndicatorAgentState`.
**Keys not declared here are dropped silently by LangGraph** (PITFALLS #1).
Follow the existing per-agent block pattern:

```python
# Volume Agent
volume_report: Annotated[
    str, "Final volume analysis summary to be used by downstream agents"
]
```

Every report-producing agent must end with a `<name>_report: str` key — the
decision agent consumes reports, nothing else.

## Step 2 — Agent module (`<name>_agent.py`)

Create `volume_agent.py` exposing `create_volume_agent(...)` that returns a
node function `(state) -> dict`. Copy the structure of an existing agent:

- **Text/tool agent** (computes numbers): copy `indicator_agent.py`. Keep the
  manual tool-execution loop, the `kline_data` force-injection, the
  `max_iterations = 5` re-invoke loop, and the
  `HumanMessage("Begin ... analysis.")` seed — all are required for Anthropic
  compatibility (PITFALLS #6, #7, #10).
- **Vision agent** (analyzes a chart image): copy `trend_agent.py`. Keep the
  precomputed-image check (`state.get("<x>_image")`), the
  `invoke_with_retry` wrapper, and base64 `image_url` message format. The
  image-analyzing LLM must be `graph_llm`.

The node must `return {"messages": ..., "volume_report": <text>}` — only
declared keys, report never empty (use the fallback-extraction pattern from
`indicator_agent.py:104-116`).

## Step 3 — Wire into the graph (`graph_setup.py`)

1. Import: `from volume_agent import create_volume_agent`.
2. Add to the sequence: `all_agents = ["indicator", "pattern", "trend", "volume"]`
   — position in this list defines execution order.
3. Create the node: `agent_nodes["volume"] = create_volume_agent(...)` passing
   the right LLMs (`self.agent_llm` for tool calls, `self.graph_llm` for
   analysis/vision).
4. Node display name is auto-generated as `"Volume Agent"`
   (`f"{agent_type.capitalize()} Agent"`) — nothing else to do, the edge loop
   handles wiring. Do NOT hand-add edges; the loop at `graph_setup.py:67-78`
   already chains `all_agents` and connects the last one to `Decision Maker`.

## Step 4 — Feed the decision agent (`decision_agent.py`)

1. Read the report: `volume_report = state["volume_report"]`.
2. Add a numbered section to the prompt describing how to weigh it, mirroring
   the existing three sections.
3. Append the report text at the bottom where the other reports are
   interpolated.
Keep the JSON output contract untouched (`decision`, `justification`,
`risk_reward_ratio`; braces escaped as `{{ }}`).

## Step 5 — Web UI (`web_interface.py`)

1. `run_analysis()` builds `initial_state` — add any input/image your agent
   needs there.
2. `extract_analysis_results()` (~line 362) pulls reports from the final
   state — add `volume_analysis = final_state.get("volume_report", "")` and
   include it in the returned dict.
3. If the report should render in the UI, extend the results section of
   `index.html` and the `/output` demo payload.

## Step 6 — Verify

```bash
python -m py_compile agent_state.py volume_agent.py graph_setup.py decision_agent.py web_interface.py
python - <<'EOF'
from default_config import DEFAULT_CONFIG
cfg = DEFAULT_CONFIG.copy(); cfg["api_key"] = "sk-test"
from trading_graph import TradingGraph
tg = TradingGraph(config=cfg)
nodes = list(tg.graph.get_graph().nodes)
print(nodes)
assert "Volume Agent" in nodes and nodes.index("Volume Agent") < nodes.index("Decision Maker")
EOF
```

For an end-to-end run you need a real API key — see `run-quantagent`. Without
one, the graph-build assertion above is the minimum acceptable verification;
say explicitly that the LLM path was not executed.
