---
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: "*A disease never seen here: Smallpox and family reconstruction at the Cape, 1713–1714*: supplementary appendices[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_ADiseaseNever_sup_v2.pdf.


Sections, figures, tables, and equations numbered without a letter prefix are in the main paper.

# Census definitions and sensitivity

## Source version and analytical units

The analysis starts from the Cape household project’s July 2026 version 1 release, specifically its cleaned tax-unit file and sheet and schema registries. From the wider multi-century release, we select the early Cape District and Stellenbosch–Drakenstein sources, retain their source-row identifiers, and use observed annual sheets between 1708 and 1718 for the plotted comparisons (preserving all available observations from 1700 to 1720 in the replication extract). Each row represents an administrative tax unit rather than a linked longitudinal household.

The eight population columns map to settler men, women, sons, and daughters, and privately enslaved men, women, boys, and girls. Company employees, *knechts*, and the Company’s own enslaved population sit outside these eight private categories. The census indexes credit Hans Heese and give the Hague archival references; the broader transcription history is documented by Fourie et al. (2024).

In the shared v1 release, the historical heading *Meijsies* was left unmapped for enslaved girls in 11 district-years. We restore this column directly from the underlying local transcription workbook while preserving blank cells as missing. The row-level override ledger logs all 3,332 restored records. Reconciling numeric sums against the local workbooks identifies only one other difference across 1708–1718: the canonical 1708 Stellenbosch extraction includes a second male entry associated with the Du Plaisi row, which we retain for consistency with the v1 release.

Across the plotted district-years, the dataset comprises 6,029 tax-unit observations (Table A1 and Figure A1). Reported totals sum the entered numeric counts, leaving empty cells as missing rather than imputing zeros. Because the focal 1712 and 1714 sheets contain no explicit numeric zeros in the eight population columns, Table A2 reports the exact number of blank cells in each category, and two illegible entries in the 1714 Stellenbosch–Drakenstein sons column remain uncoded.

| District | Year | Units | Settler adults | Children | Enslaved adults | Children |
|:---------|:-----|------:|---------------:|---------:|----------------:|---------:|
| Cape     | 1708 |   312 |            475 |      393 |            1028 |      113 |
| Cape     | 1709 |   298 |            455 |      409 |            1053 |      136 |
| Cape     | 1711 |   289 |            438 |      445 |            1116 |      163 |
| Cape     | 1712 |   290 |            456 |      414 |            1098 |      143 |
| Cape     | 1713 |   189 |            277 |      213 |             565 |       58 |
| Cape     | 1714 |   271 |            404 |      274 |            1095 |      108 |
| Cape     | 1716 |   377 |            533 |      361 |            1365 |      145 |
| Cape     | 1717 |   319 |            437 |      327 |            1082 |       91 |
| Cape     | 1718 |   353 |            504 |      365 |            1329 |      135 |
| S–D      | 1708 |   317 |            459 |      490 |             432 |       58 |
| S–D      | 1709 |   382 |            538 |      530 |             526 |       81 |
| S–D      | 1710 |   291 |            441 |      612 |             522 |       88 |
| S–D      | 1711 |   291 |            444 |      619 |             509 |       88 |
| S–D      | 1712 |   366 |            539 |      558 |             628 |       89 |
| S–D      | 1713 |   307 |            429 |      494 |             722 |       54 |
| S–D      | 1714 |   271 |            398 |      412 |             631 |       68 |
| S–D      | 1716 |   349 |            474 |      485 |             849 |       75 |
| S–D      | 1717 |   371 |            518 |      567 |             900 |       92 |
| S–D      | 1718 |   386 |            534 |      609 |             919 |       98 |

Recorded population levels in the plotted district-years

*[Figure not reproduced here — see JF_ADiseaseNever_sup_v2.pdf]*
Recorded counts by sex and source category, 1708–1718. The lines join observed returns; they are visual guides across gaps. The shaded strip marks 1713.

