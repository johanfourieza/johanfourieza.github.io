---
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: "*Inflation in the long eighteenth-century Cape Colony*: online appendix[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_InflationInThe_sup_v1.pdf.


References to Sections 1–7, Tables 1–3 and Figures 1–5 point to the main paper.

# Source provenance and processing

This appendix documents the compiled workbooks, Orphan Chamber XML extractions, source and currency audits, state-space matrices, sensitivity grids, validation results, simulation protocols, and exported data files for the Cape nominal provisioning-cost reconstruction (1700–1834). File and folder names refer to the public replication package described in the data availability statement; Appendix I summarises its contents and checks.

Two digital source collections supply all empirical observations without new inspection of physical archival folios in Cape Town or The Hague:

1.  *Compiled historical commodity workbooks.* The file (with source-labelled cells in , cell formulas in , and 1,510 transcribed VOC ledger lines in ) preserves the Global Price and Income History (GPIH) compilations associated with Zwart (2013). Rather than taking the pre-aggregated silver basket sheet (), I extract 801 dated commodity-sheet cells plus ten transcribed Orphan Chamber cloth entries on the workbook’s `MOOC` sheet (1700–1834) with their recorded units, currencies, and transaction roles, and audit them for internal arithmetic, printed-source provenance, and cross-series duplication.

2.  *Orphan Chamber XML extractions.* Project auction series derive from XML transcriptions of Orphan Chamber vendu rolls (*MOOC 10*), supplying native rixdollar document-specification medians for explicit *tarwe* wheat, unqualified *koorn*, and weight-labelled pound soap, alongside the separate secondhand household-equipment and enslaved-person sale-price companions.

Four processing stages govern how these sources enter estimation:

1.  *Deterministic text and numeral parsing.* Upstream R scripts read Dutch item descriptions, dates, document identifiers, and three-column rixdollar-skilling-stuiver numerals ($P_{\text{Rd}} = \text{Rd} + \text{Sk}/8 + \text{St}/48$) from the XML files via deterministic regular-expression, unit-noun, and exception rules. Multi-item bundles sold for one combined price are excluded rather than split by assumed shares.

2.  *Upstream candidate-screening boundary.* Review directories for grain (), enslaved people (), rural property (), cattle (), vehicles (), wine (), and brandy () carry the `_sol_review` naming convention alongside a sheep-pilot script. Those directory names indicate an earlier LLM-assisted screening stage before this paper whose model identifiers, prompts, and response logs were not preserved. By contrast, (including soap) and carry no `_sol_review` label, and LLM involvement in those two folders is not established from saved files.

3.  *Internal XML reread and printed-source audit.* In the auction audit (decisions in ), Codex executed a stratified probability reread ($n = 103$) plus 10 targeted boundary and follow-up row checks outside the probability-sample denominators (113 distinct XML lot rows read) across the 1700–1834 grain and soap XML frames; in the currency audit (), questionable post-1795 compilation columns were checked against printed volumes of Theal’s *Records of the Cape Colony* (Theal 1901, 1904, 1905) and raw worksheet tabs. Neither audit constitutes a blind human manual audit or paleographic verification against original manuscripts.

4.  *Pre-estimation ledger freeze.* All 1,122 candidate rows – 661 primary consumption rows, 62 purchase-side rows, 202 broad-grain *koorn* rows, and 197 excluded rows – are frozen before estimation in (with audit deltas recorded in ). Aggregating the 661 primary rows within channel and year yields 632 channel-year cells across 69 compiled channels in .

# XML reread and exclusion ledger

Table B1 summarises the internal Codex XML reread (). Across the 1700–1834 Orphan Chamber XML frames for grain (418 retained explicit *tarwe* lots and 6,770 non-retained grain-lexicon lots) and soap (96 previously retained pound-soap lots and 625 non-retained soap-lexicon lots), a stratified probability sample of $n = 103$ lot rows was audited alongside 10 targeted boundary and follow-up rows outside the probability-sample error rates (113 distinct XML lot rows read, plus the `MOOC10/1.69` refund paragraph). Audit packets showed raw XML item text, quantities, currency columns, and surrounding lot context without pipeline dispositions, though extraction scripts had been read beforehand and packet ordering followed sampling strata.

|  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|:--:|
| Sampling frame (1700–1834 XML lots) | Frame | Prob.  | Reread | Est. error | HT error | Simultaneous 95% |
|  | lots $N_h$ | sample $n_h$ | disagr.  | total $\hat{D}_h$ | rate (%) | hypergeom. interval (%) |
| Retained explicit *tarwe* wheat lots | 418 | 37 | 0 | 0.00 | 0.00 | $[0.00,\; 45.45]$ |
| Non-retained grain-lexicon lots | 6,770 | 24 | 0 | 0.00 | 0.00 | $[0.00,\; 44.95]$ |
| Retained weight-labelled pound-soap lots | 96 | 26 | 0 | 0.00 | 0.00 | $[0.00,\; 72.92]$ |
| Non-retained soap-lexicon lots | 625 | 16 | 2 | 2.75 | 0.44 | $[0.32,\; 41.92]$ |
| Total probability sample (+10 targeted) | 7,909 | 103 | 2 | 2.75 | – | – |

Stratified XML reread sample and finite-population error bounds

*Notes:* Design-based summaries from and . Within each domain, $\hat{D}_h$ and the Horvitz–Thompson (HT) error rate weight sub-strata by inverse inclusion probabilities on the $n = 103$ probability sample only (excluding the 10 targeted rows so sample denominators are not inflated), and simultaneous 95% finite-population bounds invert exact hypergeometric tests with Bonferroni allocation across sub-strata.

In the $n = 103$ probability sample, zero disagreements occurred in retained wheat (0/37), non-retained grain (0/24), or retained soap (0/26), and two sampled non-retained soap rows (2/16; HT rate $0.44\%$ across $N_h = 625$) were lexical-parser omissions. Outside the probability-sample rate denominators, 10 targeted rows checked four monetary third-component wheat lots and three net-delivery wheat lots in `MOOC10/1.69` (all matching documented rules) plus the three remaining omitted mass-labelled soap candidates (upholding one exclusion and identifying two further omitted `lb:s` soap lots). Combining the two probability-sample detections and two targeted follow-up detections recovers four omitted pound-soap lots across two document-specification observations (): one Dutch-pound lot in `MOOC10/34.29` (`row[47]`, 1819, *9 1/2 steen zeep w:t 22 3/4 lb:* at $15\text{ Rd}$, $1.334\text{ Rd/kg}$) and three English-pound (`lb:s`) lots in `MOOC10/44.45` (`row[31]`, `row[32]`, and `row[35]`, 1830, $212$, $223$, and $150\text{ lb:s}$ at $6.5$, $6$, and $22\text{ Rd}$, median $0.0676\text{ Rd/kg}$ in a separate English-pound channel). Restoring those four lots adds two soap specification rows to the audited panel ( tests omitting them; max index difference $1.61\%$). Table B2 accounts for all 1,122 candidate rows.

| Audit disposition / exclusion category | Affected commodities | Rows |
|:---|:---|---:|
|  |  |  |
| Retained in audited primary estimation panel (sales, retail, auction, inventory, official) | All nine goods | 661 |
| Excluded from primary panel, VOC procurement () | Cotton (32), Soap (22) | 54 |
| Excluded from primary panel, government purchase () | Wheat | 8 |
| Subtotal, main-candidate rows | All nine goods | 723 |
|  |  |  |
| Unqualified *koorn* Orphan Chamber auction specification rows | Wheat (*koorn* variant) | 202 |
|  |  |  |
| MOOC-derived summary cells on commodity sheets (28 MOOC, 19 Du Plessis & Du Plessis 2012) | Wheat (19), Cotton (14), Soap (11), Butter (2), Fuel (1) | 47 |
| Export series using assumed constant valuations or non-retail unit values | Wheat (43), Beans (2) | 45 |
| Post-1824 trade/customs unit-value rows verified in Theal (1904, 1905) and workbook notes | Oil (3), Candles (2) | 5 |
| Military procurement / garrison issue candle schedule in Theal (1901, 209) | Candles (1811–1812) | 2 |
| Mixed Rds / sterling columns without cell-level flags (MOOC wheat, Theal meat) | Wheat (31), Meat (6) | 37 |
| Secondary wheat compilations with unresolved guilder parity (Du Plessis 22, Neumark 14) | Wheat | 36 |
| Raw wax entries rather than finished tallow or wax candles | Candles | 6 |
| Coconut oil entries rather than whale or lamp oil | Oil | 6 |
| Unresolved physical fuel unit in external compilation | Fuel | 2 |
| Cell-level anomalies (flour vs grain, $16\times$ scaling, subunit slips, duplicates) | Soap (4), Wheat (3), Beans (1), Butter (1), Cotton (1), Meat (1) | 11 |
| Subtotal, excluded rows | Eight goods | 197 |
| Total audited ledger rows | All nine goods | 1,122 |

Disposition and exclusion audit of the 1,122 candidate ledger rows, 1700–1834

*Notes:* Reconciles , , and . Relative to the 1,119-row pre-audit ledger, the audit adds two XML-audit soap rows (1819 and 1830) and one restored 1834 Neumark butter row ($+3$ rows), and reclassifies five post-1824 trade unit-value rows plus two 1811–1812 military candle rows to Panel C ($665 + 3 - 7 = 661$ primary rows).

Four source checks in the currency audit account for the audit revisions:

1.  *Printed Theal (1901, 1904, 1905) and workbook checks on candles and oil.* Five post-1824 cells previously retained as retail quotes are customs trade unit values: 1825 candles averaging a duty-inclusive import unit value and a St Helena re-export unit value (Theal (1904, 242, 251)), an 1827 mixed tallow/wax/sperm import return misdated to 1828 (Theal (1905, 82–83)), 1825 whale-oil export unit values averaged with their own aggregate total (Theal (1904, 247–49, 253)), 1827 whale-oil exports (Theal (1905, 94)), and an extra 1833 Blue Book oil transcription labelled exported on the compiled sheet (printed Blue Book page not accessed). Two 1811–1812 candle cells come from a 6 December 1811 commissariat return (Theal (1901, 209)) pricing military issue and contract allowances converted into sterling at a common $41\frac{1}{6}\%$ bills premium. Removing these seven rows leaves lamp oil with 29 quotes across 1700–1785 (27 VOC entries through 1772 plus two Cape Archives entries in 1784–1785, and none after 1785), candles with 23 channel-years across four channels, and Blue Books with three primary cells (1828 and 1833 sterling wheat, and 1833 silver-inverted meat).

2.  *Compiler-chain realignment on Neumark butter.* Comparing `Butter!I` with the workbook’s raw `Neumark` transcription sheet showed that twelve butter entries (1823–1834) had been shifted forward by one year from their raw-sheet dates (1822–1833), dropping 1834 ($7.8\text{d/lb} = 0.0325\text{ GBP/lb}$). Restoring 1822–1833 alignment and 1834 yields 44 retained butter rows across 40 observed years and seven channels. Because Neumark’s printed monograph was not inspected, this fix is strictly an internal compiler-chain correction.

3.  *January 1787 VOC wheat spike (`Wheat!E140`).* Row 2,312 of `VOC (various)` records 14 muids valued at 324 guilders 2 stuivers ($(324 + 2/20) / 14 = 23.15\text{ guilders/muid}$), dated January 1787 at Kaapstad from Nationaal Archief `1.04.02` inv. `6752` (*Gouda: Grootboek en journaal*, 1786–1787; cf. Zwart (2013, 42–43, fn. 65) on ship pay-ledgers), with blank folio and transaction fields. Without inspecting inv. `6752` in The Hague, its local sale versus ship-supply role remains unknown; it stays conditionally in the primary panel and is omitted in .

4.  *Orphan Chamber commodity totals.* Explicit *tarwe* wheat retains 418 lots in 92 specification rows across 49 years (1701–1831) and 78 documents; adding 914 unqualified *koorn* lots in 202 rows brings to 1,332 lots (707 total model channel-years across 71 channels). Primary pound soap retains 100 lots in 16 specification rows across 13 years (1760–1830) and 15 documents. Transcribed `MOOC`-sheet cotton cloth supplies 10 rows (three *MOOC 10* auction entries and seven *MOOC 8* inventory appraisals ending in 1822; omitted in ).

# Units and currency mechanics

Table C1 summarises all monetary and physical conversions applied in (following Zwart (2013) and National Institute of Standards and Technology (n.d.)). On the inherited GPIH benchmark worksheet (), the active cell formula prices $179\text{ kg}$ of wheat per year, whereas the printed header and Zwart (2013, Table 2) list $193.5\text{ kg}$; the reference index retains the implemented $179\text{ kg}$ quantity and tests $193.5\text{ kg}$ in Table F5.

| Domain / item | Native unit | Conversion to standard | Primary rows / variant check |
|:---|:---|:---|:---|
|  |  |  |  |
| Native / auction Rd | $1\text{ Rd} = 8\text{ Sk} = 48\text{ St}$ | $\text{Rd} + \text{Sk}/8 + \text{St}/48$ | rows (108 XML auction, 50 sheet Rd) |
| Unwound synthetic Rd | Native Rd stored as $\text{Rd} \times 2.4$ | $\div\, 2.4$ back to exact native Rd | primary wheat rows (+8 purch.); exempt from $\div 3$ |
| VOC account guilder | $1\text{ gl} = 20\text{ St} = 320\text{ P}$ | $\div\, 2.4$ guilders per Rd | rows; $\div\, 3.0$ in |
| Conditional sterling | $1\text{ GBP} = 20\text{s} = 240\text{d}$ | $\div\,\text{GBP/Rd}$ ($0.075$ from 1825) | rows, 1822–1834 (35 Neumark, 2 Blue Book) |
| Post-1824 silver cells | g fine silver per std. unit | $\div\,(104.6 \times \text{GBP/Rd}) = \div\,7.845$ | rows (28 newspaper, 1 Blue Book meat) |
|  |  |  |  |
| Wheat (179 kg) | Cape muid; imp. bushel | $86.078\text{ kg/muid}$ ($111.5\text{ L} \times 0.772$); $27.215\text{ kg/bu}$ | $193.5\text{ kg}$ displayed-quantity check in Table F5 |
| Beans (20 kg) | Cape muid (*mudde*) | $86.078\text{ kg/muid}$ ($111.5\text{ L} \times 0.772$) | Inherited muid convention |
| Meat (5 kg) | Dutch pond; Eng. lb; kg | $0.49409\text{ kg}$; $0.45359\text{ kg}$; $1.0\text{ kg}$ | Mixed cell `RDG197` excluded |
| Butter (3 kg) | Dutch pond; Eng. lb | $0.49409\text{ kg}$; $0.45359\text{ kg}$ | –1834 Neumark dates aligned |
| Soap (1.3 kg) | Dutch pond; Eng. lb; kg | $0.49409\text{ kg}$; $0.45359\text{ kg}$; $1.0\text{ kg}$ | Separate Dutch-lb and `lb:s` auction channels |
| Cotton (3 m$^2$) | Bafta piece (*stuk*) | $11.8854\text{ m}^2$ ($12.78 \times 0.93\text{ m}$) | Double pieces (*dubbele*) excluded |
| Candles (1.3 kg) | Dutch pond; Eng. lb | $0.49409\text{ kg}$; $0.45359\text{ kg}$ | Raw wax (6) and trade/army (4) excluded |
| Lamp oil (1.3 litre) | *Kan* / *mengel*; imp. gal | $1.20\text{ L}$; $4.54609\text{ L}$ | Coconut (6) and post-1824 trade (3) excluded |
| Fuel (3 MBtu) | *Vracht*; *vadem*; MBtu | $11.286\text{ MBtu}$; $20.714\text{ MBtu}$ | $1.58$ and $2.90\text{ m}^3$ at $0.14\text{ m}^3$/MBtu |

Monetary conversion rules, currency provenance counts, and physical unit conventions

*Notes:* Fixing $0.075\text{ GBP/Rd}$ from 1825 follows the inherited annual exchange schedule rather than the 1 January 1826 local effective date of Cape Ordinance No. 2 of 6 June 1825 (Swart 1953, 602–4). Because channel offsets carry proper Gaussian priors, multiplicative unit or currency constants do not cancel across disconnected channels.

Across all 1,510 transcribed VOC ledger lines, verifies that all 1,019 fractional entries satisfy $P_{\text{unit, guilder}} = (G + S/20 + P/320) / \text{quantity}$ within $10^{-6}$, showing 20-stuiver bookkeeping. Shifting conversion of a fixed guilder quote $G$ from $2.4$ to $3.0$ guilders per rixdollar multiplies its rixdollar value by $(G/3.0)/(G/2.4) = 0.80$ ($-20\%$, or $\log 0.80 = -0.2231$), whereas moving from $3.0$ to $2.4$ multiplies it by $1.25$ ($+25\%$). Because 420 of the 486 pre-1795 observations are guilder quotes, dividing pre-1795 guilders by $3.0$ rescales pre-1795 costs and the 1770s denominator almost equally, leaving pre-1795 index numbers nearly unchanged and raising post-1795 native-Rd and sterling-converted levels by up to $10.19\%$ ().

