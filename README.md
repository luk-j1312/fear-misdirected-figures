# Fear, Misdirected — Figures

Code and figures for the essay **"Fear, Misdirected: A Survey of AI's Risks"** by Luke W. Jones (November 2026). The essay argues that public fear of AI is real but pointed at the wrong things: overblown about today's systems, and underweighting the cyber, concentration-of-power, and institutional risks that are coming.

## Figures

| # | What it shows | Data |
|---|---|---|
| 1 | PJM capacity auction clearing prices by delivery year, 2024/25–2027/28 | PJM Base Residual Auction reports |
| 2 | Two-day market reactions to major AI headlines: Nasdaq returns and Nvidia abnormal returns (market model vs. S&P 500) | Yahoo Finance via `yfinance`; author's calculations |
| 3 | Indeed software-development job postings vs. all postings (Feb 1, 2020 = 100) | Indeed Hiring Lab via FRED (`IHLIDXUSTPSOFTDEVE`) |
| 4 | China's AI capital spending and frontier-model revenue as a share of the US | Rhodium Group, "Examining China's AI Financing" (2026) |
| 5 | US federal receipts by source, FY2025 | Congressional Budget Office, Monthly Budget Review |

The rendered charts are in [`figures/`](figures/).

## Reproducing

```bash
pip install -r requirements.txt
jupyter lab
```

Then open `figures.ipynb` and run all cells. Market data is pulled live from Yahoo Finance, so later downloads can differ slightly from the published figures.

## License

Code is released under the MIT License. Underlying data belong to their respective sources.
