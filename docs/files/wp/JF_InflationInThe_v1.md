---
abstract: |
  Between 1700 and 1834, the Cape Colony shifted from Dutch East India Company administration to wartime paper money and British sterling reform. Existing Cape price series convert fragmentary records into silver grammes for international real-wage comparisons, obscuring domestic inflation in the local rixdollars used for colonial wages, credit, and estates. I construct an annual nominal provisioning-cost index in Cape rixdollars for a fixed nine-good basic consumption basket excluding housing. Audited Company and colonial price compilations join Orphan Chamber estate auction rolls inside a hierarchical state-space model that reconciles disparate sources across persistent reporting gaps. Conditional on baseline currency and source-offset assumptions, colonial prices passed through four regimes. Gradual pre-1770 deflation reached a 1770s floor, and late-Company calm held apart from a brief late-1780s grain spike. In the baseline reconstruction, sustained paper-era inflation lifted basket costs more than threefold after 1795 into an early-1820s high-cost episode, followed by partial deflation whose exact onset relative to the 1825–1826 sterling peg remains uncertain and left prices far above late-Company levels. The reconstruction provides an explicit domestic deflator and joint trajectory draws for colonial economic history.
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: Inflation in the long eighteenth-century Cape Colony[^2]
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_InflationInThe_v1.pdf.


**Keywords:** inflation; cost of living; price index; state-space models; paper money; Dutch East India Company; Cape Colony

**JEL codes:** N17; N37; E31; C32

# Introduction

Between 1700 and 1834, the Cape Colony passed from Dutch East India Company (*Vereenigde Oostindische Compagnie*, or VOC) administration through Batavian rule to permanent British governance. Company clerks kept internal ledgers in guilders, whereas settlers, farmworkers, urban artisans, and private creditors reckoned everyday obligations in Cape rixdollars (Swart 1953; Duin and Ross 1987; Du Plessis and Du Plessis 2012). Stamped paper rixdollars entered circulation during wartime coin shortages in 1782 (Swart 1953; South African Reserve Bank n.d.). Repeated note issues after 1795 accompanied steep external depreciation until imperial authorities fixed the rixdollar in sterling in 1825–1826 (Swart 1953; Zwart 2013; Graham 2021). Economic historians have assembled rich micro-evidence on Cape wealth, farm output, and living standards across this transition (Fourie 2013; Fourie and Zanden 2013; Fourie and Garmon 2023). Deflating nominal rixdollar sums into domestic purchasing power still lacks an audited annual price index in local money of account.

In this paper, I construct an annual nominal provisioning-cost index for the Cape Colony from 1700 to 1834, pricing a fixed nine-good staple basket in Cape rixdollars (Zwart 2013). Rather than taking existing compilations at face value, I audit compiled Company and colonial price tables alongside digitised Orphan Chamber (*Weeskamer*) estate auction rolls. That audit removes duplicated auction summaries, customs export unit values, military supply schedules, and compiler date slips, and checks auction text parsing on a stratified sample. No single record spans the 1795 end of Company rule continuously, and twelve calendar years during the paper-money era lack any retained consumption quote. To link disparate sources without arbitrary splices, a linear state-space model separates persistent commodity trends from static source offsets, role-specific noise, and short-lived grain spikes (Helske 2017).

Conditional on baseline currency conversions and source priors, nominal provisioning costs trace four regimes rather than a steady upward drift. Across the first seven decades of the eighteenth century, nominal staple costs declined gradually to their colonial floor in the 1770s. Late-Company prices stayed near that floor apart from a sharp, brief grain jump in 1786–1787, even after paper rixdollars first entered circulation. Sustained inflation belonged to the post-1795 paper-money era, when baseline basket costs more than tripled into an early-1820s high-cost episode. Along the reference point path, nominal deflation began between 1822 and 1824 and continued into the early 1830s. Diffuse peak dates leave uncertain whether reversal started before or around the 1825–1826 sterling peg, and 1834 prices remained far above their late-Company level. Alternative specifications varying regime breaks, post-1795 source priors, persistent administrative errors, and currency parities preserve the broad signs of pre-1770 decline, post-1795 surge, and incomplete post-1822 reversal. By contrast, the 1787 grain spike depends on Company valuations and eight specifications place the 1818–1824 multiple below three. Matched holdout experiments also show mixed predictive gains concentrated in disconnected components and noisy overlap splices rather than broad superiority over simple interpolation. Known-truth simulations show near-nominal coverage across paths drawn from the model prior, yet expose weak anchor and short-horizon coverage on a single fixed trajectory and isolate extra distortions from source wedges and persistent official errors.

This paper contributes first to the quantitative economic history of the eighteenth- and early nineteenth-century Cape Colony. Studies built on probate inventories, tax censuses, and colonial accounts have documented substantial settler wealth and compared Cape living standards over time and against Atlantic benchmarks (Fourie 2013, 2014; Fourie and Zanden 2013; Fourie and Garmon 2023). Comparing wages, credit contracts, estate totals, and farm revenues across decades requires separating domestic price movements from real economic change. A continuous rixdollar provisioning index supplies that domestic deflator without claiming international purchasing-power parity. Separate Orphan Chamber companions for secondhand household durables and auctioned enslaved people also show why estate valuations cannot proxy for consumer inflation, especially where auction prices capitalised coercive claims over people (Du Plessis et al. 2015; Graham 2021).

A second contribution links comparative silver-wage measurement to local colonial monetary history. International real-wage studies price standardised subsistence baskets and convert local currencies into grammes of fine silver (Allen 2001, 2017; Zwart 2013), drawing on Company accounts also used to study Cape salaries (Du Plessis and Du Plessis 2012). Bullion conversion suits cross-country comparisons, but read domestically it hides most post-1795 rixdollar inflation behind external exchange depreciation and introduces mechanical exchange-schedule jumps. From the auction side, Walters et al. (2026) built annual acquisition indices for 1718–1812 from Orphan Chamber rolls and noted that estate bundles do not represent household budgets. Unlike European indices anchored in surviving budget surveys (Horrell 2023), Cape records lack representative expenditure shares, so pricing an explicit ex-housing staple basket states clearly what the index measures and what it omits.

A third contribution shows how historical price series can be reconstructed transparently across severe reporting gaps. Separating shared nominal drift from relative-price noise requires explicit statistical structure (Reis and Watson 2010), and missing quotes combined with uneven product trends can distort conventional index formulas (Ivancic et al. 2011; Auer and Weinand 2026). Rather than proposing a new estimator, I pair standard state-space smoothing (Helske 2017) with fixed-parameter pass-through diagnostics, comparable likelihood checks, out-of-sample holdouts, and exported joint posterior draws. Those joint draws let downstream researchers compute multi-year growth rates, decadal averages, and peak-timing probabilities properly instead of treating annual error bands as independent.

Section 2 sets out Cape monetary conventions and basket boundaries. Section 3 describes the price sources, the audit exclusions, and the 1795 coverage gap. Section 4 presents the state-space model, post-1795 identification, and empirical validation. Section 5 analyses the four colonial price regimes and joint timing inference, Section 6 examines model sensitivities and companion series, and Section 7 discusses historical context and practical deflation guidance.

# Money and basket scope

## Cape money of account

The choice of numeraire determines whose economic experience a price index records. Throughout the eighteenth and early nineteenth centuries, private contracts, probate inventories, estate auctions, and local credit at the Cape were denominated in Cape rixdollars (*rijksdaalders*, Rd), divided into eight skillings or 48 heavy stuivers (Swart 1953; Du Plessis and Du Plessis 2012). Company clerks, by contrast, kept internal VOC books in account guilders of 20 stuivers, and nineteenth-century British compilers often recorded prices in sterling or silver equivalents (Zwart 2013). Domestic inflation measurement requires expressing these records in nominal Cape rixdollars and stating openly where conversions rest on convention.