All 37 conditional sterling rows ($P_{j,t}^{\text{GBP}}$) fall in 1822–1834, comprising 35 Neumark entries across butter (13), soap (12), and candles (10) plus two Blue Book wheat entries in 1828 and 1833 (with zero fuel rows). Across those observed years, the dated GBP/Rd schedule $e_t$ ranges only from $0.0719$ to $0.0781$ ($0.075$ from 1825 onward), spanning roughly $0.08$ log points. If a compiler originally observed rixdollars $P_{j,t}^{\text{Rd, true}}$ and converted them into sterling at a fixed parity $e_0 \in \{0.075, 0.200\}$, dividing by $e_t$ gives
$$
\begin{equation}
    \log \tilde{P}_{j,t}^{\text{Rd}} = \log P_{j,t}^{\text{Rd, true}} + \log\!\left(\frac{e_0}{e_t}\right).
\end{equation}
$$
Because $e_t$ varies by only about $0.08$ log points across 1822–1834, a fixed-parity compiler conversion introduces mainly a constant level error on those late-sample series rather than a time-varying drift. Under proper $\mathcal{N}(0, \tau_\alpha^2)$ channel-offset priors, a constant level error is only partly absorbed into $\alpha_j$, so leaves the path almost unchanged whereas dividing by $0.200\text{ GBP/Rd}$ in lowers 1822/1795 to $3.17$ and raises it to $4.19$.

# Overlap network, bridges, and pass-through

Each retained row maps to a compiled model channel defined by commodity, worksheet column or auction specification, institutional role, physical unit, and – for official administrative series in the reference design – a single regime break at 1795 (`pre1795` versus `post1795`). Zwart (2013, Appendix A, p. 53, Table A1) records a secondary Asian-to-Dutch guilder accounting shift in 1769–1795 rather than a documented 1770 Cape source break, so the exploratory 1770 split appears only in and . Across the 661 primary rows, within-year aggregation yields 632 channel-years across $J = 69$ channels corresponding to 62 distinct labels (Table D1).

|           |          |          |          |       |        |         |          |             |
|:----------|---------:|---------:|---------:|------:|-------:|--------:|---------:|:-----------:|
| Commodity | Retained |    Model | Channel- | Obs.  | Market | Overlap | Isolated | Single-year |
|           |     rows | channels |    years | years |  years |  comp.  | channels |  channels   |
| Wheat     |      217 |       18 |      190 |   110 |     58 |       3 |        1 |      3      |
| Butter    |       44 |        7 |       44 |    40 |      0 |       4 |        1 |      0      |
| Beans     |      101 |        5 |      101 |    97 |      9 |       3 |        2 |      0      |
| Fuel      |       20 |        5 |       20 |    20 |      9 |       5 |        5 |      3      |
| Cotton    |       48 |       11 |       48 |    32 |      3 |       6 |        5 |      3      |
| Candles   |       23 |        4 |       23 |    23 |      0 |       4 |        4 |      1      |
| Soap      |       65 |        9 |       63 |    48 |     20 |       3 |        2 |      3      |
| Meat      |      114 |        7 |      114 |    95 |      0 |       4 |        3 |      2      |
| Oil       |       29 |        3 |       29 |    29 |      0 |       3 |        3 |      0      |
| Total     |      661 |       69 |      632 |   123 |     66 |      35 |       26 |     15      |

Channel coverage and same-commodity temporal overlap diagnostics, 1700–1834

*Notes:* Counts from . Isolated channels share zero observation years with any peer channel for the same good; single-year channels appear in one year only. Oil spans 1700–1785 only.

Table D2 lists the five channels observing prices both before and after 1795 without an administrative split. Omitting any single bridge channel leaves the 1822-to-1795 point ratio between $3.63$ and $3.78$ (reference $3.74$). Under ($J = 65$), four Cape Archives columns (two wheat, one meat, and one fuel) remain unsplit across 1795; omitting both bridging meat and fuel source columns altogether under constant offsets (, $J = 63$, $N = 627$) yields $479.2$ in 1822 (max departure $5.67\%$). Static bridge offsets still cannot absorb time-varying currency or quality drifts inside a bridging series.

|  |  |  |  |  |  |  |
|---:|:---|---:|---:|---:|---:|:--:|
| Bridge | Commodity | Last pre-1795 | First post-1795 | Raw bridge | Omit-bridge | Omit-bridge |
| ID |  | year | year | price rel.  | 1822/1795 | cond. 90% int.  |
| 1 | Butter | 1783 | 1801 | 3.00 | 3.65 | \[2.66, 5.04\] |
| 2 | Cotton | 1757 | 1822 | 3.00 | 3.63 | \[2.64, 5.13\] |
| 3 | Soap | 1783 | 1797 | 1.60 | 3.74 | \[2.76, 5.08\] |
| 4 | Soap | 1790 | 1802 | 0.84 | 3.78 | \[2.74, 5.20\] |
| 5 | Wheat | 1794 | 1802 | 1.77 | 3.68 | \[2.70, 5.33\] |

Direct cross-1795 bridge channels and leave-one-bridge-out sensitivity

*Notes:* Generated from and . Bridges: (1) Neumark Rd butter (1783 to 1801, 18-year gap), (2) transcribed `MOOC`-sheet probate cloth (1757 to 1822, 65-year gap), (3) Neumark Rd soap compilation (1783 to 1797, 14-year gap), (4) XML Dutch-pound soap auctions (1790 to 1802, 12-year gap), and (5) XML explicit *tarwe* wheat auctions (1794 to 1802, 8-year gap).

For the shared and mean-shifted post-1795 offset priors $\alpha_{\text{off}} \sim \mathcal{N}(\delta g, \tau_\alpha^2 I_J + \gamma^2 g g^\top)$, two pre-specified binary loading vectors keep all five direct 1795 bridges unloaded ($g_j = 0$). The broad map $g_{\text{all}}$ loads all 23 post-1795 non-bridging channels, corresponding to 21 distinct labels (seven post-1795 Cape Archives channels, seven Neumark columns, four newspaper series, two Blue Book columns, two Theal columns, and the 1830 English-pound soap auction channel). The narrower map $g_{\text{new}}$ loads the 16 post-1795 non-bridging channels (16 labels) whose underlying source column has no pre-1795 retained row, leaving the seven post-1795 segments of split Cape Archives official columns unloaded. Compiler-wide wedges spanning 1795 (such as the bridging Neumark butter column) or time-varying drifts inside bridges are not covered by either map. Direct same-good, same-year overlaps between loaded ($g_j = 1$) and unloaded ($g_{j'} = 0$) channels occur in four cell-pairs under $g_{\text{all}}$ and seven cell-pairs under $g_{\text{new}}$ (). Table D3 and Figure D1 report the exact finite-sample linear-smoother pass-through at fixed reference variance parameters.

|  | All post-1795 non-bridges ($g_{\text{all}}$, 23 chan.) |  | Post-1795-only columns ($g_{\text{new}}$, 16 chan.) |  |
|:---|---:|---:|---:|---:|
| 2-3(lr)4-5 Shared prior SD $\gamma$ | Uniform source wedge | True post-1795 step | Uniform source wedge | True post-1795 step |
| $\gamma = 0.00$ (reference) | 0.543 | 0.852 | 0.297 | 0.852 |
| $\gamma = 0.25$ | 0.204 | 0.680 | 0.116 | 0.795 |
| $\gamma = 0.50$ | 0.071 | 0.612 | 0.041 | 0.771 |
| $\gamma = 0.75$ | 0.034 | 0.593 | 0.020 | 0.764 |

Exact linear-smoother 1820–1824 pass-through at fixed reference variance parameters

*Notes:* Values from measure the fraction of a unit log shift entering the 1820–1824 basket relative to 1770–1779 when shifting either loaded channels ($g_j = 1$) or all post-1795 observations ($t \ge 1795$) at fixed reference variance parameters.

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Left panel plots the share of a post-1795 source wedge retained in the 1820–1824 basket against the share of a true post-1795 price step retained across shared-offset prior scales $\gamma \in \{0, 0.25, 0.50, 0.75\}$ for $g_{\text{all}}$ and $g_{\text{new}}$. Right panel plots the annual share of the shift entering the basket at $\gamma = 0$. Responses are fixed-parameter smoother properties, not empirical estimates of a historical wedge.

Analytical post-1795 source-wedge pass-through and true-step retention

# State-space matrices and likelihoods

Let $Y_t \in (\mathbb{R} \cup \{\text{NA}\})^J$ stack log nominal rixdollar prices in year $t \in \{1, \dots, 135\}$ across $J$ channels ($J = 69$ in the reference design), with capped document counts $c_{j,t} = \min(5, m_{j,t})$. Let $A$ denote the number of official channels carrying persistent AR(1) measurement states ($A = 0$ when $\sigma_{\text{ar}} = 0$; $A = 38$ across all official channels in and ). Stack the state vector of dimension $M_{\text{state}} = 10 + A + J$ ($79$ in the reference model, $117$ in the official AR(1) variants) as
$$
\begin{equation}
    \alpha_t = \begin{bmatrix} \mu_t \\ \psi_t \\ u_{\text{off},t} \\ \alpha_{\text{off},t} \end{bmatrix}, \qquad \mu_t \in \mathbb{R}^9, \quad \psi_t \in \mathbb{R}, \quad u_{\text{off},t} \in \mathbb{R}^A, \quad \alpha_{\text{off},t} \in \mathbb{R}^J,
\end{equation}
$$
ordering commodities alphabetically (Beans, Butter, Candles, Cotton, Fuel, Meat, Oil, Soap, and Wheat, so $k_W = 9$). In the linear Gaussian system of Helske (2017),
$$
\begin{align}
    Y_t &= Z \alpha_t + \varepsilon_t, & \varepsilon_t &\sim \mathcal{N}(0, H_t), \\
    \alpha_{t+1} &= T_{\text{mat}} \alpha_t + R \eta_t, & \eta_t &\sim \mathcal{N}(0, Q), \\
    \alpha_1 &\sim \mathcal{N}(a_1, P_{1,*} + \kappa P_{1,\infty}), & \kappa &\to \infty,
\end{align}
$$
the exact matrices implemented in are:

1.  *Observation matrix $Z \in \mathbb{R}^{J \times M_{\text{state}}}$.* Row $j$ sets $Z_{j, k(j)} = 1$, $Z_{j, 10} = \mathbb{I}(k(j) = k_W)$, $Z_{j, 10 + a(j)} = 1$ if $A > 0$ and channel $j$ is the $a(j)$-th official channel, $Z_{j, 10 + A + j} = 1$, and zeros elsewhere.

2.  *Observation covariance $H_t \in \mathbb{R}^{J \times J}$.* $H_t = \operatorname{diag}(\sigma_{r(1)}^2 v_{1,t} / c_{1,t}, \dots, \sigma_{r(J)}^2 v_{J,t} / c_{J,t})$, with $v_{j,t} = 1$ in the reference fit, iterative Huber-type weights capped at $25$ in , and run-length inflation on unchanged official stretches in .

3.  *Transition and disturbance matrices.* $T_{\text{mat}} = \operatorname{blockdiag}(I_9,\; 0,\; \rho I_A,\; I_J)$ with $\rho = 0.80$; $R = [I_{10+A},\; \mathbf{0}_{(10+A) \times J}]^\top$; and $Q = \operatorname{blockdiag}(Q_\mu,\; \sigma_\psi^2,\; \sigma_{\text{ar}}^2(1 - \rho^2) I_A)$ where $Q_\mu = \sigma_c^2 \mathbf{1}_9 \mathbf{1}_9^\top + \sigma_{\text{rel}}^2 I_9 + \sigma_w^2 e_{k_W} e_{k_W}^\top$.

4.  *Initial distribution.* With $a_1 = (\mathbf{0}_{10+A}^\top,\; \delta g^\top)^\top$, the exact-diffuse and proper initial covariance blocks are
    ``` math
    \begin{align}
            P_{1,\infty} &= \operatorname{blockdiag}\!\left(I_9,\; \mathbf{0}_{(1+A+J) \times (1+A+J)}\right), \\
            P_{1,*} &= \operatorname{blockdiag}\!\left(\mathbf{0}_{9 \times 9},\; \sigma_\psi^2,\; \sigma_{\text{ar}}^2 I_A,\; \tau_\alpha^2 I_J + \gamma^2 g g^\top\right).
    \end{align}
    ```
    Mean-shift inputs $\delta \in \{\pm\log 1.25, \pm\log 1.50\} = \{\pm 0.2231, \pm 0.4055\}$ act on natural log source quotes relative to latent prices, so $+\log 1.25$ and $+\log 1.50$ denote prior source factors $1.25$ ($25\%$ high) and $1.50$ ($50\%$ high), whereas $-\log 1.25$ and $-\log 1.50$ denote reciprocal factors $0.800$ ($20\%$ low) and $0.667$ ($33.3\%$ low; ).

5.  *Target commodity price map and joint draws.* $M \in \mathbb{R}^{9 \times M_{\text{state}}}$ sets $M_{k,k} = 1$ for $k = 1, \dots, 9$, $M_{k_W, 10} = 1$, and zeros on all $A$ official AR(1) states and all $J$ channel offsets, so $\theta_t = M \alpha_t$ excludes persistent official errors $u_{\text{off},t}$ and static offsets $\alpha_{\text{off}}$. Joint trajectories $\theta_t^{(s)} = M \alpha_t^{(s)}$ ($S = 1,000$) are drawn via `simulateSSM` and renormalised inside each draw: $I_t^{(s)} = 100 \times C_t^{(s)} / (\frac{1}{10}\sum_{b=1770}^{1779} C_b^{(s)})$ where $C_t^{(s)} = \sum_{k=1}^9 q_k \exp(\theta_{k,t}^{(s)})$. For the persistent-only peak diagnostic in Figure 3, realised wheat shocks $\psi_t^{(s)}$ are subtracted within the same draws without refitting.

Table E1 lists the seven maximum-likelihood variance parameters of the reference fit. Table E2 reports exact-diffuse negative log-likelihoods across all 31 specifications sharing the 632 observed cells (). Calling `KFAS::logLik(..., marginal = TRUE)` adds a $-\frac{1}{2}\log|Z^\top Z|$ term that varies with channel splitting and is invalid across split designs; standard exact-diffuse log-likelihoods define directly comparable densities across all 31 specifications sharing the observed vector $Y$ and nine-state diffuse block $P_{1,\infty}$ (including , which enters as a declared changed-weight $H_t$ stress model). Per-channel persistent official AR(1) errors (, $149.27$; , $149.96$) improve fit by more than 17 log-likelihood units relative to independent official errors ($167.04$) with the exact same data vector $Y$ and seven estimated variance parameters. Table E3 verifies numerical convergence across alternative full-sample starts, holdout warm starts, and neutral-start variant refits ($|\Delta\text{NLL}| < 6 \times 10^{-7}$).

| Parameter | Symbol | Estimate | Role in state-space system |
|:---|:---|---:|:---|
| Common nominal shock SD | $\hat{\sigma}_c$ | 0.067 | Shared annual random-walk innovation across 9 goods |
| Idiosyncratic relative-price SD | $\hat{\sigma}_{\text{rel}}$ | 0.087 | Good-specific annual random-walk innovation |
| Extra persistent wheat SD | $\hat{\sigma}_w$ | 0.005 | Extra wheat random-walk SD (at lower bound $0.005$) |
| Transitory wheat spike SD | $\hat{\sigma}_\psi$ | 0.095 | Uncorrelated annual wheat harvest/import shock |
| Auction observation noise SD | $\hat{\sigma}_{\text{auction}}$ | 0.512 | Document-median auction noise ($\div \sqrt{\min(5, m_{j,t})}$) |
| Official observation noise SD | $\hat{\sigma}_{\text{official}}$ | 0.176 | VOC and post-1795 colonial administrative entries |
| Other compiled-series noise SD | $\hat{\sigma}_{\text{other}}$ | 0.312 | Newspapers, Neumark, Theal, Blue Books, *MOOC 8* cloth |
| Channel-offset prior SD | $\tau_\alpha$ | 0.500 | Externally fixed prior scale ($\text{NLL} = 167.04$) |

Maximum-likelihood parameter estimates in the reference specification

*Notes:* Estimated by bounded L-BFGS-B exact-diffuse maximum likelihood in KFAS across 632 channel-years ($J = 69, \gamma = \delta = \sigma_{\text{ar}} = 0$).

| Specification | $\tau_\alpha$ | $\gamma$ | $\delta$ | $\sigma_{\text{ar}}$ | NLL |
|:---|---:|---:|---:|---:|---:|
| Reference reconstruction (1795 offset break, $\tau_\alpha = 0.50$) | 0.50 | 0.00 | 0.000 | 0.00 | 167.04 |
| Legacy 1770 and 1795 official breaks ($J = 81$) | 0.50 | 0.00 | 0.000 | 0.00 | 167.97 |
| 1770 official break only ($J = 77$) | 0.50 | 0.00 | 0.000 | 0.00 | 168.00 |
| Constant channel offsets ($J = 65$) | 0.50 | 0.00 | 0.000 | 0.00 | 167.03 |
| Offset prior SD $\tau_\alpha = 0.10$ | 0.10 | 0.00 | 0.000 | 0.00 | 167.51 |
| Offset prior SD $\tau_\alpha = 0.15$ | 0.15 | 0.00 | 0.000 | 0.00 | 162.15 |
| Offset prior SD $\tau_\alpha = 0.25$ | 0.25 | 0.00 | 0.000 | 0.00 | 158.53 |
| Offset prior SD $\tau_\alpha = 0.35$ | 0.35 | 0.00 | 0.000 | 0.00 | 160.39 |
| Offset prior SD $\tau_\alpha = 0.75$ | 0.75 | 0.00 | 0.000 | 0.00 | 180.21 |
| Offset prior SD $\tau_\alpha = 1.00$ | 1.00 | 0.00 | 0.000 | 0.00 | 192.51 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.25$) | 0.50 | 0.25 | 0.000 | 0.00 | 167.45 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.50$) | 0.50 | 0.50 | 0.000 | 0.00 | 167.95 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.75$) | 0.50 | 0.75 | 0.000 | 0.00 | 168.30 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.25$) | 0.50 | 0.25 | 0.000 | 0.00 | 167.51 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.50$) | 0.50 | 0.50 | 0.000 | 0.00 | 168.03 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.75$) | 0.50 | 0.75 | 0.000 | 0.00 | 168.40 |
| All post-1795 sources 25% high ($+\log 1.25$) | 0.50 | 0.00 | 0.223 | 0.00 | 167.10 |
| All post-1795 sources 20% low ($-\log 1.25$) | 0.50 | 0.00 | -0.223 | 0.00 | 168.21 |
| All post-1795 sources 50% high ($+\log 1.50$) | 0.50 | 0.00 | 0.405 | 0.00 | 168.06 |
| All post-1795 sources 33% low ($-\log 1.50$) | 0.50 | 0.00 | -0.405 | 0.00 | 170.06 |
| New post-1795 sources 25% high ($+\log 1.25$) | 0.50 | 0.00 | 0.223 | 0.00 | 167.63 |
| New post-1795 sources 20% low ($-\log 1.25$) | 0.50 | 0.00 | -0.223 | 0.00 | 167.66 |
| New post-1795 sources 50% high ($+\log 1.50$) | 0.50 | 0.00 | 0.405 | 0.00 | 169.00 |
| New post-1795 sources 33% low ($-\log 1.50$) | 0.50 | 0.00 | -0.405 | 0.00 | 169.05 |
| Independent commodity drift ($\sigma_c = 0$) | 0.50 | 0.00 | 0.000 | 0.00 | 172.66 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.15$) | 0.50 | 0.00 | 0.000 | 0.15 | 149.27 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.30$) | 0.50 | 0.00 | 0.000 | 0.30 | 149.96 |
| Stress check, flat official runs discounted | 0.50 | 0.00 | 0.000 | 0.00 | 289.02 |
| No transitory wheat state ($\sigma_\psi = 0$) | 0.50 | 0.00 | 0.000 | 0.00 | 168.58 |
| No extra wheat random walk ($\sigma_w = 0$) | 0.50 | 0.00 | 0.000 | 0.00 | 167.03 |
| Stress check, single observation SD | 0.50 | 0.00 | 0.000 | 0.00 | 227.51 |

