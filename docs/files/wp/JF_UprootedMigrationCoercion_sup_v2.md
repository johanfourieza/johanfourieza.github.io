---
author:
- Johan Fourie[^1]
bibliography: ../references_r10.bib
reference-section-title: References
title: |
  Online Appendix to:\
  Uprooted: Migration, Coercion, and the Roots of Social Connectedness[^2]
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_UprootedMigrationCoercion_sup_v2.pdf.


This appendix follows the order in which the main paper invokes supplementary material. Country-level directed regressions use origin and destination fixed effects and two-way origin/destination clustering unless a table says otherwise. County regressions use the fixed effects and county/partner clustering stated in their notes. Small historical samples use heteroskedasticity-robust inference with explicitly labelled wild-bootstrap or heuristic shuffles where stated. Construction rules, model support and inference are documented below.

# Data sources and construction

## Core sources

The 2021 Social Connectedness Index (SCI) measures the relative probability of a Facebook friendship between two locations. The country release contains 168 countries and 14,028 positive undirected pairs; the county-to-country release is a balanced source panel of 3,204 counties by 178 partner countries. The Putterman and Weil (2010) World Migration Matrix v1.1 records, for every destination, the share of its year-2000 population descended from each origin since 1500. The analysis uses its 1,542 positive off-diagonal directed cells.

The country controls are CEPII geodesic distance, contiguity, common official language and colonial relationships; directed UN DESA migrant stocks; contemporary weighted and pre-1500 $F_{ST}$; linguistic, religious, WVS cultural and folklore similarity; TRADHIST bilateral trade; IMF CDIS/DIP investment positions; and mapped Trans-Atlantic and intra-American Slave Voyages disembarkations. Missing or confidential investment positions remain missing, and published zero positions remain zero.

The US county panel combines the complete ACS 2018–2022 five-year ancestry and foreign-born universes (B04006, B02015, B03001 and B05006), county population (B01003), 2022 county centroids and capital distances, NHGIS birthplace stocks, the full Library of Congress newspaper directory and the 1926 Census of Religious Bodies. ACS ancestry is self-reported and B04006 permits multiple responses; all reported masses are therefore category responses, not unique people. China and Iran are absent from the county SCI partner universe and cannot be estimated.

The South African district data come from Census 2022. The Cape analysis uses the 1834 Slave Emancipation Dataset and 5,503 circa-1850 farm polygons; owner surnames are linked to Huguenot and 1820-settler dictionaries. New Zealand uses 1881 birthplace tabulations, aggregated from 65 boroughs to 29 modern districts and 13 regions. Australia uses colony-level 1901 birthplaces and transportation totals.

## Migration-regime taxonomy

Every positive directed PW cell receives exactly one tier. Core forced comprises Sub-Saharan African origins into Americas destinations with positive mapped Slave Voyages exposure, plus specified Indian-Ocean slave corridors into South Africa. Indenture comprises predeclared India and China contract-labour corridors. Mixed and unmapped cases are ambiguous. Residual positive cells are core voluntary; Great Britain/Ireland to Australia remains voluntary but carries a penal flag.

| Tier | Operational rule | Cells | Ancestry mass | SV-positive |
|:---|:---|:---|:---|:---|
| *Directed-cell migration-regime taxonomy (continued)* |  |  |  |  |
| Tier | Operational rule | Cells | Ancestry mass | SV-positive |
| *Continued on next page* |  |  |  |  |
| core_forced | SSA-to-Americas with positive mapped Slave Voyages exposure | 134 | 2.868 | 134 |
| core_forced | documented Indian-Ocean slave corridor into South Africa | 1 | 0.004 | 0 |
| indenture | predeclared indenture corridor | 9 | 2.134 | 0 |
| ambiguous | SSA-to-Americas without mapped Slave Voyages exposure | 411 | 2.198 | 0 |
| ambiguous | Chinese migration to Indonesia combined coerced/contract and voluntary channels | 1 | 0.020 | 0 |
| ambiguous | Chinese migration to Malaya combined credit-ticket/contract and voluntary channels | 1 | 0.260 | 0 |
| ambiguous | Chinese migration to Singapore combined contract and voluntary channels | 1 | 0.770 | 0 |
| ambiguous | India-Sri Lanka movement combined plantation labour and longer-run regional mobility | 1 | 0.050 | 0 |
| ambiguous | Indian migration to Malaya combined indenture/contract and voluntary channels | 1 | 0.075 | 0 |
| ambiguous | Indian migration to Singapore combined contract and voluntary channels | 1 | 0.060 | 0 |
| core_voluntary | residual core-voluntary category | 979 | 36.633 | 10 |
| core_voluntary | core voluntary; penal sensitivity flag because free settlement dominated | 2 | 0.715 | 0 |
| *Notes:* Rules are reproduced from p1_regime_classification.csv. Each positive directed PW ancestry cell receives exactly one tier. Indenture is descriptive; ambiguous cells enter reassignment bounds. |  |  |  |  |

Directed-cell migration-regime taxonomy

## Modern ancestry crosswalk and excluded mass

The authoritative modern crosswalk contains 317 ACS category codes. Exact and composite mappings yield 112 country origins, of which 107 occur in the SCI. The five ancestry-mapped origins absent from SCI are Bermuda, China, Cuba, Iran and Syria. Exact/composite mappings capture 84.4% of non-overlapping ancestry-response mass; excluded non-structural categories account for 8.7%. Structural subtotal rows are never counted in the denominator.

| Tier       | Categories | Distinct ISO2 | Response mass |
|:-----------|:-----------|:--------------|:--------------|
|            |            |               |               |
| Tier       | Categories | Distinct ISO2 | Response mass |
| exact      |            |               | –             |
| composite  |            |               | –             |
| excluded   |            | –             | ,950,262      |
| special    |            | –             | –             |
| structural |            | –             | ,077,602      |
|            |            |               |               |

Modern ACS ancestry crosswalk summary

## Bilateral distance provenance

The linguistic, religious and cultural files are the 2024-labelled source files distributed with Pellegrino et al. (2025) through <https://www.geopoliticaldistance.org/>. Cultural distance measures expected disagreement across World Values Survey answers. For each directed country pair, the analysis retains its latest available wave, then averages the two directions to obtain an unordered-pair measure. It uses the raw distance, not the supplied standardised-logit series; the fingerprint outcomes are subsequently standardised on their estimation support. Linguistic distance uses the population-weighted language-tree measure and religious distance uses population-weighted religious affiliations in 2000. These bilateral data differ from the county language and religious-composition measures in Section A.7.

## Final historical birthplace crosswalk

The historical crosswalk is conservative: no imperial, regional or multi-country label is probabilistically divided. England, Wales, Scotland and unspecified Great Britain map to GB; Bohemia to CZ; British America and Newfoundland to CA; historical German labels to DE; Holland to NL; and partition-era Polish categories to PL. Habsburg Austria through 1910, imperial/USSR Russia, Ottoman Turkey, Czechoslovakia, Yugoslavia, joint Scandinavian categories and regional residuals are excluded. Post-Habsburg Austria maps to AT and republican Turkey in 1930 to TR. Pre-1921 “Ireland” is an all-island category mapped to IE, which slightly contaminates the GB/IE distinction. The table shows all 264 final rows.