Before 1795, translating VOC account guilders into Cape rixdollars turns on the distinction between heavy and light money (Zwart 2013). Under the heavy-money convention of 48 stuivers per rixdollar and 20 stuivers per guilder, one Cape rixdollar equals 2.4 account guilders. Under the Cape light-guilder reckoning of 16 stuivers, one rixdollar equals 3.0 guilders. Arithmetic checks on all transcribed VOC ledger lines verify exact 20-stuiver bookkeeping inside Company accounts (Appendix C), but internal bookkeeping alone cannot settle local rixdollar parity. A conversion of 3.0 instead of 2.4 guilders per rixdollar lowers a fixed guilder quote by 20%, whereas moving from 3.0 to 2.4 raises it by 25%. That shift rescales pre-1795 guilder prices and the 1770s reference base together, leaving pre-1795 index numbers almost unchanged and lifting post-1795 rixdollar splices against a lower base. The reference reconstruction uses 2.4 guilders per rixdollar to match the inherited accounting baseline and tests 3.0 guilders per rixdollar in Section 6.

Wartime fiscal strain turned the Cape rixdollar from a metallic unit of account into an unbacked colonial paper currency. Severe coin shortages during the Fourth Anglo-Dutch War led Governor Joachim van Plettenberg to issue stamped parchment rixdollar notes in 1782 (Swart 1953; South African Reserve Bank n.d., 3–5). Partial redemptions followed in the mid-1780s, but note creation resumed in the late 1780s and expanded sharply under the first British occupation (1795–1803), Batavian rule (1803–1806), and the second British occupation from 1806 onward (Swart 1953; Zwart 2013; Graham 2021). On London exchange markets, the paper rixdollar fell from its four-shilling par ($0.200\text{ GBP/Rd}$) in 1795 toward one shilling and sixpence ($0.075\text{ GBP/Rd}$) by the early 1820s. Imperial authorities enacted that devalued rate by Order-in-Council in March 1825 and Cape Ordinance in June 1825, taking local legal effect on 1 January 1826 (Swart 1953, 602–4).

Most of the 661 retained consumption observations enter in native Cape rixdollars, unwound native-rixdollar entries, pre-1795 Company guilders, or post-1824 newspaper quotes inverted from fixed sterling-silver equivalents (Appendix C). Thirty-seven observations from 1822–1834 – thirty-five compiled from Neumark for butter, soap, and candles, plus two Blue Book wheat entries – come from sterling-labelled columns converted via the dated sterling-per-rixdollar schedule ($0.0719$ to $0.0781\text{ GBP/Rd}$ across those years). Neither Neumark’s printed volume nor the original Blue Books were inspected in the archive. If those sources originally recorded sterling, the dated schedule recovers current rixdollars up to exchange-rate error. Because the observed 1822–1834 exchange rates span only about $0.08$ log points around the $0.075$ sterling peg, a compiler who had converted native rixdollars into sterling at a fixed parity would introduce mainly a constant level error on those late-sample series rather than a wide time-varying drift. Proper Gaussian offset priors only partly absorb constant level shifts, so Section 6 tests scenarios excluding all 37 rows or converting them at fixed parities.

## The provisioning basket

Without household expenditure surveys, historical cost-of-living indices price a fixed annual bundle of basic staples rather than a budget-share consumer price index (Allen 2001, 2017; International Labour Organization et al. 2020; Zwart 2013). Standard welfare measurement also separates durable asset purchases from recurring consumption flows (Amendola and Vecchi 2022). Table 1 lists the nine consumables and annual physical quantities associated with the Cape bare-bones basket of Zwart (2013): wheat ($179\text{ kg}$), beans ($20\text{ kg}$), meat ($5\text{ kg}$), butter ($3\text{ kg}$), soap ($1.3\text{ kg}$), cotton cloth ($3\text{ m}^2$), candles ($1.3\text{ kg}$), lamp oil ($1.3\text{ litres}$), and fuel ($3.0\text{ MBtu}$; Appendix C documents unit conversions and the $193.5\text{ kg}$ wheat check). Diets and market reliance varied across free burghers, urban labourers, Khoikhoi workers, and self-provisioning farms. The index therefore prices a transparent reference bundle rather than claiming to match every household’s budget.

Three boundaries keep this provisioning concept clean. Housing rent is omitted rather than approximated by a constant 5% surcharge (Allen 2001; Bolhuis et al. 2022). Continuous urban rent series do not survive for eighteenth-century Cape Town, and rural loan-farm (*opstal*) sales price farm buildings and land improvements rather than annual shelter (Fourie 2013). A constant percentage surcharge leaves a single-basket index unchanged and overstates its coverage.

Secondhand household durables are tracked as a separate Orphan Chamber companion index rather than folded into daily provisions. Estate auctions record hammer prices for used furniture, pots, kettles, plates, and tools sold when households dissolved, mixing age, wear, and metal scarcity with episodic replacement demand (International Labour Organization et al. 2020; U.S. Bureau of Labor Statistics 2026). Auction prices for enslaved people are excluded altogether from living-cost measurement and reported solely as a coercive capital-asset companion. Hammer prices on Orphan Chamber rolls measure slaveholders’ capitalised claims over human beings (Du Plessis et al. 2015; Graham 2021), not household consumption.

# Price sources and audit

## Compiled records and auctions

The dataset combines two digital repositories in the workspace without new inspection of physical archival manuscripts in Cape Town or The Hague (Appendix A). One repository contains the Global Price and Income History (GPIH) compilations for the Cape associated with Zwart (2013), preserving dated commodity columns, internal conversion formulas, and transcribed VOC ledger entries. Rather than adopting the pre-aggregated silver index, I extract all dated commodity entries and transcribed Orphan Chamber cloth quotes from 1700 to 1834 with their recorded source attributions, units, currencies, and transaction roles.

The second repository consists of project extractions from digitised Orphan Chamber auction rolls (*MOOC 10*), which record public estate sales in native rixdollars, skillings, and stuivers. Rule-based text parsers isolate single-good lots with explicit quantities and discard multi-item bundles sold for one combined sum. Within each auction document and unit specification, lot prices collapse to medians, limiting individual lot outliers and recording how many auctions support each annual cell.

Several upstream candidate folders for grain and non-consumption assets carry directory labels from an earlier large-language-model screening step whose prompts and logs were not preserved, whereas the consumer-soap and household-durable folders carry no such label and model involvement there is not established from preserved records (Appendix A). To check XML lot parsing directly, a stratified reread audited 103 probability-sampled rows across the 1700–1834 grain and soap frames, alongside ten targeted boundary and follow-up rows outside the sample-rate denominators (Appendix B). Extraction rules were known beforehand and packets followed sampling strata without dispositions, so this exercise is a partially masked internal parsing check rather than a blind human archival audit. Reread classifications matched every sampled wheat lot, non-retained grain lot, and retained soap lot. Two sampled non-retained soap rows had explicit pound weights missed by formatting rules, implying a 0.44% Horvitz–Thompson disagreement rate across the 625-row non-retained soap frame (Appendix Table B1). Targeted follow-up on the remaining weight-labelled soap candidates identified two further omitted lots, yielding one Dutch-pound lot in 1819 and three English-pound lots in 1830 across two added soap observations.

## Source and currency audit

