# crypto-top10-panel

**[▶ Live demo](https://gugliermoelx.github.io/crypto-top10-panel/)**

A glanceable, dark **crypto price panel**: the top 10 cryptocurrencies by
24-hour trading volume, with the selected coin shown large — price, 24h
change, high/low, volume and a 24h sparkline. Built to be checked at a
glance on a phone (or a watch-sized viewport).

## Features

- **Top 10 by 24h quote volume**, stablecoins and leveraged tokens excluded.
- Featured coin view with a hand-drawn canvas sparkline (last 24 h,
  15-minute candles) — no chart library.
- Tap/click any coin in the list to feature it.
- **USD / EUR toggle** (EUR converted with Binance's EURUSDT rate).
- Auto-refresh every 30 seconds, with a last-updated clock.
- Responsive, dark UI; plain HTML/CSS/JS in a single file, no build step.

## Data source — no account, no API key

Prices come from Binance's public market-data mirror,
[`data-api.binance.vision`](https://data-api.binance.vision), which needs
no account or API key and is not subject to the geo-restrictions that
`api.binance.com` applies in some regions:

- `GET /api/v3/ticker/24hr` — 24h stats for all pairs (ranked client-side)
- `GET /api/v3/klines?symbol=BTCUSDT&interval=15m&limit=96` — sparkline
- `GET /api/v3/ticker/price?symbol=EURUSDT` — EUR conversion rate

The only external requests the page makes are to that API.

## Usage

Open `index.html` in a browser, or publish it free with GitHub Pages:
push this repo, then **Settings → Pages** → *Deploy from a branch* →
`main` / root. It will be live at
`https://GugliermoElx.github.io/crypto-top10-panel/`.

## Disclaimer

For information only — not financial advice. Prices can be delayed or
inaccurate; always verify before trading.

## License

MIT — see [LICENSE](LICENSE).

---

## Resumen en español

Panel oscuro y de un vistazo con las **10 criptomonedas con más volumen en
24 h** (stablecoins excluidas). La moneda seleccionada se muestra en grande
con precio, variación, máximo/mínimo, volumen y gráfico de 24 h dibujado en
canvas sin librerías. Selector USD/EUR, actualización automática cada 30 s
y diseño responsive para móvil. Usa la API pública de Binance
(`data-api.binance.vision`): sin cuenta ni clave. Solo abre `index.html` o
publícalo con GitHub Pages. No es asesoramiento financiero.
