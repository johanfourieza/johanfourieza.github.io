---
abstract: |
  South Africa publishes hundreds of draft laws, regulations and policy papers every year, yet a shortage of economists in government leaves most drafts without documented economic review. We test whether large language models can bring economic scrutiny to more drafts, from more subfields of economics and earlier in the drafting process. Panels of eight AI specialists independently read 16 gazetted South African draft policies and produced 180 clause-linked concerns at a model cost of R471 (US\$29.12). In a blind survey, 25 South African economists judged 75% of a sample of these concerns economically valid, compared with 79% of findings from published research and 23% of planted mistakes. Against two itemised expert critiques, the panels caught roughly half of the listed problems and raised additional ones, but checks of cited papers uncovered misattributed claims. We show where verified review fits inside South Africa’s policy process.
author:
- Johan Fourie[^1]
- Zsuzsa Welker[^2]
bibliography: references.bib
reference-section-title: References
title: "Economics for policymakers: How AI can strengthen policymaking in South Africa[^3]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_ZW_EconomicsForPolicymakers_v1.pdf.


**Keywords:** state capacity; economic policy; artificial intelligence; large language models; South Africa; policy evaluation

**JEL codes:** O38; H11; D73; O55

# Introduction

On 10 April 2026 the South African government published a draft National Artificial Intelligence Policy for public comment. Sixteen days later, the minister withdrew the document after readers discovered fictitious references in its bibliography (South African Government News Agency 2026). South Africa is not unusual. Lundy et al. (2026) surveyed public administrations across 60 economies and found that civil servants already use generative AI informally, mainly to draft and summarise documents, before their departments have put verification rules in place. Governments therefore face a choice: let officials use AI informally behind closed doors, or channel it into a structured review tying every claim to a specific clause checked by a responsible person.

This paper asks whether a structured panel of AI reviewers can give draft legislation and regulations an early economic check. Economists contribute to policy design less through sector facts than through a distinct analytical method. When a department proposes a rule, an economist asks how it changes incentives, what other priorities must give up to fund it (opportunity cost), who bears the burden once prices, rents and wages adjust, and what knock-on effects appear in related markets – what Duflo (2017) calls economic plumbing. We built a review tool that convenes up to eight AI specialists from different subfields of economics. Each reads the entire draft alone, ties every concern to an exact clause, explains the behavioural or market mechanism and records both shared warnings and disagreements. The tool never rewrites the policy or chooses its social goals. That decision stays with the accountable official.

We tested this tool on 16 South African draft policies published for comment, ranging from capital-flow rules and port tariffs to school admissions, immigration and eviction law.[^4] Across the 16 drafts, the specialist panels produced 180 retained clause-linked concerns at a total model fee of R471 (US\$29.12), or R29.42 per draft. Because a draft law has no mechanical answer key, we asked 25 South African economists to rate a blind sample of these AI concerns alongside human-written concerns, published procurement findings and deliberately planted mistakes. With all origin clues removed, raters judged 75% of sampled AI concerns economically valid, against 79% of published findings and 23% of planted mistakes. The sample is too small to establish equivalence with published findings, but it shows domestic economists judge three in four machine concerns sound, including on social and legal policies whose titles never mention the economy.

Two further checks show the limits of machine review. Compared with two itemised critiques written by one of us before the study, the panels caught roughly half of the listed problems and raised additional ones. And when we checked a sample of the academic papers cited inside the AI concerns, we found serious misattributions, including one that reversed the direction of an Indian legal reform. Raters judged each summary’s economic logic without checking its sources, so a plausible argument is not verified advice. Human specialists must verify every cited source, and elected officials must still weigh competing public goals.

Our study contributes to two strands of research. First, experimental studies show that empirical evidence can shift policy choices (Hjort et al. 2021), depending on whether advice travels through existing administrative channels (DellaVigna et al. 2024). That work takes an economic analysis as given; we study the earlier constraint in states where most draft regulations receive no documented economic scrutiny at all. Second, work on artificial intelligence argues that cheaper text generation makes human verification the scarce complement (Korinek 2023; Dell’Acqua et al. 2026), while a public-sector experiment found gains on document review but lower accuracy on quantitative analysis (Fitzpatrick et al. 2025). We test structured review on live developing-country legislation using blind ratings and source audits.