Exact-diffuse negative log-likelihoods across specifications sharing the 632-cell panel

*Notes:* Generated from . All 31 specifications share the exact 632 channel-year log prices and nine-state diffuse block $P_{1,\infty}$, defining directly comparable exact-diffuse densities under their declared covariance structures; Row 28 (*flat official runs discounted*) is a changed-weight $H_t$ stress model that inflates observation variances on multi-year unchanged official runs.

| Diagnostic test | Target / ID | Conv.  | Neg. log-lik.  | $|\Delta\text{NLL}|$ | Max $|\Delta|$ |
|:---|:---|---:|---:|---:|---:|
|  | Reference (`start 1`) | 0 | 167.042584 | 2.80e-08 | 1.74e-05 |
|  | Reference (`start 2`) | 0 | 167.042584 | 2.70e-08 | 3.07e-05 |
|  | Holdout `1723` | 0 | 159.739941 | 3.44e-09 | 4.40e-05 |
|  | Holdout `1811` | 0 | 156.846222 | 4.92e-08 | 1.64e-05 |
|  |  | 0 | 167.027166 | 5.45e-07 | 6.27e-05 |
|  |  | 0 | 158.533408 | 8.43e-08 | 7.91e-06 |
|  |  | 0 | 149.266920 | 9.25e-08 | 1.76e-05 |
|  |  | 0 | 149.961038 | 9.55e-08 | 1.58e-05 |

Numerical optimisation checks across alternative, warm, and neutral starting vectors

*Notes:* Rows 1–4 from (Max $|\Delta|$ is max $|\Delta\hat{\theta}_{k,t}|$); rows 5–8 from (Max $|\Delta|$ is max relative index difference).

# Regime summaries, commodity paths, and variants

Table F1 reports decadal and institutional-regime summaries for the reference reconstruction. Figure F1 plots the nine smoothed commodity log paths alongside offset-adjusted quotes, Figure F2 plots the additive fixed-quantity cost stack, and Figure F3 shows annual percentage departures from the reference path across all 43 declared structural variants. Table F2 reports benchmark levels and joint trajectory inference for focal variants, Tables F3 and F4 report all 43 variants in full, and Tables F5 and F6 cover basket formulas, silver comparators, market-reference weights, durable allocations, and the matched-unit GPIH accounting comparison.

|  |  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Period | Years / | Mean | Mean | Compound | Zero-quote | Dated | Market |
|  | changes | index | infl. (%) | (%) | years | level wt | $\Delta$ wt |
| *Panel A: Decadal summaries (decade start year; 1770–1779 mean = 100.0)* |  |  |  |  |  |  |  |
| 1700 | 10 / 9 | 143.3 | 0.32 | 0.25 | 0 | 0.602 | 0.000 |
| 1710 | 10 / 10 | 138.6 | 0.11 | 0.04 | 0 | 0.454 | 0.000 |
| 1720 | 10 / 10 | 141.9 | -0.79 | -0.83 | 0 | 0.568 | 0.149 |
| 1730 | 10 / 10 | 130.7 | 0.23 | 0.22 | 0 | 0.621 | 0.249 |
| 1740 | 10 / 10 | 114.2 | -2.17 | -2.34 | 0 | 0.617 | 0.249 |
| 1750 | 10 / 10 | 109.4 | 0.50 | 0.45 | 0 | 0.691 | 0.149 |
| 1760 | 10 / 10 | 114.7 | -0.03 | -0.04 | 0 | 0.772 | 0.050 |
| 1770 | 10 / 10 | 100.0 | -0.89 | -0.92 | 0 | 0.694 | 0.050 |
| 1780 | 10 / 10 | 113.5 | 2.20 | 1.39 | 0 | 0.695 | 0.054 |
| 1790 | 10 / 10 | 129.6 | 4.07 | 3.96 | 2 | 0.595 | 0.149 |
| 1800 | 10 / 10 | 222.6 | 4.57 | 4.54 | 5 | 0.200 | 0.000 |
| 1810 | 10 / 10 | 352.2 | 4.88 | 4.84 | 5 | 0.159 | 0.000 |
| 1820 | 10 / 10 | 395.4 | 0.16 | -0.98 | 0 | 0.732 | 0.263 |
| 1830 | 5 / 5 | 344.7 | -3.89 | -3.92 | 0 | 0.902 | 0.710 |
| *Panel B: Institutional regime windows and full sample* |  |  |  |  |  |  |  |
| 1700–1769 | 70 / 69 | 127.5 | -0.27 | -0.34 | 0 | 0.618 | 0.123 |
| 1770–1794 | 25 / 25 | 108.4 | 0.64 | 0.29 | 0 | 0.706 | 0.101 |
| 1795–1824 | 30 / 30 | 282.9 | 4.45 | 4.05 | 12 | 0.297 | 0.000 |
| 1825–1834 | 10 / 10 | 366.0 | -1.89 | -2.10 | 0 | 0.868 | 0.618 |
| 1700–1834 | 135 / 134 | 176.2 | 0.83 | 0.61 | 12 | 0.582 | 0.128 |

Decadal and regime-window summaries of the reference provisioning-cost index

*Notes:* Mean index and mean inflation are arithmetic averages of $I_t$ and $\pi_t$; compound (%) is the geometric annualised rate across annual changes in the window (1830 = 1830–1834). Mean flat-official change weight shares in Panel B are 0.399 (1700–1769), 0.192 (1770–1794), 0.000 (1795–1824), 0.000 (1825–1834), and 0.241 (1700–1834).

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Nine rows on a common log scale, each centred at that good’s 1770–1779 mean log state (row label gives 1770s weight; scale bar marks a doubling; dashed vertical separates 1794 and 1795). Lines and ribbons show fitted paths and pointwise conditional 90% bands relative to that fixed reference (not intervals for change since the 1770s). Points show model-adjusted quotes ($y_{j,t} - \hat{\alpha}_j$) by source class, not raw prices in a common unit; bottom strips mark years with any quote by highest evidence class.

Fitted commodity log paths and offset-adjusted quotes across nine goods, 1700–1834

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Stacked bands group $100 \times q_k \exp(\hat{\theta}_{k,t}) / \bar{C}_{1770\text{s}}$ into wheat, other food, and non-food, summing to the reference point index (no intervals shown). Band heights reflect fixed physical quantities and estimated prices rather than observed household expenditure shares.

Stacked fixed-quantity cost components of the reference point index, 1700–1834

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* One row per declared variant across five assumption groups (identification, measurement, currency, source, and stress). Tile colour shows deterministic point percentage departure from the reference reconstruction (not intervals) and saturates at $\pm 25\%$, although the largest single-year departure reaches $52.2\%$. Source-mean labels denote prior quote-level factors ($+\log 1.25$ is 25% high, $-\log 1.25$ is 20% low, $+\log 1.50$ is 50% high, and $-\log 1.50$ is 33% low).

Annual percentage departures from the reference path across all 43 variants

| *Panel A: Benchmark point index levels across focal specifications (1770–1779 mean = 100)* |  |  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Specification | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 | Max $|\Delta\%|$ |
| Reference reconstruction (1795 offset break, $\tau_\alpha = 0.50$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.4 | 469.5 | 314.5 | 0.0 |
| Constant channel offsets ($J = 65$) | 137.0 | 154.8 | 122.3 | 167.3 | 390.6 | 425.8 | 298.1 | 10.6 |
| Offset prior SD $\tau_\alpha = 0.25$ | 135.4 | 157.0 | 128.6 | 183.2 | 477.5 | 521.1 | 343.7 | 11.1 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.50$) | 138.3 | 157.8 | 123.6 | 176.0 | 412.0 | 445.4 | 299.8 | 5.1 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.50$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.3 | 469.3 | 314.3 | 0.1 |
| All post-1795 sources 50% high ($+\log 1.50$) | 138.0 | 155.1 | 117.7 | 158.6 | 342.0 | 367.0 | 252.2 | 21.8 |
| All post-1795 sources 33% low ($-\log 1.50$) | 138.5 | 162.3 | 134.5 | 208.9 | 553.2 | 605.4 | 396.1 | 29.0 |
| Independent commodity drift ($\sigma_c = 0$) | 131.1 | 146.8 | 123.4 | 155.8 | 350.7 | 377.4 | 283.0 | 19.9 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.30$) | 144.2 | 164.6 | 128.9 | 189.3 | 423.2 | 481.4 | 307.5 | 13.9 |
| Conditional sterling quotes excluded (37 rows) | 138.4 | 165.6 | 123.9 | 203.4 | 483.4 | 518.9 | 313.5 | 18.0 |
| 1787 Gouda wheat entry excluded | 138.7 | 116.2 | 121.9 | 174.1 | 406.8 | 434.3 | 312.3 | 26.6 |

Focal structural benchmark levels and joint conditional path inference

| *Panel B: Joint conditional inference on 1822/1795 and post-1795 peak timing (1,000 draws each)* |  |  |  |  |  |
|:---|---:|:--:|---:|:--:|---:|
| Specification | 1822/1795 | Cond. 90% int.  | $P(>3)$ | Peak 5–95% | $P(\text{peak} < 1825)$ |
| Reference reconstruction (1795 offset break, $\tau_\alpha = 0.50$) | 3.74 | \[2.71, 5.29\] | 0.879 | 1815–1829 | 0.807 |
| Constant channel offsets ($J = 65$) | 3.48 | \[2.51, 4.73\] | 0.788 | 1816–1830 | 0.712 |
| Offset prior SD $\tau_\alpha = 0.25$ | 4.05 | \[3.13, 5.19\] | 0.972 | 1817–1829 | 0.838 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.50$) | 3.60 | \[2.58, 5.11\] | 0.836 | 1816–1830 | 0.799 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.50$) | 3.74 | \[2.75, 5.09\] | 0.891 | 1815–1830 | 0.822 |
| All post-1795 sources 50% high ($+\log 1.50$) | 3.12 | \[2.31, 4.33\] | 0.586 | 1814–1830 | 0.777 |
| All post-1795 sources 33% low ($-\log 1.50$) | 4.50 | \[3.30, 6.33\] | 0.984 | 1816–1829 | 0.824 |
| Independent commodity drift ($\sigma_c = 0$) | 3.06 | \[2.25, 4.17\] | 0.519 | 1816–1831 | 0.604 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.30$) | 3.73 | \[2.67, 5.07\] | 0.857 | 1816–1829 | 0.791 |
| Conditional sterling quotes excluded (37 rows) | 4.19 | \[3.04, 6.08\] | 0.960 | 1814–1826 | 0.775 |
| Conditional sterling quotes at fixed 0.200 GBP/Rd | 3.17 | \[2.30, 4.32\] | 0.639 | 1814–1829 | 0.822 |
| 1787 Gouda wheat entry excluded | 3.56 | \[2.58, 4.92\] | 0.814 | 1815–1830 | 0.792 |

Focal structural benchmark levels and joint conditional path inference

*Notes:* Panel B peak columns come from over the post-1795 window (1795–1834); full-sample (1700–1834) and post-1795 peak distributions for all 44 specifications appear in (identical across windows for all 12 rows shown here, differing slightly only under , where $P(\text{peak} < 1825)$ is 0.870 on 1700–1834 versus 0.866 on 1795–1834). Each row represents a separate conditional specification rather than a component of a pooled distribution.

| Specification | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 | Max $|\Delta\%|$ |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |  |  |  |
| Specification | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 | Max $|\Delta\%|$ |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
| Reference reconstruction (1795 offset break, $\tau_\alpha = 0.50$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.4 | 469.5 | 314.5 | 0.0 |
| Legacy 1770 and 1795 official breaks ($J = 81$) | 139.1 | 158.9 | 126.5 | 180.7 | 430.6 | 467.0 | 314.4 | 2.7 |
| official break only ($J = 77$) | 136.4 | 155.5 | 123.7 | 167.2 | 387.0 | 422.5 | 298.1 | 11.6 |
| Constant channel offsets ($J = 65$) | 137.0 | 154.8 | 122.3 | 167.3 | 390.6 | 425.8 | 298.1 | 10.6 |
| Offset prior SD $\tau_\alpha = 0.10$ | 133.4 | 152.7 | 129.7 | 181.0 | 503.6 | 555.9 | 352.6 | 21.7 |
| Offset prior SD $\tau_\alpha = 0.15$ | 133.9 | 154.8 | 130.0 | 182.5 | 496.9 | 545.9 | 352.7 | 17.8 |
| Offset prior SD $\tau_\alpha = 0.25$ | 135.4 | 157.0 | 128.6 | 183.2 | 477.5 | 521.1 | 343.7 | 11.1 |
| Offset prior SD $\tau_\alpha = 0.35$ | 136.8 | 157.8 | 127.0 | 182.6 | 458.1 | 497.9 | 331.4 | 6.0 |
| Offset prior SD $\tau_\alpha = 0.75$ | 139.9 | 159.1 | 124.1 | 178.7 | 405.6 | 438.2 | 295.2 | 6.6 |
| Offset prior SD $\tau_\alpha = 1.00$ | 140.7 | 159.4 | 123.5 | 177.0 | 389.2 | 420.1 | 283.7 | 10.5 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.25$) | 138.4 | 158.0 | 124.1 | 177.5 | 418.1 | 452.3 | 304.0 | 3.7 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.50$) | 138.3 | 157.8 | 123.6 | 176.0 | 412.0 | 445.4 | 299.8 | 5.1 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.75$) | 138.3 | 157.8 | 123.5 | 175.5 | 410.3 | 443.4 | 298.6 | 5.5 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.25$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.3 | 469.4 | 314.3 | 0.1 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.50$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.3 | 469.3 | 314.3 | 0.1 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.75$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.3 | 469.3 | 314.2 | 0.1 |
| All post-1795 sources 25% high ($+\log 1.25$) | 138.2 | 156.6 | 121.0 | 168.1 | 380.1 | 409.6 | 278.2 | 12.8 |
| All post-1795 sources 20% low ($-\log 1.25$) | 138.5 | 160.5 | 130.2 | 195.7 | 495.2 | 539.4 | 356.6 | 14.9 |
| All post-1795 sources 50% high ($+\log 1.50$) | 138.0 | 155.1 | 117.7 | 158.6 | 342.0 | 367.0 | 252.2 | 21.8 |
| All post-1795 sources 33% low ($-\log 1.50$) | 138.5 | 162.3 | 134.5 | 208.9 | 553.2 | 605.4 | 396.1 | 29.0 |
| New post-1795 sources 25% high ($+\log 1.25$) | 138.1 | 158.1 | 123.7 | 173.1 | 406.1 | 437.1 | 289.1 | 8.2 |
| New post-1795 sources 20% low ($-\log 1.25$) | 138.7 | 158.9 | 127.2 | 189.8 | 463.5 | 505.7 | 343.2 | 9.3 |
| New post-1795 sources 50% high ($+\log 1.50$) | 137.8 | 158.0 | 122.5 | 167.1 | 385.7 | 413.2 | 270.4 | 14.3 |
| New post-1795 sources 33% low ($-\log 1.50$) | 138.8 | 159.3 | 128.7 | 197.6 | 490.7 | 538.7 | 369.4 | 17.9 |
| Independent commodity drift ($\sigma_c = 0$) | 131.1 | 146.8 | 123.4 | 155.8 | 350.7 | 377.4 | 283.0 | 19.9 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.15$) | 141.0 | 168.0 | 125.6 | 182.9 | 436.5 | 484.6 | 311.9 | 6.2 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.30$) | 144.2 | 164.6 | 128.9 | 189.3 | 423.2 | 481.4 | 307.5 | 13.9 |
| Stress check, flat official runs discounted | 130.2 | 212.4 | 124.8 | 194.7 | 513.2 | 567.9 | 318.6 | 34.1 |
| Stress check, first year of official runs only | 134.6 | 162.7 | 132.3 | 189.6 | 445.5 | 488.3 | 309.1 | 16.1 |
| Constant offsets, meat and fuel bridges omitted ($J = 63$) | 137.6 | 158.8 | 123.5 | 185.5 | 451.3 | 479.2 | 320.5 | 5.7 |
| Pre-1795 guilder quotes at 3.0 per Rd | 138.8 | 160.1 | 125.2 | 190.1 | 476.0 | 517.3 | 342.8 | 10.2 |
| Conditional sterling quotes excluded (37 rows) | 138.4 | 165.6 | 123.9 | 203.4 | 483.4 | 518.9 | 313.5 | 18.0 |
| Conditional sterling quotes at fixed 0.075 GBP/Rd | 138.4 | 158.4 | 125.4 | 180.9 | 432.3 | 467.8 | 314.6 | 0.3 |
| Conditional sterling quotes at fixed 0.200 GBP/Rd | 138.9 | 157.8 | 126.0 | 176.5 | 375.6 | 399.6 | 264.2 | 17.2 |
| Gouda wheat entry excluded | 138.7 | 116.2 | 121.9 | 174.1 | 406.8 | 434.3 | 312.3 | 26.6 |
| Audit-recovered soap auction rows excluded | 138.0 | 158.7 | 125.4 | 181.0 | 428.0 | 466.8 | 314.2 | 1.6 |
| Pre-audit input panel under 1795 break | 138.1 | 158.9 | 125.0 | 178.0 | 425.9 | 470.6 | 314.4 | 7.3 |
| Wheat broadened to include unqualified *koorn* | 140.6 | 159.8 | 122.5 | 187.9 | 469.7 | 552.9 | 312.5 | 17.8 |
| Transcribed *MOOC 8* cloth appraisals excluded | 138.9 | 158.2 | 125.5 | 178.5 | 421.9 | 455.3 | 308.2 | 3.2 |
| Stress check, official sources excluded | 163.6 | 100.4 | 124.7 | 195.9 | 343.5 | 373.4 | 255.9 | 47.2 |
| No transitory wheat state ($\sigma_\psi = 0$) | 140.1 | 144.6 | 125.2 | 183.1 | 424.5 | 450.9 | 322.5 | 9.0 |
| Huber-reweighted auction variance | 138.9 | 158.1 | 125.7 | 181.1 | 444.4 | 480.2 | 322.8 | 4.7 |
| No extra wheat random walk ($\sigma_w = 0$) | 138.4 | 158.5 | 125.4 | 181.1 | 433.3 | 469.4 | 314.5 | 0.0 |
| Stress check, single observation SD | 144.2 | 158.8 | 127.1 | 184.5 | 475.9 | 515.1 | 303.9 | 52.2 |