The compiled commodity tables and project auction medians yield 1,122 candidate rows between 1700 and 1834, which pre-estimation audit rules narrow to 661 primary consumption observations (Appendix Table B2). Every exclusion rests on source type, product comparability, or currency provenance rather than model fit.

Summary auction cells on the compiled tables (including entries citing Du Plessis and Du Plessis (2012)) are dropped where lot-level Orphan Chamber extractions supply primary medians. Ten transcribed cloth entries through 1822 stay in the panel and are tested by exclusion because raw XML cloth parsing is unavailable. Explicit Company and government purchase series are excluded so monopsony or contract procurement schedules are not mingled with sales and market quotes. Unqualified *koorn* auction lots are likewise held out of baseline wheat because colonial clerks used *koorn* for both wheat and other grains, and are restored in a broad-grain sensitivity check. Earlier constant-price export valuations (Duin and Ross 1987), mixed-currency series without annual flags, raw wax, coconut oil, and arithmetic unit slips are also removed.

Printed volumes of Theal’s *Records of the Cape Colony* and compiler notes identify seven post-1795 non-consumption entries that had previously stood in for retail prices (Appendix B). Five post-1824 candle and oil entries trace to customs import, export, and re-export unit values (Theal 1904, 1905) or an exported oil notation, and two 1811–1812 candle entries come from an army commissariat return priced at a fixed bills premium (Theal 1901, 209). Once those rows are removed, lamp oil has no observations after 1785 and Colonial Blue Books supply just three primary cells in 1828 and 1833, limiting exposure to administrative return errors noted elsewhere (Westland 2022).

Two internal checks complete the primary panel. On the compiled butter table, twelve post-1820 observations citing Neumark had been shifted forward by one year against the raw Neumark transcription in the same compilation, omitting 1834. Restoring the raw-transcription dates corrects that slip without claiming inspection of Neumark’s printed book. In January 1787, the sharpest pre-1795 wheat jump – 23.15 guilders per muid – traces to a transcribed Gouda ledger line with exact division arithmetic, though whether it records a local sale or an emergency ship-supply valuation cannot be settled without the Hague manuscript (Zwart 2013, 42–43, fn. 65). I keep the 1787 entry in the reference panel and test its removal in Section 6.

|           |          |         |       |       |        |          |          |         |
|:----------|---------:|:--------|------:|------:|-------:|---------:|---------:|--------:|
| Commodity | Quantity | Unit    | 1770s | Obs.  | Market |   Source | Channel- | Overlap |
|           |          |         | share | years |  years | channels |    years |  comp.  |
| Wheat     |    179.0 | kg      | 0.498 |   110 |     58 |       18 |      190 |       3 |
| Butter    |      3.0 | kg      | 0.118 |    40 |      0 |        7 |       44 |       4 |
| Beans     |     20.0 | kg      | 0.099 |    97 |      9 |        5 |      101 |       3 |
| Fuel      |      3.0 | MBtu    | 0.076 |    20 |      9 |        5 |       20 |       5 |
| Cotton    |      3.0 | m$^2$ | 0.071 |    32 |      3 |       11 |       48 |       6 |
| Candles   |      1.3 | kg      | 0.069 |    23 |      0 |        4 |       23 |       4 |
| Soap      |      1.3 | kg      | 0.039 |    48 |     20 |        9 |       63 |       3 |
| Meat      |      5.0 | kg      | 0.021 |    95 |      0 |        7 |      114 |       4 |
| Oil       |      1.3 | litre   | 0.011 |    29 |      0 |        3 |       29 |       3 |
| Total     |        – | –       | 1.000 |   123 |     66 |       69 |      632 |      35 |

Provisioning basket quantities, base weights, and channel coverage, 1700–1834

*Notes:* Physical quantities follow the nine-good Cape bare-bones basket associated with Zwart (2013); housing, durables, and enslaved-person prices are excluded, and Appendix C documents unit conversions and the $179\text{ kg}$ versus $193.5\text{ kg}$ wheat convention. The 1770s share evaluates fixed quantities at smoothed reference prices (mean 1770–1779 cost $8.96\text{ Rd}$, conditional on offset priors and conversions rather than observed household budgets). Within-year channel aggregation of 661 retained rows yields 632 channel-years across 69 compiled channels (62 distinct source labels). Overlap components count connected groups of channels sharing at least one observation year for the same good.

## Coverage and the 1795 gap

Within-year aggregation of the 661 retained observations produces 632 channel-year cells across 69 compiled model channels, 123 observed calendar years, and 66 years with auction or newspaper market quotes (Table 1). Each model channel pairs a compiled series or auction specification with a consistent unit and institutional role – spanning 62 distinct source labels – rather than representing an independently verified archival volume. In the reference design, official administrative series split at the 1795 end of VOC rule ($J = 69$). An exploratory 1770 split is dropped because no 1770 Cape accounting reform is documented, and a constant-offset specification across 1700–1834 ($J = 65$) is carried alongside as a co-equal comparison.

*[Figure not reproduced here — see JF_InflationInThe_v1.pdf]*
*Notes:* Each row represents one of the 69 compiled model channels grouped by commodity in descending 1770s weight, not an archival document count. Coloured tiles mark retained channel-years by source family, and the dashed vertical separates 1794 and 1795. Shaded rows highlight the five unsplit channels observed on both sides of 1795; black connectors link each bridge’s nearest pre- and post-1795 quotes (8 to 65 years apart, with cotton spanning 65 years) and do not indicate continuous observations.

Compiled channel coverage and cross-1795 bridge structure, 1700–1834

Figure 1 shows why reconstructing colonial inflation is an identification problem as well as a data-collection task. Same-good overlap across sources is sparse, dividing the 69 channels into 35 disconnected overlap components, including 26 channels that never share a year with another series for the same staple (Appendix D). Coverage also thins abruptly after Company ledgers end in 1795. Every year from 1700 to 1795 has at least one retained quote, whereas twelve calendar years between 1795 and 1824 contain zero quotes for any good (1796, 1799, 1800, 1804, 1806, and 1808–1814). Only five unsplit channels observe prices both before and after 1795 – one Neumark butter series, one transcribed probate cloth series spanning a 65-year gap, two soap series, and explicit wheat auctions – making explicit statistical bridging essential.

# Econometric method

## Reconciling sources and gaps

Different colonial records price different points in the distribution chain. Company ledgers record administrative transfer or issue values, newspapers quote urban wholesale or retail prices, and Orphan Chamber rolls record estate auction hammer prices. Let $y_{j,t}$ denote the natural log rixdollar price per standard unit in channel $j$ and year $t$. Each observation links to the latent annual log price $\theta_{k(j),t}$ of commodity $k(j)$ through
$$
\begin{equation}
    y_{j,t} = \theta_{k(j),t} + \alpha_j + u_{j,t} + \varepsilon_{j,t},
    \label{eq:obs}
\end{equation}
$$
where $\alpha_j$ is a time-invariant channel offset capturing persistent level differences across sources, $u_{j,t}$ is an optional persistent official measurement error, and $\varepsilon_{j,t}$ is transient observation noise whose variance depends on source role (auction, official, or other compiled series) and scales inversely with auction document counts capped at five.

Latent log commodity prices combine persistent random-walk trends $\mu_{k,t}$ with an independent annual harvest-spike term $\psi_t$ for wheat ($k = k_W$):
$$
\begin{equation}
    \theta_{k,t} = \mu_{k,t} + \mathbb{I}(k = k_W)\,\psi_t, \qquad \mu_{k,t+1} = \mu_{k,t} + \eta_{k,t}.
    \label{eq:trend}
