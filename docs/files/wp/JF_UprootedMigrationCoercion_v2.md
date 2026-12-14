---
abstract: |
  I examine when migration leaves durable social ties to an ancestral homeland. I combine the Putterman–Weil World Migration Matrix with Meta’s Social Connectedness Index, a US county-by-origin panel and historical settlement records. Within US counties and origin continents, a one-percentage-point ancestry share is associated with about 23 percent higher matched-origin connectedness. Origin-specific ties align with language, folklore and community concentration, and historical settlement predicts ethnic newspapers and churches. African-American ancestry predicts connectedness with Africa in aggregate but not with particular source countries. The findings place origin specificity at the centre of migration’s social legacy and its transmission through communities.
author:
- Johan Fourie[^1]
bibliography: references_r10.bib
reference-section-title: References
title: |
  Uprooted:\
  Migration, Coercion, and the Roots of Social Connectedness[^2]
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_UprootedMigrationCoercion_v2.pdf.


**Keywords:** social connectedness; migration; ancestry; coercion; cultural transmission; Facebook

**JEL codes:** F22; N30; O10; Z13

# Introduction

New Zealand and the United Kingdom are 18,000 kilometres apart, yet their Facebook Social Connectedness Index, the relative probability that two users in the two countries are friends, is among the highest bilateral scores in the world. Jamaica and Ghana share a different migration history: a large share of Jamaica’s population descends from people forcibly embarked on the Gold Coast, but the two countries have no similarly strong connection today. These cases expose a gap in what we know about migration’s long-run effects. Ancestry can predict modern social connectedness, but ancestry alone does not explain why some migrations leave specific ties to a homeland while others do not. One possible explanation is the condition under which migrants arrived and whether they could form communities that transmitted an attachment to a particular origin.

I study that question by combining the Social Connectedness Index with the Putterman and Weil (2010) World Migration Matrix, US census ancestry and birthplace data, and direct historical records. The analysis links three dimensions of migration’s social legacy: the match between a community and its ancestral origin, the cultural and institutional characteristics associated with that match, and the conditions under which migration occurred. A pooled county-by-origin panel provides the principal test. Global migration corridors establish the wider setting, while Cape Colony surnames and emancipation records bring named historical populations into the analysis of contemporary ties.

The county results show that ancestry maps onto specific foreign relationships even within narrowly defined geographic comparisons. In the preferred specification, moving from no recorded matched ancestry to a one-percentage-point share is associated with about 23 percent higher connectedness to that origin. This comparison holds fixed a county’s orientation towards the origin continent, each state’s relationship with the partner, current foreign-born composition and distance. The gradient appears both when an ancestry is present rather than absent and among positive ancestry cells. Settlement recorded in 1900 also predicts present ties. The pattern therefore extends beyond a correlation between generally international counties and large migrant populations: it concerns the particular places to which communities remain connected.

The cultural and institutional evidence gives this geographic pattern substantive content. Ancestry in historically voluntary corridors predicts shared language and folklore alongside connectedness, while pre-1500 genetic relatedness has a different pattern. Nationally concentrated origin groups have steeper county ancestry gradients. Historical settlement predicts the foreign-language newspapers and ethnic churches formed in those communities. These findings connect the persistence of homeland ties to an account of migration in which families, identification and community institutions reproduce relationships across generations.

The forced-migration evidence brings the scale of the relationship into focus. In US counties, named African ancestries predict ties to their corresponding homelands, while generic African-American ancestry predicts connectedness with Africa as a whole without detectable alignment with particular historical source countries. Direct slave-trade corridors and Cape slave-origin records likewise yield no stable positive origin-specific gradient. These are complementary historical and measurement comparisons, interpreted as associations rather than a common causal effect of migration regime. Their shared implication is that a continental relationship and a relationship with a particular ancestral homeland are distinct dimensions of the social legacy of migration.

A further finding changes how that legacy can be measured. The World Migration Matrix’s African-origin allocations in the Americas draw on slave-trade arrival shares for four receiving regions. Several Caribbean destinations consequently have identical African composition vectors (Table 4). What appears to be country-specific ancestry variation partly reflects repeated regional templates. Reconstructing these sources distinguishes the matrix’s broad demographic accounting from the origin-specific information needed to study homeland ties. Direct voyages, censuses and individual records provide the complementary evidence for that question.

The first contribution is to the economics of migration and diaspora networks. Research has established that immigration shapes local development (Sequeira et al. 2020; Tabellini 2020), that ancestry directs investment towards ancestral homelands (Burchardi et al. 2019) and that migrant networks have economic value (Blumenstock et al. 2025; Fourie and Santana-Gallego 2013). The SCI literature establishes the ancestry–connectedness association and its relevance for trade (Bailey et al. 2018, 2021). This paper builds on that benchmark by examining the specificity and historical persistence of the match. The county comparisons and dated institutional records connect the geography of modern networks to the communities formed through migration.

The second contribution is to research on slavery and coercion. Work on the slave trades documents consequences for development, trust and kinship in origin societies (Nunn 2008; Nunn and Wantchekon 2011; Whatley 2022; Lowes and Nunn 2024), while related research examines the constraints imposed on coerced workers (Acemoglu and Wolitzky 2011; Wright 2022). I examine the relationship between descendant populations and those origins. Distinguishing continental from country-specific connectedness reveals a dimension of diaspora networks that aggregate ancestry measures obscure. It also offers a way to study the relational consequences of migration alongside its effects within origins and destinations.

The third contribution joins cultural transmission to the deep-roots programme. Language, folklore, concentration and institutional formation provide observable correlates of the family-and-community processes in cultural-transmission models (Bisin and Verdier 2001, 2023; Giuliano and Nunn 2021). The source audit supplies a corresponding measurement lesson for ancestry-adjusted history (Putterman and Weil 2010; Spolaore and Wacziarg 2009, 2013, 2018): the geographic detail of a persistence claim must reflect the information in its underlying ancestry cells. Together, the empirical design and provenance analysis show how to connect broad historical persistence to specific populations and relationships.

Section 2 develops the transmission framework. Sections 3 and 4 describe the data and empirical strategy. Sections 5–8 present the global and within-country evidence, with sensitivity tests alongside the results they assess. Section 9 examines economic outcomes and the implications for migration and persistence research; Section 10 concludes.

# Theory: Transmission, Agency and the Social Legacy of Migration

The demographic legacy of migration can persist in modern social networks through *social infrastructure*: family connections, diaspora institutions, cultural practices and community organisations that link origin and destination across generations. Its construction requires agency – the freedom to keep families intact, settle among co-ethnics and build homeland-facing institutions. Coercion restricted these opportunities, sometimes severely, but legal migration status does not fully describe community formation during or after settlement.

## A model of homeland attachment

Let $q_t \in [0,1]$ be the share of a diaspora population carrying *homeland attachment* – the disposition and opportunity to maintain active ties to the ancestral origin. Following Cavalli-Sforza and Feldman (1981), let $d\in[0,1]$ denote a composite reproduction rate that bundles vertical and oblique transmission, giving
$$
\begin{equation}
\label{eq:transmission}
q_{t+1} = q_t + d\,q_t(1-q_t),
\end{equation}
$$
a persistence benchmark that is too strong for diaspora settings. Adding an attrition rate $\alpha \in [0,1]$ for assimilation, intermarriage and generational decay,
$$
\begin{equation}
\label{eq:transmission_attrition}
q_{t+1} = q_t + d\,q_t(1-q_t) - \alpha q_t ,
\end{equation}
$$
attachment persists only where transmission outruns assimilation. Disappearance is globally stable when $\alpha>d$ and also when $\alpha=d>0$; when $d=\alpha=0$, every value of $q$ is a degenerate steady state. For $q_0>0$ and $0<\alpha<d$, the process converges to the interior level $1-\alpha/d$; for $\alpha=0<d$, it converges to one. The state $q_0=0$ is absorbing for every parameter value. These parameter restrictions preserve $q_t\in[0,1]$. The recursion deliberately treats transmission as a composite: it does not separately identify vertical and oblique channels, nor does it itself generate a comparative static in community concentration. Concentration and institutional density enter the empirical analysis as proxies for conditions under which that composite reproduction process may be stronger.

History filled in those parameters in three distinct ways. *Voluntary* migrants often had more scope for community formation: family migration could sustain vertical transmission; they clustered among co-ethnics, a condition examined empirically in the county panel (Section 6); and they built the ethnic associations, homeland-language churches and community newspapers that give oblique transmission an institutional scaffold, potentially holding attrition down. *Enslaved* people faced severe restrictions on these opportunities. Families were separated at the point of sale, severing the vertical channel (lowering $d$); people from different origins were dispersed and mixed across plantations and colonies, driving origin-specific community exposure toward zero; and restrictions on cultural practice and institution-building could raise attrition. Their severity varied across settings and over time. These historical deprivations motivate the parameter mapping; they are not all implications of one labour model. Acemoglu and Wolitzky (2011) formalise coercion through force and threats that worsen workers’ outside options, while Wright (2022) surveys slavery’s economic organisation. *Indentured* labourers occupied an intermediate position: contracts rather than chains, known origins, partial family migration and, eventually, freedom in the destination. Even voluntary migrants can experience $\alpha > d$ when a dominant culture absorbs them: the model predicts that their homeland-specific attachment disappears too. The parameters belong to communities, not to legal categories, so wherever an enslaved population nevertheless achieved institutional life – a congregation, a school, a shared language of worship – transmission could survive, though an institution need not preserve a specific homeland-facing bond. Section 7 examines this possibility in the Cape Muslim community.

## Hypotheses

- H1 (Ancestry and homeland connectedness). Where communities could form and transmit, ancestry composition predicts connectedness with the matched homeland, more strongly for concentrated groups (denser oblique exposure and institutions).

- H2 (Transmission content). The same ancestry should predict the *transmitted* similarities – language, folklore, practice – beyond deep relatedness; and infrastructure formation should follow settlement.

- H3 (Broken transmission). Where transmission was broken – by coercion above all, but also by complete assimilation – ancestry predicts no homeland-specific connectedness. Severe coercion motivates this hypothesis, but migration status alone does not fix transmission or imply that every forced migration must leave no bond.

## A DAG for ancestry and its correlates

Figure 1 distinguishes ancestry from the genetic, linguistic, religious and cultural similarity measures used as controls. Migration (its amount $M$ and type $T$) produces the descendant stock $A$ recorded in the migration matrix and changes genetic similarity $K$ regardless of migrants’ agency. Opportunities for community formation during and after migration may sustain transmitted culture $C$ (retained language, religion, folklore) and homeland-facing institutions $I$; these, with recent migration $R$, shape connectedness $Y$ in the interpretive model. Ancestry measures descent and the cultural variables measure what communities transmitted. The SCI is an undirected, content-free pair measure: it does not reveal who initiated the friendship or what the relationship carries. Controlling for $C$ therefore removes part of the proposed transmission pathway as well as potential confounding. The empirical implication is a *transmission fingerprint*: under voluntary migration, $A$ should predict $C$ and $Y$; where transmission is severely disrupted, the pattern should weaken; and deep pre-1500 relatedness should predict neither differentially.

Proposed transmission channels. Migration creates descendant stocks $A$ and genetic similarity $K$; culture $C$ and institutions $I$ depend on community formation. SCI measures undirected ties $Y$. Regressions estimate associations, not the causal arrows.

# Data and Regime Classification

## The Social Connectedness Index

The Social Connectedness Index, developed by Bailey et al. (2018), measures the relative probability that two Facebook users in different locations are friends on the platform. For locations $i$ and $j$,
$$
\begin{equation}
\text{SCI}_{ij} = \frac{\text{FB\_Connections}_{ij}}{\text{FB\_Users}_i \times \text{FB\_Users}_j},
\end{equation}
$$
scaled to a maximum of $1{,}000{,}000$. I use two releases, both from Meta’s 2021 data. The country-level index covers 168 countries, yielding 14,028 undirected pairs, all strictly positive. The measure is content-free and symmetric, so it cannot identify the direction of a friendship or whose relationship generates a dyad’s value. The US county-to-country release pairs 3,204 counties with 178 partner countries – a balanced panel of 570,312 cells – and provides the resolution on which the paper’s workhorse design is built.

