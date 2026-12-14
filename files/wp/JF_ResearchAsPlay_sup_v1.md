---
author:
- Johan Fourie[^1]
bibliography: references_spp_v3.bib
reference-section-title: References
title: "*Research as play: Artificial intelligence, leisure, and the scientific career*: analytical supplement[^2]"
---

> Figures and typeset tables are omitted from this Markdown version.
> The complete paper, with all figures, is in JF_ResearchAsPlay_sup_v1.pdf.


Cheaper research tools can bring inquiry into the leisure of people with ordinary jobs. They can also change which tasks institutions pay people to do. This model separates access to research, enjoyment per project, and paid employment. Wider access does not ensure more actual players, and a profession concentrated on verification need not employ fewer people. Research output means conjectures until shared verification gives it public value.

# Outsiders and their time

**Assumption 1** (Income and available hours). *A mass $N>0$ of outsiders has unearned income $y\in[0,\bar y]$, where $0<c<\bar y$. Income has distribution $F$ and continuous density $f>0$. Each outsider has one unit of time and must finance consumption $c$. A day job pays $w_0>c$ per unit of work and supplies exactly $h(y)=(c-y)_+/w_0$ hours; no overtime is available. Thus discretionary time is
$$
\begin{equation}
\label{e:leisure}
\ell(y)=1-\frac{(c-y)_+}{w_0}.
\end{equation}
$$
Taste $\theta\in[0,1]$ has any fixed probability distribution $G$ and is independent of $y$. An outsider with $y\ge c$ is called a rentier, solely to denote someone who need not work.*