\end{equation}
$$
Annual trend innovations $\eta_{k,t}$ combine a shared nominal shock across all nine goods (standard deviation $\sigma_c$) with good-specific relative-price drift ($\sigma_{\text{rel}}$, plus an extra persistent wheat term $\sigma_w$). The transitory shock $\psi_t$ lets one-year grain crises or emergency import spikes revert without forcing permanent steps or pulling unquoted goods upward. Initial commodity levels carry an exact diffuse prior, and channel offsets receive a Gaussian prior centred at zero with standard deviation $\tau_\alpha = 0.50$ in the reference fit (Helske 2017) (exact matrices, parameter estimates, and numerical checks appear in Appendix E). Diffuse initial trends do not make price levels purely data-anchored, because offset priors and currency or unit conversions still shape inferred levels across disconnected series. Cross-good correlation ($\sigma_c > 0$) is likewise not required mathematically to bridge missing years within a good, but lets unquoted staples share common nominal drift estimated from observed goods.

Exact-diffuse log-likelihood comparisons across specifications sharing the 632 observed cells highlight a central feature of administrative price schedules (Appendix Table E2). Official VOC and colonial series contain multi-year stretches of unchanged entries alongside persistent administrative wedges. Per-channel first-order autoregressive official errors ($u_{j,t} = \rho u_{j,t-1} + \xi_{j,t}$ with $\rho = 0.80$, excluded from target commodity prices $\theta_{k,t}$) improve the negative log-likelihood from 167.04 to 149.27 and 149.96 without adding estimated parameters. A tighter offset prior scale ($\tau_\alpha = 0.25$) likewise fits conditionally better (158.53) than the externally fixed $\tau_\alpha = 0.50$, whereas constant offsets across 1795 fit almost identically (167.03). The data therefore favour persistent official errors materially over independent annual noise, though uncalibrated likelihood gaps are not formal hypothesis tests or automatic historical model selection rules. The independent-error model with $\tau_\alpha = 0.50$ serves instead as a transparent reference reconstruction – where $\tau_\alpha = 0.50$ simply allows wider independent source offsets rather than providing blanket protection against misspecification – and persistent-error and alternative-prior series are released alongside it.

At smoothed log commodity prices $\hat{\theta}_{k,t}$, the nominal basket cost is $\hat{C}_t = \sum_{k=1}^9 q_k \exp(\hat{\theta}_{k,t})$. Normalising by its 1770–1779 mean $\bar{C}_{1770\text{s}}$ defines the annual point index
$$
\begin{equation}
    I_t = 100 \times \frac{\sum_{k=1}^9 q_k \exp(\hat{\theta}_{k,t})}{\bar{C}_{1770\text{s}}},
    \label{eq:index}
\end{equation}
$$
and annual percentage changes follow from $I_t / I_{t-1} - 1$. Random-walk trends and static channel offsets create strong positive correlation across years, so pointwise annual bands cannot be differenced or divided across dates. I draw 1,000 complete posterior trajectories from the conditional state-space smoother, renormalise each trajectory to its own 1770–1779 mean, and evaluate all multi-year ratios, growth rates, and peak-year probabilities inside each draw.

## Identifying post-1795 levels

When two series for the same good overlap in time, their observed price gap informs the difference between their offsets $\alpha_j$. Across the 1795 break, however, Company ledgers end and post-1795 Cape Archives series, compilations from Neumark and Theal, Blue Books, and newspapers take over. Suppose post-1795 sources systematically quoted retail or open-market prices above pre-1795 Company valuations. Under independent mean-zero offsets, shrinking 23 separate post-1795 non-bridging channels (spanning 21 distinct source labels) independently toward zero averages down their individual offsets and passes roughly half of a uniform source wedge into the 1820–1824 basket index (Appendix D).

Section 6 relaxes offset independence in two ways: introducing a shared post-1795 offset factor across either all 23 post-1795 non-bridging channels or the 16 channels whose source columns have no pre-1795 retained observations, and shifting their prior mean upward or downward by fixed multiplicative factors. At fixed reference variance parameters, analytical smoother calculations in Appendix D (Appendix Figure D1) show why no single prior solves sparse bridging for free. A shared post-1795 factor at $\gamma = 0.50$ cuts pass-through from a uniform source wedge roughly sevenfold, but sparse cross-1795 overlap causes the smoother to absorb part of a genuine post-1795 inflation jump into that shared offset as well. Loaded and unloaded channels overlap directly in only four to seven same-year cells, and static loading maps do not cover unsplit series such as Neumark butter or time-varying currency or quality drifts within a bridging channel. These alternatives therefore act as assumption-conditioned scenario responses rather than identified bounds or empirical estimates of a retail markup.

## Validation and simulation

|  |  |  |  |  |  |
|:---|:---|---:|---:|---:|---:|
| Holdout family | Baseline method | Folds | Unique | Mean fold | Share folds |
|  |  |  | cells | $\Delta$RMSE | model better |
| Nine-good block (1 year) | Independent commodity drift | 5 | 21 | 0.013 | 0.00 |
| Nine-good block (5 years) | Independent commodity drift | 6 | 131 | -0.019 | 0.50 |
| Nine-good block (10 years) | Independent commodity drift | 6 | 283 | -0.014 | 0.67 |
| Shifted 1795–1824 sparse mask | Independent commodity drift | 3 | 343 | -0.001 | 0.67 |
| Shifted 1795–1824 sparse mask | Uncalibrated good-level interp. | 3 | 343 | 0.002 | 0.33 |
| Shifted sparse mask (interp. cells) | Within-channel interpolation | 3 | 234 | 0.027 | 0.33 |
| Smaller disconnected components | Independent commodity drift | 11 | 64 | -0.108 | 0.55 |
| Single-channel overlap block | Donor-channel overlap splice | 7 | 35 | -0.202 | 0.57 |

Matched out-of-sample quote-prediction comparisons across holdout families

*Notes:* Summaries from 98 full maximum-likelihood refits across 49 pre-specified holdout folds on the 69-channel panel (complete 18-row comparisons, cell-weighted RMSEs, coverage, and separate prior-sensitive diagnostics appear in Appendix G). Scores evaluate held-out noisy log quotes including observation error rather than latent basket inflation. Mean fold $\Delta$RMSE averages common-drift RMSE minus baseline RMSE equally across folds (negative values favour the common-drift model). Folds are dependent and reuse cells across families, so shares are descriptive and no significance tests are reported. Seven single-channel overlap folds come from four unordered source pairs.

Two experiments assess predictive behaviour on observed quotes and finite-sample calibration under known truth (Appendix G and Appendix Figure G1). A blocked holdout study refits all variance parameters across 49 non-empty masks under both common commodity drift and independent commodity drift (98 fits). Masks hold out simultaneous nine-good blocks of one, five, and ten years, the 30-year 1795–1824 missingness pattern shifted backward into earlier eras, entire disconnected overlap components, and five-year single-channel blocks paired with overlapping donor series. Held-out targets are noisy observed quotes rather than latent consumer inflation, and folds reuse part of the 615 unique cells across families, so Table 2 reports fold-equal RMSE differences and unique cell counts rather than pooled case totals.

