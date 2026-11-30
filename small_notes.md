# Small Notes

**Definition (Lindelöf Space).** Let $X$ be a topological space. We say $X$ is a *Lindelöf space* if every cover of open subsets contains a countable subcover.

**The closed-set version:** $X$ is Lindelöf iff every family of closed sets with empty intersection contains a countable subfamily with empty intersection.

**Definition (The Quotient Space).** Let $(X,\tau_X)$ be a topological space and let $\sim$ be an equivalence relation on $X$. For $x\in X$ denote by $[x]$ its equivalence class, and let

$$
\pi\colon X\longrightarrow X/{\sim},\qquad \pi(x):=[x],
$$

be the canonical projection. The *quotient topology* on the set $X/{\sim}$ of equivalence classes is

$$
\tau_{X/{\sim}}:=\bigl\{\,U\subseteq X/{\sim}:\ \pi^{-1}(U)\in\tau_X\,\bigr\}.
$$

The topological space $(X/{\sim},\tau_{X/{\sim}})$ is called the *quotient space* of $X$ by $\sim$ (also *identification space* or *decomposition space*), and $\pi$ is called the *quotient projection*.

**Remark.** $\tau_{X/{\sim}}$ is a topology because $\pi^{-1}$ preserves arbitrary unions and finite intersections, and $\pi^{-1}(\varnothing)=\varnothing$, $\pi^{-1}(X/{\sim})=X$. Thus, a subset of $X/{\sim}$ is open precisely when its full preimage in $X$ is open.

**Definition (Disjoint Union Topology).** Let $\{X_i\}_{i\in I}$ be a family of topological spaces, and let $X=\bigsqcup_{i\in I}X_i$ with natural injections $\iota_j\colon X_j\hookrightarrow X$. The *disjoint union topology* (or *topological sum*) on $X$ is the finest topology making all $\iota_j\ (j\in I)$ continuous; equivalently,

$$
U\subseteq X \text{ is open} \iff \iota_i^{-1}(U) \text{ is open in } X_i \text{ for every } i\in I.
$$

The space $X$ with this topology is called the *disjoint union* of the family $\{X_i\}_{i\in I}$, written $\bigsqcup_{i\in I}X_i$.

**Definition (Compact exhaustion).** A *compact exhaustion* of a topological space $X$ is a sequence of compact subsets

$$
K_1\subseteq K_2\subseteq K_3\subseteq\cdots\subseteq X
$$

such that

$$
K_n\subseteq \operatorname{int}(K_{n+1}) \quad \text{for all } n\ge 1,
\qquad\text{and}\qquad
X=\bigcup_{n=1}^{\infty}K_n .
$$

(Under a common weaker convention, the interior condition is dropped, and one requires only $K_n\subseteq K_{n+1}$ for all $n$ together with $X=\bigcup_{n\ge 1}K_n$.)

**Proposition.** *A second-countable, locally compact Hausdorff space admits an exhaustion by compact sets.*

*Proof.* Let $X$ be such a space. Because $X$ is a locally compact Hausdorff space, it has a basis of precompact open subsets; since it is second-countable, it is covered by countably many such sets. Let $(U_i)_{i=1}^\infty$ be such a cover. Beginning with $K_1=\overline{U_1}$, assume by induction that we have constructed compact sets $K_1,\dots,K_k$ satisfying $U_i\subseteq K_i$ and $K_{i-1}\subset\operatorname{Int}K_i$. Because $K_k$ is compact, there is some $m_k\ge k+1$ such that $K_k\subset U_1\cup U_2\cup\cdots\cup U_{m_k}$. Let $K_{k+1}=\overline{U_1}\cup\cdots\cup\overline{U_{m_k}}$ do the trick. And overall, by induction, we have $X=\bigcup_i K_i$. ∎

**Definition (Jacobian matrix).** Let $U\subseteq\mathbb{R}^n$ be open and let $F=(F_1,\dots,F_m)\colon U\to\mathbb{R}^m$ be differentiable. The *Jacobian matrix* of $F$ at $a\in U$ is the $m\times n$ matrix of first partial derivatives

$$
J_F(a)=\left(\frac{\partial F_i}{\partial x_j}(a)\right)_{\substack{1\le i\le m\\ 1\le j\le n}}
=\begin{pmatrix}
\dfrac{\partial F_1}{\partial x_1}(a) & \cdots & \dfrac{\partial F_1}{\partial x_n}(a)\\[2mm]
\vdots & \ddots & \vdots\\[2mm]
\dfrac{\partial F_m}{\partial x_1}(a) & \cdots & \dfrac{\partial F_m}{\partial x_n}(a)
\end{pmatrix}\in M_{m\times n}(\mathbb{R}).
$$

It is the matrix, relative to the standard bases, of the total derivative $DF(a)\colon\mathbb{R}^n\to\mathbb{R}^m$, i.e.

$$
DF(a)(h)=J_F(a)\,h \qquad \text{for all } h\in\mathbb{R}^n .
$$

More generally, if $F\colon M\to N$ is a smooth map of smooth manifolds and $(U,\varphi)$, $(V,\psi)$ are charts with $p\in U$, $F(p)\in V$, then the Jacobian matrix of $F$ at $p$ with respect to these charts is the Jacobian matrix of the local expression $\psi\circ F\circ\varphi^{-1}$ at $\varphi(p)$.
