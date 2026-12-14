---
author:
- Johan Fourie[^1]
bibliography: references_combined_md.bib
reference-section-title: References
title: "*The Dismal State of the Dismal Science in South Africa*: Online Appendix[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_TheDismalState_sup_v4.pdf.


This appendix documents the journal architecture, verification steps, classification, career census and the robustness checks behind the main text. Appendices [7](#app:A1)–[19](#app:A13) report one check each. Three pieces of the submitted version are preserved at the end: the formal model of topic and journal-tier choice (Appendix [20](#app:model)), the firm-tax data comparison (Appendix [21](#app:firm)) and the policy-speech comparison (Appendix [22](#app:speech)). Section, table and figure numbers without an ‘S’ prefix refer to the main text. Every number in the tables is written by `code/r2/51_r2_appendix_tables.R` or `code/r1/51_r1_appendix_tables.R` from the replication files named in each note.

# Journal architecture, scope filters, and coverage mechanics

Section 2 anchors the core journal sets to the RePEc ten-year recursive discounted citation ranking of journals frozen in October 2026 (Zimmermann 2013). All 125 evaluated rows appear in Table [1](#tab:journal_list), covering the 120 highest-ranked outlets on RePEc’s raw list and five development journals ranked below 120. Four scope filters restrict the core list to peer-reviewed economics research journals. Across the top 120 raw entries, those filters remove 42 outlets: 18 finance or accounting journals, 11 survey or proceedings series, five central-bank or software outlets, and eight non-economics journals. The remaining 78 eligible economics outlets receive filtered ranks.

A journal enters the core sets only if at least 65% of its regular-article author slots over 1990–2025 have a resolved first-affiliation country after Crossref repair. Decade-level coverage across all 55 retrieved journals appears in Table [2](#tab:coverage_decade). Unresolved slots cluster in the 1990s. The *American Economic Review* resolves 21.1% of slots in the 1990s and 94.4% in the 2000s, and the *Journal of Political Economy* (68.0%) and *Econometrica* (69.4%) clear the pooled threshold overall. Five retrieved economics journals fall below 65% – *IJCB*, *JAERE*, *JMCB*, *JHR*, and *AJHE* – between 12.7% and 58.2%, and no retrieved journal sits in the natural gap between 58.2% and 68.0%. *The World Bank Economic Review* resolves 74.1% overall. But its unresolved mass clusters in the 1990s and proved unrecoverable in open-source checks, so it is excluded by name and replaced by the *Review of Development Economics* in the development-economics trio (Appendix [16](#app:A10)).

| Raw | Journal | Filt. | Cov. | T5 | T30 | T50 | Dev. | Exclusion or status |
|---:|:---|---:|---:|:--:|:--:|:--:|:---|:---|
| *Table [1](#tab:journal_list) continued* |  |  |  |  |  |  |  |  |
| Raw | Journal | Filt. | Cov. | T5 | T30 | T50 | Dev. | Exclusion or status |
| *continued on next page* |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
| prior_rounds/r2/tables/appendix/tab_journal_list.tex |  |  |  |  |  |  |  |  |

RePEc journals evaluated for the core sets and the development panel

| Journal | Slots | 1990s | 2000s | 2010s | 2020s | All | $\ge$65% | Journal | Slots | 1990s | 2000s | 2010s | 2020s | All | $\ge$65% |
|:---|---:|---:|---:|---:|---:|---:|:---|:---|---:|---:|---:|---:|---:|---:|:---|
| IJCB | 300 | – | 7.4 | 15.7 | 0.0 | 12.7 | No | JHC | 622 | – | 100.0 | 96.5 | 96.0 | 96.6 | Yes |
| JAERE | 1,095 | – | – | 45.6 | 18.8 | 30.3 | No | AEJApp | 1,708 | – | 98.9 | 97.3 | 95.7 | 96.7 | Yes |
| JMCB | 4,468 | 13.9 | 84.5 | 67.0 | 37.2 | 51.8 | No | JIE | 5,255 | 92.1 | 97.8 | 98.7 | 97.9 | 97.3 | Yes |
| JHR | 3,899 | 16.4 | 39.1 | 62.6 | 97.0 | 57.1 | No | QE | 1,142 | – | 100.0 | 97.9 | 97.9 | 97.9 | Yes |
| AJHE | 581 | – | – | 95.6 | 25.2 | 58.2 | No | JDE | 6,933 | 97.2 | 98.4 | 98.1 | 98.1 | 98.0 | Yes |
| JPE | 4,560 | 42.6 | 86.1 | 82.8 | 61.7 | 68.0 | Yes | JEG | 835 | 86.2 | 100.0 | 100.0 | 100.0 | 98.1 | Yes |
| ECTA | 4,518 | 20.6 | 87.9 | 71.9 | 91.0 | 69.4 | Yes | JPubE | 7,773 | 97.6 | 97.4 | 98.7 | 98.7 | 98.2 | Yes |
| WBER | 2,386 | 47.5 | 91.0 | 72.7 | 94.1 | 74.1 | No | RED | 2,342 | 95.2 | 97.6 | 98.9 | 98.4 | 98.2 | Yes |
| JOLE | 2,616 | 38.0 | 90.3 | 91.2 | 68.7 | 74.5 | Yes | AEJMac | 1,340 | – | 98.4 | 98.9 | 97.7 | 98.3 | Yes |
| Economica | 3,054 | 21.1 | 96.1 | 98.0 | 97.3 | 74.7 | Yes | JET | 7,187 | 98.5 | 98.0 | 98.8 | 98.1 | 98.4 | Yes |
| RAND | 2,382 | 37.8 | 82.1 | 95.0 | 93.9 | 76.2 | Yes | AEJPol | 1,944 | – | 100.0 | 98.9 | 97.8 | 98.4 | Yes |
| REStat | 6,524 | 32.2 | 89.7 | 91.8 | 93.6 | 78.2 | Yes | ECTJ | 1,405 | 92.1 | 99.2 | 97.5 | 99.5 | 98.4 | Yes |
| EJ | 9,491 | 57.5 | 90.6 | 94.4 | 99.0 | 79.6 | Yes | AERI | 661 | – | – | 98.5 | 98.5 | 98.5 | Yes |
| EDCC | 2,670 | 29.8 | 92.1 | 97.5 | 89.2 | 79.8 | Yes | EER | 8,614 | 96.5 | 99.6 | 99.8 | 98.2 | 98.6 | Yes |
| IER | 3,829 | 21.1 | 96.1 | 99.5 | 100.0 | 80.1 | Yes | JUE | 3,645 | 98.5 | 99.1 | 99.0 | 97.9 | 98.7 | Yes |
| SJE | 2,880 | 31.8 | 95.7 | 98.9 | 99.5 | 81.9 | Yes | LabE | 4,592 | 96.4 | 98.9 | 99.8 | 98.2 | 98.8 | Yes |
| AER | 7,284 | 21.1 | 94.4 | 84.5 | 93.6 | 82.7 | Yes | JECTRICS | 9,773 | 99.0 | 98.3 | 99.6 | 98.6 | 98.9 | Yes |
| JPEMicro | 235 | – | – | – | 83.0 | 83.0 | Yes | JME | 4,965 | 98.0 | 98.7 | 99.6 | 99.1 | 99.0 | Yes |
| JAE | 2,053 | 70.2 | 68.5 | 93.7 | 98.1 | 84.7 | Yes | RDE | 4,211 | 97.5 | 96.8 | 99.1 | 99.8 | 99.0 | Yes |
| JLE | 1,995 | 41.2 | 92.8 | 97.4 | 96.5 | 85.0 | Yes | JAPE | 3,963 | 99.2 | 98.3 | 99.5 | 98.7 | 99.0 | Yes |
| JPEMac | 117 | – | – | – | 85.5 | 85.5 | Yes | JEDC | 7,839 | 98.5 | 99.4 | 99.5 | 98.0 | 99.0 | Yes |
| IMFER | 1,045 | – | 0.0 | 76.4 | 100.0 | 86.5 | Yes | EE | 2,230 | 81.8 | 98.2 | 99.9 | 99.8 | 99.1 | Yes |
| QJE | 3,620 | 95.2 | 88.9 | 82.4 | 91.6 | 88.9 | Yes | WD | 16,154 | 97.4 | 99.4 | 99.5 | 99.3 | 99.1 | Yes |
| JEEA | 3,453 | – | 83.9 | 93.4 | 96.8 | 91.4 | Yes | JEEM | 5,026 | 98.3 | 99.2 | 99.7 | 99.0 | 99.2 | Yes |
| REStud | 4,126 | 84.5 | 89.1 | 93.5 | 95.1 | 91.7 | Yes | JPopE | 3,002 | 98.2 | 99.0 | 100.0 | 100.0 | 99.5 | Yes |
| JEGEO | 2,251 | – | 76.1 | 97.9 | 99.1 | 93.0 | Yes | TE | 1,159 | – | 100.0 | 99.7 | 99.3 | 99.5 | Yes |
| JDS | 5,938 | 92.0 | 72.2 | 99.3 | 98.8 | 93.5 | Yes | JHE | 5,717 | 98.8 | 99.5 | 99.8 | 99.8 | 99.6 | Yes |
| JBES | 4,699 | 82.6 | 96.5 | 98.8 | 99.5 | 95.1 | Yes |  |  |  |  |  |  |  |  |

Resolved first-affiliation coverage by journal and decade (%)

*Notes:* Percentage of regular-article author slots with a resolved first-affiliation country after Crossref repair, by publication decade; ‘All’ pools 1990–2025 and ‘Slots’ gives the pooled denominator including Crossref-only works. Journals are ordered by pooled coverage. A dash marks a decade with no regular articles in the corpus (the *Review of Development Economics* starts in 1997). ‘$\ge$65%’ records eligibility under the coverage rule; *WBER* clears 65% overall yet is excluded by name (Appendix [16](#app:A10)). Source: `output/r1/tables/journal_coverage_decade.csv` and `output/r1/tables/journal_coverage_rule.csv`.

# Slot adjudication and regular-article rules

First affiliations are reconstructed by a common mechanical rule across all 26 countries, taking each author’s initial listed institution from OpenAlex and repairing missing addresses from Crossref deposits (Alonso-Álvarez and Eck 2025). Candidate South African author slots were then verified individually to guard against secondary visiting appointments listed after a foreign primary workplace. Inherited decisions from the earlier 19-journal study are retained. Three independent language models (Fable 5.1, Gemini Argon 4, and Codex Astra) coded the 224 new candidate slots in the expanded core banks and 230 candidate slots in the *Review of Development Economics* blind to one another. Pairwise coder agreement exceeds 97.3% on both tasks (Fleiss kappa 0.97 and 0.96), and every slot reached at least a two-of-three majority.

Consensus outcomes and count adjustments appear in Tables [3](#tab:adjudication) and [4](#tab:prepost). Ordering accounts for almost every change: 20 of the 146 expanded-bank slots that the mechanical rule placed in South Africa list a foreign primary workplace ahead of a secondary South African affiliation. Those corrections trim South Africa’s headline top-30 total from 39 to 36 regular articles and its top-50 total from 61 to 57. Its top-five count stays at two, and its core-set ranks do not move. Across every journal, the regular-article filter removes historical *AER Papers and Proceedings* issues, *AER* items of six pages or fewer, non-article types, book reviews, front matter, comments, replies, and corrections. Earlier-frame South African period sample flows and comparator unresolved-affiliation growth bounds are preserved in Tables [5](#tab:sampleflow) and [6](#tab:affilmissing) alongside Check A1.

|  | Three-model consensus decision |  |  |  |
|:---|---:|---:|---:|---:|
| 2-4 Mechanical suggestion | SA first | SA not first | No SA | Total |
| *Panel A: South African candidate slots in the expanded journal banks* ($N=224$) |  |  |  |  |
| SA first affiliation | 126 | 20 | 0 | 146 |
| SA affiliation, not first | 3 | 33 | 2 | 38 |
| No SA affiliation | 1 | 3 | 31 | 35 |
| Unclear | 4 | 0 | 1 | 5 |
| Consensus total | 134 | 56 | 34 | 224 |
| Unanimous / two of three | 218 / 6 |  |  |  |
| Consensus equals mechanical suggestion | 190 of 224 |  |  |  |
|  |  |  |  |  |
| SA first affiliation | 31 | 1 | 0 | 32 |
| SA affiliation, not first | 1 | 2 | 3 | 6 |
| No SA affiliation | 0 | 0 | 187 | 187 |
| Unclear | 0 | 0 | 5 | 5 |
| Consensus total | 32 | 3 | 195 | 230 |
| Unanimous / two of three | 226 / 4 |  |  |  |
| Consensus equals mechanical suggestion | 220 of 230 |  |  |  |

Three-model decisions on South African candidate author slots

*Notes:* Rows give the label suggested by the common mechanical first-affiliation rule; columns give the majority decision of three independent language models (Fable 5.1, Gemini Argon 4, and Codex Astra) coding blind to one another. Panel A covers new candidate slots in the expanded journal banks; Panel B covers the *Review of Development Economics*. Source: `data/processed/r1/sa_adjudication_consensus.csv`, `data/processed/r1/sa_adjudicated_rde.csv`, and `data/processed/r1/sa_worklist_rde.csv`.

|  | Articles |  | Article-equivalents |  | Rank (of 26) |  |
|:---|---:|---:|---:|---:|---:|---:|
| 2-3 (lr)4-5 (lr)6-7 Journal set | Before | After | Before | After | Before | After |
| *1990–2025* |  |  |  |  |  |  |
| Top five | 2 | 2 | 0.6 | 0.6 | 22 | 22 |
| Headline top 30 | 39 | 36 | 17.5 | 15.7 | 18 | 18 |
| Top 50 (44 journals) | 61 | 57 | 30.4 | 27.5 | 18 | 18 |
| Development economics | 49 | 46 | 29.2 | 28.6 | 9 | 11 |
| Development studies | 220 | 215 | 139.8 | 139.2 | 2 | 2 |
| Development studies excl. *JAE* | 160 | 158 | 97.5 | 99.5 | 2 | 2 |
| *2015–2024* |  |  |  |  |  |  |
| Top five | 2 | 2 | 0.6 | 0.6 | 18 | 18 |
| Headline top 30 | 23 | 22 | 10.1 | 8.9 | 18 | 18 |
| Top 50 (44 journals) | 34 | 33 | 16.0 | 14.1 | 18 | 18 |
| Development economics | 28 | 26 | 16.7 | 16.1 | 7 | 8 |
| Development studies | 126 | 116 | 77.2 | 72.7 | 2 | 2 |
| Development studies excl. *JAE* | 99 | 92 | 59.0 | 57.5 | 2 | 2 |

South African counts before and after the slot decisions

*Notes:* ‘Before’ applies the mechanical first-affiliation reconstruction within the coverage-qualified journal frame; ‘After’ applies the inherited and three-model slot decisions to the same frame. Articles count papers with at least one South African first affiliation; article-equivalents sum $1/n$ author shares. Ranks are by article count across the 26 countries. Source: `output/r1/tables/sa_all_numbers_pre_post.csv`.

|              |           |          |       |       |       |      |
|:-------------|----------:|---------:|------:|------:|------:|:-----|
| Period       | Collected | Journals |       |       |       |      |
| abstracts    |           |          |       |       |       |      |
| journals     |           |          |       |       |       |      |
| SA weight    |           |          |       |       |       |      |
| retained (%) |           |          |       |       |       |      |
| 1990-1994    |       406 |      337 |   207 |   207 |   202 | 61.4 |
| 1995-1999    |       435 |      395 |   257 |   257 |   242 | 64.1 |
| 2000-2004    |       777 |      635 |   431 |   431 |   405 | 67.3 |
| 2005-2009    |      1121 |      936 |   742 |   742 |   699 | 80.2 |
| 2010-2014    |      2451 |     2106 |  1747 |  1747 |  1650 | 85.1 |
| -2019        |      3426 |     3134 |  2491 |  2490 |  2298 | 84.0 |
| 2020-2024    |      5313 |     5084 |  4392 |  4389 |  3950 | 89.0 |
| 2025-2025    |      1285 |     1235 |  1149 |  1149 |  1051 | 95.8 |
| All years    |     15214 |    13862 | 11416 | 11412 | 10497 | 84.4 |

South African national sample construction by period (earlier topic frame)

*Notes:* Earlier-frame period reconciliation reproduced from the submitted version (`tables_national_sample_flow.tex`); see Table [\[tab:A1_sample_flow\]](#tab:A1_sample_flow) for the symmetric first-affiliation sample flow used in Section 5.

|                      |      |      |             |       |
|:---------------------|:-----|:-----|:------------|:------|
| Country              |      |      |             |       |
| early (%)            |      |      |             |       |
| late (%)             |      |      |             |       |
| range                |      |      |             |       |
| affiliation          |      |      |             |       |
| Argentina            | 5.3  | 7.3  | 4.69–5.43   | 4.98  |
| Bangladesh           | 7.1  | 3.7  | 15.58–17.75 | 14.19 |
| Brazil               | 6.0  | 5.7  | 4.74–5.27   | 4.76  |
| Chile                | 6.4  | 5.9  | 3.95–4.64   | 4.40  |
| Colombia             | 8.2  | 7.4  | 9.66–11.27  | 10.40 |
| Czechia              | 5.7  | 4.4  | 5.07–5.65   | 5.01  |
| Egypt                | 5.0  | 4.0  | 12.84–14.21 | 12.90 |
| Finland              | 3.1  | 3.4  | 2.03–2.15   | 2.22  |
| Greece               | 2.9  | 2.9  | 2.72–2.84   | 2.79  |
| India                | 5.3  | 3.7  | 10.14–10.90 | 9.97  |
| Indonesia            | 6.0  | 6.1  | 68.37–74.53 | 68.85 |
| Israel               | 2.5  | 3.2  | 1.45–1.53   | 1.48  |
| Kazakhstan           | 8.9  | 10.5 | 26.18–31.45 | 25.36 |
| Malaysia             | 3.4  | 4.8  | 11.31–12.48 | 11.79 |
| Mexico               | 9.2  | 7.8  | 5.77–6.84   | 6.11  |
| New Zealand          | 4.5  | 2.1  | 1.62–1.71   | 1.71  |
| Poland               | 5.0  | 2.6  | 5.07–5.33   | 5.28  |
| Portugal             | 3.5  | 3.4  | 3.62–3.91   | 3.88  |
| Russia               | 6.1  | 7.0  | 14.25–15.39 | 14.04 |
| South Korea          | 4.0  | 2.3  | 3.87–4.11   | 3.98  |
| Thailand             | 3.5  | 2.0  | 7.79–8.33   | 7.87  |
| Turkey               | 2.4  | 3.2  | 14.75–15.55 | 15.11 |
| United Arab Emirates | 1.7  | 2.4  | 8.25–8.71   | 8.50  |
| Uruguay              | 9.1  | 7.4  | 5.59–7.35   | 6.33  |
| Vietnam              | 15.8 | 5.3  | 37.85–44.30 | 36.09 |

Unresolved comparator affiliations and output-growth sensitivity

*Notes:* Unweighted percentage of unresolved author positions in journal-confirmed comparator records in 2000–09 and 2015–24, with national output growth bounds assigning unresolved fractional mass to the domestic country in one window and none in the other. Reproduced from the submitted version (`tables_affiliation_missingness.tex`).

# QS subject rankings

Subject rankings from the 2026 QS World University Rankings across Economics and Econometrics and Development Studies appear in Table [\[tab:qs_subject\]](#tab:qs_subject) for South Africa and all 25 comparators (Quacquarelli Symonds 2026). In Development Studies, South Africa places six universities in the global table, more than any comparator country. The University of Cape Town ranks 11th worldwide and the University of the Witwatersrand ranks 25th. In Economics and Econometrics, five South African departments are ranked overall. But none enters the global top 200, with Cape Town in the 201–250 band whereas 13 comparator countries place departments inside the top 200.

A no-intercept regression of published overall scores on the four published indicator scores recovers the exact subject weights to within 0.06 score points (Table [7](#tab:qsweights)). Academic reputation carries 60% of the Development Studies score against 40% in Economics and Econometrics. Citations per paper and the h-index carry larger weights in economics. Indicator scores for ranked South African institutions (Table [8](#tab:qsscores)) show that all five domestic economics departments exceed the comparator median on citations per paper and the h-index. Four of the five nevertheless trail the comparator median on academic reputation, whereas Cape Town (79.0) and Witwatersrand (71.8) sit well above the comparator median (62.5) in development studies.

| Recovered weight (%) | Economics & Econometrics | Development Studies |
|:---|---:|---:|
| Academic Reputation | 40.0 | 60.0 |
| Employer Reputation | 20.0 | 10.0 |
| Citations per Paper | 20.1 | 15.0 |
| H-index Citations | 19.9 | 15.0 |
| Institutions ranked | 699 | 150 |
| Institutions with published overall score | 202 | 50 |
| Maximum absolute residual (score points) | 0.05 | 0.06 |
| US institutions in global top 10 | 7 | 1 |
| UK institutions in global top 10 | 3 | 7 |

Recovered QS 2026 subject weights and composition of the global top 10

*Notes:* Weights are coefficients from a no-intercept least-squares regression of the published overall score on the four published indicator scores across all institutions with a published overall score in each subject table. Source: QS World University Rankings by Subject 2026 (Quacquarelli Symonds 2026).

| Institution | Rank | Academic rep. | Employer rep. | Citations/paper | H-index |
|:---|---:|---:|---:|---:|---:|
| *Economics & Econometrics* |  |  |  |  |  |
| University of Cape Town | 201-250 | 57.9 | 60.8 | 77.9 | 74.0 |
| University of Pretoria | 301-350 | 47.6 | 55.8 | 80.4 | 78.6 |
| University of Witwatersrand | 351-400 | 49.9 | 54.9 | 76.4 | 73.0 |
| Stellenbosch University | 401-450 | 46.6 | 54.9 | 76.5 | 71.8 |
| University of Johannesburg | 401-450 | 44.9 | 49.4 | 77.5 | 76.9 |
| Median, 164 ranked comparator institutions | – | 51.5 | 57.9 | 73.5 | 66.0 |
|  |  |  |  |  |  |
| University of Cape Town | 11 | 79.0 | 70.0 | 83.2 | 86.8 |
| University of Witwatersrand | 25 | 71.8 | 67.9 | 76.2 | 84.7 |
| University of Johannesburg | 51-100 | 55.5 | 54.5 | 79.5 | 92.8 |
| University of Pretoria | 51-100 | 59.5 | 64.8 | 75.9 | 78.0 |
| Stellenbosch University | 101-150 | 52.1 | 60.3 | 78.4 | 84.0 |
| University of the Western Cape | 101-150 | 54.0 | 49.5 | 78.7 | 72.6 |
| Median, 23 ranked comparator institutions | – | 62.5 | 69.5 | 75.4 | 71.3 |

QS 2026 indicator scores of South African institutions

*Notes:* Indicator scores (0–100) published by QS for 2026. Ranks beyond 200 in economics and 50 in development studies are reported in bands. ‘Median’ rows give the median across ranked institutions in the 25 comparator countries. Source: as in Table [7](#tab:qsweights).

# Abstract classification, validation, and full residuals

National economics journal abstracts in Section 5 are classified under a fixed 67-category codebook (Table [9](#tab:codebook)). The scheme covers economics status, primary JEL letter, 24 multi-select substantive subfields, ten primary empirical or theoretical methods, and ten multi-select data sources. Two coding rules anchor the methodological split. Method codes record what an empirical exercise estimates rather than causal claims in its title, so autoregressive distributed lag or Granger-causality regressions count as time-series econometrics rather than causal designs. Dynamic macro panels estimated across country or regional aggregates likewise count as time-series econometrics, whereas household, individual, or firm panels count as cross-section or panel regression.

Codex GPT-6.1 Sol classified the 139,291 abstract records, with 200 pilot abstracts carrying the three-validator consensus. Two stratified random validation rounds of 300 records each (100 South African and 200 comparator records per round) were coded blind by Fable 5.1, Gemini Argon 4, and Codex Astra. Weighted agreement with the three-model majority reaches 94.6% on economics status, 91.1% on primary JEL field, 90.4% on primary method, and 96.3% on geographic setting. Portfolio-weighted category precision and recall by stratum across the pooled validation records with the required consensus labels appear in Table [10](#tab:solagree), and pooled method confusion counts follow in Table [11](#tab:solmatrix).

| Question | Categories and decision rules |
|:---|:---|
|  |  |
| Question | Categories and decision rules |
|  |  |
|  |  |
| Economics status | *core*: the research question and analysis are economic, whatever the journal; *adjacent*: economic content inside another discipline’s question (for example, a costing inside a clinical trial); *non-economics*: no economic question or method. Decided on the research question, not the authors or journal. |
| Primary JEL field | One first-level JEL letter (A–R, Y, Z). O is used only when development is the question, not because the country is poor; C only when the method is the contribution; M absorbs business and management papers without an economic question. |
| Subfields (multi-select) | Urban and spatial (R1–R5, housing, transport); crime and conflict (K42, policing, violence); IO and competition (L1–L4, regulation, procurement); behavioural and experimental (D9, C9); political economy and public choice (D7, P16, H11); theory and mathematical (C6, C7, D5, D8); econometric methods (C1–C5 contributions); energy (Q4); environment and climate (Q5); agriculture and land (Q1, Q15); health (I1); education (I2); poverty, inequality and transfers (I3, D31, D63); labour markets (J); migration (F22, J61, O15); firms and productivity (D2, L2, firm-level O3); trade (F1); monetary and central banking (E4, E5); fiscal and tax (H2, H3, H5, H6); financial markets and asset pricing (G1); banking and credit (G2); economic history (N); race and affirmative action (J15, J7); gender and demography (J1). |
| Primary method | *Causal design*: an explicit identification strategy (RCT, natural experiment, difference-in-differences or event study, IV with an argued exclusion restriction, regression discontinuity, synthetic control, bunching). *Structural quantitative*: an estimated or calibrated economic model (structural estimation, DSGE or CGE, quantitative macro). *Theory*: a formal model without estimation. *Time-series econometrics*: dynamics of aggregates or prices without a design-based identification argument (VAR, cointegration, ARDL, Granger causality, GARCH, connectedness, country-panel “nexus” models). *Cross-section or panel regression*: relationships across people, households, firms, or regions without a design-based argument, including decompositions. *Descriptive statistics*: tables, figures, indices, or accounting exercises without regression. *Qualitative or interpretive*: case studies, interviews, documentary or policy argument. *Prediction or machine learning*: prediction is the goal. *Methods development*: a new estimator, test, algorithm, or Monte Carlo evidence. *Review or other*: literature reviews, surveys, meta-analyses, tutorials. |
| Data (multi-select) | Administrative microdata; survey microdata; experimental; financial-market series; macro aggregate series; cross-country panel; geospatial or remote sensing; text or archival; qualitative fieldwork; none (theory, review). |
| Setting and confidence | Geographic focus (own country, another single country, multi-country, none); confidence (high, medium, low). Records without a usable abstract are coded from the title with low confidence. |

Classification codebook (v1.1)

| Category         | Stratum |  TP |  FP |  FN |  TN | Precision (%) | Recall (%) |
|:-----------------|:--------|----:|----:|----:|----:|--------------:|-----------:|
| causal design    | SA      |   2 |   0 |   1 | 196 |         100.0 |       75.0 |
| causal design    | Peers   |   6 |   1 |   2 | 387 |          72.5 |       80.2 |
| theory           | SA      |   7 |   0 |   2 | 190 |         100.0 |       93.9 |
| theory           | Peers   |  23 |   1 |   2 | 370 |          95.3 |       95.3 |
| ts econometrics  | SA      |  40 |   3 |   0 | 156 |          92.9 |      100.0 |
| ts econometrics  | Peers   |  67 |   8 |   3 | 318 |          95.5 |       97.3 |
| admin microdata  | SA      |  17 |   3 |   0 | 180 |          87.3 |      100.0 |
| admin microdata  | Peers   |  29 |   6 |   0 | 365 |          50.4 |      100.0 |
| survey microdata | SA      |  30 |   1 |   1 | 168 |          98.5 |       98.9 |
| survey microdata | Peers   |  59 |   0 |   1 | 340 |         100.0 |       99.8 |
| experimental     | SA      |   0 |   1 |   0 | 199 |             – |          – |
| experimental     | Peers   |   6 |   3 |   0 | 391 |          66.6 |      100.0 |

Category precision and recall against three-model consensus, by stratum

*Notes:* Comparison of Sol’s category flags against the blind majority consensus of Fable 5.1, Gemini Argon 4, and Codex Astra across pooled validation rounds 1 and 2 in the South African (‘SA’) and comparator (‘Peer’) strata, across validation records with the required consensus labels. Raw TP, FP, FN, and TN counts denote true positives, false positives, false negatives, and true negatives; precision and recall use portfolio weights. Source: `output/r2/x/A4_precision_recall.csv`.

| Stratum | Consensus | \(1\) | \(2\) | \(3\) | \(4\) | \(5\) | \(6\) | \(7\) | \(8\) | \(9\) | \(10\) |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ZA | causal design | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 |
| ZA | cs panel regression | 24 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| ZA | descriptive stats | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 27 | 0 | 0 |
| ZA | methods development | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| ZA | prediction ml | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 |
| ZA | qualitative interpretive | 0 | 0 | 4 | 0 | 63 | 0 | 0 | 1 | 0 | 0 |
| ZA | review other | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| ZA | structural quant | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| ZA | theory | 0 | 0 | 0 | 1 | 0 | 7 | 0 | 0 | 0 | 1 |
| ZA | ts econometrics | 0 | 40 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| other | causal design | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 |
| other | cs panel regression | 51 | 6 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| other | descriptive stats | 0 | 0 | 0 | 1 | 2 | 0 | 1 | 61 | 0 | 1 |
| other | methods development | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 |
| other | prediction ml | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 |
| other | qualitative interpretive | 0 | 0 | 7 | 0 | 109 | 1 | 0 | 4 | 1 | 0 |
| other | review other | 0 | 0 | 17 | 0 | 3 | 0 | 0 | 0 | 0 | 0 |
| other | structural quant | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 1 | 0 | 0 |
| other | theory | 0 | 0 | 0 | 1 | 0 | 23 | 0 | 0 | 0 | 1 |
| other | ts econometrics | 2 | 67 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |

Method confusion counts, pooled validation rounds by stratum

*Notes:* Rows give the blind three-model consensus primary method and columns ‘(1)’–‘(10)’ give Sol’s assigned method in the same order: (1) cross-section or panel regression (`cs_panel_regression`), (2) time-series econometrics (`ts_econometrics`), (3) review or other (`review_other`), (4) structural quantitative (`structural_quant`), (5) qualitative or interpretive (`qualitative_interpretive`), (6) formal theory (`theory`), (7) prediction or machine learning (`prediction_ml`), (8) descriptive statistics (`descriptive_stats`), (9) causal design (`causal_design`), and (10) methods development (`methods_development`). Pooled over validation rounds 1 and 2 by stratum. Source: `output/r2/x/A4_method_confusion_matrix.csv`.

For category $k$, comparator country $c$, and five-year period $t$, let $s_{kct}$ denote the country-period share of symmetric first-affiliation core-economics output in category $k$. Shares are weighted by expansion factors and domestic first-affiliation fractions across the 65,596 comparator records. Fractional-logit quasi-likelihood across the 25 comparators estimates
$$
E[s_{kct}\mid x_{ct}]
 =\Lambda\!\left(\alpha_k+\beta_k\log y_{ct}+\gamma_k\log P_{ct}+\delta_{kt}\right),
$$
where $\Lambda(\cdot)$ is the logistic link, $y_{ct}$ and $P_{ct}$ are period averages of real GDP per person and population, and $\delta_{kt}$ are period fixed effects. Period predictions evaluated at South Africa’s covariates and weighted by South Africa’s core-economics output across periods form the predicted benchmark. Confidence intervals come from 999 comparator-country cluster bootstrap draws. All modelled categories and two-sided validation-adjusted percentage-point gaps (Angelopoulos et al. 2023; Ludwig et al. 2025) appear in Table [12](#tab:residuals).

| Category | SA raw $N$ | SA % | Predicted % | $\log_2$ ratio | 95% interval | Corrected gap (pp) | Gap 95% interval |
|:---|---:|---:|---:|---:|:---|---:|:---|
|  |  |  |  |  |  |  |  |
| Category | SA raw $N$ | SA % | Predicted % | $\log_2$ ratio | 95% interval | Corrected gap (pp) | Gap 95% interval |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
| prior_rounds/r2/tables/appendix/tab_fm_residuals.tex |  |  |  |  |  |  |  |

South African fields, methods, and data sources relative to peer predictions: all categories

# Career census construction, author concentration, and networks

Leading-journal authors in Sections 3 and 6 are linked to the biographical career census of leading-journal authors. Candidate authors were discovered through journal publications, institutional affiliation histories, and co-authorship links within the earlier 19-journal working-paper frame. A language-model pipeline read public curricula vitae, university profiles, doctoral dissertations, and biographical notes for each candidate, recording country evidence separately for secondary schooling, undergraduate study, and doctoral training. An economist enters a country’s broad education census when documented evidence places at least one education stage there regardless of current workplace. For doctoral-route comparisons, eligibility requires documented school or undergraduate education in the home country (‘school OR ug’) so that foreign students arriving only for a PhD are not counted as domestic-origin graduates. Because the census was built on the 19-journal frame and not collected afresh for journals added only in the expanded 44-journal bank, unlinked home-affiliated top-30 authors are tallied explicitly in Table [13](#tab:education) alongside 26-country doctoral routes in Table [14](#tab:routes).

|  | Census | Regular top-five articles |  |  |  |  | Headline top-30 articles |  |  |  | Unlinked |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3-7 (lr)8-11 Country | people | All | Strict | Home | Foreign | Unres. | All | Strict | Home | Foreign | authors |
| Israel | 320 | 485 | 447 | 135 | 290 | 94 | 1,274 | 1,140 | 515 | 678 | 172 |
| India | 518 | 376 | 364 | 26 | 298 | 64 | 1,505 | 1,418 | 215 | 1,197 | 185 |
| Turkey | 166 | 244 | 240 | 20 | 209 | 26 | 782 | 772 | 98 | 658 | 73 |
| Argentina | 215 | 231 | 231 | 17 | 194 | 30 | 868 | 843 | 145 | 711 | 24 |
| South Korea | 241 | 120 | 118 | 33 | 78 | 15 | 693 | 689 | 220 | 423 | 240 |
| Brazil | 281 | 117 | 110 | 30 | 77 | 15 | 601 | 572 | 240 | 372 | 109 |
| Russia | 127 | 114 | 108 | 20 | 80 | 27 | 362 | 326 | 68 | 272 | 122 |
| Chile | 202 | 106 | 103 | 26 | 71 | 17 | 488 | 469 | 188 | 301 | 89 |
| Portugal | 150 | 72 | 71 | 17 | 49 | 9 | 410 | 395 | 154 | 251 | 81 |
| New Zealand | 78 | 67 | 62 | 6 | 41 | 20 | 433 | 410 | 55 | 344 | 113 |
| Poland | 64 | 64 | 58 | 2 | 51 | 11 | 171 | 151 | 20 | 132 | 34 |
| Mexico | 84 | 57 | 53 | 7 | 45 | 7 | 204 | 194 | 54 | 146 | 135 |
| Greece | 95 | 56 | 56 | 5 | 45 | 6 | 351 | 342 | 52 | 271 | 69 |
| Colombia | 152 | 42 | 42 | 7 | 29 | 7 | 273 | 271 | 94 | 175 | 51 |
| Finland | 108 | 27 | 17 | 9 | 12 | 6 | 272 | 138 | 146 | 120 | 109 |
| Uruguay | 38 | 25 | 25 | 1 | 24 | 0 | 120 | 120 | 22 | 98 | 11 |
| Indonesia | 29 | 25 | 25 | 4 | 13 | 9 | 56 | 55 | 14 | 29 | 15 |
| Czechia | 65 | 18 | 15 | 13 | 6 | 0 | 106 | 81 | 58 | 53 | 60 |
| Bangladesh | 46 | 12 | 12 | 4 | 7 | 1 | 95 | 88 | 13 | 80 | 18 |
| Egypt | 16 | 9 | 9 | 0 | 8 | 1 | 45 | 44 | 5 | 38 | 10 |
| Vietnam | 18 | 7 | 7 | 0 | 7 | 0 | 38 | 35 | 1 | 34 | 8 |
| **South Africa** | 111 | 6 | 5 | 2 | 5 | 0 | 81 | 67 | 24 | 57 | 16 |
| Malaysia | 8 | 5 | 1 | 0 | 4 | 1 | 27 | 6 | 1 | 20 | 13 |
| Thailand | 12 | 2 | 2 | 2 | 0 | 0 | 13 | 13 | 5 | 8 | 11 |
| Kazakhstan | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 1 | 7 |
| United Arab Emirates | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 38 |

Education-based publication counts, 1990–2025

*Notes:* Distinct regular articles with at least one author educated in the country, linked by OpenAlex author ID. ‘Census people’: census members for the country. ‘Strict’: at least one linked author with documented school or undergraduate education in the country. ‘Home’, ‘Foreign’, and ‘Unres.’ split articles by that author’s first-affiliation country. ‘Unlinked authors’: home-affiliated headline top-30 authors without a census record. Source: `output/r1/tables/education_counts_26.csv`.

| Country              | Eligible | Known | Foreign | Foreign (%) |  Bounds (%) |
|:---------------------|---------:|------:|--------:|------------:|------------:|
| United Arab Emirates |        1 |     1 |       1 |       100.0 | 100.0–100.0 |
| Thailand             |       10 |    10 |      10 |       100.0 | 100.0–100.0 |
| Vietnam              |       14 |    14 |      14 |       100.0 | 100.0–100.0 |
| Bangladesh           |       41 |    39 |      39 |       100.0 |  95.1–100.0 |
| Kazakhstan           |        1 |     1 |       1 |       100.0 | 100.0–100.0 |
| Mexico               |       73 |    68 |      67 |        98.5 |   91.8–98.6 |
| South Korea          |      232 |   230 |     226 |        98.3 |   97.4–98.3 |
| Colombia             |      145 |   129 |     126 |        97.7 |   86.9–97.9 |
| Chile                |      186 |   178 |     172 |        96.6 |   92.5–96.8 |
| Indonesia            |       27 |    27 |      26 |        96.3 |   96.3–96.3 |
| Turkey               |      163 |   160 |     154 |        96.2 |   94.5–96.3 |
| Argentina            |      199 |   193 |     182 |        94.3 |   91.5–94.5 |
| Egypt                |       15 |    15 |      14 |        93.3 |   93.3–93.3 |
| Greece               |       90 |    88 |      81 |        92.0 |   90.0–92.2 |
| India                |      455 |   437 |     388 |        88.8 |   85.3–89.2 |
| Uruguay              |       38 |    37 |      32 |        86.5 |   84.2–86.8 |
| Portugal             |      132 |   127 |     107 |        84.3 |   81.1–84.8 |
| Malaysia             |        5 |     5 |       4 |        80.0 |   80.0–80.0 |
| Russia               |      106 |   105 |      84 |        80.0 |   79.2–80.2 |
| New Zealand          |       58 |    55 |      42 |        76.4 |   72.4–77.6 |
| Brazil               |      246 |   241 |     174 |        72.2 |   70.7–72.8 |
| Israel               |      250 |   242 |     161 |        66.5 |   64.4–67.6 |
| South Africa         |       81 |    72 |      43 |        59.7 |   53.1–64.2 |
| Poland               |       50 |    49 |      29 |        59.2 |   58.0–60.0 |
| Czechia              |       37 |    36 |      17 |        47.2 |   45.9–48.6 |
| Finland              |       40 |    37 |      15 |        40.5 |   37.5–45.0 |

Foreign doctorates among school- or undergraduate-origin census authors

*Notes:* Career-census authors with documented school or undergraduate origin in each country (‘Eligible’), count with a recorded doctoral country (‘Known’), count and percentage earning the doctorate abroad (‘Foreign’ and ‘Foreign (%)’), and missing-country bounds (‘Bounds (%)’) assigning unknown doctorates all home or all abroad. Source: `output/r2/y/A12_foreign_PhD_routes.csv` (`population = undergraduate_or_school`).

Identified-author concentration across all 26 countries is reported in Table [15](#tab:concentration), and the earlier equal-pool simulation drawing 47 authors from Chile, Colombia, and Czechia over 1990–2025 follows in Table [\[tab:equal_pool\]](#tab:equal_pool). Pooling entrants across 36 years mixes cohorts with unequal career windows. That equal-pool table is therefore descriptive only, and Check A7 provides the cohort-matched ten-year repeat-publication test used in Section 3. Former main-text summary counts for doctoral routes and earlier co-authorship ties are preserved in Table [\[tab:training_networks\]](#tab:training_networks). Corpus-bounded and full-history earlier top-five co-authorship rates across South Africa and the reweighted Latin American peers in the 12 common-support journal-by-period cells of 2015–24 follow in Tables [16](#tab:networks) and [17](#tab:networkcells).

|  |  |  | Article- | Top-10 | Effective | Authors with |  | Top-five | Unidentified |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 7-8 Country | Authors | Articles | equivalents | share (%) | authors | $\ge$2 | $\ge$3 | author slots | slots |
| Israel | 372 | 727 | 474.4 | 16.5 | 144.5 | 174 | 118 | 196 | 11 |
| South Korea | 346 | 509 | 289.7 | 17.2 | 149.4 | 104 | 48 | 58 | 20 |
| India | 338 | 424 | 244.7 | 14.6 | 182.1 | 91 | 43 | 76 | 16 |
| Brazil | 255 | 338 | 202.0 | 20.1 | 118.4 | 77 | 43 | 47 | 8 |
| Chile | 206 | 295 | 169.2 | 19.3 | 111.2 | 73 | 41 | 38 | 3 |
| Finland | 184 | 251 | 162.2 | 24.9 | 78.1 | 62 | 38 | 20 | 2 |
| Portugal | 160 | 237 | 141.4 | 29.9 | 67.3 | 65 | 33 | 33 | 3 |
| Russia | 161 | 226 | 123.6 | 21.7 | 92.6 | 56 | 24 | 85 | 3 |
| Mexico | 174 | 224 | 125.3 | 23.8 | 84.8 | 42 | 19 | 30 | 5 |
| New Zealand | 143 | 193 | 113.5 | 23.9 | 78.1 | 40 | 20 | 15 | 6 |
| Argentina | 98 | 169 | 93.8 | 33.6 | 49.4 | 43 | 28 | 25 | 3 |
| Turkey | 131 | 169 | 92.7 | 29.4 | 65.1 | 37 | 15 | 32 | 2 |
| Colombia | 117 | 136 | 73.4 | 30.4 | 63.4 | 29 | 11 | 9 | 1 |
| Greece | 102 | 136 | 87.4 | 33.7 | 42.6 | 35 | 18 | 9 | 4 |
| Czechia | 97 | 128 | 73.0 | 33.0 | 54.9 | 27 | 14 | 26 | 1 |
| Poland | 52 | 57 | 32.0 | 51.6 | 22.6 | 11 | 4 | 5 | 0 |
| United Arab Emirates | 38 | 56 | 25.2 | 51.0 | 26.5 | 14 | 7 | 6 | 1 |
| **South Africa** | 47 | 36 | 15.7 | 39.4 | 34.6 | 6 | 0 | 2 | 0 |
| Uruguay | 28 | 32 | 15.2 | 69.2 | 12.0 | 9 | 3 | 3 | 1 |
| Bangladesh | 26 | 31 | 11.3 | 62.4 | 18.5 | 5 | 1 | 5 | 0 |
| Indonesia | 27 | 24 | 9.5 | 62.8 | 17.8 | 4 | 2 | 6 | 0 |
| Egypt | 14 | 16 | 9.6 | 86.1 | 7.2 | 2 | 1 | 0 | 0 |
| Thailand | 18 | 16 | 7.2 | 77.1 | 12.9 | 1 | 0 | 3 | 0 |
| Malaysia | 14 | 16 | 7.0 | 87.5 | 9.4 | 2 | 0 | 0 | 0 |
| Vietnam | 9 | 9 | 5.1 | 100.0 | 4.0 | 1 | 1 | 1 | 0 |
| Kazakhstan | 8 | 9 | 3.8 | 100.0 | 5.7 | 1 | 1 | 2 | 1 |

Concentration of headline top-30 output among identified authors, 1990–2025

*Notes:* Authors with a domestic first affiliation on regular headline top-30 articles. ‘Effective authors’ is the inverse Herfindahl index of fractional output. Source: `output/r1/tables/rebuild_author_concentration.csv`.

| Group                  | Slots | Authors | Corpus (%) | Full history (%) |
|:-----------------------|------:|--------:|-----------:|-----------------:|
| South Africa           |    32 |      30 |       15.6 |             34.4 |
| Four peers, reweighted |   277 |     217 |       39.8 |             72.8 |

Corpus and full-history earlier top-five ties, common-support SA and reweighted peers

*Notes:* Domestic first-affiliation author slots in 2015–24 within the 12 journal-by-period cells containing at least one South African slot. ‘Corpus (%)’ restricts earlier co-authorship and partner top-five histories to the 55 retrieved corpus journals; ‘Full history (%)’ traces complete OpenAlex publication histories (Check A8). Source: `output/r2/z/A8_tie_summary.csv`.

| Journal | Period | SA slots | SA corpus | SA full | Peer slots | Peer corpus | Peer full | Weight |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|
| AEJApp | 2015–19 | 2 | 0.0 | 50.0 | 16 | 37.5 | 93.8 | 0.06 |
| AEJApp | 2020–24 | 2 | 0.0 | 0.0 | 10 | 80.0 | 90.0 | 0.06 |
| AER | 2020–24 | 2 | 50.0 | 100.0 | 7 | 42.9 | 100.0 | 0.06 |
| EJ | 2015–19 | 1 | 0.0 | 0.0 | 18 | 33.3 | 72.2 | 0.03 |
| EJ | 2020–24 | 2 | 50.0 | 50.0 | 20 | 75.0 | 85.0 | 0.06 |
| IER | 2020–24 | 1 | 0.0 | 100.0 | 8 | 50.0 | 87.5 | 0.03 |
| IMFER | 2020–24 | 1 | 0.0 | 0.0 | 5 | 40.0 | 60.0 | 0.03 |
| JDE | 2015–19 | 2 | 0.0 | 50.0 | 38 | 26.3 | 63.2 | 0.06 |
| JDE | 2020–24 | 10 | 30.0 | 30.0 | 75 | 29.3 | 66.7 | 0.31 |
| JIE | 2015–19 | 1 | 0.0 | 0.0 | 23 | 52.2 | 69.6 | 0.03 |
| JIE | 2020–24 | 1 | 0.0 | 100.0 | 33 | 48.5 | 72.7 | 0.03 |
| REStat | 2020–24 | 7 | 0.0 | 14.3 | 24 | 33.3 | 62.5 | 0.22 |

Corpus and full-history earlier top-five ties in the twelve common-support cells

*Notes:* Journal-by-period cells in 2015–19 and 2020–24 containing at least one South African domestic headline top-30 author slot, showing South African and pooled four-peer (Argentina, Brazil, Chile, and Colombia) slot counts, corpus-bounded and full-history tie shares, and South Africa’s cell weights. Source: `output/r2/z/A8_tie_cells.csv`.

# Authorship of research about South Africa across sets, periods, and topics

Domestic and foreign fractional authorship on regular articles studying South Africa are broken down across journal definitions, five-year windows, and substantive subfields in Table [18](#tab:about_sa). Figure [1](#fig:authorship_wedge) shows the authorship split across journal sets and periods alongside missing-affiliation bounds (Check A13). Without the *Journal of Development Economics*, the headline top 30 retains 50 regular articles about South Africa over 1990–2025 with 9.6% domestic and 83.1% foreign authorship. Without the *Journal of African Economies*, the development panel retains 253 articles with 29.0% domestic and 66.9% foreign authorship.

| Set or topic | Window | Articles | Domestic (%) | Foreign (%) | Unresolved (%) |
|:---|:---|---:|---:|---:|---:|
| *Panel A: Journal sets and time windows* |  |  |  |  |  |
| Headline top 30 | 1990–2025 | 80 | 10.2 | 85.2 | 4.6 |
|  | 2015–2024 | 36 | 12.0 | 81.6 | 6.5 |
|  | 2020–2024 | 24 | 15.7 | 82.9 | 1.4 |
| Headline top 30 (five-year windows) | 1990–1999 | 5 | 0.0 | 100.0 | 0.0 |
|  | 2000–2004 | 11 | 0.0 | 100.0 | 0.0 |
|  | 2005–2009 | 10 | 0.0 | 96.7 | 3.3 |
|  | 2010–2014 | 16 | 22.9 | 70.8 | 6.2 |
|  | 2015–2019 | 12 | 4.4 | 78.9 | 16.7 |
|  | 2020–2024 | 24 | 15.7 | 82.9 | 1.4 |
| Headline top 30 excl. *JDE* | 1990–2025 | 50 | 9.6 | 83.1 | 7.3 |
|  | 2015–2024 | 25 | 12.4 | 78.2 | 9.3 |
| Development panel (six journals) | 1990–2025 | 319 | 30.3 | 63.8 | 5.8 |
|  | 2015–2024 | 128 | 37.7 | 61.2 | 1.0 |
|  | 2020–2024 | 66 | 33.6 | 64.4 | 2.0 |
| Development panel excl. *JAE* | 1990–2025 | 253 | 29.0 | 66.9 | 4.0 |
|  | 2015–2024 | 107 | 37.2 | 61.6 | 1.2 |
| *Panel B: Topics within the headline top 30, 1990–2025 (66 topic-classified articles)* |  |  |  |  |  |
| Household welfare and poverty | 1990–2025 | 11.1 | 12.4 | 83.1 | 4.5 |
| Labour markets and employment | 1990–2025 | 10.1 | 9.5 | 89.9 | 0.7 |
| Fiscal policy and public economics | 1990–2025 | 7.5 | 3.7 | 85.7 | 10.6 |
| Political economy and institutions | 1990–2025 | 7.2 | 12.0 | 83.8 | 4.1 |
| Education and human capital | 1990–2025 | 5.3 | 11.2 | 83.2 | 5.6 |
| Firms, productivity, and industrial org. | 1990–2025 | 5.3 | 5.2 | 94.8 | 0.0 |
| Macroeconomics and growth | 1990–2025 | 5.1 | 2.9 | 89.2 | 7.8 |
| Race and affirmative action | 1990–2025 | 4.9 | 16.7 | 83.3 | 0.0 |
| Health and demography | 1990–2025 | 3.6 | 31.3 | 68.7 | 0.0 |
| Finance and banking | 1990–2025 | 3.6 | 2.8 | 70.4 | 26.9 |
| International trade | 1990–2025 | 1.9 | 7.0 | 93.0 | 0.0 |

Authorship of articles about South Africa across journal sets, periods, and topics

*Notes:* Fractional first-affiliation shares of regular articles identified from titles and abstracts as studying South Africa. In Panel A, ‘Articles’ reports integer paper counts (the 1990–1999 row pools two five-year windows; the remaining top-30 articles appeared in 2025). In Panel B, the third column reports total fractional article-equivalents across the 66 topic-classified headline top-30 articles. The six-journal development panel comprises *JDE*, *EDCC*, *RDE*, *WD*, *JDS*, and *JAE*. Source: `about_sa_counts_shares.csv` and `about_sa_topic_shares.csv`.

*[Figure not reproduced here — see JF_TheDismalState_sup_v4.pdf]*
Domestic and foreign fractional authorship of regular articles about South Africa across journal sets and five-year periods, 1990–2025, with missing-affiliation bounds.

# National portfolio sample construction and abstract availability (Check A1)

Comparator national records in Section 5 are defined symmetrically with South Africa by requiring positive domestic first-affiliation weight before peer benchmarks are estimated. Sample counts from raw OpenAlex economics-field works to the classified core-economics sample of 7,264 South African and 65,596 symmetric comparator articles appear in Table [\[tab:A1_sample_flow\]](#tab:A1_sample_flow). Retaining zero-first-affiliation comparator records gave 70,914 articles in an earlier specification, yet fractional-logit benchmarks were already weighted by first-affiliation fractions and barely move. Across journal-confirmed OpenAlex records (`output/r2/x/A1_abstract_availability_country.csv`), 17.3% of South Africa’s 15,214 collected works lack an abstract. That missing-abstract share sits inside the comparator range of 2.2% in Indonesia to 44.5% in Poland and below Chile’s 23.5%.

# Field-mix standardisation and within-field decomposition (Check A2)

South Africa’s heavy use of aggregate time-series econometrics could in principle reflect a large share of macroeconomics and finance papers rather than within-field empirical habits. To separate those channels, the pooled comparator sample is reweighted to match South Africa’s exact distribution across the 20 primary JEL fields in Table [\[tab:A2_field_mix\]](#tab:A2_field_mix). About 70.8% of South Africa’s pooled time-series surplus remains after holding pooled peers to South Africa’s field mix (40.4% in South Africa against 27.3% in raw pooled peers and 31.2% at South Africa’s field mix). Survey microdata (13.2% versus 11.8% field-standardised) and experimental data (0.7% versus 0.4% field-standardised) sit above the field-standardised pooled-peer benchmark. Their shortfalls in Section 5 therefore arise against income, population, and period predictions rather than as universal deficits against raw or field-matched peer averages.

# Portfolio and core-citation checks excluding finance (Check A3)

Corporate finance and asset-pricing articles (primary JEL G) are removed from the national portfolio and citation samples to check whether financial economics drives the main findings. That exclusion retains 5,200 South African and 50,909 symmetric comparator core-economics records (Table [\[tab:A3_no_finance\]](#tab:A3_no_finance)). The principal surpluses in time-series econometrics, macro aggregate series, cross-country panels, and race and affirmative action, along with the principal shortfalls in theory, administrative and survey microdata, firms and productivity, labour markets, and the urban-spatial-crime composite, persist outside finance. Prediction and machine learning retains a positive point estimate whose 95% interval crosses zero, and education and qualitative methods also lose statistical support once finance is dropped. Core-citation incidence among classified non-finance articles from 2011–20 likewise preserves a wide gap between South Africa (1.6% of cited non-finance articles) and Chile (4.6%; Table [\[tab:A3_citations\]](#tab:A3_citations)).

# Two-sided classification correction and error-equality tests (Check A4b)

Classifier error affects both South Africa’s observed shares and comparator peer predictions. Pooled blind three-model consensus labels across the 200 South African and 400 comparator validation records from the two rounds (including 170 and 321 records in the respective analysis portfolios) test net error differences and adjust both sides of each percentage-point gap in Table [\[tab:A4b_validation\]](#tab:A4b_validation). Across all 21 headline categories, zero error-difference intervals exclude zero at the 95% level. The main surpluses and shortfalls highlighted in Section 5 survive the two-sided adjustment, whereas causal designs and education retain negative point gaps whose corrected intervals cross zero and behavioural economics changes sign. A consensus of language models cannot detect errors that all three validating models share, and a single pooled comparator adjustment assumes that classification errors are proportionally similar across comparator countries.

# Paper-level core-citation incidence and citation percentiles (Check A5)

Batch shares of citing works can be skewed by a handful of heavily cited papers and by batch deduplication. Section 4 therefore measures paper-level core-citation incidence as the weighted share of cited national economics articles from 2011–20 that receive at least one citation from a headline top-30 journal. Peer contrasts and locally oriented subsets appear in Table [\[tab:A5_citations\]](#tab:A5_citations), and 26-country world citation percentiles and core-citation incidence rates follow in Tables [19](#tab:citlevels) and [20](#tab:citing). South Africa ranks seventh of 26 in world top-decile citation share (28.1%, 95% bootstrap interval 26.9%–29.3%), yet only 3.7% of those top-decile articles receive a core-journal citation (19th of 26, versus 16.2% and third in Chile). Across all cited articles, South Africa places 13th at 1.6% (versus 6.8% and fourth in Chile), and dropping cited articles published inside the headline top 30 leaves South Africa at 1.6% (13th).

|  | Frac. | Top-10% | Top-10% share |  |  | Top-1% share |  |  | Top-10% per m. |  |
|:---|---:|---:|---:|:---|---:|---:|:---|---:|---:|---:|
| 4-6 (lr)7-9 (lr)10-11 Country | articles | articles | % | 95% interval | Rk | % | 95% interval | Rk | No. | Rk |
| *Panel A: all countries, 2011–20* |  |  |  |  |  |  |  |  |  |  |
| Finland | 1,772.0 | 660.5 | 37.3 | \[35.3, 39.2\] | 1 | 2.83 | \[2.22, 3.57\] | 3 | 120.6 | 2 |
| New Zealand | 1,854.6 | 662.0 | 35.7 | \[33.6, 37.4\] | 2 | 2.37 | \[1.77, 2.99\] | 8 | 141.4 | 1 |
| Greece | 3,191.5 | 989.5 | 31.0 | \[29.3, 32.9\] | 3 | 2.42 | \[1.84, 3.05\] | 7 | 91.2 | 3 |
| Malaysia | 3,622.4 | 1,116.4 | 30.8 | \[28.8, 33.0\] | 4 | 3.90 | \[3.08, 4.66\] | 1 | 35.4 | 7 |
| United Arab Emirates | 718.1 | 213.2 | 29.7 | \[26.8, 33.1\] | 5 | 3.02 | \[2.04, 4.10\] | 2 | 25.0 | 10 |
| Portugal | 2,847.9 | 834.3 | 29.3 | \[27.4, 31.3\] | 6 | 2.19 | \[1.61, 2.84\] | 9 | 80.4 | 4 |
| **South Africa** | 4,262.9 | 1,197.9 | 28.1 | \[26.9, 29.3\] | 7 | 1.37 | \[1.10, 1.67\] | 14 | 21.1 | 12 |
| Israel | 1,533.2 | 430.3 | 28.1 | \[26.0, 30.0\] | 8 | 1.52 | \[1.04, 2.02\] | 13 | 50.8 | 6 |
| Vietnam | 1,619.0 | 441.5 | 27.3 | \[24.8, 29.8\] | 9 | 2.72 | \[1.83, 3.75\] | 4 | 4.7 | 19 |
| South Korea | 5,822.8 | 1,574.7 | 27.0 | \[25.1, 29.1\] | 10 | 1.67 | \[1.17, 2.14\] | 10 | 30.9 | 8 |
| Thailand | 1,147.5 | 262.4 | 22.9 | \[20.6, 25.4\] | 11 | 1.23 | \[0.70, 1.83\] | 15 | 3.7 | 22 |
| Bangladesh | 1,369.0 | 299.4 | 21.9 | \[19.6, 24.1\] | 12 | 2.54 | \[1.71, 3.54\] | 6 | 1.9 | 26 |
| Chile | 1,892.9 | 410.2 | 21.7 | \[19.9, 23.4\] | 13 | 1.21 | \[0.79, 1.71\] | 16 | 22.4 | 11 |
| Egypt | 931.3 | 191.6 | 20.6 | \[17.9, 22.9\] | 14 | 0.93 | \[0.48, 1.53\] | 17 | 1.9 | 25 |
| Turkey | 8,225.7 | 1,625.4 | 19.8 | \[18.1, 21.5\] | 15 | 2.71 | \[2.06, 3.52\] | 5 | 20.6 | 13 |
| India | 14,472.1 | 2,629.2 | 18.2 | \[16.5, 19.9\] | 16 | 1.56 | \[1.00, 2.19\] | 12 | 2.0 | 24 |
| Czechia | 3,147.6 | 544.9 | 17.3 | \[15.8, 19.0\] | 17 | 1.63 | \[1.17, 2.26\] | 11 | 51.5 | 5 |
| Uruguay | 219.2 | 31.3 | 14.3 | \[10.4, 18.0\] | 18 | 0.77 | \[0.16, 1.56\] | 20 | 9.3 | 14 |
| Argentina | 1,625.0 | 225.2 | 13.9 | \[12.3, 15.4\] | 19 | 0.79 | \[0.49, 1.13\] | 19 | 5.2 | 17 |
| Brazil | 11,640.3 | 1,528.4 | 13.1 | \[11.7, 14.7\] | 20 | 0.87 | \[0.47, 1.27\] | 18 | 7.6 | 15 |
| Kazakhstan | 602.7 | 53.2 | 8.8 | \[6.7, 11.0\] | 21 | 0.60 | \[0.16, 1.20\] | 21 | 2.9 | 23 |
| Mexico | 6,316.3 | 549.7 | 8.7 | \[7.5, 9.9\] | 22 | 0.46 | \[0.21, 0.81\] | 22 | 4.5 | 20 |
| Indonesia | 13,989.7 | 986.4 | 7.1 | \[5.8, 8.6\] | 23 | 0.27 | \[0.01, 0.72\] | 24 | 3.8 | 21 |
| Colombia | 5,054.7 | 350.2 | 6.9 | \[5.8, 8.0\] | 24 | 0.15 | \[0.05, 0.28\] | 26 | 7.4 | 16 |
| Russia | 10,729.4 | 709.1 | 6.6 | \[5.6, 7.6\] | 25 | 0.36 | \[0.17, 0.60\] | 23 | 4.9 | 18 |
| Poland | 19,549.7 | 1,116.0 | 5.7 | \[4.9, 6.7\] | 26 | 0.24 | \[0.07, 0.47\] | 25 | 29.4 | 9 |
|  |  |  |  |  |  |  |  |  |  |  |
| South Africa, 1990–2000 | 727.0 | 70.5 | 9.7 |  | 23 | 0.41 |  | 19 | 1.6 | 10 |
| South Africa, 2001–2010 | 1,375.1 | 448.7 | 32.6 |  | 11 | 1.10 |  | 17 | 9.0 | 11 |
| South Africa, 2011–2020 | 4,262.9 | 1,197.9 | 28.1 | \[26.9, 29.3\] | 7 | 1.37 | \[1.10, 1.67\] | 14 | 21.1 | 12 |
| South Africa, 1990–2020 | 6,365.0 | 1,717.1 | 27.0 | \[26.0, 27.9\] | 10 | 1.20 | \[1.00, 1.45\] | 15 | 34.3 | 12 |

World citation percentiles of national economics output

*Notes:* Fractional national economics articles (OpenAlex field 20) at or above the world 90th citation percentile for their publication year, with 95% article-bootstrap intervals (499 draws) and ranks across 26 countries. Source: `output/r1/tables/citation_levels_by_country.csv`.

| Country | Cited frac. | All (%) | Rank | Top decile (%) | Rank TD | Non-core (%) | Rank NC |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Israel | 1283.8 | 9.8 | 1 | 19.3 | 1 | 7.0 | 2 |
| Finland | 1536.8 | 9.3 | 2 | 14.4 | 4 | 8.0 | 1 |
| Uruguay | 152.1 | 7.0 | 3 | 13.9 | 6 | 5.5 | 3 |
| Chile | 1388.4 | 6.8 | 4 | 16.2 | 3 | 4.6 | 5 |
| Portugal | 2330.8 | 6.1 | 5 | 13.0 | 7 | 5.3 | 4 |
| New Zealand | 1610.0 | 5.1 | 6 | 9.3 | 10 | 4.1 | 6 |
| South Korea | 4791.3 | 5.0 | 7 | 9.8 | 8 | 3.8 | 7 |
| Argentina | 1092.3 | 4.7 | 8 | 18.4 | 2 | 3.2 | 8 |
| Czechia | 2270.3 | 3.9 | 9 | 13.9 | 5 | 3.2 | 9 |
| Greece | 2688.1 | 3.2 | 10 | 6.3 | 16 | 3.0 | 10 |
| United Arab Emirates | 594.8 | 2.2 | 11 | 3.5 | 21 | 1.9 | 11 |
| Brazil | 7379.5 | 2.0 | 12 | 6.5 | 15 | 1.6 | 12 |
| South Africa | 3632.7 | 1.6 | 13 | 3.7 | 19 | 1.6 | 13 |
| Mexico | 3834.5 | 1.6 | 14 | 9.2 | 11 | 1.1 | 21 |
| Turkey | 6824.1 | 1.5 | 15 | 4.0 | 18 | 1.3 | 15 |
| Thailand | 897.9 | 1.4 | 16 | 4.0 | 17 | 1.3 | 16 |
| Kazakhstan | 366.0 | 1.4 | 17 | 7.4 | 13 | 1.4 | 14 |
| Colombia | 3091.3 | 1.3 | 18 | 9.6 | 9 | 1.2 | 17 |
| Bangladesh | 1021.9 | 1.2 | 19 | 3.6 | 20 | 1.0 | 22 |
| India | 10310.3 | 1.2 | 20 | 2.9 | 22 | 1.1 | 18 |
| Russia | 6752.1 | 1.1 | 21 | 7.5 | 12 | 0.5 | 25 |
| Vietnam | 1295.6 | 1.1 | 22 | 1.9 | 23 | 1.1 | 19 |
| Poland | 9993.4 | 1.1 | 23 | 7.2 | 14 | 1.1 | 20 |
| Egypt | 610.1 | 1.0 | 24 | 1.8 | 24 | 1.0 | 23 |
| Malaysia | 3115.9 | 0.6 | 25 | 0.9 | 25 | 0.5 | 24 |
| Indonesia | 10026.1 | 0.1 | 26 | 0.9 | 26 | 0.1 | 26 |

Core-citation incidence among cited national articles, 2011–20

*Notes:* Weighted share of cited national economics articles from 2011–20 receiving at least one citation from a headline top-30 journal across all cited articles (‘All (%)’), world top-decile cited articles (‘Top decile (%)’), and cited articles published outside the headline top 30 (‘Non-core (%)’), with ranks across the 26 countries. Source: `output/r2/z/A5_country_incidence.csv`.

# Affiliation coverage, ascertainment, and fixed-journal growth (Check A6)

Missing affiliations in 1990s print issues and South Africa-specific slot verification could in principle affect cross-country ranks or growth rates. Sensitivity checks in Table [\[tab:A6_coverage\]](#tab:A6_coverage) restrict the corpus to journal-decades with at least 90% resolved slots, restrict the window to 2010–25, and switch off South Africa-only slot verification (adding three headline top-30 articles, from 36 to 39), alongside unresolved-slot bounds on top-five counts (`output/r2/y/A6_top5_unresolved_bounds.csv`). South Africa’s headline top-30 article-count rank is 18th under the high-coverage and no-adjudication checks and 17th in 2010–25 (34 articles). Even so, unchanged cross-country ranks do not prove that historical article counts are complete. Within the fixed set of 18 headline top-30 journals clearing 90% affiliation coverage in both 2000–09 and 2015–24, South Africa’s fractional output grew 13.02-fold from 0.50 to 6.51 article-equivalents, ranking second among the 23 countries with positive base-period output (Tables [\[tab:A6_growth\]](#tab:A6_growth) and [21](#tab:growth)).

| Country              | 2000–09 | 2015–24 | Multiple | Rank |
|:---------------------|--------:|--------:|---------:|-----:|
| United Arab Emirates |    0.83 |   16.12 |    19.34 |    1 |
| South Africa         |    0.50 |    6.51 |    13.02 |    2 |
| Chile                |   14.67 |   75.28 |     5.13 |    3 |
| Poland               |    5.50 |   15.85 |     2.88 |    4 |
| Colombia             |   12.42 |   33.51 |     2.70 |    5 |
| Russia               |   13.75 |   36.35 |     2.64 |    6 |
| Brazil               |   32.32 |   83.50 |     2.58 |    7 |
| Czechia              |   12.08 |   26.52 |     2.19 |    8 |
| Turkey               |   16.83 |   32.07 |     1.90 |    9 |
| Uruguay              |    2.83 |    5.34 |     1.89 |   10 |
| South Korea          |   59.25 |   94.78 |     1.60 |   11 |
| Finland              |   32.79 |   52.00 |     1.59 |   12 |
| Bangladesh           |    2.75 |    4.04 |     1.47 |   13 |
| India                |   45.92 |   62.34 |     1.36 |   14 |
| Indonesia            |    1.25 |    1.55 |     1.24 |   15 |
| Malaysia             |    2.17 |    2.53 |     1.17 |   16 |
| Mexico               |   28.47 |   33.28 |     1.17 |   17 |
| Portugal             |   36.08 |   38.88 |     1.08 |   18 |
| Argentina            |   24.17 |   25.65 |     1.06 |   19 |
| Israel               |   94.27 |   83.88 |     0.89 |   20 |
| Greece               |   30.75 |   21.00 |     0.68 |   21 |
| Thailand             |    2.83 |    1.83 |     0.65 |   22 |
| New Zealand          |   30.50 |   16.75 |     0.55 |   23 |
| Egypt                |    0.00 |    4.00 |        – |    – |
| Kazakhstan           |    0.00 |    1.42 |        – |    – |
| Vietnam              |    0.00 |    3.58 |        – |    – |

Fixed-journal high-coverage growth in fractional top-30 output, 2000–09 to 2015–24

*Notes:* Fractional first-affiliation output in 2000–09 and 2015–24 across the fixed set of 18 headline top-30 journals with at least 90% resolved author-slot coverage in both ten-year windows, with growth multiples and descending ranks among the 23 countries with a positive 2000–09 base (Egypt, Kazakhstan, and Vietnam have zero base output). Source: `output/r2/y/A6_growth.csv` (`variant = fixed_high_coverage`).

# Repeat-author identity audit and cohort-matched peer draws (Check A7)

Split OpenAlex author profiles, moves abroad, or recent entry cohorts could understate repeat publication by South African entrants. All 47 identified researchers who entered the headline top 30 from a South African institution are audited in Table [\[tab:A7_repeat_authors\]](#tab:A7_repeat_authors). A check for split OpenAlex IDs adds zero domestic three-paper authors, and counting later headline top-30 papers written from foreign institutions raises two-paper authors from six to seven without creating any three-paper author. Among the 16 South African entrants who published by 2015, none reached three papers within a fixed ten-year post-entry window (one reached two papers). Across 999 cohort-matched distinct-person draws of 16 Chilean entrants followed for the same ten years (Table [\[tab:A7_matched_peers\]](#tab:A7_matched_peers)), the central 95% band of three-paper authors is two to seven and none of the 999 draws produces zero; Czechia and Colombia lack enough distinct entrants in the required cohort for without-replacement matching, whereas a separate with-replacement bootstrap sensitivity gives central 95% domestic bands of one to eight in Chile, three to ten in Czechia, and zero to six in Colombia (`output/r2/y/A7_cohort_bootstrap_summary.csv`).

# Full-history and corpus-bounded co-authorship ties (Check A8)

Corpus-bounded co-authorship histories miss earlier collaborations published outside the 55 retrieved journals. Complete OpenAlex publication histories were therefore retrieved for every domestic author on a 2015–24 headline top-30 paper across South Africa and the four Latin American peers (Argentina, Brazil, Chile, and Colombia) within the 12 common-support journal-by-period cells (Table [\[tab:A8_prior_ties\]](#tab:A8_prior_ties)). That common-support frame covers 32 South African slots across 30 authors and 277 peer slots across 217 authors. Full publication histories raise South Africa’s earlier top-five tie rate from 15.6% (corpus-bounded) to 34.4%, and the cell-reweighted four-peer rate rises from 39.8% to 72.8%. A 38.4 percentage-point descriptive gap remains.

# Own-country authorship benchmark and candidate rejections (Check A9)

Domestic and foreign fractional authorship on headline top-30 regular articles studying South Africa are compared with identically coded articles studying Chile, Brazil, Colombia, Czechia, and India over 1990–2025 in Table [\[tab:A9_own_country\]](#tab:A9_own_country). Across 2,588 country-article candidates in the five comparator queues, Fable 5.1, Gemini Argon 4, and Codex Astra reached unanimous agreement on 95.4% of candidates (92.3%–98.4% by country) and at least two-of-three agreement on every article. For South Africa, blind three-model coding rejected 33 of 429 regex candidates in the combined legacy and expanded-bank queues (29 of 272 inherited candidates and four of 157 expanded-bank candidates, including 16 explicit incidental-mention rejections) and four of 83 regular-article candidates in the headline top 30 (`output/r2/y/A9_SA_regex_rejections.csv`). Across the 80 retained headline top-30 articles on South Africa, domestic researchers hold 10.2% of fractional authorship, above India (7.7%) and below Czechia (13.0%), Colombia (19.5%), Brazil (21.5%), and Chile (25.8%).

# Development-panel variants and *World Bank Economic Review* bounds (Check A10)

Alternative journal definitions for the development comparison appear in Table [\[tab:A10_development\]](#tab:A10_development). Without the *Journal of African Economies*, South Africa remains second of 26 in development studies (158 articles across *World Development* and the *Journal of Development Studies*), with a development-studies-to-development-economics ratio of 3.43 (fractional ratio 3.48) against 1.21 to 1.40 in Chile, Colombia, India, and Brazil. An open-source audit of 569 unresolved slots on 345 works in *The World Bank Economic Review* recovered only 13 slots (2.3%), none South African (`output/r1/wber_recovery.md`). A substitution check placing *WBER* in place of the *Review of Development Economics* and assigning unresolved author slots across the replacement trio (*JDE*, *EDCC*, and *WBER*) either zero or all to one country at a time before deduplicating articles (Table [22](#tab:wber)) produces uninformative rank bounds from first to 26th, explaining why *WBER* is excluded from the main sets.

| Country | Studies | Articles | DE lower | DE upper | Ratio lower | Ratio upper | Best rank | Worst rank |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|
| Finland | With JAE | 76 | 17 | 822 | 0.09 | 4.47 | 1 | 26 |
| United Arab Emirates | With JAE | 23 | 16 | 821 | 0.03 | 1.44 | 1 | 26 |
| Uruguay | With JAE | 18 | 5 | 811 | 0.02 | 3.60 | 1 | 26 |
| Czechia | With JAE | 14 | 8 | 814 | 0.02 | 1.75 | 1 | 26 |
| Chile | With JAE | 97 | 80 | 885 | 0.11 | 1.21 | 1 | 26 |
| South Africa | With JAE | 215 | 34 | 837 | 0.26 | 6.32 | 1 | 26 |
| Israel | With JAE | 26 | 44 | 848 | 0.03 | 0.59 | 1 | 26 |
| New Zealand | With JAE | 78 | 35 | 841 | 0.09 | 2.23 | 1 | 26 |
| Brazil | With JAE | 144 | 73 | 875 | 0.16 | 1.97 | 1 | 26 |
| Colombia | With JAE | 96 | 65 | 869 | 0.11 | 1.48 | 1 | 26 |
| South Korea | With JAE | 67 | 49 | 854 | 0.08 | 1.37 | 1 | 26 |
| Poland | With JAE | 5 | 2 | 808 | 0.01 | 2.50 | 1 | 26 |
| Portugal | With JAE | 15 | 18 | 823 | 0.02 | 0.83 | 1 | 26 |
| Argentina | With JAE | 52 | 49 | 853 | 0.06 | 1.06 | 1 | 26 |
| Egypt | With JAE | 30 | 12 | 818 | 0.04 | 2.50 | 1 | 26 |
| Thailand | With JAE | 40 | 5 | 809 | 0.05 | 8.00 | 1 | 26 |
| Mexico | With JAE | 130 | 62 | 864 | 0.15 | 2.10 | 1 | 26 |
| India | With JAE | 358 | 188 | 992 | 0.36 | 1.90 | 1 | 26 |
| Vietnam | With JAE | 64 | 11 | 817 | 0.08 | 5.82 | 1 | 26 |
| Malaysia | With JAE | 22 | 5 | 810 | 0.03 | 4.40 | 1 | 26 |
| Russia | With JAE | 10 | 11 | 815 | 0.01 | 0.91 | 1 | 26 |
| Bangladesh | With JAE | 80 | 16 | 820 | 0.10 | 5.00 | 1 | 26 |
| Greece | With JAE | 8 | 15 | 821 | 0.01 | 0.53 | 1 | 26 |
| Turkey | With JAE | 38 | 31 | 837 | 0.05 | 1.23 | 1 | 26 |
| Kazakhstan | With JAE | 7 | 2 | 808 | 0.01 | 3.50 | 1 | 26 |
| Indonesia | With JAE | 92 | 22 | 828 | 0.11 | 4.18 | 1 | 26 |
| Finland | Without JAE | 63 | 17 | 822 | 0.08 | 3.71 | 1 | 26 |
| United Arab Emirates | Without JAE | 23 | 16 | 821 | 0.03 | 1.44 | 1 | 26 |
| Uruguay | Without JAE | 18 | 5 | 811 | 0.02 | 3.60 | 1 | 26 |
| Czechia | Without JAE | 12 | 8 | 814 | 0.01 | 1.50 | 1 | 26 |
| Chile | Without JAE | 91 | 80 | 885 | 0.10 | 1.14 | 1 | 26 |
| South Africa | Without JAE | 158 | 34 | 837 | 0.19 | 4.65 | 1 | 26 |
| Israel | Without JAE | 26 | 44 | 848 | 0.03 | 0.59 | 1 | 26 |
| New Zealand | Without JAE | 68 | 35 | 841 | 0.08 | 1.94 | 1 | 26 |
| Brazil | Without JAE | 143 | 73 | 875 | 0.16 | 1.96 | 1 | 26 |
| Colombia | Without JAE | 95 | 65 | 869 | 0.11 | 1.46 | 1 | 26 |
| South Korea | Without JAE | 64 | 49 | 854 | 0.07 | 1.31 | 1 | 26 |
| Poland | Without JAE | 4 | 2 | 808 | 0.00 | 2.00 | 1 | 26 |
| Portugal | Without JAE | 14 | 18 | 823 | 0.02 | 0.78 | 1 | 26 |
| Argentina | Without JAE | 50 | 49 | 853 | 0.06 | 1.02 | 1 | 26 |
| Egypt | Without JAE | 27 | 12 | 818 | 0.03 | 2.25 | 1 | 26 |
| Thailand | Without JAE | 40 | 5 | 809 | 0.05 | 8.00 | 1 | 26 |
| Mexico | Without JAE | 129 | 62 | 864 | 0.15 | 2.08 | 1 | 26 |
| India | Without JAE | 358 | 188 | 992 | 0.36 | 1.90 | 1 | 26 |
| Vietnam | Without JAE | 63 | 11 | 817 | 0.08 | 5.73 | 1 | 26 |
| Malaysia | Without JAE | 22 | 5 | 810 | 0.03 | 4.40 | 1 | 26 |
| Russia | Without JAE | 10 | 11 | 815 | 0.01 | 0.91 | 1 | 26 |
| Bangladesh | Without JAE | 79 | 16 | 820 | 0.10 | 4.94 | 1 | 26 |
| Greece | Without JAE | 6 | 15 | 821 | 0.01 | 0.40 | 1 | 26 |
| Turkey | Without JAE | 36 | 31 | 837 | 0.04 | 1.16 | 1 | 26 |
| Kazakhstan | Without JAE | 7 | 2 | 808 | 0.01 | 3.50 | 1 | 26 |
| Indonesia | Without JAE | 92 | 22 | 828 | 0.11 | 4.18 | 1 | 26 |

Development-economics bounds with *The World Bank Economic Review* replacing *Review of Development Economics*, with and without *Journal of African Economies* in studies

*Notes:* Substitution check replacing *RDE* with *WBER* in the three-journal development-economics set alongside the three-journal development-studies set (‘With JAE’) and the two-journal studies set excluding *JAE* (‘Without JAE’). ‘DE lower’ assigns zero unresolved author slots in the replacement trio (*JDE*, *EDCC*, and *WBER*) to the country; ‘DE upper’ assigns all unresolved slots in that trio to one country at a time before deduplicating distinct articles, with induced bounds on the studies-to-economics ratio (‘Ratio lower’ and ‘Ratio upper’) and best/worst ranks among the 26 countries. Source: `output/r2/y/A10_development_variants.csv` (*WBER* replacement variants).

# Development-studies authors and economics publishing (Check A11)

Scholars in sociology, geography, and public health also publish in interdisciplinary development studies. To measure how much of South Africa’s development-studies output comes from active economics researchers, all 229 OpenAlex-identified domestic authors on South Africa’s 215 development-studies articles (139.21 fractional article-equivalents, including 1.53 on three domestic slots without an author ID) are linked to the national core-labelled economics corpus and the existing economist classification in Table [\[tab:A11_author_overlap\]](#tab:A11_author_overlap). Overall, 126 of the 229 authors (55.0%) publish in the national core-labelled economics sample or carry an economist classification, accounting for 66.4% of South Africa’s fractional development-studies output (54.3% excluding *JAE*). That overlap measures active economics publishing rather than verified university-department payroll membership for every co-author.

# Census origin rules and doctoral-route bounds (Check A12)

Origin definitions and missing-origin rates in the 19-journal career-census discovery frame are audited in Table [\[tab:A12_doctoral_routes\]](#tab:A12_doctoral_routes). The Boolean rule requiring documented secondary schooling or undergraduate study in the home country (‘school OR ug’) yields 81 eligible South African-origin economists, adding four authors with documented South African schooling and unrecorded undergraduate study to the 77 undergraduate-origin authors. Of the 72 with a known doctoral country, 43 earned their PhD abroad (59.7%, missing-PhD bounds 53.1%–64.2%), compared with 172 of 178 in Chile (96.6%, bounds 92.5%–96.8%). Unresolved origin stages in the 19-journal discovery frame affect 305 of 1,729 South African-linked candidate profiles (17.6%) versus 359 of 1,682 in Chile (21.3%), so the observed unresolved-origin share is lower in the South African candidate frame, although this does not rule out differential discovery or selection bias.

# Missing-affiliation bounds on domestic authorship about South Africa (Check A13)

Lower and upper bounds on domestic fractional authorship of regular articles about South Africa assign unresolved author slots either all abroad or all to South Africa within five-year windows (Table [\[tab:A13_domestic_bounds\]](#tab:A13_domestic_bounds)). In the headline top 30, domestic authorship sits at 0.0%–0.0% in 1990–99 ($n=5$) and 2000–04 ($n=11$), 0.0%–3.3% in 2005–09 ($n=10$), and 22.9%–29.2% in 2010–14 ($n=16$). After 2010–14, the bounds drop to 4.4%–21.1% in 2015–19 ($n=12$, where unresolved slots reach 16.7%) and 15.7%–17.1% in 2020–24 ($n=24$). Those last two intervals overlap substantially, so the evidence signs a decline after 2010–14 and does not sign a subsequent rise between 2015–19 and 2020–24.

# Formal model of topic and journal-tier choice

Section 6 discusses training, networks, incentives, and outside options in prose. This appendix sets out the formal framework from the submitted version on which that discussion rests. The model describes choices by researchers; it does not assign a social value to each topic, so an observed-to-predicted ratio in Section 5 measures a difference in research composition, not a welfare loss.

Consider researcher $i$, with research ability $a_i$ and international network $n_i$, choosing a topic $k$ and a publication tier $q$. Expected payoff is
$$
\begin{equation}
\label{eq:payoff}
\pi_i(k,q) \;=\; p_k(q \mid a_i, n_i, D_k)\,\bigl(b + \rho_q\bigr)
\;+\; d_k \;+\; \varepsilon_{ik}
\;-\; c(q, a_i, n_i) \;-\; f_k(D_k).
\end{equation}
$$
The publication probability $p_k$ depends on ability, networks, and the data infrastructure $D_k$. The term $b$ is the return common to accredited articles; $\rho_q$ is the additional return to placement at tier $q$. Topic-specific demand, including grants and policy interest, is $d_k$; $\varepsilon_{ik}$ captures idiosyncratic preferences. The effort cost of a given tier is $c$, and $f_k(D_k)$ is the topic’s fixed data cost. Better data reduce $f_k$. Let $w_i^A$ denote baseline academic compensation, separate from the research-specific returns in $\pi_i$. The researcher remains in domestic academia when academic compensation and the best research payoff together exceed the outside wage:
$$
\begin{equation}
\label{eq:participation}
w_i^A + \max_{k,q}\; \pi_i(k,q) \;\geq\; w_0 + \beta a_i ,
\end{equation}
$$
where $w_0+\beta a_i$ represents finance, consulting, government employment, or emigration.

#### Data costs.

Lower data costs make a topic more attractive, holding demand, researcher characteristics, and other opportunities fixed. The growth of empirical household research after the 1993 living-standards survey (Section 6) is consistent with that mechanism. The firm-data comparison in Appendix [21](#app:firm) asks whether the domestic portfolio shifted as administrative tax records became available. Data availability lowers a researcher’s costs only if that researcher can obtain and use the records, which is why the shortfalls in administrative microdata and firm research in Section 5 point to training and access as well as to data supply.

#### Flat publication rewards.

A larger common reward $b$ favours the more readily attainable publication tier when its probability of acceptance is higher. South Africa’s subsidy pays the same unit amount for any accredited article (Department of Higher Education and Training 2015; Muller 2017), so $\rho_q$ is small inside the subsidy formula and any tier premium must come from hiring and promotion. Whether a large $b$ produces unusually rapid growth in publication counts depends on the wider research system. Appendix [2](#app:verification) therefore compares South Africa’s volume and placement growth with those of other countries. A growth comparison can distinguish an unusual trajectory; it cannot identify the effect of a subsidy that already existed in the base period.

#### Participation.

The participation condition describes who stays in research. If the outside wage net of baseline academic compensation rises with ability faster than the best research payoff, the most able may leave. Research productivity is also highly concentrated among economics PhD graduates, including those from leading departments; programme rank alone predicts individual output poorly (Conley and Önder 2014). The equal-pool comparison in Section 3 asks whether South Africa has fewer repeat authors than an equally sized group elsewhere. The talent-allocation and finance-wage literature (Murphy et al. 1991; Philippon and Reshef 2012; Célérier and Vallée 2019) suggests how pay could affect career choices, but publication counts alone cannot establish who left academia.

#### Networks and training.

Networks can raise publication probabilities and reduce research costs. A leading doctoral department supplies advanced training, repeated feedback, and contact with researchers who shape the international research agenda. Faculty quality affects doctoral outcomes (Waldinger 2010), and editor–author connections are associated with publication opportunities in economics (Colussi 2018). Training and networks are potentially complementary: better training makes demanding collaborations feasible, while those collaborations raise the return to training. The loss of productive collaborators lowers research output in the life sciences (Azoulay et al. 2010), providing evidence for a production mechanism beyond editorial access. When training, collaborators, and research time raise one another’s returns, funding them together can do more than expanding each separately. Figure 3 and Appendix [5](#app:census) report the corresponding doctoral-route and co-authorship evidence.

#### University and discipline.

A university supplies inputs used across departments: libraries, funding administration, computing, and time for research. Advanced training, specialist feedback, and collaborators are organised much more closely around disciplines. These specialised inputs help explain why a well-resourced university need not have a strong economics department, as the contrast between South Africa’s Times Higher Education standing (Section 3) and its QS economics ranks (Sections 3 and 4 and Appendix [3](#app:qs)) illustrates.

# Administrative firm-tax data and firm research

The submitted version tested whether the opening of administrative tax data shifted South Africa’s research portfolio toward firms. Section 5 now reports the cross-country shortfalls in firms and productivity and in administrative microdata directly; this appendix preserves the earlier comparison. It uses the twelve-topic classification of the submitted version (Appendix [4](#app:classification)), not the revised codebook.

Administrative data have expanded the questions South African economists can answer. From 2014, the National Treasury, the South African Revenue Service, and UNU-WIDER curated anonymised corporate income tax, value-added tax, customs, and matched employer-employee records inside a secure data facility (UNU-WIDER 2014; Pieterse et al. 2018). Linked company-tax, payroll, and customs records make it possible to study firm productivity, job creation, and exporting together. Published applications include manufacturing markups (Fedderke et al. 2018) and the employment and wage premiums of exporters (Bezuidenhout et al. 2019).

The domestic share of firm research changed little relative to peers after the mid-2010s. Across the full sample, South Africa’s firm-topic share was 0.60 of the comparator prediction in the submitted version’s twelve-topic benchmark. Comparing 2008–15 with 2016–24, its change relative to the equal-country comparator mean is $-0.09$ percentage points (Table [23](#tab:firmevent)). Figure [2](#fig:firmevent) shows the underlying shares and their relative movements. Access developed from the 2014 research call through later projects, and the comparator countries are not a verified untreated group, so 2016 is a comparison cutoff rather than an identified access shock.

The country-year panel covers 2008–2024. Within countries, firm-topic probabilities are weighted by fractional first affiliations and comparator sampling expansion factors; country-year cells enter with equal weight. Table [23](#tab:firmevent) reports the 2016-cutoff difference in differences, an event-study endpoint relative to 2015, a synthetic-control comparison, and a false 2012 cutoff within the earlier window. The synthetic fit uses pre-2016 firm shares and mean household and finance shares. Country-placebo tail fractions rank absolute estimates across 26 assignments; the reported rank counts assignments whose absolute estimate is at least as large as South Africa’s, and the tail fraction divides that rank by 26. They are descriptive because access did not occur through random assignment and the donor countries are not verified untreated units. A non-rejection is not used to infer a minimum detectable effect.

Topic shares are an imperfect measure of data use. A payroll-data study may be classified as labour or inequality research, while a firm study may use survey data. Checking published studies also identifies applications missed by a title-and-abstract search, which makes an annual uptake rate from that search inappropriate. The near-zero change in topic share therefore does not imply that the new records went unused. For universities and data providers, the practical question is how to combine access with the training, research time, and collaboration needed to use the records.

*[Figure not reproduced here — see JF_TheDismalState_sup_v4.pdf]*
*Notes:* Panel (a): South Africa’s domestic firm-topic share and the equal-country comparator mean, twelve-topic classification of the submitted version. Panel (b): South Africa’s annual share relative to the comparator mean (dark line) and the corresponding placebo-country series (grey), each centred on its own 2008–15 mean. The dotted line marks the 2016 comparison cutoff; the event-study estimates in Table [23](#tab:firmevent) use 2015 as the reference year. Reproduced from the submitted version (`fig7_firm_event.pdf`).

Firm-topic shares in South Africa and comparator countries, 2008–2024

|                                            |       |          |      |      |
|:-------------------------------------------|------:|---------:|-----:|-----:|
| Estimator                                  |       |          |      |      |
| (pp)                                       |       |          |      |      |
| rank                                       |       |          |      |      |
| fraction                                   |       |          |      |      |
| SD (pp)                                    |       |          |      |      |
| Two-way fixed effects, SA x post-2016      | -0.09 | 26 of 26 | 1.00 | 3.39 |
| Event study, mean 2020-24 vs 2015          |  1.72 | 21 of 26 | 0.81 | 4.00 |
| Synthetic control, mean post-2016 gap      | -0.02 | 26 of 26 | 1.00 | 3.34 |
| Placebo in time, SA x post-2012 on 2008-15 | -1.92 | 12 of 26 | 0.46 | 2.87 |

Descriptive comparisons of South Africa’s firm-topic share

*Notes:* Estimates in percentage points of the domestic firm-topic share relative to the equal-country comparator mean. ‘Placebo rank’: number of the 26 country assignments whose absolute estimate is at least as large as South Africa’s; ‘Tail fraction’: that rank divided by 26; ‘Placebo SD’: standard deviation of the placebo estimates. Reproduced unchanged from the submitted version (`tables_firm_event_study.tex`).

# Domestic research and policy speeches

The submitted version compared the topics of domestic research with those of South African Budget Speeches and State of the Nation Addresses (SONA). The revised main text replaces that comparison with the cross-country income-and-population benchmark of Section 5. This appendix preserves the speech comparison, which uses the twelve-topic instrument of the submitted version.

The corpus contains 65 State of the Nation and Budget addresses from 1994 to 2026 that meet a fixed inclusion rule and contain classifiable text: 33 State of the Nation addresses with 5,141 paragraphs and 32 Budget speeches with 2,355 paragraphs. From the government record, 67 genuine addresses survive an explicit title-and-URL inclusion rule; eleven derivative records are excluded and listed in the archived QA file. Two retained addresses (the 2007 and February 2009 States of the Nation) have no classified paragraphs, which leaves the 65 analytical addresses; the 1994 and 1995 Budget speeches are absent from the source, and no genuine 2015 State of the Nation address survives the rule. Paragraph probabilities are averaged within an address, and each address receives equal weight. Low-confidence paragraph classifications, 6.9% of the corpus, are retained. Because Budget speeches are about fiscal policy by construction, the two series are reported separately.

Table [24](#tab:speeches) reports topic shares for the speeches alongside domestic research, leading-journal research about South Africa in the nineteen journals of the submitted version, and the pooled comparators. The two speech series differ by construction: fiscal policy takes 42.7% of Budget speeches and 7.2% of State of the Nation addresses, while institutions take 28.6% of the latter. The research and speech portfolios also differ. Institutions are 28.6% of State of the Nation attention and about 11% of domestic research. Finance is 0.8% of State of the Nation attention and 20.5% of domestic output. Households take about 4% of policy attention in both series but 18.9% of leading-journal research about South Africa. These speech shares describe political attention rather than demand for commissioned research. The instrument was built for article abstracts, and its accuracy on political speech has not been assessed, so these cross-genre comparisons are exploratory. They identify differences in attention, not an optimal allocation of research.

|              |             |        |       |       |       |       |
|:-------------|------------:|-------:|------:|------:|------:|------:|
| Topic        |             |        |       |       |       |       |
| addresses    |        SONA | Budget |       |       |       |       |
| produced     |             |        |       |       |       |       |
| 19 journals  | Comparators |        |       |       |       |       |
| Fiscal       |       24.7% |   7.2% | 42.7% |  5.7% |  8.4% |  9.5% |
| Institutions |       20.7% |  28.6% | 12.6% | 10.8% | 13.4% | 12.0% |
| Macro        |       15.7% |  14.9% | 16.5% | 17.4% | 11.7% | 16.2% |
| Other        |       10.1% |  15.7% |  4.2% |  7.5% |  1.6% | 11.4% |
| Labour       |        5.2% |   6.0% |  4.3% |  4.6% | 13.4% |  4.6% |
| Education    |        4.5% |   5.3% |  3.7% |  1.9% |  5.7% |  2.6% |
| Firms        |        4.5% |   5.5% |  3.4% |  7.7% |  7.4% | 12.3% |
| Households   |        4.2% |   4.6% |  3.7% |  5.6% | 18.9% |  4.8% |
| Trade        |        3.0% |   4.1% |  1.9% |  6.5% |  6.2% |  6.7% |
| Health       |        2.7% |   2.8% |  2.7% | 11.1% |  4.4% |  5.3% |
| BEE          |        2.7% |   4.5% |  0.9% |  0.5% |  5.0% |  0.1% |
| Finance      |        2.1% |   0.8% |  3.3% | 20.5% |  3.8% | 14.5% |
| N            |             |        |       |       |       |       |
| (7,496       |             |        |       |       |       |       |
| paragraphs)  |             |        |       |       |       |       |
| (5,141       |             |        |       |       |       |       |
| paragraphs)  |             |        |       |       |       |       |
| (2,355       |             |        |       |       |       |       |
| paragraphs)  |             |        |       |       |       |       |
| articles     |             |        |       |       |       |       |
| articles     |             |        |       |       |       |       |
| articles     |             |        |       |       |       |       |

Topic shares in research and policy speeches

*Notes:* Mean topic probabilities (%) from the twelve-topic instrument of the submitted version. Speech columns weight each address equally; research columns weight articles by fractional first affiliation (‘SA-produced’), unit weight (‘About-SA’, research about South Africa in the submitted version’s nineteen journals), or sampling expansion and first-affiliation fractions (‘Comparators’). BEE: race, ownership and affirmative action. Reproduced from the submitted version (`tables_policy_attention_split.tex`), with the column label ‘frontier’ renamed ‘19 journals’.

# References

Alonso-Álvarez, Patricia, and Nees Jan van Eck. 2025. “Coverage and Metadata Completeness and Accuracy of African Research Publications in OpenAlex: A Comparative Analysis.” *Quantitative Science Studies* 6: 1336–57. <https://doi.org/10.1162/qss.a.396>.

Angelopoulos, Anastasios N., Stephen Bates, Clara Fannjiang, Michael I. Jordan, and Tijana Zrnic. 2023. “Prediction-Powered Inference.” *Science* 382 (6671): 669–74. <https://doi.org/10.1126/science.adi6000>.

Azoulay, Pierre, Joshua S. Graff Zivin, and Jialan Wang. 2010. “Superstar Extinction.” *Quarterly Journal of Economics* 125 (2): 549–89. <https://doi.org/10.1162/qjec.2010.125.2.549>.

Bezuidenhout, Carli, Marianne Matthee, and Neil Rankin. 2019. “Employment and Wage Premiums in South African Manufacturing Exporters: Firm-Level Evidence.” *Development Southern Africa* 36 (5): 632–50. <https://doi.org/10.1080/0376835X.2018.1544483>.

Célérier, Claire, and Boris Vallée. 2019. “Returns to Talent and the Finance Wage Premium.” *Review of Financial Studies* 32 (10): 4005–40. <https://doi.org/10.1093/rfs/hhz012>.

Colussi, Tommaso. 2018. “Social Ties in Academia: A Friend Is a Treasure.” *Review of Economics and Statistics* 100 (1): 45–50. <https://doi.org/10.1162/REST_a_00666>.

Conley, John P., and Ali Sina Önder. 2014. “The Research Productivity of New PhDs in Economics: The Surprisingly High Non-Success of the Successful.” *Journal of Economic Perspectives* 28 (3): 205–16. <https://doi.org/10.1257/jep.28.3.205>.

Department of Higher Education and Training. 2015. *Research Outputs Policy*. Government Notice 188, Government Gazette 38552. Government of South Africa.

Fedderke, Johannes, Nonso Obikili, and Nicola Viegi. 2018. “Markups and Concentration in South African Manufacturing Sectors: An Analysis with Administrative Data.” *South African Journal of Economics* 86 (S1): 120–40. <https://doi.org/10.1111/saje.12175>.

Ludwig, Jens, Sendhil Mullainathan, and Ashesh Rambachan. 2025. *Large Language Models: An Applied Econometric Framework*. Working Paper No. 33344. National Bureau of Economic Research.

Muller, Seán M. 2017. “Academics as Rent Seekers: Distorted Incentives in Higher Education, with Reference to the South African Case.” *International Journal of Educational Development* 52: 58–67. <https://doi.org/10.1016/j.ijedudev.2016.11.004>.

Murphy, Kevin M., Andrei Shleifer, and Robert W. Vishny. 1991. “The Allocation of Talent: Implications for Growth.” *Quarterly Journal of Economics* 106 (2): 503–30. <https://doi.org/10.2307/2937945>.

Philippon, Thomas, and Ariell Reshef. 2012. “Wages and Human Capital in the U.S. Finance Industry: 1909–2006.” *Quarterly Journal of Economics* 127 (4): 1551–609. <https://doi.org/10.1093/qje/qjs030>.

Pieterse, Duncan, Elizabeth Gavin, and C. Friedrich Kreuser. 2018. “Introduction to the South African Revenue Service and National Treasury Firm-Level Panel.” *South African Journal of Economics* 86 (S1): 6–39. <https://doi.org/10.1111/saje.12156>.

Quacquarelli Symonds. 2026. *QS World University Rankings by Subject 2026: Economics & Econometrics and Development Studies*. <https://www.topuniversities.com/subject-rankings>.

UNU-WIDER. 2014. *Firm Level Analysis: Call for Research Proposals*. <https://www.wider.unu.edu/opportunity/firm-level-analysis>.

Waldinger, Fabian. 2010. “Quality Matters: The Expulsion of Professors and the Consequences for PhD Student Outcomes in Nazi Germany.” *Journal of Political Economy* 118 (4): 787–831. <https://doi.org/10.1086/655976>.

Zimmermann, Christian. 2013. “Academic Rankings with RePEc.” *Econometrics* 1 (3): 249–80. <https://doi.org/10.3390/econometrics1030249>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This is the supplementary material for Fourie, Johan. 2026. “The Dismal State of the Dismal Science in South Africa.” Working Paper, Department of Economics, Stellenbosch University. This paper was prepared with the help of Google’s Gemini Antigravity, OpenAI’s Codex, and Anthropic’s Claude. Cite the paper, not this supplement.