Table 2 shows a mixed pattern rather than general superiority over simple interpolation. In one-year nine-good gaps, common drift trails independent commodity drift slightly in every fold. In five- and ten-year blocks, its gains over independent drift are modest, though it beats within-channel interpolation across longer gaps (Appendix Table G1). When the sparse 1795–1824 missingness template is shifted into earlier eras – creating sparse within-era tests dominated by official quotes rather than recreating a 1795 currency break – common and independent drift perform similarly, whereas within-channel interpolation achieves lower error on pure interior cells ($+0.027$). Cross-good pooling lowers average error relative to independent commodity drift when entire smaller disconnected source components are held out ($-0.108$), though results remain mixed across folds (six of eleven favour pooling). On five-year single-channel gaps across four overlapping source pairs, the state-space model beats direct donor-channel splices on average ($-0.202$), but nearly all of that gain reflects state-space filtering of noisy donor quotes rather than cross-good pooling: independent commodity drift achieves almost the same gain, and the average is concentrated in two folds (four of seven favour the model; Appendix G). In shifted sparse masks, nominal 90% intervals cover 81% of non-flat official quotes against 94–98% on unchanged official runs, showing again that independent-error bands treat flat administrative stretches as noisier than they are and slightly undercover active official price changes.

A companion Monte Carlo study runs five 200-replicate scenarios on the exact 632-cell observation pattern (Appendix G). One prior-predictive scenario draws fresh price paths and channel offsets conditional on fixed initial commodity levels, fitted reference parameters, and the observed 632-cell network, evaluating nominal interval calibration rather than unconditional historical uncertainty. Three conditional stress scenarios hold fixed a single pre-seeded truth trajectory – a wheat-heavy path peaking in 1826 – and inject an unmodelled 25% post-1795 source wedge across the post-1795 non-bridging channels, persistent autoregressive official error, or frozen multi-year official runs. A paired clean fixed-path control shares identical simulated offsets and noise by replicate so stress-minus-control comparisons isolate each misspecification from finite-sample shrinkage on that fixed path.

Across fresh prior-generated histories, nominal 90% intervals achieve 89.8% annual coverage overall and remain close to 90% across post-1795 years, zero-quote gaps, and multi-year ratios, with negligible loss from re-estimating variance parameters (Appendix Tables G3–G6 and Appendix Figure G2). Discrete peak-year intervals achieve high prior coverage only because they span roughly two decades, so wide timing bands cannot pinpoint a single peak year. Average calibration across random prior draws does not, however, guarantee 90% coverage along every individual historical path. Because a state-space smoother pulls extreme observations toward neighbouring years, any trajectory with an unusually deep trough or an abrupt local jump incurs conditional shrinkage at those turning points. On the pre-seeded fixed path, clean control coverage reaches 86.5% for the 1820–1824 mean relative to the 1770s, yet drops to 24.0% for 1822 relative to 1795 and 11.0% for 1787 relative to 1785. Smoothing lifts that path’s unusually low 1795 trough and damps both its early-1820s peak and sharp short-horizon swings in 1787/1785 and 1824/1822. Conditional shrinkage on one pre-seeded trajectory shows how individual turning points can under-cover even when the full path is otherwise ordinary, though evaluating a single simulated path can neither establish nor rule out directional bias in the historical index. Paired against the clean control, an unmodelled 25% post-1795 source wedge raises the 1820–1824 log ratio by an amount close to the fixed-parameter pass-through in Section 4.2. Because that upward shift partly cancels downward smoothing on this trajectory, higher raw coverage under the wedge is accidental; persistent official errors raise root mean squared error, and frozen official runs leave smaller, path-dependent shifts.

# Colonial inflation regimes

## Four price regimes

*[Figure not reproduced here — see JF_InflationInThe_v1.pdf]*
*Notes:* Reference reconstruction with the 1795 offset break (1770–1779 arithmetic mean = 100). Top panel plots the log-scale point index and conditional 5th–95th percentile band across 1,000 joint draws renormalised within each draw; middle bars show fixed 1770s-weight shares with a dated quote, a consecutive same-channel market change, or a flat official change; bottom panel shows annual percentage changes with within-draw 90% whiskers. Conditional bands omit variance-parameter, conversion, prior-scale, and structural model uncertainty.

Nominal provisioning-cost index, observation support, and annual changes, 1700–1834

Figure 2 and Table 3 trace nominal provisioning costs across four colonial regimes (decadal summaries and all 135 annual values appear in Appendix Tables F1 and I2). Across the pre-1770 Company era (1700–1769), nominal staple costs drifted downward rather than rising. Prices started nearly four-tenths above the 1770s base in the opening decades of the century, stepped down sharply during the 1740s, and settled lower through the 1750s and 1760s, leaving the 1770–1779 average at 0.72 times the 1700 level (Table 3).

| Historical relative             | Point | Cond. 90% int.  | $P(>1)$ | $P(>3)$ |
|:--------------------------------|------:|:---------------:|----------:|----------:|
| 1770–1779 mean relative to 1700 |  0.72 | \[0.60, 0.86\]  |     0.001 |     0.000 |
| 1822 relative to 1795           |  3.74 | \[2.71, 5.29\]  |     1.000 |     0.879 |
| 1818–1824 mean relative to 1795 |  3.28 | \[2.45, 4.56\]  |     1.000 |     0.707 |
| 1834 relative to 1795           |  2.51 | \[1.83, 3.66\]  |     1.000 |     0.218 |
| 1824 relative to 1822           |  0.83 | \[0.70, 0.98\]  |     0.036 |     0.000 |
| 1787 relative to 1785           |  1.47 | \[1.26, 1.73\]  |     1.000 |     0.000 |

Historical price relatives across colonial regimes

*Notes:* Point ratios compare the reference point index $I_t$ across benchmark dates (1770–1779 mean = 100). Conditional 90% intervals and exceedance probabilities ($P(>1)$ and $P(>3)$) are evaluated within each of the 1,000 renormalised joint posterior trajectories given fitted variance parameters, $\tau_\alpha = 0.50$, and baseline currency conversions. Decadal and regime-window summaries appear in Appendix Table F1.

During the final quarter-century of Company rule (1770–1794), the 1770s marked the eighteenth century’s lowest nominal cost floor, at a source-centred basket outlay near nine rixdollars per year. Prices stayed calm through 1785 even after Governor van Plettenberg introduced parchment rixdollar notes in 1782 (Swart 1953). Recorded Company grain valuations then climbed in 1786 and jumped in 1787 (on a single Gouda ledger entry of unverified transaction role), lifting the basket to 1.47 times its 1785 level before falling back in 1788. That jump proved temporary rather than the start of persistent Company-era inflation, leaving nominal costs at the 1795 surrender only modestly above their 1770s trough.

Sustained colonial inflation belonged to the post-VOC paper-rixdollar regime (1795–1824). Across those three decades of note expansion and external exchange depreciation, provisioning costs rose more than threefold into an early-1820s high-cost episode. Compared with 1795, the 1818–1824 average reached 3.28 and the 1822 point high reached 3.74, with nearly nine-tenths of joint posterior trajectories exceeding a threefold increase at 1822 and seven-tenths exceeding threefold across the 1818–1824 window. Sparse quotes and harvest swings make this crest a multi-year plateau interrupted by a brief 1820 dip rather than an isolated single-year spike.

Along the reference point path, nominal deflation began ahead of the 1825 enactments that fixed the rixdollar at one shilling and sixpence (effective locally in January 1826; Swart (1953, 602–4)). Between 1822 and 1824, the reference index fell by roughly one-sixth (0.83 ratio in Table 3, with 96.4% of conditional draws lower in 1824 than in 1822). Because the series rebounds partly in 1826 and some posterior trajectories peak after 1824, that two-year drop does not by itself prove that the colonial peak preceded sterling reform. Gradual deflation continued across the sterling-peg decade (1825–1834), leaving 1834 reference costs at 2.51 times their 1795 level and more than double their 1700 starting point.

## Joint timing and support

