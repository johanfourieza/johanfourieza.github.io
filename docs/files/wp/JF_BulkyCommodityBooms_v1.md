---
abstract: |
  Commodity booms can contract other exports through competition for domestic trade infrastructure – a Dutch-Disease channel distinct from factor prices and the real exchange rate. I develop a multi-sector, multi-corridor Ricardo–Viner model where exporters buy corridor services competitively; booms change their scarcity prices. The central result is an observable incidence formula: for any two non-booming sectors, the difference in normalized export-supply responses equals the negative of the difference in freight-cost shares, weighted by proportional corridor-price changes. It requires shared capacity – binding in the hard model, utilization-sensitive under smooth congestion – and is unchanged by the spending channel. A three-sector case yields the *Bulky Wedge*: when the boom raises the shared corridor price, high-exposure tradables contract in normalized supply relative to low-exposure tradables. Under domestic auction and rebate, scarcity prices measure the marginal social value of capacity. A North Dakota oil-by-rail calibration is consistent with the estimated wheat-shipment decline at conventional supply elasticities.
author:
- Johan Fourie[^1]
bibliography: references.bib
reference-section-title: References
title: "Bulky: Commodity Booms and Shared Transport Capacity[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_BulkyCommodityBooms_v1.pdf.


**Keywords:** Dutch Disease; commodity booms; trade infrastructure; congestion; transport networks; export composition

**JEL codes:** F11; F41; O13; R41

# Introduction

A commodity boom can contract a country’s other export sectors. The canonical Dutch-Disease account works through resource movement and spending: the booming sector bids up mobile factors and, with non-tradables, raises their relative price and so reduces the returns to other tradables (Corden and Neary 1982; Wijnbergen 1984). This paper studies a distinct but complementary margin. Exporting itself requires a rival domestic input – capacity on rail lines, roads, terminals and ports. What happens when the booming and non-booming sectors compete for that input?

Scarce corridor capacity creates an endogenous component of delivered trade costs. A boom changes the market-clearing prices of rail paths, terminal slots and other corridor services. Those prices enter a sector’s net export return in proportion to its use of each affected node. The resulting incidence can therefore differ sharply among tradables that face the same wage and real exchange rate. I call this relative incidence the *Bulky Wedge*. “Bulky” describes exposure to scarce corridor services rather than an immutable commodity class: a crop can be the booming sector while a mineral shipped on a dedicated line shares little capacity with other exports.

The first contribution is a sufficient-statistics incidence decomposition for a corridor system with fixed sector–corridor exposure; routing and modal substitution are held fixed throughout. In a small open Ricardo–Viner economy with many sectors and corridors, sector $i$ earns the effective export price $p_i-\boldsymbol\theta_i'\boldsymbol\tau$, where $\boldsymbol\theta_i$ is its vector of corridor-service requirements and $\boldsymbol\tau$ is the vector of competitive slot prices. A boom changes $\boldsymbol\tau$. For any two sectors not directly shocked, their normalized relative export-supply response is exactly the negative of their difference in effective exposure, projected onto the scarcity-price response. This decomposition separates three objects that are often conflated: the primitive export boom, the network’s equilibrium response and the cross-sector incidence of that response. The formula also has an exact statement in observables: the projected exposure difference becomes the difference in corridor-level freight-cost shares weighted by the proportional changes in corridor prices. Because cost shares, freight-price changes and supply elasticities are measurable, the incidence prediction can be taken to data without estimating the model’s primitives. The capacity market itself has a familiar formal structure – each corridor constraint is a quota on a linear combination of outputs, and the slot price is the competitively determined license price – and Section [2](#sec:model) states explicitly what the trade application adds to that structure.

The result is conditional in an economically important way. A boom need not raise every corridor price. Its effect depends on where the booming sector loads the network, how other sectors use the same nodes and how the active capacity constraints interact. Once the boom raises the price of a particular corridor service, that corridor contributes a relative contraction to the sectors that require more of it. The complete pairwise ranking sums the terms of every active corridor: it is signed outright when the priced corridor is the only active one or when the remaining terms do not offset it. Slack capacity supplies no scarcity-price channel. Dedicated capacity removes the direct shared-node term. A common labour market and sectors spanning several corridors can still transmit indirect effects. The formula is also robust across environments: it retains its exact form when a non-tradable sector reintroduces the classical spending channel and when the hard capacity constraint is replaced by smooth congestion.

The second contribution is to connect this general formula to Dutch Disease. A three-sector, one-corridor special case distinguishes the booming sector, another sector using the same corridor, and a low-exposure tradable. It provides exact conditions under which a price boom raises both the wage and the slot price, expands the booming sector, contracts both non-booming sectors and makes the shared-corridor sector contract more. The special case also shows why the congestion response must be proved rather than assumed: in a legitimate interior region, reallocation away from a very corridor-intensive non-booming sector can instead lower the slot price.

The third contribution concerns capacity and welfare. Expanding a binding corridor lowers its own slot price. The complete export wedge need not be monotone in capacity because exposure, equilibrium weights and the slot-price response all move; I therefore keep the analytic capacity-price result distinct from a numerical illustration of the full wedge. Under the hard-capacity institution – competitive slot auctions with revenue rebated domestically – the slot price is a transfer for the household but the shadow value of a scarce input for the economy. It equals the marginal social value of expanding that corridor. A separate smooth-congestion model preserves the network-incidence formula while distinguishing average private cost, marginal social congestion cost, a Pigouvian toll and the hard-capacity scarcity rent.

The fourth contribution is quantitative. I calibrate the one-corridor model to the North Dakota oil-by-rail episode of 2012–2014, in which crude-oil trains loaded the rail corridors that carry hard red spring wheat and the railroads’ railcar auctions directly reveal the scarcity price of guaranteed capacity. Published estimates of the episode’s railcar-auction prices and wheat price spreads (Bushnell et al. 2022) identify the change in wheat’s freight-cost share; the incidence formula then implies a relative contraction of wheat exports whose magnitude matches the estimated decline in wheat rail shipments. The calibration uses the formula’s observable inputs directly and estimates no structural parameter.

The paper links three literatures. Dutch-Disease research studies how export windfalls reallocate factors and alter non-resource trade (Corden and Neary 1982; Wijnbergen 1984; Harding and Venables 2016; Bahar and Santos 2018). Research on domestic transport infrastructure shows that routes and ports shape market access and sectoral export patterns and that intranational trade costs are large, especially in developing countries (Limão and Venables 2001; Atkin and Donaldson 2015; Coşar and Demir 2016; Donaldson 2018; Ducruet et al. 2024; Baldomero-Quintana 2025). Work on endogenous transport costs and spatial networks makes freight prices, routing and infrastructure value equilibrium objects (Asturias 2020; Brancaccio et al. 2020; Fajgelbaum and Schaal 2020; Allen and Arkolakis 2022; Fuchs and Wong 2026). The closest mechanism is Bushnell et al. (2022): North Dakota’s oil-by-rail boom increased the scarcity cost of rail service used by grain. I generalize that insight from one rail episode to a many-sector international-trade environment and derive how an export boom’s incidence depends on shared network exposure. Relative to quantitative network models, my object is not the level effect of building a route but the general-equilibrium incidence of loading a fixed one.

