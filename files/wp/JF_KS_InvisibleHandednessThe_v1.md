---
abstract: |
  Cricket’s conventional wisdom holds that left–right batting partnerships disrupt bowlers by forcing constant line-and-length adjustments. We test this claim with ball-by-ball data on all men’s international cricket: 96,000 partnerships and 3.4 million deliveries across Tests, ODIs and T20Is. Controlling for batsman quality and match $\times$ innings fixed effects, the mixed-hand premium in partnership runs is a precisely estimated zero in every format. Scoring is lower on deliveries that follow a change of strike – a penalty borne by the batting side – but this association does not vary with hand composition. An Oaxaca–Blinder decomposition attributes the raw premium largely to observable differences in batsman quality and batting position. T20I quantile regressions return positive effects, but cannot accommodate the fixed effects that identify the null. Apparent diversity benefits in team production can arise from composition rather than complementarity.
author:
- Johan Fourie[^1]
- Krige Siebrits[^2]
bibliography: references.bib
reference-section-title: References
title: "Invisible Handedness: The Myth of Left–Right Batting Partnerships[^3]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_KS_InvisibleHandednessThe_v1.pdf.


**Keywords:** cricket; batting partnerships; handedness; team production; sports economics

# Introduction

Few beliefs in cricket are repeated more often than the claim that left–right batting partnerships unsettle bowlers. When a left-hander joins a right-hander at the crease, the argument goes, every change of strike forces the bowler to adjust line, length and field placement – an adjustment that disrupts rhythm and concedes runs.

The belief shapes selection at the highest levels. India’s assistant coach Ryan ten Doeschate recently explained that maintaining a left–right combination throughout the batting order “is a big part of how \[the head coach\] likes the set-up … we do believe that it’s a big part of strategy in these games.”[^4] Former South Africa captain Graeme Smith recalled that “bowling to the two of us \[Smith and his right-handed opening partner Herschelle Gibbs\] in a partnership was sometimes very difficult because bowlers had to adapt … to a left-hand-right-hand combination.”[^5] Cricket writer Bharath Ramaraj recently praised Australia’s opening pair as “a left-hand-right-hand combination” in which “both have different strengths, making it tougher for the opponent”, treating the handedness advantage as self-evident.[^6] The belief has critics. When India demoted the in-form Sarfaraz Khan to No. 8 to preserve a left–right order during the 2024 home Test series against New Zealand, commentator Sanjay Manjrekar objected: “A guy in form … pushed back in the order to keep left & right combination?? Makes no sense.”[^7]

Despite the ubiquity of this belief, the empirical evidence is remarkably thin. Prior descriptive analyses – most notably Brooks et al. (2004) and Date (2015, 2020) – report trivially small raw differences in average partnership scores and acknowledge the absence of quality controls. The fundamental identification problem is straightforward: batting partnerships are not randomly assigned. Left-handed batsmen are scarce at the international level, and those who succeed may systematically differ in quality from their right-handed counterparts. A mixed-hand partnership necessarily includes a left-hander, so any observed “advantage” could simply reflect left-hander selection rather than the disruption mechanism.

This paper provides the first properly controlled econometric test of the left–right partnership hypothesis. We exploit comprehensive ball-by-ball data from Cricsheet.org covering all men’s international cricket across Tests, One-Day Internationals (ODIs) and Twenty20 Internationals (T20Is) – 96,686 partnerships and approximately 3.4 million deliveries from ball-by-ball records covering 2001–2026. For each partnership, we observe both batsmen’s pre-match career statistics, enabling us to control for individual quality. Our preferred specification includes match $\times$ innings fixed effects, which absorb all match- and innings-level confounds: pitch conditions, weather, bowling attack quality and match situation at the innings level.

Our main findings are as follows. First, once batsman quality and match $\times$ innings conditions are controlled, mixed-hand partnerships score no more than same-hand partnerships in any format. The estimates are precise enough to rule out an advantage of more than about one run, on mean partnership scores of 20 to 32. Permutation inference, which reshuffles hand composition within match $\times$ innings cells, supports the null in all three formats.

Second, ball-level tests directly examine the switching-cost channel. If mixed-hand partnerships benefit from bowler disruption, the advantage should appear on deliveries that follow a change of strike. Across 3.4 million deliveries, scoring is lower on deliveries that follow a change of strike in every format – a conditional association, since strike changes follow odd runs, over boundaries and wickets rather than arriving at random. This penalty probably reflects the incoming batsman needing time to settle rather than the bowler being disrupted, because it applies with equal force whether the two batsmen share a hand or not: the interaction between mixed-hand composition and strike rotation – the precise mechanism the conventional wisdom implies – is zero in every format, and its estimated moderation by bowler type or bowling arm does not survive correction for the number of subgroups tested.

Third, we investigate why the raw premium exists. An Oaxaca–Blinder decomposition shows that most or all of the raw gap between mixed-hand and same-hand partnerships is explained by observable endowments – the higher pre-match averages of left-handed batsmen and the more favourable batting positions that mixed-hand partnerships occupy. The apparent diversity benefit is a composition effect.

Fourth, one apparent exception requires qualification. In T20Is, quantile regressions return a positive effect of roughly half a run to one run between the 25th and 75th percentiles of the partnership-runs distribution. Quantile regression cannot accommodate our match $\times$ innings fixed effects, however, so these estimates use covariate controls alone. The same control set yields a positive and significant *mean* effect in T20Is of 0.770, compared with 0.186 when the fixed effects are included, and the quantile estimates fall within this uncontrolled interval. Demeaning within match $\times$ innings cells removes their significance. We therefore interpret the T20I pattern as most probably reflecting the innings-level variation that the fixed effects remove elsewhere – whether quality composition or selection into favourable circumstances – and not as evidence of a distributional mechanism.

This paper contributes to four literatures. In sports economics, we follow Chiappori et al. (2002) and Walker and Wooders (2001) in subjecting a widely held strategic belief to rigorous testing; where their data supported the theory they examined, ours do not support the belief we examine. In the economics of team production and diversity (Lazear 1999; Hong and Page 2004; Hjort 2014), we provide a clean laboratory in which an apparent diversity benefit disappears once composition is properly controlled. In the literature on laterality in sport (Goldstein and Young 1996; Loffing et al. 2012), we show that the well-documented individual advantage of left-handers does not extend to a pairwise advantage from mixing hands. In cricket analytics, we conduct the largest study of batting partnerships to date, with transparent methods and publicly available data.