*[Figure not reproduced here — see JF_InflationInThe_v1.pdf]*
*Notes:* Top panel plots mirrored conditional densities of multi-year ratios across 1,000 joint draws for the 1795 offset-break reference (above) and constant offsets (below), marking medians (open dots) and 5th–95th percentile intervals (bars). Bottom panel plots nonnegative annual peak-year frequencies upward for the 1795 break and downward for constant offsets across 1700–1834 (identical to 1795–1834 in every draw of these two models); open dots remove the realised transitory wheat state within the same fit and draws rather than refitting, and the grey band marks the 1825–1826 sterling reform.

Joint posterior distributions for multi-year price relatives and peak timing

Figure 3 illustrates why joint trajectory inference is needed for historical timing claims. Across all 43 alternative specifications, 1822 remains the global point maximum, yet 5th–95th percentile peak-year windows span 1815–1829 under the 1795 break, 1816–1830 under constant offsets, and 1811–1831 across the wider specification set. Full-period probabilities of a peak before 1825 equal 0.807 in the reference model, 0.712 under constant offsets, and 0.604 under independent commodity paths (ranging from 0.604 to 0.924 across all models). When realised transitory wheat shocks are removed inside the same posterior draws, those pre-1825 peak shares stay almost unchanged (0.813 and 0.674). Persistent paper-era inflation rather than a single harvest blip drives early-1820s high costs, but neither an exact 1822 peak year nor pre-reform onset of reversal is pinned down decisively.

Observation support strips in Figure 2 and commodity paths in Appendix Figures F1 and F2 explain this timing uncertainty. Grain and meat climbed much faster after 1795 than soap, butter, or candles, so staple breadstuffs account for most of the nominal peak. Direct market evidence is uneven across decades. Before 1795, long stretches of unchanged official VOC valuations coexist with sporadic estate auctions, and compiled tables alone cannot tell whether flat entries reflect stable administered prices or copied clerkly schedules. Between 1795 and 1824, twelve years have zero quotes and consecutive same-channel market changes vanish altogether. Unquoted goods such as lamp oil after 1785 or beans across 1797–1824 borrow common nominal drift from observed staples until commercial newspapers restore dense market coverage from 1825 onward.

# Sensitivity and companions

## Model and currency assumptions

To separate sturdy multi-decade findings from assumptions imposed across sparse records, I re-estimate the index across 43 alternative specifications covering channel breaks, offset priors, persistent official errors, currency conversions, audit rules, and stress tests. Figure 4 compares key trajectories and 1818–1824 inflation multiples, and complete annual departures, parameter estimates, and joint-inference summaries appear in Appendix F (Appendix Figure F3 and Tables F2–F4).

*[Figure not reproduced here — see JF_InflationInThe_v1.pdf]*
*Notes:* Top panel plots 1770–1834 point paths and separate conditional 90% bands for the 1795 offset-break reference and constant offsets, plus three dashed scenario paths. Bottom panel shows 1818–1824 means relative to 1795 with separate per-model conditional 90% intervals (dashed vertical marks the reference estimate). Bands are separate conditional summaries rather than a pooled posterior, and display order implies no likelihood ranking. Source-mean labels express prior quote-level factors ($+\log 1.25$ is 25% high; $-\log 1.25$ is 20% low).

Sensitivity of nominal provisioning costs to offset and source assumptions

Across all 43 alternatives, the 1770s mean stays below 1700 (ratios 0.611 to 0.768), 1822 remains the sample point peak, and 1834 stays below 1822 (0.561 to 0.750), preserving the broad signs of pre-1770 decline, post-1795 inflation, and partial reversal. Magnitudes vary more noticeably: the 1818–1824 mean relative to 1795 spans 2.69 to 3.91 across specifications, with eight alternatives below three (Figure 4). Constant offsets across 1700–1834 lower the early-1820s index by roughly one-tenth compared with splitting official series at 1795, whereas an exploratory 1770 break barely alters either path. Tighter shrinkage at $\tau_\alpha = 0.25$ – favoured by the conditional likelihood – pulls post-1795 offsets closer to zero and lifts the early-1820s peak by roughly one-tenth, whereas looser scales shrink offsets less and approach the constant-offset trajectory.

A zero-mean shared post-1795 offset factor barely moves the path when restricted to the 16 source columns without pre-1795 retained quotes and trims the early-1820s peak by about 5% across all 23 post-1795 non-bridging channels. Explicit prior mean shifts trace assumption-conditioned scenario responses rather than identified bounds. If post-1795 non-bridging sources quoted prices 50% above pre-1795 Company parity, the 1818–1824 multiple relative to 1795 drops to 2.75 (3.12 at 1822); if they quoted 33% lower, that multiple rises to 3.91 (4.50 at 1822). Independent commodity paths ($\sigma_c = 0$) leave unquoted goods near earlier levels during paper-era gaps and lower the 1818–1824 multiple to 2.69 (3.06 at 1822).

Persistent autoregressive official errors – which fit the observed panel materially better than independent official noise – nudge early-1820s point levels slightly higher and leave the 1822-to-1795 ratio almost identical to the reference fit (Appendix Table F2). A pre-1795 parity of 3.0 rather than 2.4 guilders per rixdollar rescales pre-1795 prices and the 1770s denominator together and lifts post-1795 rixdollar levels by up to one-tenth. Dropping the 37 conditional sterling rows raises the early-1820s peak, whereas converting them at a fixed four-shilling rate lowers the 1822-to-1795 ratio to 3.17. Excluding either all official sources or the January 1787 Gouda wheat quote largely removes the 1787 spike – leaving 1787 annual increases of 3.20% and 2.51% – without overturning post-1795 inflation, and alternative basket weights or a geometric fixed-share formula reduce the 1822 peak by at most one-tenth (Appendix Table F5).

## Silver and asset companions

A silver-gramme conversion of nominal rixdollar costs shows why international bullion series cannot substitute for a domestic colonial deflator (Appendix Tables F5 and F6). External rixdollar depreciation offsets rising local prices, so silver conversion mutes more than three-quarters of post-1795 log inflation through the early 1820s and leaves 1834 silver costs slightly below 1700. Inherited bullion schedules also create artificial domestic jumps, pushing the silver basket to a sample high in 1806 on an exchange-table step when local rixdollar inflation was mild, and generating a mechanical drop at 1795 under a three-guilder parity. Compared on matched units with the inherited nine-good series associated with Zwart (2013), the audited state-space reconstruction sits close in 1700, 1795, and 1834, but runs roughly one-quarter to three-eighths lower during major grain and paper-money peaks once non-consumption rows are removed and noisy quotes are smoothed.

Separate Orphan Chamber series for secondhand household equipment and auctioned enslaved people show how differently durable goods and coercive capital behaved from daily staples (Appendix H, Appendix Figure H1, and Tables H1–H2). Across eight common domestic items – chairs, pots, tables, buckets, bedsteads, plates, kettles, and spoons – secondhand auction prices showed no pre-1770 decline, doubled during late-1790s wartime trade disruptions, and flattened after 1805 even as food and fuel surged. A modest illustrative durable replacement share combined with the staple basket trims the early-1820s peak only slightly.

Auction prices for enslaved people followed a far steeper capital-asset cycle. Single-person hammer prices stood well below the provisioning index in 1700, climbed after 1780, and surged during the 1810s to roughly double the decadal provisioning index – both in raw terms and after controlling for recorded sex, origin, skill, health, and stated age – before falling sharply ahead of emancipation in December 1834. That boom followed Britain’s 1808 abolition of oceanic slave imports, which closed external supply when colonial farm demand for coerced labour stayed strong (Du Plessis et al. 2015; Graham 2021). Separating coercive asset prices keeps slaveholders’ capital gains and losses from distorting colonial living-cost measurement.