Facebook had over 2.9 billion monthly active users in 2021, and the SCI has been validated against trade flows, patent citations, migration and disease transmission (Bailey et al. 2018); Obradovich et al. (2022) show that Facebook data capture meaningful cultural variation across countries. Three properties of the index matter here. It is strongly right-skewed – a few very high pairs such as the United Kingdom and New Zealand, and a long tail – which motivates the log dependent variable. It is available at fine geographic resolution, down to counties and districts. And it captures a broad notion of ties – family, professional, educational, online – without revealing tie content: I interpret it throughout as connection intensity, not as a measure of what any particular friendship is for. The index also observes what administrative data cannot. A migrant stock records who lives where; a trade flow records what crosses a border; the SCI records whether ordinary people in two places actually know one another, which is the object the theory of Section 2 is about. Its main limitation is coverage: the index observes one platform, so countries where Facebook is blocked or marginal – China and Russia among them – are effectively unobserved, and the estimates should be read as statements about the connected world the platform can see. The public release does not include audited country-level active-user counts and therefore cannot support a defensible penetration map. Online Appendix Table A50 instead reports the estimates over transparently labelled audience-coverage thresholds; the ancestry gradient remains stable.

## The World Migration Matrix

The Putterman and Weil (2010) World Migration Matrix v1.1 records, for each destination country, the share of its year-2000 population descending from each origin country, tracing ancestry to 1500. It was assembled from censuses, migration histories and demographic sources, producing a global accounting of the demographic legacy of five centuries of migration. I work with the *directed* ancestry cells $a_{od}$ throughout: 1,542 positive off-diagonal cells. Direction belongs to the ancestry exposure, not to the undirected SCI outcome. Retaining it preserves which population is assigned to which origin; Section 4.1 states how reciprocal cells are mapped to one pair-level outcome and the appendix reports alternative constructions. The matrix is extremely sparse: 91.5 percent of country pairs share no ancestry at all, and the 99th percentile share is 0.041. The estimation therefore uses the transformation $g(a) = \log(1 + 1000a)$, which retains zeros and spreads the thin right tail; alternative constructions behave similarly and are reported in the appendix. The matrix’s quality is not uniform across its cells. For destinations with census ancestry questions and documented migration histories, the entries are measurements; for the African-origin ancestry of the Americas, the documentation describes a construction from slave-trade arrival shares at regional resolution. Section 5 shows what that construction implies for inference. I use the forced tier to diagnose this measurement problem and rely on direct corridor and historical data for origin-specific estimates of forced migration.

## Bilateral measures and new sources

Bilateral controls and similarity measures follow the gravity literature: CEPII gravity controls (Head et al. 2010; Head and Mayer 2014); $F_{ST}$ genetic distance, both contemporary-weighted and pre-1500 (Spolaore and Wacziarg 2009, 2018); linguistic, religious and World Values Survey cultural distances from the data accompanying Pellegrino et al. (2025); folklore similarity (Michalopoulos and Xue 2021); TRADHIST bilateral trade (Fouquin and Hugot 2016); UN DESA directed migrant stocks (United Nations Department of Economic and Social Affairs 2024); and the trans-Atlantic and intra-American Slave Voyages corridors (SlaveVoyages Consortium 2024), which record the number of enslaved people embarked and disembarked along each documented route.

The county analysis draws on the complete ACS county ancestry and foreign-born universes – tables B04006 (ancestry), B02015 and B03001 (Asian and Hispanic origin) and B05006 (recent foreign-born by birthplace) (US Census Bureau 2022) – mapped to origin countries under a published crosswalk that classifies every ancestry category as an exact match, a specified composite or a documented exclusion; 84.4 percent of ancestry-response mass maps to a country. Because ancestry is self-reported and the ACS permits multiple responses, I treat it as a measure of identification as much as descent – a distinction the identity tests in Section 6 exploit deliberately. State identifiers in the General Social Survey are restricted access, which precludes a publicly replicable state-level cultural distance measure. I therefore use origin-level cultural moderators in the US panel and continuous district language shares in South Africa. Three historical sources are central to the generations and infrastructure analyses: county birthplace stocks harmonised via NHGIS (Schroeder et al. 2026), with 95–99 percent of historical counties matched to modern boundaries – detailed birthplace tables begin in 1870, the 1910–1930 tabulations cover white populations only, and 1880 and 1900 therefore serve as the primary snapshots; the full Library of Congress US newspaper directory (158,320 titles), from which I count foreign-language paper-years by county and language; and the 1926 Census of Religious Bodies, from which I extract denominations with unambiguous ethnic origins. The historical crosswalk excludes imperial, regional and multi-country birthplace categories – Czechoslovakia, Yugoslavia, joint Scandinavian tabulations – rather than allocating them. This choice reduces coverage but avoids imputing a country of origin. Bilateral investment positions come from the IMF’s Coordinated Direct Investment Survey.

The within-country evidence uses the 1881 New Zealand Census, which records the birthplace of every non-Māori resident by borough and is aggregated here from 65 boroughs to 29 modern districts, the 1901 Australian colonial censuses (Australian Bureau of Statistics et al. 2019), and, for South Africa, the 2022 Census (Statistics South Africa 2024) together with two historical records: the slave emancipation dataset of Ekama et al. (2021), which lists enslaved individuals with owner surnames and, where recorded, origins; and the Cape Colony farm boundaries of Fourie (2022). The Natal indentured records (Waetjen and Vahed 2014) document the Indian contract-labour migration of 1860–1911. Appendix A gives variable-by-variable definitions, coverage and construction for every source. Table 1 reports summary statistics for each estimation sample, and Figure 3 the underlying variation in the two main samples.

## Classifying migration regimes

Every positive directed ancestry cell is assigned to one of four tiers, published with per-cell rules in the replication files. *Core forced*: Sub-Saharan African origins into Americas destinations with positive mapped Slave Voyages exposure – 134 of 135 such cells, carrying 99.8 percent of forced ancestry mass – plus the documented Indian-Ocean slave corridors into South Africa. The Slave Voyages provides the validation rule: a cell enters only when the corridor it implies is documented in the shipping record. *Indenture*: the documented India and China contract-labour corridors – India into Trinidad, Guyana, Jamaica, Fiji, Mauritius and South Africa; China into Cuba, Guyana and Peru – nine cells in all, reported descriptively throughout, since so few cells cannot support tier-level inference. *Ambiguous*: mixed or unmapped corridors (417 cells) – recent African migration onto slave-descended populations, penal flows, corridors the records cannot separate. Reassignment bounds place the full ambiguous tier in each core tier in turn. *Core voluntary*: all remaining positive cells (981). Forced-cell mass is heavily Caribbean (81 percent), a concentration the leave-one-out diagnostics in the appendix probe directly. These tiers classify whole directed corridors. Their slopes are not estimates of regime-specific shares within a mixed year-2000 population, and reassignment bounds concern the tier label rather than within-cell mixtures.

# Empirical Strategy

## Country-level designs

The country-level baseline maps directed ancestry to an undirected SCI outcome:
$$
\begin{equation}
\label{eq:gravity}
\log(\text{SCI}_{od}) = \beta\, g(a_{od}) + \mathbf{X}_{od}'\boldsymbol{\gamma} + \alpha_o + \delta_d + \varepsilon_{od},
\end{equation}
$$
where $g(a_{od})$ is the transformed directed ancestry share, $\mathbf{X}_{od}$ includes log distance, contiguity, common language, colonial ties, directed migrant stocks and same-empire indicators, and $\alpha_o$, $\delta_d$ are origin and destination fixed effects. SCI is observed once per unordered country pair. In the positive-cell workhorse, a dyad with ancestry in only one direction keeps that cell; if both directions are positive, the larger $a_{od}$ is retained (ties are broken by the alphabetic origin code). Migrant-stock controls and the origin/destination fixed effects follow this retained orientation. The appendix reports the repeated-outcome, one-row symmetric and joint-direction alternatives. The regime analysis replaces the single slope with tier-specific gradients and includes regime intercepts,
$$
\begin{equation}
\label{eq:regime}
\log(\text{SCI}_{od}) = \sum_{r} \beta_r\,[\log(a_{od})-\bar{\ell}]\,\mathbf{1}[r(o,d)=r]
+ \sum_{r\ne V}\lambda_r\mathbf{1}[r(o,d)=r]
+ \mathbf{X}_{od}'\boldsymbol{\gamma} + \alpha_o + \delta_d + \varepsilon_{od},
\end{equation}
$$
where $r(o,d)$ is the regime tier of the cell, $V$ is the voluntary reference tier and $\bar{\ell}$ is the pooled mean of log ancestry over the prepared positive cells. Origin and destination fixed effects do not absorb the cell-level regime indicators. The preferred regime model uses log ancestry on positive cells; the full-grid extensive-margin specification retains zeros through $g(a_{od})$. The estimation sample follows a documented reconciliation: of the 1,542 positive directed cells, 890 non-ambiguous cells have connectedness data and complete gravity controls, and the removal of singleton fixed-effect observations leaves 851. Directed migrant stocks condition the estimate on measured contemporary migration, but ancestry still includes living migrants and the undirected SCI does not reveal whose friendships generate a pair’s connectedness. The coefficient is therefore an origin-matched conditional association, not a descendant-only estimand.

Two testing principles govern the regime comparison. Equality tests ask whether $\beta_F = \beta_V$; but a failure to reject equality is not evidence of equality, so every regime contrast also carries an equivalence test against pre-stated bounds and a minimum detectable difference at 80 percent power. A contrast is reported as resolved only when one of the two tests resolves it. Ambiguous cells are bracketed by estimating the model twice, with the ambiguous tier assigned wholly to each core tier in turn. Results that survive both assignments do not depend on the treatment of mixed corridors.

## The county panel

The within-country workhorse stacks counties against origin countries:
$$
\begin{equation}
\label{eq:county}
\log(\text{SCI}_{ck}) = \beta\, g(A_{ck}) + \phi\, g(F_{ck}) + \rho \log(\text{dist}_{ck}) + \mu + \varepsilon_{ck},
\end{equation}
$$
where $A_{ck}$ is the matched ancestry share of county $c$ for origin $k$, $F_{ck}$ the recent foreign-born share, $\text{dist}_{ck}$ the county-to-capital distance, and $\mu$ a fixed-effects structure that tightens in three rungs: county and partner effects; state$\times$origin effects added; and finally county$\times$origin-continent plus state$\times$origin effects. The last rung compares, within the same county and the same continent, whether more Italian ancestry predicts more Italy-specific connectedness – conditioning on a county’s generic orientation toward Europe or Asia, its universities, income and broadband, and any state-level relationship with the specific partner. Zeros are retained through $g(x) = \log(1 + 1000x)$. Because coefficients on zeros-included log-like transformations depend on the chosen scale, a margins battery decomposes the association into an extensive margin (any matched ancestry versus none), an intensive margin among positive cells, a linear-shares specification and PPML. Each margin is therefore reported in its own units. ACS ancestry shares in small counties are noisy, so the fixed-effects battery reports a predeclared primary screen requiring the ancestry-share margin of error to be below 50 percent of the share and a separate county-population threshold of 20,000. Both the 50-percent relative-MOE rule and the MOE-below-estimate comparator select on the measured ancestry estimate; they describe selected high-signal samples, not corrections for measurement error. The population screen does not condition directly on that estimate.

## Identification and inference

The designs assess how closely connectedness follows a named ancestral origin after accounting for geography, contemporary composition and shared historical characteristics. Ancestry is not randomly assigned, so the coefficients are interpreted as conditional associations. The gravity controls and country fixed effects absorb bilateral geography and time-invariant country characteristics; the horse race conditions on the measured similarity channels; the county ladder absorbs county–continent and state–origin factors but leaves potential county–partner confounders; and the historical designs replace self-reported identity with named records. Under the DAG of Section 2, several controls are transmission outcomes as much as confounders. The controlled coefficients therefore test whether the ancestry association survives demanding comparisons; they do not decompose the total effect.