Benchmark point index levels across all 43 structural specifications (1770–1779 = 100)

|  |  |  |  |  |  |  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Specification | $J$ | $N$ | $\hat{\sigma}_c$ | $\hat{\sigma}_{\text{rel}}$ | $\hat{\sigma}_\psi$ | $\hat{\sigma}_{\text{auc}}$ | $\hat{\sigma}_{\text{off}}$ | $\hat{\sigma}_{\text{oth}}$ | NLL | Max | Max | 1820s |
|  |  |  |  |  |  |  |  |  |  | $|\Delta\%|$ | $|\Delta\pi|$ | mean |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
| Specification | $J$ | $N$ | $\hat{\sigma}_c$ | $\hat{\sigma}_{\text{rel}}$ | $\hat{\sigma}_\psi$ | $\hat{\sigma}_{\text{auc}}$ | $\hat{\sigma}_{\text{off}}$ | $\hat{\sigma}_{\text{oth}}$ | NLL | Max | Max | 1820s |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
| Reference reconstruction (1795 offset break, $\tau_\alpha = 0.50$) | 69 | 632 | 0.067 | 0.087 | 0.095 | 0.512 | 0.176 | 0.312 | 167.04 | 0.00 | 0.00 | 395.4 |
| Legacy 1770 and 1795 official breaks ($J = 81$) | 81 | 632 | 0.066 | 0.081 | 0.100 | 0.510 | 0.176 | 0.312 | 167.97 | 2.68 | 2.50 | 393.5 |
| official break only ($J = 77$) | 77 | 632 | 0.056 | 0.084 | 0.098 | 0.509 | 0.177 | 0.319 | 168.00 | 11.59 | 3.50 | 361.1 |
| Constant channel offsets ($J = 65$) | 65 | 632 | 0.057 | 0.090 | 0.094 | 0.510 | 0.177 | 0.318 | 167.03 | 10.63 | 3.37 | 363.4 |
| Offset prior SD $\tau_\alpha = 0.10$ | 69 | 632 | 0.063 | 0.091 | 0.083 | 0.555 | 0.189 | 0.326 | 167.51 | 21.69 | 9.88 | 465.1 |
| Offset prior SD $\tau_\alpha = 0.15$ | 69 | 632 | 0.063 | 0.090 | 0.087 | 0.545 | 0.183 | 0.321 | 162.15 | 17.79 | 7.20 | 457.3 |
| Offset prior SD $\tau_\alpha = 0.25$ | 69 | 632 | 0.065 | 0.089 | 0.092 | 0.531 | 0.178 | 0.314 | 158.53 | 11.07 | 3.34 | 437.3 |
| Offset prior SD $\tau_\alpha = 0.35$ | 69 | 632 | 0.067 | 0.088 | 0.094 | 0.521 | 0.177 | 0.312 | 160.39 | 6.05 | 1.39 | 418.5 |
| Offset prior SD $\tau_\alpha = 0.75$ | 69 | 632 | 0.068 | 0.087 | 0.096 | 0.508 | 0.176 | 0.312 | 180.21 | 6.65 | 1.03 | 370.0 |
| Offset prior SD $\tau_\alpha = 1.00$ | 69 | 632 | 0.068 | 0.088 | 0.096 | 0.509 | 0.176 | 0.313 | 192.51 | 10.51 | 1.55 | 355.1 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.25$) | 69 | 632 | 0.066 | 0.087 | 0.095 | 0.512 | 0.176 | 0.313 | 167.45 | 3.66 | 0.79 | 381.4 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.50$) | 69 | 632 | 0.066 | 0.088 | 0.095 | 0.512 | 0.176 | 0.313 | 167.95 | 5.13 | 1.11 | 375.7 |
| Shared post-1795 offset factor (all post-1795, $\gamma = 0.75$) | 69 | 632 | 0.066 | 0.088 | 0.096 | 0.512 | 0.176 | 0.313 | 168.30 | 5.54 | 1.20 | 374.1 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.25$) | 69 | 632 | 0.068 | 0.087 | 0.095 | 0.512 | 0.176 | 0.312 | 167.51 | 0.06 | 0.03 | 395.3 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.50$) | 69 | 632 | 0.068 | 0.087 | 0.095 | 0.512 | 0.176 | 0.312 | 168.03 | 0.08 | 0.04 | 395.2 |
| Shared new-source offset factor (post-1795-only cols., $\gamma = 0.75$) | 69 | 632 | 0.068 | 0.087 | 0.095 | 0.512 | 0.176 | 0.312 | 168.40 | 0.09 | 0.05 | 395.2 |
| All post-1795 sources 25% high ($+\log 1.25$) | 69 | 632 | 0.063 | 0.088 | 0.096 | 0.511 | 0.176 | 0.315 | 167.10 | 12.76 | 2.74 | 346.5 |
| All post-1795 sources 20% low ($-\log 1.25$) | 69 | 632 | 0.072 | 0.087 | 0.095 | 0.514 | 0.176 | 0.308 | 168.21 | 14.90 | 3.09 | 452.3 |
| All post-1795 sources 50% high ($+\log 1.50$) | 69 | 632 | 0.059 | 0.088 | 0.096 | 0.512 | 0.177 | 0.319 | 168.06 | 21.83 | 4.76 | 311.6 |
| All post-1795 sources 33% low ($-\log 1.50$) | 69 | 632 | 0.076 | 0.087 | 0.095 | 0.518 | 0.175 | 0.306 | 170.06 | 28.96 | 5.92 | 505.6 |
| New post-1795 sources 25% high ($+\log 1.25$) | 69 | 632 | 0.064 | 0.088 | 0.096 | 0.511 | 0.176 | 0.314 | 167.63 | 8.24 | 1.19 | 366.5 |
| New post-1795 sources 20% low ($-\log 1.25$) | 69 | 632 | 0.071 | 0.087 | 0.094 | 0.513 | 0.176 | 0.310 | 167.66 | 9.33 | 1.27 | 427.9 |
| New post-1795 sources 50% high ($+\log 1.50$) | 69 | 632 | 0.062 | 0.089 | 0.097 | 0.511 | 0.176 | 0.316 | 169.00 | 14.28 | 2.11 | 345.2 |
| New post-1795 sources 33% low ($-\log 1.50$) | 69 | 632 | 0.073 | 0.086 | 0.094 | 0.515 | 0.176 | 0.309 | 169.05 | 17.90 | 2.36 | 457.5 |
| Independent commodity drift ($\sigma_c = 0$) | 69 | 632 | 0.000 | 0.105 | 0.098 | 0.506 | 0.175 | 0.330 | 172.66 | 19.92 | 8.77 | 327.1 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.15$) | 69 | 632 | 0.070 | 0.079 | 0.117 | 0.507 | 0.131 | 0.311 | 149.27 | 6.18 | 12.97 | 394.9 |
| Persistent official AR(1) error ($\sigma_{\text{ar}} = 0.30$) | 69 | 632 | 0.075 | 0.065 | 0.121 | 0.508 | 0.047 | 0.311 | 149.96 | 13.92 | 18.44 | 391.6 |
| Stress check, flat official runs discounted | 69 | 632 | 0.103 | 0.115 | 0.165 | 0.499 | 0.134 | 0.294 | 289.02 | 34.06 | 36.60 | 435.2 |
| Stress check, first year of official runs only | 69 | 479 | 0.071 | 0.076 | 0.166 | 0.493 | 0.226 | 0.312 | 220.03 | 16.12 | 17.02 | 403.7 |
| Constant offsets, meat and fuel bridges omitted ($J = 63$) | 63 | 627 | 0.071 | 0.087 | 0.093 | 0.513 | 0.175 | 0.310 | 159.81 | 5.67 | 1.62 | 403.0 |
| Pre-1795 guilder quotes at 3.0 per Rd | 69 | 632 | 0.072 | 0.087 | 0.095 | 0.512 | 0.176 | 0.309 | 168.85 | 10.19 | 1.78 | 434.0 |
| Conditional sterling quotes excluded (37 rows) | 65 | 595 | 0.083 | 0.090 | 0.097 | 0.520 | 0.173 | 0.197 | 137.98 | 17.97 | 16.08 | 433.7 |
| Conditional sterling quotes at fixed 0.075 GBP/Rd | 69 | 632 | 0.067 | 0.087 | 0.096 | 0.512 | 0.176 | 0.312 | 167.14 | 0.35 | 0.29 | 394.9 |
| Conditional sterling quotes at fixed 0.200 GBP/Rd | 69 | 632 | 0.061 | 0.090 | 0.098 | 0.507 | 0.176 | 0.316 | 170.20 | 17.18 | 2.74 | 335.1 |
| Gouda wheat entry excluded | 69 | 631 | 0.061 | 0.087 | 0.047 | 0.514 | 0.172 | 0.316 | 151.82 | 26.64 | 24.36 | 380.5 |
| Audit-recovered soap auction rows excluded | 68 | 630 | 0.068 | 0.087 | 0.096 | 0.499 | 0.176 | 0.311 | 161.53 | 1.61 | 0.65 | 393.9 |
| Pre-audit input panel under 1795 break | 71 | 636 | 0.067 | 0.087 | 0.097 | 0.498 | 0.176 | 0.317 | 167.71 | 7.27 | 2.11 | 401.8 |
| Wheat broadened to include unqualified *koorn* | 71 | 707 | 0.067 | 0.088 | 0.096 | 0.559 | 0.177 | 0.308 | 215.48 | 17.76 | 11.01 | 438.8 |
| Transcribed *MOOC 8* cloth appraisals excluded | 65 | 625 | 0.065 | 0.088 | 0.096 | 0.511 | 0.176 | 0.317 | 162.84 | 3.17 | 0.97 | 384.7 |
| Stress check, official sources excluded | 31 | 185 | 0.109 | 0.005 | 0.005 | 0.515 | 0.176 | 0.305 | 121.64 | 47.19 | 33.12 | 339.7 |
| No transitory wheat state ($\sigma_\psi = 0$) | 69 | 632 | 0.071 | 0.088 | 0.000 | 0.520 | 0.181 | 0.312 | 168.58 | 8.97 | 15.85 | 397.7 |
| Huber-reweighted auction variance | 69 | 632 | 0.068 | 0.088 | 0.094 | 0.409 | 0.175 | 0.313 | 154.34 | 4.65 | 3.03 | 404.4 |
| No extra wheat random walk ($\sigma_w = 0$) | 69 | 632 | 0.067 | 0.087 | 0.095 | 0.512 | 0.176 | 0.312 | 167.03 | 0.02 | 0.01 | 395.4 |
| Stress check, single observation SD | 69 | 632 | 0.072 | 0.077 | 0.186 | 0.251 | 0.251 | 0.251 | 227.51 | 52.19 | 38.73 | 420.8 |

Parameter estimates, channel dimensions, and divergence diagnostics across all 43 structural variants

| *Panel A: Basket quantity, formula, and market-calibration variants (1770–1779 = 100)* |  |  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Specification | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 | Max $|\Delta\%|$ |
| Displayed 193.5 kg wheat basket | 138.1 | 159.8 | 125.4 | 181.4 | 439.2 | 476.1 | 318.3 | 1.5 |
| Fixed-1770s-share geometric index | 124.5 | 153.7 | 124.5 | 179.6 | 403.1 | 431.9 | 294.4 | 10.1 |
| Partial 1770s market-reference weights | 139.3 | 154.1 | 125.5 | 180.2 | 414.8 | 448.2 | 302.3 | 4.9 |

Basket-formula variants, silver comparators, market weights, and durable allocations

| *Panel B: Silver-gramme accounting comparators and durable replacement allocations* |  |  |  |  |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Series or allocation (each 1770–1779 = 100) | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 |
| Silver grammes (pre-1795 Rd = 2.4 guilders) | 110.7 | 158.5 | 121.1 | 159.7 | 172.0 | 153.0 | 107.0 |
| Silver grammes (pre-1795 Rd = 3.0 guilders) | 110.7 | 158.5 | 96.9 | 127.8 | 137.6 | 122.4 | 85.6 |
| 5% equipment + 95% provisioning (log-linear) | 136.4 | 156.0 | 125.2 | 182.1 | 428.8 | 456.6 | 309.1 |
| 5% equipment + 95% provisioning (spline df 12) | 136.3 | 156.5 | 125.6 | 180.4 | 423.6 | 457.3 | 307.9 |
| 10% equipment + 90% provisioning (log-linear) | 134.3 | 153.5 | 125.0 | 183.1 | 424.3 | 443.7 | 303.7 |
| 10% equipment + 90% provisioning (spline df 12) | 134.3 | 154.5 | 125.9 | 179.7 | 413.9 | 445.2 | 301.3 |
| 20% equipment + 80% provisioning (log-linear) | 130.2 | 148.6 | 124.5 | 185.1 | 415.2 | 417.9 | 292.9 |
| 20% equipment + 80% provisioning (spline df 12) | 130.2 | 150.5 | 126.3 | 178.4 | 394.4 | 420.9 | 288.1 |

Basket-formula variants, silver comparators, market weights, and durable allocations

| *Panel C: Partial 1770s market-reference weight calibration by commodity* |  |  |  |  |  |  |  |
|:---|---:|:---|---:|:--:|:--:|---:|---:|
| Commodity | Qty | Unit | Ref. 1770s wt | Calibrated | 1770s mkt yrs / chan.  | Log mkt adj.  | Calibrated wt |
| Wheat | 179.0 | kg | 0.4975 | Yes | 3 / 1 | $-0.251$ | 0.4351 |
| Beans | 20.0 | kg | 0.0986 | No | – / – | $+0.000$ | 0.1109 |
| Meat | 5.0 | kg | 0.0205 | No | – / – | $+0.000$ | 0.0231 |
| Butter | 3.0 | kg | 0.1183 | No | – / – | $+0.000$ | 0.1330 |
| Soap | 1.3 | kg | 0.0386 | Yes | 2 / 2 | $-0.001$ | 0.0434 |
| Cotton | 3.0 | m$^2$ | 0.0706 | No | – / – | $+0.000$ | 0.0794 |
| Candles | 1.3 | kg | 0.0690 | No | – / – | $+0.000$ | 0.0775 |
| Oil | 1.3 | litre | 0.0112 | No | – / – | $+0.000$ | 0.0126 |
| Fuel | 3.0 | MBtu | 0.0756 | No | – / – | $+0.000$ | 0.0850 |

