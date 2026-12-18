# Cost and financial feasibility
18 December 2026 WIB · IDR estimates and arithmetic, not expected returns

## One-time and monthly cost
Reference conversion: [Bank Indonesia JISDOR](https://www.bi.go.id/en/statistik/informasi-kurs/jisdor/Default.aspx), 17 Dec 2026: **Rp18,448/USD**. Rate shown is a dated planning reference, not card FX or tax FX.

| Item | One-time | Monthly | Decision |
|---|---:|---:|---|
| Existing PC plus public/approved data and open source | Rp0 incremental purchase | Rp0 software/subscription | Recommended. Electricity/internet/time are separate; measure actual incremental power. No GPU. |
| Optional Linux host (2 vCPU, 2 or 4 GB RAM, 60 GB) | No provisioning charge assumed; check checkout | Rp109k–209k listed | [Biznet Gio rate sheet](https://kb.biznetgio.com/id_ID/getting-started/getting-started-neo-lite-dan-neo-lite-pro). No need now, don't purchase. |
| Optional 20 GB snapshot assumption | Rp0 assumed | Rp30k at Rp1,500/GB | Combined example Rp139k–239k before taxes/independent offsite backup. Allowed backup location and forecast restoration matter. |
| Optional CoinGecko aggregate API | Rp0 demo; annual paid plan ≈Rp6.42m prepaid | Demo Rp0; annual-equivalent Basic ≈Rp535k, monthly Basic ≈Rp646k | [Provider pricing](https://www.coingecko.com/en/api/pricing). Not local executable data; no purchase. Taxes, card FX and current limits can change. |
| Licensed venue-specific external history | Not quoted | Not quoted | Do not pay without a symbol/date sample, rights and accepted budget. |
| Developer/operator time | 60 h × assumed Rp50k/h = Rp3m illustrative opportunity cost | Your ongoing monitoring/reconciliation time | Not a vendor estimate. Power = incremental watts / 1000 × hours × tariff. |
| Funded capital | **Rp0** | **Rp0** | Use virtual Rp1m, Rp10m and Rp50m for sensitivity. Not recommendations or allocations. |

## Fee schedule uncertainty
The [INDODAX help article](https://help.indodax.com/hc/id/articles/4416646599705-Rincian-Biaya-Transaksi-di-INDODAX) and its [attached Pro fee table](https://help.indodax.com/hc/article_attachments/64674927889689) list buy/sell **maker 0.1221%/0.3321%, taker 0.2221%/0.4321%** for the IDR research scenario; Pro direct minimum Rp25k per the article, subject to exact API instrument rules. The [25 November 2026 blog announcement](https://blog.indodax.com/id_ID/informasi-biaya-bursa/) shows a [different headline table](https://blog.indodax.com/wp-content/uploads/2026/11/photo_2026-11-25_02-04-45.jpg) with taker 0.20222% buy/0.41222% sell, while its [app illustration](https://blog.indodax.com/wp-content/uploads/2026/11/Service-Fee-Regular-1.png) shows 0.57222% sell total. They are inconsistent evidence, not confirmed owner/account rates. Use help taker figures as a **paper assumption**, blog headline as alternate and higher sale illustration as stress. Obtain authoritative dated venue/account information only if separately authorized. [Pintu FAQ](https://www.pintu.co.id/en/faq/spot-trading-at-pintu-pro) fees are a different venue; do not use them for INDODAX.

Same-notional help taker round-trip sums to 0.6542% before the spread, price movement and other costs. The seller's 0.21% PPh is included in the advertised all-in example; do not add it twice. Maker is not guaranteed or free: resting orders can fail to fill and face adverse selection. Deposit, withdrawal, network fees, taxes not already included and uptime should be assessed separately if relevant.

## Worked scenarios
All results are hypothetical, not a backtest. C = Rp10,000,000 virtual cash; one full-notional round trip in a month is an arithmetic sensitivity, **not** the proposed position size, frequency or maximum loss. S = 0.10% half-spread + slippage per side assumed; buy fee f_b = .002221, sell f_s = .004321; F = Rp139,000 hosted or Rp0 incremental local. g is the underlying mid-price move.

**Net IDR = C × [(1+g) × (1−S) × (1−f_s) / ((1+S) × (1+f_b)) − 1] − F.**

| Underlying move | Local hypothetical net | Hosted hypothetical net |
|---:|---:|---:|
| −20% | −Rp2,068,100 | −Rp2,207,100 |
| −5% | −Rp580,868 | −Rp719,868 |
| 0% | −Rp85,125 | −Rp224,125 |
| +2% | +Rp113,173 | −Rp25,827 |
| +8% | +Rp708,065 | +Rp569,065 |
| No trades | Rp0 | −Rp139,000 |

Exact modeled break-even underlying move: **+0.859% local / +2.260% hosted** with the help schedule. At higher illustrative sale fee 0.57222% and same buy fee/sensitivity, **+1.001% local / +2.405% hosted**. At Rp1m/Rp10m/Rp50m fully notionally exposed for one hosted round trip, break-even on the position is about **14.878% / 2.260% / 1.139%**. A 10% position in Rp10m virtual capital that alone must cover the VPS bill has the Rp1m hurdle. Adding turnover, downside or higher fees raises required returns. No trade is a good outcome; it is not proof of edge. An unlevered spot position can lose nearly all deployed capital; risks include gaps and custodial failure. Paper losses here are simulated. No real fee, income or order occurred.

**Indicative timeline after approval:** roughly 2–4 weeks for one-pair replay and controls, 1–2 weeks for independent acceptance, then 8–12+ weeks of shadow observation if useful. Actual time depends on data rights, quality and maintainer time. V1 formal forward paper entry is downstream of qualification and separate approval. Thirty actual calendar days is an operations minimum, not enough monthly decisions to establish profitability; never shorten real observation with replay.
