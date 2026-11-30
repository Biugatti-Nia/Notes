# Previous Chapters

*Li Heng*

## Chapter 1

### Topological Properties of Manifolds

**Definition (Topological $n$-manifold).** $M$ is a *topological $n$-manifold* if:

- $M$ is a Hausdorff space;
- $M$ is second-countable;
- $M$ is locally Euclidean of dimension $n$.

**Definition (Coordinate chart).** A *coordinate chart* on $M$ is a pair $(U,\varphi)$, where $U$ is an open subset of $M$ and $\varphi\colon U\to\hat U$ is a homeomorphism ($\hat U\subseteq\mathbb{R}^n$).

**Lemma.** Every topological manifold has a countable basis of precompact coordinate balls.

*Proof.* First consider the special case in which $M$ can be covered by a single chart. Let

$$
\mathcal{B}:=\bigl\{\,B_r(x)\subseteq\mathbb{R}^n:\ r,x\text{ rational},\ \exists\,r'>r\ \text{s.t.}\ B_{r'}(x)\subseteq\widehat U\,\bigr\}.
$$

Then every ball in $\mathcal{B}$ is precompact, and $\mathcal{B}$ is a countable basis.

Now let $M$ be an arbitrary manifold. Since $M$ is second-countable, it can be covered by countably many charts $\{(U_i,\varphi_i)\}$; the union of the countable bases of these charts forms a countable basis of precompact balls. ∎

### Connectivity

**Proposition.** Let $M$ be a topological manifold.

- (a) $M$ is locally path-connected.
- (b) $M$ is connected iff $M$ is path-connected.
- (c) The components of $M$ are the same as its path components.
- (d) $M$ has countably many components, each of which is an open subset of $M$ and a connected topological manifold.

### Local Compactness and Paracompactness

**Proposition.** Every topological manifold is locally compact.

*Proof.* By the lemma above. ∎

**Definition.** A collection $\mathcal{X}$ of subsets of $M$ is said to be *locally finite* if each point of $M$ has a neighborhood that intersects at most finitely many of the sets in $\mathcal{X}$. Given a cover $\mathcal{U}$ of $M$, another cover $\mathcal{V}$ of $M$ is called a *refinement* of $\mathcal{U}$ if for each $V\in\mathcal{V}$ there exists $U\in\mathcal{U}$ such that $V\subseteq U$. We say $M$ is *paracompact* if every open cover of $M$ admits an open, locally finite refinement.

**Theorem (Manifolds are paracompact).** Given a manifold $M$, an open cover $\mathcal{X}$ of $M$, and any basis $\mathcal{B}$, there exists a countable, locally finite open refinement of $\mathcal{X}$ consisting of elements of $\mathcal{B}$.

*Proof.* Let $(K_j)_{j=1}^{\infty}$ be an exhaustion of $M$ by compact sets. Let

$$
V_j:=K_{j+1}\setminus\operatorname{int}K_j,\qquad
W_j:=K_{j+2}\setminus\operatorname{int}K_{j-1}.
$$

Then $V_j\subset W_j$.

For every $x\in V_j$, there exists $X_\alpha\in\mathcal{X}$ such that $x\in X_\alpha$. There exists $B_x\in\mathcal{B}$ such that

$$
x\in B_x\subseteq X_\alpha\cap W_j.
$$

Then $\{B_x\}$ is an open cover of $V_j$, hence has a finite subcover. The union of all such finite subcovers forms a countable open locally finite refinement of $\mathcal{X}$. ∎

### Fundamental Groups of Manifolds

**Proposition.** The fundamental group of a topological manifold is countable.

*Proof.* Let $M$ be a topological manifold. By Lemma 1.10, there is a countable collection $\mathcal{B}$ of coordinate balls covering $M$. For any pair of coordinate balls $B,B'\in\mathcal{B}$, the intersection $B\cap B'$ has at most countably many components, each of which is path-connected. Let $\mathcal{X}$ be a countable set containing a point from each component of $B\cap B'$ for each $B,B'\in\mathcal{B}$ (including $B=B'$). For each $B\in\mathcal{B}$ and each $x,x'\in\mathcal{X}$ such that $x,x'\in B$, let $h^B_{x,x'}$ be some path from $x$ to $x'$ in $B$.