Inference matches each design’s dependence structure. Country-level regressions cluster two-way on the dyad’s countries (Cameron and Miller 2015; Egger and Tarlea 2015); county regressions cluster two-way on county and partner, with state-plus-partner clustering checks; the national-HHI model uses partner-only clustering as stated in Table 10; the regime analysis adds a heuristic sensitivity statistic that permutes labels without a design-based random-assignment interpretation; and small-sample designs report explicitly labelled bootstrap or heuristic $p$-values beside asymptotic ones. The appendix reports nominal observations alongside the independent origins, destinations and districts underlying each design, together with a dyadic-robust covariance check for the country-level tables. The pooled county design supplies the principal comparison; the historical cases add evidence on named populations and settlement conditions. Leave-one-destination estimates assess leverage in the global results. The regime-label shuffles assess sensitivity to classification and are not treated as evidence of random assignment.

# Global Evidence

## Benchmark and horse race

Shared ancestry predicts connectedness conditional on gravity controls and country fixed effects (Table 2). The association remains positive when genetic distance, linguistic proximity, religious similarity, folklore overlap and two centuries of trade enter together. It also survives directed contemporary migrant stocks. The ancestry gradient thus contains information about matched connectedness beyond measured contemporary migrant stocks. Because ancestry includes living migrants, this conditional association covers the wider origin community.

Online Appendix Table A48 adds religious distance before country fixed effects on an identical sample. Religious distance barely moves the ancestry coefficient; the country fixed effects reduce it by about two-fifths. Religious distance enters both the sequential comparison and the joint-channel specification.

The controls impose a demanding test because several are also products of transmission. A common language and shared folklore can sustain social relationships, but they can also be outcomes of the same migrant communities whose connectedness is being estimated. Conditioning on them removes part of the channel linking ancestry to modern ties. In the reported specification, the ancestry gradient remains conditional on the measured bilateral similarities. The model therefore describes the association conditional on these channels, rather than their separate causal contributions.

The global association also depends on functional form. The extended Park regression estimates a variance–mean exponent near two (Park 1966; Manning and Mullahy 2001), and the CVMR diagnostic rejects the Poisson variance restriction. Following the emphasis on PPML and conditional-variance diagnostics in Larch et al. (2025), the appendix reports these sample diagnostics alongside PPML and the G-PPML estimator of Kwon et al. (2026). Both PML ancestry slopes are imprecise; Gamma PML is closer to log-OLS (Santos Silva and Tenreyro 2006; Pfaffermayr 2023). RESET and cross-validation favour different estimators depending on whether prediction is evaluated in logs or levels. The global coefficient’s magnitude and precision should therefore be read with this estimator sensitivity; the county analysis below examines the ancestry gradient under alternative margins and PPML.

## Migration regimes and the information in ancestry cells

Table 3 estimates regime-specific gradients with origin and destination fixed effects, gravity controls, directed migrant stocks and same-empire indicators. The voluntary slope is $0.102$. Because ancestry enters as $\log(a)$, doubling the voluntary ancestry share is associated with about 7 percent higher connectedness to the matched homeland. The association is economically substantial in a matrix spanning migration between 1500 and 2000.

The larger forced-tier coefficient leads to a further substantive finding: the geographic resolution of the ancestry source changes what a regime gradient measures. Putterman and Weil draw the levels of mixed ancestry on demographic, census and, for selected revisions, genetic evidence; for African ancestry in the Americas, the documentation uses the slave-trade archive to distribute origins at regional resolution. Country-specific allocation is not independently observed in those regional source shares. Haiti, Jamaica, Cuba and Trinidad therefore have identical normalised African-origin vectors (Table 4). The nominal set of country pairs contains only a small number of independent composition profiles. Its coefficient measures whether those repeated templates align with destinations’ Africa-facing connectedness; it cannot establish that descendants remain connected to particular ancestral origins. With voyage-predicted allocations, the forced coefficient remains positive, but the forced-minus-voluntary gap shrinks to about a quarter of its size and is no longer distinguishable from zero; under PPML the gap is likewise imprecise (Table 3; Online Appendix Table A8). The full matrix audit shows that repeated composition profiles are concentrated in the forced tier (Online Appendix Table A20).

Direct voyage records preserve the recorded corridor endpoints and permit a separate test of connectedness along documented forced-migration routes. The exposure is the number of enslaved people recorded as moving between each origin and destination. Neither trans-Atlantic corridor intensity, exposure within historically active corridors nor intra-American routes predict stronger modern connectedness. The result holds in directed and symmetric samples, in OLS and PPML and on common estimation samples (Online Appendix Table A18). The corridor estimates do not establish equivalence to zero at the stated bounds, so economically meaningful effects remain within their uncertainty. Taken together, the estimates show no stable positive origin-specific gradient in the direct forced-migration designs, unlike the voluntary benchmark. Migration vintage remains a residual confound because the PW cells do not date the ancestry they contain. The online appendix therefore reports both a European-origin, pre-1900 settler-destination voluntary restriction and the dated US HistStock1900 gradient beside the direct corridor estimate. The global restriction is only vintage-enriched, not vintage-matched, so it cannot by itself separate regime from age. A positive voluntary estimate alongside an imprecise forced estimate is not a test of their difference. The larger-direction and symmetric constructions yield similar results, while the reciprocal joint-direction model has only 19 complete voluntary dyads, a divergent mean-direction slope and no identified forced contrast. These support and vintage differences make the historical comparisons descriptive rather than a common-scale causal regime estimate.

## The transmission fingerprint

Table 5 and Figure 4 apply the directed design to standardised measures of similarity. Voluntary ancestry predicts shared language, folklore, the combined retention index and connectedness. Pre-1500 genetic relatedness is flat. A contemporary ancestry-weighted $F_{ST}$ benchmark is positive, but because it is itself matrix-weighted it documents demographic composition rather than independent transmission. Language and folklore require social transmission; their alignment with connectedness is the pattern implied by H2, not a decomposition of the causal channel.

The forced-tier rows retain the matrix’s template structure, so the direct records in the next two sections provide the regime comparison. The combination of the matrix and direct records lets each source answer the question for which it contains information: the cultural correlates of voluntary ancestry at global scale, and connections along documented forced-migration routes.

# The United States: A County-by-Origin Panel

## Benchmark replication and design

I first reproduce the stacked county–country design of Bailey et al. (2018). The distance, ancestry and foreign-born coefficients have the same signs and similar magnitudes in the complete 2021 SCI release (Table 6, Panel A). The contribution begins from that benchmark and asks what the same design reveals about migration regimes, generations and identity. The workhorse panel contains 107 candidate origin countries, built from the complete ACS ancestry universe under the published crosswalk. The complete-case pool covers 3,197 counties and 95 origins; after fixed-effect singleton removal, the preferred model uses 300,424 observations across 3,196 counties and 94 origins. It adds county-to-origin distance, recent foreign-born shares and the fixed-effects ladder of Section 4.2. Zeros remain in the sample through $\log(1+1000x)$, and the same specification is applied to every origin on common support.

## Results

Matched ancestry predicts homeland connectedness at every rung of the fixed-effects ladder (Table 6, Panel B). The preferred coefficient is $0.086$ within county–continent cells. At that estimate, moving from no recorded matched ancestry to a one-percentage-point share corresponds to about 23 percent higher connectedness with the origin country. The comparison is highly local: it asks whether a county with more Italian ancestry has stronger Italy-specific ties than its ties to other European countries. County characteristics, the county’s general orientation towards Europe and each state’s relationship with Italy are held fixed. The result therefore concerns the match between an ancestry and its named origin, not a county’s general international connectedness.

The gradient appears both when matched ancestry is present rather than absent and among county–origin cells with positive ancestry. The PPML estimate is positive and precise; the linear-share estimate is positive but imprecise. Positive gradients also appear in the selected ACS precision samples (Table 7). Community structure also matters. Nationally concentrated origin groups have a steeper own-county ancestry gradient, while local ancestry density is associated with connectedness across neighbouring counties (Table 10). National concentration and neighbouring density describe distinct aspects of community structure: the neighbouring-density level is positive, while its interaction with own-county ancestry is negative. H1 receives support from the national interaction; local density need not amplify the same margin.

Origin-level cultural moderators point in the same direction. The religiosity and national-attachment interactions are both positive, though neither is precisely estimated (Online Appendix Table A31). These small cross-origin samples provide suggestive evidence on the cultural characteristics associated with the stronger pooled ancestry result.

## Ancestry and measured cultural similarity

The county panel also distinguishes matched ancestry from measured cultural similarity. I construct language overlap from the 2011–2015 ACS home-language counts for residents aged five and above and the languages spoken by at least 20 percent of each origin country’s population in CEPII GeoDist (US Census Bureau 2015; Mayer and Zignago 2011).[^3] The measure sums the county shares in matching language categories and enters as $\log(1+1000x)$. It captures language overlap, whether residents speak the origin’s widely spoken languages, rather than linguistic distance between languages. The most specific comparison covers 49 origins whose entire CEPII language set maps to named ACS categories. A separate religious-composition measure combines the 2020 US Religion Census with national religious shares from Tong (2026). It measures Hellinger distance within five broad traditions (Christian, Muslim, Jewish, Hindu and Buddhist) using recorded congregational adherence in the county (Grammich et al. 2023). This conditional composition does not classify residents outside the religious census as unaffiliated. All comparisons retain current foreign-born shares, distance, county–continent and state–origin fixed effects; Online Appendix A.7 documents construction and sensitivity checks.

Matched ancestry remains predictive when these measures enter the same regression (Table 16). On identical observations, language overlap reduces the ancestry coefficient from $0.110$ to $0.100$, a fall of under a tenth. Language itself is positively associated with connectedness. Adding religion as well produces a similar reduction on the common sample, and religious distance alone leaves the ancestry coefficient virtually unchanged. All ancestry coefficients remain precise with two-way state and origin clustering. The 49-origin language sample is selected by mapping completeness and has a higher baseline coefficient than the full panel, whereas the 94-origin religion sample reproduces the headline estimate. On the broader 93-origin language mapping, the baseline matches the full panel and the reduction is somewhat larger, at about an eighth. The association also survives the current ACS language categories, PPML and the exclusion of each origin in turn. These comparisons establish additional information in ancestry, rather than its dominance over language: on the specific language sample, language adds more residual explanatory power than ancestry.

The result sharpens the role of ancestry in the paper. Counties with more residents identifying with a particular origin are more strongly connected to that homeland even after accounting for measured linguistic overlap and religious composition. Language and ancestry thus capture related but distinct aspects of migration’s social legacy. Because migration can itself sustain a home language, conditioning on present language may also remove part of cultural transmission; the remaining ancestry coefficient is a conditional association, not a causal decomposition.

## Historical settlement and present communities

The historical data connect the modern ancestry gradient to settlement more than a century earlier. On common historical support, the 1900 birthplace stock predicts modern SCI even within the preferred county–continent and state–origin effects (Table 6). Table 8 then brings current ancestry, current foreign-born shares and the 1880/1900 stocks into the same model. Current ancestry remains associated with SCI after foreign-born composition is included; the historical stocks add little further conditional information. This joint pattern fits an account in which the legacy of settlement remains visible through the communities identifying with an origin today.

The historical measures also permit two additional comparisons. First, peak-wave interactions classify origins by their reported national stock peaks, with 1920–1930 as the reference (Table 8). Origins whose stocks peaked in 1890–1910 have a gradient indistinguishable from the reference, while origins with a recent peak have a steeper gradient that falls just short of conventional significance. These aggregate classifications cover different source universes and do not distinguish individual first-, second- and later-generation descendants.

Second, the 1900 stock is a strong predictor of current ancestry in the historical-stock IV exercise. Table 8 reports the first-stage strength, the estimates and Anderson–Rubin inference. The 13 partner clusters limit precision, and settlement may affect SCI through channels outside current ancestry, so exclusion is not established. A simplified public-data push–pull recursion inspired by Burchardi et al. (2019) has essentially no first-stage relevance (Online Appendix Table A38). The historical evidence is therefore strongest as a dated settlement association and a link to the institutional formation examined below.