Basket-formula variants, silver comparators, market weights, and durable allocations

*Notes:* Generated from , , , and .

|  | Pre-1795 schedule: $1\text{ Rd} = 2.4\text{ guilders}$ |  |  |  | Pre-1795 schedule: $1\text{ Rd} = 3.0\text{ guilders}$ |  |  |  |
|---:|---:|---:|---:|---:|---:|---:|:--:|---:|
| 2-5(lr)6-9 Year | Inher.  | New | Inher.  | New | Inher.  | New | Ratio | New nom.  |
|  | silver | silver | nom.  | nom.  | nom.  | silver | (new/inh. $2.4 / 3.0$) | (ref.) |
| 1700 | 107.5 | 110.7 | 134.4 | 138.4 | 134.4 | 110.7 | 1.030 | 138.4 |
| 1743 | 101.5 | 99.6 | 121.3 | 119.0 | 121.3 | 99.6 | 0.981 | 119.0 |
| 1769 | 111.8 | 109.8 | 111.8 | 109.8 | 111.8 | 109.8 | 0.982 | 109.8 |
| 1770 | 105.7 | 102.3 | 105.7 | 102.3 | 105.7 | 102.3 | 0.968 | 102.3 |
| 1794 | 110.3 | 118.1 | 110.3 | 118.1 | 110.3 | 118.1 | 1.071 | 118.1 |
| 1795 | 108.6 | 121.1 | 112.4 | 125.4 | 140.5 | 96.9 | 1.115 / 0.892 | 125.4 |
| 1800 | 168.0 | 159.7 | 190.5 | 181.1 | 238.1 | 127.8 | 0.951 / 0.760 | 181.1 |
| 1818 | 227.5 | 172.0 | 573.3 | 433.4 | 716.6 | 137.6 | 0.756 / 0.605 | 433.4 |
| 1820 | 139.2 | 130.1 | 350.7 | 327.9 | 438.4 | 104.1 | 0.935 / 0.748 | 327.9 |
| 1821 | 233.4 | 166.8 | 617.5 | 441.3 | 771.9 | 133.4 | 0.715 / 0.572 | 441.3 |
| 1822 | 243.1 | 153.0 | 745.7 | 469.5 | 932.1 | 122.4 | 0.630 / 0.504 | 469.5 |
| 1834 | 96.9 | 107.0 | 284.9 | 314.5 | 356.1 | 85.6 | 1.104 / 0.883 | 314.5 |

Matched-unit accounting comparison with the inherited nine-good GPIH basket

*Notes:* Values from (1770–1779 mean = 100). Both series share underlying VOC and colonial compilations and exchange schedules, so this table is an accounting comparison rather than external validation.

# Validation results and simulation design

## Blocked holdout validation results

In the validation stage of the replication package (), 49 pre-specified non-empty holdout folds are estimated on the 632-cell, 69-channel panel, refitting all variance parameters under both common commodity drift ($\sigma_c \ge 0.001$) and independent commodity drift ($\sigma_c = 0$; 98 fits total, passing all 15 numerical/design checks and 6 reporting checks; a parallel 76-fit comparator under constant offsets passes 13 checks in the parent directory). Independent verification from raw predictions reproduced all 38 family-by-baseline-by-support contrasts and all 213 per-fold rows to machine precision.

Four scope rules govern interpretation of Figure G1 and Tables G1–G2:

1.  *Noisy-quote targets and cell reuse.* Held-out observations $y_{j,t}$ include observation variance $H_t$ and static offsets $\alpha_j$, so RMSE and 90% interval coverage evaluate noisy quote prediction rather than latent inflation or cross-regime level calibration. Across all folds, 1,745 fold-cases reuse 615 unique quoted cells (up to six times), and folds are dependent; pooled 1,745-case totals and significance tests are never used. Fold-equal $\Delta$RMSE averages $\text{RMSE}_{\text{common},f} - \text{RMSE}_{\text{baseline},f}$ equally across folds, whereas cell-weighted RMSE assigns each unique cell total weight $1$ within a family-by-baseline contrast; the two metrics can differ in sign.

2.  *Shifted sparse masks.* The 1795–1824 template has 225 absent and 45 present good-years. Shifting that pattern by $-80$, $-50$, and $-30$ years onto 1715–1744, 1745–1774, and 1765–1794 retains 21/45, 30/45, and 29/45 present good-years (absence-cell realisability $36.0\%$, $48.9\%$, and $48.4\%$), and $79\%$–$90\%$ of held-out quotes are official. These masks test sparse within-era recovery rather than recreating a 1795 institutional or currency break.

3.  *Splice pairs, component folds, and uncalibrated interpolation.* The seven single-channel five-year overlap folds (35 cells) come from four unordered source pairs (reciprocal pairs in cotton, soap, and wheat, plus a one-way pair in meat). Against direct donor-channel splices, the common-drift model’s $-0.202$ mean fold $\Delta$RMSE reflects state-space filtering of noisy donor quotes rather than cross-good pooling: independent commodity drift achieves $-0.180$ against the same splices (common minus independent is $-0.022$, Table G1), and the $-0.202$ mean is concentrated in two folds ($-0.953$ and $-0.425$; median fold $\Delta$RMSE $-0.027$, with 4 of 7 folds favouring the model). Similarly, the $-0.108$ pooling gain on smaller disconnected components spans 6 of 11 folds. By contrast, *uncalibrated good-level interpolation* () interpolates across sources without offset calibration and is never called an overlap splice.

4.  *Prior-sensitive component diagnostics.* Holding out a good’s largest overlap component (, 9 folds, 533 cells) or combined split-component unions (, 2 folds, 297 cells) removes most observations for that commodity and tests prior/cross-good assumptions rather than identified levels; these rows appear separately in Panel B of Table G1.

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Top panel plots per-fold RMSE differences (open circles; common drift minus baseline on pairwise matched support) and fold-equal means (diamonds; negative favours common drift; symmetric log scale). Lower-left panel restricts within-channel contrasts to pure interior interpolation cells. Lower-right panel shows unique-cell-weighted 90% predictive coverage of held-out noisy quotes in shifted sparse masks by source role and flat-run position against nominal 0.90. Folds are dependent, scores include observation noise $H_t$ rather than measuring latent CPI error, seven partial-channel folds come from four unordered source pairs, and largest-component/union prior diagnostics are omitted (Table G1, Panel B).

Out-of-sample noisy-quote RMSE differences and transferred-mask interval coverage

|  |  |  |  |  |  |  |  |  |
|:---|:---|---:|:--:|---:|---:|---:|---:|---:|
| Holdout family | Baseline method | Folds | Cases / | Mean fold | Share | Model | Base.  | 90% |
|  |  |  | uniq.  | $\Delta$RMSE | better | wRMSE | wRMSE | cov.  |
| *Panel A: Matched predictive comparisons across empirical holdout families* |  |  |  |  |  |  |  |  |
| Smaller disconnected components | Independent commodity drift | 11 | 64 / 64 | -0.108 | 0.55 | 0.551 | 0.690 | 0.98 |
| Smaller disconnected components | Uncalibrated good-level interp. | 11 | 64 / 64 | -0.056 | 0.64 | 0.551 | 0.621 | 0.98 |
| Single-channel overlap block | Independent commodity drift | 7 | 35 / 35 | -0.022 | 0.86 | 0.464 | 0.473 | 0.80 |
| Single-channel overlap block | Donor-channel overlap splice | 7 | 35 / 35 | -0.202 | 0.57 | 0.464 | 0.668 | 0.80 |
| Single-channel overlap block | Uncalibrated good-level interp. | 7 | 35 / 35 | -0.134 | 0.43 | 0.464 | 0.596 | 0.80 |
| Single-channel overlap block | Within-channel interpolation | 7 | 35 / 35 | 0.024 | 0.43 | 0.464 | 0.430 | 0.80 |
| Nine-good block (1 year) | Independent commodity drift | 5 | 21 / 21 | 0.013 | 0.00 | 0.317 | 0.307 | 0.90 |
| Nine-good block (1 year) | Uncalibrated good-level interp. | 5 | 21 / 21 | -0.058 | 0.80 | 0.317 | 0.354 | 0.90 |
| Nine-good block (1 year) | Within-channel interpolation | 5 | 21 / 21 | -0.039 | 0.60 | 0.317 | 0.377 | 0.90 |
| Nine-good block (10 years) | Independent commodity drift | 6 | 283 / 283 | -0.014 | 0.67 | 0.394 | 0.406 | 0.87 |
| Nine-good block (10 years) | Uncalibrated good-level interp. | 6 | 283 / 283 | 0.006 | 0.50 | 0.394 | 0.406 | 0.87 |
| Nine-good block (10 years) | Within-channel interpolation | 6 | 265 / 265 | -0.054 | 0.83 | 0.389 | 0.435 | 0.87 |
| Nine-good block (5 years) | Independent commodity drift | 6 | 131 / 131 | -0.019 | 0.50 | 0.422 | 0.437 | 0.86 |
| Nine-good block (5 years) | Uncalibrated good-level interp. | 6 | 131 / 131 | 0.008 | 0.33 | 0.422 | 0.423 | 0.86 |
| Nine-good block (5 years) | Within-channel interpolation | 6 | 130 / 130 | -0.047 | 0.67 | 0.422 | 0.463 | 0.86 |
| Shifted 1795–1824 sparse mask | Independent commodity drift | 3 | 381 / 343 | -0.001 | 0.67 | 0.386 | 0.388 | 0.90 |
| Shifted 1795–1824 sparse mask | Uncalibrated good-level interp. | 3 | 381 / 343 | 0.002 | 0.33 | 0.386 | 0.384 | 0.90 |
| Shifted 1795–1824 sparse mask | Within-channel interpolation | 3 | 332 / 304 | 0.009 | 0.00 | 0.358 | 0.349 | 0.89 |
| *Panel B: Separate prior-sensitive component diagnostics (most of a good’s data removed)* |  |  |  |  |  |  |  |  |
| Largest component per good | Independent commodity drift | 9 | 533 / 533 | 0.046 | 0.44 | 0.621 | 0.709 | 0.94 |
| Largest component per good | Uncalibrated good-level interp. | 9 | 533 / 533 | 0.091 | 0.11 | 0.621 | 0.564 | 0.94 |
| Combined split-component union | Independent commodity drift | 2 | 297 / 297 | -0.276 | 1.00 | 0.689 | 0.955 | 0.91 |
| Combined split-component union | Uncalibrated good-level interp. | 2 | 297 / 297 | -0.000 | 0.50 | 0.689 | 0.704 | 0.91 |

Complete matched validation comparisons and separate prior-sensitive diagnostics

*Notes:* Generated from and . Each row uses exact pairwise matched support; *wRMSE* weights each unique cell equally within the comparison, and *90% cov.* is conditional noisy-quote interval coverage for the common-drift model. Notice in Panel B row 1 that fold-equal $\Delta$RMSE ($+0.046$) and cell-weighted RMSE ($0.621$ versus $0.709$) have opposite signs.

| *Panel A: Within-channel contrasts restricted to pure interior interpolation cells* |  |  |  |  |  |  |  |  |
|:---|:---|---:|:--:|---:|---:|---:|---:|---:|
| Holdout family | Baseline method | Folds | Cases / | Mean fold | Share | Model | Base.  | 90% |
|  |  |  | uniq.  | $\Delta$RMSE | better | wRMSE | wRMSE | cov.  |
| Single-channel overlap block | Within-channel interpolation | 6 | 30 / 30 | 0.012 | 0.50 | 0.485 | 0.456 | 0.77 |
| Nine-good block (1 year) | Within-channel interpolation | 5 | 19 / 19 | -0.047 | 0.60 | 0.322 | 0.388 | 0.89 |
| Nine-good block (10 years) | Within-channel interpolation | 5 | 180 / 180 | -0.008 | 0.80 | 0.382 | 0.393 | 0.86 |
| Nine-good block (5 years) | Within-channel interpolation | 6 | 98 / 98 | -0.064 | 0.67 | 0.409 | 0.420 | 0.88 |
| Shifted 1795–1824 sparse mask | Within-channel interpolation | 3 | 246 / 234 | 0.027 | 0.33 | 0.357 | 0.334 | 0.88 |

Pure interpolation-cell contrasts, role/flat-run strata, and observed subset baskets

| *Panel B: Shifted sparse-mask scores by source role and flat-run position (evaluation-only labels)* |  |  |  |  |  |  |
|:---|:---|---:|:--:|---:|---:|---:|
| Noise role | Flat-run position | Folds | Cases / uniq.  | Common RMSE | Within-chan. RMSE | 90% cov.  |
| Auction | Non-flat observation | 3 | 38 / 37 | 0.467 | 0.441 | 0.97 |
| Official | Non-flat observation | 3 | 157 / 142 | 0.412 | 0.400 | 0.81 |
| Official | Flat-run edge | 3 | 39 / 36 | 0.222 | 0.167 | 0.94 |
| Official | Flat-run interior | 3 | 94 / 85 | 0.209 | 0.189 | 0.98 |
| Other compiled | Non-flat observation | 2 | 4 / 4 | 0.578 | 0.883 | 0.75 |

Pure interpolation-cell contrasts, role/flat-run strata, and observed subset baskets

| *Panel C: Observed noisy subset-basket log relatives across eligible multi-good windows* |  |  |  |  |
|:---|---:|---:|---:|:--:|
| Prediction method | Subset cases | Folds | Log-relative RMSE | 90% coverage |
| Reference common-drift state-space | 8 | 8 | 0.052 | 1.00 |
| Independent-drift state-space | 8 | 8 | 0.063 | 1.00 |
| Within-channel log-linear interp.  | 8 | 8 | 0.033 | – |
| Uncalibrated good-level interp.  | 8 | 8 | 0.195 | – |

Pure interpolation-cell contrasts, role/flat-run strata, and observed subset baskets

*Notes:* Panels A–B from (omitting endpoint carries and singletons) and (*Within-chan. RMSE* is the within-channel log-linear interpolation baseline; flat-run interiors have equal actual quotes in both adjacent years, and labels never enter estimation). Panel C from evaluates fixed-quantity same-channel noisy quote relatives across the eight subsets satisfying the coded eligibility rule ($\ge 3$ goods including wheat, OR $\ge 0.30$ 1770s reference weight; all eight exceed $0.50$ weight, and seven have $3$–$5$ goods whereas has $2$ goods at $0.518$ weight).

## Five-scenario Monte Carlo simulation results

Implemented in the simulation stage of the replication package () and its paired control add-on (), the completed Monte Carlo study evaluates five 200-replicate data-generating processes on the exact 632-cell, 69-channel support network. All 1,220 unique frozen scheduled jobs completed without failure: 800 primary L-BFGS-B refits across `S0`–`S3` (re-estimating the seven variance scales with $\tau_\alpha = 0.50$ fixed and true in the DGP), 200 generating-parameter plug-in smoother runs on `S0`, 20 pre-specified neutral-start checks, and 200 paired clean fixed-path refits (`S4`), each drawing 1,000 conditional joint posterior trajectories (an earlier exploratory constant-offset pilot is archived separately and is not a paper result; post-run sidecars , , and compute exact replicate-level MCSEs and algebraic decompositions without rerunning any fit):

1.  *Scenario `S0` (prior-predictive calibration).* Conditional on fixed initial commodity levels, the frozen empirical reference generating scales, and the observed 632-cell network (rather than representing unconditional historical uncertainty), every replicate draws fresh latent innovations and paths $(\mu_{1:T}, \psi_{1:T})$, channel offsets $\alpha_{\text{off}} \sim \mathcal{N}(0, 0.50^2 I_{69})$, and observation noise $\varepsilon_{j,t}$. Latent truths exclude offsets and measurement noise, include the transitory wheat component $\psi_t$, and normalise their own fixed-quantity basket to 1770–1779 mean = 100.

2.  *Scenarios `S1`–`S3` (conditional fixed-path misspecification stresses).* Conditioning on one pre-seeded (`2026110917`, no seed reselection) wheat-heavy posterior truth trajectory whose 1795–1834 basket peak occurs in 1826, `S1` adds an unmodelled $+\log 1.25$ ($25\%$ high) wedge across all 23 $g_{\text{all}}$ post-1795 channels (which includes the 1830 English-pound soap auction channel and is not an official-source-only wedge), `S2` injects independent per-official-channel stationary AR(1) errors ($\rho = 0.80$, marginal SD $0.30$), and `S3` copies generated noisy quotes across actual multi-year identical official runs.

3.  *Scenario `S4` (paired clean fixed-path reference control).* Evaluated on the identical fixed 1826-peak truth trajectory, `S4` shares the exact simulated channel offsets and observation noise replicate-by-replicate with `S1`–`S3` (every `S1`-minus-wedge observation equals `S4` within $10^{-12}$).

Tables G3–G6 and Figure G2 report the completed simulation results, separating prior-predictive calibration across fresh draws from path-conditional behaviour on the single fixed trajectory:

1.  *Prior-predictive calibration (`S0`).* Pointwise annual 90% interval coverage equals $0.898$ (MCSE $0.005$) with re-estimated variances and $0.905$ ($0.004$) at generating variances across all 135 years, $0.886$ ($0.011$) and $0.891$ ($0.011$) across 1795–1834, and $0.871$ ($0.014$) and $0.876$ ($0.014$) across the twelve zero-quote years (Table G3). Across the seven benchmark multi-year ratios in Table G4, `S0` 90% coverage spans $0.880$ to $0.930$ under re-estimated variances and $0.895$ to $0.935$ under generating variances, establishing approximate nominal calibration under the stated prior generator rather than general historical accuracy.

