---
abstract: |
  This appendix documents the source audit, construction rules, uncertainty calculations, marginal-model and calibration checks, prospective comparisons and transition diagnostics. All exhibits are generated from the same result files as the main manuscript. The licensed scorecard source files remain unchanged. The research extract is conditional on stated exclusions and verified scorecard fields; the audit does not establish error-free or complete historical coverage.
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: "*Identifying all-rounders in cricket*: supplementary appendix[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_IdentifyingAllRounders_sup_v1.pdf.


# Source audit and the accepted population

The scorecards come from the DAFT (Data Analysis For cricket Tragics) database of Ric Finlay and Jim Palfreyman, licensed for research use. The licensed archive contains 35 DAFT scorecard CSV files across the five competitions and three county vintages. Their byte-level agreement with the separately held licensed archive establishes preservation and provenance of the local copies. It does not identify who introduced an upstream error. I preserve both originals and staged copies, record source file and row identifiers, and implement explicit overlays whose preconditions fail if the expected source record is absent or different. The accepted research extract excludes unresolved identities and fixtures; those exclusions never modify the originals.

The audit distinguishes four kinds of evidence. Internal identities establish that team runs equal batter runs plus extras, credited dismissals match bowling wickets, and players are assigned to the correct line-up. Cross-source comparison establishes agreement or disagreement in a finite pilot. Institutional profiles and scorecards support particular repairs. Independent code checks establish that the chosen aggregation and role rules were implemented as written: independently written code reproduces eight career fields and the workload assignment for 60 selected careers, including short careers, cases near a threshold and unusual batting positions, and all 480 comparisons agree after repair. None of these alone establishes that the operational role is the correct sporting label.