The restriction on job hours is substantive. A cap on hours alone would not derive [\[e:leisure\]](#e:leisure); a person who values additional consumption might work up to the cap. Here the offered hours finance subsistence, and unearned income releases time. Neither recognition nor enjoyment can pay for consumption.

**Assumption 2** (Projects and enjoyment). *AI level $a$ lies on a finite interval $[0,A]$. A project takes $\phi(a)\in(0,1]$ time, with $\phi(0)=1$ and $\phi'<0$. Its intrinsic reward, measured in utility units, is
$$
\begin{equation}
\label{e:utility}
u(\theta,a)=\theta H(a)+(1-\theta)M(a),\qquad H'>0,\quad M'<0.
\end{equation}
$$
Sharing a project earns non-cash recognition $b\ge0$ and costs hassle $k\ge0$, in the same utility units. Both are constant. Other leisure gives zero utility. Rewards are additive across projects. An outsider chooses either $q=0$ or $1\le q\le\ell/\phi$; output is divisible above the one-project entry requirement. Ties favour playing and sharing.*

These preferences make an active player use all discretionary time. Divisibility keeps output tractable: integer projects would give $\lfloor\ell/\phi\rfloor$ and change the output-share identity below. The specification therefore describes project-equivalent activity, conditional on enough time to complete a first project. It does not estimate hours spent on research rather than other enjoyable leisure.

# Access and the distribution of output

Write $r=(b-k)_+$, $p(a)=\Pr_G\{u(\theta,a)+r\ge0\}$, and define
$$
\begin{equation}
\label{e:threshold}
t(a)=\max\{0,c-w_0[1-\phi(a)]\},\quad
T(t)=1-F(t),\quad J(t)=\int_t^{\bar y}\ell(y)f(y)\,dy.
\end{equation}
$$
The share with enough time is $T(t)$. The mass of actual players is $P=NpT$, and total play output is $Q=NpJ/\phi$. These expressions distinguish feasibility from willingness.

**Proposition 1** (Wider access and unequal output). *An outsider has time for research if and only if $y\ge t(a)$. On $0<t<c$, $t'=w_0\phi'<0$ and the feasible share rises. People with $y=0$ gain access if and only if $\phi\le1-c/w_0$; decreasing $\phi$ alone need not reach that level. If $p>0$, the rentiers’ shares of players and output are
$$
\begin{equation}
\label{e:shares}
s_P=\frac{1-F(c)}{T(t)},\qquad s_Q=\frac{1-F(c)}{J(t)},\qquad
\frac{s_Q}{s_P}=\frac{T(t)}{J(t)}
=\frac{1}{\mathbb E[\ell(y)\mid y\ge t]}.
\end{equation}
$$
The last ratio equals one at $a=0$, exceeds one when $t<c$, and rises strictly as $t$ falls through $(0,c)$. Both rentier shares fall in that interval, but the output share falls proportionately more slowly. Once $t=0$, both shares are constant.*

*Proof.* Substituting [\[e:leisure\]](#e:leisure) in $\ell\ge\phi$ gives [\[e:threshold\]](#e:threshold). The derivative follows where the maximum is interior; otherwise the threshold is zero. At $a=0$ it is $c$. Independence makes the willing fraction $p$ the same at every income. Rentiers therefore supply $Np[1-F(c)]$ players and $Np[1-F(c)]/\phi$ projects. Division by $P$ and $Q$ gives [\[e:shares\]](#e:shares).

For $t<c$, some entrants have $\ell<1$, so $J<T$; at $t=c$, $J=T$. The fundamental theorem of calculus gives $T_t=-f(t)$ and $J_t=-\ell(t)f(t)$. Consequently,
$$
\begin{equation}
\label{e:sharederivative}
\frac{d(T/J)}{dt}=\frac{f(t)[T\ell(t)-J]}{J^2}<0,
\end{equation}
$$
because leisure is strictly greater than $\ell(t)$ on a set of positive mass above $t$. Multiplication by $t'<0$ gives the rising ratio. More precisely,
$$
\frac{d\log s_P}{da}=\frac{f(t)}{T}t'
<\frac{\ell(t)f(t)}{J}t'=\frac{d\log s_Q}{da}<0.
$$
At $t=0$ the income set no longer changes. All common factors $p$ and $1/\phi$ cancel from the shares, even if willingness changes with AI. ◻

Independence is needed for the income-only expression, unless everyone is willing. Without it, $s_Q/s_P=1/\mathbb E[\ell\mid\text{actual player}]$ still holds whenever rentier players have positive mass. Its movement then also depends on income-specific entry and exit. The model establishes a precise proportional comparison, not a universal ordering of every measure of inequality. Verification checks 1–7 cover this proposition.

# Enjoyment and sharing

**Proposition 2** (Opposite changes in reward per project). *At a given AI level,
$$
\begin{equation}
\label{e:taste}
u_a>0\quad\Longleftrightarrow\quad
\theta>\theta^*(a)=\frac{|M'(a)|}{H'(a)+|M'(a)|}.
\end{equation}
$$
Equality gives zero change. This sorts gains in reward per project, not necessarily entry, total enjoyment, or professional status. Actual participation and total output can fall even as access widens.*

*Proof.* Differentiation gives $u_a=\theta H'-(1-\theta)|M'|$. Rearranging the inequality, using $H'+|M'|>0$, gives [\[e:taste\]](#e:taste) and its equality case. To establish the qualification, take independent uniform income on $[0,2]$ and uniform tastes, $c=1$, $w_0=2$, $b=k=0$, $\phi=e^{-0.1a}$, $H=0.1+0.01a$, and $M=0.2-2a$. At $a=0$ everyone is willing and half can play. At $a=0.5$ the willing fraction is $0.105/0.905<0.117$ and the feasible fraction is less than one. Hence participation falls below its initial $N/2$ despite wider access. Output is at most $0.117N/e^{-0.05}<0.124N$, below its initial $N/2$. A craft type with $u=1-0.1a$ and $\phi=e^{-a}$ has total enjoyment $\ell e^a(1-0.1a)$ when active. Its derivative is positive at $a=0.5$ although $u_a<0$. These examples satisfy the stated project preferences. ◻

The marginal taste in [\[e:taste\]](#e:taste) need not be the entry cutoff. Entry depends on the levels of $H$, $M$, and recognition, whereas the gain depends on their derivatives. No assumption assigns creation tastes to outsiders and craft tastes to professionals. Such a difference would need evidence. Checks 8–12 cover the result and its counterexamples.

**Proposition 3** (Private play and public supply). *An outsider plays if and only if $y\ge t$ and $u+r\ge0$. An active player produces $q=\ell/\phi$ and shares if and only if $b\ge k$. Thus shared supply is
$$
\begin{equation}
\label{e:sharing}
S(a)\equiv Q_{\rm pub}(a)=\mathbf 1\{b\ge k\}\frac{Np(a)J(t(a))}{\phi(a)}.
\end{equation}
$$
When $b<k$, play has no public production spillover in this model. With a fixed positive willing fraction, private output rises as $\phi$ falls. Without that restriction, its change is unsigned.*

*Proof.* Sharing changes utility by $b-k$ per project, so it is optimal precisely when $b\ge k$, under the tie convention. The resulting net reward is $u+r$. If this is negative, $q=0$ is optimal. If it is non-negative and at least one project fits, linearity and the tie convention give $q=\ell/\phi$. Integration yields [\[e:sharing\]](#e:sharing). If $b<k$, $S=0$ at every AI level. For fixed $p>0$, a fall in $\phi$ strictly increases every incumbent’s output and weakly expands the feasible set. Total output therefore rises. Proposition [2](#p:taste) gives a counterexample when $p$ changes. ◻

Checks 13–16 cover these choices. Sharing means making work available for checking; it does not mean acceptance by a journal or successful certification.

# Paid research and the funder

**Assumption 3** (Professional labour and its price). *Professionals form a separate pool with perfectly elastic supply at wages $w_C(a)>0$ and $w_V(a)>0$, per full-time work period. Each supplies one unit of creation or verification time. Write $L_C,L_V$ for the masses employed and $L=L_C+L_V$ for full-time-equivalent employment. The wages may be represented as
$$
\begin{equation}
\label{e:wages}
w_j(a)=\bar U-u_j(a),\qquad j\in\{C,V\},
\end{equation}
$$
where $\bar U$ is the reservation value of the complete alternative package and $u_j$ is a role amenity per work period, in consumption-equivalent units. Assume $w_j\ge c$ so that a professional without unearned income can cover subsistence. If the comparison $u_V(a)<u_C(0)$ is imposed, it gives $w_V(a)>w_C(0)$.*

The calculation below needs only positive wages. The separate cash condition prevents unpaid amenities from being treated as spendable income. The pool is distinct from the outsiders, so accepting an academic job does not mechanically subtract a player from $S$. If outsiders could switch into academic work, their alternative would include both their day job and research leisure; [\[e:wages\]](#e:wages) with a common constant $\bar U$ would generally be inadequate. That labour-supply problem is outside this small model.

Role amenities are deliberately not set equal to $\bar\theta H+(1-\bar\theta)M$. The latter is a reward per project. If professionals received the same additive reward, their amenity per work period would instead be $[\bar\theta H+(1-\bar\theta)M]/\phi$. Removing the representative professional taste avoids an unnecessary unit mismatch. Neither representation is needed for the employment result; wages can be held fixed.

**Assumption 4** (Certification and public demand). *Shared outsider projects and paid projects are perfect substitutes in a conjecture index $Q_C=S+L_C/\phi$. Certified science is an index
$$
\begin{equation}
\label{e:production}
Y=Q_C^\alpha L_V^\beta,\qquad \alpha\in(0,1),\quad \beta=1-\alpha.
\end{equation}
$$
The funder takes $S$, technology, and wages as given and chooses non-negative employment to maximise
$$
\begin{equation}
\label{e:objective}
B_\eta(Y)-w_CL_C-w_VL_V,\qquad
B_\eta(Y)=
\begin{cases}(Y^{1-\eta}-1)/(1-\eta),&\eta\ne1,\\ \log Y,&\eta=1,
\end{cases}
\quad\eta>0.
\end{equation}
$$
At $Y=0$, use the continuous limit for $\eta<1$ and $-\infty$ for $\eta\ge1$. The benefit scale and productivity scale are normalised to one.*

The output index is not a count of certified papers. Cobb–Douglas production makes verification essential at the aggregate level: $Y=0$ when $L_V=0$. It does not require a fixed number of checking hours for each conjecture, and it allows unbounded output from an increasing conjecture stock at fixed positive verification. Quality differences, duplication, and reviewer congestion are absent. Only the part of public value produced through [\[e:production\]](#e:production) enters the funder’s objective.

# The optimal task mix

At a fixed AI level, let $p_C=w_C\phi$ be the cost of one paid conjecture and define
$$
\begin{equation}
\label{e:interior}
\begin{gathered}
d=\left(\frac{p_C}{\alpha}\right)^\alpha
  \left(\frac{w_V}{\beta}\right)^\beta,\quad
Y_I=d^{-1/\eta},\quad D=\alpha+\beta\eta>0,\\
Q_I=\frac{\alpha}{p_C}Y_I^{1-\eta},\quad
V_I=\frac{\beta}{w_V}Y_I^{1-\eta},\qquad D=1-\beta(1-\eta).
\end{gathered}
\end{equation}
$$

**Proposition 4** (Existence and the verification corner). *For every $\eta>0$ and finite $S\ge0$, the funder has a unique finite optimum with $L_V>0$. It is
$$
\begin{equation}
\label{e:solution}
(L_C,L_V)=
\begin{cases}
\bigl(\phi(Q_I-S),V_I\bigr),&S<Q_I,\\[2pt]
\displaystyle\left(0,\left[\frac{\beta}{w_V}S^{\alpha(1-\eta)}\right]^{1/D}\right),&S\ge Q_I.
\end{cases}
\end{equation}
$$
The formulas agree at $S=Q_I$. At fixed technology and wages, shared play displaces paid creation one for one in project equivalents until the corner: $\partial L_C/\partial S=-\phi$ and $\partial L_V/\partial S=0$ for $S<Q_I$.*

*Proof.* Put $Q=S+L_C/\phi$ and $V=L_V$. The problem is to maximise $B_\eta(Q^\alpha V^\beta)-p_C(Q-S)-w_VV$ on $Q\ge S$, $V\ge0$. For $0<\eta<1$, the benefit grows at most as $(Q+V)^{1-\eta}$, slower than linear cost. For $\eta=1$ it grows logarithmically; for $\eta>1$ it is bounded above. Thus the objective tends to $-\infty$ as $Q+V\to\infty$. It is upper semicontinuous with the specified boundary values, so it attains a maximum.

Positive output is feasible. Any zero-output allocation with positive paid inputs is dominated by zero employment. If $\eta\ge1$, zero output cannot be optimal. For $\eta<1$ and $S>0$, increasing $V$ from zero gives a benefit increment proportional to $V^{\beta(1-\eta)}$, which dominates its linear cost near zero. For $S=0$, increasing both inputs along a ray gives an increment proportional to $t^{1-\eta}$, again dominating linear cost. Hence $Q,V>0$ at the optimum. Cobb–Douglas is strictly concave except along proportional input vectors; $B_\eta$ is increasing and strictly concave. Its composition is therefore strictly concave on the positive orthant, including along those rays, which proves uniqueness.

The first-order conditions for an interior optimum are
$$
\begin{equation}
\label{e:foc}
\alpha Y^{1-\eta}/Q=p_C,\qquad
\beta Y^{1-\eta}/V=w_V.
\end{equation}
$$
Substituting $Q=\alpha Y^{1-\eta}/p_C$ and $V=\beta Y^{1-\eta}/w_V$ into production gives $Y^\eta=\alpha^\alpha\beta^\beta/(p_C^\alpha w_V^\beta)=1/d$. This gives all three interior quantities in [\[e:interior\]](#e:interior). They are feasible with positive creation precisely when $S<Q_I$. If $S\ge Q_I$, strict concavity places the constrained optimum at $Q=S$. The verification condition becomes $V^D=(\beta/w_V)S^{\alpha(1-\eta)}$, giving [\[e:solution\]](#e:solution). At this solution the marginal benefit of $Q$ is $\alpha(\beta/w_V)^{\beta(1-\eta)/D}S^{-\eta/D}$. It equals $p_C$ at $Q_I$ and decreases strictly in $S$, so the creation Kuhn–Tucker inequality holds exactly when $S\ge Q_I$. Differentiating the interior allocation gives the crowding-out derivatives. ◻

Checks 17–23 compare this solution with numerical optimisation, including $S=0$, the boundary, and $\eta=1$. If all play is private, $S=0<Q_I$: paid creation survives.

# Does paid employment rise?

Consider $a_1>a_0$. Use subscripts for the optimal quantities at each endpoint and let $Q_0=S_0+L_{C0}/\phi_0$ and $K_0=L_0/L_{V0}\ge1$. The initial allocation may be in either regime. Keep $\alpha$ and $\eta$ fixed.

**Proposition 5** (Employment with paid verification only). *Suppose $S_1\ge Q_{I1}$, so $L_{C1}=0$. Then
$$
\begin{equation}
\label{e:endpoint}
L_1>L_0\quad\Longleftrightarrow\quad
\left(\frac{S_1}{Q_0}\right)^{\alpha(1-\eta)}
>\frac{w_{V1}}{w_{V0}}K_0^{D}.
\end{equation}
$$
For an initial interior allocation,
$$
\begin{equation}
\label{e:initialfactor}
K_0=1+\frac{\alpha}{\beta}\frac{w_{V0}}{w_{C0}}
\left(1-\frac{S_0}{Q_0}\right).
\end{equation}
$$
For an initial corner, $K_0=1$. On a differentiable interval strictly inside the verification-only regime,
$$
\begin{equation}
\label{e:local}
\frac{L'}{L}=\frac{\alpha(1-\eta)S'/S-w_V'/w_V}{D}.
\end{equation}
$$
At fixed verification pay, more shared output raises employment when $\eta<1$, leaves it unchanged when $\eta=1$, and reduces it when $\eta>1$. Higher verification pay reduces employment in every case.*

*Proof.* The verification first-order condition holds at both endpoints, even if creation is positive initially. Substituting production into that condition gives
$$
L_{V0}^{D}=\frac{\beta}{w_{V0}}Q_0^{\alpha(1-\eta)},\qquad
L_{V1}^{D}=\frac{\beta}{w_{V1}}S_1^{\alpha(1-\eta)}.
$$
Dividing and taking the positive $D$th root gives
$$
\frac{L_1}{L_0}=\frac{1}{K_0}
\left[\frac{w_{V0}}{w_{V1}}
\left(\frac{S_1}{Q_0}\right)^{\alpha(1-\eta)}\right]^{1/D},
$$
which proves [\[e:endpoint\]](#e:endpoint), including equality and reversal. For an initial interior, dividing the two conditions in [\[e:foc\]](#e:foc) gives $Q_0/L_{V0}=\alpha w_{V0}/(\beta w_{C0}\phi_0)$. Use $L_{C0}=\phi_0(Q_0-S_0)$ to obtain [\[e:initialfactor\]](#e:initialfactor). Log-differentiating the corner formula proves [\[e:local\]](#e:local); $D>0$ gives its signs. ◻

The proposed condition omitted the term $1-S_0/Q_0$. Its multiplier is correct only when initial shared play is zero. At the historical benchmark, willing rentiers can already share, so $S_0=0$ cannot generally be assumed. Nor is $\eta<1$ necessary without further restrictions. For example, take $\alpha=0.1$, $\eta=2$, $(\phi_0,w_{C0},w_{V0},S_0)=(1,0.5,2,0)$ and $(\phi_1,w_{C1},w_{V1},S_1)=(0.5,2,0.6,2Q_0)$. The final allocation is a corner and employment rises, although $w_{V1}>w_{C0}$. Consumption $c=0.4$ is affordable at all these wages. Checks 24–30 verify the criterion and counterexamples.

If $S_1\ge Q_0$ and $w_{V1}\ge w_{V0}$, then $\eta\ge1$ makes the left side of [\[e:endpoint\]](#e:endpoint) at most one and the right side at least one. Under those added conditions, $\eta<1$ is necessary for growth, though not sufficient. The corner itself requires $S(a)\ge Q_I(a)$ at each AI level. Faster paid creation can raise $Q_I$ enough to bring paid creators back; there is no irreversible transition.

# One illustration

*[Figure not reproduced here — see JF_ResearchAsPlay_sup_v1.pdf]*
Wider access and two possible employment paths. Panel A distinguishes the share of outsiders who can play from rentiers’ shares among players and in play output. Panels B and C divide paid full-time equivalents into creation (plum) and verification (blue); the dashed line is each scenario’s initial total. Only $\eta$ differs across the employment scenarios. These are model calculations, not estimates.

The illustration uses $y\sim U[0,1.2]$, $\theta\sim U[0,1]$, $c=1$, $w_0=1.25$, $N=0.65$, $\phi=e^{-a}$, $H=0.2+0.1a$, and $M=0.4-0.1a$ for $a\in[0,2]$. Take $b=k=0$, so everyone is willing and shares under the tie convention. The remaining parameters are $\alpha=0.4$, $w_C=1$, and $w_V=1.2$; $\eta=0.5$ in B and $\eta=1.5$ in C. For example, $\bar U=2$, $u_C=1$, and $u_V=0.8$ support those wages. All outsiders have time to play by $a=\log 5$. Rentiers then constitute one sixth of players and one quarter of play output. By $a=2$, paid creation is zero in both scenarios; total paid employment is 1.71 and 0.46 times its respective initial level. Checks 31–32 verify these quantities. The rising path initially dips as shared play displaces paid creation before verification expands.

# What the model does not say

This model concerns desk research using accessible tools and data, not wet laboratories or field trials. The benchmark $\phi(0)=1$ represents an initial access barrier: one project occupies the whole time endowment. It is not a claim that historical amateurs with jobs could never do research.

Participation depends on enjoyment, and output shares depend on discretionary time. With flexible paid hours, a project also costs forgone earnings $w_0\phi$, provided utility and consumption share a numeraire and additional work is available. The time-only entry rule would need a new optimisation problem. Care obligations and competing leisure could also change the income–time relationship.

The funder’s objective ranks certified output net of wages; it omits outsiders’ enjoyment and taxation costs. No welfare ranking follows from more play or fewer paid jobs. The model does not explain hiring or training. Elastic professional supply and perfect substitution between amateur and paid conjectures are assumptions about institutions.

The 35 checks in `verify_play.R` include random sweeps for every proposition and finite differences for derivative claims. Checks 33–35 cover dependence, return of paid creation, and aggregation from individual choices. Numerical checks support the analytical proofs. `README.md` records the audit and rebuild commands.

[^1]: Department of Economics, Stellenbosch University. Email: <johanf@sun.ac.za>.

[^2]: This is the supplementary material for Fourie, Johan. 2026. “Research as play: Artificial intelligence, leisure, and the scientific career.” Working Paper, Department of Economics, Stellenbosch University. This paper was created with the help of Anthropic’s Claude, OpenAI’s Codex and Google’s Gemini. Cite the paper, not this supplement.
