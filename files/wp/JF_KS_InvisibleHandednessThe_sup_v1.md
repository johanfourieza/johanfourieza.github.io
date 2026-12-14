---
author:
- Johan Fourie[^1]
- Krige Siebrits[^2]
bibliography: references.bib
reference-section-title: References
title: "*Invisible Handedness: The Myth of Left–Right Batting Partnerships*: online appendix[^3]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_KS_InvisibleHandednessThe_sup_v1.pdf.


This online appendix provides supplementary tables and figures referenced in the main text. All table and figure numbers are prefixed with “B” to distinguish them from the main paper. Section names refer to the main paper unless otherwise noted.

# Selective Assignment Test

Table [\[tab:selective_assignment\]](#tab:selective_assignment) tests whether the probability of observing a mixed-hand partnership is predicted by match-situation variables, conditional on match $\times$ innings fixed effects. If the left–right composition of consecutive batting partnerships is quasi-randomly determined by the batting order set before the match, these covariates should have little explanatory power. The dependent variable is an indicator equal to one if the partnership is mixed-hand. We estimate a linear probability model with match $\times$ innings fixed effects.

l d2.4 d2.4 d2.4 & & &\
Wickets at start & & &\
& & &\
Runs at start & & &\
& & &\
Avg. partnership quality & & &\
& & &\
Combined experience & & &\
& & &\
Match $\times$ innings FE & & &\
$R^2$ (within) & & &\
$N$ & & &\

*Notes:* Linear probability model. Dependent variable: $\mathbf{1}[\text{mixed-hand partnership}]$. Standard errors clustered at the match level in parentheses. Combined experience is statistically significant but is already controlled in the main specification, so its predictive power here does not threaten identification. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Within-Pair Quality Gap

Table [\[tab:quality_gap\]](#tab:quality_gap) examines whether the absolute difference in batting averages between the two partners, $|\overline{\text{avg}}_1 - \overline{\text{avg}}_2|$, differs systematically between mixed-hand and same-hand partnerships. A significant difference would suggest that mixed-hand pairs are drawn from a different quality distribution, potentially confounding the main estimates.

l d2.4 d2.4 d2.4 & & &\
\
Mean gap (same-hand) & & &\
Mean gap (mixed-hand) & & &\
Difference & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\

*Notes:* Panel A reports unconditional mean absolute quality gaps. Panel B regresses the absolute gap on the mixed-hand indicator with match $\times$ innings fixed effects. Standard errors clustered at the match level in parentheses. Insignificant or marginally significant coefficients confirm that mixed-hand partnerships do not systematically differ in within-pair quality dispersion. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Opening Partnership Subsample

Table [\[tab:openers\]](#tab:openers) replicates the main specification from the paper restricted to opening partnerships (partnership number $= 1$). The opening pair occupies a distinctive position with respect to selection. On one hand, it is named before the match, so its hand composition is a deliberate choice and is the natural place for a team to act on the left–right belief. On the other hand, because it is fixed before play begins, its composition cannot respond to within-match information such as the state of the game or the bowling in operation. The opening subsample therefore isolates deliberate ex-ante selection while removing within-match tactical selection. Table [\[tab:nonopeners\]](#tab:nonopeners) reports the complementary subsample of non-opening partnerships, whose hand composition is difficult to engineer because it depends on the unpredictable order of dismissals.

l d2.4 d2.4 d2.4 & & &\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$p$-value & & &\
Max. / min. pre-match avg. & & &\
Combined experience & & &\
Match FE & & &\
$N$ & & &\

*Notes:* OLS regression of partnership runs on the mixed-hand indicator, restricted to opening partnerships (partnership number $= 1$). Controls follow the preferred specification: maximum and minimum pre-match batting average, combined experience, and innings indicators. Partnership number and the runs and wickets at the start of the partnership are constant for openers and are omitted. Match fixed effects included (match $\times$ innings FE are not feasible with a single opening partnership per innings); singleton fixed-effect cells are dropped. Standard errors clustered at the match level in parentheses. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Instrumental Variables Results

Table [\[tab:iv\]](#tab:iv) reports two-stage least squares (2SLS) estimates using squad composition as an instrument for mixed-hand partnership status. The instrument is the random-pairing probability defined in Equation 4 of the main paper, $Z = 2 n_L n_R / [n(n-1)]$ – the probability that a randomly drawn pair from the playing XI is mixed-hand – which shifts the probability of any given partnership being mixed-hand without (arguably) affecting runs scored through channels other than hand composition. Note that $Z$ is maximised by a balanced squad and is non-monotonic in the left-handed share. We report these estimates in the appendix because the exclusion restriction is open to doubt: squad composition may proxy for team quality or strategic choices correlated with scoring. The match $\times$ innings FE columns are not estimable because that fixed effect absorbs the instrument.

l d2.4 d2.4 d2.4 d2.4 d2.4 d2.4 & & &\
(lr)2-3 (lr)4-5 (lr)6-7 & & & & & &\
\
Random-pairing prob. $Z$ & & & & & &\
\
$\hat{\beta}^{\text{2SLS}}$ (mixed hand) & & & & & &\
& & & & & &\
Avg. partnership quality & & & & & &\
Match FE & & & & & &\
Match $\times$ innings FE & & & & & &\
$N$ & & & & & &\

*Notes:* Two-stage least squares estimates. The instrument is the random-pairing probability $Z = 2 n_L n_R / [n(n-1)]$ from Equation 4 of the main paper, computed from the playing XI. Columns (1), (3), (5) include match fixed effects; columns (2), (4), (6) include match $\times$ innings fixed effects. The instrument varies only at the match–team level and is absorbed by match $\times$ innings FE, so columns (2), (4), (6) are not estimable (marked “—”). All specifications control for average partnership quality. Standard errors clustered at the match level in parentheses. The exclusion restriction requires that squad composition affects partnership runs only through the left–right channel; see the two “Instrumental Variables” subsections of the main paper (under “Empirical Strategy” and “Results”) for discussion of potential violations. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Bowler Experience Interaction (P3 Test)

Table [\[tab:bowler_exp\]](#tab:bowler_exp) tests Prediction 3: the switching cost should be larger when the bowler has less experience bowling to left-handers. We estimate a ball-level regression with a triple interaction between the mixed-hand indicator, an indicator for whether the strike changed on the previous ball, and bowler left-hander experience quartile dummies. If bowlers who rarely face left-handers are more disrupted by left–right switches, the triple interaction should be negative (lower runs conceded when the bowler is experienced with left-handers). The key coefficients are the triple interactions (LR $\times$ Strike changed $\times$ Bowler LH experience quartile), with Q1 (least experienced) as the omitted category.

l d2.4 d2.4 d2.4 & & &\
& & &\
\
$\quad$ Q2 & & &\
& & &\
$\quad$ Q3 & & &\
& & &\
$\quad$ Q4 & & &\
& & &\
Match $\times$ innings FE & & &\
Bowler FE & & &\
All lower-order interactions & & &\
$N$ (balls) & & &\

*Notes:* Ball-level OLS regressions. Dependent variable: runs scored off the ball. LR is an indicator for a mixed-hand (left–right) batting partnership. Strike changed equals one if the striker changed between the previous and current ball. Bowler LH experience quartile (Q) measures the quartile of the bowler’s cumulative share of deliveries bowled to left-handers prior to the current match (Q1 = least experienced, omitted category; Q4 = most experienced). Only the key triple interaction coefficients are reported; all lower-order two-way interactions and main effects are included. Standard errors two-way clustered by match and bowler in parentheses. All triple interactions are statistically insignificant, indicating no evidence that bowler inexperience with left-handers amplifies a switching cost. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# T20I Quantile Effects by Batting Position

Table [\[tab:quantile_position\]](#tab:quantile_position) reports quantile regression estimates of the mixed-hand coefficient at $\tau \in \{0.25, 0.50, 0.75\}$ for T20I partnerships, stratified by batting position with the opening pair separated: the opening partnership (positions 1–2, which is set in advance on the team sheet), positions 3–6 and positions 7–11. This decomposition asks where in the batting order the statistical evidence for the suggestive T20I distributional effect is located. The significant coefficients appear at positions 3–6 and 7–11, where hand composition is hardest to plan in advance, while none of the opening-pair estimates is significant. The opening estimates are, however, the least precise rather than uniformly small (0.81 at the median, 2.01 at $\tau = 0.75$), and the table provides no formal test of coefficient equality across position groups, so the split locates the evidence without establishing that the association is absent or weaker among openers.

l d2.4 d2.4 d2.4 & & &\
& & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\

*Notes:* Quantile regressions at $\tau = 0.25$, $0.50$, and $0.75$ estimated separately for opening (batting positions 1–2), middle-order (positions 3–6) and lower-order (positions 7–11) T20I partnerships, where a partnership’s group is defined by the batting position of its later-arriving batsman. Dependent variable: partnership runs. Controls: average partnership quality, combined experience, partnership number, innings and match-situation variables (wickets and runs at the start of the partnership); the last three are constant for opening partnerships and are omitted from that column. The quantile regressions do not include fixed effects. Standard errors computed via cluster bootstrap (500 replications, clustered at the match level) in parentheses. The 1–2/3–6/7–11 split separates the pre-planned opening pair from partnerships whose composition is determined by the order of dismissals. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# T20I Median Permutation Inference

Table [\[tab:ri\]](#tab:ri) reports permutation inference on the T20I median regression coefficient. We reshuffle the mixed-hand indicator within matches 1,000 times and re-estimate the median regression for each draw. Because hand composition is not randomly assigned and the permutations are sampled rather than enumerated, the reported value is a Monte Carlo permutation $p$-value under an assumed within-match exchangeability of hand labels: the fraction of permuted coefficients at least as large in absolute value as the observed estimate.

l d2.4 &\
Observed $\hat{\beta}_{0.50}$ (mixed hand) &\
Monte Carlo $p$-value (two-sided) &\
Number of permutations &\

*Notes:* Monte Carlo permutation inference on the T20I median regression from the main paper. The mixed-hand indicator is permuted 1,000 times within matches. The Monte Carlo permutation $p$-value is the proportion of permuted estimates with $|\hat{\beta}^{\text{perm}}| \geq |\hat{\beta}^{\text{obs}}|$.

# Rolling Average Quality Sensitivity

Table [\[tab:quality_sensitivity\]](#tab:quality_sensitivity) restricts the sample to partnerships in which each batsman has played at least 10 prior international matches in the relevant format, so that the rolling batting average used as a quality control is measured with reasonable precision. The table uses the preferred controls. Noisy quality measures in early-career observations induce residual-confounding bias in the mixed-hand coefficient of ambiguous sign; this restriction is the operative check that such bias is not driving the results.

l d2.4 d2.4 d2.4 & & &\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$p$-value & & &\
Max. / min. pre-match avg. & & &\
Combined experience & & &\
Match $\times$ innings FE & & &\
$N$ & & &\

*Notes:* OLS regression of partnership runs on the mixed-hand indicator. Sample restricted to partnerships in which each batsman has played $\geq 10$ prior matches in the format. Controls follow the preferred specification: maximum and minimum pre-match batting average, combined experience, partnership number, and runs and wickets at the start of the partnership. Match $\times$ innings fixed effects included. Standard errors clustered at the match level in parentheses. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Power Analysis

Table [\[tab:power\]](#tab:power) reports the minimum detectable effect (MDE) at 80% power for each format, computed from the standard error of the mixed-hand coefficient in the main specification. This establishes what effect sizes our design can reliably detect, providing context for the null results. An MDE describes the effect size detected with 80% probability, not with certainty, and detectability against an exact-zero null is not the same as establishing that smaller effects are negligible. The lower panel therefore reports equivalence tests: two one-sided tests (TOST) of the preferred fixed-effects estimates against a margin of $\pm 1$ run – roughly 3 to 5 per cent of mean partnership runs, and the “about one run” bound the main text quotes – with a sensitivity margin of $\pm 1.5$ runs. Non-equivalence is rejected in favour of effects inside the margin in every format at both margins.

l d2.4 d2.4 d2.4 & & &\
SE of $\hat{\beta}$ (mixed hand) & & &\
MDE (runs) & & &\
Mean partnership runs & & &\
MDE as % of mean & & &\
TOST $p$-value, margin $\pm 1$ run & & &\
TOST $p$-value, margin $\pm 1.5$ runs & & &\

*Notes:* Minimum detectable effect computed as $\text{MDE} = (z_{0.975} + z_{0.80}) \times \text{SE} \approx 2.80 \times \text{SE}$, where $z_{0.975} = 1.96$ and $z_{0.80} = 0.84$. SE is from the preferred specification with match $\times$ innings fixed effects and maximum and minimum pre-match average as quality controls, and matches the fixed-effects columns of Table 4 of the main paper. MDE as % of mean expresses the detectable effect relative to mean partnership runs in the format. TOST rows report the larger of the two one-sided $p$-values for the null that the true effect lies outside $\pm$ the stated margin, computed from the same estimates and standard errors; rejection indicates statistical equivalence within the margin. The equivalence conclusion applies to partnership runs; strike rate and balls faced are assessed separately in Table 8 of the main paper and Table B12.

# Formal P4 Test – Pooled Formats

Table [\[tab:pooled\]](#tab:pooled) tests Prediction 4 formally. P4 asserts that the mixed-hand effect is larger in formats where the strike rotates more often, so the test is whether the format-specific effects differ from one another.

The pooled specification requires qualification. Mean partnership runs are approximately a third lower in T20Is than in Tests, and a pre-match batting average of 40 has a different interpretation in each format. A pooled regression that imposes a *common* set of control coefficients on all three formats therefore constrains the quality gradient to be identical when it is not, and the resulting format differences are attributed to the variables that vary with format, including the mixed-hand interaction. We estimate the pooled model with every control interacted with format, which is algebraically equivalent to estimating the three formats separately while still permitting a joint test of equality. The coefficients therefore reproduce Table 4 of the main paper exactly.

l d2.4 &\
Mixed hand (LR) $\times$ Tests &\
&\
Mixed hand (LR) $\times$ ODIs &\
&\
Mixed hand (LR) $\times$ T20Is &\
&\
$p$-value: joint nullity of all three &\
$p$-value: T20Is $=$ Tests &\
$p$-value: ODIs $=$ Tests &\
All controls interacted with format &\
Match $\times$ innings FE &\
$N$ &\

*Notes:* OLS pooling all three formats with every control (maximum and minimum pre-match average, combined experience, partnership number, runs and wickets at the start of the partnership) interacted with format, so that no cross-format restriction is imposed on the quality gradient. Match $\times$ innings fixed effects absorb all match-format-innings variation. Equality tests are Wald tests on the format-specific mixed-hand coefficients. $N$ is below the full sample because singleton fixed effects are dropped. Standard errors clustered at the match level in parentheses. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

No format-specific effect is distinguishable from zero, and no pair of effects is distinguishable from each other. These are failures to reject rather than a formal rejection of P4’s predicted ordering – the point estimates place T20Is highest, and rejecting the ordering outright would require a test of its inequality restrictions – but the data provide no support for P4. Imposing a common quality gradient instead – a single set of control coefficients across formats – yields an interaction of $+2.57$ ($p<0.001$) and changes the Tests coefficient by more than one run. Both are consequences of constraining control coefficients that differ by format to take a single value.

# Cox Proportional Hazards Assumption Test

Table [\[tab:cox_ph\]](#tab:cox_ph) reports the Schoenfeld residual test for the proportional hazards assumption in the Cox models from the main paper. A significant test statistic indicates that the hazard ratio for the mixed-hand indicator varies over time (balls faced), violating the proportional hazards assumption.

l d2.4 d2.4 d2.4 & & &\
\
$\chi^2$ & & &\
df & & &\
$p$-value & & &\
\
$\chi^2$ & & &\
$p$-value & & &\

*Notes:* Schoenfeld residual test of the proportional hazards assumption applied to the Cox models from the main paper. The test for the mixed-hand indicator assesses whether the hazard ratio for mixed-hand partnerships varies with time (balls faced). The global test assesses proportionality for all covariates jointly. A significant $p$-value indicates violation of the proportional hazards assumption. For Tests, the mixed-hand coefficient shows time-varying behaviour ($p = 0.028$): a constant hazard ratio may not adequately summarise the Test survival relationship over partnership duration, and without estimates permitting time variation we cannot rule out offsetting effects at different durations. The Test survival estimate should accordingly be read as uninformative rather than as evidence of no duration effect; the partnership-runs results are unaffected. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Multiple Hypothesis Testing Corrections

Table [\[tab:mht\]](#tab:mht) applies Benjamini–Hochberg (BH) corrections to the partnership-level outcome margins. We test the mixed-hand hypothesis separately for three formats and three outcomes – partnership runs, balls faced and partnership strike rate – so the probability of at least one spurious rejection rises with the number of tests. All nine estimates come from the same preferred specification (maximum and minimum pre-match average, combined experience, partnership number, runs and wickets at the start of the partnership, match $\times$ innings fixed effects, standard errors clustered by match). The BH procedure controls the false discovery rate at 5%. We also report Monte Carlo permutation $p$-values for the partnership runs outcome.

One raw $p$-value is below 5%: partnership strike rate in Tests, where mixed-hand pairs score 1.08 runs per 100 balls faster ($p = 0.013$). It does not survive correction ($\text{BH} = 0.114$), it is the only rejection among nine tests, and it occurs in the format with the least frequent strike rotation, which is the opposite of what P4 predicts. We report it for completeness and draw no inference from it.

ll d2.4 d1.4 d1.4 d1.4 Outcome & Format & & & &\
Partnership runs & Tests & & & &\
Partnership runs & ODIs & & & &\
Partnership runs & T20Is & & & &\
&\
Balls faced & Tests & & & &\
Balls faced & ODIs & & & &\
Balls faced & T20Is & & & &\
Strike rate & Tests & & & &\
Strike rate & ODIs & & & &\
Strike rate & T20Is & & & &\

*Notes:* Benjamini–Hochberg adjusted $p$-values controlling the false discovery rate at 5%. All nine estimates come from the same preferred specification, controlling for the maximum and minimum pre-match average, combined experience, partnership number, and runs and wickets at the start of the partnership, with match $\times$ innings fixed effects and standard errors clustered at the match level. The partnership-runs coefficients reproduce Table 4 of the main paper and the Tests balls-faced coefficient reproduces Table 8. Every adjusted $p$-value is $\geq 0.11$, so no individual test rejects at the 5% level after accounting for multiple comparisons. Permutation $p$-values are two-sided Monte Carlo values (10,000 reshuffles of hand composition within match $\times$ innings cells, preferred specification) for the partnership runs outcome; see Table 9 of the main paper.

# Additional Robustness

Table [\[tab:robustness\]](#tab:robustness) collects additional robustness checks: (i) excluding short partnerships ($< 5$ balls); (ii) including debutants, who are excluded from the main sample because they have no pre-match statistics – they enter with a debutant indicator and their missing quality controls set to zero, so no post-match information is used; (iii) using log partnership runs as the dependent variable; (iv) Poisson regression; and (v) restricting the sample to matches from 2006 onward, so that career statistics are initialised within the 2001–2026 coverage window for most observed players. The null finding persists across all alternative specifications.

l d2.4 d2.4 d2.4 & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
IRR (mixed hand) & & &\
& & &\
$N$ & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
Avg. partnership quality & & &\
Match $\times$ innings FE & & &\

*Notes:* Each panel reports the coefficient on the mixed-hand indicator from a different robustness specification. Panel (i) excludes partnerships lasting fewer than 5 balls. Panel (ii) includes debutants: because debutants have no pre-match statistics, their quality controls are set to zero and a debutant indicator is included, so the specification uses no information from the current or later matches. Panel (iii) uses $\log(\text{partnership runs} + 1)$ as the dependent variable. Panel (iv) reports incidence rate ratios (IRR) from Poisson regression. Panel (v) restricts the sample to matches from 1 January 2006 onward and uses the preferred controls (maximum and minimum pre-match average, combined experience). Panels (i)–(iv) include match $\times$ innings fixed effects and average partnership quality controls. Standard errors clustered at the match level in parentheses. The null finding is robust to all alternative specifications. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# AKM-Style Batsman Fixed Effects

Table [\[tab:akm\]](#tab:akm) presents an AKM-style specification that includes individual batsman fixed effects alongside match $\times$ innings fixed effects. By absorbing permanent batsman ability, this specification tests whether the *same batsman* performs differently when paired in a mixed-hand versus same-hand partnership. The symmetric batsman identifiers (Batsman 1 $=$ alphabetically first, Batsman 2 $=$ second) ensure that the fixed effects are identified regardless of which batsman is on strike.

l d2.4 d2.4 d2.4 & & &\
$\hat{\beta}$ (mixed hand) & 0.536 & -0.310 & -0.242\
& (0.703) & (0.546) & (0.490)\
Match $\times$ innings FE & & &\
Batsman 1 FE & & &\
Batsman 2 FE & & &\
$N$ & & &\

*Notes:* OLS regression of partnership runs on the mixed-hand indicator with match $\times$ innings fixed effects and individual batsman fixed effects (symmetric identifiers: Batsman 1 $=$ alphabetically first name, Batsman 2 $=$ second). This AKM-style specification absorbs permanent batsman ability, testing whether the same batsman performs differently in mixed-hand versus same-hand partnerships. Standard errors clustered at the match level in parentheses. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Decomposed Strike-Change Mechanism Test

Table [\[tab:strike_decomp\]](#tab:strike_decomp) decomposes the strike-changed indicator into three components: (i) within-over rotation (odd-run switches with the same bowler continuing), which provides the cleanest test of the bowler-disruption hypothesis; (ii) over-boundary rotation (the bowler changes at the end of the over); and (iii) post-wicket arrivals (a new batsman enters after a dismissal). The switching-cost hypothesis predicts the strongest effect on within-over rotation, where the bowler must immediately adjust mid-over.

l d2.4 d2.4 d2.4 & & &\
\
$\quad$ LR $\times$ within-over & -0.000 & -0.003 & -0.007\
& (0.005) & (0.005) & (0.009)\
$\quad$ LR $\times$ over-boundary & -0.005 & 0.007 & 0.008\
& (0.006) & (0.007) & (0.015)\
$\quad$ LR $\times$ post-wicket & -0.007 & -0.001 & -0.014\
& (0.013) & (0.012) & (0.015)\
Match $\times$ innings FE & & &\
Bowler FE & & &\
Batter quality controls & & &\

*Notes:* Ball-level OLS regressions. Dependent variable: runs scored off the ball. Strike changes are decomposed into three mutually exclusive categories: within-over rotation (odd-run switch, same over and bowler), over-boundary rotation (striker changes at the end of the over), and post-wicket arrivals (new batsman after a dismissal). All three main effects and their interactions with LR are included. Standard errors two-way clustered on match and bowler in parentheses. Two caveats: the LR $\times$ post-wicket interaction classifies the composition of the new pair, not whether the incoming striker’s hand differs from the previous striker’s, so it does not isolate hand-specific post-wicket adjustment; and the within-over category conditions on an endogenous odd-run event, so it identifies a post-switch association rather than an exogenous adaptation cost. The LR $\times$ within-over interaction remains the cleanest available test of the switching-cost hypothesis, and it is statistically insignificant in all formats. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Multiway Clustering Sensitivity

Table [\[tab:clustering\]](#tab:clustering) reports how standard errors on the mixed-hand coefficient change under alternative clustering schemes. The baseline clusters at the match level. We progressively add batsman-level clusters (using symmetric identifiers) for the partnership-level specification and a batsman cluster for the ball-level specification.

l d2.4 d2.4 d2.4 & & &\
\
Match only & 0.506 & 0.348 & 0.256\
Match + Batsman 1 & 0.479 & 0.403 & 0.278\
Match + Batsman 1 + Batsman 2 & 0.503 & 0.384 & 0.291\
\
Match + Bowler & 0.004 & 0.004 & 0.008\
Match + Bowler + Batter & 0.005 & 0.005 & 0.008\

*Notes:* Each cell reports the standard error on the mixed-hand coefficient (the mixed-hand indicator for partnership-level, LR at crease for ball-level) under the indicated clustering scheme. Partnership-level specifications include match $\times$ innings FE, average partnership quality, and standard controls. Ball-level specifications include match $\times$ innings FE and bowler FE with standard batter quality controls. Batsman identifiers are symmetric (alphabetically ordered). Because the same batsman can appear as Batsman 1 with one partner and Batsman 2 with another, two-way clustering on the slot identifiers does not capture covariance across such cross-slot observations, so the table establishes robustness to the indicated schemes rather than to all dependence induced by recurring batsmen. The point estimates are identical across clustering schemes; only standard errors differ.

# Alternative Bowler Experience Measure

Table [\[tab:bowler_abs\]](#tab:bowler_abs) repeats the bowler experience interaction test from Table [\[tab:bowler_exp\]](#tab:bowler_exp) using an absolute measure of left-hander experience (total deliveries bowled to left-handers prior to the match) instead of the proportional measure (fraction of deliveries to left-handers). The absolute measure captures whether sheer volume of left-hander experience matters for the switching-cost mechanism.

l d2.4 d2.4 d2.4 & & &\
\
$\quad$ Q2 & -0.013 & 0.017 & -0.007\
& (0.011) & (0.013) & (0.025)\
$\quad$ Q3 & -0.006 & 0.005 & -0.020\
& (0.011) & (0.013) & (0.025)\
$\quad$ Q4 & -0.007 & 0.005 & 0.000\
& (0.012) & (0.013) & (0.024)\
Match $\times$ innings FE & & &\
All lower-order interactions & & &\

*Notes:* Ball-level OLS regressions. Dependent variable: runs scored off the ball. Bowler LH absolute experience quartile measures the quartile of the bowler’s total deliveries bowled to left-handers prior to the current match (Q1 = least experienced, omitted; Q4 = most experienced). Only the key triple interaction coefficients are reported; all lower-order interactions and main effects are included. Standard errors two-way clustered on match and bowler in parentheses. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Non-Opening Partnerships and Position Subsamples

Table [\[tab:nonopeners\]](#tab:nonopeners) complements the opening-partnership subsample in Table [\[tab:openers\]](#tab:openers). The hand composition of non-opening partnerships is difficult for a team to engineer: which pair bats together depends on which batsman is dismissed first, an event neither side can predict. Non-opening partnerships therefore admit the full match $\times$ innings fixed-effects specification and are, on this logic, the subsample least subject to deliberate ex-ante selection. We report the full non-opening subsample and, separately, partnerships whose lower batsman batted at positions 3–6 and at positions 7–11. A pooled model with match fixed effects and a mixed-hand $\times$ opener interaction tests whether the mixed-hand effect differs between opening and non-opening partnerships; it does not, in any format ($p = 0.88$ in Tests, $0.60$ in ODIs, $0.85$ in T20Is).

l d2.4 d2.4 d2.4 & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
$\hat{\beta}$ (mixed hand) & & &\
& & &\
$N$ & & &\
\
$p$-value (interaction) & & &\

*Notes:* OLS regressions of partnership runs on the mixed-hand indicator with the preferred specification (max and min pre-match average, combined experience, partnership number dummies, match-situation controls, match $\times$ innings fixed effects). Panel A includes all partnerships for wickets 2–10. Panels B and C split non-opening partnerships by the batting position of the later-arriving batsman: positions 3–6 and 7–11. Opening-partnership estimates appear in Table [\[tab:openers\]](#tab:openers). The equality test reports the $p$-value on the mixed-hand $\times$ opener interaction from a pooled model with match fixed effects (the finest fixed effects under which the opening pair remains identified). Standard errors clustered at the match level in parentheses. Reported $N$ is the estimation sample after singleton fixed-effect cells are dropped. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Bowler Style: Pace vs Spin and Bowling Arm

Table [\[tab:bowler_style\]](#tab:bowler_style) tests whether the switching-cost mechanism is moderated by bowler style. Spin bowlers switch their line and angle more routinely than pace bowlers, and left-arm bowlers spend most of their careers bowling to opposite-handed batsmen, so both groups might absorb a left–right switch more easily. Panel A interacts the mechanism term (LR $\times$ strike changed) with bowler type (pace vs spin) and, separately, with bowling arm (left vs right). Panel B estimates the mechanism interaction within each of the four bowler classes. Because captains choose which bowler bowls to which batsmen, bowler deployment is itself an equilibrium outcome; these estimates describe moderation in the field, not intrinsic differences between bowler types.

l d2.4 d2.4 d2.4 & & &\
\
$\times$ spin (vs pace) & & &\
& & &\
$\times$ right arm (vs left) & & &\
& & &\
\
Right-arm pace & & &\
& & &\
Left-arm pace & & &\
& & &\
Right-arm spin & & &\
& & &\
Left-arm spin & & &\
& & &\

*Notes:* Ball-level OLS regressions. Dependent variable: runs scored off the ball. Panel A reports the triple-interaction coefficient from fully saturated models (all lower-order terms included) that interact LR $\times$ strike changed with bowler type (pace vs spin, spin coefficient shown) or bowling arm (right vs left, right-arm coefficient shown). Panel B reports the LR $\times$ strike changed coefficient estimated separately within each bowler class. All models include batter quality controls, match $\times$ innings and bowler fixed effects; standard errors two-way clustered on match and bowler in parentheses. Bowler type is missing for about 3–7% of deliveries and bowling arm for about 6–14%, depending on format; these deliveries are excluded. The strike-changed indicator is the composite measure, which includes over-boundary and post-wicket changes that need not confront the same bowler with an immediate change of facing hand, so these estimates describe moderation of the composite association rather than class-specific responses to the immediate switching event. Sixteen of the eighteen Panel B and Panel A coefficients are insignificant; the smallest raw $p$-value (0.011, left-arm pace in T20Is) has a Benjamini–Hochberg adjusted value of 0.21 across the eighteen tests, so no moderation result survives correction. $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

# Wides and No-Balls

If bowlers – fast bowlers in particular – struggle to adjust their run-up and line when the striker’s hand changes, the difficulty should show up directly in bowling errors: wides and no-balls. Table [\[tab:wides\]](#tab:wides) regresses indicators for a wide and for a no-ball on the mixed-hand indicator, the strike-change indicator and their interaction, separately for pace and spin bowlers. The sample includes illegal deliveries. Coefficients and base rates are expressed per 1,000 deliveries.

ll d2.5 d2.3 d2.5 d2.3 d3.1 & & & &\
(lr)3-4 (lr)5-6 Outcome & Bowler & & & & &\
\
Wide & Pace & 0.12 & 0.17 & -0.32 & 0.29 & 3.6\
Wide & Spin & -0.11 & 0.08 & 0.05 & 0.11 & 0.4\
No-ball & Pace & -0.22 & 0.31 & -0.29 & 0.45 & 8.9\
No-ball & Spin & 0.05 & 0.18 & 0.12 & 0.24 & 2.2\
\
Wide & Pace & 1.58^\*\*\* & 0.56 & 0.61 & 0.78 & 28.7\
Wide & Spin & 0.25 & 0.64 & 0.87 & 0.78 & 13.2\
No-ball & Pace & 0.03 & 0.27 & -0.36 & 0.34 & 5.4\
No-ball & Spin & 0.00 & 0.16 & 0.61^\*\*\* & 0.20 & 1.2\
\
Wide & Pace & 0.33 & 1.37 & 1.06 & 1.65 & 45.5\
Wide & Spin & 2.11^\* & 1.17 & 0.63 & 1.25 & 22.4\
No-ball & Pace & 0.10 & 0.42 & -0.03 & 0.53 & 6.0\
No-ball & Spin & 0.36 & 0.31 & -0.20 & 0.35 & 1.7\

*Notes:* Ball-level linear probability models, scaled to effects per 1,000 deliveries. Each row reports, from one regression, the coefficient on LR at crease and on LR $\times$ strike changed. All models include the strike-changed main effect, batter quality controls, match $\times$ innings and bowler fixed effects; standard errors two-way clustered on match and bowler. The sample includes illegal deliveries. The base rate is the sample mean of the outcome per 1,000 deliveries. The strike-changed indicator is the composite measure, which includes over-boundary and post-wicket changes that need not confront the same bowler with an immediate change of facing hand. The mechanism interaction (LR $\times$ strike changed) is insignificant for pace bowlers in every format and outcome. Two of the twenty-four reported coefficients are significant at the 5% level. The pace-bowler wide effect in ODIs ($+1.6$ per 1,000 deliveries, a 5.5% increase on the base rate) is a level difference unrelated to strike changes. The spin-bowler no-ball interaction in ODIs ($+0.61$ per 1,000, against a base rate of 1.2) is of the form the mechanism predicts; it is the only significant interaction among the eighteen strike-change interactions estimated across these outcomes (including the combined illegal-delivery outcome), and its Benjamini–Hochberg adjusted $p$-value within that family is 0.050 – on the boundary of conventional significance after correction. It appears for spin rather than the pace bowlers the run-up argument concerns, and has no counterpart in wides, in other formats, or in the scoring results (Table B19). $^{*}$ $p<0.10$, $^{**}$ $p<0.05$, $^{***}$ $p<0.01$.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Department of Economics, Stellenbosch University. Email: <krigesiebrits@sun.ac.za>.

[^3]: This is the supplementary material for Fourie, Johan, and Krige Siebrits. 2026. “Invisible Handedness: The Myth of Left–Right Batting Partnerships.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of Anthropic’s Claude Fable and OpenAI’s Codex Sol, which we used for coding, editing and the verification of all results, with each model independently auditing the other’s output. Cite the paper, not this supplement.
