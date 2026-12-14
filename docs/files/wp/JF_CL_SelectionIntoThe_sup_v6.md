---
author:
- Johan Fourie[^1]
- Calumet Links[^2]
bibliography: references_v2.bib
reference-section-title: References
title: "*Selection into the Great Trek*: online appendix[^3]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_CL_SelectionIntoThe_sup_v6.pdf.


# Record Linkage Methodology

## The Challenge of Historical Record Linkage

Linking individuals across historical datasets presents well-known challenges (Feigenbaum 2016; Abramitzky et al. 2021; Bailey et al. 2020). The records share no unique identifier, and the 1825 census lists names without birth dates or other distinguishing information. Spelling variation is substantial, as names were transcribed by local officials with inconsistent orthography (e.g., Ackerman/Akkerman, Johan/Jan/Johannes, Gert/Gerhardus). Wife names pose additional complications because the census may record a wife’s married name while the Voortrekker records provide her maiden surname. Multiple individuals may share the same name, particularly with common Afrikaner surnames such as Botha, Du Plessis or Van der Merwe.

These challenges are compounded by the historical context. The Cape Colony’s record-keeping, while detailed for an early nineteenth-century colonial setting, was not designed for longitudinal tracking of individuals. The Voortrekker genealogical records, compiled retrospectively from diverse sources, contain their own inconsistencies and gaps.

## Classification Approach

We follow the approach of Rijpma et al. (2020) in using a Random Forest classifier for probabilistic record linkage. The procedure involves five steps: parsing the census names, blocking, feature engineering, training and threshold selection, and review.

#### Parsing the census names.

The digitized returns record the head and, where present, the wife in a single name field, in several layouts: the wife on the head’s line, on a continuation line, or in a separate column. A parser separates head and spouse in every district, identifies widows entered under the late husband’s name, and treats female-headed households and unresolved entries separately. Across the colony it recovers 6,385 named wives, 1,013 female heads (237 of them marked as widows) and 13 heads whose names cannot be resolved. The parser was audited against the source images before any link was made.

#### Blocking.

To reduce the computational burden of comparing every Voortrekker to every census record, we restrict candidate pairs to census heads whose surname matches the Voortrekker’s, exactly or approximately (the same Soundex code, or a Jaro-Winkler similarity of at least 0.92 once particles such as *van* and *du* are removed), so that variants such as Ackerman and Akkerman are compared. Each Voortrekker is compared with census records in the relevant district search set. For most records this is the declared origin district; for Somerset and Colesberg we expand the search to the historically relevant neighboring or parent districts used in the codebook crosswalk. Voortrekkers without an in-district proposal are then searched, on exact surnames, against heads outside their district search set. 1,131 of the 1,220 named records have at least one candidate.

#### Feature engineering.

For each candidate pair, we compute features capturing the similarity between the Voortrekker record and the census record:

- *Name distances*: Jaro-Winkler string similarity between the Voortrekker’s full name and the census name, and between the first names alone.

- *Wife name distances*: Jaro-Winkler similarity between the wives’ first names, and between the Voortrekker wife’s maiden surname and the census wife’s recorded name, allowing for a wife recorded under her married surname.

- *Spouse evidence*: Whether the wives’ names agree, contradict each other, or give missing or inconclusive evidence (for example, no wife on one side). As Rijpma et al. (2020, 116) note, “the absence of the wife makes it far harder to identify a link.”

- *Surname frequency*: The relative frequency of the surname in the district, capturing the informativeness of a match. A match on a rare surname like “Tregardt” is far more diagnostic than a match on “Botha.”

- *Initials and name length*: Whether the initials match, and the ratio of name lengths.

- *District match*: Whether the Voortrekker’s declared district matches the census district.

The classifier is given no household size, number of children or other census outcome.

#### Training data.

Training labels were assigned in two stages. First, four labelers (the two co-authors and two research assistants familiar with Afrikaans history) each evaluated a separate set of 250 candidate pairs, yielding 902 distinct labeled pairs. Because these labelers saw household composition, all 902 pairs, together with 150 pairs sampled from the full candidate set, were then reviewed independently by two language models (Anthropic’s Claude and OpenAI’s Codex), with both spouses’ names, dates and districts visible but no household counts, wealth or classifier scores. Where both models agreed with each other and with the first-stage label, the label stands; the authors decided the 207 pairs on which the models disagreed or departed from the first-stage label. Of the 1,052 pairs reviewed, 80 that remained uncertain are excluded, leaving 972 labeled pairs (160 matches). Of these, 910 arise as candidates in the linkage: 97 form the held-out audit sample and 813 (139 matches) are used for training and cross-validation.

#### Classifier and thresholds.

Because false positives are more costly than false negatives in our setting, we select thresholds by the $F_{0.5}$ score, which places greater weight on precision than on recall, from out-of-fold predictions in five-fold cross-validation. Folds are grouped by connected sets of Voortrekkers and census households, so that no person or household appears in both training and validation folds, and 15 percent of these sets are held out from training and tuning altogether as an audit sample. The acceptance rule depends on the spouse evidence. A pair whose wives’ names agree is accepted at the selected threshold ($0.60$), in the declared district or elsewhere. Pairs without comparable wives are accepted automatically only if a stricter threshold attains the target precision in cross-validation; in the final model no threshold does, so these pairs are never accepted automatically. Pairs whose wives’ names contradict each other are never accepted automatically. Each Voortrekker’s highest-scoring candidate becomes a proposal if it satisfies the acceptance rule. Every other scored pair within 0.15 of its rule’s threshold enters review; pairs without a finite threshold (those without a comparable wife and those whose wives contradict) are measured against the spouse threshold, so in the final model every pair scoring at least 0.45 is reviewed, whatever its spouse evidence.

#### Review.

All 923 distinct pairs, comprising classifier proposals, review-band pairs and supplementary candidate pairs identified by hand, were reviewed blind by the same two language models, which saw identity evidence alone: names, wives, birth and marriage years, districts and annotations, but no household counts, wealth or classifier scores. A proposal accepted by both models is linked (344 links). Every other pair that at least one model accepted was decided by the authors (225 links, 157 of them pairs the classifier did not propose); pairs that neither model accepted are not linked. The authors decided from a workbook of the same identity evidence, without household outcomes. Each census head is linked to at most one person; five men who appear twice in the returns, four of them because they moved between the 1823 and 1825 enumerations, are linked to their 1825 record, and their other record is excluded from the comparison group. The protocol, the code and every decision were hashed and locked before any estimate with these links was computed; the replication package documents the protocol and its implementation.

The final linkage contains 569 links to 569 census households: 417 through exact surname blocking within the district search set, 101 through approximate surnames, 50 outside the declared district, and 1 outside the candidate set, decided by the authors.

#### Census data handling.