| Category          | Cape 1712 | Cape 1714 | S–D 1712 | S–D 1714 |
|:------------------|----------:|----------:|---------:|---------:|
| Settler men       |    19/290 |    23/271 |   13/366 |   17/271 |
| Settler women     |   107/290 |   123/271 |  184/366 |  139/271 |
| Settler sons      |   187/290 |   199/271 |  243/366 |  174/271 |
| Settler daughters |   187/290 |   197/271 |  248/366 |  175/271 |
| Enslaved men      |   137/290 |   118/271 |  256/366 |  163/271 |
| Enslaved women    |   185/290 |   178/271 |  319/366 |  227/271 |
| Enslaved boys     |   251/290 |   246/271 |  337/366 |  249/271 |
| Enslaved girls    |   260/290 |   247/271 |  342/366 |  249/271 |

Missing population cells in the focal returns

## Competing mechanisms behind the recorded changes

Equation 1 shows how births, deaths, entries, exits, and reporting changes combine in census stock comparisons. Table A3 summarises how each mechanism operates across the 1712–1714 window.

| Mechanism | Observable implication and scope |
|:---|:---|
| Movement between the two districts | Pooling the two districts nets out internal relocation wherever both returns capture the moving household, leaving only movement beyond the two districts. |
| Loss of declarations | Tax-unit counts fall in both districts, especially in S–D ($-$26.0%). Examining children per tax unit separates unit disappearance from within-unit contraction. |
| Ageing and births | Adolescents crossing into adult columns reduce child counts and bolster adult counts, partially offsetting adult mortality while steepening child declines. |
| Age-specific omission | Changes in how consistently clerks recorded young children or blank cells could affect observed child ratios across years. |
| Purchases and transfers | Private slave acquisitions and sales could replenish adult slave holdings, much as Ceylon arrivals and births replenished the Company muster. |
| Epidemic mortality | Directly attested across the journal and Orphan Chamber inventories, and reflected in the sharp drop in Cape-born child categories. |

Competing explanations for the recorded changes

To benchmark the child contraction against adult trends, let $R_{c,t}$ and $R_{a,t}$ denote recorded children and adults in year $t$. The quantity

$$
Q=R_{c,1712}\frac{R_{a,1714}}{R_{a,1712}}-R_{c,1714}
$$

measures how many fewer children were recorded in 1714 than if child counts had changed in exact proportion to adult counts (Table A4). Across the pooled districts, 97.5 fewer settler children and 56.0 fewer enslaved children were recorded in 1714 than under an adult-proportional benchmark.

| District                 | Settler children | Enslaved children |
|:-------------------------|-----------------:|------------------:|
| Cape District            |             92.8 |              34.6 |
| Stellenbosch–Drakenstein |              0.0 |              21.4 |
| Pooled                   |             97.5 |              56.0 |

Child shortfall relative to proportional adult change

# Estate documents, dates, and family cases

The probate extraction parses every MOOC8 document division carrying a dated heading between 1695 and 1720, recording the XML file, archival identifier, heading date, named parties, opening and closing paragraphs, enslaved asset rows, and keyword indicators for minor children, widowhood, and guardianship. All 90 documents dated 1713 or 1714 enter the focal audit. Eleven additional documents in volumes MOOC8/2 and MOOC8/3 (spanning 1705–1720) lack a usable date in the heading and are omitted from the annual time series.

Table A5 compares the 1713 (54 documents) and 1714 (36 documents) counts against three pre-epidemic baseline windows. The fivefold increase in 1713 holds across both the five-year (1708–1712) and four-year (1709–1712) baselines, while the longer 1700–1712 baseline yields an even larger ratio of 6.88.

| Baseline  | Annual mean | 1713 / mean | 1713–1714 / expected |
|:----------|------------:|------------:|---------------------:|
| 1700–1712 |        7.85 |        6.88 |                 5.74 |
| 1708–1712 |       10.80 |        5.00 |                 4.17 |
| 1709–1712 |       10.75 |        5.02 |                 4.19 |