| Year | Code | Historical category | ISO2 | Tier | Exclusion reason | Judgement note |
|:---|:---|:---|:---|:---|:---|:---|
| *Final historical birthplace-to-ISO2 crosswalk (continued)* |  |  |  |  |  |  |
| Year | Code | Historical category | ISO2 | Tier | Exclusion reason | Judgement note |
| *Continued on next page* |  |  |  |  |  |  |
| ,870 | ALF051 | Foreign-born: Africa |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,870 | ALF052 | Foreign-born: Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,870 | ALF053 | Foreign-born: Australia | AU | exact |  | direct modern-country successor |
| 1,870 | ALF054 | Foreign-born: Austria |  | excluded | Austria (Habsburg) is not splittable to modern states | Excluded by director ruling |
| 1,870 | ALF055 | Foreign-born: Belgium | BE | exact |  | direct modern-country successor |
| 1,870 | ALF056 | Foreign-born: Bohemia | CZ | composite |  | Judgement: Bohemia assigned to CZ as the principal modern successor |
| 1,870 | ALF057 | Foreign-born: British America | CA | composite |  | Judgement: British America assigned to CA |
| 1,870 | ALF058 | Foreign-born: China | CN | exact |  | direct modern-country successor |
| 1,870 | ALF059 | Foreign-born: Cuba | CU | exact |  | direct modern-country successor |
| 1,870 | ALF060 | Foreign-born: Denmark | DK | exact |  | direct modern-country successor |
| 1,870 | ALF061 | Foreign-born: England and Wales | GB | composite |  | Judgement: England and Wales assigned to GB composite |
| 1,870 | ALF062 | Foreign-born: France | FR | exact |  | direct modern-country successor |
| 1,870 | ALF063 | Foreign-born: Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,870 | ALF064 | Foreign-born: Great Britain | GB | composite |  | Judgement: unspecified Great Britain assigned to GB |
| 1,870 | ALF065 | Foreign-born: Holland | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,870 | ALF066 | Foreign-born: Hungary | HU | exact |  | direct modern-country successor |
| 1,870 | ALF067 | Foreign-born: Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,870 | ALF068 | Foreign-born: Italy | IT | exact |  | direct modern-country successor |
| 1,870 | ALF069 | Foreign-born: Mexico | MX | exact |  | direct modern-country successor |
| 1,870 | ALF070 | Foreign-born: Poland | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,870 | ALF071 | Foreign-born: Portugal | PT | exact |  | direct modern-country successor |
| 1,870 | ALF072 | Foreign-born: Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,870 | ALF073 | Foreign-born: Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,870 | ALF074 | Foreign-born: Spain | ES | exact |  | direct modern-country successor |
| 1,870 | ALF075 | Foreign-born: Sweden and Norway |  | excluded | multi-country category is unsplittable | excluded |
| 1,870 | ALF076 | Foreign-born: Switzerland | CH | exact |  | direct modern-country successor |
| 1,870 | ALF077 | Foreign-born: West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,880 | AP3052 | Foreign-born: Africa |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,880 | AP3053 | Foreign-born: The Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,880 | AP3054 | Foreign-born: Austria |  | excluded | Austria (Habsburg) is not splittable to modern states | Excluded by director ruling |
| 1,880 | AP3055 | Foreign-born: Bohemia | CZ | composite |  | Judgement: Bohemia assigned to CZ as the principal modern successor |
| 1,880 | AP3056 | Foreign-born: British America | CA | composite |  | Judgement: British America assigned to CA |
| 1,880 | AP3057 | Foreign-born: Central America |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,880 | AP3058 | Foreign-born: China | CN | exact |  | direct modern-country successor |
| 1,880 | AP3059 | Foreign-born: Cuba | CU | exact |  | direct modern-country successor |
| 1,880 | AP3060 | Foreign-born: Denmark | DK | exact |  | direct modern-country successor |
| 1,880 | AP3061 | Foreign-born: England and Wales | GB | composite |  | Judgement: England and Wales assigned to GB composite |
| 1,880 | AP3062 | Foreign-born: France | FR | exact |  | direct modern-country successor |
| 1,880 | AP3063 | Foreign-born: German Empire | DE | composite |  | Judgement: German Empire assigned to DE composite |
| 1,880 | AP3064 | Foreign-born: Great Britain | GB | composite |  | Judgement: unspecified Great Britain assigned to GB |
| 1,880 | AP3065 | Foreign-born: Holland | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,880 | AP3066 | Foreign-born: Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,880 | AP3067 | Foreign-born: Italy | IT | exact |  | direct modern-country successor |
| 1,880 | AP3068 | Foreign-born: Mexico | MX | exact |  | direct modern-country successor |
| 1,880 | AP3069 | Foreign-born: Poland | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,880 | AP3070 | Foreign-born: Portugal | PT | exact |  | direct modern-country successor |
| 1,880 | AP3071 | Foreign-born: Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,880 | AP3072 | Foreign-born: Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,880 | AP3073 | Foreign-born: Spain | ES | exact |  | direct modern-country successor |
| 1,880 | AP3074 | Foreign-born: Sweden and Norway |  | excluded | multi-country category is unsplittable | excluded |
| 1,880 | AP3075 | Foreign-born: Switzerland | CH | exact |  | direct modern-country successor |
| 1,880 | AP3076 | Foreign-born: West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL001 | Africa (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL002 | Asia (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL003 | Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,890 | AVL004 | Australia | AU | exact |  | direct modern-country successor |
| 1,890 | AVL005 | Austria |  | excluded | Austria (Habsburg) is not splittable to modern states | Excluded by director ruling |
| 1,890 | AVL006 | Belgium | BE | exact |  | direct modern-country successor |
| 1,890 | AVL007 | Bohemia | CZ | composite |  | Judgement: Bohemia assigned to CZ as the principal modern successor |
| 1,890 | AVL008 | Canada and Newfoundland | CA | composite |  | Judgement: both components lie in modern CA |
| 1,890 | AVL009 | Central America (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL010 | China | CN | exact |  | direct modern-country successor |
| 1,890 | AVL011 | Cuba and the West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL012 | Denmark | DK | exact |  | direct modern-country successor |
| 1,890 | AVL013 | England | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,890 | AVL014 | Europe |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL015 | France | FR | exact |  | direct modern-country successor |
| 1,890 | AVL016 | Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,890 | AVL017 | Greece | GR | exact |  | direct modern-country successor |
| 1,890 | AVL018 | Holland | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,890 | AVL019 | Hungary | HU | exact |  | direct modern-country successor |
| 1,890 | AVL020 | India | IN | exact |  | direct modern-country successor |
| 1,890 | AVL021 | Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,890 | AVL022 | Italy | IT | exact |  | direct modern-country successor |
| 1,890 | AVL023 | Japan | JP | exact |  | direct modern-country successor |
| 1,890 | AVL024 | Luxemburg | LU | exact |  | direct modern-country successor |
| 1,890 | AVL025 | Mexico | MX | exact |  | direct modern-country successor |
| 1,890 | AVL026 | Norway | NO | exact |  | direct modern-country successor |
| 1,890 | AVL027 | Norway and Denmark |  | excluded | multi-country category is unsplittable | excluded |
| 1,890 | AVL028 | Pacific Islands |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL029 | Poland | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,890 | AVL030 | Portugal | PT | exact |  | direct modern-country successor |
| 1,890 | AVL031 | Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,890 | AVL032 | Sandwich Islands |  | excluded | modern domestic territory; no foreign-country partner | excluded |
| 1,890 | AVL033 | Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,890 | AVL034 | South America (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,890 | AVL035 | Spain | ES | exact |  | direct modern-country successor |
| 1,890 | AVL036 | Sweden | SE | exact |  | direct modern-country successor |
| 1,890 | AVL037 | Switzerland | CH | exact |  | direct modern-country successor |
| 1,890 | AVL038 | Turkey |  | excluded | Ottoman-era category is not splittable to modern states | excluded |
| 1,890 | AVL039 | Wales | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,890 | AVL040 | Born at sea |  | excluded | residual/non-country category | excluded |
| 1,890 | AVL041 | Born in other countries |  | excluded | residual/non-country category | excluded |
| 1,900 | AYZ001 | Asia (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ002 | Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,900 | AYZ003 | Australia | AU | exact |  | direct modern-country successor |
| 1,900 | AYZ004 | Austria |  | excluded | Austria (Habsburg) is not splittable to modern states | Excluded by director ruling |
| 1,900 | AYZ005 | Belgium | BE | exact |  | direct modern-country successor |
| 1,900 | AYZ006 | Bohemia | CZ | composite |  | Judgement: Bohemia assigned to CZ as the principal modern successor |
| 1,900 | AYZ007 | Canada (English) | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,900 | AYZ008 | Canada (French) | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,900 | AYZ009 | Central America (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ010 | China | CN | exact |  | direct modern-country successor |
| 1,900 | AYZ011 | Cuba | CU | exact |  | direct modern-country successor |
| 1,900 | AYZ012 | Denmark | DK | exact |  | direct modern-country successor |
| 1,900 | AYZ013 | England | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,900 | AYZ014 | Europe (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ015 | Finland | FI | exact |  | direct modern-country successor |
| 1,900 | AYZ016 | France | FR | exact |  | direct modern-country successor |
| 1,900 | AYZ017 | Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,900 | AYZ018 | Greece | GR | exact |  | direct modern-country successor |
| 1,900 | AYZ019 | Holland | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,900 | AYZ020 | Hungary | HU | exact |  | direct modern-country successor |
| 1,900 | AYZ021 | Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,900 | AYZ022 | Italy | IT | exact |  | direct modern-country successor |
| 1,900 | AYZ023 | Japan | JP | exact |  | direct modern-country successor |
| 1,900 | AYZ024 | Luxembourg | LU | exact |  | direct modern-country successor |
| 1,900 | AYZ025 | Mexico | MX | exact |  | direct modern-country successor |
| 1,900 | AYZ026 | Norway | NO | exact |  | direct modern-country successor |
| 1,900 | AYZ027 | Norway and Denmark |  | excluded | multi-country category is unsplittable | excluded |
| 1,900 | AYZ028 | Pacific Islands |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ029 | Poland (not otherwise specified) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ030 | Poland (Austrian) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ031 | Poland (German) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ032 | Poland (other) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ033 | Poland (Russian) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ034 | Poland (unknown) | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,900 | AYZ035 | Portugal | PT | exact |  | direct modern-country successor |
| 1,900 | AYZ036 | Romania | RO | exact |  | direct modern-country successor |
| 1,900 | AYZ037 | Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,900 | AYZ038 | Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,900 | AYZ039 | South America (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ040 | Spain | ES | exact |  | direct modern-country successor |
| 1,900 | AYZ041 | Sweden | SE | exact |  | direct modern-country successor |
| 1,900 | AYZ042 | Switzerland | CH | exact |  | direct modern-country successor |
| 1,900 | AYZ043 | Turkey |  | excluded | Ottoman-era category is not splittable to modern states | excluded |
| 1,900 | AYZ044 | Wales | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,900 | AYZ045 | West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,900 | AYZ046 | Born at sea |  | excluded | residual/non-country category | excluded |
| 1,900 | AYZ047 | Born in other countries |  | excluded | residual/non-country category | excluded |
| 1,900 | AYZ048 | Asia (except China) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,910 | A4P001 | Africa (country unspecified) |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,910 | A4P002 | Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,910 | A4P003 | Australia | AU | exact |  | direct modern-country successor |
| 1,910 | A4P004 | Austria |  | excluded | Austria (Habsburg) is not splittable to modern states | Excluded by director ruling |
| 1,910 | A4P005 | Belgium | BE | exact |  | direct modern-country successor |
| 1,910 | A4P006 | Bulgaria | BG | exact |  | direct modern-country successor |
| 1,910 | A4P007 | Canada | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,910 | A4P008 | Canada (French) | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,910 | A4P009 | Canada (other) | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,910 | A4P010 | Central America |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,910 | A4P011 | Cuba | CU | exact |  | direct modern-country successor |
| 1,910 | A4P012 | Cuba and the Other West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,910 | A4P013 | Denmark | DK | exact |  | direct modern-country successor |
| 1,910 | A4P014 | England | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,910 | A4P015 | Finland | FI | exact |  | direct modern-country successor |
| 1,910 | A4P016 | France | FR | exact |  | direct modern-country successor |
| 1,910 | A4P017 | Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,910 | A4P018 | Greece | GR | exact |  | direct modern-country successor |
| 1,910 | A4P019 | Holland | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,910 | A4P020 | Hungary | HU | exact |  | direct modern-country successor |
| 1,910 | A4P021 | Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,910 | A4P022 | Italy | IT | exact |  | direct modern-country successor |
| 1,910 | A4P023 | Mexico | MX | exact |  | direct modern-country successor |
| 1,910 | A4P024 | Montenegro | ME | exact |  | direct modern-country successor |
| 1,910 | A4P025 | Newfoundland | CA | composite |  | Judgement: Newfoundland assigned to modern CA |
| 1,910 | A4P026 | Norway | NO | exact |  | direct modern-country successor |
| 1,910 | A4P027 | Portugal | PT | exact |  | direct modern-country successor |
| 1,910 | A4P028 | Rumania | RO | exact |  | direct modern-country successor |
| 1,910 | A4P029 | Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,910 | A4P030 | Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,910 | A4P031 | Serbia | RS | exact |  | direct modern-country successor |
| 1,910 | A4P032 | Spain | ES | exact |  | direct modern-country successor |
| 1,910 | A4P033 | Sweden | SE | exact |  | direct modern-country successor |
| 1,910 | A4P034 | Switzerland | CH | exact |  | direct modern-country successor |
| 1,910 | A4P035 | Turkey |  | excluded | Ottoman-era category is not splittable to modern states | excluded |
| 1,910 | A4P036 | Asian Turkey |  | excluded | Ottoman-era category is not splittable to modern states | excluded |
| 1,910 | A4P037 | European Turkey |  | excluded | Ottoman-era category is not splittable to modern states | excluded |
| 1,910 | A4P038 | Wales | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,910 | A4P039 | West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,910 | A4P040 | Other foreign countries |  | excluded | residual/non-country category | excluded |
| 1,920 | A74001 | Albania | AL | exact |  | direct modern-country successor |
| 1,920 | A74002 | Armenia | AM | exact |  | direct modern-country successor |
| 1,920 | A74003 | Atlantic Islands |  | excluded | Atlantic Islands is geographically unsplittable | excluded |
| 1,920 | A74004 | Australia | AU | exact |  | direct modern-country successor |
| 1,920 | A74005 | Austria | AT | exact |  | post-Habsburg Austria assigned to AT |
| 1,920 | A74006 | Belgium | BE | exact |  | direct modern-country successor |
| 1,920 | A74007 | Bulgaria | BG | exact |  | direct modern-country successor |
| 1,920 | A74008 | Canada | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,920 | A74009 | Central America |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,920 | A74010 | Cuba | CU | exact |  | direct modern-country successor |
| 1,920 | A74011 | Czechoslovakia |  | excluded | Czechoslovakia is not split between CZ and SK | excluded |
| 1,920 | A74012 | Denmark | DK | exact |  | direct modern-country successor |
| 1,920 | A74013 | England | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,920 | A74014 | Finland | FI | exact |  | direct modern-country successor |
| 1,920 | A74015 | France | FR | exact |  | direct modern-country successor |
| 1,920 | A74016 | Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,920 | A74017 | Greece | GR | exact |  | direct modern-country successor |
| 1,920 | A74018 | Holland and the Netherlands | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,920 | A74019 | Hungary | HU | exact |  | direct modern-country successor |
| 1,920 | A74020 | Ireland | IE | exact |  | Pre-1921 Ireland is an all-island category mapped to IE; this slightly contaminates IE/GB separation. |
| 1,920 | A74021 | Italy | IT | exact |  | direct modern-country successor |
| 1,920 | A74022 | Lithuania | LT | exact |  | direct modern-country successor |
| 1,920 | A74023 | Luxemburg | LU | exact |  | direct modern-country successor |
| 1,920 | A74024 | Mexico | MX | exact |  | direct modern-country successor |
| 1,920 | A74025 | Newfoundland | CA | composite |  | Judgement: Newfoundland assigned to modern CA |
| 1,920 | A74026 | Norway | NO | exact |  | direct modern-country successor |
| 1,920 | A74027 | Pacific Islands |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,920 | A74028 | Poland | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,920 | A74029 | Portugal | PT | exact |  | direct modern-country successor |
| 1,920 | A74030 | Rumania | RO | exact |  | direct modern-country successor |
| 1,920 | A74031 | Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,920 | A74032 | Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,920 | A74033 | South America |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,920 | A74034 | Spain | ES | exact |  | direct modern-country successor |
| 1,920 | A74035 | Sweden | SE | exact |  | direct modern-country successor |
| 1,920 | A74036 | Switzerland | CH | exact |  | direct modern-country successor |
| 1,920 | A74037 | Syria | SY | exact |  | direct modern-country successor |
| 1,920 | A74038 | Wales | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,920 | A74039 | West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,920 | A74040 | Yugoslavia |  | excluded | Yugoslavia is not splittable to modern successor states | excluded |
| 1,920 | A74041 | Other countries |  | excluded | residual/non-country category | excluded |
| 1,930 | BD4001 | Armenia | AM | exact |  | direct modern-country successor |
| 1,930 | BD4002 | Australia | AU | exact |  | direct modern-country successor |
| 1,930 | BD4003 | Austria | AT | exact |  | post-Habsburg Austria assigned to AT |
| 1,930 | BD4004 | The Azores | PT | composite |  | Judgement: Azores assigned to PT |
| 1,930 | BD4005 | Belgium | BE | exact |  | direct modern-country successor |
| 1,930 | BD4006 | Bulgaria | BG | exact |  | direct modern-country successor |
| 1,930 | BD4007 | Canada | CA | composite |  | Judgement: historical label assigned to modern CA |
| 1,930 | BD4008 | Central and South America |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,930 | BD4009 | Cuba | CU | exact |  | direct modern-country successor |
| 1,930 | BD4010 | Czechoslovakia |  | excluded | Czechoslovakia is not split between CZ and SK | excluded |
| 1,930 | BD4011 | Denmark | DK | exact |  | direct modern-country successor |
| 1,930 | BD4012 | England | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,930 | BD4013 | Finland | FI | exact |  | direct modern-country successor |
| 1,930 | BD4014 | France | FR | exact |  | direct modern-country successor |
| 1,930 | BD4015 | Germany | DE | composite |  | Judgement: historical label assigned to modern DE |
| 1,930 | BD4016 | Greece | GR | exact |  | direct modern-country successor |
| 1,930 | BD4017 | Holland and The Netherlands | NL | composite |  | Judgement: historical label assigned to modern NL |
| 1,930 | BD4018 | Hungary | HU | exact |  | direct modern-country successor |
| 1,930 | BD4019 | Irish Free State | IE | composite |  | Judgement: Irish Free State assigned to IE |
| 1,930 | BD4020 | Italy | IT | exact |  | direct modern-country successor |
| 1,930 | BD4021 | Latvia | LV | exact |  | direct modern-country successor |
| 1,930 | BD4022 | Lithuania | LT | exact |  | direct modern-country successor |
| 1,930 | BD4023 | Luxembourg | LU | exact |  | direct modern-country successor |
| 1,930 | BD4024 | Mexico | MX | exact |  | direct modern-country successor |
| 1,930 | BD4025 | Newfoundland | CA | composite |  | Judgement: Newfoundland assigned to modern CA |
| 1,930 | BD4026 | Northern Ireland | GB | composite |  | Judgement: Northern Ireland assigned to GB |
| 1,930 | BD4027 | Norway | NO | exact |  | direct modern-country successor |
| 1,930 | BD4028 | Palestine and Syria |  | excluded | Palestine and Syria is an unsplittable multi-territory category | excluded |
| 1,930 | BD4029 | Poland | PL | composite |  | Judgement: partition-era Polish categories aggregated to PL |
| 1,930 | BD4030 | Portugal | PT | exact |  | direct modern-country successor |
| 1,930 | BD4031 | Rumania | RO | exact |  | direct modern-country successor |
| 1,930 | BD4032 | Russia |  | excluded | Russia (Empire/USSR-era category) is not splittable to modern states | excluded |
| 1,930 | BD4033 | Scotland | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,930 | BD4034 | Spain | ES | exact |  | direct modern-country successor |
| 1,930 | BD4035 | Sweden | SE | exact |  | direct modern-country successor |
| 1,930 | BD4036 | Switzerland | CH | exact |  | direct modern-country successor |
| 1,930 | BD4037 | Turkey | TR | exact |  | republican Turkey assigned to TR |
| 1,930 | BD4038 | Wales | GB | composite |  | Judgement: historical label assigned to modern GB |
| 1,930 | BD4039 | West Indies |  | excluded | regional category has no unambiguous country assignment | excluded |
| 1,930 | BD4040 | Yugoslavia |  | excluded | Yugoslavia is not splittable to modern successor states | excluded |
| 1,930 | BD4041 | Other countries |  | excluded | residual/non-country category | excluded |
| 1,930 | BD4042 | Iceland | IS | exact |  | direct modern-country successor |
| *Notes:* All 264 rows are shown. Composite and exclusion rules are documented in this crosswalk; no excluded historical category is probabilistically split. Pre-1921 Ireland is an all-island category assigned to IE and is therefore slightly impure for the GB/IE distinction. |  |  |  |  |  |  |

Final historical birthplace-to-ISO2 crosswalk

## Newspaper and denomination maps

Newspaper title-years are the intersection of each title’s active interval with 1880–1930; a missing start or end date never generates invented exposure. French is flagged for French-Canada ambiguity. Yiddish, Spanish and Arabic are retained as special aggregates rather than assigned to one country.

| Language | Origin | Status | Ambiguity note |
|:---|:---|:---|:---|
| *Newspaper-language mapping (continued)* |  |  |  |
| Language | Origin | Status | Ambiguity note |
| *Continued on next page* |  |  |  |
| German | DE | mapped | German-language press mapped to Germany |
| Polish | PL | mapped | Polish-language press mapped to Poland |
| Italian | IT | mapped | Italian-language press mapped to Italy |
| Swedish | SE | mapped | Swedish-language press mapped to Sweden |
| Norwegian | NO | mapped | Norwegian-language press mapped to Norway |
| Danish | DK | mapped | Danish-language press mapped to Denmark |
| Czech | CZ | mapped | Czech-language press mapped to Czechia |
| Yiddish | YIDDISH | special_separate | Multi-origin Jewish diaspora; not assigned to one partner |
| Greek | GR | mapped | Greek-language press mapped to Greece |
| Hungarian | HU | mapped | Hungarian-language press mapped to Hungary |
| Finnish | FI | mapped | Finnish-language press mapped to Finland |
| Portuguese | PT | mapped | Portuguese-language press mapped to Portugal |
| Dutch | NL | mapped | Dutch-language press mapped to Netherlands |
| French | FR | mapped_flagged | France primary mapping; French Canada is an important ambiguity |
| Spanish | SPANISH | special_separate | Multi-origin language; reported separately |
| Chinese | CN | mapped | Chinese-language press mapped to China |
| Japanese | JP | mapped | Japanese-language press mapped to Japan |
| Russian | RU | mapped | Russian-language press mapped to Russia |
| Ukrainian | UA | mapped | Ukrainian-language press mapped to Ukraine |
| Slovak | SK | mapped | Slovak-language press mapped to Slovakia |
| Croatian | HR | mapped | Croatian-language press mapped to Croatia |
| Serbian | RS | mapped | Serbian-language press mapped to Serbia |
| Lithuanian | LT | mapped | Lithuanian-language press mapped to Lithuania |
| Slovenian | SI | mapped | Slovenian-language press mapped to Slovenia |
| Welsh | GB | mapped | Welsh-language press mapped to United Kingdom |
| Arabic | ARABIC | special_separate | Multi-origin language; reported separately |
| *Notes:* French is retained with a French-Canada ambiguity flag. Yiddish, Spanish and Arabic are reported as aggregated languages rather than assigned to one partner country. |  |  |  |

Newspaper-language mapping

The 1926 religious-body file measures *members*, not congregations. Only high-specificity national bodies are retained; generic denominations are excluded.

| Code | Denomination | Origin | Included | Mapping basis |
|:---|:---|:---|:---|:---|
| *Ethnic-denomination mapping (continued)* |  |  |  |  |
| Code | Denomination | Origin | Included | Mapping basis |
| *Continued on next page* |  |  |  |  |
| LUTHAUG | Augustana Synod Lutheran Church | SE | TRUE | high-specificity Swedish national Lutheran body |
| LUTHDAN | Danish Evangelical Lutheran Church | DK | TRUE | nationality named in Lutheran body |
| LUTHFINN | Finnish Lutheran Church | FI | TRUE | nationality named in Lutheran body |
| LUTHNORW | Norwegian Lutheran Church of America | NO | TRUE | nationality named in Lutheran body |
| LUTHUNDA | United Danish Lutheran Church | DK | TRUE | nationality named in Lutheran body |
| LUTHOHIO | Joint Lutheran Synod of Ohio and Other States | DE | TRUE | German-origin territorial Lutheran synod |
| LUTHWISC | Joint Lutheran Synod of Wisconsin and Other States | DE | TRUE | German-origin territorial Lutheran synod |
| LUTHIOWA | Joint Lutheran Synod of Iowa and Other States | DE | TRUE | German-origin territorial Lutheran synod |
| LUTHMO | Lutheran Church of Missouri, Ohio, and Other States | DE | TRUE | German-origin territorial Lutheran synod |
| POLISH | Polish National Catholic Church | PL | TRUE | nationality named; generic Roman Catholic excluded |
| EGRKORTH | Eastern Greek Orthodox Churches | GR | TRUE | nationality named Orthodox body |
| RUSSORTH | Eastern Orthodox Russian Churches | RU | TRUE | nationality named Orthodox body |
| ERUSORTH | Eastern Russian Orthodox Churches | RU | TRUE | nationality named Orthodox body |
| CHRREF | Christian Reformed Churches | NL | TRUE | high-specificity Dutch Reformed body |
|  | Serbian Orthodox body | RS | FALSE | requested national body |
|  | Romanian Orthodox body | RO | FALSE | requested national body |
|  | Welsh body | GB | FALSE | requested national body |
| *Notes:* The source measures members, not congregations. Generic Catholic, Episcopal, Methodist, Eastern Orthodox, United Lutheran and Reformed bodies are excluded; the invalid LUTHMO value -8 is missing. |  |  |  |  |

Ethnic-denomination mapping

## County language and religious-composition measures

Table 16 compares ancestry with two county–origin cultural measures. Language overlap uses ACS 2011–2015 B16001 home-language counts for residents aged five and above (US Census Bureau 2015). For each origin, CEPII GeoDist identifies languages spoken by at least 20 percent of the population, including second languages and lingua francas (Mayer and Zignago 2011). Overlap sums the county shares in the matching, non-overlapping ACS categories. The 49-origin sample requires every language in the origin’s CEPII set to map to a named ACS category; some named categories combine closely related languages. The broader mapping permits grouped categories and covers 93 origins. Missing CEPII classifications remain missing. No speaker group is allocated using ancestry. Without origin-language population weights, overlap is not the probability that two randomly selected residents share a language. Detailed county B16001 estimates are unavailable from the 2016 release onward (US Census Bureau 2016); 2018–2022 C16001 provides a grouped-category comparison.

The English category records English-only use at home. A sensitivity that also counts proficient English speakers, without double-counting matched groups, yields an ancestry coefficient of $0.101$. Exact county-code matching excludes the newer Connecticut planning regions and two unmatched Alaska codes. The detailed-language sample includes Puerto Rico and covers 49 states plus that territory; excluding Puerto Rico changes ancestry from $0.1100$ before language adjustment to $0.1004$ after it. Restricting to counties with at least 50,000 residents gives $0.1991$ and $0.1826$, respectively. This reduces reliance on imprecise small-area language counts without constituting a measurement-error correction.

Religious composition combines the 2020 US Religion Census county file (Grammich et al. 2023) with 2020 national shares from Appendix B of Tong (2026). Both profiles are normalised within five traditions. Christian adherents comprise the non-overlapping Evangelical, Black Protestant, Mainline Protestant, Catholic and Orthodox aggregates plus Latter-day Saints and Jehovah’s Witnesses. The other selected source codes are MSLM (Muslim); CJUD, IJUD, OJUD, RJUD and RFRM (Jewish); HINT and HINYM (Hindu); and MAHBUD, THBUD and VAJBUD (Buddhist). Some smaller religious bodies are outside this coverage. With normalised county and origin shares $p_{cg}$ and $q_{og}$, distance is $\sqrt{1-\sum_g\sqrt{p_{cg}q_{og}}}$. The 83 counties in the source with positive selected congregation counts but missing adherent counts are excluded before merging. A missing count with no recorded congregation contributes zero recorded adherents; it does not establish an absence of believers. Uncounted residents are never classified as unaffiliated. County adherence and national survey identity are different reporting concepts; the comparison concerns composition within these traditions, not all residents’ religious identities. Published national shares below 0.1 percent are assigned 0.05 percent and renormalised; using either endpoint gives similar ancestry estimates. Religion-census coverage excludes Puerto Rico.

All base/joint comparisons retain identical observations after fixed-effect singleton removal. Broader 2011–2015 and grouped 2018–2022 language controls give ancestry coefficients of $0.0749$ and $0.0775$, against matched-sample baselines of $0.0853$ and $0.0857$. Leaving out each of the 49 origins in turn gives $0.0909$–$0.1082$ with language and $0.0893$–$0.1071$ with both cultural measures; all state-and-origin clustered $p$-values are below $0.00006$. PPML on the same positive-SCI support gives ancestry $0.2565$ before and $0.2397$ after language adjustment, and $0.2650$ before and $0.2539$ after both controls. Religious distance is imprecise in OLS but negative in the religion-only PPML comparison ($-1.006$, SE $0.457$, $p=0.028$); ancestry remains positive and precise. On the specific language sample, within $R^2$ is $0.0284$ with ancestry, $0.0314$ with language and $0.0334$ with both, always including the standard controls and fixed effects. Language explains 0.52 percent of the variation remaining after the ancestry model, while ancestry explains 0.21 percent after the language model. The comparison establishes complementary predictive information about homeland connectedness.

# Estimand ledger

| Object | Direction handling | Exposure unit | Vintage | Effective support | Licensed interpretation |
|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |
| Object | Direction handling | Exposure unit | Vintage | Effective support | Licensed interpretation |
| Table 3 PW regime slopes | larger positive ancestry direction; undirected SCI | centred log descendant share | PW 1500-2000 stock | cells; 108 origins; 120 destinations | conditional regime-specific association; forced row is a construction diagnostic |
| Direction sensitivity | repeated directed, symmetric dyad, and reciprocal joint models | direction-specific or mean log share | PW 1500-2000 stock | joint model: 19 complete reciprocal voluntary dyads; no forced contrast | estimand robustness; divergence under joint support is reported |
| Slave Voyages corridor | directed origin to destination; undirected SCI | log mapped disembarkations | historical forced voyages | positive corridors | direct corridor association; no comparison of magnitude with descendant shares |
| Table 9 identity alignment | county to named partner | std. generic ancestry and recent foreign-born vectors | current identity; current migration | partner-level slope observations; 13 SSA partners | detectable alignment or lack thereof; failed equivalence is not zero |
| Cape surname designs | district to matched FR/GB partner | std. surname exposure | 1680s Huguenot/1820 British records | districts; each interaction rests on one focal-partner cluster | descriptive association; moderate effects cannot be ruled out |
| Cape Muslim placebo | Western Cape indicator to each partner | regional indicator, not ancestry share | historical interpretation plus current location | eligible placebo partners | descriptive rank only; contemporary channels unobserved |
| Table 13 infrastructure | county to named origin | historical stock, paper-years, or church members | /1900, 1880-1930, and 1926 | Arrow 2 church rows: seven partner clusters | formation and conditional associations; not mediation |
| Table 14 voluntary trade | directed ancestry; bilateral trade | log PW descendant share | PW stock; trade 1995-2014 | cells | exploratory ancestry-trade gradient |
| Table 14 forced PW trade | directed ancestry; bilateral trade | log PW descendant share | voyage-derived PW stock; trade 1995-2014 | cells | construction diagnostic; comparable only with PW voluntary row |
| Table 14 corridor trade | directed corridor; bilateral trade | log mapped disembarkations | historical voyages; trade 1995-2014 | corridors | separate exploratory corridor estimand; no voluntary contrast |
| Table 15 people versus places | destination aggregates over origins | ancestry-weighted origin traits | PW 1500-2000 stock and historical origin traits | country outcomes under lower and upper ambiguity bounds | accounting decomposition; components must sum within 1e-6 |
|  |  |  |  |  |  |

Estimand ledger

# Bailey benchmark replication details

The benchmark follows the positive-count samples implied by the logged regressors in Bailey et al. (2018). Both fixed-effect readings are reported because the published table note says state plus partner effects while the text says county plus partner effects. Newer SCI/ACS vintages and wider county coverage mean exact coefficient equality is not expected; signs and the positive associations replicate.

| Model | FE design | Term | Estimate | SE | Bailey | N | Origins |
|:---|:---|:---|:---|:---|:---|:---|:---|
| *Full Bailey et al. benchmark replication (continued)* |  |  |  |  |  |  |  |
| Model | FE design | Term | Estimate | SE | Bailey | N | Origins |
| *Continued on next page* |  |  |  |  |  |  |  |
| B1_state_distance | state + partner FE | log distance | -1.076 | 0.280 | -1.159 | 134,058 | 107 |
| B2_state_ancestry | state + partner FE | log distance | -0.769 | 0.240 | -1.159 | 134,058 | 107 |
| B2_state_ancestry | state + partner FE | log ancestry count | 0.234 | 0.010 | 0.341 | 134,058 | 107 |
| B3_state_foreignborn | state + partner FE | log distance | -0.707 | 0.254 | -1.159 | 77,571 | 95 |
| B3_state_foreignborn | state + partner FE | log foreign-born count | 0.285 | 0.013 | 0.367 | 77,571 | 95 |
| B1_county_distance | county + partner FE | log distance | -1.136 | 0.304 | -1.159 | 134,056 | 107 |
| B2_county_ancestry | county + partner FE | log distance | -0.853 | 0.253 | -1.159 | 134,056 | 107 |
| B2_county_ancestry | county + partner FE | log ancestry count | 0.189 | 0.015 | 0.341 | 134,056 | 107 |
| B3_county_foreignborn | county + partner FE | log distance | -0.749 | 0.244 | -1.159 | 77,525 | 95 |
| B3_county_foreignborn | county + partner FE | log foreign-born count | 0.253 | 0.017 | 0.367 | 77,525 | 95 |
| *Notes:* Positive ancestry cells are used in columns B1-B2 and positive foreign-born cells in B3. Both the state-plus-partner and county-plus-partner readings are reported because the published table note and text differ. Inference is two-way clustered by county and partner. |  |  |  |  |  |  |  |

Full Bailey et al. benchmark replication

# Global regime-analysis batteries

## Estimator battery, leave-outs and ambiguity bounds

The positive-cell workhorse uses log SCI, $\log(a_{od})$, gravity, directed migrant stocks, origin and destination fixed effects and two-way clustering. The battery adds region-pair fixed effects, the full directed grid, PPML, Gamma PML and the voyage-predicted allocation. Indenture has six usable cells and is descriptive. All forced PW slopes are construction diagnostics.

| Model | Estimator | Regime | Beta | SE | F–V | p(F=V) | N |
|:---|:---|:---|:---|:---|:---|:---|:---|
| *Global regime estimator and measure battery (continued)* |  |  |  |  |  |  |  |
| Model | Estimator | Regime | Beta | SE | F–V | p(F=V) | N |
| *Continued on next page* |  |  |  |  |  |  |  |
| main_no_region_pair_fe | log_ols | core_voluntary | 0.102 | 0.025 | 0.241 | $<0.001$ | 851 |
| main_no_region_pair_fe | log_ols | indenture | 0.356 | 0.054 | 0.241 | $<0.001$ | 851 |
| main_no_region_pair_fe | log_ols | core_forced | 0.343 | 0.073 | 0.241 | $<0.001$ | 851 |
| main_with_region_pair_fe | log_ols | core_voluntary | 0.111 | 0.026 | 0.233 | $<0.001$ | 851 |
| main_with_region_pair_fe | log_ols | indenture | 0.417 | 0.060 | 0.233 | $<0.001$ | 851 |
| main_with_region_pair_fe | log_ols | core_forced | 0.343 | 0.075 | 0.233 | $<0.001$ | 851 |
| full_grid_log1p_ancestry | log_ols | core_voluntary | 0.056 | 0.028 | 0.343 | 0.006 | 21,517 |
| full_grid_log1p_ancestry | log_ols | indenture | 0.335 | 0.031 | 0.343 | 0.006 | 21,517 |
| full_grid_log1p_ancestry | log_ols | core_forced | 0.399 | 0.130 | 0.343 | 0.006 | 21,517 |
| main_ppml | ppml | core_voluntary | 0.055 | 0.037 | 0.185 | 0.163 | 851 |
| main_ppml | ppml | indenture | -0.163 | 0.187 | 0.185 | 0.163 | 851 |
| main_ppml | ppml | core_forced | 0.239 | 0.129 | 0.185 | 0.163 | 851 |
| main_gamma_pml | gamma_pml | core_voluntary | 0.097 | 0.026 | 0.215 | 0.002 | 851 |
| main_gamma_pml | gamma_pml | indenture | 0.323 | 0.065 | 0.215 | 0.002 | 851 |
| main_gamma_pml | gamma_pml | core_forced | 0.312 | 0.071 | 0.215 | 0.002 | 851 |
| voyage_predicted_forced_ancestry | log_ols | core_voluntary | 0.098 | 0.025 | 0.058 | 0.251 | 851 |
| voyage_predicted_forced_ancestry | log_ols | indenture | 0.414 | 0.061 | 0.058 | 0.251 | 851 |
| voyage_predicted_forced_ancestry | log_ols | core_forced | 0.156 | 0.050 | 0.058 | 0.251 | 851 |
| *Notes:* The complete p1_x1_main_results.csv is shown. Forced PW coefficients are construction-circular diagnostics; indenture is descriptive. |  |  |  |  |  |  |  |

Global regime estimator and measure battery

| Exclusion | Regime | Beta | SE | F–V | p(F=V) | N |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Exclusion | Regime | Beta | SE | F–V | p(F=V) | N |
| destination(s): BRA | core_voluntary |  |  |  | $<0.001$ |  |
| destination(s): BRA | indenture |  |  |  | $<0.001$ |  |
| destination(s): BRA | core_forced |  |  |  | $<0.001$ |  |
| destination(s): USA | core_voluntary |  |  |  |  |  |
| destination(s): USA | indenture |  |  |  |  |  |
| destination(s): USA | core_forced |  |  |  |  |  |
| destination(s): ATG,BHS,BRB,BLZ,CUB,DMA,DOM,GRD,GUY,HTI,JAM,KNA,LCA,SUR,TTO,VCT,PRI,VIR,CUW,GLP,MTQ | core_voluntary |  |  |  | $<0.001$ |  |
| destination(s): ATG,BHS,BRB,BLZ,CUB,DMA,DOM,GRD,GUY,HTI,JAM,KNA,LCA,SUR,TTO,VCT,PRI,VIR,CUW,GLP,MTQ | indenture |  |  |  | $<0.001$ |  |
| destination(s): ATG,BHS,BRB,BLZ,CUB,DMA,DOM,GRD,GUY,HTI,JAM,KNA,LCA,SUR,TTO,VCT,PRI,VIR,CUW,GLP,MTQ | core_forced |  |  |  | $<0.001$ |  |
|  |  |  |  |  |  |  |

Leave-one-destination-group-out regime results

| Assignment                           | Regime         | Beta | SE  | F–V | p(F=V) | N    |
|:-------------------------------------|:---------------|:-----|:----|:----|:-------|:-----|
|                                      |                |      |     |     |        |      |
| Assignment                           | Regime         | Beta | SE  | F–V | p(F=V) | N    |
| ambiguous assigned to core_forced    | core_voluntary |      |     |     |        | ,245 |
| ambiguous assigned to core_forced    | indenture      |      |     |     |        | ,245 |
| ambiguous assigned to core_forced    | core_forced    |      |     |     |        | ,245 |
| ambiguous assigned to core_voluntary | core_voluntary |      |     |     |        | ,245 |
| ambiguous assigned to core_voluntary | indenture      |      |     |     |        | ,245 |
| ambiguous assigned to core_voluntary | core_forced    |      |     |     |        | ,245 |
|                                      |                |      |     |     |        |      |

Ambiguity reassignment bounds

| Design | Parameter | Estimate | Std. error | p-value | N | Interpretation |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Design | Parameter | Estimate | Std. error | p-value | N | Interpretation |
| CVMR auxiliary | Squared fitted-mean term |  |  | \<0.001 | ,026 | Reject Poisson variance |
| Extended Park | Variance–mean exponent |  |  | \<0.001 | ,026 | p-value tests exponent = 1 |
| PPML | Ancestry slope |  |  |  | ,026 | variance exponent = 1.000 |
| G-PPML | Ancestry slope |  |  |  | ,026 | variance exponent = 0.945 |
|  |  |  |  |  |  |  |

Conditional-variance diagnostic and G-PPML robustness

## Heuristic regime-label sensitivity

The unrestricted exercise shuffles labels over positive cells; a second audit preserves each destination’s forced-cell count. Historical regimes were not randomly assigned, and neither shuffle preserves ancestry support, country leverage and repeated PW templates jointly. The resulting tail areas are therefore reported as heuristic sensitivity statistics, not randomisation inference.

| Design | Draws | Observed | Mean | SD | pct | Median | pct | p |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |
| Design | Draws | Observed | Mean | SD | pct | Median | pct | p |
| Unrestricted positive-cell label shuffle |  |  |  |  | – |  | – |  |
| Destination-preserving label shuffle |  |  |  |  | – |  | – |  |
|  |  |  |  |  |  |  |  |  |

Regime-label heuristic draw summaries

| Observed F–V | Valid draws | Shuffle mean | Shuffle SD | One-sided tail area | Centred two-sided tail area |
|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |
| Observed F–V | Valid draws | Shuffle mean | Shuffle SD | One-sided tail area | Centred two-sided tail area |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Destination-preserving regime-label heuristic

## Regime support and the directed-to-undirected mapping

The workhorse retains the larger positive directed ancestry cell for each unordered SCI pair and orients migrant-stock controls and fixed effects to that cell. The support table and plot disclose where the regime-specific slopes are evaluated. The subsequent tables compare that rule with a repeated-outcome directed construction, a one-row symmetric construction and joint inclusion of both directions. Shared-country dependence is allowed throughout.

| Tier | Cells | Origins | Dest. | Minimum | P10 | Median | P90 | Maximum | Range overlap with voluntary |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Tier | Cells | Origins | Dest. | Minimum | P10 | Median | P90 | Maximum | Range overlap with voluntary |
| core_forced |  |  |  |  |  |  |  |  |  |
| core_voluntary |  |  |  |  |  |  |  |  |  |
| indenture |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

Log-ancestry support by historical regime

| Design | Term | Est. | Std. error | p-value | N | Origins | Dest. | Vintage | Interpretation |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Design | Term | Est. | Std. error | p-value | N | Origins | Dest. | Vintage | Interpretation |
| Global European-to-settler-destination voluntary subset | centred log PW ancestry |  |  |  |  |  |  | vintage-enriched; PW cell mixes 1500-2000 ancestry | sensitivity only; not a dated old-vintage estimand |
| US county 1900 stock direct regressor | g(1900 stock) |  |  |  | ,086 |  | ,794 | foreign-born stock | dated old-vintage association |
| Mapped Slave Voyages positive-corridor intensity | log mapped disembarkations |  |  |  |  |  |  | historical forced corridor | direct corridor association |
|  |  |  |  |  |  |  |  |  |  |

Migration-vintage sensitivity

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_sup_v2.pdf]*
Positive ancestry cells before fixed-effect singleton removal, by regime. Boxes show interquartile ranges; the dashed line marks the pooled mean used to centre log ancestry.

| Model | Design | Term | Estimate | Two-way SE | Two-way p | Member-overlap SE | Member-overlap p | N | Unique dyads |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Model | Design | Term | Estimate | Two-way SE | Two-way p | Member-overlap SE | Member-overlap p | N | Unique dyads |
| larger-direction rule | directed ancestry; undirected outcome; o+d FE | x_voluntary |  |  | \<0.001 |  |  |  |  |
| larger-direction rule | directed ancestry; undirected outcome; o+d FE | x_indenture |  |  | \<0.001 |  | \<0.001 |  |  |
| larger-direction rule | directed ancestry; undirected outcome; o+d FE | x_forced |  |  | \<0.001 |  | \<0.001 |  |  |
| all directed positive cells | undirected outcome repeated; o+d FE | x_voluntary |  |  | \<0.001 |  | \<0.001 |  |  |
| all directed positive cells | undirected outcome repeated; o+d FE | x_indenture |  |  | \<0.001 |  | \<0.001 |  |  |
| all directed positive cells | undirected outcome repeated; o+d FE | x_forced |  |  | \<0.001 |  | \<0.001 |  |  |
| one row per dyad; mean ancestry | symmetric ancestry; retained orientation for controls/FE | x_voluntary |  |  | \<0.001 |  |  |  |  |
| one row per dyad; mean ancestry | symmetric ancestry; retained orientation for controls/FE | x_indenture |  |  | \<0.001 |  | \<0.001 |  |  |
| one row per dyad; mean ancestry | symmetric ancestry; retained orientation for controls/FE | x_forced |  |  | \<0.001 |  | \<0.001 |  |  |
| joint directional ancestry; reciprocal support | one row per reciprocal dyad; o+d FE | log_a_od_centered |  |  |  |  | \<0.001 |  |  |
| joint directional ancestry; reciprocal support | one row per reciprocal dyad; o+d FE | log_a_do_centered |  |  |  |  |  |  |  |
| joint directional ancestry; reciprocal support | one row per reciprocal dyad; o+d FE | mean directional voluntary slope |  | – | – |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

Direction-rule sensitivity

| Construction | Estimand | Headline | Alternative | Absolute difference | Headline member-overlap SE | Within one SE | Reason |
|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |
| Construction | Estimand | Headline | Alternative | Absolute difference | Headline member-overlap SE | Within one SE | Reason |
| one row per dyad; mean ancestry | voluntary slope |  |  | 9.09e-04 |  | Yes |  |
| one row per dyad; mean ancestry | forced minus voluntary |  |  | 6.74e-04 |  | Yes |  |
| joint directional ancestry; reciprocal support | voluntary slope |  |  |  |  | No |  |
| joint directional ancestry; reciprocal support | forced minus voluntary |  | – | – |  | Not estimable | No non-ambiguous reciprocal positive forced cells; contrast is not identified |
|  |  |  |  |  |  |  |  |

Direction-estimand stability assessment

## Corridor reconciliation

Symmetric corridor models and directed models estimate different objects. Restricting the symmetric design to positive forced-pair support raises the ancestry coefficient; changing to directed roles and fuller controls reduces it. Raw Slave Voyages intensity remains statistically null in every matched bridge.

| Model | Design | Estimator | Margin | Estimate | Std. error | p-value | Std. coefficient | TOST max p | MDE |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Model | Design | Estimator | Margin | Estimate | Std. error | p-value | Std. coefficient | TOST max p | MDE |
| Directed ancestry | directed_o+d_FE | OLS | log_a |  |  |  | – | – | – |
| Directed corridor | directed_o+d_FE | OLS | log_sv |  |  |  | – | – | – |
| Directed joint | directed_o+d_FE | OLS | log_a |  |  |  | – | – | – |
| Directed joint | directed_o+d_FE | OLS | log_sv |  |  |  | – | – | – |
| Symmetric joint | symmetric_i+j_FE | OLS | anc_log |  |  |  | – | – | – |
| Symmetric joint | symmetric_i+j_FE | OLS | slave_ta_log |  |  |  | – | – | – |
| Symmetric joint | symmetric_i+j_FE | OLS | anc_log |  |  |  | – | – | – |
| Symmetric joint | symmetric_i+j_FE | OLS | slave_ta_log | 1.09e-05 |  |  | – | – | – |
| Symmetric, directed support | symmetric_i+j_FE | OLS | anc_log |  |  | \<0.001 | – | – | – |
| Symmetric, directed support | symmetric_i+j_FE | OLS | slave_ta_log |  |  |  | – | – | – |
| Directed, symmetric support | directed_o+d_FE | OLS | log_a |  |  |  | – | – | – |
| Directed, symmetric support | directed_o+d_FE | OLS | log_sv |  |  |  | – | – | – |
| directed OLS | directed | OLS | any |  |  |  |  |  |  |
| directed OLS | directed | OLS | intensity |  |  |  |  |  |  |
| directed PPML | directed | PPML | any |  |  |  | – | – | – |
| directed PPML | directed | PPML | intensity |  |  |  | – | – | – |
| symmetric OLS | symmetric | OLS | any |  |  |  |  |  |  |
| symmetric OLS | symmetric | OLS | intensity |  |  |  |  |  |  |
| symmetric PPML | symmetric | PPML | any |  |  |  | – | – | – |
| symmetric PPML | symmetric | PPML | intensity |  |  |  | – | – | – |

Corridor bridge: two-part designs, PPML, and equivalence: panel A

| Model | Design | Estimator | PSD repair | N |  |  |  |  |  |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Model | Design | Estimator | PSD repair | N |  |  |  |  |  |
| Directed ancestry | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| Directed corridor | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| Directed joint | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| Directed joint | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| Symmetric joint | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Symmetric joint | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Symmetric joint | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Symmetric joint | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Symmetric, directed support | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Symmetric, directed support | symmetric_i+j_FE | OLS | – |  |  |  |  |  |  |
| Directed, symmetric support | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| Directed, symmetric support | directed_o+d_FE | OLS | – |  |  |  |  |  |  |
| directed OLS | directed | OLS | Yes |  |  |  |  |  |  |
| directed OLS | directed | OLS | Yes |  |  |  |  |  |  |
| directed PPML | directed | PPML | Yes |  |  |  |  |  |  |
| directed PPML | directed | PPML | Yes |  |  |  |  |  |  |
| symmetric OLS | symmetric | OLS | No |  |  |  |  |  |  |
| symmetric OLS | symmetric | OLS | No |  |  |  |  |  |  |
| symmetric PPML | symmetric | PPML | No |  |  |  |  |  |  |
| symmetric PPML | symmetric | PPML | No |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

Corridor bridge: two-part designs, PPML, and equivalence: panel B

| Table | Model | Term | Estimate | Conventional SE | Member-overlap SE | Dyadic p | Country members | N | PSD repaired |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Table | Model | Term | Estimate | Conventional SE | Member-overlap SE | Dyadic p | Country members | N | PSD repaired |
| Table 2 | Baseline | anc_log |  |  |  | \<0.001 |  | ,026 | No |
| Table 3 | Main directed-cell model | x_voluntary |  |  |  |  |  |  | Yes |
| Table 3 | Main directed-cell model | x_indenture |  |  |  | \<0.001 |  |  | Yes |
| Table 3 | Main directed-cell model | x_forced |  |  |  | \<0.001 |  |  | Yes |
| Table 3 | Main forced minus voluntary | x_forced - x_voluntary |  |  |  | \<0.001 |  |  | Yes |
|  |  |  |  |  |  |  |  |  |  |

Shared-country member-overlap inference

The full-matrix duplicate-vector audit extends the Table 4 diagnostic to every tier: effective composition vectors number roughly 110 in the voluntary tier against 12 in the forced tier (median within-block cosine similarity 0.05 versus 0.86).

| Scope | Tier | Origin-region block | Dest. | Pairs | Median | P90 | Maximum | cosine \> 0.999 | Effective vectors: components |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Scope | Tier | Origin-region block | Dest. | Pairs | Median | P90 | Maximum | cosine \> 0.999 | Effective vectors: components |
| tier aggregate | ambiguous | ALL_BLOCKS |  |  |  |  |  |  |  |
| tier aggregate | core_forced | ALL_BLOCKS |  |  |  |  |  |  |  |
| tier aggregate | core_voluntary | ALL_BLOCKS |  | ,814 |  |  |  |  |  |
| tier aggregate | indenture | ALL_BLOCKS |  |  | – | – | – |  |  |
| origin-region block | ambiguous | Sub-Saharan Africa |  |  |  |  |  |  |  |
| origin-region block | core_forced | Sub-Saharan Africa |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Americas |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Asia |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Europe |  | ,275 |  |  |  |  |  |
| origin-region block | core_voluntary | MENA |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Oceania |  |  | – | – | – |  |  |
| origin-region block | core_voluntary | Sub-Saharan Africa |  |  |  |  |  |  |  |

Full-matrix ancestry-vector duplicate audit: panel A

| Scope | Tier | Origin-region block | Effective vectors: spectral | Rank 1e-8 | Rank 1e-2 | Distinct 0.1 pp | Rank 1e-8, material | Rank 1e-2, material | Distinct 0.1 pp, material |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Scope | Tier | Origin-region block | Effective vectors: spectral | Rank 1e-8 | Rank 1e-2 | Distinct 0.1 pp | Rank 1e-8, material | Rank 1e-2, material | Distinct 0.1 pp, material |
| tier aggregate | ambiguous | ALL_BLOCKS |  |  |  |  |  |  |  |
| tier aggregate | core_forced | ALL_BLOCKS |  |  |  |  |  |  |  |
| tier aggregate | core_voluntary | ALL_BLOCKS |  |  |  |  |  |  |  |
| tier aggregate | indenture | ALL_BLOCKS |  |  |  |  |  |  |  |
| origin-region block | ambiguous | Sub-Saharan Africa |  |  |  |  |  |  |  |
| origin-region block | core_forced | Sub-Saharan Africa |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Americas |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Asia |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Europe |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | MENA |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Oceania |  |  |  |  |  |  |  |
| origin-region block | core_voluntary | Sub-Saharan Africa |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

Full-matrix ancestry-vector duplicate audit: panel B

| Design | Nominal N | Unit 1 | Count 1 | Unit 2 | Count 2 | Dependence note |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Design | Nominal N | Unit 1 | Count 1 | Unit 2 | Count 2 | Dependence note |
| Table 3 directed regime model |  | origin countries |  | destination countries |  | shared-country dyadic dependence; 851 rows are not independent dyads |
| Table 8 IV2 1900 stock | ,772 | counties | ,444 | origin partners |  | partner clusters bind weak-IV inference |
| Corridor directed any-corridor |  | origin countries |  | destination countries |  | two-way member clustering |
| Corridor directed positive intensity |  | origin countries |  | destination countries |  | positive corridors only; two-way member clustering |
| Church modern-SCI chain | ,312 | counties | ,759 | church-origin partners |  | seven partner units |
| Cape matched-partner cross-section |  | districts |  | matched partner |  | HC1; permutation is heuristic with N=14 |
|  |  |  |  |  |  |  |

Nominal observations and effective support

Extensive-margin, positive-corridor and intra-American specifications are also reported. They aggregate enslaved people disembarked to modern country pairs; unresolved broad historical labels remain unmapped.

|  |  |  |  |  |  |
|:---|:--:|:--:|:--:|:--:|:--:|
| Dependent Variable: | log(SCI) |  |  |  |  |
|  | Trans-Atlantic |  |  | Intra-American |  |
| Model: | \(1\) | \(2\) | \(3\) | \(4\) | \(5\) |
| *Variables* |  |  |  |  |  |
| log(1 + slave corridor) | 0.025 | 0.025 | $1.09\times 10^{-5}$ | -0.047 | -0.041 |
|  | (0.015) | (0.015) | (0.044) | (0.078) | (0.080) |
| log shared ancestry |  | 0.085 | 0.158$^{.}$ |  | 0.165 |
|  |  | (0.065) | (0.087) |  | (0.184) |
| *Fixed-effects* |  |  |  |  |  |
| Country FE | Yes | Yes | Yes | Yes | Yes |
| *Fit statistics* |  |  |  |  |  |
| Obs. | 263 | 263 | 170 | 151 | 151 |
| Within R$^2$ | 0.48956 | 0.49415 | 0.51382 | 0.66234 | 0.66375 |
| *Clustered (iso3_i & iso3_j) standard-errors in parentheses* |  |  |  |  |  |
| *Signif. Codes: \*\*\*: 0.001, \*\*: 0.01, \*: 0.05, .: 0.1* |  |  |  |  |  |

Atlantic and intra-American slave-trade corridor regressions

Dependent variable: log(SCI).\
Columns 1-3 use the Africa-Americas trans-Atlantic sample; columns 4-5 use the Americas-only intra-American sample.\
Column 3 restricts the trans-Atlantic sample to dyads with strictly positive mapped slave-corridor exposure.\
All specifications include gravity controls and country fixed effects, with standard errors clustered on the two country identifiers.

# PW provenance documentation

The PW workbook contains one worksheet and no notes tabs. The accompanying paper and data documentation describe the matrix as estimates of the origin locations of present populations. Mixed-ancestry levels may draw on demographic, census and genetic evidence. For African ancestry in the Americas, the documentation uses the trans-Atlantic slave-trade archive to distribute origins at regional resolution. The regional source shares do not independently measure country-specific ancestry within receiving regions.

1.  The matrix records destination rows and ancestry-origin columns, with rows normalised to population shares up to rounding.

2.  Version 1.1 revises selected destinations, especially in the Americas, using additional demographic and genetic evidence.

3.  The African-origin composition is linked to the slave-trade archive at regional resolution. The resulting country cells are therefore not independent origin-specific observations for the forced tier.

The resulting shares are voyage-source-derived. The full 26-destination matrix is not legible on the page, so Table A23 reports the six illustrative destinations displayed in the main-paper vector comparison.

| African origin |   HTI |   JAM |   CUB |   TTO |   BRA |   USA |
|:---------------|------:|------:|------:|------:|------:|------:|
| AGO            | 14.52 | 14.52 | 14.52 | 14.52 | 42.10 | 15.60 |
| BEN            |  6.25 |  6.25 |  6.25 |  6.25 |  1.59 |  1.78 |
| CIV            |  1.31 |  1.30 |  1.31 |  1.30 |  0.00 |  1.94 |
| CMR            |  7.53 |  7.53 |  7.53 |  7.53 |  0.54 |  5.51 |
| COD            |  3.16 |  3.16 |  3.16 |  3.16 |  9.15 |  3.39 |
| COG            |  4.42 |  4.42 |  4.42 |  4.42 | 12.81 |  4.75 |
| GAB            |  8.35 |  8.35 |  8.35 |  8.35 |  9.52 |  7.19 |
| GHA            | 15.10 | 15.10 | 15.10 | 15.10 |  2.05 | 12.60 |
| GIN            |  1.46 |  1.46 |  1.46 |  1.46 |  0.09 |  2.97 |
| GMB            |  0.97 |  0.97 |  0.97 |  0.97 |  0.15 |  3.70 |
| GNB            |  1.46 |  1.46 |  1.46 |  1.46 |  0.22 |  5.56 |
| GNQ            |  1.56 |  1.56 |  1.56 |  1.56 |  0.11 |  1.14 |
| LBR            |  3.04 |  3.04 |  3.04 |  3.04 |  0.00 |  4.51 |
| MDG            |  0.68 |  0.68 |  0.68 |  0.68 |  5.54 |  0.46 |
| MOZ            |  1.09 |  1.09 |  1.09 |  1.09 |  8.83 |  0.73 |
| NGA            | 16.71 | 16.71 | 16.71 | 16.71 |  2.83 |  8.90 |
| SEN            |  2.44 |  2.43 |  2.44 |  2.43 |  0.37 |  9.26 |
| SLE            |  3.04 |  3.04 |  3.04 |  3.04 |  0.19 |  6.16 |
| STP            |  3.89 |  3.89 |  3.89 |  3.89 |  0.28 |  2.84 |
| TGO            |  2.68 |  2.68 |  2.68 |  2.68 |  0.68 |  0.77 |
| TZA            |  0.36 |  0.36 |  0.36 |  0.36 |  2.94 |  0.24 |

Normalised PW African-origin vectors for six Americas destinations

*Notes:* Entries are percentages of each destination’s total positive PW Sub-Saharan African ancestry mass. Six canonical destinations are reported because the full 26-destination matrix is not legible on the page. The repeated Haiti, Jamaica, Cuba and Trinidad and Tobago vectors expose the allocation template directly; Brazil and the United States show the principal alternatives.

Within each eligible destination, the audit permutes PW ancestry across African origins. The pooled alignment is statistically sharp, but it is specificity relative to PW’s slave-source allocation, not independent ancestry measurement.

| Destination/pool | Cells | Observed | Shuffle mean | SD | One-sided tail area | Two-sided tail area |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Destination/pool | Cells | Observed | Shuffle mean | SD | One-sided tail area | Two-sided tail area |
| ARG |  |  |  |  |  |  |
| BLZ |  |  |  |  |  |  |
| BRA |  |  |  |  |  |  |
| COL |  |  |  |  |  |  |
| GUY |  |  |  |  |  |  |
| HTI |  |  |  |  |  |  |
| JAM |  |  |  |  |  |  |
| MEX |  |  |  |  |  |  |
| PAN |  |  |  |  |  |  |
| TTO |  |  |  |  |  |  |
| URY |  |  |  |  |  |  |
| USA |  |  |  |  |  |  |
| VEN |  |  |  |  |  |  |
| POOLED_FE_ADJUSTED |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

Origin-specificity ancestry-label shuffles

# Fingerprint full table

The full table discloses every fingerprint row with and without same-empire controls. Contemporary weighted $F_{ST}$ meets the predeclared 50% coverage rule and is shown as a constructed demographic-composition benchmark: its current ethnic-composition weights overlap conceptually with a post-1500 migration-composition regressor. $F_{ST}$-1500 remains the deep-relatedness confounder check.

| Outcome | Empire controls | Regime | Beta | SE | F–V | p(F=V) | N |
|:---|:---|:---|:---|:---|:---|:---|:---|
| *Complete transmission-fingerprint audit (continued)* |  |  |  |  |  |  |  |
| Outcome | Empire controls | Regime | Beta | SE | F–V | p(F=V) | N |
| *Continued on next page* |  |  |  |  |  |  |  |
| Genetic similarity (weighted FST) | No | core_voluntary | 0.063 | 0.023 | 0.318 | 0.010 | 775 |
| Genetic similarity (weighted FST) | No | indenture | 0.438 | 0.092 | 0.318 | 0.010 | 775 |
| Genetic similarity (weighted FST) | No | core_forced | 0.381 | 0.128 | 0.318 | 0.010 | 775 |
| Genetic similarity (FST 1500) | No | core_voluntary | 0.014 | 0.014 | -0.005 | 0.866 | 775 |
| Genetic similarity (FST 1500) | No | indenture | 0.017 | 0.036 | -0.005 | 0.866 | 775 |
| Genetic similarity (FST 1500) | No | core_forced | 0.009 | 0.024 | -0.005 | 0.866 | 775 |
| Linguistic similarity | No | core_voluntary | 0.087 | 0.028 | 0.000 | 0.998 | 851 |
| Linguistic similarity | No | indenture | 0.094 | 0.056 | 0.000 | 0.998 | 851 |
| Linguistic similarity | No | core_forced | 0.087 | 0.084 | 0.000 | 0.998 | 851 |
| Religious similarity | No | core_voluntary | 0.016 | 0.026 | 0.075 | 0.189 | 851 |
| Religious similarity | No | indenture | 0.543 | 0.044 | 0.075 | 0.189 | 851 |
| Religious similarity | No | core_forced | 0.091 | 0.050 | 0.075 | 0.189 | 851 |
| Folklore similarity | No | core_voluntary | 0.071 | 0.027 | 0.213 | 0.069 | 830 |
| Folklore similarity | No | indenture | 0.959 | 0.055 | 0.213 | 0.069 | 830 |
| Folklore similarity | No | core_forced | 0.284 | 0.126 | 0.213 | 0.069 | 830 |
| Cultural similarity (WVS; separate) | No | core_voluntary | 0.124 | 0.059 | 0.253 | 0.131 | 474 |
| Cultural similarity (WVS; separate) | No | indenture | -0.248 | 0.143 | 0.253 | 0.131 | 474 |
| Cultural similarity (WVS; separate) | No | core_forced | 0.377 | 0.155 | 0.253 | 0.131 | 474 |
| Social connectedness (log SCI) | No | core_voluntary | 0.053 | 0.013 | 0.125 | $<0.001$ | 851 |
| Social connectedness (log SCI) | No | indenture | 0.184 | 0.028 | 0.125 | $<0.001$ | 851 |
| Social connectedness (log SCI) | No | core_forced | 0.178 | 0.038 | 0.125 | $<0.001$ | 851 |
| Retention index | No | core_voluntary | 0.071 | 0.025 | 0.127 | 0.078 | 830 |
| Retention index | No | indenture | 0.601 | 0.030 | 0.127 | 0.078 | 830 |
| Retention index | No | core_forced | 0.198 | 0.079 | 0.127 | 0.078 | 830 |
| Genetic similarity (weighted FST) | Yes | core_voluntary | 0.062 | 0.024 | 0.323 | 0.010 | 775 |
| Genetic similarity (weighted FST) | Yes | indenture | 0.442 | 0.092 | 0.323 | 0.010 | 775 |
| Genetic similarity (weighted FST) | Yes | core_forced | 0.385 | 0.129 | 0.323 | 0.010 | 775 |
| Genetic similarity (FST 1500) | Yes | core_voluntary | 0.012 | 0.013 | -0.001 | 0.984 | 775 |
| Genetic similarity (FST 1500) | Yes | indenture | 0.022 | 0.034 | -0.001 | 0.984 | 775 |
| Genetic similarity (FST 1500) | Yes | core_forced | 0.012 | 0.025 | -0.001 | 0.984 | 775 |
| Linguistic similarity | Yes | core_voluntary | 0.087 | 0.031 | -0.002 | 0.985 | 851 |
| Linguistic similarity | Yes | indenture | 0.092 | 0.057 | -0.002 | 0.985 | 851 |
| Linguistic similarity | Yes | core_forced | 0.085 | 0.085 | -0.002 | 0.985 | 851 |
| Religious similarity | Yes | core_voluntary | 0.015 | 0.026 | 0.067 | 0.239 | 851 |
| Religious similarity | Yes | indenture | 0.548 | 0.044 | 0.067 | 0.239 | 851 |
| Religious similarity | Yes | core_forced | 0.082 | 0.049 | 0.067 | 0.239 | 851 |
| Folklore similarity | Yes | core_voluntary | 0.069 | 0.026 | 0.217 | 0.065 | 830 |
| Folklore similarity | Yes | indenture | 0.958 | 0.057 | 0.217 | 0.065 | 830 |
| Folklore similarity | Yes | core_forced | 0.286 | 0.126 | 0.217 | 0.065 | 830 |
| Cultural similarity (WVS; separate) | Yes | core_voluntary | 0.126 | 0.059 | 0.250 | 0.148 | 474 |
| Cultural similarity (WVS; separate) | Yes | indenture | -0.237 | 0.150 | 0.250 | 0.148 | 474 |
| Cultural similarity (WVS; separate) | Yes | core_forced | 0.376 | 0.157 | 0.250 | 0.148 | 474 |
| Social connectedness (log SCI) | Yes | core_voluntary | 0.053 | 0.012 | 0.113 | $<0.001$ | 851 |
| Social connectedness (log SCI) | Yes | indenture | 0.192 | 0.027 | 0.113 | $<0.001$ | 851 |
| Social connectedness (log SCI) | Yes | core_forced | 0.166 | 0.037 | 0.113 | $<0.001$ | 851 |
| Retention index | Yes | core_voluntary | 0.070 | 0.026 | 0.124 | 0.086 | 830 |
| Retention index | Yes | indenture | 0.601 | 0.032 | 0.124 | 0.086 | 830 |
| Retention index | Yes | core_forced | 0.194 | 0.079 | 0.124 | 0.086 | 830 |
| *Notes:* All 48 rows of p1_audit_fingerprint_empire.csv are disclosed. The contemporary weighted-FST rows are intentionally retained here: they embed current ethnic-composition weights and are a contaminated transmission benchmark. FST-1500 is the clean deep-relatedness benchmark. |  |  |  |  |  |  |  |

Complete transmission-fingerprint audit

## People-versus-places component accounting

For regime $r$ and destination $d$, define mass and history components as
$$
M^r_d=\sum_o \pi^r_{od}a_{od}, \qquad
 C^r_d=\sum_o \pi^r_{od}a_{od}H_o,
$$
where $\pi^V_{od}=1-\pi^F_{od}$. Core-forced cells set $\pi^F=1$; core-voluntary and diagonal cells set $\pi^F=0$; indenture sets $\pi^F=1/2$; and ambiguous cells are assigned to zero or one under the labelled bounds. These are raw contributions, not within-regime averages. The pipeline stops unless $M^V_d+M^F_d$ equals the ancestry-row sum and $C^V_d+C^F_d$ equals canonical ancestry-adjusted history within $10^{-6}$.

# County-panel details

## Sparse origins and excluded mass

Country-specific categories are not pooled into regional residuals. This produces sparse partners by design. The full excluded-mass ledger follows.

| Variable                       | Mean  | Std. dev. | N       |
|:-------------------------------|:------|:----------|:--------|
| Log SCI                        | 9.554 | 1.636     | 300,424 |
| Transformed ancestry share     | 0.569 | 1.139     | 300,424 |
| Transformed foreign-born share | 0.144 | 0.414     | 300,424 |
| Log distance                   | 8.944 | 0.553     | 300,424 |
| Ancestry share                 | 0.007 | 0.032     | 300,424 |
| Foreign-born share             | 0.000 | 0.004     | 300,424 |

Summary statistics on preferred county estimation support

Exactly the 300,424 observations retained by L3: 3,196 counties and 94 origins after fixed-effect singleton removal. The same rows enter each statistic; shares are proportions.

| ISO2 | Origin       | Nonzero counties | Zero share | Ancestry responses |
|:-----|:-------------|:-----------------|:-----------|:-------------------|
|      |              |                  |            |                    |
| ISO2 | Origin       | Nonzero counties | Zero share | Ancestry responses |
| UZ   | Uzbekistan   |                  |            | ,993               |
| BT   | Bhutan       |                  |            | ,931               |
| SG   | Singapore    |                  |            | ,228               |
| KZ   | Kazakhstan   |                  |            | ,091               |
| CY   | Cyprus       |                  |            | ,804               |
| SN   | Senegal      |                  |            | ,624               |
| MN   | Mongolia     |                  |            | ,510               |
| SL   | Sierra Leone |                  |            | ,407               |
| ZW   | Zimbabwe     |                  |            | ,733               |
| UG   | Uganda       |                  |            | ,234               |
| MY   | Malaysia     |                  |            | ,046               |
| PY   | Paraguay     |                  |            | ,600               |
| CV   | Cape Verde   |                  |            | ,875               |
| SO   | Somalia      |                  |            | ,300               |
| LR   | Liberia      |                  |            | ,618               |
|      |              |                  |            |                    |

Fifteen sparsest mapped county origins

| Table | Code | Category | Tier | Reason | Responses | Share pct |
|:---|:---|:---|:---|:---|:---|:---|
| *Full excluded-mass accounting (continued)* |  |  |  |  |  |  |
| Table | Code | Category | Tier | Reason | Responses | Share pct |
| *Continued on next page* |  |  |  |  |  |  |
| B02015 | B02015_003E | Hmong | excluded | stateless ethnic group | 326,509 | 0.110 |
| B02015 | B02015_009E | Other East Asian | excluded | residual | 535 | 0.000 |
| B02015 | B02015_016E | Mien | excluded | stateless ethnic group | 10,481 | 0.004 |
| B02015 | B02015_020E | Other Southeast Asian | excluded | residual | 2,194 | 0.001 |
| B02015 | B02015_026E | Sikh | excluded | religious group | 13,899 | 0.005 |
| B02015 | B02015_028E | Other South Asian | excluded | residual | 3,976 | 0.001 |
| B02015 | B02015_031E | Other Central Asian | excluded | residual | 95,331 | 0.032 |
| B02015 | B02015_032E | Other Asian specified | excluded | residual | 6,289 | 0.002 |
| B02015 | B02015_033E | Other Asian not specified | excluded | residual | 188,785 | 0.063 |
| B02015 | B02015_034E | Two or more Asian | excluded | multiple | 558,590 | 0.188 |
| B03001 | B03001_005E | Puerto Rican | excluded | domestic US territory | 9,026,181 | 3.036 |
| B03001 | B03001_015E | Other Central American | excluded | residual | 36,629 | 0.012 |
| B03001 | B03001_026E | Other South American | excluded | residual | 30,634 | 0.010 |
| B03001 | B03001_030E | Spanish American | excluded | domestic identity label | 33,505 | 0.011 |
| B03001 | B03001_031E | All other Hispanic or Latino | excluded | residual | 2,033,471 | 0.684 |
| B04006 | B04006_006E | Arab (subtotal) | structural | subtotal | 2,165,629 | – |
| B04006 | B04006_012E | Palestinian | excluded | no unambiguous SCI partner state | 153,153 | 0.052 |
| B04006 | B04006_014E | Arab (generic) | excluded | regional label | 243,649 | 0.082 |
| B04006 | B04006_015E | Other Arab | excluded | residual | 398,968 | 0.134 |
| B04006 | B04006_017E | Assyrian/Chaldean/Syriac | excluded | transnational ethnic group | 96,423 | 0.032 |
| B04006 | B04006_020E | Basque | excluded | subnational (ES/FR) | 59,886 | 0.020 |
| B04006 | B04006_025E | Cajun | excluded | domestic US identity | 97,224 | 0.033 |
| B04006 | B04006_027E | Carpatho Rusyn | excluded | stateless ethnic group | 8,669 | 0.003 |
| B04006 | B04006_028E | Celtic | excluded | supranational label | 48,447 | 0.016 |
| B04006 | B04006_032E | Czechoslovakian | excluded | dissolved state; cannot split CZ/SK | 260,436 | 0.088 |
| B04006 | B04006_035E | Eastern European | excluded | regional label | 1,005,636 | 0.338 |
| B04006 | B04006_038E | European | excluded | continental label | 5,544,636 | 1.865 |
| B04006 | B04006_043E | German Russian | excluded | mixed historical corridor (Volga Germans) | 23,537 | 0.008 |
| B04006 | B04006_058E | Northern European | excluded | regional label | 487,831 | 0.164 |
| B04006 | B04006_060E | Pennsylvania German | excluded | domestic US identity | 253,496 | 0.085 |
| B04006 | B04006_065E | Scandinavian | excluded | regional label | 1,007,491 | 0.339 |
| B04006 | B04006_066E | Scotch-Irish | excluded | straddles GB/IE; assignment would be arbitrary | 2,707,779 | 0.911 |
| B04006 | B04006_069E | Slavic | excluded | supranational label | 129,532 | 0.044 |
| B04006 | B04006_072E | Soviet Union | excluded | dissolved state | 3,767 | 0.001 |
| B04006 | B04006_073E | Subsaharan African (subtotal) | structural | subtotal | 4,027,365 | – |
| B04006 | B04006_088E | Other Subsaharan African | excluded | residual | 381,018 | 0.128 |
| B04006 | B04006_094E | West Indian (subtotal) | structural | subtotal | 3,082,934 | – |
| B04006 | B04006_099E | British West Indian | excluded | regional label | 121,497 | 0.041 |
| B04006 | B04006_100E | Dutch West Indian | excluded | regional label (CW/AW/SX ambiguity) | 27,827 | 0.009 |
| B04006 | B04006_104E | U.S. Virgin Islander | excluded | domestic US territory | 24,503 | 0.008 |
| B04006 | B04006_105E | West Indian (generic) | excluded | regional label | 270,903 | 0.091 |
| B04006 | B04006_106E | Other West Indian | excluded | residual | 6,661 | 0.002 |
| B04006 | B04006_107E | Yugoslavian | excluded | dissolved state | 220,284 | 0.074 |
| B04006 | B04006_108E | Other groups | structural | residual | 119,215,838 | – |
| B04006 | B04006_109E | Unclassified or not reported | structural | residual | 73,585,836 | – |
| *Notes:* Shares use the non-overlapping category-response denominator. B04006 permits multiple ancestry responses, so these are response masses rather than unique people; structural subtotal rows are excluded from this table and denominator. |  |  |  |  |  |  |

Full excluded-mass accounting

## Margins, measurement error and moderators

The extensive/intensive model centres log ancestry among positive cells. Both relative-MOE filters select on the ancestry estimate; composite margins of error use root-sum-of-squares without covariance terms. Religiosity is the primary moderator; national attachment is the willingness-to-fight proxy and is labelled as such.

| Model | Term | Estimate (SE) | $p$ | N |
|:---|:---|:---|:---|:---|
| Model | Term | Estimate (SE) | $p$ | N |
| Extensive / intensive | Any ancestry | 0.104 (0.026) | \<0.001 | 300,424 |
| Extensive / intensive | Centred log ancestry | 0.031 (0.008) | \<0.001 | 300,424 |
| Extensive / intensive | $g$(foreign-born) | 0.341 (0.039) | \<0.001 | 300,424 |
| Extensive / intensive | Log distance | -1.038 (0.286) | \<0.001 | 300,424 |
| Linear shares | Ancestry share | 0.360 (0.316) | 0.257 | 300,424 |
| Linear shares | Foreign-born share | 19.757 (7.410) | 0.009 | 300,424 |
| Linear shares | Log distance | -1.015 (0.235) | \<0.001 | 300,424 |
| Positive cells | Log ancestry | 0.054 (0.007) | \<0.001 | 119,895 |
| Positive cells | $g$(foreign-born) | 0.363 (0.037) | \<0.001 | 119,895 |
| Positive cells | Log distance | -0.775 (0.242) | 0.002 | 119,895 |
| PPML | $g$(ancestry) | 0.220 (0.024) | \<0.001 | 300,424 |
| PPML | $g$(foreign-born) | 0.483 (0.039) | \<0.001 | 300,424 |
| PPML | Log distance | -0.875 (0.238) | \<0.001 | 300,424 |
| MOE below estimate | $g$(ancestry) | 0.174 (0.023) | \<0.001 | 64,738 |
| MOE below estimate | $g$(foreign-born) | 0.394 (0.054) | \<0.001 | 64,738 |
| MOE below estimate | Log distance | -0.717 (0.176) | \<0.001 | 64,738 |
| MOE below half estimate | $g$(ancestry) | 0.236 (0.029) | \<0.001 | 33,268 |
| MOE below half estimate | $g$(foreign-born) | 0.359 (0.072) | \<0.001 | 33,268 |
| MOE below half estimate | Log distance | -0.505 (0.178) | 0.006 | 33,268 |
| Population at least 20,000 | $g$(ancestry) | 0.129 (0.020) | \<0.001 | 176,438 |
| Population at least 20,000 | $g$(foreign-born) | 0.417 (0.043) | \<0.001 | 176,438 |
| Population at least 20,000 | Log distance | -0.935 (0.278) | 0.001 | 176,438 |
| All models use county-by-origin-continent and state-by-origin fixed effects, distance and matched foreign-born controls, with county/partner clustering. Estimates have their own exposure units; $g(x)=\log(1+1000x)$. OLS uses log SCI; PPML uses SCI levels. N is post-estimation support. The input contains 303,715 cells; 300,424 remain in the unscreened L3 estimates (3,196 counties, 94 origins). Both relative-MOE screens select on the estimated ancestry count. Their input/final counts are 67,366/64,738 (MOE below estimate) and 35,999/33,268 (MOE below half estimate). The population screen has 178,410/176,438 cells. Composite MOEs ignore covariance across categories. |  |  |  |  |

County margins: full preferred-design results

| c   | Estimate | Std. error | p-value | Std. effect | N    | Counties | Partners |
|:----|:---------|:-----------|:--------|:------------|:-----|:---------|:---------|
|     |          |            |         |             |      |          |          |
| c   | Estimate | Std. error | p-value | Std. effect | N    | Counties | Partners |
|     |          |            | \<0.001 |             | ,620 | ,196     |          |
|     |          |            | \<0.001 |             | ,620 | ,196     |          |
|     |          |            | \<0.001 |             | ,620 | ,196     |          |
|     |          |            | \<0.001 |             | ,620 | ,196     |          |
|     |          |            |         |             |      |          |          |

County L2 sensitivity to the g-transform scale

| Model | Term | Estimate | SE | p | N | Origins | Proxy |
|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |
| Model | Term | Estimate | SE | p | N | Origins | Proxy |
| MOD1_religiosity | g(ancestry share) |  |  |  | ,704 |  | No |
| MOD1_religiosity | g(foreign-born share) |  |  |  | ,704 |  | No |
| MOD1_religiosity | log distance |  |  |  | ,704 |  | No |
| MOD1_religiosity | g(ancestry) x z(importance of God) |  |  |  | ,704 |  | No |
| MOD2_national_pride_proxy | g(ancestry share) |  |  |  | ,508 |  | Yes |
| MOD2_national_pride_proxy | g(foreign-born share) |  |  | $<0.001$ | ,508 |  | Yes |
| MOD2_national_pride_proxy | log distance |  |  |  | ,508 |  | Yes |
| MOD2_national_pride_proxy | g(ancestry) x z(national-pride proxy) |  |  |  | ,508 |  | Yes |
|  |  |  |  |  |  |  |  |

Origin-level moderator results

## Matched African origins and HHI jackknife

The 13 partner-specific SSA slopes use 999 null-imposed state-level Rademacher draws. These concern matched contemporary ancestry, not the generic-African vector.

| Origin | Beta | SE  | Analytic p | Wild-cluster p | N    | States | Draws |
|:-------|:-----|:----|:-----------|:---------------|:-----|:-------|:------|
|        |      |     |            |                |      |        |       |
| Origin | Beta | SE  | Analytic p | Wild-cluster p | N    | States | Draws |
| CV     |      |     |            |                | ,196 |        |       |
| ET     |      |     | $<0.001$ |                | ,196 |        |       |
| GH     |      |     |            |                | ,196 |        |       |
| KE     |      |     |            |                | ,196 |        |       |
| LR     |      |     |            |                | ,196 |        |       |
| NG     |      |     | $<0.001$ |                | ,196 |        |       |
| SN     |      |     |            |                | ,196 |        |       |
| SL     |      |     |            |                | ,196 |        |       |
| SO     |      |     |            |                | ,196 |        |       |
| ZA     |      |     |            |                | ,196 |        |       |
| SD     |      |     | $<0.001$ |                | ,196 |        |       |
| UG     |      |     |            |                | ,196 |        |       |
| ZW     |      |     |            |                | ,196 |        |       |
|        |      |     |            |                |      |        |       |

Matched contemporary SSA partner slopes

| Model       | Dropped origin | Interaction | SE  | p   | N    |
|:------------|:---------------|:------------|:----|:----|:-----|
|             |                |             |     |     |      |
| Model       | Dropped origin | Interaction | SE  | p   | N    |
| HHI_main    |                |             |     |     | ,715 |
| HHI_drop_DE | DE             |             |     |     | ,518 |
| HHI_drop_MX | MX             |             |     |     | ,518 |
| HHI_drop_GB | GB             |             |     |     | ,518 |
| HHI_drop_IE | IE             |             |     |     | ,518 |
| HHI_drop_IT | IT             |             |     |     | ,518 |
| HHI_drop_PL | PL             |             |     |     | ,518 |
| HHI_drop_FR | FR             |             |     |     | ,518 |
| HHI_drop_IN | IN             |             |     |     | ,518 |
| HHI_drop_NO | NO             |             |     |     | ,518 |
| HHI_drop_SE | SE             |             |     |     | ,518 |
|             |                |             |     |     |      |

Origin-HHI interaction jackknife

The leave-county-out contiguous co-ethnic density level is positive (0.393, SE 0.038), while its interaction with own-county ancestry is negative ($-0.061$, SE 0.012). This local margin should not be collapsed into the positive national-HHI interaction.

# Historical data

## County matching and universe boundaries

Historical counties are assigned to modern FIPS by code and then by unique normalised county plus state name. There is no areal interpolation. Unmatched rows are dropped, and only an exact 1880–2022 name/state subset is called stable.

| Year | Rows | Code | Name+state | Unmatched | Row match pct | Population match pct |
|:-----|:-----|:-----|:-----------|:----------|:--------------|:---------------------|
|      |      |      |            |           |               |                      |
| Year | Rows | Code | Name+state | Unmatched | Row match pct | Population match pct |
|      | ,634 | ,613 |            |           |               |                      |
|      | ,102 | ,079 |            |           |               |                      |
|      | ,316 | ,277 |            |           |               |                      |
|      | ,613 | ,493 |            |           |               |                      |
| ,890 | ,802 | ,772 |            |           |               |                      |
|      | ,916 | ,812 |            |           |               |                      |
|      | ,960 | ,938 |            |           |               |                      |
|      | ,080 | ,055 |            |           |               |                      |
|      | ,110 | ,083 |            |           |               |                      |
|      |      |      |            |           |               |                      |

NHGIS county match rates by vintage

| Year | Universe | Matched counties | Mapped foreign-born | Origins | Positive cells | Stable counties |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Year | Universe | Matched counties | Mapped foreign-born | Origins | Positive cells | Stable counties |
|  | all persons | ,234 | ,096,353 |  | ,654 | ,106 |
|  | all persons | ,465 | ,771,280 |  | ,902 | ,334 |
| ,890 | foreign-born persons | ,729 | ,651,189 |  | ,877 | ,346 |
|  | foreign-born persons | ,807 | ,332,374 |  | ,500 | ,350 |
|  | foreign-born white persons | ,930 | ,253,538 |  | ,355 | ,350 |
|  | white foreign-born persons | ,048 | ,193,716 |  | ,742 | ,350 |
|  | white population by country of birth | ,080 | ,811,501 |  | ,401 | ,350 |
|  |  |  |  |  |  |  |

Historical birthplace universes and support

The supplied 1850 and 1860 extracts contain population totals but no detailed birthplace tables. The 1910–1930 birthplace tables cover white persons only and are not the primary snapshots. A blank cell inside a reported country table is zero; a country absent from a vintage is unavailable.

## Wave classification and stable counties

Peak decades maximise national reported foreign-born totals across available NHGIS vintages and ACS 2022. Because source universes change, this is a classification of reported waves, not a perfectly harmonised time series.

| Origin | Peak decade | Wave category | Peak national foreign-born total |
|:---|:---|:---|:---|
| *Origin peak-wave classification (continued)* |  |  |  |
| Origin | Peak decade | Wave category | Peak national foreign-born total |
| *Continued on next page* |  |  |  |
| AT | 1,920 | late_1920_1930 | 575,786 |
| BE | 1,920 | late_1920_1930 | 50,165 |
| DK | 1,920 | late_1920_1930 | 182,251 |
| FI | 1,920 | late_1920_1930 | 145,358 |
| GR | 1,920 | late_1920_1930 | 176,097 |
| LU | 1,920 | late_1920_1930 | 5,563 |
| GB | 1,930 | late_1920_1930 | 1,400,246 |
| IS | 1,930 | late_1920_1930 | 730 |
| IT | 1,930 | late_1920_1930 | 1,790,319 |
| LT | 1,930 | late_1920_1930 | 181,628 |
| NL | 1,930 | late_1920_1930 | 130,206 |
| PL | 1,930 | late_1920_1930 | 1,268,234 |
| DE | 1,890 | mass_1890_1910 | 2,784,894 |
| IE | 1,890 | mass_1890_1910 | 1,871,509 |
| CZ | 1,900 | mass_1890_1910 | 155,658 |
| CA | 1,910 | mass_1890_1910 | 2,371,349 |
| CH | 1,910 | mass_1890_1910 | 123,437 |
| HU | 1,910 | mass_1890_1910 | 495,477 |
| ME | 1,910 | mass_1890_1910 | 805 |
| NO | 1,910 | mass_1890_1910 | 401,667 |
| SE | 1,910 | mass_1890_1910 | 665,286 |
| AE | 2,022 | recent_2022 | 27,169 |
| AF | 2,022 | recent_2022 | 136,364 |
| AL | 2,022 | recent_2022 | 103,117 |
| AM | 2,022 | recent_2022 | 96,007 |
| AR | 2,022 | recent_2022 | 200,110 |
| AU | 2,022 | recent_2022 | 98,163 |
| AZ | 2,022 | recent_2022 | 24,930 |
| BA | 2,022 | recent_2022 | 106,359 |
| BB | 2,022 | recent_2022 | 51,525 |
| BD | 2,022 | recent_2022 | 271,479 |
| BG | 2,022 | recent_2022 | 74,305 |
| BO | 2,022 | recent_2022 | 80,173 |
| BR | 2,022 | recent_2022 | 552,373 |
| BS | 2,022 | recent_2022 | 35,359 |
| BT | 2,022 | recent_2022 | 48,568 |
| BY | 2,022 | recent_2022 | 71,687 |
| BZ | 2,022 | recent_2022 | 47,034 |
| CD | 2,022 | recent_2022 | 56,604 |
| CG | 2,022 | recent_2022 | 34,616 |
| CI | 2,022 | recent_2022 | 30,644 |
| CL | 2,022 | recent_2022 | 106,565 |
| CM | 2,022 | recent_2022 | 82,690 |
| CN | 2,022 | recent_2022 | 2,213,370 |
| CO | 2,022 | recent_2022 | 860,787 |
| CR | 2,022 | recent_2022 | 95,844 |
| CU | 2,022 | recent_2022 | 1,325,277 |
| CV | 2,022 | recent_2022 | 44,567 |
| DM | 2,022 | recent_2022 | 33,030 |
| DO | 2,022 | recent_2022 | 1,223,316 |
| DZ | 2,022 | recent_2022 | 32,064 |
| EC | 2,022 | recent_2022 | 480,873 |
| EG | 2,022 | recent_2022 | 221,329 |
| ER | 2,022 | recent_2022 | 50,543 |
| ES | 2,022 | recent_2022 | 120,953 |
| ET | 2,022 | recent_2022 | 275,476 |
| FJ | 2,022 | recent_2022 | 43,247 |
| FM | 2,022 | recent_2022 | 32,739 |
| FR | 2,022 | recent_2022 | 184,998 |
| GD | 2,022 | recent_2022 | 34,433 |
| GE | 2,022 | recent_2022 | 27,104 |
| GH | 2,022 | recent_2022 | 201,796 |
| GT | 2,022 | recent_2022 | 1,051,999 |
| GY | 2,022 | recent_2022 | 287,198 |
| HK | 2,022 | recent_2022 | 239,302 |
| HN | 2,022 | recent_2022 | 727,303 |
| HR | 2,022 | recent_2022 | 38,180 |
| HT | 2,022 | recent_2022 | 694,547 |
| ID | 2,022 | recent_2022 | 99,615 |
| IL | 2,022 | recent_2022 | 139,089 |
| IN | 2,022 | recent_2022 | 2,732,526 |
| IQ | 2,022 | recent_2022 | 234,088 |
| IR | 2,022 | recent_2022 | 391,354 |
| JM | 2,022 | recent_2022 | 785,998 |
| JO | 2,022 | recent_2022 | 88,074 |
| JP | 2,022 | recent_2022 | 342,380 |
| KE | 2,022 | recent_2022 | 158,590 |
| KH | 2,022 | recent_2022 | 149,355 |
| KR | 2,022 | recent_2022 | 1,034,299 |
| KW | 2,022 | recent_2022 | 35,679 |
| KZ | 2,022 | recent_2022 | 37,031 |
| LA | 2,022 | recent_2022 | 174,982 |
| LB | 2,022 | recent_2022 | 133,021 |
| LC | 2,022 | recent_2022 | 25,700 |
| LK | 2,022 | recent_2022 | 56,619 |
| LR | 2,022 | recent_2022 | 98,441 |
| LV | 2,022 | recent_2022 | 23,603 |
| MA | 2,022 | recent_2022 | 88,055 |
| MD | 2,022 | recent_2022 | 53,673 |
| MH | 2,022 | recent_2022 | 24,878 |
| MK | 2,022 | recent_2022 | 28,387 |
| MM | 2,022 | recent_2022 | 157,000 |
| MX | 2,022 | recent_2022 | 10,767,104 |
| MY | 2,022 | recent_2022 | 82,574 |
| NG | 2,022 | recent_2022 | 416,418 |
| NI | 2,022 | recent_2022 | 255,152 |
| NP | 2,022 | recent_2022 | 165,080 |
| PA | 2,022 | recent_2022 | 105,274 |
| PE | 2,022 | recent_2022 | 461,322 |
| PH | 2,022 | recent_2022 | 1,985,710 |
| PK | 2,022 | recent_2022 | 393,877 |
| PT | 2,022 | recent_2022 | 169,177 |
| RO | 2,022 | recent_2022 | 164,406 |
| RS | 2,022 | recent_2022 | 42,332 |
| RU | 2,022 | recent_2022 | 406,732 |
| SA | 2,022 | recent_2022 | 65,497 |
| SD | 2,022 | recent_2022 | 55,115 |
| SG | 2,022 | recent_2022 | 35,435 |
| SL | 2,022 | recent_2022 | 47,598 |
| SN | 2,022 | recent_2022 | 33,541 |
| SO | 2,022 | recent_2022 | 98,399 |
| SV | 2,022 | recent_2022 | 1,408,349 |
| SY | 2,022 | recent_2022 | 108,470 |
| TG | 2,022 | recent_2022 | 30,960 |
| TH | 2,022 | recent_2022 | 256,546 |
| TR | 2,022 | recent_2022 | 140,331 |
| TT | 2,022 | recent_2022 | 231,222 |
| TW | 2,022 | recent_2022 | 376,336 |
| TZ | 2,022 | recent_2022 | 28,683 |
| UA | 2,022 | recent_2022 | 383,359 |
| UG | 2,022 | recent_2022 | 36,662 |
| UY | 2,022 | recent_2022 | 51,485 |
| UZ | 2,022 | recent_2022 | 71,316 |
| VC | 2,022 | recent_2022 | 22,120 |
| VE | 2,022 | recent_2022 | 519,103 |
| VN | 2,022 | recent_2022 | 1,349,684 |
| YE | 2,022 | recent_2022 | 62,169 |
| ZA | 2,022 | recent_2022 | 117,055 |
| ZW | 2,022 | recent_2022 | 26,959 |
| *Notes:* Peak decade maximises the origin’s national reported foreign-born total across available NHGIS vintages and ACS 2022. Source universes change over time; 1910–1930 are white-only. |  |  |  |

Origin peak-wave classification

| Model | Term | Beta | SE | p | N | Counties | Origins |
|:---|:---|:---|:---|:---|:---|:---|:---|
| *Stable-county generation robustness (continued)* |  |  |  |  |  |  |  |
| Model | Term | Beta | SE | p | N | Counties | Origins |
| *Continued on next page* |  |  |  |  |  |  |  |
| G1_current_ancestry | g(current ancestry share) | 0.150 | 0.080 | 0.086 | 30,290 | 2,330 | 13 |
| G1_current_ancestry | log distance | -0.397 | 0.132 | 0.011 | 30,290 | 2,330 | 13 |
| G2_plus_current_FB | g(current ancestry share) | 0.093 | 0.031 | 0.011 | 30,290 | 2,330 | 13 |
| G2_plus_current_FB | g(current foreign-born share) | 0.277 | 0.090 | 0.009 | 30,290 | 2,330 | 13 |
| G2_plus_current_FB | log distance | -0.290 | 0.125 | 0.039 | 30,290 | 2,330 | 13 |
| G3_plus_Hist1880 | g(current ancestry share) | 0.092 | 0.031 | 0.011 | 30,290 | 2,330 | 13 |
| G3_plus_Hist1880 | g(current foreign-born share) | 0.277 | 0.090 | 0.010 | 30,290 | 2,330 | 13 |
| G3_plus_Hist1880 | g(HistStock 1880) | 0.013 | 0.011 | 0.263 | 30,290 | 2,330 | 13 |
| G3_plus_Hist1880 | log distance | -0.262 | 0.130 | 0.067 | 30,290 | 2,330 | 13 |
| G4_plus_Hist1900_joint | g(current ancestry share) | 0.090 | 0.032 | 0.015 | 30,290 | 2,330 | 13 |
| G4_plus_Hist1900_joint | g(current foreign-born share) | 0.277 | 0.090 | 0.010 | 30,290 | 2,330 | 13 |
| G4_plus_Hist1900_joint | g(HistStock 1880) | 0.007 | 0.009 | 0.434 | 30,290 | 2,330 | 13 |
| G4_plus_Hist1900_joint | g(HistStock 1900) | 0.009 | 0.014 | 0.501 | 30,290 | 2,330 | 13 |
| G4_plus_Hist1900_joint | log distance | -0.252 | 0.136 | 0.090 | 30,290 | 2,330 | 13 |
| *Notes:* Stable counties require exact equality of the 1880 NHGIS county and state names to their 2022 fields. Estimates closely track the full conservative-match sample. |  |  |  |  |  |  |  |

Stable-county generation robustness

## Public-data push–pull instrument

The instrument is a simplified adaptation of the logic in Burchardi et al. (2019), not a replication of their original instrument. For each origin and adjacent census decade, the push is the positive part of the change in its foreign-born stock outside the destination county’s census region. The pull is the county’s lagged share of US migrants from origins outside the focal origin’s continent. Their product is accumulated from a zero initial prediction in 1870 through 1930 and divided by county population in 1930. Each decade uses counties common to its two source censuses; negative net stock changes are set to zero. White-only birthplace universes after 1900 and changing country coverage prevent a fully harmonised flow interpretation.

Table A38 reports the resulting failed relevance check alongside OLS on the same support. The first stage explains essentially none of the within variation. The imprecise IV coefficient is not evidence of a negative ancestry effect. The historical-stock instruments likewise require an exclusion restriction that these data cannot verify; Anderson–Rubin inference addresses weak-instrument uncertainty conditional on validity, not violations of exclusion.

| Estimator       | Ancestry estimate (SE) | $p$   | N      |
|:----------------|:-----------------------|:--------|:-------|
| 2SLS            | -5.098 (21.233)        | 0.812   | 75,383 |
| Same-sample OLS | 0.084 (0.022)          | \<0.001 | 75,383 |

Public-data push–pull instrument: relevance and estimates

Outcome: log SCI; endogenous regressor: $g$(current ancestry share). Both models include current foreign-born share, distance, county and state-by-origin fixed effects, with county/partner clustering. Support: 3,030 counties, 25 origins. First-stage clustered Wald/rank F = 0.0705 ($p=0.791$); partial within $R^2=0.0000147$. The predicted stock has essentially no first-stage relevance.

# Infrastructure

## Per-origin intensity

The denominator is each origin’s 1900 migrant stock on common ARDA-matched county support. Greece’s ratio is large because most Greek immigration occurred after 1900, not because Greek migrants were uniquely hyper-institutional.

| Origin | migrants | Paper-years/1,000 | Church members/1,000 | Positive body-county cells/1,000 |
|:---|:---|:---|:---|:---|
|  |  |  |  |  |
| Origin | migrants | Paper-years/1,000 | Church members/1,000 | Positive body-county cells/1,000 |
| GR | ,366 |  | ,497.710 |  |
| NO | ,299 |  | ,290.460 |  |
| NL | ,001 |  |  |  |
| DE | ,601,618 |  |  |  |
| SE | ,883 |  |  |  |
| DK | ,962 |  |  |  |
| PL | ,773 |  |  |  |
| FI | ,033 |  |  |  |
|  |  |  |  |  |

Per-origin historical infrastructure intensity

## Full arrow results

Arrow 1 asks whether settlement predicts historical infrastructure. Arrow 2 asks whether infrastructure adds information about modern SCI conditional on current composition and historical stock; it is not mediation. Press models use 9–15 origin clusters. Church and combined models use only 4–8 partners (Arrow 2: seven), so their clustered inference is fragile. The main-paper Table 13 check enumerates all $2^7$ Rademacher sign patterns over partner clusters for the two Arrow 2 church rows; nulls remain compatible with conditional absorption, common dependence or measurement error.

| Variant | Arrow | Model | Term | Estimate | Std. error | CRVE p | Partner wild p | N | Partners |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |  |  |  |
| Variant | Arrow | Model | Term | Estimate | Std. error | CRVE p | Partner wild p | N | Partners |
| combined_std.\_sum | arrow1 | stock_separate | hist1880_g |  |  |  | – | ,775 |  |
| combined_std.\_sum | arrow1 | stock_1900_joint | hist1880_g |  |  |  | – | ,711 |  |
| combined_std.\_sum | arrow1 | stock_separate | hist1900_g |  |  |  | – | ,071 |  |
| combined_std.\_sum | arrow1 | stock_1900_joint | hist1900_g |  |  |  | – | ,711 |  |
| combined_std.\_sum | arrow2 | modern_SCI_full_chain | infra­structure_index |  |  |  |  | ,312 |  |
| ethnic_church_members | arrow2 | modern_SCI_full_chain | church_g |  |  |  |  | ,312 |  |
| ethnic_church_members | arrow1 | stock_separate | hist1880_g |  |  | \<0.001 | – | ,775 |  |
| ethnic_church_members | arrow1 | stock_1900_joint | hist1880_g |  |  |  | – | ,711 |  |
| ethnic_church_members | arrow1 | stock_separate | hist1900_g |  |  |  | – | ,071 |  |
| ethnic_church_members | arrow1 | stock_1900_joint | hist1900_g |  |  |  | – | ,711 |  |
| press_paper_years | arrow1 | stock_separate | hist1880_g |  |  |  | – | ,140 |  |
| press_paper_years | arrow1 | stock_1900_joint | hist1880_g |  |  |  | – | ,996 |  |
| press_paper_years | arrow1 | stock_separate | hist1900_g |  |  |  | – | ,910 |  |
| press_paper_years | arrow1 | stock_1900_joint | hist1900_g |  |  | \<0.001 | – | ,996 |  |
| press_paper_years | arrow2 | modern_SCI_full_chain | paper_g |  |  |  | – | ,322 |  |
| press_paper_years | arrow1 | stock_1900_joint | stock = 1900 stock = 0 |  | – | \<0.001 | – | ,996 |  |
| ethnic_church_members | arrow1 | stock_1900_joint | stock = 1900 stock = 0 |  | – | \<0.001 | – | ,711 |  |
| combined_std.\_sum | arrow1 | stock_1900_joint | stock = 1900 stock = 0 |  | – | \<0.001 | – | ,711 |  |
|  |  |  |  |  |  |  |  |  |  |

Full infrastructure formation and conditional-association results

# South Africa

## Partner sets and record-linkage selection

The 14-partner set comprises Austria, Belgium, Denmark, France, Germany, Ireland, Italy, the Netherlands, Norway, Portugal, Spain, Sweden, Switzerland and the United Kingdom. Robustness reports all 40 European partners and an 11-partner set excluding Denmark, Norway and Sweden; Finland was never in the baseline 14. The slave linkage has 914 matched and 35,503 unmatched records (2.51%). The algebraic sensitivity interval, $[0.001,0.096]$, is not an identified re-estimate.

| Model | Term | Estimate | SE | p | N | Districts | Partners | Language control |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| *Full South Africa partner-set robustness (continued)* |  |  |  |  |  |  |  |  |
| Model | Term | Estimate | SE | p | N | Districts | Partners | Language control |
| *Continued on next page* |  |  |  |  |  |  |  |  |
| current_14_full_binary | pct_white | 10.644 | 0.314 | $<0.001$ | 728 | 52 | 14 | binary common_lang |
| current_14_full_binary | log_pop | 0.143 | 0.022 | $<0.001$ | 728 | 52 | 14 | binary common_lang |
| current_14_full_binary | common_lang | 0.429 | 0.079 | $<0.001$ | 728 | 52 | 14 | binary common_lang |
| current_14_full_continuous | pct_white | 10.909 | 0.293 | $<0.001$ | 728 | 52 | 14 | continuous pct_linked_lang |
| current_14_full_continuous | log_pop | 0.160 | 0.022 | $<0.001$ | 728 | 52 | 14 | continuous pct_linked_lang |
| current_14_full_continuous | pct_linked_lang | 1.108 | 0.195 | $<0.001$ | 728 | 52 | 14 | continuous pct_linked_lang |
| current_14_cape_binary | pct_white | 10.348 | 0.380 | $<0.001$ | 196 | 14 | 14 | binary common_lang |
| current_14_cape_binary | log_pop | 0.085 | 0.037 | 0.021 | 196 | 14 | 14 | binary common_lang |
| current_14_cape_binary | common_lang | 0.213 | 0.116 | 0.069 | 196 | 14 | 14 | binary common_lang |
| current_14_cape_continuous | pct_white | 10.229 | 0.345 | $<0.001$ | 196 | 14 | 14 | continuous pct_linked_lang |
| current_14_cape_continuous | log_pop | 0.096 | 0.035 | 0.007 | 196 | 14 | 14 | continuous pct_linked_lang |
| current_14_cape_continuous | pct_linked_lang | 1.210 | 0.184 | $<0.001$ | 196 | 14 | 14 | continuous pct_linked_lang |
| all_Europe_full_binary | pct_white | 10.431 | 0.176 | $<0.001$ | 2,080 | 52 | 40 | binary common_lang |
| all_Europe_full_binary | log_pop | 0.163 | 0.012 | $<0.001$ | 2,080 | 52 | 40 | binary common_lang |
| all_Europe_full_binary | common_lang | 0.439 | 0.074 | $<0.001$ | 2,080 | 52 | 40 | binary common_lang |
| all_Europe_full_continuous | pct_white | 10.521 | 0.172 | $<0.001$ | 2,080 | 52 | 40 | continuous pct_linked_lang |
| all_Europe_full_continuous | log_pop | 0.170 | 0.012 | $<0.001$ | 2,080 | 52 | 40 | continuous pct_linked_lang |
| all_Europe_full_continuous | pct_linked_lang | 1.186 | 0.189 | $<0.001$ | 2,080 | 52 | 40 | continuous pct_linked_lang |
| all_Europe_cape_binary | pct_white | 9.978 | 0.242 | $<0.001$ | 560 | 14 | 40 | binary common_lang |
| all_Europe_cape_binary | log_pop | 0.091 | 0.021 | $<0.001$ | 560 | 14 | 40 | binary common_lang |
| all_Europe_cape_binary | common_lang | 0.247 | 0.106 | 0.020 | 560 | 14 | 40 | binary common_lang |
| all_Europe_cape_continuous | pct_white | 9.945 | 0.235 | $<0.001$ | 560 | 14 | 40 | continuous pct_linked_lang |
| all_Europe_cape_continuous | log_pop | 0.095 | 0.021 | $<0.001$ | 560 | 14 | 40 | continuous pct_linked_lang |
| all_Europe_cape_continuous | pct_linked_lang | 1.258 | 0.175 | $<0.001$ | 560 | 14 | 40 | continuous pct_linked_lang |
| current_minus_Nordics_full_binary | pct_white | 10.356 | 0.357 | $<0.001$ | 572 | 52 | 11 | binary common_lang |
| current_minus_Nordics_full_binary | log_pop | 0.155 | 0.023 | $<0.001$ | 572 | 52 | 11 | binary common_lang |
| current_minus_Nordics_full_binary | common_lang | 0.447 | 0.079 | $<0.001$ | 572 | 52 | 11 | binary common_lang |
| current_minus_Nordics_full_continuous | pct_white | 10.705 | 0.326 | $<0.001$ | 572 | 52 | 11 | continuous pct_linked_lang |
| current_minus_Nordics_full_continuous | log_pop | 0.178 | 0.024 | $<0.001$ | 572 | 52 | 11 | continuous pct_linked_lang |
| current_minus_Nordics_full_continuous | pct_linked_lang | 1.162 | 0.196 | $<0.001$ | 572 | 52 | 11 | continuous pct_linked_lang |
| current_minus_Nordics_cape_binary | pct_white | 10.148 | 0.454 | $<0.001$ | 154 | 14 | 11 | binary common_lang |
| current_minus_Nordics_cape_binary | log_pop | 0.087 | 0.040 | 0.032 | 154 | 14 | 11 | binary common_lang |
| current_minus_Nordics_cape_binary | common_lang | 0.233 | 0.120 | 0.055 | 154 | 14 | 11 | binary common_lang |
| current_minus_Nordics_cape_continuous | pct_white | 10.013 | 0.397 | $<0.001$ | 154 | 14 | 11 | continuous pct_linked_lang |
| current_minus_Nordics_cape_continuous | log_pop | 0.101 | 0.038 | 0.009 | 154 | 14 | 11 | continuous pct_linked_lang |
| current_minus_Nordics_cape_continuous | pct_linked_lang | 1.246 | 0.186 | $<0.001$ | 154 | 14 | 11 | continuous pct_linked_lang |
| *Notes:* The primary selection uses 14 historically salient Western/Northern European partners. Robustness uses all 40 European SCI partners and an 11-partner version excluding Denmark, Norway and Sweden; Finland was never in the baseline 14. |  |  |  |  |  |  |  |  |

Full South Africa partner-set robustness

| Section | Variable | Test | Statistic | p | Note |
|:---|:---|:---|:---|:---|:---|
| *Slave-record match-rate selection tests (continued)* |  |  |  |  |  |
| Section | Variable | Test | Statistic | p | Note |
| *Continued on next page* |  |  |  |  |  |
| distribution | origin_recorded | Pearson chi-square | 6,303.700 | $<0.001$ | Record-level distribution; p-value repeated across category rows |
| distribution | owner_district | Pearson chi-square | 1,121.640 | $<0.001$ | Record-level distribution; p-value repeated across category rows |
| distribution | owner_huguenot_class | Pearson chi-square | 87.847 | $<0.001$ | Record-level distribution; p-value repeated across category rows |
| distribution | owner_british_class | Pearson chi-square | 8.119 | 0.004 | Record-level distribution; p-value repeated across category rows |
| continuous_summary | slaves_per_owner | two-sample KS | 0.154 | $<0.001$ | Record-weighted; Num_slaves repeats within owners |
| bounding | district_origin_SCI_gradient | algebraic mixture sensitivity | – | – | HC1 model: log SCI on matched origin share, log Coloured share, log population, partner FE |
| *Notes:* The linkage contains 914 matched and 35,503 unmatched records (2.51 percent matched). Recorded-origin and owner-district distributions differ at p\<0.001, as does the slaves-per-owner KS test. Algebraic mixture bounds are sensitivity calculations, not identified re-estimates. |  |  |  |  |  |

Slave-record match-rate selection tests

## Language retention

The 2022 district extract has 17 named categories. Tamil, Hindi, Gujarati, Telugu, Malagasy, Makhuwa and Malay are absent as named categories and can enter only “Other.” This is a classification-level finding, not proof of zero speakers.

| Model | Design | Term | Estimate | SE | p | N | Outcome |
|:---|:---|:---|:---|:---|:---|:---|:---|
| *Full South Africa language-retention results (continued)* |  |  |  |  |  |  |  |
| Model | Design | Term | Estimate | SE | p | N | Outcome |
| *Continued on next page* |  |  |  |  |  |  |  |
| afrikaans_vs_white_all52 | all districts | (Intercept) | 2.090 | 0.463 | $<0.001$ | 52 | Afrikaans |
| afrikaans_vs_white_all52 | all districts | pct_white | 2.730 | 0.373 | $<0.001$ | 52 | Afrikaans |
| afrikaans_vs_white_all52 | all districts | log_pop | -0.154 | 0.033 | $<0.001$ | 52 | Afrikaans |
| english_vs_white_all52 | all districts | (Intercept) | -0.435 | 0.142 | 0.004 | 52 | English |
| english_vs_white_all52 | all districts | pct_white | 0.683 | 0.130 | $<0.001$ | 52 | English |
| english_vs_white_all52 | all districts | log_pop | 0.032 | 0.010 | 0.003 | 52 | English |
| afrikaans_vs_nonbrit_owner_cape | Cape; non-British owner-surname share is a proxy, not a validated Dutch dictionary | (Intercept) | 5.242 | 0.610 | $<0.001$ | 14 | Afrikaans |
| afrikaans_vs_nonbrit_owner_cape | Cape; non-British owner-surname share is a proxy, not a validated Dutch dictionary | pct_nonbrit_owner_proxy | -3.171 | 0.762 | 0.002 | 14 | Afrikaans |
| afrikaans_vs_nonbrit_owner_cape | Cape; non-British owner-surname share is a proxy, not a validated Dutch dictionary | pct_white | 2.706 | 0.545 | $<0.001$ | 14 | Afrikaans |
| afrikaans_vs_nonbrit_owner_cape | Cape; non-British owner-surname share is a proxy, not a validated Dutch dictionary | log_pop | -0.153 | 0.031 | $<0.001$ | 14 | Afrikaans |
| afrikaans_vs_huguenot_owner_cape | Cape | (Intercept) | 2.285 | 0.656 | 0.006 | 14 | Afrikaans |
| afrikaans_vs_huguenot_owner_cape | Cape | pct_huguenot_owner | 0.823 | 0.349 | 0.040 | 14 | Afrikaans |
| afrikaans_vs_huguenot_owner_cape | Cape | pct_white | 2.551 | 0.815 | 0.011 | 14 | Afrikaans |
| afrikaans_vs_huguenot_owner_cape | Cape | log_pop | -0.170 | 0.051 | 0.007 | 14 | Afrikaans |
| english_vs_brit_owner_cape | Cape | (Intercept) | -0.655 | 0.261 | 0.031 | 14 | English |
| english_vs_brit_owner_cape | Cape | pct_brit_owner_any | 0.499 | 0.285 | 0.111 | 14 | English |
| english_vs_brit_owner_cape | Cape | pct_white | 0.609 | 0.161 | 0.004 | 14 | English |
| english_vs_brit_owner_cape | Cape | log_pop | 0.049 | 0.020 | 0.034 | 14 | English |
| *Notes:* The 2022 classification names no Tamil, Hindi, Gujarati, Telugu, Malagasy, Makhuwa or Malay category. This is a classification-level absence, not a claim of zero speakers. The non-British surname share is a proxy, not a validated Dutch dictionary. |  |  |  |  |  |  |  |

Full South Africa language-retention results

## Farm-name robustness

Farm names are noisier than surnames because Dutch naming conventions dominated the Cape. Among 41 uniquely matched Huguenot-associated farms, 27 (65.9%) are classified as Dutch and 14 (34.1%) as French.

|                         | Baseline | \+ English | \+ French | \+ Both | Kitchen sink |
|:------------------------|:--------:|:----------:|:---------:|:-------:|:------------:|
| White share             |  0.785   |   0.818    |   0.775   |  0.806  |    0.654     |
|                         | (0.027)  |  (0.028)   |  (0.026)  | (0.028) |   (0.031)    |
| English farm-name share |    –     |   0.045    |     –     |  0.040  |    0.023     |
|                         |    –     |  (0.011)   |     –     | (0.012) |   (0.012)    |
| French farm-name share  |    –     |     –      |   0.021   |  0.017  |    0.012     |
|                         |    –     |     –      |  (0.006)  | (0.006) |   (0.006)    |
| Observations            |   196    |    196     |    196    |   196   |     294      |

Cape Colony farm-name robustness

*Notes:* Outcome is log SCI. Specifications include population, partner fixed effects and common language. Shares are classified from 5,503 Cape farm polygons. HC1 standard errors are in parentheses. Surnames provide cleaner wave attribution.

# Australasia

## New Zealand

The 1881 birthplaces are aggregated to 29 districts. The UK-born share predicts UK SCI in the single-partner cross-section, but not with district and partner fixed effects. China is absent from the regional SCI source.

| Model                            | Estimate  | SE  | Asymptotic p | Heuristic p | N   |
|:---------------------------------|:----------|:----|:-------------|:------------|:----|
|                                  |           |     |              |             |     |
| Model                            | Estimate  | SE  | Asymptotic p | Heuristic p | N   |
| UK-born to GB                    |           |     | \<0.001      |             |     |
| English-born to GB               |           |     |              | –           |     |
| Scottish-born to GB              |           |     |              | –           |     |
| Irish-born to IE                 |           |     |              | –           |     |
| Stacked, partner FE              |           |     |              | –           |     |
| Stacked, district and partner FE | -9.77e-04 |     |              | –           |     |
|                                  |           |     |              |             |     |

New Zealand district birthplace results

| Model               | Estimate | SE  | Asymptotic p | Heuristic p | N   |
|:--------------------|:---------|:----|:-------------|:------------|:----|
|                     |          |     |              |             |     |
| Model               | Estimate | SE  | Asymptotic p | Heuristic p | N   |
| UK-born to GB       |          |     | \<0.001      |             |     |
| English-born to GB  |          |     |              |             |     |
| Scottish-born to GB |          |     |              | –           |     |
| Irish-born to IE    |          |     |              | –           |     |
|                     |          |     |              |             |     |

New Zealand region-level birthplace results

## Australia’s convict/free comparison

The sample combines 13 New Zealand regions and five Australian colonies. New South Wales and Tasmania are penal; South Australia, Victoria, Queensland and New Zealand are free under the primary-transportation definition.

| Model | Design | Estimate | SE | Asymptotic p | Heuristic p | N |
|:---|:---|:---|:---|:---|:---|:---|
|  |  |  |  |  |  |  |
| Model | Design | Estimate | SE | Asymptotic p | Heuristic p | N |
| Pooled UK-born | NZ regions plus AU colonies |  |  |  | – |  |
| UK-born main effect | Convict-intensity interaction |  |  |  | – |  |
| UK-born x convict share | Convict-intensity interaction |  |  |  |  |  |
| UK-born, free | Free/penal split |  |  |  | – |  |
| UK-born, penal | Free/penal split |  |  |  | – |  |
|  |  |  |  |  |  |  |

Australasia: convict-intensity and free/penal comparisons

# Additional robustness

## Log-OLS, PPML and Gamma diagnostics

The positive-cell estimator battery in Table A8 reports log-OLS, PPML and Gamma PML on a common sample. The simulation-validated CVMR, extended-Park and G-PPML results are reported in Table A11. They do not select a unique preferred functional form: the country-level magnitude and statistical precision are treated as functional-form-sensitive.

## Religion before country fixed effects

| Regressor          | Gravity       | Add religion   | Add country FE |
|:-------------------|:--------------|:---------------|:---------------|
| Ancestry           | 0.232 (0.038) | 0.226 (0.037)  | 0.137 (0.031)  |
| Religious distance | –             | -0.602 (0.213) | -0.959 (0.158) |
| N                  | 14,026        | 14,026         | 14,026         |

Religion before country fixed effects: common sample

Outcome: log SCI. All columns use the same complete-case, non-singleton support and include log distance, contiguity, common official language and colonial ties. Religious distance is the year-2000 population-weighted PSW measure. Column 3 adds country-member fixed effects. Parentheses contain two-way country-clustered standard errors. Religion remains included; coefficient changes are not a criterion for excluding it and do not identify its causal role.

## Variance inflation factors

| Regressor           |  VIF | Regressor           |  VIF |
|:--------------------|-----:|:--------------------|-----:|
| Ancestry            | 1.22 | Folklore similarity | 1.80 |
| Genetic distance    | 1.89 | Pre-1870 trade      | 1.34 |
| Linguistic distance | 1.79 | Colonial-era trade  | 1.69 |
| Religious distance  | 1.25 | Post-war trade      | 1.28 |
| Log distance        | 1.81 | Contiguity          | 1.27 |
| Colonial tie        | 1.12 | Maximum             | 1.89 |

Variance inflation factors, kitchen-sink horse race

*Notes:* Country fixed effects are excluded. All VIFs are below two.

## Facebook-penetration subsamples

|  | Full sample | Approx. audience $\geq25\%$ | Approx. audience $\geq50\%$ |
|:---|---:|---:|---:|
| Ancestry coefficient | 0.144 | 0.189 | 0.158 |
| Standard error | 0.031 | 0.036 | 0.032 |
| Observations | 14,026 | 859 | 593 |

Baseline on approximate Facebook-audience subsamples

*Notes:* Thresholds use *approximate audience figures*, not an audited country-level users file. This is a labelled sensitivity check, not observed penetration. The 75% cutoff leaves fewer than 100 pairs.

## Alternative constructions

|                      | Maximum |    Sum | Product |    Log |
|:---------------------|--------:|-------:|--------:|-------:|
| Ancestry coefficient |   1.546 |  1.549 |   194.7 |  0.144 |
| Standard error       |   0.672 |  0.671 |   147.1 |  0.031 |
| Within $R^2$       |   0.558 |  0.558 |   0.557 |  0.560 |
| Observations         |  14,026 | 14,026 |  14,026 | 14,026 |

Alternative ancestry constructions

*Notes:* Outcome is log SCI with gravity, country fixed effects and two-way country clustering. Reciprocal counts depend on the sample and mapping: the prepared support has 41 non-ambiguous voluntary reciprocal dyads, of which 19 survive complete-case and fixed-effect singleton removal in the joint model.

## Specification sensitivity

The figure reports ancestry coefficients under alternative controls, samples and transformations. Linear shares and log-like shares have different scales and are shown in separate panels. Intervals use two-way country clustering.

*[Figure not reproduced here — see JF_UprootedMigrationCoercion_sup_v2.pdf]*
Ancestry coefficients using (a) linear shares and (b) $\log(1+1000x)$. Whiskers show 95 percent normal-reference intervals with two-way country clustering; scales differ.

# References

Bailey, Michael, Ruiqing Cao, Theresa Kuchler, Johannes Stroebel, and Arlene Wong. 2018. “Social Connectedness: Measurement, Determinants, and Effects.” *Journal of Economic Perspectives* 32 (3): 259–80.

Burchardi, Konrad B., Thomas Chaney, and Tarek A. Hassan. 2019. “Migrants, Ancestors, and Foreign Investments.” *Review of Economic Studies* 86 (4): 1448–86.

Grammich, Clifford A., Erica Dollhopf, Mary Gautier, et al. 2023. *U.s. Religion Census: Religious Congregations and Membership Study, 2020 (County File)*. Data distributed by the Association of Religion Data Archives. <https://doi.org/10.17605/OSF.IO/ET2A5>.

Mayer, Thierry, and Soledad Zignago. 2011. *Notes on CEPII’s Distances Measures: The GeoDist Database*. Nos. 2011-25. CEPII. <https://www2.cepii.fr/PDF_PUB/wp/2011/wp2011-25.pdf>.

Pellegrino, Bruno, Enrico Spolaore, and Romain Wacziarg. 2025. “Barriers to Global Capital Allocation.” *The Quarterly Journal of Economics* 140 (4): 3067–131. <https://doi.org/10.1093/qje/qjaf031>.

Putterman, Louis, and David N. Weil. 2010. “Post-1500 Population Flows and the Long-Run Determinants of Economic Growth and Inequality.” *Quarterly Journal of Economics* 125 (4): 1627–82.

Tong, Yunping. 2026. *Religious Diversity Around the World*. Pew Research Center. <https://www.pewresearch.org/religion/2026/02/12/religious-diversity-around-the-world/>.

US Census Bureau. 2015. *American Community Survey 5-Year Estimates: Table B16001, Language Spoken at Home by Ability to Speak English for the Population 5 Years and over*. 2011–2015 county estimates. <https://api.census.gov/data/2015/acs/acs5/groups/B16001.html>.

US Census Bureau. 2016. *Note for Language Spoken at Home from the 2016 American Community Survey*. <https://www.census.gov/content/dam/Census/programs-surveys/acs/tech-doc/user-notes/2016_Language_User_Note.pdf>.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: Supplementary material for Fourie, Johan. 2026. “Uprooted: Migration, Coercion, and the Roots of Social Connectedness.” Working Paper, Department of Economics, Stellenbosch University. This paper was prepared with the assistance of generative artificial intelligence: Anthropic’s Claude Fable and OpenAI’s Codex Sol and Codex Astra. Cite the paper, not this appendix.