Household records are identified from the layout of the returns, and a record is retained when it reports one adult settler man or one adult settler woman. The rule excludes a single entry, a firm in Albany recorded with two men and no woman; twelve further rows record children without adults. The retained returns contain 10,789 household records. We preserve the original blank-as-zero convention for quantities, parse unambiguous fractions, and leave unresolved annotations, date-formatted quantities and source anomalies missing. One household with a contradictory genealogical death date is excluded from both comparison groups, and five records that duplicate linked Trekker households (four men enumerated in both the Cradock 1823 and the Graaff-Reinet 1825 returns, and one double entry) are excluded from the comparison group, leaving 10,783 households; outcome-specific samples are smaller where quantities are unresolved. A screen for control households possibly repeated across returns, among heads with the same surname whose own and wives’ names both have a Jaro-Winkler similarity of at least 0.92, flags 44 records; dropping them, keeping the later return, leaves the conclusions unchanged (Table [9](#tab:sample_checks)). The screen does not establish that every flagged pair is the same household. Heads without a named wife cannot be screened this way.

## Match Rates and Quality

| District      | VT Records | Matched | Match Rate (%) |
|:--------------|-----------:|--------:|---------------:|
| Albany        |         48 |      18 |           37.5 |
| Beaufort      |        141 |      69 |           48.9 |
| George        |         31 |      14 |           45.2 |
| Graaff-Reinet |        210 |     124 |           59.0 |
| Somerset      |        421 |     187 |           44.4 |
| Stellenbosch  |          5 |       3 |           60.0 |
| Swellendam    |         83 |      39 |           47.0 |
| Uitenhage     |        193 |      99 |           51.3 |
| Unknown       |         60 |       0 |            0.0 |
| Worcester     |         28 |      16 |           57.1 |
| Total         |      1,220 |     569 |           46.6 |

Voortrekker Records and Match Rates by District

*Notes*: Records are named genealogy rows meeting the implemented pre-1810-or-unknown birth rule, by declared origin; multiple rows can share a genealogical identifier. Matched counts are final links. Unknown origin is retained in the denominator, though it supplies no district-blocked candidate. Somerset includes Cradock, Graaff-Reinet includes Colesberg, and Worcester includes Clanwilliam. The map shows the 1,160 records with a mapped origin.

Table [1](#tab:match_rates) reports match rates by declared origin among the 1,220 named records. The overall rate is 46.6 percent; among the 1,131 records with at least one census candidate it is 50.3 percent.

Figure [1](#fig:rf_importance) shows the variable importance of the linkage classifier. The similarity of the husbands’ names (initials, full name and first name) has the highest importance in the classifier, followed by the similarity of the wives’ first names and surnames; surname and name-pair frequency add further information. Importance describes the fitted classifier rather than independent evidence of historical identity.

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Mean decrease in Gini impurity for the fifteen most important features of the linkage classifier (spouse-assisted). Higher values indicate greater importance. Source: labeled candidate pairs (Appendix [1](#sec:app_methodology)).

*Alt text*: Horizontal bar chart of variable importance in the linkage classifier; the husbands’ name similarities rank highest.

Variable Importance in the Linkage Classifier

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Distribution of Random Forest probability scores for the final links. The dashed line marks the classifier threshold (0.60); links decided by the authors can lie below it. Source: final links (Appendix [1](#sec:app_methodology)).

*Alt text*: Histogram of classifier scores for the final links, with a dashed line at the threshold; most scores lie close to one.

Distribution of Match Scores

# Main Results by Design and Descriptive Statistics

This appendix reports each of the four research designs summarized in Table 1 in full and in a common format, together with descriptive statistics for the harmonized variable set. Tables [3](#tab:app_nn), [5](#tab:app_exact) and [6](#tab:app_family) report group means alongside differences; Table [4](#tab:app_fe) reports the district fixed-effects coefficients with robust standard errors.

| Variable                |  Mean  |  SD   |  Min   |  Max   |
|:------------------------|:------:|:-----:|:------:|:------:|
| *Livestock*             |        |       |        |        |
| Horses                  | 6.603  | 12.07 | 0.000  | 249.0  |
| Cattle                  | 30.56  | 51.54 | 0.000  | 1024.0 |
| Sheep                   | 198.7  | 474.1 | 0.000  | 6550.0 |
| *Labor*                 |        |       |        |        |
| Enslaved people         | 2.265  | 5.794 | 0.000  | 90.00  |
| Khoekhoe workers        | 2.387  | 4.735 | 0.000  | 54.00  |
| *Agriculture*           |        |       |        |        |
| Wheat sown (muids)      | 1.436  | 5.102 | 0.000  | 130.0  |
| Wheat reaped (muids)    | 14.95  | 60.08 | 0.000  | 1600.0 |
| Wine (leaguers)         | 1.464  | 8.318 | 0.000  | 207.0  |
| *Household composition* |        |       |        |        |
| Settler men             | 0.908  | 0.291 | 0.000  | 3.000  |
| Settler women           | 0.689  | 0.463 | 0.000  | 2.000  |
| Settler children        | 1.986  | 2.487 | 0.000  | 27.00  |
| Household size          | 3.582  | 2.786 | 1.000  | 29.00  |
| Children ratio          | 0.323  | 0.323 | 0.000  | 0.931  |
| *Composite*             |        |       |        |        |
| Wealth index            | 0.000  | 1.871 | -1.228 | 32.40  |
| Households              | 10,783 |       |        |        |

Descriptive Statistics, Full Estimation Sample

*Notes*: Up to 10,783 households in the census estimation sample; observations vary with non-missing outcomes. The wealth index is the first principal component described in Section 3; it explains 38.9 percent of the joint variance of its nine inputs.

| Variable                | VT mean | Non-VT mean | Difference | $p$-value |
|:------------------------|:-------:|:-----------:|:----------:|:-----------:|
| *Livestock*             |         |             |            |             |
| Horses                  |  5.627  |    5.770    |   -0.143   |    0.732    |
| Cattle                  |  43.32  |    43.45    |   -0.127   |    0.957    |
| Sheep                   |  355.2  |    365.3    |   -10.13   |    0.741    |
| *Labor*                 |         |             |            |             |
| Enslaved people         |  0.620  |    1.031    |   -0.411   |    0.001    |
| Khoekhoe workers        |  2.685  |    3.175    |   -0.491   |    0.055    |
| *Agriculture*           |         |             |            |             |
| Wheat sown (muids)      |  0.432  |    0.503    |   -0.071   |    0.189    |
| Wheat reaped (muids)    |  5.287  |    5.956    |   -0.669   |    0.325    |
| Wine (leaguers)         |  0.314  |    0.190    |   0.124    |    0.463    |
| *Household composition* |         |             |            |             |
| Settler men             |  1.000  |    0.930    |   0.070    | $<$0.001  |
| Settler women           |  0.820  |    0.743    |   0.077    | $<$0.001  |
| Settler children        |  2.696  |    2.412    |   0.284    |    0.054    |
| Household size          |  4.516  |    4.085    |   0.430    |    0.007    |
| Children ratio          |  0.425  |    0.386    |   0.039    |    0.029    |
| *Composite*             |         |             |            |             |
| Wealth index            |  0.020  |    0.102    |   -0.082   |    0.289    |

Design (1): Nearest Census Neighbors

*Notes*: Paired comparison of each matched Voortrekker to the households recorded immediately adjacent in the census, over the 539 of 569 matched households with at least one valid non-Voortrekker neighbor; $p$-values from paired two-sided $t$-tests.

| Variable                | Coefficient | Robust SE | $p$-value |
|:------------------------|:-----------:|:---------:|:-----------:|
| *Livestock*             |             |           |             |
| Horses                  |   -0.270    |   0.320   |    0.400    |
| Cattle                  |    0.400    |   2.082   |    0.848    |
| Sheep                   |    1.088    |   24.81   |    0.965    |
| *Labor*                 |             |           |             |
| Enslaved people         |   -0.521    |   0.089   | $<$0.001  |
| Khoekhoe workers        |   -0.481    |   0.209   |    0.022    |
| *Agriculture*           |             |           |             |
| Wheat sown (muids)      |   -0.156    |   0.046   | $<$0.001  |
| Wheat reaped (muids)    |   -2.082    |   0.568   | $<$0.001  |
| Wine (leaguers)         |    0.173    |   0.194   |    0.372    |
| *Household composition* |             |           |             |
| Settler men             |    0.059    |   0.003   | $<$0.001  |
| Settler women           |    0.106    |   0.018   | $<$0.001  |
| Settler children        |    0.514    |   0.114   | $<$0.001  |
| Household size          |    0.680    |   0.124   | $<$0.001  |
| Children ratio          |    0.071    |   0.014   | $<$0.001  |
| *Composite*             |             |           |             |
| Wealth index            |   -0.072    |   0.061   |    0.237    |

Design (2): Differences within Districts

*Notes*: Each row reports the coefficient on the Voortrekker indicator from a separate OLS regression with district fixed effects; $N \leq 10{,}783$ (up to 569 matched Voortrekker households). Heteroskedasticity-robust (HC1) standard errors.

| Variable                | VT mean | Non-VT mean | Difference | $p$-value |
|:------------------------|:-------:|:-----------:|:----------:|:-----------:|
| *Livestock*             |         |             |            |             |
| Horses                  |  5.638  |    5.946    |   -0.308   |    0.328    |
| Cattle                  |  43.68  |    43.38    |   0.299    |    0.894    |
| Sheep                   |  361.5  |    364.1    |   -2.579   |    0.921    |
| *Labor*                 |         |             |            |             |
| Enslaved people         |  0.629  |    1.134    |   -0.504   | $<$0.001  |
| Khoekhoe workers        |  2.667  |    3.174    |   -0.507   |    0.016    |
| *Agriculture*           |         |             |            |             |
| Wheat sown (muids)      |  0.423  |    0.571    |   -0.148   | $<$0.001  |
| Wheat reaped (muids)    |  5.203  |    7.268    |   -2.065   | $<$0.001  |
| Wine (leaguers)         |  0.301  |    0.148    |   0.153    |    0.427    |
| *Household composition* |         |             |            |             |
| Settler men             |  1.000  |    0.942    |   0.058    | $<$0.001  |
| Settler women           |  0.814  |    0.709    |   0.105    | $<$0.001  |
| Settler children        |  2.679  |    2.167    |   0.512    | $<$0.001  |
| Household size          |  4.493  |    3.819    |   0.674    | $<$0.001  |
| Children ratio          |  0.421  |    0.351    |   0.070    | $<$0.001  |
| *Composite*             |         |             |            |             |
| Wealth index            |  0.023  |    0.101    |   -0.078   |    0.193    |

Design (3): Comparable Households in the Same District

*Notes*: Exact matching on district with subclass weights (564 Voortrekker and 9,336 non-Voortrekker households before outcome-specific missingness). Non-VT means are weighted by exact-match subclass weights; differences and $p$-values from weighted regressions with HC-robust standard errors.

| Variable                | VT mean | Non-VT mean | Difference | $p$-value |
|:------------------------|:-------:|:-----------:|:----------:|:-----------:|
| *Livestock*             |         |             |            |             |
| Horses                  |  5.616  |    6.366    |   -0.750   |    0.022    |
| Cattle                  |  43.60  |    46.91    |   -3.310   |    0.155    |
| Sheep                   |  354.9  |    384.0    |   -29.09   |    0.263    |
| *Labor*                 |         |             |            |             |
| Enslaved people         |  0.623  |    1.218    |   -0.595   | $<$0.001  |
| Khoekhoe workers        |  2.635  |    3.422    |   -0.787   | $<$0.001  |
| *Agriculture*           |         |             |            |             |
| Wheat sown (muids)      |  0.421  |    0.639    |   -0.218   | $<$0.001  |
| Wheat reaped (muids)    |  5.177  |    7.993    |   -2.816   | $<$0.001  |
| Wine (leaguers)         |  0.302  |    0.186    |   0.115    |    0.550    |
| *Household composition* |         |             |            |             |
| Settler men             |  1.000  |    0.945    |   0.055    | $<$0.001  |
| Settler women           |  0.813  |    0.783    |   0.030    |    0.084    |
| Settler children        |  2.646  |    2.646    |   0.000    |    1.000    |
| Household size          |  4.459  |    4.374    |   0.085    |    0.498    |
| Children ratio          |  0.419  |    0.425    |   -0.006   |    0.655    |
| *Composite*             |         |             |            |             |
| Wealth index            |  0.014  |    0.207    |   -0.193   |    0.002    |

Design (4): Same District and Number of Children

*Notes*: Exact matching on district and the exact integer number of settler children (562 Voortrekker and 8,463 non-Voortrekker households before outcome-specific missingness). Because settler children is the conditioning variable, its treated and control means are identical by construction. Weighted regressions with HC-robust standard errors.

# Male-Headed Control Group

The genealogical matching sample consists of men, while the control group in the main specification includes female-headed census households. If an adult male was a de facto precondition for trekking, those households are arguably less meaningful counterfactuals. Table [7](#tab:male_headed) re-estimates the district fixed-effects specification restricting controls to households with at least one adult settler man, which drops 999 of the 10,214 control households. The settler-men coefficient becomes zero. In every district with linked households, the remaining controls, like the Trekkers, have exactly one adult man; the one control with three men lives in the Cape district, which has no linked households and so does not identify the coefficient. The household-composition coefficients fall only modestly and remain significant at the 0.1 percent level (household size $0.585$; children $0.460$; children ratio $0.068$). The female-headed households removed from the comparison group are smaller, but they account for only about 14 percent of the household-size difference. The wealth-index coefficient remains insignificant, and enslaved people, Khoekhoe workers and wheat remain significantly negative. The last column pair restricts the treated group to the links the classifier proposed (Table 7), all of them married couples. Against male-headed controls, these households are much larger (household size $1.362$, children $1.051$) and somewhat wealthier ($0.154$, $p = 0.031$), with larger herds; marital composition is a plausible contributor, since the comparison sets married couples against all male-headed households. Against married controls the classifier tier’s household-size difference is 0.14 ($p = 0.277$), and its wealth difference -0.28.

|  | All linked households |  |  |  | Classifier-proposed links |  |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|
| 2-5 (lr)6-7 | Full controls |  | Male-headed controls |  | Male-headed controls |  |
| 2-3 (lr)4-5 (lr)6-7 Variable | Coef. | ($p$) | Coef. | ($p$) | Coef. | ($p$) |
| Wealth index | -0.072 | (0.237) | -0.097 | (0.113) | 0.154\* | (0.031) |
| Enslaved people | -0.521\*\*\* | ($<$0.001) | -0.469\*\*\* | ($<$0.001) | -0.350\*\*\* | ($<$0.001) |
| Khoekhoe workers | -0.481\* | (0.022) | -0.529\* | (0.012) | 0.199 | (0.445) |
| Horses | -0.270 | (0.400) | -0.453 | (0.160) | 0.267 | (0.457) |
| Cattle | 0.400 | (0.848) | -0.415 | (0.843) | 6.063\*\* | (0.009) |
| Sheep | 1.088 | (0.965) | -7.114 | (0.775) | 84.59\*\* | (0.006) |
| Wheat sown (muids) | -0.156\*\*\* | ($<$0.001) | -0.166\*\*\* | ($<$0.001) | -0.083 | (0.129) |
| Wheat reaped (muids) | -2.082\*\*\* | ($<$0.001) | -2.280\*\*\* | ($<$0.001) | -1.279 | (0.054) |
| Wine (leaguers) | 0.173 | (0.372) | 0.165 | (0.394) | 0.279 | (0.278) |
| Settler men | 0.059\*\*\* | ($<$0.001) | 0 |  | 0 |  |
| Settler women | 0.106\*\*\* | ($<$0.001) | 0.125\*\*\* | ($<$0.001) | 0.311\*\*\* | ($<$0.001) |
| Settler children | 0.514\*\*\* | ($<$0.001) | 0.460\*\*\* | ($<$0.001) | 1.051\*\*\* | ($<$0.001) |
| Household size | 0.680\*\*\* | ($<$0.001) | 0.585\*\*\* | ($<$0.001) | 1.362\*\*\* | ($<$0.001) |
| Children ratio | 0.071\*\*\* | ($<$0.001) | 0.068\*\*\* | ($<$0.001) | 0.159\*\*\* | ($<$0.001) |
| Observations | 10,783 |  | 9,784 |  | 9,627 |  |
| Matched VT households | 569 |  | 569 |  | 412 |  |

Full and Male-Headed Comparison Groups

*Notes*: Each row reports the Voortrekker coefficient from separate OLS regressions with district fixed effects and heteroskedasticity-robust (HC1) standard errors; $p$-values in parentheses. The male-headed samples restrict non-Voortrekker households to those with at least one adult settler man (settler men $\geq 1$), so the settler-men difference is zero in those columns (see text) and no $p$-value is reported. Observation counts are maxima across outcomes. The first two column pairs retain all 569 matched Voortrekker households; the third restricts them to the 412 households whose link the classifier proposed (Table 7), against male-headed controls. $^{*} p < 0.05$, $^{**} p < 0.01$, $^{***} p < 0.001$.

# Additional Tables and Figures

|  |  |  |  |  |  |  |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|
|  | \(1\) | \(2\) | \(3\) | \(4\) | \(5\) | \(6\) |
|  | Row | Same | District | Exact | Family | Dist+Child |
| Variable | Neighbor | Surname | FE | Match | Size | FE |
| Horses (saddle) | -0.14 | -0.18 | -0.14 | -0.15 | -0.26\*\* | -0.44\*\*\* |
|  | (0.207) | (0.172) | (0.132) | (0.103) | (0.004) | ($<$0.001) |
| Enslaved people | -0.41\*\* | -0.52\*\*\* | -0.52\*\*\* | -0.50\*\*\* | -0.59\*\*\* | -0.81\*\*\* |
|  | (0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) |
| Khoekhoe workers | -0.49 | -0.51\* | -0.48\* | -0.51\* | -0.79\*\*\* | -0.79\*\*\* |
|  | (0.055) | (0.039) | (0.022) | (0.016) | ($<$0.001) | ($<$0.001) |
| Wheat sown | -0.07 | -0.20\*\* | -0.16\*\*\* | -0.15\*\*\* | -0.22\*\*\* | -0.43\*\*\* |
|  | (0.189) | (0.009) | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) |
| Wine | 0.12 | 0.26 | 0.17 | 0.15 | 0.12 | -0.11 |
|  | (0.463) | (0.515) | (0.372) | (0.427) | (0.550) | (0.572) |
| Wealth index | -0.08 | -0.07 | -0.07 | -0.08 | -0.19\*\* | -0.25\*\*\* |
|  | (0.289) | (0.422) | (0.237) | (0.193) | (0.002) | ($<$0.001) |
| Settler men | 0.07\*\*\* | 0.06\*\*\* | 0.06\*\*\* | 0.06\*\*\* | 0.05\*\*\* | 0.05\*\*\* |
|  | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) | ($<$0.001) |
| Settler children | 0.28 | 0.54\*\* | 0.51\*\*\* | 0.51\*\*\* | 0.00 | 0.00 |
|  | (0.054) | (0.002) | ($<$0.001) | ($<$0.001) | (1.000) | — |
| Household size | 0.43\*\* | 0.72\*\*\* | 0.68\*\*\* | 0.67\*\*\* | 0.09 | 0.08\*\*\* |
|  | (0.007) | ($<$0.001) | ($<$0.001) | ($<$0.001) | (0.498) | ($<$0.001) |
| Children ratio | 0.04\* | 0.07\*\*\* | 0.07\*\*\* | 0.07\*\*\* | -0.01 | -0.01\*\*\* |
|  | (0.029) | ($<$0.001) | ($<$0.001) | ($<$0.001) | (0.655) | ($<$0.001) |

Results under Six Comparisons

*Notes*: Differences (VT minus non-VT) with $p$-values in parentheses. Methods: (1) nearest census neighbor; (2) all non-VTs with the same surname in the same district; (3) OLS with district FE (robust SE); (4) exact matching on district with subclass weights; (5) non-VTs matched on district and exact number of children; (6) OLS with district and children-count FE (robust SE). In methods (5) and (6) the settler-children cells are zero by construction (children is the conditioning variable), and the household-size and children-ratio cells in those columns are largely absorbed by the same conditioning. $^{*} p < 0.05$, $^{**} p < 0.01$, $^{***} p < 0.001$.

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Percentage of each group’s households in each five-point bin of the within-district wealth percentile, so that the two groups, which differ about eighteenfold in size, can be compared directly. The lowest bin holds households with few or no recorded assets. Source: 1825 census linked to the Voortrekker genealogies.

*Alt text*: Paired bar chart of the share of Voortrekker and other households in each within-district wealth-percentile bin; other households are concentrated in the lowest bin.

Within-District Wealth Rank of Voortrekker and Other Households

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Standardized effect sizes (in standard-deviation units) for wealth-related variables across all six comparison methods. Positive values indicate that Voortrekkers had higher values than non-Voortrekkers. Source: 1825 census linked to the Voortrekker genealogies.

*Alt text*: Grouped bar chart of standardized differences in wealth variables under six comparison methods, negative for enslaved people and Khoekhoe workers.

Wealth Differences

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Mean wealth index with 95% confidence intervals for Voortrekkers by their year of departure from the Cape Colony. Point size is proportional to the number of matched Voortrekkers in each year; the dashed line shows the linear trend and the shaded band its 95 percent confidence band. Source: Voortrekker genealogies linked to the 1825 census.

*Alt text*: Scatter plot of mean wealth by departure year, 1835 to 1845, with intervals and a slightly declining linear trend.

Mean Wealth of Voortrekkers by Year of Departure

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Coefficients from Model 4 of Table 5, in years of departure per standard deviation of each predictor, with 95 percent confidence intervals. Source: Voortrekker genealogies linked to the 1825 census.

*Alt text*: Coefficient plot for wealth, enslaved people and children as predictors of the departure year, all with intervals crossing zero.

Economic Characteristics and the Year of Departure

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Distribution of migration years for linked Voortrekkers, by the census district in which they were enumerated. Boxes show the median and interquartile range, whiskers extend to the most extreme observations within 1.5 times the interquartile range of the box, and points show individual households. Source: Voortrekker genealogies linked to the 1825 census.

*Alt text*: Box plots of departure years by census district; most districts have median departure years in 1837 or 1838.

Distribution of Migration Years by Census District

*[Figure not reproduced here — see JF_CL_SelectionIntoThe_sup_v6.pdf]*
*Notes*: Cell values show the mean for each leader’s followers, expressed as standard deviations from the pooled mean among followers of the displayed leaders. Darker shading indicates larger deviations. Only leaders with at least eight matched followers are shown. Leader affiliations follow the genealogical source, retaining tentative and joint attributions to preserve sample coverage. These affiliations can reflect associations formed during the Trek rather than membership of the original departure party, so the 51 households classified under Potgieter should not be interpreted as the size of his initial party. Source: Voortrekker genealogies linked to the 1825 census.

*Alt text*: Heatmap of asset z-scores by trek leader; Jacobs’ and De Klerk’s followers stand out for sheep and Landman’s and Maritz’ for cattle.

Asset Composition by Trek Leader

|  | Main linkage |  |  |
|:---|:--:|:--:|:--:|
| 2-4 | All links | Departures | One record per |
|  |  | 1835–1840 | repeated household |
| Household size | 0.680 ($<$0.001) | 0.713 ($<$0.001) | 0.692 ($<$0.001) |
| Settler children | 0.514 ($<$0.001) | 0.547 ($<$0.001) | 0.522 ($<$0.001) |
| Wealth index | -0.072 (0.237) | -0.003 (0.970) | -0.050 (0.408) |
| Enslaved people | -0.521 ($<$0.001) | -0.417 ($<$0.001) | -0.514 ($<$0.001) |
| Size, given couple | 0.052 (0.606) | 0.084 (0.455) |  |
| Couples among Trekkers (%) | 82 | 81 |  |
| Trekker households (maximum) | 569 | 441 | 569 |

Departure Window and Repeated Census Households

*Notes*: Voortrekker coefficients from OLS regressions with district fixed effects; HC1 $p$-values in parentheses. “Departures 1835–1840”: Trekker households restricted to links whose genealogical departure year lies in 1835–1840; the other linked households are dropped, not recoded as controls. “One record per repeated household”: 44 control households possibly repeated across returns (same surname, head’s and wife’s names both with a Jaro-Winkler similarity of at least 0.92) are dropped, keeping the later return. Trekker counts are maxima across outcomes; they vary slightly with missing quantities. Exploratory checks, not part of the pre-specified analysis.

|                   |            |             |                            |
|:------------------|:----------:|:-----------:|:--------------------------:|
| Departure         |  Trekker   | Mean wealth | Difference from 1835–1836, |
| cohort            | households |    index    |      district FE (SE)      |
| 1835–1836         |     83     |    +0.11    |             —              |
| 1837              |    172     |    -0.08    |        -0.23 (0.16)        |
| 1838              |     93     |    +0.49    |        +0.52 (0.23)        |
| 1839–1840         |     88     |    -0.06    |        -0.12 (0.18)        |
| 1841–1845         |     59     |    -0.31    |        -0.36 (0.18)        |
| Joint test, $p$ |            |    0.004    |           0.001            |

Wealth by Departure Cohort

*Notes*: Linked Trekker households with a recorded departure year in 1835–1845 and a complete wealth index. Column 4: coefficients on cohort indicators in an OLS regression of the wealth index with district fixed effects, HC1 standard errors. Exploratory check, not part of the pre-specified analysis.

# Wealth Equivalence and Multiple Outcomes

We implement two one-sided tests (TOST) for equivalence (Lakens 2017). The TOST procedure tests whether the true effect lies within a pre-specified equivalence range $[-\Delta, +\Delta]$, where $\Delta$ is the smallest effect size of interest (SESOI).

Table [\[tab:tost\]](#tab:tost) reports sensitivity across four SESOI values (0.05, 0.10, 0.15 and 0.20 SD). At $\Delta = 0.10$ SD, calibrated to half the negative selection documented by Abramitzky et al. (2012), wealth-index equivalence is confirmed ($p_\text{TOST} = 0.029$), with a 90 percent interval of $[-0.092, +0.015]$ SD. Equivalence is not confirmed at 0.05 SD ($p = 0.361$). Six of the eight individual wealth measures also achieve equivalence at 0.10 SD. Enslaved people ($[-0.115, -0.065]$ SD) do so only at 0.15 SD, and Khoekhoe workers ($[-0.174, -0.029]$ SD) only at 0.20 SD; Trekkers held fewer of both than other households in their districts. These conclusions are specific to the main district-FE design and to heteroskedasticity-robust errors. With errors clustered by district, the 90 percent interval for the wealth index widens to $[-0.277, +0.200]$ SD (CR2 with Satterthwaite degrees of freedom; $[-0.233, +0.156]$ with CR1 and a $t$ distribution with ten degrees of freedom), so equivalence within 0.10 SD is not established under clustered inference. As expected for the variables on which we find positive selection, household size and children are not equivalent to zero at any of the four bounds, as their 90 percent intervals, $[0.171, +0.317]$ and $[0.131, +0.283]$ SD, lie well above zero.

lD..3cD..3D..3D..3D..3 & & 90% CI &\
(lr)4-7 Variable & & & & & &\
Wealth index & -0.038 & $[-0.092,\;0.015]$ & 0.361 & 0.029 & $<$0.001 & $<$0.001\
Enslaved people & -0.090 & $[-0.115,\;-0.065]$ & 0.995 & 0.256 & $<$0.001 & $<$0.001\
Khoekhoe workers & -0.102 & $[-0.174,\;-0.029]$ & 0.879 & 0.515 & 0.137 & 0.013\
Horses & -0.022 & $[-0.066,\;0.021]$ & 0.149 & 0.002 & $<$0.001 & $<$0.001\
Cattle & 0.008 & $[-0.059,\;0.074]$ & 0.148 & 0.011 & $<$0.001 & $<$0.001\
Sheep & 0.002 & $[-0.084,\;0.088]$ & 0.181 & 0.031 & 0.002 & $<$0.001\
Wheat sown & -0.031 & $[-0.045,\;-0.016]$ & 0.015 & $<$0.001 & $<$0.001 & $<$0.001\
Wheat reaped & -0.035 & $[-0.050,\;-0.019]$ & 0.052 & $<$0.001 & $<$0.001 & $<$0.001\
Wine & 0.021 & $[-0.018,\;0.059]$ & 0.105 & $<$0.001 & $<$0.001 & $<$0.001\
Household size & 0.244 & $[0.171,\;0.317]$ & 1.000 & 0.999 & 0.983 & 0.839\
Children & 0.207 & $[0.131,\;0.283]$ & 1.000 & 0.990 & 0.892 & 0.559\

*Notes*: TOST equivalence tests at four SESOI values. All coefficients are from district FE regressions, standardized by the outcome’s SD. The 90% CI corresponds to $\alpha = 0.05$ for each one-sided test. Equivalence is confirmed (TOST $p < 0.05$) when the entire CI falls within $[-\Delta, +\Delta]$.

## Many Outcomes

Our main specification tests 15 outcome variables in separate regressions. To guard against inflated false positive rates, we apply Bonferroni–Holm corrections (Holm 1979) within two families: wealth variables (9 outcomes) and household composition variables (6 outcomes, the five in the main tables and the count of settler adults). Every household-composition outcome survives the correction ($p_\text{Holm} < 0.001$). In the wealth family, enslaved people ($p_\text{Holm} < 0.001$), wheat reaped ($0.002$) and wheat sown ($0.004$) survive; Khoekhoe workers ($0.129$) and the wealth index do not.

Bonferroni–Holm controls the familywise error rate and is conservative when outcomes are correlated, as the household-composition outcomes clearly are. Under the Benjamini–Hochberg procedure (Benjamini and Hochberg 1995), which controls the false discovery rate, the same outcomes clear the 5 percent level, together with Khoekhoe workers ($p_\text{BH} = 0.049$). The settler-men difference reflects the presence of a male head and disappears with male-headed controls; household size and children do not (Appendix [3](#sec:app_male_headed)). The household-composition differences therefore survive multiple-testing correction and district clustering (Appendix [6](#sec:app_clustered)); what they measure is examined in Section 4.4.

## Links with the Highest Scores

If incorrect matches assign non-Voortrekker census records to Voortrekker status at random, all coefficients are attenuated toward zero (Bailey et al. 2020). To address this concern, we restrict the treated group to the top quartile of Random Forest scores (matches with $\Pr(\text{match}) \geq 0.988$, $n = 148$), excluding lower-score links from the comparison rather than reclassifying them as controls. In this high-confidence subsample the wealth index remains insignificant ($\hat{\beta} = 0.054$, $p = 0.657$). The household composition coefficients are larger than in the full sample, not smaller ($\hat{\beta}_\text{HH size} = 0.821$, $p < 0.001$; $\hat{\beta}_\text{children} = 0.653$, $p = 0.002$; children ratio $0.105$, $p < 0.001$). The larger coefficients are consistent with attenuation from false positives among lower-score links, although the comparison cannot exclude other differences between high- and low-score links.

# Correlation within Districts

Our main specification reports heteroskedasticity-robust (HC1) standard errors. Table [\[tab:clustered_ses\]](#tab:clustered_ses) adds inference that allows the errors to be correlated within districts. With eleven district units (the fixed effects count Clanwilliam separately from Worcester), ten of which contain linked households, conventional cluster-robust (CR1) $t$-tests over-reject, so we also report wild cluster restricted bootstrap $p$-values (Cameron et al. 2008), with Webb weights and 99,999 replications.

Clustering widens the confidence intervals but does not change the household-composition conclusions. The district-clustered standard error on household size is 0.196, against 0.124 under HC1, and the full-sample household-size and children differences remain significant under the bootstrap ($p = 0.007$ and $p = 0.007$). The settler-men difference remains significant ($p = 0.003$), and the wealth-index estimate is far from significance under the bootstrap. The Khoekhoe-worker difference, significant under HC1, is not ($p = 0.419$), so the evidence for fewer Khoekhoe workers is sensitive to inference. In the main linkage, the household-size and children differences among married couples alone are insignificant under both procedures (Section 4.4).

The larger clustered errors reflect variation in the size of the gap across districts. In the eleven district units used for clustering, the children difference is positive in nine of the ten with linked households and ranges from $-0.40$ to $1.83$, and district clustering treats that variation as sampling noise. Which errors are appropriate depends on the question asked (Abadie et al. 2023). Cluster adjustment is called for when clusters are drawn from a larger population or when treatment is assigned by cluster. Shared local conditions and migration networks may correlate outcomes and trekking within districts, and the HC1 errors would then understate uncertainty, so we report both. For the wealth index, clustering widens the interval enough that equivalence within 0.10 standard deviations is not established (Appendix [5](#sec:app_equivalence)). The full-sample demographic difference clears the 1 percent threshold under both procedures.

lD..3D..3D..3D..3D..3 & & &\
(lr)3-4 (lr)5-6 Variable & & & & &\
\
Wealth index & -0.072 & 0.061 & 0.237 & 0.201 & 0.731\
Household size & 0.680 & 0.124 & $<$0.001 & 0.196 & 0.007\
Settler children & 0.514 & 0.114 & $<$0.001 & 0.165 & 0.007\
Settler men & 0.059 & 0.003 & $<$0.001 & 0.006 & 0.003\
Khoekhoe workers & -0.481 & 0.209 & 0.022 & 0.411 & 0.419\
\
Household size & 1.456 & — & — & 0.137 & 0.003\
Settler children & 1.105 & — & — & 0.121 & 0.004\
\
Household size & 0.132 & 0.124 & 0.288 & — & 0.338\
Settler children & 0.131 & 0.124 & 0.293 & — & 0.337\

*Notes*: Each row reports the coefficient on the Voortrekker indicator from a separate OLS regression with district fixed effects; sample size varies with observed outcomes. HC1: heteroskedasticity-robust standard errors. Clustered by district: CR1 cluster-robust standard errors (eleven district units, counting Clanwilliam separately from Worcester; ten with linked households) and wild cluster restricted bootstrap $p$-values (null imposed, Webb six-point weights, 99,999 replications, symmetric test on the CR1 $t$-statistic). Classifier-proposed links: treated group restricted to households whose link the classifier proposed, as in Table 7. Married couples only: Trekker and control households restricted to male heads with a named wife, as in Table 2; HC1 standard errors and bootstrap $p$-values (9,999 replications).

# Emancipation Analysis: Data and Additional Estimates

We link Voortrekker records to Ekama et al. (2021)’s compensation dataset by blind review. The candidates for a Voortrekker are all owners whose cleaned surname equals his, in the search set derived from his declared district of origin, which for districts later divided or renamed includes the related compensation districts, yielding 7,404 candidate pairs for 886 genealogy records. Two large language models (Anthropic’s Claude Opus 5.5 and OpenAI’s GPT-6 Astra) each reviewed every record with all its candidates, shown in random order, seeing the genealogical record (names, dates, father, wives and declared district) and each owner’s name, district, parentage notes, localities and any minor or deceased flag, but no counts of enslaved people, valuations or payments. Each model had to choose one owner or none. The models agree on an owner for 316 records and on no owner for 534. A record is linked to the owner both chose. The 36 records on which the models differ and the 76 records whose agreed owner is also chosen for another record are left unresolved, and the 72 owners chosen by either model in these cases are excluded from the owner sample rather than counted as non-Trekkers; this also removes 11 otherwise agreed links to excluded owners. Agreement between the models does not certify the accuracy of the final links. The decisions were hashed before any estimate with them was computed. The review yields 229 links, each to a distinct owner; 143 of them also have an unambiguous census identity, which corroborates the genealogical identity without proving the owner match. We calculate losses only when all claims of an owner pass checks on the identifier, local owner identity, recorded counts of enslaved people, complete valuations and a unique payment, and we exclude claims with explicit count contradictions or unresolved cross-district coverage of enslaved people in the source notes. Additional named payment recipients alone do not establish omitted valuations, and these checks cannot independently certify claims whose original payment population is undocumented. We retain valuations (per enslaved person) and payments (per claim) as supplied. Reading their difference as a loss in pounds sterling assumes that both are in decimal pounds; that 99.8 percent of valuations and every payment are whole numbers of pence is consistent with, but does not establish, that assumption. Compensation above valuation is retained where these checks pass, and missing payments are unknown, not zero.

Linked owners pass the checks more often than other owners (61 against 43 percent), partly because claims without a claim number, which are concentrated in the Cape district, are rare among them (6 against 22 percent). Within districts the difference is 4.5 percentage points ($p = 0.037$), and among linked owners the share passing ranges from 58 to 67 percent across departure cohorts. Swellendam and Clanwilliam contribute no reconciled owners. Differential retention changes the composition of the loss sample, and selection related jointly to trekking and to losses or their determinants could distort the estimated association.

The Cape and Worcester districts have no linked Trekkers, so their fixed effects have no finite maximum-likelihood estimates. Dropping their owners (2,054 remain) leaves the probit coefficients unchanged; with sandwich errors the Model 3 interval for the average marginal effect of the loss is $[-0.78, +0.15]$ points. On the same sample the linear probability model gives -0.21 points for the loss and -0.73 for enslaved people, against -2.10 for enslaved people in the probit; the sign is more robust than the magnitude.

Table 4 reports probit estimates. With a binary dependent variable and small within-district counts, probit estimates can be sensitive to the available variation. Table [\[tab:lpm\]](#tab:lpm) reports linear probability models (OLS) with district fixed effects as a robustness check. The LPM provides a functional-form comparison and coefficients directly interpretable as changes in the probability of trekking.

lD..4D..4D..4 & & &\
Loss % (std) & -0.0025 & -0.0021 &\
& & &\
N enslaved people (std) & & -0.0066 & -0.0066\
& & &\
Compensation rate (std) & & & 0.0021\
& & &\
District FE & & &\
$N$ & & &\

*Notes*: OLS with Voortrekker status as the dependent variable, among 2,385 owners with reconciled claims and positive valuations. Predictors are standardized; HC1 $p$-values are in parentheses. Model 3 also controls for standardized mean valuation per enslaved person (insignificant, omitted).

|                                  | Percentage points | 95% confidence interval |
|:---------------------------------|:-----------------:|:-----------------------:|
| Loss % (std), Model 3            |     $-0.27$     |   $[-1.00,\ +0.46]$   |
| N enslaved people (std), Model 3 |     $-1.81$     |   $[-3.53,\ -0.08]$   |
| Loss % (std), Model 5            |     $-0.32$     |   $[-1.06,\ +0.42]$   |

Emancipation Loss and the Probability of Trekking

*Notes*: Average marginal effects (probit) of a one-standard-deviation increase in the predictor on the probability of trekking, in percentage points, from Models 3 and 5 of Table 4, averaged over all owners, with delta-method intervals from the model-based covariance. Linked-Trekker rate in the owner sample: 5.9 percent ($N = 2{,}385$).

|  | Pooled |  | District FE and N enslaved people |  |
|:---|:--:|:--:|:--:|:--:|
| 2-3 (lr)4-5 Loss quartile | pp | 95% CI | pp | 95% CI |
| Q2 against Q1 | +0.84 | \[-1.54, 3.22\] | -1.11 | \[-3.57, 1.34\] |
| Q3 against Q1 | +4.55 | \[1.77, 7.33\] | +1.53 | \[-1.45, 4.50\] |
| Q4 against Q1 | +1.35 | \[-1.09, 3.79\] | -1.25 | \[-4.05, 1.55\] |
| Joint test, $p$ | 0.014 |  | 0.192 |  |

Linked-Trekker Rates by Loss Quartile within Districts

*Notes*: Linear probability models of trekking on indicators for quartiles of the percentage loss (boundaries from the pooled sample of 2,385 owners), in percentage points relative to the lowest-loss quartile; HC1 intervals. A natural cubic spline in the percentage loss with district fixed effects and counts of enslaved people gives a joint $p$-value of 0.83. Exploratory checks, not part of the pre-specified analysis.

# Record Linkage Diagnostics

## Classifier Performance

Table [13](#tab:confusion) reports the performance of the classifier at the selected thresholds, by spouse evidence, in grouped cross-validation and on the held-out audit sample. Among pairs whose wives’ names agree, out-of-fold precision is 0.989 and recall 0.894; pairs without comparable wives, and pairs whose wives disagree, are never accepted automatically. On the held-out audit sample, all 16 acceptances of the spouse-assisted classifier are correct (95 percent interval 0.81–1.00), against 15 of 17 for the wife-blind classifier. The hold-out sample is small, and these figures describe classifier performance against hand labels rather than the accuracy of the final links. Only the main linkage additionally passed blind model review and, where the models did not both accept, author adjudication.

|  | Pairs | Matches | Accepted | Correct | Precision | Recall |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|
| Wives agree | 115 | 104 | 94 | 93 | 0.989 | 0.894 |
| No comparable wife | 275 | 33 | 0 | 0 | — | 0.000 |
| Wives disagree | 423 | 2 | 0 | 0 | — | 0.000 |
| Hold-out, spouse-assisted | 97 | 20 | 16 | 16 | 1.000 \[0.81, 1.00\] | 0.800 |
| Hold-out, wife-blind | 97 | 20 | 17 | 15 | 0.882 \[0.66, 0.97\] | 0.750 |

Accuracy of the Linkage Classifier

*Notes*: Upper panel: out-of-fold predictions of the spouse-assisted classifier in five-fold cross-validation grouped by connected genealogy persons and census households, classified at the selected thresholds by spouse evidence. Pairs with disagreeing wives are never accepted automatically. Lower panel: the held-out audit sample (15 percent of labeled person–household components, never used for training or tuning); 95 percent Wilson interval for precision in brackets. These describe classifier performance against hand labels; only the main linkage additionally passed blind model review and author adjudication.

## Identity Check of the Final Links

We drew a seeded random sample of census links, stratified by how the link was made: 30 classifier proposals accepted by both reviewers, 25 classifier proposals decided by the authors, 35 links made by adjudication alone, and 30 links made only by the wife-blind linkage. Two language models, Anthropic’s Claude Fable, which had not reviewed the links, and OpenAI’s GPT-6 Astra, here given a different task from the review, each saw the genealogical record (names, birth and death years, declared district, wives and marriage years) and a set of census heads from across the colony with the same surname (every head whose first name is close, the fifteen with the closest given names, and the linked head), shown with return, name, role, wife and annotations, in random order and without household counts, wealth, classifier scores or any indication of the link, and had to choose one head or none. Claude Fable rejected the link (choosing another head or none) for 0, 0, 1 and 14 links in the four strata, and GPT-6 Astra for 0, 1, 2 and 17. Both rejected 1 of the 90 links of the main linkage and 14 of the 30 wife-blind-only links; in 8 of these both chose the same other head and in 5 both chose none. Their reasons include conflicting spouse evidence, ambiguous namesakes and apparent confusion of fathers and sons. These are model judgments on a small sample, not verified error rates, and the two models may err in the same way.

## Matched vs. Unmatched Voortrekkers

Among the 1,131 records with a census candidate, 569 enter the final linkage. Table [14](#tab:matched_unmatched) compares these with the 562 unlinked records in that same candidate pool.

| Characteristic | Matched ($N=569$) | Unmatched ($N=562$) | Diff | $p$ |
|:---|---:|---:|---:|:---|
| Somerset | 32.9 | 40.4 |  |  |
| Graaff-Reinet | 21.8 | 15.1 |  |  |
| Uitenhage | 17.4 | 15.3 |  |  |
| Beaufort | 12.1 | 11.7 |  |  |
| Other | 15.8 | 17.4 |  |  |
| Wife name available (%) | 98.6 | 96.1 | 2.5 | 0.015 |
| Mean surname frequency | 0.0037 | 0.0032 | 0.0006 | 0.012 |

Matched vs. Unmatched Voortrekkers

*Notes*: Comparison of matched and unmatched Voortrekkers on characteristics available from the genealogical records. Matching success correlates with wife-name availability, so the matched sample over-represents men with recorded wives; matched records also have slightly more common surnames. These diagnostics do not establish balance on unobserved characteristics or resolve selection associated with the availability of wives’ names.

# Additional Robustness of the Linkage

This appendix discusses threshold selection, training data and blocking.

#### Thresholds.

The thresholds are chosen by $F_{0.5}$ on out-of-fold predictions, within a protocol fixed before the links were made. The selected threshold for pairs with agreeing wives is 0.60; for the wife-blind classifier, which uses a single threshold within the declared district, it is 0.75. We do not re-estimate the economic results at other thresholds. The wife-blind linkage changes the features and the review as well as the threshold, so it does not isolate sensitivity to the threshold.

#### Training data adequacy.

The 813 training pairs (139 matches) are comparable in size to the training data of Rijpma et al. (2020), who used a similar approach for Cape Colony data. Labels were resolved using the spouses’ names and other identity evidence, with household characteristics concealed from the reviewers. The class balance reflects the low base rate of true matches among candidates.

#### Blocking.

Blocking combines exact surnames with approximate ones (Soundex, or a Jaro-Winkler similarity of at least 0.92 on particle-free surnames), so that common spelling variants enter the candidate set. The particle-free comparison keeps the candidate set manageable despite the frequency of common Afrikaner surnames (Botha, Du Plessis, Van der Merwe).

# Attenuation Bias from False Positives

Incorrect links assign non-Voortrekker households to the Voortrekker group; errors of this kind attenuate coefficients toward zero when they are unrelated to household characteristics (Bailey et al. 2020). We consider two benchmark rates. The first is the out-of-fold false-positive share among pairs scoring above the classifier threshold (3.3 percent), an unrestricted score-threshold benchmark that describes the classifier before review; under the implemented rule, which also requires agreeing wives, the out-of-fold rate is lower (1 of 94 accepted pairs). The second rate, 30.0 percent, is the share of links that would be wrong if all 157 households linked only by adjudication and 3.3 percent of the 412 classifier-proposed households were wrong. The simulation applies it to randomly chosen linked households; it does not single out the adjudicated links, so it describes random error at that rate, not the consequence of those particular links being wrong. The concern is most acute for null results, because the absence of wealth selection could be a consequence of linkage noise rather than a genuine absence of selection. It is less serious for positive results, since random error works *against* detecting them.

For each of five contamination rates (0%, 3.3%, 10%, 20% and 30.0%), we randomly replace the corresponding fraction of matched Voortrekker outcome values with values drawn from unlinked households in the same district, re-run the district fixed-effects regression, and record the coefficient. We retain 500 repetitions for coefficient distributions and 200 for significance frequencies. Table [15](#tab:attenuation) reports the results.

The household-size and children coefficients attenuate steadily as contamination increases. At 20 percent contamination the mean coefficients are 0.543 and 0.411; at the 30.0 percent rate they are 0.472 and 0.356, and household size remains significant in 99.5 percent of repetitions. Random linkage error of this kind would therefore shrink a true premium without removing it. The simulation imposes random replacement; selective matching errors need not behave in this way, and the linkage’s preference for married men, which is selective, is examined directly in Section 4.4.

The wealth-index coefficient remains small and statistically insignificant at every contamination rate (it is significant in at most 9 percent of repetitions). There is no contamination rate at which a wealth effect emerges. Adding noise to the observed contrast cannot, however, reveal whether linkage error prevented the detection of a true wealth difference, so the exercise is not additional evidence of wealth equivalence.

The negative coefficient for enslaved people attenuates in the same way, from $-0.521$ to $-0.369$ at the 30.0 percent rate.

Table 7 reports the 412 classifier-proposed and 157 adjudicated households separately. Their contrast largely reflects the married-household margin, since the classifier proposes only married couples; it neither demonstrates nor rules out a difference in accuracy.

|  | Contamination rate |  |  |  |  |
|:---|:--:|:--:|:--:|:--:|:--:|
| 2-6 Variable | 0% | 3.3% | 10% | 20% | 30.0% |
| Wealth index | $-0.072$ | $-0.068$ | $-0.066$ | $-0.059$ | $-0.053$ |
|  |  | $[-0.097, -0.037]$ | $[-0.114, -0.008]$ | $[-0.135, +0.022]$ | $[-0.146, +0.056]$ |
| Household size | $+0.680$ | $+0.658$ | $+0.608$ | $+0.543$ | $+0.472$ |
|  |  | $[+0.604, +0.715]$ | $[+0.516, +0.710]$ | $[+0.403, +0.666]$ | $[+0.316, +0.627]$ |
| Settler children | $+0.514$ | $+0.498$ | $+0.460$ | $+0.411$ | $+0.356$ |
|  |  | $[+0.449, +0.549]$ | $[+0.372, +0.553]$ | $[+0.284, +0.525]$ | $[+0.219, +0.501]$ |
| Settler men | $+0.059$ | $+0.057$ | $+0.053$ | $+0.047$ | $+0.041$ |
|  |  | $[+0.053, +0.059]$ | $[+0.046, +0.059]$ | $[+0.038, +0.054]$ | $[+0.030, +0.051]$ |
| Enslaved people | $-0.521$ | $-0.503$ | $-0.464$ | $-0.414$ | $-0.369$ |
|  |  | $[-0.551, -0.445]$ | $[-0.556, -0.361]$ | $[-0.535, -0.270]$ | $[-0.522, -0.204]$ |
| *Percentage significant at 5% (HC1)* |  |  |  |  |  |
| Wealth index | — | 0.5 | 1.0 | 6.0 | 9.0 |
| Household size | — | 100.0 | 100.0 | 100.0 | 99.5 |
| Settler children | — | 100.0 | 100.0 | 100.0 | 96.0 |
| Settler men | — | 100.0 | 100.0 | 100.0 | 100.0 |
| Enslaved people | — | 100.0 | 100.0 | 98.5 | 93.5 |

Estimates under Simulated Linkage Errors

*Notes*: Top panel: mean coefficients from 500 repetitions; 95% simulation intervals in brackets. At rate $c$, $c\times N_{\text{VT}}$ treated household outcomes are replaced with outcomes drawn from unlinked households in the same district. The 3.3% benchmark is the out-of-fold false-positive share above the unrestricted score threshold; the 30.0% rate is the share that would be wrong if all 157 adjudicated households and 3.3% of the 412 classifier-proposed households were, applied to randomly chosen linked households. Neither is an estimate or bound on final linkage error. Bottom panel: percentage significant at 5% using HC1 standard errors, from 200 repetitions per nonzero rate.

# Limitations in Detail

This appendix discusses in detail the caveats summarized in Section 9, together with the limit that cross-district mobility places on the linkage.

#### The ten-year gap.

The 1825 census predates the onset of the Trek in 1835 by a full decade. Between 1825 and 1835, the Cape Colony experienced Ordinance 50 (1828), which restructured labor relations; the Sixth Frontier War (1834–35), which destroyed over £290,000 of capital concentrated in the eastern districts; and emancipation itself. The economic characteristics we observe in 1825 may not reflect households’ circumstances at the time of departure.

The concern goes beyond the possibility that “household wealth could have changed”. These shocks may have *differentially* affected future Voortrekkers and stayers. The Sixth Frontier War’s livestock losses were concentrated in the eastern frontier districts from which most Voortrekkers came, and the pastoral setting recorded in 1825 may have made future Trekkers differentially vulnerable to livestock raids. A household that was middling-pastoral in 1825 could have been substantially poorer by 1835. If so, the small main-specification wealth difference in 1825 could coexist with negative selection by the time of departure.

This concern is substantially less serious for the household-composition finding than for a claim about wealth. Household composition (marriage, the number of children, working-age men and the size of the family) may be more persistent over a decade than livestock holdings or crop output. Children age, and some leave the parental household; but a household with many children in 1825 typically had older children by 1835, with sons approaching the age at which they would need land of their own. The demographic pressure with which our findings are consistent may, if anything, have intensified over the decade as children grew and the division of the estate approached. The district fixed effects in our main specification absorb the broad between-district correlation between war exposure and trek rates, because the Sixth Frontier War affected eastern districts most severely and those districts also trekked most. What district fixed effects do *not* eliminate is the possibility of within-district differential vulnerability. If more pastoral, cattle-rich households within the same district suffered larger raid losses, then war could still have increased their relative grievances even without any intentional targeting of future Voortrekkers as a political group. District fixed effects remove differences between districts, not finer differences in exposure within them, which may have arisen from location as well as from asset portfolios.

Without a complete census closer to 1835, we cannot fully resolve the ten-year gap. The 1825 Opgaafrolle remain the most complete individual-level economic data available for the Cape Colony in this period.

#### Unmatched Voortrekkers.

Our overall match rate is 47 percent of named genealogical records, and 50 percent of the records for which the census offers a candidate. If unmatched Voortrekkers differ systematically from matched ones, for example because they had very common names or came from districts with poorer records, our results could be subject to selection bias. Within the candidate pool, matched records more often have a wife recorded in the genealogy and, on average, a slightly more common surname (Table [14](#tab:matched_unmatched)), though such comparisons cannot establish differences in unobserved characteristics. The most important selection concerns marriage. Men who had married by the census year are linked far more often (62 percent) than men who married later (29 percent), so linked Trekkers overrepresent married men. Section 4.4 shows that the household-size difference among married couples is small and imprecise. The married share among all Trekkers cannot be measured directly. If the difference in linkage rates reflected linkage alone, the 82 percent married share among linked Trekkers would correspond to about 67 percent among all Trekkers, against 65 percent among the controls; married men would have to be linked 2.4 times as often as later-married men, against 2.2 times in the genealogy, for the excess to vanish. This is an illustrative calibration, not an estimate or a bound, because the genealogy’s linkage rates also reflect whether a man headed a household in 1825 and need not equal the rates at which census couples are linked. A small number of annotated census quantities and disputed source dates are treated as missing or excluded rather than assigned guessed values; they are listed in the replication ledger.

#### Unobservable characteristics.

The census measures assets, labor and output but not ideology, social networks, personality or risk tolerance, characteristics that may have influenced the decision to trek. Our analysis identifies the economic profile of those who left; it cannot fully explain the decision-making process. The small main-specification wealth difference limits an account based on strong wealth selection at this baseline, but a complete account of the Trek would require information on dimensions that no surviving source can provide.

#### Survival selection.

The ten-year gap also introduces the possibility of survival selection. If smaller or more vulnerable households were more likely to experience head-of-household mortality between 1825 and 1835, from frontier violence, disease or other causes, then the surviving pool of potential Voortrekkers would mechanically over-represent larger, healthier households. This works in the same direction as our demographic finding and could inflate the household-size premium. We cannot test this directly without mortality records for the intercensal period, and it remains a possible contributor to the premium.

#### Cross-district mobility.

The classifier accepts cross-district links automatically only when the wives’ names agree, which limits our ability to identify Voortrekkers who had moved between districts before 1835 and had not yet married. Reviewed exceptions do not remove this source of geographic selection.

# References

Abadie, Alberto, Susan Athey, Guido W. Imbens, and Jeffrey M. Wooldridge. 2023. “When Should You Adjust Standard Errors for Clustering?” *Quarterly Journal of Economics* 138 (1): 1–35.

Abramitzky, Ran, Leah Platt Boustan, and Katherine Eriksson. 2012. “Europe’s Tired, Poor, Huddled Masses: Self-Selection and Economic Outcomes in the Age of Mass Migration.” *American Economic Review* 102 (5): 1832–56.

Abramitzky, Ran, Leah Platt Boustan, Katherine Eriksson, James Feigenbaum, and Santiago Pérez. 2021. “Automated Linking of Historical Data.” *Journal of Economic Literature* 59 (3): 865–918.

Bailey, Martha J., Connor Cole, Morgan Henderson, and Catherine Massey. 2020. “How Well Do Automated Linking Methods Perform? Lessons from U.S. Historical Data.” *Journal of Economic Literature* 58 (4): 997–1044.

Benjamini, Yoav, and Yosef Hochberg. 1995. “Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.” *Journal of the Royal Statistical Society: Series B (Methodological)* 57 (1): 289–300.

Cameron, A. Colin, Jonah B. Gelbach, and Douglas L. Miller. 2008. “Bootstrap-Based Improvements for Inference with Clustered Errors.” *Review of Economics and Statistics* 90 (3): 414–27.

Ekama, Kate, Johan Fourie, Hans Heese, and Lisa-Cheree Martin. 2021. “When Cape Slavery Ended: Introducing a New Slave Emancipation Dataset.” *Explorations in Economic History* 81: 101390.

Feigenbaum, James J. 2016. “Automated Census Record Linking: A Machine Learning Approach.” Unpublished manuscript.

Holm, Sture. 1979. “A Simple Sequentially Rejective Multiple Test Procedure.” *Scandinavian Journal of Statistics* 6 (2): 65–70.

Lakens, Daniël. 2017. “Equivalence Tests: A Practical Primer for $t$ Tests, Correlations, and Meta-Analyses.” *Social Psychological and Personality Science* 8 (4): 355–62.

Rijpma, Auke, Jeanne Cilliers, and Johan Fourie. 2020. “Record Linkage in the Cape of Good Hope Panel.” *Historical Methods* 53 (2): 112–29.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Department of Economics, Stellenbosch University.

[^3]: This is the online appendix for Fourie, Johan, and Calumet Links. 2026. “Selection into the Great Trek.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of Anthropic’s Claude (Opus 5.5 and Fable 5.2), OpenAI’s Codex and Google’s Gemini (Argon 4). Cite the paper, not this supplement.
