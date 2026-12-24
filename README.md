# NearSight — landing site

**See the rug before it pulls you.**

Standalone static copy of the NearSight landing page: hero, features, how-it-works, live-analyzer demo section, pricing, testimonials, FAQ — and smooth scroll-reveal animations throughout.

**Live:** https://nwa-ani.github.io/nearsight-site/

## About

NearSight is a read-only crypto-AI agent for NEAR NEP-141 tokens. It discovers top holders, reads the token contract over NEAR RPC, checks DexScreener liquidity, and explains a 0–100 rug-risk score with every tool step on the record. No wallet connect. No sign-up. No keys.

## Standalone adaptations

This repo is a static snapshot of `web/index.html` from the source repo, with three small patches so the page works fully when hosted without the Python server:

1. The **Offline demo** button falls back to `EMBEDDED_DEMO` — the exact payload `/api/demo` returns, generated from the bundled fixtures, so it works with no network.
2. **Analyze** tries the same-origin `/api/analyze` first, then falls back to the hosted API at https://nearsight.onrender.com (which sends `Access-Control-Allow-Origin: *`).
3. Footer API links point at the hosted backend.

## Source of truth

https://github.com/Nwa-Ani/nearsight — `web/index.html` there is the canonical page, and `agent/server.py` serves it plus the JSON API. To sync this site, copy that file over `index.html` here and re-apply the three patches above (each is marked with a `standalone-site fallback` comment).

## Run locally

```bash
python3 -m http.server 8000
# then open http://127.0.0.1:8000
```

## License

See LICENSE. Not financial advice — always DYOR.