2.  *Clean fixed-path anchor shrinkage (`S4`).* On the single pre-seeded fixed trajectory, clean annual 90% coverage averages $0.885$ overall ($0.855$ post-1795; $0.883$ in zero-quote years) and reaches $0.935$ on 1770s/1700 and $0.865$ on 1820–1824/1770s (mean log error $-0.103$), yet drops sharply on specific anchor ratios: $0.240$ on 1822/1795 (mean log error $-0.426$), $0.320$ on 1818–1824/1795 ($-0.345$), $0.605$ on 1834/1795 ($-0.317$), $0.480$ on 1824/1822 ($+0.173$), and $0.110$ on 1787/1785 ($-0.247$; Table G4). Exact log-bias decomposition () shows two simultaneous smoothing forces on this pre-seeded path. The truth trajectory happens to draw a 1795 index of $95.634$ – below the empirical reference posterior’s 5th percentile of $102.691$ (median $124.963$, point $125.398$, 95th percentile $151.069$) – whereas the clean smoother averages $118.440$ at 1795 (mean log error $+0.211230$, pointwise coverage $0.355$). At the same time, smoothing tempers the trajectory’s high early-1820s grain prices: for 1822/1795, mean numerator log error ($-0.214284$) minus denominator log error ($+0.211230$) equals $-0.425514$ (likewise $-0.134155 - 0.211230 = -0.345386$ for 1818–1824/1795, $-0.106207 - 0.211230 = -0.317438$ for 1834/1795, and $-0.158966 - 0.088494 = -0.247460$ for 1787/1785). Upward shrinkage of the unusually low 1795 anchor explains only part of this fixed-path under-coverage: 1824/1822 ($0.480$) and 1787/1785 ($0.110$) do not use 1795 at all and still under-cover because smoothing damps sharp local swings as well as early-1820s numerator peaks. The full trajectory lies near the middle of the reference posterior in overall distance (with nine of 135 years outside marginal 5th–95th bands, even though only 1.1% of reference draws lie below its 1795 level), and evaluating one pre-seeded fixed path can neither establish nor rule out directional bias in the empirical colonial series.

3.  *Paired misspecification increments (`S1`–`S3` minus `S4`).* In Table G5, adding the $+25\%$ post-1795 source wedge (`S1`) raises the 1820–1824/1770s log error by $+0.125330$ (exact MCSE $0.000487$, shown as $0.000$ at three decimals), close to the $+0.1211$ fixed-parameter pass-through in Section D (differing slightly because variances are re-estimated per replicate and ratios compare window arithmetic means rather than averaged annual log responses). Because $+0.125$ partly cancels `S4`’s $-0.103$ baseline shrinkage on this path, lower raw RMSE ($0.161$ versus $0.188$) and higher raw coverage ($+0.045$, or $+0.165$ on 1822/1795) reflect accidental bias cancellation rather than robustness to source shifts. Persistent official AR(1) errors (`S2`) raise 1820–1824/1770s log RMSE from $0.188$ to $0.249$ and cut coverage by $-0.070$ (MCSE $0.027$). Frozen identical official runs (`S3`) shift 1820–1824/1770s log error by $-0.009$ (RMSE $0.197$, coverage $-0.035$) and reduce 1824/1822 coverage by $-0.205$, though this wheat-heavy truth path may understate carry-forward distortion relative to non-grain-driven trajectories and is not a formal lower bound.

4.  *Post-1795 peak-timing calibration and proper scores.* Evaluated over the 1795–1834 simulation window (distinct from the full 1700–1834 empirical peak check), `S0` discrete 90% peak-year intervals cover $0.955$ (MCSE $0.015$) under re-estimated variances and $0.965$ ($0.013$) under generating variances, with signed mean point-peak error $-0.48$ and $-0.68$ years, mean absolute point-peak error $6.36$ and $6.41$ years, and mean 90% interval width $24.0$ years (Table G6); high coverage therefore reflects wide intervals rather than sharp peak dating. For the event $\text{peak} < 1825$ under `S0`, Brier scores equal $0.1232$ (MCSE $0.0144$) for re-estimated variances and $0.1223$ ($0.0143$) for plug-in runs (). One `S0` primary replicate has a true peak year receiving zero draws out of 1,000, so the unsmoothed empirical mean log score across all 200 replicates is $-\infty$ (finite-only mean $-2.699$ across 199 replicates, with no invented pseudocount) versus $-2.683$ across all 200 plug-in replicates.

5.  *Neutral-start refinements and parameter-bound diagnostics.* Sixteen of the 20 pre-specified neutral-start checks agree within $\approx 10^{-6}$ NLL. The four flagged warm-start early stops (initial NLL gaps $0.04$–$0.17$ from near-bound $\sigma_w$ versus $\sigma_\psi$ allocation and stopping tolerance) comprise three of only five checked `S2` replicates (81, 121, and 161) and one of five checked `S3` replicates (81), versus zero of ten across `S0` and `S1`. Separate tighter two-start refits from both solutions with identical draw seeds (eight extra optimisations in ) converged with paired NLL agreement within $10^{-5}$. Across those four examined cases, maximum single-replicate changes are $0.0301$ on functional log points, $0.0376$ on interval endpoints, and $0.018$ on peak probabilities, zero functional coverage indicators flip, and counterfactual substitution alters any aggregate functional bias or annual metric by at most $0.019$ and $0.062$ MCSE. Because three of five checked `S2` replicates stopped early under warm starts, unchecked `S2` replicates may also stop early, making `S2` less numerically settled than `S0` and `S1`; these four checks do not establish numerical stability across all 800 primary refits. But `S0`, `S1`, the clean control `S4`, and headline calibration conclusions are unaffected, so the frozen scheduled runs are retained without a blanket rerun. Across the 200 primary refits in `S0`–`S3`, lower-bound hits occur on $\hat{\sigma}_w$ in 113, 190, 122, and 163 replicates (consistent with the `S0` generating scale lying at its $0.005$ lower bound), on $\hat{\sigma}_\psi$ in 28, 17, 92, and 115 replicates, and on $\hat{\sigma}_c$ twice in `S2`, with zero upper-bound hits ().

| Support group | Fit method | Ann. 90% cov. | MCSE | Mean log RMSE | MCSE |
|:---|:---|---:|---:|---:|---:|
| All calendar years (1700–1834) | Re-estimated variances | 0.898 | 0.005 | 0.127 | 0.002 |
| All calendar years (1700–1834) | Generating variances | 0.905 | 0.004 | 0.126 | 0.002 |
| Post-1795 years (1795–1834) | Re-estimated variances | 0.886 | 0.011 | 0.185 | 0.005 |
| Post-1795 years (1795–1834) | Generating variances | 0.891 | 0.011 | 0.184 | 0.005 |
| Zero-quote years (12 years) | Re-estimated variances | 0.871 | 0.014 | 0.195 | 0.006 |
| Zero-quote years (12 years) | Generating variances | 0.876 | 0.014 | 0.194 | 0.006 |

Prior-predictive annual basket calibration across observation-support strata (`S0`)

*Notes:* Generated from across 200 `S0` replicates (1,000 joint draws per fit; replicate-level MCSEs).

|  | Prior-predictive calibration (`S0`) |  |  |  | Clean fixed-path control (`S4`) |  |  |  |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2-5(lr)6-9 Historical relative | Re-est.  | MCSE | Gen.-var.  | MCSE | Mean log | MCSE | 90% | MCSE |
|  | 90% cov. |  | 90% cov. |  | error |  | cov. |  |
| 1770–1779 mean relative to 1700 | 0.920 | 0.019 | 0.935 | 0.017 | -0.044 | 0.005 | 0.935 | 0.017 |
| 1787 relative to 1785 | 0.930 | 0.018 | 0.925 | 0.019 | -0.247 | 0.005 | 0.110 | 0.022 |
| 1822 relative to 1795 | 0.880 | 0.023 | 0.895 | 0.022 | -0.426 | 0.011 | 0.240 | 0.030 |
| 1818–1824 mean relative to 1795 | 0.895 | 0.022 | 0.895 | 0.022 | -0.345 | 0.010 | 0.320 | 0.033 |
| 1820–1824 mean relative to 1770–1779 | 0.910 | 0.020 | 0.905 | 0.021 | -0.103 | 0.011 | 0.865 | 0.024 |
| 1834 relative to 1795 | 0.905 | 0.021 | 0.910 | 0.020 | -0.317 | 0.012 | 0.605 | 0.035 |
| 1824 relative to 1822 | 0.895 | 0.022 | 0.910 | 0.020 | 0.173 | 0.005 | 0.480 | 0.035 |

Prior-predictive (`S0`) versus clean fixed-path (`S4`) functional recovery

*Notes:* Generated from (200 replicates per scenario; nominal target $0.90$). Clean (`S4`) evaluates one pre-seeded fixed trajectory (`2026110917`) rather than random prior draws.

|  |  |  |  |  |  |  |  |
|:---|:---|---:|---:|---:|---:|---:|---:|
| Historical relative | Stress scenario | Paired $\Delta$ | MCSE | Clean | Stress | Paired $\Delta$ | MCSE |
|  |  | log error |  | RMSE | RMSE | 90% cov. |  |
| 1820–1824 mean relative to 1770–1779 | Post-1795 $+25\%$ source wedge (`S1`) | 0.125 | 0.000 | 0.188 | 0.161 | 0.045 | 0.025 |
| 1820–1824 mean relative to 1770–1779 | Persistent official AR(1) error (`S2`) | 0.026 | 0.011 | 0.188 | 0.249 | -0.070 | 0.027 |
| 1820–1824 mean relative to 1770–1779 | Frozen identical official runs (`S3`) | -0.009 | 0.003 | 0.188 | 0.197 | -0.035 | 0.016 |
| 1822 relative to 1795 | Post-1795 $+25\%$ source wedge (`S1`) | 0.091 | 0.001 | 0.453 | 0.369 | 0.165 | 0.026 |
| 1822 relative to 1795 | Persistent official AR(1) error (`S2`) | 0.017 | 0.009 | 0.453 | 0.461 | 0.130 | 0.026 |
| 1822 relative to 1795 | Frozen identical official runs (`S3`) | -0.051 | 0.003 | 0.453 | 0.502 | -0.090 | 0.021 |
| 1824 relative to 1822 | Post-1795 $+25\%$ source wedge (`S1`) | -0.001 | 0.000 | 0.190 | 0.189 | 0.015 | 0.009 |
| 1824 relative to 1822 | Persistent official AR(1) error (`S2`) | 0.034 | 0.006 | 0.190 | 0.232 | -0.025 | 0.040 |
| 1824 relative to 1822 | Frozen identical official runs (`S3`) | 0.007 | 0.002 | 0.190 | 0.196 | -0.205 | 0.029 |

Paired misspecification increments relative to the clean fixed-path control (`S1`–`S3` minus `S4`)

*Notes:* Generated from across 200 replicate-paired differences on the fixed 1826-peak path (exact `S1` 1820–1824/1770s log-error MCSE is $0.000487$). Positive $\Delta$ coverage under `S1` reflects accidental cancellation of `S4` shrinkage, not robustness.

|  |  |  |  |  |  |
|:---|:---|---:|---:|---:|---:|
| Scenario | Fit method | 1795–1834 | MCSE | Signed mean | Mean 90% |
|  |  | 90% cov. |  | peak err. (yrs) | span (yrs) |
| Prior-predictive calibration (`S0`) | Re-estimated variances | 0.955 | 0.015 | -0.48 | 24.03 |
| Prior-predictive calibration (`S0`) | Generating variances | 0.965 | 0.013 | -0.68 | 24.00 |
| Post-1795 $+25\%$ source wedge (`S1`) | Re-estimated variances | 0.995 | 0.005 | -2.02 | 14.05 |
| Persistent official AR(1) error (`S2`) | Re-estimated variances | 0.935 | 0.017 | -1.81 | 14.71 |
| Frozen identical official runs (`S3`) | Re-estimated variances | 0.970 | 0.012 | -2.02 | 14.23 |
| Paired clean fixed-path control (`S4`) | Re-estimated variances | 0.995 | 0.005 | -2.00 | 14.51 |

Post-1795 discrete peak-year interval coverage, error, and span across simulation scenarios

*Notes:* Generated from over the 1795–1834 window (200 replicates per row; `S0` mean absolute point-peak error is $6.36$ and $6.41$ years).

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Upper panel plots nominal 90% latent-target coverage (annual levels, 1795–1834 peak year, and seven relatives ordered by clean coverage) under prior-generated paths (`S0`, circles) and the clean fixed path (`S4`, triangles; local smoothing also under-covers non-1795 ratios). Lower panels plot replicate-paired stress-minus-clean changes in mean log error and squared log error across four relatives. Variances are re-estimated; whiskers show $\pm 2$ Monte Carlo standard errors across 200 replicates, not price bands.

Monte Carlo interval calibration, fixed-path recovery, and paired stress effects

# Companion series and excluded assets

Figure H1 and Table H1 compare the reference provisioning index with secondhand household equipment and enslaved-person auction sale prices, and Table H2 reports all 14 decadal recorded-characteristics-adjusted enslaved-person index values alongside excluded Orphan Chamber farm-capital and bulk series.

*[Figure not reproduced here — see JF_InflationInThe_sup_v1.pdf]*
*Notes:* Separately normalised log-scale indices (each 1770–1779 = 100): reference provisioning cost; eight-item household equipment under log-linear (solid) and cubic-spline (dashed) completion; annual single-person enslaved sale prices; and decadal recorded-characteristics-adjusted sale prices with auction-clustered 95% intervals at decade midpoints. Equipment is an acquisition-cost companion rather than a CPI component, and enslaved-person prices measure coercive claims excluded from household consumption.

Provisioning costs compared with household equipment and enslaved-person sale prices

| Companion series (each 1770–1779 = 100) | 1700 | 1787 | 1795 | 1800 | 1818 | 1822 | 1834 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Household equipment (8 items, log-linear) | 97.6 | 109.0 | 121.0 | 201.2 | 342.7 | 211.9 | 206.3 |
| Household equipment (8 items, smoothing spline) | 97.3 | 118.8 | 130.0 | 167.5 | 238.3 | 226.5 | 182.6 |
| Enslaved people sale prices (annual) | 64.4 | 192.6 | 155.4 | 358.6 | 771.0 | 646.9 | 290.8 |
| Provisioning + 10% equipment (log-linear) | 134.3 | 153.5 | 125.0 | 183.1 | 424.3 | 443.7 | 303.7 |

Benchmark-year levels for household-equipment and enslaved-person companions

*Notes:* Generated from . Equipment covers eight used domestic items (`household8`: chairs, iron pots, tables, buckets, bedsteads, pewter plates, copper kettles, and pewter spoons; endpoint coverage is 1/8 items in 1700 and 5/8 in 1834). A six-item subset (`core6`, omitting plates and spoons) equals 96.9, 116.9, 377.3, 213.0, and 183.9 in 1700, 1795, 1818, 1822, and 1834 under log-linear completion (97.7, 126.8, 241.5, 227.4, and 172.6 under splines). Blocked 1-, 3-, and 5-year equipment holdout RMSEs are 0.533, 0.511, and 0.507 for log-linear versus 0.423, 0.453, and 0.456 for splines.

| *Panel A: Decadal recorded-characteristics-adjusted sale-price index for enslaved people (1770s = 100)* |  |  |  |  |  |  |
|:---|---:|---:|:--:|---:|---:|---:|
| Decade | Yrs | Adjusted | 95% auction-cluster | Unadjusted | Provisioning | Adjusted / |
| start |  | index | interval | geo. index | decadal mean | prov. ($\times 100$) |
| 1700 | 10 | 84.7 | \[67.8, 105.6\] | 89.5 | 143.3 | 59.1 |
| 1710 | 10 | 83.8 | \[63.1, 111.5\] | 75.4 | 138.6 | 60.5 |
| 1720 | 10 | 85.9 | \[70.7, 104.4\] | 84.6 | 141.9 | 60.6 |
| 1730 | 10 | 80.4 | \[65.2, 99.1\] | 78.4 | 130.7 | 61.5 |
| 1740 | 10 | 85.6 | \[68.0, 107.8\] | 87.2 | 114.2 | 75.0 |
| 1750 | 10 | 87.9 | \[68.9, 112.2\] | 86.2 | 109.4 | 80.4 |
| 1760 | 10 | 106.0 | \[85.5, 131.5\] | 105.6 | 114.7 | 92.4 |
| 1770 | 10 | 100.0 | \[100.0, 100.0\] | 100.0 | 100.0 | 100.0 |
| 1780 | 10 | 203.4 | \[167.9, 246.4\] | 208.7 | 113.5 | 179.1 |
| 1790 | 10 | 188.0 | \[154.5, 228.9\] | 185.2 | 129.6 | 145.1 |
| 1800 | 10 | 293.3 | \[239.3, 359.5\] | 289.3 | 222.6 | 131.8 |
| 1810 | 10 | 693.3 | \[547.1, 878.5\] | 752.1 | 352.2 | 196.8 |
| 1820 | 10 | 514.5 | \[391.5, 676.2\] | 531.5 | 395.4 | 130.1 |
| 1830 | 5 | 321.4 | \[187.8, 550.1\] | 269.3 | 344.7 | 93.2 |

Decadal enslaved-person sale-price companion and excluded Orphan Chamber assets

