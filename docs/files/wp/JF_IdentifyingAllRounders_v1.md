---
abstract: |
  An all-rounder can mean a cricketer with a dual workload, balanced output, or median specialist output per match in both disciplines. I compare these definitions across 17,507 men’s records in Tests (from 1877), ODIs (1971), T20Is (2005), English county first-class cricket (1946) and the Sheffield Shield (1892), all to 2025. In Tests, 154 players hold a dual workload, yet only 1 of 677 evaluable players exceeds both median specialist floors in raw career means (against 45.6 under stratified re-pairing); seven model specifications classify 0 to 3. Under the baseline model, 10 ODI and 22 T20I players qualify on run containment, against 3 and 4 on wickets. Later, early dual-role players take fewer wickets per match than bowling specialists, mainly because they bowl less in first-class cricket, and score fewer runs than batters in ODIs, county cricket and the Shield. Role labels and output shares improve annual forecasts by less than 2.5 per cent, and not robustly. Among domestic entrants uncapped at two years, three-year Test-debut risks are 15.9 (county) and 35.0 per cent (Shield) for dual-role players, against 7.0 and 19.8 per cent for batters; the differences are imprecisely estimated and inseparable from bowling history.
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: Identifying all-rounders in cricket[^2]
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_IdentifyingAllRounders_v1.pdf.


**Keywords:** cricket; all-rounders; player classification; output composition

# Introduction

Cricket’s all-rounders are among its most celebrated players. Garfield Sobers and Imran Khan won Test matches with both bat and ball. The ability to do both well is widely regarded as one of the scarcest skills in the game. Yet the term is used loosely. A captain who calls a player an all-rounder usually means that he can be asked to do two jobs: bat in the order and bowl a useful spell. An analyst may instead mean that his output is balanced between batting and bowling, or that he produces as much per match as the median specialist in both disciplines. These are different claims.

This paper is an empirical comparison of the definitions of an all-rounder in current use. Using men’s scorecards for Tests (1877–2025), one-day internationals (ODIs, 1971–2025), Twenty20 internationals (T20Is, 2005–2025), English county first-class cricket (1946–2025) and the Sheffield Shield (1892–2025), I apply a workload rule, a continuous measure of output composition and a two-sided specialist benchmark to the same players. I also test how early roles relate to later output, annual output forecasts and domestic-to-Test transitions. The paper proposes no new statistical method; its contribution is to place existing definitions on a common scorecard footing and show how far their answers diverge.

The three definitions select very different groups. In Tests, 154 players hold a cumulative dual workload, yet only 1 of 677 evaluable players exceeds both median specialist floors in raw career means per match, against 45.6 expected under stratified re-pairing (42.6 under simple independence). Large shortfalls also appear in county cricket (14 against 123.0), the Sheffield Shield (4 against 32.3) and ODIs under both run containment (13 against 33.3) and wickets (3 against 23.6). In T20Is, the comparison depends on the bowling measure and eligibility rule: 28 players clear both floors under containment, close to the 29.9 expected, but 9 do so on wickets, against 16.2, and 35 under a 125-ball eligibility rule, against 44.6. With era normalisation fixed, switching to per-innings batting and per-ball bowling floors raises the Test count to 17 (against 53.3 under re-pairing), with the bowling denominator accounting for most of the rise, though a large shortfall remains. Across four probabilistic models and three paired-block resampling schemes, 0 to 3 Test players exceed cutoff 0.5 (probabilistic expected counts 2.37 to 4.83), with Shakib Al Hasan, Ian Botham, Chris Cairns and Vinoo Mankad near the boundary. Bowling predictions are too extreme in split-career checks, and expected counts are too high in simulations, so no classification rests on a single model or cutoff. Under the baseline all-country model, 10 ODI and 22 T20I players qualify on containment, against 3 and 4 on wickets. In county cricket, Mike Procter, Trevor Bailey and Imran Khan qualify with near certainty, yet clearing both floors does not imply equal batting and bowling output: first-class qualifiers hold batting shares of 0.26 to 0.43 at the era conversion rate.

The paper also clarifies what revealed comparative advantage (RCA) contributes. With two outputs and a fixed reference pool, the Balassa index (Balassa 1965) divides a player’s batting share by a constant pool share, so a spline with knots rescaled by that constant gives identical forecasts; the symmetric form (Dalum et al. 1998) preserves rankings and threshold rules. Analysts can work directly with the batting share as long as they state the reference pool. Under the baseline limited-overs currency, which sets gross batting runs against net containment, a band of $\pm0.25$ around zero on the symmetric index includes players whose recorded output is entirely batting.

Early roles predict later output in a way that is easy to interpret. Among players who play again, those with a dual role after their first 30 appearances take fewer wickets per match over the next five years than bowling specialists: 1.87 fewer in held-out Tests (1.66 across all completed landmarks) and 1.30 fewer in held-out county cricket (0.88 across all completed landmarks). Across all completed landmarks, returning dual-role players also score fewer runs per match than batters in ODIs (8.44 fewer), county cricket (6.61) and the Shield (12.48). An accounting decomposition attributes 76.0 to 97.4 per cent of the first-class wicket gap to bowling workload, whereas ODIs split the gap more evenly. For forecasting annual output, role labels and shares add little once early playing frequency and output are in the model (at most about 2.5 per cent, and not robustly).

The transition analysis follows 5,221 domestic entrants from their first county or Shield match; the 174 debuts within two years enter those totals but fall outside the two-year landmark comparison. Among players uncapped at two years, dual-role entrants have higher estimated three-year Test-debut risks than batters (15.9 against 7.0 per cent in county cricket; 35.0 against 19.8 per cent in the Shield) and bowlers (10.2 and 21.6 per cent), though the differences are imprecise and vary by specification. Unadjusted hazard ratios are lower in years two to five than in years zero to two, but the change is not statistically distinguishable from zero. Adjusted models cannot separate the role from its bowling record: restricting prior matches, runs and wickets per match to the 5th–95th percentile range of batting-role entrants removes 37 of 38 dual-role debuts and 88.4 to 91.0 per cent of dual-role person-time.

The paper contributes to three literatures. The first classifies cricketers by role. Saikia and Bhattacharjee (2011) classify all-rounders in the Indian Premier League. Research on team selection shows how the value of a player depends on the rest of the line-up (Perera et al. 2016). Sadekar et al. (2024) define ODI all-rounders by participation: at least 25 appearances, batting in the top seven in at least half their matches and bowling in at least half. In injury surveillance, Orchard et al. (2016) do not generally recommend an all-rounder category, though where it is used they favour a regular bowler (at least 10 per cent of the team’s overs) who bats in the top seven in most innings. Like the workload rule used here, those rules identify players used in two roles. The specialist benchmark asks about the level of output, and the traditional comparison of batting and bowling averages asks another question. Applying all of these definitions to the same players shows how far they diverge.

The second applies revealed comparative advantage to sport (Tcha and Pershin 2003; Du Bois and Heyndels 2012; Georgievski and Labadze 2020). For an individual athlete with two outputs, the Balassa index carries no information beyond the batting share and the share of the reference pool, so the choice of pool determines who appears specialised.

The third uses sport as a laboratory for labour economics (Kahn 2000). Palacios-Huerta (2025) argues that sports settings offer clean measurement of individual output, large samples and experienced participants, and that they are well suited to studying how third parties evaluate performance. Cricket has these features to an unusual degree. It is one of the most popular spectator sports in the world (Palacios-Huerta 2025). Its scorecards record the batting and bowling output of every player in every match for almost 150 years. Yet economists have studied it far less than football, basketball or baseball (Gregory-Smith et al. 2019), with only a small body of work (e.g. Bhaskar 2009; Fourie and Siebrits forthcoming). Palacios-Huerta’s survey mentions it only twice, in passing. Cricket also measures a worker’s output in two tasks separately. Labour economists study workers with several skills (Lazear 2004; Lise and Postel-Vinay 2020), but usually observe their output only as a bundle. I use this feature to show how the definition of a multi-skilled worker determines who is counted as one, and how early output in two tasks relates to later output and to promotion.

