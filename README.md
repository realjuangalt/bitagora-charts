# BitAgora Charts

Static HTML: open [`index.html`](index.html) locally or enable **GitHub Pages** on this repository (root `/`).

- **Charts:** [`charts/index.html`](charts/index.html) — Venice vs OpenRouter list pricing visuals (Plotly).

Data pipeline for regenerating charts lives in a private workspace; this repo holds the published output only.

## Push updates (from this folder)

```bash
cd web   # path to this clone of bitagora-charts, or copy these files into your clone
git add -A && git commit -m "Update charts" && git push origin main
```

Use HTTPS with a [personal access token](https://docs.github.com/en/authentication) or SSH (`git@github.com:realjuangalt/bitagora-charts.git`) if `git push` asks for credentials.
