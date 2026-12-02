# Chapter 3: Tangent Vectors

*Li Heng · 2026.11.23*

## Tangent Vectors

### Geometric Tangent Vectors

**Definition 3.1(geometric tangent vectors).** Given a point $a\in\mathbb{R}^n$, let us define the *geometric tangent space to $\mathbb{R}^n$ at $a$*, denoted by $\mathbb{R}_a^n$, to be the set $\{a\}\times\mathbb{R}^n=\{(a,v):v\in\mathbb{R}^n\}$. A *geometric tangent vector* in $\mathbb{R}^n$ is an element of $\mathbb{R}_a^n$ for some $a\in\mathbb{R}^n$.

**Remark.** We often abbreviate $(a,v)$ as $v_a$ (or sometimes $v|_a$).

**Definition 3.2(derivation on $\mathbb{R}^n$).** If $a$ is a point of $\mathbb{R}^n$, a map $\omega\colon C^\infty(\mathbb{R}^n)\to\mathbb{R}$ is called a *derivation at $a$* if it is linear over $\mathbb{R}$ and satisfies the following product rule:

$$
\omega(fg)=f(a)\omega(g)+g(a)\omega(f).
$$

Let $T_a\mathbb{R}^n$ denote the set of all derivations of $C^\infty(\mathbb{R}^n)$ at $a$.

**Lemma 3.3 (Properties of Derivations).** Suppose $a\in\mathbb{R}^n$, $\omega\in T_a\mathbb{R}^n$, and $f,g\in C^\infty(\mathbb{R}^n)$.

- (a) If $f$ is a constant function, then $\omega f=0$.
- (b) If $f(a)=g(a)=0$, then $\omega(fg)=0$.

**Proposition 3.4.** Let $a\in\mathbb{R}^n$.

- (a) For all $v_a\in\mathbb{R}_a^n$, the map $D_v|_a$ such that $D_v|_a(f)=D_vf(a)=\left.\dfrac{d}{dt}\right|_{t=0}f(a+tv)$ is a derivation at $a$.
- (b) The map $v_a\mapsto D_v|_a$ is an isomorphism from $\mathbb{R}_a^n$ onto $T_a\mathbb{R}^n$. (wow!)

*Proof.* The fact that $D_v|_a$ is a derivation is obvious. To prove that $v_a\mapsto D_v|_a$ is an isomorphism, we note first that it is linear. To see that it is injective, suppose $v_a\in\mathbb{R}_a^n$ has the property that $D_v|_a$ is the zero function (we want to prove that $v_a=0$). Writing $v_a=v^ie_i|_a$ in terms of the standard basis, and taking $f$ to be the $j$th coordinate function $f_j\colon\mathbb{R}^n\to\mathbb{R}$, then

$$
0=D_v|_a(f_j)=v^i\left.\frac{\partial}{\partial x_i}(f_j)\right|_{x=a}=v^j.
$$

So that $v_a$ could only be the zero vector. To see that the map is surjective, let $\omega\in T_a\mathbb{R}^n$ be arbitrary. We define $v=v^ie_i$, where $v^i=\omega(x^i)$. Then we can show that $\omega=D_v|_a$. ∎

**Corollary 3.5.** For any $a\in\mathbb{R}^n$, the $n$ derivations $\left.\dfrac{\partial}{\partial x^1}\right|_{x=a},\dots,\left.\dfrac{\partial}{\partial x^n}\right|_{x=a}$ form a basis for $T_a\mathbb{R}^n$.

### Tangent Vectors on Manifolds

**Definition 3.6(derivations on manifolds).** Let $M$ be a smooth manifold with or without boundary, and let $p\in M$ be a point of $M$. Then a linear map $v\colon C^\infty(M)\to\mathbb{R}$ is called a *derivation at $p$* if it satisfies

$$
v(fg)=f(p)\,vg+g(p)\,vf,\qquad \forall f,g\in C^\infty(M).
$$

The set of all derivations of $C^\infty(M)$ at $p$, denoted by $T_pM$, is a vector space called the *tangent space to $M$ at $p$*. An element of $T_pM$ is called a *tangent vector at $p$*.