The remainder of this paper proceeds as follows. Section [2](#sec:background) describes how cricket batting works and derives testable predictions from the switching-cost hypothesis. Section [3](#sec:data) presents the data and measurement. Section [4](#sec:strategy) outlines our empirical strategy. Section [5](#sec:results) reports the main results. Section [6](#sec:robustness) presents robustness checks and heterogeneity analysis. Section [7](#sec:discussion) discusses implications. Section [8](#sec:conclusion) concludes.

# Background and Theory

## How Cricket Batting Works

Cricket is a bat-and-ball sport played between two teams of eleven players. One team bats while the other bowls and fields. The batting team sends two batsmen to the pitch simultaneously: the *striker*, who faces the bowler, and the *non-striker*, who stands at the opposite end. The two batsmen remain together until one is dismissed (a “wicket” falls), at which point a new batsman replaces the dismissed player. The pair of batsmen currently at the crease constitutes a “partnership.”

The geometric relationship between a bowler and the striker is central to the switching-cost hypothesis. A right-handed bowler bowling to a right-handed batsman targets the “off stump” – the stump furthest from the batsman’s body – typically bowling from over the wicket. When a left-handed batsman faces the same bowler, the off stump switches to the opposite side of the pitch, requiring the bowler to adjust the direction, length and sometimes pace of delivery. The field placement must also be reconfigured. Of course, bowlers adjust to any change of striker – each batsman has a different stance, trigger movement and preferred shot selection – but the handedness switch involves a more fundamental geometric reconfiguration: the target corridor shifts to the opposite side of the pitch, rather than merely requiring fine-tuning within the same corridor. This adjustment is the source of the hypothesized switching cost.

Strike alternation occurs in two ways. First, when the batsmen complete an odd number of runs (1, 3, or 5), the striker and non-striker switch ends, and the other batsman faces the next delivery. Second, at the end of each over (a set of six legal deliveries), the bowling switches to the opposite end of the pitch, so the batsman at the other end takes strike – unless the batsmen crossed on an odd number of runs off the over’s final delivery, in which case the same batsman retains strike. Our empirical strike-change indicator is defined from the identity of the actual striker on consecutive deliveries, so it records only genuine changes. In a mixed-hand partnership, each such alternation confronts the bowler with a batsman of opposite handedness. In a same-hand partnership, the adjustment is smaller.

The three formats of international cricket differ in ways that matter for the switching-cost mechanism. Test matches allow unlimited overs and are played over up to five days; scoring is relatively cautious and partnerships are often long, involving frequent strike rotation. One-Day Internationals (ODIs) are limited to 50 overs per side, with an increasing emphasis on faster run-scoring. T20 Internationals, limited to 20 overs, prioritise aggressive stroke-making and produce the most frequent strike changes per over. If the switching-cost mechanism operates, we might expect its effects to be strongest in T20Is, where strike rotates most frequently.

## The Switching-Cost Hypothesis

We translate the conventional wisdom into testable predictions. The switching-cost literature (Klemperer 1987, 1995) and the theory of complementary inputs (Milgrom and Roberts 1990) motivate, by analogy, a framework for thinking about hand diversity in batting partnerships. We do not claim that this framework constitutes a formal model; rather, it translates the conventional wisdom into falsifiable predictions.

Let $f(q_1, q_2, h_1, h_2, S)$ denote the expected runs from a partnership between batsmen of qualities $q_1$ and $q_2$, handedness $h_1$ and $h_2$ (each $\in \{L, R\}$) and with strike-rotation frequency $S$. The switching-cost hypothesis asserts that hand diversity and strike rotation interact positively, a testable restatement of the conventional wisdom:

$$
\begin{equation}
f(q_1, q_2, L, R, S) - f(q_1, q_2, h, h, S) > 0 \quad \text{for } S > 0 \text{ and } h \in \{L, R\}
\label{eq:supermod}
\end{equation}
$$

That is, holding batsman quality fixed, a mixed-hand pair should outscore a same-hand pair of *either* type – the comparison relevant to the pooled same-hand baseline in our main specification, and one we also test against the LL and RR categories separately – and the premium should increase with strike-rotation frequency: $\partial[f(L,R,S) - f(h,h,S)]/\partial S > 0$. This yields four testable predictions, motivated by analogy to the switching-costs literature rather than derived from a formal model:

P1 (Complementarity):  
Conditional on batsman quality, mixed-hand partnerships score more than same-hand partnerships.

P2 (Mechanism):  
The advantage concentrates after changes of strike, when the bowler must adjust to a batsman of opposite hand.

P3 (Bowler experience):  
The mixed-hand premium should be larger against bowlers with less experience facing left-handers, since such bowlers face higher adjustment costs (Klemperer 1987).[^8]

P4 (Format heterogeneity):  
The effect is larger in formats with more frequent strike rotation and at batting positions where rotation is more common.

An alternative explanation for any observed mixed-hand premium is *left-hander selection*. Left-handed batsmen constitute roughly 25–30% of international cricket rosters but may be positively selected on ability if left-handedness confers a direct advantage through the negative frequency-dependent mechanism documented by Goldstein and Young (1996) and Loffing et al. (2012). In this case, mixed-hand partnerships would outperform right-right partnerships not because of complementarity but because they contain a (selected) left-hander. The empirical challenge is distinguishing complementarity from composition.

## Related Literature

*Laterality in sport.* Left-handers are overrepresented in interactive sports including boxing, fencing, tennis, baseball and cricket (Goldstein and Young 1996; Raymond et al. 1996; Loffing et al. 2012). The dominant explanation is negative frequency dependence: opponents have less practice against left-handers (Hagemann 2009). In cricket, Brooks et al. (2004) document a small raw advantage for left-handed batsmen but do not study partnerships.

*Cricket analytics.* Quantitative cricket research has expanded with ball-by-ball data availability. Scarf et al. (2011) analyse optimal batting orders, while Date (2015) and Date (2020) examine hand-combination effects descriptively, finding negligible raw differences. Our contribution is to move beyond description to causal inference.

*Team production and diversity.* Lazear (1999) models the costs and benefits of workforce diversity. Hong and Page (2004) demonstrate that diversity can improve group problem-solving. Hjort (2014) shows that ethnic diversity reduces productivity in Kenyan flower farms, illustrating how diversity can affect team output through channels other than complementarity – a distinction between composition and complementarity that is central to our analysis. We contribute a setting in which the diversity mechanism is precisely specified (bowler switching costs) and testable at the delivery level.

*Testing beliefs in sport.* Chiappori et al. (2002) test mixed-strategy equilibrium predictions in soccer penalty kicks and find broad consistency. Walker and Wooders (2001) test minimax play at Wimbledon. We adopt a similar approach – testing a pervasive strategic belief – but find the belief unsupported, making our paper a “well-powered null result” contribution in the spirit of these studies.

# Data and Measurement

## Data Source

We use ball-by-ball match data from Cricsheet (Rushe 2026), a freely available and widely used source for cricket analytics. The database provides JSON files for every men’s international match across all three formats. We supplement match data with player metadata from the `cricketdata` R package (Hyndman et al. 2025), which provides batting hand for each player via the player’s Cricinfo profile.

## Partnership Construction

We reconstruct batting partnerships from the delivery-by-delivery record using the following algorithm, which we state precisely so that the construction can be replicated. A partnership is the unordered pair of batsmen at the crease, tracked on every delivery; which of the two is on strike is irrelevant to its identity. A new partnership begins at the start of an innings or whenever the pair changes. A partnership ends in one of three ways. (i) A wicket: any dismissal other than the three retirement codes, including run-outs – which can occur on illegal deliveries – terminates the partnership, and the runs scored on the terminating delivery accrue to it. (ii) A retirement or substitution: if the pair changes without a recorded dismissal (retired hurt, retired not out, retired out), the partnership ends and is recorded as a retirement, which does not count as a wicket. (iii) The end of the innings (declaration, all out, target achieved, or overs completed): the unfinished partnership is recorded as innings-ended.

For each partnership, we record total runs scored (including all extras – runs not credited to the batsman, such as wides, no-balls, byes and leg-byes), balls faced (legal deliveries only, excluding wides and no-balls), the identities and batting hands of both batsmen and the match situation at the start of the partnership. We track the reason for partnership termination to identify censored observations. All partnerships enter the main regression sample regardless of how they end. Partnerships that end without a wicket (declarations, successful chases, overs completed) are right-censored only in the survival analysis (Section [5.5](#sec:survival)).

Super overs are excluded. Partnerships involving batsmen with unknown hand are dropped. We classify each partnership as LL (both left-handed), LR (one of each), or RR (both right-handed).

## Career Statistics

For each batsman in each match, we compute format-specific career statistics from all *prior* matches: batting average (runs per dismissal), strike rate (runs per 100 balls) and number of matches played. These pre-match statistics serve as our quality controls and reflect international experience only; domestic first-class records are not available in our dataset. Because the ball-by-ball record begins in 2001, “all prior matches” means all prior matches within the coverage window: players already established before 2001 enter with truncated histories, and their early-window quality controls understate accumulated experience. Online Appendix Table B13, panel (v), shows that restricting the sample to matches from 2006 onward, by which point most observed careers are initialised in-sample, leaves the results unchanged. To the extent that domestic experience shapes ability, our pre-match averages are noisier quality measures for players early in their international careers. Partnerships in which either batsman is a debutant (zero prior matches) are excluded from the main sample (approximately 7–11% of partnerships, varying by format) because their quality is unobserved; we include them with a debutant indicator in robustness checks (Online Appendix Table B13).

For the ball-level analysis, we similarly compute pre-match bowling statistics: bowling average, economy rate and the fraction of deliveries bowled to left-handers (measuring the bowler’s experience with handedness adjustment).

## Sample Description

Table [1](#tab:sample) presents the sample composition. The main analysis sample comprises 96,686 partnerships: 26,140 in Tests, 35,539 in ODIs and 35,007 in T20Is. Mixed-hand (LR) partnerships are the largest group in Tests (46%), while right–right (RR) partnerships predominate in ODIs and T20Is. The higher-than-expected share of LR partnerships in Tests probably reflects deliberate batting-order management to maintain hand balance, especially among opening pairs. Left–left (LL) partnerships are the smallest group (5–11%).

| Format | Hands |      N | Mean runs |   SD | Mean balls | Mean quality |
|:-------|:------|-------:|----------:|-----:|-----------:|-------------:|
| ODIs   | LL    |  2,941 |      30.9 | 35.6 |       35.3 |         31.1 |
| ODIs   | LR    | 15,780 |      30.7 | 35.4 |       34.9 |         31.1 |
| ODIs   | RR    | 16,818 |      28.6 | 33.2 |       33.1 |         29.2 |
| T20Is  | LL    |  1,750 |      21.5 | 24.4 |       16.1 |         23.4 |
| T20Is  | LR    | 13,037 |      21.9 | 24.4 |       16.7 |         22.8 |
| T20Is  | RR    | 20,220 |      19.5 | 22.7 |       15.6 |         20.7 |
| Tests  | LL    |  2,885 |      33.4 | 41.1 |       60.8 |         36.5 |
| Tests  | LR    | 12,094 |      32.8 | 42.5 |       59.1 |         35.3 |
| Tests  | RR    | 11,161 |      31.4 | 41.5 |       57.9 |         33.2 |

Sample composition by format and hand combination

*Notes:*

Main analysis sample: both batsmen have known hand and at least one prior match. Quality is the average of both batsmen’s pre-match batting averages.

Raw mean runs per partnership show that LL partnerships score the highest in Tests (33.4) and ODIs (30.9), with LR partnerships scoring slightly higher than LL in T20Is (21.9 vs 21.5). RR partnerships score the lowest across all formats. The near-equivalence of LL and LR in T20Is – both well above RR – is consistent with left-hander quality selection, where the marginal benefit of a second left-hander is small. These raw comparisons cannot themselves test P1, because the groups differ in observable quality (Table [1](#tab:sample)): an LL pair contains two left-handers where an LR pair contains one, so a genuine complementarity could coexist with an LL raw mean above LR. The orderings are what selection would produce; whether anything remains for complementarity is the job of the conditional analysis that follows.

Table [\[tab:summary\]](#tab:summary) reports summary statistics for key variables. Mean pre-match batting averages are 34.6 (Tests), 30.2 (ODIs) and 21.6 (T20Is), with considerable variation. Partnerships face an average of 59 balls in Tests, 34 in ODIs and 16 in T20Is.

# Empirical Strategy

## Partnership-Level Specification

Our main estimating equation is:
$$
\begin{equation}
  \text{Runs}_{p,m,i} = \beta \cdot \text{MixedHand}_{p,m,i} + \mathbf{X}'_{p,m,i}\gamma + \alpha_{m,i} + \varepsilon_{p,m,i}
  \label{eq:main}
\end{equation}
$$

where $\text{Runs}_{p,m,i}$ is total runs scored in partnership $p$ during innings $i$ of match $m$.[^9] $\text{MixedHand}_{p,m,i}$ is an indicator for a left–right pair; $\mathbf{X}_{p,m,i}$ includes the maximum and minimum of both batsmen’s pre-match averages (to capture the level and spread of partnership quality), combined experience, partnership number dummies and runs and wickets at the start of the partnership;[^10] $\alpha_{m,i}$ represents match $\times$ innings fixed effects; and $\varepsilon_{p,m,i}$ is the error term. Standard errors are clustered at the match level in the baseline specification. Multiway clustering on match and batsman identifiers yields similar standard errors (Online Appendix Table B16).

The coefficient $\beta$ captures the causal effect of mixed-hand composition on partnership runs, under the identifying assumption that hand composition is uncorrelated with unobserved partnership-level determinants of success, conditional on batsman quality, match-situation controls and match $\times$ innings fixed effects. The match $\times$ innings fixed effects absorb all factors common to an innings of a match: pitch deterioration, weather, bowling attack quality, team strategy and innings-specific match situations.

The main threat to identification is batting-order endogeneity: coaches actively manage left–right sequencing in the batting order, potentially creating non-random assignment of hand composition across partnerships. The direction of the resulting bias is ambiguous. On one hand, if coaches deploy mixed-hand pairs in tactically favourable situations (e.g., against weaker bowling attacks), the bias is upward, making the null finding conservative. On the other hand, if coaches defensively slot a left-hander into the order after a cluster of wickets to “reset” or to disrupt an in-form bowler, the LR indicator would be correlated with difficult match situations, biasing the coefficient downward. The direction depends on whether the dominant selection channel is positive (favourable deployment) or negative (defensive deployment). Because the direction is ambiguous, the null result cannot be interpreted as a conservative bound in either direction. We address residual selection concerns through Oster (2019) bounds (Table [5](#tab:oster)), an AKM-style specification with individual batsman fixed effects (Online Appendix Table B14) and a selective assignment test (Online Appendix Table B1). The assignment test examines whether pre-partnership match conditions predict hand composition; apart from combined experience in all formats and average partnership quality in Tests, both of which are already controlled in the main specification, they do not. A within-pair quality gap test (Online Appendix Table B2) checks whether the quality differential between batsmen in mixed-hand partnerships differs systematically from that in same-hand partnerships.

The scope for deliberate selection also differs across the batting order, in two opposing ways. The opening pair is named before the match, so its hand composition is a deliberate choice and can embody any belief the team holds about left–right combinations. The hand composition of later partnerships is much harder to engineer: which pair ends up together depends on which batsman is dismissed first, something neither captain can predict. On this logic, deliberate selection is strongest for the opening partnership, while later partnerships are closer to quasi-random. A complementary consideration is that the opening pair is fixed before any match-specific information arrives, so its composition cannot respond to within-match tactics. At grounds whose pitches behave consistently from match to match, teams can anticipate some of what the innings will demand and pick the opening pair accordingly. The match $\times$ innings fixed effects hold the innings-level conditions themselves fixed, but they do not remove the possibility that hand composition responds to those anticipated conditions, which is one reason we do not rest the analysis on the opening subsample alone. We therefore estimate the main specification separately for opening partnerships (Online Appendix Table B3) and for all non-opening partnerships (Online Appendix Table B18). Neither subsample shows a significant mixed-hand effect at the 5% level in any format; the one marginal estimate, for T20I opening pairs, fits the T20I pattern discussed in Section [6.4](#sec:qte).

## Ball-Level Mechanism Tests

To directly test the switching-cost mechanism (P2), we estimate:
$$
\begin{equation}
  \text{runs}_{b} = \gamma_1 \cdot \text{LR}_{b} + \gamma_2 \cdot \text{StrikeChanged}_{b} + \gamma_3 \cdot (\text{LR} \times \text{StrikeChanged})_{b} + \mathbf{Z}'_{b}\delta + \alpha_{m,i} + \alpha_{\text{bowler}} + \epsilon_{b}
  \label{eq:ball}
\end{equation}
$$

where $\text{runs}_b$ is runs scored on delivery $b$; $\text{LR}_b$ indicates that the current striker and non-striker have opposite hands; $\text{StrikeChanged}_b$ indicates that the striker is different from the previous delivery; $\mathbf{Z}_b$ includes striker and non-striker pre-match averages and strike rates, the over number, partnership ball number and cumulative innings wickets; and we include both match $\times$ innings and bowler fixed effects. Standard errors are two-way clustered on match and bowler.

The coefficient of interest is $\gamma_3$: a positive $\gamma_3$ means that runs increase more after a strike change in LR partnerships than in same-hand partnerships, confirming the switching-cost channel. The coefficient $\gamma_2$ captures the universal effect of strike rotation regardless of hand composition.

## Instrumental Variables

We construct a squad-composition instrument to address potential endogeneity. For each batting team in each match, we observe the number of left-handed ($n_L$) and right-handed ($n_R$) batsmen in the playing XI (excluding pure bowlers). If partnerships were formed by random pairing from the squad, the probability of a mixed-hand partnership is:
$$
\begin{equation}
  Z_{t,m} = \Pr(\text{LR}) = \frac{2 \cdot n_L \cdot n_R}{n \cdot (n-1)}
  \label{eq:iv}
\end{equation}
$$
where $n = n_L + n_R$. This instrument exploits variation in squad composition across matches and teams: squads with more balanced left–right composition mechanically produce more mixed-hand partnerships.

The exclusion restriction requires that squad composition affects partnership runs only through hand composition, conditional on individual quality controls and match fixed effects. The instrument varies at the match $\times$ team level but not within an innings, which creates tension with match $\times$ innings fixed effects: under finer fixed effects, the instrument loses identifying variation. We therefore report IV results with match fixed effects as the primary IV specification and note the comparison with the preferred match $\times$ innings FE OLS results.

## Robustness Approaches

We complement the main analysis with several robustness procedures. *Permutation inference* (10,000 Monte Carlo reshuffles of hand composition within match $\times$ innings cells) provides $p$-values that do not rely on the distributional assumptions underlying asymptotic inference, under an assumed within-innings exchangeability of hand labels. *Oster (2019) bounds* assess the sensitivity of our estimates to selection on unobservables. *Multiple hypothesis testing* corrections (Benjamini–Hochberg) account for testing the same hypothesis across formats. *Quantile treatment effects* assess whether mixed-hand composition shifts the distribution of outcomes rather than the mean. *Survival analysis* (Cox proportional hazards, Kaplan–Meier curves) examines partnership duration.

# Results

## Descriptive Evidence

Figure [1](#fig:means) displays mean partnership runs by hand combination and format. In Tests and ODIs, LL partnerships score the highest, followed by LR, with RR partnerships scoring the lowest; in T20Is the LR mean exceeds the LL mean by 0.4 runs (21.9 against 21.5), with RR again lowest. Where the LR mean exceeds the LL mean, it does so by 0.4 runs on a mean of approximately 22, whereas both exceed the RR mean by 2.0 to 2.4 runs. The pattern is consistent with left-hander selection: the more left-handers in a partnership, the higher the average score, because left-handers at the international level have higher average batting ability. These unconditional means cannot settle the complementarity question, because the groups differ in quality; that requires the conditional estimates below.

*[Figure not reproduced here — see JF_KS_InvisibleHandednessThe_v1.pdf]*
Mean partnership runs by hand combination and format. Error bars show 95% confidence intervals. The LL and LR means both exceed the RR mean in every format. The LL mean exceeds the LR mean in Tests and ODIs and is 0.4 runs below it in T20Is. This pattern is consistent with left-hander quality selection. Because the plotted means are unconditional and the groups differ in player quality, the ordering cannot by itself distinguish selection from complementarity; the conditional tests in Section 5 make that distinction.

Figure [2](#fig:density) shows the full distribution of partnership runs by hand combination. The densities are close to indistinguishable across hand types within each format. Visual inspection is not a formal test of distributional equality, and the T20I quantile estimates in Section [6.4](#sec:qte) report differences at the interquartile range that are not apparent in these densities.

*[Figure not reproduced here — see JF_KS_InvisibleHandednessThe_v1.pdf]*
Density of partnership runs by hand combination and format. Distributions are essentially overlapping, indicating no systematic difference in scoring patterns.

## Main Regressions: P1 Rejected

Table [2](#tab:main) presents the main regression results. For each format, we report both OLS with controls and our preferred specification with match $\times$ innings fixed effects. In Tests and ODIs, the coefficient on mixed hand is economically and statistically insignificant in both specifications. In T20Is, the OLS coefficient is positive and significant (0.76 runs), but it falls to a statistically insignificant 0.19 runs once match $\times$ innings fixed effects are added.

|  | Tests OLS | Tests FE | ODIs OLS | ODIs FE | T20Is OLS | T20Is FE |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|
| Mixed hand (LR) | −0.044 | −0.041 | 0.287 | −0.103 | 0.758\*\*\* | 0.186 |
|  | (0.507) | (0.506) | (0.357) | (0.348) | (0.248) | (0.256) |
| Max pre-match average | 0.082\*\*\* | 0.048\*\* | 0.071\*\*\* | 0.037\*\* | 0.105\*\*\* | 0.031\*\* |
|  | (0.021) | (0.023) | (0.015) | (0.017) | (0.012) | (0.013) |
| Min pre-match average | 0.313\*\*\* | 0.166\*\*\* | 0.275\*\*\* | 0.025 | 0.193\*\*\* | 0.013 |
|  | (0.031) | (0.032) | (0.024) | (0.025) | (0.022) | (0.022) |
| Combined experience | 0.006 | 0.015\* | 0.029\*\*\* | 0.014\*\*\* | 0.038\*\*\* | 0.023\*\*\* |
|  | (0.007) | (0.009) | (0.003) | (0.004) | (0.004) | (0.007) |
| Num.Obs. | 26077 | 26077 | 35456 | 35456 | 34788 | 34788 |
| R2 | 0.070 | 0.355 | 0.082 | 0.413 | 0.082 | 0.453 |
| R2 Within |  | 0.202 |  | 0.277 |  | 0.282 |
| Match $\times$ innings FE |  | X |  | X |  | X |
| \* p $<$ 0.1, \*\* p $<$ 0.05, \*\*\* p $<$ 0.01 |  |  |  |  |  |  |
| Standard errors clustered at match level in parentheses. |  |  |  |  |  |  |
| All specifications include partnership number and match-situation controls; |  |  |  |  |  |  |
| OLS columns additionally include innings indicators. |  |  |  |  |  |  |
| OLS and FE columns are estimated on the identical sample. |  |  |  |  |  |  |
| FE columns include match $\times$ innings fixed effects. |  |  |  |  |  |  |

Effect of mixed-hand partnerships on runs scored

|  | Tests | ODIs | T20Is |
|:---|:--:|:--:|:--:|
| LR at crease | 0.009\*\*\* | 0.001 | −0.005 |
|  | (0.004) | (0.004) | (0.008) |
| Strike changed | −0.010\*\*\* | −0.041\*\*\* | −0.076\*\*\* |
|  | (0.003) | (0.003) | (0.005) |
| LR $\times$ Strike changed | −0.002 | 0.001 | 0.002 |
|  | (0.004) | (0.005) | (0.008) |
| Striker pre-match avg. | −0.000\*\*\* | −0.002\*\*\* | −0.003\*\*\* |
|  | (0.000) | (0.000) | (0.000) |
| Striker pre-match SR | 0.006\*\*\* | 0.004\*\*\* | 0.003\*\*\* |
|  | (0.000) | (0.000) | (0.000) |
| Non-striker pre-match avg. | −0.001\*\*\* | −0.003\*\*\* | −0.003\*\*\* |
|  | (0.000) | (0.000) | (0.000) |
| Num.Obs. | 1549080 | 1244028 | 584504 |
| R2 | 0.016 | 0.039 | 0.060 |
| R2 Within | 0.004 | 0.016 | 0.015 |
| Match $\times$ innings FE | X | X | X |
| FE: bowler | X | X | X |
| \* p $<$ 0.1, \*\* p $<$ 0.05, \*\*\* p $<$ 0.01 |  |  |  |
| Two-way clustered standard errors (match, bowler) in parentheses. |  |  |  |
| All specifications include match $\times$ innings and bowler fixed effects. |  |  |  |

Ball-level mechanism: runs per delivery

The T20I attenuation is consistent with selection into favourable circumstances. Batting orders in T20 cricket are far more fluid than in the longer formats: teams reshuffle mid-innings in response to the match situation, the bowling on offer and perceived match-ups. If mixed-hand partnerships in T20Is form disproportionately in circumstances that favour scoring, the OLS coefficient will overstate any true effect, and adding match $\times$ innings fixed effects will move it toward zero – the pattern we observe. In Tests and ODIs, where batting orders are largely fixed in advance, the OLS and fixed-effects estimates are similar. We read this contrast as suggestive rather than conclusive, for two reasons. The attenuation establishes that the positive T20I association depends on between-innings variation; it does not by itself distinguish tactical selection from other innings-level confounding, and mid-innings reshuffling in particular varies *within* the fixed-effect cell, so the fixed effects cannot absorb it. The tactical account is one possible explanation, not confounding removed by the design.

The preferred estimates are precisely estimated zeros. The minimum effect our design can detect at 80% power is 1.42 runs in Tests, 0.98 in ODIs and 0.72 in T20Is – between 3 and 4.5 per cent of mean partnership runs in each format (Online Appendix Table B9). The coaching claims quoted in the introduction attach no number to the advantage, so we cannot test “the effect coaches have in mind”; what the design establishes is that any advantage above roughly one run per partnership would have been detected with high probability. We also test equivalence directly: two one-sided tests against a margin of $\pm 1$ run – about 3 to 5 per cent of mean partnership runs, and a margin below which hand-based selection could not plausibly outweigh a quality sacrifice – reject non-equivalence in every format ($p = 0.029$ in Tests, $0.005$ in ODIs, $<0.001$ in T20Is; Online Appendix Table B9), and the conclusion is unchanged at $\pm 1.5$ runs. The data do not support P1.

To address the concern that pooling LL and RR as the baseline obscures coaching-relevant comparisons, we also estimate a three-category specification with LL and LR as separate indicators against an RR baseline. In the preferred match $\times$ innings FE specification, neither LL nor LR differs from RR at the 5% level in any format (the Tests LL coefficient, $-1.66$, is significant only at the 10% level), and the LR point estimate exceeds the LL point estimate only in Tests, where both are negative. A significant LR advantage over both same-hand categories, conditional on quality, would have been positive evidence of complementarity; no such advantage appears. The pattern is what composition alone predicts, though we note that because an LL pair contains two left-handers, even the conditional LR–LL comparison bounds rather than isolates any complementarity effect.

The quality controls behave as expected: partnership runs rise with both batsmen’s pre-match averages, most steeply in Tests, and with combined experience in every format. In the limited-overs formats the match $\times$ innings fixed effects absorb much of the quality variation. The remaining control variables (partnership number dummies, runs and wickets at the start of the partnership) behave as expected and are available in the full regression output upon request.

Figure [3](#fig:coef) presents the key results visually as a coefficient plot. The point estimates cluster around zero, and the confidence intervals comfortably include it.

*[Figure not reproduced here — see JF_KS_InvisibleHandednessThe_v1.pdf]*
Coefficient plot: effect of mixed-hand composition on partnership runs across formats. Match $\times$ innings FE with clustered standard errors. All estimates are statistically indistinguishable from zero.

Table [4](#tab:oaxaca) presents the Oaxaca–Blinder decomposition (Oaxaca 1973; Blinder 1973) of the raw gap between mixed-hand and same-hand partnerships. Endowments (pre-match batting averages, experience and partnership situation) explain 130% of the raw gap in Tests, 87% in ODIs and 62% in T20Is. Pre-match batting averages alone account for 60%, 32% and 20% of the gap; most of the rest of the endowments component reflects partnership situation, because mixed-hand partnerships tend to form earlier in the batting order. The fact that the explained share exceeds 100% in Tests means that observable differences in quality and batting position more than account for the observed difference, consistent with the slightly negative point estimate in Table [2](#tab:main).

|              |     Tests      |   ODIs    |   T20Is   |
|:-------------|:--------------:|:---------:|:---------:|
| Raw Gap      |     −1.030     |  −1.745   |  −2.199   |
| Endowments   |     −1.340     |  −1.522   |  −1.366   |
|              |   \[130.1%\]   | \[87.2%\] | \[62.1%\] |
| Coefficients |     0.315      |  −0.179   |  −0.692   |
|              | \[$-$30.5%\] | \[10.2%\] | \[31.5%\] |
| Interaction  |     −0.005     |  −0.044   |  −0.141   |
|              |    \[0.5%\]    | \[2.5%\]  | \[6.4%\]  |

Oaxaca–Blinder decomposition of the mixed-hand gap in partnership runs

*Notes:* Threefold Oaxaca–Blinder decomposition of the raw gap (same-hand minus mixed-hand mean partnership runs). Percentages of the raw gap in brackets; the three components sum to the raw gap. Endowments capture differences in pre-match batting averages, combined experience and partnership situation.

|  | Tests | ODIs | T20Is |
|:---|:--:|:--:|:--:|
| $\hat{\beta}$ (uncontrolled) | 1.030 | 1.745 | 2.199 |
| $\tilde{R}^2$ (uncontrolled) | 0.000 | 0.001 | 0.002 |
| $\hat{\beta}$ (controlled) | −0.318 | 0.195 | 0.735 |
| $\tilde{R}^2$ (controlled) | 0.063 | 0.078 | 0.082 |
| $R_{\max}$ ($1.3 \times \tilde{R}^2$) | 0.082 | 0.101 | 0.106 |
| $\delta^*$ ($\beta \to 0$) | −0.783 | 0.417 | 1.632 |
| $\beta^*(\delta = 1)$ | −0.723 | −0.274 | 0.285 |
| Identified set | $[-0.723, -0.318]$ | $[-0.274, 0.195]$ | $[0.285, 0.735]$ |
| Set excludes zero at $\delta = 1$? | Yes | No | Yes |

Oster (2019) sensitivity bounds

*Notes:* $R_{\max} = 1.3 \times \tilde{R}^2$ following Oster (2019). $\delta^*$ is the value of proportional selection at which $\beta^*$ crosses zero on the linear path used for $\beta^*(\delta=1)$. Identified set: the interval between $\hat{\beta}_{\text{controlled}}$ and $\beta^*(\delta=1)$. All bounds are conditional on the stated calibration and remain below one run in absolute value; the Tests set is negative, the ODI set includes zero, the T20I set is positive.

## Ball-Level Mechanism: P2 Rejected

Table [3](#tab:mechanism) reports the ball-level mechanism regressions. These models include match $\times$ innings and bowler fixed effects, with standard errors two-way clustered on match and bowler. The sample sizes range from 584,504 (T20Is) to 1,549,080 (Tests) deliveries.

The coefficient on strike changed ($\gamma_2$) is negative and significant in every format: scoring is about a hundredth of a run per delivery lower after a change of strike in Tests, and almost eight times as much in T20Is, where scoring is fastest. We describe $\gamma_2$ as a conditional association rather than a causal effect, because strike changes follow selected events – odd runs, over boundaries, wickets – that our controls render comparable only in part. Note that the burden falls on the batting side: scoring drops, which is a gain to the bowler, not a cost. We therefore reserve the term *switching cost* for the bowler-side adjustment that the conventional wisdom posits, and refer to $\gamma_2$ as the strike-change penalty.

The interaction between LR and strike changed ($\gamma_3$) is the coefficient that would confirm the hand-specific mechanism. It is zero in every format: the estimate is five times smaller than the strike-change penalty in Tests and roughly forty times smaller in the two limited-overs formats, with confidence intervals that comfortably include zero. The penalty is universal. Bowlers concede less immediately after any change of striker, whether or not the incoming batsman has a different hand. Prediction P2 is rejected.

To sharpen the mechanism test, we decompose the strike-changed indicator into three components: within-over rotation (odd-run switches with the same bowler), over-boundary rotation (bowler changes) and post-wicket arrivals (new batsman). The switching-cost hypothesis predicts the cleanest effect on within-over rotation, where the bowler faces a different-handed striker mid-over. Online Appendix Table B15 shows that the LR interaction is null for all three components. Two caveats on this decomposition: the within-over category conditions on an endogenous odd-run event, so it identifies a post-switch association rather than an exogenous adaptation cost; and the post-wicket interaction classifies the new pair’s composition, not whether the incoming striker’s hand actually differs from the previous striker’s. The within-over component remains the cleanest available test of the hypothesised mechanism, and it is null in every format.

The direct effect of LR at crease ($\gamma_1$) is small and positive in Tests and zero in ODIs and T20Is, providing no consistent evidence of a general mixed-hand advantage at the delivery level.

We also test P3: that the mixed-hand effect should be larger against bowlers with less experience facing left-handers. Interacting LR $\times$ strike changed with bowler left-hander experience quartiles yields null triple interactions across all formats (Online Appendix Table B5). Using an absolute measure of left-hander experience (total deliveries bowled to left-handers) instead of the proportional measure yields identical results (Online Appendix Table B17). Bowlers with minimal left-hander experience show the same (null) differential switching cost as those with extensive experience. P3 is rejected.

Finally, P4 predicts that the mixed-hand effect is larger in formats where the strike rotates more often, which would place T20Is above ODIs above Tests. A joint test that all three format-specific effects equal zero gives $p = 0.892$, and the T20I effect is statistically indistinguishable from the Test effect ($p = 0.689$; Online Appendix Table B10). These are failures to reject rather than a formal rejection of the predicted ordering – the point estimates do place T20Is highest, and rejecting P4 outright would require a test of its inequality restrictions – but the estimates are individually and jointly indistinguishable from zero, so the data provide no support for P4. Pooling the formats requires all controls to be interacted with format, because mean partnership runs are approximately a third lower in T20Is than in Tests and a given pre-match average has a different interpretation in each format. Imposing a common quality gradient instead yields a large and highly significant format interaction from three estimates that are individually null.

## Instrumental Variables

We attempted to address residual endogeneity using the squad-composition instrument described in Equation [\[eq:iv\]](#eq:iv). The instrument varies only at the match–team level and is absorbed by match $\times$ innings fixed effects, so IV results are estimated under coarser match fixed effects. The 2SLS estimates are large and positive but probably reflect exclusion-restriction violations. Full IV results are reported in Online Appendix Table B4. We rely on the OLS match $\times$ innings FE specification as our preferred estimate and address residual selection concerns through the convergence of Oster bounds, permutation inference and the AKM-style batsman FE specification (Online Appendix Table B14).

## Survival Analysis

Figure [4](#fig:km) displays Kaplan–Meier survival curves for mixed-hand and same-hand partnerships. The curves are virtually overlapping in Tests and ODIs, confirming no duration advantage for mixed-hand partnerships. In T20Is, a small separation emerges at longer partnership durations, with mixed-hand partnerships surviving slightly longer.

*[Figure not reproduced here — see JF_KS_InvisibleHandednessThe_v1.pdf]*
Kaplan–Meier survival curves by partnership type. Survival probability (no wicket) as a function of balls faced. Shaded bands show 95% confidence intervals.

Table [6](#tab:cox) presents Cox proportional hazard models stratified by match, with controls for batsman quality and match situation. In Tests and ODIs, the hazard ratio for mixed hand is statistically indistinguishable from one: mixed-hand partnerships are dismissed at the same rate as same-hand partnerships. In T20Is, mixed-hand partnerships face a 2.8% lower hazard of dismissal per ball, a small but statistically significant survival advantage. This T20I survival advantage is consistent with the quantile treatment effects we discuss below. A Schoenfeld residual test (Online Appendix Table B11) reveals that the proportional hazards assumption is violated for the mixed-hand coefficient in Tests ($p = 0.028$) and globally in all formats ($p < 0.001$). For Tests in particular, a constant hazard ratio may not adequately summarise the survival relationship over partnership duration, and without estimates that permit time variation we cannot rule out offsetting effects at different durations; we therefore treat the Test survival estimate as uninformative rather than as evidence of no duration effect. The global violations are driven by time-varying effects of quality controls rather than by the hand-composition variable itself.

|  | Tests | ODIs | T20Is |
|:---|:--:|:--:|:--:|
| Mixed hand (LR) | 1.021 | 0.997 | 0.972\*\* |
|  | (0.014) | (0.013) | (0.014) |
| Avg. pre-match average | 0.984\*\*\* | 0.982\*\*\* | 0.988\*\*\* |
|  | (0.001) | (0.001) | (0.001) |
| Combined experience | 1.000\* | 0.999\*\*\* | 0.997\*\*\* |
|  | (0.000) | (0.000) | (0.000) |
| Partnership number | 0.996 | 0.931 | 1.310\*\*\* |
|  | (0.056) | (0.065) | (0.122) |
| Wickets at start | 1.059 | 1.007 | 0.733\*\*\* |
|  | (0.059) | (0.070) | (0.068) |
| Runs at start | 1.000 | 1.006\*\*\* | 1.007\*\*\* |
|  | (0.000) | (0.000) | (0.000) |
| Num.Obs. | 26139 | 35536 | 34999 |
| \* p $<$ 0.1, \*\* p $<$ 0.05, \*\*\* p $<$ 0.01 |  |  |  |
| Hazard ratios reported (exp($\beta$)). |  |  |  |
| Standard errors in parentheses. Stratified by match. |  |  |  |

Cox proportional hazard models: partnership duration

## The Null Across Outcome Margins

Table [\[tab:ext2_outcomes\]](#tab:ext2_outcomes) consolidates the mixed-hand coefficient across every outcome margin we measure, at both the partnership and ball level, for all three formats. Panel A covers runs scored, balls faced, partnership strike rate and $\log(\text{runs}+1)$: ten of the twelve coefficients are insignificant at conventional levels. The two exceptions are balls faced in Tests, negative at the 10% level only and therefore in the opposite direction to a mixed-hand advantage, and partnership strike rate in Tests, positive at the 5% level but not surviving correction for multiple testing (Section [6.2](#sec:mht)). On the central margin – how many runs a partnership scores – mixed-hand composition makes no detectable difference in any format.

Panel B reports ball-level estimates. The mechanism interaction (LR $\times$ strike changed) is insignificant at the 5% level for both runs and wicket probability in every format, reinforcing the rejection of the switching-cost channel. However, the direct LR-at-crease coefficient on wicket probability is positive and statistically significant in all three formats: mixed-hand pairs face a *higher* per-ball dismissal probability.

Although this finding is consistent with the partnership-level null, it requires careful reconciliation across margins. The pattern is: (a) mean partnership runs = null; (b) per-ball wickets = positive (against LR); (c) T20I Cox survival = slight advantage (HR $= 0.972$); (d) T20I QTE = positive at the IQR. These results are mutually consistent, but they are not all estimated on the same basis. In Tests, LR pairs score slightly more per ball but face higher dismissal risk, so partnership totals are unchanged. The T20I quantile estimates are not directly comparable to the mean estimate, because they are computed without the match $\times$ innings fixed effects and sit at the level of the OLS rather than the fixed-effects mean (Section [6.4](#sec:qte)). The Cox and ball-level wicket estimates are not directly comparable because they condition on different sets of covariates (the Cox is stratified by match; the ball-level includes bowler FE and granular controls) and the proportional hazards assumption is violated (Online Appendix Table B11). The elevated wicket probability is not driven by the switching-cost channel – the interaction is not statistically significant at the 5% level for wickets in any format – but probably reflects bowler match-up composition: when an LR pair is at the crease, the bowler always has one batsman on their more favoured side. The result reinforces our core finding: diversity in hand composition does not generate complementarities, and the one margin on which it does matter (dismissal risk) operates *against* mixed-hand partnerships.

# Robustness and Heterogeneity

## Permutation Inference

Table [7](#tab:ri) reports permutation inference. We reshuffle the mixed-hand indicator within each match $\times$ innings cell – that is, within the batting team on the day – 10,000 times, re-estimating the preferred specification each time. Because hand composition is not randomly assigned, these are Monte Carlo permutation $p$-values under an assumed within-innings exchangeability of hand labels, not design-based exact tests; they serve as a diagnostic that the asymptotic inference is not an artifact of parametric assumptions. The two-sided permutation $p$-values are 0.936 (Tests), 0.763 (ODIs) and 0.464 (T20Is), and the observed coefficients are well within the permutation distributions.

| Format | Obs. coef. | Obs. $t$ | Perm. mean | Perm. SD | $p$ (coef.) | $p$ ($t$) | $N_{\text{perm}}$ |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Tests | -0.041 | -0.081 | -0.007 | 0.484 | 0.936 | 0.938 | 10,000 |
| ODIs | -0.103 | -0.297 | -0.002 | 0.337 | 0.763 | 0.771 | 10,000 |
| T20Is | 0.186 | 0.725 | 0.000 | 0.255 | 0.464 | 0.466 | 10,000 |

Permutation inference: Monte Carlo p-values

*Notes:*

Treatment (mixed-hand indicator) reshuffled within match $\times$ innings cells (within batting team), 10,000 Monte Carlo draws per format, re-estimating the preferred specification (Table 3, FE columns) each time. Because hand composition is not randomly assigned, these are Monte Carlo permutation p-values under an assumed within-innings exchangeability of hand labels, not design-based exact tests. Two-sided p-values.

## MHT Corrections and Oster Bounds

Testing the same hypothesis across three formats and three partnership-level outcomes (runs, balls faced and strike rate) raises multiple hypothesis testing concerns. Benjamini–Hochberg adjusted $p$-values are $\geq 0.11$ for all nine tests (Online Appendix Table B12), so none rejects at the 5% level after correction. One raw $p$-value falls below 5% before correction – partnership strike rate in Tests, where mixed-hand pairs score 1.08 runs per 100 balls faster ($p = 0.013$, BH-adjusted $0.114$). It is the only rejection among nine tests, and it arises in the format with the least frequent strike rotation, where the switching-cost mechanism should be weakest. We report it for completeness and place no weight on it.

Table [5](#tab:oster) reports Oster (2019) sensitivity bounds. Because the procedure compares specifications with and without controls, it is computed on OLS models without the match $\times$ innings fixed effects, so the coefficients differ from the preferred estimates in Table [2](#tab:main). Under the standard calibration ($R_{\max} = 1.3\tilde{R}^2$, proportional selection), the $\delta = 1$ identified sets are narrow in every format: the bound-to-zero values of $\delta$ are $-0.78$ (Tests), $0.42$ (ODIs) and $1.63$ (T20Is), and the sets span $[-0.72, -0.32]$, $[-0.27, 0.20]$ and $[0.28, 0.74]$ respectively. Whatever the sign, the implied effects stay below one run in absolute value under this calibration – small against mean partnership scores of 20 to 32. The exercise shows that effects remain small under the stated proportional-selection benchmark; it does not rule out every configuration of unobserved selection, but any configuration consistent with the calibration leaves no room for a large mixed-hand premium.

## Bowler Style and Bowling Errors

The switching-cost mechanism might operate for some bowlers but not others. Spin bowlers change their line and angle of attack more routinely than fast bowlers, and left-arm bowlers spend most of their careers bowling to batsmen of the opposite hand, so both groups might absorb a left–right switch more easily. We test this by interacting the mechanism term (LR $\times$ strike changed) with bowler type (pace versus spin) and with bowling arm, and by estimating the mechanism test separately within each of the four bowler classes (Online Appendix Table B19). Sixteen of the eighteen coefficients are insignificant. The two exceptions are both in T20Is: the interaction for left-arm pace bowlers is positive and significant at the 5% level, and the spin triple interaction is negative and significant at the 10% level, that is, of the opposite sign. Two rejections of opposing sign among eighteen tests is the number expected by chance. Because captains choose which bowler bowls to which batsmen, these estimates describe moderation as it occurs in matches rather than intrinsic differences between bowler types; even so, no bowler class shows the pattern the conventional wisdom predicts in a way that survives the multiplicity of the exercise.

Bowling errors provide a more direct window on bowler disruption. If fast bowlers struggle to adjust their run-up and line when the striker’s hand changes, they should bowl more wides and no-balls in those moments. Online Appendix Table B20 tests this. The interaction of mixed-hand composition with strike change is insignificant for pace bowlers – the group for whom the run-up and line adjustment is greatest – in every format and for both outcomes. Two coefficients in the table are individually significant. Mixed-hand pairs face slightly more wides from pace bowlers in ODIs (about 1.6 additional per 1,000 deliveries), a level difference unrelated to changes of strike. And spin bowlers in ODIs bowl about 0.6 additional no-balls per 1,000 deliveries when a mixed-hand pair changes the strike ($p < 0.01$ against a base rate of 1.2) – an interaction of the predicted form, which we report plainly: it is the only significant result among the eighteen strike-change interactions estimated for these outcomes, with a Benjamini–Hochberg adjusted $p$-value of 0.050 within that family, it appears for spin rather than the pace bowlers the run-up argument concerns, and it has no counterpart in wides, in other formats, or in the scoring results. We read it as most likely a chance finding among many tests, while noting it, and note also that these error tests use the composite strike-change measure, which includes over-boundary and post-wicket events that need not switch the facing hand. Taken together, bowling errors offer no systematic support for the switching-cost mechanism.

Finally, we extended the analysis beyond international cricket to domestic competition. We re-estimated both core specifications on ball-by-ball records for the English County Championship and the Australian Sheffield Shield, the two longest-running domestic red-ball competitions for which ball-by-ball coverage is available (Rushe 2026), applying the same sample filters and controls used for the international data, with pre-match quality computed from each batsman’s prior appearances within the same competition. The mixed-hand coefficient in the preferred specification is small and insignificant at the 5% level (0.69 runs, $p = 0.08$, in County cricket; 1.22 runs, $p = 0.18$, in the Sheffield Shield, on mean partnership runs near 30), and the ball-level mechanism interaction is null in both competitions while the universal strike-change penalty reappears.

## The T20I Exception: Quantile Treatment Effects

The mean effect of mixed-hand composition is null across formats, but the mean may hide differences elsewhere in the distribution. Quantile regressions on T20I partnerships return positive coefficients at the 25th, 50th and 75th percentiles, rising from just under half a run to about one run (Table [8](#tab:qte)). At the upper tail the estimates remain positive but are too imprecise to distinguish from zero.

| Quantile | Coefficient |    SE |            95% CI | p-value |    Sig |
|:---------|------------:|------:|------------------:|--------:|-------:|
| 0.10     |       0.075 | 0.063 | \[-0.049, 0.199\] |   0.234 |        |
| 0.25     |       0.416 | 0.115 |  \[0.189, 0.642\] |   0.000 | \*\*\* |
| 0.50     |       0.648 | 0.253 |  \[0.152, 1.145\] |   0.010 |   \*\* |
| 0.75     |       1.074 | 0.409 |  \[0.273, 1.874\] |   0.009 | \*\*\* |
| 0.90     |       1.028 | 0.652 | \[-0.250, 2.305\] |   0.115 |        |
|          |       0.733 | 0.964 | \[-1.156, 2.622\] |   0.447 |        |

Quantile treatment effects: T20 Internationals

*Notes:* Quantile regression of partnership runs on the mixed-hand indicator with controls for batsman quality, experience, partnership number, innings, and match situation. Bootstrap standard errors (200 replications). **These regressions do not include match $\times$ innings fixed effects**, which quantile regression cannot accommodate at this dimension. They are therefore not comparable to the fixed-effects estimates in Table [2](#tab:main); the corresponding T20I mean estimate under this control set is 0.770, against 0.186 with fixed effects. See Section [6.4](#sec:qte).

This result requires an important qualification. Quantile regression does not accommodate the high-dimensional match $\times$ innings fixed effects that identify our mean estimates, so Table [8](#tab:qte) is estimated with covariate controls only. The same specification yields a T20I *mean* estimate of 0.770, close to the OLS estimate of 0.758 in Table [2](#tab:main) and far from the fixed-effects estimate of 0.186. The quantile coefficients range from 0.42 to 1.07, which is the interval defined by the estimate without fixed effects rather than the estimate with them. Section 5.2 reads this OLS–FE difference as consistent with selection of mixed-hand pairs into favourable batting circumstances – a channel distinct from the observable composition (batsman quality and batting position) captured by the Oaxaca–Blinder endowments, which explain 62% of the raw T20I gap. The quantile pattern is therefore consistent with selection on innings-level circumstances rather than with a distinct distributional mechanism, though the attenuation itself does not identify which innings-level factor is responsible.

Two further checks support this interpretation. Re-estimating the quantile regressions on partnership runs demeaned within match $\times$ innings cells – an approximation, since quantiles do not commute with the within transformation – yields coefficients of $0.23$, $0.16$ and $0.70$ at the two quartiles and the median, none significant at the 5% level. The positional split reported below finds the significant coefficients at positions 3–6 and 7–11 rather than in the opening pair, whose composition is fixed before the innings begins. We therefore interpret the T20I quantile pattern as a descriptive association that our design cannot separate from composition, and not as an identified distributional effect.

Figure [5](#fig:qte) plots the T20I quantile process. The pattern suggests that mixed-hand composition shifts the T20I partnership distribution rightward at the median and interquartile range but not at the extremes. In Tests and ODIs, quantile regressions show no significant effects at any quantile.

*[Figure not reproduced here — see JF_KS_InvisibleHandednessThe_v1.pdf]*
Quantile regression coefficients for mixed-hand composition on partnership runs: T20 Internationals. Filled circles indicate statistical significance at the 5% level. The shaded band shows the 95% CI around the covariate-adjusted mean estimated *without* fixed effects (0.77) – the specification comparable to the quantile regressions, which cannot accommodate match $\times$ innings fixed effects. The dashed line marks the preferred fixed-effects mean estimate (0.19) for reference; it is not directly comparable to the quantile coefficients. The coefficients are positive and significant at the 25th, 50th and 75th percentiles but not at the tails.

To assess whether these quantile effects are driven by specific batting positions, we estimate separate quantile regressions for the opening pair (positions 1–2), positions 3–6 and positions 7–11 in T20Is (Online Appendix Table B6). The statistically significant coefficients appear at positions 3–6 and 7–11, while the opening-pair estimates are insignificant at every quantile. The opening estimates are also the least precise – 0.81 at the median and 2.01 at the 75th percentile, with large standard errors – so their insignificance does not establish that the association is absent or weaker among openers, and the table provides no formal test of equality across position groups. What the split does show is where the statistical evidence is located: not in the one partnership that teams can deliberately engineer.

Permutation inference on the T20I median regression (1,000 Monte Carlo draws within matches) yields the permutation $p$-value reported in Online Appendix Table B7, a distribution-free check on the parametric quantile regression inference.

How can the mean effect be null while the median is positive? The comparison is not like for like: the mean estimate absorbs match $\times$ innings variation and the quantile estimates do not. Estimated on common ground – covariate controls only – the mean effect in T20Is is also positive and significant, at 0.770. The gap between the two is the fixed effects, not the difference between a mean and a median.

We note in any case that the pattern cannot be attributed to the switching-cost channel, which the ball-level interaction test rejects in T20Is as in every other format. Settling whether anything survives once match $\times$ innings variation is removed requires a quantile estimator that admits high-dimensional fixed effects, such as the method-of-moments approach of Machado and Santos Silva (2019). We leave that to future work, together with larger samples from domestic T20 leagues, where power to detect distributional effects would be substantially greater.

## Causal Forest and Additional Heterogeneity

To explore heterogeneous treatment effects without pre-specifying interactions, we estimate a causal forest (Athey and Wager 2019) for each format, with mixed-hand composition as the treatment. The conditional average treatment effect (CATE) distribution is centered near zero in all three formats. Among the covariates over which the forest searches for heterogeneity, importance rankings are dominated by batting quality and experience.

Group Average Treatment Effects (GATEs) by CATE quintile show no monotone pattern: the subpopulations predicted to benefit most from mixed-hand pairing do not differ significantly from those predicted to benefit least. This is consistent with the null not being an average of offsetting positive and negative effects across subpopulations, though a failure to detect differences between estimated CATE groups is not affirmative proof of homogeneity.

An AKM-style specification with individual batsman fixed effects (Online Appendix Table B14) absorbs permanent batsman ability and tests whether the *same batsman* performs differently in mixed-hand versus same-hand partnerships; the mixed-hand coefficient remains null. Additional robustness specifications – excluding partnerships shorter than 5 balls, including debutants with a dummy indicator, log-transforming runs and Poisson count models – uniformly confirm the null (Online Appendix Table B13).

# Discussion

## Why the Conventional Wisdom is Wrong

Our results indicate that the apparent mixed-hand partnership premium is largely attributable to composition – the quality of left-handed batsmen and the batting positions that mixed-hand pairs occupy – rather than to complementarity, wholly so in Tests and for the greater part in the limited-overs formats. The Oaxaca–Blinder decomposition makes this explicit: in Tests, observable endowments explain 130% of the raw gap between mixed-hand and same-hand partnerships, meaning that observable differences in quality and batting position *more than account for* the observed difference; pre-match batting averages alone account for 60%. In ODIs the figure is 87% and in T20Is 62%; most of the remainder lies in the unexplained (coefficients) component (10% and 31%), with a small interaction term (3% and 6%).

The ball-level mechanism tests provide the most direct evidence against the switching-cost channel. The interaction between mixed-hand composition and strike change is precisely zero across 3.4 million deliveries and all three formats. A change of striker does reduce scoring – by $0.010$ to $0.076$ runs per delivery – but that penalty falls on the batting side rather than on the bowler, and it does not differ by hand composition. Nor does it differ by bowler type or bowling arm, and it is largely absent from the bowlers’ own errors: among pace bowlers, for whom the required adjustment of run-up and line is greatest, the rate of wides and no-balls does not increase when a mixed-hand pair changes the strike, in any format (Online Appendix Tables B19 and B20). The bowler adjusts to a new batsman regardless of whether that batsman has a different hand from the previous striker.

## Why the Belief Persists

Our results raise a natural question: if the left–right partnership advantage is illusory, why does the belief persist among professional coaches, captains and commentators operating in a multi-million-dollar industry?

Several well-documented psychological mechanisms help explain the resilience of this false belief. First, *confirmation bias* (Rabin and Schrag 1999): coaches observe a mixed-hand partnership succeed and attribute the success to the hand combination; when a mixed-hand partnership fails, they attribute the failure to other factors: the pitch, the bowler’s form, or individual error. The asymmetric attribution reinforces the prior belief regardless of the underlying data.

Second, *motivated reasoning* (Kunda 1990): coaches and captains who have publicly committed to the left–right doctrine (building batting orders around it, selecting players partly on handedness) have reputational incentives to maintain the belief. Abandoning the doctrine would implicitly acknowledge past errors in team selection.

Third, *selective observation* (Lord et al. 1979): the raw data genuinely appear to confirm the belief. As our descriptive statistics show, mixed-hand partnerships really do outscore right–right pairs in every format, and the gap is readily visible. A commentator or coach scanning career statistics or recent scorecards would observe that mixed-hand partnerships tend to outscore right–right pairs – the comparison the belief invites, since right–right pairs are the most common. That left–left pairs outscore mixed-hand pairs in Tests and ODIs, which sits awkwardly with a diversity story, is a much less salient comparison because LL pairs are rare. Without econometric controls for batsman quality and batting position, the visible LR–RR gap is indistinguishable from a causal effect of hand diversity.

The critical insight is that the composition effect (left-handers being better and mixed-hand pairs batting in more favourable positions, not hand diversity being complementary) cannot be detected by watching matches or scanning scorecards; it becomes visible only with statistical controls for batsman quality and batting position. Without those controls, the data genuinely appear to support the conventional wisdom. The “advantage” of mixed-hand partnerships is real in the raw data; what is false is the causal attribution to hand diversity rather than to the quality of the left-handers who populate those partnerships and the batting positions those partnerships occupy.

Finally, competitive pressure has not eliminated the belief, perhaps because the cost of the false belief is small. If the mixed-hand effect is truly zero, teams that engineer hand balance in the batting order lose very little relative to teams that ignore handedness. The selection pressure against the belief is correspondingly weak. A coach who selects the best available batsman regardless of hand is only marginally better off than one who occasionally accommodates a slightly weaker left-hander to maintain hand diversity. Because the cost of holding the belief is so small, competition removes it slowly, if at all.

## Policy Implications

For cricket teams and coaches, the implication we can support is this: our estimates provide no evidence that hand balance is worth a sacrifice of demonstrated batting quality. The estimated value of hand diversity for partnership runs is zero once quality and match situation are controlled, with confidence intervals that still admit effects of up to about one run in either direction, and batting-order composition remains an endogenous choice our design cannot fully unwind. The one margin with a measurable adjusted association – per-ball dismissal risk – runs against mixed-hand pairs rather than for them, though that association may itself reflect endogenous bowler match-ups rather than a causal cost of mixing hands. On this evidence, resources spent on engineering hand balance would be better directed at batsman quality or tactical preparation.

Our results also carry a subtler selection implication. If left-handed batsmen outperform right-handers on average, one reading is that teams select too few left-handers: at the margin, replacing a right-hander with a left-hander of equal observable quality would raise expected output. This inference requires care, however, because the averages we observe are for players who have already been selected. If teams hold left-handers to a higher standard, the selected left-handers will outperform on average even when the marginal left-hander and the marginal right-hander are of equal ability. Under the negative frequency-dependent advantage documented by Goldstein and Young (1996) and Loffing et al. (2012), a rational selection equilibrium equates the products of the marginal players, not the averages of the selected ones. Our data cannot distinguish these cases, because we do not observe the pool of players who were not selected: the higher mean performance of selected left-handers is compatible with under-selection, over-selection or efficient selection. What the results do establish is narrower – whatever the selection margin, the partnership-mixing benefit that might justify valuing a left-hander beyond his individual quality is absent.

A change of strike does reduce scoring, but the reduction is not the cost the conventional wisdom describes. It falls on the batting side rather than on the bowler, and it is the same magnitude whether or not the incoming batsman bats with the opposite hand. Arranging the batting order so that more changes of strike are also changes of hand therefore produces no measurable gain: the interaction that would produce such a gain is zero in every format, and our confidence intervals exclude values beyond a small fraction of a run per delivery. That test concerns only the delivery immediately following the change of strike, so we cannot rule out mechanisms operating over longer intervals or through field placement. The penalty may reflect the incoming batsman requiring time to adjust, or the returning partner resuming after an interval; Online Appendix Table B15 estimates these cases separately. Neither varies with the handedness of the pair. Bowlers therefore appear to adjust to *any* change of striker, recalibrating to a different stance, footwork or preferred shot selection, rather than to the geometric asymmetry of handedness. The implication for a batting side is correspondingly limited. If the penalty is genuine, it applies to the incoming striker, and the relevant adjustments are those batsmen already practise: reducing the time required to adjust, and assessing when a single late in an over is worth the change of strike it produces. Hand composition is not among them. We report the penalty as a description of the data rather than as a causal estimate, because deliveries following a change of strike differ from other deliveries in ways our controls capture only in part, and a coefficient of this kind cannot support a recommended rate of strike rotation.

## Broader Lessons for the Diversity Literature

Our findings carry a broader lesson for the economics of diversity in team production. The raw data show that more diverse (mixed-hand) partnerships outperform less diverse (same-hand) partnerships. A naive interpretation would celebrate this as evidence that diversity enhances team output. Our analysis reveals that this apparent benefit is largely a composition effect: diverse partnerships contain members (left-handers) who are individually more productive and form in more favourable batting positions, rather than diversity generating complementarities.

Our finding parallels a pattern documented in the organizational diversity literature: what appears to be a diversity premium may reflect positive selection of minority-group members. In our setting, left-handers are rare and positively selected on ability. Any team configuration that includes a left-hander mechanically inherits this quality advantage. The lesson for researchers studying diversity in other contexts (ethnic diversity in firms (Hjort 2014), gender diversity on boards, cognitive diversity in teams (Hong and Page 2004)) is that composition effects must be ruled out before diversity complementarities can be claimed.

## Limitations

Several limitations should be noted. First, while match $\times$ innings fixed effects absorb a wide range of confounds, batting order is not randomly assigned. Teams may strategically select hand-balanced batting orders in ways correlated with unobserved quality or tactical choices. Our rich quality controls and the Oster bounds mitigate but do not eliminate this concern.

Second, pre-match career averages are noisy quality measures for players early in their careers. Our exclusion of debutants addresses the most extreme case, but players with few prior matches still have imprecisely estimated quality. Restricting the sample to partnerships in which both batsmen have at least ten prior matches in the format, so that the rolling average is measured with reasonable precision, leaves the mixed-hand coefficient null in all three formats (Online Appendix Table B8). Classical measurement error attenuates the coefficient on the mismeasured quality controls themselves; its effect on the mixed-hand coefficient is a residual-confounding bias whose sign depends on the conditional association between hand composition and the unmeasured part of quality, which we cannot determine under the preferred fixed-effects specification. The restricted-sample robustness check, in which quality is better measured and the null is unchanged, is the operative evidence that this bias is not driving our results. A related limitation concerns initialisation: career statistics are computed from the ball-by-ball record, which begins in 2001, so players already active at the start of the coverage window carry truncated histories. Restricting the sample to matches from 2006 onward, by which point most observed careers are initialised within the sample, again leaves the mixed-hand coefficient null in all three formats (Online Appendix Table B13, panel (v)).

Third, our sample covers men’s cricket only, and outside the international game it reaches just two first-class domestic competitions. The mechanism may operate differently in women’s cricket (where the base rate of left-handedness may differ) or in domestic T20 leagues (where larger samples could detect smaller effects).

Fourth, the IV based on squad composition lacks within-innings variation, limiting its usefulness under the preferred fixed-effects structure. Development of instruments with within-innings variation would strengthen future causal claims.

Fifth, the partnership-runs specification does not directly control for the scoring opportunity remaining when a partnership begins – deliveries left in a limited-overs innings, or time and declaration exposure in Tests. Match $\times$ innings fixed effects and the controls for runs, wickets and partnership number at the start absorb much of this variation, but not all of it; if remaining opportunity were correlated with hand composition through batting-order choices, the total-runs coefficient could partly reflect exposure rather than productivity. The balls-faced results, the log and Poisson specifications (Online Appendix Table B13) and the survival analysis, which measure output per opportunity or model duration directly, all reproduce the null, which limits the scope of this concern without eliminating it.

# Conclusion

This paper provides the first rigorously controlled test of cricket’s conventional wisdom that left–right batting partnerships provide a scoring advantage. Using the largest dataset of batting partnerships assembled to date – 96,686 partnerships and 3.4 million deliveries across all men’s international cricket – we find precisely zero effect of mixed-hand composition on partnership runs after controlling for batsman quality and match $\times$ innings conditions.

The ball-level mechanism directly tests – and rejects – the switching-cost channel: while strike rotation reduces scoring universally, the effect does not differ by hand composition, by bowler type or bowling arm, or in bowling errors. The null holds across partnership-level scoring margins, for opening and non-opening partnerships alike, and in the two first-class domestic competitions we examine. Two margins show measurable differences. Per-ball dismissal risk is marginally higher for mixed-hand pairs, which is evidence against the conventional wisdom rather than for it, and partnership strike rate in Tests is higher by approximately one run per hundred balls. The latter is the single rejection among nine outcome tests and does not survive correction for multiple testing. The raw descriptive premium for mixed-hand partnerships is largely explained by observable differences in batsman quality and batting position: left-handed batsmen at the international level are better on average, and mixed-hand partnerships tend to form earlier in the batting order.

One pattern merits further study: T20I quantile regressions return positive effects at the 25th–75th percentiles. Because quantile regression cannot carry our match $\times$ innings fixed effects, these estimates are identified off the same variation that produces the raw premium we otherwise explain away, and they lose significance when that variation is removed. A quantile estimator admitting high-dimensional fixed effects (Machado and Santos Silva 2019), applied to the larger samples available from domestic T20 leagues, would establish whether anything survives.

Our findings suggest that, across formats, the conventional wisdom substantially overstates the value of hand diversity in batting partnerships. The T20I quantile results describe a positive distributional association that our design cannot separate from innings-level composition, and they cannot be attributed to the switching-cost mechanism, which the ball-level test rejects there as elsewhere; even taken at face value, the mean impact is zero. The broader lesson, that apparent diversity benefits may reflect composition rather than complementarity, may extend well beyond the cricket pitch – an implication that invites testing in other settings where diversity and individual quality are as tightly bound together as they are here.

# Data availability

All datasets and code are available at <https://github.com/johanfourieza>.

# References

Athey, Susan, and Stefan Wager. 2019. “Estimating Treatment Effects with Causal Forests: An Application.” *Observational Studies* 5 (2): 37–51. <https://doi.org/10.1353/obs.2019.0001>.

Blinder, Alan S. 1973. “Wage Discrimination: Reduced Form and Structural Estimates.” *Journal of Human Resources* 8 (4): 436–55. <https://doi.org/10.2307/144855>.

Brooks, Robert, Luc F. Bussière, Michael D. Jennions, and John Hunt. 2004. “Sinister Strategies Succeed at the Cricket World Cup.” *Proceedings of the Royal Society of London. Series B: Biological Sciences* 271 (Suppl. 4): S64–66. <https://doi.org/10.1098/rsbl.2003.0100>.

Chiappori, Pierre-André, Steven Levitt, and Timothy Groseclose. 2002. “Testing Mixed-Strategy Equilibria When Players Are Heterogeneous: The Case of Penalty Kicks in Soccer.” *American Economic Review* 92 (4): 1138–51. <https://doi.org/10.1257/00028280260344678>.

Date, Kartikeya. 2015. *How Effective Are Left–Right Batting Pairs?* ESPNcricinfo. <https://www.espncricinfo.com/story/kartikeya-date-how-effective-are-left-right-batting-pairs-826753>.

Date, Kartikeya. 2020. *Is There an Advantage to Having Left–Right Pairs at the Crease?* ESPNcricinfo. <https://www.espncricinfo.com/story/kartikeya-date-is-there-an-advantage-to-having-left-right-pairs-at-the-crease-1219585>.

Goldstein, Stephen R., and Charlotte A. Young. 1996. “‘Evolutionary’ Stable Strategy of Handedness in Major League Baseball.” *Journal of Comparative Psychology* 110 (2): 164–69. <https://doi.org/10.1037/0735-7036.110.2.164>.

Hagemann, Norbert. 2009. “The Advantage of Being Left-Handed in Interactive Sports.” *Attention, Perception, & Psychophysics* 71 (7): 1641–48. <https://doi.org/10.3758/APP.71.7.1641>.

Hjort, Jonas. 2014. “Ethnic Divisions and Production in Firms.” *Quarterly Journal of Economics* 129 (4): 1899–946. <https://doi.org/10.1093/qje/qju028>.

Hong, Lu, and Scott E. Page. 2004. “Groups of Diverse Problem Solvers Can Outperform Groups of High-Ability Problem Solvers.” *Proceedings of the National Academy of Sciences* 101 (46): 16385–89. <https://doi.org/10.1073/pnas.0403723101>.

Hyndman, Rob, Charles Gray, Sayani Gupta, Timothy Hyndman, Hassan Rafique, and Jacquie Tran. 2025. *`cricketdata`: International Cricket Data*. <https://pkg.robjhyndman.com/cricketdata/>.

Klemperer, Paul. 1987. “Markets with Consumer Switching Costs.” *Quarterly Journal of Economics* 102 (2): 375–94. <https://doi.org/10.2307/1885068>.

Klemperer, Paul. 1995. “Competition When Consumers Have Switching Costs: An Overview with Applications to Industrial Organization, Macroeconomics, and International Trade.” *Review of Economic Studies* 62 (4): 515–39. <https://doi.org/10.2307/2298075>.

Kunda, Ziva. 1990. “The Case for Motivated Reasoning.” *Psychological Bulletin* 108 (3): 480–98. <https://doi.org/10.1037/0033-2909.108.3.480>.

Lazear, Edward P. 1999. “Globalisation and the Market for Team-Mates.” *Economic Journal* 109 (454): 15–40. <https://doi.org/10.1111/1468-0297.00414>.

Loffing, Florian, Norbert Hagemann, and Bernd Strauss. 2012. “Left-Handedness in Professional and Amateur Tennis.” *PLoS ONE* 7 (11): e49325.

Lord, Charles G., Lee Ross, and Mark R. Lepper. 1979. “Biased Assimilation and Attitude Polarization: The Effects of Prior Theories on Subsequently Considered Evidence.” *Journal of Personality and Social Psychology* 37 (11): 2098–109. <https://doi.org/10.1037/0022-3514.37.11.2098>.

Machado, José A. F., and João M. C. Santos Silva. 2019. “Quantiles via Moments.” *Journal of Econometrics* 213 (1): 145–73. <https://doi.org/10.1016/j.jeconom.2019.04.009>.

Milgrom, Paul, and John Roberts. 1990. “The Economics of Modern Manufacturing: Technology, Strategy, and Organization.” *American Economic Review* 80 (3): 511–28.

Oaxaca, Ronald. 1973. “Male–Female Wage Differentials in Urban Labor Markets.” *International Economic Review* 14 (3): 693–709. <https://doi.org/10.2307/2525981>.

Oster, Emily. 2019. “Unobservable Selection and Coefficient Stability: Theory and Evidence.” *Journal of Business & Economic Statistics* 37 (2): 187–204. <https://doi.org/10.1080/07350015.2016.1227711>.

Rabin, Matthew, and Joel L. Schrag. 1999. “First Impressions Matter: A Model of Confirmatory Bias.” *Quarterly Journal of Economics* 114 (1): 37–82. <https://doi.org/10.1162/003355399555945>.

Raymond, Michel, Dominique Pontier, Anne-Béatrice Dufour, and Anders Pape Møller. 1996. “Frequency-Dependent Maintenance of Left Handedness in Humans.” *Proceedings of the Royal Society of London. Series B: Biological Sciences* 263 (1377): 1627–33. <https://doi.org/10.1098/rspb.1996.0238>.

Rushe, Stephen. 2026. *Cricsheet: Ball-by-Ball Data for Cricket Matches*. <https://cricsheet.org/>.

Scarf, Philip, Xin Shi, and Sohail Akhtar. 2011. “On the Distribution of Runs Scored and Batting Strategy in Test Cricket.” *Journal of the Royal Statistical Society Series A: Statistics in Society* 174 (2): 471–97.

Walker, Mark, and John Wooders. 2001. “Minimax Play at Wimbledon.” *American Economic Review* 91 (5): 1521–38. <https://doi.org/10.1257/aer.91.5.1521>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Department of Economics, Stellenbosch University. Email: <krigesiebrits@sun.ac.za>.

[^3]: We thank the editor, an anonymous referee and Gustav Venter for valuable comments that improved the paper. In the interest of transparency, we note that this research was the subject of a feature article in *Nature Africa* (Engela Duvenage, “Behind the paper: The myth of invisible handedness in cricket,” 30 June 2026, <https://doi.org/10.1038/d44148-026-00177-x>). The paper also benefited from a detailed refine.ink report, whose comments prompted corrections to the sensitivity analysis and several clarifications in the final revision. All analytical choices, interpretations and remaining errors are our own. This paper was created with the help of Anthropic’s Claude Fable and OpenAI’s Codex Sol, which we used for coding, editing and the verification of all results, with each model independently auditing the other’s output. Cite this paper as: Fourie, Johan, and Krige Siebrits. 2026. “Invisible Handedness: The Myth of Left–Right Batting Partnerships.” Working Paper, Department of Economics, Stellenbosch University.

[^4]: Press conference ahead of the 4th T20I vs. England, Pune, January 2025.

[^5]: *The Cricket Monthly*, “An opening partner is a bit like your brother,” <https://www.thecricketmonthly.com/story/864673/>.

[^6]: Post on X (formerly Twitter), 16 February 2026.

[^7]: Post on X (formerly Twitter), 2 November 2024; 449,000 views.

[^8]: The handedness of the bowler also matters: a left-arm bowler’s natural angle creates the opposite geometry, so that a left-handed batsman sits on the bowler’s stock line while a right-hander requires adjustment. Our main ball-level regressions (Table [3](#tab:mechanism)) include bowler fixed effects, which absorb bowler-hand-specific intercepts. We test interactions with bowler left-hander experience quartiles in Online Appendix Table B5.

[^9]: In limited-overs formats, partnership strike rate (runs per 100 balls) may be a more relevant performance metric than total runs. We re-estimate Equation [\[eq:main\]](#eq:main) with partnership strike rate as the dependent variable for all three formats. The mixed-hand coefficient is insignificant in ODIs ($0.07$, $p = 0.903$) and T20Is ($1.04$, $p = 0.206$), and positive and significant in Tests ($1.08$, $p = 0.013$), although the Test estimate does not survive correction for multiple testing (Online Appendix Table B12).

[^10]: Controlling for the maximum and minimum is equivalent to controlling for the average and the within-pair gap. We do not also include the average, which is an exact linear combination of the two.
