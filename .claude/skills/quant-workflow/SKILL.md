---
name: quant-workflow
description: Default working procedure for ANY coding task in the QuantAgent repo — planning, required reading, implementation rules, and the mandatory verification loop. Use when no more specific skill (add-indicator-tool, add-analysis-agent, add-llm-provider, run-quantagent) matches the task.
---

# QuantAgent task workflow

Follow this procedure for every non-trivial change. It exists because this
codebase fails silently (dropped state keys, runtime-only LLM errors) and has
no test suite — discipline replaces tests.

## Phase 1 — Understand before editing

1. Restate the task in one sentence. If the request is ambiguous about
   behavior visible to users (UI, decision format, providers), ask; otherwise
   choose the conservative interpretation and say so.
2. Read `docs/ARCHITECTURE.md` and `docs/PITFALLS.md` (skim the section
   relevant to your task at minimum).
3. Locate ALL code touched by the change, not just the obvious file. Standard
   blast-radius checklist for this repo:
   - Does it add/rename a state key? → `agent_state.py` + every node reading it.
   - Does it touch charts? → BOTH `graph_util.py` and `static_util.py`.
   - Does it touch providers/models? → `trading_graph.py`,
     `default_config.py`, `web_interface.py` (three validation sites).
   - Does it change the decision output? → `decision_agent.py` +
     JSON parsing in `web_interface.py` (~line 390) + `index.html` rendering.
   - New import? → `requirements.txt`.
4. Write a short plan: files to change, in what order, how you will verify.
   For multi-file changes, state the plan before editing.

## Phase 2 — Implement

- Make the smallest change that fully solves the task. No drive-by refactors,
  no renaming, no "while I'm here" cleanups.
- Mimic local style: section comments (`# --- X ---`), `Annotated[...]` tool
  args, retry wrappers for LLM calls, module docstrings.
- Never delete the `HumanMessage("Begin indicator analysis.")` seed, the
  `max_iterations` loop, or the `kline_data` force-injection — they are
  Anthropic/robustness workarounds (see PITFALLS #6, #7, #10).
- When unsure how an LLM message/tool flow works, copy the working pattern
  from `indicator_agent.py` rather than inventing a new one.

## Phase 3 — Verify (mandatory, never skip)

Run, in order:

```bash
# 1. Syntax of every changed file
python -m py_compile trading_graph.py graph_setup.py agent_state.py \
    indicator_agent.py pattern_agent.py trend_agent.py decision_agent.py \
    graph_util.py static_util.py web_interface.py default_config.py

# 2. Import & graph wiring (catches missing deps, bad node names, signature errors)
python -c "from trading_graph import TradingGraph; print('imports OK')"

# 3. If deps are installed and API keys are NOT needed for your change,
#    build the graph (requires TA-Lib etc., uses placeholder keys):
python - <<'EOF'
from default_config import DEFAULT_CONFIG
cfg = DEFAULT_CONFIG.copy()
cfg["api_key"] = "sk-test"  # placeholder is fine: no LLM call happens at build time
from trading_graph import TradingGraph
tg = TradingGraph(config=cfg)
print("graph nodes:", list(tg.graph.get_graph().nodes))
EOF
```

If you changed runtime behavior (tools, charts, state flow), also run the
offline smoke test from the `run-quantagent` skill using a `benchmark/` CSV.

If a check cannot be run (e.g. TA-Lib not installable in the environment),
say so explicitly in your final report — do not imply it passed.

## Phase 4 — Self-review before finishing

Diff review checklist:
- [ ] Re-read the full diff (`git diff`). Does every hunk serve the task?
- [ ] Cross-check the diff against `docs/PITFALLS.md` — did you hit any item?
- [ ] New state keys declared in `agent_state.py`?
- [ ] `requirements.txt` updated for new imports?
- [ ] Behavior change reflected in `README.md` / `README_CN.md` if user-visible?
- [ ] No secrets, no real API keys, no leftover debug prints beyond existing style.

## Phase 5 — Report

State what changed (files + why), what you verified and how, and anything you
could NOT verify. Plain, factual, no overclaiming.
