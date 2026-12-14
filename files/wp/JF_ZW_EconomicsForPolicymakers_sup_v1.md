---
author:
- Johan Fourie[^1]
- Zsuzsa Welker[^2]
bibliography: references.bib
reference-section-title: References
title: "*Economics for policymakers: How AI can strengthen policymaking in South Africa*: online supplement[^3]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_ZW_EconomicsForPolicymakers_sup_v1.pdf.


# Formal model of policy screening

This section states the formal screening relationships summarised in Section 3 of the main text and mapped in Figure [1](#fig:schema). The state produces draft policies $i=1,\ldots,N$. Policy $i$ may contain correctable design flaws indexed by $j$; flaw $ij$ is present with probability $\pi_{ij}$ and causes welfare loss $L_{ij}>0$ (defined for given policy objectives) if left in the final text. A review takes place at stage $t$, and a detected flaw is corrected with probability $\gamma_{ij}(t)$.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_sup_v1.pdf]*
Machine screening and human judgement in the policy process, mapping the formal model in Section [1](#app:model). The upper lane covers machine generation across reviewed policies ($R$), economic subfields ($S_i$) and policy stages ($t$) at model cost $C_A$; the lower lane covers human verification and official decision-making at cost $C_H$.

**Assumption 1** (Policy commitment). $\gamma_{ij}(t)$ is weakly decreasing in $t$: legal drafting, stakeholder commitments and political sunk costs make late corrections no easier than early ones.

Let $S_i$ be the set of economic subfields assigned to policy $i$, where field $d\in S_i$ detects flaw $ij$ with probability $\delta_{ijd}$. Under conditional independence across fields, at least one specialist detects flaw $ij$ with probability
$$
\begin{equation}
\label{eq:detection}
q_{ij}(S_i)=1-\prod_{d\in S_i}(1-\delta_{ijd}).
\end{equation}
$$
Full independence is unnecessary for scope to add value; an added field helps whenever it has a positive probability of catching a flaw the existing panel misses. For a reviewed policy set $R\subseteq\{1,\ldots,N\}$, expected gross benefit is
$$
\begin{equation}
\label{eq:benefit}
B(R,S,t)=\sum_{i\in R}\sum_j \pi_{ij}q_{ij}(S_i)\gamma_{ij}(t)L_{ij},
\end{equation}
$$
and net benefit equals $B(R,S,t)-C_A(R,S)-C_H(R,S)$ less any harm from acting on unverified false alarms, where $C_A$ and $C_H$ denote generation and verification costs. Three propositions summarise the comparative statics of scale, scope and speed.

**Proposition 1** (Scale). *Holding $S$ and $t$ fixed, expanding $R$ to $R'\supset R$ raises net welfare whenever the expected benefit on $R'\setminus R$ exceeds added generation, verification and error costs.*

**Proposition 2** (Scope). *Holding $R$ and $t$ fixed, adding field $d$ to $S_i$ weakly raises $q_{ij}(S_i)$, and raises it strictly when field $d$ has a positive probability of detecting a flaw missed by $S_i$.*

**Proposition 3** (Speed). *Holding $R$, $S$ and detection probabilities fixed, reviewing at an earlier stage $t'<t$ weakly raises $B(R,S,t)$ under Assumption [1](#ass:commitment).*

# Study design details

Fifteen of the 16 reviewed drafts came from the 246 drafts published for comment between July 2025 and June 2026, and the National Health Insurance Fund governance regulations entered as an earlier supplement.

This section documents the sampling frame, model execution settings, blind survey design and statistical procedures summarised in Sections 4 and 5 of the main text. Figure [2](#fig:flow) traces the full sequence from the annual Gazette listing to the blind expert ratings.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_sup_v1.pdf]*
From the annual policy flow to blind expert ratings. Blue boxes mark human steps, plum boxes model steps and grey boxes exclusions and checks.

From the 1,975 items posted on official government document listings between 1 July 2025 and 30 June 2026 (of which 660 invited public comment and 246 were identifiable draft bills, regulations, policies or white papers), we selected 15 core drafts and added the National Health Insurance Fund governance regulations, published four months earlier, as a labelled supplement (Table [1](#tab:policies)). We fixed the 16 policies beforehand across departments and three levels of economic visibility: eight directly economic, five sectoral and three that do not look economic from their titles.

In the panel runs, the scoping pass selected four to eight relevant subfields from a 33-field list based on the *Journal of Economic Literature* classification. Every panel in our run selected the ceiling of eight subfields, a practical budget cap we set to curb duplication rather than an estimated optimum. All primary reviews ran on 5 August 2026 using one frontier model snapshot with extended reasoning disabled and no search or retrieval tools. Across the 16 policies, 128 specialist runs produced 442 complete concerns, which consolidated into 180 retained clause-linked concerns with 308 evidence entries at a total model cost of R470.72 (US\$29.12), or R29.42 (US\$1.82) per policy. Eighty-four retained concerns (47%) were raised independently by more than one subfield, and 96 came from a single subfield. Output-length caps stopped 78 of the 128 specialist runs and all 16 aggregation runs early. We kept only complete concerns, and on two long drafts (the mobile spectrum roadmap and the Nationally Determined Contribution) too few complete merged concerns survived, so we retained the complete specialist concerns unmerged. Our validity estimates therefore apply to this retained pool rather than an uncapped run.

For the blind survey of South African economists, we sampled three retained machine concerns from each of the 15 core policies and one from the supplement, giving 46 machine concerns. Alongside them we placed three benchmark groups rewritten in the identical fixed-field format with all origin cues stripped: four concerns on the eviction bill written independently by four South African economists; three positive controls restating findings from published procurement research (Marion 2009; Bosio et al. 2022; Carril et al. 2026); and three negative controls consisting of plausible-sounding economic fallacies written by us (including the eviction housing-cost incidence fallacy and a sunk-cost fallacy on AI watermarking).

The resulting 56 items were distributed across five rating forms of 12 items each, with four control items repeated across forms to link raters (Figure [3](#fig:forms)). Each item offered four verdicts: valid, not supported by the reasoning, outside the scope of economic review or cannot judge from the information shown. Raters also recorded their confidence on each item and judged whether the economic mechanism held, whether officials should address the concern and whether spotting it needed economic training rather than general policy knowledge.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_sup_v1.pdf]*
Composition of the five blind rating forms. Tiles show item order across machine concerns, human concerns (H), published findings (CP) and planted mistakes (CN), with four repeated controls linking forms.

We invited 125 South African economists, drawn mainly from the IDEAS/RePEc registry, and 25 completed a form. This fell short of our planned minimum of 40 respondents, though all 25 passed a comprehension check. Invitation emails noted that the study examined structured economic review, including AI-assisted review, without identifying the source of any item. Each machine concern received four to eight ratings, with a mean of five, giving 300 ratings in total (229 on machine concerns). Our primary validity measure is the share of a concern’s raters calling it valid, averaged equally across concerns, so ‘cannot judge’ counts against validity. Confidence intervals resample raters within each form.

Within the same respondent, a machine concern was judged valid 6 percentage points less often than a published research finding (standard error of 6 percentage points) and 46 percentage points more often than a planted mistake (standard error of 12 percentage points). Excluding the two respondents who marked ‘cannot judge’ on at least 10 of their 12 items raises mean machine validity from 75% to 81%.

# Policy sample and supplementary results

| Policy | Department | Visibility | Words (000) | Flags | Multi-field | Citations |
|:---|:---|:---|---:|---:|---:|---:|
| Second Nationally Determined Contribution | Forestry, Fisheries and Environment | Direct | 11.2 | 26 | 0 | 34 |
| Business Licensing Bill | Small Business Development | Direct | 13.8 | 9 | 7 | 24 |
| Chrome-ore export control | Trade, Industry and Competition | Direct | 0.6 | 10 | 6 | 16 |
| Port tariff methodology review | Ports Regulator | Direct | 16.8 | 9 | 4 | 18 |
| Mobile spectrum (IMT) roadmap | ICASA | Direct | 30.9 | 25 | 0 | 25 |
| Labour Law Amendment Bill | Employment and Labour | Direct | 25.7 | 8 | 6 | 18 |
| Mandatory energy-data regulations | Electricity and Energy | Direct | 5.6 | 8 | 6 | 15 |
| Capital flow management regulations | Treasury and SARB | Direct | 16.3 | 8 | 5 | 22 |
| NHI Fund governance regulations$^{\dagger}$ | Health | Sectoral | 9.4 | 9 | 5 | 21 |
| Small-vessel safety regulations | Transport | Sectoral | 32.2 | 9 | 7 | 15 |
| Performers deemed employees notice | Employment and Labour | Sectoral | 0.5 | 11 | 8 | 16 |
| National AI policy (withdrawn) | Communications and Digital Tech. | Sectoral | 23.7 | 10 | 6 | 20 |
| Renal dialysis regulations | Health | Sectoral | 3.2 | 9 | 6 | 13 |
| School admissions regulations | Basic Education | Not obvious | 6.3 | 10 | 5 | 16 |
| Citizenship and immigration white paper | Home Affairs | Not obvious | 22.7 | 10 | 5 | 19 |
| Eviction (PIE) Amendment Bill | Human Settlements | Not obvious | 8.0 | 9 | 8 | 16 |

Policy sample and review outputs

*Notes.* Sixteen instruments reviewed on 5 August 2026. Visibility is the pre-assigned degree to which the instrument’s subject is labelled economic. Every panel selected eight fields under a four-to-eight rule; eight was a practical ceiling, not an estimated optimum. Flags are retained clause-linked concerns; Multi-field counts concerns raised independently by more than one field. $^{\dagger}$Pre-window supplement. Seventy-eight of 128 specialist responses and all combined reviews reached their output limits; only complete concerns were retained. For the spectrum roadmap and Nationally Determined Contribution, too few complete merged concerns survived, so specialist concerns are retained separately and Multi-field is zero by construction.

| Source | Flags | Ratings | Valid | 95% CI | Not supp. | Out of scope | Can’t judge | Engaged only |
|:---|---:|---:|---:|:--:|---:|---:|---:|---:|
| AI flags ($\delta_A$) | 46 | 229 | 0.75 | \[0.66, 0.84\] | 0.05 | 0.07 | 0.14 | 0.81 |
| Human flags ($\delta_H$) | 4 | 21 | 0.61 | \[0.42, 0.79\] | 0.05 | 0.10 | 0.24 | 0.69 |
| Positive controls | 3 | 25 | 0.79 | \[0.60, 0.94\] | 0.04 | 0.00 | 0.16 | 0.84 |
| Negative controls | 3 | 25 | 0.23 | \[0.11, 0.36\] | 0.48 | 0.12 | 0.12 | 0.21 |

Blind-panel validity by source of concern

*Notes.* Twenty-five raters and 300 ratings across five forms. Flag-level validity is the share of a concern’s raters judging it valid, averaged equally across concerns; confidence intervals resample raters within form. Positive controls are published procurement findings; negative controls are planted mistakes.

| Method | Flags | Valid | Can’t judge | Mechanism right | Should address$^{a}$ | Needs economics |
|:---|---:|---:|---:|---:|---:|---:|
| Fiscal cost and contingent liability | 4 | 0.94 | 0.00 | 0.50 | 0.87 | 0.88 |
| General equilibrium and second-order effects | 2 | 0.85 | 0.08 | 0.46 | 0.73 | 0.85 |
| Opportunity cost and allocative efficiency | 3 | 0.83 | 0.00 | 0.67 | 0.90 | 0.83 |
| Incentives and behavioural response | 16 | 0.73 | 0.18 | 0.48 | 0.81 | 0.71 |
| Mechanism, market design and implementation | 12 | 0.72 | 0.16 | 0.47 | 0.90 | 0.51 |
| Strategic and dynamic reasoning | 7 | 0.68 | 0.16 | 0.42 | 0.81 | 0.63 |
| Distributional incidence | 2 | 0.62 | 0.12 | 0.50 | 1.00 | 0.50 |

Machine concerns by analytical method

*Notes.* Forty-six machine concerns and 229 ratings. Shares are of ratings. $^{a}$Among ratings judging the concern valid. Cells contain between two and 16 concerns and are descriptive.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_sup_v1.pdf]*
Validity ratings across the 16 draft policies by pre-assigned economic visibility. Bars show rating shares, numerals rating counts and the vertical line overall validity.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_sup_v1.pdf]*
Specialist fields convened across the 16 draft policies. Shading gives retained concern counts; outlined white tiles indicate convened fields with no retained contribution. $^{\dagger}$Unmerged specialist outputs, with one field per concern by construction.

# Further checks

## Comparison with human-written eviction-bill concerns

A check against all 16 original entries written by our four economists on the eviction bill points in the same direction as the recall checks against prior expert critiques (Table [4](#tab:humaninventory)). One entry reflected a difference between the shorter brief given to the human writers and the full bill. Of the remaining 15, the panel matched three in full and three in part and missed nine, including an incentive to occupy land to obtain alternative housing and unequal mediation rules for public and private land. Partial recall of this kind echoes replication experiments in which AI-led teams reproduced 37% of published social-science findings against 94% for human teams, a rate that still helps where no human review would otherwise happen (Brodeur et al. 2026).

## Stability across models

To test stability across models, a second frontier model from another provider ran the same eight-subfield prompts on three policies (capital flows, eviction and dialysis). It produced 122 specialist concerns in about 15 minutes and matched 21 of the first model’s 26 merged concerns in full and three in part, missing two (81% full agreement, or 87% with half credit; bottom row of Figure 3 of the main text). Models trained on overlapping text can share omissions, so agreement between two models does not replace human checking (Gans 2026).

# Human concern comparison and source-support audit

Table [4](#tab:humaninventory) compares the panel’s output with all 16 original entries written by four South African economists on the Prevention of Illegal Eviction Amendment Bill. Both this comparison and the targeted citation-support check below are AI-assisted editorial audits preserved in full in the replication package rather than a second independent human coding round; no original concern or survey rating was altered.

| Entry | Concern | Specialist | Retained |
|:---|:---|:---|:---|
| 1.1 | Prosecution capacity | Full | Full |
| 1.2 | Accommodation period for private owners | Input difference | Input difference |
| 1.3 | Public accommodation costs | Full | Full |
| 1.4 | Occupation to obtain alternative accommodation | Absent | Absent |
| 2.1 | Tracing cash proceeds for forfeiture | Partial | Partial |
| 2.2 | Private owners’ accommodation costs | Absent | Absent |
| 2.3 | Litigation costs and property rights | Absent | Absent |
| 2.4 | Maximum fine relative to illegal gains | Absent | Absent |
| 4.1 | Preventive local administration | Absent | Absent |
| 4.2 | Penalty incidence by wealth | Absent | Absent |
| 4.3 | Private owners’ accommodation costs | Absent | Absent |
| 4.4 | Owners’ demolition costs | Absent | Absent |
| 5.1 | Prosecution capacity | Full | Full |
| 5.2 | Duration of public accommodation costs | Partial | Partial |
| 5.3 | Municipal legal capacity | Partial | Partial |
| 5.4 | Mediation on public and private land | Absent | Absent |

Overlap with all 16 economist entries on the eviction bill

*Notes.* Entry identifiers preserve writer and within-writer order. Full overlap requires the central mechanism; partial overlap records a related mechanism applied to a different clause. Entries overlap across writers and are not independent observations. For entry 1.2, the shorter brief given to human writers omitted private landowners in one paragraph, whereas proposed section 4(13)(b) of the full bill read by the model includes them.

The citation-support inventory covers all 85 citation attachments across the 46 rated machine concerns. Eight attachments across eight concerns were checked in detail against seven primary works, chosen purposefully during editorial review to inspect strong empirical attributions and cross-country transfers rather than drawn at random. The replication ledger records each claimed finding, the primary source passage (distinguishing full-text checks from abstract checks) and the required correction. The remaining 77 attachments were verified for bibliographic existence but not audited for substantive claim support.

# Background on economic expertise in South Africa

## Domestic academic economics capacity

Sixty years after Truu (1966) noted that heavy teaching loads stretched local economics departments thin, Fourie (2026) counts just 36 articles by South Africa-based researchers in the 30 highest-ranked economics journals over 1990–2025, against 297 from Chile and 339 from Brazil. Only 47 local authors entered that set, none published three or more articles, and domestic scholars hold about 10% of authorship even on top-30 studies about South Africa. Across all 7,264 domestic economics articles, 40% of output is in macroeconomics, finance and time-series econometrics, nearly double the peer benchmark, which leaves thinner coverage of the microeconomic fields that sectoral drafts demand: firms, labour, education, cities and the causal evaluation of programmes.

The weak publication record documented by Fourie (2026) may also signal weaker domestic capacity for rigorous economic analysis of policy. We raise this as a possibility, not a finding: Fourie (2026) does not test the causes of the publication gap and states that its ‘dismal’ label is not a judgement on local policy work. But if few domestic researchers produce frontier microeconomic research, fewer specialists are available to subject complex sectoral regulations to rigorous scrutiny.

## Economists’ standing in policymaking

Economists’ standing in policymaking differs across countries. In the United States, economics holds a dominant position among the social sciences, marked by insularity, hierarchy and confidence in the discipline’s ability to fix public problems, a position that has brought both influence and political critique (Fourcade et al. 2015). Hirschman and Berman (2014) argue that economists shape policy through their professional authority, their positions inside the state and the spread of economic tools and ways of thinking.

# References

Bosio, Erica, Simeon Djankov, Edward Glaeser, and Andrei Shleifer. 2022. “Public Procurement in Law and Practice.” *American Economic Review* 112 (4): 1091–117.

Brodeur, Abel, David Valenta, Alexandru Marcoci, et al. 2026. “AI-Assisted Teams Outperform AI-Led Teams but Not Human-Only Teams in Assessing Research Reproducibility in Quantitative Social Science.” *Proceedings of the National Academy of Sciences* 123 (22): e2524747123. <https://doi.org/10.1073/pnas.2524747123>.

Carril, Rodrigo, Andres Gonzalez-Lira, and Michael S. Walker. 2026. “Competition Under Incomplete Contracts and the Design of Procurement Policies.” *American Economic Review* 116 (2): 535–81. <https://doi.org/10.1257/aer.20221345>.

Fourcade, Marion, Etienne Ollion, and Yann Algan. 2015. “The Superiority of Economists.” *Journal of Economic Perspectives* 29 (1): 89–114. <https://doi.org/10.1257/jep.29.1.89>.

Fourie, Johan. 2026. “The Dismal State of the Dismal Science in South Africa.” Unpublished manuscript.

Gans, Joshua S. 2026. *Designing AI-Augmented Peer Review*. Working Paper No. 35688. National Bureau of Economic Research.

Hirschman, Daniel, and Elizabeth Popp Berman. 2014. “Do Economists Make Policies? On the Political Effects of Economics.” *Socio-Economic Review* 12 (4): 779–811. <https://doi.org/10.1093/ser/mwu017>.

Marion, Justin. 2009. “How Costly Is Affirmative Action? Government Contracting and California’s Proposition 209.” *Review of Economics and Statistics* 91 (3): 503–22.

Truu, M. L. 1966. “A Note on the Supply of Economists in South Africa.” *South African Journal of Economics* 34 (4): 322–27. <https://doi.org/10.1111/j.1813-6982.1966.tb03076.x>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Department of Economics, Stellenbosch University. Email: <zsuzsa.welker@gmail.com>.

[^3]: This is the supplementary material for Fourie, Johan, and Zsuzsa Welker. 2026. “Economics for policymakers: How AI can strengthen policymaking in South Africa.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of Anthropic’s Claude, Google’s Gemini and OpenAI’s Codex. Cite the paper, not this supplement.