**Remark.** Visualize the elements of $T_pM$ as "arrows" that are tangent to $M$.

**Lemma 3.7(Properties of Tangent Spaces on Manifolds).** Suppose $M$ is a smooth manifold with or without boundary, $p\in M$, $v\in T_pM$, and $f,g\in C^\infty(M)$.

- (a) If $f$ is a constant function, then $vf=0$.
- (b) If $f(p)=g(p)=0$, then $v(fg)=0$.

## The Differential of a Smooth Map

**Definition 3.8.** If $M$ and $N$ are smooth manifolds with or without boundary, and $F\colon M\to N$ is a smooth map, for each $p\in M$ we define a map $dF_p\colon T_pM\to T_{F(p)}N$, called the *differential of $F$ at $p$*, as follows. Given $v\in T_pM$, we let $dF_p(v)$ be the derivation at $F(p)$ that acts on $f\in C^\infty(N)$ by the rule $dF_p(v)(f)=v(f\circ F)$.

**Proposition 3.9(Properties of Differentials).** Let $M,N,P$ be smooth manifolds with or without boundary.

- (a) $dF_p$ is linear.
- (b) $d(G\circ F)_p=dG_{F(p)}\circ dF_p$.
- (c) $d(\mathrm{Id}_M)_p=\mathrm{Id}_{T_pM}$.
- (d) If $F$ is a diffeomorphism, then $dF_p$ is an isomorphism, and $(dF)^{-1}=d(F^{-1})_{F(p)}$.

**Proposition 3.10.** Let $M$ be a smooth manifold with or without boundary, $p\in M$, and $v\in T_pM$. If $f,g\in C^\infty(M)$ agree on some neighborhood of $p$, then $vf=vg$.

*Proof.* Let $h=f-g$, so that $h$ vanishes in some neighborhood of $p$. Now let $\psi\in C^\infty(M)$ be a smooth bump function that is identically equal to $1$ on the support of $h$, and is supported in $M\setminus\{p\}$. Then $\psi h\equiv h$. Since $h(p)=\psi(p)=0$, according to Lemma 1.4, $vh=v(\psi h)=0$. ∎

**Remark.** We use the smooth bump function here because we want to utilize the property of Leibniz principle. And we will introduce the invariance under submanifolds in the proposition below.

**Proposition 3.11 (The Tangent Space to an Open Submanifold).** Let $M$ be a smooth manifold with or without boundary, let $U\subseteq M$ be an open subset, and let $\iota\colon U\hookrightarrow M$ be the inclusion map. Then for every $p\in U$, the differential $d\iota_p\colon T_pU\to T_pM$ is an isomorphism.

**Remark.** Given an open subset $U\subseteq M$, we *identify* $T_pU$ with $T_pM$ for any point $p\in U$.

**Proposition 3.12(Dimension of the Tangent Space).** Let $M$ be an $n$-dimensional smooth manifold; then for each point $p\in M$, the tangent space $T_pM$ is an $n$-dimensional vector space.

*Proof.* Given point $p\in M$, let $(U,\varphi)$ be a smooth chart containing $p$. Then $\varphi\colon U\to\hat{U}$ leads to the isomorphism $d\varphi\colon T_pU\to T_p\hat{U}$. Since $T_p\hat{U}\cong T_p\mathbb{R}^n$, then $\dim T_pM=\dim T_pU=\dim T_{\varphi(p)}\hat{U}=\dim T_{\varphi(p)}\mathbb{R}^n=n$. ∎

In order to obtain an analogous result for manifolds with boundary, especially in the boundary case, we need to relate the tangent spaces $T_a\mathbb{H}^n$ and $T_p\mathbb{R}^n$ for points $a\in\partial\mathbb{H}^n$ first. We have the following lemma as a substitute.

**Lemma 3.13.** Let $\iota\colon\mathbb{H}^n\hookrightarrow\mathbb{R}^n$ denote the inclusion map. For any $a\in\partial\mathbb{H}^n$, the differential $d\iota_a\colon T_a\mathbb{H}^n\to T_a\mathbb{R}^n$ is an isomorphism.

