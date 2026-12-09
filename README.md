<p align="center">
  <a href="https://github.com/apoorvsingh090/ai-model-release-dashboard/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/apoorvsingh090/ai-model-release-dashboard/ci.yml?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <a href="https://ai-model-release-dashboard-4vupclwmdzprxwdfegdvtw.streamlit.app/"><img src="https://img.shields.io/badge/live-Streamlit-ff4b4b" alt="Live on Streamlit"></a>
</p>

# Days Since Latest AI Model Release — who is overdue?

> **Nine labs, one clock.** How many days since each flagship lab's last
> language-model release — versus how often it usually ships — US and China in one leaderboard.

> **Live demo: https://ai-model-release-dashboard-4vupclwmdzprxwdfegdvtw.streamlit.app**
> *(Streamlit Community Cloud; sleeps when idle.)*

| Release news | This dashboard |
|---|---|
| Scattered launch posts, no cadence context | **Days-since counters** vs each lab's average release cadence, with ⚠ overdue flags |
| US-only trackers | US labs (Meta · Anthropic · Google DeepMind · OpenAI · xAI) **plus** Chinese labs (DeepSeek · Qwen/Alibaba · Kimi/Moonshot · GLM/Zhipu) |
| Fixed "today" snapshot | Sidebar reference-date control — move it and every counter recomputes |
| Auto-scraped, silently wrong | Hand-curated `LABS` data with **visible vintage + staleness warning** when data ages past 14 days |

## What you'll see when you open it

- **Leaderboard cards** — days since latest release, cadence progress bar, average interval per lab
- **Release timeline** — every tracked model dot per lab against the reference date
- **All-releases table** — filterable by region, sortable longest-wait-first or freshest-first, CSV export included

## Run locally

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Deploy

Already deployed ☝️. To redeploy elsewhere, import this repo in [Streamlit Community Cloud](https://share.streamlit.io/) — main file is `streamlit_app.py`.

## Updating the data

Model data is **curated by hand, not auto-refreshed** — there is no reliable API for "latest model per lab", so `LABS` in `logic.py` is the source of truth. To add a release:

1. Edit the lab's `model` / `latest=(month, day)` / `dots` / `avg` in `LABS`, and move `DATA_VINTAGE` to today.
2. Commit + push — Streamlit Cloud redeploys automatically (that part *is* automatic).

The app shows a staleness banner once the vintage is more than 14 days old.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for data-curation rules and the PR
process; [CHANGELOG.md](CHANGELOG.md) tracks changes. By participating you
agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Use the issue templates
for bugs and feature requests.

## Security

Report tooling vulnerabilities privately via
[GitHub Security Advisories](https://github.com/apoorvsingh090/ai-model-release-dashboard/security/advisories);
see [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).