## Slavery’s descendants in the same design

The county panel also separates ancestry linked to recent voluntary African migration from the demographic legacy of slavery. Twelve of thirteen named African ancestries, including Nigerian, Ethiopian and Ghanaian, have positive gradients with their corresponding countries, and most survive wild-cluster inference. The generic African-American ancestry share has a different structure. Its partner coefficients align with neither the historical slave-sourcing composition of the United States, reconstructed directly from Slave Voyages, nor the composition of recent African migration (Table 9). These alignment tests have limited power, so they establish the absence of a detectable country pattern rather than the absence of all origin knowledge among descendants.

The generic African-American ancestry share strongly predicts a county’s connectedness with Africa in the aggregate. Identification thus carries information about international relationships at a continental scale as well as at the country-specific scale observed for named ancestries. The generic category combines heterogeneous origins, so its imprecise alignment cannot by itself establish a historical loss of origin information. The distinction between the two observed scales is the central finding of this comparison. A complementary result appears among long-settled residents who report an unhyphenated “American” ancestry: despite predominantly British descent, their share does not predict stronger connectedness with the United Kingdom (Table 9, Panel C). Current identification and origin-specific connectedness move together even when underlying descent remains.

## Settlement and the formation of community institutions

Evidence on social-infrastructure formation comes from the institutions migrants built during the Age of Mass Migration. European settlers founded foreign-language newspapers, national churches and ethnic associations in the communities documented by Bandiera et al. (2013) and Tabellini (2020). Fouka (2020) shows that state bans on German instruction after the First World War increased rather than erased later German identification, a reminder that assimilation pressure can produce backlash rather than a mechanically weaker identity. The full US newspaper directory and the 1926 Census of Religious Bodies make it possible to relate historical settlement to origin-specific institutions and then examine their association with present connectedness (Table 13).

Historical settlement has a clear institutional correlate: migrant stocks predict foreign-language press density and membership in ethnic churches. These dated measures show that settlement was accompanied by organisations through which language, identification and contact could be sustained. Once current ancestry is included, the historical infrastructure measures add no detectable conditional association with modern connectedness. The formation association is thus clearer than the institutions’ additional association with SCI conditional on current composition. Conditional absorption and measurement error remain possible, and the design does not identify mediation. Church specifications also rely on only seven partner clusters, for which Table 13 reports an exact Rademacher sign-pattern check. The sources contain no comparable origin-specific institutional record for descendants of US slavery, so this design cannot compare infrastructure formation across regimes.

# South Africa: Three Regimes, Direct Records

South Africa holds the paper’s three migration regimes in a single country’s history. Dutch settlement under the Dutch East India Company began in 1652; French Huguenot refugees arrived from the 1680s; British settlers landed in 1820 (Giliomee 2003). Indentured labourers from India were brought to Natal between 1860 and 1911 (Waetjen and Vahed 2014). And the Cape Colony imported tens of thousands of enslaved people from Mozambique, Madagascar, Indonesia and India until abolition in the 1830s, whose emancipation records survive (Ekama et al. 2021). Voluntary, indentured and forced migration therefore coexist in the same modern districts, observed in the same census and the same connectedness data – the within-country contrast the global analysis cannot deliver. The emancipation rolls name individual slaveholders, whose surnames identify Huguenot and 1820-settler descent, and name individual enslaved people, some with recorded origins. The tests below are built from those names.

The district-level results describe the regime pattern across 52 districts. White population shares strongly predict connectedness with Europe, but the relevant test is whether that gradient is specific to ancestral partners rather than a result of richer districts being more internationally connected. In the stacked design, the White-share gradient is substantially steeper towards Europe than towards African, Asian and Latin American placebo regions. Internet access, dwelling quality and urbanisation do not account for the differential. The Indian population share also predicts connectedness with India, consistent with an indentured community that retained a named origin and developed institutions after the end of its contracts. The direct slave-origin measure, weighted towards Mozambique, does not predict Mozambique-specific ties. Figure 5 shows the same contrast: British settlement history is visible in district ties to the United Kingdom, whereas ties to Mozambique do not follow the geography of recorded slave origins.

The value of this comparison is that all three regimes are observed inside the same national institutions and contemporary communications environment. The proxies are not commensurate, however: current population shares, surname exposures and the 2.5-percent matched subset of emancipation records measure different objects. The setting removes destination-country differences, not these proxy and support differences.

## Huguenot and British settlement: surnames and homeland ties

Surname-level records offer the most direct comparison available between descent and transmission. If descent alone preserved an origin-specific relationship, Huguenot surnames would predict connectedness with France and 1820-settler surnames would predict connectedness with Britain. On a common standardised scale, the controlled British estimate is positive and the Huguenot estimate is slightly negative (Table 11). Neither is individually precise, both equivalence tests fail, and the formal British-minus-Huguenot contrast does not reach conventional significance under either two-way clustering or the district wild bootstrap. The minimum detectable effects at 80 percent power are large relative to the estimates, so the design cannot rule out moderate effects. The language data provide historical context for the point estimates: Huguenot-heavy districts are more Afrikaans-speaking today. The Dutch East India Company declined to sustain French in church and school after 1701 and dispersed the refugees among Dutch farmers; within two generations French had faded from Cape public life (Coertzen 1988; Boucher 1981; Giliomee 2003). The Huguenots’ descendants assimilated into the Afrikaans community. In the model’s terms, $\alpha$ exceeded $d$: descent persisted while French transmission ended. The British result weakens when English language shares and proximity to Cape Town enter together, and British migration continued long after 1820. The Huguenot comparison remains the most direct evidence available: visible French heritage and well-recorded descent coexist with no detectable France-specific association. The loss of language and separate institutions is consistent with H3, but the imprecise formal contrast does not establish that transmission accounts for the British–Huguenot difference.

## The enslaved: records, bounds and institutional continuity

Table 12 documents language persistence and district correlates. Settler languages appear as named census categories, while the languages of indentured and enslaved populations do not appear as named categories. That absence is a classification fact, not a finding of zero speakers or proof of non-retention. Table 12 has language shares as outcomes and does not estimate a language–SCI relationship. The European results are stable across the documented partner sets. Origin information in the emancipation rolls is much thinner. Only 2.5 percent of individuals have a recorded foreign origin that can be matched to a district because toponymic markers mainly identify foreign-born people and omit the creole-born majority. The bounds therefore remain wide, and the corridor, county and Cape designs jointly provide the evidence on forced migration rather than the matched emancipation subset alone.

Western Cape districts are more connected to Indonesia and Malaysia than districts elsewhere in South Africa, regions associated with the Cape Muslim community. Yet their absolute-placebo ranks are unexceptional among 135 predeclared eligible partners (Table 11, Panel D). The raw differences are consistent with an institutionally preserved Asian identity, but contemporary religion, tourism and migration are unobserved and the placebo distribution provides no distinctive support for that channel. Figure 6 places these descriptive estimates beside the global corridors and US county identity results; coefficients should be compared only within each design.

# Australasian Evidence

The Australasian cases extend the analysis to organised colonial settlement, linking recorded birthplace to contemporary regional networks. New Zealand’s European settlement was strongly regional: the New Zealand Company’s Wakefield-scheme colonies from 1840, Otago founded with the Free Church of Scotland in 1848, Canterbury as an Anglican English settlement in 1850 (Ballantyne 2014; Olssen 2025). The 1881 census records the settlement pattern, and districts with larger British-born shares remain more connected to the United Kingdom 140 years later. The association is clear across districts but not within the demanding district-and-partner comparison, which has little independent variation across 29 districts. The New Zealand result therefore supports the geographic persistence documented in the larger US panel without carrying the regime comparison itself.

Australia received roughly 162,000 transported convicts between 1788 and 1868 alongside a far larger free flow (Anderson and Maxwell-Stewart 2014; Nicholas 1988; Cowley et al. 2023); South Australia, founded free by design in 1836 (Edmonds and Carey 2017), sits beside the penal colonies in the same data. The five-colony comparison contains too little variation to distinguish free from convict settlement because both flows came primarily from the same British homeland. It tests regional settlement intensity, not the loss of an origin under coercion. The full results appear in the appendix. The Chinese goldfields population would provide a separate non-European voluntary test, but China is absent from the regional SCI release.

# Economic Outcomes and Broader Implications

## Trade, investment and people versus places

Social relationships can affect bilateral economic exchange. US county ancestry directs foreign investment towards ancestral homelands (Burchardi et al. 2019), bilateral trust shapes trade and portfolio flows (Guiso et al. 2009) and colonial trade linkages weaken when the relationships supporting them dissolve (Head et al. 2010). The theory therefore motivates exploring migration-regime patterns in outcomes carried by social networks; such patterns need not match those for SCI. Trade requires contracts, complementary production and institutions in addition to a relationship, so it is further from the transmission mechanism than connectedness itself. The trade and investment exercises are exploratory, with their exposure scales and effective support stated separately.

Table 14 reports three distinct objects for bilateral trade over 1995–2014. The period-average voluntary-ancestry gradient is positive but imprecise. The PW forced-tier diagnostic is negative and very imprecise, and the labelled within-PW difference between them falls short of conventional significance. The raw Slave Voyages corridor gradient, on a different exposure scale and support, is indistinguishable from zero. No voluntary-versus-corridor contrast is formed because descendant shares and voyage counts are not a common estimand. Published bilateral investment positions also fail the predeclared minimum of 50 forced cells, 10 origins and 10 destinations in either direction, so the FDI contrast is not estimated; missing positions are not coded as zero.

Table 15 returns to the result for which the World Migration Matrix was created. Putterman and Weil (2010) show that state history carried by people predicts development better than history attached to places, and the result replicates in these data. Decomposing that ancestry adjustment by migration regime, however, requires independent origin shares within each regime. The forced tier supplies only a few composition templates for African origins whose state histories differ widely. Its regime-specific components therefore vary with the construction of the templates and are reported with bounds. The matrix reliably records the large demographic redistribution produced by migration. It does not identify detailed African origins for destinations whose shares were imputed from regional voyage patterns.

## Implications for migration and historical persistence

The county evidence gives the geography of diaspora networks a precise empirical meaning. Within a county and origin continent, ancestry predicts which foreign country has the stronger tie. Current foreign-born composition and a state’s partner relationships account for part of this pattern, but leave a substantial matched gradient. This matters for research showing that migrant networks carry investment, tourism and trade (Burchardi et al. 2019; Fourie and Santana-Gallego 2013; Bailey et al. 2021): the relevant network has a particular destination. The paper connects that specificity to historical settlement and the present communities associated with it.

The institutional findings extend this argument across time. Historical stocks predict newspapers and ethnic-church membership, and national community concentration is associated with stronger origin-matched gradients. Alongside language and folklore, these results give empirical content to the transmission framework of Bisin and Verdier (2001), Bisin and Verdier (2023) and Giuliano and Nunn (2021). The interpretation is that families and community organisations can help sustain a named homeland relationship. The conditional infrastructure estimates do not identify the size of that mechanism, but the formation evidence places institutions within the historical sequence linking settlement, community identity and present connectedness.

For research on slavery, the distinction between continental and country-specific ties adds a relational dimension to the study of coercion’s legacies. Existing work documents consequences for development, trust and kinship in origin societies (Nunn 2008; Nunn and Wantchekon 2011; Whatley 2022; Lowes and Nunn 2024). Here, African-American ancestry is associated with a broad Africa-facing network, even though its partner-specific coefficients do not align detectably with historical source countries. Coercion’s disruption of families and origin information is one historical interpretation; coarseness in the generic category is another. The empirical distinction remains useful under either account: aggregate African connectedness cannot be treated as interchangeable with ties along particular ancestral corridors. The named-ancestry and direct-record comparisons show why diaspora research benefits from observing both scales.

