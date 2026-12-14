---
abstract: |
  Whether experienced professionals choose the strategy that maximises their chance of success is hard to test, because decisions and their outcomes are rarely recorded together. We study the follow-on in cricket. If the side batting first leads after both first innings by at least a statutory margin, its captain may enforce the follow-on and make the opponent bat again immediately. The decision and its outcome have been recorded for more than 125 years. Using 22,113 first-class matches from 1900 to 2025, we use the margin in a fuzzy regression discontinuity design. Conventional estimates imply that enforcing raises the probability of winning and lowers the probability of losing. Yet captains enforce far less than earlier generations did. Because the side batting second can bat to stay below the margin, bounds that allow for this sorting include both positive and negative effects. A matched event study finds that the response to the rare defeat after enforcing lasts less than a year, so personal experience does not explain the decline. The findings suggest that professionals overweight rare and conspicuous failures, and show that, in natural experiments, rules that create discontinuities also create incentives to avoid them.
author:
- Johan Fourie[^1]
bibliography: refs.bib
reference-section-title: References
title: Do Cricket Captains Maximise Winning? Evidence from 125 Years of the Follow-On Rule[^2]
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_DoCricketCaptains_v1.pdf.


**Keywords:** follow-on; regression discontinuity; experience effects; sports economics; managerial decision-making

**JEL codes:** D81; D91; L83; Z20

# Introduction

Economists have long asked whether experienced professionals choose the strategy that maximises their chance of success. The question is hard to test inside firms, where the decision, the information behind it and the outcome that follows are rarely recorded together. Professional sport records all three. Strategic choices in sport have therefore become a standard test of optimising behaviour, with the recurring finding that decision-makers avoid an aggressive option with a higher expected payoff when its failure would be rare and conspicuous (Romer 2006; Walker et al. 2018).

The follow-on in cricket is such a choice. In a first-class match each side has two innings (turns at batting), normally in the order side A, side B, side A, side B. If side A bats first and its first-innings lead reaches the margin fixed in the Laws of Cricket, the captain of A may enforce the follow-on. Side B bats its second innings immediately, so the order becomes A, B, B, A. Enforcing means choosing this option; the captain may also decline and bat again in the normal order. The match does not end when B has batted twice. If the two innings of B together fall short of the first innings of A, A wins without batting again; otherwise A bats last and needs only the runs to overtake B. Matches have a fixed number of scheduled days and unfinished matches are drawn, so enforcing saves A time. Captains cite two risks. The bowlers of A must bowl two innings in succession, and A may have to bat last. Only three Test matches since 1900 have ended in defeat for the enforcing side, yet enforcement among eligible captains has fallen from 77 per cent in 1950–1979 to 55 per cent since 2010.

We make two contributions. First, we use the statutory margin in a fuzzy regression discontinuity design to estimate the effect of enforcing. An earlier study models 391 Tests and finds no measurable effect (Scarf and Akhtar 2011); our design separates the decision from the lead and shows where strategic sorting limits that comparison. Second, we ask whether the decline reflects experience effects. Personal experience of rare adverse events changes economic behaviour for years (Malmendier and Nagel 2011; Malmendier 2021). A captain who enforces and loses experiences the feared outcome directly, so the follow-on is a field test of that mechanism among professionals. We also correct a classification error. Only the side batting first may enforce. Counting first-innings leads by either side overstates eligible matches by two thirds.

# Data

The DAFT database covers men’s Test cricket and domestic first-class competitions in England, Australia, New Zealand, South Africa, the West Indies, Pakistan and Ireland. We use 22,113 competitive matches from 1900 to 2025, with 4,227 eligible and 2,743 enforced. We exclude tour and university fixtures and the 1961–1962 County seasons, when the follow-on was suspended.

# Empirical strategy

The statutory margin was 150 runs for matches of three days or more in 1900–1979; from 1980 it is 200 for five days or more and 150 for three or four days. The margin identifies the effect in every match. We measure the first-innings lead of the side batting first minus that match’s margin, $x_m$, so eligibility is $\mathbf{1}[x_m\geq0]$. Matches in which this lead ends just above the margin and matches in which it ends just below are otherwise similar. Only in the first group may the captain enforce. Dividing the increase in winning at the margin by the increase in enforcing gives the effect for matches near the margin and captains who enforce when the rule allows it. We estimate this local average treatment effect by local linear fuzzy regression discontinuity with a triangular kernel and robust bias-corrected inference (Calonico et al. 2014).

The side batting second knows the deficit and can bat to stay just below the margin, so matches either side may not be similar. This sorting can bias the comparison. We test for sorting with the local polynomial density test of Cattaneo et al. (2020), drop matches closest to the margin (donut estimates) and bound the effect using the partial-identification method of Gerard et al. (2020).