The Cricsheet pilot uses twelve stratified matches per competition, spread across available periods, plus three targeted linked matches. Because Cricsheet covers recent seasons only, the comparison runs from 2003 in Tests and ODIs, 2013 in T20Is, 2014 in county cricket and 2018 in the Shield, and cannot verify earlier scorecards. The final frame has 63 matches, not 64: one proposed target lacked an unambiguous archive link and was checked against a published scorecard separately. Table [1](#tab:r3bvalidationaudit) reports the era coverage and pre-adjudication player-innings discrepancy counts (0.0 to 5.4 per cent in batting and 0.4 to 2.7 per cent in bowling, including missing and unresolved rows before repair). After the correction overlay, the 190 compared team innings agree. Twelve remaining player-row differences were adjudicated. Seven concern scorecard overs versus the number of physical legal deliveries. The others concern five Shield player records for which the independent scorecard or institutional match report supports the retained DAFT figure. Retaining a source figure after review is recorded separately from silently assuming agreement.

|               |         |           |         |               |              |
|:--------------|--------:|----------:|--------:|--------------:|-------------:|
| Competition   | Matches |     Years | Innings |               |              |
| discrepancies |         |           |         |               |              |
| discrepancies |         |           |         |               |              |
| County        |      13 | 2014–2025 |      48 |  1/470 (0.2%) | 1/270 (0.4%) |
| ODIs          |      13 | 2003–2025 |      25 |  3/228 (1.3%) | 3/145 (2.1%) |
| Shield        |      12 | 2018–2025 |      46 |  3/444 (0.7%) | 3/245 (1.2%) |
| T20Is         |      13 | 2013–2025 |      26 | 11/205 (5.4%) | 4/146 (2.7%) |
| Tests         |      12 | 2003–2024 |      45 |  0/465 (0.0%) | 3/242 (1.2%) |

Independent-record comparison before adjudication

Saved Cricsheet pilot, including targeted anomaly matches. Player denominators are player-innings rows, not people or appearances; any non-agree status counts as a discrepancy. The separate CSV reports comparable-field denominators, missing rows and corrected-source comparisons. Coverage does not establish historical error rates or independently validate workload labels. County denotes county first-class; Shield denotes Sheffield Shield.

The initial correction ledger contains fourteen groups. It restores missing not-out innings for Alan Buss, James Cornford, Nathan Buck, Sufiyan Muqeem and Jade Dernbach; repairs the paired Prideaux/Parks assignment; restores Buck’s omitted bowling spell; and corrects several dismissal attributions. It separates New Zealand’s Muhammad Abbas from Pakistan’s Mohammad Abbas, corrects a Singapore bowling attribution, records Sobers’s mixed bowling style and corrects Mike Procter’s death year. The latter biographical fields do not enter the output models. The full local ledger preserves the exact source record, revised field, evidence URL and reason.

The later identity overlay applies nine scoped rules in eight name families. County records reconnect Dwaine Pretorius, Navdeep Saini, Axar Patel and Gurinder Sandhu with their verified identities. Tim Robinson’s early Nottinghamshire appearances are separated from Somerset’s Ray Robinson after the exhaustive debut-linkage check exposes their collision. Haider Ali’s Pakistan/Derbyshire and UAE appearances are separated. Spanish Yasir Ali appearances and French Usman Khan appearances return to their distinct existing identities. The scope is the verified team and match; equal registry identifiers alone never trigger a merge. A whole-archive registry screen links 7,875 matches and identifies both collisions and split keys. After adjudication, 74 source keys remain quarantined across all competitions. That figure counts keys, not known distinct people. Table [2](#tab:r3bidentityexclusions) summarises the appearances removed by unresolved identities: 6 Test, 432 ODI and 1,364 T20I appearances, all in 2000–2025, with zero in county cricket and the Shield.

| Competition | Era         | Appearances |
|:------------|:------------|------------:|
| Tests       | Before 2000 |           0 |
| Tests       | 2000–2025   |           6 |
| ODIs        | Before 2000 |           0 |
| ODIs        | 2000–2025   |         432 |
| T20Is       | Before 2000 |           0 |
| T20Is       | 2000–2025   |        1364 |
| County      | Before 2000 |           0 |
| County      | 2000–2025   |           0 |
| Shield      | Before 2000 |           0 |
| Shield      | 2000–2025   |           0 |

Appearances excluded for unresolved identity

Exact broad-era counts from quarantined-player career totals, reconciled to the saved gate audit. These are exclusions, not estimated error rates. The CSV gives the supported decade allocations and the number left unallocated; the audit files do not contain a complete dated ledger for spanning careers. County denotes county first-class; Shield denotes Sheffield Shield.

Competition checks exclude nine records against Australia, India, New Zealand, Oxford University or Cambridge University that are labelled Division 1 in the county files. These are outside the study’s county competition definition. The accepted county series contains only fixtures between recognised counties, with the Championship’s 2021 group stages and the Bob Willis Trophy identified separately. ECB descriptions establish that the 2020 tournament replaced that year’s normal Championship and that the 2021 Trophy final followed the Championship. The series is therefore named county first-class cricket rather than an uninterrupted Championship competition.

For 1994–99, all 915 included “Other bilateral” records match the independent Championship index. Three schedule entries absent from the playing records were abandoned. This exercise addresses the anomalous labels in those seasons; it does not constitute an independent fixture census for all 80 county seasons. One remaining Hampshire–Kent match, starting 30 May 2008, has a four-run innings discrepancy. The entire match is excluded. Excluding the complete county records of all 22 participants is a further influence check, not the primary missing-score repair.

Runs conceded follow each scorecard’s own convention, and that convention changed in early one-day internationals. Table [3](#tab:extras) classifies every limited-overs innings by whether the bowlers’ conceded runs include the team’s wides and no-balls. In the 1970s they never do; in the 1980s some scorecards charge them and others do not; from the 1990s, and in almost every T20I innings, they are charged. A decade-level reference economy cannot remove a difference that varies within a decade. I therefore reallocate the uncharged wides and no-balls of each affected ODI innings to its bowlers in proportion to balls bowled, rebuild every ODI reference value and repeat the benchmark exercise. The ODI joint count is unchanged. The long-format benchmarks use wickets and are unaffected.

| Format | Decade | Innings | Charged to bowler | Not charged | Neither |
|:-------|:-------|--------:|------------------:|------------:|--------:|
| ODIs   | 1970s  |     162 |                 0 |         135 |       0 |
| ODIs   | 1980s  |   1,022 |               676 |         299 |       0 |
| ODIs   | 1990s  |   1,853 |             1,832 |           0 |       0 |
| ODIs   | 2000s  |   2,778 |             2,761 |           0 |       0 |
| ODIs   | 2010s  |   2,539 |             2,513 |           0 |       0 |
| ODIs   | 2020s  |   1,407 |             1,392 |           0 |       0 |
| T20Is  | 2000s  |     250 |               245 |           0 |       0 |
| T20Is  | 2010s  |   1,776 |             1,699 |           1 |       5 |
| T20Is  | 2020s  |   5,209 |             5,043 |           0 |       1 |

Wides and no-balls in bowlers’ conceded runs

Each limited-overs innings is classified by whether the bowlers’ conceded runs equal the team total less byes, leg-byes and penalties (wides and no-balls charged to bowlers) or that total less wides and no-balls as well (not charged). Innings consistent with both, because they contain no wides or no-balls, are omitted from the last three columns. Reallocating the uncharged wides and no-balls of 434 ODI innings (2,389 runs) to their bowlers in proportion to balls bowled, and rebuilding all ODI reference values, leaves the ODI joint-benchmark count at 10 under independence (9 under every coupling).

The accepted samples contain 17,507 player–competition records and 27,952 matches. Their inclusion rule is explicit: verified appearance, supported competition membership, no unresolved identity flag and no unresolved match-accounting flag. The accepted extract supports scorecard output, workload, composition, uncertainty calculations, chronological forecasts and descriptive domestic-to-Test transitions; it does not support inference requiring unverified age, style, national eligibility or causal roster value.

# Variables, missingness and roles

The machine-readable dictionary covers 117 distinct source fields. Batting runs, actual batting position, dismissals, bowling wickets, conceded runs, overs, balls per over, additional balls, line-up membership, team, start date and end date supply the substantive analyses. Runs conceded follow the scorecard definition and exclude byes and leg-byes. Run-outs are not credited as bowler wickets. Bowler-team codes identify the bowler’s own team, while the bowling innings number corresponds to the opponent’s innings; these two indices must not be conflated.

Nominal XI position is retained only as an explicit sensitivity. The primary position uses each actual innings, excluding non-batting placeholders. A tied mode is resolved by closeness to the median actual position, followed by the smaller position. A mode of match-level modes is not substituted for the innings-level mode. Historical absent balls-faced entries do not become genuine zero-ball innings, and no strike-rate analysis relies on them. Unknown keeper nominations remain unknown; no binary default converts an unresolved nomination into a verified nonkeeper.

Workload qualification uses actual innings and scorecard balls. The bowling minima are 2,000 for Tests and both domestic long-format competitions, 1,000 for ODIs and 500 for T20Is. The accompanying steps are 500, 250 and 125 balls. The batting minimum is 20 innings, with alternatives of 15 and 25. Positions one to seven is an occupational convention that includes several lower-middle-order tasks; it is not estimated from outcome differences. The evaluability condition is 20 innings and either 20 wickets or 500 balls. The prior population is the union of players meeting the batting-innings minimum or the format’s bowling minimum. Specialist floors require at least 30 players in each exclusive specialist pool.

The documented ODI comparator of Sadekar et al. (2024) requires 25 appearances, batting at positions one to seven in at least half the matches, and bowling in at least half. In ODIs, match and innings participation align sufficiently to implement these criteria directly from the scorecards. It does not require two performance-value thresholds. The traditional alternative is a positive difference between runs per dismissal and conceded runs per wicket, with both denominators defined. Undefined averages are flagged, not converted into favourable comparisons. Different labels can overlap and do not form rival estimates of an observed true class.

# Currencies, normalisation and probability calculations

| Format | Players | Mean |    SD | Minimum | 25th | Median | 75th | Maximum |
|:-------|--------:|-----:|------:|--------:|-----:|-------:|-----:|--------:|
| ODIs   |    3080 | 47.9 | 205.5 |  -485.1 | -7.4 |    0.0 | 22.3 | 3,356.4 |
| T20Is  |    4679 | 14.6 |  67.0 |  -447.4 | -4.3 |    0.0 | 13.6 |   819.4 |

Signed career containment before clipping

Career sums of match-specific containment in runs at the baseline 75th-percentile economy reference. These are realised totals with unequal exposure, not ability estimates. Negative values are retained in the modelling response; only the separate composition basket clips a career total at zero.

| Format | Players | No bowling | Nonpositive | 0-ball debit | 0-ball only |
|:-------|--------:|-----------:|------------:|-------------:|------------:|
| ODIs   |    3080 |        823 |        1026 |            4 |           1 |
| T20Is  |    4679 |       1434 |        1478 |            4 |           0 |

Sources of the zero bowling-composition basket

No bowling and bowled/nonpositive are disjoint sources of zero clipped bowling volume. Zero-ball-concession columns are separate diagnostics, may overlap other columns and need not imply a zero career basket. Unknown or undefined zero-total shares remain missing.

Retrospective references begin with calendar decades and add earlier adjacent decades until 100 accepted matches are available. Only sparse cells at the beginning of the record expand forward. Limited-overs reference economies additionally require 30 bowlers meeting the format’s ball minimum. Every player’s long-format bowling total sums match-specific era-priced wickets. A single debut-era price is never applied to his entire career.

For limited overs, signed containment sums exactly across matches. The composition basket clips the sum once, at the end of the observation window. The distribution files retain negative values, zero-ball concessions and three distinct states: no recorded bowling, recorded bowling with net nonpositive containment, and positive containment. A batting share of one can arise in either of the first two states: under baseline containment, 60 of 195 evaluable dual-role ODI players and 39 of 176 dual-role T20I players have share one despite bowling (falling to 34 and 22 at the 85th-percentile economy reference; Table [6](#tab:r3bsharescale)). Table [6](#tab:r3bsharescale) also shows how shares and symmetric RCA bands shift with the accounting currency: first-class baseline qualifier shares move from 0.260–0.431 at the era conversion rate to 0.305–0.486 at a wicket price 20 per cent lower and 0.226–0.387 at one 20 per cent higher, while under era-priced wickets the ODI and T20I pool shares are 0.490 and 0.488 and the RCA bands stay below one (upper limits 0.816 and 0.814). Zero total basket volume gives an undefined share. A sensitivity changing the reference economy changes the signed output, benchmarks and fitted prior; it is not merely a relabelling of units.

|             |                    |       |             |     |             |     |
|:------------|:-------------------|------:|------------:|----:|------------:|----:|
| Competition | Currency           |       |             |     |             |     |
| share       |                    |       |             |     |             |     |
| band        | N                  |       |             |     |             |     |
| shares      |                    |       |             |     |             |     |
| at one      |                    |       |             |     |             |     |
| Tests       | Wickets x0.8       | 0.553 | 0.332–0.921 |   1 | 0.419–0.419 |   0 |
| Tests       | Wickets x1         | 0.497 | 0.298–0.828 |   1 | 0.366–0.366 |   0 |
| Tests       | Wickets x1.2       | 0.452 | 0.271–0.753 |   1 | 0.325–0.325 |   0 |
| ODIs        | Containment p75    | 0.915 | 0.549–1.000 |  10 | 0.754–0.908 |  60 |
| ODIs        | Containment p85    | 0.887 | 0.532–1.000 |  10 | 0.734–0.864 |  34 |
| ODIs        | Era-priced wickets | 0.490 | 0.294–0.816 |  10 | 0.411–0.664 |   0 |
| T20Is       | Containment p75    | 0.898 | 0.539–1.000 |  22 | 0.722–0.924 |  39 |
| T20Is       | Containment p85    | 0.871 | 0.523–1.000 |  22 | 0.702–0.913 |  22 |
| T20Is       | Era-priced wickets | 0.488 | 0.293–0.814 |  22 | 0.413–0.695 |   0 |
| County      | Wickets x0.8       | 0.552 | 0.331–0.920 |  10 | 0.305–0.486 |   0 |
| County      | Wickets x1         | 0.496 | 0.298–0.827 |  10 | 0.260–0.431 |   0 |
| County      | Wickets x1.2       | 0.451 | 0.271–0.752 |  10 | 0.226–0.387 |   0 |
| Shield      | Wickets x0.8       | 0.553 | 0.332–0.922 |   3 | 0.340–0.405 |   0 |
| Shield      | Wickets x1         | 0.497 | 0.298–0.829 |   3 | 0.292–0.353 |   0 |
| Shield      | Wickets x1.2       | 0.452 | 0.271–0.753 |   3 | 0.256–0.312 |   0 |

Output shares depend on the accounting currency

All accepted players form the output-weighted reference pool. The baseline posterior qualifier identities are fixed at cutoff 0.5; raw qualifiers are also supplied in the CSV. RCA bands use the symmetric batting index within plus or minus 0.25. Negative career containment is set to zero after summing. The final column counts evaluable dual-role players who bowled but have share one because net containment is nonpositive. County denotes county first-class; Shield denotes Sheffield Shield.

The era-normalised output for a discipline divides its match value by the mean value per accepted appearance in the reference cell. In long formats the wicket conversion cancels exactly, leaving wickets divided by the reference mean of wickets. For limited overs the denominator is positive in every reference window across all baseline and sensitivity checks (minimum 0.190 runs per appearance in ODIs and 0.227 in T20Is), though small: the baseline ODI reference means range from about 0.95 runs per appearance in the 1990s to 1.79 in the 2020s. Cancellation between positive and negative records can make this scale sensitive to reference composition and period. The native-wicket variant in Table [24](#tab:material) therefore changes the substantive currency, not merely the units. The benchmark is then a pooled quantile of specialist-role players’ observed career means on that standardised scale. Each candidate’s posterior mean is compared with it. An observed floor describes the specialists as they were recorded; a floor built from the specialists’ posterior means describes them after the same shrinkage as the candidates. Both are defensible, and Table [25](#tab:classification_sensitivity) reports the second. This method allows the scoring environment to change but does not estimate a separate latent ability distribution for every era. The model still assumes exchangeable player means within the competition’s chosen prior population. Because the baseline union pool includes specialist batters who rarely or never bowl, the Test bowling means in the prior pool are far from normally distributed. The fitted Gaussian prior has mean 1.12 against a specialist floor of 2.40, compared with 2.12 under the discipline-specific prior. For players with long careers the shrinkage weight on the observed career mean is close to one (0.86 to 0.96 for batting and 0.96 to 0.99 for bowling among the eight leading Test candidates in Table [8](#tab:r3candidates)), so shrinkage moves the mean little, though it can still decide classification near a floor. A role-specific-prior sensitivity relaxes part of that assumption where each role supplies at least 30 eligible players.

For one discipline, let $n_p$, $\bar z_p$ and $Q_p=\sum_m(z_{pm}-\bar z_p)^2$ be the sufficient statistics. If $v_p=\sigma^2+n_p\tau^2$ and $A=\sum_p n_p/v_p$, the profiled mean is $\widehat\mu=A^{-1}\sum_p n_p\bar z_p/v_p$. Apart from a constant, the restricted negative log likelihood is
$$
\begin{equation}
 \frac12\left[\sum_p\left\{(n_p-1)\log\sigma^2+\log v_p+
 \frac{Q_p}{\sigma^2}+\frac{n_p(\bar z_p-\widehat\mu)^2}{v_p}\right\}+\log A\right].
\end{equation}
$$
The implementation uses analytic derivatives, convergence checks and an alternative optimiser if necessary. Independent lme4 fits for both Test disciplines reproduce the sufficient-statistic results to the declared numerical tolerance. A failed fit does not emit posterior results.

Conditional on the fitted hyperparameters, the posterior variance and mean of a player’s average output are
$$
\begin{equation}
 h_p=\left(\frac1{\tau^2}+\frac{n_p}{\sigma^2}\right)^{-1},\qquad
 m_p=h_p\left(\frac{\widehat\mu}{\tau^2}+\frac{n_p\bar z_p}{\sigma^2}\right).
\end{equation}
$$
The marginal exceedance probability at floor $f$ is $\Phi((m_p-f)/\sqrt{h_p})$. Boole–Fréchet bounds (Boole 1854) use these marginal probabilities directly. The Gaussian-copula sensitivity evaluates $\Phi_2(\Phi^{-1}(q_b),\Phi^{-1}(q_w);\rho)$ for $\rho=-0.75,-0.5,-0.25,0,0.25,0.5,0.75$. Deterministic quadrature is checked against an independent bivariate-normal implementation. Coupling sensitivity does not estimate within-player or latent-skill correlation.

The model uses one residual variance for all players in a competition and discipline. In Tests, the pooled within-player bowling residual variance in the union prior pool (1.390) is about half that of regular bowlers with at least 2,000 balls (2.737, ratio 1.97), so the common-variance model understates uncertainty for regular bowlers. If high-output players have more variable match output, the posterior variance of their means is understated and their exceedance probabilities are too extreme. The sensitivity check replaces $\sigma^2$ in $h_p$ and $m_p$ by a player-specific variance $\sigma^2_p=(\nu\sigma^2+Q_p)/(\nu+n_p-1)$, which shrinks each player’s own within-career variance towards the pooled value with $\nu$ prior degrees of freedom. With $\nu=5$ or $\nu=20$ the counts change by at most two in any competition (Table [25](#tab:classification_sensitivity)). Shakib Al Hasan’s baseline joint probability falls from 0.537 to between 0.46 and 0.47, which removes the only baseline Test classification (Table [26](#tab:test_candidates), where values are displayed to two decimals).

| Format             | Count interval | Expected-count interval | Converged |
|:-------------------|---------------:|------------------------:|----------:|
| Tests              |            0–3 |                 1.4–4.5 |       200 |
| ODIs               |           4–18 |                6.4–18.9 |       200 |
| T20Is              |          14–34 |               18.8–37.7 |       200 |
| County first-class |           4–19 |                8.4–20.4 |       200 |
| Sheffield Shield   |            0–7 |                 1.5–7.4 |       200 |

Sensitivity to estimated floors and prior parameters

Percentile ranges from 200 joint player resamples per competition, re-estimating both marginal priors and specialist medians. Reference decade currencies and scales are held fixed. The resampling assumes exchangeable player records and is conditional on the audited inclusion rules; the table is not a population census confidence interval.

The 200 resamples per competition jointly resample player records, refit both marginal priors and re-estimate specialist floors. The reported ranges condition on the chosen reference currencies and era scales and on player exchangeability. They do not propagate uncertainty about unobserved scorecards or unknown identities. All resamples satisfy the optimisation checks. These resamples and the dependence bounds answer different questions and should not be combined into an unqualified probability of sporting competence.

Table [8](#tab:r3candidates) decomposes the baseline empirical-Bayes estimates for the eight leading Test candidates. For Shakib Al Hasan (71 Tests), the shrinkage weights on his observed career means are 0.949 in batting and 0.986 in bowling; his observed bowling mean (2.454) exceeds the specialist floor (2.398) by 0.400 model standard errors, whereas his shrunken bowling mean exceeds it by 0.270 posterior standard deviations, giving $q_{\mathrm{bowl}}=0.606$, $q_{\mathrm{both}}=0.537$ and Boole–Fréchet bounds 0.492–0.606. Without shrinkage (holding the pooled residual variance fixed), his bowling probability is 0.656 and his lower bound is 0.573 (0.600 and 0.518 using his own residual variance).

| Player          | Discipline    |  Mean |    SE | Weight | Posterior |    SD | Floor |
|:----------------|:--------------|------:|------:|-------:|----------:|------:|------:|
| Shakib Al Hasan | Runs/match    | 1.446 | 0.119 |  0.949 |     1.420 | 0.116 | 1.281 |
| Cairns, CL      | Runs/match    | 1.267 | 0.127 |  0.942 |     1.248 | 0.124 | 1.281 |
| Botham, IT      | Runs/match    | 1.249 | 0.099 |  0.964 |     1.237 | 0.097 | 1.281 |
| Mankad, MH      | Runs/match    | 1.220 | 0.151 |  0.921 |     1.197 | 0.145 | 1.281 |
| Miller, KR      | Runs/match    | 1.364 | 0.135 |  0.936 |     1.337 | 0.131 | 1.281 |
| Faulkner, GA    | Runs/match    | 1.898 | 0.200 |  0.869 |     1.771 | 0.187 | 1.281 |
| Gregory, JM     | Runs/match    | 1.195 | 0.205 |  0.864 |     1.159 | 0.190 | 1.281 |
| Goddard, TL     | Runs/match    | 1.478 | 0.157 |  0.916 |     1.432 | 0.150 | 1.281 |
| Shakib Al Hasan | Wickets/match | 2.454 | 0.140 |  0.986 |     2.435 | 0.139 | 2.398 |
| Cairns, CL      | Wickets/match | 2.618 | 0.150 |  0.984 |     2.594 | 0.149 | 2.398 |
| Botham, IT      | Wickets/match | 2.887 | 0.117 |  0.990 |     2.869 | 0.116 | 2.398 |
| Mankad, MH      | Wickets/match | 2.780 | 0.178 |  0.978 |     2.744 | 0.176 | 2.398 |
| Miller, KR      | Wickets/match | 2.337 | 0.159 |  0.982 |     2.315 | 0.158 | 2.398 |
| Faulkner, GA    | Wickets/match | 2.240 | 0.236 |  0.962 |     2.197 | 0.231 | 2.398 |
| Gregory, JM     | Wickets/match | 2.542 | 0.241 |  0.960 |     2.485 | 0.236 | 2.398 |
| Goddard, TL     | Wickets/match | 2.226 | 0.184 |  0.976 |     2.200 | 0.182 | 2.398 |

Test candidates: observed and posterior output

Top eight eligible Test players by baseline joint probability. Outputs are era-standardised per match. SE is the model-based standard error of the observed career mean; SD is the posterior standard deviation. Weight is the coefficient on the observed career mean in the Gaussian posterior mean.

To test predictive calibration without lifecycle drift, Table [9](#tab:r3split) and Figure [1](#fig:split_reliability) split each player’s career randomly into two halves across 200 resplits, refit the baseline model and specialist median on the training half, and predict exceedance of that floor by the held-out half-career mean (including held-out sampling variance). This checks held-out predictions rather than latent probabilities. Batting calibration slopes lie near one (1.00 to 1.09), whereas bowling slopes lie below one in all five competitions (0.47 in Tests, 0.77 in ODIs, 0.72 in T20Is, 0.57 in county cricket and 0.46 in the Shield), showing overconfident held-out bowling predictions.

| Competition        | Discipline        | Brier | Intercept | Slope |
|:-------------------|:------------------|------:|----------:|------:|
| Tests              | Runs/match        | 0.076 |     -0.17 |  1.05 |
| Tests              | Wickets/match     | 0.140 |     -0.07 |  0.47 |
| ODIs               | Runs/match        | 0.050 |     -0.25 |  1.00 |
| ODIs               | Containment/match | 0.134 |     -0.03 |  0.77 |
| T20Is              | Runs/match        | 0.070 |     -0.22 |  1.04 |
| T20Is              | Containment/match | 0.171 |      0.12 |  0.72 |
| County first-class | Runs/match        | 0.053 |     -0.21 |  1.09 |
| County first-class | Wickets/match     | 0.103 |     -0.08 |  0.57 |
| Sheffield Shield   | Runs/match        | 0.072 |     -0.29 |  1.01 |
| Sheffield Shield   | Wickets/match     | 0.141 |     -0.03 |  0.46 |

Random split-career predictive calibration

200 random splits. Probabilities predict the held-out half-career mean exceeding the training-half specialist median, including held-out sampling variance. Full-career roles, eligibility and era scales are fixed. Split variation is conditional on these records; it is not independent-player sampling uncertainty or direct validation of latent ability.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_sup_v1.pdf]*
Split-career predictive reliability across 200 random career half-splits at the median specialist floor. Points show mean observed held-out exceedance rates by decile of predictive probability; vertical bars show the 2.5th to 97.5th percentiles across the 200 random resplits rather than population confidence intervals. Full-career roles, eligibility and era scales are held fixed.

Table [10](#tab:r3marginal) compares four probabilistic models and three paired-block resampling schemes across the five competitions: the Gaussian baseline, discipline-specific priors (the batting prior fitted to players with at least 20 innings and the bowling prior to players meeting the competition’s ball minimum, 2,000 balls in Tests), a grid nonparametric maximum-likelihood prior (NPMLE), a two-part hurdle model, and paired within-player moving-block resampling with block lengths of 3, 5 and 10 appearances (500 resamples; direct joint selection frequencies and stability sums rather than posterior probabilities, entering the envelope as both endpoints without bounds). Table [11](#tab:r3serial) documents within-player lag-one autocorrelation and the implied finite-career AR(1) variance-inflation diagnostic (median VIF 0.98 to 1.14). Table [12](#tab:r3npmle) verifies NPMLE support resolution and KKT optimality tolerances ($<10^{-8}$) across increasing grid sizes. Table [13](#tab:r3hurdle) documents the hurdle integration and empirical-smearing repairs (64-node Gauss–Hermite quadrature and pooled empirical residual smearing); only the smearing-corrected specification enters Table [10](#tab:r3marginal). The hurdle model counts a bowling appearance as active when at least one legal ball is bowled, so the four ODI and four T20I appearances in which runs were conceded without a legal ball (Table [5](#tab:zeros)) count as inactive and are left out of the magnitude fit; the three affected evaluable ODI careers have joint probabilities below $10^{-8}$. Because limited-overs containment can be negative, its magnitude component uses Student-$t_5$ residuals on the original scale; positive outputs use a log-scale random intercept with empirical smearing.

| Competition | Model | Count | Expected | Count bounds | Expected bounds |
|:---|:---|---:|---:|---:|---:|
| Tests | Gaussian baseline | 1 | 2.70 | 0–1 | 1.59–4.13 |
| Tests | Discipline-specific prior | 1 | 3.14 | 0–1 | 1.64–5.32 |
| Tests | Grid NPMLE prior | 3 | 4.83 | 3–4 | 3.29–6.68 |
| Tests | Paired block 3 | 1 | 3.67 | 1–1 | 3.67–3.67 |
| Tests | Paired block 5 | 1 | 3.70 | 1–1 | 3.70–3.70 |
| Tests | Paired block 10 | 1 | 3.34 | 1–1 | 3.34–3.34 |
| Tests | Two-part hurdle | 0 | 2.37 | 0–1 | 1.21–4.27 |
| ODIs | Gaussian baseline | 10 | 11.89 | 9–10 | 10.33–13.96 |
| ODIs | Discipline-specific prior | 11 | 13.14 | 8–11 | 10.78–16.35 |
| ODIs | Grid NPMLE prior | 11 | 10.84 | 10–11 | 10.12–11.62 |
| ODIs | Paired block 3 | 12 | 13.70 | 12–12 | 13.70–13.70 |
| ODIs | Paired block 5 | 11 | 13.72 | 11–11 | 13.72–13.72 |
| ODIs | Paired block 10 | 12 | 14.20 | 12–12 | 14.20–14.20 |
| ODIs | Two-part hurdle | 6 | 10.72 | 6–8 | 8.39–13.17 |
| T20Is | Gaussian baseline | 22 | 27.38 | 22–23 | 24.62–29.74 |
| T20Is | Discipline-specific prior | 23 | 30.64 | 22–26 | 26.53–34.31 |
| T20Is | Grid NPMLE prior | 24 | 28.14 | 24–24 | 26.48–29.45 |
| T20Is | Paired block 3 | 26 | 29.07 | 26–26 | 29.07–29.07 |
| T20Is | Paired block 5 | 28 | 29.04 | 28–28 | 29.04–29.04 |
| T20Is | Paired block 10 | 29 | 28.33 | 29–29 | 28.33–28.33 |
| T20Is | Two-part hurdle | 18 | 23.65 | 16–22 | 19.13–27.91 |
| County first-class | Gaussian baseline | 10 | 13.91 | 10–11 | 11.96–16.16 |
| County first-class | Discipline-specific prior | 10 | 14.41 | 9–11 | 11.73–17.47 |
| County first-class | Grid NPMLE prior | 16 | 18.84 | 16–16 | 15.94–21.49 |
| County first-class | Paired block 3 | 12 | 15.54 | 12–12 | 15.54–15.54 |
| County first-class | Paired block 5 | 12 | 15.02 | 12–12 | 15.02–15.02 |
| County first-class | Paired block 10 | 13 | 14.10 | 13–13 | 14.10–14.10 |
| County first-class | Two-part hurdle | 8 | 13.19 | 8–10 | 9.82–16.75 |
| Sheffield Shield | Gaussian baseline | 3 | 3.92 | 3–3 | 3.09–5.10 |
| Sheffield Shield | Discipline-specific prior | 3 | 4.14 | 3–3 | 3.12–5.73 |
| Sheffield Shield | Grid NPMLE prior | 3 | 3.25 | 3–3 | 2.69–3.91 |
| Sheffield Shield | Paired block 3 | 3 | 4.14 | 3–3 | 4.14–4.14 |
| Sheffield Shield | Paired block 5 | 3 | 3.90 | 3–3 | 3.90–3.90 |
| Sheffield Shield | Paired block 10 | 2 | 3.49 | 2–2 | 3.49–3.49 |
| Sheffield Shield | Two-part hurdle | 2 | 3.46 | 2–2 | 2.29–5.40 |

Sensitivity to marginal models and paired resampling

Median floors; cutoff 0.5. Paired blocks use 500 resamples and report selection frequencies and stability sums, not posterior probabilities or expected counts. The hurdle uses empirical smearing and deterministic quadrature. NPMLE uses the grid stated in the resolution table. Bounds are Fréchet bounds for the probabilistic models; for the paired-block rows both endpoints equal the direct joint frequency. Neither these bounds nor the model range is a confidence interval.

| Competition        | Discipline | Players | Median lag one | Mean lag one | Median VIF |
|:-------------------|:-----------|--------:|---------------:|-------------:|-----------:|
| Tests              | y_bat      |     677 |          0.001 |       -0.005 |      1.001 |
| Tests              | y_bowl     |     677 |          0.033 |        0.045 |      1.067 |
| ODIs               | y_bat      |     585 |          0.010 |        0.024 |      1.019 |
| ODIs               | y_bowl     |     585 |          0.062 |        0.065 |      1.131 |
| T20Is              | y_bat      |     354 |          0.023 |        0.037 |      1.046 |
| T20Is              | y_bowl     |     354 |          0.068 |        0.063 |      1.144 |
| County first-class | y_bat      |    1734 |          0.025 |        0.018 |      1.051 |
| County first-class | y_bowl     |    1734 |          0.055 |        0.056 |      1.116 |
| Sheffield Shield   | y_bat      |     639 |         -0.008 |       -0.002 |      0.984 |
| Sheffield Shield   | y_bowl     |     639 |          0.045 |        0.051 |      1.091 |

Within-player serial association

Lag-one correlations require at least five appearances and nonzero variance in both lagged series. The finite-career AR(1) variance-inflation diagnostic truncates correlations to \[-0.95,0.95\]. It is not a fitted covariance correction.

| Competition        | Points | Count | Expected | Bat KKT | Bowl KKT |
|:-------------------|-------:|------:|---------:|--------:|---------:|
| County first-class |    161 |    17 |   18.865 | 1.1e-10 |  1.5e-11 |
| County first-class |    321 |    16 |   18.861 | 6.9e-12 |  9.7e-09 |
| County first-class |    641 |    16 |   18.844 | 4.7e-09 |  2.2e-09 |
| County first-class |   1281 |    16 |   18.854 | 4.7e-10 |  3.2e-14 |
| ODIs               |    161 |    12 |   12.036 | 2.2e-15 |  4.1e-14 |
| ODIs               |    321 |    11 |   10.876 | 9.2e-12 |  8.6e-09 |
| ODIs               |    641 |    11 |   10.840 | 9.1e-09 |  8.9e-14 |
| ODIs               |   1281 |    11 |   10.807 | 1.4e-09 |  3.4e-10 |
| Sheffield Shield   |    161 |     3 |    3.190 | 2.1e-13 |  9.7e-12 |
| Sheffield Shield   |    321 |     3 |    3.254 | 3.3e-15 |  5.5e-11 |
| Sheffield Shield   |    641 |     3 |    3.249 | 1.9e-12 |  4.8e-14 |
| Sheffield Shield   |   1281 |     3 |    3.246 | 1.2e-10 |  1.1e-15 |
| T20Is              |    161 |    25 |   28.011 | 7.0e-09 |  4.2e-14 |
| T20Is              |    321 |    24 |   28.097 | 1.2e-12 |  2.9e-09 |
| T20Is              |    641 |    24 |   28.144 | 5.1e-15 |  2.3e-10 |
| T20Is              |   1281 |    24 |   28.175 | 1.3e-10 |  1.2e-10 |
| Tests              |    161 |     3 |    4.862 | 9.9e-09 |  4.6e-13 |
| Tests              |    321 |     3 |    4.861 | 2.5e-09 |  5.6e-10 |
| Tests              |    641 |     3 |    4.863 | 9.8e-11 |  7.8e-09 |
| Tests              |   1281 |     3 |    4.819 | 1.5e-10 |  3.1e-10 |
| Tests              |   2561 |     3 |    4.833 | 7.6e-09 |  1.1e-09 |
| Tests              |   5121 |     3 |    4.806 | 1.8e-09 |  3.1e-15 |

NPMLE support resolution and optimality checks

Nonparametric maximum-likelihood priors fitted to eligible prior-pool players. Points is the number of candidate support points. Count is the number classified; Expected sums joint probabilities. KKT is the maximum mixture-weight directional derivative minus one (per player); the tolerance is 1e-8. Active support optimisation is checked against every grid point. Finer grids assess sensitivity to support resolution.

| Competition        | Variant                | Count | Expected |
|:-------------------|:-----------------------|------:|---------:|
| Tests              | Lognormal: Monte Carlo |     3 |    5.139 |
| Tests              | Lognormal: quadrature  |     3 |    5.145 |
| Tests              | Signed Student-t       |     3 |    5.145 |
| Tests              | Empirical smearing     |     0 |    2.374 |
| ODIs               | Lognormal: Monte Carlo |    14 |   16.991 |
| ODIs               | Lognormal: quadrature  |    14 |   17.027 |
| ODIs               | Signed Student-t       |    14 |   17.027 |
| ODIs               | Empirical smearing     |     6 |   10.724 |
| T20Is              | Lognormal: Monte Carlo |    24 |   32.484 |
| T20Is              | Lognormal: quadrature  |    25 |   32.689 |
| T20Is              | Signed Student-t       |    25 |   32.689 |
| T20Is              | Empirical smearing     |    18 |   23.653 |
| County first-class | Lognormal: Monte Carlo |    19 |   23.627 |
| County first-class | Lognormal: quadrature  |    19 |   23.581 |
| County first-class | Signed Student-t       |    19 |   23.581 |
| County first-class | Empirical smearing     |     8 |   13.186 |
| Sheffield Shield   | Lognormal: Monte Carlo |     4 |    6.084 |
| Sheffield Shield   | Lognormal: quadrature  |     4 |    6.100 |
| Sheffield Shield   | Signed Student-t       |     4 |    6.100 |
| Sheffield Shield   | Empirical smearing     |     2 |    3.459 |

Hurdle integration and conditional-mean sensitivity

Eligible players at median specialist floors. Lognormal rows use a lognormal residual mean, with Monte Carlo or deterministic quadrature integration. Signed Student-t retains negative synthetic outputs and fits them with Student-t residuals (five degrees of freedom) on the original scale; where outputs can be negative, the empirical-smearing row uses the same component. Empirical smearing uses the pooled empirical residual mean and deterministic quadrature. Count is the number classified and Expected sums joint probabilities. Empirical smearing enters the marginal-model comparison.

Tables [14](#tab:r3simulation) through [21](#tab:r3simsheffield) evaluate all seven specifications in known-truth simulations holding observed career lengths, roles and era composition fixed (50 common replications per scenario in Tests and 30 in the remaining competitions, refitting priors and floors in each replicate), where true qualifiers are players whose simulated true means exceed the medians of specialists’ true means. Every retained model overstates the Test expected count by about two players even under Gaussian match residuals (an upward bias of 2.16 players for the Gaussian baseline, MCSE 0.25; 2.64 for the discipline-specific prior; 2.08 for the NPMLE; 1.85 for the hurdle model; and 2.24 to 2.67 for paired blocks). In these Gaussian scenarios every simulated player bowls in every appearance, so the hurdle model reduces to its Student-$t_5$ branch and does not test the empirical-smearing component used for observed Tests. Paired-block schemes use 30 resamples per simulated sample, against 500 in the observed data. Under the severe squared-$t_5$ stress multiplier, baseline upward bias rises to 54.97 players (MCSE 1.14), whereas under the positive mean-one truncated $t_5$ multiplier without squaring it is 2.73 (MCSE 0.29). Neither this check nor the split-career check attributes the bias in expected counts specifically to bowling.

| Scenario         | Quantity               | Replications | Estimate | MCSE |
|:-----------------|:-----------------------|-------------:|---------:|-----:|
| Gaussian         | False classifications  |           50 |     1.74 | 0.20 |
| Zero-inflated    | False classifications  |           50 |     2.84 | 0.27 |
| Squared-t stress | False classifications  |           50 |     4.82 | 0.33 |
| Heteroscedastic  | False classifications  |           50 |     2.34 | 0.22 |
| Block-resampled  | False classifications  |           50 |     2.04 | 0.18 |
| Mild-t5          | False classifications  |           50 |     2.60 | 0.22 |
| Gaussian         | Missed classifications |           50 |     2.04 | 0.18 |
| Zero-inflated    | Missed classifications |           50 |     2.78 | 0.21 |
| Squared-t stress | Missed classifications |           50 |     4.72 | 0.30 |
| Heteroscedastic  | Missed classifications |           50 |     2.36 | 0.16 |
| Block-resampled  | Missed classifications |           50 |     3.08 | 0.24 |
| Mild-t5          | Missed classifications |           50 |     2.80 | 0.21 |
| Gaussian         | Expected-count bias    |           50 |     2.16 | 0.25 |
| Zero-inflated    | Expected-count bias    |           50 |     5.00 | 0.35 |
| Squared-t stress | Expected-count bias    |           50 |    54.97 | 1.14 |
| Heteroscedastic  | Expected-count bias    |           50 |     2.53 | 0.24 |
| Block-resampled  | Expected-count bias    |           50 |     1.54 | 0.27 |
| Mild-t5          | Expected-count bias    |           50 |     2.73 | 0.29 |

Known-truth simulation: Test baseline on the common samples

Fifty replications per scenario, shared by all models. True means, career lengths, roles and era composition are conditioned on the observed player records. The squared-t multiplier is a severe stress test. Mild-t5 is a positive, mean-one truncated t5 multiplier without squaring. MCSE is the replicate SD divided by the square root of replications.

| Model | Blocks | Gaussian | Hetero. | Mild t | Stress | Zeros |
|:---|---:|---:|---:|---:|---:|---:|
| Discipline-specific prior | 2.41 (0.27) | 2.64 (0.25) | 3.43 (0.25) | 3.86 (0.30) | 96.89 (3.33) | 7.07 (0.34) |
| Gaussian baseline | 1.54 (0.27) | 2.16 (0.25) | 2.53 (0.24) | 2.73 (0.29) | 54.97 (1.14) | 5.00 (0.35) |
| Grid NPMLE prior | 1.46 (0.50) | 2.08 (0.42) | 2.54 (0.49) | 1.77 (0.48) | 4.57 (0.80) | 4.24 (0.75) |
| Paired block 10 | 1.77 (0.27) | 2.24 (0.30) | 2.73 (0.29) | 2.66 (0.32) | 19.92 (0.50) | 4.75 (0.36) |
| Paired block 3 | 1.90 (0.27) | 2.67 (0.27) | 3.02 (0.26) | 3.20 (0.30) | 20.63 (0.44) | 5.22 (0.34) |
| Paired block 5 | 1.88 (0.27) | 2.57 (0.25) | 3.09 (0.26) | 3.07 (0.29) | 20.31 (0.46) | 5.15 (0.34) |
| Two-part hurdle | 0.67 (0.28) | 1.85 (0.25) | 1.85 (0.26) | 1.91 (0.31) | 25.93 (0.61) | 3.12 (0.30) |

Test simulation: expected bias

Mean across 50 common replications, with Monte Carlo SE in parentheses; cutoff 0.5. Zeros denotes added zero inflation, Stress the squared-t multiplier, Hetero. empirical heteroscedastic resampling, Blocks circular block resampling, and Mild t the positive mean-one t5 multiplier. Bootstrap bias concerns stability sums. Gaussian refers to residuals, not random effects.

| Model | Blocks | Gaussian | Hetero. | Mild t | Stress | Zeros |
|:---|---:|---:|---:|---:|---:|---:|
| Discipline-specific prior | 2.02 (0.17) | 2.02 (0.21) | 2.30 (0.21) | 2.62 (0.21) | 8.74 (2.83) | 2.92 (0.27) |
| Gaussian baseline | 2.04 (0.18) | 1.74 (0.20) | 2.34 (0.22) | 2.60 (0.22) | 4.82 (0.33) | 2.84 (0.27) |
| Grid NPMLE prior | 2.50 (0.30) | 2.08 (0.24) | 2.94 (0.35) | 2.78 (0.33) | 2.22 (0.23) | 3.26 (0.44) |
| Paired block 10 | 3.58 (0.20) | 3.16 (0.25) | 4.02 (0.28) | 4.26 (0.29) | 18.50 (0.51) | 5.98 (0.33) |
| Paired block 3 | 2.98 (0.20) | 2.32 (0.21) | 3.24 (0.26) | 3.72 (0.24) | 15.46 (0.51) | 4.92 (0.36) |
| Paired block 5 | 3.18 (0.20) | 2.68 (0.23) | 3.66 (0.32) | 4.04 (0.29) | 16.26 (0.52) | 5.22 (0.38) |
| Two-part hurdle | 1.54 (0.19) | 1.76 (0.19) | 1.80 (0.21) | 2.30 (0.23) | 6.02 (0.36) | 1.68 (0.17) |

Test simulation: false count

Mean across 50 common replications, with Monte Carlo SE in parentheses; cutoff 0.5. Zeros denotes added zero inflation, Stress the squared-t multiplier, Hetero. empirical heteroscedastic resampling, Blocks circular block resampling, and Mild t the positive mean-one t5 multiplier. Bootstrap bias concerns stability sums. Gaussian refers to residuals, not random effects.

| Model | Blocks | Gaussian | Hetero. | Mild t | Stress | Zeros |
|:---|---:|---:|---:|---:|---:|---:|
| Discipline-specific prior | 3.12 (0.23) | 2.00 (0.18) | 2.32 (0.16) | 2.76 (0.20) | 4.34 (0.29) | 2.78 (0.22) |
| Gaussian baseline | 3.08 (0.24) | 2.04 (0.18) | 2.36 (0.16) | 2.80 (0.21) | 4.72 (0.30) | 2.78 (0.21) |
| Grid NPMLE prior | 3.04 (0.27) | 2.28 (0.20) | 2.44 (0.18) | 3.26 (0.26) | 5.72 (0.34) | 3.08 (0.28) |
| Paired block 10 | 2.78 (0.22) | 1.70 (0.19) | 2.24 (0.18) | 2.58 (0.20) | 3.28 (0.23) | 2.48 (0.22) |
| Paired block 3 | 2.90 (0.23) | 1.80 (0.18) | 2.14 (0.16) | 2.70 (0.18) | 3.16 (0.24) | 2.52 (0.21) |
| Paired block 5 | 2.84 (0.23) | 1.80 (0.19) | 2.00 (0.15) | 2.62 (0.19) | 3.32 (0.23) | 2.44 (0.21) |
| Two-part hurdle | 3.98 (0.26) | 2.20 (0.19) | 3.42 (0.21) | 3.64 (0.23) | 4.04 (0.29) | 3.60 (0.27) |

Test simulation: missed count

Mean across 50 common replications, with Monte Carlo SE in parentheses; cutoff 0.5. Zeros denotes added zero inflation, Stress the squared-t multiplier, Hetero. empirical heteroscedastic resampling, Blocks circular block resampling, and Mild t the positive mean-one t5 multiplier. Bootstrap bias concerns stability sums. Gaussian refers to residuals, not random effects.

| Scenario         | Model                     |   N |   Bias | MCSE |
|:-----------------|:--------------------------|----:|-------:|-----:|
| Gaussian         | Gaussian baseline         |  30 |   2.67 | 0.52 |
| Gaussian         | Discipline-specific prior |  30 |   3.67 | 0.53 |
| Gaussian         | Paired block 3            |  30 |   3.27 | 0.48 |
| Gaussian         | Paired block 5            |  30 |   3.00 | 0.52 |
| Gaussian         | Paired block 10           |  30 |   3.13 | 0.50 |
| Gaussian         | Two-part hurdle           |  30 |   2.21 | 0.52 |
| Zero-inflated    | Gaussian baseline         |  30 |   3.63 | 0.50 |
| Zero-inflated    | Discipline-specific prior |  30 |   6.56 | 0.50 |
| Zero-inflated    | Grid NPMLE prior          |  30 |   2.84 | 1.00 |
| Zero-inflated    | Paired block 3            |  30 |   4.22 | 0.50 |
| Zero-inflated    | Paired block 5            |  30 |   4.40 | 0.49 |
| Zero-inflated    | Paired block 10           |  30 |   4.37 | 0.48 |
| Zero-inflated    | Two-part hurdle           |  30 |  -1.53 | 0.46 |
| Gaussian         | Grid NPMLE prior          |  30 |  -0.01 | 0.70 |
| Squared-t stress | Gaussian baseline         |  30 |  29.64 | 2.01 |
| Squared-t stress | Discipline-specific prior |  30 |  51.45 | 3.78 |
| Squared-t stress | Grid NPMLE prior          |  30 |  -7.28 | 0.90 |
| Squared-t stress | Paired block 3            |  30 |  13.86 | 0.61 |
| Squared-t stress | Paired block 5            |  30 |  13.74 | 0.70 |
| Squared-t stress | Paired block 10           |  30 |  13.37 | 0.72 |
| Squared-t stress | Two-part hurdle           |  30 | -14.96 | 0.53 |
| Heteroscedastic  | Gaussian baseline         |  30 |   1.68 | 0.57 |
| Heteroscedastic  | Discipline-specific prior |  30 |   3.80 | 0.60 |
| Heteroscedastic  | Grid NPMLE prior          |  30 |   0.65 | 0.75 |
| Heteroscedastic  | Paired block 3            |  30 |   2.14 | 0.51 |
| Heteroscedastic  | Paired block 5            |  30 |   1.85 | 0.54 |
| Heteroscedastic  | Paired block 10           |  30 |   1.92 | 0.57 |
| Heteroscedastic  | Two-part hurdle           |  30 |   0.63 | 0.58 |
| Block-resampled  | Gaussian baseline         |  30 |   2.10 | 0.56 |
| Block-resampled  | Discipline-specific prior |  30 |   3.98 | 0.56 |
| Block-resampled  | Paired block 3            |  30 |   2.84 | 0.55 |
| Block-resampled  | Paired block 5            |  30 |   2.53 | 0.62 |
| Block-resampled  | Paired block 10           |  30 |   2.56 | 0.56 |
| Block-resampled  | Two-part hurdle           |  30 |   0.68 | 0.50 |
| Mild-t5          | Gaussian baseline         |  30 |   1.90 | 0.50 |
| Mild-t5          | Discipline-specific prior |  30 |   4.27 | 0.51 |
| Mild-t5          | Grid NPMLE prior          |  30 |   1.16 | 0.85 |
| Mild-t5          | Paired block 3            |  30 |   2.36 | 0.52 |
| Mild-t5          | Paired block 5            |  30 |   2.58 | 0.51 |
| Mild-t5          | Paired block 10           |  30 |   2.45 | 0.46 |
| Mild-t5          | Two-part hurdle           |  30 |  -0.45 | 0.56 |
| Block-resampled  | Grid NPMLE prior          |  30 |   1.36 | 0.74 |

Alternative-model calibration: ODIs

Thirty common replications per model and scenario, conditional on observed career lengths, roles and era composition. Priors and specialist floors are re-estimated in each replication. N counts replications. Bias is the estimated expected count minus the true count; bootstrap entries instead use selection-stability sums. MCSE is the standard deviation of replicate bias divided by the square root of N.

| Scenario         | Model                     |   N |   Bias | MCSE |
|:-----------------|:--------------------------|----:|-------:|-----:|
| Gaussian         | Gaussian baseline         |  30 |   1.38 | 0.66 |
| Gaussian         | Discipline-specific prior |  30 |   3.29 | 0.67 |
| Gaussian         | Paired block 3            |  30 |   2.85 | 0.78 |
| Gaussian         | Paired block 5            |  30 |   2.37 | 0.80 |
| Gaussian         | Paired block 10           |  30 |   2.34 | 0.82 |
| Gaussian         | Two-part hurdle           |  30 |   0.25 | 0.65 |
| Zero-inflated    | Gaussian baseline         |  30 |   3.84 | 0.72 |
| Zero-inflated    | Discipline-specific prior |  30 |   8.05 | 0.73 |
| Zero-inflated    | Paired block 3            |  30 |   4.23 | 0.63 |
| Zero-inflated    | Paired block 5            |  30 |   4.16 | 0.66 |
| Zero-inflated    | Paired block 10           |  30 |   4.38 | 0.70 |
| Zero-inflated    | Two-part hurdle           |  30 |  -4.22 | 0.69 |
| Zero-inflated    | Grid NPMLE prior          |  30 |  -1.97 | 1.15 |
| Gaussian         | Grid NPMLE prior          |  30 |  -3.42 | 1.55 |
| Squared-t stress | Gaussian baseline         |  30 |  21.58 | 1.08 |
| Squared-t stress | Discipline-specific prior |  30 |  41.91 | 1.31 |
| Squared-t stress | Grid NPMLE prior          |  30 | -28.76 | 0.66 |
| Squared-t stress | Paired block 3            |  30 |  10.27 | 0.78 |
| Squared-t stress | Paired block 5            |  30 |  10.37 | 0.74 |
| Squared-t stress | Paired block 10           |  30 |  10.04 | 0.72 |
| Squared-t stress | Two-part hurdle           |  30 | -26.85 | 0.57 |
| Heteroscedastic  | Gaussian baseline         |  30 |   1.83 | 0.78 |
| Heteroscedastic  | Discipline-specific prior |  30 |   4.95 | 0.77 |
| Heteroscedastic  | Grid NPMLE prior          |  30 |   0.94 | 1.16 |
| Heteroscedastic  | Paired block 3            |  30 |   2.51 | 0.81 |
| Heteroscedastic  | Paired block 5            |  30 |   2.16 | 0.75 |
| Heteroscedastic  | Paired block 10           |  30 |   2.34 | 0.78 |
| Heteroscedastic  | Two-part hurdle           |  30 |  -0.79 | 0.80 |
| Block-resampled  | Gaussian baseline         |  30 |   3.08 | 0.56 |
| Block-resampled  | Discipline-specific prior |  30 |   6.17 | 0.56 |
| Block-resampled  | Grid NPMLE prior          |  30 |  -0.30 | 1.28 |
| Block-resampled  | Paired block 3            |  30 |   3.31 | 0.49 |
| Block-resampled  | Paired block 5            |  30 |   3.35 | 0.53 |
| Block-resampled  | Paired block 10           |  30 |   2.70 | 0.58 |
| Block-resampled  | Two-part hurdle           |  30 |   0.21 | 0.58 |
| Mild-t5          | Gaussian baseline         |  30 |   1.70 | 0.67 |
| Mild-t5          | Discipline-specific prior |  30 |   5.20 | 0.67 |
| Mild-t5          | Paired block 3            |  30 |   2.23 | 0.56 |
| Mild-t5          | Paired block 5            |  30 |   2.12 | 0.68 |
| Mild-t5          | Paired block 10           |  30 |   2.25 | 0.67 |
| Mild-t5          | Two-part hurdle           |  30 |  -2.42 | 0.69 |
| Mild-t5          | Grid NPMLE prior          |  30 |  -3.35 | 0.72 |

Alternative-model calibration: T20Is

Thirty common replications per model and scenario, conditional on observed career lengths, roles and era composition. Priors and specialist floors are re-estimated in each replication. N counts replications. Bias is the estimated expected count minus the true count; bootstrap entries instead use selection-stability sums. MCSE is the standard deviation of replicate bias divided by the square root of N.

| Scenario         | Model                     |   N |   Bias | MCSE |
|:-----------------|:--------------------------|----:|-------:|-----:|
| Gaussian         | Gaussian baseline         |  30 |   3.00 | 0.56 |
| Gaussian         | Discipline-specific prior |  30 |   3.69 | 0.56 |
| Gaussian         | Paired block 3            |  30 |   3.22 | 0.55 |
| Gaussian         | Paired block 5            |  30 |   3.17 | 0.54 |
| Gaussian         | Paired block 10           |  30 |   3.12 | 0.59 |
| Gaussian         | Two-part hurdle           |  30 |   2.73 | 0.57 |
| Zero-inflated    | Gaussian baseline         |  30 |   7.36 | 0.67 |
| Zero-inflated    | Discipline-specific prior |  30 |   9.42 | 0.68 |
| Zero-inflated    | Grid NPMLE prior          |  30 |   3.80 | 1.27 |
| Zero-inflated    | Paired block 3            |  30 |   7.53 | 0.67 |
| Zero-inflated    | Paired block 5            |  30 |   7.74 | 0.69 |
| Zero-inflated    | Paired block 10           |  30 |   7.30 | 0.69 |
| Zero-inflated    | Two-part hurdle           |  30 |   4.85 | 0.69 |
| Gaussian         | Grid NPMLE prior          |  30 |   1.84 | 0.88 |
| Squared-t stress | Gaussian baseline         |  30 |  67.79 | 4.18 |
| Squared-t stress | Discipline-specific prior |  30 | 111.07 | 3.87 |
| Squared-t stress | Grid NPMLE prior          |  30 |  41.01 | 6.66 |
| Squared-t stress | Paired block 3            |  30 |  33.14 | 1.02 |
| Squared-t stress | Paired block 5            |  30 |  33.34 | 0.99 |
| Squared-t stress | Paired block 10           |  30 |  32.18 | 1.11 |
| Squared-t stress | Two-part hurdle           |  30 |  31.66 | 1.20 |
| Heteroscedastic  | Gaussian baseline         |  30 |   3.41 | 0.82 |
| Heteroscedastic  | Discipline-specific prior |  30 |   4.48 | 0.81 |
| Heteroscedastic  | Grid NPMLE prior          |  30 |   1.78 | 1.11 |
| Heteroscedastic  | Paired block 3            |  30 |   3.80 | 0.82 |
| Heteroscedastic  | Paired block 5            |  30 |   3.77 | 0.83 |
| Heteroscedastic  | Paired block 10           |  30 |   3.38 | 0.83 |
| Heteroscedastic  | Two-part hurdle           |  30 |   2.13 | 0.82 |
| Block-resampled  | Gaussian baseline         |  30 |   4.76 | 0.53 |
| Block-resampled  | Discipline-specific prior |  30 |   5.78 | 0.53 |
| Block-resampled  | Grid NPMLE prior          |  30 |   3.71 | 1.09 |
| Block-resampled  | Paired block 3            |  30 |   5.33 | 0.52 |
| Block-resampled  | Paired block 5            |  30 |   5.12 | 0.59 |
| Block-resampled  | Paired block 10           |  30 |   4.85 | 0.63 |
| Block-resampled  | Two-part hurdle           |  30 |   3.97 | 0.64 |
| Mild-t5          | Gaussian baseline         |  30 |   4.66 | 0.56 |
| Mild-t5          | Discipline-specific prior |  30 |   6.05 | 0.56 |
| Mild-t5          | Grid NPMLE prior          |  30 |   4.08 | 1.33 |
| Mild-t5          | Paired block 3            |  30 |   5.10 | 0.58 |
| Mild-t5          | Paired block 5            |  30 |   5.10 | 0.65 |
| Mild-t5          | Paired block 10           |  30 |   4.92 | 0.65 |
| Mild-t5          | Two-part hurdle           |  30 |   3.36 | 0.68 |

Alternative-model calibration: County first-class

Thirty common replications per model and scenario, conditional on observed career lengths, roles and era composition. Priors and specialist floors are re-estimated in each replication. N counts replications. Bias is the estimated expected count minus the true count; bootstrap entries instead use selection-stability sums. MCSE is the standard deviation of replicate bias divided by the square root of N.

| Scenario         | Model                     |   N |  Bias | MCSE |
|:-----------------|:--------------------------|----:|------:|-----:|
| Gaussian         | Gaussian baseline         |  30 |  1.33 | 0.27 |
| Gaussian         | Discipline-specific prior |  30 |  1.69 | 0.27 |
| Gaussian         | Grid NPMLE prior          |  30 |  0.68 | 0.41 |
| Gaussian         | Paired block 3            |  30 |  1.88 | 0.29 |
| Gaussian         | Paired block 5            |  30 |  1.78 | 0.28 |
| Gaussian         | Paired block 10           |  30 |  1.37 | 0.28 |
| Gaussian         | Two-part hurdle           |  30 |  1.11 | 0.27 |
| Zero-inflated    | Gaussian baseline         |  30 |  3.79 | 0.40 |
| Zero-inflated    | Discipline-specific prior |  30 |  5.26 | 0.41 |
| Zero-inflated    | Paired block 3            |  30 |  3.83 | 0.37 |
| Zero-inflated    | Paired block 5            |  30 |  3.78 | 0.40 |
| Zero-inflated    | Paired block 10           |  30 |  3.73 | 0.42 |
| Zero-inflated    | Two-part hurdle           |  30 |  2.49 | 0.35 |
| Zero-inflated    | Grid NPMLE prior          |  30 |  3.24 | 0.66 |
| Squared-t stress | Gaussian baseline         |  30 | 45.70 | 1.67 |
| Squared-t stress | Discipline-specific prior |  30 | 75.18 | 2.17 |
| Squared-t stress | Grid NPMLE prior          |  30 |  1.71 | 1.17 |
| Squared-t stress | Paired block 3            |  30 | 17.60 | 0.76 |
| Squared-t stress | Paired block 5            |  30 | 17.25 | 0.71 |
| Squared-t stress | Paired block 10           |  30 | 16.53 | 0.67 |
| Squared-t stress | Two-part hurdle           |  30 | 19.95 | 0.88 |
| Heteroscedastic  | Gaussian baseline         |  30 |  1.42 | 0.27 |
| Heteroscedastic  | Discipline-specific prior |  30 |  2.00 | 0.27 |
| Heteroscedastic  | Grid NPMLE prior          |  30 |  1.75 | 0.54 |
| Heteroscedastic  | Paired block 3            |  30 |  2.09 | 0.26 |
| Heteroscedastic  | Paired block 5            |  30 |  1.91 | 0.30 |
| Heteroscedastic  | Paired block 10           |  30 |  1.65 | 0.31 |
| Heteroscedastic  | Two-part hurdle           |  30 |  0.72 | 0.31 |
| Block-resampled  | Gaussian baseline         |  30 |  1.22 | 0.35 |
| Block-resampled  | Discipline-specific prior |  30 |  1.81 | 0.37 |
| Block-resampled  | Grid NPMLE prior          |  30 |  0.79 | 0.58 |
| Block-resampled  | Paired block 3            |  30 |  1.40 | 0.37 |
| Block-resampled  | Paired block 5            |  30 |  1.34 | 0.37 |
| Block-resampled  | Paired block 10           |  30 |  1.18 | 0.41 |
| Block-resampled  | Two-part hurdle           |  30 |  0.55 | 0.41 |
| Mild-t5          | Gaussian baseline         |  30 |  2.74 | 0.44 |
| Mild-t5          | Discipline-specific prior |  30 |  3.50 | 0.46 |
| Mild-t5          | Paired block 3            |  30 |  3.13 | 0.47 |
| Mild-t5          | Paired block 5            |  30 |  3.10 | 0.47 |
| Mild-t5          | Paired block 10           |  30 |  2.97 | 0.51 |
| Mild-t5          | Two-part hurdle           |  30 |  2.08 | 0.43 |
| Mild-t5          | Grid NPMLE prior          |  30 |  2.16 | 0.75 |

Alternative-model calibration: Sheffield Shield

Thirty common replications per model and scenario, conditional on observed career lengths, roles and era composition. Priors and specialist floors are re-estimated in each replication. N counts replications. Bias is the estimated expected count minus the true count; bootstrap entries instead use selection-stability sums. MCSE is the standard deviation of replicate bias divided by the square root of N.

# Joint sensitivity and alternative populations

| Competition        |       Activity |  Floor | Count range | Percent range |
|:-------------------|---------------:|-------:|------------:|--------------:|
| Tests              |   All observed | Median |         0–5 |       0.0–0.6 |
| Tests              |   All observed |   75th |         0–0 |       0.0–0.0 |
| Tests              | Absent in 2025 | Median |         0–5 |       0.0–0.8 |
| Tests              | Absent in 2025 |   75th |         0–0 |       0.0–0.0 |
| ODIs               |   All observed | Median |        4–19 |       0.7–2.9 |
| ODIs               |   All observed |   75th |         0–1 |       0.0–0.1 |
| ODIs               | Absent in 2025 | Median |        3–14 |       0.5–2.5 |
| ODIs               | Absent in 2025 |   75th |         0–3 |       0.0–0.5 |
| T20Is              |   All observed | Median |       11–40 |      3.4–10.2 |
| T20Is              |   All observed |   75th |         1–7 |       0.2–1.8 |
| T20Is              | Absent in 2025 | Median |        4–17 |      3.6–11.7 |
| T20Is              | Absent in 2025 |   75th |         0–3 |       0.0–3.2 |
| County first-class |   All observed | Median |        6–20 |       0.4–1.1 |
| County first-class |   All observed |   75th |         2–4 |       0.1–0.2 |
| County first-class | Absent in 2025 | Median |        8–20 |       0.5–1.2 |
| County first-class | Absent in 2025 |   75th |         2–4 |       0.1–0.3 |
| Sheffield Shield   |   All observed | Median |         3–4 |       0.4–0.6 |
| Sheffield Shield   |   All observed |   75th |         1–2 |       0.1–0.3 |
| Sheffield Shield   | Absent in 2025 | Median |         3–4 |       0.5–0.8 |
| Sheffield Shield   | Absent in 2025 |   75th |         1–2 |       0.2–0.4 |

Joint threshold sensitivity under both activity conventions

Within each floor, ranges cross 15/20/25 innings, three bowling-exposure minima, actual/nominal position and probability cutoffs 0.3/0.5/0.7. Priors, role pools and floors are re-estimated. There are 108 cells per competition under each activity convention, hence 216 per competition. Absent in 2025 excludes players with any appearance during 2025; absence does not establish retirement. The evaluability ball gate is the smaller of 500 balls and the tested workload minimum.

| Format |             Pool | Percentile | Eligible | Independence | Coupling range |
|:-------|-----------------:|-----------:|---------:|-------------:|---------------:|
| ODIs   |              All |         65 |      585 |           12 |          12–12 |
| ODIs   |              All |         75 |      585 |           10 |           9–10 |
| ODIs   |              All |         85 |      585 |            8 |            8–8 |
| ODIs   | Twelve countries |         65 |      497 |            7 |            7–7 |
| ODIs   | Twelve countries |         75 |      497 |            4 |            4–5 |
| ODIs   | Twelve countries |         85 |      497 |            4 |            4–4 |
| T20Is  |              All |         65 |      354 |           26 |          24–27 |
| T20Is  |              All |         75 |      354 |           22 |          22–23 |
| T20Is  |              All |         85 |      354 |           19 |          19–21 |
| T20Is  | Twelve countries |         65 |      119 |            4 |            4–5 |
| T20Is  | Twelve countries |         75 |      119 |            4 |            4–4 |
| T20Is  | Twelve countries |         85 |      119 |            4 |            4–4 |

Limited-overs reference populations and economy percentiles

All reference economies, era scales, specialist pools and priors are rebuilt. The fixed twelve-country subset uses match-level team identity and the twelve countries listed in Appendix A4; it is not historical ICC membership. Conditional posterior counts use median floors and probability 0.5.

| Format             | Baseline | Role priors | Prior coverage | Native wickets |
|:-------------------|---------:|------------:|---------------:|---------------:|
| Tests              |        1 |           0 |        677/677 |              1 |
| ODIs               |       10 |           8 |        582/585 |              3 |
| T20Is              |       22 |          21 |        349/354 |              4 |
| County first-class |       10 |          12 |      1734/1734 |             10 |
| Sheffield Shield   |        3 |           3 |        639/639 |              3 |

Benchmark counts under alternative priors and bowling currencies

Median specialist floors, baseline exposure rules and joint probability threshold 0.5 under independence. Role-specific priors are fitted separately where at least 30 prior players are available; prior coverage reports evaluable players with estimable role priors. Three ODI and five T20 evaluable players lack such priors and are not classified in that column. The native-wicket column rebuilds the bowling floor and prior in era-normalised wickets; long-format standardisation already cancels the wicket price, so those counts coincide exactly.

The threshold grid crosses five axes (innings minimum, bowling minimum, batting-position rule, specialist floor and probability cutoff), giving 108 cells, and repeats all 108 cells for players with no 2025 appearance, giving 216 cells per competition (Table [22](#tab:grid)). Candidate eligibility changes with the tested innings minimum (15, 20 or 25) and requires either 20 wickets or the smaller of 500 balls and the tested bowling minimum; in T20Is, low-ball combinations expand evaluable denominators at 375 balls without altering the classified counts. Nine exposure combinations are refitted under each activity convention. Position, floor and probability choices are crossed within those fits; posterior coupling is reported in a separate block.

The workload rule cumulates batting innings and balls over a career. Two intensity rules test whether the classification depends on that cumulation. The participation rule also requires a batting role to include an innings in positions one to seven in at least half of all appearances, and a bowling role to include bowling in at least half of all appearances. The ball-intensity rule requires the bowling minimum to be reached at an average of at least one-thirtieth of the minimum per appearance, so that 2,000 balls over 150 matches does not qualify. Both rules rebuild the specialist pools and floors. The participation rule removes 23 per cent of county dual-role players and the ball-intensity rule 44 per cent, but neither changes a joint count by more than two (Table [25](#tab:classification_sensitivity)). Stable counts do not mean that every qualifier performs both tasks regularly: some players who clear both benchmarks hold no dual role under any of the rules.

| Specification | Tests | ODIs | T20Is | County first-class | Sheffield Shield |
|:---|---:|---:|---:|---:|---:|
| Baseline | 1 (154) | 10 (195) | 22 (176) | 10 (518) | 3 (174) |
| Participation intensity | 1 (147) | 10 (147) | 22 (135) | 10 (397) | 3 (166) |
| Ball intensity | 1 (115) | 9 (90) | 24 (79) | 10 (290) | 3 (141) |
| Posterior-mean floors | 3 (154) | 14 (195) | 25 (176) | 13 (518) | 4 (174) |
| Player-specific variance, $\nu$=5 | 0 (154) | 8 (195) | 21 (176) | 9 (518) | 3 (174) |
| Player-specific variance, $\nu$=20 | 0 (154) | 9 (195) | 21 (176) | 9 (518) | 3 (174) |

Joint-benchmark counts under alternative workload rules, floors and variances

Entries are the number of evaluable players whose joint probability of exceeding both median specialist floors is at least one half under posterior independence; dual-role counts are in parentheses. Participation intensity also requires an innings at seven or higher in at least half of all appearances for a batting role, and bowling in at least half of all appearances for a bowling role. Ball intensity requires the ball minimum to be reached at an average of at least one-thirtieth of the minimum per appearance (66.7 balls in the long formats). Both rebuild the specialist pools and floors. Posterior-mean floors take the median of the specialists’ shrunken rather than observed career means. Player-specific variance replaces the common residual variance with each player’s own variance shrunk towards it with $\nu$ prior degrees of freedom.

| Specification | Shakib Al Hasan | Chris Cairns | Ian Botham |
|:---|---:|---:|---:|
| Baseline | 0.54 \[0.49, 0.61\] | 0.36 \[0.30, 0.39\] | 0.33 \[0.33, 0.33\] |
| Participation intensity | 0.54 \[0.49, 0.61\] | 0.35 \[0.30, 0.39\] | 0.32 \[0.32, 0.32\] |
| Ball intensity | 0.52 \[0.46, 0.61\] | 0.31 \[0.25, 0.34\] | 0.26 \[0.26, 0.26\] |
| Posterior-mean floors | 0.73 \[0.72, 0.77\] | 0.55 \[0.53, 0.57\] | 0.55 \[0.55, 0.55\] |
| Player-specific variance, $\nu$=5 | 0.46 \[0.41, 0.52\] | 0.29 \[0.13, 0.39\] | 0.33 \[0.31, 0.33\] |
| Player-specific variance, $\nu$=20 | 0.47 \[0.42, 0.53\] | 0.30 \[0.16, 0.39\] | 0.33 \[0.32, 0.33\] |

Joint probabilities of the leading Test candidates

Joint probability of exceeding both median specialist floors under posterior independence, with the Fréchet bounds in brackets. Specifications as in Table [25](#tab:classification_sensitivity).

Table [26](#tab:test_candidates) follows the three leading Test candidates across these benchmark-construction specifications. Shakib Al Hasan ranks first across those variations, whereas across the alternative marginal models in Table [10](#tab:r3marginal) the grid NPMLE places Ian Botham (0.889), Chris Cairns (0.663) and Vinoo Mankad (0.636) above 0.5 and Shakib at 0.453, and under the two-part hurdle model no Test player reaches 0.5 (Shakib Al Hasan 0.438, Chris Cairns 0.411, Ian Botham 0.316). His baseline classification is sensitive to dependence assumptions, residual variance and marginal specification, and floors built from posterior means raise Cairns and Botham above one half. Across the 216-cell threshold grid, the largest Test count at probability cutoff 0.5 is three; the overall maximum of five occurs only at cutoff 0.3 under both activity conventions, representing 0.6 per cent of evaluable players across all observed careers and 0.8 per cent when players active in 2025 are excluded, because the denominator differs between cells.

Table [27](#tab:r3bworkloadraw) cross-tabulates workload roles against raw dual-floor status within each evaluable population, together with batting-share quartiles. All 154 dual-role Test players are evaluable yet only one clears both floors; raw qualifiers outside the dual role comprise three batting-role players in ODIs, five in T20Is and one bowling specialist in each domestic competition.

|             |                    |        |     |      |                    |     |     |     |
|:------------|:-------------------|:-------|----:|-----:|-------------------:|----:|----:|----:|
| Competition | Role               | Status |   N |      |                    |     |     |     |
| eligible    |                    |        |     |      |                    |     |     |     |
| quartiles   | Undefined          | Zero   | One |      |                    |     |     |     |
| Tests       | Batting role       | Below  | 106 | 15.7 | 0.67 / 0.84 / 0.93 |   0 |   0 |   0 |
| Tests       | Batting role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| Tests       | Dual role          | Below  | 153 | 22.6 | 0.40 / 0.56 / 0.74 |   0 |   0 |   0 |
| Tests       | Dual role          | Clears |   1 |  0.1 | 0.37 / 0.37 / 0.37 |   0 |   0 |   0 |
| Tests       | Bowling role       | Below  | 404 | 59.7 | 0.07 / 0.12 / 0.18 |   0 |   0 |   0 |
| Tests       | Bowling role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| Tests       | Insufficient/other | Below  |  13 |  1.9 | 0.16 / 0.28 / 0.46 |   0 |   0 |   0 |
| Tests       | Insufficient/other | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| ODIs        | Batting role       | Below  |  62 | 10.6 | 0.98 / 1.00 / 1.00 |   0 |   0 |  36 |
| ODIs        | Batting role       | Clears |   3 |  0.5 | 0.87 / 0.88 / 0.89 |   0 |   0 |   0 |
| ODIs        | Dual role          | Below  | 185 | 31.6 | 0.84 / 0.96 / 1.00 |   0 |   0 |  60 |
| ODIs        | Dual role          | Clears |  10 |  1.7 | 0.77 / 0.80 / 0.86 |   0 |   0 |   0 |
| ODIs        | Bowling role       | Below  | 322 | 55.0 | 0.41 / 0.64 / 0.93 |   0 |   0 |  72 |
| ODIs        | Bowling role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| ODIs        | Insufficient/other | Below  |   3 |  0.5 | 0.66 / 0.68 / 0.84 |   0 |   0 |   1 |
| ODIs        | Insufficient/other | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| T20Is       | Batting role       | Below  |  49 | 13.8 | 0.84 / 0.96 / 0.98 |   0 |   0 |   7 |
| T20Is       | Batting role       | Clears |   5 |  1.4 | 0.85 / 0.88 / 0.92 |   0 |   0 |   0 |
| T20Is       | Dual role          | Below  | 153 | 43.2 | 0.73 / 0.89 / 1.00 |   0 |   0 |  39 |
| T20Is       | Dual role          | Clears |  23 |  6.5 | 0.84 / 0.86 / 0.90 |   0 |   0 |   0 |
| T20Is       | Bowling role       | Below  | 119 | 33.6 | 0.45 / 0.63 / 1.00 |   0 |   0 |  31 |
| T20Is       | Bowling role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| T20Is       | Insufficient/other | Below  |   5 |  1.4 | 0.80 / 0.87 / 1.00 |   0 |   0 |   2 |
| T20Is       | Insufficient/other | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| County      | Batting role       | Below  | 237 | 13.7 | 0.77 / 0.91 / 0.97 |   0 |   0 |   0 |
| County      | Batting role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| County      | Dual role          | Below  | 505 | 29.1 | 0.40 / 0.57 / 0.77 |   0 |   0 |   0 |
| County      | Dual role          | Clears |  13 |  0.7 | 0.32 / 0.36 / 0.38 |   0 |   0 |   0 |
| County      | Bowling role       | Below  | 937 | 54.0 | 0.08 / 0.14 / 0.21 |   0 |   0 |   0 |
| County      | Bowling role       | Clears |   1 |  0.1 | 0.28 / 0.28 / 0.28 |   0 |   0 |   0 |
| County      | Insufficient/other | Below  |  41 |  2.4 | 0.17 / 0.28 / 0.49 |   0 |   0 |   0 |
| County      | Insufficient/other | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| Shield      | Batting role       | Below  |  97 | 15.2 | 0.71 / 0.83 / 0.92 |   0 |   0 |   0 |
| Shield      | Batting role       | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |
| Shield      | Dual role          | Below  | 171 | 26.8 | 0.38 / 0.50 / 0.67 |   0 |   0 |   0 |
| Shield      | Dual role          | Clears |   3 |  0.5 | 0.30 / 0.30 / 0.33 |   0 |   0 |   0 |
| Shield      | Bowling role       | Below  | 359 | 56.2 | 0.08 / 0.12 / 0.19 |   0 |   0 |   0 |
| Shield      | Bowling role       | Clears |   1 |  0.2 | 0.35 / 0.35 / 0.35 |   0 |   0 |   0 |
| Shield      | Insufficient/other | Below  |   8 |  1.3 | 0.37 / 0.46 / 0.55 |   0 |   0 |   0 |
| Shield      | Insufficient/other | Clears |   0 |  0.0 |          – / – / – |   0 |   0 |   0 |

Workload role and raw dual-floor status

All evaluable players; specialist median floors. Posterior status uses independent Gaussian marginals at 0.5. Shares use the baseline currency; no balance cutoff. Zero cells are explicit. Quartiles exclude undefined shares. County denotes county first-class; Shield denotes Sheffield Shield.

Table [28](#tab:r3brarity) reports full-population and within-dual-role re-pairing references across all five competitions, together with limited-overs wicket benchmarks and twelve-country pools. Within the dual role, shortfalls persist in Tests (1 against 5.0, $p = 0.0064$) and county cricket (13 against 27.2, $p = 0.0002$), are marginal for ODI containment (10 against 14.6, $p = 0.0402$) and are absent or imprecise in the Shield (3 against 4.7, $p = 0.2368$) and T20Is (23 against 19.7); under wickets per match, shortfalls appear in both ODIs (3 against 23.6, $p = 0.0002$) and T20Is (9 against 16.2, $p = 0.0106$), while twelve-country T20I references are small and imprecise.

|             |        |             |                |      |       |       |         |        |
|:------------|:-------|:------------|:---------------|-----:|------:|------:|--------:|-------:|
| Competition | Pool   | Currency    | Population     |    N | Joint |  Mean |         |        |
| range       | p      |             |                |      |       |       |         |        |
| Tests       | All    | Wickets     | All evaluable  |  677 |     1 |  45.6 |   37–54 | 0.0002 |
| Tests       | All    | Wickets     | Dual role only |  154 |     1 |   5.0 |     2–8 | 0.0064 |
| ODIs        | All    | Containment | All evaluable  |  585 |    13 |  33.4 |   26–40 | 0.0002 |
| ODIs        | All    | Containment | Dual role only |  195 |    10 |  14.6 |   10–19 | 0.0402 |
| T20Is       | All    | Containment | All evaluable  |  354 |    28 |  30.0 |   23–37 | 0.3389 |
| T20Is       | All    | Containment | Dual role only |  176 |    23 |  19.7 |   14–25 | 0.9206 |
| County      | All    | Wickets     | All evaluable  | 1734 |    14 | 123.2 | 109–138 | 0.0002 |
| County      | All    | Wickets     | Dual role only |  518 |    13 |  27.2 |   21–34 | 0.0002 |
| Shield      | All    | Wickets     | All evaluable  |  639 |     4 |  32.3 |   24–40 | 0.0002 |
| Shield      | All    | Wickets     | Dual role only |  174 |     3 |   4.7 |     2–8 | 0.2368 |
| ODIs        | All    | Wickets     | All evaluable  |  585 |     3 |  23.6 |   17–30 | 0.0002 |
| ODIs        | All    | Wickets     | Dual role only |  195 |     3 |   3.0 |     1–6 | 0.6585 |
| ODIs        | Twelve | Containment | All evaluable  |  497 |     6 |  26.8 |   21–33 | 0.0002 |
| ODIs        | Twelve | Containment | Dual role only |  163 |     5 |  10.8 |    7–15 | 0.0042 |
| ODIs        | Twelve | Wickets     | All evaluable  |  497 |     1 |  19.3 |   14–25 | 0.0002 |
| ODIs        | Twelve | Wickets     | Dual role only |  163 |     1 |   2.4 |     0–5 | 0.2026 |
| T20Is       | All    | Wickets     | All evaluable  |  354 |     9 |  16.2 |   10–22 | 0.0106 |
| T20Is       | All    | Wickets     | Dual role only |  176 |     7 |   7.8 |    4–12 | 0.4445 |
| T20Is       | Twelve | Containment | All evaluable  |  119 |     4 |   6.1 |     3–9 | 0.1272 |
| T20Is       | Twelve | Containment | Dual role only |   55 |     4 |   3.6 |     1–6 | 0.7826 |
| T20Is       | Twelve | Wickets     | All evaluable  |  119 |     1 |   3.0 |     1–5 | 0.1182 |
| T20Is       | Twelve | Wickets     | Dual role only |   55 |     1 |   0.6 |     0–1 | 1.0000 |

Observed dual-floor counts and re-pairing references

Median specialist floors, rebuilt within each country pool and currency. The twelve-country pool retains matches against associates. Dual role only rows use the same specialist floors as all evaluable players. Entry-decade and career-appearance strata; 5,000 exact permutation-count draws. The p-value is the lower tail, with a plus-one correction. County denotes county first-class; Shield denotes Sheffield Shield.

Table [29](#tab:r3bratefloors) holds era normalisation fixed and switches one denominator at a time on the same evaluable players (using wickets in limited overs). In Tests, the joint count and its stratified re-pairing reference are 1 against 45.6 per match, 6 against 49.8 with batting per innings, 13 against 49.7 with bowling per ball and 17 against 53.3 with both; the bowling denominator accounts for most of the rise, yet a large shortfall remains in every cell, while the separate native-rate row (which also drops era normalisation) gives 18 Test qualifiers against 57.4 under independence (55.3 under stratified re-pairing).

|  |  |  |  |  |  |  |  |  |  |  |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Competition | Batting | Bowling | Bat | Bowl | Joint | In | Out | Indep. | Mean |  |
| range |  |  |  |  |  |  |  |  |  |  |
| Tests | match | match | 133 | 217 | 1 | 0 | 0 | 42.6 | 45.6 | 37–54 |
| Tests | innings | match | 142 | 217 | 6 | 5 | 0 | 45.5 | 49.8 | 41–59 |
| Tests | match | ball | 133 | 256 | 13 | 12 | 0 | 50.3 | 49.7 | 42–58 |
| Tests | innings | ball | 142 | 256 | 17 | 16 | 0 | 53.7 | 53.3 | 45–62 |
| Tests | innings, no era scale | ball | 146 | 266 | 18 | 17 | 0 | 57.4 | 55.3 | 47–64 |
| ODIs | match | match | 84 | 172 | 3 | 0 | 0 | 24.7 | 23.6 | 17–30 |
| ODIs | innings | match | 95 | 172 | 3 | 0 | 0 | 27.9 | 26.8 | 20–34 |
| ODIs | match | ball | 84 | 218 | 14 | 12 | 1 | 31.3 | 29.8 | 23–37 |
| ODIs | innings | ball | 95 | 218 | 19 | 17 | 1 | 35.4 | 34.2 | 27–42 |
| ODIs | innings, no era scale | ball | 93 | 215 | 17 | 15 | 1 | 34.2 | 31.9 | 25–39 |
| T20Is | match | match | 65 | 87 | 9 | 0 | 0 | 16.0 | 16.2 | 10–22 |
| T20Is | innings | match | 71 | 87 | 10 | 1 | 0 | 17.4 | 17.8 | 12–24 |
| T20Is | match | ball | 65 | 157 | 29 | 21 | 1 | 28.8 | 27.5 | 21–34 |
| T20Is | innings | ball | 71 | 157 | 33 | 25 | 1 | 31.5 | 30.1 | 23–37 |
| T20Is | innings, no era scale | ball | 70 | 161 | 31 | 23 | 1 | 31.8 | 29.6 | 23–37 |
| County | match | match | 380 | 523 | 14 | 0 | 0 | 114.6 | 123.2 | 109–138 |
| County | innings | match | 433 | 523 | 27 | 13 | 0 | 130.6 | 139.0 | 124–154 |
| County | match | ball | 380 | 620 | 63 | 51 | 2 | 135.9 | 134.8 | 120–150 |
| County | innings | ball | 433 | 620 | 80 | 68 | 2 | 154.8 | 152.9 | 137–168 |
| County | innings, no era scale | ball | 418 | 610 | 74 | 62 | 2 | 147.0 | 149.6 | 134–165 |
| Shield | match | match | 119 | 193 | 4 | 0 | 0 | 35.9 | 32.3 | 24–40 |
| Shield | innings | match | 133 | 193 | 6 | 2 | 0 | 40.2 | 37.1 | 29–45 |
| Shield | match | ball | 119 | 242 | 20 | 18 | 2 | 45.1 | 38.9 | 31–47 |
| Shield | innings | ball | 133 | 242 | 25 | 23 | 2 | 50.4 | 44.5 | 36–53 |
| Shield | innings, no era scale | ball | 137 | 248 | 27 | 24 | 1 | 53.2 | 48.5 | 40–57 |

One denominator at a time, with fixed era scales

The first four rows in each competition use sums of the same era-normalised runs and wickets; only denominators and their median specialist floors change. Candidates and role pools are fixed. Native rates omit era normalisation and are shown for comparison. In and Out compare with match/match. In limited overs all these rows use wickets. Re-pairing uses 5,000 draws in the existing strata. County denotes county first-class; Shield denotes Sheffield Shield.

Table [30](#tab:r3beligibilitygates) tests format-scaled candidate ball gates at one quarter, one half and the full workload minimum, with and without the 20-wicket route. Long-format and ODI shortfalls hold at every gate, whereas T20Is show a shortfall at 125 balls (35 against 44.6, $p = 0.0208$) and none that is statistically distinguishable at 250 or 500 balls.

|             |       |       |      |     |       |         |        |
|:------------|------:|------:|-----:|----:|------:|--------:|-------:|
| Competition | Balls |       |      |     |       |         |        |
| wickets     |     N | Joint | Mean |     |       |         |        |
| range       |     p |       |      |     |       |         |        |
| Tests       |   500 |   Yes |  677 |   1 |  45.6 |   37–54 | 0.0002 |
| Tests       |   500 |    No |  677 |   1 |  45.6 |   37–54 | 0.0002 |
| Tests       |  1000 |   Yes |  631 |   1 |  38.3 |   30–46 | 0.0002 |
| Tests       |  1000 |    No |  631 |   1 |  38.3 |   30–46 | 0.0002 |
| Tests       |  2000 |   Yes |  585 |   1 |  32.2 |   25–39 | 0.0002 |
| Tests       |  2000 |    No |  558 |   1 |  30.3 |   24–37 | 0.0002 |
| ODIs        |   250 |   Yes |  634 |  13 |  38.5 |   31–47 | 0.0002 |
| ODIs        |   250 |    No |  634 |  13 |  38.5 |   31–47 | 0.0002 |
| ODIs        |   500 |   Yes |  585 |  13 |  33.4 |   26–40 | 0.0002 |
| ODIs        |   500 |    No |  585 |  13 |  33.4 |   26–40 | 0.0002 |
| ODIs        |  1000 |   Yes |  535 |  12 |  27.8 |   21–34 | 0.0002 |
| ODIs        |  1000 |    No |  517 |  10 |  25.9 |   20–32 | 0.0002 |
| T20Is       |   125 |   Yes |  492 |  35 |  44.6 |   36–53 | 0.0208 |
| T20Is       |   125 |    No |  492 |  35 |  44.6 |   36–53 | 0.0208 |
| T20Is       |   250 |   Yes |  431 |  35 |  38.7 |   31–46 | 0.2172 |
| T20Is       |   250 |    No |  429 |  35 |  38.2 |   30–46 | 0.2525 |
| T20Is       |   500 |   Yes |  354 |  28 |  30.0 |   23–37 | 0.3389 |
| T20Is       |   500 |    No |  295 |  23 |  19.4 |   14–25 | 0.9270 |
| County      |   500 |   Yes | 1734 |  14 | 123.2 | 109–138 | 0.0002 |
| County      |   500 |    No | 1734 |  14 | 123.2 | 109–138 | 0.0002 |
| County      |  1000 |   Yes | 1624 |  14 | 113.3 | 100–127 | 0.0002 |
| County      |  1000 |    No | 1623 |  14 | 113.3 | 100–127 | 0.0002 |
| County      |  2000 |   Yes | 1541 |  14 | 102.4 |  89–115 | 0.0002 |
| County      |  2000 |    No | 1456 |  14 |  96.0 |  83–109 | 0.0002 |
| Shield      |   500 |   Yes |  639 |   4 |  32.3 |   24–40 | 0.0002 |
| Shield      |   500 |    No |  639 |   4 |  32.3 |   24–40 | 0.0002 |
| Shield      |  1000 |   Yes |  582 |   4 |  25.8 |   19–33 | 0.0002 |
| Shield      |  1000 |    No |  582 |   4 |  25.8 |   19–33 | 0.0002 |
| Shield      |  2000 |   Yes |  549 |   4 |  23.0 |   16–30 | 0.0002 |
| Shield      |  2000 |    No |  534 |   4 |  22.2 |   16–29 | 0.0002 |

Format-scaled candidate eligibility

Twenty batting innings throughout. Ball gates are one quarter, one half and the full workload minimum. The wicket route is optional. Baseline roles, specialist floors and era normalisation are fixed. Limited overs use containment. Re-pairing uses the existing strata and 5,000 draws; p is the lower tail with a plus-one correction. County denotes county first-class; Shield denotes Sheffield Shield.

Table [31](#tab:r3currency) cross-tabulates limited-overs classifications under run containment and era-normalised wickets. In the all-country sample, only 2 ODI players (Shakib Al Hasan and Brandon McMullen) and 2 T20I players (Shakib Al Hasan and Taranjeet Singh) qualify under both currencies, while 8 ODI and 20 T20I players qualify on containment alone and 1 ODI player (Ryan ten Doeschate) and 2 T20I players (Habib Khan and Nalin Nipiko) qualify on wickets alone. Within the twelve-country pool, 4 players qualify on containment and 0 on wickets in either format. For containment, a lower share of match-level variance lies between players (intraclass correlations of 0.102 in ODIs and 0.099 in T20Is, compared with 0.315 and 0.273 for wickets).

| Format | Pool             | Containment only | Wickets only | Both | Neither |
|:-------|:-----------------|-----------------:|-------------:|-----:|--------:|
| ODIs   | All countries    |                8 |            1 |    2 |     574 |
| ODIs   | Twelve countries |                4 |            0 |    0 |     493 |
| T20Is  | All countries    |               20 |            2 |    2 |     330 |
| T20Is  | Twelve countries |                4 |            0 |    0 |     115 |

Bowling currency changes the selected players

Counts concern joint batting and bowling exceedance probabilities at cutoff 0.5. Both currencies use the same batting marginal and eligible players. The twelve-country reference rebuilds era scales, specialist floors and priors. Profiles use equal player weights; scorecards do not identify bowling phase.

The fixed twelve-country sensitivity retains appearances for Afghanistan, Australia, Bangladesh, England, India, Ireland, New Zealand, Pakistan, South Africa, Sri Lanka, West Indies and Zimbabwe, including their matches against associates, and rebuilds careers, eligibility and all references afterwards. This deliberately fixed subset must not be described as historical ICC membership or as a nationality assigned from a player’s modal team. It removes associate-country observations from the reference exercise, including those of players who later switched sides.

Additional machine-readable blocks report constant-30 versus era-priced wickets; 20% price perturbations; the exact legacy batting-share intervals; application of both discipline-specific bands; native-wicket instead of containment benchmarks; heterogeneous priors by workload role; and exclusion of all participants in the unresolved county match. The main conclusions are qualified where currency or reference-population changes alter counts. The four probabilistic marginal models treat batting and bowling separately and do not estimate the correlation between them; modern phase-level valuation and a bivariate latent-output model are not claimed, so scorecard context limits and dependence uncertainty remain visible in the manuscript.

# Chronological prediction and competing definitions

| Format             |  Definition | Dual n | Bat ref. | Run gap | Bowl ref. | Wicket gap |
|:-------------------|------------:|-------:|---------:|--------:|----------:|-----------:|
| County first-class | Average gap |     23 |      123 |   -7.86 |        97 |      -1.44 |
| County first-class |    Workload |     19 |      136 |   -6.80 |       103 |      -1.30 |
| ODIs               | Average gap |     27 |      113 |   -6.28 |        99 |      -0.66 |
| ODIs               |     Sadekar |     45 |      101 |   -5.87 |       104 |      -0.75 |
| ODIs               |    Workload |     17 |      128 |   -7.57 |       106 |      -0.41 |
| Sheffield Shield   | Average gap |     10 |       45 |   -2.09 |        39 |      -2.15 |
| Sheffield Shield   |    Workload |      9 |       50 |    2.72 |        40 |      -1.38 |
| T20Is              | Average gap |      5 |       29 |   -1.62 |        22 |      -0.52 |
| T20Is              |    Workload |      3 |       32 |   -4.52 |        23 |      -0.20 |
| Tests              | Average gap |     11 |       57 |    7.14 |        35 |      -1.48 |
| Tests              |    Workload |      9 |       61 |   -1.73 |        38 |      -1.89 |

Subsequent native output under alternative early labels

Unadjusted equal-player mean differences: labelled dual-role group minus the relevant workload-specialist reference, removing overlapping labels from that reference. First 30 appearances determine labels; later matches completed within five calendar years determine outcomes. The average-gap rule is batting average above bowling average when both exist. The Sadekar participation rule is implemented in ODIs only. These descriptive contrasts use different selected groups and are not causal costs or significance tests.

The first 30 appearances define the early window, and the final completion date defines its landmark. Only later matches completed within five calendar years contribute future output. The forecasting population includes zero subsequent play. The output-gap population conditions on at least one subsequent appearance and is labelled separately. The two denominators cannot be interchanged.

Training outcomes finish before 1 January 2010, while test landmarks fall from that date through the latest date allowing five-year follow-up. The T20 split is 1 January 2019. Players with windows overlapping the split are embargoed. Training/test sample sizes are 402/109 for Tests, 417/259 for ODIs, 62/60 for T20Is, 1,557/262 for county cricket and 455/101 for the Shield. Currency references are fixed from matches completed before the landmark’s calendar year, initially looking back five years, then ten and all prior history until 100 matches are obtained where possible, with at least 20 prior matches required; landmarks without an eligible reference are dropped from all models (one T20I landmark). For limited overs, the prospective reference needs at least one exposure-qualified bowler; the larger thirty-bowler rule belongs to the retrospective exercise. The retained reference-pool sizes are available in the forecast records. No full-career benchmark enters a prospective feature.

All five competing models include the four shared exposure and output predictors alongside workload role. The workload model adds only the role. The average-gap model adds the role, the early batting-average minus bowling-average difference and separate indicators for undefined batting and bowling averages; only one held-out ODI player lacks a batting average and no training cohort does, so the batting-missing indicator is aliased during training. The share model adds the role, logarithmic output volume per appearance and a three-degree-of-freedom natural cubic spline in share. Its two interior knots are at one third and two thirds of the training share range, avoiding degenerate quantile knots caused by the mass at one. The RCA model replaces the share with share divided by the training-only $S_{\mathrm{bat}}$ and rescales those knots and boundaries by that constant, so the two design matrices span the same space and predictions are verified equal; the symmetric RCA form preserves rankings rather than guaranteeing identical spline predictions. The conventional separate-input model adds the role, spline terms in early runs and wickets per appearance and bowling participation.

The outcome is output per calendar year, which combines output per match with the number of matches a player is selected for. Every model in the baseline forecast table of the main text therefore includes four shared exposure terms: the logarithm of the number of days from debut to the 30th appearance, the number of matches starting in the 365 days up to and including the landmark date, and early runs and wickets per year, with the denominator set to at least one year, evaluated alongside a training-mean benchmark. Table [34](#tab:forecast_exposure) compares the models with and without these exposure terms and on an earlier 2000 split; Table [35](#tab:r3forecastalternative) reports the 2000-split RMSEs with the training-mean benchmark (T20Is began too recently for an earlier split). Without exposure terms, richer models forecast worse than the role alone in several cases, most clearly for county runs. To measure sampling variability in forecast differentials against the exposure-only model, Table [36](#tab:r3forecastinference) and Figure [2](#fig:forecast_differences) report paired percentage RMSE changes with 2,000 entry-team cluster-bootstrap resamples and Holm adjustment across the four distinct competing specifications within each competition and outcome. A Diebold–Mariano test does not apply because the held-out errors belong to cross-sectional player cohorts clustered by entry team rather than to an ordered stationary time series. Table [33](#tab:r3bforecastteams) reports entry-team counts and sizes for all forecast samples: held-out baseline samples span 10 entry teams in Tests, 18 in ODIs, 18 in T20Is, 18 in county cricket and 6 in the Shield, so bootstrap intervals in Tests and the Shield rest on few clusters. Across 40 baseline annual comparisons, 27 pointwise 95 per cent intervals include zero, and only 2 additions survive Holm adjustment: batting share (or RCA) reduces Test runs RMSE by 1.85 per cent (95 per cent interval \[-3.33, -0.57\], Holm $p = 0.008$), and workload role reduces ODI wickets RMSE by 2.32 per cent (\[-3.58, -0.60\], Holm $p = 0.040$). Neither survives outer refitting uncertainty across 399 joint training-and-test resamples (for T20I models that include role, 309 refits are valid; the other 90 lack a role level in training that appears in the test data): Test runs share lowers RMSE by 3.15 runs per year (interval \[-5.98, 0.99\]) and ODI wickets role lowers RMSE by 0.12 wickets per year (\[-0.22, 0.04\]). Conversely, several richer models significantly worsen forecasts after Holm adjustment, including separate performance inputs for county runs (10.33 per cent higher RMSE), county wickets (13.64 per cent) and ODI runs (11.28 per cent), batting share for county runs (7.43 per cent), and workload role for Test wickets (2.05 per cent). The largest point improvement is 2.48 per cent in the baseline split (ODI wickets with average gap, not surviving Holm adjustment) and 3.64 per cent (3 Holm-surviving improvements) on the 2000 split. Early runs and wickets per year are themselves measures of output, so role labels and output shares add little once early playing frequency and output are in the model.

|             |             |          |      |       |          |        |         |      |
|:------------|:------------|:---------|-----:|------:|---------:|-------:|--------:|-----:|
| Competition | Split       | Sample   |    N | Teams | Smallest | Median | Largest |      |
| per cent    |             |          |      |       |          |        |         |      |
| Tests       | Baseline    | training |  402 |    10 |        2 |   40.0 |      92 | 22.9 |
| Tests       | Baseline    | held out |  109 |    10 |        2 |   11.5 |      14 | 12.8 |
| Tests       | Alternative | training |  285 |     8 |        4 |   31.0 |      74 | 26.0 |
| Tests       | Alternative | held out |  214 |    10 |        5 |   23.0 |      30 | 14.0 |
| ODIs        | Baseline    | training |  417 |    11 |        9 |   46.0 |      56 | 13.4 |
| ODIs        | Baseline    | held out |  259 |    18 |        1 |   14.5 |      27 | 10.4 |
| ODIs        | Alternative | training |  210 |     9 |        2 |   27.0 |      35 | 16.7 |
| ODIs        | Alternative | held out |  511 |    19 |        2 |   34.0 |      49 |  9.6 |
| T20Is       | Baseline    | training |   62 |    10 |        1 |    6.5 |      10 | 16.1 |
| T20Is       | Baseline    | held out |   60 |    18 |        1 |    3.5 |       6 | 10.0 |
| County      | Baseline    | training | 1557 |    18 |       21 |   87.5 |     123 |  7.9 |
| County      | Baseline    | held out |  262 |    18 |       10 |   14.0 |      25 |  9.5 |
| County      | Alternative | training | 1329 |    18 |        2 |   75.0 |     101 |  7.6 |
| County      | Alternative | held out |  529 |    18 |       21 |   28.5 |      42 |  7.9 |
| Shield      | Baseline    | training |  455 |     6 |       24 |   73.5 |     112 | 24.6 |
| Shield      | Baseline    | held out |  101 |     6 |       14 |   16.0 |      21 | 20.8 |
| Shield      | Alternative | training |  376 |     6 |       14 |   63.0 |      95 | 25.3 |
| Shield      | Alternative | held out |  180 |     6 |       25 |   30.0 |      36 | 20.0 |

Entry-team support in forecast samples

Counts refer to the common forecast samples and are verified against saved inference and prediction files. Team size counts players. The CSV also reports the inverse sum of squared team shares. No few-cluster inference correction is implied by these descriptive counts. County denotes county first-class; Shield denotes Sheffield Shield.

| Split | Competition | Outcome | Role | Best other | X only | Role + X | Best other + X |
|:---|:---|:---|---:|---:|---:|---:|---:|
| 2010 | Tests | Runs/year | 207.6 | 185.8 | 170.2 | 170.1 | 167.0 |
| 2010 | Tests | Wickets/year | 8.2 | 8.2 | 7.5 | 7.7 | 7.6 |
| 2010 | ODIs | Runs/year | 183.3 | 183.6 | 163.5 | 168.7 | 171.5 |
| 2010 | ODIs | Wickets/year | 5.2 | 5.2 | 5.3 | 5.1 | 5.1 |
| 2019 | T20Is | Runs/year | 102.9 | 101.6 | 99.3 | 99.1 | 97.1 |
| 2019 | T20Is | Wickets/year | 4.6 | 4.3 | 4.4 | 4.4 | 4.3 |
| 2010 | County first-class | Runs/year | 292.1 | 294.0 | 248.7 | 255.3 | 255.8 |
| 2010 | County first-class | Wickets/year | 14.5 | 14.5 | 10.9 | 11.5 | 11.5 |
| 2010 | Sheffield Shield | Runs/year | 146.3 | 144.6 | 147.6 | 147.6 | 147.0 |
| 2010 | Sheffield Shield | Wickets/year | 7.0 | 6.8 | 6.5 | 6.5 | 6.5 |
| 2000 | Tests | Runs/year | 248.9 | 232.0 | 189.5 | 188.9 | 186.7 |
| 2000 | Tests | Wickets/year | 8.6 | 8.3 | 7.4 | 7.4 | 7.3 |
| 2000 | ODIs | Runs/year | 180.3 | 176.9 | 168.1 | 169.6 | 169.4 |
| 2000 | ODIs | Wickets/year | 6.0 | 5.9 | 5.8 | 5.8 | 5.7 |
| 2000 | County first-class | Runs/year | 290.5 | 292.1 | 281.8 | 271.6 | 271.6 |
| 2000 | County first-class | Wickets/year | 15.8 | 15.9 | 11.4 | 12.4 | 12.4 |
| 2000 | Sheffield Shield | Runs/year | 168.8 | 167.9 | 161.3 | 160.1 | 159.7 |
| 2000 | Sheffield Shield | Wickets/year | 7.0 | 6.8 | 6.8 | 6.8 | 6.7 |

Forecast error with and without exposure predictors

Root mean squared errors on the later cohort. Best other is the lowest error among the average-gap, share, RCA and separate-input models. X only is a model with the exposure terms alone. Other columns marked X add them to the stated predictors. The exposure terms are log days from debut to the 30th appearance, appearances in the preceding 365 days, and early runs and wickets per year (denominator at least one year). The baseline split matches Table 5 of the main text; the alternative split moves the training/test boundary to 2000. T20Is began too recently for an earlier split.

|                    |              |       |       |       |       |       |       |
|:-------------------|:-------------|------:|------:|------:|------:|------:|------:|
| Competition        | Outcome      |       |       |       |       |       |       |
| mean               | Exposure     |       |       |       |       |       |       |
| role               |              |       |       |       |       |       |       |
| averages           |              |       |       |       |       |       |       |
| share              |              |       |       |       |       |       |       |
| outputs            |              |       |       |       |       |       |       |
| Tests              | Runs/year    | 279.9 | 189.5 | 188.9 | 189.8 | 186.7 | 187.2 |
| Tests              | Wickets/year |  11.3 |   7.4 |   7.4 |   7.4 |   7.3 |   7.4 |
| ODIs               | Runs/year    | 205.5 | 168.1 | 169.6 | 169.4 | 170.7 | 172.4 |
| ODIs               | Wickets/year |   7.0 |   5.8 |   5.8 |   5.7 |   5.9 |   5.8 |
| County first-class | Runs/year    | 318.9 | 281.8 | 271.6 | 271.6 | 303.7 | 320.7 |
| County first-class | Wickets/year |  15.9 |  11.4 |  12.4 |  12.4 |  12.9 |  14.5 |
| Sheffield Shield   | Runs/year    | 207.1 | 161.3 | 160.1 | 161.8 | 159.7 | 161.0 |
| Sheffield Shield   | Wickets/year |   9.2 |   6.8 |   6.8 |   6.8 |   6.7 |   6.7 |

Alternative chronological forecast errors

Root mean squared errors. Mean is the training mean. Other specifications include the four common exposure predictors. Average models have separate batting- and bowling-average missing flags. Share and RCA predictions coincide.

| Competition | Outcome | Model | Change | 95% interval | Holm p |
|:---|:---|:---|---:|---:|---:|
| Tests | Runs/year | Workload role | -0.07 | \[-1.05, 0.75\] | 1.000 |
| Tests | Runs/year | Traditional averages | 0.42 | \[-3.59, 3.81\] | 1.000 |
| Tests | Runs/year | Batting share | -1.85 | \[-3.33, -0.57\] | 0.008 |
| Tests | Runs/year | Separate outputs | -1.64 | \[-3.34, -0.15\] | 0.135 |
| Tests | Wickets/year | Workload role | 2.05 | \[0.87, 3.22\] | 0.014 |
| Tests | Wickets/year | Traditional averages | 1.91 | \[0.83, 2.99\] | 0.014 |
| Tests | Wickets/year | Batting share | 1.85 | \[-1.02, 4.85\] | 0.394 |
| Tests | Wickets/year | Separate outputs | 1.35 | \[-2.59, 4.71\] | 0.448 |
| ODIs | Runs/year | Workload role | 3.16 | \[-0.80, 7.18\] | 0.100 |
| ODIs | Runs/year | Traditional averages | 5.32 | \[0.68, 10.39\] | 0.064 |
| ODIs | Runs/year | Batting share | 4.87 | \[0.79, 9.69\] | 0.064 |
| ODIs | Runs/year | Separate outputs | 11.28 | \[5.23, 17.50\] | 0.006 |
| ODIs | Wickets/year | Workload role | -2.32 | \[-3.58, -0.60\] | 0.040 |
| ODIs | Wickets/year | Traditional averages | -2.48 | \[-4.10, -0.24\] | 0.061 |
| ODIs | Wickets/year | Batting share | 3.75 | \[-0.46, 9.46\] | 0.187 |
| ODIs | Wickets/year | Separate outputs | 4.02 | \[-1.31, 10.92\] | 0.187 |
| T20Is | Runs/year | Workload role | -0.16 | \[-6.06, 7.65\] | 1.000 |
| T20Is | Runs/year | Traditional averages | -1.48 | \[-6.57, 4.90\] | 1.000 |
| T20Is | Runs/year | Batting share | -2.18 | \[-6.89, 3.96\] | 1.000 |
| T20Is | Runs/year | Separate outputs | 0.89 | \[-4.50, 5.59\] | 1.000 |
| T20Is | Wickets/year | Workload role | 2.14 | \[-4.34, 6.04\] | 1.000 |
| T20Is | Wickets/year | Traditional averages | 1.59 | \[-4.72, 5.43\] | 1.000 |
| T20Is | Wickets/year | Batting share | 10.92 | \[-4.27, 24.50\] | 0.832 |
| T20Is | Wickets/year | Separate outputs | -1.85 | \[-9.59, 7.15\] | 1.000 |
| County first-class | Runs/year | Workload role | 2.68 | \[-2.85, 7.06\] | 0.597 |
| County first-class | Runs/year | Traditional averages | 2.86 | \[-2.85, 7.46\] | 0.597 |
| County first-class | Runs/year | Batting share | 7.43 | \[2.34, 11.49\] | 0.028 |
| County first-class | Runs/year | Separate outputs | 10.33 | \[5.07, 14.61\] | 0.002 |
| County first-class | Wickets/year | Workload role | 5.29 | \[-1.91, 12.07\] | 0.324 |
| County first-class | Wickets/year | Traditional averages | 5.14 | \[-2.42, 12.08\] | 0.324 |
| County first-class | Wickets/year | Batting share | 6.65 | \[-1.38, 14.41\] | 0.324 |
| County first-class | Wickets/year | Separate outputs | 13.64 | \[3.16, 23.28\] | 0.032 |
| Sheffield Shield | Runs/year | Workload role | 0.02 | \[-0.64, 0.90\] | 1.000 |
| Sheffield Shield | Runs/year | Traditional averages | 1.13 | \[0.26, 2.48\] | 0.068 |
| Sheffield Shield | Runs/year | Batting share | -0.37 | \[-2.52, 1.26\] | 1.000 |
| Sheffield Shield | Runs/year | Separate outputs | 0.99 | \[-1.38, 3.41\] | 1.000 |
| Sheffield Shield | Wickets/year | Workload role | -0.44 | \[-1.83, 1.19\] | 1.000 |
| Sheffield Shield | Wickets/year | Traditional averages | -0.55 | \[-2.05, 1.06\] | 1.000 |
| Sheffield Shield | Wickets/year | Batting share | 0.02 | \[-2.53, 2.67\] | 1.000 |
| Sheffield Shield | Wickets/year | Separate outputs | -0.67 | \[-2.81, 1.66\] | 1.000 |

Paired changes in held-out forecast error

Percentage RMSE change relative to exposure alone; negative favours the added predictors. Intervals use 2,000 entry-team resamples of paired errors. Two-sided null-centred bootstrap p-values concern squared-error differences; Holm adjustment is within format, outcome and split across four distinct competing specifications.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_sup_v1.pdf]*
Paired percentage changes in held-out annual forecast RMSE relative to the four-predictor exposure model across 40 baseline comparisons. Negative values favour the added predictors. Horizontal bars show pointwise 95 per cent entry-team bootstrap intervals conditional on fitted training models, whereas colours reflect Holm-adjusted significance across the four competing models within each competition and outcome (so grey intervals can exclude zero pointwise). Neither of the two Holm-surviving improvements survives the separate outer refitting-uncertainty check.

|                    |          |       |       |       |       |       |
|:-------------------|---------:|------:|------:|------:|------:|------:|
| Competition        |          |       |       |       |       |       |
| mean               | Exposure |       |       |       |       |       |
| role               |          |       |       |       |       |       |
| averages           |          |       |       |       |       |       |
| share              |          |       |       |       |       |       |
| outputs            |          |       |       |       |       |       |
| Tests              |    0.061 | 0.050 | 0.049 | 0.049 | 0.032 | 0.036 |
| ODIs               |    0.021 | 0.023 | 0.023 | 0.023 | 0.025 | 0.034 |
| County first-class |    0.005 | 0.004 | 0.004 | 0.003 | 0.004 | 0.004 |
| Sheffield Shield   |    0.029 | 0.027 | 0.022 | 0.024 | 0.023 | 0.023 |

Future dual-output Brier scores with shared exposure predictors

Training-only target floors and ridge penalty one. T20I specialist training pools are too small. All slopes except the intercept are standardised and penalised.

For the supplementary binary forecast (Table [37](#tab:r3brier)), the outcome is future annual output at least equal to both training specialist medians. Both specialist training pools must have 30 players, so T20I is unreported for this target. Every competing model includes the four shared exposure predictors alongside training-mean and exposure-only benchmarks. Logistic models use a fixed ridge penalty of one on standardised slopes, with an unpenalised intercept, rather than allowing sparse cells to generate separation. All feature standardisation, spline bases and outcome floors use training data. No baseline binary addition survives Holm adjustment relative to the exposure-only model; no superiority test or universal predictive ranking is claimed.

The alternative-definition output file compares workload and positive-average-gap labels in all five formats, and the documented Sadekar label in ODIs, using these same early windows and later native outcomes. A reference specialist who also receives the alternative dual label is removed from that comparison’s specialist group to prevent self-comparison. Thus reference counts are reported separately for each definition. These descriptive contrasts make the meaning of the label visible; they are not five independent validations of a common all-rounder construct.

# Output margins, uncertainty and the additive index

| Competition | Cohort | Role | N | Participation | Balls | Wickets/ball | Wickets/match |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Tests | Held-out | Dual role | 9 | 0.88 | 115.2 | 0.015 | 1.52 |
| Tests | Held-out | Bowling role | 38 | 1.00 | 210.6 | 0.018 | 3.68 |
| Tests | All completed | Dual role | 64 | 0.85 | 160.9 | 0.014 | 1.90 |
| Tests | All completed | Bowling role | 166 | 0.99 | 229.2 | 0.016 | 3.70 |
| ODIs | Held-out | Dual role | 17 | 0.89 | 41.0 | 0.021 | 0.78 |
| ODIs | Held-out | Bowling role | 106 | 0.97 | 49.4 | 0.027 | 1.32 |
| ODIs | All completed | Dual role | 61 | 0.90 | 44.1 | 0.023 | 0.89 |
| ODIs | All completed | Bowling role | 326 | 0.97 | 49.9 | 0.026 | 1.24 |
| T20Is | Held-out | Dual role | 3 | 0.88 | 16.7 | 0.056 | 0.82 |
| T20Is | Held-out | Bowling role | 23 | 0.98 | 20.9 | 0.055 | 1.12 |
| T20Is | All completed | Dual role | 8 | 0.91 | 18.5 | 0.050 | 0.85 |
| T20Is | All completed | Bowling role | 63 | 0.98 | 21.0 | 0.053 | 1.08 |
| County first-class | Held-out | Dual role | 19 | 0.87 | 110.8 | 0.016 | 1.58 |
| County first-class | Held-out | Bowling role | 103 | 0.98 | 169.9 | 0.019 | 3.11 |
| County first-class | All completed | Dual role | 204 | 0.86 | 139.9 | 0.016 | 1.98 |
| County first-class | All completed | Bowling role | 721 | 0.97 | 172.7 | 0.017 | 2.93 |
| Sheffield Shield | Held-out | Dual role | 9 | 0.90 | 125.4 | 0.016 | 1.78 |
| Sheffield Shield | Held-out | Bowling role | 40 | 0.99 | 201.3 | 0.017 | 3.34 |
| Sheffield Shield | All completed | Dual role | 94 | 0.92 | 156.6 | 0.014 | 1.97 |
| Sheffield Shield | All completed | Bowling role | 184 | 0.99 | 215.2 | 0.016 | 3.42 |

Appearance-pooled later bowling margins

Sensitivity weighting: ratios of group totals, conditional on subsequent play. These are not the weights of the decade-adjusted role contrast. Participation is the fraction of appearances with bowling; Balls is balls per bowled match.

| Competition        | Measure                | Estimate |              95% CI | Valid |
|:-------------------|:-----------------------|---------:|--------------------:|------:|
| Tests              | Wicket gap             |   -1.867 |  \[-2.505, -1.193\] |  2000 |
| Tests              | Participation          |   -0.261 |  \[-0.376, -0.129\] |  2000 |
| Tests              | Balls per bowled match |   -1.411 |  \[-1.959, -0.789\] |  2000 |
| Tests              | Wickets per ball       |   -0.195 |   \[-0.530, 0.102\] |  2000 |
| Tests              | Workload share         |    0.895 |    \[0.710, 1.064\] |  2000 |
| ODIs               | Wicket gap             |   -0.403 |  \[-0.583, -0.198\] |  2000 |
| ODIs               | Participation          |   -0.059 |  \[-0.093, -0.024\] |  2000 |
| ODIs               | Balls per bowled match |   -0.136 |  \[-0.250, -0.034\] |  2000 |
| ODIs               | Wickets per ball       |   -0.208 |  \[-0.377, -0.024\] |  2000 |
| ODIs               | Workload share         |    0.484 |    \[0.203, 0.914\] |  2000 |
| T20Is              | Wicket gap             |   -0.195 |   \[-0.575, 0.149\] |  1914 |
| T20Is              | Participation          |   -0.076 |   \[-0.127, 0.027\] |  1914 |
| T20Is              | Balls per bowled match |   -0.211 |  \[-0.300, -0.090\] |  1914 |
| T20Is              | Wickets per ball       |    0.092 |   \[-0.193, 0.302\] |  1914 |
| T20Is              | Workload share         |    1.474 | \[-16.759, 15.542\] |  1914 |
| County first-class | Wicket gap             |   -1.302 |  \[-1.890, -0.705\] |  2000 |
| County first-class | Participation          |   -0.269 |  \[-0.400, -0.161\] |  2000 |
| County first-class | Balls per bowled match |   -0.839 |  \[-1.166, -0.430\] |  2000 |
| County first-class | Wickets per ball       |   -0.193 |   \[-0.536, 0.064\] |  2000 |
| County first-class | Workload share         |    0.851 |    \[0.692, 1.068\] |  2000 |
| Sheffield Shield   | Wicket gap             |   -1.381 |  \[-2.357, -0.585\] |  2000 |
| Sheffield Shield   | Participation          |   -0.289 |  \[-0.470, -0.094\] |  2000 |
| Sheffield Shield   | Balls per bowled match |   -1.056 |  \[-1.585, -0.501\] |  2000 |
| Sheffield Shield   | Wickets per ball       |   -0.036 |   \[-0.560, 0.231\] |  2000 |
| Sheffield Shield   | Workload share         |    0.974 |    \[0.735, 1.306\] |  2000 |

Held-out matched-weight Shapley decomposition

The gap equals the decade-adjusted wickets coefficient. Contributions average the six orders of replacing participation, balls per bowled match and wickets per ball. Workload share is the sum of the first two contributions divided by the gap. Entry-team resampling recomputes the decade weights; invalid draws are excluded and counted. Intervals are entry-team bootstrap percentile intervals. Valid counts usable resamples. Contributions are wickets per match; workload share is a fraction.

| Competition        | Measure                | Estimate |              95% CI | Valid |
|:-------------------|:-----------------------|---------:|--------------------:|------:|
| Tests              | Wicket gap             |   -1.661 |  \[-2.169, -1.202\] |  2000 |
| Tests              | Participation          |   -0.332 |  \[-0.440, -0.214\] |  2000 |
| Tests              | Balls per bowled match |   -0.930 |  \[-1.189, -0.690\] |  2000 |
| Tests              | Wickets per ball       |   -0.399 |  \[-0.672, -0.059\] |  2000 |
| Tests              | Workload share         |    0.760 |    \[0.664, 0.959\] |  2000 |
| ODIs               | Wicket gap             |   -0.312 |  \[-0.431, -0.202\] |  2000 |
| ODIs               | Participation          |   -0.083 |  \[-0.137, -0.044\] |  2000 |
| ODIs               | Balls per bowled match |   -0.123 |  \[-0.150, -0.094\] |  2000 |
| ODIs               | Wickets per ball       |   -0.106 |  \[-0.195, -0.015\] |  2000 |
| ODIs               | Workload share         |    0.659 |    \[0.494, 0.933\] |  2000 |
| T20Is              | Wicket gap             |   -0.066 |   \[-0.288, 0.177\] |  2000 |
| T20Is              | Participation          |   -0.062 |  \[-0.114, -0.008\] |  2000 |
| T20Is              | Balls per bowled match |   -0.115 |  \[-0.217, -0.014\] |  2000 |
| T20Is              | Wickets per ball       |    0.112 |   \[-0.089, 0.380\] |  2000 |
| T20Is              | Workload share         |    2.701 | \[-16.209, 18.624\] |  2000 |
| County first-class | Wicket gap             |   -0.882 |  \[-1.078, -0.668\] |  2000 |
| County first-class | Participation          |   -0.275 |  \[-0.329, -0.218\] |  2000 |
| County first-class | Balls per bowled match |   -0.521 |  \[-0.618, -0.404\] |  2000 |
| County first-class | Wickets per ball       |   -0.087 |   \[-0.192, 0.010\] |  2000 |
| County first-class | Workload share         |    0.901 |    \[0.816, 1.015\] |  2000 |
| Sheffield Shield   | Wicket gap             |   -1.428 |  \[-1.594, -1.217\] |  2000 |
| Sheffield Shield   | Participation          |   -0.192 |  \[-0.262, -0.120\] |  2000 |
| Sheffield Shield   | Balls per bowled match |   -0.932 |  \[-1.078, -0.714\] |  2000 |
| Sheffield Shield   | Wickets per ball       |   -0.304 |  \[-0.453, -0.149\] |  2000 |
| Sheffield Shield   | Workload share         |    0.787 |    \[0.706, 0.886\] |  2000 |

All completed matched-weight Shapley decomposition

The gap equals the decade-adjusted wickets coefficient. Contributions average the six orders of replacing participation, balls per bowled match and wickets per ball. Workload share is the sum of the first two contributions divided by the gap. Entry-team resampling recomputes the decade weights; invalid draws are excluded and counted. Intervals are entry-team bootstrap percentile intervals. Valid counts usable resamples. Contributions are wickets per match; workload share is a fraction.

| Format             | Dual n | Pooled |      Pooled CI | Weighted |    Weighted CI |
|:-------------------|-------:|-------:|---------------:|---------:|---------------:|
| Tests              |      9 |   1.35 | \[1.02, 1.67\] |     1.40 | \[1.04, 1.77\] |
| ODIs               |     17 |   1.22 | \[1.04, 1.40\] |     1.38 | \[1.16, 1.60\] |
| T20Is              |      3 |   1.49 | \[1.26, 1.72\] |     1.59 | \[1.39, 1.79\] |
| County first-class |     19 |   1.41 | \[1.22, 1.60\] |     1.42 | \[1.19, 1.65\] |
| Sheffield Shield   |      9 |   1.39 | \[1.03, 1.74\] |     1.58 | \[1.28, 1.87\] |

Additive specialist-relative native output

Sum of the dual-role group’s batting output relative to the batting-role group and its wickets relative to the bowling-role group, per appearance, in the held-out cohorts. Pooled entries divide group totals by group appearances, the weighting used in Table [38](#tab:r3margins); weighted entries average each player’s own rates. Confidence intervals (CI, 95 per cent) use an entry-team delete-one jackknife. The index omits fielding, specialist secondary output, constrained bowling opportunities and team production.

| Format             | Outcome | Players | 95% coverage |  RMSE |
|:-------------------|--------:|--------:|-------------:|------:|
| Tests              |    Runs |     108 |         91.7 | 13.73 |
| Tests              | Wickets |     108 |         88.0 |  0.63 |
| ODIs               |    Runs |     255 |         84.7 |  7.90 |
| ODIs               | Wickets |     255 |         85.1 |  0.35 |
| T20Is              |    Runs |      59 |         94.9 |  4.93 |
| T20Is              | Wickets |      59 |         91.5 |  0.23 |
| County first-class |    Runs |     261 |         82.8 | 12.86 |
| County first-class | Wickets |     261 |         81.6 |  0.65 |
| Sheffield Shield   |    Runs |      99 |         93.9 | 13.24 |
| Sheffield Shield   | Wickets |      99 |         84.8 |  0.74 |

Predictive checks for a constant player-output model

Training-only Gaussian random-intercept priors use native output in first-30-match histories. Coverage concerns later per-match means, conditional on subsequent play and its observed exposure. It checks transport across career stages, not the calibration of unobserved ability. Undercoverage cautions against literal interpretations of the retrospective posterior classifications.

Regression contrasts in the main text give each player equal weight, control for landmark decade and use CR2 clustering by initial team with Satterthwaite degrees of freedom (Pustejovsky and Tipton 2018), alongside within-decade randomisation $p$-values (4,999 individual-level draws; permutations do not preserve entry-team clustering) and 80 per cent minimum detectable effects for both the held-out cohort and all completed 30-appearance landmarks with subsequent play. Only contrasts with at least five dual-role and five reference players enter the primary held-out family, leaving eight estimated contrasts from a planned family of ten because held-out T20Is contain only 3 dual-role players. Holm adjustment applies to the CR2 $p$-values and retains family size ten within each cohort (Holm 1979); omitted contrasts are not used to shrink the multiplicity penalty. Leave-one-dual-player-out ranges for the all-completed wicket contrasts confirm that the longer-format deficits do not depend on a single player (\[-1.71, -1.63\] wickets per match in Tests, \[-0.32, -0.30\] in ODIs, \[-0.90, -0.87\] in county cricket and \[-1.46, -1.40\] in the Shield; the T20I range \[-0.17, 0.02\] crosses zero).

To align the three-margin bowling decomposition with the decade-adjusted regression coefficient, each landmark decade receives weight $\omega_d \propto n_{1d}n_{0d}/(n_{1d}+n_{0d})$ and weights $a_p=\omega_d/n_{gd}$ apply to each player’s per-appearance rates (equivalently weighting each appearance by $a_p/M_p$) before forming the two group aggregates, reproducing the regression wicket gap identically. Factor replacement across the six orders is performed between those two aggregated groups; Tables [39](#tab:r3decomposition) and [40](#tab:r3decompositionall) report the exact Shapley contributions (averaging over the six replacement orders of participation, balls per bowled match and wickets per ball) with 2,000 entry-team bootstrap resamples for held-out and all completed landmarks. Table [38](#tab:r3margins) reports the appearance-pooled margins as a labelled sensitivity weighting. Tables [43](#tab:r3ratios) and [44](#tab:r3ratiosall) give matched-weight and appearance-pooled entry-team bootstrap intervals for the dual-role to specialist ratio of each bowling margin. Under matched weights, workload accounts for 76.0 to 97.4 per cent of the gap in the first-class formats (and exceeds 70 per cent under pooled weights as well), whereas ODI workload shares are 48.4 per cent (held-out) and 65.9 per cent (all completed), and in seven of ten comparisons matched per-ball wicket ratios are closer to one than pooled ratios (the exceptions are all-completed Tests, 0.848 against 0.849, and both T20I cohorts). All three held-out first-class intervals include one (Tests \[0.78, 1.04\], county cricket \[0.77, 1.03\] and the Shield \[0.73, 1.11\]), whereas across all completed landmarks Tests (\[0.76, 0.98\]) and the Shield (\[0.83, 0.94\]) lie below one and county cricket (\[0.92, 1.00\]) reaches one.

| Competition | Weighting | Margin | Ratio | 95% CI | Valid |
|:---|:---|:---|---:|---:|---:|
| Tests | Matched | Participation | 0.89 | \[0.85, 0.95\] | 2000 |
| Tests | Matched | Balls per bowled match | 0.53 | \[0.38, 0.72\] | 2000 |
| Tests | Matched | Wickets per ball | 0.92 | \[0.78, 1.04\] | 2000 |
| Tests | Pooled | Participation | 0.88 | \[0.79, 0.94\] | 2000 |
| Tests | Pooled | Balls per bowled match | 0.55 | \[0.40, 0.67\] | 2000 |
| Tests | Pooled | Wickets per ball | 0.86 | \[0.68, 0.98\] | 2000 |
| ODIs | Matched | Participation | 0.94 | \[0.91, 0.98\] | 2000 |
| ODIs | Matched | Balls per bowled match | 0.87 | \[0.78, 0.97\] | 2000 |
| ODIs | Matched | Wickets per ball | 0.81 | \[0.66, 0.98\] | 2000 |
| ODIs | Pooled | Participation | 0.92 | \[0.88, 0.96\] | 2000 |
| ODIs | Pooled | Balls per bowled match | 0.83 | \[0.74, 0.93\] | 2000 |
| ODIs | Pooled | Wickets per ball | 0.78 | \[0.67, 0.90\] | 2000 |
| T20Is | Matched | Participation | 0.93 | \[0.87, 1.02\] | 1914 |
| T20Is | Matched | Balls per bowled match | 0.81 | \[0.67, 0.92\] | 1914 |
| T20Is | Matched | Wickets per ball | 1.10 | \[0.77, 1.33\] | 1914 |
| T20Is | Pooled | Participation | 0.90 | \[0.87, 1.03\] | 1914 |
| T20Is | Pooled | Balls per bowled match | 0.80 | \[0.67, 0.91\] | 1914 |
| T20Is | Pooled | Wickets per ball | 1.02 | \[0.73, 1.22\] | 1914 |
| County first-class | Matched | Participation | 0.89 | \[0.83, 0.93\] | 2000 |
| County first-class | Matched | Balls per bowled match | 0.69 | \[0.55, 0.85\] | 2000 |
| County first-class | Matched | Wickets per ball | 0.92 | \[0.77, 1.03\] | 2000 |
| County first-class | Pooled | Participation | 0.88 | \[0.82, 0.94\] | 2000 |
| County first-class | Pooled | Balls per bowled match | 0.65 | \[0.52, 0.79\] | 2000 |
| County first-class | Pooled | Wickets per ball | 0.88 | \[0.79, 0.93\] | 2000 |
| Sheffield Shield | Matched | Participation | 0.88 | \[0.76, 0.96\] | 2000 |
| Sheffield Shield | Matched | Balls per bowled match | 0.61 | \[0.34, 0.82\] | 2000 |
| Sheffield Shield | Matched | Wickets per ball | 0.98 | \[0.73, 1.11\] | 2000 |
| Sheffield Shield | Pooled | Participation | 0.91 | \[0.79, 0.96\] | 2000 |
| Sheffield Shield | Pooled | Balls per bowled match | 0.62 | \[0.37, 0.76\] | 2000 |
| Sheffield Shield | Pooled | Wickets per ball | 0.94 | \[0.76, 1.01\] | 2000 |

Held-out dual-to-bowling-role ratios

Two thousand entry-team bootstrap resamples with percentile intervals. Ratios compare dual with bowling roles, using matched decade/player weights or pooled appearances as labelled. Players must have subsequent play. Valid counts usable resamples. The held-out T20I dual group has three players.

| Competition | Weighting | Margin | Ratio | 95% CI | Valid |
|:---|:---|:---|---:|---:|---:|
| Tests | Matched | Participation | 0.87 | \[0.83, 0.91\] | 2000 |
| Tests | Matched | Balls per bowled match | 0.68 | \[0.60, 0.74\] | 2000 |
| Tests | Matched | Wickets per ball | 0.85 | \[0.76, 0.98\] | 2000 |
| Tests | Pooled | Participation | 0.86 | \[0.80, 0.91\] | 2000 |
| Tests | Pooled | Balls per bowled match | 0.70 | \[0.63, 0.78\] | 2000 |
| Tests | Pooled | Wickets per ball | 0.85 | \[0.76, 0.94\] | 2000 |
| ODIs | Matched | Participation | 0.92 | \[0.87, 0.96\] | 2000 |
| ODIs | Matched | Balls per bowled match | 0.88 | \[0.86, 0.91\] | 2000 |
| ODIs | Matched | Wickets per ball | 0.90 | \[0.81, 0.98\] | 2000 |
| ODIs | Pooled | Participation | 0.93 | \[0.90, 0.95\] | 2000 |
| ODIs | Pooled | Balls per bowled match | 0.88 | \[0.85, 0.91\] | 2000 |
| ODIs | Pooled | Wickets per ball | 0.88 | \[0.82, 0.94\] | 2000 |
| T20Is | Matched | Participation | 0.94 | \[0.89, 0.99\] | 2000 |
| T20Is | Matched | Balls per bowled match | 0.89 | \[0.78, 0.99\] | 2000 |
| T20Is | Matched | Wickets per ball | 1.12 | \[0.90, 1.41\] | 2000 |
| T20Is | Pooled | Participation | 0.93 | \[0.87, 0.99\] | 2000 |
| T20Is | Pooled | Balls per bowled match | 0.88 | \[0.75, 0.99\] | 2000 |
| T20Is | Pooled | Wickets per ball | 0.95 | \[0.81, 1.13\] | 2000 |
| County first-class | Matched | Participation | 0.89 | \[0.86, 0.91\] | 2000 |
| County first-class | Matched | Balls per bowled match | 0.80 | \[0.76, 0.84\] | 2000 |
| County first-class | Matched | Wickets per ball | 0.96 | \[0.92, 1.00\] | 2000 |
| County first-class | Pooled | Participation | 0.89 | \[0.86, 0.92\] | 2000 |
| County first-class | Pooled | Balls per bowled match | 0.81 | \[0.76, 0.86\] | 2000 |
| County first-class | Pooled | Wickets per ball | 0.94 | \[0.90, 0.97\] | 2000 |
| Sheffield Shield | Matched | Participation | 0.93 | \[0.90, 0.95\] | 2000 |
| Sheffield Shield | Matched | Balls per bowled match | 0.68 | \[0.65, 0.75\] | 2000 |
| Sheffield Shield | Matched | Wickets per ball | 0.88 | \[0.83, 0.94\] | 2000 |
| Sheffield Shield | Pooled | Participation | 0.93 | \[0.90, 0.95\] | 2000 |
| Sheffield Shield | Pooled | Balls per bowled match | 0.73 | \[0.68, 0.79\] | 2000 |
| Sheffield Shield | Pooled | Wickets per ball | 0.85 | \[0.76, 0.92\] | 2000 |

All completed dual-to-bowling-role ratios

Two thousand entry-team bootstrap resamples with percentile intervals. Ratios compare dual with bowling roles, using matched decade/player weights or pooled appearances as labelled. Players must have subsequent play. Valid counts usable resamples. The held-out T20I dual group has three players.

The additive index divides dual-role batting output by batting-role output and dual-role wickets by bowling-role wickets, per appearance, then adds the ratios. Table [41](#tab:index) reports two weightings. The pooled index divides group totals by group appearances, the weighting of Table [38](#tab:r3margins); its batting and wicket components are in the machine-readable results file. The player-weighted index averages each player’s own rates and gives more weight to players with few later appearances. The two differ most in the Shield (1.39 against 1.58) and in ODIs (1.22 against 1.38). The main text reports the pooled index. It uses the held-out cohort and native outputs; it is not the same currency as the retrospective limited-overs containment measure. Delete-one entry-team jackknife intervals indicate sample sensitivity, with the particularly small T20 dual-role group clearly identified. The arithmetic does not price a replacement player or demonstrate that the team’s production function is additive.

The calibration exercise fits training-only Gaussian random-intercept priors to early native runs and wickets and predicts later per-match means, conditional on the observed number of subsequent appearances. Prediction variance combines posterior mean uncertainty with residual variance divided by subsequent appearances. Several nominal 95% intervals undercover those future means, and Gaussian lower bounds can be negative. This is evidence against reading the constant-output model as a complete account of career development. It does not validate the probabilities of an unobserved ability threshold, and the manuscript uses neither such language nor the word “genuine” as a statistical category.

# Transition timing, mortality and interpretation

The exhaustive England/Australia debut-linkage screen distinguishes source-boundary cases from missing people. After the Robinson correction, all England debutants within the county source period have an earlier county link. Four Australians without Shield appearances are explained by competition scope: Charles Eady and Laurie Nash played outside the Shield, while Roger Hartigan and John McLaren’s Queensland careers preceded that state’s admission. Four March 1946 debutants first appear in the covered Shield series later that year, after the competition resumed. These are linked people whose Tests precede observed entry; they are correctly excluded from the entrant model. Institutional histories and the exact exceptions are documented in the reconstruction audit.

The primary cohort begins in 1950 for counties and 1897 for the Shield, after the beginning-of-file boundary periods. A person with a Test appearance on or before domestic entry is excluded. The first observed covered domestic competition determines entry; histories can subsequently use either domestic competition without duplicating person-time. The event is a first Test for any national side, not selection for England or Australia and not promotion conditional on national eligibility. Date matching is exact and match completion controls predictor availability.

A record contributes intervals from entry until the earliest Test event, death, fifth anniversary or data cutoff. With date-only observations, event times are integer days and predictor changes are placed halfway between a match-completion date and the next day. Under the open-left, closed-right survival-interval convention, this excludes same-day match results and includes them in every next-day risk set. During a match, the previous history remains in force. A Test appearance before the player accumulates 20 domestic batting innings is retained in the event count and evaluated under the appropriate then-current category. The primary cohort contains 3,051 county entrants and 2,170 Shield entrants, with 202 and 261 events respectively; 66 and 108 events occur in the first two years. There are seven and twelve reviewed deaths in the respective five-year risk windows.

The mortality review separates primary institutional records, specialist archives and secondary biographies. Some sources may share upstream records, so corroboration is not described as a new vital-register linkage. Tom Allin’s source death date of 6 January 2016 is corrected to 4 January using the report of the coroner’s inquest. Birth dates and ages are not inferred from name strings. Ignoring recorded deaths changes the pooled role hazard ratio from 0.698 to 0.699. This small observed change is a sensitivity to the recorded deaths, not a bound on every potentially unrecorded death.

The diagnostic Cox specifications follow Cox (1972) and are reported solely to document why adjusted transition hazard ratios cannot be interpreted as a role effect. Continuous history controls use natural cubic splines with fixed interior knots at 5 and 30 completed matches on the logarithmic scale, 20 and 50 runs per appearance, and 0.5 and 1.5 wickets per appearance. Boundary knots are 0 and 200 matches, 0 and 150 runs, and 0 and 10 wickets; spline tails are linear. Fixed knots avoid the degeneracy of quantile knots in histories with many zeros. Entry-decade indicators and entry-competition baseline strata absorb broad cohort differences. Unverified age and national eligibility remain omitted and preclude a selector-preference interpretation.

| Scope              | Players | Events |   HR |         95% CI | Holm p |
|:-------------------|--------:|-------:|-----:|---------------:|-------:|
| Pooled             |    5221 |    463 | 0.70 | \[0.42, 1.17\] |  0.488 |
| County first-class |    3051 |    202 | 0.43 | \[0.11, 1.61\] |  0.488 |
| Sheffield Shield   |    2170 |    261 | 0.91 | \[0.59, 1.40\] |  0.604 |

Adjusted transition model: diagnostic only

Time-varying Cox models compare dual with batting roles, adjusting for entry decade, prior appearances and prior output; the pooled model stratifies competition. Intervals use an entry-team jackknife. Poor common support and departures from proportional hazards limit interpretation. Estimates are descriptive, not causal.

| Specification          | Players | Events |   HR |         95% CI |
|:-----------------------|--------:|-------:|-----:|---------------:|
| Role and entry era     |    5221 |    463 | 2.06 | \[1.46, 2.89\] |
| Add prior appearances  |    5221 |    463 | 1.50 | \[1.06, 2.13\] |
| Add prior output rates |    5221 |    463 | 0.70 | \[0.42, 1.17\] |

Adjustment sequence: diagnostic only

Identical histories, current roles, entry-decade effects and competition strata. Successively adds prior appearance and output splines. Intervals use an entry-team jackknife. The sequence measures sensitivity to conditioning and cannot identify a causal role effect.

Tables [45](#tab:r3cox) and [46](#tab:r3adjustment) show how sensitive the adjusted hazard ratio is to conditioning on the history from which the role is built, falling from 2.06 with role and entry era alone to 1.50 with prior appearances and 0.70 when prior batting and wicket rates are added. Tables [47](#tab:r3overlap) and [48](#tab:r3boxlimits) document why this adjusted comparison lacks common support. Dual-role entrants must bowl 2,000 balls and have median wicket rates of 1.39 per match in county cricket and 1.73 in the Shield, whereas the median batting-role interval has 0.00 wickets per match and 95th-percentile upper limits of 0.667 (county) and 0.948 (Shield). Restricting prior matches, runs per match and wickets per match (not cumulative balls) to the 5th–95th percentile batting-role box removes 37 of 38 dual-role Test debuts (leaving 1 event) and 88.4 to 91.0 per cent of dual-role person-time, while also trimming batting-role histories (from 67 to 41 county events and 70 to 35 Shield events). As Table [49](#tab:r3support) shows, refitting on that restricted support yields a hazard ratio of 0.49 with an uninformative model-based interval of 0.07 to 3.67. A parallel overlap box built on bowling-role histories fails on batting rates (upper limits of 28.261 runs per match in county cricket and 34.352 in the Shield, below the dual-role medians of 33.69 and 44.29), retaining only 15.3 and 10.3 per cent of dual-role person-time.

|                    |              |              |     |     |        |        |      |
|:-------------------|:-------------|:-------------|----:|----:|-------:|-------:|-----:|
| Competition        | Box role     | Role         |     |     |        |        |      |
| before             |              |              |     |     |        |        |      |
| inside             |              |              |     |     |        |        |      |
| before             |              |              |     |     |        |        |      |
| inside             |              |              |     |     |        |        |      |
| (%)                |              |              |     |     |        |        |      |
| County first-class | Batting role | Dual role    |  18 |   1 |  447.4 |   40.1 |  9.0 |
| County first-class | Batting role | Batting role |  67 |  41 | 2953.0 | 2301.7 | 77.9 |
| County first-class | Bowling role | Dual role    |  18 |   3 |  447.4 |   68.4 | 15.3 |
| County first-class | Bowling role | Bowling role |  75 |  49 | 2059.7 | 1512.2 | 73.4 |
| Sheffield Shield   | Batting role | Dual role    |  20 |   0 |  154.0 |   17.9 | 11.6 |
| Sheffield Shield   | Batting role | Batting role |  70 |  35 | 1141.4 |  857.2 | 75.1 |
| Sheffield Shield   | Bowling role | Dual role    |  20 |   4 |  154.0 |   15.8 | 10.3 |
| Sheffield Shield   | Bowling role | Bowling role |  81 |  54 |  805.9 |  590.8 | 73.3 |

Overlap of transition histories: diagnostic only

Boxes use marginal fifth and ninety-fifth percentiles over the reference-role intervals separately by competition. Both reference-role and dual-role intervals are restricted. Pooled marginal boxes do not establish joint support within event risk sets. Bowling-role boxes are a descriptive comparison, not a replacement identification strategy.

| Competition        | Box role     | Variable          |  Lower |  Upper |
|:-------------------|:-------------|:------------------|-------:|-------:|
| County first-class | Batting role | Prior appearances | 13.000 | 79.000 |
| County first-class | Batting role | Runs/match        | 22.083 | 63.315 |
| County first-class | Batting role | Wickets/match     |  0.000 |  0.667 |
| County first-class | Bowling role | Prior appearances | 15.000 | 80.000 |
| County first-class | Bowling role | Runs/match        |  2.261 | 28.261 |
| County first-class | Bowling role | Wickets/match     |  1.512 |  3.800 |
| Sheffield Shield   | Batting role | Prior appearances | 12.000 | 43.000 |
| Sheffield Shield   | Batting role | Runs/match        | 35.721 | 76.722 |
| Sheffield Shield   | Batting role | Wickets/match     |  0.000 |  0.948 |
| Sheffield Shield   | Bowling role | Prior appearances | 10.000 | 38.000 |
| Sheffield Shield   | Bowling role | Runs/match        |  2.500 | 34.352 |
| Sheffield Shield   | Bowling role | Wickets/match     |  1.978 |  4.400 |

Overlap box limits

Marginal fifth and ninety-fifth percentiles over reference-role risk-set intervals, separately by competition. Quantiles are unweighted. Prior appearances count matches; runs and wickets are per match. Person-time retention is duration-weighted.

| Sample               | Intervals | Events | Dual events |   HR |         95% CI |
|:---------------------|----------:|-------:|------------:|-----:|---------------:|
| All intervals        |    126368 |    463 |          38 | 0.70 | \[0.44, 1.11\] |
| Batting-role support |    111199 |    365 |           1 | 0.49 | \[0.07, 3.67\] |

Support-restricted adjusted refit: diagnostic only

The batting-role box trims BOTH batting and dual histories; bowling and insufficient-role intervals are retained. Intervals here are model-based, not the entry-team jackknife. One retained dual-role event cannot sustain a useful adjusted role comparison.

For uncertainty in the diagnostic Cox models and in the main unadjusted period ratios, models are refitted after deleting each entry team. The jackknife variance is $(G-1)G^{-1}\sum_g(\widehat\beta_{-g}-\overline\beta_{-})^2$, with a $t_{G-1}$ interval. There are 24 entry teams in the pooled cohort, 18 in counties and six in the Shield. This is not equivalent to having many independent national selection systems, and shared opposition or selection shocks may remain. Table [50](#tab:r3ph) reports rank-transformed Schoenfeld proportional-hazards tests for the adjusted models, with global $p = 0.008$ in the pooled model and $p = 0.003$ in the Shield. An exploratory model stratifying baseline hazards jointly by entry competition and decade gives a pooled role ratio of 0.671. Allowing cohort-specific baseline hazards does not resolve the lack of common support or establish proportionality.

| Scope              | Term                     | Chi-square |  DF |     P |
|:-------------------|:-------------------------|-----------:|----:|------:|
| Pooled             | Current role             |       6.49 |   3 | 0.090 |
| Pooled             | Prior appearances spline |       6.81 |   3 | 0.078 |
| Pooled             | Prior runs spline        |       4.76 |   3 | 0.190 |
| Pooled             | Prior wickets spline     |       1.80 |   3 | 0.616 |
| Pooled             | Entry decade             |      20.12 |  13 | 0.092 |
| Pooled             | Global                   |      45.24 |  25 | 0.008 |
| County first-class | Current role             |       1.24 |   3 | 0.744 |
| County first-class | Prior appearances spline |       6.72 |   3 | 0.081 |
| County first-class | Prior runs spline        |       1.55 |   3 | 0.671 |
| County first-class | Prior wickets spline     |       9.98 |   3 | 0.019 |
| County first-class | Entry decade             |       2.47 |   7 | 0.930 |
| County first-class | Global                   |      19.57 |  19 | 0.421 |
| Sheffield Shield   | Current role             |       5.15 |   3 | 0.161 |
| Sheffield Shield   | Prior appearances spline |       8.79 |   3 | 0.032 |
| Sheffield Shield   | Prior runs spline        |       7.76 |   3 | 0.051 |
| Sheffield Shield   | Prior wickets spline     |       1.58 |   3 | 0.663 |
| Sheffield Shield   | Entry decade             |      19.34 |  13 | 0.113 |
| Sheffield Shield   | Global                   |      49.14 |  25 | 0.003 |

Proportional-hazards diagnostics

Rank-transformed Schoenfeld-residual tests for fully adjusted time-varying Cox models. DF denotes degrees of freedom. Global tests combine all model terms.

The two-year landmark follows entrants alive and without a Test appearance at two years through their fifth entry anniversary. Follow-up is measured in elapsed days, and every record observed to its closing anniversary is assigned the same closing time, so that such entrants remain at risk for a debut that falls on another entrant’s closing anniversary. Person-time uses actual elapsed days. Aalen–Johansen cumulative incidence treats death as competing (Aalen and Johansen 1978) and recent cohorts as administratively censored, which explains why cumulative incidence differs slightly from raw debut-to-player fractions (for example, 11 of 70 county dual-role entrants is 15.7 per cent against 15.9 per cent because administrative censoring removes recent entrants from later risk sets before year five). Both group risks and dual-minus-batting differences use identical entry-team resampling: 1,000,000 county entry-team resamples (seed 2412) and all 462 distinct six-team Shield allocations weighted by their multinomial probabilities. Shield endpoints are inverse-distribution percentiles at 0.025 and 0.975: an exact bootstrap distribution, not exact interval coverage. Output files record the valid probability mass after excluding resamples missing either role. The county lower bound is essentially zero (0.04 percentage points). With only six Shield teams and twenty dual-role players, these intervals are descriptive precision checks, not proof of equivalence within a five-percentage-point yardstick. Two additional transition sensitivities accompany the descriptive landmark tables. First, the unadjusted period-specific landmark ratios in the main text extend follow-up to seven years after entry; auditing source death dates over years five to seven identifies one additional Shield batting-role death and leaves every reported period hazard ratio unchanged to two decimal places. Second, restricting Test debuts to England for county entrants and Australia for Shield entrants (treating debuts for other countries as competing) yields county cumulative risks of 13.0 per cent for dual-role players and 5.6 per cent for batters (difference 7.4 percentage points, 95 per cent interval \[$-1.7$, 17.4\], 20,000 entry-team resamples), while leaving the Shield risks unchanged at 35.0 and 19.8 per cent (difference 15.2 percentage points, \[$-2.8$, 29.8\]).

Tables [51](#tab:r3btransitioncounty) and [52](#tab:r3btransitionsheffield) and Figure [3](#fig:transition_differences) compare dual-role entrants with both batters and bowlers across five landmark specifications: unadjusted, standardised by early appearances, standardised by early appearances and primary-task output, an intensity-based landmark role and complete five-year potential follow-up. All four early-appearance-standardised intervals and all four complete-follow-up intervals include zero, whereas adding primary output gives intervals excluding zero against bowlers (8.6 points, \[0.1, 18.3\] in county cricket; 18.1 points, \[1.3, 34.7\] in the Shield) and the intensity-based rule excludes zero in both Shield contrasts and against county bowlers while changing the groups compared by admitting many short-history entrants into the bowling comparator. Table [53](#tab:r3btransitionperiod) tests the late-to-early change in the pooled dual-versus-batting hazard ratio (0.57, 95 per cent paired delete-one-entry-team jackknife interval \[0.21, 1.51\], $p = 0.243$, unchanged under the source-date mortality extension), so the late-to-early ratio is not statistically distinguishable from one.

|  |  |  |  |  |  |  |
|:---|:---|---:|---:|---:|---:|---:|
| Comparator | Specification |  |  |  |  |  |
| N/E |  |  |  |  |  |  |
| N/E | Dual risk | Comp. risk | Gap \[95% CI\] |  |  |  |
| Batting | Unadjusted | 70/11 | 636/44 | 15.9 | 7.0 | 8.9 \[0.0, 18.5\] |
| Bowling | Unadjusted | 70/11 | 388/39 | 15.9 | 10.2 | 5.7 \[-2.9, 15.9\] |
| Batting | Same appearances | 70/11 | 636/44 | 15.9 | 10.4 | 5.5 \[-2.8, 14.9\] |
| Bowling | Same appearances | 70/11 | 388/39 | 15.9 | 11.2 | 4.7 \[-3.5, 14.8\] |
| Batting | Appearances and output | 70/11 | 636/44 | 15.9 | 8.0 | 7.9 \[-0.3, 17.8\] |
| Bowling | Appearances and output | 70/11 | 388/39 | 15.9 | 7.3 | 8.6 \[0.1, 18.3\] |
| Batting | Intensity-based role | 90/11 | 616/44 | 12.4 | 7.2 | 5.2 \[-1.9, 12.8\] |
| Bowling | Intensity-based role | 90/11 | 1292/67 | 12.4 | 5.3 | 7.1 \[0.5, 15.0\] |
| Batting | Complete follow-up | 69/11 | 618/44 | 15.9 | 7.1 | 8.8 \[-0.1, 18.5\] |
| Bowling | Complete follow-up | 69/11 | 377/39 | 15.9 | 10.3 | 5.6 \[-3.0, 15.9\] |

Landmark Test-debut comparisons: County first-class

N/E denotes players/debuts; risks are percentages and gaps percentage points. Dual role minus the stated comparator. Three-year Aalen–Johansen risks after the two-year landmark, with death competing. Same appearances uses appearance bands below 20, 20–29, 30–39 and 40 or more; Appearances and output adds the comparator median of runs per match against batters or wickets per match against bowlers. Comparator cell risks are weighted to the dual-role distribution; the dual risk is pooled. Missing comparator support gives no estimate. Intensity-based role retains batting qualification and requires bowling in at least half of appearances and at least 2,000/30 balls per appearance. Complete follow-up restricts the fifth entry anniversary to the cutoff or earlier. Paired entry-team percentile intervals use one million county draws or the exact six-team Shield distribution; cell boundaries are fixed and target weights re-estimated in resamples. Appearances and output intervals condition on retained support (99.9999 and 100.0000 per cent probability for batting and bowling, respectively). These are descriptive comparisons.

|  |  |  |  |  |  |  |
|:---|:---|---:|---:|---:|---:|---:|
| Comparator | Specification |  |  |  |  |  |
| N/E |  |  |  |  |  |  |
| N/E | Dual risk | Comp. risk | Gap \[95% CI\] |  |  |  |
| Batting | Unadjusted | 20/7 | 227/44 | 35.0 | 19.8 | 15.2 \[-2.8, 29.8\] |
| Bowling | Unadjusted | 20/7 | 164/35 | 35.0 | 21.6 | 13.4 \[-4.6, 30.4\] |
| Batting | Same appearances | 20/7 | 227/44 | 35.0 | 20.3 | 14.7 \[-7.0, 30.6\] |
| Bowling | Same appearances | 20/7 | 164/35 | 35.0 | 20.4 | 14.6 \[-4.9, 30.8\] |
| Batting | Appearances and output | 20/7 | 227/44 | 35.0 | 15.4 | 19.6 \[-4.8, 36.0\] |
| Bowling | Appearances and output | 20/7 | 164/35 | 35.0 | 16.9 | 18.1 \[1.3, 34.7\] |
| Batting | Intensity-based role | 41/15 | 206/36 | 36.6 | 17.9 | 18.7 \[8.9, 25.3\] |
| Bowling | Intensity-based role | 41/15 | 927/71 | 36.6 | 7.8 | 28.8 \[15.4, 40.4\] |
| Batting | Complete follow-up | 20/7 | 218/44 | 35.0 | 20.2 | 14.8 \[-3.0, 28.8\] |
| Bowling | Complete follow-up | 20/7 | 159/35 | 35.0 | 22.0 | 13.0 \[-4.9, 29.8\] |

Landmark Test-debut comparisons: Sheffield Shield

N/E denotes players/debuts; risks are percentages and gaps percentage points. Dual role minus the stated comparator. Three-year Aalen–Johansen risks after the two-year landmark, with death competing. Same appearances uses appearance bands below 20, 20–29, 30–39 and 40 or more; Appearances and output adds the comparator median of runs per match against batters or wickets per match against bowlers. Comparator cell risks are weighted to the dual-role distribution; the dual risk is pooled. Missing comparator support gives no estimate. Intensity-based role retains batting qualification and requires bowling in at least half of appearances and at least 2,000/30 balls per appearance. Complete follow-up restricts the fifth entry anniversary to the cutoff or earlier. Paired entry-team percentile intervals use one million county draws or the exact six-team Shield distribution; cell boundaries are fixed and target weights re-estimated in resamples. Appearances and output intervals condition on retained support (91.3580 and 98.5747 per cent probability for batting and bowling, respectively). These are descriptive comparisons.

| Mortality             | Early HR | Late HR | Late/early |         95% CI |
|:----------------------|---------:|--------:|-----------:|---------------:|
| Reviewed dates        |     2.58 |    1.46 |       0.57 | \[0.21, 1.51\] |
| Source-date extension |     2.58 |    1.46 |       0.57 | \[0.21, 1.51\] |

Change in the pooled dual-role versus batting-role hazard ratio

Early is years 0–2 and late years 2–5 after landmark, extending follow-up to seven years after entry. The pooled Cox models stratify competition. The interval uses paired delete-one-entry-team log-hazard differences, including covariance, and a t reference with 23 degrees of freedom. External mortality review covers five years after entry; the source-date extension is a separate sensitivity.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_sup_v1.pdf]*
Differences in three-year Test-debut risk from the two-year landmark, dual role minus comparator, in percentage points; Aalen–Johansen risks; 95 per cent entry-team bootstrap intervals (exact enumeration of six-team resamples in the Shield); Shield intervals for “Appearances and output” condition on resamples with support (91.4 per cent against batters, 98.6 per cent against bowlers); the intensity-based role changes the groups compared.

| Competition        |    Entry era |    Role | Players | Events | Risk (%) |
|:-------------------|-------------:|--------:|--------:|-------:|---------:|
| County first-class | 2000 onwards | Batting |     202 |     14 |      6.9 |
| County first-class | 2000 onwards | Bowling |      94 |     11 |     11.7 |
| County first-class | 2000 onwards |    Dual |      13 |      2 |     15.4 |
| County first-class | 2000 onwards |   Other |     554 |     12 |      2.2 |
| County first-class |  Before 2000 | Batting |     416 |     30 |      7.2 |
| County first-class |  Before 2000 | Bowling |     283 |     28 |      9.9 |
| County first-class |  Before 2000 |    Dual |      56 |      9 |     16.1 |
| County first-class |  Before 2000 |   Other |    1171 |     27 |      2.3 |
| Sheffield Shield   | 2000 onwards | Batting |      73 |      9 |     12.3 |
| Sheffield Shield   | 2000 onwards | Bowling |      41 |      4 |      9.8 |
| Sheffield Shield   | 2000 onwards |    Dual |       3 |      0 |      0.0 |
| Sheffield Shield   | 2000 onwards |   Other |     259 |     13 |      5.0 |
| Sheffield Shield   |  Before 2000 | Batting |     145 |     35 |     24.1 |
| Sheffield Shield   |  Before 2000 | Bowling |     118 |     31 |     26.3 |
| Sheffield Shield   |  Before 2000 |    Dual |      17 |      7 |     41.2 |
| Sheffield Shield   |  Before 2000 |   Other |    1326 |     54 |      4.1 |

Landmark transitions by entry era and role

Exploratory complete-horizon subset of the two-year landmark population. Risk is the observed fraction making a first Test appearance between years two and five, with death preventing subsequent transition. Recent entrants without a complete administrative five-year horizon are excluded from this display only. The Cox diagnostics and the Aalen–Johansen analyses retain them with censoring. Small cells, especially three recent Shield dual-role players, cannot support stable subgroup conclusions.

# Reconstruction and the analysis registry

| Status | Analyses and interpretation |
|:---|:---|
| Primary | Ten prospective output contrasts (eight estimable in held-out cohorts; ten across all completed landmarks), Holm family size ten within each cohort. |
| Descriptive | Roles, shares, raw and model-based benchmark counts, re-pairing references, dependence bounds, forecast losses and paired intervals, output margins, matched-weight decompositions, landmark incidence and unadjusted period-specific ratios. No additional null-hypothesis family. |
| Sensitivity | Threshold/activity grid, currencies, reference countries, marginal models, split-career calibration, known-truth simulations, copulas, priors, joint resampling, mortality, national destination and excluded-match participants. |
| Diagnostic and exploratory | Entry-era risk panels, adjusted transition Cox models, history-adjustment sequence, overlap-box refits, proportional-hazards tests and a Cox model with baseline hazards stratified by entry competition and decade. |

Evidential status of the analyses

The code uses R, explicit fixed random seeds (2412 by default) and explicit project paths. The licensed original inputs remain read-only. Source-stage scripts preserve provenance, apply supported corrections and enforce the accepted-population inclusion rule before estimation. The result store contains the exact counts, coefficient estimates, intervals and diagnostics used in the generated tables and figures. Reported aggregate values in the manuscript and appendix are drawn from shared macro files to prevent discrepancies between prose and tables.

The primary contrasts are the ten planned format-by-discipline prospective output comparisons within each cohort, with Holm adjustment applied within each family. Classifications, re-pairing references, probability bounds, forecast losses and landmark transition risks are descriptive objects rather than additional null-hypothesis tests. Threshold, currency, reference-pool, marginal-model, calibration, prior, mortality, destination and activity variants are sensitivity analyses. Entry-era panels and adjusted transition Cox models are exploratory or diagnostic. The study is observational and not preregistered, and the registry makes no such claim.

The replication package contains scripts, configuration files, aggregate outputs and synthetic examples. An exhibit map links each table and figure in the manuscript and this appendix to the script that produces it and the result files behind it. Licensed source and derived player-match files are excluded. Authorised users must supply the documented DAFT inputs and the free Cricsheet archive for the source audit. Source exceptions are retained visibly, and unsupported cases remain outside the accepted population. Mechanical checks cover preservation hashes, source-to-output conservation on the accepted sample, scorecard-ball conventions, composition identities, matched share/RCA forecasts, probability calculations, optimisation convergence and the time ordering of prospective and transition records.

# References

Aalen, Odd O., and Søren Johansen. 1978. “An Empirical Transition Matrix for Non-Homogeneous Markov Chains Based on Censored Observations.” *Scandinavian Journal of Statistics* 5 (3): 141–50.

Boole, George. 1854. *An Investigation of the Laws of Thought*. Walton; Maberly.

Cox, David R. 1972. “Regression Models and Life-Tables.” *Journal of the Royal Statistical Society: Series B* 34 (2): 187–220. <https://doi.org/10.1111/j.2517-6161.1972.tb00899.x>.

Holm, Sture. 1979. “A Simple Sequentially Rejective Multiple Test Procedure.” *Scandinavian Journal of Statistics* 6 (2): 65–70.

Pustejovsky, James E., and Elizabeth Tipton. 2018. “Small-Sample Methods for Cluster-Robust Variance Estimation and Hypothesis Testing in Fixed Effects Models.” *Journal of Business & Economic Statistics* 36 (4): 672–83. <https://doi.org/10.1080/07350015.2016.1247004>.

Sadekar, Onkar, Sandeep Chowdhary, M. S. Santhanam, and Federico Battiston. 2024. “Individual and Team Performance in Cricket.” *Royal Society Open Science* 11: 240809.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This is the supplementary material for Fourie, Johan. 2026. “Identifying all-rounders in cricket.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of Anthropic’s Claude Code, OpenAI’s Codex and Google’s Gemini, which were used to write and check the R code and to draft and edit the text; I reviewed all output and take full responsibility for the content. Cite the paper, not this supplement.