The provenance result has a wider implication for the deep-roots programme. Putterman and Weil’s matrix makes it possible to distinguish the history of people from the history of places; Table 15 reproduces the canonical comparison. The audit specifies the geographic resolution at which some of its cells can support that distinction. Repeated regional templates record broad demographic redistribution but supply limited independent variation in the origins of particular descendant populations. Cell-level provenance, independent source profiles and direct-record comparisons therefore belong in the construction and interpretation of ancestry-adjusted variables. The lesson applies wherever several historical observations inherit a common allocation rule.

These results also inform the response to spatial confounding in persistence research (Conley and Kelly 2025; Arroyo Abad and Maurer 2021; Voth 2021). The county design compares partners within the same locality and continent, and historical records connect that variation to dated populations. County–partner confounding can still remain, but the comparison identifies the geographic match that an explanation must account for. Combining this design with explicit source reconstruction provides a practical route from broad persistence correlations to the communities and relationships through which history remains visible.

# Conclusion

Migration leaves a geography of relationships as well as a geography of descendants. This paper shows that the match between an ancestry and a named homeland remains visible in contemporary social networks across countries and within US counties. In the preferred county comparison, a one-percentage-point ancestry share is associated with about 23 percent higher connectedness than no recorded matched ancestry, even after accounting for current foreign-born composition, county–continent orientation and state–origin relationships. The association appears on both the extensive and intensive margins, and dated settlement records connect it to migration more than a century earlier.

The cultural and institutional evidence helps explain why this specificity matters. Language and folklore align with the voluntary-ancestry gradient; nationally concentrated communities have stronger matched ties; and historical settlement predicts foreign-language newspapers and ethnic churches. Together, these findings support a community-transmission interpretation of migration’s social legacy. They bring the families, identities and organisations associated with settlement into an empirical literature on the international networks of migrants and their descendants.

The paper also distinguishes two scales of that legacy. African-American ancestry is associated with connectedness to Africa in aggregate, while historical country-specific sourcing has no detectable alignment with the partner coefficients. This distinction broadens the study of forced migration beyond the presence or absence of an ancestral bond to the geography of the bond that is observed. The ancestry-source audit makes the corresponding measurement contribution: regional voyage templates embedded in the World Migration Matrix must be distinguished from independent country-origin observations when studying the descendants of slavery.

For migration economics, the contribution is a closer connection between the history of settlement and the specific international relationships associated with it. For research on coercion and historical persistence, it is an account of why the scale and source of ancestry information shape what those relationships reveal. Migration’s enduring social legacy is found both in where descendants live and in the particular places to which their communities remain connected.

# Tables

=

*Notes:* Statistics are calculated directly from the country-pair, county-by-origin and South African district data. The county panel contains repeated county-by-origin cells; the South African panel reports one observation per district. Shares are proportions. These are source-panel summaries with variable-specific availability, before estimation exclusions. Panel B restricts to 3,197 usable counties and 107 candidate origins; foreign-born coverage is narrower. Preferred L3 estimation statistics appear in Online Appendix Table A26.

=

*Notes:* Outcome: log SCI. Columns 1–3 use the unordered full grid, ancestry $g(\max(a_{ij},a_{ji}))=\log(1+1000\max(a_{ij},a_{ji}))$, country-member fixed effects and two-way country clustering. Column 2 jointly includes the displayed similarity and trade controls; column 3 includes contemporary migrant stocks. Column 4 uses positive directed cells and $\log(a_{od})$ with origin/destination fixed effects, distance, contiguity, common language, colonial and same-empire indicators and directed migrant stocks. It repeats the voluntary slope in Table 3; its exposure scale differs from columns 1–3. A dash means omitted except for column 4, whose control coefficients are not displayed.

=

Outcome is log SCI; origin and destination fixed effects and two-way origin/destination clustering. The estimating equation includes indenture and forced regime main effects in addition to the three regime-specific slopes; origin and destination fixed effects do not absorb those cell-level indicators. Log ancestry is centred at the pooled positive-cell mean (-5.119, corresponding to ancestry 5.98e-03) before interaction, so the regime intercepts are evaluated at a common supported value. Centring does not change the slopes. Support reconciliation: 1,542 positive directed PW cells; 890 non-ambiguous cells with SCI and complete gravity controls after the larger-direction rule; fixest recursively removes 39 singleton-FE rows, leaving 851. The separate trade outcome retains 928 rows and is not a Table 3 support count. fixest 0.13.2 checks the covariance by eigendecomposition and, when needed, floors eigenvalues below 1e-12 to 1e-12 (Cameron-Gelbach-Miller repair); the raw-covariance audit found no displayed Table 3 cell requiring repair. The member-overlap equality p-value allows dependence between every pair of rows sharing a country. The regime-label shuffle is a heuristic sensitivity statistic, not randomisation inference. Indenture has six prepared cells and is descriptive. Forced and voyage-predicted rows remain construction-circular diagnostics.

| African origin     | PW (all four) |   Haiti | Jamaica |    Cuba | Trinidad |
|:-------------------|--------------:|--------:|--------:|--------:|---------:|
| AGO                |          14.5 |    42.3 |    14.7 |    15.9 |     10.8 |
| BEN                |           6.2 |    22.1 |    10.7 |    10.4 |      1.8 |
| CIV                |           1.3 |     0.0 |     0.0 |     0.0 |      0.0 |
| CMR                |           7.5 |     0.0 |     0.0 |     0.0 |      0.0 |
| COD                |           3.2 |     0.0 |     0.0 |     0.0 |      0.0 |
| COG                |           4.4 |     6.8 |     2.0 |    14.0 |      6.9 |
| CPV                |           0.0 |     0.0 |     0.0 |     1.0 |      0.0 |
| GAB                |           8.3 |     0.0 |     0.0 |     0.0 |      0.0 |
| GHA                |          15.1 |     4.5 |    30.9 |     4.0 |      8.5 |
| GIN                |           1.5 |     0.0 |     0.0 |     0.0 |      0.0 |
| GMB                |           1.0 |     0.4 |     1.6 |     0.3 |      1.1 |
| GNB                |           1.5 |     0.2 |     0.1 |     0.5 |      0.0 |
| GNQ                |           1.6 |     0.0 |     0.0 |     0.0 |      0.0 |
| LBR                |           3.0 |     1.2 |     4.1 |     7.8 |      3.0 |
| MDG                |           0.7 |     0.0 |     0.0 |     0.0 |      0.0 |
| MOZ                |           1.1 |     3.6 |     0.2 |    10.7 |      0.0 |
| NGA                |          16.7 |     7.9 |    31.8 |    19.8 |     62.1 |
| SEN                |           2.4 |     6.6 |     0.5 |     2.0 |      2.3 |
| SLE                |           3.0 |     3.5 |     3.3 |     3.6 |      3.4 |
| STP                |           3.9 |     0.0 |     0.1 |    10.1 |      0.0 |
| TGO                |           2.7 |     1.0 |     0.0 |     0.0 |      0.0 |
| TZA                |           0.4 |     0.0 |     0.0 |     0.0 |      0.0 |
| Mapped arrivals    |             – | 611,404 | 744,336 | 263,409 |   18,110 |
| Unmapped origins   |             – |  85,885 | 235,878 | 504,367 |    6,588 |
| Unmapped share (%) |             – |    12.3 |    24.0 |    65.7 |     26.7 |

Shared PW template and destination-specific slave-trade origins

Composition entries are percentages. The PW column is the identical normalised African-ancestry template for Haiti, Jamaica, Cuba and Trinidad and Tobago. The four destination columns are each African origin’s share of mapped cross-border trans-Atlantic disembarkations; each sums to 100 percent before rounding. Origins use ISO3 codes. Unmapped-origin mass is separately reported and is not allocated across these origins. Its share uses raw destination mass as denominator. Across the complete source, 6,514,569 of 9,195,825 positive recorded disembarkations map to distinct country endpoints; the residual 29.2 percent comprises unmapped endpoints and same-country exclusions. Only the trans-Atlantic voyage source and its corresponding crosswalk enter these compositions.

=

Outcomes are signed so higher values indicate greater similarity and standardised on their estimation samples. All models include origin and destination fixed effects, gravity, bilateral migrant stocks, same-empire controls, regime main effects, and two-way origin/destination clustered standard errors. FST-1500 is the deep-relatedness confounder check. The contemporary ancestry-weighted FST row covers 91.1% of the 851-row headline support and passes the predeclared 50 percent rule, but is itself constructed by weighting bilateral genetic distance with contemporary ancestry composition; it is therefore a demographic-composition benchmark, not independent evidence that physical migration operated symmetrically across regimes. Indenture remains in the regressions but is omitted because its six-cell support is descriptive only. Forced PW slopes remain non-identifiable as origin-specific evidence because of the voyage-derived regional allocation construction.

| Fixed effects | Clusters | Regressor | Estimate (SE) | $p$ | N |
|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |
| State + partner | County + partner | Distance | -1.076 (0.280) | \<0.001 | 134,058 |
| State + partner | County + partner | Log ancestry count | 0.234 (0.010) | \<0.001 | 134,058 |
| State + partner | County + partner | Log foreign-born count | 0.285 (0.013) | \<0.001 | 77,571 |
| County + partner | County + partner | Distance | -1.136 (0.304) | \<0.001 | 134,056 |
| County + partner | County + partner | Log ancestry count | 0.189 (0.015) | \<0.001 | 134,056 |
| County + partner | County + partner | Log foreign-born count | 0.253 (0.017) | \<0.001 | 77,525 |
|  |  |  |  |  |  |
| L1 | County + partner | Ancestry | 0.190 (0.028) | \<0.001 | 303,715 |
| L1 | County + partner | Foreign-born | 0.408 (0.056) | \<0.001 | 303,715 |
| L1 | State + partner | Ancestry | 0.190 (0.031) | \<0.001 | 303,715 |
| L1 | State + partner | Foreign-born | 0.408 (0.060) | \<0.001 | 303,715 |
| L2 | County + partner | Ancestry | 0.116 (0.021) | \<0.001 | 303,620 |
| L2 | County + partner | Foreign-born | 0.402 (0.046) | \<0.001 | 303,620 |
| L2 | State + partner | Ancestry | 0.116 (0.023) | \<0.001 | 303,620 |
| L2 | State + partner | Foreign-born | 0.402 (0.050) | \<0.001 | 303,620 |
| L3 | County + partner | Ancestry | 0.086 (0.017) | \<0.001 | 300,424 |
| L3 | County + partner | Foreign-born | 0.326 (0.038) | \<0.001 | 300,424 |
| L3 | State + partner | Ancestry | 0.086 (0.018) | \<0.001 | 300,424 |
| L3 | State + partner | Foreign-born | 0.326 (0.042) | \<0.001 | 300,424 |
|  |  |  |  |  |  |
| L3 common historical sample | County + partner | g(current ancestry) | 0.076 (0.015) | \<0.001 | 53,086 |
| L3 common historical sample | State + partner | g(current ancestry) | 0.076 (0.017) | \<0.001 | 53,086 |
| L3 common historical sample | County + partner | g(HistStock1900) | 0.041 (0.012) | 0.003 | 53,086 |
| L3 common historical sample | State + partner | g(HistStock1900) | 0.041 (0.014) | 0.008 | 53,086 |

US county panel: benchmark and fixed-effect ladder

Outcome: log SCI. Panel A follows the logged-count benchmark; the distance row contains distance only, ancestry rows add ancestry and foreign-born rows add foreign-born counts instead of ancestry. Panel B controls for distance and current foreign-born shares. L1: county + partner effects; L2: county + state-by-origin effects; L3: county-by-origin-continent + state-by-origin effects. Shares use $g(x)=\log(1+1000x)$. Panel C replaces current ancestry with the 1900 stock on common support while retaining current foreign-born and distance controls; it is not IV. The preferred L3 sample has 94 origins after fixed-effect singleton removal.