*Proof.* Suppose $a\in\partial\mathbb{H}^n$. To show that $d\iota_a$ is injective, assume $d\iota_a(v)=0$. Suppose $f\colon\mathbb{H}^n\to\mathbb{R}$ is smooth, and let $\tilde{f}$ be any extension of $f$ to a smooth function defined on all of $\mathbb{R}^n$. Then $\tilde{f}\circ\iota=f$, so

$$
vf=v(\tilde{f}\circ\iota)=0=d\iota_a\tilde{f}=0,
$$

which implies that $d\iota_a$ is injective.

To show surjectivity, let $w\in T_a\mathbb{R}^n$ be arbitrary. Define $v\in T_a\mathbb{H}^n$ by $vf=w\tilde{f}$, where $\tilde{f}$ is any extension of $f$. Write $w=w^i\partial/\partial x^i|_a$ in terms of the standard basis of $T_a\mathbb{R}^n$. Then it is independent of the choice of $\tilde{f}$ at $a$. It is easy to check that $v$ is a derivation at $a$ and that $w=d\iota_a(v)$, so $d\iota_a$ is surjective. ∎

**Proposition 3.14(Dimension of Tangent Spaces on a Manifold with Boundary).** Suppose $M$ is an $n$-dimensional smooth manifold with boundary. For each $p\in M$, $T_pM$ is an $n$-dimensional vector space.

*Proof.* We only consider the case in which $p\in\partial M$. In this case, let $(U,\varphi)$ be a smooth boundary chart containing $p$, and let $\hat{U}=\varphi(U)\subseteq\mathbb{H}^n$. Then

$$
\dim T_pM=\dim T_pU=\dim T_{\varphi(p)}\hat{U}=\dim T_{\varphi(p)}\mathbb{H}^n=\dim T_{\varphi(p)}\mathbb{R}^n=n.
$$

The result follows. ∎

The following proposition shows that the tangent space to a vector space can be naturally identified with the vector space itself.

**Proposition 3.15(The Tangent Space to a Vector Space).** Suppose $V$ is a finite-dimensional vector space with its standard smooth structure. For each point $a\in V$, the map $v\mapsto D_v|_a$ ($D_v|_a f=\left.\dfrac{d}{dt}\right|_{t=0}f(a+tv)$) is a canonical isomorphism from $V$ to $T_aV$, such that for any linear map $L\colon V\to W$, the following diagram commutes:

```text
   V  ──────≅──────▶  T_a V
   │                    │
 L │                    │ dL_a
   ▼                    ▼
   W  ──────≅──────▶  T_{La} W
```

**Remark.** We can routinely *identify* tangent vectors to a finite-dimensional vector space with elements of the space itself. For example, since $GL(n,\mathbb{R})$ is an open submanifold of the vector space $M(n,\mathbb{R})$, we can identify its tangent space at each point $X\in GL(n,\mathbb{R})$ with the full space of matrices $M(n,\mathbb{R})$.

**Proposition 3.16(The Tangent Space to a Product Manifold).** Let $M_1,\dots,M_k$ be smooth manifolds, and for each $j$, let $\pi_j\colon M_1\times\cdots\times M_k\to M_j$ be the projection onto the $M_j$ factor. For any point $p=(p_1,\dots,p_k)\in M_1\times\cdots\times M_k$, the map

$$
\alpha\colon T_p(M_1\times\cdots\times M_k)\to T_{p_1}M_1\oplus\cdots\oplus T_{p_k}M_k
$$

defined by

$$
\alpha(v)=(d(\pi_1)_p(v),\dots,d(\pi_k)_p(v))
$$

is an isomorphism. The same is true when one of the spaces $M_j$ is a smooth manifold with boundary.

**Remark.** We identify $T_{(p,q)}(M\times N)$ with $T_pM\oplus T_pN$, and treat $T_pM$ and $T_pN$ as subspaces of $T_{(p,q)}(M\times N)$.