Sensitivity of the probate activity comparison

Our audit of the 90 documents identifies nine multi-document estate clusters that account for 14 repeat filings beyond the initial inventory for each estate: the Basson–Clement, Verweij–Visser, Versch(u)ijr, Diemer, Cruse–Corssenaer, Elbertsz, Besuijdenhout, Pretorius–Elberts, and Hijlon–Roomond papers. In addition, the audit tracks filing lags and life-cycle events across the 1713–1714 boundary: Pieter Christiaanse de Jager’s self-declaration of 8 December 1713 was registered on 10 March 1714; Jan Oberholster’s inventory of 15 January 1714 settled prior marital property ahead of remarriage; the Pretorius–Elberts estate progressed from 1713 inventories to a January 1714 division; and the Cruse–Corssenaer distribution ledger carried an April 1714 shipping note for ten-year-old Willem.

The machine-readable family-case register provides archival identifiers, relationships, property transactions, and links to the [GLOBALISE rendering of TEPC MOOC8 volumes 1–5](https://docs.globalise.huygens.knaw.nl/tanap/cape-transcriptions/Orphan-Chamber/MOOC8/MOOC8_1-5/) for the ten highlighted cases.

# Journal provenance and worked passages

## Source structure and retrieval

The Tracing History Trust workbook (`vc_datastel (v3).xlsx`), shared by Helena Liebenberg, contains one row per calendar date from 1 January 1700 to 31 December 1720, including leap days, with 7,670 distinct date identifiers in total. Four rows in 1702 contain no text (`Geen teks`), leaving 7,666 usable daily entries comprising 857,732 whitespace-delimited words after stripping markup.

Our retrieval script normalises whitespace and applies overlapping, case-insensitive regular expressions across all 7,666 texts. The broad smallpox expression matches any word containing *pok*, *pock*, *pocq*, or the stem *variol*. Parallel expressions capture historical Dutch spellings of general illness, death and burial (excluding weather phrases for a dead calm such as *dood stil* and *doodelijke stilte*), hospitals, medicines and remedies (including *genesinge* and *opperchirurgijn*, while excluding non-medical homographs like *geneegen* and *receptie*), recovery and care, and maritime terms. Table A6 reports the resulting annual entry counts across 1700–1720.

Every one of the 18 entries matched by the broad smallpox search was read in full context and verified by hand by the author. Seventeen entries refer to smallpox (16 in 1713 and one in February 1714), while one entry from 1713 (`vc-1713-63`) is a false positive referring to kapok fibre (*capok*) in a criminal case. Similarly, all 94 entries matched by the medical search were screened in context to build the care-context register used in Section 8.

| Year | Texts |  Words | Illness | Death | Hospital | Smallpox |
|-----:|------:|-------:|--------:|------:|---------:|---------:|
| 1700 |   365 | 42,366 |      22 |    23 |        8 |        0 |
| 1701 |   365 | 24,838 |       8 |    12 |        2 |        0 |
| 1702 |   361 | 29,860 |      16 |    19 |        5 |        0 |
| 1703 |   365 | 28,001 |      16 |    18 |        4 |        0 |
| 1704 |   366 | 49,727 |      29 |    41 |       13 |        0 |
| 1705 |   365 | 55,944 |      49 |    54 |       18 |        0 |
| 1706 |   365 | 61,752 |      34 |    55 |       16 |        0 |
| 1707 |   365 | 69,511 |      40 |    72 |       19 |        0 |
| 1708 |   366 | 60,160 |      34 |    52 |       15 |        0 |
| 1709 |   365 | 65,502 |      45 |    59 |       19 |        0 |
| 1710 |   365 | 58,493 |      45 |    52 |       12 |        0 |
| 1711 |   365 | 56,964 |      44 |    45 |       16 |        0 |
| 1712 |   366 | 23,872 |      25 |    31 |        8 |        0 |
| 1713 |   365 | 41,650 |      39 |    48 |        9 |       16 |
| 1714 |   365 | 37,713 |      33 |    47 |       14 |        1 |
| 1715 |   365 | 27,036 |      28 |    37 |       15 |        0 |
| 1716 |   366 | 35,941 |      22 |    28 |       22 |        0 |
| 1717 |   365 | 25,332 |      29 |    36 |       11 |        0 |
| 1718 |   365 | 20,565 |      27 |    30 |       10 |        0 |
| 1719 |   365 | 18,747 |      21 |    36 |        6 |        0 |
| 1720 |   366 | 23,758 |      38 |    43 |        8 |        0 |

Full-corpus coverage and annual entry counts

For 11 key entries – 17 February 1710, 13 April 1711, 6, 7, and 19 May, 13 June, 26 August, 28 November, and 17 December 1713, and 13 and 15 February 1714 – we also checked the transcription against digital scans of the original manuscripts in the Nationaal Archief, VOC archive 1.04.02, inventories 10730 (1710), 10731 (1711), [10732](https://www.nationaalarchief.nl/onderzoeken/archief/1.04.02/invnr/10732) (1713), and [10733](https://www.nationaalarchief.nl/onderzoeken/archief/1.04.02/invnr/10733) (1714). Every image-to-text comparison was checked by hand by the author against the archival scans.

## Deaths counted “at this place”

The entry for 13 June 1713 (inv. 10732, scans 135–136) reads:

> Heden kon men berekenen datter seder primo April 160 zoo mannen, vrouwen als kinderen door de kinderpokjes waren wegh gerukt allen op deese plaats.

(“Today it could be calculated that since the first of April 160 men, women, and children had been carried off by smallpox, all at this place.”) In the manuscript journal this passage sits under 13 June, whereas the published précis by Leibbrandt (1896, 256) groups it under 11 June; our chronology follows the manuscript date.

## Susceptibility of the Cape-born and the clerk’s remark on healing

The entry of 6 May 1713 (inv. 10732, scans 114–115) first notes 13 white bodies awaiting burial, “alle hier geboorne of die de pokjes noit te vooren gehad hebben” (“all born here or never previously having had smallpox”). The same epidemiological observation appears on 3 May, when the disease increased sharply among “de noijt gepokt hebbende Affricanen” (“the Cape-born who had never had smallpox”), and on 24 June, when fewer than 20 *Affricanen* in Drakenstein remained healthy. In early eighteenth-century Cape usage, *Affricanen* and *inboorlingen* designated locally born colonists and inhabitants rather than Africans or Khoesan generally.

In the next sentence of the 6 May entry, the clerk describes Khoesan victims as “dese ziekte niet kennende als noijt meer gesien en bij gevolge derselver geneesingh onkundigh” (“not knowing this disease, having never seen it before, and consequently being unfamiliar with its healing”). As discussed in Section 8, this passage records the clerk’s attribution regarding Khoesan unfamiliarity with the novel disease and its remedies.

## Four communities and the renewal of leadership

On 13 February 1714 (inv. 10733, scans 51–52), the journal records the arrival of “het overschot van vier craalen (versamelingen)” (“the survivors/remnant of four kraals or communities”), who stated that “van de 10 persoonen hunner geselschap een over gebleeven was” (“of ten persons in their company, one had remained alive”) and asked for new captains to replace their dead leaders.

On 15 February (`vc-1714-46`), referring back to the delegation of 13 February, the journal lists the four men appointed with staffs of office, each explicitly identified as kin and heir (*erfgenaam*) of a deceased captain: “Scipio Africanus, broeder en erfgenaam van den overledene capitein Asdrubal; Hanibal, broeder en erfgenaam van Jazon; Hercules, broeders zoon en erfgenaam van den gewesen capt: Hartloop; Kolinga, zoon en erfgenaam van Koeinga den Oude.” Scan 56 of inventory 10733 shows the appointments of Hercules (brother’s son) and Kolinga (son), while the full list of four kin successors appears in both the Tracing History Trust transcription and Leibbrandt (1896, 258). Whereas Leibbrandt compresses the delegation and the appointments under 15 February, the manuscript separates the two dates.

## Company stock and flows

On 14 May 1713 (`vc-1713-134`), the journal noted that the Company had lost about 95 enslaved people in two months. On 26 August 1713 (inv. 10732, scans 176–177), the annual muster recorded 441 Company-owned enslaved people, 127 fewer than the prior year’s stock of 568 ($441 + 127$). Allowing for enslaved people newly recruited from Ceylon and local births during the year, the clerk placed the Company’s total loss at nearly 200, implying roughly 73 additions ($200 - 127$) that partially offset epidemic mortality in the net headcount.

## Flight, harvesting, and marriage

Three further manuscript checks anchor Section 4. The 19 May 1713 entry (inv. 10732, scan 121) reports the flight of surviving Cape Khoesan across the mountains and the killing of all but one of them (*ten merendeele, behalven een die echappeerde*) by another group fearing contagion. The 28 November entry (scan 260) notes continuing illness in Drakenstein and links farmers’ experiments with scythes directly to the loss of “het meerendeel der Hottentots” (“the majority of the Khoesan”) whom grain farmers customarily employed at harvest. Finally, the 17 December entry (scan 275) records the 32nd marriage since 21 July and explicitly connects the wave of weddings to marriages dissolved by smallpox.

# Computational protocol

## Tasks and human validation checks

Reproducing the lexical counts in Figure 1 and Table A6 requires only the deterministic Python scripts in the replication package; all 18 smallpox candidates and key medical passages were read in context and verified by the author.

To evaluate how human coders and automated screening classify general health entries, two research assistants independently coded a random sample of 79 journal entries for references to human illness or death, smallpox, and epidemic treatment (one assistant completed all 79 entries and the other completed 77). On the general illness-or-death indicator, the two human readers agreed with an AI-assisted reference coding on 74 of 79 entries (94 per cent) and 76 of 77 entries (99 per cent), respectively, with disagreements centring on a homicide, an individual illness, and routine hospital admissions. Because smallpox references occur in only 17 of the 7,666 entries (0.22 per cent), none fell into the 79-entry random draw, demonstrating why rare historical events require full-corpus candidate retrieval followed by exhaustive contextual inspection of every match.

## Model choice, historical expertise, and scholarly responsibility

Recent digital humanities and machine-learning scholarship highlights the importance of matching computational tools to specific documentary tasks. Assisting with text search and translation over an existing transcription (Gonzalez Garcia and Weilbach 2023), training compact classifiers for high-volume industrial labelling (Li et al. 2025), and training vision-language models for historical handwriting recognition (Semnani et al. 2025) solve fundamentally different problems. Because our quantitative series rest on exact lexical matching over the Tracing History Trust transcription and manual verification of all 18 smallpox candidates against archival scans, our findings do not depend on black-box semantic classification or automated palaeography.

Using large language models in historical research also raises broader questions of reproducibility, commercial infrastructure, energy consumption (Luccioni et al. 2024), and the visibility of archival labour. Computational tools cannot substitute for the decades of skilled palaeographical work by the archivists and transcribers who created the Cape of Good Hope Panel, the TEPC probate files, and the Tracing History Trust journal corpus. The role of computational assistance here is bounded and auditable: every search term, candidate passage, archival locator, and interpretive decision is published for inspection, and full responsibility for the historical analysis rests with the author.

# Comparative context

Rather than ranking epidemic death rates across disparate historical populations with incommensurable denominators, Section 8 draws on comparative smallpox scholarship to illuminate specific mechanisms of care and colonial disruption.

In European historical demography, parish and medical registers sometimes capture both case counts and deaths. Schneider and Davenport (2026) use such records from eighteenth-century Sweden and the 1707–1709 Icelandic epidemic to distinguish population mortality from the case-fatality rate among the infected, demonstrating how simultaneous illness across all age groups in an unexposed household can collapse basic nursing care. By contrast, studies of nineteenth-century urban smallpox such as Muurling et al. (2023)’s (2023) analysis of Amsterdam in 1870–1872 examine a world already shaped by vaccination, municipal public health, and hospital isolation, while Besouw et al. (2026)’s (2026) study of housing wealth redistribution in 1635 Leiden addresses a plague crisis rather than smallpox.

For colonial and Indigenous history, Kelton’s (2015) study of Cherokee responses to smallpox between 1518 and 1824 provides a direct thematic parallel. Kelton shows that Indigenous mortality and recovery were shaped not simply by virgin-soil biology, but by colonial land pressure, coerced labour, quarantine violence, flight, and the resilience of Indigenous kinship and leadership structures, the very processes visible in the Cape journal and Orphan Chamber records of 1713–1714.

# References

Besouw, Bram van, Daniel R. Curtis, and Roos van Oosten. 2026. “Epidemic Mortality and Redistribution of Housing Wealth in Leiden, 1632–1668.” *Explorations in Economic History* 101: 101768. <https://doi.org/10.1016/j.eeh.2026.101768>.

Fourie, Johan, Erik Green, Christiaan Burger, et al. 2024. “‘Waar Is Beter Dorp in Zuid Africa Dan Stellenbos?’: What the Stellenbosch–Drakenstein Tax Censuses Reveal.” *South African Historical Journal* 76 (4): 420–46. <https://doi.org/10.1080/02582473.2025.2500410>.

Gonzalez Garcia, Giselle, and Christian Weilbach. 2023. *If the Sources Could Talk: Evaluating Large Language Models for Research Assistance in History*. arXiv preprint 2310.10808. <https://doi.org/10.48550/arXiv.2310.10808>.

Kelton, Paul. 2015. *Cherokee Medicine, Colonial Germs: An Indigenous Nation’s Fight Against Smallpox, 1518–1824*. University of Oklahoma Press.

Leibbrandt, H. C. V. 1896. *Précis of the Archives of the Cape of Good Hope: Journal, 1699–1732*. W. A. Richards & Sons, Government Printers. <https://archive.org/details/precisofarchives00cape_7>.

Li, Lujun, Lama Sleem, Niccolò Gentile, Geoffrey Nichil, and Radu State. 2025. “Small Language Models in the Real World: Insights from Industrial Text Classification.” *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 6: Industry Track)*, 971–82. <https://doi.org/10.18653/v1/2025.acl-industry.68>.

Luccioni, Sasha, Yacine Jernite, and Emma Strubell. 2024. “Power Hungry Processing: Watts Driving the Cost of AI Deployment?” *Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency*, 85–99. <https://doi.org/10.1145/3630106.3658542>.

Muurling, Sanne, Tim Riswick, and Katalin Buzasi. 2023. “The Last Nationwide Smallpox Epidemic in the Netherlands: Infectious Disease and Social Inequalities in Amsterdam, 1870–1872.” *Social Science History* 47 (2): 189–216. <https://doi.org/10.1017/ssh.2022.31>.

Schneider, Eric B., and Romola Jane Davenport. 2026. “What Is the Case Fatality Rate of Smallpox?” *Population Studies*, ahead of print. <https://doi.org/10.1080/00324728.2026.2620692>.

Semnani, Sina J., Han Zhang, Xinyan He, Merve Tekgürler, and Monica S. Lam. 2025. “CHURRO: Making History Readable with an Open-Weight Large Vision-Language Model for High-Accuracy, Low-Cost Historical Text Recognition.” *Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing*, 34765–812. <https://doi.org/10.18653/v1/2025.emnlp-main.1763>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This is the supplementary material for Fourie, Johan. 2026. “A disease never seen here: Smallpox and family reconstruction at the Cape, 1713–1714.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of several models of Anthropic’s Claude and OpenAI’s Codex. Cite the paper, not this supplement.