|  |  |  |  |  |  |
|:---|:---|---:|---:|:--:|:---|
| Asset / bulk category | Series / unit | Lots | Yrs | Span | Analytical exclusion boundary |
| Rural property (*opstal*) | All *opstal* transfers | 364 | 88 | 1700–1833 | Lumpy farm capital, not rent |
| Draft and farm cattle | Oxen / unspec. cattle | 10,187 | 123 | 1699–1834 | Agricultural livestock capital |
| Working draft oxen | Working oxen (*trekosse*) | 2,257 | 72 | 1700–1834 | Farm traction capital |
| Transport vehicles | Ox and horse wagons | 1,202 | 118 | 1701–1834 | Farm and transport capital |
| Bulk estate wine | Broad leaguer lots | 1,187 | 78 | 1707–1831 | Wholesale inventory + cask |
| Estate brandy | Broad brandy lots | 120 | 45 | 1701–1832 | Sparse wholesale casks |

Decadal enslaved-person sale-price companion and excluded Orphan Chamber assets

*Notes:* Upstream enslaved-person series span 5,715 individual lots across 1697–1834 (5,705 in 1700–1834 across 131 observed years, interpolating 1700 from 1699 and 1701). Numeric age appears in $0.13\%$ of pre-1810s lots, $56.8\%$ in 1817, and $46.3\%$–$100\%$ in 1818–1834, so unstated ages enter as an explicit category rather than being imputed.

# Reproducibility and annual series

## Completed verification checks and joint-draw exports

Analytical scripts in run in `R` 4.5.2 on Windows 11 x64 using `KFAS` 1.6.0, `tidyverse` 2.0.0, `here` 1.0.2, `readxl` 1.4.5, and `igraph` 2.2.1, organised for the online replication package. All twelve rendered figures were inspected directly against their source tables and captions, and five completed computational and reproducibility checks govern the empirical, validation, and simulation outputs:

1.  *Isolated clean core rebuild.* An isolated rebuild copied the accepted pre-audit ledger and explicit audit corrections into a fresh directory, started a fresh R process, re-estimated the reference model and conditional draws, and reproduced all six primary outputs byte-for-byte. The public replication package repeats this test from a fresh copy: its default run (about 80 seconds on a desktop computer) regenerates the primary series and joint draws with zero numerical difference, all 24 generated table bodies byte-for-byte, and all twelve figures pixel-for-pixel. This check covers accepted-ledger-to-output reproduction rather than upstream XML-to-lot screening.

2.  *Validation checkpoints.* During live orchestration of the 98 validation fits, a concurrent runner edit caused workers to exit on trailing parser text after saving their fits; a clean full resume exited 0 with all 98 checkpoint hashes and timestamps unchanged.

3.  *Simulation completion and integrity verification.* All 1,220 unique scheduled Monte Carlo jobs across and completed with zero failed jobs, passing code-integrity and checkpoint-hash verification (, ), alongside eight isolated tighter two-start refinements on four flagged stress replicates in and deterministic summary sidecars (, , , and ).

4.  *Portable joint-draw matrices.* In of the replication package (documented in ), exports 135,000 reference cells ($135\text{ years} \times 1,000\text{ draws}$ `draw_id = 1..1000`, each normalised to 1770–1779 mean = 100), exports the matching constant-offset matrix, and the package’s optional variants stage regenerates matching matrices for the other 42 alternatives. Independent checks verified all 44 portable matrices against source RDS matrices, marginal quantiles, and within-draw 1770s normalisation. Users deflating a nominal series $W_t$ between years $t_1$ and $t_2$ should compute $(W_{t_2} / I_{t_2}^{(s)}) / (W_{t_1} / I_{t_1}^{(s)})$ inside each $s$ of a single file (see and the package README), never dividing marginal interval endpoints or pooling draws across separate specifications.

5.  *Public annual CSV.* Table I1 defines the 22 columns of (carrying status ), and Table I2 prints all 135 annual rows.

| Column name | Definition and units |
|:---|:---|
|  |  |
| Column name | Definition and units |
|  | Reference model identifier (; official offsets split at 1795). |
|  | Calendar year $t \in \{1700, \dots, 1834\}$ (135 rows). |
|  | Reference point index $I_t$ (1770–1779 arithmetic mean = 100; not a posterior mean). |
|  | 5th percentile of 1,000 conditional simulation smoother draws (each draw 1770–1779 mean = 100). |
|  | 50th percentile of renormalised draws (diagnostic; not headline). |
|  | 95th percentile of 1,000 conditional simulation smoother draws. |
|  | Annual percentage change $\pi_t = 100 \times (I_t/I_{t-1} - 1)$ (`NA` in 1700). |
|  | 5th percentile of within-draw annual percentage changes (`NA` in 1700). |
|  | 50th percentile of within-draw annual percentage changes (diagnostic). |
|  | 95th percentile of within-draw annual percentage changes (`NA` in 1700). |
|  | Fitted source-centred basket cost $\hat{C}_t = \sum_{k=1}^9 q_k \exp(\hat{\theta}_{k,t})$ in assumed nominal Rd (1770–1779 mean = $8.96\text{ Rd}$; depends on offset priors and conversions, not observed budgets). |
|  | Scope descriptor noting conditioning on fitted variances, offset priors, conversions, and specification. |
|  | Sum of fixed 1770s weights $w_k^{1770\text{s}}$ with any retained dated quote in year $t$. |
|  | Sum of $w_k^{1770\text{s}}$ over goods with a same-channel consecutive quote pair in $t-1$ and $t$ (`NA` in 1700). |
|  | Sum of $w_k^{1770\text{s}}$ with an auction, transcribed auction, or newspaper quote in year $t$. |
|  | Sum of $w_k^{1770\text{s}}$ over goods with a same-channel consecutive market quote pair in $t-1$ and $t$. |
|  | Sum of $w_k^{1770\text{s}}$ over goods with an unchanged consecutive official quote ($|\Delta y_{j,t}| < 10^{-10}$) in $(t-1, t)$. |
|  | Basket-weight-averaged distance in years to the nearest retained commodity quote. |
|  | Sum of $w_k^{1770\text{s}}$ outside each good’s first-to-last observed-year span. |
|  | Identical alias of . |
|  | Market-change support class ( in 1700; , , or at thresholds $0, 0.40, 0.75$). |
|  | Workflow status (). |

Column dictionary for `data/series/annual_inflation_1700_1834.csv`

| Year | $I_t$ | Cond. 90% int.  | $\pi_t$ (%) | $\hat{C}_t$ (Rd) | Level wt | Mkt $\Delta$ wt | Flat off.  | Support class |
|---:|---:|:--:|---:|---:|---:|---:|---:|:---|
| *Table  (continued)* |  |  |  |  |  |  |  |  |
| Year | $I_t$ | Cond. 90% int.  | $\pi_t$ (%) | $\hat{C}_t$ (Rd) | Level wt | Mkt $\Delta$ wt | Flat off.  | Support class |
| *Continued on next page* |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  | 138.40 | \[116.41, 166.07\] | – | 12.41 | 0.666 | – | – |  |
| 1701 | 151.37 | \[129.36, 180.68\] | 9.37 | 13.57 | 0.509 | 0.000 | 0.000 |  |
| 1702 | 143.68 | \[123.25, 170.02\] | -5.08 | 12.88 | 0.860 | 0.000 | 0.498 |  |
| 1703 | 140.95 | \[121.26, 164.56\] | -1.90 | 12.63 | 0.822 | 0.000 | 0.683 |  |
| 1704 | 142.61 | \[121.85, 167.69\] | 1.18 | 12.78 | 0.703 | 0.000 | 0.683 |  |
| 1705 | 143.14 | \[123.51, 169.77\] | 0.37 | 12.83 | 0.703 | 0.000 | 0.692 |  |
| 1706 | 141.47 | \[121.11, 165.55\] | -1.17 | 12.68 | 0.703 | 0.000 | 0.683 |  |
| 1707 | 144.12 | \[120.44, 174.59\] | 1.87 | 12.92 | 0.617 | 0.000 | 0.099 |  |
| 1708 | 145.91 | \[120.66, 177.05\] | 1.25 | 13.08 | 0.318 | 0.000 | 0.000 |  |
| 1709 | 141.53 | \[115.71, 170.43\] | -3.01 | 12.69 | 0.119 | 0.000 | 0.000 |  |
| 1710 | 141.02 | \[118.38, 167.71\] | -0.36 | 12.64 | 0.617 | 0.000 | 0.099 |  |
| 1711 | 138.57 | \[116.02, 167.75\] | -1.74 | 12.42 | 0.628 | 0.000 | 0.099 |  |
| 1712 | 134.36 | \[110.63, 164.82\] | -3.04 | 12.04 | 0.201 | 0.000 | 0.110 |  |
| 1713 | 130.80 | \[108.64, 161.39\] | -2.65 | 11.72 | 0.698 | 0.000 | 0.110 |  |
| 1714 | 134.63 | \[110.26, 166.57\] | 2.93 | 12.07 | 0.130 | 0.000 | 0.110 |  |
| 1715 | 139.28 | \[114.68, 169.44\] | 3.45 | 12.48 | 0.032 | 0.000 | 0.011 |  |
| 1716 | 148.62 | \[124.32, 180.91\] | 6.71 | 13.32 | 0.208 | 0.000 | 0.000 |  |
| 1717 | 139.71 | \[120.16, 162.70\] | -6.00 | 12.52 | 0.891 | 0.000 | 0.021 |  |
| 1718 | 136.63 | \[116.93, 159.11\] | -2.21 | 12.25 | 0.617 | 0.000 | 0.617 |  |
| 1719 | 142.11 | \[121.84, 166.80\] | 4.01 | 12.74 | 0.518 | 0.000 | 0.498 |  |
| 1720 | 145.79 | \[125.49, 169.47\] | 2.59 | 13.07 | 0.717 | 0.000 | 0.498 |  |
| 1721 | 147.60 | \[125.27, 175.13\] | 1.24 | 13.23 | 0.698 | 0.000 | 0.011 |  |
| 1722 | 145.73 | \[124.87, 169.35\] | -1.27 | 13.06 | 0.529 | 0.498 | 0.032 |  |
| 1723 | 152.77 | \[131.04, 178.38\] | 4.83 | 13.69 | 0.617 | 0.498 | 0.498 |  |
| 1724 | 143.61 | \[123.02, 167.90\] | -5.99 | 12.87 | 0.518 | 0.498 | 0.498 |  |
| 1725 | 140.00 | \[120.23, 163.85\] | -2.51 | 12.55 | 0.617 | 0.000 | 0.498 |  |
| 1726 | 139.11 | \[118.67, 167.02\] | -0.64 | 12.47 | 0.617 | 0.000 | 0.596 |  |
| 1727 | 137.47 | \[114.71, 166.07\] | -1.18 | 12.32 | 0.119 | 0.000 | 0.099 |  |
| 1728 | 135.85 | \[115.97, 159.31\] | -1.18 | 12.18 | 0.617 | 0.000 | 0.099 |  |
| 1729 | 130.77 | \[111.20, 153.23\] | -3.74 | 11.72 | 0.628 | 0.000 | 0.099 |  |
| 1730 | 131.76 | \[112.35, 154.06\] | 0.76 | 11.81 | 0.596 | 0.000 | 0.099 |  |
| 1731 | 131.48 | \[113.21, 152.94\] | -0.21 | 11.79 | 0.617 | 0.000 | 0.596 |  |
| 1732 | 130.33 | \[111.55, 152.66\] | -0.88 | 11.68 | 0.628 | 0.000 | 0.596 |  |
| 1733 | 128.53 | \[110.70, 150.14\] | -1.38 | 11.52 | 0.628 | 0.000 | 0.607 |  |
| 1734 | 127.28 | \[108.97, 148.01\] | -0.97 | 11.41 | 0.628 | 0.498 | 0.607 |  |
| 1735 | 130.74 | \[111.59, 152.32\] | 2.72 | 11.72 | 0.628 | 0.498 | 0.607 |  |
| 1736 | 131.18 | \[112.81, 153.35\] | 0.34 | 11.76 | 0.617 | 0.498 | 0.596 |  |
| 1737 | 131.47 | \[112.49, 153.63\] | 0.22 | 11.78 | 0.628 | 0.000 | 0.596 |  |
| 1738 | 130.74 | \[111.87, 150.87\] | -0.56 | 11.72 | 0.617 | 0.498 | 0.596 |  |
| 1739 | 133.67 | \[113.90, 153.78\] | 2.24 | 11.98 | 0.628 | 0.498 | 0.596 |  |
| 1740 | 133.54 | \[114.36, 154.07\] | -0.09 | 11.97 | 0.617 | 0.000 | 0.596 |  |
| 1741 | 140.09 | \[118.45, 165.63\] | 4.90 | 12.56 | 0.306 | 0.000 | 0.099 |  |
| 1742 | 129.76 | \[111.56, 150.41\] | -7.37 | 11.63 | 0.628 | 0.000 | 0.099 |  |
| 1743 | 118.99 | \[100.95, 138.67\] | -8.30 | 10.67 | 0.617 | 0.000 | 0.596 |  |
| 1744 | 110.61 | \[94.83, 128.13\] | -7.05 | 9.91 | 0.617 | 0.000 | 0.000 |  |
| 1745 | 96.90 | \[82.85, 111.88\] | -12.40 | 8.69 | 0.617 | 0.498 | 0.021 |  |
| 1746 | 100.34 | \[86.79, 115.93\] | 3.55 | 8.99 | 0.596 | 0.498 | 0.099 |  |
| 1747 | 102.73 | \[89.21, 118.59\] | 2.38 | 9.21 | 0.607 | 0.498 | 0.498 |  |
| 1748 | 103.16 | \[90.20, 118.90\] | 0.42 | 9.25 | 0.844 | 0.498 | 0.498 |  |
| 1749 | 105.44 | \[91.74, 122.13\] | 2.21 | 9.45 | 0.726 | 0.498 | 0.596 |  |
| 1750 | 109.01 | \[93.80, 126.49\] | 3.39 | 9.77 | 0.617 | 0.498 | 0.596 |  |
| 1751 | 113.66 | \[98.89, 131.56\] | 4.27 | 10.19 | 0.655 | 0.000 | 0.596 |  |
| 1752 | 112.05 | \[97.76, 128.85\] | -1.42 | 10.04 | 0.655 | 0.000 | 0.596 |  |
| 1753 | 113.49 | \[98.82, 130.68\] | 1.29 | 10.17 | 0.687 | 0.000 | 0.596 |  |
| 1754 | 111.31 | \[96.63, 128.08\] | -1.92 | 9.98 | 0.687 | 0.000 | 0.596 |  |
| 1755 | 106.06 | \[93.31, 121.48\] | -4.71 | 9.51 | 0.655 | 0.498 | 0.596 |  |
| 1756 | 106.37 | \[92.30, 122.03\] | 0.29 | 9.53 | 0.726 | 0.498 | 0.596 |  |
| 1757 | 107.23 | \[93.31, 122.95\] | 0.81 | 9.61 | 0.726 | 0.000 | 0.596 |  |
| 1758 | 104.57 | \[89.38, 123.34\] | -2.48 | 9.37 | 0.705 | 0.000 | 0.099 |  |
| 1759 | 110.27 | \[96.14, 125.79\] | 5.45 | 9.88 | 0.795 | 0.000 | 0.099 |  |
| 1760 | 113.98 | \[100.07, 129.17\] | 3.36 | 10.22 | 0.774 | 0.000 | 0.596 |  |
| 1761 | 117.63 | \[102.42, 132.35\] | 3.20 | 10.54 | 0.735 | 0.000 | 0.596 |  |
| 1762 | 118.40 | \[103.98, 133.81\] | 0.66 | 10.61 | 0.844 | 0.000 | 0.596 |  |
| 1763 | 116.77 | \[102.38, 132.22\] | -1.38 | 10.47 | 0.806 | 0.000 | 0.596 |  |
| 1764 | 114.42 | \[100.72, 129.29\] | -2.02 | 10.26 | 0.913 | 0.000 | 0.596 |  |
| 1765 | 115.26 | \[100.81, 131.07\] | 0.74 | 10.33 | 0.726 | 0.000 | 0.617 |  |
| 1766 | 115.13 | \[101.04, 130.23\] | -0.11 | 10.32 | 0.687 | 0.498 | 0.617 |  |
| 1767 | 113.63 | \[100.01, 129.16\] | -1.30 | 10.19 | 0.726 | 0.000 | 0.617 |  |
| 1768 | 112.27 | \[98.50, 126.84\] | -1.20 | 10.06 | 0.726 | 0.000 | 0.617 |  |
| 1769 | 109.78 | \[96.86, 124.37\] | -2.22 | 9.84 | 0.785 | 0.000 | 0.617 |  |
| 1770 | 102.31 | \[90.77, 114.02\] | -6.81 | 9.17 | 0.726 | 0.000 | 0.000 |  |
| 1771 | 101.23 | \[91.39, 111.42\] | -1.05 | 9.07 | 0.726 | 0.498 | 0.596 |  |
| 1772 | 101.52 | \[91.18, 111.45\] | 0.28 | 9.10 | 0.767 | 0.000 | 0.099 |  |
| 1773 | 101.14 | \[91.85, 111.89\] | -0.37 | 9.07 | 0.726 | 0.000 | 0.099 |  |
| 1774 | 100.04 | \[90.26, 110.50\] | -1.09 | 8.97 | 0.726 | 0.000 | 0.099 |  |
| 1775 | 99.27 | \[89.86, 109.95\] | -0.77 | 8.90 | 0.726 | 0.000 | 0.099 |  |
| 1776 | 98.17 | \[88.67, 108.68\] | -1.11 | 8.80 | 0.617 | 0.000 | 0.099 |  |
| 1777 | 97.89 | \[87.46, 107.93\] | -0.28 | 8.77 | 0.617 | 0.000 | 0.099 |  |
| 1778 | 98.31 | \[88.66, 109.63\] | 0.43 | 8.81 | 0.617 | 0.000 | 0.099 |  |
| 1779 | 100.13 | \[88.77, 112.11\] | 1.85 | 8.98 | 0.692 | 0.000 | 0.099 |  |
| 1780 | 100.73 | \[88.68, 114.55\] | 0.60 | 9.03 | 0.687 | 0.000 | 0.596 |  |
| 1781 | 100.30 | \[87.92, 114.31\] | -0.42 | 8.99 | 0.687 | 0.000 | 0.099 |  |
| 1782 | 102.38 | \[86.34, 121.21\] | 2.07 | 9.18 | 0.099 | 0.000 | 0.099 |  |
| 1783 | 103.26 | \[88.96, 116.53\] | 0.86 | 9.26 | 0.774 | 0.000 | 0.099 |  |
| 1784 | 104.61 | \[91.93, 117.49\] | 1.31 | 9.38 | 0.886 | 0.000 | 0.596 |  |
| 1785 | 108.00 | \[94.14, 121.47\] | 3.25 | 9.68 | 0.892 | 0.000 | 0.596 |  |
| 1786 | 124.90 | \[107.77, 142.44\] | 15.65 | 11.20 | 0.849 | 0.000 | 0.099 |  |
| 1787 | 158.46 | \[134.31, 184.75\] | 26.87 | 14.20 | 0.655 | 0.039 | 0.000 |  |
| 1788 | 117.89 | \[102.10, 133.82\] | -25.60 | 10.57 | 0.686 | 0.000 | 0.000 |  |
| 1789 | 114.90 | \[100.52, 129.64\] | -2.53 | 10.30 | 0.735 | 0.498 | 0.099 |  |
| 1790 | 111.27 | \[96.88, 126.76\] | -3.16 | 9.97 | 0.774 | 0.498 | 0.119 |  |
| 1791 | 114.46 | \[98.90, 131.26\] | 2.87 | 10.26 | 0.806 | 0.000 | 0.217 |  |
| 1792 | 114.86 | \[99.35, 130.21\] | 0.35 | 10.30 | 0.617 | 0.000 | 0.099 |  |
| 1793 | 117.10 | \[101.25, 133.31\] | 1.95 | 10.50 | 0.880 | 0.498 | 0.099 |  |
| 1794 | 118.09 | \[102.00, 135.21\] | 0.84 | 10.59 | 0.687 | 0.498 | 0.596 |  |
| 1795 | 125.40 | \[102.69, 151.07\] | 6.19 | 11.24 | 0.596 | 0.000 | 0.000 |  |
| 1796 | 130.97 | \[105.59, 162.29\] | 4.44 | 11.74 | 0.000 | 0.000 | 0.000 |  |
| 1797 | 136.33 | \[108.65, 168.32\] | 4.10 | 12.22 | 0.843 | 0.000 | 0.000 |  |
| 1798 | 158.32 | \[126.67, 201.70\] | 16.13 | 14.19 | 0.744 | 0.000 | 0.000 |  |
| 1799 | 169.42 | \[132.28, 218.93\] | 7.01 | 15.19 | 0.000 | 0.000 | 0.000 |  |
| 1800 | 181.10 | \[140.77, 233.18\] | 6.90 | 16.23 | 0.000 | 0.000 | 0.000 |  |
| 1801 | 195.46 | \[151.66, 253.31\] | 7.93 | 17.52 | 0.675 | 0.000 | 0.000 |  |
| 1802 | 202.28 | \[158.05, 264.28\] | 3.49 | 18.13 | 0.536 | 0.000 | 0.000 |  |
| 1803 | 216.59 | \[168.75, 282.72\] | 7.08 | 19.41 | 0.177 | 0.000 | 0.000 |  |
| 1804 | 220.45 | \[166.50, 299.14\] | 1.78 | 19.76 | 0.000 | 0.000 | 0.000 |  |
| 1805 | 223.22 | \[168.45, 295.78\] | 1.26 | 20.01 | 0.573 | 0.000 | 0.000 |  |
| 1806 | 231.74 | \[169.67, 321.47\] | 3.82 | 20.77 | 0.000 | 0.000 | 0.000 |  |
| 1807 | 239.38 | \[173.51, 336.44\] | 3.30 | 21.46 | 0.039 | 0.000 | 0.000 |  |
| 1808 | 251.44 | \[182.20, 369.06\] | 5.04 | 22.54 | 0.000 | 0.000 | 0.000 |  |
| 1809 | 264.20 | \[187.53, 387.25\] | 5.07 | 23.68 | 0.000 | 0.000 | 0.000 |  |
| 1810 | 277.70 | \[196.71, 408.68\] | 5.11 | 24.89 | 0.000 | 0.000 | 0.000 |  |
| 1811 | 291.97 | \[210.69, 425.06\] | 5.14 | 26.17 | 0.000 | 0.000 | 0.000 |  |
| 1812 | 307.08 | \[216.48, 445.44\] | 5.17 | 27.53 | 0.000 | 0.000 | 0.000 |  |
| 1813 | 323.07 | \[230.20, 463.52\] | 5.21 | 28.96 | 0.000 | 0.000 | 0.000 |  |
| 1814 | 339.99 | \[244.82, 482.51\] | 5.24 | 30.48 | 0.000 | 0.000 | 0.000 |  |
| 1815 | 359.27 | \[266.65, 494.08\] | 5.67 | 32.20 | 0.498 | 0.000 | 0.000 |  |
| 1816 | 374.54 | \[277.05, 523.59\] | 4.25 | 33.57 | 0.039 | 0.000 | 0.000 |  |
| 1817 | 391.35 | \[292.58, 539.14\] | 4.49 | 35.08 | 0.021 | 0.000 | 0.000 |  |
| 1818 | 433.37 | \[323.91, 575.72\] | 10.73 | 38.85 | 0.498 | 0.000 | 0.000 |  |
| 1819 | 423.91 | \[317.15, 575.11\] | -2.18 | 38.00 | 0.536 | 0.000 | 0.000 |  |
| 1820 | 327.92 | \[252.55, 447.02\] | -22.64 | 29.39 | 0.498 | 0.000 | 0.000 |  |
| 1821 | 441.33 | \[336.24, 598.52\] | 34.58 | 39.56 | 0.498 | 0.000 | 0.000 |  |
| 1822 | 469.46 | \[352.44, 630.06\] | 6.37 | 42.08 | 0.794 | 0.000 | 0.000 |  |
| 1823 | 390.37 | \[291.10, 531.95\] | -16.85 | 34.99 | 0.744 | 0.000 | 0.000 |  |
| 1824 | 388.85 | \[291.97, 532.60\] | -0.39 | 34.86 | 0.616 | 0.000 | 0.000 |  |
| 1825 | 379.31 | \[287.21, 507.35\] | -2.45 | 34.00 | 0.723 | 0.000 | 0.000 |  |
| 1826 | 429.49 | \[314.57, 584.02\] | 13.23 | 38.50 | 0.829 | 0.498 | 0.000 |  |
| 1827 | 377.53 | \[284.92, 510.10\] | -12.10 | 33.84 | 0.829 | 0.710 | 0.000 |  |
| 1828 | 366.07 | \[278.56, 498.58\] | -3.04 | 32.81 | 0.898 | 0.710 | 0.000 |  |
| 1829 | 384.01 | \[288.95, 522.83\] | 4.90 | 34.42 | 0.898 | 0.710 | 0.000 |  |
| 1830 | 384.35 | \[289.12, 517.24\] | 0.09 | 34.45 | 0.898 | 0.710 | 0.000 |  |
| 1831 | 357.91 | \[271.98, 478.08\] | -6.88 | 32.08 | 0.898 | 0.710 | 0.000 |  |
| 1832 | 338.43 | \[252.20, 465.75\] | -5.44 | 30.34 | 0.898 | 0.710 | 0.000 |  |
| 1833 | 328.54 | \[248.30, 450.98\] | -2.92 | 29.45 | 0.918 | 0.710 | 0.000 |  |
| 1834 | 314.50 | \[232.43, 434.08\] | -4.27 | 28.19 | 0.898 | 0.710 | 0.000 |  |