| Specification | Ancestry term | Estimate (SE) | $p$ | N |
|:---|:---|:---|:---|:---|
| Extensive / intensive | Any ancestry | 0.104 (0.026) | \<0.001 | 300,424 |
| Extensive / intensive | Centred log ancestry | 0.031 (0.008) | \<0.001 | 300,424 |
| Linear shares | Ancestry share | 0.360 (0.316) | 0.257 | 300,424 |
| Positive cells | Log ancestry | 0.054 (0.007) | \<0.001 | 119,895 |
| PPML | $g$(ancestry) | 0.220 (0.024) | \<0.001 | 300,424 |
| MOE below estimate | $g$(ancestry) | 0.174 (0.023) | \<0.001 | 64,738 |
| MOE below half estimate | $g$(ancestry) | 0.236 (0.029) | \<0.001 | 33,268 |
| Population at least 20,000 | $g$(ancestry) | 0.129 (0.020) | \<0.001 | 176,438 |

US county ancestry margins and precision screens

All models use county-by-origin-continent and state-by-origin fixed effects, distance and matched foreign-born controls, with county/partner clustering. Coefficients have their own exposure units; $g(x)=\log(1+1000x)$. OLS uses log SCI; PPML uses SCI levels. N is post-estimation support. The input contains 303,715 cells; 300,424 remain in the unscreened L3 estimates (3,197 counties, 95 origins). Both relative-MOE screens select on the estimated ancestry count. Their input/final counts are 67,366/64,738 (MOE below estimate) and 35,999/33,268 (MOE below half estimate). The population screen has 178,410/176,438 cells. Composite MOEs ignore covariance across categories.

| Specification | Term | Estimate (SE) | $p$ | First-stage F |
|:---|:---|:---|:---|:---|
|  |  |  |  |  |
| Current ancestry | Current ancestry | 0.151 (0.082) | 0.089 | – |
| Add current foreign-born | Current ancestry | 0.092 (0.031) | 0.011 | – |
| Add current foreign-born | Current foreign-born | 0.281 (0.092) | 0.010 | – |
| Add 1880 stock | Current ancestry | 0.092 (0.031) | 0.012 | – |
| Add 1880 stock | Current foreign-born | 0.281 (0.093) | 0.010 | – |
| Add 1880 stock | 1880 stock | 0.013 (0.011) | 0.266 | – |
| Add 1900 stock | Current ancestry | 0.090 (0.032) | 0.016 | – |
| Add 1900 stock | Current foreign-born | 0.281 (0.093) | 0.011 | – |
| Add 1900 stock | 1880 stock | 0.007 (0.009) | 0.436 | – |
| Add 1900 stock | 1900 stock | 0.010 (0.013) | 0.477 | – |
|  |  |  |  |  |
| 1920–1930 reference | Current ancestry | 0.060 (0.024) | 0.026 | – |
| Wave model | Current foreign-born | 0.261 (0.080) | 0.007 | – |
| Wave model | 1880 stock | 0.005 (0.009) | 0.548 | – |
| Wave model | 1900 stock | 0.020 (0.012) | 0.110 | – |
| Wave model | Log distance | -0.306 (0.115) | 0.021 | – |
| Wave model | 1890–1910 interaction | -0.027 (0.043) | 0.535 | – |
| Wave model | 2022 interaction | 0.099 (0.048) | 0.064 | – |
|  |  |  |  |  |
| 1880 stock | Current ancestry, IV | 0.239 (0.131) | 0.094 | 7.936 |
| 1900 stock | Current ancestry, IV | 0.157 (0.058) | 0.019 | 29.762 |
| Both stocks | Current ancestry, IV | 0.148 (0.051) | 0.013 | 20.222 |

Current composition, historical stocks and migration waves

All rows use 31,772 observations, 2,444 counties and 13 origins; county and state-by-origin fixed effects; county/partner clustering; and distance. Shares enter as $g(x)=\log(1+1000x)$. Peak waves classify national reported stocks, not individual generations; changing census universes limit comparisons. First-stage F is the excluded-instrument clustered Wald statistic divided by rank. For the 1900 instrument, the asymptotic clustered Anderson–Rubin 95 percent set is \[0.035, 0.277\], with $p(\beta=0)=0.016$, from inversion over \[-5,5\]. Thirteen partner clusters and an unverified exclusion restriction prevent a causal reading.

| Test / origin | Estimate (SE) | Analytic $p$ | Shuffle / wild $p$ | N |
|:---|:---|:---|:---|:---|
|  |  |  |  |  |
| Recent African migrant composition | -0.354 (0.304) | 0.245 | 0.270 | 13 |
| Historical slave-source composition | 0.111 (0.304) | 0.715 | 0.743 | 13 |
|  |  |  |  |  |
| Cabo Verde | 0.681 (0.800) | 0.399 | 0.574 | 3,196 |
| Ethiopia | 1.016 (0.225) | \<0.001 | 0.001 | 3,196 |
| Ghana | 0.474 (0.161) | 0.005 | 0.003 | 3,196 |
| Kenya | 0.438 (0.145) | 0.004 | 0.012 | 3,196 |
| Liberia | 0.281 (0.257) | 0.278 | 0.272 | 3,196 |
| Nigeria | 0.284 (0.037) | \<0.001 | 0.001 | 3,196 |
| Senegal | 1.439 (0.732) | 0.055 | 0.056 | 3,196 |
| Sierra Leone | 1.168 (0.506) | 0.025 | 0.023 | 3,196 |
| Somalia | 1.351 (0.462) | 0.005 | 0.012 | 3,196 |
| South Africa | 0.193 (0.070) | 0.008 | 0.011 | 3,196 |
| Sudan | 1.297 (0.231) | \<0.001 | 0.001 | 3,196 |
| Uganda | -0.013 (0.207) | 0.950 | 0.944 | 3,196 |
| Zimbabwe | 1.109 (0.444) | 0.016 | 0.025 | 3,196 |
|  |  |  |  |  |
| American share | -0.023 (0.032) | 0.481 | – | 3,143 |
| Add British ancestry | -0.082 (0.025) | 0.002 | – | 3,143 |
| Add British foreign-born | -0.061 (0.022) | 0.007 | – | 3,143 |
| Full log specification | -0.062 (0.021) | 0.006 | – | 3,143 |
| Full transformed-share specification | -0.100 (0.030) | 0.002 | – | 3,143 |
|  |  |  |  |  |
| Aggregate Africa SCI | 0.295 (0.028) | \<0.001 | – | 3,196 |

Identity alignment and origin-specific connectedness

Panel A standardises outcome and both alignment regressors to unit SD. MDEs are 80 percent-power two-sided 5 percent tests; TOST uses a transparent +/-0.2 SD margin. The Panel A ancestry-label shuffle is heuristic, while Panel B uses state-cluster Rademacher wild p-values. Neither Panel A coefficient is equivalent within that margin unless explicitly indicated in the machine output. Panel D aggregates SCI over the 13 SSA partners by county (mean or sum), then uses state fixed effects and population control with state clustering. County fixed effects are unidentified after aggregation because both outcome and generic African share vary only by county. Panel A has 13 origins, MDE 0.852 SD for both slopes and fails equivalence within $\pm0.2$ SD. Panel C uses the ACS American-ancestry category with UK SCI as outcome; all rows use state effects and state-clustered inference. The first four rows include log population; the final transformed-share specification omits it. The final specification uses $g(x)=\log(1+1000x)$ for ancestry and foreign-born shares; the preceding rows use log specifications. The full model includes British ancestry, British foreign-born share and county-to-UK distance.

| Regressor                                | Estimate (SE)  | $p$   | N       |
|:-----------------------------------------|:---------------|:--------|:--------|
|                                          |                |         |         |
| Ancestry                                 | 0.297 (0.047)  | \<0.001 | 303,715 |
| Foreign-born                             | 0.321 (0.060)  | \<0.001 | 303,715 |
| Ancestry $\times$ national HHI         | 0.200 (0.066)  | 0.003   | 303,715 |
|                                          |                |         |         |
| Ancestry                                 | 0.137 (0.021)  | \<0.001 | 302,955 |
| Neighbouring density                     | 0.393 (0.038)  | \<0.001 | 302,955 |
| Ancestry $\times$ neighbouring density | -0.061 (0.012) | \<0.001 | 302,955 |

National concentration and neighbouring co-ethnic density

*Notes:* HHI is the sum across counties of squared county shares in an origin’s mapped ancestry responses. Both panels include county and partner fixed effects, matched foreign-born share and distance. HHI specifications use partner-clustered standard errors; local-density specifications use two-way county/partner clustering. National concentration strengthens the own-county ancestry gradient, while local neighbouring density has a positive level and a negative interaction. These are distinct margins and should not be collapsed into a single concentration claim. The ten-origin leave-out results appear in the online appendix.

| Exposure / design | Estimate (SE) | Analytic $p$ | Wild / shuffle $p$ | N |
|:---|:---|:---|:---|:---|
|  |  |  |  |  |
| British settler share $\to$ UK | 0.142 (0.084) | 0.133 | 0.137 | 14 |
| Huguenot share $\to$ France | -0.034 (0.047) | 0.498 | 0.554 | 14 |
|  |  |  |  |  |
| 40 partners: British–UK | 0.014 (0.020) | 0.502 | – | 560 |
| 40 partners: Huguenot–France | -0.101 (0.029) | 0.004 | – | 560 |
| 14 partners: British–UK | -0.018 (0.017) | 0.306 | 0.633 | 196 |
| 14 partners: Huguenot–France | -0.112 (0.051) | 0.047 | 0.067 | 196 |
| 11 partners: British–UK | -0.020 (0.022) | 0.381 | – | 154 |
| 11 partners: Huguenot–France | -0.112 (0.065) | 0.115 | – | 154 |
|  |  |  |  |  |
| British minus Huguenot | 0.094 (0.056) | 0.118 | 0.193 | 196 |
|  |  |  |  |  |
| W. Cape $\to$ ID | 0.276 (0.079) | 0.001 | – | 52 |
| W. Cape $\to$ MY | 0.524 (0.110) | \<0.001 | – | 52 |

South Africa: surname comparisons and Cape Muslim placebo

Panel A standardises both surname exposures across the same 14 Cape districts and controls for pct white, log population, urban share, log distance to Cape Town, and English share. The equivalence margin was fixed at one half the absolute standardised British baseline coefficient (0.071); MDEs are for two-sided 5 percent tests with 80 percent power, and the IQR-shift checks are archived in the machine output. The 999 surname-share shuffles remain heuristic rather than design-based randomisation inference. Panel B displays two-way district/partner CRVE. Each focal interaction varies only for one partner, so partner-level dependence cannot be made to disappear; district Rademacher wild-bootstrap p-values (999 draws, fixed seeds) are shown only for the current-14 specification. Panel C tests the British-Huguenot difference on the common per-SD scale and bootstraps over districts. Panel D’s predeclared placebo universe contains all South African district-SCI partners with CEPII population above one million, excluding ID/MY and documented Cape ancestral links. Rank p-values use the absolute placebo distribution and are Holm-adjusted across the two targets. The placebo remains descriptive because contemporary religion, tourism, and migration are unobserved. Panel A fails equivalence for both slopes (maximum TOST $p=0.802$, 0.215; MDE 0.234, 0.132). Panel D rank $p$ values are 0.713 (Indonesia) and 0.449 (Malaysia); both Holm-adjusted values are 0.897.

=

*Notes:* District-level associations use HC1 standard errors and are descriptive. The 2022 classification names no Indian or slave-origin language category; this is a classification-level finding, not a claim of zero speakers. Afrikaans alignment with Huguenot-owner share is consistent with assimilation into Afrikaans rather than continued France-specific transmission.