# Discussion and conclusion

*[Figure not reproduced here — see JF_InflationInThe_v1.pdf]*
*Notes:* Top panel plots the reference point index and conditional 90% band (1770–1779 mean = 100, log scale; annual changes appear in Figure 2). Bottom lanes mark whole calendar years for ten independently dated historical episodes from Appendix J; vertical bands align dates descriptively and imply no causal effect.

Nominal provisioning-cost path and dated colonial episodes, 1700–1834

Figure 5 sets the nominal provisioning-cost series alongside dated colonial episodes, disciplining historical accounts without claiming causal identification from timing alone. Across 1700–1779, no single administrative decree explains the gradual pre-1770 deflation to the 1770s cost floor. Company officials regulated individual trade margins rather than managing an aggregate price level (Krause 1955, 4–6), setting retail wine tariffs in 1724 to protect revenue concessions (Krause 1955, 96) and lowering official wheat purchase prices from eight to seven guilders per muid in 1743 (Duin and Ross 1987, 31). When Cape Patriots petitioned in October 1779 against stagnant Company procurement prices and costly imported tools (Baartman 2011, 32–34, 158), local staple costs stood near their eighteenth-century nominal trough. Price movements during the smallpox epidemics of 1713, 1755, and 1767 were likewise muted compared with estimation uncertainty. Mortality cut local food demand at the same time that it disrupted harvest labour, as the Cape daily journal noted in November 1713 when Khoikhoi losses forced settlers to cut grain with scythes (Appendix J).

Evidence from the 1780s similarly cautions against mechanical monetary stories. Allied French regiments reinforced the Cape garrison from 1781 to 1784 (Niekerk 2015, sec. 2.3), and wartime coin shortages prompted the first parchment rixdollar issue in 1782 (Swart 1953, 3–5). Staple costs stayed flat through 1783 and rose only modestly in 1784–1785, matching Swart (1953, 9–10) on Company price ceilings during the French stay and limited paper depreciation before 1789. The sharp 1786–1787 jump aligns instead with a documented harvest crisis. On 31 December 1786, sworn clerk G. G. Diemel recorded in the Cape daily journal that a failed grain crop (*door een mislukt koorn gewasch*) and ‘scarcity and dearness of grain’ (*schaarsheid en duurte van ’t koorn*) had threatened Cape Town’s poor before relief shipments arrived and year-end harvests improved, whereas Hendrik Cloete reported good rains and easing livestock prices in 1787 (Schutte 1982, 243–44). As Section 6 showed, the height of that 1787 spike rests on a single Gouda ledger wheat entry whose local market role remains unverified.

Across the post-1795 transitions through British and Batavian rule, the reconstruction clarifies both the scale and the incomplete reversal of paper-rixdollar inflation. Sustained nominal cost increases over three decades accompanied repeated paper issues and external exchange depreciation (Swart 1953, 455–61). Provisioning costs rose more than threefold in the reference reconstruction and between 2.69 and 3.91 across 1818–1824 compared with 1795 over all 43 alternatives. Along the reference point path, nominal costs turned downward between 1822 and 1824 ahead of the 1825 enactments that fixed the rixdollar at one shilling and sixpence from January 1826 (Swart 1953, 602–4), though diffuse posterior peak windows leave the ordering of reversal against sterling reform uncertain. Partial deflation through 1834 still left local staple prices far above their late-Company level. Over those same decades, silver conversion masks domestic inflation behind currency depreciation, secondhand durables flatten after 1805, and enslaved-person auction prices follow a distinct asset boom and bust between oceanic abolition and emancipation. On average in the reference series, staple prices fell by 0.3% a year in 1700–1769, rose by 0.6% in 1770–1794 and 4.4% in 1795–1824, and fell by 1.9% in 1825–1834 (Appendix Table F1).[^3] The largest estimated one-year rise in the reference series is 34.6% in 1821, partly rebounding from the 1820 dip a year before the 1822 price-level peak, though wide conditional intervals leave single-year changes imprecise.

Three practical rules follow for historians and economists deflating Cape wages, probate estates, farm accounts, and credit records between 1700 and 1834. Domestic rixdollar values should be deflated with a nominal rixdollar provisioning index rather than silver-gramme series or estate asset prices, bearing in mind that a fixed nine-good ex-housing basket is a staple provisioning standard rather than an observed expenditure budget. Multi-year growth rates, decadal averages, and real comparisons across paper-era gaps should be evaluated inside each of the 1,000 exported joint trajectories rather than from independent annual bands. Empirical findings should also be checked across the released alternative series – including constant offsets, persistent official errors, shifted post-1795 source priors, and alternative guilder or sterling conversions – rather than treating one specification as unique truth. Continuous institutional account books from Cape Town bakeries, hospitals, merchants, or commissariats across 1795–1824 remain a clear archival priority. Church cash books (*kasboeke*) and expenditure accounts offer a related opening: the Cape Town Dutch Reformed congregation’s *kasboeke* for 1665–1840 have been digitised and transcribed (Nederduitse Gereformeerde Kerk in Suid-Afrika 2023, 47), and the Strand Street Evangelical Lutheran archive preserves financial and poor-relief records (Outsiders Within n.d.). Expense totals alone do not establish unit prices, but entries where dates, currencies, units, and physical quantities survive alongside payments for provisions or poor relief could supply independent quotes across 1795–1824.

To my knowledge, this study is the most comprehensive reconstruction to date of annual nominal provisioning-cost inflation at the eighteenth- and early nineteenth-century Cape Colony. It unites source and currency audits, explicit bridging across 1795, and joint trajectory uncertainty from 1700 to 1834. For Cape quantitative history (Fourie 2014), the index supplies a domestic rixdollar deflator that separates nominal price swings from real changes in probate wealth, farm output, and colonial wages. Comparative living-standards research (Allen 2001; Zwart 2013) gains a local counterpart to silver-gramme baskets that distinguishes domestic paper-money inflation from external exchange depreciation. In inflation measurement, the paper adapts the distinction between common and relative price movements (Reis and Watson 2010) to disconnected historical sources with explicit uncertainty so historians can deflate rixdollar records and compare colonial regimes.

# Data availability

The data and code that support the findings of this study are openly available on GitHub at <https://github.com/johanfourieza/research/tree/main/2026/capecolonyprices>. The package contains the audited price inputs, the annual nominal provisioning-cost series for 1700–1834, the joint posterior draws and the R code that reproduces every table and figure.

# References

Allen, Robert C. 2001. “The Great Divergence in European Wages and Prices from the Middle Ages to the First World War.” *Explorations in Economic History* 38 (4): 411–47. <https://doi.org/10.1006/exeh.2001.0775>.

Allen, Robert C. 2017. “Absolute Poverty: When Necessity Displaces Desire.” *American Economic Review* 107 (12): 3690–721. <https://doi.org/10.1257/aer.20161080>.

Amendola, Nicola, and Giovanni Vecchi. 2022. “Durable Goods and Welfare Measurement.” *Journal of Economic Surveys*, ahead of print. <https://doi.org/10.1111/joes.12480>.

Auer, Ludwig von, and Sebastian Weinand. 2026. “Multilateral Index Approaches in the Presence of Product-Specific Price Trends and Data Gaps.” *Review of Income and Wealth*, ahead of print. <https://doi.org/10.1111/roiw.70091>.