The rest of the paper is structured as follows. Section [2](#sec:data) describes the data. Section [3](#sec:measurement) defines the three measures. Section [4](#sec:classification) reports the classifications, re-pairing references, marginal-model checks and threshold sensitivity. Section [5](#sec:prospective) compares later output and forecasts, and Section [6](#sec:transition) studies first Test appearances. Section [7](#sec:conclusion) summarises the framework and its uses for player evaluation. A separate appendix gives detailed construction rules, diagnostics and additional results.

# Data

The data I use are the scorecards of all men’s Test matches, one-day and Twenty20 internationals, English county first-class matches and Sheffield Shield matches in Australia over the periods shown in Table [1](#tab:sample).[^3] Each scorecard records the team innings, the playing line-ups, the batting innings, the bowling spells and the players who did not bat. The analysis uses 27,952 matches and 613,532 player appearances. A player who appears in more than one competition has a separate record in each. The English series covers Championship fixtures from 1946 and the Bob Willis Trophy in 2020 and 2021, and excludes matches against touring and university teams. The Shield series starts in 1892. Careers are observed to 31 December 2025, and players who are still active remain in the sample. A sensitivity analysis excludes players who appeared in 2025, to set aside careers still in progress.

| Competition        |    Period | Matches | Players | Dual role | Evaluable |
|:-------------------|----------:|--------:|--------:|----------:|----------:|
| Tests              | 1877–2025 |   2,615 |   3,254 |       154 |       677 |
| ODIs               | 1971–2025 |   4,936 |   3,080 |       195 |       585 |
| T20Is              | 2005–2025 |   3,659 |   4,679 |       176 |       354 |
| County first-class | 1946–2025 |  14,377 |   4,179 |       518 |     1,734 |
| Sheffield Shield   | 1892–2025 |   2,365 |   2,315 |       174 |       639 |

Accepted observations and workload roles

Men’s records through 31 December 2025. Players are distinct within competitions and may appear in more than one row. County first-class includes the Championship and the 2020–21 Bob Willis Trophy. Dual role requires 20 actual batting innings, modal position at most seven, and 2,000/1,000/500 scorecard balls in long-format/ODI/T20I cricket. Evaluable requires 20 batting innings and either 20 wickets or 500 balls. Active careers remain in the sample.

In recent seasons, scorecards agree closely with independent records. Across 63 stratified matches (190 innings), all team totals match Cricsheet’s ball-by-ball records and player differences are resolved against published scorecards. Cricsheet covers Tests and ODIs from 2003, T20Is from 2013, county cricket from 2014 and the Shield from 2018, so it cannot verify earlier scorecards. Identities are checked against the Cricsheet registry; unresolved identities remove 6 Test, 432 ODI and 1,364 T20I appearances (all after 2000), and one county match with a scoring discrepancy is excluded (Appendix A1).

Three measurement conventions matter for what follows. Batting position is the player’s actual position in the innings, not his place in the listed XI. A player who appeared in a match but did not bat or bowl receives an assigned zero; a duck or a wicketless spell is a recorded zero and still counts towards workload. Balls bowled are the scorecard’s completed overs multiplied by the recorded balls per over, plus any additional balls, so that the four-, six- and eight-ball overs of different eras are counted consistently. Age, batting hand and bowling style are not used. Until the late 1980s, ODI scorecards did not always charge wides and no-balls to the bowler. Reallocating them to bowlers in proportion to balls bowled leaves the ODI classification counts unchanged (Appendix A1).

# Three definitions of an all-rounder

## Workload roles

The workload rule asks whether a player has batted in the order and bowled a substantial number of balls over his career. A player qualifies as a batter with at least 20 actual innings and a modal batting position in positions one to seven. Ties in the mode go to the position closest to his median actual position, and then to the higher place in the order. A player qualifies as a bowler with at least 2,000 scorecard balls in the long formats, 1,000 in ODIs and 500 in T20Is. A player who qualifies on both counts has a dual role. Players who qualify only as batters or only as bowlers form the specialist reference groups. The remaining players are unclassified.

The rule therefore measures cumulative dual exposure. A player who bowls a little in each of many matches can reach the bowling minimum, so the role does not show that he performed both tasks regularly at the same stage of his career. Section [5](#sec:prospective) classifies players on a fixed window of 30 appearances, which removes the dependence on career length. Longer matches require a larger cumulative bowling threshold. Because any such threshold is a convention, the sensitivity analysis varies the exposure minimums, uses both actual and nominal batting positions and adds two intensity rules. The first requires a player to bowl in at least half of his appearances; the second requires him to reach the bowling minimum at the average rate implied by 30 appearances.

The specialist-benchmark exercise evaluates players with 20 batting innings and either 20 wickets or 500 balls, without requiring a workload label. A lower-order player can therefore clear the batting floor, and a top-order batter can fall short. Because 500 balls equals the T20I minimum but a quarter of the long-format minimum, Appendix A4 also tests format-scaled ball gates.

## Output currencies and shares

Let $R_{pm}$ denote player $p$’s batting runs in match $m$, $W_{pm}$ his credited wickets, $L_{pm}$ his scorecard balls and $C_{pm}$ the runs he concedes. In the long formats, bowling output converts wickets into runs:
$$
\begin{equation}
 V_{pm}=\pi_{ce(m)}W_{pm},\qquad
 \pi_{ce}=\frac{\sum_{(p,m)\in\mathcal R_{ce}} C_{pm}}
 {\sum_{(p,m)\in\mathcal R_{ce}} W_{pm}},
 \label{eq:price}
\end{equation}
$$
where $c$ denotes competition and $e$ calendar decade. The conversion rate is the number of runs conceded by bowlers per credited wicket in a reference window. It is an accounting rate that puts wickets on the same scale as runs. A player whose career spans several decades accumulates wickets at the rate that applies to each match.

The reference window starts with the decade of the match. If that decade has fewer than 100 matches, earlier adjacent decades are added; the earliest sparse decades are pooled with later ones. Figure [1](#fig:prices) shows that the rate varies too much across competitions and decades for a single value of 30 runs per wicket to describe the historical record. The rate determines the composition of a player’s output, but not whether he exceeds a bowling benchmark. In the long-format benchmark exercise, bowling output is divided by its mean per appearance in the same reference window, which equals the window’s rate multiplied by its mean wickets per appearance. The rate cancels exactly, so those comparisons use wickets relative to the era mean. The appendix reports results with a constant rate of 30 runs and with rates perturbed by 20 per cent. The comparisons of later output in Section [5](#sec:prospective) use runs and wickets in their native units.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Runs per wicket by competition and decade. Each point is the runs conceded by bowlers divided by credited wickets in the accepted reference records. Sparse early decades pool adjacent periods under the rule given in the text, so repeated values in those decades are not separate estimates.

In limited-overs cricket, the baseline bowling measure is run containment:
$$
\begin{equation}
 V_{pm}=e^{\mathrm{ref}}_{ce(m)}\frac{L_{pm}}{6}-C_{pm}.
 \label{eq:containment}
\end{equation}
$$
The reference economy rate is the 75th percentile of economy rates among bowlers who meet the format’s ball minimum in the reference window. The window expands until it contains 100 matches and 30 qualifying bowlers. A bowler who concedes runs more slowly than this fairly expensive reference earns positive containment. The 65th and 85th percentiles serve as alternative references.

Containment can be negative. An expensive spell contributes a negative value. Match values are summed before any total is set to zero. For a career or observation window $\mathcal M_p$, define
$$
\begin{equation}
 A_p=\sum_{m\in\mathcal M_p}R_{pm},\quad
 B_p=\max\left\{0,\sum_{m\in\mathcal M_p}V_{pm}\right\},\quad
 s_{p,\mathrm{bat}}=\frac{A_p}{A_p+B_p}.
 \label{eq:share}
\end{equation}
$$
The share is undefined when both components are zero. The maximum in equation [\[eq:share\]](#eq:share) applies only to composition; output models use signed values. A share of one thus includes bowlers with nonpositive net containment: 60 of 195 dual-role ODI players and 39 of 176 dual-role T20I players (Appendix A3).

Containment measures economy, whereas wickets measure strike-bowling output. The limited-overs overs cap restricts bowling volume without equalising it, so both measures still depend on balls bowled; scorecards also omit innings phase. Replacing containment with era-normalised wickets lowers baseline counts from 10 to 3 in ODIs and from 22 to 4 in T20Is. For containment, a lower share of match-level variance lies between players (intraclass correlations 0.102 in ODIs and 0.099 in T20Is, against 0.315 and 0.273 for wickets). Section [4](#sec:classification) therefore reports both currencies.

Recorded output in all formats reflects the opportunities that captains give players as well as their performance. The measures in this paper describe what players produced with those opportunities, which is the information that scorecards provide.

## Output shares and the Balassa index

The reference pool consists of all accepted player records in the competition, weighting each player by the total size of his output:
$$
\begin{equation}
 S_{\mathrm{bat}}=\frac{\sum_p A_p}{\sum_p(A_p+B_p)}.
\end{equation}
$$
The Balassa indices for batting and bowling (Balassa 1965), and the symmetric transformation of the batting index (Dalum et al. 1998), are
$$
\begin{equation}
 \mathit{RCA}_{p,\mathrm{bat}}=\frac{s_{p,\mathrm{bat}}}{S_{\mathrm{bat}}},\quad
 \mathit{RCA}_{p,\mathrm{bowl}}=\frac{1-s_{p,\mathrm{bat}}}{1-S_{\mathrm{bat}}},\quad
 r_{p,\mathrm{bat}}=\frac{s_{p,\mathrm{bat}}-S_{\mathrm{bat}}}{s_{p,\mathrm{bat}}+S_{\mathrm{bat}}}.
 \label{eq:rca}
\end{equation}
$$
For a fixed pool, $\mathit{RCA}_{p,\mathrm{bat}}$ equals the player’s batting share divided by the pool’s share (a rescaling), and the symmetric index $r_{p,\mathrm{bat}}$ is a monotone transformation of that share, equalling zero when the player’s share matches the pool’s rather than at equal batting and bowling output. Any rule on the index therefore translates directly into a rule on the batting share. In particular, a symmetric band $|r_{p,\mathrm{bat}}|\leq a$ is equivalent to
$$
\begin{equation}
 S_{\mathrm{bat}}\frac{1-a}{1+a}\leq s_{p,\mathrm{bat}}
 \leq\min\left\{1,S_{\mathrm{bat}}\frac{1+a}{1-a}\right\}.
 \label{eq:band}
\end{equation}
$$
At $a=0.25$, the upper limit reaches one whenever $S_{\mathrm{bat}}\geq 0.6$. Comparing gross runs with net containment yields ODI and T20I pool shares of 0.915 and 0.898, so bands run from 0.549 and 0.539 to one and include purely batting records. Under era-priced wickets, pool shares are 0.490 and 0.488 and upper limits stay below one (0.816 and 0.814; Appendix A3). The continuous batting share is the primary composition measure here.

## Joint specialist benchmarks

The third definition asks whether a player exceeds a specialist benchmark in both disciplines. Throughout, a player exceeds or clears a floor when his career mean is at least equal to it, and a model classifies him when his probability is at least 0.5. I divide each match’s output by its competition-era mean per appearance, giving $z^{\mathrm{bat}}_{pm}$ and $z^{\mathrm{bowl}}_{pm}$; containment divisors are positive in every reference window (minimum 0.190 runs per appearance across the baseline and sensitivity windows). Each floor is the median observed career mean of players in that specialist role, compared against each candidate’s shrunken mean. The 75th percentile and floors built from shrunken means serve as checks.

Career means are noisy for players with short records, so I estimate them with a Gaussian random-intercept model:
$$
\begin{equation}
 \begin{aligned}
 z^d_{pm}&=\mu_d+u^d_p+\varepsilon^d_{pm},\qquad d\in\{\mathrm{bat},\mathrm{bowl}\},\\
 u^d_p&\sim N(0,\tau_d^2),\qquad \varepsilon^d_{pm}\sim N(0,\sigma_d^2).
 \end{aligned}
 \label{eq:eb}
\end{equation}
$$
Variance components are estimated by restricted maximum likelihood per competition and discipline. The prior pool includes all players meeting the batting or bowling minimum, across all appearances including zeros. Short records shrink further towards the pool mean. Because specialist batters rarely bowl, the bowling means in the Test prior pool are far from normally distributed, and the fitted Gaussian prior has mean 1.12 against a 2.40 floor (2.12 when the bowling prior is fitted only to players with at least 2,000 balls), and its pooled residual variance (1.390) is about half that of regular bowlers (2.737), understating uncertainty for them (Appendix A3). In long careers, shrinkage weights on the observed mean are close to one (0.86 to 0.96 for batting and 0.96 to 0.99 for bowling among the eight leading Test candidates), moving means little yet still deciding classification near a floor. Normal errors and constant means remain approximations, so Section [4](#sec:classification) and Appendix A3 compare four probabilistic models and three paired-block resampling schemes alongside split-career checks and simulations.

Let $q_{p,\mathrm{bat}}$ and $q_{p,\mathrm{bowl}}$ be the posterior probabilities that a player exceeds the batting and bowling floors under a given marginal model. The baseline classification uses their product $q_{p,\mathrm{bat}}q_{p,\mathrm{bowl}}$ (posterior independence). To show what other dependence allows conditional on the fitted marginal models, I report the Boole–Fréchet bounds (Boole 1854):
$$
\begin{equation}
 \max\{0,q_{p,\mathrm{bat}}+q_{p,\mathrm{bowl}}-1\}
 \leq q_{p,\mathrm{both}}\leq
 \min\{q_{p,\mathrm{bat}},q_{p,\mathrm{bowl}}\}.
 \label{eq:bounds}
\end{equation}
$$
These bounds address dependence between the two marginal exceedance events; they do not correct misspecification of the marginal models themselves. I therefore report counts and bounds across four probabilistic models, alongside direct joint frequencies from three paired moving-block resampling schemes that require neither parametric marginals nor bounds. A Gaussian-copula grid with correlations from $-0.75$ to $0.75$ covers intermediate dependence, and resampling players jointly carries the uncertainty in the specialist floors and the prior parameters into the counts.

# Classifications under the three definitions

## Dual workload and dual specialist output

Dual workloads are common; dual specialist output is rare. Table [1](#tab:sample) shows that 154 Test players, 518 county players and 174 Shield players carry a cumulative dual workload. At the median specialist floors, Table [2](#tab:dual) shows that 1 Test player, 14 county players and 4 Shield players exceed both floors in raw career means per match, while 1 Test player, 10 county players and 3 Shield players exceed both with a baseline model probability above one half (expected counts 2.70, 13.91 and 3.92). The two definitions measure different things. The first identifies players whom captains use in two tasks; the second identifies players whose per-match output in both tasks exceeds that of the typical specialist. The large difference between the counts shows how much the meaning of the label depends on which definition is used.

| Competition | Evaluable | Raw both | Independence | Wickets | Expected | All | Some | 75th floor |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Tests | 677 | 1 | 1 | – | 2.70 | 0 | 1 | 0 |
| ODIs | 585 | 13 | 10 | 3 | 11.89 | 9 | 10 | 0 |
| T20Is | 354 | 28 | 22 | 4 | 27.38 | 22 | 23 | 2 |
| County first-class | 1,734 | 14 | 10 | – | 13.91 | 10 | 11 | 2 |
| Sheffield Shield | 639 | 4 | 3 | – | 3.92 | 3 | 3 | 1 |

Dual high output depends on the benchmark, bowling currency and posterior coupling

Raw both counts observed career means above both median specialist floors. Expected is the sum of baseline joint probabilities. All classification counts use joint probability 0.5. Wickets replaces containment with era-normalised wickets in limited overs, using the same batting marginal and eligible population; long formats already use wickets. Median specialist floors apply except in the final column. All and Some give counts under all or some posterior couplings, conditional on fitted marginals; they are not confidence limits.

Shakib Al Hasan shows how close the Test boundary is. Over 71 Tests his observed means exceed both floors, with shrinkage weights of 0.949 (batting) and 0.986 (bowling). Shrinkage moves his means little, and his joint probability exceeds 0.5 with or without it; shrinkage decides whether the Boole–Fréchet lower bound also exceeds 0.5. His observed bowling mean lies 0.400 model standard errors above the floor, whereas his shrunken mean lies 0.270 posterior standard deviations above it (Appendix A3). His baseline probabilities are 0.886 (batting) and 0.606 (bowling; product 0.537), against 0.656 for bowling without shrinkage, and Boole–Fréchet bounds span 0.492 to 0.606 (0.573 lower bound without shrinkage). The next highest joint probabilities belong to Chris Cairns (0.358), Ian Botham (0.328), Vinoo Mankad (0.275) and Keith Miller (0.200). Cairns, Botham and Mankad bowled at the level of the specialists (Botham’s probability of exceeding the bowling floor is essentially one and Mankad’s is 0.975), but their batting probably fell below that of the median specialist. Miller is the exception, with 0.666 for batting and 0.300 for bowling. Baseline probabilities sum to 2.70 expected Test qualifiers; at 75th-percentile floors, none qualifies.

The domestic records identify a larger group. In county cricket, Mike Procter, Trevor Bailey and Imran Khan exceed both benchmarks with probabilities above 0.99, and Freddie Brown and Vic Jackson above 0.95. In the Shield, Garfield Sobers exceeds both with near certainty in his 23 matches for South Australia, followed by J. N. Crawford and George Giffen. Their long careers, of between 95 and 431 county matches in the case of the county players, give the model enough information to be confident about their average output.

Figure [2](#fig:map) shows where Test players sit in the distribution of output. The specialist floors are high relative to the mean for all players, particularly in bowling, because a small number of players take most of the wickets. The five labelled all-rounders show the two ways in which great players fall short of the joint standard. Imran Khan and Botham sit well above the bowling floor but to the left of the batting floor. Garfield Sobers and Jacques Kallis sit far to the right of the batting floor, among the highest batting outputs in the sample, but below the bowling floor. Shakib is the only one of the five above both lines, and only just above the bowling floor. The players form a continuous distribution. The specialist benchmark draws a boundary in its upper-right corner. The sensitivity analysis below shows how the count changes as that boundary moves.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Shrunken mean outputs of Test players and the median specialist floors. Each point is one of the 677 evaluable players; colours show workload roles. Both axes divide match output by the competition-era mean per appearance. Dashed lines mark the specialist medians. Five well-known all-rounders are labelled. A player above both lines need not have a probability above one half of exceeding both floors.

Limited-overs counts are higher and depend on both bowling currency and reference population (Table [2](#tab:dual); Appendix A4). Under run containment, 10 ODI and 22 T20I players qualify, against 3 and 4 under era-normalised wickets; only 2 ODI players and 2 T20I players qualify under both currencies. Many high T20I probabilities belong to associate-nation players, such as Virandeep Singh of Malaysia and Aaqib Ilyas of Oman, who face mostly associate opposition. Retaining appearances for the twelve current full-member teams, including their matches against associates, and rebuilding careers, eligibility and references leaves 4 qualifiers per format on containment and 0 on wickets. The overs cap limits bowling volume without equalising it; containment credits economical spells and wickets credit attacking spells, and scorecards omit bowling phase. For containment, a lower share of match-level variance lies between players (intraclass correlations 0.102 and 0.099, against 0.315 and 0.273 for wickets). Across the 65th, 75th and 85th economy percentiles, all-country containment counts range from eight to twelve in ODIs and 19 to 26 in T20Is. Limited-overs counts are therefore informative only alongside both bowling currency and reference population.

Figure [3](#fig:share) maps classifications onto career batting share (Appendix A4 gives the full workload-by-benchmark cross-tabulation). Workload groups overlap widely, and clearing both benchmarks does not imply equal batting and bowling output at the stated conversion rate. First-class qualifiers have shares of 0.26 to 0.43 at the era conversion rate, 0.31 to 0.49 at a wicket price 20 per cent lower and 0.23 to 0.39 at one 20 per cent higher (Appendix A3). Limited-overs qualifiers have shares of 0.72 to 0.92 under gross runs against net containment (0.41 to 0.70 under era-priced wickets), and six do not hold a dual workload. An output-share rule therefore selects a different group from either classification.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Career batting share by workload role. Each point is an evaluable player; points are spread vertically for visibility. Filled black points mark players whose joint probability of exceeding both median specialist floors is at least one half under posterior independence. Dashed lines mark the batting share of the reference pool.

## Rarity against re-pairing references

A small joint count could simply reflect the arithmetic of crossing two demanding margins. To check whether the observed scarcity exceeds that baseline, I compare raw career-mean exceedances against two references: simple independence ($n_{\mathrm{bat}} n_{\mathrm{bowl}} / N$) and a stratified re-pairing reference that permutes bowling records against batting records across players within competition, entry decade and career-appearance band across 5,000 draws (Table [3](#tab:r3rarity)).

| Competition | N | Bat | Bowl | Joint | Independent | Stratified null | 95 per cent range |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Tests | 677 | 133 | 217 | 1 | 42.6 | 45.6 | 37–54 |
| ODIs | 585 | 84 | 232 | 13 | 33.3 | 33.3 | 26–40 |
| T20Is | 354 | 65 | 172 | 28 | 31.6 | 29.9 | 23–37 |
| County first-class | 1734 | 380 | 523 | 14 | 114.6 | 123.0 | 109–137 |
| Sheffield Shield | 639 | 119 | 193 | 4 | 35.9 | 32.3 | 25–40 |

Observed joint output and re-pairing references

Eligible players; median specialist per-match floors. Bat and Bowl count players exceeding the batting and bowling floors; Joint counts those exceeding both. Independent is the product of the two marginal counts divided by N. Re-pairing preserves entry decade and career-appearance bands within competition; 5,000 draws. The range contains the central null draws. The null describes output sorting conditional on exposure, not innate ability. Appendix references use separate draws, so their means can differ by up to 0.3.

In four of the five competitions, the observed joint count falls far below what unrelated outputs produce (Table [3](#tab:r3rarity)). In Tests, 1 of 677 evaluable players clears both median floors, against 42.6 under independence and 45.6 under stratified re-pairing ($p = 0.0002$). Large shortfalls also appear in county cricket (14 against 123.0), the Shield (4 against 32.3) and ODIs under both containment (13 against 33.3) and wickets (3 against 23.6, $p = 0.0002$). In T20Is, the comparison depends on bowling measure and eligibility: 28 players clear both floors against 29.9 under baseline containment, but 9 against 16.2 ($p = 0.0106$) on wickets per match and 35 against 44.6 ($p = 0.0208$) under a 125-ball gate (Appendix A4). Twelve-country T20I samples are small and imprecise (4 against 6.1 on containment; 1 against 3.0 on wickets). Within the dual role, shortfalls persist in Tests (1 against 5.0) and county cricket (13 against 27.2), are marginal for ODI containment (10 against 14.6, $p = 0.0402$) and are absent or imprecise in the Shield (3 against 4.7, $p = 0.2368$) and T20Is (23 against 19.7; Figure [4](#fig:rarity), Panel B; Appendix A4). Panel A shows that the shortfall holds across the upper half of floor quantiles in Tests, county cricket, the Shield and ODIs.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Observed dual-specialist counts against stratified re-pairing references. Panel A: counts of players above both floors (points) and the re-pairing mean and 95 per cent range (dashed line and band) across floor quantiles, using run containment in limited overs. Panel B: at the median floor, observed counts and re-pairing means with 95 per cent ranges, for all evaluable players and within the dual role, and by bowling measure in limited overs; all countries. Raw career means; re-pairing within entry decade and appearance band; scales differ across panels; the two panels use separate draws.

This negative sorting across players describes realised output conditional on match opportunities and team specialisation, not innate ability. Holding era normalisation fixed and switching one denominator at a time on the same evaluable players, the Test joint count and its stratified re-pairing reference are 1 against 45.6 per match, 6 against 49.8 with batting per innings, 13 against 49.7 with bowling per ball and 17 against 53.3 with both (Appendix A4). The bowling denominator accounts for most of the rise in the count, but the count stays far below its reference in every case.

## Marginal models and calibration

Because Boole–Fréchet bounds condition on the marginals, I compare four probabilistic models (Gaussian baseline, discipline-specific priors, grid nonparametric maximum-likelihood prior (NPMLE) and two-part hurdle with empirical smearing) and three paired moving-block resampling schemes (blocks of 3, 5 and 10 appearances; Table [4](#tab:r3envelope); Appendix A3). The probabilistic models fit batting and bowling separately without estimating cross-discipline correlation; their counts use posterior independence, with bounds showing other dependence. Paired-block schemes preserve zeros, skewness, player variance and serial dependence without parametric marginals or bounds; their direct joint frequencies enter the envelope as both endpoints and sum to selection-stability measures.

| Competition | Model counts | Expected counts | Bootstrap sums | Envelope counts | Envelope sums |
|:---|---:|---:|---:|---:|---:|
| County first-class | 8–16 | 13.19–18.84 | 14.10–15.54 | 6–17 | 7.80–24.98 |
| ODIs | 6–12 | 10.72–13.14 | 13.70–14.20 | 6–17 | 6.30–20.59 |
| Sheffield Shield | 2–3 | 3.25–4.14 | 3.49–4.14 | 2–3 | 2.18–7.14 |
| T20Is | 18–29 | 23.65–30.64 | 28.33–29.07 | 16–33 | 17.60–40.72 |
| Tests | 0–3 | 2.37–4.83 | 3.34–3.70 | 0–5 | 1.04–8.77 |

Model sensitivity and bounds conditional on the marginals

Counts use cutoff 0.5. Expected counts sum the products of the two marginal probabilities (posterior independence) over the four probabilistic models. Bootstrap sums add the direct joint selection frequencies from the three paired-block schemes. The envelope takes, for each player, the lowest lower and highest upper value across all seven specifications: Fréchet bounds for the probabilistic models and the direct joint frequency for the resampling schemes. It is not a confidence interval.

Across all seven specifications, 0 to 3 Test players exceed cutoff 0.5, with probabilistic expected counts of 2.37 to 4.83 and paired-block stability sums of 3.34 to 3.70 (Table [4](#tab:r3envelope)). Shakib Al Hasan exceeds 0.5 under the Gaussian baseline, discipline-specific prior and all three paired-block schemes; Ian Botham, Chris Cairns and Vinoo Mankad exceed 0.5 under the NPMLE prior (Shakib falls just below); none qualifies under the hurdle model (Appendix A3). Taking each player’s lowest lower and highest upper bound across all seven specifications gives a Test envelope of 0 to 5 players (not a confidence interval).

Two separate checks qualify all model probabilities (Appendix A3). Across 200 random half-splits, predictions forecast whether held-out half-career means exceed training-half specialist medians, including held-out sampling variance; this tests predictions, not latent probabilities. Batting calibration slopes lie near one (1.00–1.09), whereas bowling slopes fall below one (0.46–0.77; 0.47 in Tests). In known-truth simulations with fixed career lengths and era mix, where true qualifiers have simulated true means above specialists’ true-mean medians, every model overstates the Test expected count by about two players even with Gaussian residuals (bias 2.16, Monte Carlo standard error 0.25), and more under zero inflation or heavy tails. Neither check attributes the count bias to bowling; both warn against resting any classification on a single model or cutoff.

## Sensitivity to thresholds

The joint threshold grid varies five rules: innings minimum (15, 20 or 25), bowling minimum (baseline $\pm$ 500 balls in long formats, 250 in ODIs, 125 in T20Is), actual or nominal batting position, floor (median or 75th percentile) and cutoff (0.3, 0.5 or 0.7), repeated excluding 2025 players (216 cells per competition). Role pools, floors and priors are re-estimated per cell; candidate eligibility requires the tested innings minimum and either 20 wickets or the smaller of 500 balls and the tested bowling minimum.

In the first-class formats, the rarity of dual specialist output is robust to these choices (Figure [5](#fig:grid)). At median floors, Test counts range from 0 to 5 under both activity conventions (at most 0.6 per cent across all careers and 0.8 per cent absent in 2025; at most three at cutoff 0.5, five at 0.3, one at 0.7). The Test count is zero in every combination at 75th-percentile floors. County median-floor counts stay between 6 and 20 (at most 1.1 and 1.2 per cent) and Shield counts between 3 and 4 (at most 0.6 and 0.8 per cent). Limited-overs shares are higher: in T20Is at cutoff 0.5, median-floor shares span 5.5 to 8.5 per cent across both activity conventions (up to 11.7 per cent at 0.3), and low-ball cells expand denominators without changing counts (Appendix A4). Role-specific priors and player resamples also leave long-format counts small (Appendices A3 and A4). Benchmark-construction checks keep the Test count between zero and three, with Shakib first in each: regular-use rules remove 23 to 44 per cent of county dual-role players with little change in joint counts, posterior-mean floors raise Tests to three, and player-specific residual variances lower Shakib to about 0.47 and the Test count to zero. Because exposure rules alter specialist pools alongside candidates, counts need not move in the same direction as every threshold.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Share of players classified under alternative thresholds and both activity conventions. Each point represents one combination of exposure and batting-position rules at the indicated floor and probability cutoff under posterior independence; points are offset horizontally for visibility. Denominators vary across combinations, and absence in 2025 does not establish retirement. Appendix A4 gives the full counts and assumptions.

Familiar cases are a useful complement to these checks. The players with the highest joint probabilities, from Procter and Imran Khan to Sobers and Shakib, are players whom cricket writers would recognise as all-rounders. The benchmark separates those who matched specialists in both disciplines from those who matched them in one. Because famous players are selected by reputation, they show that the rule identifies well-known all-rounders rather than how accurately it draws the boundary.

# Early roles and later output

## Observation windows and comparison models

The prospective design classifies each player on his first 30 appearances in a competition. The landmark date is the end of his thirtieth match. The outcomes come from matches completed in the following five calendar years. The design therefore describes established players. Section [6](#sec:transition) studies selection before that point.

Players in the training sample complete their five-year outcome windows before 2010; players in the test sample reach the landmark in 2010 or later. For T20Is, which began in 2005, the split is 2019. Cohorts that overlap the two periods are excluded. Every player in the test sample has a complete five-year window before the data cutoff. Reference currencies are fixed before the landmark’s calendar year: first the preceding five calendar years, then ten years, and then all earlier years if fewer than 100 matches are available, with at least 20 earlier matches required. Landmarks without an eligible reference are dropped from all models (one T20I landmark). The pool’s batting share, the regression bases and any specialist outcome floors are estimated from the training sample alone, so the test sample provides an out-of-sample comparison.

The main forecasting outcomes include players who do not appear again:
$$
\begin{equation}
 Y^\mathrm{bat}_{p,5}=\frac{1}{5}\sum_{m\in\mathcal F_p}R_{pm},\qquad
 Y^\mathrm{bowl}_{p,5}=\frac{1}{5}\sum_{m\in\mathcal F_p}W_{pm},
 \label{eq:forecast}
\end{equation}
$$
where $\mathcal F_p$ contains the matches after the landmark that are completed within five years. An empty sum is zero. These annual totals combine the chance to play with output when selected, which is what a team planning ahead needs to forecast.

All forecasting models include four shared measures of early playing frequency and output: the logarithm of the number of days from debut to the 30th appearance, the number of appearances in the preceding year, and early runs and wickets per year. Against a training-mean benchmark and an exposure-only baseline containing those four measures alone, I compare five competing models. The workload model adds the workload role. The traditional model adds the role, the average gap and two indicators for undefined averages (Appendix A5). The share model adds the role, logarithmic output volume per appearance and a natural cubic spline in batting share; the RCA model replaces the share with share divided by the training pool share, rescaling the spline knots and boundaries by that constant. The separate-input model adds the role, natural cubic splines in early runs and wickets per appearance and bowling participation. A supplementary ridge-logistic model, including the same four exposure measures, forecasts whether a player’s future annual output will exceed the training-sample specialist medians in both disciplines. In ODIs, I also compare the classification of Sadekar et al. (2024) with the workload rule, in the format in which they define it.

|                    |              |       |       |       |       |       |       |
|:-------------------|:-------------|------:|------:|------:|------:|------:|------:|
| Competition        | Outcome      |       |       |       |       |       |       |
| mean               | Exposure     |       |       |       |       |       |       |
| role               |              |       |       |       |       |       |       |
| averages           |              |       |       |       |       |       |       |
| share              |              |       |       |       |       |       |       |
| outputs            |              |       |       |       |       |       |       |
| Tests              | Runs/year    | 236.4 | 170.2 | 170.1 | 170.9 | 167.0 | 167.4 |
| Tests              | Wickets/year |  11.5 |   7.5 |   7.7 |   7.7 |   7.7 |   7.6 |
| ODIs               | Runs/year    | 199.0 | 163.5 | 168.7 | 172.2 | 171.5 | 182.0 |
| ODIs               | Wickets/year |   6.3 |   5.3 |   5.1 |   5.1 |   5.5 |   5.5 |
| T20Is              | Runs/year    | 115.5 |  99.3 |  99.1 |  97.8 |  97.1 | 100.2 |
| T20Is              | Wickets/year |   5.3 |   4.4 |   4.4 |   4.4 |   4.8 |   4.3 |
| County first-class | Runs/year    | 297.0 | 248.7 | 255.3 | 255.8 | 267.2 | 274.4 |
| County first-class | Wickets/year |  15.8 |  10.9 |  11.5 |  11.5 |  11.6 |  12.4 |
| Sheffield Shield   | Runs/year    | 181.5 | 147.6 | 147.6 | 149.2 | 147.0 | 149.0 |
| Sheffield Shield   | Wickets/year |   9.3 |   6.5 |   6.5 |   6.5 |   6.5 |   6.5 |

Baseline chronological forecast errors

Root mean squared errors. Mean is the training mean. Other specifications include the four common exposure predictors. Average models have separate batting- and bowling-average missing flags. Share and RCA predictions coincide.

Table [5](#tab:r3forecastbaseline) shows that role labels and output shares add little once the four exposure and output measures are in the model, which already reduce error substantially against the training mean. Paired squared-error differentials against the exposure-only model use 2,000 entry-team cluster-bootstrap resamples with Holm adjustment across the four distinct competing models per format and outcome (Appendix A5; a time-series Diebold–Mariano test does not apply to cross-sectional cohorts). Held-out samples have 10, 18, 18, 18 and 6 entry teams, so intervals in Tests and the Shield rest on few clusters (Appendix A5). Across 40 baseline comparisons, 27 pointwise 95 per cent intervals include zero, and only 2 additions survive Holm adjustment: share (or RCA) lowers Test runs RMSE by 1.85 per cent (\[-3.33, -0.57\], Holm $p = 0.008$), and workload role lowers ODI wickets RMSE by 2.32 per cent (\[-3.58, -0.60\], Holm $p = 0.040$). Neither survives outer refitting uncertainty (Appendix A5), whereas several richer models significantly worsen forecasts after Holm adjustment. Share and RCA predictions coincide numerically because the Balassa index rescales the share and its knots by a constant. Role labels and shares thus add at most about 2.5 per cent (largest point gain 2.48 per cent), and not robustly (Appendix A5 reports the 2000 split and binary Brier scores).

## Differences in later output by role

For the role comparison, I condition on at least one later appearance and define
$$
\begin{equation}
 y^\mathrm{bat}_p=\frac{\sum_{m\in\mathcal F_p}R_{pm}}{|\mathcal F_p|},\qquad
 y^\mathrm{bowl}_p=\frac{\sum_{m\in\mathcal F_p}W_{pm}}{|\mathcal F_p|}.
 \label{eq:outcomes}
\end{equation}
$$
Separate regressions compare early dual-role players with batting specialists for $y^\mathrm{bat}$ and with bowling specialists for $y^\mathrm{bowl}$, controlling for the landmark decade. Each player has equal weight. CR2 standard errors are clustered by the player’s first team, with Satterthwaite degrees of freedom (Pustejovsky and Tipton 2018). Because these contrasts use no training-sample parameters, Table [6](#tab:r3gaps) reports both the held-out cohort and all completed 30-appearance landmarks with subsequent play. Expanding to all completed landmarks increases the dual-role sample roughly three- to eleven-fold across formats (for example, from 9 to 64 in Tests and from 19 to 204 in county cricket). Held-out dual-role counts are small because meeting the 2,000-ball long-format bowling minimum within 30 appearances requires an average of 66.7 balls per appearance. Table [6](#tab:r3gaps) also reports within-decade randomisation $p$-values (4,999 individual-level permutations testing descriptive exchangeability; they do not respect entry-team clustering) and minimum detectable effects at 80 per cent power. Holm adjustment applies to the CR2 $p$-values across the family of ten planned format-by-discipline contrasts within each cohort (Holm 1979); held-out T20Is contain only 3 dual-role players and remain outside the primary held-out tests, though the family size stays ten.

| Competition | Cohort | Outcome | Dual | Reference | Gap | 95% CI | RI p | MDE |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|
| Tests | Held-out | Runs/match | 9 | 61 | -1.36 | \[-13.65, 10.93\] | 0.847 | 16.81 |
| Tests | Held-out | Wickets/match | 9 | 38 | -1.87 | \[-2.77, -0.96\] | $<0.001$ | 1.24 |
| Tests | All completed | Runs/match | 64 | 297 | -1.10 | \[-6.96, 4.76\] | 0.710 | 8.05 |
| Tests | All completed | Wickets/match | 64 | 166 | -1.66 | \[-2.25, -1.07\] | $<0.001$ | 0.81 |
| ODIs | Held-out | Runs/match | 17 | 128 | -7.55 | \[-15.85, 0.74\] | 0.010 | 11.60 |
| ODIs | Held-out | Wickets/match | 17 | 106 | -0.40 | \[-0.63, -0.17\] | 0.001 | 0.32 |
| ODIs | All completed | Runs/match | 61 | 393 | -8.44 | \[-12.70, -4.17\] | $<0.001$ | 5.97 |
| ODIs | All completed | Wickets/match | 61 | 326 | -0.31 | \[-0.44, -0.18\] | $<0.001$ | 0.18 |
| T20Is | Held-out | Runs/match | 3 | 32 | -4.24 | \[-12.72, 4.24\] | 0.363 | 11.22 |
| T20Is | Held-out | Wickets/match | 3 | 23 | -0.19 | \[-0.88, 0.49\] | 0.293 | 0.91 |
| T20Is | All completed | Runs/match | 8 | 131 | -5.88 | \[-11.70, -0.06\] | 0.046 | 8.06 |
| T20Is | All completed | Wickets/match | 8 | 63 | -0.07 | \[-0.34, 0.21\] | 0.625 | 0.38 |
| County first-class | Held-out | Runs/match | 19 | 136 | -6.95 | \[-14.46, 0.55\] | 0.083 | 10.47 |
| County first-class | Held-out | Wickets/match | 19 | 103 | -1.30 | \[-1.97, -0.64\] | $<0.001$ | 0.93 |
| County first-class | All completed | Runs/match | 204 | 932 | -6.61 | \[-9.76, -3.46\] | $<0.001$ | 4.44 |
| County first-class | All completed | Wickets/match | 204 | 721 | -0.88 | \[-1.10, -0.66\] | $<0.001$ | 0.31 |
| Sheffield Shield | Held-out | Runs/match | 9 | 50 | 2.99 | \[-18.82, 24.80\] | 0.631 | 29.59 |
| Sheffield Shield | Held-out | Wickets/match | 9 | 40 | -1.38 | \[-2.88, 0.12\] | 0.001 | 2.04 |
| Sheffield Shield | All completed | Runs/match | 94 | 277 | -12.48 | \[-15.62, -9.34\] | $<0.001$ | 4.26 |
| Sheffield Shield | All completed | Wickets/match | 94 | 184 | -1.43 | \[-1.70, -1.16\] | $<0.001$ | 0.37 |

Later output at all completed and held-out landmarks

Completed appearance landmarks with subsequent play; dual role relative to batting specialists for runs and bowling specialists for wickets. Outcomes are per match. Decade-adjusted OLS with CR2 entry-team intervals. RI permutes roles within landmark decade (4,999 draws); its exchangeability null is descriptive, not causal. MDE is the minimum detectable effect at two-sided 80 per cent power and 5 per cent size under a noncentral t approximation using the fitted CR2 standard error and degrees of freedom. Held-out T20Is have only three dual players. The permutations shuffle players individually and do not preserve entry-team clusters. Holm adjustment applies to the CR2 p-values, with family size ten.

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Decade-adjusted differences in later output per appearance between early dual-role players and specialists among players with subsequent play. Points and horizontal bars show OLS estimates and pointwise 95 per cent CR2 intervals clustered by entry team for the held-out cohort and for all completed landmarks with subsequent play. Held-out T20Is (three dual-role players) are omitted. All-completed T20I batting excludes zero pointwise but does not survive Holm adjustment ($p = 0.144$).

Among players with at least one later appearance, dual-role players take fewer wickets per appearance than bowling specialists across all four longer formats, and across all completed landmarks they also score fewer runs per appearance than batting specialists in three formats (Table [6](#tab:r3gaps); Figure [6](#fig:gaps)). In bowling, held-out dual-role players take 1.87 fewer wickets per match in Tests, 0.40 fewer in ODIs, 1.30 fewer in county cricket and 1.38 fewer in the Shield (where six entry teams widen the CR2 interval across zero). Across all completed landmarks, the deficits are 1.66, 0.31, 0.88 and 1.43 fewer wickets per match, all surviving Holm adjustment, whereas T20I wicket differences remain near zero (0.07 fewer). The bowling deficit holds across alternative definitions: labelling players by the traditional average gap, or in ODIs by the classification of Sadekar et al. (2024), also yields fewer later wickets per match in every format (Appendix A5). In batting, the small held-out cohorts have low power (producing, for example, a noisy held-out Shield estimate of 2.99 more runs per match on nine dual-role players). Across all completed landmarks, clear batting deficits emerge in ODIs (8.44 fewer runs per match), county cricket (6.61 fewer) and the Sheffield Shield (12.48 fewer), all surviving Holm adjustment, whereas Test batting stays close to zero (1.10 fewer) and T20I batting (5.88 fewer) excludes zero pointwise without surviving Holm correction ($p = 0.144$). Leave-one-player-out ranges confirm that the all-cohort deficits do not rest on a single player (Appendix A6).

A gap in wickets per match can arise from bowling less or from bowling less effectively. For any weighted group summary, wickets per appearance factor as
$$
\begin{equation}
 \frac{W}{M}=\frac{M_b}{M}\times\frac{L}{M_b}\times\frac{W}{L},
 \label{eq:decomp}
\end{equation}
$$
where $M$ is appearances, $M_b$ appearances in which the player bowled, $L$ scorecard balls and $W$ wickets. To align the decomposition with the decade-adjusted regression in Table [6](#tab:r3gaps), I weight each landmark decade by $\omega_d \propto n_{1d}n_{0d}/(n_{1d}+n_{0d})$ and apply $a_p = \omega_d / n_{gd}$ to each player’s per-appearance rates before forming the two group aggregates, so that the difference in aggregated wickets per appearance reproduces the regression wicket gap identically. Averaging over the six replacement orders between the two aggregated groups yields exact Shapley contributions for bowling participation, balls per bowled match and wickets per ball, with pointwise intervals from 2,000 entry-team bootstrap resamples (Figure [7](#fig:decomp); Appendix A6 reports both matched-weight and appearance-pooled sensitivity tables).

*[Figure not reproduced here — see JF_IdentifyingAllRounders_v1.pdf]*
Matched-player Shapley decomposition of the later wicket gap (dual role minus bowling role). Points and bars show Shapley contributions of bowling participation, balls per bowled match and wickets per ball, with pointwise 95 per cent entry-team bootstrap intervals, reproducing the decade-adjusted wicket coefficients in Table [6](#tab:r3gaps). T20Is are omitted because near-zero wicket gaps make share ratios unstable.

In the three first-class formats, workload (participation plus balls per bowled match) accounts for most of the wicket gap under both cohorts and both weightings (Figure [7](#fig:decomp); Appendix A6). Matched workload shares range from 76.0 to 97.4 per cent across cohorts in Tests, county cricket and the Shield, and the appearance-pooled sensitivity exceeds 70 per cent in every first-class case. In ODIs, workload accounts for 48.4 per cent of the gap in the held-out cohort and 65.9 per cent across all completed landmarks, so the gap is split more evenly between workload and strike rate. In seven of ten comparisons, matched per-ball wicket ratios are closer to one than appearance-pooled ratios; the exceptions are the all-completed Test cohort and both T20I cohorts (Appendix A6). In the held-out first-class cohorts, those ratios range from 0.92 to 0.98 and all three 95 per cent intervals include one (Tests \[0.78, 1.04\], county cricket \[0.77, 1.03\] and the Shield \[0.73, 1.11\]). Across all completed landmarks they range from 0.85 to 0.96, with Tests (\[0.76, 0.98\]) and the Shield (\[0.83, 0.94\]) below one and county cricket (\[0.92, 1.00\]) reaching one. Evidence of a lower per-ball wicket rate in first-class cricket is therefore weak in the held-out cohort and modest across all completed landmarks. Equation [\[eq:decomp\]](#eq:decomp) is an accounting identity: the workload terms account for most of the observed gap, without showing what would happen if dual-role players bowled more.

Captains decide how much each player bowls, so these differences describe how roles are used as well as what players can do. Measuring role before the outcome removes the mechanical link between a full-career label and the output it is based on. The comparison shows what early dual-role players went on to produce under the roles they were given.

The combined output of the dual-role players is substantial. On aggregate, in the first-class formats they scored between 0.86 and 0.93 of the runs per match of batting specialists and took between 0.41 and 0.53 of the wickets per match of bowling specialists. Adding the two ratios gives an index of 1.35 in Tests, 1.41 in county cricket and 1.39 in the Shield, and 1.22 in ODIs. Averaging each player’s own rates instead of pooling appearances gives somewhat higher values (Appendix A6). The index measures output relative to two benchmarks; translating it into roster places would require a model of team production that accounts for the specialists’ secondary contributions, fielding and constraints on how overs can be allocated.

# Domestic entry and the first Test appearance

## Domestic entrants and follow-up

A player who is promoted quickly can reach Test cricket before he has played enough domestic matches to receive an exposure-based label. I therefore start follow-up at a player’s first observed county or Shield appearance, provided he has not already played a Test, and keep every entrant regardless of how long his career lasts. The main entry cohorts begin in 1950 for county cricket and 1897 for the Shield, to avoid ambiguity at the start of each series.

Each player contributes one history. A player observed in both domestic competitions enters through the one in which he played first; later domestic matches update his history without adding duplicate time at risk. The event is a first Test appearance for any national team. Follow-up runs for five calendar years from entry for cumulative incidence and seven years for the period-specific ratios in Table [8](#tab:r3periods), ending earlier at a Test debut, a recorded death or the data cutoff; deaths are externally reviewed through year five, with source death dates in years five to seven checked in sensitivity analysis (Appendix A7). A player who stops playing domestic cricket remains in the risk set, so the outcome is the observed transition from domestic entry to Test cricket.

Workload roles and output rates incorporate each domestic match from the day after it ends, so the predictors use only matches completed before a given date. Appendix A7 specifies the ordering of updates and events with date-only records. Until a player has enough history, his workload category is “insufficient/other”. The final dataset contains 463 first Test appearances among 5,221 entrants, 174 of them within two years of entry; those 174 early debuts count in the entrant totals but fall outside the two-year landmark comparison. An analysis that ignores recorded deaths is reported as a sensitivity check.

Age and national eligibility are not available for the full historical cohort, so the outcome is a first Test appearance for any country. I summarise observed transitions using two-year landmark cumulative incidence (Aalen and Johansen 1978) and unadjusted period-specific landmark hazard ratios. Adjusted time-varying Cox models (Cox 1972) are reported in Appendix A7 solely as diagnostics because structural lack of common support and non-proportional hazards preclude an interpretable adjusted role contrast.

## Role and first Test appearances

Dual-role entrants have a higher estimated risk of a Test debut than either specialist group, but the differences are imprecisely estimated. Among entrants alive and without a Test cap two years after domestic entry, Table [7](#tab:r3promotion) reports the Aalen–Johansen cumulative incidence of a first Test appearance over the next three years, fixing workload role at the two-year landmark and treating recorded death as a competing event (Aalen and Johansen 1978).

| Competition        | Role               | Players | Debuts | Risk (%) |         95% CI |
|:-------------------|:-------------------|--------:|-------:|---------:|---------------:|
| County first-class | Batting role       |     636 |     44 |      7.0 |   \[4.8, 9.4\] |
| County first-class | Dual role          |      70 |     11 |     15.9 |  \[7.2, 25.9\] |
| County first-class | Bowling role       |     388 |     39 |     10.2 |  \[6.8, 14.2\] |
| County first-class | Insufficient/other |    1798 |     42 |      2.4 |   \[1.6, 3.2\] |
| Sheffield Shield   | Batting role       |     227 |     44 |     19.8 | \[13.9, 26.5\] |
| Sheffield Shield   | Dual role          |      20 |      7 |     35.0 | \[11.1, 55.6\] |
| Sheffield Shield   | Bowling role       |     164 |     35 |     21.6 | \[14.6, 26.5\] |
| Sheffield Shield   | Insufficient/other |    1620 |     67 |      4.2 |   \[2.6, 5.6\] |
| County first-class | Dual minus batting |       – |      – |      8.9 |  \[0.0, 18.5\] |
| Sheffield Shield   | Dual minus batting |       – |      – |     15.2 | \[-2.8, 29.8\] |

Observed Test debuts after the two-year landmark

Aalen–Johansen incidence over the next three years among entrants alive and without a Test cap at the two-year landmark. Death is competing and administrative end is censoring. Role is fixed at landmark. Group risks and paired differences use identical entry-team resampling: one million draws for county and the exact six-team multinomial distribution for Shield. Differences are percentage points. These descriptive quantities do not separate role from its defining bowling history.

In county cricket, 15.9 per cent of dual-role players (11 debuts among 70 players) made a Test debut between years two and five, against 7.0 per cent of batters and 10.2 per cent of bowlers: differences of 8.9 percentage points (95 per cent entry-team bootstrap interval \[0.0, 18.5\]) over batters and 5.7 points (\[-2.9, 15.9\]) over bowlers (Table [7](#tab:r3promotion); Appendix A7). In the Sheffield Shield (7 debuts among 20 dual-role players), dual-role risk is 35.0 per cent against 19.8 per cent for batters and 21.6 per cent for bowlers, giving differences of 15.2 (\[-2.8, 29.8\]) and 13.4 points (\[-4.6, 30.4\]) across six teams. Restricting to complete five-year potential follow-up leaves point estimates close to baseline, with all four intervals crossing zero. Standardising to dual-role early appearances narrows the county gap over batters to 5.5 points (\[-2.8, 14.9\]) and leaves the Shield gap at 14.7 points (\[-7.0, 30.6\]); gaps over bowlers also cross zero. Estimates vary by specification. Some intervals exclude zero when early output is also standardised or when the role is based on bowling intensity, but the intensity rule changes who is compared, because it admits many entrants with short histories to the bowling group (Appendix A7). Counting only England debuts narrows the county gap over batters to 7.4 points (\[$-1.7$, 17.4\]), whereas Australia-only debuts leave the Shield unchanged.

| Competition | Years after landmark | Dual events | Batting events | HR | 95% CI |
|:---|---:|---:|---:|---:|---:|
| Pooled | 0–2 | 14 | 59 | 2.58 | \[1.38, 4.82\] |
| County first-class | 0–2 | 9 | 26 | 3.34 | \[1.29, 8.69\] |
| Sheffield Shield | 0–2 | 5 | 33 | 1.85 | \[0.79, 4.32\] |
| Pooled | 2–5 | 10 | 75 | 1.46 | \[0.75, 2.85\] |
| County first-class | 2–5 | 7 | 51 | 1.38 | \[0.55, 3.48\] |
| Sheffield Shield | 2–5 | 3 | 24 | 1.66 | \[0.49, 5.68\] |

Unadjusted period-specific landmark hazard ratios

Dual relative to batting role, fixed at the two-year landmark. The 0–2 and 2–5 year periods are measured after that landmark, extending follow-up to seven years after entry; the main cumulative risks end five years after entry. Death ascertainment covers the five-year window; later death dates are assessed in a sensitivity analysis. No history or era covariates; pooled estimates stratify competition. Delete-one-entry-team jackknife intervals use a t reference with G minus one degrees of freedom, where G is the number of entry teams. Ratios are observational descriptions.

Because proportional hazards fail globally in time-varying models (Appendix A7), Table [8](#tab:r3periods) reports unadjusted period-specific landmark hazard ratios over seven years. The pooled dual-versus-batting ratio is 2.58 (95 per cent jackknife interval \[1.38, 4.82\]) in years zero to two after the landmark and 1.46 (\[0.75, 2.85\]) in years two to five. The later estimate is lower, but the late-to-early ratio is 0.57 (\[0.21, 1.51\], $p = 0.243$; Appendix A7), so the change is not statistically distinguishable from zero.

Adjusted Cox regressions cannot separate the dual role from the bowling history that defines it (Appendix A7). Qualifying as dual-role requires 2,000 balls bowled, whereas the median batting-role interval records zero wickets per match. Restricting prior matches, runs per match and wickets per match to the 5th–95th percentile box of batting-role entrants removes 37 of 38 dual-role Test debuts (leaving 1 event) and 88.4 to 91.0 per cent of dual-role person-time, and also trims batting-role histories. Refitting on that common support yields an uninformative hazard ratio of 0.49 (model-based interval \[0.07, 3.67\]). A parallel check against bowling-role histories fails on batting rates, and global Schoenfeld tests reject proportional hazards in the pooled and Shield models (Appendix A7). Because age and national eligibility are also unobserved, these results describe observed transitions rather than selector preferences: dual-role entrants have higher estimated debut risks, but the differences are imprecise and cannot be separated from the defining bowling record.

# Conclusion

Whether an all-rounder is rare in cricket depends on which definition an analyst chooses. Carrying a batting and bowling workload is common across every format, whereas producing as much per match as the median specialist in both disciplines is far rarer than unrelated batting and bowling output would imply in Tests, county cricket, the Sheffield Shield and ODIs under both bowling currencies. In T20Is, the comparison depends on the bowling measure and eligibility rule: no shortfall appears under baseline containment, whereas shortfalls appear under wickets per match and under a 125-ball gate. In Test cricket, only one evaluable player clears both median specialist floors in raw career means against 45.6 expected under stratified re-pairing, and at most three qualify at cutoff 0.5 across four probabilistic models and three resampling schemes. Switching to per-innings and per-ball denominators with era normalisation held fixed raises the Test count, mostly through the bowling denominator, yet the count stays far below its reference in every case.

Table [9](#tab:summary) sets out the three definitions side by side: two classifications and one continuous measure of composition. A workload role records the tasks a captain assigns a player; the batting share records how his output is divided between bat and ball; the specialist benchmark asks whether his output per match exceeds that of a typical specialist in both disciplines. In limited-overs cricket, where the overs cap limits bowling volume without equalising it, the benchmark count also depends on bowling currency, separating players who contain runs from those who take wickets. Among players who play again, early dual-role players take fewer wickets per match than specialist bowlers, with workload terms accounting for most of the gap in first-class cricket, and they score fewer runs per match than specialist batters across all completed landmarks in ODIs, county cricket and the Shield. For forecasting annual output, role labels and output shares add little once early playing frequency and output are in the model, yielding at most small gains that do not hold across refits.

| Definition | Question | Measure | Test cricket |
|:---|:---|:---|:---|
| Workload role | Has the player been given both batting and bowling work over his career? | innings with a modal batting position in positions one to seven, and a format-specific career ball minimum | dual-role players |
| Output balance | How is the player’s output divided between batting and bowling? | Batting share relative to a stated pool; RCA divides by pool share and symmetric form is a monotone transformation | Continuous; pool batting share 0.50 |
| Specialist benchmarks | Does the player produce as much per match as the median specialist in both disciplines? | Raw career means, joint posterior exceedance across four probabilistic models and joint frequencies across three paired-block resampling schemes at median specialist floors |  raw (45.6 re-pairing); 0–3 at cutoff 0.5 across all seven specifications; 2.37–4.83 expected across the four probabilistic models; 0–5 across threshold grid |

Three definitions of an all-rounder

Test cricket, 1877–2025. Counts are from Tables [1](#tab:sample), [2](#tab:dual), [3](#tab:r3rarity) and [4](#tab:r3envelope) and Appendices A3 and A4. The workload role and the specialist benchmark classify players; the batting share is continuous.

Placing these definitions on a common scorecard footing changes how three strands of research should read multi-task records. Studies of cricketer roles cannot treat workload rules, output balance and specialist benchmarks as interchangeable proxies for a single construct, because clearing both specialist floors does not imply equal batting and bowling output at the era conversion rate. Applications of revealed comparative advantage to individual athletes with two outputs add no information beyond the batting share and the share of the reference pool, so the choice of pool determines who appears specialised. For labour economics, cricket’s scorecards provide a rare setting in which a worker’s output in two tasks is observed separately rather than as a bundle: counting the tasks a worker is assigned gives a very different picture of multi-skilled labour from measuring specialist-level output in each task.

Two limits bound what historical scorecards can establish. In the domestic-to-Test transition analysis, dual-role entrants have higher estimated Test-debut risks at the two-year landmark, but the differences are imprecisely estimated, vary by specification and cannot be separated from the defining bowling record: restricting prior matches, runs per match and wickets per match to the 5th–95th percentile range of batting-role entrants removes 37 of 38 dual-role debuts and most of their person-time, and age and national eligibility remain unobserved. In the specialist-benchmark models, split-career bowling predictions have slopes below one and Test simulations show upward bias in expected joint counts (neither attributing that bias specifically to bowling), so model-based counts should be read alongside raw career means, re-pairing references and model ranges rather than as exact error rates.

Two extensions follow directly from these limits. Ball-by-ball records for the modern era would allow limited-overs bowling to be valued by phase of the innings and match situation, testing whether the divergence between run containment and wickets reflects when dual-role bowlers are used. Beyond cricket, the same separation of workload, output composition and specialist benchmarks applies wherever athletes or workers contribute across distinct tasks, from two-way players in baseball to multi-task jobs in standard labour markets.

# Data availability

The analysis draws on the proprietary DAFT scorecard database (Data Analysis For cricket Tragics; Ric Finlay and Jim Palfreyman), a subscription product licensed for research use. The licence prohibits redistribution of the raw scorecard data, so those data cannot be shared by the author. The replication code, the aggregate result files that generate every statistic reported in the article, the hashes of the source files and instructions for licensed users to rebuild the analysis are publicly available at <https://github.com/johanfourieza/research/tree/main/2026/allrounders>.

# References

Aalen, Odd O., and Søren Johansen. 1978. “An Empirical Transition Matrix for Non-Homogeneous Markov Chains Based on Censored Observations.” *Scandinavian Journal of Statistics* 5 (3): 141–50.

Balassa, Bela. 1965. “Trade Liberalisation and ‘Revealed’ Comparative Advantage.” *The Manchester School* 33 (2): 99–123.

Bhaskar, V. 2009. “Rational Adversaries? Evidence from Randomised Trials in One Day Cricket.” *Economic Journal* 119 (534): 1–23.

Boole, George. 1854. *An Investigation of the Laws of Thought*. Walton; Maberly.

Cox, David R. 1972. “Regression Models and Life-Tables.” *Journal of the Royal Statistical Society: Series B* 34 (2): 187–220. <https://doi.org/10.1111/j.2517-6161.1972.tb00899.x>.

Dalum, Bent, Keld Laursen, and Gert Villumsen. 1998. “Structural Change in OECD Export Specialisation Patterns: De-Specialisation and ‘Stickiness’.” *International Review of Applied Economics* 12 (3): 447–67.

Du Bois, Cindy, and Bruno Heyndels. 2012. “Revealed Comparative Advantage and Specialization in Athletics.” In *Zur Ökonomik von Spitzenleistungen Im Internationalen Sport*, edited by Martin-Peter Büch, Wolfgang Maennig, and Hans-Jürgen Schulke, vol. 3. Edition HWWI. Hamburg University Press.

Fourie, Johan, and Krige Siebrits. forthcoming. “Invisible Handedness: The Myth of Left–Right Batting Partnerships.” Unpublished manuscript. Forthcoming forthcoming.

Georgievski, Bojan, and Lasha Labadze. 2020. “Success Factors and Revealed Comparative Advantage in the NBA.” *Journal of Physical Education and Sport* 20 (6): 3420–27. <https://doi.org/10.7752/jpes.2020.06462>.

Gregory-Smith, Ian, David Paton, and Abhinav Sacheti. 2019. “The Economics of Cricket.” In *The SAGE Handbook of Sports Economics*, edited by Paul Downward, Bernd Frick, Brad R. Humphreys, Tim Pawlowski, Jane E. Ruseski, and Brian P. Soebbing. SAGE Publications.

Holm, Sture. 1979. “A Simple Sequentially Rejective Multiple Test Procedure.” *Scandinavian Journal of Statistics* 6 (2): 65–70.

Kahn, Lawrence M. 2000. “The Sports Business as a Labor Market Laboratory.” *Journal of Economic Perspectives* 14 (3): 75–94.

Lazear, Edward P. 2004. “Balanced Skills and Entrepreneurship.” *American Economic Review: Papers & Proceedings* 94 (2): 208–11.

Lise, Jeremy, and Fabien Postel-Vinay. 2020. “Multidimensional Skills, Sorting, and Human Capital Accumulation.” *American Economic Review* 110 (8): 2328–76.

Orchard, John W., Craig Ranson, Benita Olivier, et al. 2016. “International Consensus Statement on Injury Surveillance in Cricket: A 2016 Update.” *British Journal of Sports Medicine* 50 (20): 1245–51.

Palacios-Huerta, Ignacio. 2025. “The Beautiful Dataset.” *Journal of Economic Literature* 63 (4): 1363–423. <https://doi.org/10.1257/jel.20241616>.

Perera, Harsha, Jack Davis, and Tim B. Swartz. 2016. “Optimal Lineups in Twenty20 Cricket.” *Journal of Statistical Computation and Simulation* 86 (14): 2888–900.

Pustejovsky, James E., and Elizabeth Tipton. 2018. “Small-Sample Methods for Cluster-Robust Variance Estimation and Hypothesis Testing in Fixed Effects Models.” *Journal of Business & Economic Statistics* 36 (4): 672–83. <https://doi.org/10.1080/07350015.2016.1247004>.

Sadekar, Onkar, Sandeep Chowdhary, M. S. Santhanam, and Federico Battiston. 2024. “Individual and Team Performance in Cricket.” *Royal Society Open Science* 11: 240809.

Saikia, Hemanta, and Dibyojyoti Bhattacharjee. 2011. “On Classification of All-Rounders of the Indian Premier League (IPL): A Bayesian Approach.” *Vikalpa: The Journal for Decision Makers* 36 (4): 51–66.

Tcha, Moonjoong, and Vitaly Pershin. 2003. “Reconsidering Performance at the Summer Olympics and Revealed Comparative Advantage.” *Journal of Sports Economics* 4 (3): 216–39.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: I thank Ric Finlay and Jim Palfreyman for access to the DAFT (Data Analysis For cricket Tragics) scorecard database, and refine.ink for feedback on an earlier draft. The research received no external funding and I report no conflict of interest. This paper was created with the help of Anthropic’s Claude Code, OpenAI’s Codex and Google’s Gemini, which were used to write and check the R code and to draft and edit the text; I reviewed all output and take full responsibility for the content. Cite this paper as: Fourie, Johan. 2026. “Identifying all-rounders in cricket.” Working Paper, Department of Economics, Stellenbosch University.

[^3]: I obtained the scorecards in machine-readable form under a research licence from Ric Finlay (TASTATS, Tasmania) and Jim Palfreyman, the owners of the DAFT (Data Analysis For cricket Tragics) database. The licence does not permit redistribution of the scorecard files. Other researchers can acquire the same data by subscription from the owners, who can be contacted through <https://www.tastats.com.au>.