Section [2](#sec:constraint) compares South Africa’s policy flow with its supply of economists, and Section [3](#sec:model) explains why cheap review helps. Sections [4](#sec:designstudy) and [5](#sec:results) present the test and results; Section [6](#sec:institutions) places the review in South Africa’s policy process, and Section [7](#sec:conclusion) concludes.

# Much policy, few economists

## The flow of draft policy

South Africa’s national government produces a large and steady stream of draft policy. Between 1 July 2025 and 30 June 2026, official government listings carried 1,975 notices, bills and policy papers. Of these, 660 invited public comment and 246 were identifiable draft bills, regulations, policies or white papers: about 20 new drafts a month, with a median length of 12,467 words in our study sample.

Many are sectoral regulations or administrative rules whose titles never mention the economy, yet their clauses change household behaviour, prices and public budgets. School-admissions rules affect where families rent housing and how crowded classrooms become; immigration permit rules affect skilled labour supply and firm investment; eviction law alters municipal housing liabilities and residential collateral values. Even when a policy’s primary objective is constitutional, legal or social, its consequences work partly through prices, budgets and incentives.

## Few economists inside government

The government units that review draft policy are small beside this flow. Since 2015 the Socio-Economic Impact Assessment System (SEIAS) has asked departments to assess the costs, benefits and implementation risks of proposed policies, bills and regulations before sign-off in the Presidency (Department of Planning, Monitoring and Evaluation 2015). Yet Policy and Research Services (PRS) in the Presidency, the branch responsible for policy coordination and SEIAS oversight, had 20 funded posts across all salary grades, with 16 filled or planned for 2025/26 (National Treasury 2025a). Even National Treasury’s Economic Policy, Tax, Financial Regulation and Research programme had 86 funded posts across all grades, rising to 92 in 2025/26 (National Treasury 2025b). Outside Treasury, the Reserve Bank and the Competition Commission, line departments employ few economists and still fewer with a doctorate, and output also depends on how agencies recruit and deploy staff (Finan et al. 2017).

Scarce government economists naturally focus on prominent economic proposals: Treasury and Reserve Bank teams analyse budgets, tax bills and financial rules, labour bills pass through the National Economic Development and Labour Council (NEDLAC), and parliamentary committees scrutinise major legislation. Dozens of sectoral regulations pass with no visible economic review. Departments seldom publish SEIAS reports alongside gazetted drafts, and a general administrative template rarely supplies an analysis of incentives, prices or knock-on effects. We have not evaluated internal SEIAS reports; our proposed review sits inside SEIAS rather than replacing it.

Specialisation tightens the constraint. Economists train in narrow subfields, whereas government policy spans dozens: our 16 study drafts alone drew on 30. A lone macroeconomist or public-finance adviser in a ministry cannot spot every health, housing, education, procurement or competition mechanism in a 12,000-word draft. Across 21 OECD countries, Fernández-i-Marín et al. (2024) find that growing stocks of policy outstrip administrative capacity unless evaluation feeds back into design.

Universities only partly fill these gaps. Good policy advice does not require a top-journal article, yet publication records show a small and uneven domestic bench. Over 1990–2025, South Africa-based researchers published 36 articles in the 30 highest-ranked economics journals, against 297 from Chile and 339 from Brazil (Fourie 2026). Output is also skewed: 40% of domestic articles are in macroeconomics, finance and time-series econometrics, nearly double the peer benchmark, leaving thinner coverage of microeconomic fields that sectoral drafts demand: firms, labour, education, cities and causal programme evaluation.

## Economists have their own blind spots

Human economists also bring ideological and disciplinary priors to policy. In an experiment with 2,425 economists across 19 countries, Javdani and Chang (2023) showed that replacing a mainstream source attribution with a less- or non-mainstream one, or removing it, significantly reduced agreement with the same statement, although 82% said statements should be judged on content alone.

In South Africa, economists’ authority in policymaking is also contested. After 1994, the governing party came out of a liberation movement whose economic policy grew out of contestation and compromise between competing visions (Padayachee and Niekerk 2019). In our experience, policy posts are often filled by officials trained in law, sociology, development studies, public administration or heterodox economics. An economic review therefore cannot rest on professional authority; it must set out its reasoning clause by clause so any reader can check it.

This shaped our design in three ways. First, the panel convenes several subfields and keeps disagreements visible instead of issuing one verdict. Second, the survey stripped every origin clue so raters could neither defer to nor discount a source. Third, it tested human concerns on the same terms: the four eviction-bill concerns written by South African economists scored 61%.

# Why cheap review helps

Early economic review is a search for correctable design flaws: clauses that work against a policy’s own aim through a foreseeable behavioural or market response, creating an unbudgeted municipal liability, shutting out small competitors, rewarding strategic gaming or shifting costs onto protected households. When specialist time is scarce, cheaper first review changes scrutiny on three margins: scale, scope and speed. The online supplement sets out a formal model.

The first margin is *scale*: how many drafts receive economic review. Because senior analytical time is scarce, governments ration expert review to major bills. When a first machine screen costs under R30 per draft, the benchmark shifts: for most sectoral regulations, the realistic alternative is no economic review at all. Wider coverage alone does not guarantee better policy. Generative AI helped less experienced customer-support agents most in Brynjolfsson et al. (2025), whereas a Kenyan experiment found no average gain from AI business advice and worse results among weaker entrepreneurs who struggled to filter bad suggestions (Otis et al. 2026). Cheap screening helps only when an organisation can check flagged concerns and act on sound ones.

The second margin is *scope*: how many subfields examine the same text. A lone generalist spots familiar mechanisms and misses others. Convening specialists from several subfields – health economics, industrial organisation, public finance and inequality on a dialysis rule – widens detection, much as Lindblom (1959) observed that distinct watchdogs catch what no single analyst sees. Each specialist reads the draft alone, so one voice cannot herd the rest (Gans 2026). Separate prompts to one model can still share blind spots, so overlap marks a concern for checking rather than proving it right. Disagreements are equally useful: when a competition specialist favours open entry and a health economist worries about clinical quality, keeping both views on the page clarifies the trade-off for the minister.

The third margin is *speed*: how early and how often review happens. An early edit in a departmental draft can fix a perverse incentive in minutes, whereas amending a bill in Parliament often requires fresh consultation or new legislation (Mohr and Siebrits 2006; Gumede 2008). Deliberation studies also find that evidence arriving before positions harden shifts choices, whereas later evidence rarely does (Lammers et al. 2024). An AI panel runs in minutes, allowing early screening and repeat checks whenever consultations alter clauses.

Why can a language model not replace the human economist? Writing a plausible argument and checking whether it holds are different tasks. Fluent mistakes are costly because busy readers accept them unless someone checks (Dell’Acqua et al. 2026). Nor can a model filter its own errors: on economics replication packages, Willner and Yanagizawa-Drott (2026) find that a model’s stated confidence fails to separate real errors from false alarms. A machine concern helps only when it leaves a checkable record (exact clause, mechanism and cited source) for a person to verify, without letting routine summaries erode human analytical skill (Acemoglu et al. 2026).

Economic review also has a democratic boundary. Verified economic advice speaks only to instruments and side effects, given government’s aims. Policies redistribute political voice, protect constitutional rights and express social priorities that economics cannot rank (Acemoglu and Robinson 2013; Dercon 2024). A valid economic concern may simply name a cost that elected leaders willingly accept for redress or fairness.

# How we tested the review

Unlike software code or a replication package (Willner and Yanagizawa-Drott 2026), a draft bill has no mechanical answer key. We tested the review in three steps (Figure [1](#fig:design)) and added three further checks. The online supplement gives technical design details, the full policy list and statistical procedures.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_v1.pdf]*
How we tested structured AI review. Step 1 selects draft policies, Step 2 runs the panel of AI specialists, and Step 3 asks South African economists to judge a blind sample of the resulting concerns. Further checks compare the panels with expert critiques, a second AI model and the cited sources.

In Step 1, we selected 16 South African draft policies published for public comment across departments and three levels of economic visibility: eight directly economic (such as capital-flow rules, chrome-ore export controls, business licensing and port tariffs), five sectoral (such as small-vessel safety, renal-dialysis regulations and the withdrawn AI policy) and three whose titles do not look economic (school admissions, immigration and the Prevention of Illegal Eviction Amendment Bill). We chose the 16 for breadth; they are not a random sample.

In Step 2, each draft ran through three passes. A scoping pass selects up to eight relevant subfields from a *Journal of Economic Literature* list, choosing perspectives likely to differ. Each specialist then reads the whole draft alone, without seeing other reviews, and records every concern in fixed fields so the model cannot rely on persuasive prose (Thaler et al. 2025): exact clause, claim, behavioural or market mechanism, analytical method (such as incentives, opportunity cost, incidence or general-equilibrium effects) and any cited studies. An aggregation pass merges duplicates and keeps disagreements across subfields visible.

Two examples show what the panels catch in drafts that do not look economic. On school-admissions regulations, the panel flagged a clause giving priority to children living closest to a public school, verified by formal address documents. Because school quality varies widely across neighbourhoods, tying admission to nearby formal housing bids up house prices and rents inside sought-after feeder zones and excludes poorer or informally housed families. On renal-dialysis regulations, the panel flagged a clause requiring private clinics to obtain sign-off from a nephrologist before licensing. Because South Africa has few nephrologists, incumbent specialists can block competing clinics from entering their local market. Across all 16 drafts, the panels produced 180 retained clause-linked concerns at a total model cost of R471 (US\$29.12), or R29.42 (US\$1.82) per policy.

In Step 3, we ran a blind survey of South African economists (Ludwig et al. 2025). We mixed 46 sampled AI concerns with three benchmarks formatted identically with all origin clues stripped: concerns written by South African economists on the eviction bill, published procurement findings expected to score high (Marion 2009; Bosio et al. 2022; Carril et al. 2026) and planted economic mistakes expected to score low (such as claiming that shifting eviction housing duties from landlords to the state imposes no housing-market cost). Twenty-five South African economists completed the survey, giving 300 ratings on whether each concern was economically valid.

Because the survey tests validity rather than completeness or citation accuracy, we also compared the panels against two prior expert critiques, ran a second AI model on three policies and audited a sample of cited papers against the originals.

# What we found

## Economists judged most AI concerns valid

Figure [2](#fig:validity) shows the main result. Across the 46 sampled AI concerns, South African economists judged 75% valid (95% confidence interval: 66% to 84%). They judged 79% of published procurement findings valid and accepted 23% of planted mistakes: every rater rejected the planted eviction fallacy, while four of nine accepted a subtler sunk-cost fallacy on AI watermarking. Four eviction-bill concerns written by South African economists scored 61%, too small a set to rank human against machine review. With 25 raters, the sample cannot establish equivalence with published findings, but domestic economists judged three in four AI concerns valid – close to published research and over three times the rate for planted mistakes.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_v1.pdf]*
Blind validity ratings by source of concern. Panel A shows concern-level validity, group means and 95% confidence intervals; Panel B shows all four rating categories.

Panel B of Figure [2](#fig:validity) shows why a quarter of AI ratings were not marked valid. Only 5% marked a concern ‘not supported’ by the reasoning, whereas 7% placed it outside economic review and 14% answered ‘cannot judge’ from the summary shown. Among definite verdicts, 86% judged AI concerns valid, compared with 96% for published findings.

Raters also saw economic substance rather than generic administrative advice: in 66% of ratings on AI concerns, economists judged that spotting the issue required economic training rather than general policy knowledge. Policy prose remains messier than computer code, where human reviewers verified 97% of a machine tool’s flags on replication packages (Willner and Yanagizawa-Drott 2026).

## It works on policies that do not look economic

Our central claim is that economic reasoning uncovers trade-offs in policies not labelled economic. By pre-assigned economic visibility, economists judged 74% of AI concerns valid on directly economic drafts, 76% on sectoral drafts and 71% on drafts that did not look economic (school admissions, immigration and eviction). Though groups are small, validity holds on social and legal bills as well as financial or trade rules: three of four raters endorsed the feeder-zone concern (one chose ‘cannot judge’), and four of five endorsed the dialysis concern. Across the 16 drafts, panels drew on 30 subfields: just over half of merged concerns came from one subfield, and 47% independently from two or more.

Raters struggled most with two technical regulations: half of ratings on Ports Regulator tariff rules were ‘cannot judge’ (none unsupported), and 31% on small-vessel safety rules placed concerns outside economics. Survey fatigue contributed – raters switched across 12 unrelated drafts, and one experienced economist stopped after two questions citing a ‘huge cognitive burden’ – whereas a departmental drafter studies one familiar document, aided by structured decision formats (Toma and Bell 2024). Technical claims still need sector specialists.

## What the panels missed

High validity on raised concerns does not mean a panel catches every major flaw. We compared the panels’ specialist outputs against two itemised critiques published by one of us before this study: 10 issues on the withdrawn AI policy and nine on the draft Public Procurement Regulations.[^5]

Figure [3](#fig:recall) shows the matches. On the AI policy, the panel matched three issues in full, four in part and missed three (30% full recall, or 50% with half credit for partial matches). On the procurement regulations, run with a larger specialist output allowance, it matched four in full, two in part and missed three (44% full recall, or 56% with half credit). The procurement panel also surfaced credible economic risks absent from the human critique: stacked non-price thresholds that exclude small bidders, overrideable contract-variation caps that invite renegotiation and closed supplier lists that protect incumbents.

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_v1.pdf]*
Coverage of expert critiques and cross-model agreement. The top two rows compare specialist output with prior expert critiques (gold squares mark extra model concerns); the bottom row tests whether a second model raised 26 merged concerns across three drafts.

On three policies, a second frontier model from another provider matched 21 of the first model’s 26 merged concerns in full (bottom row of Figure [3](#fig:recall)). The online supplement reports this check in full, together with a comparison against concerns written by South African economists on the eviction bill.

## Plausible is not verified

Our sharpest warning comes from checking the academic papers cited inside the 46 rated AI concerns. Across 85 citation entries (81 distinct reference strings), every cited work existed: unlike the withdrawn AI policy, the model invented no papers, though one paired a real author and year with the wrong title and journal and two bundled two papers together.

Existence is not support. When we audited eight cited claims against the primary articles in detail, we found serious misattributions. On the eviction bill, the review cited Vig (2013) as showing that weaker creditor rights cut credit supply; Vig (2013) actually studied an Indian reform that *strengthened* creditor rights and found that secured corporate borrowing fell. On capital flows, the review attributed support for temporary controls to Klein (2012), whose evidence questions them. On immigration, it cited Naidu et al. (2016) on employer-tied visas without noting that their reform helped incumbent migrants while reducing new arrivals.

This contrast matters for practice. Economists reading clean summaries judged 75% of concerns valid, yet could not tell when a real study was cited upside down. A language model is useful for spotting a clause that creates economic tension and outlining a plausible mechanism, but unreliable when recalling from memory what a paper proved. Every cited claim in policy advice must therefore be checked against the original source, in line with the CRAFT principles (Fourie et al. 2026).

Our August 2026 run is a baseline, not a ceiling. The panels used one model snapshot with extended reasoning off, tight output caps and no search tools, forcing specialists to recall papers from memory. Newer models with extended reasoning and source retrieval should make fewer attribution errors and miss fewer clauses. Human checking will still be needed to verify sources and judge whether foreign evidence fits South African institutions.

# Where structured review fits in South Africa’s policy process

*[Figure not reproduced here — see JF_ZW_EconomicsForPolicymakers_v1.pdf]*
South Africa’s policy and legislative process and where structured economic review fits. The upper band shows the policy stages, at which we propose structured review; the lower band shows the legislative stages and regulations. Blue boxes show checks that already exist. Sources: The Presidency (2020a, 2020b).

## How a policy becomes law in South Africa

The National Policy Development Framework, approved by Cabinet on 2 December 2020, and the Presidency’s process map for SEIAS and legislation set out how a policy becomes law (The Presidency 2020a, 2020b). Figure [4](#fig:process) summarises the stages and existing checks.

A department begins with a concept note and a SEIAS Initial Impact Assessment (problem, causes, options and costs), signed off by the Presidency’s Policy and Research Services branch (The Presidency 2020b). It may then publish a Green Paper for consultation and a White Paper stating government’s final policy position alongside a SEIAS Final Impact Assessment on benefits, costs and behavioural change; neither paper is law (The Presidency 2020a, 2020b).

Where legislation is required, the department drafts a Bill checked by the Office of the Chief State Law Adviser and signed off under SEIAS by Policy and Research Services. After Directors-General and Cabinet approval (and NEDLAC consultation for socio-economic bills), Parliament deliberates and the President signs the Bill into an Act (The Presidency 2020b). Ministers then issue regulations under the Act; these do not pass through Cabinet, though they are gazetted for public comment and signed off by Policy and Research Services (The Presidency 2020a, 2020b).

Practice often departs from this sequence. The framework itself notes that green and white papers have been used less rigorously over time, and that legislation was in many instances drafted without supporting policy documents, ‘resulting in weak legislative proposals and the potential for legal challenges’ (The Presidency 2020a). Most of the 16 drafts in our study were already at the stage of public comment. That is late.

## Review should come early

Structured economic review belongs in the shaded span of Figure [4](#fig:process): during the concept note and Initial Impact Assessment, during green- and white-paper drafting, and before a draft bill or regulation is gazetted for comment.

The reason is the rising cost of change. Inside a department, an official can fix a perverse incentive or unbudgeted mandate in an afternoon. Once legal advisers certify a Bill and Cabinet approves it, commitments harden, and parliamentary changes often require fresh consultation or amending legislation (Mohr and Siebrits 2006; Gumede 2008). Evidence arriving before positions settle shifts choices; later evidence rarely does (Lammers et al. 2024). Running in minutes for about R30, a panel lets departments screen a concept note in full and re-screen changed clauses after redrafts, up to the cap in Section [6.4](#sec:record).

The review should sit inside SEIAS, not beside it. In United States cities, whether a proposal travelled through an existing administrative process predicted adoption far better than its estimated effect size (DellaVigna et al. 2024). SEIAS already asks about costs, beneficiaries and behaviour; structured review gives departments a cheap, clause-by-clause first answer.

## Who in the Presidency should use it

Line departments and National Treasury remain responsible for their own drafts. Inside the Presidency, three units can set and enforce a standard for structured review (The Presidency 2025).

First, the Policy and Research Services branch coordinates policy, oversees SEIAS and signs off impact assessments (The Presidency 2025, 2020b); it could screen every concept note and draft it receives and require departments to answer verified concerns in SEIAS reports. Second, the planned Policy Coordination and Advisory Service provides policy support and direction (The Presidency 2025) and could use one-page issue maps to spot interdepartmental conflicts before they harden. Third, the Cabinet Office supports Cabinet and the Forum of South African Directors-General (The Presidency 2025) and could require the issue map and departmental responses alongside Cabinet memoranda.

Specialist checking requires people outside these small units, as institutional and capacity constraints limit the Policy and Research Services branch (Deutsche Gesellschaft für Internationale Zusammenarbeit (GIZ) 2026). The Presidency can draw on the Presidential Economic Advisory Council (The Presidency 2025) and university networks. Between October 2021 and September 2025, a University of Pretoria, branch and GIZ secretariat drew on South Africa’s 26 public universities to answer 32 evidence requests and, with Stellenbosch University, built AI tools for policy summaries and briefs. A 2025–28 phase aims to strengthen SEIAS with new methods (Deutsche Gesellschaft für Internationale Zusammenarbeit (GIZ) 2026). A pilot of structured review fits that agenda.

## A checkable record, confidentiality and a pilot

To keep responsibility with named people inside SEIAS, we propose a six-part record:

1.  On an internal concept note or draft, the tool screens the full text clause by clause across relevant subfields of economics.

2.  A one-page issue map highlights the main economic pressure points, with links to every detailed concern.

3.  Each concern uses fixed fields (clause, mechanism, method, cited evidence and subfields), keeping disagreements between subfields visible rather than averaging them out.

4.  A further fixed field assigns verification. Concerns checkable from the draft itself – an unfunded mandate, missing budget line or self-defeating clause – stay with the drafting official. Concerns resting on cited behavioural or market evidence go to a named specialist to check the source and its South African fit.

5.  The department records its decision on each verified concern inside the SEIAS report: clause amended, reasoning disputed, deferred for data or economic cost knowingly accepted for another legal or social aim.

6.  After substantive edits, later passes screen only changed and interacting clauses, suppressing concerns already logged under item 5 unless their clause changed; clause matching avoids relying on model judgement. Each stage ends after at most three passes (including the first full screen) or once every material concern has a logged decision.

The cap is needed because a model instructed to find problems is likely to report some in almost any text, so it cannot signal when a draft is finished. Models prompted to review their own answers sometimes turn correct answers into wrong ones (Huang et al. 2024), and AI assistants often concede errors they did not make when questioned (Sharma et al. 2024). The department therefore decides when review ends; the model does not.

The fixed field on who checks a concern addresses a second risk: fluent arguments persuade readers who cannot check them (Dell’Acqua et al. 2026; Otis et al. 2026). The tool could also label whether underlying research broadly agrees, is contested or depends on context. Such a label cannot replace a specialist check: stated confidence fails to separate real errors from false alarms (Willner and Yanagizawa-Drott 2026), and our audit in Section [5.4](#sec:plausible) found the model misreporting what cited papers showed. Disagreement between subfields, which the record keeps visible, gives a cheaper signal that a question is contested.

This division respects democratic accountability. Technical diagnosis can be delegated; weighing competing social values belongs to elected leaders (Alesina and Tabellini 2007; Dercon 2024). Recording when government accepts an economic cost for a constitutional right or redress goal makes the trade-off transparent instead of treating every cost as a mistake. Where two officials check a major concern, one should read the clause before seeing the AI report, so both do not share its blind spots (Gans 2026).

Who sees the review, and when, shapes whether drafters use it candidly. Evidence from Nigeria and Pakistan shows heavy-handed monitoring slows delivery and rewards defensive compliance, whereas operational room raises completion rates and lowers procurement prices (Rasul and Rogger 2018; Bandiera et al. 2021). Publishing raw, unverified flags immediately would invite criticism of early errors and push officials to delay screening until drafts hardened. A practical rule keeps raw output confidential during internal drafting and publishes verified concerns and departmental responses upon gazetting, under preset rules.

Direct model fees are small. At R29.42 (US\$1.82) per draft, screening all 246 draft bills, regulations and policies published in a year would cost about R7,300 (US\$450). That excludes software, administration and the much larger cost of specialist checking; Willner and Yanagizawa-Drott (2026) report R647 (US\$40) of expert checking time behind a R16.17 (US\$1) machine scan. Even so, R7,300 removes cost as a reason to let hundreds of sectoral rules pass without a single economic question.

Our study shows that specialist panels raise useful questions cheaply, not how officials respond or how long source checks take. A pilot inside the Policy and Research Services branch should test both. Because unfavourable evaluations discourage later tests (Briscese and List 2024) and selective entry skews pilots (Wang and Yang 2025), the pilot should log every eligible draft reaching the branch and track four intervals: receipt to screen, screen to source check, verified concern to departmental response and response to revised text. It should also test whether the three-pass cap and clause matching end review without missing redraft flaws, and whether officials route concerns accurately, tracking simple issues needlessly referred to specialists and misleading ones accepted unverified. Specialists should audit a sample of evidence-agreement labels to test whether they aid routing or merely increase reliance on the model.

# Conclusion

Can structured AI review strengthen economic policymaking in South Africa? Used without structure or checks, language models fail badly: in April 2026, invented references forced the withdrawal of a draft national AI policy. Organised instead as a panel of independent subfield specialists tied to exact clauses, the same technology reviewed 16 South African drafts for R471 (US\$29.12) and produced 180 clause-linked economic concerns. In a blind survey, 25 South African economists judged 75% of sampled concerns valid, close to 79% for published findings and far above 23% for planted mistakes, across financial rules and social policies such as school admissions, immigration and eviction alike.

That result matters because, for most of the sectoral rules among the 246 drafts published each year, the realistic alternative is no documented economic review at all. Screening the whole annual flow would cost about R7,300 in model fees. For that sum, departments and the Presidency could ask basic questions about incentives, opportunity costs, prices and knock-on effects early in drafting, while clauses are still easy to change.

Our findings also set two boundaries. The first is verification. The panels missed roughly half of the issues in two expert critiques and misstated what several real papers had found, even though blind raters judged the summaries plausible. Cheap AI advice improves decisions only when organisations can separate sound arguments from flawed ones and act through working administrative channels (Otis et al. 2026; DellaVigna et al. 2024). Every cited study and technical claim a department relies on must be checked by a human specialist.

The second boundary is judgement. Human economists are not neutral referees: they bring ideological and disciplinary priors, and their concerns are contested. A checkable record showing several economic viewpoints lets officials of any training inspect the reasoning, while elected leaders weigh economic costs against constitutional rights, redress and fairness. The next step is a pilot inside the Presidency’s Policy and Research Services branch, placed early in SEIAS with existing university networks, to measure how officials use verified concerns and what checking costs (Duflo 2017).

# Ethics and consent

The survey of economists received ethics clearance from Stellenbosch University (Project ID 37197). Participation was voluntary and anonymous. Participants read an information and consent statement before they began, and submitting a completed form constituted consent to participate. No names or other identifying information were collected.

# Declaration of generative AI use

Generative AI is the object of this study. The review panels used Claude Opus 4.8 (Anthropic, model identifier claude-opus-4-8, Message Batches API, run on 5 August 2026), and the second-provider check used OpenAI gpt-5.6-sol (Codex CLI 0.152.0, run on 2 September 2026). The prompts, settings and complete model outputs are in the replication package. The authors also used generative AI tools in preparing the manuscript: Claude (Anthropic) and Gemini (Google) to draft and edit text and to write analysis code, and Claude and OpenAI Codex to review methods and code and to check references. The authors reviewed and edited all such output, checked every reference against its original source and take full responsibility for the content.

# Data availability

The data and code that support the findings of this study are openly available at <https://github.com/johanfourieza/research/tree/main/2026/econpolicymakers>. The package contains the sampling frame with links to every public policy document, the review prompts, settings and outputs, the anonymised survey ratings and the analysis code. In line with the consent terms, survey responses are released without free-text answers.

# References

Acemoglu, Daron, Dingwen Kong, and Asuman Ozdaglar. 2026. *AI, Human Cognition and Knowledge Collapse*. Working Paper No. 34910. National Bureau of Economic Research. <https://doi.org/10.3386/w34910>.

Acemoglu, Daron, and James A. Robinson. 2013. “Economics Versus Politics: Pitfalls of Policy Advice.” *Journal of Economic Perspectives* 27 (2): 173–92. <https://doi.org/10.1257/jep.27.2.173>.

Alesina, Alberto, and Guido Tabellini. 2007. “Bureaucrats or Politicians? Part I: A Single Policy Task.” *American Economic Review* 97 (1): 169–79.

Bandiera, Oriana, Michael Carlos Best, Adnan Qadir Khan, and Andrea Prat. 2021. “The Allocation of Authority in Organizations: A Field Experiment with Bureaucrats.” *Quarterly Journal of Economics* 136 (4): 2195–242. <https://doi.org/10.1093/qje/qjab029>.

Board of Governors of the Federal Reserve System. 2026. *South African Rand to U.S. Dollar Spot Exchange Rate (EXSFUS)*. <https://alfred.stlouisfed.org/series?seid=EXSFUS>.

Bosio, Erica, Simeon Djankov, Edward Glaeser, and Andrei Shleifer. 2022. “Public Procurement in Law and Practice.” *American Economic Review* 112 (4): 1091–117.

Briscese, Guglielmo, and John A. List. 2024. *Toward an Understanding of the Political Economy of Using Field Experiments in Policymaking*. Working Paper No. 33239. National Bureau of Economic Research.

Brynjolfsson, Erik, Danielle Li, and Lindsey Raymond. 2025. “Generative AI at Work.” *Quarterly Journal of Economics* 140 (2): 889–942.

Carril, Rodrigo, Andres Gonzalez-Lira, and Michael S. Walker. 2026. “Competition Under Incomplete Contracts and the Design of Procurement Policies.” *American Economic Review* 116 (2): 535–81. <https://doi.org/10.1257/aer.20221345>.

Dell’Acqua, Fabrizio, Edward McFowland III, Ethan R. Mollick, et al. 2026. “Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality.” *Organization Science* 37 (2): 403–23. <https://doi.org/10.1287/orsc.2025.21838>.

DellaVigna, Stefano, Woojin Kim, and Elizabeth Linos. 2024. “Bottlenecks for Evidence Adoption.” *Journal of Political Economy* 132 (8): 2748–89. <https://doi.org/10.1086/729447>.

Department of Planning, Monitoring and Evaluation. 2015. *Socio-Economic Impact Assessment System (SEIAS): Guidelines*. Republic of South Africa.

Dercon, Stefan. 2024. “The Political Economy of Economic Policy Advice.” *Journal of African Economies* 33 (Supplement 2): ii26–38. <https://doi.org/10.1093/jae/ejae027>.

Deutsche Gesellschaft für Internationale Zusammenarbeit (GIZ). 2026. *Sustainable Development Goals Initiative: Improving the Institutional Conditions for Evidence-Based Policy-Making in South Africa*. Project factsheet. GIZ.

Duflo, Esther. 2017. “The Economist as Plumber.” *American Economic Review* 107 (5): 1–26. <https://doi.org/10.1257/aer.p20171153>.

Fernández-i-Marín, Xavier, Christoph Knill, Christina Steinbacher, and Yves Steinebach. 2024. “Bureaucratic Quality and the Gap Between Implementation Burden and Administrative Capacities.” *American Political Science Review* 118 (3): 1240–60. <https://doi.org/10.1017/S0003055423001090>.

Finan, Frederico, Benjamin A. Olken, and Rohini Pande. 2017. “The Personnel Economics of the Developing State.” In *Handbook of Economic Field Experiments*, vol. 2. Elsevier.

Fitzpatrick, Trevor, Seamus Kelly, Patrick Carey, David Walsh, and Ruairi Nugent. 2025. *Assessing Generative AI Value in a Public Sector Context: Evidence from a Field Experiment*. Preprint 2502.09479. arXiv. <https://doi.org/10.48550/arXiv.2502.09479>.

Fourie, Johan. 2026. “The Dismal State of the Dismal Science in South Africa.” Unpublished manuscript.

Fourie, Willem, Gray Manicom, and Tanya de Villiers-Botha. 2026. “The CRAFT Principles for the Responsible Use of Large Language Models in Policymaking.” Unpublished manuscript.

Gans, Joshua S. 2026. *Designing AI-Augmented Peer Review*. Working Paper No. 35688. National Bureau of Economic Research.

Gumede, Vusi. 2008. “Public Policy Making in a Post-Apartheid South Africa: A Preliminary Perspective.” *Africanus* 38 (2): 7–23.

Hjort, Jonas, Diana Moreira, Gautam Rao, and Juan Francisco Santini. 2021. “How Research Affects Policy: Experimental Evidence from 2,150 Brazilian Municipalities.” *American Economic Review* 111 (5): 1442–80.

Huang, Jie, Xinyun Chen, Swaroop Mishra, et al. 2024. “Large Language Models Cannot Self-Correct Reasoning Yet.” *Proceedings of the Twelfth International Conference on Learning Representations (ICLR)*.

Javdani, Mohsen, and Ha-Joon Chang. 2023. “Who Said or What Said? Estimating Ideological Bias in Views Among Economists.” *Cambridge Journal of Economics* 47 (2): 309–39. <https://doi.org/10.1093/cje/beac071>.

Klein, Michael W. 2012. “Capital Controls: Gates Versus Walls.” *Brookings Papers on Economic Activity* 2012 (2): 317–67. <https://www.brookings.edu/wp-content/uploads/2012/09/2012b_Klein.pdf>.

Korinek, Anton. 2023. “Generative AI for Economic Research: Use Cases and Implications for Economists.” *Journal of Economic Literature* 61 (4): 1281–317. <https://doi.org/10.1257/jel.20231736>.

Lammers, Wouter, Valérie Pattyn, Sacha Ferrari, Sylvia Wenmackers, and Steven Van de Walle. 2024. “Evidence for Policy-Makers: A Matter of Timing and Certainty?” *Policy Sciences* 57 (1): 171–91. <https://doi.org/10.1007/s11077-024-09526-9>.

Lindblom, Charles E. 1959. “The Science of ‘Muddling Through’.” *Public Administration Review* 19 (2): 79–88.

Ludwig, Jens, Sendhil Mullainathan, and Ashesh Rambachan. 2025. *Large Language Models: An Applied Econometric Framework*. Working Paper No. 33344. National Bureau of Economic Research.

Lundy, Timothy, Manuel Ramos Maqueda, Shyam Jayanti Patel, Daniel Rogger, Flavia Sacco Capurro, and Josefina Silva Fuentealba. 2026. *How Is Government Using Artificial Intelligence?* Policy Research Working Paper No. 11466. World Bank. <http://hdl.handle.net/10986/45633>.

Marion, Justin. 2009. “How Costly Is Affirmative Action? Government Contracting and California’s Proposition 209.” *Review of Economics and Statistics* 91 (3): 503–22.

Mohr, Philip, and Krige Siebrits. 2006. *Economic Policy*. Study guide ECS305H, third edition, Department of Economics, University of South Africa, Pretoria.

Naidu, Suresh, Yaw Nyarko, and Shing-Yi Wang. 2016. “Monopsony Power in Migrant Labor Markets: Evidence from the United Arab Emirates.” *Journal of Political Economy* 124 (6): 1735–92. <https://doi.org/10.1086/688877>.

National Treasury. 2025a. *Estimates of National Expenditure 2025: Vote 1, The Presidency*. Republic of South Africa.

National Treasury. 2025b. *Estimates of National Expenditure 2025: Vote 8, National Treasury*. Republic of South Africa.

Otis, Nicholas G., Rowan Clarke, Solène Delecourt, David Holtz, and Rembrand Koning. 2026. “The Uneven Impact of Generative Artificial Intelligence on Entrepreneurial Performance: Evidence from a Field Experiment in Kenya.” *Management Science*, ahead of print. <https://doi.org/10.1287/mnsc.2024.06909>.

Padayachee, Vishnu, and Robert van Niekerk. 2019. *Shadow of Liberation: Contestation and Compromise in the Economic and Social Policy of the African National Congress, 1943–1996*. Wits University Press. <https://doi.org/10.18772/12019103955>.

Rasul, Imran, and Daniel Rogger. 2018. “Management of Bureaucrats and Public Service Delivery: Evidence from the Nigerian Civil Service.” *Economic Journal* 128: 413–46. <https://doi.org/10.1111/ecoj.12418>.

Sharma, Mrinank, Meg Tong, Tomasz Korbak, et al. 2024. “Towards Understanding Sycophancy in Language Models.” *Proceedings of the Twelfth International Conference on Learning Representations (ICLR)*.

South African Government News Agency. 2026. *Minister Announces Withdrawal of Draft AI Policy*. <https://www.sanews.gov.za/south-africa/minister-announces-withdrawal-draft-ai-policy>.

Thaler, Michael, Mattie Toma, and Victor Yaneng Wang. 2025. “Numbers Tell, Words Sell.” Unpublished manuscript.

The Presidency. 2020a. *National Policy Development Framework 2020*. Republic of South Africa.

The Presidency. 2020b. *Process Map for Application of SEIAS in the Development of Public Policies and Subordinate Legislation, and Legislative Process Map*. Republic of South Africa.

The Presidency. 2025. *Strategic Plan 2025–2030*. Republic of South Africa.

Toma, Mattie, and Elizabeth Bell. 2024. “Understanding and Increasing Policymakers’ Sensitivity to Program Impact.” *Journal of Public Economics* 234: 105096. <https://doi.org/10.1016/j.jpubeco.2024.105096>.

Vig, Vikrant. 2013. “Access to Collateral and Corporate Debt Structure: Evidence from a Natural Experiment.” *The Journal of Finance* 68 (3): 881–928. <https://doi.org/10.1111/jofi.12020>.

Wang, Shaoda, and David Y. Yang. 2025. “Policy Experimentation in China: The Political Economy of Policy Learning.” *Journal of Political Economy* 133 (7).

Willner, Olaf, and David Yanagizawa-Drott. 2026. “Verifying the Verifiers: Towards Autonomous Policy Evaluation.” Unpublished manuscript.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Department of Economics, Stellenbosch University. Email: <zsuzsa.welker@gmail.com>.

[^3]: We thank Roy Havemann, David Yanagizawa-Drott, Ross Van Herzeele, Reza Daniels, Dieter von Fintel, Dumebi Ubogu, Thamsanqa Ngwenya and Rachel Jafta, seminar participants at Stellenbosch University, and the South African economists who wrote concerns for and responded to our survey. This paper was created with the help of Anthropic’s Claude, Google’s Gemini and OpenAI’s Codex. Cite this paper as: Fourie, Johan, and Zsuzsa Welker. 2026. “Economics for policymakers: How AI can strengthen policymaking in South Africa.” Working Paper, Department of Economics, Stellenbosch University.

[^4]: Rand amounts use the August 2026 monthly average of R16.1650 per US dollar, including conversions of costs reported in other studies (Board of Governors of the Federal Reserve System 2026). Original dollar amounts appear in parentheses.

[^5]: Because one author wrote both critiques beforehand and we coded the matches ourselves, these checks are author-coded rather than independent, and the critiques may have appeared in training data.