For the behavioural analysis, treated events are the 34 matches in which a team enforced and lost, matched without replacement to non-losing enforcements within competition, two seasons and 60 runs of the lead (Fadlon and Nielsen 2021). We observe each team for five years either side, with matched-set by team and matched-set by event-year fixed effects, a flexible lead control and scheduled match length. Because 34 treated events make team-clustered inference unreliable (MacKinnon et al. 2023), we also use within-set randomisation inference and test inversion (supplemental appendix, Section 4.2). Defeats are not randomly assigned. The design remains observational.

# Results

Figure [1](#fig:rule)(a) shows that enforcement rises sharply at the margin. From 1980, Tests show no enforcement at leads of 150 to 199 and a sharp rise at 200, while domestic enforcement still rises at 150. The 1980 change is not the source of our estimate. It checks that the rule, rather than the lead, determines enforcement (supplemental appendix, Section 3.3). Alone, the change cannot identify the winning effect, because only 48 pre-1980 Tests scheduled for five days or more had leads of 150 to 199 and Test and domestic win rates diverged where eligibility did not change. Figure [2](#fig:rd) and Table [1](#tab:rd) report the estimates. Enforcing raises the probability that the side batting first wins by 24.0 percentage points (standard error 5.3), lowers its loss probability and makes a decisive result more likely, consistent with saving time. These estimates apply to matches near the margin and to captains who enforce only because the rule allows it.

**(a)**\
![image](fig1a_discontinuity.pdf)\
**(b)**\
*[Figure not reproduced here — see JF_DoCricketCaptains_v1.pdf]*
Follow-on enforcement by first-innings lead (a) and among eligible captains by decade, with 95 per cent bands (b). Unit of observation is the match. Sample: 22,113 competitive first-class matches, 1900–2025.

*[Figure not reproduced here — see JF_DoCricketCaptains_v1.pdf]*
Outcomes by distance from the statutory margin, with five-run bin averages and local linear fits. The discontinuities give the conventional reduced-form estimates. Unit of observation is the match.

| Outcome | All matches | Test matches |
|:---|:--:|:--:|
| *Panel A. First stage* |  |  |
| Enforced the follow-on | 0.547\*\*\* (0.026) | 0.438\*\*\* (0.066) |
| *Panel B. Reduced form: effect of eligibility* |  |  |
| Side batting first wins | 0.136\*\*\* (0.030) | 0.068 (0.074) |
| Side batting first loses | $-$0.068\*\*\* (0.016) |  |
| Match reaches a result | 0.062\*\* (0.027) |  |
| *Panel C. Fuzzy estimate* |  |  |
| Side batting first wins | 0.240\*\*\* (0.053) | 0.161 (0.177) |
| Side batting first loses | $-$0.122\*\*\* (0.029) |  |
| Match reaches a result | 0.107\*\* (0.047) |  |

Fuzzy regression discontinuity estimates; robust bias-corrected standard errors in parentheses. Unit of observation is the match. Effective samples for the all-match fuzzy estimates are 7,026 (win), 6,522 (loss) and 9,137 (result); the Test win sample is 1,070. \*\*\* p $<$ 0.01, \*\* p $<$ 0.05.

Test-only estimates are too imprecise to interpret. Pooled or split at 1980, few Tests have leads near the margin. The sample contains 2,548 Tests against 19,565 domestic matches, giving an effective Test win sample of 1,070 versus 7,026 overall. The Test estimate of 0.161 (standard error 0.177) has the same positive sign as the pooled estimate, so its insignificance reflects low precision rather than a zero effect.

The feared outcome is rare. Enforcing sides lost 1.3 per cent of domestic matches and 0.9 per cent of Tests. Eligible sides that declined lost 9.1 and 1.1 per cent respectively. These are descriptive comparisons.

Sorting is present. There are more matches just below the margin than just above it, and the density test rejects the absence of sorting. Dropping matches within five runs of the margin changes the estimate little. The excess density implies that about a third of matches just below the margin may have avoided eligibility, and the range of effects consistent with the data, called the identified set, includes zero (supplemental appendix, Section 3.1). The conventional estimates support enforcing, and the bounds that allow for sorting include both gains and losses.

Figure [3](#fig:event) and Table [2](#tab:event) report the behavioural event study. Teams that enforced and lost enforce markedly less in the first year afterwards, then return towards their earlier rate. The five-year average is near zero and pre-event coefficients are jointly indistinguishable from zero. The response appears short-lived. The annual estimates are imprecise, so the first-year fall is suggestive.

*[Figure not reproduced here — see JF_DoCricketCaptains_v1.pdf]*
Enforcement around a defeat after enforcing relative to matched controls, with team-clustered intervals. Coefficients compare that team with matched teams that enforced and did not lose. Year 0 is the first 365 days after the defeat. Unit of observation is the team-year; 34 treated events.

| Window | Estimate | Std. error | Rand. p | 95% interval |
|:---|:--:|:--:|:--:|:--:|
| First post-event year | $-$0.252 | 0.107 | 0.053 | \[$-$0.461,$-$0.043\] |
| Five-year average | $-$0.035 | 0.046 | 0.498 | \[$-$0.140,0.070\] |

Change in the probability of enforcing after a team enforced and lost. Unit of observation is the team-year; 34 treated events. Standard errors clustered on team; randomisation p-values from 2,000 within-matched-set reassignments of the defeat.

# Conclusion

The conventional regression discontinuity estimates support enforcing. Wins rise, losses fall and more matches reach a result. That reading assumes matches just either side of the margin are comparable. Opponents can bat to stay below the margin, and bounds that allow for sorting include zero. Though the data cannot support a causal answer that is robust to sorting, it does provide qualified evidence for enforcing.

The estimates therefore have a practical reading. Modern captains decline far more often than earlier generations, yet nothing in our results supports that caution. If the estimates are correct, a captain who declines near the margin forgoes a substantial probability of winning. Even descriptively, eligible sides that declined lost more often than sides that enforced. Professional captains appear to overweight a rare and conspicuous failure, as American football coaches do on fourth down (Romer 2006).

A defeat after enforcing appears to reduce enforcement during the next year. The reduction is not detectable over five years. We therefore find no evidence that personal experience accounts for a decline lasting several decades. In household finance, personal experience of rare events changes behaviour for decades (Malmendier and Nagel 2011); captains decide often and receive immediate feedback, which may shorten the effect of any single match. The interval in Table [2](#tab:event) nevertheless includes a moderate lasting fall. The event study has only 34 treated events and conditions on an observed defeat, so its short-run estimate is suggestive. In the supplemental appendix we test whether any response is personal to the losing captain or appears in rival teams (Section 4.3). Estimates are similar whether that captain stays or changes, and rivals show no detectable change after another team’s defeat. A shared norm based on indirect experience (Alfonsi et al. 2026) may explain the trend, but our design cannot identify it.

Finally, the setting also provides a methodological lesson. A statutory margin, a recorded decision and thousands of repetitions are the conditions economists seek in a natural experiment. The same strategic play that makes the decision worth studying weakens the design, because opponents can avoid the margin. Rules that create discontinuities also create incentives to avoid them.

# Data availability

The derived match-level data and replication code are available at <https://github.com/johanfourieza/research/tree/main/2026/follow-on>. The licensed DAFT source files cannot be redistributed.

# References

Alfonsi, Livia, Gaia Dossi, and Thomas Monk. 2026. *Indirect Experience*. Working paper. Harvard Business School.

Calonico, Sebastian, Matias D. Cattaneo, and Rocío Titiunik. 2014. “Robust Nonparametric Confidence Intervals for Regression-Discontinuity Designs.” *Econometrica* 82 (6): 2295–326.

Cattaneo, Matias D., Michael Jansson, and Xinwei Ma. 2020. “Simple Local Polynomial Density Estimators.” *Journal of the American Statistical Association* 115 (531): 1449–55.

Fadlon, Itzik, and Torben Heien Nielsen. 2021. “Family Labor Supply Responses to Severe Health Shocks: Evidence from Danish Administrative Records.” *American Economic Journal: Applied Economics* 13 (3): 1–30.

Gerard, François, Miikka Rokkanen, and Christoph Rothe. 2020. “Bounds on Treatment Effects in Regression Discontinuity Designs with a Manipulated Running Variable.” *Quantitative Economics* 11 (3): 839–70.

MacKinnon, James G., Morten Ørregaard Nielsen, and Matthew D. Webb. 2023. “Cluster-Robust Inference: A Guide to Empirical Practice.” *Journal of Econometrics* 232 (2): 272–99.

Malmendier, Ulrike. 2021. “Experience Effects in Finance: Foundations, Applications, and Future Directions.” *Review of Finance* 25 (6): 1339–63.

Malmendier, Ulrike, and Stefan Nagel. 2011. “Depression Babies: Do Macroeconomic Experiences Affect Risk Taking?” *Quarterly Journal of Economics* 126 (1): 373–416.

Romer, David. 2006. “Do Firms Maximize? Evidence from Professional Football.” *Journal of Political Economy* 114 (2): 340–65.

Scarf, Philip, and Sohail Akhtar. 2011. “An Analysis of Strategy in the First Three Innings in Test Cricket: Declaration and the Follow-on.” *Journal of the Operational Research Society* 62 (11): 1931–40.

Walker, Jesse, Jane L. Risen, Thomas Gilovich, and Richard Thaler. 2018. “Sudden-Death Aversion: Avoiding Superior Options Because They Feel Riskier.” *Journal of Personality and Social Psychology* 115 (3): 363–78.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: I thank Ric Finlay and Jim Palfreyman, compilers of the DAFT database. The research received no external funding and I report no conflict of interest. This paper was created with the help of Anthropic’s Claude Code, OpenAI’s Codex and Google’s Gemini, which assisted with statistical code development, reproducibility and methods audits, and language editing; I reviewed and verified all analyses, results and text and take full responsibility for the content. Cite this paper as: Fourie, Johan. 2026. “Do Cricket Captains Maximise Winning? Evidence from 125 Years of the Follow-On Rule.” Working Paper, Department of Economics, Stellenbosch University.
