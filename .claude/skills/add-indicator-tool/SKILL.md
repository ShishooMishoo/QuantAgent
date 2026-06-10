---
name: add-indicator-tool
description: Add a new technical indicator (TA-Lib based tool) to QuantAgent — e.g. ATR, ADX, CCI, OBV, Bollinger Bands. Covers the exact files, the output convention, and verification. Use whenever the task mentions adding/changing a technical indicator or indicator tool.
---

# Add a technical indicator tool

Adding an indicator touches exactly four places. Do them in this order.

## Step 1 — Tool function in `graph_util.py`

Add a static method to `TechnicalTools`, following the existing convention
precisely (see `compute_rsi` at `graph_util.py:320` as the template):

```python
@staticmethod
@tool
def compute_atr(
    kline_data: Annotated[
        dict,
        "Dictionary with 'High', 'Low', and 'Close' keys containing float lists.",
    ],
    period: Annotated[int, "Lookback period for ATR (default is 14)"] = 14,
) -> dict:
    """
    Compute the Average True Range (ATR) using TA-Lib.

    Args:
        kline_data (dict): Dictionary with 'High', 'Low', and 'Close' keys.
        period (int): Lookback period for ATR calculation.

    Returns:
        dict: Dictionary with key 'atr' mapping to the list of ATR values.
    """
    df = pd.DataFrame(kline_data)
    atr = talib.ATR(df["High"], df["Low"], df["Close"], timeperiod=period)
    return {"atr": atr.fillna(0).round(2).tolist()[-28:]}
```

Hard requirements:
- First arg is always `kline_data: Annotated[dict, ...]` — it is
  **force-injected** by the agent (`indicator_agent.py:63,94`); the LLM never
  supplies it.
- Output: `dict` of `{lowercase_name: values}` with
  `.fillna(0).round(2).tolist()[-28:]` (last 28 values, NaN→0, 2 decimals).
  Keep prompt size bounded — never return full-length series.
- Docstring + `Annotated` descriptions matter: they are the tool schema the
  LLM sees.

## Step 2 — Register in `indicator_agent.py`

1. Add `toolkit.compute_atr` to the `tools` list (`indicator_agent.py:20-26`).
2. Add the tool name to the system prompt sentence listing available tools
   (`indicator_agent.py:35`): `"...compute_willr, and compute_atr."`

## Step 3 — Declare state keys in `agent_state.py`

Add the output field(s) to `IndicatorAgentState` next to the other indicator
outputs (`agent_state.py:16-23`):

```python
atr: Annotated[List[float], "Average True Range values"]
```

(Strictly required only if a node returns the key into state; the indicator
agent currently passes tool results through messages, but declare it anyway —
it documents the contract and other code follows this pattern.)

## Step 4 — Optional surfaces

- If the decision prompt should weigh the new indicator, mention it in section
  "1. Technical Indicator Report" of `decision_agent.py`.
- If user-visible, update `README.md` and `README_CN.md` (both list the
  indicator set).

## Verify

```bash
python -m py_compile graph_util.py indicator_agent.py agent_state.py
python - <<'EOF'
import pandas as pd
from graph_util import TechnicalTools
df = pd.read_csv("benchmark/qqq/QQQ_4h_3.csv")
kline = {c: df[c].tolist() for c in ["Datetime", "Open", "High", "Low", "Close"] if c in df.columns}
out = TechnicalTools.compute_atr.invoke({"kline_data": kline, "period": 14})
assert len(next(iter(out.values()))) <= 28 and all(isinstance(v, float) for v in next(iter(out.values())))
print("tool OK:", {k: v[-3:] for k, v in out.items()})
EOF
```

(Adjust the CSV column intersection if the file lacks `Volume`; tools only
need OHLC + Datetime. Requires TA-Lib installed — see `run-quantagent` skill.)
