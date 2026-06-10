---
name: run-quantagent
description: Install dependencies (including the native TA-Lib library), run the QuantAgent Flask app, and execute offline smoke tests using benchmark CSVs without network or API keys. Use when the task requires running, testing, debugging, or verifying QuantAgent behavior.
---

# Run & smoke-test QuantAgent

## 1. Install dependencies

TA-Lib is a **native C library**; `pip install TA-Lib` alone fails. Install
the C library first:

```bash
# Debian/Ubuntu
sudo apt-get update && sudo apt-get install -y libta-lib-dev || {
  # If the package is unavailable, build from source:
  wget https://github.com/ta-lib/ta-lib/releases/download/v0.6.4/ta-lib-0.6.4-src.tar.gz
  tar xzf ta-lib-0.6.4-src.tar.gz && cd ta-lib-0.6.4
  ./configure --prefix=/usr && make && sudo make install && cd ..
}
# macOS
# brew install ta-lib

pip install -r requirements.txt
```

If TA-Lib cannot be installed in the current environment, you can still verify
everything except indicator computation; say so explicitly in your report.

## 2. API keys (only needed for real LLM runs)

```bash
export OPENAI_API_KEY="..."      # provider "openai" (default)
export ANTHROPIC_API_KEY="..."   # provider "anthropic"
export DASHSCOPE_API_KEY="..."   # provider "qwen"
```

Graph **construction** works with placeholder keys (set
`config["api_key"] = "sk-test"`); only `graph.invoke(...)` needs a real key.

## 3. Run the web app

```bash
python web_interface.py
# Flask dev server → http://127.0.0.1:5000 (debug=True)
```

Endpoints for curl-level checks: `GET /api/assets`,
`GET /api/get-api-key-status`, `POST /api/analyze`
(`{"asset": "QQQ", "timeframe": "4h", "start_date": ..., "end_date": ...}`).
Note: `/api/analyze` fetches data from yfinance — it needs network.

## 4. Offline smoke tests (no network, no API key)

### 4a. Graph wiring

```bash
python - <<'EOF'
from default_config import DEFAULT_CONFIG
cfg = DEFAULT_CONFIG.copy(); cfg["api_key"] = "sk-test"
from trading_graph import TradingGraph
tg = TradingGraph(config=cfg)
print("nodes:", list(tg.graph.get_graph().nodes))
EOF
```

### 4b. Tools against benchmark data (needs TA-Lib, not network)

```bash
python - <<'EOF'
import pandas as pd
from graph_util import TechnicalTools
df = pd.read_csv("benchmark/qqq/QQQ_4h_3.csv")
kline = {c: df[c].astype(str).tolist() if c == "Datetime" else df[c].tolist()
         for c in ["Datetime", "Open", "High", "Low", "Close"]}
print("rsi:", TechnicalTools.compute_rsi.invoke({"kline_data": kline})["rsi"][-3:])
print("macd_hist:", TechnicalTools.compute_macd.invoke({"kline_data": kline})["macd_hist"][-3:])
img = TechnicalTools.generate_kline_image.invoke({"kline_data": kline})
print("kline image bytes(b64):", len(img["pattern_image"]))
img2 = TechnicalTools.generate_trend_image.invoke({"kline_data": kline})
print("trend image bytes(b64):", len(img2["trend_image"]))
EOF
```

Benchmark CSVs live in `benchmark/{qqq,btc,spx,nq,es,cl,dji,vix,1h}/`
(columns `Datetime,Close,High,Low,Open,Volume`, `Datetime` already in the
required `%Y-%m-%d %H:%M:%S` format).

### 4c. Full pipeline (requires a real API key)

```bash
python - <<'EOF'
import pandas as pd
from default_config import DEFAULT_CONFIG
from trading_graph import TradingGraph

cfg = DEFAULT_CONFIG.copy()           # uses env OPENAI_API_KEY
tg = TradingGraph(config=cfg)

df = pd.read_csv("benchmark/qqq/QQQ_4h_3.csv").tail(45).reset_index(drop=True)
kline = {c: df[c].astype(str).tolist() if c == "Datetime" else df[c].tolist()
         for c in ["Datetime", "Open", "High", "Low", "Close"]}
state = {"kline_data": kline, "time_frame": "4hour", "stock_name": "QQQ", "messages": []}
final = tg.graph.invoke(state)
print(final["final_trade_decision"])
EOF
```

Expected: JSON-ish output containing `"decision": "LONG"` or `"SHORT"`.
Side effects: `kline_chart.png`, `trend_graph.png`, `record.csv` appear in CWD
— don't commit them.

## 5. Cleanup

Generated artifacts to never commit: `kline_chart.png`, `trend_graph.png`,
`record.csv`, `data/`, `static/`, `__pycache__/`.