Section [2](#sec:model) presents the multi-sector network, the incidence theorem and its statement in observables. Section [3](#sec:onecorridor) derives the one-corridor Bulky Wedge, the capacity-price result and the social value of capacity. Section [4](#sec:interpretation) develops the shared-and-binding logic, the smooth-congestion counterpart, the robustness of the formula to the classical spending channel and the measurement design. Section [5](#sec:calibration) calibrates the one-corridor model to the North Dakota oil-by-rail episode. Section [6](#sec:discussion) concludes. Proofs and extension sketches are collected in the appendix.

# A model of bulky Dutch Disease

The model begins with many sectors and corridors. This isolates the general trade result – incidence according to exposure to scarce domestic trade infrastructure – from labels attached to particular commodities. There are no non-tradables or explicit real exchange rate in the baseline. Section [4](#sec:interpretation) explains how the network channel relates to the classical spending channel.

## Network environment and capacity markets

Consider a small open economy over one period, with tradable sectors $i=1,\ldots,I$ and transport corridors or nodes $r=1,\ldots,R$. World prices $p_i$ are given and all output is exported. A representative household supplies $\bar L$ units of labour inelastically, owns the sector-specific factors and corridor authorities and has linear utility over traded consumption. National real income at world prices is therefore the welfare criterion. Each sector has a fixed sector-specific factor $V_i$ and draws on mobile labour. Output is $x_i=F_i(L_i;V_i)$, where $F_i'>0$, $F_i''<0$, and $F_i(0;V_i)=0$.

Producing and exporting one unit in sector $i$ requires $\theta_{ir}\geq0$ units of service on corridor $r$. Corridor $r$ supplies fixed capacity $K_r$. A domestic corridor authority auctions these divisible services competitively at price $\tau_r$ and rebates the revenue lump-sum to the representative household. Exporters are price takers and must purchase the services their shipments require. Thus a firm in sector $i$ solves
$$
\begin{equation}
  \max_{L_i\geq0}\;\left(p_i-\sum_{r=1}^R\tau_r\theta_{ir}\right)F_i(L_i;V_i)-wL_i.
  \label{eq:networkfirm}
\end{equation}
$$
Writing $\boldsymbol\theta_i=(\theta_{i1},\ldots,\theta_{iR})'$ and $\boldsymbol\tau=(\tau_1,\ldots,\tau_R)'$, define
$$
\begin{equation}
  \pi_i\equiv p_i-\boldsymbol\theta_i'\boldsymbol\tau.
  \label{eq:networkprice}
\end{equation}
$$
The first-order condition is $\pi_iF_i'(L_i;V_i)=w$. Labour clears and each corridor satisfies
$$
\begin{equation}
  \sum_iL_i=\bar L,\qquad
  \sum_i\theta_{ir}F_i(L_i;V_i)\leq K_r,\qquad
  \tau_r\left(K_r-\sum_i\theta_{ir}F_i(L_i;V_i)\right)=0.
  \label{eq:networkcapacity}
\end{equation}
$$
Auction payments alter firms’ decisions but are domestic transfers. This institution is what makes $\tau_r$ both a market price and the multiplier on corridor capacity; the welfare accounting in Subsection [3.5](#subsec:welfare) includes the rebate. Waiting and delay are real resource costs and define a different environment that is treated separately rather than identified with the multiplier in [\[eq:networkcapacity\]](#eq:networkcapacity).

**Remark 1** (Relation to quota licenses). *The capacity market has a familiar formal structure. Each constraint in [\[eq:networkcapacity\]](#eq:networkcapacity) is a quota on the linear output aggregate $\sum_i\theta_{ir}x_i$, and $\tau_r$ is the competitively determined price of the corresponding license. Equivalently, the model is a Ricardo–Viner economy in which sector $i$ pays an endogenous, revenue-rebated export tax $\boldsymbol\theta_i'\boldsymbol\tau$ per unit of output. The contribution is therefore not the algebra of quota licenses but its application to trade infrastructure: the tax vector is an equilibrium object determined jointly by network exposure and the boom; the incidence formula below depends only on measurable cost shares and freight-price changes; and the welfare analysis separates the license rent from the real resource costs that arise under congestion. None of these objects exists in a model in which trade costs are exogenous.*

Focus locally on the set of binding corridors, suppressing slack corridors whose scarcity prices are zero. Define
$$
\eta_i\equiv-\frac{F_i'}{L_iF_i''}>0,\qquad
  a_i\equiv\eta_iL_i,\qquad
  \boldsymbol c_i\equiv\frac{\boldsymbol\theta_i}{\pi_i},
$$
and
$$
A\equiv\sum_i a_i,\qquad
  \boldsymbol C\equiv\sum_i a_i\boldsymbol c_i,\qquad
  \boldsymbol D\equiv\sum_i a_i\boldsymbol c_i\boldsymbol c_i',\qquad
  \boldsymbol S\equiv\boldsymbol D-\frac{\boldsymbol C\boldsymbol C'}{A}.
$$

**Assumption 1** (Network regularity). *The equilibrium is interior, with $\pi_i>0$, and the weighted exposure covariance matrix $\boldsymbol S$ is positive definite for the active corridors.*

Positive definiteness rules out a redundant active constraint: after removing the common exposure component, sectors must load the active corridors in sufficiently different proportions to identify their scarcity prices. It also implies $R\leq I-1$. The assumption is local; if the active set changes, the system is re-evaluated on the new set of binding corridors.

**Remark 2** (Existence and determinacy). *The comparative statics below are local, but the equilibrium they perturb is well defined. In output space the planner’s problem maximizes the linear objective $\sum_ip_ix_i$ over the compact convex set defined by $\sum_iF_i^{-1}(x_i;V_i)\leq\bar L$ and $\sum_i\theta_{ir}x_i\leq K_r$. An optimum therefore exists; multipliers $(w,\boldsymbol\tau)$ exist because the constraint set contains a strictly feasible point. If $w>0$, the labour constraint binds at every optimum and strict concavity of each $F_i$ makes the allocation unique. Assumption [1](#ass:networkregularity) is equivalent to linear independence of the active constraint gradients and therefore also makes $(w,\boldsymbol\tau)$ unique. The competitive slot auction implements this allocation (Proposition [4](#prop:welfare)). Appendix [\[app:existence\]](#app:existence) contains the argument.*

For a price boom $dp_j$ in sector $j$, differentiation of firm optimality, labour clearing and the binding capacity constraints gives
$$
\begin{equation}
  \begin{bmatrix} A&\boldsymbol C'\\ \boldsymbol C&\boldsymbol D\end{bmatrix}
  \begin{bmatrix}d\ln w\\d\boldsymbol\tau\end{bmatrix}
  =\frac{a_j}{\pi_j}
  \begin{bmatrix}1\\\boldsymbol c_j\end{bmatrix}dp_j.
  \label{eq:networksystem}
\end{equation}
$$
Let $\bar{\boldsymbol c}\equiv\boldsymbol C/A$ and let $\boldsymbol q_j^p\equiv\partial\boldsymbol\tau/\partial p_j$ denote the scarcity-price response to a price boom. The Schur complement of [\[eq:networksystem\]](#eq:networksystem) yields
$$
\begin{equation}
  \boldsymbol q_j^p=\frac{a_j}{\pi_j}\boldsymbol S^{-1}
  (\boldsymbol c_j-\bar{\boldsymbol c}).
  \label{eq:qj}
\end{equation}
$$
The response need not be positive at every node: it depends on where the booming sector loads the network relative to other sectors and on interactions among active constraints.

A boom can instead be a productivity, reserve or endowment expansion in $V_j$. Define $\chi_j\equiv F_{j,LV}/F_{j,L}$ and $\boldsymbol h_j\equiv\boldsymbol\theta_jF_{j,V}/w$. The first term captures the shift in desired labour at a given effective price; the second is the direct increase in corridor throughput at a given labour allocation. Differentiation gives
$$
\begin{equation}
 \boldsymbol q_j^V\equiv\frac{\partial\boldsymbol\tau}{\partial V_j}
 =\boldsymbol S^{-1}\left[
 a_j\chi_j(\boldsymbol c_j-\bar{\boldsymbol c})+\boldsymbol h_j
 \right].
 \label{eq:qV}
\end{equation}
$$
For a Hicks-neutral productivity or reserve-scale expansion, $F_{j,V}>0$ and $F_{j,LV}>0$: the shock raises desired factor use and directly loads every corridor used by $j$. As with a price boom, cross-node interactions mean that not every component of $\boldsymbol q_j^V$ must be positive.

**Proposition 1** (Network incidence). *Suppose Assumption [1](#ass:networkregularity) holds and sector $j$ experiences a marginal boom $dz_j$, where $z_j$ is its price $p_j$ or sector-specific primitive $V_j$. Let $\boldsymbol q_j^z\equiv\partial\boldsymbol\tau/\partial z_j$ be given by [\[eq:qj\]](#eq:qj) or [\[eq:qV\]](#eq:qV). For any two sectors $i$ and $k$ not directly shocked, let $\alpha_i\equiv F_i'L_i/x_i$. Then
$$
\begin{equation}
 \frac{1}{\alpha_i\eta_i}\frac{\partial\ln x_i}{\partial z_j}
 -\frac{1}{\alpha_k\eta_k}\frac{\partial\ln x_k}{\partial z_j}
 =-(\boldsymbol c_i-\boldsymbol c_k)'\boldsymbol q_j^z.
 \label{eq:networkincidence}
\end{equation}
$$
Sector $i$ therefore contracts in normalized export supply relative to sector $k$ if and only if $(\boldsymbol c_i-\boldsymbol c_k)'\boldsymbol q_j^z>0$.*

*Proof sketch.* Firm optimality implies $d\ln L_i=\eta_i(dp_i/\pi_i+\chi_i dV_i-d\ln w-\boldsymbol c_i'd\boldsymbol\tau)$. For sectors $i$ and $k$ not directly shocked, divide $d\ln x_i=\alpha_i d\ln L_i$ by $\alpha_i\eta_i$ and subtract. The common wage response cancels, leaving [\[eq:networkincidence\]](#eq:networkincidence). Equations [\[eq:qj\]](#eq:qj) and [\[eq:qV\]](#eq:qV) follow from the same Schur complement; Appendix [7](#app:proofs) gives the derivation. ◻

Proposition [1](#prop:networkincidence) is the general Bulky result. Conditional on a price, productivity, reserve or endowment boom raising scarcity prices at particular nodes, sectors more exposed to those nodes contract in normalized export supply relative to less-exposed sectors whenever the remaining active-corridor terms do not offset that contribution; with a single active corridor the ranking is unconditional. A slack node creates no local scarcity-price term. Dedicated infrastructure removes the *direct* shared-node exposure but need not remove every general-equilibrium response: mobile labour and sectors spanning several nodes can transmit shocks across capacity markets. The correct counterfactual is therefore absence of the direct shared-corridor term rather than a claim that every sectoral response must be zero.

The exposure objects in Proposition [1](#prop:networkincidence) correspond to measurable cost shares. That correspondence converts the incidence formula into an estimable equation.

**Corollary 1** (Incidence in observables). *At the equilibrium of Proposition [1](#prop:networkincidence), define sector $i$’s corridor-$r$ freight-cost share of net revenue, $\tilde s_{ir}\equiv\tau_r\theta_{ir}/\pi_i$, and the effective-price supply elasticity $\varepsilon_i\equiv\alpha_i\eta_i$. Then, for any two sectors $i$ and $k$ not directly shocked,
$$
\begin{equation}
 \frac{1}{\varepsilon_i}\frac{\partial\ln x_i}{\partial z_j}
 -\frac{1}{\varepsilon_k}\frac{\partial\ln x_k}{\partial z_j}
 =-\sum_{r}\left(\tilde s_{ir}-\tilde s_{kr}\right)
 \frac{\partial\ln\tau_r}{\partial z_j},
 \label{eq:observables}
\end{equation}
$$
where the sum runs over the active corridors.*

Every input in [\[eq:observables\]](#eq:observables) corresponds to a measurable object, under conditions that Subsection [4.5](#subsec:measurement) develops. The share $\tilde s_{ir}$ is sector $i$’s expenditure on corridor-$r$ services relative to its revenue net of all corridor charges; it can be computed from freight invoices, transport-margin tables or the gap between delivered and producer prices, provided the recorded freight cost isolates the corridor charge of the model rather than bundling it with unrelated margins. Where the delivered-price freight share $\sigma_{ir}\equiv\tau_r\theta_{ir}/p_i$ is the recorded object, the two are related by $\tilde s_{ir}=\sigma_{ir}/(1-\sum_{\rho}\sigma_{i\rho})$. The term $\partial\ln\tau_r/\partial z_j$ is the causal response of a corridor-level price to the boom. Capacity markets such as railcar auctions record the price itself; attributing its movement to the boom requires an estimated first stage, as in the episode of Section [5](#sec:calibration). A latent primitive boom $V_j$ additionally requires a measured proxy. The elasticity $\varepsilon_i$ is the partial-equilibrium elasticity of sectoral supply with respect to the net producer price. Under these conditions the formula delivers the incidence prediction without estimating production functions, factor supplies or the exposure matrix itself. Section [5](#sec:calibration) applies it.

Capacity has a clean price implication even though the complete output wedge need not be monotone. Holding world prices fixed and changing the vector of active capacities gives
$$
\begin{equation}
  d\boldsymbol\tau=-\frac{1}{w}\boldsymbol S^{-1}d\boldsymbol K.
  \label{eq:networkcapacityprice}
\end{equation}
$$
Because the diagonal elements of $\boldsymbol S^{-1}$ are positive, expanding a corridor lowers its own scarcity price, $\partial\tau_r/\partial K_r<0$. Cross-corridor price effects and the capacity derivative of the complete sectoral wedge are not generally signed.

# The one-corridor Bulky Wedge

## Setup

The remainder of the section uses three sectors and one corridor to unpack the mechanism. $B$ is the sector receiving the boom, $T$ is another corridor-intensive tradable and $M$ is a low-exposure tradable. These are event and exposure labels rather than permanent commodity classes: a cash crop, mineral or manufacturing export can be $B$ if it receives the primitive shock.

World prices are $(p_B,p_T,p_M)$ and output is $x_i=F_i(L_i;V_i)$. Let $\bar K$ be corridor capacity and impose

**Assumption 2** (One-corridor exposure). *$\theta_B>0$, $\theta_T>0$ and $\theta_M=0$.*

The zero for $M$ is a transparent benchmark for no *direct* corridor exposure. It does not make $M$ an otherwise identical counterfactual: wages, supply elasticities and input intensities can still generate different general-equilibrium responses.

**Assumption 3** (Regularity and interiority). *Each $F_i(\cdot;V_i)$ is twice continuously differentiable and strictly concave. The equilibrium of interest is interior and capacity-binding: $L_i>0$, $\tau>0$ and $\pi_i\equiv p_i-\tau\theta_i>0$ for all $i$. The equilibrium Jacobian is nonsingular.*

The network firm problem reduces to
$$
\begin{equation}
  \max_{L_i\geq0}\;p_iF_i(L_i;V_i)-wL_i-\tau\theta_iF_i(L_i;V_i),
  \label{eq:firm}
\end{equation}
$$
with effective price
$$
\begin{equation}
  \pi_i\equiv p_i-\tau\theta_i,
  \label{eq:effprice}
\end{equation}
$$
and first-order condition
$$
\begin{equation}
  \pi_iF_i'(L_i;V_i)=w,\qquad i\in\{B,T,M\}.
  \label{eq:foc}
\end{equation}
$$
Labour and capacity clear according to
$$
\begin{equation}
  L_B+L_T+L_M=\bar L,
  \label{eq:labour}
\end{equation}
$$
$$
\begin{equation}
  \theta_BF_B(L_B;V_B)+\theta_TF_T(L_T;V_T)\leq\bar K,
  \quad\tau\geq0,\quad
  \tau\big(\bar K-\theta_BF_B-\theta_TF_T\big)=0.
  \label{eq:capacity}
\end{equation}
$$
Here $\tau$ is the competitive auction price of a corridor slot. The wedge $\tau\theta_i$ is an endogenous, sector-specific delivered trade cost; auction revenue accrues to the domestic household. When capacity is slack, $\tau=0$ and the model reduces to the standard Ricardo–Viner resource-movement environment. Smooth delay congestion is an economically distinct extension because private delay cost, marginal social congestion cost and scarcity rent generally differ.

## The Bulky Wedge

Suppose the economy is at an initial equilibrium in which capacity binds ($\tau > 0$). Consider a marginal commodity boom: $dp_B > 0$ with $dp_T = dp_M = 0$. Totally differentiating [\[eq:foc\]](#eq:foc)–[\[eq:capacity\]](#eq:capacity) and using the implicit function theorem yields an exact local system for $(d \ln w, d\tau)$.

Define
$$
\eta_i \equiv -\frac{F_i'(L_i;V_i)}{L_i F_i''(L_i;V_i)} > 0,
  \qquad
  a_i \equiv \eta_i L_i > 0,
  \qquad
  c_i \equiv \frac{\theta_i}{\pi_i},
$$
so $c_M = 0$. Let
$$
A \equiv a_B + a_T + a_M,
  \qquad
  C \equiv a_B c_B + a_T c_T,
  \qquad
  D \equiv a_B c_B^2 + a_T c_T^2.
$$

**Lemma 1** (Local comparative statics). *At an interior binding equilibrium satisfying Assumption [3](#ass:regularity),
$$
\begin{equation}
  \begin{bmatrix}
    A & C \\
    C & D
  \end{bmatrix}
  \begin{bmatrix}
    d \ln w \\
    d\tau
  \end{bmatrix}
  =
  \frac{a_B}{\pi_B}
  \begin{bmatrix}
    1 \\
    c_B
  \end{bmatrix}
  dp_B.
  \label{eq:system}
\end{equation}
$$
The determinant is
$$
\begin{equation}
  \Delta \equiv AD - C^2
  = a_B a_T (c_B-c_T)^2 + a_B a_M c_B^2 + a_T a_M c_T^2 > 0.
  \label{eq:Delta}
\end{equation}
$$
Hence
$$
\begin{equation}
  \frac{d \ln w}{dp_B}
  = \frac{a_B a_T c_T (c_T-c_B)}{\pi_B \Delta},
  \label{eq:dlnw}
\end{equation}
$$
and
$$
\begin{equation}
  \frac{d\tau}{dp_B}
  = \frac{a_B \left[ a_M c_B + a_T (c_B-c_T) \right]}{\pi_B \Delta}.
  \label{eq:dtau}
\end{equation}
$$*

**Lemma 2** (Congestion response). *At an interior binding equilibrium satisfying Assumption [3](#ass:regularity),
$$
\begin{equation}
  \frac{d\tau}{dp_B} > 0
  \quad\Longleftrightarrow\quad
  a_M c_B > a_T(c_T - c_B).
  \label{eq:congresp}
\end{equation}
$$*

**Proposition 2** (The Bulky Wedge). *At an interior binding equilibrium satisfying Assumption [3](#ass:regularity), a marginal price boom $dp_B>0$ has the following incidence:*

1.  *The exact normalized relative export-supply response is
    $$
    \begin{equation}
        \frac{1}{\alpha_T\eta_T}\frac{d\ln x_T}{dp_B}
        -\frac{1}{\alpha_M\eta_M}\frac{d\ln x_M}{dp_B}
        =-c_T\frac{d\tau}{dp_B}.
        \label{eq:onecorridorincidence}
    \end{equation}
    ```
    It is negative if and only if the boom raises the slot price.*

2.  *If, in addition,
    ``` math
    \begin{equation}
        c_T>c_B
        \qquad\text{and}\qquad
        a_Mc_B>a_T(c_T-c_B),
        \label{eq:suff}
    \end{equation}
    ```
    then $d\ln w/dp_B>0$ and $d\tau/dp_B>0$.*

3.  *Under [\[eq:suff\]](#eq:suff), $dx_B/dp_B>0$, while $dx_T/dp_B<0$ and $dx_M/dp_B<0$.*

4.  *Under [\[eq:suff\]](#eq:suff), if $\eta_T=\eta_M\equiv\eta$, then
    ``` math
    \left|\frac{d\ln L_T}{dp_B}\right|
        >\left|\frac{d\ln L_M}{dp_B}\right|>0.
    ```*

**Corollary 2** (Output wedge). *Suppose the conditions of Proposition [2](#prop:wedge) hold with $\eta_T = \eta_M \equiv \eta$, and in addition $\alpha_T = \alpha_M \equiv \alpha$, where $\alpha_i \equiv F_i'(L_i) L_i / x_i$. Then the output wedge
$$ math
W \equiv \left| \frac{d \ln x_T}{dp_B} \right| - \left| \frac{d \ln x_M}{dp_B} \right|
```
satisfies
$$
\begin{equation}
  W = \alpha \eta\, \frac{\theta_T}{\pi_T}\, \frac{d\tau}{dp_B} > 0.
  \label{eq:wedgeX}
\end{equation}
$$*

Part (i) is the one-corridor form of Proposition [1](#prop:networkincidence). In the observable form of Corollary [1](#cor:observables), its right side equals $-\tilde s_T\,(d\ln\tau/dp_B)$, where $\tilde s_T\equiv\tau\theta_T/\pi_T$ is sector $T$’s freight-cost share of net revenue. It is the broad incidence result; parts (ii)–(iv) add sufficient conditions for absolute sectoral contractions and the familiar Dutch-Disease allocation. The first condition in [\[eq:suff\]](#eq:suff) compares effective exposure rather than physical bulkiness alone. Because the common scarcity terms cancel on cross-multiplication,
$$
\begin{equation}
  c_T > c_B
  \quad\Longleftrightarrow\quad
  \theta_T\, p_B > \theta_B\, p_T
  \quad\Longleftrightarrow\quad
  \frac{p_B}{p_T} > \frac{\theta_B}{\theta_T}.
  \label{eq:regime}
\end{equation}
$$
Thus $c_T>c_B$ exactly when the booming sector’s world price per unit of corridor service exceeds $T$’s. This regime is independent of $\tau$ and $\bar K$. The second condition in [\[eq:suff\]](#eq:suff) is exactly the congestion-response condition in Lemma [2](#lem:congresp). In the reverse regime $c_B\geq c_T$, the boom raises $\tau$ without an additional restriction; when $c_T>c_B$, reallocation away from $T$ can instead release enough capacity to lower $\tau$. The proof and the complete wage-sign regimes are in Appendix [7](#app:proofs).

The normalization $\theta_M=0$ removes the direct corridor-price term from $M$; the wage response remains. Without aligned $\alpha_i\eta_i$, the normalized comparison in [\[eq:onecorridorincidence\]](#eq:onecorridorincidence) remains the exact theoretical object; a raw output ranking also reflects heterogeneous supply responses.

## Capacity prices and the quantitative wedge

Proposition [2](#prop:wedge) establishes the one-corridor mechanism. Capacity has an unambiguous effect on the scarcity price but not on every component of the complete output wedge.

Equation [\[eq:wedgeX\]](#eq:wedgeX) separates the effective-exposure term $\theta_T/\pi_T$ from the scarcity-price response $d\tau/dp_B$. The next proposition signs the own capacity-price effect.

**Proposition 3** (Capacity-price gradient). *At an interior binding equilibrium satisfying Assumption [3](#ass:regularity), the slot price falls as shared capacity expands:
$$
\frac{d\tau}{d\bar K} = -\frac{A}{w\,\Delta} < 0.
$$*

This is the one-corridor case of [\[eq:networkcapacityprice\]](#eq:networkcapacityprice). It implies that $\theta_T/\pi_T$ rises as capacity tightens. The response $d\tau/dp_B$ and the equilibrium weights also change. The sign of the complete-wedge derivative
$$
\begin{equation}
  \left.\frac{dW}{d\bar K}\right|_{\text{worked example}} < 0
  \label{eq:numericalgradient}
\end{equation}
$$
is therefore not an unrestricted theorem, even in the common-$\alpha$ Cobb–Douglas economy. Figure [2](#fig:gradient) displays the relationship for the worked-example parameterization below. The replication code verifies the local decomposition and records a counterexample outside the maintained congestion-response region.

The robust comparative static is the capacity-price result: expanding the binding corridor lowers $\tau$. Translating that result into a ranking of complete output wedges across economies additionally requires comparable production elasticities, corridor exposure, boom composition and a stable congestion response. The numerical illustration holds those objects under explicit control.

## A Cobb–Douglas worked example

To make the one-corridor mechanism concrete, consider the common-exponent Cobb–Douglas specification
$$
F_i(L_i;V_i) = V_i^{1-\alpha} L_i^\alpha,
  \qquad \alpha \in (0,1),
$$
with a common $\alpha$ across sectors. In this case $\eta_i = 1/(1-\alpha)$ for every sector and $\alpha_i = \alpha$. The elasticity equalities used in Proposition [2](#prop:wedge)(iv) and Corollary [2](#cor:outputwedge) therefore hold by construction. Figure [1](#fig:wedge) evaluates the model numerically at $\alpha = 0.55$, $(\theta_B,\theta_T) = (1, 0.95)$, $(p_T,p_M) = (0.9, 1.0)$, $(V_B,V_T,V_M) = (1.3, 1.0, 1.1)$ and $\bar{L}=1$ for three parameterizations that differ only in corridor capacity $\bar{K} \in \{0.98, 0.83, 0.70\}$. With these prices and service requirements the regime condition [\[eq:regime\]](#eq:regime) reads $p_B > 0.947$. The entire boom path therefore lies inside the stated regime; both inequalities of [\[eq:suff\]](#eq:suff) hold at every point of every panel.

In the displayed parameterization, as $p_B$ rises the booming sector expands, both non-booming sectors contract and $T$ contracts more than $M$. The $W$ reported in each panel header is the local output wedge of Corollary [2](#cor:outputwedge) evaluated at $p_B=1.50$ rather than the visual gap between the cumulative-change curves. It rises as $\bar K$ falls, from $W=1.26$ in the high-capacity economy to $W=4.57$ in the low-capacity economy. This is the numerical implication shown in Figure [2](#fig:gradient). Sector $M$ remains directly unexposed to $\tau$ yet still moves through the equilibrium wage.

*[Figure not reproduced here — see JF_BulkyCommodityBooms_v1.pdf]*
The Bulky Wedge at three levels of corridor capacity. Panels show cumulative log changes in $x_B$, $x_T$ and $x_M$ from boom onset in otherwise identical high-, medium- and low-capacity parameterizations. The header $W$ is the local output wedge of Corollary [2](#cor:outputwedge) evaluated at $p_B=1.50$.

*[Figure not reproduced here — see JF_BulkyCommodityBooms_v1.pdf]*
The complete wedge along a capacity path. In the displayed common-$\alpha$ Cobb–Douglas parameterization, the output wedge $W$ rises as corridor capacity $\bar K$ tightens (the horizontal axis is reversed). This numerical relationship is not an unrestricted proposition; Proposition [3](#prop:gradient) signs the slot-price response.

## The social value of capacity

Because corridor authorities are domestically owned, auction payments cancel between firms and the representative household. The hard-capacity allocation nevertheless has an opportunity cost: one more unit of a binding corridor service permits output to be reallocated at the margin. For the general network, define
$$
\mathcal W(\boldsymbol K)
 \equiv \max_{\{L_i\}}\sum_i p_iF_i(L_i;V_i)
$$
subject to labour feasibility and all corridor constraints in [\[eq:networkcapacity\]](#eq:networkcapacity). The calligraphic notation distinguishes national real income from the output wedge $W$.

**Proposition 4** (The value of network capacity). *Under the domestic auction-and-rebate institution, at a regular equilibrium,
$$
\begin{equation}
 \frac{\partial\mathcal W(\boldsymbol K)}{\partial K_r}=\tau_r\geq0
 \qquad\text{for every corridor }r.
 \label{eq:welfaregradient}
\end{equation}
$$
For a one-corridor economy, if the slot price is continuous on the binding branch and equals zero beyond a finite slack threshold, then
$$
\begin{equation}
 \mathcal W_{\mathrm{slack}}-\mathcal W(\bar K)
 =\int_{\bar K}^{\infty}\tau(\kappa)\,d\kappa.
 \label{eq:welfareintegral}
\end{equation}
$$*

*Proof.* The planner Lagrangian is
$$
\sum_i p_iF_i+w\left(\bar L-\sum_iL_i\right)
 +\sum_r\tau_r\left(K_r-\sum_i\theta_{ir}F_i\right).
$$
Its stationarity conditions coincide with firms’ first-order conditions in [\[eq:networkfirm\]](#eq:networkfirm). The auction therefore implements the constrained allocation when its revenue is rebated rather than lost. The envelope theorem gives [\[eq:welfaregradient\]](#eq:welfaregradient); integrating that derivative along the one-corridor capacity path gives [\[eq:welfareintegral\]](#eq:welfareintegral). ◻

Equation [\[eq:welfaregradient\]](#eq:welfaregradient) is an envelope result in corridor-service units. It is not a claim about the return to any particular construction project: net project value must subtract construction and operating costs. Rent ownership also matters: if slot revenue accrues abroad, it no longer cancels in national income. Waiting, spoilage and excess haulage are real costs rather than transfers and belong to the smooth-cost environment below. Finally, at a given equilibrium the private delivered-cost wedge $\tau_r\theta_{ir}$ is larger for sectors using more of corridor $r$; this cross-sectional incidence statement holds $\tau_r$ fixed and is not a technology comparative static in $\theta_{ir}$.

# Interpretation and alternative capacity technologies

## Shared, binding and dedicated capacity

The direct network prediction requires both exposure and scarcity. A slack corridor has $\tau_r=0$ locally. At a binding corridor, sector $i$ bears the delivered-cost change only in proportion to $\theta_{ir}$. In the one-corridor example, the extra term in $T$’s response arises because $B$ and $T$ use the same $\bar K$ while $M$ has zero direct exposure.

Dedicated or modally separate infrastructure removes this direct overlap. For example, a pipeline boom does not itself consume rail paths used by grain. Proposition [1](#prop:networkincidence) nevertheless cautions against interpreting dedication as an unconditional zero-effect theorem: the boom can still change wages and multi-corridor sectors can transmit scarcity-price changes across nodes. The sharp statement is that the direct shared-corridor component disappears. It does not say that every output response is zero. This is the sector-specific counterpart of endogenous network trade costs in Brancaccio et al. (2020) and the mode-specific congestion emphasized by Fuchs and Wong (2026).

This separation also makes the theory falsifiable. An application must distinguish the primitive boom, predetermined sector–corridor exposure and the corridor’s scarcity response. Export quantities alone cannot reveal which link moved. Commodity labels are informative only insofar as they predict use of a named scarce service; physical bulkiness without shared routing is not the model’s treatment.

## Smooth congestion and network incidence

The slot auction is not a smooth-congestion model in different notation. To separate the two institutions, retain locally fixed sector–corridor requirements $\boldsymbol\theta_i$ but replace hard capacity clearing with traffic-dependent real costs. Let
$$
Q_r=\sum_i\theta_{ir}x_i,\qquad U_r=Q_r/K_r,
$$
and let one unit of corridor service incur the numeraire cost $g_r(U_r)$, where $g_r$ is continuously differentiable and $g_r'(U_r)>0$. Atomistic exporters take utilization as given and face
$$
\pi_i=p_i-\boldsymbol\theta_i'\boldsymbol g(\boldsymbol U),
 \qquad \pi_iF_{i,L}=w.
$$
Thus $g_r$ is the private cost per service unit rather than a capacity multiplier. Evaluate $a_i$, $\boldsymbol c_i$, $A$, $\boldsymbol C$, $\boldsymbol D$ and $\boldsymbol S$ at the smooth equilibrium and define
$$
\begin{equation}
 \boldsymbol\Gamma\equiv
 \operatorname{diag}\left\{\frac{g_r'(U_r)}{K_r}\right\},
 \qquad
 \boldsymbol S_g\equiv\boldsymbol S+\frac{1}{w}\boldsymbol\Gamma^{-1}.
 \label{eq:smoothschur}
\end{equation}
$$
Because $\boldsymbol S$ is a weighted exposure covariance matrix, it is positive semidefinite; hence $\boldsymbol S_g$ is positive definite even when fixed routes do not span every node independently.

**Proposition 5** (Incidence under smooth congestion). *At an interior smooth equilibrium with $g_r'(U_r)>0$, the corridor-cost response to a price boom in sector $j$ is
$$
\begin{equation}
 \boldsymbol q_j^{g,p}\equiv\frac{\partial\boldsymbol g}{\partial p_j}
 =\frac{a_j}{\pi_j}\boldsymbol S_g^{-1}
 (\boldsymbol c_j-\bar{\boldsymbol c}).
 \label{eq:smoothprice}
\end{equation}
$$
For a sector-specific primitive $V_j$, let $\chi_j=F_{j,LV}/F_{j,L}$ and $\boldsymbol h_j=\boldsymbol\theta_jF_{j,V}/w$. Then
$$
\begin{equation}
 \boldsymbol q_j^{g,V}\equiv\frac{\partial\boldsymbol g}{\partial V_j}
 =\boldsymbol S_g^{-1}\left[
 a_j\chi_j(\boldsymbol c_j-\bar{\boldsymbol c})+\boldsymbol h_j
 \right].
 \label{eq:smoothprimitive}
\end{equation}
$$
For either $z_j\in\{p_j,V_j\}$ and any two sectors $i$ and $k$ not directly shocked,
$$
\begin{equation}
 \frac{1}{\alpha_i\eta_i}\frac{\partial\ln x_i}{\partial z_j}
 -\frac{1}{\alpha_k\eta_k}\frac{\partial\ln x_k}{\partial z_j}
 =-(\boldsymbol c_i-\boldsymbol c_k)'\boldsymbol q_j^{g,z}.
 \label{eq:smoothincidence}
\end{equation}
$$
In one corridor, if the boom raises $g$ and $c_i>c_k$, sector $i$ therefore loses normalized export supply relative to sector $k$.*

The proof is in Appendix [\[app:smoothproof\]](#app:smoothproof). The observable form of Corollary [1](#cor:observables) also holds here: wherever $g_r>0$, the right side of [\[eq:smoothincidence\]](#eq:smoothincidence) equals $-\sum_r(\tilde s_{ir}-\tilde s_{kr})\,\partial\ln g_r/\partial z_j$ with $\tilde s_{ir}\equiv g_r\theta_{ir}/\pi_i$. The estimable equation is therefore the same whether the corridor price is a scarcity rent or a congestion cost. With one corridor, write $\gamma=g'(U)/K$. If $S>0$, the denominator in [\[eq:smoothprice\]](#eq:smoothprice) is $S+1/(w\gamma)$ rather than $S$: a finite slope dampens the local response but leaves its sign unchanged. As $\gamma$ grows, this local coefficient approaches the hard-system coefficient. This is an algebraic comparison between two local systems. It does not claim that the finite-elasticity model in Fuchs and Wong (2026) converges to a hard capacity constraint. Similarly, for fixed primitives,
$$
\begin{equation}
 d\boldsymbol g=-\frac{1}{w}\boldsymbol S_g^{-1}
 \operatorname{diag}(\boldsymbol U)d\boldsymbol K.
 \label{eq:smoothcapacity}
\end{equation}
$$
Expanding a corridor therefore lowers its own smooth cost. The complete wedge–capacity derivative remains unsigned. Unlike hard complementarity, smooth congestion generates no kink at the binding–slack boundary: the corresponding incidence varies continuously with exposure, utilization and the local cost slope.

The welfare objects are also different. If total real corridor cost is $Q_rg_r(Q_r/K_r)$, a private atom perceives $g_r(U_r)$ while the planner’s marginal social cost is $g_r(U_r)+U_rg_r'(U_r)$. The external component, and hence the Pigouvian toll with domestic rebate, is $U_rg_r'(U_r)$; the envelope value of capacity before construction cost is $U_r^2g_r'(U_r)$. None is automatically the hard-model slot price $\tau_r$.

This formulation maps into the traffic-dependent links and terminals of Fuchs and Wong (2026): $Q_r$ is node traffic, $g_r$ is the endogenous generalized transport cost and $\theta_{ir}$ records a sector’s exposure to that node. Their recursive spatial equilibrium additionally allows sourcing, routes and modes to reallocate. Holding $\boldsymbol\theta_i$ locally fixed here is deliberate: it isolates the international-trade incidence result. Endogenous route and mode choice would require a richer quantitative network and lies outside the present paper.

## Non-tradables and the classical spending channel

Because the baseline has no non-tradable sector, the classical spending effect of Corden and Neary (1982) is switched off by construction. The next proposition shows that switching it on changes the equilibrium but not the form of the incidence formula.

**Proposition 6** (Invariance to the spending channel). *Add to the economy of Section [2](#sec:model) a non-tradable sector $N$ with production $x_N=F_N(L_N;V_N)$ satisfying the maintained conditions on $F_i$, zero corridor requirements and an endogenous price $p_N$. Let the representative household spend the constant share $\mu\in(0,1)$ of income on the non-tradable and the remainder on an imported traded composite with a fixed world price, so that all domestic tradable output continues to be exported. At a regular interior equilibrium of the augmented economy in which the active corridors bind, a marginal boom $dz_j$ in tradable sector $j$ satisfies, for any two tradable sectors $i$ and $k$ not directly shocked,
$$
\begin{equation}
 \frac{1}{\alpha_i\eta_i}\frac{\partial\ln x_i}{\partial z_j}
 -\frac{1}{\alpha_k\eta_k}\frac{\partial\ln x_k}{\partial z_j}
 =-(\boldsymbol c_i-\boldsymbol c_k)'
 \frac{\partial\boldsymbol\tau}{\partial z_j},
 \label{eq:ntincidence}
\end{equation}
$$
where $\partial\boldsymbol\tau/\partial z_j$ is the scarcity-price response of the augmented economy. Corollary [1](#cor:observables) holds with the same substitution.*

The spending channel operates in this economy: the boom changes income; income changes non-tradable demand; and $p_N$ and the wage adjust as in the classical account. That entire adjustment enters tradable supply through the common wage term. The pairwise comparison removes that term. What survives is the sector-specific corridor term evaluated at the augmented equilibrium: the level and the boom response of $\boldsymbol\tau$ generally differ from the baseline because non-tradable demand changes the labour allocation. The two channels are therefore neither identical nor additive. The proposition states only that the form of the incidence formula and its observable content are unchanged. An empirical design built on [\[eq:observables\]](#eq:observables) therefore does not require the spending channel to be absent – it differences the spending channel out. Appendix [\[app:nontradables\]](#app:nontradables) derives the augmented equilibrium system and gives the proof; the replication code verifies the identity on solved equilibria of the augmented economy.

## What the baseline omits and what extensions add back

The baseline deliberately sets aside two further features that a more complete Dutch-Disease environment could include. Appendix [8](#app:extensions) sketches how they enter and states the limits of what follows without a full dynamic or quantitative model.

#### Endogenous capacity.

Letting $\bar K$ respond to a convex investment cost turns the one-period model into a short-run versus long-run comparison. Fixed capacity governs impact incidence. Investment subsequently reduces the slot price according to Proposition [3](#prop:gradient). The complete output wedge can nevertheless move through changing exposure and equilibrium weights. Adjustment speed requires investment lags or costs and is not determined by the static model.

#### Hysteresis in the non-booming sector.

With a sunk entry cost in sector $T$ and costly re-entry, a temporary corridor-price increase can push marginal producers below an exit threshold and make the response persist after the boom. This applies the logic of Krugman (1987) and Baldwin (1988) to a different trigger; the static baseline establishes the trigger rather than the persistence dynamics.

These extensions are interpretive; they add no further propositions. The baseline results continue to describe the corridor-incidence component. The extensions add equilibrium or dynamic terms whose magnitude and sign require further structure.

## Measurement and testable predictions

The theory prescribes a three-step empirical design. First, measure exposure before the boom: which sectors use which corridor services, from waybills, port statistics or freight invoices, summarized either by the physical requirements $\theta_{ir}$ or directly by the cost shares $\tilde s_{ir}$ of Corollary [1](#cor:observables). Exposure measured after the boom is contaminated by the reallocation the theory predicts. Second, establish the scarcity-price response: the boom must be shown to raise the price of the named corridor services, from slot or railcar auctions, freight-rate indices, or, under smooth congestion, measured delay costs. This step is the design’s first stage. It is genuinely conditional: because Lemma [2](#lem:congresp) shows that a boom can lower the slot price in ordinary interior parameter regions, the price response is an empirical finding rather than an assumption. Third, compare export responses pairwise: the difference in normalized export-supply responses between two non-booming sectors should equal the negative of their cost-share difference multiplied by the proportional corridor-price change, as in [\[eq:observables\]](#eq:observables). Dedicated or modally separate corridors supply the placebo because sectors whose corridors the boom does not price should display no direct term. Export quantities alone cannot identify the mechanism: a quantity decline is equally consistent with the classical channel. The design therefore requires the corridor price. The North Dakota oil-by-rail episode contains every element – predetermined exposure of wheat to the loaded rail corridors, a directly observed railcar-auction price increase and estimated quantity responses – and the next section uses it to attach magnitudes to the formula.

The second step also explains why such episodes are scarce. They are scarcest where the mechanism should be strongest. In developing economies, corridor services that trade in open markets, such as long-haul trucking, face elastic capacity: booms attract entry and backhaul supply that mute the scarcity price. Corridor services with genuinely fixed capacity, such as rail lines and berths, are typically priced by administered tariffs. Scarcity then surfaces as rationing, queueing and delay rather than as a posted price. Where the monetized cost of that delay behaves like a utilization-sensitive private cost, the smooth-congestion form of the formula applies with the delay cost as the corridor price (Subsection [4.2](#subsec:smooth)). Where it does not, the scarcity price is simply unobserved and the design fails at its second step. The rarity of directly priced episodes is therefore a property of transport institutions rather than evidence against the mechanism. It is also what makes an episode with an explicit capacity market unusually informative.

# A calibration to the North Dakota oil-by-rail episode

This section attaches magnitudes to Corollary [1](#cor:observables) using the one episode in the literature that observes the model’s institution directly and provides econometric estimates of its first stage. Between 2012 and 2014, crude-oil shipments by rail from North Dakota rose from 8.8 to 23.5 thousand carloads per month (about half a million barrels per day at the peak) (Bushnell et al. 2022, 2017). The oil trains used the same BNSF and Canadian Pacific corridors that move hard red spring wheat to the Minneapolis hub and to Pacific Northwest ports. Because the railroads allocate guaranteed capacity in secondary railcar auctions, the auction premium is a direct observation of the slot price $\tau$; the posted tariff is the non-scarcity component of the corridor charge. The episode therefore contains a competitive market for corridor services, a boom loading those services and predetermined exposure of a non-booming export to the same corridors.

The mapping is the one-corridor model of Section [3](#sec:onecorridor): $B$ is crude-by-rail; $T$ is wheat; $M$ is a benchmark export with no exposure to the affected corridors; and one corridor-service unit is one railcar slot. Write $q_T$ for wheat’s total private corridor charge per bushel, the sum of the scarcity premium $\tau\theta_T$ and the ordinary freight rate. Bushnell et al. (2022) estimate that an additional 10,000 oil carloads per month raised the spread between the Minneapolis price and elevator cash prices by \$0.39 to \$0.47 per bushel; multiplied by the observed increase of 14.7 thousand carloads per month, the boom-attributed increase in $q_T$ is \$0.573 to \$0.691 per bushel. Because $q_T$ enters the net producer price one for one, the effective-price accounting behind [\[eq:observables\]](#eq:observables) extends mechanically to the total charge; the calibration uses only that accounting and computes no welfare object from $q_T$. Three observations support reading most of the change as a scarcity-price change. Mean spreads rose from \$1.49 to \$2.59 per bushel over the same period. The attributed change is therefore a large share of the total change. Railcar-auction premia reached \$1.68 per bushel (\$5,875 per car) at the 2014 peak while estimated rail rates (revenue per bushel) rose by only about \$0.06 per bushel per 10,000 carloads. The shock appeared mainly in the scarcity premium rather than in the ordinary freight rate – the model’s distinction between the market-clearing slot price and ordinary freight cost. And the incidence appeared at the corridor level rather than in any common macroeconomic price. Subtracting the rail-rate response from the spread response, under an explicit one-for-one pass-through assumption, gives a scarcity-only sensitivity of \$0.485 to \$0.603 per bushel; the results below report both.

Corollary [1](#cor:observables) is a local formula. Integrating it over the episode at a fixed world price gives the corridor wedge $\Omega_T\equiv\ln(\pi_{T,0}/\pi_{T,1})$, where $\pi_{T,0}$ and $\pi_{T,1}$ are the net producer prices at the start and end of the episode; the cumulated normalized relative response equals $-\Omega_T$. Because the calibration treats the 2013–2014 mean elevator cash price of \$6.67 per bushel as the midpoint of that price path, the reported $\widehat\Omega_T=\Delta q_T/\pi_T$ is a midpoint approximation to $\Omega_T$; the two differ by less than 0.09 percent here and the replication code reports both. The wedge is 0.086 to 0.104. Converting the normalized response into a relative output change imposes a constant common supply elasticity across the two sectors, $\varepsilon_T=\varepsilon_M=\varepsilon$: with $\varepsilon$ between $0.3$ and $1.0$, wheat contracts by 2.6 to 10.4 log points relative to an unexposed export. Bushnell et al. (2022) separately estimate an elasticity of wheat carloads with respect to oil carloads of $-0.045$; applied to the observed log increase in oil carloads of 0.98, the boom-attributed decline in wheat rail shipments is about 4.4 log points (4.3 percent). That quantity moment is not used in the calibration. It is moreover an absolute decline while the model’s prediction is relative to the benchmark. Matching it while treating the benchmark response as negligible requires $\varepsilon_T$ between 0.43 and 0.51 (0.49 to 0.61 under the scarcity-only sensitivity). If the unexposed benchmark weakly contracts over the episode – as it does when the cumulative wage response is nonnegative – these values are upper bounds on the elasticity consistent with the relative object. The bounds lie inside the span of short-run acreage elasticities and shipment responses that include the storage margin. Table [1](#tab:calibration) reports the inputs and the implied objects.

| *Panel A: episode moments from Bushnell et al. (2022)* |  |
|:---|:--:|
| Crude-oil shipments, 2012 $\rightarrow$ 2014 (thousand carloads per month) | $8.8\rightarrow23.5$ |
| Mean hub–elevator wheat spread, 2012 $\rightarrow$ 2014 (\$ per bushel) | $1.49\rightarrow2.59$ |
| Spread response to $+10{,}000$ oil carloads per month (\$ per bushel) | 0.39–0.47 |
| Peak railcar-auction premium (\$ per bushel) | 1.68 |
| Tariff-rate response to $+10{,}000$ oil carloads (\$ per bushel) | 0.06 |
| Mean elevator cash price, 2013–2014 (\$ per bushel) | 6.67 |
| Elasticity of wheat carloads to oil carloads | $-0.045$ |
| *Panel B: model objects implied by Corollary [1](#cor:observables)* |  |
| Boom-attributed change in corridor charge $q_T$ (\$ per bushel) | 0.573–0.691 |
| scarcity-only sensitivity, net of rail-rate response | 0.485–0.603 |
| Integrated corridor wedge $\widehat\Omega_T$ (midpoint approximation) | 0.086–0.104 |
| Normalized relative response, $-\widehat\Omega_T$ | $-0.104$ to $-0.086$ |
| Implied relative output change, $\varepsilon=0.3$ (log points) | $-3.1$ to $-2.6$ |
| Implied relative output change, $\varepsilon=0.5$ (log points) | $-5.2$ to $-4.3$ |
| Implied relative output change, $\varepsilon=1.0$ (log points) | $-10.4$ to $-8.6$ |
| Observed boom-attributed change in wheat carloads (log points) | $-4.4$ |
| Matched supply elasticity, upper bound | 0.43–0.51 |
| under the scarcity-only sensitivity | 0.49–0.61 |

*Notes:* Panel A values are taken from Bushnell et al. (2022), except that the year-specific shipment counts, spreads and cash prices come from the year-by-year summary table of the working-paper version (Bushnell et al. 2017), which the published version condenses to full-sample statistics. The spread response range spans the published specifications with and without aggregate rail-traffic controls; the auction premium converts the reported per-car price at 3,500 bushels per car. Panel B integrates Corollary [1](#cor:observables) over the episode at the period-average net producer price; the reported wedge is a midpoint approximation that differs from the exact log integral by less than 0.09 percent. The scarcity-only rows subtract the rail-rate (revenue-per-bushel) response under a one-for-one pass-through assumption. The output rows impose a constant common supply elasticity across wheat and the benchmark; log-point entries are 100 times the corresponding log change. The matched elasticity treats the benchmark response as negligible and is an upper bound whenever the benchmark weakly contracts. Every number is computed by the replication script; none is typed by hand.

Four caveats bound the exercise. First, the corollary is a local formula applied to a discrete episode; Panel B evaluates it at period-average prices. Second, the model has no storage or rerouting margin while Bushnell et al. (2022) document both. The observed shipment response therefore mixes production and inventory adjustments; the matched elasticity is a shipment elasticity rather than an acreage elasticity. The exercise is in that sense a conditional shipment-margin calibration. Third, wheat quantities originating in North Dakota itself changed little; the estimated decline is concentrated in surrounding origins. This pattern is consistent with inelastic residual demand for North Dakota wheat and with incidence appearing in prices where quantities cannot move. Fourth, the exercise is a calibration that reads magnitudes through the formula. It estimates nothing and tests nothing beyond the order-of-magnitude consistency that a one-episode design can support.

# Conclusion

This paper develops a network form of Dutch Disease. In the canonical account, a commodity boom contracts other tradables through factor reallocation and the spending-induced real appreciation. Here, the boom also changes the domestic cost of reaching world markets. When exporting sectors share scarce rail, port or terminal capacity, the boom raises corridor scarcity prices whenever its direct demand for capacity dominates the capacity released by general-equilibrium reallocation.

The central result is a network incidence formula. For any two non-booming sectors, their difference in normalized export-supply responses equals the negative of the difference in their effective corridor exposure, valued at the vector of induced scarcity-price changes. In observables, the same statement reads: the difference in corridor-level freight-cost shares, multiplied by the proportional changes in corridor prices, equals the negative of the relative export response per unit of supply elasticity. The formula retains its form when non-tradables reintroduce the classical spending channel and when hard capacity is replaced by smooth congestion. In the North Dakota oil-by-rail episode, its inputs are observed or econometrically estimated. The implied relative contraction of wheat exports is consistent in magnitude with the estimated decline in wheat rail shipments. The one-corridor model makes the mechanism transparent: if the boom raises the slot price, the sector that uses the shared corridor contracts in normalized supply relative to one that does not. This conclusion does not require the booming good to be physically heavier. Bulkiness is relational: it is the quantity of scarce network service required per unit of net producer revenue.

Three qualifications discipline the interpretation. First, the congestion response itself is an equilibrium object; a boom can release capacity in parameter regions where its indirect reallocation effects dominate. Second, dedicated infrastructure removes only a sector’s direct exposure to the contested corridor; common factor-market effects remain. Third, a hard-capacity slot price is both a transfer and the shadow value of relaxing a real constraint. Its incidence depends on rent ownership. Its envelope value under domestic ownership equals the marginal social value of capacity. Under smooth congestion, private costs, external costs and the value of capacity are different objects.

The policy implication is therefore narrow but useful. Expanding a binding corridor lowers its scarcity price and is most valuable where that price is high. This is not a presumption in favour of every infrastructure project: appraisal must compare the shadow benefit with construction and operating costs, account for rent ownership and consider whether pricing, reservation, expansion or dedication is the appropriate instrument.

The model is static and local. Endogenous routes, investment dynamics and entry or exit hysteresis are natural extensions that require additional structure. What survives across those extensions is the paper’s central insight: commodity booms can reshape export composition because access to international markets is produced with scarce domestic network capacity.

# Proofs

This appendix derives the general network system and then proves the one-corridor results. The argument is local: it differentiates firm optimality and market clearing directly rather than signing value-function cross-partials.

## A.1 General network system and Proposition [1](#prop:networkincidence)

Log-differentiating $\pi_iF_{i,L}(L_i;V_i)=w$, using $d\pi_i=dp_i-\boldsymbol\theta_i'd\boldsymbol\tau$ and $\chi_i=F_{i,LV}/F_{i,L}$, gives
$$
dL_i=a_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i-d\ln w-\boldsymbol c_i'd\boldsymbol\tau\right).
$$
Summing across sectors and imposing labour-market clearing yields
$$
A\,d\ln w+\boldsymbol C'd\boldsymbol\tau
 =\sum_i a_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i\right).
$$
For the active binding corridors, differentiation of capacity clearing gives
$$
\sum_i\boldsymbol\theta_i\left(F_{i,L}dL_i+F_{i,V}dV_i\right)=d\boldsymbol K.
$$
Because $F_{i,L}=w/\pi_i$, substitution of the labour responses produces
$$
\boldsymbol C\,d\ln w+\boldsymbol Dd\boldsymbol\tau
 =\sum_i a_i\boldsymbol c_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i\right)
 +\sum_i\frac{\boldsymbol\theta_iF_{i,V}}{w}dV_i-\frac{d\boldsymbol K}{w}.
$$
Together these equations give [\[eq:networksystem\]](#eq:networksystem) for a single price shock and fixed capacities. Eliminating $d\ln w$ gives the more general Schur-complement system
$$
\boldsymbol S d\boldsymbol\tau
 =\sum_i a_i(\boldsymbol c_i-\bar{\boldsymbol c})
 \left(\frac{dp_i}{\pi_i}+\chi_i dV_i\right)
 +\sum_i\frac{\boldsymbol\theta_iF_{i,V}}{w}dV_i-\frac{d\boldsymbol K}{w}.
$$
Assumption [1](#ass:networkregularity) makes $\boldsymbol S$ invertible. A single $dp_j$ proves [\[eq:qj\]](#eq:qj); a single $dV_j$ proves [\[eq:qV\]](#eq:qV); and setting all primitive changes to zero proves [\[eq:networkcapacityprice\]](#eq:networkcapacityprice).

Finally, for non-booming sectors $i$ and $k$,
$$
\frac{d\ln x_i}{\alpha_i\eta_i}
 =-d\ln w-\boldsymbol c_i'd\boldsymbol\tau,
 \qquad
 \frac{d\ln x_k}{\alpha_k\eta_k}
 =-d\ln w-\boldsymbol c_k'd\boldsymbol\tau.
$$
Subtracting cancels the common wage response and proves Proposition [1](#prop:networkincidence).

Corollary [1](#cor:observables) follows because every active corridor has $\tau_r>0$, so
$$
\boldsymbol c_i'd\boldsymbol\tau
 =\sum_r\frac{\theta_{ir}}{\pi_i}\,d\tau_r
 =\sum_r\frac{\tau_r\theta_{ir}}{\pi_i}\,\frac{d\tau_r}{\tau_r}
 =\sum_r\tilde s_{ir}\,d\ln\tau_r,
$$
and $\alpha_i\eta_i=\varepsilon_i$ by definition. The identical substitution with $g_r>0$ in place of $\tau_r$ gives the smooth-congestion form stated after Proposition [5](#prop:smoothincidence).

## A.2 Existence and determinacy

Write the planner problem in output space. Because each $F_i(\cdot;V_i)$ is strictly increasing with $F_i(0;V_i)=0$, the labour requirement $\ell_i(x_i)\equiv F_i^{-1}(x_i;V_i)$ is well defined, strictly increasing and strictly convex (the inverse of a strictly concave increasing function). The problem is
$$
\max_{\boldsymbol x\geq0}\;\sum_ip_ix_i
 \quad\text{subject to}\quad
 \sum_i\ell_i(x_i)\leq\bar L,
 \qquad
 \sum_i\theta_{ir}x_i\leq K_r\;\;\text{for all }r.
$$
The objective is linear and the feasible set is convex, closed and bounded (each $x_i\leq F_i(\bar L;V_i)$). An optimum therefore exists. Because a sufficiently small positive output vector satisfies every constraint strictly, Slater’s condition holds and Lagrange multipliers $(w,\boldsymbol\tau)\geq0$ exist. In a convex program the multiplier set is the set of dual optima and is therefore common to every primal optimum.

Suppose some multiplier vector has $w>0$. Complementary slackness then forces the labour constraint to bind at every optimum. If two distinct optima existed, their midpoint would be feasible, attain the same objective value and satisfy the labour constraint strictly – because $\sum_i\ell_i$ is strictly convex in every coordinate in which the optima differ – contradicting bindingness at every optimum. The allocation is therefore unique.

Uniqueness of the multipliers follows from Assumption [1](#ass:networkregularity). The gradients of the active constraints at the optimum are $\left(\ell_i'(x_i)\right)_i=\left(\pi_i/w\right)_i$ for labour, using $\ell_i'=1/F_{i,L}$ and the first-order conditions, and $(\theta_{ir})_i$ for each active corridor. Because dividing every component by $\pi_i>0$ is an invertible diagonal transformation, these gradients are linearly independent exactly when the vectors $\boldsymbol 1$ and $(c_{ir})_i$ are. Their Gram matrix in the $a_i$-weighted inner product is the coefficient matrix of [\[eq:networksystem\]](#eq:networksystem), which is positive definite exactly when $A>0$ and $\boldsymbol S$ is positive definite. Assumption [1](#ass:networkregularity) therefore delivers linear independence of the active constraint gradients and hence a unique $(w,\boldsymbol\tau)$. Proposition [4](#prop:welfare) shows that the auction-and-rebate equilibrium implements this allocation.

## A.3 Derivation of the one-corridor local system

Log-differentiating the first-order condition $\pi_i F_i'(L_i) = w$ gives
$$
\begin{equation}
  d \ln L_i = \eta_i \left( d \ln \pi_i - d \ln w \right),
  \qquad
  \eta_i \equiv -\frac{F_i'(L_i)}{L_i\, F_i''(L_i)} > 0.
  \label{eq:dlnL}
\end{equation}
$$
Multiplying by $L_i$ and using $a_i \equiv \eta_i L_i$ yields
$$
\begin{align}
  dL_B &= a_B \left( \frac{dp_B}{\pi_B} - d \ln w - c_B d\tau \right), \label{eq:dLB} \\
  dL_T &= -a_T \left( d \ln w + c_T d\tau \right), \label{eq:dLT} \\
  dL_M &= -a_M d \ln w. \label{eq:dLM}
\end{align}
$$
Differentiating labour-market clearing gives
$$
\begin{equation}
  dL_B + dL_T + dL_M = 0,
\end{equation}
$$
which becomes
$$
\begin{equation}
  A\, d \ln w + C\, d\tau = \frac{a_B}{\pi_B} dp_B.
  \label{eq:labdiff}
\end{equation}
$$
Because capacity binds, differentiation of [\[eq:capacity\]](#eq:capacity) gives
$$
\begin{equation}
  \theta_B F_B'(L_B)\, dL_B + \theta_T F_T'(L_T)\, dL_T = 0.
\end{equation}
$$
Using the first-order conditions $F_i'(L_i) = w/\pi_i$, this becomes
$$
\begin{equation}
  c_B dL_B + c_T dL_T = 0,
\end{equation}
$$
which, after substituting [\[eq:dLB\]](#eq:dLB)–[\[eq:dLT\]](#eq:dLT), rearranges to
$$
\begin{equation}
  C\, d \ln w + D\, d\tau = \frac{a_B c_B}{\pi_B} dp_B.
  \label{eq:capdiff}
\end{equation}
$$
Equations [\[eq:labdiff\]](#eq:labdiff) and [\[eq:capdiff\]](#eq:capdiff) are exactly [\[eq:system\]](#eq:system).

The determinant of the coefficient matrix is
$$
\begin{align}
  \Delta
  &= (a_B+a_T+a_M)(a_B c_B^2 + a_T c_T^2) - (a_B c_B + a_T c_T)^2 \nonumber \\
  &= a_B a_T (c_B-c_T)^2 + a_B a_M c_B^2 + a_T a_M c_T^2 > 0,
\end{align}
$$
which proves [\[eq:Delta\]](#eq:Delta). Cramer’s rule then gives [\[eq:dlnw\]](#eq:dlnw) and [\[eq:dtau\]](#eq:dtau). This proves Lemma [1](#lem:localsystem).

## A.4 Proof of Proposition [2](#prop:wedge)

For the two sectors not directly shocked, firm optimality implies
$$
\frac{1}{\alpha_T\eta_T}\frac{d\ln x_T}{dp_B}
 =-\frac{d\ln w}{dp_B}-c_T\frac{d\tau}{dp_B},
 \qquad
 \frac{1}{\alpha_M\eta_M}\frac{d\ln x_M}{dp_B}
 =-\frac{d\ln w}{dp_B}.
$$
Subtracting cancels the common wage response and proves part (i).

Under [\[eq:suff\]](#eq:suff), equations [\[eq:dlnw\]](#eq:dlnw) and [\[eq:dtau\]](#eq:dtau) imply
$$
\begin{equation}
  \frac{d \ln w}{d p_B} > 0
  \qquad \text{and} \qquad
  \frac{d\tau}{d p_B} > 0.
  \label{eq:signs}
\end{equation}
$$
This proves part (ii).

#### Low-exposure sector.

Because $\theta_M = 0$, the effective price $\pi_M = p_M$ is constant, so
$$
\begin{equation}
  \frac{d \ln L_M}{d p_B} = -\eta_M\, \frac{d \ln w}{d p_B} < 0,
  \label{eq:LMsign}
\end{equation}
$$
where the sign follows from [\[eq:signs\]](#eq:signs). Since $d \ln x_M = \alpha_M\, d \ln L_M$ with $\alpha_M \equiv F_M'(L_M) L_M / x_M \in (0,1)$, it follows that $d x_M / d p_B < 0$.

#### Shared-corridor sector.

Here $d \pi_T = -\theta_T\, d\tau$, so $d \ln \pi_T = -(\theta_T/\pi_T)\, d\tau$. Substituting,
$$
\begin{equation}
  \frac{d \ln L_T}{d p_B}
  = -\eta_T \left( \frac{d \ln w}{d p_B} + \frac{\theta_T}{\pi_T}\, \frac{d \tau}{d p_B} \right) < 0,
  \label{eq:LTsign}
\end{equation}
$$
by [\[eq:signs\]](#eq:signs). Since $d \ln x_T = \alpha_T\, d \ln L_T$ with $\alpha_T \in (0,1)$, $d x_T / d p_B < 0$.

Because the capacity constraint binds locally,
$$
\begin{equation}
  c_B dL_B + c_T dL_T = 0.
  \label{eq:caplocal}
\end{equation}
$$
Equation [\[eq:LTsign\]](#eq:LTsign) implies $dL_T < 0$, so [\[eq:caplocal\]](#eq:caplocal) implies $dL_B > 0$, and hence $dx_B/dp_B > 0$. This proves part (iii).

#### Bulky wedge.

Under $\eta_T = \eta_M \equiv \eta$, subtracting [\[eq:LMsign\]](#eq:LMsign) from [\[eq:LTsign\]](#eq:LTsign) gives
$$
\begin{equation}
  \left| \frac{d \ln L_T}{d p_B} \right| - \left| \frac{d \ln L_M}{d p_B} \right|
  = \eta\, \frac{\theta_T}{\pi_T}\, \frac{d \tau}{d p_B} > 0.
  \label{eq:wedgeL}
\end{equation}
$$
This proves Proposition [2](#prop:wedge)(iv). The wedge in log output follows only if the output elasticities are aligned. If in addition $\alpha_T = \alpha_M \equiv \alpha$, the output wedge is
$$
\begin{equation}
  W \equiv \left| \frac{d \ln x_T}{d p_B} \right| - \left| \frac{d \ln x_M}{d p_B} \right|
    = \alpha \eta\, \frac{\theta_T}{\pi_T}\, \frac{d \tau}{d p_B} > 0,
\end{equation}
$$
which proves Corollary [2](#cor:outputwedge).

## A.5 Congestion response and the opposite regime

By [\[eq:dtau\]](#eq:dtau), the sign of $d\tau/dp_B$ is the sign of $a_Mc_B+a_T(c_B-c_T)$. This proves Lemma [2](#lem:congresp). If $c_B\geq c_T$, both terms are non-negative and the response is strictly positive. If $c_T>c_B$, the response is positive exactly under the second condition in [\[eq:suff\]](#eq:suff). Its failure is an ordinary interior region – for example, when the low-exposure sector is small relative to $T$ – not merely a limiting case.

In the reverse regime $c_B>c_T$, equation [\[eq:dlnw\]](#eq:dlnw) gives $d\ln w/dp_B<0$ while $d\tau/dp_B>0$. Sector $M$ then expands through the wage response. Sector $T$ contracts if the corridor-price increase dominates the wage relief. Regardless of the wage sign, equation [\[eq:onecorridorincidence\]](#eq:onecorridorincidence) shows that the normalized $T$–$M$ response is negative exactly when $d\tau/dp_B>0$; with aligned $\alpha_i\eta_i$, the same is true of the unnormalized log-output difference. If $c_T>c_B$ but the congestion-response condition fails, $d\tau/dp_B<0$ and the normalized incidence reverses.

## A.6 What the baseline does and does not sign

The baseline also signs the response of the scarcity price to capacity, $d\tau/d\bar K<0$ (Proposition [3](#prop:gradient), proved below). What it does not sign is the full derivative $dW/d\bar K$. The wedge [\[eq:wedgeX\]](#eq:wedgeX) compounds the effective-exposure term $\theta_T/\pi_T$, the response $d\tau/dp_B$ and moving equilibrium weights. Only the first is signed analytically along the capacity path. Relation [\[eq:numericalgradient\]](#eq:numericalgradient) is therefore a numerical illustration rather than a closed-form result.

## A.7 Scope of the regularity condition

The conditions $\eta_T = \eta_M$ used in Proposition [2](#prop:wedge)(iv) and $\alpha_T = \alpha_M$ used in Corollary [2](#cor:outputwedge) are not essential to the basic mechanism. Without them, the exact employment wedge is
$$
\left| \frac{d \ln L_T}{dp_B} \right| - \left| \frac{d \ln L_M}{dp_B} \right|
  = \eta_T \frac{\theta_T}{\pi_T} \frac{d\tau}{dp_B}
  + (\eta_T-\eta_M)\frac{d \ln w}{dp_B}.
$$
The first term is the congestion channel. The second is a curvature correction coming from different labour-demand elasticities. Proposition [2](#prop:wedge)(iv) as stated shuts down that correction so the wedge is signed by the congestion channel alone. Likewise, Corollary [2](#cor:outputwedge) converts the employment wedge into an output wedge only under aligned output elasticities; without that extra assumption, the employment wedge remains the cleaner theoretical object.

## A.8 Proof of Proposition [3](#prop:gradient) (capacity-price gradient)

Hold prices fixed and differentiate the equilibrium system [\[eq:foc\]](#eq:foc)–[\[eq:capacity\]](#eq:capacity) with respect to $\bar K$ rather than $p_B$. With $dp_B = 0$, the labour-clearing differential [\[eq:labdiff\]](#eq:labdiff) becomes
$$
A\, d\ln w + C\, d\tau = 0.
$$
Differentiating the binding capacity constraint [\[eq:capacity\]](#eq:capacity) with $d\bar K \neq 0$ gives
$$
\theta_B F_B'(L_B)\, dL_B + \theta_T F_T'(L_T)\, dL_T = d\bar K,
$$
and substituting the first-order conditions $F_i'(L_i) = w/\pi_i$ turns this into $c_B\, dL_B + c_T\, dL_T = d\bar K / w$. Using [\[eq:dLB\]](#eq:dLB)–[\[eq:dLT\]](#eq:dLT) evaluated at $dp_B = 0$,
$$
-\big(C\, d\ln w + D\, d\tau\big) = \frac{d\bar K}{w},
  \qquad\text{i.e.}\qquad
  C\, d\ln w + D\, d\tau = -\frac{d\bar K}{w}.
$$
The two differentials therefore solve
$$
\begin{bmatrix} A & C \\ C & D \end{bmatrix}
  \begin{bmatrix} d\ln w \\ d\tau \end{bmatrix}
  =
  \begin{bmatrix} 0 \\ -\,d\bar K/w \end{bmatrix},
$$
and Cramer’s rule, with $\Delta = AD - C^2 > 0$ from [\[eq:Delta\]](#eq:Delta), gives
$$
\frac{d\tau}{d\bar K} = -\frac{A}{w\,\Delta} < 0,
  \qquad
  \frac{d\ln w}{d\bar K} = \frac{C}{w\,\Delta} > 0,
$$
since $A,C,w,\Delta>0$. This proves Proposition [3](#prop:gradient).

## A.9 The binding–slack boundary

By Corollary [2](#cor:outputwedge), $W=\alpha\eta(\theta_T/\pi_T)(d\tau/dp_B)$. If a binding branch approaches an interior, nonsingular slack threshold with [\[eq:suff\]](#eq:suff) strict, then $\theta_T/\pi_T\to\theta_T/p_T>0$ and [\[eq:congresp\]](#eq:congresp) implies a finite positive limit for $d\tau/dp_B$. The corridor-price component of $W$ therefore has a positive one-sided limit but is zero once capacity is strictly slack and $\tau$ is locally fixed at zero. This is a derivative kink at complementarity rather than a discontinuity in output levels. The strict relation [\[eq:numericalgradient\]](#eq:numericalgradient) inside the binding region remains a numerical result because its response/weight component is not signed.

## A.10 Proof of Proposition [5](#prop:smoothincidence)

Firm optimality in the smooth environment gives the same labour differential as in the hard model, with $d\boldsymbol\tau$ replaced by $d\boldsymbol g$:
$$
dL_i=a_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i
 -d\ln w-\boldsymbol c_i'd\boldsymbol g\right).
$$
Labour clearing therefore gives
$$
A\,d\ln w+\boldsymbol C'd\boldsymbol g
 =\sum_i a_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i\right).
$$
Differentiating $\boldsymbol Q=\sum_i\boldsymbol\theta_iF_i$ and using $F_{i,L}=w/\pi_i$ yields
$$
\frac{d\boldsymbol Q}{w}
 =\sum_i a_i\boldsymbol c_i
 \left(\frac{dp_i}{\pi_i}+\chi_i dV_i\right)
 +\sum_i\frac{\boldsymbol\theta_iF_{i,V}}{w}dV_i
 -\boldsymbol C\,d\ln w-\boldsymbol Dd\boldsymbol g.
$$
For fixed capacities, $d\boldsymbol g=\boldsymbol\Gamma d\boldsymbol Q$. The two market-clearing equations can thus be written
$$
\begin{bmatrix}
 A&\boldsymbol C'\\
 \boldsymbol C&\boldsymbol D+(1/w)\boldsymbol\Gamma^{-1}
 \end{bmatrix}
 \begin{bmatrix}d\ln w\\d\boldsymbol g\end{bmatrix}
 =
 \begin{bmatrix}
 \sum_i a_i(dp_i/\pi_i+\chi_i dV_i)\\
 \sum_i a_i\boldsymbol c_i(dp_i/\pi_i+\chi_i dV_i)
 +\sum_i\boldsymbol\theta_iF_{i,V}dV_i/w
 \end{bmatrix}.
$$
Eliminating $d\ln w$ produces the Schur complement $\boldsymbol S_g$ in [\[eq:smoothschur\]](#eq:smoothschur). A single $dp_j$ gives [\[eq:smoothprice\]](#eq:smoothprice); a single $dV_j$ gives [\[eq:smoothprimitive\]](#eq:smoothprimitive). For two sectors not directly shocked,
$$
\frac{d\ln x_i}{\alpha_i\eta_i}
 =-d\ln w-\boldsymbol c_i'd\boldsymbol g,
 \qquad
 \frac{d\ln x_k}{\alpha_k\eta_k}
 =-d\ln w-\boldsymbol c_k'd\boldsymbol g.
$$
Subtraction proves [\[eq:smoothincidence\]](#eq:smoothincidence).

For capacity changes, $d\boldsymbol U=\operatorname{diag}(1/\boldsymbol K)
[d\boldsymbol Q-\operatorname{diag}(\boldsymbol U)d\boldsymbol K]$, so $d\boldsymbol g=\boldsymbol\Gamma[d\boldsymbol Q-
\operatorname{diag}(\boldsymbol U)d\boldsymbol K]$. Substitution and elimination of the wage give [\[eq:smoothcapacity\]](#eq:smoothcapacity). Finally, for real corridor cost $C_r(Q_r,K_r)=Q_rg_r(Q_r/K_r)$, direct differentiation gives
$$
\frac{\partial C_r}{\partial Q_r}=g_r(U_r)+U_rg_r'(U_r),
 \qquad
 -\frac{\partial C_r}{\partial K_r}=U_r^2g_r'(U_r).
$$
The first expression separates average private cost from the marginal congestion externality; the second is the planner’s envelope value of capacity before its construction or operating cost.

## A.11 The augmented economy with non-tradables: proof of Proposition [6](#prop:nontradables)

Let $E$ denote national income at market prices. Ownership of labour, the specific factors and the corridor authorities implies $E=\sum_ip_ix_i+p_Nx_N$, where the sum runs over tradables. Cobb–Douglas preferences give the demand condition $p_NC_N=\mu E$ and non-tradable market clearing requires $x_N=C_N$; the remaining share $1-\mu$ is spent on the imported traded composite, so trade is balanced and all domestic tradable output is exported. The non-tradable firm’s optimality condition is $p_NF_{N,L}(L_N;V_N)=w$. Define $\eta_N$, $a_N\equiv\eta_NL_N$, and $\alpha_N\equiv F_{N,L}L_N/x_N$ as for the tradable sectors.

Consider a boom $dz_j\in\{dp_j,dV_j\}$ in tradable sector $j$ at fixed capacities. The tradable labour differentials are unchanged from Appendix A.1,
$$
dL_i=a_i\left(\frac{dp_i}{\pi_i}+\chi_i dV_i-d\ln w-\boldsymbol c_i'd\boldsymbol\tau\right),
$$
while the non-tradable firm gives $dL_N=a_N(d\ln p_N-d\ln w)$. Labour-market clearing, $\sum_idL_i+dL_N=0$, becomes
$$
(A+a_N)\,d\ln w+\boldsymbol C'd\boldsymbol\tau-a_N\,d\ln p_N
 =a_j\left(\frac{dp_j}{\pi_j}+\chi_j dV_j\right).
$$
The non-tradable has zero corridor requirements, so differentiation of the active capacity constraints is exactly as in Appendix A.1:
$$
\boldsymbol C\,d\ln w+\boldsymbol D\,d\boldsymbol\tau
 =a_j\boldsymbol c_j\left(\frac{dp_j}{\pi_j}+\chi_j dV_j\right)
 +\frac{\boldsymbol\theta_jF_{j,V}}{w}\,dV_j.
$$
Differentiating $\ln p_N+\ln x_N=\ln\mu+\ln E$ and using $d\ln x_N=\alpha_N\eta_N(d\ln p_N-d\ln w)$ gives
$$
\left(1+\alpha_N\eta_N\right)d\ln p_N-\alpha_N\eta_N\,d\ln w=d\ln E,
$$
where the income differential, substituting $F_{i,L}=w/\pi_i$ and $p_NF_{N,L}=w$, is
$$
E\,d\ln E=x_j\,dp_j+p_jF_{j,V}\,dV_j
 +w\sum_i\frac{p_i}{\pi_i}\,dL_i+x_N\,dp_N+w\,dL_N.
$$
Substituting the labour differentials makes this a linear system in $(d\ln w,\,d\boldsymbol\tau,\,d\ln p_N)$. Because regularity of the augmented equilibrium makes its coefficient matrix nonsingular, the responses – in particular $\partial\boldsymbol\tau/\partial z_j$ – are well defined.

The proof of the proposition is now immediate. For any tradable sector $i$ not directly shocked, firm optimality gives
$$
\frac{1}{\alpha_i\eta_i}\,d\ln x_i=-d\ln w-\boldsymbol c_i'd\boldsymbol\tau,
$$
exactly as in the baseline: neither $p_N$ nor $\mu$ enters a tradable’s first-order condition directly. Subtracting the same expression for sector $k$ cancels the common wage response – which now contains the spending channel – and leaves [\[eq:ntincidence\]](#eq:ntincidence). Because every active corridor has $\tau_r>0$, the substitution of Corollary [1](#cor:observables) applies unchanged. $\qed$

# Extensions

This appendix sketches the two extensions referenced in Section [4.4](#subsec:extensions). They indicate how omitted equilibrium or dynamic terms enter; fully signing those terms would require additional structure.

## B.1 Endogenous capacity

Let $\bar K$ be chosen before the boom at convex installation cost $c(\bar K)$, with $c',c''>0$. The first-order condition equates marginal installation cost to the expected scarcity value, $c'(\bar K)=\mathbb E\tau$. In the short run capacity is fixed. In the long run expansion lowers $\tau$ by Proposition [3](#prop:gradient); the effect on the complete wedge additionally depends on the response and equilibrium-weight terms identified above. The static condition determines desired capacity rather than the speed of adjustment. Persistence would require investment lags, adjustment costs or financing constraints. Claims across economies about those frictions remain conjectures until they are modelled or measured.

## B.2 Hysteresis in the non-booming sector

Suppose entry into sector $T$ requires a sunk cost and re-entry after exit is costly. During the boom, the corridor payment $\tau\theta_T$ can depress the effective price $\pi_T$ enough to push marginal producers below an exit threshold. When the boom ends and $\tau$ falls, the sunk cost can deter re-entry and the contraction may outlive the shock. This applies the hysteresis logic of Krugman (1987) and Baldwin (1988) to congestion rather than to the exchange rate. Whether persistence occurs and how it varies with capacity cannot be determined without modelling the distribution of producers and the entry and exit margins.

# Data and code availability

The paper uses no primary data. The calibration in Section [5](#sec:calibration) uses only estimates and summary statistics reported by Bushnell et al. (2022) and, for the year-specific means, by the working-paper version of that study (Bushnell et al. 2017), entered as named constants in the replication code. Code reproducing the numerical illustrations, the calibration table and the symbolic and numerical consistency checks is provided in the accompanying replication archive.

# Declaration of generative AI and AI-assisted technologies in the manuscript preparation process

During the preparation of this work, the author used Anthropic Claude and OpenAI Codex to assist with mathematical and code verification and to improve the clarity and organization of the manuscript. The author also used Refine (refine.ink), an automated review service, for pre-submission feedback. The author reviewed and edited all resulting material and takes full responsibility for the content of the paper.

# References

Allen, Treb, and Costas Arkolakis. 2022. “The Welfare Effects of Transportation Infrastructure Improvements.” *Review of Economic Studies* 89 (6): 2911–57.

Asturias, Jose. 2020. “Endogenous Transportation Costs.” *European Economic Review* 123: 103366. <https://doi.org/10.1016/j.euroecorev.2019.103366>.

Atkin, David, and Dave Donaldson. 2015. *Who’s Getting Globalized? The Size and Implications of Intra-National Trade Costs*. NBER Working Paper 21439.

Bahar, Dany, and Miguel A. Santos. 2018. “One More Resource Curse: Dutch Disease and Export Concentration.” *Journal of Development Economics* 132: 102–14.

Baldomero-Quintana, Luis. 2025. “How Infrastructure Shapes Comparative Advantage.” *Journal of International Economics* 155: 104083.

Baldwin, Richard. 1988. “Hysteresis in Import Prices: The Beachhead Effect.” *American Economic Review* 78 (4): 773–85.

Brancaccio, Giulia, Myrto Kalouptsidi, and Theodore Papageorgiou. 2020. “Geography, Transportation, and Endogenous Trade Costs.” *Econometrica* 88 (2): 657–91.

Bushnell, James B., Jonathan E. Hughes, and Aaron Smith. 2017. *Food Vs. Fuel? Impacts of Petroleum Shipments on Agricultural Prices*. Working Paper No. 23924. National Bureau of Economic Research.

Bushnell, James B., Jonathan E. Hughes, and Aaron Smith. 2022. “Food Versus Fuel? Impacts of the North Dakota Oil Boom on Agricultural Prices.” *Journal of the Association of Environmental and Resource Economists* 9 (1): 79–112. <https://doi.org/10.1086/716522>.

Corden, W. Max, and J. Peter Neary. 1982. “Booming Sector and de-Industrialisation in a Small Open Economy.” *The Economic Journal* 92 (368): 825–48.

Coşar, A. Kerem, and Banu Demir. 2016. “Domestic Road Infrastructure and International Trade: Evidence from Turkey.” *Journal of Development Economics* 118: 232–44.

Donaldson, Dave. 2018. “Railroads of the Raj: Estimating the Impact of Transportation Infrastructure.” *American Economic Review* 108 (4–5): 899–934.

Ducruet, César, Réka Juhász, Dávid Krisztián Nagy, and Claudia Steinwender. 2024. “All Aboard: The Effects of Port Development.” *Journal of International Economics* 151: 103963.

Fajgelbaum, Pablo D., and Edouard Schaal. 2020. “Optimal Transport Networks in Spatial Equilibrium.” *Econometrica* 88 (4): 1411–52.

Fuchs, Simon, and Woan Foong Wong. 2026. *Multimodal Transport Networks*. NBER Working Paper 35065.

Harding, Torfinn, and Anthony J. Venables. 2016. “The Implications of Natural Resource Exports for Nonresource Trade.” *IMF Economic Review* 64 (2): 268–302.

Krugman, Paul. 1987. “The Narrow Moving Band, the Dutch Disease, and the Competitive Consequences of Mrs. Thatcher.” *Journal of Development Economics* 27 (1–2): 41–55.

Limão, Nuno, and Anthony J. Venables. 2001. “Infrastructure, Geographical Disadvantage, Transport Costs, and Trade.” *World Bank Economic Review* 15 (3): 451–79.

Wijnbergen, Sweder van. 1984. “The ‘Dutch Disease’: A Disease After All?” *The Economic Journal* 94 (373): 41–55.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: I thank Maarten Bosker for very useful comments on an earlier version of this paper. An automated review by Refine (refine.ink) identified several points of imprecision that this version addresses. This paper was created with the help of Anthropic’s Claude and OpenAI’s Codex. Cite this paper as: Fourie, Johan. 2026. “Bulky: Commodity Booms and Shared Transport Capacity.” Working Paper, Department of Economics, Stellenbosch University.