Since the fundamental groups based at any two points in the same component of $M$ are isomorphic, and $\mathcal{X}$ contains at least one point in each component of $M$, we may as well choose a point $p\in\mathcal{X}$ as base point. Define a *special loop* to be a loop based at $p$ that is equal to a finite product of paths of the form $h^B_{x,x'}$. Clearly, the set of special loops is countable, and each special loop determines an element of $\pi_1(M,p)$. To show that $\pi_1(M,p)$ is countable, therefore, it suffices to show that each element of $\pi_1(M,p)$ is represented by a special loop.

Suppose $f\colon[0,1]\to M$ is a loop based at $p$. The collection of components of sets of the form $f^{-1}(B)$ as $B$ ranges over $\mathcal{B}$ is an open cover of $[0,1]$, so by compactness it has a finite subcover. Thus there are finitely many numbers

$$
0=a_0<a_1<\cdots<a_k=1
$$

such that $[a_{i-1},a_i]\subseteq f^{-1}(B)$ for some $B\in\mathcal{B}$. For each $i$, let $f_i$ be the restriction of $f$ to the interval $[a_{i-1},a_i]$, reparametrized so that its domain is $[0,1]$, and let $B_i\in\mathcal{B}$ be a coordinate ball containing the image of $f_i$. For each $i$, we have $f(a_i)\in B_i\cap B_{i+1}$, and there is some $x_i\in\mathcal{X}$ that lies in the same component of $B_i\cap B_{i+1}$ as $f(a_i)$. Let $g_i$ be a path in $B_i\cap B_{i+1}$ from $x_i$ to $f(a_i)$ (Fig. 1.5), with the understanding that $x_0=x_k=p$, and $g_0$ and $g_k$ are both equal to the constant path $c_p$ based at $p$. Then, because $\overline{g}_i\cdot g_i$ is path-homotopic to a constant path (where $\overline{g}_i(t)=g_i(1-t)$ is the reverse path of $g_i$), $\ldots$ ∎

<https://chat.deepseek.com/share/po7ltghzcjiken7uwz>

### Smooth Structure

**Definition.** Two charts $(U,\varphi)$, $(V,\psi)$ are said to be *smoothly compatible* if either $U\cap V=\varnothing$ or the transition map $\psi\circ\varphi^{-1}$ is a diffeomorphism.

**Definition.** An *atlas* for $M$ is called a *smooth atlas* iff any two charts in $\mathcal{A}$ are smoothly compatible. A smooth atlas on $M$ is *maximal* if it is not properly contained in any larger smooth atlas.

**Definition.** Let $M$ be a topological manifold. A *smooth structure* on $M$ is a maximal smooth atlas. A *smooth manifold* is a pair $(M,\mathcal{A})$.

**Proposition.** Let $M$ be a topological manifold.

- (a) Every smooth atlas $\mathcal{A}$ for $M$ is contained in a unique maximal smooth atlas.
- (b) Two smooth atlases for $M$ determine the same smooth structure iff their union is a smooth atlas.

*Proof.* Let $\overline{\mathcal{A}}$ denote the set of all charts that are smoothly compatible with all charts in $\mathcal{A}$. For all $(U,\varphi),(V,\psi)\in\overline{\mathcal{A}}$, we want to prove that $\psi\circ\varphi^{-1}$ is smooth. Let $x=\varphi(p)\in\varphi(U\cap V)$; then there exists $(W,\theta)\in\mathcal{A}$ such that $p\in W$, and $\theta\circ\varphi^{-1}$ and $\psi\circ\theta^{-1}$ are smooth. Hence

$$
\psi\circ\varphi^{-1}=(\psi\circ\theta^{-1})\circ(\theta\circ\varphi^{-1})
$$

is smooth on $U\cap V\cap W$. Therefore $\overline{\mathcal{A}}$ is a smooth atlas. Then obviously $\overline{\mathcal{A}}$ is maximal, and unique. ∎

**Remark.** A $C^0$ manifold is a topological manifold.

### Local Coordinate Representations

**Definition.** Let $(M,\mathcal{A})$ be a smooth manifold. A chart $(U,\varphi)\in\mathcal{A}$ is called a *smooth chart*, and $\varphi$ is called a *smooth coordinate map*. A *smooth coordinate ball* means a smooth coordinate domain whose image under a smooth coordinate map is a ball in Euclidean space.

**Definition.** A set $B\subseteq M$ is a *regular coordinate ball* if there is a smooth coordinate ball $B'\supseteq\overline{B}$ and a smooth coordinate map $\varphi\colon B'\to\mathbb{R}^n$ such that for some $0<r<r'$,

$$
\varphi(B)=B_r(0),\qquad
\varphi(\overline{B})=\overline{B_r(0)},\qquad
\varphi(B')=B_{r'}(0).
$$

**Proposition.** Every smooth manifold has a countable basis of regular coordinate balls.

**Lemma (Smooth Manifold Chart Lemma).** Let $M$ be a set, and suppose we are given a collection $\{U_\alpha\}$ of subsets of $M$ together with maps $\varphi_\alpha\colon U_\alpha\to\mathbb{R}^n$ such that the following properties are satisfied:

- (i) For each $\alpha$, $\varphi_\alpha$ is a bijection onto its image.
- (ii) For all $\alpha,\beta$, the sets $\varphi_\alpha(U_\alpha\cap U_\beta)$ and $\varphi_\beta(U_\alpha\cap U_\beta)$ are open in $\mathbb{R}^n$.
- (iii) $\varphi_\alpha\circ\varphi_\beta^{-1}\colon\varphi_\beta(U_\alpha\cap U_\beta)\to\varphi_\alpha(U_\alpha\cap U_\beta)$ is smooth.
- (iv) Countably many of the $U_\alpha$ cover $M$.
- (v) For all $p,q\in M$, either there is some $U_\alpha$ containing both $p$ and $q$, or there exist $U_\alpha,U_\beta$ with $U_\alpha\cap U_\beta=\varnothing$ such that $p\in U_\alpha$ and $q\in U_\beta$.

Then $M$ has a unique smooth structure such that each $(U_\alpha,\varphi_\alpha)$ is a smooth chart.

*Proof.* We define a topology by taking all sets of the form $\varphi_\alpha^{-1}(V)$, with $V$ open in $\mathbb{R}^n$, as a basis. To prove that this is a basis, we need to show that for all

$$
p\in\varphi_\alpha^{-1}(V)\cap\varphi_\beta^{-1}(W)
$$

there exists $U$ such that

$$
p\in\varphi_\gamma^{-1}(U)\subseteq\varphi_\alpha^{-1}(V)\cap\varphi_\beta^{-1}(W).
$$

Indeed,

$$
\varphi_\alpha^{-1}(V)\cap\varphi_\beta^{-1}(W)
=\varphi_\alpha^{-1}\bigl(V\cap\varphi_\alpha(\varphi_\beta^{-1}(W))\bigr)
$$

is a basis set. So the sets $\{\varphi_\alpha^{-1}(V)\}$ form a topology basis.

From (i) and (ii), $M$ is locally Euclidean; (v) implies that $M$ is Hausdorff; (iii) implies that we obtain a smooth atlas. Hence, a smooth structure exists. The uniqueness is clear. ∎

**Grassmann Manifolds.** Let $V$ be an $n$-dimensional real vector space. For any integer $0\le k\le n$, we let $G_k(V)$ denote the set of all $k$-dimensional linear subspaces of $V$. We will show that $G_kV$ can be naturally given the structure of a smooth manifold of dimension $k(n-k)$. With this structure, it is called a *Grassmann manifold*, or simply a *Grassmannian*.

Let $P$ and $Q$ be any complementary subspaces of $V$ of dimension $k$ and $n-k$, respectively, so that $V=P\oplus Q$. The graph of any linear map $X\colon P\to Q$ can be identified with a $k$-dimensional subspace $\Gamma(X)\subseteq V$, defined by

$$
\Gamma(X)=\{v+Xv:v\in P\}.
$$

Let $L(P;Q)$ denote the vector space of linear maps from $P$ to $Q$, and let $U_Q$ denote the subset of $G_k(V)$ consisting of $k$-dimensional subspaces whose intersection with $Q$ is trivial. The assignment $X\mapsto\Gamma(X)$ defines a map $\Gamma\colon L(P;Q)\to U_Q$, and $\Gamma$ is a bijection. Let $\varphi=\Gamma^{-1}\colon U_Q\to L(P;Q)$. By choosing bases for $P$ and $Q$, we can identify $L(P;Q)$ with $(n-k)\times n$ matrices and hence with $\mathbb{R}^{k(n-k)}$, and thus we can think of $(U_Q,\varphi)$ as a coordinate chart. So that all such $(U_Q,\varphi)$ forms a smooth atlas for $G_kV$.

### Topological Manifolds with Boundary

**Theorem.** If $M$ is a topological manifold with boundary, then each point of $M$ is either a boundary point or an interior point, but not both. Thus $\ldots$

**Theorem (Smooth Invariance of the Boundary).** Let $M$ be a manifold with boundary, and $p\in M$. If there is some smooth chart $(U,\varphi)$ for $M$ such that $\varphi(U)\subseteq\mathbb{H}^n$ and $\varphi(p)\in\partial\mathbb{H}^n$, then the same is true for every smooth chart whose domain contains $p$.

*Proof.* Let $\tau=\varphi\circ\psi^{-1}$, $x_0=\psi(p)$, $y_0=\varphi(p)$. Then there exist a neighborhood $W$ of $y_0$ and a smooth map $\eta\colon W\to\mathbb{R}^n$ such that

$$
\eta|_{W\cap\varphi(U\cap V)}=\tau^{-1}.
$$

Let $B$ be an open ball centered at $x_0$ such that $B\subseteq\tau^{-1}(W)$. Then

$$
\eta\circ\tau|_B=\operatorname{Id}_B
\;\Longrightarrow\;
D\eta(\tau(x))\cdot D\tau(x)=I
$$

for $x\in B$, so $D\tau(x)$ is nonsingular and hence $\tau$ is open, contradicting $y_0\in\partial\mathbb{H}^n$. ∎

**Exercise.** Show that a locally Euclidean Hausdorff space is a manifold iff it is $\sigma$-compact.

**Solution.** We only need to prove that a locally Euclidean Hausdorff compact space $X$ is second-countable. Indeed, for point $p\in X$, let $U_p$ be its neighborhood such that $U_p\cong E^n$, $\{U_p\}_{p\in X}$ is an open cover of $X$. Therefore, $\exists$ a finite subcover $\{U_p\}_{p\in I}$. $\forall p\in I$, $\exists\,\mathcal{B}_p$ which is a countable basis of $U_p$, and $\mathcal{B}=\bigcup_{p\in I}\mathcal{B}_p$ does the trick. ∎

## Chapter 2: Smooth Maps

### Smooth Functions and Smooth Maps

#### Smooth functions on manifolds

**Definition.** $f$ is a *smooth function* if for every $p\in M$ there exists a smooth chart $(U,\varphi)$ for $M$ whose domain contains $p$ such that $f\circ\varphi^{-1}$ is smooth on $\widehat U=\varphi(U)\subseteq\mathbb{R}^n$.

**Remark.** $C^\infty(M)$ denotes the set of all smooth functions $f\colon M\to\mathbb{R}$. It is a vector space over $\mathbb{R}$.

<https://chat.deepseek.com/share/cmpnbb3icwx6xi65lm>

**Definition.** Given $f\colon M\to\mathbb{R}^k$ and a smooth chart $(U,\varphi)$ for $M$, the function $\widehat f\colon\varphi(U)\to\mathbb{R}^k$ defined by $\widehat f(x)=f\circ\varphi^{-1}(x)$ is called the *coordinate representation* of $f$.

#### Smooth maps between manifolds

**Definition.** Let $M,N$ be smooth manifolds, and let $F\colon M\to N$ be any map. We say that $F$ is a *smooth map* if for every $p\in M$ there exist a smooth chart $(U,\varphi)$ for $M$ with $p\in U$ and a smooth chart $(V,\psi)$ for $N$ with $F(p)\in V$ and $F(U)\subseteq V$ such that $\psi\circ F\circ\varphi^{-1}$ is smooth.

**Proposition.** Every smooth map is continuous.

*Proof.* Suppose $M,N$ are smooth manifolds with or without boundary, and $F\colon M\to N$ is smooth. Given $p\in M$, there exist charts $(U,\varphi)$ and $(V,\psi)$ such that $\psi\circ F\circ\varphi^{-1}\colon\varphi(U)\to\psi(V)$ is smooth, hence continuous. Since $\varphi,\psi$ are homeomorphisms,

$$
F|_U=\psi^{-1}\circ(\psi\circ F\circ\varphi^{-1})\circ\varphi
$$

is continuous. Thus $F$ is continuous in a neighborhood of each point, hence $F$ is continuous. ∎

<https://chat.deepseek.com/share/cuwqw8w3w3543y61wc>

**Proposition (Equivalent characterization of smoothness).** $F\colon M\to N$ is smooth iff either of the following conditions is satisfied.

- (a) For every $p\in M$, there exist $(U,\varphi)$ containing $p$ and $(V,\psi)$ containing $F(p)$ such that $U\cap F^{-1}(V)$ is open in $M$ and

$$
\psi\circ F\circ\varphi^{-1}\colon\varphi(U\cap F^{-1}(V))\to\psi(V)
$$

is smooth.

- (b) $F$ is continuous and there exist smooth atlases $\{(U_\alpha,\varphi_\alpha)\}$ and $\{(V_\beta,\psi_\beta)\}$ such that for all $\alpha,\beta$,

$$
\psi_\beta\circ F\circ\varphi_\alpha^{-1}\colon\varphi_\alpha(U_\alpha\cap F^{-1}(V_\beta))\to\psi_\beta(V_\beta)
$$

is smooth.

**Proposition (Smoothness is local).**

- (a) If every point $p\in M$ has a neighborhood $U$ such that $F|_U$ is smooth, then $F$ is smooth.
- (b) If $F$ is smooth, then its restriction to every open subset is smooth.

**Corollary (Gluing lemma for smooth maps).** Let $M,N$ be smooth manifolds, and let $\{U_\alpha\}_{\alpha\in A}$ be an open cover of $M$. Suppose that for each $\alpha\in A$ we are given a smooth map $\widetilde{F}_\alpha\colon U_\alpha\to N$ such that the maps agree on overlaps:

$$
\widetilde{F}_\alpha|_{U_\alpha\cap U_\beta}=\widetilde{F}_\beta|_{U_\alpha\cap U_\beta}.
$$

Then there exists a unique smooth map $F\colon M\to N$ such that $F|_{U_\alpha}=\widetilde{F}_\alpha$ for all $\alpha$.

**Definition.** Let $F\colon M\to N$ be a smooth map, and let $(U,\varphi)$, $(V,\psi)$ be smooth charts. Then

$$
\widehat F=\psi\circ F\circ\varphi^{-1}
$$

is the *coordinate representation* of $F$ with respect to the given coordinates.

**Proposition.**

- (a) The constant map $c\colon M\to N$ is smooth.
- (b) The identity map of $M$ is smooth.
- (c) If $U\subseteq M$ is a submanifold with or without boundary, then the inclusion map $U\hookrightarrow M$ is smooth.
- (d) If $F\colon M\to N$ and $G\colon N\to P$ are smooth, then so is $G\circ F\colon M\to P$.

**Proposition.** Let $M_1,\dots,M_k,N$ be smooth manifolds with or without boundary such that at most one of $M_1,\dots,M_k$ has nonempty boundary. Let $\pi_i$ be the projection from $M_1\times\cdots\times M_k$ to $M_i$. Then

$$
F\colon N\to M_1\times\cdots\times M_k
$$

is smooth iff $F_i=\pi_i\circ F\colon N\to M_i$ is smooth for each $i$.

**Definition.** A *diffeomorphism* from $M$ to $N$ is a smooth bijective map $F\colon M\to N$ which has a smooth inverse. We say that $M$ and $N$ are *diffeomorphic* if there exists a diffeomorphism between $M$ and $N$.

**Proposition (Properties of diffeomorphisms).**

- (a) Every composition of diffeomorphisms is a diffeomorphism.
- (b) Every finite product of diffeomorphisms is a diffeomorphism.
- (c) Every diffeomorphism is a homeomorphism and is open.
- (d) The restriction of a diffeomorphism to an open submanifold with or without boundary is a diffeomorphism onto its image.
- (e) "Diffeomorphic" is an equivalence relation on the class of all smooth manifolds with or without boundary.

**Theorem (Diffeomorphism Invariance of Dimension).** A nonempty smooth manifold of dimension $m$ cannot be diffeomorphic to an $n$-manifold unless $m=n$.

**Theorem (Diffeomorphic Invariance of the Boundary).** Suppose $M,N$ are smooth manifolds with boundary, and $F\colon M\to N$ is a diffeomorphism. Then $F(\partial M)=\partial N$, and $F|_{\partial M}$ is a diffeomorphism between $\operatorname{Int}M$ and $\operatorname{Int}N$.

### Partitions of Unity

**Lemma.** The function $f\colon\mathbb{R}\to\mathbb{R}$ defined by

$$
f(t)=
\begin{cases}
e^{-1/t}, & t>0,\\
0, & t\le 0
\end{cases}
$$

is smooth.

**Lemma.** Given any real numbers $r_1<r_2$, there exists a smooth function $h\colon\mathbb{R}\to\mathbb{R}$ such that

$$
h(t)=1\quad\forall t\le r_1,\qquad h(t)=0\quad\forall t\ge r_2.
$$

*Proof.* Let $f$ be the function of the previous lemma, and set

$$
h(t):=\frac{f(r_2-t)}{f(r_2-t)+f(t-r_1)}.
$$

The desired properties of $h$ follow easily from those of $f$. ∎

A function like $h$ is usually called a *cutoff function*.

**Lemma.** Given any positive real numbers $r_1<r_2$, there exists a smooth function $H\colon\mathbb{R}^n\to\mathbb{R}$ such that $H\equiv 1$ on $\overline{B}_{r_1}(0)$ and $H\equiv 0$ on $\mathbb{R}^n\setminus B_{r_2}(0)$.

*Proof.* Set $H(x)=h(|x|)$. ∎

A function like $H$ is called a *smooth bump function*.

**Definition.** If $f$ is a real-valued or vector-valued function on a topological space $M$, the *support* of $f$, denoted by $\operatorname{supp}f$, is the closure of the set of points where $f$ is nonzero. If $\operatorname{supp}f$ is contained in some set $U\subseteq M$, we say that $f$ is *supported in* $U$. A function $f$ is *compactly supported* if $\operatorname{supp}f$ is a compact set.

**Definition.** Let $\mathcal{X}=(X_\alpha)_{\alpha\in A}$ be an arbitrary open cover of $M$. A *partition of unity subordinate to* $\mathcal{X}$ is an indexed family $(\psi_\alpha)_{\alpha\in A}$ of continuous functions $\psi_\alpha\colon M\to\mathbb{R}$ with the following properties:

- (i) $0\le\psi_\alpha(x)\le 1$ for all $\alpha\in A$ and all $x\in M$;
- (ii) $\operatorname{supp}\psi_\alpha\subseteq X_\alpha$ for each $\alpha\in A$;
- (iii) the family of supports $(\operatorname{supp}\psi_\alpha)_{\alpha\in A}$ is locally finite;
- (iv) $\sum_{\alpha\in A}\psi_\alpha(x)=1$ for all $x\in M$.

**Definition.** If $M$ is a smooth manifold with or without boundary, a partition of unity is one for which each of the functions $\psi_\alpha$ is smooth.

**Theorem (Existence of Partitions of Unity).** Suppose $M$ is a smooth manifold with or without boundary, and $\mathcal{X}=(X_\alpha)_{\alpha\in A}$ is any indexed open cover of $M$. Then there exists a smooth partition of unity subordinate to $\mathcal{X}$.

*Proof.* For simplicity, suppose $M$ is a smooth manifold without boundary. Each set $X_\alpha$ is a smooth manifold in its own right, and thus has a basis $\mathcal{B}_\alpha$ of regular coordinate balls by the proposition above. Hence $\mathcal{B}=\bigcup_\alpha\mathcal{B}_\alpha$ is a basis for the topology of $M$. Therefore $\mathcal{X}$ has a locally finite refinement $\{B_i\}$ consisting of elements of $\mathcal{B}$. The family $\{\overline{B_i}\}$ is also locally finite.

Since $B_i$ is a regular coordinate ball in some $X_\alpha$, there exist $B_i'\subseteq X_\alpha$ with $B_i'\supseteq\overline{B_i}$ and a smooth coordinate map $\varphi_i\colon B_i'\to\mathbb{R}^n$ such that, for some $0<r_i<r_i'$,

$$
\varphi_i(B_i)=B_{r_i}(0),\qquad
\varphi_i(\overline{B_i})=\overline{B_{r_i}(0)},\qquad
\varphi_i(B_i')=B_{r_i'}(0).
$$

For each $i$, define a function $f_i\colon M\to\mathbb{R}$ by

$$
f_i:=
\begin{cases}
H_i\circ\varphi_i, & \text{on } B_i',\\
0, & \text{on } M\setminus B_i',
\end{cases}
$$

where $H_i\colon\mathbb{R}^n\to\mathbb{R}$ is a smooth function positive in $B_{r_i}(0)$ and $0$ outside. Then $\operatorname{supp}f_i=\overline{B_i}$.

Define $f\colon M\to\mathbb{R}$ by

$$
f(x)=\sum_i f_i(x).
$$

Then $f$ is smooth. Since every point lies in some $B_i$, we have $f(x)>0$ everywhere on $M$. Hence

$$
g_i\colon M\to\mathbb{R},\qquad g_i(x)=\frac{f_i(x)}{f(x)}
$$

is smooth.

Finally, reindex our functions. Because $\{B_i\}$ is a refinement of $\mathcal{X}$, for each $i$ we can choose some index $\alpha(i)\in A$ such that $B_i'\subseteq X_{\alpha(i)}$. For each $\alpha\in A$, define $\psi_\alpha\colon M\to\mathbb{R}$ by

$$
\psi_\alpha=\sum_{i:\,\alpha(i)=\alpha}g_i
$$

(and $\psi_\alpha=0$ if there is no $i$ with $\alpha(i)=\alpha$). Then

$$
\operatorname{supp}\psi_\alpha
=\overline{\bigcup_{\alpha(i)=\alpha}B_i}
=\bigcup_{\alpha(i)=\alpha}\overline{B_i}
\subseteq X_\alpha,
$$

so $(\psi_\alpha)_{\alpha\in A}$ is a smooth partition of unity. ∎

#### Applications of Partitions of Unity

**Definition.** A continuous function $\psi\colon M\to\mathbb{R}$ is called a *bump function for $A$ supported in $U$* if $0\le\psi\le 1$ on $M$, $\psi\equiv 1$ on $A$, and $\operatorname{supp}\psi\subseteq U$.

**Proposition (Existence of Smooth Bump Functions).** Let $M$ be a smooth manifold with or without boundary. For any closed subset $A\subseteq M$ and any open subset $U$ containing $A$, there exists a smooth bump function for $A$ supported in $U$.

*Proof.* Consider $U_0=U$ and $U_1=M\setminus A$. Then $\{U_0,U_1\}$ is an open cover. Let $\{\psi_0,\psi_1\}$ be a smooth partition of unity subordinate to $\{U_0,U_1\}$. Then $\psi_0$ has the required properties. ∎

**Lemma (Extension Lemma for Smooth Functions).** Suppose $M$ is a smooth manifold with or without boundary, $A\subseteq M$ is a closed set, and $f\colon A\to\mathbb{R}^k$ is a smooth function. For any open subset $U$ containing $A$, there exists a smooth function $\widetilde f\colon M\to\mathbb{R}^k$ such that $\widetilde f|_A=f$ and $\operatorname{supp}\widetilde f\subseteq U$.

*Proof.* For each $p\in A$, choose a neighborhood $W_p$ and a function $\widetilde f_p\colon W_p\to\mathbb{R}^k$ that agrees with $f$ on $W_p\cap A$. We assume that $W_p\subseteq U$. Then

$$
\{W_p:p\in A\}\cup\{M\setminus A\}
$$

is an open cover of $M$. Let $\{\psi_p:p\in A\}\cup\{\psi_1\}$ be a smooth partition of unity subordinate to this cover such that $\operatorname{supp}\psi_p\subseteq W_p$ and $\operatorname{supp}\psi_1\subseteq M\setminus A$. Define

$$
\widetilde f(x)=\sum_{p\in A}\psi_p(x)\widetilde f_p(x).
$$

Then $\widetilde f$ satisfies the required conditions. ∎

**Definition.** If $M$ is a topological space, an *exhaustion function* for $M$ is a continuous function $f\colon M\to\mathbb{R}$ with the property that the set

$$
f^{-1}((-\infty,c])
$$

(called a *sublevel set* of $f$) is compact for each $c\in\mathbb{R}$.

**Proposition (Existence of Smooth Exhaustion Functions).** Every smooth manifold with or without boundary admits a smooth positive exhaustion function.

*Proof.* Let $M$ be a smooth manifold with or without boundary. Let $\{V_j\}_{j=1}^{\infty}$ be any countable cover of $M$ by precompact open sets, and let $\{\psi_j\}$ be a smooth partition of unity subordinate to this cover. Define

$$
f(x)=\sum_{j=1}^{\infty}j\,\psi_j(x).
$$

Then $f$ is smooth and positive. To see that $f$ is an exhaustion function, let $c\in\mathbb{R}$ and let $N>c$ be a positive integer. If $p\notin\bigcup_{j=1}^{N}\overline{V_j}$, then $f(p)>c$. Equivalently, if $f(p)\le c$, then $p\in\bigcup_{j=1}^{N}\overline{V_j}$. Hence $f^{-1}((-\infty,c])$ is a closed subset of a compact set, and thus compact. ∎

**Proposition (Level Sets of Smooth Functions).** Let $M$ be a smooth manifold. If $K$ is any closed subset of $M$, there is a smooth nonnegative function $f\colon M\to\mathbb{R}$ such that $f^{-1}(0)=K$.

*Proof.* Begin with a special case in which $M\subseteq\mathbb{R}^n$ and $K\subseteq\mathbb{R}^n$ is a closed subset. For each $x\in M\setminus K$, $\exists\,0<r\le 1$ such that $B_r(x)\subseteq M\setminus K$. Then $\exists$ an open cover of countably many balls $\{B_{r_i}(x_i)\}_{i=1}^\infty$. Let $h\colon\mathbb{R}^n\to\mathbb{R}$ be a smooth bump function that is equal to $1$ on $\bar{B}_{1/2}(0)$ and supported in $B_1(0)$. For each positive integer $i$, let $C_i\ge 1$ be a constant that bounds the absolute values of $h$ and all its partial derivatives up through order $i$. Define $f\colon\mathbb{R}^n\to\mathbb{R}$ by

$$
f(x)=\sum_{i=0}^\infty \frac{r_i^i}{2^iC_i}\,h\!\left(\frac{x-x_i}{r_i}\right).
$$

Then it immediately follows that $f$ is zero in $K$ and positive elsewhere. And by calculation, $f$ is smooth.

Now let $M$ be an arbitrary smooth manifold, and $K\subseteq M$ be any closed subset. Let $\{B_\alpha\}$ be an open cover of $M$ by smooth coordinate balls, and let $\{\psi_\alpha\}$ be a subordinate partition of unity. Since each $B_\alpha$ is diffeomorphic to $\mathbb{R}^n$, the preceding argument shows that for each $\alpha$ there is a smooth nonnegative function $f_\alpha\colon B_\alpha\to\mathbb{R}$ such that $f_\alpha^{-1}(0)=B_\alpha\cap K$. The function $f=\sum_\alpha \psi_\alpha f_\alpha$ does the trick. ∎

**Exercise.** Suppose $A$ and $B$ are disjoint closed subsets of a smooth manifold $M$. Show that there exists $f\in C^\infty(M)$ such that $0\le f(x)\le 1$ for all $x\in M$, $f^{-1}(0)=A$, and $f^{-1}(1)=B$.

**Solution.** By the proposition above, we also have the conclusion that there exists $f_A\in C^\infty(M)$, s.t. $f_A^{-1}(0)=A$. Use the proposition above, there also exists $f_B\in C^\infty(M)$, s.t. $f_B^{-1}(0)=B$. Let $f=\dfrac{f_A}{f_A+f_B}$. Then it is easy to verify that $f$ satisfies all the conditions above! ∎