Baartman, Teunis. 2011. “Fighting for the Spoils: Cape Burgerschap and Faction Disputes in Cape Town in the 1770s.” {PhD} thesis, University of Cape Town. <http://hdl.handle.net/11427/10146>.

Bolhuis, Marijn A., Judd N. L. Cramer, and Lawrence H. Summers. 2022. “Comparing Past and Present Inflation.” *Review of Finance* 26 (5): 1073–100. <https://doi.org/10.1093/rof/rfac047>.

Du Plessis, Sophia, and Stan Du Plessis. 2012. “Happy in the Service of the Company: The Purchasing Power of VOC Salaries at the Cape in the 18th Century.” *Economic History of Developing Regions* 27 (1): 125–49. <https://doi.org/10.1080/20780389.2012.682398>.

Du Plessis, Sophia, Ada Jansen, and Dieter von Fintel. 2015. “Slave Prices and Productivity at the Cape of Good Hope from 1700 to 1725: Did Everyone Win from the Trade?” *Cliometrica* 9: 289–330. <https://doi.org/10.1007/s11698-014-0116-8>.

Duin, Pieter van, and Robert Ross. 1987. *The Economy of the Cape Colony in the Eighteenth Century*. Intercontinenta 7. Centre for the History of European Expansion.

Fourie, Johan. 2013. “The Remarkable Wealth of the Dutch Cape Colony: Measurements from Eighteenth-Century Probate Inventories.” *The Economic History Review* 66 (2): 419–48. <https://doi.org/10.1111/j.1468-0289.2012.00662.x>.

Fourie, Johan. 2014. “The Quantitative Cape: A Review of the New Historiography of the Dutch Cape Colony.” *South African Historical Journal* 66 (1): 142–68. <https://doi.org/10.1080/02582473.2014.891646>.

Fourie, Johan, and Frank Garmon Jr. 2023. “The Settlers’ Fortunes: Comparing Tax Censuses in the Cape Colony and Early American Republic.” *The Economic History Review* 76 (2): 525–50. <https://doi.org/10.1111/ehr.13190>.

Fourie, Johan, and Jan Luiten van Zanden. 2013. “GDP in the Dutch Cape Colony: The National Accounts of a Slave-Based Society.” *South African Journal of Economics* 81 (4): 467–90. <https://doi.org/10.1111/saje.12010>.

Graham, Aaron. 2021. “Slavery, Banks and the Ambivalent Legacies of Compensation in South Africa, Mauritius and the Caribbean.” *Journal of Southern African Studies* 47 (3): 473–87. <https://doi.org/10.1080/03057070.2021.1899465>.

Helske, Jouni. 2017. “KFAS: Exponential Family State Space Models in R.” *Journal of Statistical Software* 78 (10): 1–39. <https://doi.org/10.18637/jss.v078.i10>.

Horrell, Sara. 2023. “Household Consumption Patterns and the Consumer Price Index, England, 1260–1869.” *The Economic History Review* 76 (4): 1023–50. <https://doi.org/10.1111/ehr.13236>.

International Labour Organization, International Monetary Fund, Organisation for Economic Co-operation and Development, Eurostat, United Nations Economic Commission for Europe, and World Bank. 2020. *Consumer Price Index Manual: Concepts and Methods*. International Monetary Fund. <https://www.imf.org/en/Data/Statistics/cpi-manual>.

Ivancic, Lorraine, W. Erwin Diewert, and Kevin J. Fox. 2011. “Scanner Data, Time Aggregation and the Construction of Price Indexes.” *Journal of Econometrics* 161: 24–35. <https://doi.org/10.1016/j.jeconom.2010.09.003>.

Krause, Gideon Jacobus. 1955. “Drankpagte Gedurende Die Eerste Honderd Jaar van Die Bewind van Die N.O.I.K. Aan Die Kaap.” {MA} dissertation, Universiteit van die Oranje-Vrystaat.

Nederduitse Gereformeerde Kerk in Suid-Afrika. 2023. *Agenda: Sinode 2023*. Nege-en-veertigste vergadering van die Sinode (Wes-Kaapland), Argiefverslag, section 4.6 (“Kasboeke”). <https://kerkargief.co.za/doks/acta/WK_Agenda_2023.pdf>.

Niekerk, J. P. van. 2015. “Of Naval Courts Martial and Prize Claims: Some Legal Consequences of Commodore Johnstone’s Secret Mission to the Cape of Good Hope and the ‘Battle’ of Saldanha Bay, 1781 (Part 1).” *Fundamina* 21 (2). <https://doi.org/10.17159/2411-7870/2015/v21n2a11>.

Outsiders Within. n.d. *The Archive Project*. Heritage and archive collaboration with the Evangelical Lutheran Church, Strand Street, Cape Town. <https://www.outsiderswithin.co.za/>.

Reis, Ricardo, and Mark W. Watson. 2010. “Relative Goods’ Prices, Pure Inflation, and the Phillips Correlation.” *American Economic Journal: Macroeconomics* 2 (3): 128–57. <https://doi.org/10.1257/mac.2.3.128>.

Schutte, G. J., ed. 1982. *Briefwisseling Oor Kaapse Sake 1778–1792*. Second Series 13. Van Riebeeck-Vereniging.

South African Reserve Bank. n.d. *History of Banknotes and Coin*. Official institutional webpage. <https://www.southafricanreservebank.co.za/en/home/what-we-do/banknotes-and-coin/history-of-banknotes-and-coin>.

Swart, H. G. 1953. “Developments in Currency and Banking at the Cape Between 1782 and 1825, with an Account of Contemporary Controversies.” {PhD} thesis, University of Cape Town.

Theal, George McCall, ed. 1901. *Records of the Cape Colony from March 1811 to October 1812*. VIII. William Clowes; Sons for the Government of the Cape Colony.

Theal, George McCall, ed. 1904. *Records of the Cape Colony from November to End of December 1825*. XXIV. William Clowes; Sons for the Government of the Cape Colony.

Theal, George McCall, ed. 1905. *Records of the Cape Colony from December 1827 to April 1831*. XXXV. William Clowes; Sons for the Government of the Cape Colony.

U.S. Bureau of Labor Statistics. 2026. “Turning Thrifty: Incorporating Secondhand Apparel into the Consumer Price Index.” *Monthly Labor Review*. <https://www.bls.gov/opub/mlr/2026/article/turning-thrifty-incorporating-secondhand-apparel-into-the-consumer-price-index.htm>.

Walters, Leoné, Jonathan Schoots, and Johan Fourie. 2026. “Prices and Living Standards: Evidence from Cape Colony Auction Rolls.” *Cliometrica*, ahead of print. <https://doi.org/10.1007/s11698-026-00339-9>.

Westland, Tom. 2022. “How Accurate Are the Prices in the British Colonial Blue Books?” *Economic History of Developing Regions*, ahead of print. <https://doi.org/10.1080/20780389.2021.1959314>.

Zwart, Pim de. 2013. “Real Wages at the Cape of Good Hope: A Long-Term Perspective, 1652–1912.” *Tijdschrift Voor Sociale En Economische Geschiedenis* 10 (2): 28–58. <https://doi.org/10.18352/tseg.198>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This paper was created with the help of OpenAI models (transcription screening and R code), Google Gemini (writing and editing), Anthropic Claude (figures and consistency checks) and refine.ink (reviewing); the author designed the study, reviewed all outputs and text, and takes full responsibility for the article. Cite this paper as: Fourie, Johan. 2026. “Inflation in the long eighteenth-century Cape Colony.” Working Paper, Department of Economics, Stellenbosch University.

[^3]: Rates are arithmetic means of annual percentage changes within each regime window rather than compound annual growth rates.
