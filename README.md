# Inveda — Local-First Live Markets, Filings, News & Docs Engine

**Inveda** is Incord's stateless, zero-search-token live knowledge engine serving real-time equities/forex/commodities, crypto, SEC EDGAR filings, **19 strictly isolated news categories**, official developer documentation, and clean URL extraction — at **$0.00 / 1,000 queries** locally.

> This public repository hosts **documentation, public issue tracking, and SHA-256 verified binary releases** for Inveda. To query Inveda from TypeScript or Python (embedded in Watchman/Inmem, standalone server, or Incord Cloud), install the official thin SDK below.

---

## Install via Official SDK

### TypeScript / Node.js (`@incordai/sdk`)
```bash
npm install @incordai/sdk
```

```ts
import { IncordClient, InvedaClient } from "@incordai/sdk";

// 1. Embedded Watchman / Inmem mode (default http://127.0.0.1:9180)
const incord = new IncordClient();
const ctx = await incord.inveda.context({
  query: "NVDA earnings",
  category: "equity",
  window: "24h",
});

// 2. Standalone Inveda server mode (http://127.0.0.1:9090)
const inveda = new InvedaClient({ mode: "standalone" });
const page = await inveda.extract("https://incord.ai/docs");
```

### Python (`incord-sdk`)
```bash
pip install incord-sdk
```

```python
from incord import IncordClient

incord = IncordClient()
ctx = incord.inveda.context(query="NVDA earnings", category="equity", window="24h")
categories = incord.inveda.categories()
```

---

## Supported Context Categories & Sources
- **Context bundles:** `auto`, `equity`, `crypto`, `macro`, `company`, `dev_docs`, `news_brief`
- **Direct domain sources:** `markets`, `crypto`, `edgar`, `news` (19 isolated categories), `docs`, `extract`
- **Freshness windows:** `1h`, `4h`, `12h`, `24h` (default), `48h`, `7d`, `30d`
- **Headless CLI config (`inveda config`)**: Configure TOML settings and bearer keys directly on headless Linux servers and CI containers.

## Links
- **Official SDK v0.2.2 (TypeScript & Python):** https://github.com/incordai/incord-sdk
- **npm:** https://www.npmjs.com/package/@incordai/sdk
- **PyPI:** https://pypi.org/project/incord-sdk/
- **Documentation:** https://incord.ai/docs
- **Benchmarks:** https://incord.ai/benchmarks · https://github.com/incordai/watchman-benchmarks
- **Watchman v1.0.8 (Desktop + Linux Headless CLI):** https://incord.ai/download
- **Security & Vulnerability Reports:** security@incord.ai
