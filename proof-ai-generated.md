# Every matching in a sufficiently large hypercube extends to a Hamilton cycle

22 December 2026

**Theorem.** There exists an integer $n_0$ such that for every $n\ge n_0$, every matching of the ordinary binary cube $Q_n$ is contained in a Hamilton cycle of $Q_n$.

The vertices of $Q_n$ are the binary strings of length $n$. Two vertices are adjacent when they differ in exactly one coordinate. The theorem answers the Ruskey–Savage conjecture in all sufficiently large dimensions. The proof gives no explicit value of $n_0$.

## Contents

- [Reduction and notation](#reduction-and-notation)
- [Proof outline](#proof-outline)
- [Standard results](#standard-results)
- [1. Flexible reserve on the full cube](#1-flexible-reserve-on-the-full-cube)
- [2. A0, ordered concentrated forest](#2-a0-ordered-concentrated-forest)
- [3. Selection and transport tools](#3-selection-and-transport-tools)
- [4. Physical resources and decoding](#4-physical-resources-and-decoding)
  - [4a. Network and physical expansion](#4a-network-and-physical-expansion)
  - [4b. Systems and root access](#4b-systems-and-root-access)
- [5. Installation on the physical cube](#5-installation-on-the-physical-cube)
- [6. A1, paid grid on the installed board](#6-a1-paid-grid-on-the-installed-board)
  - [6a. Projection law and centered separation](#6a-projection-law-and-centered-separation)
  - [6b. Edge recovery, positivity and simultaneous tests](#6b-edge-recovery-positivity-and-simultaneous-tests)
  - [6c. Centered payment for polynomial changes](#6c-centered-payment-for-polynomial-changes)
- [7. B, opening and paying one layer](#7-b-opening-and-paying-one-layer)
  - [7a. Joint loads and exchangeable comparison](#7a-joint-loads-and-exchangeable-comparison)
  - [7b. Dominant exits with equal-level bypasses](#7b-dominant-exits-with-equal-level-bypasses)
  - [7c. Reference erasure and survival factors](#7c-reference-erasure-and-survival-factors)
  - [7d. Payment on a sampled layer](#7d-payment-on-a-sampled-layer)
  - [7e. One realization, signed error and exactness](#7e-one-realization-signed-error-and-exactness)
- [8. Protecting transport and removing all returns](#8-protecting-transport-and-removing-all-returns)
  - [8a. Last exposure with exact conditional factors](#8a-last-exposure-with-exact-conditional-factors)
- [9. Terminal options and rare crossings](#9-terminal-options-and-rare-crossings)
- [10. One assignment with no ordinary circuit](#10-one-assignment-with-no-ordinary-circuit)
  - [10a. Reversal of disjoint layers](#10a-reversal-of-disjoint-layers)
- [Appendix A. Choice of constants and quantitative margins](#appendix-a-choice-of-constants-and-quantitative-margins)
- [Appendix B. Signed error estimates](#appendix-b-signed-error-estimates)
- [References](#references)

## Reduction and notation

Enlarge the given matching greedily to a maximal matching $M$. Call its edges **marks** and the vertices incident with no mark **holes**. Let $H$ be the set of holes. Maximality makes $H$ independent. Each mark covers one vertex of each parity, so the two parity classes contain equally many holes. Put $N=2^n$, and call the even and odd parity classes the row and column shores, respectively. A **contact**, or nonmark, is a cube edge outside $M$. In a slot description it uses one slot at each end. Each physical vertex v has $b_v=1+1_H(v)$ slots. Pair the slots on the ends of each mark, and the two slots at each hole. These pairs are the original blocks. A contact assignment between shores using each slot once gives a disjoint union of circuits alternating contacts and blocks. No contact can occur twice since it has a covered end. Contracting twin slots, one circuit gives a simple ordinary Hamilton cycle containing M.

An installation fixes some contacts or their paths while leaving designated boundary slots as **ports**. On the exterior a single port is a stop with no active pairing. Later, **P** denotes the partial pairing of the two free ends of each remaining whole path, including a lone block. Unpaired free slots are roots leading to ports. A return or self incidence joins two slots of the same P pair. Never identify the boundary ports through a default setting of the permutation systems when forming P.

A physical table assigns nonnegative weights on nonmarks, with the same entry viewed in either direction. Subscripts at one vertex denote incident sums. Prices are flexible table entries. A product bound $\eta$ means price at ij at most $\eta m_i m_j$ for the stated target margins m. When using a discount h, the actual entry is $V_{ij}h_{ij}$ and the stronger upper bound is on V. A floor is always on actual positive entries. A board specifies sites, allowed pairs and margins. Sums and matrix walks using symmetric notation include both shores. A fixed radius or power is independent of n and of the particular matching within a regime. Small failure means at most $\exp(-n^\delta)$ for a fixed $\delta>0$ which may decrease finitely often.

**Near-perfect matchings.** We use the [near-perfect matching theorem](#references) from Reference 1. There is an absolute $0<\epsilon<1$ such that, for all sufficiently large $n$, every matching with at most

$$
2^{\,n-n^{1-\epsilon}}
$$

uncovered vertices in each parity class extends to a Hamilton cycle. Since $n^{1-\epsilon}=o(n)$, the exponent is eventually at least $n/2$. Thus the theorem applies if $M$ has fewer than $2^{n/2}$ holes per shore.

**Two uniform statements.** For the rest of the proof assume that $M$ is maximal with at least $2^{n/2}$ holes per shore. Write $r_i$ for the number of nonmarks in direction i. Both statements below have as conclusion a Hamilton cycle of the ordinary cube containing M.

* **Ordinary.** For every positive integer b there is $n_{\rm ord}(b)$ such that for every $n\ge n_{\rm ord}(b)$ and every such M, the conclusion holds if $r_i\ge N n^{-b}$ for all i.
* **Rare.** There are positive integers $K_*,n_{\rm rare}$ such that for every $n\ge n_{\rm rare}$, every such M and every i with $r_i<N n^{-K_*}$, the conclusion holds.

Use the rare exponent given by [Appendix A](#appendix-a-choice-of-constants-and-quantitative-margins) and take $b=K_*$ in Ordinary. Above the maximum of the three thresholds these cases exhaust the possibilities, including equality on the ordinary side. Extending the enlarged matching also extends the given one.

In the rare case put $r=r_i$ and split at i. Call the nonmarks in this direction nonmark rungs. Each hole lies on such a rung, with at most one hole per rung, so $r\ge |H|\ge 2^{n/2}$. The other rungs are marks. There are at most r internal marks per half, hence at least $N/4-r$ nonmarks per internal direction in each half. In particular only one direction can be rare. Working graphs are the whole cube or these halves for operations specified as internal. The exponent $K_*$ controls **only** the rare input threshold. It differs from the nomination exponent K and the local exponents of later estimates.

## Proof outline

Our goal is to choose one contact at every covered vertex and two at every hole so that the resulting circuit is connected. We keep one flexible table throughout the construction. A low weight on short potential returns is secured before sparsely occupying the cube. A sequence of centered changes then funds exactly the slots that are still vacant. After exclusion of actual returns the remaining assignment is made connected with the help of a fixed physical network.

1. [Full-cube reserve](#1-flexible-reserve-on-the-full-cube) proves simultaneous two-ended bounds by a cut and signed-rank argument, followed by pruning and repayment. [A0](#2-a0-ordered-concentrated-forest) uses this reserve in a perturbed linear optimization inside a fixed point. It gives the ordered forest W, flexible prices and the list of cheap closing edges for the original M.
2. [Selection and transport tools](#3-selection-and-transport-tools) give bounded-list thinning, fractional certificates, smoothing and exact correction. [Physical resources](#4-physical-resources-and-decoding), with [Network](#4a-network-and-physical-expansion) and [Systems](#4b-systems-and-root-access), reserve permutable strands, private paths and approaches. These constructions use M directly. They need no outcome from A1 or B.
3. [First installation](#5-installation-on-the-physical-cube) deletes occupied positions, clears port and nominated incidences and restores the table on exactly that exterior. [A1](#6-a1-paid-grid-on-the-installed-board) takes this output through the grid at the retention fixed there. Its gate step uses [formal response](#6a-projection-law-and-centered-separation), [edge recovery](#6b-edge-recovery-positivity-and-simultaneous-tests) and [centered payment](#6c-centered-payment-for-polynomial-changes). The paid k-grid has no traversable strictly downward mark. Pruning controls holes and saturated positions together. Equal-level saturated marks can still be traversed.
4. [B and the two switches](#7-b-opening-and-paying-one-layer) define the law of a single opened layer. [Joint loads](#7a-joint-loads-and-exchangeable-comparison) prove the coupled estimates. [Dominant exits](#7b-dominant-exits-with-equal-level-bypasses) handle equal-level bypasses. [Reference erasure](#7c-reference-erasure-and-survival-factors) defines h on that layer. [Payment](#7d-payment-on-a-sampled-layer) and [simultaneous realization](#7e-one-realization-signed-error-and-exactness) give one D without short closed circuits and with exact discounted prices. The means alone would not imply this assertion.
5. [Late installation](#8-protecting-transport-and-removing-all-returns) reserves protected paths for final transport, recomputes h and pays for the change. [Final exposure](#8a-last-exposure-with-exact-conditional-factors) rounds the remaining independent-reference erasure with its **fixed** normalization. Its geometry tests are specified in late installation. Return prices vanish, all paths are short, and the physical prices become an exact unit slot table Q by splitting and supported transport.
6. [Terminal selection](#9-terminal-options-and-rare-crossings) supplies both types of option for every residual start after the actual edits. In the rare case it also joins crossings, balances both assignment boards integrally and preserves the options. [Merger](#10-one-assignment-with-no-ordinary-circuit) uses the [trace lemma](#10a-reversal-of-disjoint-layers) on the product of the boards to eliminate all ordinary circuits in one state. [Physical decoding](#physical-decoding) replaces every labelled jump via private ports and permutes strands to give one cycle. This proves the two statements above and hence the theorem.

### Notation across chapters

A0, A1 and B denote the intermediate propositions of Chapters 2, 6 and 7, respectively. Chapter 5 is a separate necessary step. The level gates of Chapter 6 are prescribed marks, distinct from the switchable **network gates** in Chapter 4. The shadow and reserve variables are local to Chapters 1–2. The A0 heavy list goes up to $L_*=\lfloor n^{.80}\rfloor$. In Chapters 5–8, L is the shorter length ceiling $\lceil n^{.79}\rceil$ and $L_{ij}$ a price. T denotes normalized counts in Chapters 6–7, D actual concentrated contacts, R baseline margin, q newly released demand and u their sum. In Chapter 8 rename the post-wire state D,u, resetting the initial discount once. In Chapter 10 the new d is a phase modulus, T a walk time, D a precision exponent and B a length exponent. The directional exponent b is scalar, distinct from the vector of demands b. The [parameter order](#appendix-a-choice-of-constants-and-quantitative-margins) and [signed error estimates](#appendix-b-signed-error-estimates) are part of the argument.

### Order of choices and scope of the random laws

In each regime take the constants of [Appendix A](#appendix-a-choice-of-constants-and-quantitative-margins) first. Rare constants are chosen without using the ordinary exponent. A fixed inverse-power precision means a choice for each requested power, not a single outcome meeting every power. The chapter outputs are selected once and carried forward.

* Reserve and A0 use one maximal enlargement on the full cube. Solve the preliminary shadow fixed point before taking a fresh input for the second, joint fixed point. The conservative A0 list is fixed before using the bank.
* Obtain both red boards on a common labelling and use the resulting systems for every network. All default contacts and root attachments of the bank are fixed before exterior repayment. The abstract system permutations are left free. Only [Installation](#5-installation-on-the-physical-cube) supplies the right domain for the subsequent A1 step.
* A1 uses fresh choices each round. Inside one round impose all payment, geometry and signed tests jointly. A1 yields deterministic counts and actual positive prices with approximate margins. Sample a **fresh** physical layer from those counts. The alternate-colour switches and independent-copy comparisons used to estimate its law do not impose extra constraints on the selected layer. Use the same opened layer in the discount, flag repair and exact correction.
* Fix the protected wires on that exact board. Delete concentrated contacts meeting them, recompute the initial discount and obtain exact prices again before the last bisections. Use a single erasure law for geometry and repayment. The first supported unit table is exact before making the terminal proposals, and is corrected again on the surviving old support after installing them.
* In two halves use the latter exact table for the crossing proposal means. Apply all survival and signed tests at once, then balance the counts exactly by additional spaced crossings. Only approximate internal **prices** are required at that point. Terminal and option lists are fixed before phase selection. Obtain exact labelled tables before the single joint reversal argument. Finally use the reserved network shifts and choose the system permutations.

## Standard results

We use Brouwer’s fixed point theorem for continuous self-maps of finite boxes, polyhedral separation and projection, max flow/min cut, Hall’s theorem and integrality of the bipartite matching polytope, Cauchy–Binet and elementary matrix identities. The probability arguments use the following forms.

* For independent variables, oscillations $c_i$ give the bounded-differences tail $2\exp(-2t^2/\sum c_i^2)$, and variance is bounded by half the sum of expected squared differences on independently resampling one input. For independent indicators or independent summands in $[0,1]$ we use the usual exponential moment Chernoff bounds.
* The asymmetric variable local lemma with $\Pr(E)\le x_E\prod_{F\sim E}(1-x_F)$ gives probability at least $\prod_E(1-x_E)$ of avoiding all events. The same induction bounds the probability of an additional event under avoidance by its original probability divided by the product over its neighbours. All variables are finite or implemented by independent seeds with finite output tables.
* For independent signs and degree at most j we use $\|p\|_q\le(q-1)^{j/2}\|p\|_2$ only for even integers $q\ge2$, proved in [6a](#norm-estimates). Talagrand's [product-space convex distance bound (Reference 2)](#references) $\Pr(Z)\Pr(d_T(X,Z)\ge t)\le e^{-t^2/4}$ is used with an explicit witness in [Flags](#7e-one-realization-signed-error-and-exactness). No interlacing-polynomial selection theorem is needed.

## 1. Flexible reserve on the full cube

Work on an arbitrary maximal matching. In this chapter $L,B$ are local channel scales, $d$ a cut statistic, $p_X,p_Y$ counts of marks. A table of margins b is called a b-table. We use $p_i$ for the sum at i of a subtable p.

**Reserve lemma.** All tables are on physical nonmarks. Write $b=1+1_H$. Let $\theta=n^{-.39}$. There is a b-table with subtable p of margins m satisfying

$$
m_v\ge n^{-.735},\quad m_h\ge1-\theta\ (h\in H),\qquad
 (10n^2)^{-1}\le p_{xy}\le n^{-.03}m_xm_y .
$$

Thus the concentrated excess at a hole is at most $\theta$, with $\theta^2=o(\min m)$.

### Shadow table

#### Shadow supplies

For a mark $e=xy$ with x even and y odd write $i(e)$ for its direction. For a vertex $u$, let $u^j$ denote the vertex obtained by flipping coordinate $j$. Write $u^{ij}=(u^i)^j$ for successive flips of coordinates $i$ and $j$. The j-shadow of e is the edge $x^jy^j$, using slot 1 at a hole. Include the self-shadow $j=i(e)$, which gives e. Start with the following weights.

* Give each shadow weight $1/n$, adding contributions when they coincide.
* At slot 0 of each hole give each incident edge weight $1/n$.

These give exact sums. At a covered vertex every covered neighbor contributes one shadow from its mark, and every uncovered neighbor contributes one hole contact. At a hole the n neighbors are covered and each supplies one shadow at slot 1. Slot 0 already has total one. We will remove every contact coinciding with a mark.

#### Reserving simultaneous exchanges

Write $a=1-1/n$. For each e choose temporarily a number $t_e\in[1/n,a]$. From each of its n−1 nonself shadows reserve weight $t_e/(n-1)$, at most $1/n$. Do **not** reserve from the self-shadow. Let c be the remaining matrix, before putting the reserved weights anywhere else. For a mark e let $d_e=c_e$ be its own remaining entry. We have

$$
1/n\le d_e\le a .
$$

The self-shadow contributes $1/n$. Each other contribution comes from a different direction j and at most one mark (the translate of e in that direction), leaving at most $1/n-1/[n(n-1)]$. Summing proves the bound. All c and d depend continuously on t. Brouwer does not require the affine fixed-point equation to have a unique solution.

The map $t\mapsto(d_e)_{e\in M}$ is a continuous self-map of the closed box. Take a fixed point by Brouwer and remove each remaining mark entry. This removes $t_e$ at each end of e. No optimization is needed for this preliminary table.

#### Paying both ends

For every mark $e=xy$ and every $j\ne i(e)$ put weight $t_e/(n-1)$ on each of

$$
xx^j,\qquad yy^j,
$$

using slot 1 at any hole. Call the resulting shadow table Q here. At $x^j,y^j$ these additions replace exactly what was reserved from the j-shadow. At x,y the sums over j replace the $t_e$ removed by the mark step. These incidences add linearly even with overlapping squares. Slot 0 was never changed. All entries are nonnegative. No addition duplicates any mark since its covered end at e already has a different mate. The total added to any one contact is at most $2/n$, one contribution from each end at most.

Combine slots. The shadow table contains the unit stars J of all holes and all transverse sides as additive contributions. In particular every nonmark has weight at least $1/n^2$ since it has a covered end. Let $\mathcal P_e$ be the other marks obtained by transverse translation of e. At either end of e the transverse payment from e itself and just these parallel marks is

$$
t_e+\sum_{f\in\mathcal P_e}\frac{t_f}{n-1}
 =\frac{1+|\mathcal P_e|}{n}.
$$

Indeed $t_e=d_e$ consists of the self term and precisely $1/n-t_f/(n-1)$ for each such f. Incoming contributions from marks in other directions can only increase this lower bound. This identity, the star inclusion and the floor are all we need of this particular fixed point. In particular the rich-mark margin counts both sides of these exchanges, even on coincident nonmarks.

### Cut identities

Let X induce only marks, $Y=V\setminus X$, $T=b(V)/2-b(X)$. In any b-table T is precisely the internal mass of Y, by subtracting the margins on X from those on Y. Write $d=2^{n-1}-|X|$, $p_X=|M[X]|$, $p_Y=|M[Y]|$. Count by U the Y-neighbour incidences at vertices of Y not covered by $M[Y]$. For every mark of $M[Y]$ and each transverse direction count one in $V'$ if the translate lies in Y. For each mark in $M[X]$ and each transverse direction count one in $Z'$ if the translate is outside $M[Y]$. Then

$$
p_Y-p_X=2d-T,\qquad U+V'+Z'=(n+1)T-2d .
$$

The first follows by counting covered vertices. For the second Y induces $nd+p_X$ edges by regularity. Each Y mark sees at its ends $n+1$ Y incidences plus one per translate in Y and minus one per translate in X. The last count summed over Y marks is $(n-1)p_X-Z'$ since X induces only marks. An incidence from an X isolate to an end of a Y mark uses a transverse direction with exactly one translated end in X. Two there would form an X mark. Thus the incidence count is at most $(n-1)(p_Y-p_X)+Z'-V'$, counting mixed translations. We prove $d\ge0$ below by rank.

Write J for the unit uniform hole stars, entries $1/n$ on hole incidences. These incidences never join two holes. For X inducing only marks, put $Y=V\setminus X$, $T=b(V)/2-b(X)$ and $T_0=T-J[Y]$, with brackets counting internal edges once. Thus $T_0\ge0$ since J is a subtable in the shadow table. The slack for the residual demands $b'=b-(1-\theta)\deg J$ is

$$
T'=T_0+\theta J[Y]\ge \max(T_0,\theta T).
$$

Here the total on either shore is half the total, also for residual demands. Let $U_c$ count the U incidences at covered positions only. Then

$$
nT_0= U_c+V'+Z'+p_Y-p_X .
$$

Indeed $U-U_c=nJ[Y]$, and $p_Y-p_X=2d-T$. Since $(n-1)p_X-Z'\le(n-1)p_Y$, it follows that

$$
U_c+V'+Z'=O(nT_0),\qquad
 0\le(n-1)(p_Y-p_X)+Z'=O(n^2 T_0). \tag{A}
$$

Indeed if $S_0=U_c+V'+Z'$ then $p_Y-p_X\ge-Z'/(n-1)\ge-S_0/(n-1)$, so $S_0(1-1/(n-1))\le nT_0$. Also $p_Y-p_X\le nT_0$. This includes tight cuts.

### Residual channels and separation

Put $L=\lfloor n^{.34}\rfloor$, $B=\lfloor n/8\rfloor$, $a=c_0/\log n$ for a small absolute constant. Reserve $(1-\theta)J$ in advance. On the b' demands there are channels R,Z with

$$
R_i+(L/\theta) Z_i\ge a,\qquad
 R_{ij}\le16\min(R_i,R_j)/L,\qquad Z_{ij}\le C\theta a/(LB).
$$

Here the channels are additive subweights of a $b'$-table. First impose the lower requirement only on rows, with $Z_{yx}\le\theta a/(LB)$. Add an unrestricted nonnegative channel. For every $\alpha_y\le\beta_x$ on allowed row-column edges it suffices to exhibit channels obeying the bounds whose gap cost (sum of weights times $\beta_x-\alpha_y$) is at most $D'=\sum_x b'_x\beta_x-\sum_y b'_y\alpha_y$. Indeed attainable margin vectors form a nonempty closed convex polyhedron by projection of the linear constraints. For nonemptiness put the Z quota of each row on any B permitted neighbours without prescribing column totals. A functional separating the target strictly below all attainable costs must be nonnegative on each unrestricted edge, hence has just this form. The test channels themselves have no margin constraints. Write $d_B(y)$ for the Bth smallest allowed gap.

### Cuts and one fixed matrix per threshold and projection

Put $X_t=\{y:\alpha_y\ge t\}\cup\{x:\beta_x<t\}$, with y on rows and x on columns. Only marks are induced in X. Write Y for its complement at the current threshold, $d=2^{n-1}-|X_t|$ and $T(t)=b(V)/2-b(X_t)\ge0$. Then $\int T(t)\,dt=D$, the gap objective with the original margins b. Indeed the indicator in the integral is the difference of the column and row upper-level indicators weighted by b, whose two shore totals agree. In fact for the shadow table this is the sum on free edges internal to Y, and integrating also gives

$$
\sum_{yx\ {\rm free}}(\beta_x-\alpha_y)\le n^2D. \tag{2}
$$

Project on a coordinate j. A tag is the pair of physical points differing in j. Let F be tags contained in Y, double tags those contained in X, and terminals the tags containing an isolated X vertex (no X mate), classified by its physical shore. Project $M[X]\cup M[Y]$ to tags, keeping loops with degree two and parallel edges. The two-terminal paths number at least $d-T(t)$, have opposite terminal types, and their first neighbours from either end are F. Indeed degree is at most two, terminals have degree at most one, there are $|X|-2p_X$ terminals, hence edges minus nonterminal vertices equals $p_X+p_Y-(d+2p_X)=d-T(t)$, and only terminal-to-terminal paths contribute positively (one each), and signs alternate across an edge and within a used tag. A neighbour of an isolated terminal used in such a step has both labels in Y.

Between terminals of **column** type and F take **all** projected M edges of this form (from $M[Y]$). These form a matching because at F they use the physical column vertex and at a terminal its unique Y vertex. The analogous matching of row type can overlap its F tags. Each matching has size at least $d-T(t)$.

Take the symmetric signed adjacency of the tag cube, with flip i weighted by $(-1)^{\sum_{h<i}x_h}$ on the remaining coordinates. The two routes across a square have opposite products, so distinct whole rows are orthogonal. First restrict the two families of terminal rows to the **same** column set F. They span mutually orthogonal spaces. Indeed when two opposite-type terminals have common neighbours they are at tag distance two. Their isolated X points have opposite j bits by parity. Each excludes the label on its side at both common neighbours from X, so both neighbours are wholly in F and the signed products still cancel. A double tag has its own internal mark. All its neighbours belong to F, so the double rows remain nonzero, mutually orthogonal and perpendicular to both families. Consequently the sum of the two ranks is at most $|F|-\#\text{double}=d$, which proves $d\ge0$. Only now restrict each type to its matched terminal rows and its own matched F columns, retaining **all** signed entries on the resulting square. Neither rank increases, even if the squares share F columns.

For the column-type square choose a doubly stochastic P supported on its nonzeros with

$$
\sum P_{yx}^2\le4T(t). \tag{3}
$$

Transpose the column-type square so P has physical rows y first. Here x denotes the X column at a matched terminal and y the physical row of a matched F tag. Split the signed square into triangular irreducible blocks by ordering the strong components of the support on the matched diagonal. Scale squared magnitudes to double stochasticity on each block. Each allowed entry lies in a permutation there, using a directed cycle and the remaining matched diagonal. For clarity this scaling also follows by maximizing entropy on supported doubly stochastic matrices, positive on the union of all permitted permutations by the infinite derivative at zero, then applying the row and column multipliers. Scale the signed entries by the square roots of these factors. On a block of order h the Gram matrix has trace h and trace-square at most $2h-\sum P_{yx}^2$, by expanding the off-diagonal squares and using opposite sign products at two common neighbours. In detail the diagonal gives h, and ignoring the nonpositive mixed terms leaves off-diagonal sum at most $\sum_x[(\sum_y P_{yx})^2-\sum_y P_{yx}^2]$. By Cauchy the rank is at least $h^2/(2h-\sum P_{yx}^2)$, hence at least $h/2+\sum P_{yx}^2/4$. The square rank is at least the sum of the block ranks by taking a full-rank minor in each diagonal block. Use at least half the matching size for the other type. Together these give $d\ge d-T(t)+\sum P_{yx}^2/4$, proving (3), also for empty squares. Choose these matrices once per j and cut, piecewise constantly in t.

### How many positions are represented

For rows y with $\alpha_y<t\le\alpha_y+d_B(y)$, fewer than B nonmark neighbours are in X at t. Averaged over j, such a y is a matched F tag except for at most $B+1$ directions and charged exceptions whose **total** over y,j is $O(nT(t))$. Indeed ignore $y^j\in X$ or a marked $yy^j$. If $y^j$ has no Y mate, charge U in the cut identity. Otherwise write $y^jx^j\in M[Y]$. If $x\in Y$, charge the Y translate $V'$. If x has an X mate charge $Z'$ on the mate edge translated by j, since $x^j$ is paired to $y^j$ and y is in Y. Otherwise the projected pair is exactly in our matching. Each charge has bounded multiplicity by specifying the translated end, and $U+V'+Z'=(n+1)T(t)-2d$. These exceptions can be counted once for any disjoint classes of y at fixed t.

### Whole-interval charge

For a physical column x put

$$
r_x=\max(\beta_x,\alpha_{\text{mate of }x}), \tag{4}
$$

omitting the second argument at a hole. Thus x is an isolated X column at threshold s just when $r_x<s$.

For every y,j with $yy^j$ free and $y^j$ marked, define x by the mate $x^j$ of $y^j$, and put

$$
H_{yj}=\beta_{y^j}-\alpha_y,\qquad
 w_{yj}=(\min(r_x,\beta_{y^j})-\alpha_y)_+ .
$$

For every $s\in(\alpha_y,\min(r_x,\beta_{y^j})]$, both $y,y^j$ belong to $Y_s$ and x is not an isolated X column. If $x^j\in X_s$, charge $U_c$ at the covered point $y^j$ toward y. Otherwise $y^jx^j$ is an internal Y mark. If $x\in Y_s$ charge its Y translate in direction j to $V'$. In the remaining case x has an X mate and its mark translated in direction j cannot be a Y mark, since $x^j$ is paired to $y^j$ and y is outside X. Charge $Z'$. Each incidence fixes y,j up to bounded multiplicity. In the last case the end x and direction j recover $x^j$ and its mate. This charges the **whole** interval without requiring a projected match at any later threshold. Thus

$$
\sum_{y,j} w_{yj}\le C nD_0,\qquad
 \sum_{y,j} H_{yj}\le n^2 D \tag{5}
$$

by (A) and (2). Here $D_0=\int T_0(s)\,ds$, and $\int T'(s)\,ds=D'$ by subtracting the reserved part of the stars from the shadow table and integrating as for D. In particular $D\ge D'\ge\max(D_0,\theta D)$.

### Integrated channel

Fix the potentials. For each projection j and threshold t take the actual matched square, including both its projected perfect matching and its scaled doubly stochastic P. Recall a matched F tag has physical row y with $\alpha_y<t$, and a matched column-type terminal has physical column x with isolation threshold $r_x<t$. On **any** adjacent pair of these tags the labels x,y have the same j bit by opposite physical parity, hence xy is a physical edge. We have $\alpha_y\le r_x$, even if xy is its own prescribed edge. Define

$$
u_y=t-\alpha_y,\qquad v_x=t-r_x,\qquad
 0<v_x\le u_y
$$

on the support. If $x=x(y)$ is the particular terminal originally matched to y by $y^jx^j$ then $u_y\le H_{yj}=\beta_{y^j}-\alpha_y$. For a fixed j that original association is the same whenever used, since M is a matching. Use its inverse $y(x)$ as well.

We need the integrated bound

$$
\sum_j\int\sum_{yx} P_{yx}\log(u_y/v_x)\,dt\ \le\ CnD'\log n . \tag{6}
$$

In this section P is indexed in order y,x. At each j,t the sum **equals** $\sum_y\log(u_y/v_{x(y)})$ by its marginals. A particular original pair contributes only between $r_x$ and $\beta_{y^j}$. Put $H=H_{yj}$ and $w=r_x-\alpha_y$ there. Its integral is bounded by

$$
\int_w^H \log\frac z{z-w}\,dz
 =H\log H-w\log w-(H-w)\log(H-w)
 \le w(1+\log(H/w)).
$$

For $0<w\le H$ use $\log u\le u-1$ at $u=H/(n^2w)$ to get

$$
w(1+\log(H/w))\le 2w\log n+H/n^2 .
$$

Use continuity for zero terms. Summing over original pairs costs $O(nD_0\log n)+D=O(nD'\log n)$ by (5) and $D\le D'/\theta$. This proves (6) even for zero budget and arbitrary spacing between levels.

### Selecting the well-spread part

At each j,t delete entries of P according to any of these rules.

1. $P_{yx}>1/L$.
2. $v_x<u_y/2$.
3. $u_y<H_{yj}/n^4$ or $v_x<H_{y(x)j}/n^4$.

The integrated deleted mass summed over j is $O(n(L+\log n)D)$. For 1 use $L\sum P^2\le4L T(t)$ by (3). For 2 use (6) and $D'\le D$. For 3 use the length of the forbidden interval per endpoint and (2), since the original correspondence is fixed for that j.

Peel rows or columns with surviving sum less than $1/4$ in fixed tie order until none remain. This gives measurable choices since only finitely many comparisons of piecewise rational functions are involved. At each deletion more than $3/4$ is missing from its original unit. The sum of such losses is at most twice the initially deleted mass plus the sum of the surviving masses discarded by earlier peeling, the latter at most $1/4$ times the number peeled. Thus at most four times the initially deleted mass in vertices are peeled. Finally remove prescribed physical edges. Each surviving vertex loses at most $1/L$ because there is at most one such edge at the vertex. For $L\ge8$ each remaining row and column therefore has sum at least $1/8$.

Give each remaining entry weight $P_{yx}/u_y$, and integrate over t and average over j to obtain $\widehat R$. At a surviving row the layer margin is at least $1/(8u_y)$, at a surviving column at least $1/(16v_x)$ because $u_y\le2v_x$. The individual weights divided by these margins are at most $16/L$. This inequality persists under addition. The integrals are finite, since each row has $H_{yj}/n^4\le u_y\le H_{yj}$ and each column has $H_{y(x)j}/n^4\le v_x\le H_{y(x)j}$ whenever used. Zero intervals contribute nothing. The cost is $O(D'\log n)$ since

$$
0\le(\beta_x-\alpha_y)/u_y\le 1-v_x/u_y\le\log(u_y/v_x)
$$

on retained edges and (6) applies.

For each y consider the interval $0<t-\alpha_y\le d_B(y)$. Apart from the missing representations counted above there is a matched row y. Counting averaged over j, the missing length is at most $(B+1)d_B(y)/n$ plus errors of total $O(D)$ over y. Peeling costs an additional total $O((L+\log n)D)$ in average length. If the average surviving length is at least $d_B(y)/2$ and the interval is nonempty, then $\widehat R_y\ge1/16$. For a positive interval failing this test the missing fraction exceeds $1/2$ and the automatic $(B+1)/n$ allowance covers less than $1/4$. Zero intervals contribute nothing to the following bound. Hence

$$
\sum_{y:\widehat R_y<1/16}d_B(y)
 \le C(L+\log n)D .
$$

Take $R=16a\widehat R$. On rows with $\widehat R_y<1/16$, set Z to pay $\theta a/L$ equally among the B cheapest neighbours, using zero-cost edges if $d_B(y)=0$. Take Z zero elsewhere. This gives the required row inequality and caps. Z costs $O(a\theta D)$ and R costs $O(aD'\log n)$. Thus their total fits $D'$ by choosing $c_0$ small. By separation there is a completed residual table for the row requirement. Solve separately for the other shore and average the **completed** tables with their channels. The two-ended R cap survives since a sum of minima is at most the minimum of sums. Rename $a/2$ as a for the rest of the proof. The lower bound now holds at both ends and the Z cap holds with $C=2$.

### Prune and repay without touching the stars

Prune only the selected subtable. All discarded mass stays in the completion of the same b-table. Keep $(1-\theta)J$ and Z, deleting R entries that violate the product bound with $\kappa=n^{-.035}$ and current margins of these three parts. Let $m^*$ be the resulting margins. For each i with $m_i^*<\theta a/(2L)$ we have $Z_i<\theta a/(2L)$, hence the original $R_i\ge a/2$. The surviving R there is less than half this original amount. Delete one entry at a time. Take as directed weights $f_{iz}$ the entries lost at i through the first deletion of half its original R. They have sum at least $a/4$, individual weight at most $32/L$, and total received at z at most $32/(\kappa L)$. Indeed before each such loss i retains at least half of its original R and the entry is at most $16R_i/L$ using original $R_i$. Thus at that time z has margin below $32/(\kappa L)$. All these incoming entries were still present when z first went below this threshold, or in the initial state if already below. Indeed a loss charged into z requires the strict inequality **before** deletion, so the transition that first crosses the threshold cannot itself be charged. No such z is a hole since a hole keeps at least $1-\theta$. Moreover **every such receiver z has $o(n)$ hole neighbours** since the retained stars alone have margin at least $(1-\theta)|N(z)\cap H|/n$ there, whereas the margin at the deletion is below $32/(\kappa L)$.

Exclude rich marks (at least $aL/1000$ transverse parallel mates) from the deficient set to get S. For a cut X let E be the members of $S\cap Y$ with at most $n/4$ neighbours in X. The f mass from E into Y costs at most $2T'$ since f is drawn from the residual b' table. The bound we need is

$$
|E|\le C(T'+nT_0/(\kappa L))/a . \tag{B}
$$

For $f_{i,i^k}$ into an X mark whose k-translate is a Y mark, the latter must be i's own mark. Nonrichness bounds this cost by $32a/1000$ per i. Every other such X mark and direction contributes to $Z'$ and is charged at most twice, costing $O(Z'/L)$.

For $f_{iz}$ into an isolated $z=i^k\in X$ define

$$
I_{iz}=\{j\ne k:i^j\in Y,\ z^j\text{ covered}\}.
$$

Since $i\in E$ and z has $o(n)$ hole neighbours, $|I_{iz}|\ge n/2$. Also $z^j\in Y$ by isolation. **Split the weight equally in both cases below.** For each admissible j charge only $f_{iz}/|I_{iz}|\le 2f_{iz}/n$.

* If $z^j$ has no Y mate, charge $U_c$ at $(z^j,i^j)$. This incidence fixes k and permits at most n possible j, each recovering i,z. It receives at most $n(2/n)(32/L)=64/L$.
* If $z^j$ is a Y-mark end, charge $(z,z^j)$. This fixes j and z. Summing over all possible k costs at most $(2/n)\sum_i f_{iz}\le64/(n\kappa L)$ by the receiver bound. The number of these incidences is $O(n^2 T_0)$ by (A).

Summing gives

$$
(1/4-32/1000)a|E|\le 2T'+O((U_c+Z')/L)+O(nT_0/(\kappa L)),
$$

proving (B).

Use b' demands, on one shore at a time requiring $t=\theta a/(2L)$ at S in a channel of cap $8t/n$. For any set C of columns let A be the set of all rows with a nonmark neighbour in C. Take $X=C\cup(\text{rows}\setminus A)$. The slack $b'(A)-b'(C)$ equals $T'$. A row $i\in S\cap A$ can supply $b'_i-t+\min(t,(8t/n)\deg_C^{\rm free}(i))$ into C. Requiring a separate row node of mass t for a payer in S reduces the capacity into C by at most $\max(0,t-(8t/n)\deg_C^{\rm free}(i))$ for $i\in S\cap A$. These tests suffice by the bipartite flow cut theorem, minimizing separately over each row node. Every positive loss occurs in E since fewer than $n/8$ nonmarks into C give at most $n/8+1$ neighbours in X. In particular $b'_i\ge\theta>t$ on S. Loss on any cut is at most

$$
t|E|\le O(\theta/L+\theta n/(\kappa L^2))T'=o(1)T'
$$

since $1-.39+.035-2(.34)<0$. Average both shores and restore the reserved stars.

Mix equal thirds of the pruned-channel b-table (only the subtable is pruned), the repayment table and the shadow table Q. In p take the indicated surviving channels and stars, the special repayments and stars of the second table, and the uniform stars and transverse payments of the third. Rich marks get at least their parallel count divided by n before mixing in the shadow table, hence at least $aL/(1000n)$, whose ratio to t is $L^2/(500n\theta)=\Theta(n^{.07})$. The lower margins include $t/3$ for nondeficient and $t/6$ for repaid vertices, and holes have at least $1-2\theta/3$. Since $t/6$ has order $n^{-.73}/\log n$, all meet the margin claim. R has ratio at most $3\kappa$, Z at most $O(\theta a n^{1.47}/(Ln))$, the repayments at most $O(n^{.735-1})$ by their source, and all stars and transverse contributions the same last bound. Indeed each star or transverse source contributes at most a constant times its selected margin divided by n per edge, with only boundedly many sources per edge. The ratio sum fits $n^{-.03}$ eventually. The floor comes from the shadow table (each legal incidence receives a uniform hole payment or a transverse payment from a covered end). ∎

## 2. A0, ordered concentrated forest

**A0.** On the full cube decompose b as margins of $W+p^0$. W has forest support. Give each position a level, constant across W, with row level at least column level on **every** nonmark. Classify marks as saturated or unsaturated. From column to row each unsaturated mark strictly rises. Each saturated end has W degree at most $3n^{-.01}$ and no W contact to a saturated end or hole. The flexible $p^0$ has

$$
m_i\ge n^{-.745},\quad m_h\ge1-n^{-.40}\text{ at holes},\quad
 n^{-3}\le p^0_{ij}\le n^{-.009}m_im_j .
$$

List every covered nonmark closing a simple alternating path beginning and ending with unsaturated marks, using only unsaturated marks and 1 to $L_*=\lfloor n^{.80}\rfloor$ W contacts all of weight at least .70. The list has maximum degree $L_*$, with price exactly $n^{-3}$ on it.

Here $L_*\ge L=\lceil n^{.79}\rceil$ eventually. Only L is used in the later route and erasure tests.

Set $\rho=n^{-.01}$ and $f=n^{-3}$. In this proof p denotes the reserve of Chapter 1 before dilution.

### The variable reserve

Use the reserve table $p+U$ with $p_i\ge n^{-.735}$, $p_{ij}\le n^{-.03}p_i p_j$, $p_{ij}\ge1/(10n^2)$. Write $a=1-1/n$. For a fresh input t in the shadow box, with no fixed-point constraint from Chapter 1, scale the shadow construction by $1-\rho$, using t in unscaled units. Use U for the nonnegative complement of p in the b-table of Chapter 1. Write c for $(1-\rho)$ times the remaining nonmark shadows after reservations (excluding the slot-zero stars), plus $\rho U$, and d for the unscaled remaining mark entries. In particular the earlier shadow fixed point is already inside the fixed data $p+U$. Its equality $t=d$ is not imposed in this construction. Put

$$
A=\rho p+P(t)+J ,
$$

where P consists of the scaled transverse sides (each covered end of e contributes $(1-\rho)t_e/(n-1)$ to each transverse side) and J is the scaled uniform slot-zero contribution of holes. Thus at a covered end i of e,

$$
c_i+A_i=1+(1-\rho)(t_e-d_e).
$$

At holes the sum is two. In particular $c_i\le1-\rho p_i-(1-\rho)d_e$ at covered positions because the own P contribution alone is $(1-\rho)t_e$.

Use a second box variable g on covered nonmarks in $[0,1]$. Permit erasing amounts z on these edges only, with

$$
0\le z_{xy}\le \rho p_{xy}-f+g_{xy}P_{xy}.
$$

Choose a replacement T on nonmarks, nonnegative, with $T_i=c_i$ at holes and at the two ends i of every mark e require

$$
T_i=c_i-r_e+z_i,\quad 0\le r_e\le (1-\rho)(a-d_e),\qquad z_i\le r_e.
$$

Here $z_i$ sums incident erasures. Maximize $\sum r_e$ plus a small generic linear perturbation. The triple $(c,0,0)$ is feasible. Indeed $\rho p_{xy}\ge n^{-.01}/(10n^2)>f$ for large n. All feasible triples lie in a common bounded box since $T_i\le c_i$ and r,z are bounded.

For each fixed n and M, the coefficient matrix in $(T,r,z)$ is constant. Only right sides depend on the inputs. There are only finitely many possible edge directions of any of these polytopes. Indeed a one-dimensional face is cut out in its affine hull by tight inequalities, and the common nullspace of the equalities and inequalities tight along its relative interior has dimension one. Choose the objective nonorthogonal to each such direction. Also require a nonzero alternating sum of T coefficients on every simple cycle in the nonmark graph. These exclude finitely many hyperplanes. Take the sum of absolute perturbations less than $1/10$. One may do so with rational coefficients.

A positive-dimensional maximizing face of a bounded polytope would contain an edge, so each optimizer is unique. Scaling a displacement from $(c,0,0)$ approximates every limit competitor at nearby inputs. Hence the optimizer is continuous by compactness and uniqueness, including at dimension drops. More explicitly, multiply the displacement $(T-c,r,z)$ by a common factor tending to one from below to meet changing upper bounds on positive amounts and lower bounds on T at negative displacements. The remaining constraints on the displacement are homogeneous. Take the minimum of one and the ratios of the new bounds to the corresponding nonzero used amounts (absolute values for negative displacements). At a zero amount no restriction is needed, so every ratio in the minimum tends to at least one.

Output $d_e+r_e/(1-\rho)$ in the t box. The lower bound follows from the self-shadow, the upper from the constraint on $r_e$. At a fixed point an unsaturated mark has $r_e<(1-\rho)(a-d_e)$, exactly the strict slack used in both variations below. At every input take the optimizer T just defined **before** the move to flexible of contacts incident to two saturated positions or a saturated position and hole. On a covered nonmark xy (row x, column y) put

$$
g'_{xy}=\max_P\min_{e\in P\setminus M}\phi(T_e),
$$

over simple paths P from y to x beginning and ending in M, alternating through covered vertices, with 1 through $L_*$ contacts. Empty maximum is zero. The continuous ramp $\phi$ is zero through $.55$ and one from $.70$ up, linear in between. Use this as the output g. Paths do not refer to saturation or levels in this definition. The continuous update uses a finite family independent of the optimizer.

At every input the covered-to-covered T contacts above $.55$ form a matching, since $T_i\le c_i\le1$ at covered positions. Following M then such a contact is deterministic in either direction while possible. Therefore at most $L_*$ outputs incident to a given position are positive. Take a simultaneous fixed point by Brouwer. The g support bound costs $O(n^{-.2})$ in transverse payments at each position.

### Accounting and order

At the fixed point $r_e=(1-\rho)(t_e-d_e)$ cancels the exact excess in $c_i+A_i$, so $T+A-z$ has margins b. At a covered position $m_i^*=1-T_i\ge\rho p_i\ge n^{-.745}$ and $z_i\le\rho p_i+O(n^{-.2})$. At holes $A_h\ge1-\rho+\rho(1-n^{-.39})=1-n^{-.40}$ and $T_h\le1+n^{-.40}$. At a saturated position (by definition $t_e=a$) we have $A_i\ge \rho p_i+(1-\rho)a$. The reserve term cancels even if the entire permitted reserve debit is used

$$
T_i=1-A_i+z_i\le 1-\rho p_i-(1-\rho)a+\rho p_i+O(n^{-.2})
 =1-(1-\rho)a+O(n^{-.2})\le 3\rho .
$$

Each covered position still pays at least $(1-L_* /(n-1))(1-\rho)t_e$ in its own transverse sides, since one may debit z first to $\rho p-f$ and then only on the sparse g support to P. At most $L_*$ own sides meet that support. This relative estimate works even at $t_e=1/n$. Thus each retained side contribution is $O(m_i^*/n)$ from its source i. Using the other margin lower bound this satisfies the product estimate with room. The scaled p terms lose at most $1/\rho$ in product ratio, and the J bound follows from the hole margin. All edges retain at least f.

### The two variations

Freeze the inputs t,g during both variations. A common step of size $\xi$ with coordinate changes at most $\xi$ costs at most $\xi/10$ in the perturbation.

1. Keep z fixed. Form the digraph with positive T contacts forward (row to column), all nonmarks backward, unsaturated marks backward. A simple directed cycle using an unsaturated reverse mark would increase the corresponding r's by reducing forward contacts and increasing reversed nonmark contacts. This preserves $z_i\le r_e$. Here using a reverse mark increases its r, with a reduction on both endpoint sums. At every other visit the changes cancel. The gain dominates the perturbation since no coordinate changes by more than the common amount. Order the strongly connected components increasingly along arcs. Thus positive contacts are level, legal contacts weakly down from row to column, and unsaturated marks strictly up from column to row.
2. If a covered chord xy has a positive simple return using only unsaturated marks and $z_{xy}$ is below its upper bound, increase this z by a small amount. Decrease T by that amount on each contact of the return, and increase r equally on every traversed mark. The simple return cannot use its closing chord. At the endpoints the z and r increments cancel, while at the internal positions only r increases. All inequalities hold, including $z_i\le r_e$. This gives the same strict objective improvement. Consequently the maximum permitted erasure is used. When g is one this leaves exactly f on xy. For general g **on such a chord before the final transfer**, the remaining payment is $f+(1-g_{xy})P_{xy}$.

An alternating perturbation on a cycle of positive T contacts would improve in one direction by genericity, so T has forest support. Finish by moving contacts between saturated ends and from saturated ends to holes from T into $p^0$ initially equal to $A-z$ to form W and the final flexible table. Their weights are $O(\rho)$ and both margins have constant lower bounds, so the product bound holds. This move cannot affect a chord with both endpoint marks unsaturated.

Indeed before these moves the scaled p bound costs $n^{-.03}/\rho=n^{-.02}$ in ratio and the transverse sides cost $O(n^{-.255})$ by the other margin. The added pieces cost $O(n^{-.01})$ and only raise margins. Listed paths persist in T, so g is one on each listed edge. Variation 2 gives the price and the deterministic continuation above gives the degree bound. ∎

## 3. Selection and transport tools

Here and later "local lemma" means the variable form with dependency by overlapping variable sets. Polynomially many dependences and stretched exponential local failure suffice. For other uses we give the charge comparison.

### Ball estimate

A cube subgraph on m positions has at most $m\log_2(m)/2$ edges. Induct on dimension splitting into parts of proportions u and $1-u$, using binary entropy at least $2\min(u,1-u)$ for the crossing term. Thus each fixed radius ball admits an orientation with outdegree $O(\log n)$ by peeling, also with two slots per position. For a reversible kernel P of cap $\eta$ and positive reversible weights, the symmetric conjugate has entries $\sqrt{P_{ij}P_{ji}}$. Restricted to the ball its norm is $O(\sqrt{\eta\log n})$ by splitting according to this orientation and applying Cauchy–Schwarz with forward out-sums $O(\eta\log n)$ and reverse sums at most one. The same proof bounds the operator norm for directed transitions of cap $\eta$ with bounded row and column sums, orienting the underlying edges and splitting both directions. Passing through a block is an injective relabelling of slots. On the block graph count edges before contracting the two slots to get the same degeneracy up to a constant. Any fixed number j of moves lies in the corresponding polynomial ball. Hence the maximum entry after j moves is bounded by this norm to power j, times the square root of the weight ratio when undoing a conjugation.

### Bounded-list thinning

On cube slots (multiplicity at most two) suppose a symmetric table L on nonmarks has positive sums $n^{-K}\le \ell_i\le3$ and $P_{ij}=L_{ij}/\ell_i$. Each i has a list $V_i$ of at most a fixed number of independent seeds, each seed appearing on at most $n^K$ lists. Require $P_{ij}\le n^{-\sigma}$ and $\sum_{j:g\in V_j}P_{ij}\le n^{-\sigma}$ for each seed g. By reducing $\sigma>0$ slightly one may give each vertex its own private dummy so lists are never empty. A function $r_i$ of its list has mean one and lies in $\{0\}\cup[n^{-K},C]$, with C fixed. Raw edge factors $a_{ij}$ of the two lists have mean one, are nonnegative, bounded by $C'\min(r_i,r_j)$ and equal $r_i r_j$ for disjoint lists. For any fixed A, except with stretched-exponentially small failure locally, simultaneously by the local lemma one can change raw payments $L_{ij} a_{ij}$ relatively by at most $n^{-\sigma/4}$, only on disjoint-list edges, to reach sums $\ell_i r_i$ to $n^{-A}$ absolute error, exactly at zeros. Tests and corrections have polynomial read and reverse counts for fixed powers and can accompany other tests with these properties. Impose all tests together. An arbitrary prior choice passing some tests need not extend.

Put $s_i=+1$ on rows and $-1$ on columns. Start a signed item $s_i L_{ij}(r_i-a_{ij})$ at i with list $V_i\cup V_j$. Split an item at i proportionally to P over j with list fresh against every previous seed of the item. For each share send the share times $r_j$ along ij, leaving the share times $1-r_j$ at i, appending $V_j$ on both alternatives. Sending w changes ij by $s_i w$, hence shifts signed deficit as specified. In J rounds, fixed, each normalizer is $1-O_J(n^{-\sigma})$. Every current item vanishes with its site's multiplier. On a move the multiplier at the previous site need no longer be factored out for size purposes. The fresh factor at the destination suffices.

We give the backward count explicitly. For a fixed move/stay pattern and final site i, sum absolute deterministic coefficients backwards. Move steps reverse by detailed balance and stay steps sample the proposed neighbour of the current site without moving. Dropping restrictions and bounding the normalizers costs a constant. The initial extra neighbour is one further P choice. Thus the total is $O_J(\ell_i)$, still valid for absolute charges with the current $r_i$ factored out, using the raw domination and bounded multipliers. Except for i itself, every slot added in this backward description is obtained by a P step. So the cost of list conflict with a fixed disjoint neighbour is $O_J(n^{-\sigma}\ell_i)$ after factoring. At the start the sum divided by $\ell_i r_i$ has a bounded $O(n^{-\sigma})$ contribution from list conflicts and a centered sum over free neighbours, small to $n^{-\sigma/3}$ by bounded differences. At each subsequent step the net sent along ij differs from sending the total in proportion to $P_{ij}r_j$ by at most $O_J(n^{-\sigma}) L_{ij}r_i r_j$ on free edges. Thus the smallness persists up to constants by induction over fixed J (both incoming and outgoing are bounded by summing absolute **net** moves). This proves the required relative change.

For the higher precision, expand the residual at x. Each term has disjoint fresh multipliers for moves, fresh centered factors for stays and one centered initial factor (joint on two lists). Use the actual initial factor here, not the quotient by $r_i$ used in the size calculation. Each centered factor in a nonzero product moment must intersect another history's lists since it is independent of every other factor in its own history. In the $2q$-th moment, for histories with at least $J/2$ moves require an intersection for the initial list, otherwise one for each stay. Order histories randomly. Each required intersection is earlier with probability at least half. Averaging the fraction of requirements met in each history gives an order with at least $2q/3$ histories meeting at least a quarter of theirs. Bound by summing over orders and subsets.

For each such history condition on the preceding lists, with union W of size $O_J(q)$. If there are many stays use the backward count with at least $J/8$ specified fresh neighbour tests against W, costing $O_J(1)(|W| n^{-\sigma})^{J/8}$ even after summing their locations. If there are many moves the start must be within one step of one of at most $|W| n^K$ slots. The maximum transition entry after at least $J/2$ moves, at most J, is $\le n^K O_J(\sqrt{n^{-\sigma}\log n})^{J/2}$ by the ball estimate. Include the $O(n)$ neighbours of these slots in this estimate. Increasing J absorbs this and the $O_J(q n^K)$ factor. The other factors cost only constants. With $q=\lfloor n^{\sigma/100}\rfloor$ choose J so both bounds are $\le n^{-6A-6}$ (reduce $\sigma$ below one). Even multiplying by $(2q)!2^{2q}C_J^{2q}$ yields the claimed tail by Markov. This also proves the local nature of the tests because only fixed walks from x and the seeds on visited lists are needed.

In grid passes a pair of endpoints sharing a trail has agreeing changes on opposite shores. Common normalization is at least one. In the rare surgery the m's must be the internal sums of Q, as detailed in [terminals](#9-terminal-options-and-rare-crossings). In phase selection the two roles of a P pair are dependent, but a free incidence always has its ends on different P components because of the zero self condition. A contact of the [system](#4b-systems-and-root-access) red boards has independent ends by maximality and disjointness from marks. All these uses have bounded seed occurrence up to dummy choices. Crossing candidates at a prescribed half cut can be declared nonfree by adding a common dummy to their lists without changing either multiplier. ∎

If current sums differ from nominal ones to arbitrary inverse powers, use actual sums in the proof. The error carried to the new nominal target is multiplied by at most the multiplier bound. In particular raw factors on edges excluded from correction keep their unrestricted means.

### A fractional certificate argument

Take finitely many independent fair bits. For each bad event E suppose there are nonnegative functions $w_{E,a}$ with specified read sets whose sum is at least one whenever E holds. Regard the name E itself as one extra index read by every function for E. If each list including that index has size at most S, a sufficient condition for a bit assignment avoiding all bad events is that for **every** index (bit or event) the sum of expectations of functions reading it is at most $1/(16S)$.

Here is a proof. With independent initial bits, choose a currently bad event in a fixed order, choose a term with probability proportional to its value, and refresh just the bits on its list. Use an independent stream of uniforms per event for these choices. Preassign infinite independent stacks for bit values, advancing after use in a refresh. For each step form its backwards witness tree by scanning earlier steps in reverse and adding a step if it shares an index with the tree, attaching it to a deepest overlapping node (break ties in a fixed way). The labels are event-term pairs. Children have distinct labels, and any two nodes with a common index have distinct depths, earlier deeper.

A specified tree has occurrence probability at most the product of its node expectations. In fact for any node, all earlier uses of any of its indices are present, with their order recoverable from depth. Its bit values are thus prescribed stack entries. Conditional on all stacks, its event stream entry has known index as well. The probability of the indicated choice on that invocation, if reached with the required previous counts, is at most its prescribed function value. To justify multiplication even with a variable chronological interleaving, follow the process until the first required invocation among outstanding nodes, stopping unsuccessfully if it cannot agree with the counts (or never occurs). Before reading its fresh uniform the bound is fixed. Induct on the number of outstanding invocations. On the occurrence of this tree all of the tracked invocations must agree. Distinct nodes read disjoint stack entries, so averaging gives the product.

For a fixed root label, sum product bounds over trees of bounded depth inductively. The sum is at most twice its own expected weight. Multiply it by the product of one plus twice each overlapping expectation, at most $\exp(2S/(16S))<2$. Take the limit over depths. Two steps of a run cannot have the same tree since repetitions of the same root event count all earlier invocations. The expected number of steps is finite, proving existence. ∎

A randomized query test fits this statement. If on every bad input it rejects with probability at least half, assign twice the probability of each rejecting transcript times the indicator of its answers. A transcript reads only its queries. For independent bits the total expectation of those terms is twice the rejection probability. Randomness internal to the test is averaged out. There are finitely many distinct answer cylinders for finite inputs, so terms with the same cylinder can be combined.

### Sequential exposure

**Sequential Markov lemma.** Fix a finite reference experiment in J rounds with fresh independent seeds each round, and failure events E determined by the completed history. At a fixed prefix of positive reference probability let $F_E(t)$ be the probability of E under the **unrestricted** remaining rounds. For a candidate next round the conditional mean of $F_E(t+1)$ is $F_E(t)$, even if the prefix was chosen to meet other tests. For any prescribed $a_t>0$ the bad test

$$
F_E(t+1)>e^{a_t} F_E(t)
$$

has probability at most $e^{-a_t}$ by Markov. When the denominator is positive the ratio of the left side to the right side is a single fractional certificate of that expectation, reading just the current seeds needed to evaluate the numerator. If $F_E(t)=0$, omit the test since all positive-probability children have value zero.

In each application below we check simultaneous avoidance of these tests **and** that round's other bad events, for every previously selected good prefix. Choose one such child from the support, fix it and repeat. If $F_E(0)\exp(\sum_{t=0}^{J-1}a_t)<1$, the terminal indicator is zero. This is induction on choices, with no assertion that conditioning on simultaneous success preserves any individual expectation. The estimate alone makes no simultaneous selection. In [Chapter 6](#diameter-and-grid) use the fractional certificate bound for the fresh fair bits, counting also the event names. In [Chapter 8](#8-protecting-transport-and-removing-all-returns) each geometry event has polynomial read and reverse lists, so use the ordinary variable local lemma.

### Transport facts used

On the working physical nonmark graph (inside each half in the rare case) retain even the unpaired ports as vertices. Removed positions have bounded occupancy in every ball of a sufficiently large *fixed* radius. This means a fixed constant per ball, possibly depending on the radius. If every direction originally has $c2^\nu n^{-b}$ nonmarks, $\nu=n$ or $n-1$, the unweighted Poincaré constant on this graph is at most $n^{b+O(1)}$. Apply [Network Lemma 2a](#lemma-2a-deterministic-comparison) with H equal to the remaining positions. At every centre x only $O(1)$ neighbours are missing, hence also only $O(1)$ candidate directions in (1) and at each end in (2) in addition to the mark exclusions there. For (3) the two ends belong to $S_x$ and only $O(1)$ choices of c have a missing intermediate position within distance two of x. These counts apply even when the centres themselves are deleted since the proxy values use their neighbours. For (4) count deleted positions by averaging the occupancy bound over centres, losing $O(2^\nu/n^{R_0})$ for radius $R_0>b+10$. The energy term on H in the linear-character estimate uses the proxy on surviving endpoints, controlled by the error to the original function on H and degree at most n. The same holds on the clean graph removing ports. In a half there are $\Omega(2^\nu)$ internal nonmarks in each working direction. Take an absolute polynomial allowance for the constant at b zero, rather than literally $2^\nu$ edges in a direction.

A connected supported graph of degree at most $4n$ with unweighted counting Poincaré constant $n^\kappa$ transports a signed zero-total residual of sup norm t by a signed edge flow of congestion at most $n^{\kappa+5}t$. Indeed use the symmetric walk $I-\mathcal L/(8n)$, $\mathcal L$ the unweighted Laplacian. It contracts the mean-zero Euclidean norm by $1-1/(8n^{\kappa+1})$ or better. After $n^{\kappa+3}$ steps this halves the sup norm even paying the square root of the exponential volume. Sum the one-step flows by geometric blocks. A positive row error means missing price, a positive column error means excess. A signed flow from row to column adds to that incidence. We only use edges with a floor, choosing t after the transport exponent. This avoids any claim of a gap for the weighted table itself.

A second operation smooths local errors before this exact transport. On a symmetric positive table with sums w and reversible kernel $K_{ij}=p_{ij}/w_i$, send signed error e along K, giving new error $K^t e$ where t denotes transpose. Detailed balance bounds relative cost on each edge by $2\max |e_i|/w_i$ and preserves this sup ratio. For a fixed number l of steps a fixed inverse-power small initial ratio suffices. The remaining sup norm is below any requested inverse power by taking l large if initial absolute mass per l-ball is at most a fixed polynomial with exponent independent of l, w has fixed polynomial ratio and K has fixed inverse-power cap. Use the conjugated norm proof above on the l-ball. Two slots per position cost only constants in the degeneracy bound. For rare smoothing drop crossings throughout, using the restricted row sums instead.

## 4. Physical resources and decoding

Use [deterministic comparison](#lemma-2a-deterministic-comparison) and [independent connectors](#lemma-4-independent-connectors) first, then [Systems](#4b-systems-and-root-access) and finally the [network role labelling](#lemma-2b-simultaneous-labelling) and gate construction. The following details specify which simultaneous outputs of those arguments enter the contract.

### Required contract

With b fixed in the ordinary case, or using the constant internal direction density in the rare case, choose $R_0$ and, when rare, D,J of [installation](#5-installation-on-the-physical-cube) first. One or two systems cover a fixed set Z of whole blocks by strands in any permutation between k start and k end ports per system. The ports are exterior slots of distinct marks. If two systems occur, two starts, one per system, are joined by a fixed contact. Never count these two as usable roots. Count unused ports as unpaired slots in the exterior. All other original exterior blocks are whole. All occupied contacts (including the link) are internal to physical halves in the rare case. Thus deleting the occupied slots preserves the original **signed difference** in each half, not necessarily zero. The combined installation has bounded occupancy at radius $R_0$ and the required rare proximity. The system routing q is fixed after $R_0,D,J$.

Install one gate network in the ordinary case and one per half in the rare case. Every default contact lies on a path between two distinct system ports. Each gate lies on its own such path, disjoint from the other gate paths outside the systems. Both ends of every gate lie outside the systems, so the fixed link is never a gate. Within each network, every partial bijection from inputs to outputs can be routed simultaneously along gate-disjoint chains, including the gates used to realize the connectors.

For any potential working terminal contact between different paired components there are bounded local approaches of a row to an input gate and a column to an output gate, with private gate-to-port paths for the extra gates. They avoid any $O(n^{.85})$ forbidden blocks, ports and target gates. Only the requested starting occurrence is exempt. Its whole block is excluded thereafter, including at the far end of any nominated gate. Choose the fixed constant $q'$ to bound both the distance from the start and the total number of positions used by each approach, including its attachments and target gate. No approach repeats an extra gate. Internal **contacts** are required in the rare case. The J path and the H network of each start stay in its half. Root attachments to ports may pass across marked rungs, including when attaching the opposite slot of a gate block. This distinction matters for signed totals. The simultaneous approaches chosen in [Chapter 9](#9-terminal-options-and-rare-crossings) are disjoint and have distinct targets. In their default state the gates retain their private paths. Lemma 5 of [Chapter 4a](#4a-network-and-physical-expansion) then shifts the contacts along the chosen routes.

### Construction details and simultaneous choices

* **Red boards.** Use the common colour choice and joint half-board targets of [Chapter 4b, Lemma 1](#colours). A hole is red with probability 1/4. A mark contributes one board entry and exit on the same board. Paired red holes balance the two parities, but no **contact** has two coupled ends. The initial thinning therefore has independent endpoint multipliers across a contact. In the rare split a whole board has equal d totals (including paired holes), a half-board need not. For the adjustment at red marked rungs choose rungs in that board with exits in one fixed half. The adjusted entries lie in the other half, changing its discrepancy oppositely. There are linearly many in N of these, by the global test on orientations and halves. Change by the same amount at both ends of each, then correct on the two half-boards. Require concentration of the number of red holes on the $N n^{-a}$ scale only in the large-hole case. Case (ii) needs no such test on exponentially sparse holes.
* **Class comparison.** The two class means are controlled within class by the nonmark board energy. In a rare direction each half of a board shares a positive fraction of its marked blocks with the other half via the matching, hence the averages compare. When there are enough holes the two classes themselves share enough values for a polynomial gap. Otherwise the area contraction on mean-zero two-planes bounds the second singular value exponentially below $1/N$ after polynomial time. Stationary trajectories change classes with probability $O(T |H|/N)$ over that time. Testing the unit class contrast forces the leading singular vectors close to it in mean square, and nonnegative kernel entries tested at typical vertices of either sign bound their sup norms. Consequently **every** proposed start has some target class of good marks. It need not itself be good. Take the preliminary time from the within-class gap, choose the hole threshold exponent higher, and only in case (i) increase the time using that threshold. No dependence on the system density is needed here.
* **Ports and switches.** Use the port-proposal power $2P$ and spacing s before q. The actual largest power of two k below $N n^{-P}$ lies between half and all of this number. This implies the bound with exponent $P+1$ in Theorem A. The two-step finish at a point with mostly hole neighbours is possible by maximality and loses at most one direction in a half. For the earlier blue walk the fixed length norm bound uses the cube on the two ends of the visited blocks, as the block passage is injective. The tests for every shorter suffix leave a surviving route after excluding the early hits on a prescribed sublinear list. Later hits have point probability small even relative to the proposal density. Proposals used as starts are red, internal route blocks blue. In case (ii) choose good switches, ends and the link, with the link in one physical half if rare. Link candidates between red marked entries of opposite parity give opposite classes, and switches use squares within a half there. The exceptional $o(N)$ bad marked blocks can be removed from the disjoint candidate lists. All four corners of a no-mark square are on different blocks. Read “terminal blocks” in the bridge exclusions as **all protected group blocks**, including switches and the link. Each connector has a valid good destination independent of the eventual permutation, and every input/output channel is used once.
* **Joint bridge loads.** The interior load estimate on many bridges requires more than a per-start point bound. At exactly l actual moves from the start, at most boundedly many prescribed starts are within reach of any point by separation. The expected unconditioned aggregate at that time is $O(\eta_l)$. It remains so by bounded column sums of **all powers**, from stationary weights comparable to uniform. Sum over times and use the first-half bridge comparison, then the reverse comparison. For the nonreversible block walk of [the walk on red blocks](#the-walk-on-red-blocks) the reverse is stationary reversal, with the same cap and local power bounds. Interior/near conflicts with a given bridge use conditioning l actual steps back and boundedly many near groups within reach, as in [Network Lemma 4](#lemma-4-independent-connectors). The local lemma works on one- and two-bridge events by total probability per bridge. For rare proximity conditioning inflates a one-bridge event by at most $1+o(1)$. Erase loops before using the bridges. The system-radius and the network-radius versions are separate applications. The same proof allows boundedly many connectors per seed for wires.
* **Roles and approaches.** After installing the systems, independent roles on untouched blocks leave linear J and H neighbourhoods. To certify pure routes, use $\Theta(n^{.9})$ disjoint-after-start routes from the .95 list theorem, then require intermediate blocks and terminal port all in one root role. The fixed success probability per route may be very small but is constant. A block occurs in tests of polynomially many starts because routes have bounded physical reach. These local tests therefore coexist with the label tests. The J-to-H hitting argument uses a path with odd length, so a row hits the column of an input gate and conversely on outputs. Uniform suffix upper tests should allow either parity of remaining length (the nomination is of an undirected edge). In the late-hit bound include the other end of the nominated gate when excluding targets. Nominations, padding and bridges use H labels with only one labelled position per block. The two halves can share blocks of M but cannot share an H label or a J block of an approach from different halves.
* Set the network occupancy radius above both $R_0+4q+20$ and $10q+100$. Increase its own rare proximity radius by $2q+5$. These choices are after q. The greedy role-1 attachments then have only bounded interference per request. Role-2 routes and J blocks stay available. The combined sparse requirement at the earlier radius follows by local enlargement, since only **network** gate positions spawn these attachments. System positions count at their original radius. Do not treat the whole bank as sparse at radius q'. For terminal choices it is S, chosen later, that is required sparse there. To avoid S, put its local blocks and ports in the forbidden list of [Network Lemma 3](#4a-network-and-physical-expansion) for the J path and target, and retain these exclusions for all role-2 attachments. J labels are not used in the default network, so no separate exclusion of all nearby system positions is needed.

### Physical decoding

Use [Network Lemmas 1 and 5](#4a-network-and-physical-expansion) and [Systems Theorem C](#4b-systems-and-root-access). The abstract two-copy recursion routes any partial bijection after extension to a permutation, by alternating edge colours on input-pair versus output-pair cycles. In the installed network an arc is a chain from the row of one gate to the column of the next using the added connector gates in order. Different arcs have disjoint interiors, and the routed paths are vertex disjoint at gates. A jump consumes exactly a private input and output. This includes a jump labelled on the same incidence as the terminal itself. Distinct jumps cannot compete for an input or output. Replace each jump by the two approach shifts and the chain of shifts inside its own network. This is a reassignment of slots, **not** a requirement that the old jump endpoints remain joined to each other.

Cutting a gate contact leaves two separate pieces ending at distinct ports. Each receives precisely one new contact, to another such piece or to a jump vacancy. There is no closed component within these pieces. Unused gates remain on their own paths, including the unused side of an installed terminal. Retain any finished port-to-port paths created by crossing selection and interpret every remaining root as leading to its original port. After deleting jumps the abstract exterior had only paths between vacancies or unused roots since the ordinary circuit event was excluded. The new connections therefore leave only paths ending at ports. Restore the systems. If there are two, the link circuit uses one strand of each. In any other circuit take a strand and swap its start's assigned end with that of a strand of the same system on the link circuit. In the suppressed graph this cuts each circuit once and joins them, regardless of orientation, keeping the link. With one system start at any circuit. Iterate. All settings cover the identical set of system blocks. Each physical covered vertex now has one mark and one contact and each hole two contacts. A repeated physical contact would require adjacent holes, impossible. Hence this is a single simple ordinary Hamilton cycle retaining M. ∎

## 4a. Network and physical expansion

Here H denotes network labels, J approach labels, Q the whole cube or a working half. P denotes original block pairing. Lemmas 1, 2a and 4 are independent of the systems. Use them first in [Systems](#4b-systems-and-root-access), then use Theorem A and the root access property from that chapter for the network implementation. Use $L>10q+100$ and $L>R_0+4q+20$ for network occupancy only. Choose dispersion length l large enough also for rare proximity before choosing separation s and density exponent p.

### The abstract network

**Definition.** A gate v is a nonmark contact $r_v c_v$ (row $r_v$ even, column $c_v$ odd), assigned by default. An arc v → w means that
$r_v$ can be linked to $c_w$. For m a power of two, N(m) has m input gates, m output gates and two copies A, B of N(m/2). Inputs 2k−1, 2k each
have an arc to input k of A and of B. Output k of A and of B each has an arc to outputs 2k−1, 2k. N(1) is one input, one output, one arc.
There are 2m log₂m + 2m gates and 4m log₂m + m arcs. In- and out-degrees are at most two.

**Lemma 1.** Every partial bijection from inputs to outputs is routed by vertex-disjoint directed paths in N(m).

*Proof.* Extend it to a permutation π. For m = 1 use the arc. Otherwise form the bipartite multigraph on input pairs and output pairs with an
edge per demand i → π(i). It is 2-regular, so it is a union of even cycles (a double edge counts as one). Colour edges alternately A, B. Each input pair
and each output pair then has one demand of each colour, so each colour induces a permutation of the m/2 pairs. Route these by induction
in the disjoint copies and add the outer arcs. Distinct demands use distinct outer gates. Finally drop unneeded paths. ∎

### Physical realization on one graph

**Labels.** Every untouched whole block takes one of four roles independently and uniformly among root role 1, root role 2, J (approach), H (network).
Each unused port takes one of the two root roles. A J or H block selects one of its slots uniformly. So a block has at most one label, a block's
two vertices never both occur in H, and different labels lie in different blocks. J and H also denote the sets of labelled vertices.
Each unused port takes its role independently, uniformly. The working graph Q is the whole cube, dimension ν = n, or one half, ν = n−1. Edges are nonmarks inside Q. $H_Q$ is the induced nonmark graph on H ∩ Q.

#### Lemma 2a. Deterministic comparison

For this lemma only H may be **any** subset of Q. Work in counting measure, with energy the sum of squared differences over unordered edges. For fixed $a\ge0$, conditions (1)–(4) below imply

$$
\sum_{x\in H}|u(x)-\bar u_H|^2\le C n^{a+1}\mathcal E_{H_Q}(u).
$$

No balance, maximality, sampling or port hypothesis is needed. The centres and edges used to test (1)–(3) range over the **full** Q, even at points outside H.

Let $M_Q$ be the marks inside Q. Let B be the set of edges with fewer than
n/4 transverse translates outside $M_Q$. Each such edge at x uses more than 3n/4−O(1) neighbours of x matched in its direction, so B is a matching.
Put G = Q − B. For a vertex x let $S_x$ be the set of $x^j$ ∈ H with $xx^j$ ∉ $M_Q$ and at most n/10 directions c with $x^c x^{cj}$ ∈ $M_Q$. At most ten j fail
the last condition. Require, with fixed positive constants:

1. |$S_x$| ≥ cn.
2. For xy ∈ G, at least cn indices j have $x^j$ ∈ $S_x$, $y^j$ ∈ $S_y$, $x^j y^j$ ∉ $M_Q$.
3. For distinct $x^i$, $x^j$ ∈ $S_x$, at least cn indices c give the H-walk $x^i$, $x^{ic}$, $x^c$, $x^{jc}$, $x^j$ on nonmarks.
4. Every direction has at least c $2^\nu n^{-a}$ nonmarks with both ends in H.

Before restricting membership in H, (1) has at least $\nu-O(1)$ candidates and (2) at least $n/4-O(1)$ by the translate threshold and boundedly many exclusions at each end. In (3) fix the two eligible ends. The two inner edges each lose at most $n/10$ choices, and the two outer edges at most one apiece, in addition to excluding i and j. Thus at least $4n/5-O(1)$ candidates remain.

*Proof.* For u on H let v(x) be its average on $S_x$. For xy ∈ G route from $S_x$ to $S_y$ through a random crossing from (2) and random detours from
(3). An H-edge has expected load O(1). A crossing edge comes from at most n edges xy, each with probability $O(1/n)$. For a detour, specify the end x of xy being served, the initial neighbour index i sampled uniformly in $S_x$, the crossing index j, then detour index c. If i equals j the detour is empty. For a given oriented detour edge and one of the four step numbers, its direction fixes one index among i,j,c. The other two indices determine x by translation. Allow n choices of the direction of xy. Each such triple of choices costs $O(1/n^3)$. By Cauchy–Schwarz $E_G(v)\le C E_H(u)$. Also $\sum_{s\in H}|u(s)-v(s)|^2\le C E_H(u)/n$,
since $S_s$ consists of H-neighbours of s. Write v − mean = l + w, with l the linear characters. In counting norm the cube energy is at least
2‖l‖²+4‖w‖², and B carries at most 2(‖l‖²+‖w‖²), so ‖w‖² ≤ C $E_H$. On the edges of (4), the energy of l is at least c $n^{-a}\|l\|^2$, and it is at most
$2E_{(4)}(v)+4n\|w\|^2\le C n E_H$. Hence $\|l\|^2\le C n^{a+1}E_H$, and on (4) the v energy is $O(E_H)$ by comparison with u and the error to v on H. Hence the variance of u satisfies the same bound. ∎

#### Lemma 2b. Simultaneous labelling

Suppose every direction has at least a fixed positive constant times $2^\nu n^{-a}$ nonmarks, and the earlier installation has bounded occupancy in balls of fixed radius $R_0>a+10$. The network labels can be chosen so that H satisfies (1)–(4) and every physical point of Q has $\Theta(n)$ neighbours by nonmarks in J and in H inside Q. When the prechosen routes from the root access property are supplied, include the root-role tests below in this same choice.

*Proof.* In the candidate counts of 2a the earlier installation removes only boundedly many choices per local test, for (3) with the eligible ends fixed. By averaging the occupancy bound over all centres it removes $O(2^\nu/n^{R_0})$ positions in all. In (3) the five vertices lie in distinct blocks since consecutive ones are joined by nonmarks and the others have equal parity or are at distance three. Thus each surviving candidate has selection probability at least a fixed constant, also given the selected ends. In (2) the selected pair is itself a nonmark. Each block affects boundedly many candidates in a test, so bounded differences gives failure $\exp(-\Omega(n))$ for (1)–(3). At each point the J-neighbour test has the same bounded-influence estimate as (1). In (4) partition the surviving candidates in each direction into batches of n to $2n$ edges. Require a fixed positive fraction per batch. Each edge has independent endpoint labels on distinct blocks, each block controls boundedly many edges of a batch, and the failure probability is $\exp(-\Omega(n))$. Each variable occurs in only polynomially many tests over both working graphs. The simultaneous claim follows by the local lemma together with the pure-route estimates below. ∎

**Consequences.** Degrees in $H_Q$ are Θ(n), so lazy simple walk is within a factor two of stationarity after $t_H$ = $n^{a+O(1)}$ steps. Let K be the
kernel of one *actual* step. Its column sums are bounded. After m steps, for m ≥ l,

$$
\max_{x,y}K^m(x,y)\le C\eta_l,\qquad \eta_l:=C_l(\log n/n)^{l/2}\le n^{-l/3}\quad\text{for large }n.\tag{1}
$$

This holds because any k cube vertices induce at most (k/2)log₂k edges. On the ball reachable in l steps split K by a degeneracy order, so each part has norm
$O_l(\sqrt{\log n/n})$. After l steps use bounded column sums of every further power, by stationarity comparable to uniform. The same applies to uniform steps on J.

**Lemma 3 (hitting, with $n^\theta$ exclusions).** Fix θ < 1, a separation s, and p > s+5. Colour each edge of $H_Q$ "input" or "output" with probability ξ/(2n)
each, ξ = $n^{-p}$, and otherwise leave it uncoloured. Delete every coloured edge that has another within distance s. If u is a large enough constant, then with probability 1−o(1),
for every start x in Q, both colours, and every list X of at most $n^\theta$ blocks and coloured edges, there is a path

$$
x,z_1,u_1,\ldots,z_b,u_b,g
$$

of nonmarks in Q with $z_j$, $u_j$ ∈ J, g an end of a surviving edge of that colour, b ≥ 1 fixed. Require distinct blocks. Permit only the initial occurrence of x if its block is in X. All later blocks and the nominated gate must avoid X.
Never use x's block again, even at the other end of the nominated gate. Exclude both ends of each forbidden gate, and reject a nomination whose other end uses a forbidden block or repeats a block of the approach. Hitting a block already on this one walk with the last uniform choice costs $O_u(1/n)$, since only boundedly many blocks have been used. The separate bound for a forbidden list follows below.

*Proof.* From x take uniform steps, the first to J and then in J, a last step to H, then nominate a uniform incident $H_Q$-edge. For the final route the length is a fixed odd number, so g has the parity
opposite to x. Let $\mu_x$ be the nomination law, with $\mu_x$(e) ≤ $C\eta_u$. The mean mass on surviving edges of one colour is (1−o(1))ξ/(2n), also when the path is
restricted to be block-simple, which costs $O_u(1/n)$. Changing one edge's colour changes this mass by at most C $n^{s+1}\eta_u$, and these changes sum to at most
C $n^{s+1}$. McDiarmid's inequality puts the masses in $[\xi/(4n),\xi/n]$ with failure exp(−n²) once u > 6(p+s+5). Take a union bound over starts, colours and
all lengths between u and 2u+1 of either parity, imposing the upper bound for unrestricted paths and the lower one for block-simple paths.

Now use length 2u+1 and exclude X. A hit of X at one of the first u moves (excluding the start) has probability $O_u(n^{\theta-1})$, and success afterwards has conditional probability at most ξ/n
by the unrestricted upper bound. For a later visited vertex only $O(n^\theta)$ slots are forbidden and the point bound costs $O_u(n^\theta\eta_u)$. For the nomination, forbid all edges of X and every edge incident to either slot of each forbidden block, including the blocks of both ends of every forbidden gate. This costs $O_u(n^{1+\theta}\eta_u)$ since each of the $O(n^{1+\theta})$ edges has nomination probability at most $C\eta_u$, even ignoring the last uniform gain. The last uniform choice alone would give only $O(n^{\theta-1})$ against the whole list. All charged losses are $o(\xi/n)$ with the stated u, so a path remains. ∎

**Joint role choice.** Use the root access property from [Systems](#4b-systems-and-root-access). All the tests here and in Lemma 2b are for **one** role labelling on the remaining blocks and ports, including both halves when present. A fixed block can occur in only polynomially many of these tests since the prechosen paths have fixed physical reach and there are polynomially many paths per start. With θ = .95 choose greedily c $n^{.9}$ routes from each start,
disjoint after the start. A route whose internal blocks and target port all have the chosen role is pure for a given root role with a fixed positive probability, independently between routes. By the local lemma every start keeps
c' $n^{.9}$ disjoint pure routes **for each root role**. So each role avoids any $O(n^{.85})$ positions.

**Gates.** The surviving coloured edges are the outer gates of the two colours. Pad each colour greedily to m, a power of two, and choose greedily the inner gates of N(m), all $H_Q$-edges at mutual distance
at least s. By Markov m = O($2^\nu$ $n^{-p}$·n), so this excludes O($2^\nu$ $n^{s+2-p}$ n) = o($2^\nu$) edges when p > s+5.

#### Lemma 4. Independent connectors

Use states represented at cube positions, boundedly many per position. Measure distance and balls here on these representatives. Fix a radius L. Protect groups of bounded size and diameter at most 10, separated from one another by $s>10l+10L+100$. Each requested arc has prescribed ends in distinct groups. A group has boundedly many incident requests counting multiplicity. Shared prescribed ends are allowed. Use a common finite kernel K with a positive stationary distribution and a common bridge time for the family. Choose l fixed.

* Each actual step changes at most two coordinates. Both the actual kernel K and its stationary reversal have point cap $O(1/n)$, bounded column sums for **all powers**, and l-step point bound $\eta_l$. Set $\tau=3t$ with $t\ge n$ polynomial and $t^2 n^{2L+6}\eta_l\le1$. Require positive transition probability between each requested pair at time $\tau$ under $(I+K)/2$. Take independent bridges of this lazy walk of length $\tau$, distinguishing actual steps from waits.
* For each prescribed bridge the first two thirds are dominated by a fixed constant times the free lazy law from the start. The last two thirds read backwards obey the same comparison with the free stationary reversal from the end. Domination includes move indicators. No joint independence of the two halves of one bridge is assumed.

There are simple directed paths for the requests, pairwise disjoint in states except at common prescribed ends. They avoid every other protected state. Every ball of radius L meets only $O(1)$ states of the paths and protected groups. Before loop erasure the aggregate expected number of interior visits per state is $O(\tau\eta_l)$, still so conditional on the simultaneous avoidance below. This last assertion is for use in proximity bounds.

*Proof.* Call a time near if it is fewer than l actual moves from either end, interior otherwise. For visits in the first half use the forward comparison and in the second use the reverse comparison. Under the free law condition on the lazy indicators so positions are indexed by actual moves. In either direction, at actual index l any state is reachable from boundedly many starts by separation and multiplicity, hence has aggregate mass $O(\eta_l)$. For every larger index this persists by the column sums of the remaining power. At a fixed lazy time count only indices at least l in the direction being used, dropping any further restriction on the opposite end. Summing the two comparisons gives

$$
\Lambda(y)=\sum_c \mathbb E[\#\text{ interior visits of bridge }c\text{ to }y]
 \le C\tau\eta_l . \tag{2}
$$

For a single starting state the l-step cap also persists. A ball of radius $2L$ contains at most $V=O_L(n^{2L})$ states. Use the following bad events, with the two ends treated in their respective directions.

1. An end third contains fewer than l actual moves, of probability $\exp(-\Omega(t))$ by the comparison and a binomial tail. In events involving near visits require the bridge with that near visit to pass this first test. Its near visits are then among the first l actual indices from the relevant end.
2. A bridge hits any protected state other than its prescribed ends. Near its ends only its own groups are reachable. This costs $O_l(1/n)$ by the cap after at least one move. At an interior time condition l moves earlier in the applicable free half. Only boundedly many protected states are in reach by separation, costing $O(\tau\eta_l)$ in total.
3. In one half of a bridge two times at least l moves apart are within $2L$, costing $O(\tau^2 V\eta_l)$ by the free comparison.
4. Two distinct bridges have interior visits within $2L$. For a fixed bridge the probability summed over all partners is $O(\tau^2 V\eta_l)$ by independence and (2).
5. An interior visit is within $2L$ of a near visit of another bridge. On the near side sum (2) over the balls about its $O(l)$ distinct near positions. On the interior side, in the free comparison condition on the position l actual moves earlier. Only boundedly many other bridges can have a near visit in reach, since their end groups must be within $4l+2L$ of this position. For each, condition also on its independent path. At most $O(lV)$ target states have to be hit. Thus either sum over partners costs $O(l\tau V\eta_l)$.
6. Near visits of two bridges coincide, both after at least one actual move from their respective ends. Only boundedly many requests at the same group can interfere. By independence and the one-step cap this costs $O_l(1/n)$ in total, considering the first l actual indices rather than all waits.

The summed probability incident to each bridge is $O_l(1/n)$. Each bad event involves at most two independent bridges, so the variable local lemma applies with weights twice the event probabilities (omit null events). For any event of one bridge the conditional upper bound under simultaneous avoidance is multiplied by at most $1+o(1)$ by the product over events involving it. Apply this to individual visit indicators for the assertion following (2).

Erase loops chronologically. All remaining steps are actual directed steps. Repeated visits to an allowed end disappear and a common end can be used only as that end, by simplicity and event 2. Events 4–6 exclude any remaining collision. At most one path has interior visits in a given L-ball by event 4, and in each half at most l distinct such positions occur by event 3. Near positions in the ball come from at most one group with boundedly many requests. This proves all claims. ∎

**Network instance.** Use the H walk with $t=t_H$ (increase to at least n), dispersion from (1) with $t_H^2 n^{2L+6}\eta_l\le1$, and separated gates as the groups. Each gate has two vertices and at most four incident arcs. Request $r_v$ to $c_w$ for each arc. The comparison follows by dividing the remaining transition probability after the prefix by the full bridge probability, at most a factor four by mixing. Use reversibility for the other end. The resulting paths have odd length by parity. The same lemma is applied to [systems](#4b-systems-and-root-access) before any network roles and to [wires](#8-protecting-transport-and-removing-all-returns) after B, with separate length choices.

**Installing everything.** Let a connector be $r_v$, p₁, p₂, …, $p_{2h}$, $c_w$. The $p_i$ alternate column, row. Assign the contacts p₁p₂, p₃p₄, … as additional gates. The link of $r_v$ to $c_w$ is then the
sequence of ordinary contacts $r_v$ p₁, p₂p₃, …, $p_{2h} c_w$, or just $r_v c_w$ for h zero. All gates (original and additional) have distinct blocks at their ends. For every gate end attach its P-mate to an unused port by a role-1 route from
the joint role choice, treating requests one after another. By Lemma 4 with L > 10q+100, only O(1) other requests can interfere with a given one, and it has c'$n^{.9}$ disjoint candidates, so greedy choice succeeds.
The local disjoint supply suffices even without a global comparison of gate and port densities. Every touched whole block and every selected root port is used. J blocks and role-2 routes are untouched.

An approach (Lemma 3) temporarily assigns $z_j u_j$ as gates and sends their mates by role-2 routes to unused ports. Choose the J path avoiding the requested blocks and targets first. Then choose the bounded number of role-2 routes successively, adding earlier footprints to the list to avoid. Role-2 interiors and ports are disjoint from the permanent role-1 attachments. The combined approach avoids the requested $O(n^{.85})$ blocks, ports and targets. All its sites and the target gate are within fixed physical distance $q'$ of the start. A target’s existing private attachment belongs to the permanent installation. Choose $q'$ to cover all new attachments as well as the J path and nominated gate. Only network gate positions generate permanent role-1 attachments. Their reach is at most $2q+4$, so the L-ball bound for network gates implies bounded occupancy of the combined installation on $R_0$-balls by adding the original system count at $R_0$. No sparseness of the combined installation at radius $q'$ is needed.

**Lemma 5 (shifting).** Let vacant rows $x_i$ and vacant columns $y_i$ have approaches to distinct input and output gates, with all approaches mutually disjoint. Choose any partial bijection between these lists and restrict both lists to its domain and image. Shift the gate contacts so that each requested vacancy receives a contact, using the directed route prescribed by the bijection. Every changed contact is a cube nonmark. Within the shifted pieces each such vacancy becomes the end of a path whose other end is a port, and all other links created are port-to-port paths. No circuit is created.

*Proof.* For a row the shifted contacts are x z₁, u₁z₂, …, $u_b c_v$. For a column y, whose approach is y, z₁, u₁, …, $z_b$, $u_b$, $r_w$, they are $r_w u_b$, $z_b u_{b-1}$, …, z₁ y. In between use Lemma 1 and the connector links. Every gate is used at most once.
Before the shift each gate lies on its own port-to-port path. Cutting its contact leaves two pieces, one at its row and one at its column, each with a port at the far end. A new link joins the row piece of one gate to the column piece of the next,
or an external vacancy to one piece. Every piece receives exactly one link, and its port end receives none, so no component closes. ∎

### Rare direction with one network in each half

Let direction i have r nonmarks, $2^{n/2}\le r<N n^{-K_*}$ with the [rare exponent](#uniform-rare-exponent) chosen for the fixed requests here, and let R be the 2r ends of these rungs. Let D and J be the prescribed distance and exponent.

**Theorem.** Using the systems and routes proved in [Systems](#4b-systems-and-root-access), one can install in *each* half h its own network N($m_h$), on H-labels of h, with all of the following.

1. Every assigned contact, including those of root routes, is internal to a half.
2. Every remaining row of h has a J path inside h to an input, and every remaining column to an output of N($m_h$). The J path and network shifts stay inside h. Their root attachments may pass through marks into the opposite half, still making each contact inside a half. The approaches avoid any $O(n^{.85})$ prescribed positions, ports and targets apart from their own starts.
3. Lemmas 1 and 5 hold in each half, and the two networks can be used simultaneously and independently.
4. The combined installation has bounded occupancy in balls of the common radius R₀ fixed before root access. Only the network must obey its larger radius L.
5. It meets the D-neighbourhood of R in at most r $n^{-J}$ positions.

*Proof.* **Mixing.** Apply Lemmas 2a and 2b with Q = h, ν = n−1. All marks outside R are rungs, so h contains at most r internal marks. For each direction j ≠ i, h has at least N/4−r nonmarks. This is at least a fixed positive fraction of the half size, so Lemmas 2a and 2b allow a = 0.
Maximality of M inside h is false in general and is not used. A rung mark has its ends in different halves, so the labels seen inside h are independent apart from the internal marks, which the lemma covers. The label tests for both halves
are imposed together.

**Two installations.** Apply Lemma 3 and Lemma 4 separately in the two halves. An H-block has one label, so an H-vertex of one half and one of the other are never in the same block, and no interaction estimate between the halves is needed.
Occupancy in a physical ball is at most the sum of the two bounds. Attach all mates in one greedy pass since the two bounds together still give O(1) conflicts per request. Root routes have internal contacts, while their P-steps may cross.
This proves 1–4. Lemma 5 uses only links inside h, for each h.

**Sparsity near R.** All positions of a root route are within 2q+4 of the gate end that requested it. So it suffices to bound network labels in $N_{D'}$(R), D' = D+2q+5. Choose the padding and inner gates outside $N_{D'+l+2}$(R), which
has at most 2r $n^{D'+l+3}$ = o(N) points.

- *Outer gates and near positions.* The expected number of coloured edges within D'+l+2 of R is O(r $n^{D'+l+4}$ ξ). Each accounts for $O_l(1)$ positions. This is at most r $n^{-J-5}$ if p > J+D'+l+10.
- *Interiors.* By (2) the expected number of interior visits to $N_{D'}$(R) is at most 2r $n^{D'+1}$·$C\tau\eta_l$. This is at most r $n^{-J-5}$ if l is large. Conditioning on avoiding the bad events of Lemma 4 multiplies the
  probability of an event determined by one bridge by at most $\prod_F(1-x_F)^{-1}$ = 1+o(1), over the bad events F involving that bridge. So the bound survives.

Markov's inequality, first for the colours together with Lemma 3 and then for the bridges, gives both bounds. Since each label's block and routes occupy O(1) positions, claim 5 follows from Theorem A of Chapter 4b after increasing the exponent.
The bound r ≥ $2^{n/2}$ makes r $n^{-J}$ exponentially large, so these choices are possible. ∎

**Half balance.** Each internal contact removes one row and one column in the same half. So the row-minus-column count of each half is unchanged by installation, approaches and shifts. This preserves a possibly nonzero signed count.

**What still crosses the cut.** All network contacts stay inside halves. The permutation systems and P-steps may cross. Connectivity between the halves in the final merge comes from the systems and their fixed link, that is from Theorem A of Chapter 4b.

## 4b. Systems and root access

Network Lemmas 1, 2a and 4 refer to the abstract recursion, physical expansion test and independent bridge estimate of Chapter 4a, none of which needs a pre-existing system. Bounded-list thinning is proved in Chapter 3. Use the same precautions on group protection and proximity as in [bank](#4-physical-resources-and-decoding). For proposal density choose P after separation, with ample slack also for rare proximity. Only $\theta=.95$ is needed.

Write $N=2^n$, let $M$ be a maximal matching and let $H$ be its set of holes. A *block* is a mark (two slots) or a hole (two slots at one vertex). Contacts are nonmark edges. By maximality holes are pairwise nonadjacent, so no contact joins two holes. Both parities have equally many holes.

**Regimes.** Use [the two statements](#reduction-and-notation). In the ordinary case each direction has at least $N n^{-b}$ nonmarks for a fixed b. In the rare case take the specified direction i with $2^{n/2}\le r<N n^{-K_*}$ nonmarks, and R their endpoints. For fixed requested parameters below the [rare exponent](#uniform-rare-exponent) is taken sufficiently large. Use only internal contacts in the two working halves, allowing passage through blocks across the cut.

**Theorem A (systems).** Fix a radius R₀, and in the rare case also D, J. For large n there are one or two *systems*, one in case (i) of Lemma 3 and two in case (ii). A system has k ≥ N $n^{-P-1}$ start ports, k end ports and a set Z of whole blocks such that, for every bijection of starts to ends, k disjoint paths of contacts and blocks join each start to its chosen end and cover exactly Z.
Starts and ends lie on distinct **marked** blocks, whose outer slots are the ports. The permutation changes neither the blocks nor the port list. If there are two systems, a fixed contact, the *link*, joins a start port of one to a start port of the other. These two ports are then not available as roots. Every R₀-ball meets O(1) used positions.
In the rare case all contacts, including the link, are internal to halves, and at most r $n^{-J}$ used positions lie within distance D of R.

**Root access.** Fix $\theta<1$ before the large-n threshold. For the same installation there is a constant q such that from every slot outside Z, and for every list X of at most $n^\theta$ blocks and ports, there is an alternating path of at most q contacts, beginning with a contact, to an unused start port off X. The starting occurrence is exempt from X. Subsequent internal blocks are distinct, different from the starting block, off X and outside Z. The last contact enters the specified port of Z. In the rare case all its contacts are internal to halves.

**Theorem C (merging).** Whenever the slots outside Z, ports included, are perfectly matched by contacts (keeping the link), some setting of the systems puts all paths through ports into one circuit. Circuits that meet no port are unchanged.

### Construction of the systems

#### Colours

**Variables.** Pair the holes across parity *arbitrarily*. A mark is red with probability 1/2, and then one of its ends is chosen as *entry* and the other as *exit*, uniformly. A pair of holes is red with probability 1/4. A red hole is both entry and exit. Other blocks are blue. So every vertex is an exit with probability 1/4 and an entry with probability 1/4.

**Boards.** Board p consists of the exits of parity p and the entries of parity 1−p. A vertex can occur on board p in only one role, with probability 1/4, and all contacts between its two sides are used. A mark oriented with exit parity p gives one vertex to each side, and red holes balance by the pairing. So the two sides of a board have equal size, *exactly*.

**Local tests.** Contacts join vertices with independent variables since the ends of a contact are not a mark, and paired holes are not adjacent. The detour $x^i$, $x^{ic}$, $x^c$, $x^{jc}$, $x^j$ has consecutive vertices joined by contacts and others of equal parity or at distance three. A pair of coupled holes at distance three has *positively* correlated selection.
So each candidate has selection probability bounded below, also given its ends. Use the four tests of [Network Lemma 2a](#lemma-2a-deterministic-comparison) with H there equal to the vertices selected on this board, restricted to a half when working internally. Tests (1)–(3) fail with probability $\exp(-\Omega(n))$ per point, edge or neighbour pair by bounded differences. Each variable affects boundedly many candidates in a test even for remote coupled holes. For (3) condition on the selected ends first. Test (4) is the global directional count below. Also require at each point linearly many blue neighbours along contacts. Counting neighbours within the working graph, if at least half its neighbours are covered, require linearly many red *marked* entries along contacts. Otherwise require linearly many blue holes. Neighbours of a point have equal parity, so their variables are independent.

**Local and global tests together.** The local tests, including those of bounded-list thinning, number N $n^{O(1)}$, with polynomial dependency and failure at most $\exp(-n^\delta)$. By the local lemma all hold with probability at least exp(−N $n^{O(1)}$ $\exp(-n^\delta)$). A global count with N $n^{-O(1)}$ candidates and polynomial influence fails with probability exp(−N $n^{-O(1)}$), which is *smaller*. So global tests hold at the same time. The global tests count contacts per direction on each board, red marks by orientation and (where relevant) half, disjoint candidate switches and candidate links. Require red hole concentration only in the case with at least inverse-polynomial hole density.

**Lemma 1 (weights).** Each board has positive weights $c_{xy}$ on *all* its contacts, between c/n and C/n, with sum $t_x$ at x, where t is equal at the entry and exit of each block and comparable to 1.
In the ordinary regime t = 1−1/n on marks and 1 on holes. In the rare regime use just the internal contacts on the two half-boards with $t_x=d_x+O(n^{-A})$, where $d_x$ is the internal nonmark degree divided by n, for any prescribed fixed A. The targets are chosen jointly, exactly balanced on each half-board, and equal on the entry and exit of a block even across halves.

*Proof.* Start from the weight 1/n on each contact, with margins $d_x$ equal to 1−1/n at a mark end, 1 at a hole. Apply bounded-list thinning with multiplier 4·1[selected]. An edge uses disjoint endpoint seeds. A mark cannot be a contact, and two coupled holes cannot be adjacent. On this board a seed occurs at at most two vertices. A red hole's other role is on the other board. After division by 4 this gives weights Θ(1/n) with margin errors at most $n^{-A}$. In the ordinary case the signed total error is zero, since both sides have the same number of marks and of holes.
For transport [Lemma 2a](#lemma-2a-deterministic-comparison) now gives counting Poincaré constant at most $n^{b+2}$. Choose the initial margin precision with exponent exceeding $b+10$ (increase A if needed). The [flow bound](#transport-facts-used) costs at most $n^{b+7-A}=o(1/n)$ per contact.

*Rare regime.* Use contacts inside halves only from the start of thinning. Use the same red variables on the two half-boards. The internal marks number at most r, so every other direction has about N/4 contacts per half. Tests and transport apply with exponent 0. The two ends of a mark have equal d, namely (n−1)/n for rungs, (n−2)/n for internal marks. The half-boards need *not* balance. For half h let $\Delta_h$ be the sum of d over exits minus the sum over entries.
Its expectation is zero, since 1/n on the contacts inside h has equal totals on both parities. So |$\Delta_h$| ≤ N $n^{-A'}$ by a global test. Also Δ₁+Δ₂ = 0, because the whole board balances. In particular a coupled pair of red holes may lie in different halves but contributes both roles at the same target $(n-1)/n$ across the whole board. There are at least cN red rungs with exit on board p in half 1. Each has its entry on the same board in half 2.
Change t at *both ends* of each by the same amount, O($n^{-A'}$), so that Δ₁ becomes 0. Then Δ₂ is 0 as well. Here the chosen power A' and the thinning accuracy can exceed A by the transport cost plus spare powers. This use of a volume-scale tolerance is justified by the linear supply of **marked** rungs. Later [signed errors](#appendix-b-signed-error-estimates) instead use the count of nonmark rungs. Now transport within each half-board. ∎

#### The walk on red blocks

Let W go from block i along a contact from its exit to an entry, with probability c/t, and so to a new block. Its stationary law π is proportional to t. W and its reversal have entries O(1/n), move the position by at most two, and have uniformly bounded column sums. As in Network (1), l actual steps have point probabilities at most $\eta_l=C_l(\log n/n)^{l/2}$. Let J = (I+W)/2.

The *class* of a block is the parity of its exit. Marks keep the class. Only entering a hole changes it. Let U be the functions constant on classes.

**Lemma 2.** $\|f\|^2-\|Jf\|^2\ge g\|f-\operatorname{proj}_U f\|^2$ in L²(π), with g ≥ $n^{-O(b)}$ in the ordinary regime, g ≥ $n^{-O(1)}$ in the rare one.

*Proof.* By Jensen the left side is at least a quarter of the energy of W at f. On board p let the value at an exit or an entry be f of its block. The Poincaré inequality of the board bounds the variance over the board, in particular over all blocks of class p. In the rare regime the two half-boards of p share the linearly many red rungs, once as exit and once as entry, so their means differ in square by at most polynomially many times the energy. ∎

**Lemma 3 (pointwise bounds).** Choose T ≫ n²/g, polynomial with exponent depending on b only in the ordinary case and absolute in the rare case, and a larger than the exponent of T plus 10. For each n one of the following holds, for T ≤ t ≤ 3T (with T replaced by a larger polynomial in case (i)).

- (i) $|H|\ge N n^{-a}$. Then $J^t(i,j)=(1+o(1))\pi(j)$.
- (ii) $|H|< N n^{-a}$. Then $J^t(i,j)\le C\pi(j)$ always. All but o(N) of the marked red blocks are *good*, and each start i has a class κ(i) with $J^{3T}(i,j)\ge\pi(j)/2$ for all good marks j of class κ(i). For good i, κ(i) is its own class.

*Proof.* (i) Entries on board p of parity 1−p include red holes, which belong to class 1−p. There are at least cN $n^{-a}$ of them. The two class means are both compared with f on these holes, so their squared difference is at most $n^{O(b)+a}$ times the energy. This gives a full gap.

(ii) Holes have stationary mass O($n^{-a}$). Let s be the unit mean-zero function in U. Every two-plane of mean-zero functions contains a unit vector orthogonal to s, so J contracts its area by at least √(1−g). Hence the product of the two largest singular values of $J^t$ on mean-zero functions is at most $(1-g)^{t/2}$, and the second is at most $(1-g)^{t/4}$ ≤ exp(−n²/5).
So $J^t(i,j)/\pi(j)=1+\sigma u(i)v(j)+o(1)$ uniformly, with u, v unit mean-zero. By stationarity $\langle s,J^t s\rangle\ge 1-O(t n^{-a})=1-o(1)$. So σ → 1, and u, v are within o(1) of s in norm, with a common choice of sign. The left side is nonnegative and v takes values near both signs of s, so u is bounded and so is v. This gives the upper bound.
Both classes have stationary mass bounded below by the red mark orientation test. Thus the two values of s have opposite signs with magnitudes bounded away from zero, and the typical values used in the nonnegativity argument have this property uniformly. At time 3T call j good if both u(j) and v(j) differ from s(j) by less than half the smaller magnitude. The exceptional set is o(N). Take κ(i) to be the class whose s value has the sign of u(i), choosing the positive class at zero. Then u(i)v(j) ≥ 0 for good j of that class. ∎

In the rare regime $|H|\le r<N n^{-K_*}$ with $K_*>a$, so case (ii) always applies.

#### Port proposals and root access

Let s be the separation and P the port exponent, both from [the construction of the systems](#the-systems-theorem-a), and ζ = $n^{-2P}$. After the colours, propose each red mark independently with probability ζ. Delete proposals with another within distance s.

*Walk.* From a departure slot choose a uniform blue neighbour along a contact, then pass to the other slot of its block. Fix the arrival slot consistently at a blue hole and depart from its twin. This has cap C/n and bounded column sums, since the passage is injective. After the desired number of steps, if fewer than half of the neighbours of the present vertex are covered, step to a uniform blue hole y. The other slot at y departs from the same vertex, and all neighbours of a hole are covered, by maximality. Finally step to a uniform red marked entry. The last two steps exist by the colour tests.

*Tests.* For every start slot and every number of blue steps from u to 2u, the probability of ending at a surviving proposal is at most 2ζ, and at least ζ/2 also when only block-simple walks are counted. The mean is (1−o(1))ζ since a conflict costs O($n^{s+3}$ζ), nonsimplicity $O_u(1/n)$. One proposal bit changes it by at most $n^{s+3}\eta_u$, and all changes sum to at most $n^{s+3}$.
By McDiarmid's inequality failure is at most exp(−n²) for u large in terms of P and s, and a union bound applies.

*Avoiding X.* Use 2u steps. Exempt just the initial occurrence, adding its block to the exclusions thereafter. A hit of X in the first u steps has probability $O_u(n^{\theta-1})$. Conditioning up to the first hit, success has probability at most 2ζ by the upper test for the remaining length. A later hit, or ending at a port of X, costs $O_u(n^\theta\eta_u)$ = o(ζ). So a block-simple walk off X remains, of length at most q = 2u+2. Its inner blocks are blue, hence outside Z.

*Rare regime.* Use only contacts inside halves throughout, and count neighbours inside the half. A vertex loses one neighbour, so nothing changes. ∎

For $\theta=.95$, as needed by Network, greedily take $\lfloor n^{.9}\rfloor$ routes per start, adding all previously used internal blocks and targets to X. This costs $O(qn^{.9})=o(n^{.95})$ exclusions. They are disjoint after their start.

#### The systems (Theorem A)

**The switch network.** A *switch* is a square with no mark among its sides, whose two corners of one parity are exits and the other two entries, on four distinct red blocks. Its two perfect matchings send the two incoming strands to the two outgoing blocks in either order. For k a power of two let B(2) be one switch, and let B(k) be k/2 input switches, two copies of B(k/2) and k/2 output switches.
As in Network Lemma 1, 2-colouring the cycles of the multigraph of input and output pairs shows that every permutation is realized. *In every setting each switch is used by exactly two strands.* The order of the stages prevents closed strands. There are k log₂k − k/2 switches.

**Choosing the groups.** Let k be the largest power of two below N $n^{-P}$. By concentration there are at most 2Nζ = o(k) proposals. All surviving ones become starts. In case (i) there is one system. In case (ii) there is one per class, and a proposal joins the system of κ. In case (ii) choose also the link on blocks separated from all surviving proposals, using a contact between entries of two good marks, of opposite entry parity, hence of different classes. There are Ω(N) disjoint candidates, as holes are rare and a random contact is of this kind with positive probability.
Pad starts and choose ends on red marks, and choose switches. In case (ii) require these marks and all four blocks of each switch to be good and of the system’s class. The start port of a marked block is its entry, its exit launches a connector. An end block receives a connector at its entry and exposes its exit as an end port. A switch input block receives at its entry and uses its exit on the square. A switch output block receives on the square and launches a connector from its exit. A uniform square has a marked side with probability O(1/n). In case (ii) it meets a hole with probability o(1), so there are Ω(N) disjoint candidates with four marks. In case (i) holes may be corners. In a square with no marked side its four corners have distinct blocks. The required orientations have uniformly positive joint probability since the mark choices are independent and any shared hole colour is required to be red at both occurrences. To get disjoint candidates, each square meets $O(n^2)$ others and a positive fraction of order $N n^2$ qualify before colouring. Take a disjoint sublist first and apply the global test, as for the link. In case (ii) discard the $o(N)$ candidates involving bad marked blocks. In a rare half use internal squares and internal link contacts.
Choose greedily so that groups (single terminals, the two link starts, the four blocks of a switch) have mutual distance at least s. There are O(nk) groups, each excluding $n^{s+O(1)}$ positions, so P > s+5 suffices.

**Connectors.** Apply [Network Lemma 4](#lemma-4-independent-connectors) once to all systems. Protect every chosen group, including all switch blocks and both link starts. Represent a red block by its exit. The groups have diameter at most 10, and the finitely many channels at each group give bounded multiplicity. A connector runs from a start or switch output i to a switch input or end j of a different group, each such endpoint used once. The target is good of class $\kappa(i)$ in case (ii), even for a proposed start outside the good set. In case (i) no restriction is needed.

Use W and its stationary reversal. Both change at most two coordinates of the representative, have the cap and dispersion of [the walk on red blocks](#the-walk-on-red-blocks) and have bounded column sums of every power by comparability of $\pi$ to uniform. For an independent lazy bridge from i to j of length $3T$, the likelihood ratio on a prefix of length $b\le 2T$ ending at x is

$$
\frac{J^{3T-b}(x,j)}{J^{3T}(i,j)}=O(1)
$$

by Lemma 3. Reversing a stationary path conditional on its ends gives the reversed bridge, with the same move indicators. Its ratio bound follows from $(J^*)^u(y,x)=\pi(x)J^u(x,y)/\pi(y)$ and the same upper bounds and specified endpoint lower bound. No reversibility of W is used.

Take $L=R_0+1$ for the possible displacement from a representative to the other block slot, choose l with $T^2 n^{2R_0+8}\eta_l\le1$ and then $s>10l+10L+100$, before P. The lemma gives disjoint simple paths of blocks, avoiding all protected blocks except their ends and meeting every physical $R_0$-ball in $O(1)$ blocks. Each directed step gives the nonmark contact from the exit to the next entry. Take Z to be the group and connector blocks. Every switch channel and connector is used in every setting, so this set is fixed. ∎

**Rare regime, sparsity near R.** Switches, link and connectors all use contacts inside halves by construction. Let D, J be given. Take l also with $T\eta_l$ ≤ $n^{-J-D-10}$.

- *Interiors:* the expected number of visits within D of R is at most 2r $n^{D+1}$·O($T\eta_l$). Conditioning on avoiding the bad events multiplies the probability of a one-bridge event by at most $\prod_F(1-x_F)^{-1}$ = 1+o(1) over the events F at that bridge. So the bound survives.
- *Proposals:* the expected number within D+2l+20 of R is at most r $n^{D+2l+22}$ ζ, which is at most r $n^{-J-5}$ for P large. Each has $O_l(1)$ near positions.
- *All other groups:* choose them farther than D+2l+20 from R, which excludes only o(N) positions.

Markov's inequality gives the claim. It is meaningful because r ≥ $2^{n/2}$. ∎

#### Merging (Theorem C)

Here ports are the exposed slots of the start and end blocks, counted just once on the boundary. When suppressing the strands, include all contacts inside them in the occupied set and leave the link fixed. Slots balance since each occupied contact removes one slot of each parity. Suppress the strands to single edges. Suppose a circuit C contains a port, and another circuit C' uses a strand a–b of a system that also has a strand c–d on C. Give the two starts each other's ends. The two circuits are cut once each and joined crosswise, so they become one, for *any* orientation. All of Z stays covered.
With one system take any C through a port. With two take C through the link. It uses strands of both systems, so a suitable strand always exists, and the link stays on C. Repeat. A circuit is simple in the cube, since a repeated edge would need two adjacent holes. ∎

## 5. Installation on the physical cube

Install the bank. The working graph means the whole graph in the ordinary regime and the two separate halves for internal operations in the rare regime. Physical prices and forests may still use nonmark rungs. Remove the **slots** consumed in default paths, including systems and link. Each removed slot has one internal contact to another removed slot. Passages along marks do not count as contacts. The physical exterior consists of whole blocks plus the remaining single ports, so b there is the old demand at each surviving vertex. A port has no active block mate and retains its original mark exclusion. Treat it as a stop, never a traversable mark. In particular when using A0, one must first remove all port incidences from W.

Write $k_{\rm phys}$ for an upper bound on the **exponent of flow cost** in [Tools](#3-selection-and-transport-tools), on both the exterior and its clean version omitting the ports. Choose this using just the direction regime. In the rare regime fix $J_0>2k_{\rm phys}+40$, then require bank proximity at distance 10 with exponent $J_0+5$, and choose $R_0$ as below, before any root length. Nominate the rungs below before clearing W.

### Sparse redistribution

**Lemma.** Let X be the affected physical positions in the full cube (including deletions), with bounded occupancy in every ambient ball of radius two. In the rare case a source can be affected across the cut even though the additions below stay in its own half. Suppose the surviving positions have old margins $m_i\ge\mu>0$ and new margins $m'_i$ in $[m_i,2]$. A preliminary price table has nonnegative deficits $e_i\le m'_i$ against these new margins, supported within distance one of X. From each source allow internal nonmarks to surviving receivers outside X. Suppose at least $cn$ choices remain per source before a final exclusion costing at most $cn\mu/2$ of old neighbour margin. In particular removing $o(n)$ positions from a linear star before the final exclusion is harmless, with c reduced.

Add to each allowed incidence from i to j

$$
a_{i\to j}=e_i\,m_j\big/\sum_{u\text{ allowed from }i}m_u .
$$

Use the **initial** deficits simultaneously, adding both contributions on a doubly used edge. The denominator is at least $cn\mu/2$. Thus each edge gains $O((n\mu)^{-1})m'_i m'_j$. Each j outside X receives from boundedly many sources. Indeed a source in X is a neighbour, and any other is a common neighbour of j and a distinct point of X within distance two of j. Each such pair has at most two common neighbours. So after the additions the only errors are excesses $O((n\mu)^{-1})m_j$ outside X. No excess remains at a surviving point of X. The total excess in a ball is at most the sum of the initial deficits in its radius-one enlargement. In the two applications all such deficits come from deleting incidences of a table of total mass at most two per position, plus at most two units of demand at each affected survivor. Charging removed incidences at their affected ends bounds that sum by a constant times the X count in the radius-two enlargement. All star additions are internal and have zero signed cost. ∎

### First installation

**First sparse change.** Use the resulting fixed bank. Write p for $p^0$ of A0. Call affected every occupied site, every port and both original blocks on each additional nominated rung, including mates. Remove all meeting W and p. Restore $n^{-4}$ on surviving nonmarks touching affected sites. At affected survivors the deficit is nonnegative since b is at least one and there are only n restored entries. At every other vertex the old p per loss was at least $n^{-3}$, so it is again nonnegative. No surviving hole has a reduced single slot in this construction. Initial and subsequent installations consume whole hole blocks, and the system ports are mark ends by [Chapter 4b, Theorem A](#the-systems-theorem-a). Unpaired ports carry no W.

Apply [sparse redistribution](#sparse-redistribution) with X the affected set, $m'_i=b_i-W^{\rm surviving}_i\ge m_i$ and $\mu=n^{-.745}$. The edits occur only at X and neighbours. Exclude the listed chords, at most $L_*$ per site, and the boundedly many nearby affected receivers. A linear internal star remains with no further exclusions. The denominator is $\Omega(n^{.255})$, the excess per receiver $O(n^{-.255})m_j$, and the addition has product ratio $O(n^{-.255})$. Smooth on the **old** p restricted to unaffected internal edges. It retains a $1-o(1)$ fraction per row by product cap. Deficit sources per l-ball can be numerous, but their total mass is bounded for fixed l because each affected site costs at most its b plus the total removed table mass incident there. Enlarge the radius by two to count receivers. Apply this smoothing and then tiny transport (first balance across halves as below), to cost below $n^{-12}$ per edge. Old unaffected listed edges have only a small relative change and this tiny addition. Others on the list have restored floor plus tiny corrections. We get floor at least $n^{-5}$, listed prices $O(n^{-3})$, ratio at most $n^{-.008}$, no decreased margins on unedited sites, and only deletions from W. In particular the ratio on listed edges is $O(n^{-3+2(.745)})=O(n^{-1.51})$. The smoothing mentioned here is in [Tools](#3-selection-and-transport-tools).

**Half accounting for this change.** Define

$$
\Delta(X)=\sum_{v\in H_0}s_v b_v-\sum_{e\ {\rm crossing}}s_{e\cap H_0} X_e ,
$$

with signs row +, column −, $H_0$ one fixed half, X the *sum* of nominal concentrated and actual flexible terms. Internal changes cost exactly zero. A bank consumes internal contacts, so it preserves the signed b count, which need not itself be zero. Before exact correction the change from zero is bounded by O(1) per affected rung endpoint because all new stars and propagation are internal. Use $r n^{-J_0}$ as an upper bound on such endpoints with $J_0>2k_{\rm phys}+40$, $k_{\rm phys}$ a transport cost exponent. Spread the signed discrepancy with orientation signs over at least $r/2$ unaffected rungs. This adds $O(n^{-J_0})$ per edge and site. Then correct separately inside halves. Require $R_0>\max(4l+40,b+10)$, proximity distance 10 for affected-block expansion, and $J_0$ with slack for constants. All are fixed before root access.

For rungs of either orientation there are at least $r/3$ candidates. Each nonmark rung has an internally matched end by maximality. Its internal mate lies on a rung of opposite orientation, which can account for at most two ends. Exclude the bounded neighbourhood needed for the two blocks to be free of the bank, losing $o(r)$ by rare proximity. Select a separated sublist of size $\lceil4r n^{-K}\rceil$ of each orientation, with separation greater than $2R_0+10$ across the whole sublist, with K larger than the fixed ball costs, sparseness power and $J_0$ with slack. Greedy packing works since even a polynomial times $r n^{-K}$ is negligible for these fixed ball costs. Include both blocks of each nomination in this first update. Only bounded distance from the bank needs exclusion to guarantee that those blocks are intact. Separation at the larger radius is between nominations. If an endpoint is a hole, designate one of its two slots for the later rung. Avoidance of the later S is unnecessary.

### Installed-domain invariant

Until the terminal stage b is fixed on this exterior. The new forest is a subforest of A0. Only active marks enter the order argument. Hole independence persists, every surviving star loses boundedly many neighbours and all ball bounds pass to subgraphs. There is no maximality requirement on the punctured graph. Nominated rungs have both original blocks wholly outside the bank with no meeting concentrated contact. These blocks remain clear under all later support deletions. Global signed totals balance. In the rare regime measure $\Delta$ with b restricted to the current domain, including ports, and X counting exactly the current nominal concentrated amount plus the current **actual** flexible amount. Consequently a signed error estimate never requires summing arbitrary vertex errors over a half.

## 6. A1, paid grid on the installed board

**Fix once, before inflation.** Choose a power of two $100n^{.39}\le k_1<200n^{.39}$, $k=k_1/128$, $L=\lceil n^{.79}\rceil$,

$$
\tau=2^{-\lfloor .76\log_2 n\rfloor},\quad d_0=1-\tau,\quad
 \alpha=2/(k-1)^2,\quad d=(1-\alpha)d_0 .
$$

Thus $n^{-.76}\le\tau<2n^{-.76}$, $\alpha=o(\tau)$ and $L\tau\ge n^{.03}$. The letter L will also denote a flexible table when subscripted.

**A1.** On the domain of Chapter 5 produce normalized physical counts T of denominator k on the ordered forest, polynomial diameter, covered counts at most k (zero at ports), hole counts at most $k+1$. All strictly downward marks (column to row) have at least one empty end. Saturated normalized degrees are $O(n^{-.009})$. No saturated–saturated or saturated–hole contact occurs. At each unsaturated position there are at most $n^{.003}$ hole and saturated neighbours combined on the support. Every covered contact of final mass above .85 had original mass above .70. There is a price table on **all** surviving nonmarks with floor $n^{-40}$, ratio $\le n^{-.001}$ to products of $m=b-d\deg T$, ratio $O(n^{-1.51})$ on listed chords, paying m to arbitrary fixed inverse-power relative precision. In the rare case simultaneously $|\Delta(dT+\text{price})|\le r n^{-A}$ for any fixed A. This statement will be used before sampling layers.

### Ordinary passes

With common retention c, the demand at a site is b minus c times the current normalized degree. To start a grid pass round down to a sufficiently fine dyadic mesh and add the difference times c to the price. Take the initial mesh smaller than $n^{-A-100}$ for the current target accuracy and increase accuracy by fixed powers before any later loss. At mesh t pair odd incidences at each vertex leaving at most one unpaired. Alternate addition and subtraction of t along each resulting trail or even circuit with a fresh independent fair sign. Divide the now even counts by two. An endpoint degree changes by $\pm t$ only if odd in mesh units. Every individual count and total degree therefore ends between the two nearest grid values of the **truncated** input. In particular there is no gain beyond the ceiling of the untruncated input. The final degree is at least the original normalized degree minus one target unit and the total initial truncation at that vertex. A full degree split as $1/3,2/3$ shows why the untruncated floor need not survive. The sum after binary truncation at mesh h is $1-h$ and always rounding the changing degree down leaves it one final unit short. No positive type is created. At a changing endpoint the margin multiplier is $1\pm ct/m$ in $[0,2]$ by parity and $b\ge\deg$, with new margin at least $1-c$. Ends on opposite shores on the same trail have agreeing changes. Use [bounded-list thinning](#3-selection-and-transport-tools) with these multipliers and raw factors $r_i r_j/\mathbb E[r_i r_j]$ (here r denotes multipliers). Each shared denominator is between one and two. Positive margins are always at least $\tau$ and all multipliers have inverse-power lower bounds. Product ratios therefore increase by at most $1+o(1)$ over logarithmically many steps, apart from arbitrarily tiny additive mesh terms. Only trail endpoints enter multiplier lists. With one dummy per crossing and private dummies, a seed occurs on at most two lists. Use for instance $\sigma=.0005$ in thinning by the product cap and the actual sums close to their targets. Apply to each grid step and early matching step with its own fresh bits. Error carried from previous steps is multiplicative on relative margin error. See [Parameters](#appendix-a-choice-of-constants-and-quantitative-margins) for floors.

### Diameter and grid

Inflate the installed W for the retention d and one much smaller independent early erasure rate $\epsilon=2^{-\lceil3\log_2 n\rceil}$ for a matching of physical types to be chosen **after** the first grid. No prior knowledge of that matching is needed. Inflate uniformly by $1/(d(1-\epsilon))$. Covered degrees remain below one since $n^{-.745}\gg\tau$. Hole excess is at most $n^{-.40}+O(\tau)<1/k_1$ eventually. Round the uniformly inflated grid by ordinary odd trails after initial rounding down at negligible mesh and adding differences to the flexible table, keeping both retention factors. Stand at denominator $k_1$. Resolve only the specified erasures as below. Regrid after this at $k_1$ under the factor d alone by multiplying types not in the matching by $1-\epsilon$, and doing ordinary fine rounding down and halving. This does not permit a new type. Degree and contact rounding stay between the two nearest grid points relative to each truncated input. Thus the counts at holes are at most $k_1+1$ throughout the two coarse boundaries, and all saturated degrees are $O(n^{-.01})$ in normalized units. We can take $\rho=n^{-.009}$.

To bound tree diameters choose a matching of edge types meeting every simple length $n^{10}$ path in at least $n^6$ places on the $k_1$ forest. For example propose each type independently with probability $n^{-2}$ and keep isolated proposals. Positions spaced by five steps along a simple path have disjoint proposal tests in a forest, each with success at least $1/(2n^2)$. Chernoff and a union bound over at most $2^{2n}$ pairs of endpoints give the matching. Expose its erasures by the ordinary fair bisections of the erasure **amount**. For total weight w after multiplying by d and initial erased amount $z=\epsilon w$, the current nominal edge is $w-z$. Send z to zero or $2z$ until resolved. Both endpoint margins change by the same $\pm z$, with current margins at least $\tau+z$. Indeed even if the matching type is restored to w the total retained incidence is at most d at a covered end or $d(1+1/k_1)$ at a hole. At the end of this exposure each selected type has either zero or its full normalized count with retention d, while every other type still has retention $d(1-\epsilon)$. Thus the stated rescaling of the latter preserves every nominal contribution before regridding. Thus the ordinary payment step applies. Under unrestricted fresh signs the next nominal amount has its old mean on every unresolved edge, with agreeing endpoint increments.

Write $\mathcal M$ for this matching of types and $m=\lceil3\log_2 n\rceil$. In each of m stages independently for each unresolved $e\in\mathcal M$ choose the fair bisection of $z_e$. Freeze 0 and $w_e$ when reached. Starting at $2^{-m}w_e$ gives $z_e\in\{0,w_e\}$ at the end. For each of the above paths P the free-continuation probability of no complete erasure is

$$
F_P(t)=\prod_{e\in P\cap\mathcal M}(1-z_e(t)/w_e).
$$

Indeed each erasure amount is a martingale with terminal values 0 and $w_e$, and distinct edges have independent continuations. Initially $F_P(0)\le(1-\epsilon)^{n^6}\le\exp(-n^3/2)$.

Use [sequential Markov](#sequential-exposure) with $a_t=n^2$. At a fixed prefix each path contributes one certificate of expectation at most $e^{-n^2}$ reading at most $n^{10}$ current bits plus the event name. At any bit even the sum over all paths is at most $2^{2n}e^{-n^2}$. The ordinary local payment and signed batch tests at this same stage have stretched-exponentially small tails and polynomial read and reverse counts. Give those bad events their indicator certificates. For S bounding all current list sizes including event names, polynomial for the fixed precisions, the total charge per index is below $1/(16S)$. Select one outcome with all tests satisfied and continue. Finally

$$
F_P(m)\le \exp(-n^3/2+m n^2)<1 .
$$

This indicator vanishes for every P. Later changes introduce no new physical type. The surviving physical forest has diameter below $n^{10}$, and splitting off extra leaves at holes adds at most two to component diameters.

All ordinary steps cost only $1+o(1)$ on product ratios, and polynomial floors by the logarithmic number of steps, positive margin at least $1-d$, and telescoping. Arbitrarily fine accuracy at input and in the steps allows truncation of the fine dyadic grids without affecting these estimates because extra bisections below the reserved margin cost bounded common denominator product by the ordinary estimate.

### Applying the gate exposure

Take $\rho=n^{-.009}$ here, independent of the earlier dilution symbol. Apply [6a](#6a-projection-law-and-centered-separation) and [6b](#6b-edge-recovery-positivity-and-simultaneous-tests) at $k_1$ with fresh signs only for strictly downward marks with both ends of positive degree. Positive types preserve level, so each component lies within one level and within that level each designated pair contributes at most one position.

Use the polynomial occupation formulas of [Chapter 6a](#6a-projection-law-and-centered-separation) without clipping initially. Here $m_i=b_i-d x_i$ is the **nominal** pre-gate margin, with $x_i$ the recombined degree. Write $w_i=\sum_j L_{ij}$ for actual incoming price sums. Form the physical multipliers $r_i=(b_i-d x'_i)/m_i$ at the new degrees. At a split hole sum its main and extra degrees. They have mean one and bounded $L^2$ norm. Up to a remainder of norm $O(\sqrt\rho)$ at every position they have the form

$$
1+\sum_g a_{ig}s_g .
$$

Take zero linear approximation at the gates themselves, since their entire movement has norm $O(\rho)$ and initial margin near one. At other positions divide the linear response by the initial margin with factor $-d$. The covariance formula can be computed in the original virtual representation, undoing pendants by the affine complement of their leaf indicator. Their inclusion probabilities are the same as for the original selectors, since a row vacancy becomes occupation of a column leaf, and conversely a column occupancy becomes vacancy of a row leaf. In particular the absolute covariance is $|K_{ig}|^2$ for different indices with this identification. We get

$$
\sum_g |a_{ig}|=O(1),\qquad
 \sum_i m_i |a_{ig}|=O(\rho).
$$

These follow from the projection off-diagonal squared sums and the fact that vacancies for both virtual positions add at a split hole. Contributions at physical i from a gate of the opposite physical shore have $|a_{ig}|=O(\rho)$. For a row i and column g use $|K_{ig}|^2\le(1-x_i)x_g$ and for the reverse use $I-K$. A single sign can have large coefficient at only one end of a legal contact. In the same level the two payment positions have opposite shores. In different levels a gate linking them has the row gate in the lower level and column gate in the higher one, whereas the legal edge has its row in the higher level. Consequently $c_{ij}=1+O(\sqrt\rho)$ on all legal payments, using the coefficient sums and Cauchy. The two signed positions per sign cost only a constant in these estimates.

For (P) in [Chapter 6c](#6c-centered-payment-for-polynomial-changes), the projected linear absolute derivatives at a row of P have bounded total mass and maximum $O(\rho)$ by the two sums and the old product ratio. The remainder costs $O(\sqrt\rho)$ in the derivative square norm at each vertex by fixed degree. Thus (P) holds for some fixed positive exponent. Apply [6c](#6c-centered-payment-for-polynomial-changes) taking its m equal to w and $P_{ij}=L_{ij}/w_i$, retaining nominal multipliers. Since $w_i/m_i$ is one up to arbitrary inverse powers and the incoming ratio is at most $(1+o(1))n^{-.008}$, $P_{ij}\le n^{-.006}w_j$. For (P) take exponent $b=.003$, independently of the exponent .009 in the definition of $\rho$, since the linear derivative average has squared norm $O(\rho)$ and the remainder costs $O(\sqrt\rho)$. Take the Taylor accuracy far beyond any desired payment precision. Clipping as in [6b](#6b-edge-recovery-positivity-and-simultaneous-tests) restores a fractional matching on the virtual forest, in particular actual margins at least $1-d$, changes each nominal target by negligible absolute error, and therefore also leaves the uncorrected polynomial multipliers positive on the tests. In detail write $\tilde x_i$ for the clipped degree, $\eta_i$ for the physical sign, $f_i$ for the final relative deficit of 6c, and Y for its price. Then $m_i r_i=b_i-d x'_i\ge\tau/2$ and

$$
\frac{\sum_jY_{ij}}{b_i-d\tilde x_i}
 =\frac{w_i}{m_i}(1-\eta_i f_i)\frac{b_i-dx'_i}{b_i-d\tilde x_i}.
$$

The last factor loses only polynomial valency and inverse-margin factors on the clipping error. Leave Y unchanged. Its product ratio grows by $1+o(1)$, and the lower floor persists up to fixed powers. In the rare case all polynomial crossing outputs, including actual contact amounts up to negligible clipping, can keep signed errors within arbitrarily high precision per crossing on average by the batch conclusion of [Chapter 6c](#6c-centered-payment-for-polynomial-changes). This refers only to the present exposure.

To see the multiplier bound at split holes, sum the two occupation changes **before** dividing by the physical margin. The projection off-diagonal squared sums at both virtual positions total at most the sum of their vacancies, at most the physical margin. For a high-weight covered type of old weight at most .71, its new weight cannot exceed .80 for large n. For weight at most .01 use the factor 32 from the cut formula, and otherwise use the uniform $o(1)$ change on $[.01,.71]$. This yields the .85 to .70 implication after the other grid gains $O(1/k+\tau)$. Saturated degrees after clipping remain $O(\rho)$ by the pendant bound. The extra leaf has degree at most $32/k_1$ plus negligible error. Recombine physical types.

### Prune jointly, then finish

At each unsaturated covered v order its contacts to holes and saturated ends together by decreasing **retained** mass. With current margin m and S the remaining retained tail sum, stop at the first entry at most $n^{-.002}(m_v+S)/3$, and transfer this whole tail into the flexible price. Each preceding retention decreases $m_v+S$ by a factor at most $1-n^{-.002}/3$, from at most one to at least $\tau$. Thus at most $O(n^{.002}\log n)$ stay. The other endpoint has margin at least $1-o(1)$, so each transferred amount plus previous payment (ratio $\le n^{-.006}\le n^{-.002}/2$) fits the new product bound $n^{-.002}$. The sets of edges so treated are disjoint. Every transferred edge has a hole or saturated end, so no unsaturated-to-unsaturated price changes here. No listed price increases in this pruning since both ends on the list are unsaturated and the total table does not change. The margin b minus retained degree increases by exactly the amount transferred. Round under d to k. The hole excess before the pass is less than $1/k$ by the factor 128. All product losses after pruning multiply to $1+o(1)$ apart from negligible mesh costs, hence the final ratio fits $n^{-.001}$. Before pruning the analogous bound from $n^{-.008}$ fits $n^{-.006}$. Formally stop at the first proposed failure of the slack ratio and apply the product of losses up to that step. The listed ratio survives throughout. No all-covered circuit can occur in one layer (property E). It would have to traverse an unsaturated mark since no contacts join saturated ends. Thus its level sum would include a strict rise and hence a strictly downward mark, whose traversal is impossible. Equal-level saturated marks remain permitted.

**Signed comparison through A1.** Center every raw crossing price on the unrestricted signs at that round, before imposing tests. Use [bounded-list thinning](#3-selection-and-transport-tools) with a shared dummy variable at the ends of each crossing to exclude it from correction (use its usual normalized endpoint product on these incidences). The normalization on a genuinely shared sign is at least one by agreement across shores. Alternating trails can be very long early. Group the signed concentrated increments by trail. Each changing trail meeting the cut costs at most two endpoint changes by internal cancellation, so there are at most r bounded centered terms. In an ordinary pass a sign enters only boundedly many raw crossing prices via changing degrees. Partition lists into polynomial batches of size between $n^B$ and $2n^B$ for sufficiently large fixed B, padding with deterministic zeros up to r items if needed. Bounded differences gives stretched exponential tails to any prescribed inverse-power average precision by increasing B. Each sign is in polynomially many tests. Use the total-charge test above for the long paths. Dyadic truncation transferring the difference to p has zero signed cost. During the early matching exposure each changing crossing has its own sign and only a bounded number of crossing prices can involve that sign. At polynomial stages require the absolute coefficient and centering conclusions of [6a](#6a-projection-law-and-centered-separation), [6b](#6b-edge-recovery-positivity-and-simultaneous-tests) and [6c](#6c-centered-payment-for-polynomial-changes). For a batch of size M the unscaled sum has variance $O(M n^C)$ by the sign variance inequality, since total absolute influence is at most $Mn^{O(1)}$ and maximum influence polynomial independent of M. Choose M a large enough power for fixed-degree moments, then apply the indicated monomial certificates to the averages together with the other tests. Clipping to arbitrarily high accuracy contributes a controllable error per crossing. Require $|\Delta|\le r n^{-A}$ for each desired A, prepaying extra powers for all $O(\log n)$ rounds. No conditional mean after tests is used. Choose tolerances before determining batch sizes. The reverse coefficient bound per sign is independent of batch size for disjoint batches, since it already sums over the full list. Impose all tests involving the same round together. This completes A1. ∎

## 6a. Projection law and centered separation

### Projection law

Fix a finite bipartite forest and a fractional matching x on it, writing $x_i$ for vertex degrees. Index the two shores as rows R and columns C. A matching gives a set B of size $|R|$ consisting of the uncovered rows and the covered columns. Such a set has at most one matching, since two would differ by alternating cycles. There is an orthogonal projection K on positions with the following law on B. The probabilities are $\det K[B]$, with zero probability on unattainable sets, and the individual inclusion probabilities are $1-x_i$ on rows and $x_i$ on columns.

Indeed x is in the convex hull of matchings by ordinary bipartite integrality. For a point of the relative interior take a maximum-entropy distribution with that mean, positive on all matchings. A positive feasible distribution exists by extrapolating x a little away from the uniform barycentre within the polytope and mixing back with the uniform distribution, and an entropy maximum cannot have zeros by interpolation with it. Lagrange multipliers on the affine constraints give probabilities proportional to products of positive edge weights. Use the rectangular matrix $[I\ A]$ with entries of A the square roots of those weights on the forest, zero otherwise. Each full minor has at most one permutation term by uniqueness, and its square is the desired unnormalized probability. Orthonormalize the rows, taking K the projection onto their span. Cauchy–Binet gives normalization and, by inserting indeterminates as column weights, the inclusion formula $\Pr(S\subset B)=\det K[S]$ for every S. For instance expand $\det(I+U\operatorname{diag}(t)U^*)$ with U the row-orthonormal matrix, once by minors in t, once by weighting each B by $\prod_{i\in B}(1+t_i)$. For boundary x approximate it by $(1-\delta)x+\delta\bar x$, with $\bar x$ the uniform barycentre of all matching vectors on this fixed forest and $\delta\downarrow0$. These points are in the relative interior. The symmetric idempotents of trace $|R|$ are closed and bounded in this fixed finite matrix space, so take a convergent subsequence. The projection equations, rank by trace, all matching means and zero probabilities of impossible sets pass to the limit. Use block diagonal projections on separate trees. The same law on complementary sets holds with $I-K$, by expansion of the exclusion probability.

### Input and output

On the [exterior of Chapter 5](#5-installation-on-the-physical-cube), use the physical forest obtained after the first grid, matching erasure and regridding in [Chapter 6](#diameter-and-grid). At this stage each component has polynomial diameter. Counts at denominator k (locally k denotes the initial $k_1$) polynomial in n, ordinary positions at most k, active holes $k+1$. At each active hole move one incident copy to a separate extra leaf of the same shore, on the same covered neighbour, subtracting one copy from the original type. This preserves the forest. Normalize by k. Write x for the resulting fractional matching. The designated gates are **only** the strictly downward marks with both positions live, of x-degree at most $\rho=n^{-b}$ for fixed $b>0$. Thus no two members of a pair lie in the same level. No prescribed edge is a contact.

Use one independent fair sign per pair. For arbitrarily large fixed A there are polynomials in the signs of bounded degree depending on A, one per old contact, with the following properties.

* Their means are exactly x. Incident sums are the corresponding occupation polynomials. Away from tests failing with probability $\exp(-n^\delta)$ individually, clipping by $O(n^{-A})$ per entry gives a virtual fractional matching supported on a subset of the original virtual contacts with at least one end of every gate empty. Each edge and its vacancy increase by at most a constant factor up to this additive tolerance. For edges of weight bounded away from both zero and one the absolute change is $o(1)$. The same factor bound holds on vertex occupations and vacancies. Recombine the main and extra parts at each physical hole only after clipping. The excess there stays $O(1/k)$, and the physical result need not itself be a fractional matching with unit bounds at holes.
* For every **nongate** position i, the occupation polynomial has linear part

$$
\sum_g {s_g\over1-p_g}\operatorname{Cov}(I_i,I_g),
$$

where g runs over gate positions, $I$ denotes occupation in the initial matching law, $p_g=x_g$, and the signed choices $s_g$ are opposite at the two ends. The remaining nonconstant terms have $L^2$ norm $O(\sqrt\rho\,x_i(1-x_i))$. Here and throughout linear part means the first homogeneous term *before* reducing by $s_g^2=1$. Gate positions have total change of $L^2$ norm $O(\rho)$.
* Each scalar output or scalar test quantity has a polynomial bound on the absolute sum of its monomial coefficients. Summing over them, the absolute mass of terms involving a fixed sign is also polynomial. The tests are thresholds with inverse-polynomial gaps between acceptance and failure. This suffices for [the certificate lemma](#3-selection-and-transport-tools). One estimates by sampling terms proportionally to absolute weight, with polynomially many samples for error probability $\exp(-n^3)$. For an individual draw bound the probability of reading a specified sign **and rejecting** by the probability of that read times a stretched exponential bound. See [the joint argument](#6b-edge-recovery-positivity-and-simultaneous-tests) for this product estimate. Separate bounds on the two probabilities would not suffice over exponentially many tests.

### Formal exposure

Use the projection K with rows uncovered and columns occupied selected, as above. Full and null positions are deterministic. Write $d_g=1$ on rows and zero on columns, $\sigma_g=1-2d_g$. Work independently in the algebra at each level, using a common formal parameter t. Signs **within** a level are independent. The simultaneous price formulas on all levels use the common underlying pair signs. Do not first reveal the opposite levels and then invoke independence. Start with the projection law and process its gates in any fixed order. At g let p be its current occupation probability, initially at time zero $p_g$. Multiply probabilities on occupation by $1+t s_g$ and on vacancy by $1-t s_g p/(1-p)$. This has total one and is centered over the fresh sign. This is a formal Taylor calculation near zero only. It is not assumed to define probabilities at t equal to one. Every nonconstant coefficient of every expectation has mean zero by successive centering.

Here are the identities used for truncation. In this description U has orthonormal columns and $K=UU^*$. The accumulated tilt reweights a selected coordinate by $1+D_g$ relative to absence. With D supported on processed gates, write $C=(D^{-1}+K_{GG})^{-1}$ on those gates, extended by zeros. G denotes the processed list. By the determinant formula the normalizing determinant is $\det(I+U^*DU)$. On untouched coordinates the new inclusion kernel is the corresponding restriction of $K-KCK$, by the inverse identity for the update $I+U^*DU$. Put

$$
\lambda_g={t s_g\sigma_g\over1-p},\qquad
 D_g^{-1}=\lambda_g^{-1}-d_g-\sigma_g p.
$$

This follows by dividing the two tilt factors, reversing them for a row. The new pivot in $D^{-1}+K_{GG}$ is $\lambda_g^{-1}$, since the current inclusion diagonal is $d_g+\sigma_g p$. Hence, with earlier values on the right,

$$
b_g=e_g-C K e_g,\qquad C\ \gets\ C+\lambda_g b_g b_g^* .
$$

For a fixed real vector u let $y_{u,g}=b_g^*u$, and $Z_{i,g}=y_{K e_i,g}$ for g before i. In particular

$$
y_{u,g}=u_g-\sum_{h<g}\lambda_h Z_{g,h}y_{u,h},\qquad
 p=p_g-\sigma_g\sum_{h<g}\lambda_h Z_{g,h}^2. \tag{1}
$$

Everything on the right of the update except the factor $s_g$ is predictable. No prefix depletes the constant $1-p_g$ in formal division.

### Norm estimates

Superscript [j] denotes a Taylor coefficient. All statements here are bounds on $L^2$ norms of Euclidean lengths, for fixed j, with constants depending only on j. Each coefficient has sign degree at most j. Products use the elementary fixed-degree Rademacher moment inequality $\|f\|_q\le(q-1)^{j/2}\|f\|_2$ for even integers $q\ge2$, proved below. A fixed smaller moment is bounded by the next even one when needed. For vectors use Minkowski on the sum of squares. This also gives the stated exponential tails with an arbitrarily small fixed power loss in n.

For the even moments needed here one can see this directly. For $q=2r$ the two-point average of $|a\pm b|^{2r}$ is bounded by $(a^2+(2r-1)b^2)^r$ since $\binom{2r}{2i}\le\binom ri(2r-1)^i$. With $f=a+s b$ on separating one sign, Minkowski gives $\|f\|_{2r}^2\le\|a\|_{2r}^2+(2r-1)\|b\|_{2r}^2$. Reduce powers by $s^2=1$ first. Induct on the sign count with b of degree one lower, using $\|a\|_2^2+\|b\|_2^2=\|f\|_2^2$ and treating constants directly.

For fixed u and $m(u)=\|u|_G\|$ on the entire gate list of that level, the estimates are

$$
\begin{gathered}
\|y_u^{[j]}\|_{L^2(\ell^2)}\le C_j m(u)\rho^{j/2}, \\
 \|b_g^{[j]}\|_{L^2(\ell^2)}\le C_j\rho^{j/2}, \\
 \|C^{[j]}u\|_{L^2(\ell^2)}\le C_j m(u)\rho^{(j-1)/2}\quad(j\ge1).
\end{gathered}
$$

The y estimate holds also restricted to any initial interval with m restricted accordingly. In particular for $Z_{g,<g}$ the m factor is at most $\sqrt{p_g(1-p_g)}$ by the off-diagonal squared row sum of the projection. The coefficient $p^{[j]}$ in (1) has norm $O_j(p_g\rho^{(j-1)/2})$ for $j\ge1$, and $\lambda_g^{[a]}$ has norm $O_a(\rho^{(a-1)/2})$ for $a\ge1$.

For details, start with $y_u^{[0]}=u|_G$, $b_g^{[0]}=e_g$. In degree j the lower coefficients of p give the indicated bound on $\lambda$ by expanding the reciprocal (each positive order i in p costs at most $O_i(\rho^{i/2})$). In the y equation group by h. The summands as vectors in later g have mean zero conditional on the past, hence their squared norms add in expectation. For orders $a+c+d=j$ with $a\ge1$ the factors are $\lambda_h^{[a]},y_{u,h}^{[c]},(Z_{g,h}^{[d]})_{g>h}$. The last vector has norm at most $O_d(\rho^{(1+d)/2})$ in $L^2$. For $d=0$ use the off-diagonal projection sum. For positive d use $Z_{g,h}^{[d]}=(K b_h^{[d]})_g$ and the following sharper observation. The vector $b_h^{[d]}$ is supported on earlier gates, so contraction alone gives only $O_d(\rho^{d/2})$. One must use cancellation. Indeed

$$
(K b_h)_{g>h}=(K e_h)_{g>h}
 -\sum_{l<h}\lambda_l Z_{h,l}(K b_l)_{g>h}.
$$

This proves the sharper bound inductively by the same orthogonality in l, since $Z_{h,<h}$ starts with norm at most $\sqrt\rho$ and the last factor also starts with $\sqrt\rho$. More precisely for total positive order d split as $a+c+e=d$ with $a\ge1$. The squared estimate after summing over l is $O_d(\rho^{a-1}\rho^{1+c}\rho^{1+e})=O_d(\rho^{d+1})$ by Hölder, since restricting to gates after h only reduces the last vector norm. Thus the y calculation gains the required power. For b itself use $b_h=e_h-\sum_{l<h}\lambda_l Z_{h,l} b_l$ and for $C u$ use $\sum_h\lambda_h y_{u,h}b_h$, with the same orthogonality. In each product expectation apply Hölder at exponent six and the fixed-degree bound, summing the squared scalar y or Z norms over the pivot. The p estimate follows from (1) by triangle inequality and Cauchy on the two Z factors. All inductive right sides have lower orders on y, b and Z. This proves the estimates.

In detail put $B_h=(Kb_h)_{g>h}$ and let G be any fixed prefix. The estimate for $Z_{i,<i}^{[c]}$ is the y estimate with $u=Ke_i$ and the prefix strictly before i, so its squared norm is at most a constant times $p_i\rho^c$. For total order $a+c+e=j$ with $a\ge1$, the four squared contributions for $B_i,y_u|_G,b_i,Cu$ respectively are bounded, up to fixed constants, by

$$
\rho^{a-1}p_i\rho^c\rho^{1+e},\qquad
 \rho^{a-1}m(u)^2\rho^c\rho^{1+e},\qquad
 \rho^{a-1}p_i\rho^c\rho^e,\qquad
 \rho^{a-1}m(u)^2\rho^c\rho^e.
$$

Here $m(u)$ uses G in the two prefix formulas. The last factor is the squared bound on a restriction of $B_h^{[e]}$ in the first two cases and on $b_h^{[e]}$ in the other two. For each fixed order split, cross terms between distinct pivots vanish because the later pivot sign is fresh. Both c and e are strictly below j. Sum over order splits by triangle inequality. These are uniform moment estimates for deterministic prefixes and vectors, not tests over all vectors or all prefix-output combinations.

For nongate i the inclusion change is $-\sum_g\lambda_g y_{K e_i,g}^2$. Its degree j norm is $O_j(x_i(1-x_i)\rho^{(j-1)/2})$ by the same argument since $i\notin G$. This proves the multiplier claim including the linear covariance formula. The first term has deterministic absolute bound $x_i(1-x_i)/(1-\rho)$ by projection. At gates use the [cut argument](#6b-edge-recovery-positivity-and-simultaneous-tests) on the single virtual edge recording occupation, or the following direct calculation. After processing i, its occupation is $p(1+t s_i)$ and its covariance with later j uses the product of the two updated cross entries. Equivalently its final inclusion diagonal is

$$
(1+D_i^{-1})(1-D_i^{-1}C_{ii}).
$$

This follows from $C=D-DU(I+U^*DU)^{-1}U^*D$. In particular the forbidden occupation is negligible at t=1 after high truncation, since $D_i^{-1}$ then equals $-1$ on a forbidden column and zero on a forbidden row. Laurent terms cost at most two orders in truncation. For the size estimate one can monitor the occupation by a single edge. Extend each optional gate position by a two-edge pendant path with first mass $1-x_i$ and second mass $x_i$, requiring the old position and the new middle vertex full. This gives a bijection and the new last leaf is the gate terminal of the original shore. We use this convention throughout if needed.

Use that two-edge extension at all optional gates and the one-edge vacancy extension of [the cut argument](#6b-edge-recovery-positivity-and-simultaneous-tests) at all other optional sites. These bijections preserve the law by extending product weights with unit factors and forcing required occupied sites (or taking limits). Use the resulting projection throughout. On the new leaf the selected-set indicator agrees with the old one, including when the occupation interpretation reverses. At a gate its occupation is the terminal edge marginal. Its fixed positive order coefficients are $O_j(x_g)$ in norm by the cut formula with prefactor $x_g$, since all bilinear coefficients there are bounded. This gives the remaining gate size assertion.

Equivalently perform the extensions before any tilts by a direct relabelling of the projection. Identify each old optional coordinate with its new leaf. For a single pendant at a row, selection of the column leaf indicates original row vacancy. At a column, selection of the row leaf indicates original column occupation. With two edges the gate leaf has the original shore and original occupation. Append the newly deterministic full columns as identity coordinates and full rows as zero coordinates. The result is a permuted direct sum, giving exactly the extended law by unique extension of every matching in the support. No identification of two independently chosen limiting projections is required. The construction uses only polynomial degree and depth and input-grid means.

## 6b. Edge recovery, positivity and simultaneous tests

### One cut, two vectors

For an ordinary physical or virtual edge e with $0<x=x_e<1$, cut the tree there into S and its complement. Take S on the column endpoint's side. The selected count in S equals the number of rows of S plus the indicator that e is used. Indeed inside contacts cancel between row vacancies and occupied columns. For a projection the generating polynomial of this count is $\det(I+(z-1)K[S])$ by inclusion. Thus $K[S]$ has only one eigenvalue strictly between zero and one and it equals x. The space of K is an orthogonal sum of two fixed spaces supported separately on the two sides and one direction

$$
w=\sqrt{x}\,u+\sqrt{1-x}\,v
$$

with u,v unit vectors on S and its complement respectively. This follows by diagonalizing $U^*1_SU$. In particular the cross block is $\sqrt{x(1-x)}uv^*$. Let $z=\sqrt{1-x}\,u-\sqrt{x}\,v$ in the kernel of K. Conditioning on use of e replaces w by u, by expansion of each full minor along that last direction, since only the u part can supply the higher count. Boundary cases $x=0,1$ are constant.

For the tilt in [Chapter 6a](#6a-projection-law-and-centered-separation) the exact formal probability of e becomes x times the ratio of normalizing determinants, conditional over original. By the rank-two determinant lemma this ratio is

$$
\det(I+(uu^*-ww^*)C)
 =(\sqrt x+\sqrt{1-x}\, w^*Cz)^2+
 (1-x)(1-w^*Cw)(1+z^*Cz). \tag{2}
$$

Indeed $C=(I+DK)^{-1}D$ on the full space with zero rows outside G. This identity holds for the *already chosen* Taylor tilts, even when these were chosen adaptively using original marginals. One does not recompute those tilts for the conditional measure. For vacancy use the conditional direction v instead of u, prefactor $1-x$, interchanging the sides (reverse the sign of z). All affine incidence and degree identities hold coefficientwise.

### Approximate positivity

Use coefficients of C through some large fixed J, put t equal to one and denote the sum by $\widehat C$. For each $a=w,z$ the vector $y=\widehat C a$ has norm at most 3 except on the indicated tests. The first term is just the restricted signed diagonal with entries $\sigma_g s_g/(1-p_g)$ applied to a, and higher terms are small by [Chapter 6a](#6a-projection-law-and-centered-separation). In squared norms, bilinear forms and products of a bounded number of these coefficients we can ignore terms of high order with any specified inverse-power precision by taking J large. For example in a product of two C terms above degree J the $L^2$ norm for fixed orders i,j is $O_{i,j}(\rho^{(i+j-2)/2})$ by Hölder. The truncation at order J of (2) thus agrees to the required precision with the displayed expression using $\widehat C$.

For both a put $l=a-Ky$. On G the relation $l=D^{-1}y$ holds up to an error of arbitrarily small inverse-power Euclidean norm with the inverse diagonal evaluated from the truncated prior probabilities. Here are the estimates to justify summing errors over the whole gate set. Use

$$
D_g^{-1}={\sigma_g s_g\over t}(1-p)-d_g-\sigma_g p.
$$

The coefficient of degree i in the vector of products of prior p with $C^{[j]}a$ is estimated termwise by taking the maximum of the individual $L^4$ bounds on p coefficients and the square sum of the individual $L^4$ bounds on the vector coefficient. Thus at orders $i,j\ge1$ the product $p^{[i]}(C^{[j]}a)$ has vector norm in $L^2$ at most $O_{i,j}(\rho^{(i+j)/2})$, also with the sign factor. The order-zero and Laurent terms cost fixed shifts. All terms in the discrepancy through order $J-1$ cancel identically as formal coefficients. This proves the assertion with the required tails. In particular use

$$
\left(\sum_g\|p_g^{[i]}(C^{[j]}a)_g\|_2^2\right)^{1/2}
 \le \max_g\|p_g^{[i]}\|_4
 \left(\sum_g\|(C^{[j]}a)_g\|_4^2\right)^{1/2}.
$$

This takes the maximum of individual norms, never the norm of a maximum of exponentially many samples.

Here is the separate check for a forbidden gate g. Write $E_g=D_g^{-1}$ and substitute the prior truncated through J in its Laurent formula, leaving t formal for the comparison. This agrees with E from order $-1$ through $J-1$. For nonnegative i the coefficient costs $O_J(\rho^{i/2})$ in any fixed moment needed, and the pole coefficient is bounded. The selected marginal is $(1+E_g)(1-E_g C_{gg})$ by [6a](#6a-projection-law-and-centered-separation). Its product using the finite E and C agrees through **$J-2$**, since two poles can act on C. In this finite product all terms of order at least $J-1$ are negligible. Each C coefficient of order $j\ge1$ costs $O_J(\rho^{(j-1)/2})$ and each E coefficient of order i costs $O_J(\rho^{\max(i,0)/2})$. Use Hölder on the bounded number of factors. For comparison, orders $J-1,J$ of the true selected marginal also have small norm by the terminal-edge formula (2) or its complement, whose order j at least two costs $O_J(\rho^{(j-2)/2})$ by the bilinear expansion. Thus at one the polynomial marginal differs negligibly from the finite product. At a forbidden column the evaluated E is exactly $-1$ and at a forbidden row it is zero, so the product is respectively zero and one. Both give negligible occupation.

For example all these discrepancies and that for (2) cost $O_J(\rho^{(J-6)/2})$ or better in second norm. For $\rho=n^{-b}$ and desired error $n^{-A}$ after clipping, choose $J\ge8$ with $b(J-6)/2>A+20$, increasing A first for later losses. Take the moment order to be an even integer of order $n^\delta$ for sufficiently small fixed $\delta>0$ depending on the fixed degree and threshold slack. Markov gives stretched exponential tails, also for squared Euclidean norms. We compare finite products via their vanishing low coefficients. No analytic remainder estimate for an infinite series at one is assumed.

On the good tests every truncated prior p is $o(1)$, using [equation (1) of Chapter 6a](#formal-exposure) and the norm bounds. Therefore $D_g^{-1}$ at t=1 is either $-1$, zero, nonnegative or at most $-1$ (the kept column and row give $1-2p$ and $-2+2p$). Consequently

$$
\|l\|^2+l^*y\ge -n^{-A-5}
$$

after increasing J, since on G replacing l by $D^{-1}y$ costs negligible error and outside G the summands are squares. For $a=w$ this left side equals $1-w^*\widehat Cw$, and for $a=z$ it equals $1+z^*\widehat Cz$, by $Kw=w,Kz=0$. This proves positivity to the stated precision in (2), and the upper bound $32x$ follows since $|\widehat\alpha|,|\widehat\beta|,|\widehat\gamma|\le3$ for the three bilinear forms on w,z. Indeed the square is at most 10 and the remaining term at most 16 before the prefactor. For $x,1-x$ bounded below, both u and v have squared coordinates $O(\rho)$ at gates by the diagonal bounds on K for columns and $I-K$ for rows (use w and z). Thus the first-order bilinear forms on w,z have $L^2$ norm $O(\sqrt\rho)$ by independence. Higher terms are small as well, giving the claimed small change. Gate occupations are monitored by pendant edges as in [Chapter 6a](#6a-projection-law-and-centered-separation). At an unpaired optional position one may likewise use a pendant extension to bound both occupation and vacancy, or just use the nongate formula of [Chapter 6a](#6a-projection-law-and-centered-separation).

Discard negative entries and all contacts at the forbidden gate positions. If necessary trim incident sums above one greedily. Each violation initially costs at most the degree times the per-entry precision by the affine identities and approximate positivity of vacancies. For the latter at a nongate vertex use a pendant edge for its vacancy, attached *before* computing the projection. Adding one pendant edge of weight $1-x_i$ and making the old vertex full realizes exactly the original law on matching choices, with the new leaf of opposite shore indicating vacancy. For the statement with a separate virtual extra, do this on optional ordinary and extra positions before the test. All degrees in the formulas are then read from pendant edges. Total local clipping costs can be absorbed in any specified precision by starting with extra powers. No new powers of n occur in the final upper factors.

More explicitly, restrict to the original virtual contacts, reading optional occupations through the pendant identities. Suppose individual undershoots for edges and vacancies and absolute forbidden occupations are at most $\varepsilon$. With virtual maximum degree $\Delta=O(n)$ each positive incident amount at a forbidden site is at most $(1+\Delta)\varepsilon$ by summing the other lower bounds. Zero all forbidden incidences and negative entries. Any excess at a site is at most $(1+\Delta)\varepsilon$. Trim at each site once by decreasing entries, which never recreates an excess. Each edge pays for at most two trims and a vertex changes by $O((1+\Delta)^2\varepsilon)$. The artificial full-pendant identities need no longer hold after clipping. Recombination adds at most two errors on a physical type.

### Locality of polynomial tests

The output tests cover vector lengths tested by squares, scalar coefficient and product bounds, and truncation errors. Only fixed-degree expressions and a polynomial number of tests per position are needed. Powers lost in thresholds can be made arbitrarily small by fixed-degree moment bounds from [Chapter 6a](#6a-projection-law-and-centered-separation). The stronger smallness in the moderate range is needed only for one fixed lower cutoff. We give details of why the absolute polynomial estimates of [Chapter 6a](#6a-projection-law-and-centered-separation) hold, as the tree volume may be exponential. Take the final monitors, each gate prior at its own prefix, their finite discrepancies and the fixed local tests used below. No replication of every monitor at every prefix is needed.

1. The entrywise absolute matrix $|K|$ has polynomial operator norm. Root each tree. Across the cut at any child the off-diagonal block has rank at most one by the count identity (rank zero at constant count). Thus its absolute value has norm at most one. At a node restrict the pairs with that lowest common ancestor to the distinct child subtrees and singleton node, giving polynomially many blocks of norm at most one. Distinct nodes at a fixed depth give disjoint blocks. Sum over polynomial depth. Include the diagonal separately.
2. The absolute columns of the monitor vectors w,z, taken over all monitored edges, also form a matrix of polynomial norm. For a fixed depth the child-side vectors have disjoint support. For the other-side vectors, multiply $|K|$ by the absolute child-side unit vectors and bound the resulting columns from above in absolute majorization of the desired vectors after scaling by $1/\sqrt{x(1-x)}\le\sqrt{2k}$. Indeed equality holds on the opposite side up to this factor by the rank-one formula. Constant cut values need no vectors. Sum over depths. Include also coordinate and $K e_i$ vectors as needed.
3. For each fixed truncation order, expand with absolute coefficients, ignoring exclusions by time order. In the formula for $b_g$ the nonconstant terms are sums of chains of K entries ending at g, with scalar weights from $\lambda$ coefficients. Equivalently expand C by its rank-one recursion $C\gets C+\lambda_g(e_g-CKe_g)(e_g-CKe_g)^*$. Each C contributes a chain with its two free indices at the ends. Each positive-degree p term in $\lambda$ attaches a closed chain at that same g by [equation (1) of Chapter 6a](#formal-exposure). A chain of degree j uses only boundedly many matrix factors, by induction from lower orders. Constant denominators are bounded and the absolute diagonal weights of bounded norm may be replaced by constants. Bilinear tests close the two ends at a common monitor through its two vector factors. Squared vector lengths join the open indices by an identity. Products of scalars glue such closed walks at the common index. In particular the resulting network for a scalar is a connected union of closed walks through its output index (a monitor or gate), hence has an Euler tour. Dropping repeated-index equalities along this tour majorizes the absolute sum by a diagonal entry of a product of polynomial-norm absolute matrices. This works with the output fixed, **or** with a sign occurrence fixed and the output summed, by starting the tour there. A sign has only two possible gate positions. Each occurrence arises at a gate weight $\lambda_g$ or its explicit diagonal counterpart in $D_g^{-1}$, including when a later p term is expanded through earlier weights. Mark one occurrence, at bounded cost for fixed order, and fix that vertex of the tour. For subsequent edge or pair tests in [6c](#6c-centered-payment-for-polynomial-changes), separate scalar networks can be joined through their output incidence or bounded-radius payment kernel. More explicitly, with one index fixed each such relation has polynomially many choices in either direction. One may traverse the relation out and back, multiplying by polynomial majorants for its weights, to attach the other scalar walks. Equivalently sum from the factor containing the marked occurrence by its reverse bound, then use the polynomial lists and the other forward bounds. This avoids a free sum over unrelated outputs. This proves both polynomial bounds. Fixed-degree Taylor coefficients, including expectations used as deterministic constants, need no global evaluation on the sign input.
4. For clarity on the fractional certificates, a term sampler has polynomially many independent draws, with each draw a bounded polynomial estimator using a bounded number of signs. Conditional on the sampled monomial and its read set in **one particular draw** (independent of the input), the input still has its product law. Ignoring that draw in the estimate shifts it by less than a quarter of the gap by choosing enough samples. The other draws approximate the true value with the same exponential precision independently conditional on the input. Thus the probability of reading a particular sign in that draw **and rejecting** is bounded by the probability of reading it times an exponentially small factor. Normalize mass by padding with zero draws up to a common polynomial bound. Sum over draws and tests by item 3. Specifically pad the coefficient mass to W and use N draws of signed monomials multiplied by W. Arrange $2W/N$ below one eighth of the gap, put the rejection threshold halfway and ensure estimation error below one eighth except with probability $\exp(-n^3)$. A bad input is rejected with probability at least half. Fix one draw's monomial, never its answers. If $q$ bounds the stricter tail, the expected charge at a sign over all rejecting transcripts is at most $2N(q+\exp(-n^3))$ times its summed coefficient mass divided by W, by testing the other draws and summing over draw indices. Each event name also has small charge. These bounds beat every fixed inverse power including the inverse read size. This proves the small aggregate charge, including for vector tests. The [certificate lemma](#3-selection-and-transport-tools) supplies the simultaneous choices. ∎

For more detail on item 3, treat a gate index as a coordinate via a rectangular inclusion matrix. The degree-zero b column is that inclusion. For a fixed previous prefix the two endpoints of a term of C are joined by concatenating the b chain and its transpose at a pivot. Extending b by an earlier C and K produces a chain again. A p term joins two such chains at the same queried gate through K on both sides. Expanding the reciprocal only attaches finitely many such loops per order, as the constant denominator is deterministic and at least $1-\rho$. In the residual $l-D^{-1}y$ the endpoint diagonal has just those loops. Squaring joins equal free endpoints. The monitor matrices are used at both outer ends, also when summing over monitored edges with a given sign fixed. Terms with identities or one chain of length zero obey the same rule. Thus no unpaired free sum incurs a volume factor. For thresholds, test scalar quantities or sums of squares with a fixed factor of slack between the tail bound and the rejection threshold. All nonzero cut means x and vacancies on the **input grid** are at least $1/k$, so all required gaps can be taken inverse polynomial.

## 6c. Centered payment for polynomial changes

### Statement

On a physical cube board have symmetric table L on its allowed edges with positive row sums $m_i\le3$, at least a fixed inverse power. Let $P_{ij}=L_{ij}/m_i\le n^{-a} m_j$ for fixed $a>0$. Use independent fair signs. Let $r_i$ be real polynomials of fixed degree with means one and bounded $L^2$ norms. No sign or lower bound is required off the good tests. Write

$$
D_{ig}=\|\partial_g r_i\|_2,\qquad
 \partial_g r=(r|_{s_g=+}-r|_{s_g=-})/2.
$$

Suppose for some fixed $b>0$

$$
\sup_i\left(\sum_g\left(\sum_j P_{ij}D_{jg}\right)^2\right)^{1/2}
 \le n^{-b},\qquad
 c_{ij}=\mathbb E r_i r_j\ge1-n^{-b}\quad(L_{ij}>0). \tag{P}
$$

The polynomials have polynomial absolute coefficient sums per output and polynomial summed coefficient mass per sign as in [boundary kernel](#6b-edge-recovery-positivity-and-simultaneous-tests). Coefficients may be given as separate monomials before reduction on the Boolean cube.

For any fixed A there are simultaneous tests ensuring the formula

$$
L'_{ij}={L_{ij}r_i r_j\over c_{ij}}(1+e_{ij}),
 \qquad |e_{ij}|\le n^{-\delta}
$$

has margins $m_i r_i$ with relative error $\le n^{-A}$ (exact at zero), for some fixed $\delta>0$. Use nonnegativity only when applying this on the good outcomes. The formula is polynomial of bounded degree, with the same two absolute coefficient properties. Each entry has expectation $L_{ij}$ under unrestricted signs. The tests are of the kind in [the locality argument of Chapter 6b](#locality-of-polynomial-tests), and can be combined with those tests. By the inverse powers on the application, negligible deterministic errors in the targets and multipliers are permitted with increased precision. If the incoming table has small relative errors take its actual sums as m and propagate the previous relative errors multiplicatively. No independent rounding of the flexible edges is performed.

### Centering every directed flow

Put a sign + on physical rows and minus on physical columns. Let $m_i d_i=m_i r_i f_i$ be the signed current margin deficit, so each $d_i$ is centered. Initially

$$
f_i=\pm\left(1-\sum_j P_{ij}r_j/c_{ij}\right).
$$

Suppose $\max_i\|f_i\|_2\le H$. For a move set

$$
B_{ij}=\mathbb E[r_j d_i]/c_{ij},\qquad
 F_{ij}=L_{ij} r_i r_j(f_i-B_{ij}).
$$

Add $F_{ij}$ to the edge if i is a row, subtract if i is a column. Do this in both directions. F is centered on each directed edge. The new normalized deficits satisfy

$$
f'_j=f_j(1-(Pr)_j)+\sum_i P_{ji}r_i B_{ji}
 +(P d)_j-\sum_i P_{ji}r_i B_{ij}. \tag{1}
$$

This is an identity after multiplication by $r_j$, so never divide by a possibly small number. The multipliers stay fixed and $r_j f'_j$ is centered.

Below all constants can depend on the bounded number of operations and polynomial degrees. Products of a fixed number of bounded-degree polynomials in $L^2$ estimates cost a fixed constant by Hölder and the [even-moment estimate](#norm-estimates). Orthogonality of the sign characters gives

$$
\operatorname{Var} f\le\sum_g\|\partial_g f\|_2^2
 \le(\deg f)\|f\|_2^2.
$$

For any coefficients $|u_i|\le1$ the centered sum $\sum_i P_{ji}u_i(r_i-1)$ thus has norm at most $n^{-b}$. By Cauchy the same estimate suffices to handle correlations with a fixed $L^2$ variable and one can choose u as the signs of the individual correlations. In particular $\sum_i P_{ji}|c_{ij}-1|=O(n^{-b})$ and the initial H is $O(n^{-b})$.

For (1) we have $|B_{ij}|=O(H)$ and $\sum_i P_{ji}|B_{ji}|=O(n^{-b}H)$ by centering $d_j$. Hence the first two terms have norm $O(n^{-b}H)$. In the last term replacing $r_i$ by one costs $O(n^{-b}H)$, and subsequently replacing $c_{ij}$ by one in the denominator also costs this much. The resulting term is $\mathbb E[r_j (P d)_j]$. We obtain

$$
\|f'_j\|_2\le C(n^{-b}H+\|(P d)_j\|_2). \tag{2}
$$

In particular a bounded number of steps costs only a constant on H. It remains to make the centered spatial average small.

### Diffusion of derivatives

Let $T_{ig}=\|\partial_g d_i\|_2$. Differentiate the identity for $d'_j=r_j f'_j$ using the signed products, **keeping** $d_j$ in the first term. For products apply the two sign evaluations or the average times derivative rule. Evaluation at a fixed sign value costs at most $\sqrt2$ in $L^2$, with fixed higher moments as above. Constants B do not differentiate. This gives the entrywise bound

$$
T'\le C\big[(P+n^{-b}I)T+H(I+P)D\big]. \tag{3}
$$

For instance the derivative hitting $d_j$ in the first term retains the small factor $1-(Pr)_j$. The derivative hitting $r_j$ in the incoming terms costs $O(H)D_{jg}$. This calculation avoids estimating derivatives of ratios.

For each i the $\ell^2$ norm in g of $(P D)_{ig}$ is at most $n^{-b}$ by assumption, hence so is that of every higher P power applied to D. At the start of a block of steps suppose $T$ has row $\ell^2$ norm $O(H)$ by the degree bound, and $\sum_i T_{ig}$ at most a fixed polynomial for every g. The polynomial exponent for T can be taken **independent of the total number of fixed steps**, for this estimate only. Indeed at the very start this follows by the absolute coefficient assumptions and (3) or direct differentiation, and during any fixed number of steps use reversibility in (3) to sum with weights $m_i$. The $D$ column bound is fixed and H stays bounded. Removing the weights costs a fixed power once. More explicitly initially $T\le C(D+PD)$ by the initial formula. The maximum row sum and maximum m-weighted column sum in (3) then grow at most by fixed factors plus fixed multiples of the corresponding D bounds, by $P\mathbf1=\mathbf1$ and $mP=m$. This establishes a common exponent even though the constants depend on the number of operations. Choose the input Taylor order first and the diffusion length next.

Use (3) for J steps followed by one more P. The terms starting at D have row $\ell^2$ norm $O_J(H n^{-b})$ by the first observation, using H at block entrance. Terms starting at T with at least one identity step have the same bound by the factor $n^{-b}$. For the all-move term use

$$
\sum_g ((P^{J+1}T)_{ig})^2
 \le \left(\max_{u}(P^{J+1})_{iu}\ \max_g\sum_v T_{vg}\right)
 \sum_g(P^{J+1}T)_{ig}.
$$

The last sum has at most a fixed polynomial bound independent of J since the row $\ell^1$ bound on the input D is polynomial, (3) propagates row sums at constant cost, and initially T has the same property. The maximum entry of $P^{J+1}$ beats any fixed inverse power by increasing the fixed J. In the radius $J+1$ ball about i use the degeneracy ordering in Chapter 3 (any induced subgraph has average degree at most the log base two of its size). For the symmetrized kernel $\sqrt{P_{ij}P_{ji}}$, orienting forward gives norm at most $O_J(\sqrt{n^{-a}\log n})$ by Cauchy, using forward row sums of P and reverse probabilities summed at the head. Include the transpose and undo the conjugation once at polynomial cost. All walks remain in the ball. Choose J using the final desired precision, say giving norm below $n^{-A-20}$ for this term. Thus

$$
\|(P d^{(J)})_i\|_2\le O_J(H n^{-b})+n^{-A-20}
$$

by centering and the sign variance estimate. One more step by (2) reduces the block bound to $O_J(H n^{-b})+O_J(n^{-A-20})$. A fixed number of blocks suffices.

### Tests and costs

Each relative correction is a fixed bounded coefficient times $f_i-B_{ij}$ or its reverse. All have $L^2$ norm $O(n^{-b})$. Use [6a](#norm-estimates) with even moment order of size $n^\delta$ for sufficiently small fixed $\delta>0$ and a small power loss to bound them and the final f simultaneously by the indicated thresholds under local tests. The total polynomial degrees remain fixed because the number of steps is fixed. Absolute coefficient majorants multiply and add only through bounded physical radii, each containing polynomially many sites, and taking expectations of fixed polynomials is allowed as a deterministic operation. This verifies the coefficient hypotheses for the tests and prices. Use the fixed-draw certificate argument of [Chapter 6b](#locality-of-polynomial-tests). For sums on a prescribed exponential list of distinct edges one may additionally impose any inverse-power accuracy on the *average*. Indeed the variance of the sum is at most the list size times a polynomial by the two absolute coefficient estimates and the derivative bound. For at least $2^{n/3}$ terms Chebyshev already gives exponentially small failure. One such global event using exponentially many signs should **not** be inserted literally. Use polynomially sized batches with the same variance estimate, size power sufficiently large, then the same even-moment bound and monomial certificates for the batches. Use the same rule on signed crossing changes. ∎

## 7. B, opening and paying one layer

A **frozen circuit** is a closed component alternating between the currently fixed contacts ($A$ before opening, $D$ afterwards) and the surviving exterior block pairs. Its length counts each fixed contact once. A **covered circuit** is a frozen circuit containing no hole. Ports stop the traversal, so the bank's default paths contribute no circuits.

**B.** On the installed A1 board select a single set D of physical nonmark contacts of degrees at most b, with no covered circuit and no frozen circuit of at most L contacts. Put $u=b-d_0\deg D$. With the [reference discount h](#7c-reference-erasure-and-survival-factors) for this very D, obtain a positive physical price $Vh$ on all legal nonmarks such that

$$
V_{ij}h_{ij}\ge n^{-60},\qquad V_{ij}\le n^{-c_*}u_i u_j
$$

for fixed $c_*>0$, with margin errors at most $n^{-A}$ and rare $|\Delta(d_0 D+Vh)|\le r n^{-A}$ for any prescribed fixed A. We can and do correct both errors exactly here. The floor and cap include slack for this operation. The discount anticipates the last erasure. Zeroing potential closing entries now would invalidate the proof.

### Physical sampling

At a covered or inactive position allow at most one contact per layer. A hole with $k+1$ copies is active and gets one in every layer plus a second in just one layer. Use uniform ordered tuples of k layers with these requirements and given counts, ignoring identities of parallel copies. Contacts within a layer are distinct by their covered endpoints. For each active hole split one copy as in Chapter 6a, choosing its type of multiplicity r independently with probability proportional to $r(k+1-r)$. Then take a uniform proper ordered k-colouring of the resulting forest with multiplicities and recombine.

Indeed on the virtual forest the number of partitions is

$$
\prod_v \frac{k!}{(k-d_v)!\prod_{e\ni v} r_e!}
 \ \Big/\ \prod_e\binom{k}{r_e},
$$

where $d_v$ is the count at v. Root the trees and condition on incoming colour sets, which have symmetric counts. Compare with the formal unsplit expression using vacancy factorial one at overfull positions. For one split the main vertex contributes factor r, the extra k, the opposite neighbour r, and edge denominators $(k+1-r)/(kr)$. These multiply even with shared neighbours. Every physical tuple has exactly two preimages per active hole given the other splits, since either distinct contact of the double can be assigned to the extra. Thus this procedure realizes the uniform law. It also proves existence. Each layer A has mean T and different contact levels have independent tuple choices.

### Designation by two switches

Take the ordered physical forest board of A1 after E. A hole contact can meet only an unsaturated mark. Denominator $k\ge4$, covered counts at most k, active hole counts $k+1$, other holes at most k. Use the uniform distribution on ordered k-tuples of layers of the stated physical counts as above. In every layer one may designate **one contact at a lowest row hole of each circuit**, so that for every fixed layer A and contact e

$$
\Pr(e\text{ designated in A})\le {2\over(k-1)^2}\Pr(e\in A).
$$

The designation may use additional randomness. Thus all layers can actually be opened, with no replacements, and every contact e of multiplicity $a_e$ can have surviving probability **exactly** $(1-2/(k-1)^2)a_e/k$ in each layer. No independence among those survivals is claimed.

### Proof

Recall the switch explicitly. Fix B different from A. Keep shared edges, and in the symmetric difference pair opposite colours as far as possible at each vertex. At a triple choose the pairing uniformly. The only possible ambiguity is two against one at an active hole, by the layer bounds. A switch interchanges colours along a maximal alternating string. Its endpoints remain feasible. At an active hole the degrees are swapped between one and two, and elsewhere between zero and one. Strings are simple by the physical forest. Conditional on all other layers and the two-layer union, the augmented law has equal weights under this operation with the pairings retained. The number of pairing choices is determined by the union with multiplicities. All strings stay in one level.

On a circuit in A, at the least contact level all contacts on the circuit are paired at doubled row holes. Indeed levels weakly increase from row to column holes along each intervening branch, strictly across a mark next to a hole. A circuit needs both kinds of holes by E and balance. The analogous maximum level consists of column turns, strictly higher. For each minimum turn one A contact is unpaired against B, the other is shared or on a through string. The unpaired strings at these turns are distinct since two row ends of one alternating string cannot both have colour A. Join the unpaired string to the through string at each visited minimum with both present. This is a forest by splitting the physical tree there, retaining the link, then contracting the strings, since the split and links just expand vertices of a forest. There is an unpaired string controlling no other circuit edge. Otherwise all the unpaired strings would also occur as through strings, forcing at least as many links as vertices on the induced set. Choose one deterministically and call its end h. **Designate the other contact e of h on the circuit.** In doing this choose B uniformly and its pairings as above. For the actual designation do this for all circuits, then delete all designated contacts. Use independent auxiliary choices if desired.

To count for a fixed e, take a tuple where e is thus designated, recording B and the pairing data **only at the minimum level**. Also choose any $C\ne A$ (possibly B) and pair A against C just at the maximum. The reversed argument gives a string removing just one circuit edge there at a column hole z. For counting only, switch both strings in their respective two-layer unions. The switches commute by distinct levels. The image contains e in A. Recover h from e as its unique hole, and the minimum level from h. The unique layer now doubling h gives B. With the first pairing data the string unpaired at h is unique. Undo this first switch.

Now the old circuit with exactly one contact lost at z is present in A. In particular z has become single and is an endpoint of the path containing e. Other changes can prolong this path at the other end but cannot affect z or any internal vertex. There are at most two candidates for z from tracing this path. Each gives the maximum level and the unique layer C doubling z. The corresponding second pairing data allow exactly one inverse. This argument does not require h and z to be on the same path immediately after **both** switches.

For each unaugmented image, sum first over the pairing data at the recovered B and level, whose conditional probabilities sum to one. For each of those choices, sum over the at most two candidates and their second pairing probabilities, at most two in total. The pairing probabilities agree exactly with those in the forward count, including when $B=C$, since the levels differ. Every forward designation is counted with its probability times $(k-1)^2$ (sum over B instead of averaging and add all C). The ordinary tuples are uniform, proving the bound.

Deleting creates no circuits. For any e with positive old mean w and designation probability p, discard it on nondesigned appearances with extra conditional probability $(2w/(k-1)^2-p)/(w-p)$. This is in $[0,1]$. Do so simultaneously on each layer and edge. Lower bounds on post-deletion hole occupancy are not required. If applied to every circuit the resulting components are paths. ∎

In B apply this only to circuits of **at most L contacts**. Choose in each circuit by a fixed local order using the same auxiliary layer B and pairings at all minima. No inverse count needs the decisions for other circuits. Both switches are counting maps. Actual choices delete only. Long circuits may remain. Top up using the unconditional designation probability under this restricted rule, so the extra probability is at most $\alpha$. This is the law in [Joint](#7a-joint-loads-and-exchangeable-comparison).

## 7a. Joint loads and exchangeable comparison

Use $k,L,d,d_0,\alpha$ and the pruned grid of [A1](#6-a1-paid-grid-on-the-installed-board). Write T for the normalized contacts, $T_i$ for their sums, $m_i=b_i-dT_i$, $L_{ij}$ for flexible prices and $\eta=n^{-.001}$ for their product bound.

Sample one layer A from the physical k-tuple law. On all frozen circuits of at most L contacts use the simultaneous designation of [Chapter 7](#7-b-opening-and-paying-one-layer) at a minimum row hole. Longer circuits need not be tested now. Discard the designated edges and top up by independent per-edge deletions as there, with **total** deletion fraction $\alpha=2/(k-1)^2$ in each contact mean. The extra coin on a nondesigned appearance has probability at most $\alpha$. Write D for the result and $d_0=d/(1-\alpha)$. Split the new demands

$$
b_i-d_0\deg_D(i) = R_i+q_i,\quad
 R_i=b_i-d_0\deg_A(i),\quad q_i=d_0\deg_{A\setminus D}(i).
$$

Their means are $a_i=b_i-d_0 T_i$ and $\bar q_i=d_0\alpha T_i$, with $a_i+\bar q_i=m_i$, $a_i\ge n^{-.76}/2$, $\bar q_i/m_i=O(n^{-.02})$. Here degrees count contacts. The remaining common retention will break all long circuits in a later step.

### Physical layer law

Use the virtual-split enumeration of Chapter 7. Thus, independently at each active hole, split one copy off a type of multiplicity r with probability proportional to $r(k+1-r)$. Then sample one color in a uniform proper k-coloring of the virtual forest. Here is the actual one-colour law for a fixed split. Remove isolated forced edges of multiplicity k with their endpoints and ignore zero types. For multiplicities $a_e$ and totals $d_v$ the ratio of the partition count with a specified colour pattern J removed to the original count in [Opening](#7-b-opening-and-paying-one-layer) is proportional on matchings to

$$
\prod_{e\in J}a_e(k-a_e)\ \prod_{v\ \mathrm{unmatched}}(k-d_v).
$$

A used edge contributes two vertex factors $a_e$ and the edge-binomial ratio relative to nonuse $(k-a_e)/a_e$. Vacancy gives $k-d_v$. Thus this is a product law on edges after dividing out positive vacancy factors, imposing fullness when $d_v=k$. Take the latter vacancy factors tending to zero. A pattern satisfying all full sites exists by the colouring construction. The proof of [the projection law](#6a-projection-law-and-centered-separation) therefore applies to this particular law, without inferring a distribution just from its means.

For any l distinct active holes on the same shore the chance they are all doubled is at most $k^{-l}$. Conditional on the split types their extra leaves have occupation $1/k$ by colour symmetry and are on the same shore. Use the projection and Hadamard's inequality for inclusion or exclusion, then average. We do not need the mixture itself to be a projection.

We need a separate two-sample property of the **physical** law. In two independent samples A and A', keep common edges and pair differing colors at each vertex as far as possible. One can choose pairings so that conditional on the unordered union and pairing information, the alternating strings have **independent fair signs**. Each sign changes at most two physical degrees, and no degree depends on more than one sign. On opposite shores changed by the same string, both degree increments have the same sign.

Here are the details. The probability of a first layer is proportional to the number of physical partitions of the remaining counts into $k-1$ layers. At a formerly active h now single in A with chosen edge e, the residual counts $r'_f=r_f-1_{f=e}$ sum to k. Virtual splitting in the residual enumeration gives, apart from the factorials of those counts, an extra factor

$$
\begin{gathered}
w_e=\sum_f r'_f(k-r'_f)=k^2-\sum_f r_f^2+2r_e-1=W-2(k+1)+2r_e, \\
 W=\sum_f r_f(k+1-r_f).
\end{gathered}
$$

Indeed at a split the changed vertex, extra, opposite vertex and edge denominator multiply the formal unsplit factorial count by $s(k-s)$ for $s=r'_f$, from the four factors $s,k-1,s,(k-s)/((k-1)s)$ for a positive residual type, with the residual overfull vertex using a formal vacancy factorial one. Divide by two per split since a double has two extra choices. At a formerly active h now double in A there is only the ordinary constant times incidence factorials. All other terms, including the counts of vacancies, factor by edge and by vertex degree. At ordinary sites the minimum occupancy is one when all k incidences are used and otherwise zero. At active holes the allowed degrees are one and two. These constraints are preserved since unpaired ends only interchange degrees. Types of count k are shared, so no residual count exceeds $k-1$. A single weight can vanish, with the convention of probability zero.

Only a triple of three distinct edges at an active h has an ambiguity relevant to these weights. One sample has singleton e, the other edges f,g. Use a symmetric zero-diagonal matrix on these three incidences with row sums $w_e,w_f,w_g$, pairing e with f with probability its matrix entry divided by $w_e$, and likewise for g. For at least three types,

$$
\begin{gathered}
W\ge (k+1)^2-(k-1)^2-2=4k-2, \\
 w_f+w_g-w_e=W-2(k+1)-2(r_e-r_f-r_g)\ge2.
\end{gathered}
$$

Indeed $r_e\le k-1$, $r_f,r_g\ge1$. Take entry $(w_e+w_f-w_g)/2$ for pair e,f and cyclic permutations. The probability for e to pair with f is thus $(w_e+w_f-w_g)/(2w_e)$, positive on these triples. In this **two-sample** calculation these need not be equal. Within one tuple the auxiliary pairings of Chapter 7 are uniform. Now flipping the paired string interchanges the singleton and its paired edge, preserving augmented weight. Flipping the unpaired string only changes which layer is single. At four distinct edges use uniform pairings and both layers are double. Two singles or a common edge require no change of the product of singleton factors. The remaining edge factorials across samples depend only on total usage (a differing edge uses one copy in exactly one sample), and the vertex vacancy factors only on the unordered pair of degrees. At a triple the augmented factor is the symmetric pair entry. At a common edge plus one differing edge the common edge remains the singleton. Thus reversing any subset of strings preserves the augmented mass. Strings are simple by the physical forest. This proves the property. In particular $R_i,R_j$ for opposite shores have nonnegative covariance by averaging products of differences of two independent copies. This is used only on legal incidences. Same-shore covariances can be negative. For instance a full column split between two degree-one row leaves with positive multiplicities summing to k gives complementary row indicators in one colour.

### Independent inputs and changes

One physical layer has a sampler by independent variables, with polynomial depth per edge and only polynomially many actual changes after one input change. For completeness use the virtual law and root the **physical** tree once. A virtual split detaches a leaf at the covered neighbour, possibly cutting the main connection. Every surviving main subtree inherits its downward orientation. Detached extra leaves are children of that covered neighbour regardless of the physical orientation. At each vertex, when not taken by its parent, choose one outgoing edge or vacancy proportional to the remaining counts, independently by site. When taken choose nothing. This is the single-color law by conditioning the uniform partition on the parent color set. If the parent type has all k copies, the unused rule can be arbitrary. Leaf responses are immediate. A change of a single vertex coin propagates along at most two descending chains since a parent change adds or removes just one child choice. A split change modifies the counts and orientations at only the hole and the affected neighbours, then propagates in the same way. To read an edge use the ancestor path with the split variables at its sites and their neighbours. This proves both polynomial bounds. All random choices can use finite independent seeds as the state spaces are finite.

Given A sample one other color B uniformly in a conditional physical partition by the same procedure with residual counts and denominator $k-1$. Use it and independent local pairings for **all** designations, with a deterministic selection using a fixed order local to that short circuit among its allowed turns. One common B gives the required means, since the counting proof only uses its restriction to a circuit's lowest level. The unpaired strings and their intersections with a circuit can be inspected by tracing polynomially many contacts. Changing A on polynomially many incidences, keeping the B seeds, only changes polynomially many actual B choices by the rooted construction with the same physical orientation. A deleted type is treated as a cut tree edge. One paired-string change affects only a polynomial list of decisions. Changed cyclic traces lie within the length bound in the old or new layers, and changed A,B strings on a fixed level have polynomial length. For a pairing at a triple its local seed belongs to just one position. Top-up probabilities are fixed constants per contact. This proves the same polynomial query and change bounds for q. They also hold, with the other seeds fixed, for one of the two-sample sign changes just described. This last comparison uses two independent sets of B and extra seeds, with independent fair swaps in pairs at each site. It is only A and A' that use the physical two-sample coupling.

### Joint tails

Use “small failure” for probability at most $\exp(-n^\delta)$ with some fixed $\delta>0$, allowing changes of this power. For every deterministic list of nonnegative weights $w_i\le C\eta$, $\sum_i w_i m_i\le C$, we have except with small failure

$$
\sum_i w_i q_i \le n^{-\gamma} \tag{3}
$$

for sufficiently small fixed $\gamma>0$. Independent additional erasures give this by the exponential moment bound for weighted Bernoulli sums since $\sum w_i=O(n^{.76})$ and each position has at most two contacts. It remains to treat the designated erasures.

**Factorial count.** On either the row-hole side or the covered-column side prescribe l distinct positions. Ask that each lie on a contact of a least row turn on its own circuit in A, with the circuits distinct and **the entire set of their minima disjoint from the entire set of their maxima**. The probability of this event is at most

$$
l!\left({2 n^{.003}\over k(k-1)}\right)^l . \tag{4}
$$

It imposes no condition on actual designation seeds. For a covered position specify also the incident row hole of this turn. It has at most $n^{.003}$ choices by A1 since any such contact is at an unsaturated mark. Discard choices giving an inactive hole or two coincident $h_i$ **before** relaxing any requests. They contribute zero because the full event needs turns on distinct circuits. Now the l active row holes $h_i$ are distinct. They are already specified on the hole side.

Fix these choices and freeze the level list $U=\{\ell(h_i):1\le i\le l\}$ even when some requests have been dropped. For $I\subseteq[ l ]$ let $E_I$ require **all l holes double** in A, and for indices in I require their specified minimum turns on distinct circuits whose maxima avoid U. The contact at a covered request is required, whereas at a hole request just the turn is required. Every required circuit is unique in its tuple by degree two. We claim

$$
(k-1)\Pr(E_I)\le 2\sum_{i\in I}\Pr(E_{I\setminus\{i\}}),\qquad I\ne\varnothing .
$$

On $E_I$ choose the largest maximum among the required circuits, retaining ties. At this level **every** contact of their union is at a doubled column turn. For each auxiliary colour distinct from A use the uniform pairings at this level only. Apply the forest argument of [Chapter 7](#7-b-opening-and-paying-one-layer) to all these turns at once. Lower requested circuits have no such contacts, and at the tied top level the unpaired A strings are distinct by endpoint parity. If every one passed through another requested turn, linking the through string there to that turn's own unpaired string would give at least as many links as unpaired strings in their induced forest. Thus some unpaired string touches no other required contact. Switch a deterministic such string, losing a single contact at a column hole z of circuit i. All remaining circuits required by I are intact, since their contacts are retained and they were full. Every $h_j$, including those outside I, keeps its degree because the switch level avoids U. This gives $E_{I\setminus\{i\}}$.

In the image fix i. The broken circuit minus the one contact is still a path through $h_i$ ending at z. No change can add an incidence at z, which is now single, or on the interior of this path, which is full. Its other end may have been extended. Thus tracing both ways from $h_i$ in the image gives at most two candidates z. Each fixes the level and the unique other colour now doubling z. For each possible pairing there is just one inverse unpaired string at z. Check the recovered tuple and deterministic forward choices. For each candidate the image pairing probabilities sum to one and equal the corresponding forward probabilities since the union is unchanged. Multiplying by uniform tuple mass and summing proves the recursion. We never condition the tuple law on having passed an earlier switch.

At $I=\varnothing$ the only requirement is the l doubles. In the virtual split conditional on all split types, the main slot of every active hole is full, so these events are exactly the occupations of l extra row leaves. They are simultaneous exclusions from the projection set of Chapter 6a. Their probability is the corresponding principal determinant of $I-K$, bounded by the product $k^{-l}$ of its diagonal entries. This bound survives averaging. Induction for $s=|I|$ gives probability at most $k^{-l}s!(2/(k-1))^s$. Take $s=l$. Summing the initial neighbour choices proves (4).

**From (4) to the tail.** On one side take the weight sum of the actually designated positions, one per short circuit. If it exceeds $n^{-\gamma}/4$, independently colour the levels with two classes and retain circuits going from class one to class two. Each has distinct extremal levels, hence retention probability $1/4$. Some subcollection of weight at least $n^{-\gamma}/16$ has the disjoint-list property. For $l=\lfloor n^\gamma\rfloor$ with $2\gamma<.001$, the sum of products over its ordered distinct l-tuples is at least $(n^{-\gamma}/32)^l$, since deleting l positions costs at most $Cl\eta$. The random sum over **all** ordered requests satisfying the event of (4) dominates this quantity on the large-weight event. Its expectation by (4) and $\sum w_i=O(n^{.76})$ is at most $l!(O(n^{.003+.76-.78}))^l$. Markov gives failure at most $(O(n^{-.017+2\gamma}))^l$. Apply this separately to the two sides and allow half the threshold in (3) for top-ups. For those coins conditional on the tuple and designations, each deleted contact costs at most $2C\eta$ and the total conditional mean is $O(\alpha n^{.76})=O(n^{-.02})$. This justifies the exponential bound above. The switches for (4) only count witnesses. Actual opening deletes edges and creates no replacement circuit.

Finally for signed deterministic weights $|w_i|\le C\eta$, $\sum_i |w_i|m_i\le C$, the sum $\sum_i w_i(R_i-a_i)$ is at most $n^{-\gamma}$ in absolute value except with small failure. For the positive sum of absolute-weighted R, the two-copy difference conditional on the paired union is a sum of independent signed terms of maximum magnitude $O(\eta)$ and total absolute coefficients bounded by the sum of the two positive totals. Indeed each changed degree has unit difference with one copy vacant at that slot. Thus it has probability at most $2\exp(-c t^2/(\eta S))$ to exceed t for conditional total S. A single positive total exceeding a sufficiently large constant has small probability by comparison with an independent total at most twice its expectation, with the threshold now proportional to S. For signed weights and bounded positive totals compare to an independent copy and use the same bound, then integrate over the polynomially bounded range to center at the expectation (or use a median). This proves the assertion. All these estimates hold for any polynomially many preassigned tests with adjusted exponents. ∎

## 7b. Dominant exits with equal-level bypasses

Here B as a colour means an auxiliary layer. This chapter uses the uniform tuple and within-tuple forest switch of Chapter 7. No two-sample covariance is needed here.

**Claim.** Fix a legal nonmark between covered x (row) and y (column) with active marks. Write $x',y'$ for their respective mates. In layer A before openings test for a simple alternating route from y through $y'$ to $x'$ and then x, with at most $L=\lceil n^{.79}\rceil$ contacts. Ignore the outside contacts at x and y. Write $F$ for failure and $R_i=b_i-d_0\deg_A i$. Then

$$
\mathbb E[R_xR_y1_F]\ge .01\,\mathbb E[R_xR_y]
$$

unless there is a route using only covered vertices with every contact individually of A-probability above .85. Such a route has only unsaturated marks, including the endpoint marks.

### Levels and endpoint weights

Write $\ell$ for level. The tuple law factors by level since contact components stay in one level. From $y'$ the covered stretches ascend weakly to a column-hole turn, descend weakly to a row-hole turn, and so on. More precisely on an ascending stretch cross marks from column to row. A strictly downward mark cannot be internal by A1. A step of equal level uses a saturated mark. There can be at most two consecutive contacts at any one level on a monotone stretch, since no contact joins saturated ends. Every step through a mark next to a hole is strict since no hole meets a saturated end. Turns alternate, starting at a column and ending at a row if there are turns at all.

At the minimum row-turn level b the contacts there consist of row turns and possibly one or two contacts on the initial ascending tail. Indeed each intervening extremum is approached and left by strict steps adjacent to its turn. The last ascending stretch starts with a contact of the last row turn. If that contact itself reaches $x'$, the mark to x rises strictly. Otherwise the stretch has already risen strictly by the next contact. Thus $\ell(x)>b$ unless the last mark is strictly downward, in which case x has zero outside degree whenever success is possible. We allow $\ell(x')=b$ when the last row turn feeds $x'$ directly. The initial tail may start *above* b.

If a strictly downward endpoint mark has an empty inward end there is no success. Otherwise its outside factor is identically one. For now use the product of outside factors at unsaturated marks only, normalized to a probability law. A retained y factor lies strictly below $\ell(y')$ and a retained x factor strictly above $\ell(x')$. The tilt preserves independence between levels. We explain restoration at the end, treating the equal-outside-level case directly.

### Escape as a union of realized events

For each colour $B\ne A$ and each level take an independent random maximal pairing against A, conditional on the tuple. Keep common edges fixed and use the uniform rule at triples of Chapter 7. Write $\mu$ for the tilted tuple law and $\nu_B$ for this conditional pairing law, $\nu$ for the conditional product. For a turned success let $\mathrm{Esc}_B$ mean that **the realized pairing** at b provides a string with all the following properties.

* It removes one A contact at a visited row hole h at b and changes no other visited turn contact there.
* It misses the initial tail or swaps a direct contact for a passage through one equal mark or conversely, with the same entrance and exit and no repetition on the resulting passage. Only the portion at b is replaced. Do not impose a length limit on the switched trace.

The forest argument of Chapter 7 always gives at least one string with the first property. In the substitution, a fresh internal equal mark is saturated. It cannot occur at another turn at b since those meet only unsaturated marks. It cannot occur at another level. For the application below we only need to shorten a two-contact passage to a direct one. The entrance and exit then keep their degrees.

Use $\mathrm{Esc}=\bigcup_{B\ne A}\mathrm{Esc}_B$. A success is good if covered or if **none** of the other colours escapes with its realized pairing. This differs from testing whether some hypothetical pairing would work. For each B select a witnessing string deterministically when possible, and switch against B. One trace from x or y still reaches h via its unchanged arm, possibly after the substitution. It stops there since h is now single. The switched tuple fails the route test even without a length cap. Each covered vertex has at most one A contact, and at a doubled hole the continuation is forced.

The retained weight **does not decrease**. The x factor is either omitted or higher than b. An included y factor can change if $b=\ell(y)<\ell(y')$. A string losing an A edge at a row hole and ending at a column has an A edge at that end too. Thus y can only lose a contact, increasing $R_y$.

In the image trace inward from both endpoints ignoring outside incidences. There are at most two candidate stopping holes. Each determines b and the unique B now doubling that hole. Given the pairing data for B at b, there is one inverse unpaired string there. The unweighted tuple masses agree, and so do the pairing weights on this level by preservation of the two-colour union. Sum out all unused pairings in the forward count. For each recovered hole the inverse pairing probabilities sum to one, so

$$
(\mu\otimes\nu)(\mathrm{Esc})\le
 \sum_{B\ne A}(\mu\otimes\nu_B)(\mathrm{Esc}_B)\le 2\mu(F).
$$

If a good turned route missed b on its initial tail, the first property alone would give an escape. Hence $b\ge\ell(y')$ on such routes and every contact is at or above $\ell(y')$.

### Recursive test and unique higher continuation

Let $T(U,t)$ be the probability of the following event, starting at a covered row U of level l, with positive remaining contact budget t. Use the x tilt alone if retained. Reach x through $x'$ by a simple route within t contacts, all at levels at least l. Accept a covered route, or a turned one with minimum row turn at least l and no escape for **any** B as above, applied locally to this suffix. Put $T(U,0)=0$. The initial good mass is at most $T(y',L)$ since the y weight if retained factors out below the start. If $\ell(x')<l$ there is no success. Otherwise the x tilt if retained is strictly above l and does not affect the choices at l.

A successful tail leaves l through a covered column v, directly from U or via one equal saturated mark. It terminates if $v=x'$ and otherwise must pass a strictly rising mark to $v'$. An equal mark with no onward contact cannot continue. A column turn at l would force a row turn below l. These rules, stopping on reaching $x'$, specify mutually exclusive effective exits from the level data. Let $p_v$ denote their probabilities, including both ways of reaching v.

For a covered success or a turned one with minimum strictly above l, bound the continuation probability by $s_v=1$ for termination and $s_v=T(v',t-1)$ for a strict advance. Relax the budget by charging just one contact even for a bypass. A minimum strictly between l and $\ell(v')$ would miss the initial tail and allow an escape. At a higher minimum the discarded prefix is strictly lower, so any escape of the suffix would still be an escape of the original test. In particular replacing an equal passage at that minimum cannot meet the prefix. By level independence the nonexceptional contribution is at most $\sum_v p_vs_v$.

In fact $\sum_v s_v\le1$. When $\ell(x')=l$ only the termination continuation can succeed. Otherwise fix all higher data and walk deterministically from x after removing its outside contact. On any successful continuation via $v'$ this walk traverses the continuation in reverse. Its first step through a mark into levels at most l must be $v'\to v$. This determines v without consulting the budget or goodness tests. All continuation events use the same higher data and x tilt. Taking expectations proves the inequality.

### The exceptional contribution

For a good turn with minimum exactly l, fix the level l data including the pairing for one fixed colour $B_0\ne A$. Use this fixed colour **only for this upper bound**. A qualifying unpaired string for the first property must meet a tail contact, of which there are at most two determined by U and the current level. Each contact determines its string and the string has at most one A-row end. This leaves at most two candidate holes h, each with two known arm columns a.

Between the final tail column v at l and one such a there must be a simple path starting and ending through their marks. Take the portion up to the first encounter with h. It has levels at least l, and both boundary marks rise in forward column-to-row direction. In particular v and a are distinct. Disable the specified boundary contacts and test for this path, allowing intervening returns to l. Its maximum is strictly above l and consists only of column turns. Indeed on ascent an internal covered column there would have to rise farther or use an equal mark. The latter would lead to an unsaturated covered column by the support exclusions and then rise farther. A downward gate cannot be traversed. Reading the other end toward the maximum gives the same exclusion. This uses no separation of equal marks.

For each of the $k-1$ other colours and its pairing at the maximum, switch a string removing one such column turn contact and leaving the rest of this test path unchanged. One endpoint reaches the single stopping hole via its remaining arm. The test now fails. Use the disabled boundary contacts also in the inverse. The two traces give at most two candidates, each recovering the level and unique auxiliary colour. The retained x weight cannot decrease, since a row endpoint changed by a string losing a column extra also loses. The lower data are untouched. Thus $(k-1)$ times the conditional test probability is at most twice its complement, by summing the inverse pairing laws as above. This is at most $2/(k+1)$ in probability per test. Four tests bound the exceptional contribution by $8/(k+1)$ conditional on the level l data. Other pairings at l may also be fixed.

### A dominant exit absorbs the exceptional allowance

Suppose $T(U,t)>.95$ and $k\ge799$. Then $\sum p_vs_v>.94$ so some $s_v>.94$. Every other $s_w<.06$ and $.94<p_v+.06(1-p_v)$, giving $p_v>.936$. The total chance of entering a saturated neighbour from U is at most $n^{.003}O(n^{-.009})=o(1)$ by joint pruning in A1, or zero at a saturated U. Thus the direct contact Uv has A-probability above .85, at least two copies, and unsaturated ends. The probability here is the original contact probability, since the tilt is absent at l.

No exceptional good outcome exits at this v. In each tuple choose another colour B containing Uv. If A uses Uv it is shared and no string hits it. If A uses the equal bypass, the A contacts at U and v are on the same alternating string through the B edge Uv, since each covered end allows one contact per colour. Any qualifying string hitting either replaces both with Uv. In either case the forest supplies an escape for this B with every realized pairing. The earlier no-escape requirement involved every B, so this choice is legitimate.

Consequently for $p=p_v$,

$$
T(U,t)\le p s_v+(1-p)\big(1-s_v+8/(k+1)\big)\le s_v ,
$$

since $s_v\ge 1/2+4/(k+1)$. The exceptional bound is paid only with probability at most $1-p$. The threshold therefore propagates without loss to the smaller budget or we terminate at $x'$. Starting above .95 would force an all-direct path to x within L contacts, each above .85. Strict level increase makes it simple. A saturated endpoint could not have passed.

### Restoring the weights

Absent the claimed heavy route, good probability is at most .95. The union estimate gives failure at least $.05/3$ under the reduced tilt. To pass to the original product weight there are three cases.

1. A strictly downward endpoint with a possible route has outside factor one. Restoring the other factor if dropped costs $o(1)$ since its mean is $1-O(n^{-.009})$.
2. At different outside levels the outside factors are independent. The original total weight divided by the retained total is the product of the means of dropped factors, $1-o(1)$. Since all factors lie in $[0,1]$, this bounds the relative weight lost on failure as well.
3. At equal outside levels with no downward endpoint, work directly with both weights. A good turned route would have $b\ge\ell(y')\ge\ell(y)=\ell(x)>b$. A covered route would require equality throughout, with both endpoint marks saturated. A single contact between them is forbidden and any continuation from the first saturated row goes to an unsaturated end which must rise. Thus every success is turned and escapable. Its minimum satisfies $b<\ell(x)=\ell(y)$ so neither outside factor changes. The same switch count with the original weights gives failure at least one third.

This proves the claim for sufficiently large n. The covariance bound from [Joint](#7a-joint-loads-and-exchangeable-comparison) is used subsequently in [Payment](#7d-payment-on-a-sampled-layer) to compare the original product expectation with the product of means. ∎

## 7c. Reference erasure and survival factors

For this section use U for the **random** final free multiplicity, u for its initial expectation. Denote a closing event by $\mathcal C_{ij}$ to distinguish the expectation C used for paying a layer.

On the current physical exterior let b be one on a covered slot or unpaired port and two at a hole. Ports have no D incidence. Every D contact has at least one covered end. Take an integral set D of distinct nonmark contacts of degrees at most b, without a frozen circuit of at most $L=\lceil n^{.79}\rceil$ contacts. In the final reference experiment independently delete each D contact with probability $\tau$. Take

$$
\tau=2^{-\lfloor .76\log_2 n\rfloor},\qquad d_0=1-\tau,\qquad
 d=(1-2/(k-1)^2)d_0
$$

from the beginning, k the deterministic final fine denominator. Thus both losses are $\Theta(n^{-.76})$, with $1-d\ge n^{-.76}$ and $\alpha/\tau=O(n^{-.02})$ for $\alpha=2/(k-1)^2$. The conditional deletion probability always doubles or goes to zero when its unresolved bit is exposed. Degree-grid rounding is on the contact fractions, not on d itself.

Write $U_i$ for the ultimate free multiplicity and $\mathcal C_{ij}$ for the event of a pair of free ends of the same path at the indicated physical positions, with at most L retained contacts. Require a whole path, including its endpoint blocks, including only active block pairs. No partial port can witness it. Both demands then equal one. One free covered end has at most one such partner. At a hole with both slots free there is no such nonmark. Even if D has a long circuit, from the covered end the inward route via its mark is deterministic up to the first stop, repetition or L contacts. To reach the other endpoint by a simple route one has to keep the intervening contacts and delete any outside ones. For a hole endpoint there is only one first encounter. A second passage cannot give a simple path. Hence the predicate has fixed polynomial read and reverse lists (degree two, at most n candidate pairs per origin). This includes using the same contact as an outside contact at both ends.

Let $u_i=E U_i$, $\lambda_{ij}=E[U_i U_j]/(u_i u_j)$ under the initial reference law. At a prefix of bisections set $\mu_i=E_t U_i$ and

$$
H^t_{ij}=\frac{E_t[U_i U_j(1-1_{\mathcal C_{ij}})]}{\lambda_{ij}\mu_i\mu_j}
$$

for live pairs, one otherwise. At time zero this is the pre-erasure h of [B](#7-b-opening-and-paying-one-layer). For an ordinary nonmark the only possible shared vacancy is deletion of ij itself. Away from those pairs $\lambda=1$, $0\le H^t\le1$ and

$$
\sum_{j:ij\notin D}\mu_j(1-H^t_{ij})\le1
$$

by the endpoint count under the conditional product law. The same estimate at time zero holds on all edges since $E U_i U_j\ge u_i u_j$. For shared vacancies with current absence p, the other end has expected additional vacancies w. The unnormalized ratio is $(1+w)/(p+w)$ when $p>0$. If there was a sure additional vacancy it remains, giving at most two. Otherwise $\lambda\ge1/(2\tau)$ and $p\ge\tau$ at every live prefix, giving $H^t\le4$. Always $1\le\lambda\le 2/\tau$. At termination every supported pair gets $H=1/\lambda$, every actual short closing pair gets zero.

The initial $h\ge\tau$. In a possible route between covered vertices any intervening contact is disjoint from both outside ends. A path with a hole endpoint needs an earlier hole by parity (from the covered end the first reached hole is on its own shore). Take the contact entering that earlier hole. Deleting the indicated contact prevents this closure independently of the endpoint demands. This also proves the bound in the presence of a shared outside contact. For the late site nominations, recompute u',h' after removing meeting contacts from D. A surviving route to a covered position uses the same interior, and h cannot decrease for two covered ends. With a hole endpoint, if an outside contact at that hole was removed while a route remains, its demand increases from $2\tau$ to at least one, compensating a decrease of h down to $\tau$ at cost at most two. If there was no such removal the outside decision at the covered end is unchanged or independent of the hole. If there is no route then $h'=1$. Thus $u_i u_j h\le 2u'_i u'_j h'$ as needed in [late installation](#8-protecting-transport-and-removing-all-returns).

For the covered-end monotonicity here, conditional on both free, any required outside deletions are already enforced. For two covered ends the discount is precisely one minus the probability of retaining the fixed interior. With a hole, removing an outside contact only at the covered end changes no interior probabilities. If that outside contact is shared then the hole loses one too, covered by the two-vacancy estimate. An end on a completely cleared block cannot have a closing route. These comparisons concern the initial discount before any bits are fixed.

## 7d. Payment on a sampled layer

We use the installed board. The raw output pays nonmarks with **actual** price and controls the stronger cap after dividing by the initial discount h. In this section H is a bound on deficits, V with one index is a two-sample sum and V with two indices denotes an underlying price.

### Statement before local repairs

Take the law and notation of [Joint](#7a-joint-loads-and-exchangeable-comparison). Write $\ell_i=\sum_j L_{ij}$, $P_{ij}=L_{ij}/\ell_i$ and $r_i=R_i/a_i$. Up to incoming precision, m and $\ell$ agree. Work with the common positive lower bound on $R_i$ of $n^{-.76}/2$. We construct a symmetric **raw** price array such that

1. Its unrestricted expected entries are L. Its targets are $R_i+q_i+(\ell_i-m_i)r_i$.
2. At each vertex individually, except with small failure as in Chapter 7a, all incident entries are positive with inverse-power floor and cap **after division by h** of $n^{-c}(R_i+q_i)(R_j+q_j)$ for some fixed $c>0$, and the absolute margin error from the targets is at most $n^{-A}$ for any fixed A chosen in advance. The floor exponent can be fixed independently of A.
3. The entries and tests are polynomially bounded, deterministically computable by polynomial-depth queries on the input of Chapter 7a. A change of any one input changes polynomially many results, on every input. There is no bound assumed on the number of possible inputs one such output might read across all outcomes. Values such as expectations of functions of the entire law are deterministic data.

For any fixed deterministic $|v_j|\le C$, the sum $\sum_j P_{ij}v_j(r_j-1)$ is at most $n^{-\gamma}$ in absolute value except with small failure, by Chapter 7a applied to $P_{ij}v_j/a_j$. Indeed $m_j/a_j=1+o(1)$ and the product bound controls both the maximum and the total weighted by $m_j$. Use a smaller positive $\gamma$ whenever necessary. Thus

$$
c_{ij}=\mathbb E[r_i r_j]\ge 1,\qquad \sum_j P_{ij}|c_{ij}-1|=O(n^{-\gamma}).
$$

The first uses the alternating-string covariance and the second follows by multiplying the sum test by $r_i$ and taking expectations, since $r_i$ has mean one and at most polynomial size even on failures.

### Cost of discounting

Use $u_i=R_i+q_i$, $h_{ij}=H^0_{ij}$ of [Discount](#7c-reference-erasure-and-survival-factors), recalculated for each D. We have $\tau\le h\le1$ and $\sum_j u_j(1-h_{ij})\le1$.

Put

$$
C_{ij}=\mathbb E[r_i r_j h_{ij}],\qquad c_{ij}=\mathbb E[r_i r_j].
$$

Then $C\le c$, $c\ge1$ and $\sum_jP_{ij}(c_{ij}-C_{ij})=O(\eta)$ by the row estimate, since $P_{ij}r_j\le O(\eta)R_j$. Further

$$
L_{ij}/C_{ij}\le O(\eta)\ell_i\ell_j . \tag{D}
$$

For two covered ends the failure of a route before openings implies failure after deletions. Outside the heavy alternative of [Rise](#7b-dominant-exits-with-equal-level-bypasses) this gives

$$
C_{ij}\ge\mathbb E[R_iR_j1_{\mathrm{failure\ in\ }A}]/(a_i a_j)\ge .01 c_{ij}\ge .01.
$$

The last inequality uses the two-sample comparison of Chapter 7a here. The proof in Chapter 7b does not use it. In the heavy alternative **all** marks are unsaturated by the small incidence at saturated positions, including the two terminal marks. Every contact on that route was at least .70 before the fine experiment by A1. Thus this chord belongs to the A0 list. Its price before installation was $n^{-3}$ at margins $\ge n^{-.745}$. Installation and A1 preserve the ratio bound $O(n^{-1.51})$. The pruning never adds to these unsaturated pairs. Use $C\ge (1-d_0)c$. Even division by $\tau$ leaves ratio $O(n^{-.75})$, proving (D).

#### One hole endpoint

Let z be a column hole, x a covered row with mate $x'$. Ports have $h=1$ and need no argument. Use the **original** tuple before deletion, with density $r_x r_z$ against its uniform law (total mass $c_{xz}$). No independence is assumed between these factors. When z is empty there is no return. When it is double, deleting one incident contact can create an endpoint. Discard this whole part of the lower bound. It costs at most

$$
\mathbb E[r_x r_z 1_{\{\deg_A z=2\}}]\le (2\tau/a_z)\mathbb E r_x=O(\tau)
$$

because $T_z\le1+1/k$.

On single z call it success if a simple route in A goes inward from x through its mark and ends at z within L contacts, ignoring any outside contact of x. Otherwise call it failure. On **this single event**, failure implies $h=1$ for every D obtained by opening and deleting. Indeed no such route can be created by deleting contacts while the only candidate last contact at z is prescribed by A. This also works if that candidate is xz, in which case there was no simple inward route.

In a success the first hole encountered is a row hole, which must turn. Starting from $x'$ levels weakly descend along the covered run toward it. From the last row turn they weakly ascend to z. Every traversed mark next to a hole is unsaturated and gives a strict change. In particular the least level b among the contacts **of this route** occurs only at doubled row turns, with $b<\ell(z)$ (here $\ell$ denotes level, unrelated to a price sum). If the first contact itself meets a hole, the mark at x is unsaturated. Otherwise the mark next to the first turn gives a strict drop, even if the initial mark was level. Consequently $\ell(x)>b$ unless its mark is strictly downward. In that case the presence of the inward contact at $x'$ forces the entire grid at x to be empty by A1. Thus $r_x$ is fixed even in this case.

For **each** auxiliary colour $B\ne A$ draw the uniform pairings against A at b as in [Chapter 7](#7-b-opening-and-paying-one-layer), retaining the usual common edges. For every realization choose deterministically a string removing one A arm of a visited minimum row hole h and no other contact of this route. The forest argument there applies to the set of minimum turns because these exhaust the route contacts at b. Switch it. Single z and both weight factors are preserved. One trace, inward from x or backwards from z, still reaches h on its remaining arm and stops there. The broken arm's far end could gain an edge, but h is now single and the intact interior is full. Ignoring the outside edge at x, the surviving trace is forced. Hence failure holds, regardless of how the rest changed.

Let S and F denote the weighted masses on single z of success and failure. The forward sum, summing colours and integrating pairings, is $(k-1)S$. In an image failure first ignore any outside contact at x. Start at x along its mark, and separately at z along its single contact. Retain only stops at single row holes h. There are at most two candidates. Each fixes b and the unique colour now doubling h. For that colour the unpaired string at h is unique given the pairing at b. Reverse it and check the original choice. The base tuple masses and retained factors agree, and so do the conditional pairing probabilities, since the two-colour union with multiplicities is unchanged. At each candidate stop sum the image pairing probabilities to one. Hence $(k-1)S\le 2F$. Using all empty mass and at least F on single z gives

$$
C_{xz}\ge \frac{k-1}{k+1}\big(c_{xz}-O(\tau)\big)\ge\tfrac12
$$

eventually. For a row hole exchange shores **and negate levels**, preserving all order and gate conditions. This completes (D).

### The extra margins

At i omit neighbours j for which

$$
\mathbb E[q_i r_j]> n^{-\gamma}\ell_i .
$$

If their total P probability is v then $v n^{-\gamma}\ell_i\le (v+n^{-\gamma})\bar q_i$ up to superpolynomially small error, by the sum test on this fixed set. Hence $v=o(1)$ since $\bar q_i/\ell_i=O(n^{-.02})=o(n^{-\gamma})$. Send the new demand to the other neighbours by

$$
S_{ij}= q_i P_{ij} r_j h_{ij}\,/\,\sum_{\text{allowed }l} P_{il}r_l h_{il}
$$

and zero elsewhere. The discount costs at most $O(\eta)$ in the denominator as $P_{ij}r_j\le O(\eta)u_j$. The denominator is at least $1/2$ except with small failure, and always inverse polynomial. Thus $\mathbb E S_{ij}\le 3n^{-\gamma} L_{ij}$. With small failure excepted at j,

$$
\sum_i S_{ij}/(\ell_j r_j)\le O(n^{-\gamma})
$$

by (3) of Chapter 7a on the list $P_{ji}/\ell_i$ and the denominator tests throughout the neighbourhood. On good tests S divided by h has cap $O(\eta)q_i R_j$. Use the following total initial price

$$
S_{ij}+S_{ji}+(L_{ij}-\mathbb E[S_{ij}+S_{ji}]) r_i r_j h_{ij}/C_{ij}.
$$

The unrestricted expectation is L. **After dividing out h**, the good cap is $O(\eta)u_i u_j$ by (D), and the floor is a fixed inverse power. The outgoing part totals exactly $q_i$. Put $f_i$ equal to signed target deficit (row positive, column negative) divided by $\ell_i r_i$, and $d_i=r_i f_i$. The prescribed target is $u_i+(\ell_i-m_i)r_i$. The target outside $q_i$ equals $(\ell_i-\bar q_i)r_i$. Hence its full target has unrestricted mean $a_i+\bar q_i+\ell_i-m_i=\ell_i$, and $d_i$ is centered, including contributions from outcomes that will be flagged. For the small initial relative error use $\sum P_{ij}|C_{ij}-1|=O(n^{-\gamma})$ and $1-h$ as above. In fact

$$
\sum_j \ell_j (c_{ij}-C_{ij})\le 2
$$

by multiplying the h row bound by $r_i$ and taking expectations. Hence neighbours with $C<1/2$ have **bounded total margin**, so $\sum_{C<1/2}P_{ij}/C_{ij}=O(\eta)$ by (D). The same estimate holds with the factors $r_j$ inserted except with small failure (up to a smaller power) by Chapter 7a with deterministic weights $P_{ij}/(C_{ij}a_j)$. Where $C\ge1/2$ the ordinary absolute coefficient tests and h row bound apply. Indeed the baseline sum divided by $\ell_i r_i$ differs from $\sum P_{ij}r_j$ by $O(n^{-\gamma})$ after reducing $\gamma$. On $C\ge1/2$ use $|1/C-1|\le2|C-1|$, and bound the additional h loss by the weighted row estimate. Include both source means as a relative $O(n^{-\gamma})$ error. This gives $|f_i|\le n^{-\gamma/2}$ except with small failure. The moves below use H only for the relative deficit, not the survival discount.

### Centered moves and comparison

Throughout **moves only** take

$$
P^*_{ij}=L_{ij}1_{\{c_{ij}\le2,\ C_{ij}\ge1/2\}}/\ell_i .
$$

Keep the original $\ell_i$ for incoming and outgoing flows, without renormalization. The row omission is $O(n^{-\gamma})$. This also bounds the missing identity coefficient in $1-(P^*r)_i$ on good tests. In the following move analysis P abbreviates $P^*$.

Use centered directed corrections on this support, adding from rows and subtracting from columns, in both directions, with

$$
F_{ij}= L_{ij} r_i r_j h_{ij}(f_i-B^h_{ij}),\qquad
 B^h_{ij}=\mathbb E[r_i r_j h_{ij} f_i]/C_{ij}.
$$

The price increment divided by h costs $O(H)L_{ij}r_i r_j$ on good tests, affordable on this support because the baseline after division by h is at least $L_{ij}r_ir_j/4$. The resulting map differs in relative deficits by at most $O(n^{-\gamma}H)$, except with small failure, from an ordinary unmasked step applied to the **same** deficits. Indeed the direct factors cost $O(\eta H)$ by the row bound. The change in either direction's B is at most $O(H)(c-C)$ plus superpolynomially small errors by the denominator bounds. Its weighted row sum with $r_j$ included is small by Chapter 7a, with $c-C\le2$ on this support. At all steps exceptional-event contributions to the expectations can be absorbed since all expressions stay polynomially bounded for any fixed number of steps.

For the comparison replace h by one **in the moves only**. Use exactly (1) of [Polynomial](#6c-centered-payment-for-polynomial-changes) with $m=\ell$. More explicitly,

$$
f'_i=f_i(1-(Pr)_i)+\sum_j P_{ij}(r_jB_{ij}+d_j-r_jB_{ji}).
$$

Here $P$ is the restricted kernel just specified. The identity term stays unchanged. All directed moves are centered, with the same deterministic $B_{ij}=\mathbb E[r_jd_i]/c_{ij}$. In this proof H is a deterministic inverse-power bound on the $|f_i|$ except with small failure per i. Every quantity stays polynomially bounded on every input for any fixed number of generations, including all B. Hence $|B_{ij}|\le 2H$ by positivity and the expectation of $r_i r_j$. Also $\sum_iP_{ji}|B_{ji}|=O(n^{-\gamma}H)$. Choose signs of correlations in the sum test and multiply by $d_j$, using centering. As in (2) there,

$$
|f'_j|\le C n^{-\gamma}H+ |(P d)_j| + |\mathbb E[r_j(P d)_j]| \tag{1}
$$

except with small failure. In detail $f_j(1-(Pr)_j)$ is small, the outgoing B term is small by its absolute sum and the test with deterministic coefficients $|B_{ji}|/H$, and the incoming B term differs from its expectation by the test on $B_{ij}/H$. Replacing its denominators by one in the expectation costs $O(n^{-\gamma}H)$ by $|\mathbb E[r_j d_i]|\le 2H c_{ij}$. This proves (1). Thus any fixed number of moves costs only a fixed factor in H. We will prove a power saving after a fixed block.

To justify the saving per block, compare the entire block of J moves **and one final move** with the unmasked process restarted from the true incoming centered deficits. The unmasked map propagates relative errors bounded by t outside small failures to errors $O(t)$ outside small failures, by the row estimates and the same B formula applied to the difference. Hence for any fixed block length the difference through and including move $J+1$ is $O_J(n^{-\gamma}H)$. Apply the gradient proof below only to the unmasked comparison, with no derivatives of h in its moves. At the beginning of each block the row and column sums of query differences have some fixed polynomial bound, since only finitely many previous operations occurred, including the h queries. Choose J anew to beat **that** bound. There is no need for the powers to be uniform across blocks. The saving exponent on H is fixed independently of J, as proved below. The true block output is centered, and finitely many blocks give the desired accuracy. For query sizes the possible simple route from a covered end is traced for at most L contacts. The conditional probability h uses only those contacts and the endpoint incidences. A changed contact affects polynomially many outputs by degree two on either input. No other adaptive read bounds change.

### A block of moves by comparing two outcomes

Compare two independent full samples using the coupling of Chapter 7a. Conditional on the union, string pairings and the unordered pairs of auxiliary seeds, the first outcome is generated by independent fair swaps, indexed by g. The second uses all opposite signs. Thus each $r_i$ depends on at most one sign, and each sign controls at most two such multipliers. Put $V_i=r_i^{(1)}+r_i^{(2)}$, fixed under these signs, and $Q_{ij}=P_{ij}V_j$. On any prescribed fixed spatial ball require the two initial sum tests. Except with small failure, Q has bounded row sums there, entries at most $O(\eta)$, and is reversible for $\ell_i V_i$ with inverse-power bounds. Indeed $P_{ij}\le \eta m_i m_j/\ell_i$ and $V_j\le2b_j/a_j$, with $m_j/a_j=1+o(1)$ and $m_i/\ell_i=1+o(1)$. Also $\ell_i V_i$ is bounded above by a constant. Tests below at either sample use the original unconditional probabilities. We do not condition the estimates on passing tests.

For one sign input and its g-flip use the absolute difference $T_{ig}$ of $d_i$ divided by $V_i$. Put $D_{ig}=1$ if g controls $r_i$ and zero otherwise. On the good tests for the two evaluations, exactly the product rule of (3) of [Chapter 6c](#6c-centered-payment-for-polynomial-changes) gives, entrywise,

$$
T'\le C[(Q+n^{-\gamma}I)T+H(I+Q)D]. \tag{2}
$$

Indeed keep $d_j$ intact in the first term. All other terms have an outer $r_j$ or an inner $r_i$ or $d_i$ times bounded coefficients as there. Use $r_i\le V_i$ and $|\Delta_g r_i|\le V_iD_{ig}$ throughout. A difference hitting the outside multiplier thus gives $O(H)D_{jg}$ after division at j, and a difference hitting an inside multiplier gives $O(H)(QD)_{jg}$. The same H inflated by a fixed constant works over the block. The new q demands are **absent** from (2). All dependence on q is in the T at block entrance.

The use of good tests at single flips is justified as follows. At a fixed ball and fixed number of moves each tested value is a decision tree of polynomial depth on the conditional signs. A change of a contact of the first layer is read from its single string sign. Later queries read these data and individual auxiliary seed swaps. Thus at most polynomially many g can change any answer at an input. The number of g-flips taking a bad evaluation of a given Boolean test to a good one is at most its depth. Symmetry under each swap therefore bounds the probability of a good evaluation with *any* bad one-flip neighbour by the depth times the original failure probability. Average this boundary count over the conditioning data to use the original small failure probability. Apply this to all required tests, including the inductive H bounds and both samples. There are polynomially many for a fixed ball. The forward and reverse queries of Chapter 7a give polynomial bounds on the row and column sums of the absolute differences, initially for T and also off the good tests. For a row use decision depth and the polynomial size of values, for a column use the polynomial number of actual changes and the size bound.

Fix the entrance row and column sum exponents before choosing J, using the actual incoming decision trees. No exponent for an output tree is used to choose its own block length.

Now apply (2) for J steps and multiply once by Q. For each fixed output j the Euclidean norm over g of the contribution involving D is $O_J(\sqrt{\eta}\,H)$. The final multiplication is essential. An identity-only term $H I D$ can have row norm H. Each row of $Q D$ has bounded sum because each site uses at most one sign, and maximum $O(\eta)$ since at most two sites use a given sign. Further Q powers cost constants. For the entrance T terms with at least one identity factor we need a bounded Euclidean row norm. We do **not** assume it for T. Instead split at $J/2$. With at least $J/2$ identity factors the polynomial row sum bound is beaten by $n^{-\gamma J/2}$. With at least $J/2$ moves the maximum entry of this power beats any polynomial by the cube-ball argument of [Chapter 6c](#6c-centered-payment-for-polynomial-changes), using Q and bounded row sums instead of stochasticity. If the entrance sums have bounds $n^u,n^v$, the **squared** row norm of $Q^jT$ is at most $O_J(n^{u+v})\max Q^j$ on the required ball by maximum times row sum. The reversible weight ratio costs a fixed polynomial once. Choose J sufficiently large to get

$$
\left(\sum_g |\Delta_g (P d^{(J)})_j|^2\right)^{1/2}
 \le C_J\sqrt{\eta}\,H+n^{-A-20}. \tag{3}
$$

Here $\Delta_g$ denotes a flip difference. This holds except with small failure. Even off the good event the left side is deterministically polynomial for the now fixed J, by query depth. The superscript (J) in (3) means J steps from block entrance.

For precision on concentration, use the difference of the two $(P d^{(J)})_j$ values. The global sign reversal exchanges the two samples, so their difference has conditional mean zero by antisymmetry, even when a single sample has nonzero conditional mean. Its Euclidean gradient norm satisfies twice the bound of (3) on successful tests. A Boolean-cube function f of conditional mean zero satisfies for dyadic $p\ge2$

$$
\|f\|_p \le C p\,\left\|\left(\sum_g|\Delta_g f|^2\right)^{1/2}\right\|_p .
$$

Indeed start with Poincaré, apply it to $|f|^{p/2}$, and bound the squared differences using the two endpoint powers and symmetry. Hölder gives $\|f\|_p^p\le\|f\|_{p/2}^p+C p^2\|f\|_p^{p-2}\|\,|\Delta f|\,\|_p^2$. Iterating after division proves the estimate. It integrates over the conditioning variables. Take $p=n^\delta$ rounded down to a power of two, with $0<\delta<\min(.0001,\text{current failure exponent})$, so the polynomial bound on the small failure event has negligible $L^p$ cost. For this last comparison of norms only, use unconditional centering of the restarted unmasked process. Its entrance deficits are centered, and its moves have zero unrestricted means by their own B formula. With $Y=(P d^{(J)})_j$, the second sample $Y'$ is an independent copy before conditioning. Thus $\|Y\|_p=\|Y-\mathbb E Y'\|_p\le\|Y-Y'\|_p$ by Jensen. Markov therefore gives a power saving on H, up to $n^{-A-15}$, with small failure. Its expectation against $r_j$ has the same bound by mean one and the polynomial worst case. One last move by (1) finishes the block.

The available power in p may decrease with repeated blocks. To avoid a circular choice take the **saving exponent** strictly below $\min(.0001,\gamma/2)$ throughout, and take the tail exponent smaller as often as necessary for the finite number of operations. The $\gamma$ used for the deterministic sum tests stays fixed. A fixed number of blocks thus yields the requested accuracy. Combine with the comparison, move costs and original positive prices to obtain the raw statement. Each fixed-radius continuation uses only polynomially many prices and tests. A changed observation propagates in such a radius so the one-change bound persists. The expectations in every move are deterministic unconditional constants. ∎

## 7e. One realization, signed error and exactness

Test the **actual** raw floor and the cap **after** dividing by h.

### Local exception sets

Flag each position where the raw estimates fail, including row error and incident floor or cap failure. The indicator is determined by polynomially many queries at every input and changing any one independent seed alters polynomially many indicators. Indeed a real price is a deterministic expression in a fixed spatial ball of observations, with expectations treated as constants. Chapter 7a proves the query and one-change bounds for those observations, including the short circuit designation. The bounds on the powers are fixed before the following radius R is chosen.

For any fixed R there is a **single** outcome in which each R-ball has at most $n^C$ flags, with C independent of R. For one ball the event Z of no flag has probability at least $1/2$ by the small individual failures. Suppose an input has at least s flags there. Take the union of the queries certifying s of them. Its size is at most $s n^a$ for a fixed a. Every input in Z differs on at least $s/n^a$ of these coordinates, increasing a also to bound the number of flags changed by one seed. Indeed replace only these coordinates in the input in Z by the original values. This restores the s flags. Hence the convex distance to Z is at least $\sqrt{s}/n^{3a/2}$ by using equal normalized weights on this list. The [Talagrand convex distance bound, e.g. Cook Theorem 1](https://sites.math.duke.edu/~nickcook/talagrand.pdf#page=2), gives probability at most $2\exp(-s/(4n^{3a}))$. Take $C>3a+3$, then union over all balls. No independence between nearby flags is assumed.

For the rare version impose additionally the following tests when a distinguished set of $r\ge 2^{n/2}$ nonmark rungs is used. At any fixed distance of them require fewer than $r n^{-E}$ flags for any fixed E, by expectation and Markov. Keep the sums of prices and concentrated contacts over the rungs, with any fixed signs, within $r n^{-E}$ of their expectations. Indeed each sum has variance at most r times a polynomial. For a resampling at a single independent seed at most polynomially many summands change, each of polynomial magnitude. At any input at most r times a polynomial seed indices can affect the sum, by the decision trees. For the Efron–Stein bound, resampling seed j can change the sum only if j is queried on the old input or on its resampled version. By read symmetry these two events have the same probability. Summing gives at most twice the expected number of distinct queries, at most $r n^{O(1)}$. Multiplying by the squared worst change gives the stated variance. Chebyshev suffices. Thus these requirements hold together with the ball tests. Use the surviving rungs, at most r in number, with zero summands on removed rungs. In particular $\mathbb E[d_0 D]=dT$ and raw expected actual price equals the A1 price. Thus the raw change in $\Delta$ has the required accuracy. This uses one fixed signed list, with no test at deleted sites.

### Repairing flags without trusting their baseline

Write $u_i=R_i+q_i$, between $n^{-.76}/2$ and two. The following proof tolerates deleting a bounded number of incidences at each position from the graph if the remaining minimum degree is linear and a raw table has already met the corresponding estimates off flags. In the rare setting do not use crossings for redistribution. Choose a small constant $\zeta<\min(.02,c/4)$ where $n^{-c}$ is the cap exponent in [Chapter 7d](#7d-payment-on-a-sampled-layer).

Enlarge the flags to a set B such that every outside position has at most $O(n^\zeta)$ neighbours in B. Here and below all ball exponents are fixed independently of the final smoothing radius. Put $B_0$ equal to the flags and $B_t$ its cumulative enlargement at step t by all vertices with at least $t\lceil n^\zeta\rceil$ neighbours in $B_{t-1}$. A newly added position has at least $\lceil n^\zeta\rceil$ neighbours in the preceding **new** layer, by subtraction. No new layer can occur beyond a fixed t. Indeed for fixed t, the union of the last t layers within distance t of a candidate vertex has polynomial size at most $n^{C+O(t)}$. Trace backwards just the required subsets, including the initial layer. Each successive backward set must have size at least $n^{\zeta/2}$ times the current size, because the induced cube on their union has average degree $O_{C,t}(\log n)$. The initial layer in that ball has at most $n^C$ vertices. Taking $t>2(C+2)/\zeta$ gives a contradiction. Thus B has the claimed boundary property. The same backwards count, or just enlarging the radius by t, gives the same polynomial local bound on B up to a fixed factor in the exponent. For the initial flag estimates one takes R large enough for all these arguments.

Inside B there is an order with at most $\lceil n^\zeta\rceil$ earlier neighbours per position. Repeatedly peel vertices of degree at most this threshold and reverse the removal order. A nonempty unpeeled set would have minimum degree at least $n^\zeta$ and hence in each successive ball from one of its points would grow by a factor at least $n^{\zeta/2}$ for any fixed number of steps, again by the induced-edge bound. This contradicts the polynomial local bound after a fixed number of steps. This argument works on B even when it has exponentially many vertices globally.

Keep the raw table off B (both endpoints outside). On all supported incidences touching B give a tiny positive floor, of $n^{-58}$. Process B in the stated order. At each i give its remaining demand uniformly to all allowed later neighbours, including all outside neighbours, avoiding rare crossings and all $h<1/2$. At most $2/\tau$ further choices are lost by the weighted row bound. There are $\Omega(n)$ choices. Each i previously received at most $O(n^{\zeta-1})$ plus floor payments, which is $o(u_i)$. Its new entries have size $O(u_i/n)$, hence product ratio $O(n^{-.24})$ apart from the tiny floor. Division by h costs at most two on these large payments and at most $1/\tau$ on the tiny floor. At an outside position the lost raw payments are at most $O(n^{\zeta-c})u_i$, since they met the good estimates there. The new ones have total $O(n^{\zeta-1})$ plus floors. Thus the interim table is positive with inverse-power floor, inverse-power product cap and row errors relatively small by a fixed power at B and its neighbours, and elsewhere at most the old accuracy and inherited errors.

Smooth just the errors at this exceptional set. Use the interim table normalized by its row sums, dropping rare crossings for this kernel only. Its normalized rows are reversible for weights comparable to u and have inverse-power cap. Send the signed errors (plus for rows, minus for columns) for a fixed number J of steps with the signs of [Chapter 7d](#7d-payment-on-a-sampled-layer). Reversibility keeps the cost on each entry relatively small by a fixed power. The residual at any vertex is bounded by the maximum J-step entry times a fixed polynomial independent of J by the local bound on sources. The cube-ball argument makes this smaller than any prescribed inverse power, taking initial R larger than J plus the enlargement and peeling depths. This acts relatively on actual prices, hence leaves the floor and the underlying cap with slack. Use incoming and raw accuracies a few powers higher to absorb their inherited errors. Near rare crossings the discarded raw values cost only polynomial per flag and the enlargement is of bounded radius, so choose E larger than those fixed losses. This completes the repair. ∎

### Return to exactness

Write the repaired price as $Vh$. Only incidences meeting the bounded enlargement of flags can have changed **crossing** price in this repair. The polynomial cost for each flag includes all such incidences and the worst unrestricted values. Choose the distance of the rare test after fixing enlargement depth and E after this cost. Take A1 and raw accuracy several powers higher than the requested accuracy. The same selected D has the stated no-short-circuit property and no port incidence.

Correct both totals exactly at this point, dividing the signed error over at least $r/2$ surviving crossings first (use the sign at the endpoint of the fixed half), then working on the physical graph. Use accuracy beyond $b_*+k_{\rm phys}+20$, increasing for lost powers. Since $h\ge\tau$, the resulting V retains an inverse-power cap and the actual prices an inverse-power floor. No subsequent use of the heavy list. Indeed globally b is balanced and each nominal contact contributes equally to both shores, so the other half then has discrepancy zero too. In the ordinary regime apply physical transport directly. See [Parameters](#appendix-a-choice-of-constants-and-quantitative-margins) for the $b_*=60$ allowance. This proves B. ∎

## 8. Protecting transport and removing all returns

**Target.** Make a path forest, including exposed ports as singleton stops, with at most $n^{.80}$ positions per component. On the slots left free obtain an exact unit table on **every** legal nonreturn with fixed inverse-power upper bound and floor, zero on all returns. In each working graph keep at least $n^{.20}$ working neighbours with a free slot at each exterior vertex, and polynomial transport robust to later bounded local deletions preserving a sparse protected set S. In the rare case the nominated rungs of Chapter 5 still have free blocks. We need this precise strength for Chapters 9 and 10.

Choose the seed and wire set S after B, before final erasures. Use the clean working graph (whole unused blocks only, no system ports), but allow **every** exterior vertex, including a port, as a starting point in the attachment test. Do not require the initial bank to be sparse at the eventual seed depth. Forbid every neighbour within $2L+3$ steps along the current D and marks in the attachment tests. There are $O(n^{.79})$ exclusions per position, fixed before seeds. At each noninitial step and the first step use only clean children. The original bank has bounded effect on each such star by its radius-one bound. Split the directions into d disjoint linear classes (here d denotes depth only), splitting the first into $\lfloor n^{.12}\rfloor$ groups. Keep all allowed children. Lists of flipped coordinates are recoverable. Use independent luck of probability $\tau/3$ at physical vertices. Within one group the first generation has at least $n^{.10}$ lucky children and later stars at least $n^{.20}$ except with probability $\exp(-n^{\Omega(1)})$, by binomial estimates and polynomial tree size.

Take seed proposal probability $n^{-p_s}$, delete proposals with competitors in a fixed s-ball. Take $p_s>s+2$ with extra slack for proximity. Choose d with $.10+(d-1).20>p_s+2+2s+2$. Since a ball of radius $2s$ has $O_s(n^{2s})$ positions, the lucky tree from each group gives more than $n^{p_s+2}$ leaves with disjoint s-balls by greedy selection. Their independent survival probabilities exceed $n^{-p_s}/2$. One path per group gives disjoint paths after the start, because the first coordinate flipped remains in the symmetric difference and identifies the group. Use all $n^{.12}$ groups up to floors, giving in particular at least $n^{.10}$ paths. The first-step groups have order $n^{.88}$ available moves before the $O(n^{.79})$ exclusions. Means after thinning are of orders $n^{.12}$ and $n^{.24}$ at first and subsequent generations. By Markov on the failure probability over luck conditional on the proposals, the bad-seed tests at starts have stretched exponential tails. They read polynomial balls and thus can be avoided jointly by the local lemma. For rare proximity a proposal probability conditional on avoiding the tests increases by at most a factor two. Omit the tests reading it from the conditioning in the numerator and bound their conditional success below by the local lemma product. Hence Markov still gives the rare bound on seeds in the predetermined enlarged rung neighbourhood. Every generation uses a fresh coordinate class and each fixed-start history is recoverable from its endpoint, so the binomial estimates within one tree use distinct physical trials. No independence between tests at different starts is needed. The radius for near ends of wires depends on the bridge dispersion length and the mate enlargement, independently of d.

On these seeds join j to $2j,2j+1$ modulo their number, omitting loops. Take one list per working graph. Apply [Network Lemma 4](#lemma-4-independent-connectors) on the clean graph of [Tools](#transport-facts-used), with singleton seed groups and at most four incidences per seed including multiplicity. Use physical vertices as states. Degrees are $\Theta(n)$ by bounded bank occupancy, so simple walk is reversible with stationary weights comparable to uniform, one-step cap $O(1/n)$ and bounded column sums of every power. The [ball estimate](#ball-estimate) gives the l-step bound. The clean counting Poincaré inequality gives lazy mixing within a factor two at polynomial time t by the same comparison as on H in Chapter 4a (the degree factor is $O(n)$ and $\log N=O(n)$). This gives both bridge comparisons for length $3t$. Choose the required wire radius enlarged by one for mates, and rare proximity precision first, then dispersion l, separation s, proposal power and depth. Wires can share prescribed ends. They need no parity restriction and are only for energy comparison.

For rare proximity to within fixed distance f of rung ends, include mates by counting wire vertices within $f+1$. For a given seed set the expected count of interior visits there after bridge avoidance is $O(r n^{f+2} t\eta_l)$ by (2) of Lemma 4. Choose l large enough also for this to beat the requested bound with spare powers. Near visits come from seeds within $f+l+2$, with $O_l(1)$ distinct positions per seed, covered by the earlier seed proximity test after increasing $p_s$. Use Markov for interiors and combine both halves. These requirements are independent of attachment depth. The wires need not meet the attachment exclusion. Nominate all their blocks, including seed blocks and mates. Wire contacts themselves can never be returns once these blocks are unused, since they are between distinct isolated blocks. The diameter and total size of the marked tree from a start do not enter the old bank radius.

**Repayment.** This is the second sparse change. Write $u=b-d_0\deg D$ before this edit and $u'$ for the new nominal demand. Use B's actual discounted price after tiny correction, floor $n^{-b_*}$ (increase $b_*$ once for slack). At S clear meeting D contacts and actual prices, restore $n^{-b_*-5}$ on affected incidences. The old actual floor exceeds the restoration, and $u'\ge u$ since D only loses contacts. Hence the deficits against $u'$ are nonnegative, at most $u'_i$ and supported within one step of S. Apply [sparse redistribution](#sparse-redistribution) with $X=S$ including mates, $m=u$, $m'=u'$ and $\mu=\tau$. Bounded occupancy at radius two holds by the wire selection. Each internal working star loses only boundedly many sites to bank and S and needs no listed-chord exclusion. For the final exclusion use the margin bound, excluding $h'<1/2$ for the **new** discount, capitalizing on $\sum u'_j(1-h'_{ij})\le1$ and $u_j\le u'_j$. At most two in total old neighbour margin is lost this way, since $\sum_{h'_{ij}<1/2}u_j\le 2\sum_j u'_j(1-h'_{ij})$. Thus available weight is $\Omega(n^{.24})$ and excess per receiver $O(n^{-.24})u_j$. The excess has bounded total mass in each required smoothing ball by the same lemma and the enlarged wire radius. The old actual table restricted to unaffected internal edges has sums $(1-o(1))u_j$ there, since each star loses boundedly many entries and $V_{ij}h_{ij}\le n^{-c_*}u_i u_j$. Smooth on this table, then in the rare regime spread the signed discrepancy first over the at least $r/2$ untouched surviving rungs, using the sign in Chapter 5. Complete by physical transport inside the working graphs, with these tiny changes together below $n^{-b_*-15}$ per edge. Choose the proximity exponent for S larger than $2k_{\rm phys}+2b_*+50$. The only new signed discrepancy is at edited rungs. A nomination meeting S still has no concentrated incidence. There is no charge for changes of h elsewhere since the old **actual** prices were retained until this calculation. Divide the result by h'. On unaffected old entries [Discount](#7c-reference-erasure-and-survival-factors) costs a factor two in product ratio, on new star entries at most two, and on tiny errors at most $1/\tau$. S endpoint factors are one. Both product and floor remain inverse powers. Only S needs sparseness beyond this smoothing radius, including the root approach radius needed to avoid S. The tiny transport may use the entire original surviving physical graph, even at S.

**Geometry and final table.** Apply [Last exposure](#8a-last-exposure-with-exact-conditional-factors). For geometry, in the reference law mark independent lucky vertices as above and at each position with no available slot designate one incident D contact. Erase it if at least one of its designators is lucky, then top up independently to $\tau$. This gives independent erasures since each vertex designates at most one contact and each contact has at most two designators. The chance of a forced deletion is at most $2\tau/3$. Conditional on no forced deletion of a given edge with force probability q, use independent top-up probability $(\tau-q)/(1-q)$. Every lucky vertex has an available slot. Hence the *existence* tests for the disjoint access paths and $\ge n^{.20}$ surviving working neighbours have the required probability over erasures alone. Failure to cut any given L-segment of consecutive distinct D contacts has probability $\le e^{-\tau L}$. Include cyclic segments. The local star and access tests have fixed spatial radii, and an edge occurs in polynomially many segment tests by degree two. In [last exposure](#8a-last-exposure-with-exact-conditional-factors) take $J=2\lfloor .76\log_2 n\rfloor$ erasure rounds, one full dyadic pass for each of the two matchings, with dummy stages if needed. Use [sequential Markov](#sequential-exposure) with $a_t=n^\gamma/(2J)$, where all the initial geometry failure probabilities are at most $\exp(-n^\gamma)$ for some common fixed $\gamma>0$. At a fixed history the free-continuation probability for a geometry test uses only unresolved signs on its original list in the present round. Its reverse occurrences therefore do not increase. The new bad tests have stretched-exponential tails and are avoided by the variable local lemma together with all current payment and signed tests of [Chapter 8a, Section 4](#4-joint-choices-and-iteration). At the last round each failure indicator is at most $\exp(-n^\gamma/2)$ and so is zero. There are no short circuits to start with, nor can deletion introduce any. Hence every remaining path has fewer than L contacts and at most $2L+2<n^{.80}$ positions for sufficiently large n.

Every final self incidence joins neighbours within the forbidden attachment distance of the **pre-S** graph. Thus the disjoint successful paths from each live start lead to seeds in the final supported graph, and still do so after bounded deletions in fixed balls covering the depth, provided S is untouched. There are $n^{.10}$ disjoint choices after a given start, so some choice survives. For a doubled free hole both slots are interchangeable on these nonreturn edges. Choose one slot at each S position to carry the wires. For the other slot at a seed include an actual attachment or a length-two connection through a common live neighbour. No appeal to robustness under an arbitrary matching of forbidden edges is being made.

For clarity, the Poincaré bound follows by comparing any function to the average at the representative seed slots. Attachments cost polynomial congestion by fixed physical radius and degree. The seed walk taking $2j$ or $2j+1$ has uniform stationary law and all transition probabilities at least $1/(2m)$ after $\lceil\log_2 m\rceil+1$ steps on m seeds by counting binary strings. Telescoping along the walk bounds unweighted seed variance by $O(n^2)$ times seed energy. Wires are of polynomial length and bounded congestion. These support paths may overlap. They compare energies and are never required to be simultaneously assigned. These factors and the maximum polynomial attachment load give a cost exponent $k_U$ independent of the later deletion radius. Include the five extra powers for signed transport in [Chapter 3](#3-selection-and-transport-tools) in $k_U$, increasing it for constant factors. There are seeds in each working graph by the successful path tests. Each shore there has at least $2^{\Omega(n)}$ free slots by neighbour counts.

Finally restrict to positive positions, split entries equally over free slots and resolve signed error on the designated rungs, then by supported transport in each working graph. At most a factor four is lost to splitting entries, and a bound $r n^{-A}$ becomes $O(n^{K-A})$ per rung. Choose the last-stage accuracy after $k_U$, K and the final floor exponent. No correction touches a self pair. There is now one exact table with the bounds above, with the stated robust transport for a sufficiently large prescribed deletion radius, and all original marks retained on whole exterior blocks. The system boundary is unchanged. ∎

## 8a. Last exposure with exact conditional factors

Use the **post-wire** D and initial h, u and $\lambda$ of Chapter 7c. Throughout the exposure $\lambda$ is fixed. We require the underlying initial V to satisfy the product bound on u and the actual price $Vh$ to have exact margins u, with fixed inverse-power floor. These are proved before the exposure in [Chapter 8](#8-protecting-transport-and-removing-all-returns).

### 1. Conditional data

Here U denotes the ultimate free multiplicities in the independent reference erasure. For fixed post-wire D and its original means u keep $\lambda_{ij}=\mathbb E[U_iU_j]/(u_i u_j)$ unchanged throughout. Use the route predicate $\mathcal C_{ij}$ of [Chapter 7c](#7c-reference-erasure-and-survival-factors). The only potentially random inputs for one contact test are absence bits on the two endpoint stars and along the unique candidate interior within L steps from a covered end. Each bit is on only polynomially many of these lists, by degree two and the at most n adjacent physical choices at an endpoint. A fixed prior history changes means and probabilities on the same lists. Exposed zero-demand vertices can never revive, by nonnegativity.

### 2. A single bisection, including zero outcomes

Split D into two ordinary matchings, possible by degree two and bipartiteness. Resolve each by fair bisections of its absence probabilities, one matching at a time. At a step restrict to live positions. New means are $\mu_i r_i$, $0\le r_i\le2$, mean one, with one bit per position, used by at most two positions. Live means are at least $\tau$. Write $h^0=H^t,h=H^{t+1}$. Then $E[r_i r_j h_{ij}]=h^0_{ij}$, even on disappearance. Indeed with child means $\mu'_i=\mu_i r_i$ we have

$$
\lambda_{ij}\mu_i\mu_j r_i r_j h_{ij}
 =\mathbb E_{\rm child}[U_i U_j(1-1_{\mathcal C_{ij}})].
$$

Both sides vanish if either child dies, regardless of the convention $h=1$ there. Averaging gives the parent expression. Thus a live edge of zero parent factor cannot acquire positive actual mass. Here and in the moves E is over the fresh unrestricted signs with the fixed prior choices. Put in Z all D pairs and rare crossings. On all other pairs $E r_i r_j=1$.

Suppose underlying V has $V_{ij}\le\eta\mu_i\mu_j$, $\eta=n^{-e}$ with fixed $e>0$, and $\ell_i=\sum V_{ij}h^0_{ij}=\mu_i(1+O(n^{-A}))$. Start with raw payment $V_{ij}r_i r_j h_{ij}$ and targets $\ell_i r_i$. Put $P_{ij}=V_{ij}/\ell_i$ only off Z where $h^0\ge1/2$, zero elsewhere. The full normalized kernel has row sum $1+O(\eta)$, and P loses $O(\eta)$ by Chapter 7c and bounded degree of Z. Indeed off D the sum of $V_{ij}(1-h^0_{ij})$ is at most $\eta\mu_i$, while the boundedly many terms on D cost $O(\eta\mu_i)$ using $H^t\le4$. The off-D mass omitted at $h^0<1/2$ is at most twice the corresponding loss. These estimates use the underlying V even at a live zero of the actual price. For deterministic $|v_j|\le1$,

$$
\left|\sum P_{ij}(r_j-1)v_j\right|\le n^{-e/4}
$$

except with probability $\exp(-n^{\Omega(1)})$ by bounded differences (maximum coefficient $O(\eta)$, bounded row sums, two positions per bit). This applies also to the full kernel. At a live child the replacement of 1 by h inside the full row average with factors $r_j$ costs $O(\eta)$ by the new row bound including Z by size. Thus the signed relative deficit $f_i$ (sign $s_i=+1$ on rows and $-1$ on columns) is $O(n^{-e/4})$ with that tail. Set $f_i=0$ at a dead child, $d_i=r_i f_i$ everywhere. Then $E d_i=0$ exactly.

On the move support send from i to j the centered signed quantity

$$
V_{ij}r_i r_j h_{ij}(f_i-B^h_{ij}),\qquad
 B^h_{ij}=E[d_i r_j h_{ij}]/h^0_{ij}.
$$

Multiply by $s_i$ when adding to the price. Both directions are sent. This preserves centering and zero prices. All unrestricted quantities for fixed numbers of steps are polynomially bounded even on failures because denominators used here are bounded below, and the f update at a live child cancels the outside factor $r_i$. Write H for a bound on $|f|$ with the individual tail above, down to any required inverse power. Then $|B^h|\le2H$. The move costs $O(H)$ relative to the original raw entry on successful tests. Individual bounds may be used throughout fixed balls by polynomial union bounds, without conditioning the definitions of B.

### 3. Verification of the block argument for one round

For a comparison block restart from the true d. Use h replaced by 1 **in the moves only**, with $B_{ij}=E[d_i r_j]$. For the same input the B difference is $O(H)(1-h^0_{ij})$ plus a negligible error, by nonnegativity and the two denominators. The resulting relative updates differ by $O(\eta H)$ on good tests by the weighted stopping bounds at both parent and child and $r_j\le2$. The comparison map propagates differences bounded by t with the indicated tails to differences $O(t)$ with such tails, by linearity, bounded row sums and bounded factors. This includes zero children with f convention. Hence over any fixed number of moves, including the final move after J comparison steps, the final relative difference is $O_J(\eta H)$ apart from negligible tails.

For the comparison process the exact identity is

$$
d'_i=d_i(1-(Pr)_i)+r_i \sum_j P_{ij}(r_j B_{ij}+d_j-r_j B_{ji}).
$$

It holds at zeros. The sum of $P_{ij}|B_{ij}|$ over j is $O(H n^{-e/4})$ by taking deterministic signs of the correlations and using $E d_i=0$ in the row test. For incoming B replace $r_j$ by one using the same test, obtaining $E[r_i(Pd)_i]$. Thus to save a power in the relative error it suffices to bound $Pd$ after J moves. Through any fixed block the crude bound is $O_J(H)$.

Here are details justifying that saving, conditional only on the deterministic starting data of the bisection. Put $T_{ig}=|\Delta_g d_i|$ for bit flips and let U indicate which bit controls each multiplier. At both evaluations impose the good bounds just used and $|1-(Pr)_i|=O(n^{-e/4})$. On the ball of radius $J+2$ this costs a polynomial factor in tail probability, also over all relevant flips because the fixed lists are polynomial. By taking differences of the identity, using that B is deterministic, one has entrywise

$$
T'\le C(P+n^{-e/4}I)T+C_J H(I+P)U .
$$

No estimate on a derivative of h is used. Each row of $PU$ has bounded sum and maximum $O(\eta)$, so after a final P the source terms have row Euclidean norm $O_J(\sqrt\eta H)$. At block entrance both row and column sums of T are polynomial by the fixed list sizes, reverse occurrences and polynomial values. Fix those powers **before** J. For terms with at least $J/2$ identity factors the small coefficient beats the row bound. Otherwise an entry of $P^l$, $l\ge J/2$, is at most

$$
O(n) (C_J\sqrt{\eta\log n})^l .
$$

Indeed restrict to a polynomial cube ball, conjugate by $\sqrt{\ell}$, and split the symmetric matrix with entries $\sqrt{P_{ij}P_{ji}}$ by a degeneracy order (every induced subgraph has average degree at most the log base two of its size). Cauchy gives norm $O_J(\sqrt{\eta\log n})$ for each part from bounded row sum of P and $O_J(\log n)$ forward neighbours at each tail. Undo the conjugation once. Multiply the resulting maximum by the entrance column sum, then use the entrance row bound to bound the squared Euclidean row norm. Taking J large gives the gradient bound for each $(Pd)_i$ of $O_J(\sqrt{\eta}\,H)$ in Euclidean norm, making the entrance term smaller than this by choosing J for the prescribed inverse-power target.

For completeness, for centered g on independent signs and dyadic p,
$\|g\|_p\le C p\|\,|\Delta g|_2\,\|_p$.
Use the sign variance inequality on $|g|^{p/2}$, the two endpoint derivative bound, flip symmetry and Hölder, giving $\|g\|_p^p\le\|g\|_{p/2}^p+C p^2\|g\|_p^{p-2}\|\,|\Delta g|_2\,\|_p^2$. Divide by $\|g\|_p^{p-2}$ and iterate down to the centered variance inequality. Take p of sufficiently small positive power below $n^{e/8}$ and below the tail power to absorb the worst-case polynomial norms. Since $Pd$ is centered, it is at most $H n^{-e/4}$ with the required tail, and the expectation against $r_i$ also satisfies this up to constants. One extra step and the comparison therefore improve H by at least $n^{e/8}$ for large n. Restart a fixed number of times, choosing each new J after the incoming list powers. The tail exponent can shrink finitely many times. This proves the last step to arbitrary precision without assuming a polynomial bound uniform in J for the *output* lists.

### 4. Joint choices and iteration

The formulas read bounded-radius compositions of the fixed lists in [Section 1](#1-conditional-data). Bounds on reverse occurrence are polynomial even for these compositions. Along Z there are no moves, and the sum of signed crossing changes in concentrated and actual flexible entries has mean zero. Use the same absence signs for every simultaneous test, including access and geometry. Each summand is bounded, has polynomial read and reverse lists and is centered before the tests. Partition into batches of a sufficiently large fixed polynomial size, adding zeros if necessary. For batch size $n^B$ the sum of squared bit oscillations is $O(n^{B+C})$ with C independent of B, by summing read counts then using the maximum reverse count. Thus arbitrarily small fixed inverse-power accuracy per batch on average has stretched exponential tails. These tests and the geometry tests in [Chapter 8](#8-protecting-transport-and-removing-all-returns) are simultaneous by the local lemma. Carry conditional geometry failure probabilities as specified there.

Update V by multiplying by $r_i r_j$ and the relative correction on both directions together. When h vanishes keep this underlying update with a zero correction if necessary, unless a vertex dies. The margin errors inherited from $\ell$ are relative and add at most a fixed inverse power per step. Product ratios telescope, with $1+o(1)$ total cost over $O(\log n)$ steps. On surviving pairs the final margin factors are at least $1/2$ individually relative to their initial values. On a final supported pair both ends have survived and the final factor equals $1/\lambda$. In detail the actual final price is the initial underlying V times $(U_i/u_i)(U_j/u_j)$, the product of the relative move factors and this single $1/\lambda$. Initial V dominates the initial actual floor since $h^0\le1$ at the start of the whole exposure. Thus the loss from the last factor is at most $2/\tau$, with no power of this loss per bisection. Every live short return instead has final factor zero. Signed half errors add over steps by actual centered crossing increments, never by absolute summation over a half. This supplies precisely the supported approximate table required for the last exact transport. ∎

## 9. Terminal options and rare crossings

Take the single output Q of [Chapter 8](#8-protecting-transport-and-removing-all-returns) and private approaches of [Bank](#4-physical-resources-and-decoding). Use a fixed $0<a<.001$ below half the exact slot cap exponent and an old floor $n^{-\beta}$, increasing $\beta>5$ as needed. The free slots have a partial pairing P through paths, with unused ports singleton roots. No Q entry joins P mates. Call the support edges retained with dedicated approaches **terminals**. We need two option families at every surviving slot x, of one common fixed length l before their terminal step.

* Type 1 follows l ordinary support edges, then a terminal edge.
* Type 2 follows l ordinary support edges each followed immediately by P, then a terminal edge.

Each reached slot (before following P, if applicable, and including the final arrival) lies on a distinct P pair different from the starting component. Paths in a family have disjoint nonstart pairs. A P step may cross the partition. In the rare case ordinary and terminal steps must be internal. In both cases all resources for the terminals themselves will be simultaneously installed.

### 1. Simultaneous terminal choices

Let each internal supported old edge e between paired slots of different paths be a candidate. Here “internal” restricts **contacts** to a working half only in the rare case. From x the row and y the column choose a list of $\lfloor n^{.82}\rfloor$ pairs of possible approaches. Here an approach resource means a newly occupied block, a consumed root or a requested gate target. The exterior starting slot is reserved for a possible future shift and does **not** count as an occupied resource. Each element avoids both entire endpoint paths except for the initial occurrence of its own starting slot (even its twin or mark mate is forbidden), and S except for starts. All its resources, including roots and target gates, are disjoint even over the list. For a terminal near S it suffices to exclude S blocks within the fixed approach reach, by the S radius choice. Such blocks can have no resource on the already occupied network. Greedy construction excludes $O(n^{.82}+n^{.80})=o(n^{.85})$ positions plus O(1) local S blocks within the fixed reach. Fixed root paths at already banked targets are private and cannot touch exterior paired paths. A uniform list element uses a resource in any fixed old component with probability $O(n^{-.02})$. These lists need not be simultaneously installed across candidates.

Fix a physical edit radius $R_1$ as in [Section 2](#2-actual-edits-repayment-and-exactness), and larger separation than twice it plus twice the approach footprint plus 20. Propose each candidate with probability $\xi=n^{-p}$ and independent uniform list element. Keep candidates with no other proposed conflict. Conflicts include proximity, shared endpoint component and **any** listed approach of one meeting an endpoint component of the other in either direction. These fixed relations have polynomial degree with exponent independent of p and walk length. In fact one component has $<n^{.80}$ vertices, a site is in lists from starts within a fixed radius, and there are at most $2n$ choices per starting slot. Let $C_0$ dominate also the polynomial numbers of proposals that could touch any one component, and components or conflict statuses influenced by one proposal. Choose $p>C_0+20$, enlarged for rare sparseness. The surviving choices have disjoint resources and retain both endpoint paths.

**Tests for every old or prospective new start x.** Form two unrestricted laws of l steps then a last candidate step. For an old positive slot use Q restricted to internal contacts with paired target, normalized (this also works from a root). It loses $O(n^{-2a})$ per step by bounded port occupancy in a star and at most two rung slots. For a slot currently occupied by D that might be freed, use the uniform first step to old paired internal neighbours excluding the whole old component of x. There are $\Omega(n^{.20})$, as the component has at most two free slots. For type 1 continue from the slot just reached without a P step. For type 2 follow P after each of the l steps, even across a half boundary. In either case take the final step as an ordinary contact. Write $C_0(x)$ for the starting component just here. Require the l arrival components and the final arrival component to be distinct and different from $C_0(x)$. The departure component of the terminal is the l-th arrival component itself, also when a P step intervenes. It is counted just once. This restriction costs $O_l(n^{-a})$ by the cap and two endpoints per component. In the unrestricted laws the suffix upper bounds below do not condition on any history rejection.

The one-step bound is $O(n^{-a})$. A prospective start uses its uniform rule only for the first step. The rest uses the old Q laws. Only the one-step cap is needed from that first distribution, since a long suffix gives dispersion uniformly in the first arrival. After the first step, any fixed t-step product has point bound $(C_t\sqrt{n^{-a}\log n})^t$. Restrict to the polynomial set reachable from the start by those t steps, including mates. The contact matrix splits into two parts by a degeneracy order of the bipartite slot graph (bounded multiplicity on cube edges). Each part has a row or column bound $O_t(n^{-a}\log n)$ and the other $O(1)$, using double stochasticity before restriction. P acts by partial isometry. Thus the point bound holds despite possibly large physical P distances.

Take l even, large after p and $C_0$. For every start and suffix of between $l/2-2$ and l ordinary steps before the final step, require at most $2\xi$ mass ending on a proposed edge. Each coefficient of this sum of independent bits is at most $n^{-\Omega(a l)}$ by the point bound, and their total is at most one. Missing candidates count as zero. The failure probability is at most $\exp(-n^2)$ by bounded differences. For a prospective start the same bound uses one fewer old step when necessary. For the lower tests count mass of simple successful histories whose candidate is kept and whose reached components at indices above $l/2$ are untouched by **any proposed** resource list element actually drawn (not the union of possible choices). Its expectation is $(1-o(1))\xi$. Conditional on a specified terminal proposal the costs are its conflicts $O(\xi n^{C_0})$, its own resources $O_l(n^{-.02})$ and the interfering others $O_l(\xi n^{C_0})$ besides simplicity. For the one-proposal oscillations, a history is influenced only by the variables at its candidate, its conflicts or the lists that can hit its late components. Charge the total oscillation over variables by summing these counts against history mass, giving $O_l(n^{C_0})$. For one variable only polynomially many candidate statuses or late components matter. Each has probability $n^{-\Omega(a l)}$ to be encountered late. Thus the sum of squared oscillations is at most $O_l(n^{2C_0-\Omega(a l)})$. Require lower mass $3\xi/4$, with failure below $\exp(-n^2)$.

For each possible first or subsequent step law bound the mass entering components touched by proposed resources by the sum of their individual hit masses. Here a component is touched precisely when some resource uses one of its blocks or a singleton root. For the one-step upper test group all hits of the same proposal into one indicator-weighted mass, summing over the proposal variables. These are independent nonnegative variables bounded by $O(n^{-a})$ since each realization touches boundedly many components. Their sum has expectation $O(\xi n^{C_0})$. Exponential Markov after dividing by the maximum (use $e^x\le1+(e-1)x$ on $[0,1]$) gives mass at most $n^{-a/2}$ with stretched exponential tails. All tests have polynomial dependency because l, the physical radii and the component size powers are fixed, and the slot graphs have polynomial degree in both directions. Impose together by the local lemma. In the rare case the expected number of active edits within any required fixed distance f of rung ends is $O(r n^{f+O(q'+1)}\xi)$ even after conditioning, using the conditional single-proposal estimate in [Chapter 8](#8-protecting-transport-and-removing-all-returns). Choose p first for the desired $r n^{-E}$ bound and use Markov. The number of tests involving a bit may grow polynomially with l without changing the factor two in that conditional estimate.

Early interference now loses at most $2l n^{-a/2}\xi$ by the suffix tests, leaving $\ge\xi/2$. Forbid one additional component. The loss is $O_l(n^{-a}\xi)$ at early indices by the same suffix argument, and $n^{-\Omega(a l)}$ at late ones. Hence greedily extract at least $n^{a/3}$ options of each type with mutually disjoint **other** components within each family. No safety condition on the starting component was used except avoiding its own revisits. This is essential when the start is inside a path about to be split. Terminal contact selection is shared by all starts and both tests. In particular the terminal's two endpoint components both belong to the disjoint nonstart list, namely the last two arrivals. Install both approaches in default state and reserve both even if just one side is eventually shifted.

### 2. Actual edits, repayment and exactness

Install the kept approaches in default state. Each uses whole blocks and unused ports, apart from its exterior start which is not yet consumed. Delete the D contacts incident to removed blocks. Let “old” now mean surviving previously free slots and “new” surviving exposed slots. Every old pair that remains paired together lies on an uncut path. Deletion cannot join two old paths. In an option the nonstart components are untouched and the start's new component is contained in its former one. This is why it is safe to use the selected options for every remaining start.

Restrict Q to old surviving slots. Give every internal new-new nonmate incidence a floor $2n^{-\beta-4}$. Give the remaining unit demand of each new slot equally to all internal old neighbours other than its new mate. There are still $\Omega(n^{.20})$ by the star test and sparse deletions. Every desired first edge is included. Each added old-new entry is $O(n^{-.20})$ and at least a constant times $1/n$. At an old slot loss to removed old slots is $O(n^{-2a})$ and gain from new neighbours is $O(n^{-.20})$ since locally only boundedly many slots change. Total absolute error per prescribed ball is bounded by a constant times the number of nearby edits, since each deleted or exposed slot has total mass at most one. The signed total is zero globally by internal default contacts and removing both ends from the D ledger, counting a surviving freed end as a new demand. More explicitly the new demand is remaining physical multiplicity minus remaining D degree. Each default contact subtracts one demanded position per shore, each removed D edge adds one on each shore. Only erased D crossings and lost Q crossings affect the signed half sum, so its absolute value is $O(r n^{-E})$ by the near-rung choice. This counts also a crossing D edge with only one end removed. No full half-volume estimate enters.

Smooth the old errors using the restricted internal old table, losing an inverse-power fraction or less of each old row to deletion and crossings. Choose smoothing length against $k_U+\beta+20$ before $R_1$ and ensure the edit sparsity ball covers both this smoothing and the seed depth. The power $k_U$ for the postdeletion transport is independent of $R_1$ by [Chapter 8](#8-protecting-transport-and-removing-all-returns). In rare dimensions take $E>K+k_U+\beta+30$ with constants enlarged for the fixed edit radius near rungs. At least $r n^{-K}$ of the nominated rungs in either orientation still have both blocks untouched (use the constant slack and count affected blocks within two of their rung). Spread the remaining signed error over these supported old incidences, at cost $O(n^{K-E})$ per entry. Complete inside halves, or on the ordinary board, by transport **only on the surviving supported old graph**, using its protected transport. It avoids every old missing price, and the large changes on new edges have already been paid. All changes on the retained entries are small relative to their prices. From here on the protected graph through S is no longer needed for exact transport. The later correction gets a fresh gap from the terminal choices. We have an exact Q again, with cap $\le n^{-a/2}$, floor at least $n^{-\beta-6}$ on its support, no self entry, and all test options retain positive support. If old ends become newly eligible through splitting a path, we may leave the corresponding missing edge out. In the ordinary regime this gives the one-board input of Chapter 10 directly, using the weaker exponents at the end of this chapter.

### 3. Rare crossings

In the rare regime the two halves are still coupled by the exact Q. Use just supported crossing incidences, of total count at most $4r$. Conflict means sharing either endpoint's P component (including singleton roots). Degree is bounded since each component has at most two free slots and each slot at most two crossing neighbours. Every candidate joins different components. Choose independent proposals of probabilities z and keep isolated ones. The map $z_e\mapsto Q_e/\prod_{f\sim e}(1-z_f)$ is a continuous self-map on $\prod[Q_e,2Q_e]$ for large n by the cap. A fixed point realizes each keep probability exactly $Q_e$ under the unrestricted independent proposals. The kept indicators need not be independent. Joins on component-disjoint pairs can neither close a circuit nor concatenate to create one. Joining a root to a path makes the remaining end a root, joining two roots leaves a finished port-to-port path, and joining two paths pairs the remaining ends.

For each slot i let $m_i=1-\sum_{e\text{ crossing at }i} Q_e$ and let $\xi_i$ indicate survival. Then $m_i=E\xi_i$ is exactly the row sum of the **internal** table. Use this internal table in [bounded-list thinning](#3-selection-and-transport-tools), with multiplier $\xi_i/m_i$. For each internal support edge ij let I indicate both survive and are not new mates. A prohibition requires the other two ends of their P components to have joined. Give i the list of proposal bits at its entire component and all immediate competitors. Lists have bounded size and occurrence. A possible joining edge lies in both lists. On disjoint lists $I/E I$ is exactly the product multiplier. On intersecting lists its mean is one, its value at most twice either multiplier, since $E I=1-O(n^{-a/2})$ and a deleted end forces zero. The bound on P mass reading one seed follows with exponent $a/3$ from bounded occurrence and the cap. The resulting internal table has target margins $\xi_i$, with accuracy $n^{-D'-5}$ for the merger input precision below, relative changes $o(1)$ from $Q_{ij}I/E I$, and exact zeros. No balanced-count assumption is used yet.

Require simultaneously that at least half the options at each start per type have all **other** components untouched. For an individual option the probability of losing a nonstart component is $O_l(n^{-a/2})$. In a family the bounded lists overlap boundedly by component disjointness, so bounded differences suffices. If the component of a surviving start x was joined, any new mate of x belongs to a component also touched by a join. Thus a first step to an untouched component is still permitted. A remaining x with a changed mate can lose at most a bounded number of further options, or none if its new mate's original component has already been excluded. Restrict terminals to ones with both components untouched, including their two private approaches. The last two arrival components on a retained option ensure this. Also require a constant fraction of designated rungs of each orientation to have both components untouched, and signed crossing discrepancy at most $r n^{-H}$. The first uses batches of nominated rungs with distinct isolated blocks and a fixed lower fraction bounded away from one. Test the **whole** component, including the other slot at a hole. For the second put $b_A=\#\text{free rows in A}-\#\text{free columns in A}$ at this stage, A the fixed physical half. Then

$$
b_A=\sum_{e\ {\rm crossing}}s_A(e)Q_e
 =\mathbb E\sum_{e\ {\rm crossing}}s_A(e)1_{\{e\ {\rm kept}\}}
$$

by exactness. Batch the centered terms over all candidates. Use polynomial batch sizes beyond $n^{2H+10}$, with tolerances $n^{-H-2}$ times size, padding or combining the final batch. Bounded differences works because the dependency lists are bounded. All tests including thinning have polynomial read and reverse bounds. A local lemma gives one outcome. Each half has $\Omega(N)$ exterior positions on each shore before terminal edits by bounded occupancy of the bank. Counting incidences from the opposite shore to the $n^{.20}$ live working neighbours per position and dividing by n gives $\Omega(N n^{-.80})$ free slots of each shore. The sparse edits remove only boundedly many live neighbours per star and can also free slots, so the same lower bound holds before joins. Kept and additional crossing joins together consume only $O(r)$ slots, with $r<N n^{-K_*}$ and $K_*>2$. The surviving sizes are exponential.

The discrepancy $z=b_A-\sum s_A(e)1_{\{e\ {\rm kept}\}}$ is integral. Join $|z|$ untouched nominated pairs with row in A when $z>0$, column there when $z<0$, and none at zero. These are additional physical contacts, with no rerandomization.

* Measure distance in the **pre-sampling** slot graph containing P and all Q edges including crossings. Space the two entire endpoint components of any extra join far from both endpoint components of every other extra join. A modified P step has length at most three in the old graph, via two former pairs and their joining edge. For example with smoothing length j used below, impose spacing greater than $20(l+j+10)$, covering twice the needed propagation even after this conversion. Each ball costs at most $n^w$ nominations for fixed w (allow both components and slack). Choose j first for $D'+5$, then spacing and w, then $H>K+w+10$. The loss is at most $r n^{-H}n^w=o(r n^{-K})$. No selected component is used twice. Both halves are now balanced in integer free counts.
* Remove both consumed slots and the possible new forbidden incidence between their mates in the near-table. Restrict the terminals further, protecting both components including **both** approaches for each retained one. Discard every option with any affected nonstart component. At a surviving start only boundedly many other-component options can be affected, since at most one extra surgery is in reach, and each touched component occurs at most once in the family. Suppressing an edited start component does not invalidate a route whose other components are unchanged. Thus $n^{a/4}$ options of each type remain. The terminal used by a retained option is included and its two approaches remain available. Unused approaches can stay in default state.

The surgery loss has sup norm $O(n^{-a/2})$ and bounded mass on any required fixed-radius ball by spacing. Indeed a surgery costs at most two near-unit rows plus one incidence in total and any surviving slot loses only boundedly many entries. Here use the constant-times $n^{-a/2}$ point cap from relative thinning before spending exponent slack. Smooth **only this part** by the surviving internal table normalized by its actual row sums, which are $1+o(1)$. The cube norm calculation applies also on the larger polynomial balls. Each edge cost is $o(1)$ relatively and no prohibited edge is used. Choose the fixed length for the required merger precision $n^{-D'}$ of [Appendix A](#appendix-a-choice-of-constants-and-quantitative-margins) before spacing. Aim at $n^{-D'-5}$ for this residual as for thinning, carrying the previous errors additively within $n^{-D'}$. No exact flow on a possibly disconnected post-surgery graph is invoked. Thus we have two balanced boards, internal contacts, a common partial pairing across boards, cap $n^{-a/4}$, floor $n^{-\beta-8}$ on support, options of exponent $a/5$, and no self entries. This is the two-board input to [merger](#10-one-assignment-with-no-ordinary-circuit). ∎

## 10. One assignment with no ordinary circuit

We work on the single output of Chapter 9.

### Interface and the common state space

One or two assignment boards have equal numbers of rows and columns **on each board**, between $2^{cn}$ and $2^{n+1}$ for fixed c positive. Nonnegative Q has inverse-power floor $n^{-\beta}$ on its support, cap $n^{-\alpha}$ for fixed $0<\alpha<1$, and margins within $n^{-D'}$ of one. The support consists only of internal ordinary nonmark incidences, at most two slots per vertex. P is one partial pairing on the union, possibly between boards. Its unmatched slots are roots. No support incidence is a P pair. The terminal set is a matching. For each slot x there are at least $n^\theta$ options of each type defined in [Terminals](#9-terminal-options-and-rare-crossings), with fixed l ordinary steps before the terminal step, and all reached pairs distinct and disjoint outside x's component within a family. No nonstart root is needed. These are support paths, not paths assumed present in a perfect assignment. Here take $\alpha=a/4,\theta=a/5$ and use $\beta$ **locally** for the earlier $\beta+8$. In this chapter d is a new phase modulus and T a time, unrelated to earlier retention and grid notation.

Choose the phase modulus d last among the fixed constants. A P pair has roles arrival at phase i and departure at phase $i+1$, with i and the ordering uniform independently between pairs. Each pair has just one seed, also when it crosses boards. A root gets one random role. Retain ordinary contacts between a departure and an arrival at equal phase. Apply [bounded-list thinning](#3-selection-and-transport-tools) on each departure-shore and phase subtable with initial weights $Q/(2d)$ and multiplier $2d$ on selected roles, zero otherwise. Each candidate joins distinct pairs or roots. Each seed occurs on at most two slots in each such test, hence sees at most a constant times the point cap in any normalized row. Use raw products on the distinct endpoint lists. At a selected slot the target is its full previous sum. After combining these tables every slot has exactly one role, so there is no addition of many errors there. Approximate inputs require $D'$ larger than D below by, say, ten and lemma accuracy larger still. A role subtable by itself need not be balanced. Given x's role, the required roles at the $l+1$ new pairs of each option have probability $(2d)^{-(l+1)}$, independently across disjoint options in that family. For type 1 the slots alternate roles at one phase. For type 2 the roles evolve forwards or backwards through P, even across the partition. Keep $n^{\theta/2}$ options per type by the local lemma with the thinning tests. Read and reverse lists are polynomial by fixed path lengths and pairing degree. Along an all-ordinary circuit each passage advances one phase in one traversal direction. Thus its contact count is divisible by d.

Within each board order the retained compatible terminals cyclically. Transfer $\omega=n^{-\beta-2}$ from each terminal into labelled jumps, half on itself and a quarter to each of the columns indexed by $2j,2j+1$ modulo the number of these terminals. Column totals agree by doubling with both offsets. Merge duplicate jump labels with identical endpoints if needed. Keep ordinary distinct. Even where there is an old ordinary incidence to that target, using its jump label has a different physical meaning. Type 1 paths imply the terminal set in each board is nonempty. Their length l and degree $O(n)$ bound attachment congestion and load at a representative by $n^{O(l+1)}$. Use a terminal row as representative, reaching it from either terminal end by at most one further ordinary edge. Each doubling move between representatives is a jump to the next column followed by its ordinary terminal contact in reverse. Each edge is loaded only boundedly many times in this simulation, including coincidences. The doubling walk argument in [Chapter 8](#8-protecting-transport-and-removing-all-returns) gives a counting Poincaré exponent $\kappa=O(l+1)$ for each augmented board, independent of d. Use $\kappa$ with slack for constants. Take $D=\kappa+\beta+12$ for the required intermediate accuracy. Correct by signed flow on the augmented board inside the physical half, using a single available label per incidence. Indeed every slot participates in exactly one retained role and the board was already balanced in counts. Hence the signed correction has zero total and costs $O(n^{\kappa+5-D})=O(n^{-\beta-7})$ per incidence by [Tools](#3-selection-and-transport-tools), smaller than the new labels. Imbalance of individual phase classes is irrelevant. The resulting matrices Q* are doubly stochastic, with label floor $n^{-\beta-3}$ and aggregate cap $n^{-\alpha/2}$, allowing n large after d. In particular a supported labelled bijection exists on each board by Hall.

### Walk bounds used in reversing the repairs

Take their **product** state space, storing both the row and inverse column entries with labels. Use F for a current assignment on one board of size m. Write $D_F(i,j)=Q^*_{i,F(j)}$ (aggregate), $A=(I+D_F)/2$, $z=1-1/T$, $T=n^3 T_0$ rounded to integers. Use the product over boards of the positive measure with factors

$$
\det(I-zA)\prod_i Q^*_{i,F(i),\mathrm{label}(i)} .
$$

Determinants of this form, also on principal submatrices, are positive by invertibility and continuity from z zero. Normalize the product measure on the finite nonempty state space for the trace lemma. This does not change any ratio. A shift uses an actual step of $D_F$ and a label. A lazy wait has mass $1/2$. An actual labelled step $i\to j$ has mass $Q^*_{i,F(j),\mathrm{label}}/2$, even when $j=i$. Treat these choices as distinct throughout. Lazy waits carry no prescription. Lift a row function to its assigned columns with identical values. The unweighted gap and label floor control the energy $\sum D_F(i,j)(f_i-f_j)^2$ from below by $n^{-\kappa-\beta-3}$ times centered squared norm with constant slack. For centered f, Jensen applied to each half-sum and double stochasticity give

$$
\|Af\|_2^2\le\|f\|_2^2-\tfrac14\sum_{ij}D_F(i,j)(f_i-f_j)^2.
$$

Thus the contraction needs no reversibility. Use $T_0=\lceil n^{\kappa+\beta+8}\rceil$ or slightly larger for relative pointwise mixing to $e^{-n}$ uniformly for all assignments. This estimate uses **lazy** time.

For fixed h actual steps, the point bound in either direction is
$\eta_h=(C_h\sqrt{n^{-\alpha/2}\log n})^h$.
Indeed restrict to the polynomial set of slots reachable, adjoining their mates under F. Ordinary contacts have the cube degeneracy bound on every polynomial subset and jump degree is bounded. The matrix norm argument of [Chapter 9, Section 1](#1-simultaneous-terminal-choices) applies, including to slots further identified by the bijection. The bound persists for more actual steps by double stochasticity. Denote the one-step point cap by $\epsilon=n^{-\alpha/2}$.

At row x take raw closed walks of lengths T through 2T, with actual last step, weight $m z^{\mathrm{length}}/T$ times walk probability. Erase loops chronologically on the prefix, appending the final step. Use only simple cycles of length between $2T_0$ and $2T$. Rotate by the simple cycle, with the surviving labels. The sum before the common $m/T$ factor and without raw length restrictions for a given erased simple labelled cycle C is

$$
(z/2)^{|C|}\prod_{i\in C}Q^*_{i,F(Ci),\mathrm{new\ label}(i)}
 \frac{\det(I-zA)_{\bar C,\bar C}}{\det(I-zA)} .
$$

The numerator means the complementary principal minor. In a rotation to G, row i of C takes column $F(Ci)$ with the indicated new label. Sum the excursions before successive last departures in the prefix. At row i restrict to the set S left after deleting earlier departed cycle rows. Its discounted return mass, including zero length, is

$$
[(I-zA[S])^{-1}]_{ii}
 =\det(I-zA[S\setminus\{i\}])/\det(I-zA[S]).
$$

Every prefix decomposes uniquely this way. Each excursion can visit **later** cycle rows. The departures along C, including the held-out closing step, are actual shifts. Multiplication telescopes to the displayed formula. The complementary minor agrees in F and G since the assigned columns outside C are identical. Multiplying by the reference measure therefore gives exactly the reverse rate from G along $C^{-1}$ with the old labels, since the two products of labelled entries interchange. With G fixed, the old labels must be specified or summed as part of the inverse. No extra choices of old columns remain once C is known.

For inverse upper bounds allow all raw lengths while retaining the simple length bounds. At any specified start the incoming mass relative to the destination measure is $O(1)$ including $m/T$. Indeed the reversed sum is bounded by discounted returns of length at least $2T_0$, of mass $O(T/m)$ by mixing. If a particular labelled old contact xy is to be restored at the start x, the bound improves to $O(Q^*_{xy,\mathrm{old\ label}})$. In the reversed expansion allow an initial excursion at x, then take the prescribed actual shift to the destination owner of y. **After** these two pieces the suffix has at least $2T_0-1$ steps, by the simple length bound. Its sum is again $O(T/m)$. The initial diagonal Green entry costs $O(1)$. In fact summing all lazy waits for each number j of actual steps gives

$$
\sum_{s\ge0}z^s A^s(x,x)
 =\frac{1}{1-z/2}\sum_{j\ge0}\left(\frac{z}{2-z}\right)^j D_F^j(x,x).
$$

Use the trivial bound through $h-1$ and $\eta_h$ thereafter, giving $O(h+T\eta_h)$ uniformly, also with G in place of F. This calculation distinguishes the specified ordinary label even if a jump on the same incidence is possible.

#### Inverse mass charged to an erased visit

Fix the destination G of one rotation on a board of size m. Write $A_F,A_G$ for the lazy kernels, $M_F=I-zA_F$, and $\mathcal G_F=M_F^{-1}$, similarly for G. We count an indicator that a prescribed site is read, with **no marked visit time**. Drop the raw walk restrictions before estimating this unnormalized mass. Keep the distinguished root, the labelled simple rotation C of length between $2T_0$ and $2T$ and the old labels fixed for now. These determine the predecessor F. Use W for the unrestricted discounted mass of this record including $m/T$ and the reference ratio $\mu(F)/\mu(G)$.

For $v\notin C$, let $O$ be the board rows outside C. Count avoiding trajectories by deleting v also from every principal set S of the last-exit product, without renormalizing a single transition. The surviving shifts are unchanged. The avoiding fraction in the **forward** expansion is exactly

$$
\frac{\det M_F[O\setminus\{v\}]}{\det M_F[O]}
 \frac{\det M_F}{\det M_F[V\setminus\{v\}]}
 =\frac{(M_F[O]^{-1})(v,v)}{\mathcal G_F(v,v)}
$$

with V the whole row set and empty determinant one. The numerator on the right counts discounted returns at v before hitting C. Subtract from one and split returns at their first hit H of C. For the lazy walk X starting at v the read fraction is

$$
\mathbb E_v^F\!\left[1_{\{H<\infty\}}z^H
 \mathcal G_F(X_H,v)/\mathcal G_F(v,v)\right]
 \le \mathbb E_v^F[1_{\{H<\infty\}}z^H].
$$

Indeed the Green ratio from any u is the discounted probability of reaching v, by first hitting v. The last expectation is the same from G. For $j\ge1$ the vector of probabilities of first entry at time j is

$$
A_F[O]^{j-1}(\mathbf1-A_F[O]\mathbf1).
$$

The killed submatrix is unchanged since all columns owned outside C are unchanged. Individual entrance probabilities at a specified row of C need not agree. Counting all discounted visits under G now bounds the fraction by $\sum_{u\in C}\mathcal G_G(v,u)$. This bound holds also on C by time zero.

For each u, reroot every record containing u at u. W is root invariant by the determinant product. There are at most $2T$ original roots. The reverse expansions at u are disjoint over cycle and restored-label records by unique erasure. In particular old labels carry their reverse shift weights. Therefore

$$
\sum_{\text{records through }u}W
 \le 2T\,\frac mT\sum_{j\ge 2T_0} z^j A_G^j(u,u)=O(T)
$$

by mixing. The incoming mass reading v over **all** starts is at most

$$
\sum_u\mathcal G_G(v,u)\,O(T)=O(T^2)
$$

by the single destination Green row sum. For a column read take its destination owner, since the visited row set contains C and owns the same column set before and after.

For disjoint walks undo the charged one first, using the predecessor that undoes only this rotation, all other changes still installed. It is a feasible intermediate assignment. The charged walk's transitions and labels agree because none of its targets lies on another changed cycle. Apply the uniform bounds at successive intermediate destinations, retaining disjointness when interchanging actions. Measure ratios telescope. There is no factorization of same-board determinants and no conditioning on a successful restricted walk.

### Checking the two flaw estimates

Work in the graph of ordinary and jump support plus P, maximum degree $O(n)$. A simple segment starts and ends with ordinary contacts of the assignment alternating with P. Distances are in this fixed support graph on slots, including P and jump incidences. A hit of a ball means a contact with at least one endpoint in the ball. Put $p=\lceil n^B\rceil$. Forbid (I) ordinary cycles and close-ended segments (endpoint distance at most R) of d through p contacts, and (II) segments of p contacts meeting each ball of radius $R/3$ in at most $3d$ contacts. Absent (I), first and last hits at such a ball have outer endpoints within $2R/3+2\le R$, so every p-segment satisfies the sparsity test. The role minimum d disposes of shorter cycles. Fix a total order on all such flaws. Each flaw label specifies the ordered contacts with ordinary labels and the intervening P steps. Its fixed nonempty read set consists of **both sites of every specified contact**, with the column sites storing the inverse assignment. These entries determine presence since P and the support geometry are fixed. No search for additional flaws is part of the read set.

**Outgoing bridge estimate.** Prescribe a simple initial chain of s actual steps from x to y, possibly empty, of fixed bounded length. Its probability is $2^{-s}$ times the product of the requested label weights. For each raw length j from T to $2T$, the remaining probability of closing at x with an actual last step is

$$
(A^{j-s-1}D_F)(y,x)/2=(1+o(1))/(2m).
$$

Thus after summing with $mz^j/T$ the mass is bounded below by a constant times the prefix probability. All following exclusions lose $o(1)$ **relative to** this quantity.

Split the free bridge time into thirds, retaining the final actual step in the last third. Its first two thirds are dominated by a constant times an unconditioned lazy walk from y. Its last two thirds backwards are dominated by a constant times the reversed walk from x starting with an actual $D_F^*$ step and then lazy steps. Jointly the first and last thirds are dominated by a constant times the independent product of these one-ended laws. To see this, sum the unspecified mixing interval in the middle or on the omitted side. This contributes $(1+o(1))/m$ and the last step contributes the factor $1/2$ exactly once. Round the thirds within one step. The two outer thirds **together** supply at least $T/5$ actual steps with probability $1-o(1)$. Under the dominating product there are at least $2T/3-O_s(1)$ independent fair move trials apart from the forced final step. Use the lower binomial tail and then domination.

Remove waits and compare only actual indices. Within either two-thirds interval, a pair separated by at least h actual steps agrees with probability at most a constant times $\eta_h$, by the one-ended law. In this bound one can ignore whether the actual indices are reached within the allotted time. All other pairs are across the end thirds, where independence in the dominating product gives the same bound if either index is at least h from its end. The $O(h^2)$ comparisons near both ends cost $O(h^2\epsilon)$ since at least one step is random, except for prescribed endpoints. Exempt the forced equality of the final row and start. For a nonempty chain compare random visits also with its fixed vertices, exempting the initial y and the closing x. Use the first two thirds and the reverse last third, with cost $O_s(h\epsilon+T\eta_h)$. Thus its shifts survive erasure. Distinct walks with disjoint prescribed vertices obey the same bounds for intersections by independent sampling and the end estimates. Include avoidance of any bounded set of other prescribed vertices in the same way.

In the prefix **excluding the closing step**, no repeat at distance at least h in actual indices remains except with probability $O(T^2\eta_h+h^2\epsilon)+o(1)$. Therefore each successive last-exit operation skips fewer than h actual steps before its retained shift, including the final skipped return at the end of the prefix. With at least $T/5$ actual steps this gives simple length at least $T/(6h)>2T_0$. Choose h large against B and the exponent of T. All estimates hold for fixed tuple size.

For (I) take t ordered distinct cuts among $p'$ contacts of the flaw, $d>2t$, each start the cut row, and require each raw walk to miss the other flaw rows. For the first h actual steps from either end average over a uniform cut. The normalized indicator of the row set after one step has Euclidean norm at most $O_B(\sqrt{\epsilon\log n})/\sqrt{p'}$ by the operator bound on this polynomial set and its one-step neighbourhood, then use contraction and Cauchy against the target indicator. For two boards use the indicator on the board of the cut and average the resulting bounds with the fractions of flaw contacts on those boards. Boards with no such contact contribute zero. Later hits cost $O(p T\eta_h)$. Thus averaged over tuples a constant to power t of mass remains. Use the normalizer $(C/p')^t$ with C large fixed.

For (II) fix a prescription radius $r_0=O(l+1)$ covering both prescribed paths, their P mates and the owners of requested columns. Take a threshold $2r_0+4<s_0<R/3$. Require pairwise cut distances **greater than** $s_0$ with no upper constraint, and avoid the two ends by the same threshold. Distance here is the minimum over endpoints. Each protected end or earlier cut rules out only $O(d)$ segment contacts by the ball test, leaving $\Omega_t(p^t)$ ordered tuples. At each cut use type 2 options from both sides, avoiding all other segment pairs and one another. Exclude both starting components in full, except for their respective required starting slots. They differ by the no-self-incidence condition. Only $O(d)$ segment pairs are in reach, and each meets at most one option in a family. Include the final contact with its **own-terminal jump label**. Take deterministic options from fixed data. Their contacts are a partial bijection, since the path steps after each contact use P to move to its other slot, and the two starts are on different pairs. Avoid also the two outer slots of the segment and their components. No uncut segment row is required or owns a requested column. Indeed all intermediate requested slots are on pairs disjoint from the segment. At the cut itself both slots are requested. Separation also keeps the old owners of different groups disjoint, as all owners are at graph distance one from the requested columns.

Draw arcs to the current owners of the requested columns. They form disjoint chains and cycles including possible loops. Apply cycles directly, including a one-row loop changing just the label, and start each extension walk with its entire chain. More explicitly, a requested labelled entry ij gives the directed arc $i\to F^{-1}(j)$ on the rows of that board. Retain only mutually disjoint raw walks missing all direct cycles and all other chain vertices, whose prescribed initial steps survive loop erasure. The nonprescribed part must miss the rest of the segment except for the required closing return. Rotating the resulting simple cycle then installs every prescribed label. In two halves each chain is inside one board. Intervening P steps of the option can cross freely. Near each chain end the other segment rows in reach at the first h actual times number $O(d)$ by $R/3>4h+4r_0+20$, with $r_0=O(l+1)$ the prescription radius. Avoid these and the other prescriptions, and later avoid at most $p+O_t(l)$ rows. The cost is $o(1)$ as above. Hence each group has mass at least $n^{-C_1}$ where $C_1$ depends on l and the label floor, independently of B, t, d. More explicitly, there are at most $s=2(l+1)$ requested arcs per group. The chain prefixes of one group together cost at most $(2n^{\beta+3})^s$ in reciprocal weight, and all free extensions cost a constant for fixed tuple size. Take $C_1>s(\beta+3)+1$. Use normalizer $(n^{C_1+1}/p)^t$. Since the number of tuples is $\Omega_t(p^t)$, the total outgoing weight exceeds one for large n. In (I) the falling factorial of the cuts is at least $(p'/2)^t$, so there too the specified normalization suffices. For either flaw, the weight is this flaw’s normalizer times the product of the raw walk weights, with each direct cycle of weight one. Include in the action label the flaw, ordered cuts, direct cycles, ordered raw walks (including waits, actual labels and the distinguished starts), and the old entries on the full support. Use fixed ordering conventions for chains and cycles. For a given inverse choice those old entries are determined by the restored labels and permutation on the rotated rows and the unchanged destination elsewhere. Recording them costs no further factor. Everything used to prescribe the options is fixed by the flaw and the immutable option lists. Record all visited rows and their columns and the rows and columns of the flaw in the support. The action weight is unnormalized. Normalize only to sample a history.

**Incoming estimates.** For (I) if the given site is on a raw walk, reverse that walk first at polynomial cost. This locates a cut with both of its old ends, because the distinguished start of that raw walk is that cut row. If the site is on an unchanged part, guess direction and position of a first cut by tracing through the destination up to a guessed distance. For an open segment close the traversal by a formal link whose two endpoints are within R of each other. Crossing this link when one end is known costs $n^{O(R)}$ once. Equivalently, with the site as starting point the opposite outer endpoint is in the same close-end ball when the first outer endpoint is reached. Guess its position on the traversal, never both arbitrary endpoints globally. If needed guess the other end of the first cut at cost $O(n)$ and reverse a walk there. These one-time costs including length and order are $n^{C_I}$ up to constants depending on the fixed tuple size. $C_I$ can depend on B,h,R but not t or d.

After anchoring, prescribe the t gaps by at most $(p')^{t-1}$ choices given length, also guessing the location of the formal link once. A gap consists of injections along P and the unchanged destination assignment. The formal link can instead be the adjacency of the R-ball relation, of norm $n^{O(R)}$ paid **once**. Each further restored cut is charged by the fixed-contact inverse bound, in either traversal direction. When traversing from its old column, sum over the candidate old rows with that same matrix weight. Restrict the matrix product between the known ends to the polynomial sets reachable from the anchor for fixed gap lengths and t. Long gaps are fixed injections, not arbitrary sequences of guesses. Thus every restored contact matrix costs $O_{B,R,t}(\sqrt{\epsilon\log n})$ by cube degeneracy. The normalizer cancels the length guesses, leaving at most $n^{C_I} (C_{B,R,t}\sqrt{\epsilon\log n})^{t-1}$. This argument uses destination data for unchanged gaps regardless of which disjoint actions have been reversed in the weight sum.

For (II) a known cut costs $n^{O(l+1)}$ local data for options and owners, and $O(1)$ per extension walk in inverse weight. Each direct cycle costs at most $(T n^{\beta+3})^{O(l+1)}$ by deleting the cycle rows successively in both states. On j rows the minor ratios cost at most $T^j$ since the complementary minors agree and every killed diagonal Green entry lies between one and T. Restoring labels costs at most $n^{(\beta+3)j}$. If the designated site is on a raw walk, reverse it first by the all-start bound. Its distinguished start is a prescribed chain start within $O(l+1)$ of the cut, even if the site occurred only on an erased excursion. Guess that cut and the group data within this radius at cost $n^{O(l+1)}$, checking agreement with the reversed walk. On a direct cycle use bounded neighbourhood guesses, and on an unchanged piece trace to the first cut. For an open segment with the read on an unchanged piece choose a direction toward a cut before reaching an outer end. Guess outer lengths once for open paths. Save the original destination before undoing anything. Guess how many remaining cuts lie on each side of the anchor, at cost depending only on t. To find the next cut, depart from the known old cut slot **away from its cut along P**, then alternate the saved assignment (or its inverse) with P. Even for adjacent cuts this first P step enters the correct side. The unchanged gap leads into exactly l ordinary steps of the next prescription before its jump. Every intervening uncut contact is ordinary. Count back l ordinary steps and their P passages from the first jump to recover the approached end of the cut, in either direction, even when the jump label has the same incidence as an ordinary terminal. Guess the opposite old end at cost $O(n)$ and continue away from it along P. The first-jump test uses labels even if the jump has the same endpoints as an ordinary edge. If no further cut is expected, check the remaining outer piece instead. No arbitrary length is guessed at each cut. Type 2, and the jump on the same incidence, are essential here. With normalization the bound is $n^{O(B)+O(1)}(n^{C_2}/p)^t$, where $C_2$ includes $C_1+1$ from normalization **and** all per-group guesses, inverse costs and label losses. It is independent of B,h,R,t,d. The bounded number of groups can be ordered at a constant cost depending on t. Length and position guesses for anchoring and the outer pieces contribute only to the one-time factor. Decode using a saved copy of the destination even after earlier reversals. A prescribed group can use both boards, but there are boundedly many arcs per group and each inverse weight for a walk or cycle uses just its own board. There is no exponential factor for selecting a half.

**Trace.** Both kinds have polynomial actual support size with exponent independent of t, including unchanged segment contacts, all old owners and both sites on every raw step, even erased excursions. Every action includes the whole fixed read set of its flaw. Applicability and unnormalized weights depend only on the old entries at these sites and fixed data. Each rotation permutes its own set of columns, so its row and inverse-column writes stay inside the recorded support. In any feasible word agreeing on the support, the recorded choices remain applicable with the same local output and weight, regardless of entries elsewhere. The least-flaw test and outgoing normalization are used only for the forward sampling policy. The support bound is $O_{t,l}(p+T)$. The power gain on each additional restored cut in (I) is at least $\alpha/5$ for large n since $\sqrt{\epsilon}=n^{-\alpha/4}$. Choose B above $C_2+10$, then h so $(pT+T^2)\eta_h=o(1)$, then R as above, then t making both inverse sums $o(1/(p+T))$ despite the one-time costs, then d above $2t$. All preceding power choices are independent of d. If no flaw is realizable we are done. Otherwise both inverse sums together are below $1/(e\,\max|\mathrm{support}|)$. Apply [the trace lemma](#10a-reversal-of-disjoint-layers) on the common state space. This uses a single history of least-present flaws, whose disjoint reverse layers reconstruct the history because two minimal actions for the same flaw would share its read set. Neither conditioning on success on one board nor independent choices of flaw-free assignments are justified. The resulting state has no ordinary circuit. Indeed a longer circuit than p contains a simple p-segment. In the absence of (I) this segment satisfies (II), and circuits with at most p contacts are covered by (I) or the phase minimum. Apply [the physical decoding](#4-physical-resources-and-decoding) to its labelled jumps. ∎

Consequently the original enlarged M is retained in one ordinary simple Hamilton cycle by the physical decoding. All adjustments have used cube edges for actual contacts. The jumps served only as labels for network shifts. This proves the claimed asymptotic implication in each regime.

## 10a. Reversal of disjoint layers

This argument bounds incoming mass for every actual read, including auxiliary steps that ultimately change no site.

**Trace lemma.** Take a finite nonempty space of feasible words on m ordered sites with a strictly positive reference probability $\mu$. Fix a finite totally ordered list of flaws. For each flaw i fix a **nonempty** set $R_i$ of sites whose entries determine its presence. From any state having flaw i there is a finite family of nonnegative weighted actions for i with outgoing sum at least one. Every action is a deterministic partial transformation of a labelled support U of between 1 and K sites, possibly with auxiliary labels recorded. It reads and changes only U. Every action for i includes the **same** $R_i$ in U, even if some of these sites do not change. Count these full supports for both K and the incoming bound. Include the flaw index, the support and its old entries in the local record so that the input is recovered from the destination and record. This is deterministic annotation of each occurrence, with one record per original choice at its input. For each fixed record require applicability, weight and the new entries on U to depend only on the entries on U among feasible words. Every applicable action must preserve feasibility. In particular successive actions with disjoint supports can be interchanged with the same labels and weights. For each destination B and prescribed site v assume

$$
\sum_{\substack{\text{incoming actions }A\to B\\v\in U}}
 \frac{\mu(A)}{\mu(B)} w(A\to B)\le \delta .
$$

The sum includes all flaws and counts all incoming choices, including different labels for the same transition. If $eK\delta<1$, some state has no flaw.

**Proof.** If not, start from $\mu$, choose the least present flaw, and sample its actions proportionally to weight. Every finite history has probability at most its initial mass times the product of action weights. Associate to it the partial order on actions generated by earlier-before-later when supports intersect. The sinks make one reverse layer. Remove them and continue. Every layer consists of disjoint supports. Every action except those in the first reverse layer intersects some action in the immediately preceding reverse layer (its deletion index is one plus the largest index of its later intersecting actions). Reorder forward by decreasing layer, with any fixed order inside layers. Disjoint swaps preserve the unnormalized history weight and final state. The reordered actions need not follow the least-flaw sampling policy.

There is no factorial cost. The ordered layers and labelled actions, including their initial local data, recover the partial order by comparing intersecting actions. Given the initial state, at any stage the true next action is minimal among those unplayed. The least present flaw specifies its label i, and at most one minimal action can have that label since any two such occurrences intersect on $R_i$ and are comparable. This argument uses the shared site before any bound is applied. Thus the actual history can be recovered uniquely. The initial state itself is known when reversing the labelled history.

Now sum backwards, starting from a final state of mass $\mu(B)$ and using the displayed reversed weights. For each disjoint layer charge each action to the first site it shares with the preceding layer, or its first site anywhere for the initial layer. These sites are distinct. Given s chosen sites, reverse the disjoint actions in site order. At each intermediate state the same incoming bound applies, giving total reversed weight at most $\delta^s$ by the uniform hypothesis, retaining disjointness. There are at most $\binom{Kp}{s}$ choices following p actions, and $\binom m s$ initially. To sum all lengths multiply every action cost by $z>1$ so $eKz\delta<1$. All continuations for boundedly many more layers after a layer of p actions, including the empty continuation, sum to at most $e^p$, by induction using

$$
\sum_{s=0}^{Kp}\binom{Kp}s (z\delta e)^s\le e^p.
$$

Thus the full sum including the initial layer is at most $(1+z\delta e)^m$ uniformly in depth. In particular histories of t actions have total probability at most $z^{-t}(1+z\delta e)^m$, impossible as t tends to infinity. ∎

## Appendix A. Choice of constants and quantitative margins

Choose exponents before choosing outcomes. Lower thresholds for n can depend on all fixed constants. In the rare regime use absolute physical transport powers, independently of the eventual input exponent $K_*$. All radius conditions for robust deletion refer to sufficiently large fixed radii.

1. Choose the regime and the directional lower bound power b. In a rare half use a constant times $2^{n-1}$ in place of a bare $2^{n-1}$, or take b=1. Fix the unweighted physical transport cost power $k_{\rm phys}$, independent of the bank radius once $R_0>b+10$. For example the counting gap power $b+3$ and cost $b+10$ suffice from [Network Lemma 2a](#lemma-2a-deterministic-comparison) with slack.
2. Choose first smoothing length to beat $k_{\rm phys}+20$ for kernel cap exponent .008 or a smaller fixed slack, then take $R_0>\max\{4l+40,b+10\}$, where $l$ is that length. In a rare half use $b=1$ and $k_{\rm phys}=12$. Choose an integer $J_0>2k_{\rm phys}+40$ and require bank proximity at distance $D\ge 10$ with exponent $J\ge J_0+5$, hence $J\ge 2k_{\rm phys}+46$. Fix these bounds before constructing the systems and retain them in Chapters 7–9. Fix within-class time, threshold, possible larger time, then dispersion, separation, port power and root length q as in [Systems](#4b-systems-and-root-access). Network radius may now exceed both $R_0+4q+20$ and $10q+100$. Its own proximity, dispersion, separation, proposal power and hitting length determine approach reach q'. The **combined** demand does not grow to this radius. Take q' to include full root tails. Choose $K>\max(J_0+10,2R_0+30)$, increasing if necessary beyond the fixed nomination packing power. The nominations themselves cost only $o(r n^{-J_0})$ edits near the cut. Width $r n^{-K}$ is still exponential.
3. Obtain A0 with the original heavy list, make the first change and feed A1. The deterministic ratio and degree bounds determine $k_1\asymp n^{.39}$ and a smaller fixed dyadic multiple k. Fix $d_0,d$ as in [A1](#6-a1-paid-grid-on-the-installed-board) **before** inflation. Hole excess $O(n^{-.40})$ plus $O(n^{-.76})$ is below $1/k_1$. Gate exposure must preserve the excess up to a constant times $1/k_1$, allowing reduction to k. Ordinary dyadic downward truncation can put a rounded degree below the literal floor of the original degree when the original sum was exactly at a boundary. Use nearest-grid bounds relative to the **truncated** sum in A1, an upper bound by the original ceiling and a normalized lower bound of the original degree minus one target mesh unit minus the total initial truncation at the vertex. No proof step needs a previously full degree to stay full across this operation. Prune jointly before last rounding. Need $k^{-2}=O(n^{-.78})=o(\tau)$ and $L\tau=\Omega(n^{.03})$ simultaneously.
4. Take the pre-erasure floor and cap exponents before the precision for B. Choose precision beyond that floor exponent plus $k_{\rm phys}+20$. Choose flag ball and near-rung tests after the local correction sizes, including clipping tolerances and absolute inverse powers. B's tests on sums of crossing increments can demand arbitrary powers **after** the point precision using larger batches or a variance comparison. The raw point errors and their aggregate crossing errors obey different estimates. For A1 polynomial batches choose the accuracy of the crossing increments before truncation, batch sizes after finite coefficient exponents. For A1 supply all those powers from the outset. Correction on the physical graph at B uses no seeds from the next stage.
5. Fix the second smoothing length for the discounted table using its cap, floor $n^{-b_*}$ and $k_{\rm phys}$, aiming for residual below $n^{-b_*-k_{\rm phys}-25}$. Now choose wire radius larger than four times this length plus 40, also covering q' with slack, and proximity power $>2k_{\rm phys}+2b_*+50$. These impose no new radius or sparsity demand on the earlier bank. Fix wire dispersion and separation, proposal power, attachment depth, then $k_U$ for transportation through successful paths. The proposal power pays for near ends of wires, not the attachment depth. The avoidance set is fixed before proposing seeds.
6. Fix the slot floor power $\beta$ now by the estimate below, independently of the exposure precision. Choose final exposure precision beyond K plus $k_U$ plus the final slot floor exponent plus 30, with extra slack for the $O(\log n)$ rounds. Choose block lengths separately for this precision as in [Last exposure](#8a-last-exposure-with-exact-conditional-factors). Local lemma powers may depend on all these choices. Robustness needs the later deletion radius to exceed the attachment depth, not vice versa.
7. Use this $\beta$ and choose a on old slots as in [terminals](#9-terminal-options-and-rare-crossings). Choose the terminal repayment smoothing length against $k_U+\beta+20$ using a kernel cap exponent a. Then choose $R_1$ covering this propagation and the attachment depth, near-rung edit power beyond $K+k_U+\beta+30$, terminal separation, conflict and interference powers, proposal power, then option length l. With arbitrarily small a the successful point bound after l/2 steps is still sufficient by increasing **l**, without increasing the exponent of the number of variables potentially affecting a given component. All tests involving l have polynomial dependency for fixed l.
8. Fix the Chapter 10 cap, floor and option exponents $a/4,\beta+8,a/5$. Fix $\kappa$ after l, and $D=\kappa+\beta+8+12,\ D'=D+10$ for the required approximate input. For rare joins choose internal thinning to $D'+5$ and sparse surgery smoothing length against $D'+5$, then spacing, then signed accuracy H larger than K plus the corresponding packing power plus ten. These are late choices. In particular **H never sets K**. Batch powers come after H. In ordinary dimensions no rare joining is needed.
9. For the common Chapter 10 argument use a mixing time power beyond $\kappa+\beta+8+7$, then T three powers larger. Set prescription and decoding costs before the long-segment exponent B. Include the $C_1+1$ incurred by outgoing normalization in the full one-group exponent $C_2$ of [Merger](#10-one-assignment-with-no-ordinary-circuit), and take $B>C_2+10$. The one-time inverse loss in flaw (I) may depend on B,h,R. It is paid once. Flaw (II)'s per-group power must be independent of those choices and is, by the first-jump decoding. Choose h for comparison, then R, then the cut count t, then phase modulus $d_{\rm phase}>2t$. The phase probabilities are constants even if extremely small. Input precision D' depends on the slot floor and l, not this modulus. Finally take n sufficiently large.

For precision about the last choices, put $\beta'=\beta+8$, $\alpha'=a/4$, $s=2(l+1)$ and $T\le n^\nu$ for a fixed $\nu$. A group's requested steps cost at most $(2n^{\beta'+3})^s$ reciprocally. Its direct cycles together cost at most $(T n^{\beta'+3})^s$ in the inverse direction. Local recovery has $n^{O(s+1)}$ choices by growing two fixed-length paths, including owners and old labels. Take $C_2$ with slack for all these costs and the indicated normalization. After B choose h with $(n^{2\nu}+n^{B+\nu})\eta_h=o(1)$ for the actual-step bound of Chapter 10. Take $R/3>4h+4r_0+20$ and $2r_0+4<s_0<R/3$ for the **lower** spacing threshold. Let $I_0,I_1$ bound the one-time inverse cost exponents in (I),(II), including the $O(T^2)$ read charge and anchoring. Take $U>\max(B,\nu)+1$ for the support size exponent. It suffices to take

$$
(t-1)\alpha'/5>I_0+U+3,\qquad t(B-C_2)>I_1+U+3.
$$

Constants depending on the resulting fixed t and phase modulus do not change these exponents. The setting of a fixed phase modulus after t is a choice of constants before any of the random outcomes.

### Uniform rare exponent

Run the finite choice order above for the rare construction alone, using the coarse input $r/N\le n^{-2}$ for the internal direction counts. At each use of stronger sparsity record a lower bound on the eventual integer $K_*$. The internal comparison uses a constant density in a working half. Thus neither its gap nor the preliminary system time, the class threshold or any subsequent power requires $K_*$ as an input. Explicitly it suffices to take $K_*$ larger than all of the following, with fixed slack.

* 2, for uniqueness, internal edge supply and the final slot counts in [Chapter 9](#9-terminal-options-and-rare-crossings). There are $\Omega(N n^{-.80})$ slots per shore in each half before joins and only $O(r)$ possible joins.
* The class threshold exponent of [Systems Lemma 3](#4b-systems-and-root-access), to use its small-hole branch by $|H|\le r$.
* $D+2l+22$ for the system exclusion in [Chapter 4b, Theorem A](#the-systems-theorem-a), with D its local proximity distance and l its dispersion length. Use also $D'+l+4$ for the separate network exclusion in [Chapter 4a](#rare-direction-with-one-network-in-each-half), with the enlarged distance and the network's own length. A fixed radius f about the $2r$ endpoints costs at most $2r n^{f+1}$ positions. These exclusions are then $o(N)$.

All other proximity and balance bounds on the nonmark rungs are relative to r. In particular $r n^{-K}$ nominations remain exponentially numerous by the **lower** bound on r, with no requirement that $K_*$ be used for K. The auxiliary red-board adjustment uses marked rungs of order N. Thus a single maximum plus slack works uniformly for all rare inputs. For a lemma with a requested precision or radius take its threshold after fixing that request. Only finitely many requests are used in the theorem. Choose the ordinary parameters separately with $b=K_*$ after this maximum is fixed.

### Which choices can depend on which errors

In items 3–4 work backwards from the required *uncorrected* B error, say $n^{-A_B}$ per site and $r n^{-A_B}$ on the rare cut. Use A1 and the bulk iteration at precision at least $A_B+10$ for inherited point errors and A1 signed error. On a successful bulk test the inherited point error is $(\ell_i-m_i)r_i$, with $r_i\le O(n^{.76})$. No loss over the half size is allowed in the signed estimate. The unrestricted expected raw entries reproduce the **actual incoming A1 entries**. Thus the new signed increments are centered, while the old signed discrepancy is carried separately from point errors. The number of rounds, read exponents and unrestricted worst sizes in [Chapter 7d](#7d-payment-on-a-sampled-layer) are now bounded. Only **after** these powers are known choose the flag enlargement and the exponent E needed to pay for spoiled crossings. Arbitrarily large E here changes a variance tolerance and a near-rung count, without demanding A1 accuracy E. Likewise choose the ball radius for smoothing after the flag count exponent, which is uniform over fixed radii. This gives the stated B error up to harmless slack. At exactness each internal transport costs at most $n^{k_{\rm phys}}$ times the residual sup norm after balancing. Restoring V from an actual correction costs at most $1/\tau$ further, and comparing with the product of margins costs at most $O(\tau^{-2})$.

In items 5–8 choose the last erasure accuracy **after** the protected transport exponent, using the nominated crossings and the [signed error estimates](#appendix-b-signed-error-estimates). Its correction is exact before terminal proposals. The next signed error is from the new edits only, so only their proximity exponent must pay for it. The integer crossing error H is later still. Its packing uses the graph *before* crossing selection, the already fixed option length and the smoothing length for $D'$. No increase of H affects earlier choices. The same rule separates the phase thinning accuracy from the later phase modulus. The bound for the counting gap is determined by l, the slot degree bound and the doubling walk, which do not depend on the probability of a phase match.

In the rare construction the physical gap and transport can use exponents 4 and 12. Request system proximity at distance 10 with power above $J_0+5$. In the system bridge choices impose both $T_{\rm sys}^2 n^{2R_0+8}\eta_l\le1$ and $T_{\rm sys}\eta_l\le n^{-J-D-10}$ for requested J and distance $D=10$. This is before system separation s and density exponent $P>s+5$ with $2P>J+10+2l+30$. Network proximity uses the larger distance $10+2q+5$. Choose its dispersion before spacing and density in exactly this order with its own bridge time. The later wire density pays for its own near ends, then take its attachment depth arbitrarily large as needed. The rare tests on individual proposals and bridges use the local-lemma conditional bound, never division by a potentially tiny global probability. Only the red auxiliary correction uses a tolerance scaled by N, since it is spread over linearly many marked rungs.

### Why the price floor need not depend on verification accuracy

The following estimates use the relative corrections proved in Chapters 6–8. The input after the first change has floor $n^{-5}$. In a run of ordinary grid halvings with retained factors, surviving margins are between a constant times $n^{-.76}$ and 2. Each common denominator is at most two. For mesh $t<n^{-.76}/4$ the excess over one is at most $O(t^2 n^{1.52})$ since the changes at both unpaired ends have absolute size at most t. The product in this fine range is bounded independently of the initial mesh. The rest costs at most $n$ per run for large n. The early physical matching exposure in A1 has at most $3\log_2 n+O(1)$ bisections, so its denominator cost is below $n^4$. Within each run the margin ratios telescope, costing below $n^2$ per edge. The one gate update of Chapter 6c costs a bounded denominator and at most $n^2$ from the two ratios on successful tests, with clipping error taken far below the minimum. A tiny downward mesh adds mass to flexible prices. Pruning only increases the actual entries. There are three grid runs (to $k_1$, regridding after the early matching, and after gates to k), one matching run and one gate update. Even allowing an extra grid run, floor $n^{-40}$ is conservative.

In [Payment](#7d-payment-on-a-sampled-layer) the coefficient left after subtracting the source means is at least half L. Both r factors are at least $n^{-1}$ for large n, $C\le E[r_i r_j]\le n$ from mean one and the maximum, and $h\ge\tau$. Thus floor $n^{-46}$ suffices after small relative corrections. Restoring $n^{-58}$ near flags and allowing relative smoothing and tiny exact correction gives $b_*=60$. On the good and repaired parts the cap for the underlying table is $O(n^{-.001})$ up to smaller fixed-power slack, by (D) there, the source estimates and the flag redistribution $O(n^{-.24})$ (divide by h only on choices with $h\ge1/2$ or on tiny floors). It suffices to take a smaller positive exponent below the proved one. The second update restores $n^{-b_*-5}$, then final erasure costs at most a constant times $1/\tau$ on supported positive entries, by [Last exposure](#8a-last-exposure-with-exact-conditional-factors). Allow $\beta=b_*+12$ on old slots after exactness and splitting. These allowances may be increased. The cap and floor powers used in items 4–7 do not grow with the final test precisions.

For definiteness one can allow $c_*=.0005$ in B, use .0004 in the second sparse change and .0003 through the final exposure before slot splitting. Choose $a=.00005$ and old floor exponent $\beta=72$. These are slack choices. A position cap estimate of the form $C n^{-\sigma}$ allows any smaller fixed positive exponent. The threshold here may be enormous, for example the hole rounding window already needs $n^{.01}$ larger than about 200. No numerical dimension threshold is claimed.

## Appendix B. Signed error estimates

This gives the accounting for the same choices throughout the rare regime.

Fix one physical half $H_0$ and put $s=+1$ on rows, $-1$ on columns. For a demand vector b on the current domain define

$$
\Delta_b(X)=\sum_{i\in H_0} s_i b_i-
 \sum_{e\text{ crossing}} s_{e\cap H_0} X_e .
$$

Each slot contributes separately when split. Removed positions have demand zero. This is exactly the total signed deficit in that half, since an internal edge contributes zero. The other half has opposite discrepancy whenever the full demand balances. If X has a nominal concentrated part and an actual price part, subtracting the concentrated degrees from b and omitting the concentrated term in X makes no difference. The crossing sign of a rung is fixed by its endpoint in $H_0$.

Initially let $r_\pm$ count the two orientations of the nonmark rungs at $H_0$. All their endpoints are holes or internally matched. Internal marks cancel in the signed count on these endpoints. As the physical half has equally many rows and columns,

$$
\sum_{i\in H_0}s_i b_i
 =|H\cap H_0\cap\mathrm{rows}|-|H\cap H_0\cap\mathrm{columns}|
 =r_+-r_- .
$$

Every nonmark rung has an internally matched end. Its mate lies on an oppositely oriented nonmark rung, with at most two charges per receiving rung. Thus $r/3\le r_\pm\le2r/3$. The initial signed count need not vanish. Both concentrated contacts and prices can cross.

For a discrepancy z and m usable crossings one can add $s_{e\cap H_0}z/m$ to each of those prices to annul it. All uses below allow these changes on positive edges with slack. Each endpoint sees at most two crossing incidences after splitting. Then and only then does internal signed transport solve the remaining errors, by [Tools](#3-selection-and-transport-tools). In particular no pointwise $n^{-A}$ estimate is multiplied by the size of a half to pay an $r n^{-B}$ bill.

1. **Bank and first change.** A0 has zero discrepancy. Bank contacts consume equally many slots per shore in each half. Passage along a prescribed pair incurs no payment. In [Chapter 5](#5-installation-on-the-physical-cube) all new stars and smoothing are internal. At most $r n^{-J_0}$ crossing endpoints have changed old amounts, each by $O(1)$. This includes nominations with both mates. At least $r/2$ surviving unchanged rungs have a price floor. Resolve the imbalance on these before transport. The resulting physical domain is fixed through Chapter 8. Clearing contacts at the wire blocks there does not delete the blocks.
2. **A1.** Inflate with its retention included. Each mesh transfer or joint pruning shifts mass between the two terms of X on the same edge. The early matching erasure sends a centered amount on each type. On an odd trail the sum of signed crossing changes is the signed degree change inside the half, bounded by the two endpoints even for an exponentially long trail. Charge this as **one** centered term per trail that meets the cut. Flexible crossing terms are excluded from the ordinary corrections by adding a dummy shared only by that pair. Their normalized raw product has mean one. These changes have bounded seed incidence. At the Taylor step, the price and concentrated polynomials each preserve their per-edge means by Chapters 6a–c. Polynomial coefficient incidence suffices here in place of bounded lists. Use the batch tests of [A1](#6-a1-paid-grid-on-the-installed-board) before clipping, budgeting the per-crossing clipping error separately. This gives arbitrarily high prescribed accuracy for $\Delta_b(dT+L_{\rm price})$.
3. **B.** Take the incoming array of A1 as it stands, carrying its previous signed discrepancy separately. The reference expectations are $\mathbb E[d_0D]=dT$ and $\mathbb E[Vh]=L_{\rm price}$ for raw outputs including centered moves. On the unrestricted input use the adaptive read and one-change bounds of [Chapters 7a](#7a-joint-loads-and-exchangeable-comparison) and [7d](#7d-payment-on-a-sampled-layer) to give variance $r n^{O(1)}$ for the signed sum, then intersect the resulting Chebyshev test with the flag tests. Unlike a local-lemma event of tiny total success probability, the simultaneous ball test here succeeds with probability tending to one. Enlarge flags only a fixed distance. Charge polynomial worst-case crossing change per flag within that distance of the rungs, and take the near-rung tolerance after this loss. Smoothing is internal. Thus [Chapter 7e](#7e-one-realization-signed-error-and-exactness) can correct exactly as in step 1.
4. **S and last exposure.** In [Chapter 8](#8-protecting-transport-and-removing-all-returns) retain the **actual** Vh on unaffected edges even if the underlying discount changes. Proximity to S controls the signed edit. Repay internally up to small errors and again resolve using at least $r/2$ rungs before tiny internal transport. In [last exposure](#8a-last-exposure-with-exact-conditional-factors) the conditional mean identity holds on every crossing including shared vacancies, and crossings are excluded from moves. Concentrated changes are centered too. Impose batch tests for actual changes at every round. Splitting over free slots preserves the signed sum. At least $r n^{-K}$ nominated rungs have both blocks free. A final discrepancy of at most $r n^{-A}$ costs $O(n^{K-A})$ per such incidence. Transport internally on the supported graph only.
5. **Terminals.** Approach installation in [Chapter 9](#9-terminal-options-and-rare-crossings) consumes internal contacts, possibly passing through marked rungs. Count remaining slot demand as remaining physical capacity minus remaining concentrated degree. Thus only removed crossing contacts of D and lost crossing prices change the discrepancy. One removed endpoint suffices to count a deleted edge, and each removed edge is counted once. New prices and smoothing are internal. Keep $r n^{-K}$ unchanged nominations in each orientation and repay the discrepancy on surviving old prices before internal correction. This yields exact Q, while its crossing prices can still be essential.
6. **Integer balancing.** Select disjoint supported crossings with their exact marginal probabilities under the unrestricted proposal law. Their signed expectation is the signed free-slot count of $H_0$ by exactness of Q. Only a signed tolerance is needed in that experiment. A positive integer residual means that additional crossings with row in $H_0$ are needed, a negative one requires the opposite orientation. Select exactly the absolute residual number, with spacing as in Chapter 9. This makes each internal board balanced **as an integer count**. The P pairing is still allowed to cross. The two-board [merger](#10-one-assignment-with-no-ordinary-circuit) corrects the small internal price errors after the role tests and jump additions, then uses a common action space. All physical contacts implementing jumps are internal. A prescribed rung can still be traversed inside a root attachment. It consumes no contact demand in this accounting. System switches consume the same slots in every setting.

No later small tolerance changes the early nomination power K. Each exposure requiring arbitrary fixed precision starts with extra powers for the logarithmic number of rounds and any fixed conversions. Batch sizes for large r are always polynomial, with exponents chosen after the relevant coefficient or read bounds. In the ordinary regime there is only the global equality of the two shore totals.

## References

[1] [*Near-perfect matchings in hypercubes extend to Hamilton cycles*](https://github.com/emzeay/near-perfect-hypercube-matchings/blob/c6a4061ac98329ce18a500118fdb699ad3ad3407/proof.pdf). Manuscript, 23 November 2026. Main theorem, p. 1.

[2] [*Talagrand’s convex distance inequality*](https://sites.math.duke.edu/~nickcook/talagrand.pdf#page=2). See Theorem 1 for the product-space bound used in Chapter 7e.