Complete annual nominal provisioning-cost index, conditional 90% intervals, and support shares, 1700–1834

# Historical chronology and provenance

Figure 5 and Section 7 draw on three tiers of historical evidence, none involving new inspection of physical archival folios in Cape Town or The Hague. Pre-1792 colonial journal references come from an electronic transcription of the Dutch Cape daily journal whose source and editor could not be identified (worksheet `vc_datastel (v3) UBUNTU-na Exce`, extracted via into ). The workbook contains 49,656 rows dated 14 December 1651 to 30 November 1791, supplying 33,202 rows on 33,200 distinct dates from 1700 onward, with 1790 absent and no entries after November 1791. Its `id` field (such as `vc-1786-365`) is a dataset identifier rather than a verified archival call number. Every Dutch passage cited from this workbook was checked literally against the transcription, and English translations are working translations for this paper. Across the 24 selected entries audited against their written Dutch weekdays (), 23 agree; one entry (`vc-1781-172`, dated `1781-06-21`, a Thursday, headed *Dingsdag 21*) has an unresolved weekday conflict, so exact-day references to the 1781 French troop arrival use the unambiguous 25 June and 3 July entries (`vc-1781-176` and `vc-1781-184`). Contemporary settler correspondence comes from Hendrik Cloete’s Dutch letters to Hendrik Swellengrebel Jr. in Schutte (1982), checked directly against the Dutch text via DBNL rather than the editorial English summary on p. 395. Institutional, fiscal, and post-1791 monetary dates come from later scholarly studies and theses (Swart 1953; Krause 1955; Duin and Ross 1987; Baartman 2011, 2015; Niekerk 2015); Council of Policy resolutions (such as the August 1724 wine-tariff resolutions in Krause (1955, 96)), official procurement changes (such as the 1743 wheat purchase-price cut from eight to seven guilders per muid in Duin and Ross (1987, 31)), and the 9 October 1779 burgher petition (WCARS C 2689, reported by Baartman (2011, 32–34)) are cited through those secondary works rather than claimed as inspected originals.

The quotation in Section 7 comes from the year-end Cape daily journal entry of 31 December 1786 (dataset ID `vc-1786-365`, row 48,227, *Sondag 31*), signed at the foot by sworn clerk G. G. Diemel (*G.G. Diemel, gesw: clercq / gezw: clercq*). Reviewing the year’s events, the entry attributes threatened famine early in 1786 to a failed grain crop (*door een mislukt koorn gewasch*) and notes an unfulfilled February 1786 wheat and flour contract with a North American captain. Emergency grain and rice shipments requested from Mauritius (`vc-1786-271`, 28 September; `vc-1786-272`, 29 September) and Batavia (`vc-1786-279`, 6 October) spared the colony a total lack of bread, of which the poor community had already felt a foretaste owing to the gradually increasing ‘scarcity and dearness of grain’ (*schaarsheid en duurte van ’t koorn*; ), and the new local harvest underway at year-end was turning out favourably (). Subsequent entries record Company-chartered wheat arrivals from Texel aboard *de Jonge Jacob* on 29 January 1787 (`vc-1787-29`), *Dordrecht* on 3 February (`vc-1787-34`), and *Oost Zaandam* on 26 February (`vc-1787-57`). Independently, Cloete’s Letter XXXVII (*Nouvelles over 1787 en 1788*, Schutte (1982, 243–44)) reports a good 1787 winter and harvest and easing livestock prices after widespread rain, whereas his Letter XXXII mention of a May 1786 *koorn* auction at widow Mostert’s estate on p. 222 is not used as an external price check because overlap with the Orphan Chamber corpus is unverified. Table J1 lists all ten dated episodes plotted in Figure 5.

| Lane and episode | Years | Source tier | Verified locator | Interpretive scope |
|:---|:--:|:---|:---|:---|
| Disease: Smallpox | 1713 | Transcribed journal |  Nov 1713 (`vc-1713-332`, row 21,535) | Epidemic aftermath and Khoikhoi harvest-labour loss; opposing demand and supply channels |
| Disease: Smallpox | 1755 | Transcribed journal |  May, 7 Jul 1755 (`vc-1755-140`, `-188`; rows 36,683, 36,731) | Documented epidemic in town and Company slave lodge; net price effect unsigned |
| Disease: Smallpox | 1767 | Transcribed journal |  May 1767 (`vc-1767-125`, row 41,050) | Documented epidemic; contemporary ship-laundry account not modern epidemiology |
| Military: French troops | 1781–1784 | Transcribed journal; thesis |  Jun, 3 Jul 1781 (`vc-1781-176`, `-184`); 13, 16 Apr 1784 (`vc-1784-104`, `-107`); Swart (1953, 3–5, 9–10) | Allied garrison reinforcement (not occupation); plausible demand channel, not identified |
| Money: Paper rixdollars | 1782 | Scholarly thesis | Swart (1953, 3–5); stamped parchment issue 30 Apr / 6 May 1782 | Emergency wartime note issue; no immediate persistent inflation break inferred |
| Food: Grain scarcity / relief | 1786–1787 | Transcribed journal |  Dec 1786 (`vc-1786-365`); relief wheat 29 Jan, 3 & 26 Feb 1787 (`vc-1787-29`, `-34`, `-57`) | Shortage and relief span 1786–1787; 1786 entry also reports improving year-end harvest |
| Government: British occupation | 1795 | Scholarly thesis | Swart (1953, 21); surrender 16 Sep 1795 | Regime transition coinciding with VOC ledger end and post-1795 quote sparsity |
| Government: Batavian rule | 1803 | Scholarly thesis | Swart (1953, 46); early-1803 currency instructions | Year-level regime marker; exact handover day not pinned in reviewed passage |
| Government: British return | 1806 | Scholarly thesis | Swart (1953, 75); local capitulation 10 Jan 1806 | Year-level regime marker; does not conflate stages of colonial surrender |
| Money: Sterling reform | 1825–1826 | Scholarly thesis | Swart (1953, 602–4); Order-in-Council 23 Mar 1825, Ord. No. 2 of 6 Jun 1825, effective 1 Jan 1826 | Enactment (1825) vs local effect (1826); reference point path declines from 1822, though exact peak ordering vs reform is uncertain; model schedule unchanged |

Dated historical episodes plotted in Figure 5 and source provenance

*Notes:* Compiled from . Episodes span whole calendar years as descriptive context rather than estimated treatment effects.

# References

Baartman, Teunis. 2011. “Fighting for the Spoils: Cape Burgerschap and Faction Disputes in Cape Town in the 1770s.” {PhD} thesis, University of Cape Town. <http://hdl.handle.net/11427/10146>.

Baartman, Teunis. 2015. “Dutch Contexts of Cape Burgher Protests.” *New Contree* 73: 40–60.

Duin, Pieter van, and Robert Ross. 1987. *The Economy of the Cape Colony in the Eighteenth Century*. Intercontinenta 7. Centre for the History of European Expansion.

Helske, Jouni. 2017. “KFAS: Exponential Family State Space Models in R.” *Journal of Statistical Software* 78 (10): 1–39. <https://doi.org/10.18637/jss.v078.i10>.

Krause, Gideon Jacobus. 1955. “Drankpagte Gedurende Die Eerste Honderd Jaar van Die Bewind van Die N.O.I.K. Aan Die Kaap.” {MA} dissertation, Universiteit van die Oranje-Vrystaat.

National Institute of Standards and Technology. n.d. *NIST Guide to the SI, Appendix B.8: Factors for Units Listed Alphabetically*. Special Publication 811. <https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors/nist-guide-si-appendix-b8>.

Niekerk, J. P. van. 2015. “Of Naval Courts Martial and Prize Claims: Some Legal Consequences of Commodore Johnstone’s Secret Mission to the Cape of Good Hope and the ‘Battle’ of Saldanha Bay, 1781 (Part 1).” *Fundamina* 21 (2). <https://doi.org/10.17159/2411-7870/2015/v21n2a11>.

Schutte, G. J., ed. 1982. *Briefwisseling Oor Kaapse Sake 1778–1792*. Second Series 13. Van Riebeeck-Vereniging.

Swart, H. G. 1953. “Developments in Currency and Banking at the Cape Between 1782 and 1825, with an Account of Contemporary Controversies.” {PhD} thesis, University of Cape Town.

Theal, George McCall, ed. 1901. *Records of the Cape Colony from March 1811 to October 1812*. VIII. William Clowes; Sons for the Government of the Cape Colony.

Theal, George McCall, ed. 1904. *Records of the Cape Colony from November to End of December 1825*. XXIV. William Clowes; Sons for the Government of the Cape Colony.

Theal, George McCall, ed. 1905. *Records of the Cape Colony from December 1827 to April 1831*. XXXV. William Clowes; Sons for the Government of the Cape Colony.

Zwart, Pim de. 2013. “Real Wages at the Cape of Good Hope: A Long-Term Perspective, 1652–1912.” *Tijdschrift Voor Sociale En Economische Geschiedenis* 10 (2): 28–58. <https://doi.org/10.18352/tseg.198>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This is the supplementary material for Fourie, Johan. 2026. “Inflation in the long eighteenth-century Cape Colony.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of OpenAI models (transcription screening and R code), Google Gemini (writing and editing), Anthropic Claude (figures and consistency checks) and refine.ink (reviewing); the author designed the study, reviewed all outputs and text, and takes full responsibility for the article. Cite the paper, not this supplement.