| Institution | Regressor / outcome | Estimate (SE) | CRVE $p$ | Wild $p$ | N / origins |
|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |
| Combined index | 1880 stock (separate) | 1.452 (0.142) | 0.002 | – | 9,775 / 4 |
| Combined index | 1880 stock (joint) | 1.098 (0.144) | 0.005 | – | 9,711 / 4 |
| Combined index | 1900 stock (separate) | 1.070 (0.247) | 0.003 | – | 22,071 / 8 |
| Combined index | 1900 stock (joint) | 0.550 (0.156) | 0.039 | – | 9,711 / 4 |
| Combined index | SCI: institution coefficient | 0.002 (0.005) | 0.739 | 0.814 | 19,312 / 7 |
| Church members | SCI: institution coefficient | 0.007 (0.007) | 0.358 | 0.395 | 19,312 / 7 |
| Church members | 1880 stock (separate) | 0.997 (0.053) | \<0.001 | – | 9,775 / 4 |
| Church members | 1880 stock (joint) | 0.664 (0.077) | 0.003 | – | 9,711 / 4 |
| Church members | 1900 stock (separate) | 0.956 (0.198) | 0.002 | – | 22,071 / 8 |
| Church members | 1900 stock (joint) | 0.511 (0.142) | 0.037 | – | 9,711 / 4 |
| Newspaper years | 1880 stock (separate) | 0.212 (0.099) | 0.064 | – | 22,140 / 9 |
| Newspaper years | 1880 stock (joint) | 0.135 (0.089) | 0.168 | – | 21,996 / 9 |
| Newspaper years | 1900 stock (separate) | 0.157 (0.049) | 0.007 | – | 41,910 / 15 |
| Newspaper years | 1900 stock (joint) | 0.125 (0.019) | \<0.001 | – | 21,996 / 9 |
| Newspaper years | SCI: institution coefficient | -0.001 (0.011) | 0.907 | – | 36,322 / 13 |
|  |  |  |  |  |  |
| Newspaper years | Joint stock Wald test | 46.583 | \<0.001 | – | 21,996 / 9 |
| Church members | Joint stock Wald test | 428.084 | \<0.001 | – | 9,711 / 4 |
| Combined index | Joint stock Wald test | 101.217 | \<0.001 | – | 9,711 / 4 |

Historical settlement, ethnic institutions and connectedness

Press is measured by 1880–1930 paper-years. The ARDA file measures ethnic-church members, not congregations; the combined index is a press-plus-membership analogue. Arrow 1 relates historical settlement to measured institution formation. Arrow 2 estimates the conditional association between infrastructure and modern SCI after current ancestry, foreign-born composition, historical stock, distance, and county and state-by-origin fixed effects; its nulls are compatible with conditional absorption, common dependence, or measurement error and are not mediation estimates. CRVE is two-way county/partner. Church and combined models have only four to eight partner clusters (Arrow 2 has seven), so inference is fragile. For the two Arrow 2 church rows, Partner wild p enumerates all $2^7$ Rademacher sign patterns over partner clusters. The invalid ARDA value -8 is missing, and generic denominations are excluded.

| Exposure / FDI tier       | Estimate (SE)  | Two-sided $p$ | N      |
|:--------------------------|:---------------|:----------------|:-------|
|                           |                |                 |        |
| Voluntary ancestry        | 0.060 (0.044)  | 0.173           | 928    |
| Forced PW template        | -0.509 (0.346) | 0.142           | 928    |
| Voluntary minus forced PW | 0.569 (0.345)  | 0.100           | 928    |
| Raw slave-trade corridor  | 0.026 (0.316)  | 0.935           | 117    |
|                           |                |                 |        |
| Voluntary ancestry        | 0.060 (0.039)  | 0.122           | 928    |
| Forced PW template        | -0.509 (0.341) | 0.136           | 928    |
| Voluntary minus forced PW | 0.569 (0.345)  | 0.099           | 928    |
| Raw slave-trade corridor  | 0.026 (0.220)  | 0.906           | 117    |
|                           |                |                 |        |
| Voluntary ancestry        | 0.049 (0.039)  | 0.206           | 18,267 |
| Forced PW template        | -0.535 (0.315) | 0.089           | 18,267 |
| Voluntary minus forced PW | 0.584 (0.319)  | 0.067           | 18,267 |
|                           |                |                 |        |
| inward: voluntary         | –              | –               | 643    |
| inward: forced            | –              | –               | 35     |
| inward: ambiguous         | –              | –               | 198    |
| inward: indenture         | –              | –               | 3      |
| outward: voluntary        | –              | –               | 621    |
| outward: forced           | –              | –               | 26     |
| outward: ambiguous        | –              | –               | 62     |
| outward: indenture        | –              | –               | 9      |

Exploratory trade estimates and FDI support

Panels A–C estimate PPML trade models for 1995–2014. Period-average models use origin and destination effects and gravity controls; annual models use exporter-year and importer-year effects. $p$ values are normal-reference, two-sided. PW slopes use log ancestry shares; the raw corridor uses log(1 + mapped disembarkations) on forced-tier support. They are different exposures, so no voluntary-versus-corridor difference is formed. The PW sample has 931 prepared dyads and 928 retained period-average observations; annual estimation has 931 dyads and 18,267 observations. The corridor sample has 117 dyads (13 origins, 14 destinations). Perfect-fit observations are removed. FDI counts use latest published 2019–2024 positions: inward forced support is 35 cells, 13 origins, six destinations; outward is 26 cells, five origins, 15 destinations. Neither meets the threshold of 50 cells, ten origins and ten destinations; missing or confidential values are not zero. Forced PW coefficients inherit the template caveat.

| Outcome / history | History / voluntary | Forced history | Forced mass | N |
|:---|:---|:---|:---|:---|
|  |  |  |  |  |
| Place history | 0.677 (0.423) | – | – | 131 |
| Ancestry-adjusted history | 1.299 (0.438) | – | – | 131 |
|  |  |  |  |  |
| Log GDP: state history | 1.302 (0.444) | 0.810 (7.148) | -0.133 (3.385) | 131 |
| Log GDP: agriculture | 0.131 (0.070) | 0.639 (0.386) | -2.447 (1.885) | 158 |
| Rule of law: state history | 0.516 (0.307) | 14.274 (8.205) | -5.881 (3.938) | 128 |
| Rule of law: agriculture | -0.069 (0.052) | 0.635 (0.304) | -2.985 (1.555) | 155 |
|  |  |  |  |  |
| Log GDP: state history | 1.195 (0.438) | 7.244 (2.165) | -2.493 (1.812) | 131 |
| Log GDP: agriculture | 0.124 (0.066) | 0.695 (0.137) | -2.508 (1.034) | 158 |
| Rule of law: state history | 0.437 (0.301) | 5.969 (1.899) | -2.479 (1.538) | 128 |
| Rule of law: agriculture | -0.066 (0.050) | 0.454 (0.123) | -2.196 (0.876) | 155 |

People versus places: history and regime components

For each destination, a regime mass is the sum across origins of the regime weight times the ancestry share. A regime history component is the same sum after additionally multiplying by origin history; voluntary weights equal one minus forced weights. Core-forced cells receive forced weight one, core-voluntary and diagonal cells receive zero, indenture receives one half, and ambiguous cells receive zero or one under the labelled bounds. Components are raw contributions to the ancestry-row total rather than within-regime averages; forced ancestry mass enters the decomposition separately. Origin histories missing in a cell enter the canonical builder as zero, while the state-history estimation sample restricts missing ancestry mass to at most one percent. The script asserts at tolerance 0.000001 that voluntary plus forced mass equals the PW ancestry-row sum and that the two history components equal canonical ancestry-adjusted history for both measures and both ambiguity bounds; realised errors are archived in the machine audit. Regime decompositions remain descriptive, and forced PW components are composition-sensitive rather than origin-specific persistence evidence. All regressions include continent fixed effects and use heteroskedasticity-robust standard errors. State history is the source index; agricultural history is measured in thousands of years. GDP is in logs and rule of law in the source index units. Panel A reports a single history regressor; decomposition rows jointly include both history contributions and forced ancestry mass.

=

Outcome: log SCI (2021). Each adjacent pair uses identical post-fixed-effect observations. All columns include current foreign-born share, log distance, county–continent and state–origin fixed effects. Standard errors in parentheses allow two-way clustering by state and origin. Ancestry, foreign-born share and language overlap enter as $\log(1+1000x)$. All ancestry coefficients have $p<0.001$. Relative to the matched baseline and computed from unrounded estimates, language reduces the ancestry coefficient by 8.7 percent (columns 1–2), language and religion together by 9.6 percent (columns 5–6) and language on the broader 93-origin mapping by 12.3 percent (Online Appendix A.7).

Language overlap uses named 2011–2015 ACS home-language categories and origins whose entire CEPII widely spoken language set is mapped.

Religion is Hellinger distance within five broad traditions, excluding counties with positive selected congregation counts but missing adherent counts; see Online Appendix A.7 for construction and sensitivity checks.

# Figures

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
Bilateral log SCI: (a) United States, (b) Papua New Guinea, (c) New Zealand, (d) Nigeria, (e) South Africa and (f) Uzbekistan. Common binned scale; focal countries are outlined; other white areas indicate missing data.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
Country-pair distributions of (a) log SCI and (b) transformed ancestry; (c) log SCI and (d) positive ancestry by region pair. Ancestry is $\log(1+1000x)$; panel (b) uses a log count scale.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
Voluntary and forced ancestry gradients in standardised similarity, with same-empire controls and a pre-1500 genetic benchmark. Whiskers show 95 percent confidence intervals. Forced estimates inherit the composition-template caveat in Table 4.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
South African districts: (a) 1820-British owner-surname share; (b) log SCI with the UK; (c) Mozambique’s share of matched slave-origin records; (d) log SCI with Mozambique. Scales differ; grey indicates missing values; hatching marks fewer than 20 matched foreign-origin records.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
(a) Cape matched-partner, (b) global and (c) US county estimates. Filled markers and solid whiskers show estimates and 95 percent confidence intervals; the open marker and dotted whisker show the median and range of 13 matched-origin estimates. Scales differ; compare within panels.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_v2.pdf]*
Average bilateral trade, 1995–2014: filled circles show voluntary ancestry; open triangles the forced PW template. Both exposures are log PW shares. Whiskers show 95 percent normal-reference intervals with two-way origin/destination clustering. For the template caveat, raw-corridor estimates and FDI support, see Table 14.

# Data availability

The full analysis code and a documented, linked list of every data source are available at <https://github.com/johanfourieza/research/tree/main/2026_uprooted>. The primary data are publicly available third-party datasets, including Meta’s Social Connectedness Index, the Putterman–Weil World Migration Matrix, the CEPII databases, the Slave Voyages database, the American Community Survey, IPUMS NHGIS (Schroeder et al. 2026), the Library of Congress US Newspaper Directory, the 1926 Census of Religious Bodies, IMF CDIS and national census sources for New Zealand, Australia and South Africa. Two restricted datasets – the Cape Colony farm boundaries and the Natal Indian indentured records – are available from the author on request.

# References

Acemoglu, Daron, and Alexander Wolitzky. 2011. “The Economics of Labor Coercion.” *Econometrica* 79 (2): 555–600.

Anderson, Clare, and Hamish Maxwell-Stewart. 2014. “Convict Labour and the Western Empires, 1415–1954.” In *The Routledge History of Western Empires*, edited by Robert Aldrich and Kirsten McKenzie. Routledge.

Arroyo Abad, Leticia, and Noel Maurer. 2021. “History Never Really Says Goodbye: A Critical Review of the Persistence Literature.” *Journal of Historical Political Economy* 1: 31–68.

Australian Bureau of Statistics, Australian Data Archive, Len Smith, Tim Rowse, and Stuart Hungerford. 2019. *Historical and Colonial Census Data Archive (HCCDA)*. Version V6. ADA Dataverse. <https://doi.org/10.26193/MP6WRS>.

Bailey, Michael, Ruiqing Cao, Theresa Kuchler, Johannes Stroebel, and Arlene Wong. 2018. “Social Connectedness: Measurement, Determinants, and Effects.” *Journal of Economic Perspectives* 32 (3): 259–80.

Bailey, Michael, Abhinav Gupta, Sebastian Hillenbrand, Theresa Kuchler, Robert Richmond, and Johannes Stroebel. 2021. “International Trade and Social Connectedness.” *Journal of International Economics* 129: 103418.

Ballantyne, Tony. 2014. “The Theory and Practice of Empire-Building: Edward Gibbon Wakefield and ‘Systematic Colonisation’.” In *The Routledge History of Western Empires*, edited by Robert Aldrich and Kirsten McKenzie. Routledge.

Bandiera, Oriana, Imran Rasul, and Martina Viarengo. 2013. “The Making of Modern America: Migratory Flows in the Age of Mass Migration.” *Journal of Development Economics* 102: 23–47.

Bisin, Alberto, and Thierry Verdier. 2001. “The Economics of Cultural Transmission and the Dynamics of Preferences.” *Journal of Economic Theory* 97 (2): 298–319.

Bisin, Alberto, and Thierry Verdier. 2023. “Advances in the Economic Theory of Cultural Transmission.” *Annual Review of Economics* 15: 63–89.

Blumenstock, Joshua E., Guanghua Chi, and Xu Tan. 2025. “Migration and the Value of Social Networks.” *Review of Economic Studies* 92 (1): 97–128.

Boucher, Maurice. 1981. *French Speakers at the Cape: The European Background*. University of South Africa.

Burchardi, Konrad B., Thomas Chaney, and Tarek A. Hassan. 2019. “Migrants, Ancestors, and Foreign Investments.” *Review of Economic Studies* 86 (4): 1448–86.

Cameron, A. Colin, and Douglas L. Miller. 2015. “A Practitioner’s Guide to Cluster-Robust Inference.” *Journal of Human Resources* 50 (2): 317–72.

Cavalli-Sforza, Luigi Luca, and Marcus W. Feldman. 1981. *Cultural Transmission and Evolution: A Quantitative Approach*. Princeton University Press.

Coertzen, Pieter. 1988. *The Huguenots of South Africa, 1688–1988*. Tafelberg.

Conley, Timothy G., and Morgan Kelly. 2025. “The Standard Errors of Persistence.” *Journal of International Economics* 153: 104027.

Cowley, Trudy, Lucy Frost, Kris Inwood, et al. 2023. “Reconstructing a Longitudinal Dataset for Tasmania.” In *Sowing: The Construction of Historical Longitudinal Population Databases*, edited by Kees Mandemakers, George Alter, Hélène Vézina, and Paul Puschmann. Radboud University Press.

Edmonds, Penelope, and Jane Carey. 2017. “Australian Settler Colonialism over the Long Nineteenth Century.” In *The Routledge Handbook of the History of Settler Colonialism*, edited by Edward Cavanagh and Lorenzo Veracini. Routledge.

Egger, Peter H., and Filip Tarlea. 2015. “Multi-Way Clustering Estimation of Standard Errors in Gravity Models.” *Economics Letters* 134: 144–47.

Ekama, Kate, Johan Fourie, Hans Heese, and Lisa-Cheree Martin. 2021. “When Cape Slavery Ended: Introducing a New Slave Emancipation Dataset.” *Explorations in Economic History* 81: 101390.

Fouka, Vasiliki. 2020. “Backlash: The Unintended Effects of Language Prohibition in U.S. Schools After World War I.” *Review of Economic Studies* 87 (1): 204–39. <https://doi.org/10.1093/restud/rdz024>.

Fouquin, Michel, and Jules Hugot. 2016. *Two Centuries of Bilateral Trade and Gravity Data: 1827–2014*. {CEPII} Working Paper No. Nos. 2016-14. CEPII.

Fourie, Johan. 2022. “The Settlers of South Africa: Economic Forces of the Expanding Frontier.” In *Migration in Africa: Shifting Patterns of Mobility from the 19th to the 21st Century*, edited by Michiel de Haas and Ewout Frankema. Routledge.

Fourie, Johan, and Maria Santana-Gallego. 2013. “Ethnic Reunion and Cultural Affinity.” *Tourism Management* 36: 411–20.

Giliomee, Hermann. 2003. *The Afrikaners: Biography of a People*. Hurst & Company.

Giuliano, Paola, and Nathan Nunn. 2021. “Understanding Cultural Persistence and Change.” *Review of Economic Studies* 88 (4): 1541–81.

Grammich, Clifford A., Erica Dollhopf, Mary Gautier, et al. 2023. *U.s. Religion Census: Religious Congregations and Membership Study, 2020 (County File)*. Data distributed by the Association of Religion Data Archives. <https://doi.org/10.17605/OSF.IO/ET2A5>.

Guiso, Luigi, Paola Sapienza, and Luigi Zingales. 2009. “Cultural Biases in Economic Exchange?” *Quarterly Journal of Economics* 124 (3): 1095–131.

Head, Keith, and Thierry Mayer. 2014. “Gravity Equations: Workhorse, Toolkit, and Cookbook.” *Handbook of International Economics* 4: 131–95.

Head, Keith, Thierry Mayer, and John Ries. 2010. “The Erosion of Colonial Trade Linkages After Independence.” *Journal of International Economics* 81 (1): 1–14.

Kwon, Ohyun, Jangsu Yoon, and Yoto V. Yotov. 2026. “A Generalized Poisson-Pseudo Maximum Likelihood Estimator.” *Journal of Business & Economic Statistics* 44 (2): 560–73. <https://doi.org/10.1080/07350015.2025.2544190>.

Larch, Mario, Serge Shikher, and Yoto V. Yotov. 2025. “Estimating Gravity Equations: Theory Implications, Econometric Developments, and Practical Recommendations.” *Review of International Economics* 33 (5): 1066–92.

Lowes, Sara, and Nathan Nunn. 2024. “The Slave Trade and the Origins of Matrilineal Kinship.” *Philosophical Transactions of the Royal Society B* 379 (1897): 20230032.

Manning, Willard G., and John Mullahy. 2001. “Estimating Log Models: To Transform or Not to Transform?” *Journal of Health Economics* 20 (4): 461–94.

Mayer, Thierry, and Soledad Zignago. 2011. *Notes on CEPII’s Distances Measures: The GeoDist Database*. Nos. 2011-25. CEPII. <https://www2.cepii.fr/PDF_PUB/wp/2011/wp2011-25.pdf>.

Michalopoulos, Stelios, and Melanie Meng Xue. 2021. “Folklore.” *Quarterly Journal of Economics* 136 (4): 1993–2046.

Nicholas, Stephen, ed. 1988. *Convict Workers: Reinterpreting Australia’s Past*. Cambridge University Press.

Nunn, Nathan. 2008. “The Long-Term Effects of Africa’s Slave Trades.” *Quarterly Journal of Economics* 123 (1): 139–76.

Nunn, Nathan, and Leonard Wantchekon. 2011. “The Slave Trade and the Origins of Mistrust in Africa.” *American Economic Review* 101 (7): 3221–52.

Obradovich, Nick, Omer Ozak, Ignacio Martin, et al. 2022. “Expanding the Measurement of Culture with a Sample of Two Billion Humans.” *Journal of the Royal Society Interface* 19: 20220085.

Olssen, Erik. 2025. *The Origins of an Experimental Society: New Zealand, 1769–1860*. Auckland University Press.

Park, Rolla Edward. 1966. “Estimation with Heteroscedastic Error Terms.” *Econometrica* 34 (4): 888. <https://doi.org/10.2307/1910108>.

Pellegrino, Bruno, Enrico Spolaore, and Romain Wacziarg. 2025. “Barriers to Global Capital Allocation.” *The Quarterly Journal of Economics* 140 (4): 3067–131. <https://doi.org/10.1093/qje/qjaf031>.

Pfaffermayr, Michael. 2023. “Cross-Sectional Gravity Models, PPML Estimation, and the Bias Correction of the Two-Way Cluster-Robust Standard Errors.” *Oxford Bulletin of Economics and Statistics* 85 (5): 1111–34.

Putterman, Louis, and David N. Weil. 2010. “Post-1500 Population Flows and the Long-Run Determinants of Economic Growth and Inequality.” *Quarterly Journal of Economics* 125 (4): 1627–82.

Santos Silva, João M. C., and Silvana Tenreyro. 2006. “The Log of Gravity.” *Review of Economics and Statistics* 88 (4): 641–58.

Schroeder, Jonathan, David Van Riper, Steven Manson, et al. 2026. *IPUMS National Historical Geographic Information System: Version 21.0 \[Dataset\]*. IPUMS.

Sequeira, Sandra, Nathan Nunn, and Nancy Qian. 2020. “Immigrants and the Making of America.” *Review of Economic Studies* 87 (1): 382–419.

SlaveVoyages Consortium. 2024. *Slave Voyages*. [Https://www.slavevoyages.org/](https://www.slavevoyages.org/).

Spolaore, Enrico, and Romain Wacziarg. 2009. “The Diffusion of Development.” *Quarterly Journal of Economics* 124 (2): 469–529.

Spolaore, Enrico, and Romain Wacziarg. 2013. “How Deep Are the Roots of Economic Development?” *Journal of Economic Literature* 51 (2): 325–69.

Spolaore, Enrico, and Romain Wacziarg. 2018. “Ancestry and Development: New Evidence.” *Journal of Applied Econometrics* 33 (5): 748–62.

Statistics South Africa. 2024. *South African Census 2022, 10% Sample \[Dataset\]. Version 1*. Pretoria: Statistics South Africa \[producer\]; Cape Town: DataFirst \[distributor\]. <https://doi.org/10.25828/efbb-k295>.

Tabellini, Marco. 2020. “Gifts of the Immigrants, Woes of the Natives: Lessons from the Age of Mass Migration.” *Review of Economic Studies* 87 (1): 454–86.

Tong, Yunping. 2026. *Religious Diversity Around the World*. Pew Research Center. <https://www.pewresearch.org/religion/2026/02/12/religious-diversity-around-the-world/>.

United Nations Department of Economic and Social Affairs. 2024. *International Migrant Stock 2024*. <https://www.un.org/development/desa/pd/content/international-migrant-stock>.

US Census Bureau. 2015. *American Community Survey 5-Year Estimates: Table B16001, Language Spoken at Home by Ability to Speak English for the Population 5 Years and over*. 2011–2015 county estimates. <https://api.census.gov/data/2015/acs/acs5/groups/B16001.html>.

US Census Bureau. 2016. *Note for Language Spoken at Home from the 2016 American Community Survey*. <https://www.census.gov/content/dam/Census/programs-surveys/acs/tech-doc/user-notes/2016_Language_User_Note.pdf>.

US Census Bureau. 2022. *American Community Survey 2018–2022 5-Year Estimates, Table B04006: People Reporting Ancestry*. [Https://data.census.gov](https://data.census.gov).

Voth, Hans-Joachim. 2021. “Persistence – Myth and Mystery.” In *The Handbook of Historical Economics*, edited by Alberto Bisin and Giovanni Federico. Elsevier.

Waetjen, Thembisa, and Goolam Vahed. 2014. “Passages of Ink: Decoding the Natal Indentured Records into the Digital Age.” *Kronos* 40 (1): 45–73.

Whatley, Warren. 2022. “How the International Slave Trades Underdeveloped Africa.” *Journal of Economic History* 82 (2): 403–41.

Wright, Gavin. 2022. “Slavery and the Rise of the Nineteenth-Century American Economy.” *Journal of Economic Perspectives* 36 (2): 123–48.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: I thank Etienne le Rossignol, Michael Muthukrishna, Nathan Nunn and Melanie Xue for discussions, and the editor and two anonymous referees for thoughtful comments on a previous version of the article. This paper was prepared with the assistance of generative artificial intelligence: Anthropic’s Claude Fable and OpenAI’s Codex Sol and Codex Astra assisted with code construction, analysis checks, model formalisation, reference auditing and manuscript preparation. I have reviewed and verified all code, results and claims, and I alone am responsible for the paper, its arguments and any remaining errors. Cite this paper as: Fourie, Johan. 2026. “Uprooted: Migration, Coercion, and the Roots of Social Connectedness.” Working Paper, Department of Economics, Stellenbosch University.

[^3]: Detailed B16001 estimates ceased to be available for counties with the 2016 ACS release (US Census Bureau 2016). The 2018–2022 C16001 grouped categories provide a current-vintage sensitivity check.
