# Chapter 3: Tangent Vectors

*Li Heng · 2026.11.23*

## Computations in Coordinates

Suppose $M$ is a smooth manifold, and let $(U,\varphi)$ be a smooth coordinate chart on $M$. Then $d\varphi\colon T_pM\to T_{\varphi(p)}\mathbb{R}^n$ is an isomorphism. Since the derivations $\partial/\partial x^1|_{\varphi(p)},\dots,\partial/\partial x^n|_{\varphi(p)}$ form a basis for $T_{\varphi(p)}\mathbb{R}^n$, the preimages of these vectors form a basis for $T_pM$. We use the notation $\partial/\partial x^i|_p$ for these vectors, i.e.,

$$
\left.\frac{\partial}{\partial x^i}\right|_p
=(d\varphi_p)^{-1}\left(\left.\frac{\partial}{\partial x^i}\right|_{\varphi(p)}\right)
=(d\varphi^{-1})_{\varphi(p)}\left(\left.\frac{\partial}{\partial x^i}\right|_{\varphi(p)}\right).
$$

Then for $f\in C^\infty(U)$, we have

$$
\left.\frac{\partial}{\partial x^i}\right|_p f
=\left.\frac{\partial}{\partial x^i}\right|_{\varphi(p)}(f\circ\varphi^{-1})
=\frac{\partial\hat{f}}{\partial x^i}(\hat{p}),
$$

where $\hat{f}=f\circ\varphi^{-1}$ is the coordinate representation of $f$, and $\hat{p}=(p^1,\dots,p^n)=\varphi(p)$ is the coordinate representation of $p$.

**Definition 3.17.** The vectors $\partial/\partial x^i|_p$ are called the *coordinate vectors at $p$* associated with the given coordinates on $\mathbb{R}^n$.

When $M$ is a smooth manifold with boundary and $p\in\partial M$, the only change that needs to be made is to substitute $\mathbb{H}^n$ for $\mathbb{R}^n$. The $n$-th coordinate vector $\partial/\partial x^n|_p$ should be interpreted as a one-sided derivative in this case.

**Proposition 3.18.** Let $M$ be a smooth manifold with or without boundary, and $p\in M$. Then $T_pM$ is an $n$-dimensional vector space, and for any smooth chart $(U,(x^i))$ containing $p$, the coordinate vectors $\partial/\partial x^1|_p,\dots,\partial/\partial x^n|_p$ form a basis for $T_pM$.

**Definition 3.19.** The ordered basis $(\partial/\partial x^i|_p)$ is called a *coordinate basis for $T_pM$*, and the numbers $(v^1,\dots,v^n)$ are called the *components of $v$* with respect to the coordinate basis.

### The Differentials in Coordinates

Consider the special case of a smooth map $F\colon U\to V$, where $U\subset\mathbb{R}^n$ and $V\subset\mathbb{R}^m$ open. For any $p\in U$, determine the matrix of $dF_p\colon T_p\mathbb{R}^n\to T_{F(p)}\mathbb{R}^m$ in terms of the standard bases.(We compute by chain rule.)

$$
\begin{aligned}
dF_p\left(\left.\frac{\partial}{\partial x^i}\right|_p\right)f
&=\left.\frac{\partial}{\partial x^i}\right|_p(f\circ F)
=\frac{\partial f}{\partial y^j}(F(p))\,\frac{\partial F^j}{\partial x^i}(p)\\
&=\left(\frac{\partial F^j}{\partial x^i}(p)\left.\frac{\partial}{\partial y^j}\right|_{F(p)}\right)f.
\end{aligned}
$$

Thus

$$
dF_p\left(\left.\frac{\partial}{\partial x^i}\right|_p\right)
=\frac{\partial F^j}{\partial x^i}(p)\left.\frac{\partial}{\partial y^j}\right|_{F(p)}.
$$

In other words, the matrix of $dF_p$ is

$$
\begin{pmatrix}
\dfrac{\partial F^1}{\partial x^1}(p) & \cdots & \dfrac{\partial F^1}{\partial x^n}(p)\\
\vdots & \ddots & \vdots\\
\dfrac{\partial F^n}{\partial x^1}(p) & \cdots & \dfrac{\partial F^n}{\partial x^n}(p)
\end{pmatrix}.
$$

This matrix is none other than the Jacobian Matrix of $F$ at $p$, which is the matrix representation of the total derivative $DF(p):\mathbb{R}^n\to \mathbb{R}^m$.

Now consider $F:M\to N$ between smooth map with or without boundary. Choosing smooth coordinate chart $(U,\varphi)$ containing $p$ and $(V,\psi)$ containing $F(p)$, We have $\hat{F}= \psi \circ F\circ \varphi :\varphi(U\cap F^{-1}(V)) \to \psi(V)$   Let $\hat{p}=\varphi(p)$ denote the coordinate representation of $p$, and considering $F \circ \varphi^{-1}=\psi^{-1}\circ F$ ,we compute
$$
\begin{align*}
dF_p\left(\left. \frac{\partial}{\partial x^i}\right|_p\right)&=dF_p\left(d(\varphi^{-1})_{\hat{p}}\left(\left. \frac{\partial}{\partial x^i}\right|_{\hat{p}}\right)\right)=d(\psi^{-1}\circ \hat{F})_{\hat{p}}\left(\left. \frac{\partial}{\partial x^i}\right|_{\hat{p}}\right)\\
&=d(\psi^{-1})_{\hat{F}(\hat{p})}\left(\frac{\partial \hat{F}^j}{\partial x^i}(\hat{p})\left.\frac{\partial}{\partial y^j}\right|_{\hat{F}(\hat{p})}\right)\\
&=\frac{\partial \hat{F}^j}{\partial x^i}(\hat{p})\left.\frac{\partial}{\partial y^j}\right|_{F(p)}
\end{align*}
$$
Thus, $dF_p$ is represented in coordinate basis by the Jacobian matrix of $F$.

### Change of Coordinates

Suppose $(U,\varphi)$ and $(V,\psi)$ are two smooth charts on $M$ both containing $p$, 
Write $\psi\circ\varphi^{-1}$ in the following notation: 
$$
\psi\circ\varphi^{-1}(x)=(\tilde{x}^1(x),\dots,\tilde{x}^n(x)).
$$
where $\tilde{x}^i$ is a coordinate function whose domain is $U\cap V$ (but we think of $x$ as a point in  $\varphi(U\cap V)$ ).
Then the differential $d(\psi\circ\varphi^{-1})_{\varphi(p)}$ can be written:
$$
d(\psi\circ\varphi^{-1})_{\varphi(p)}\left(\left.\frac{\partial}{\partial x^i}\right|_{\varphi(p)}\right)=\frac{\partial \tilde{x}^j}{\partial x^i}(\varphi(p))\left.\frac{\partial}{\partial \tilde{x}^j}\right|_{\psi(p)}.
$$
Therefore,
$$
\begin{align*}
\left.\frac{\partial}{\partial x^i}\right|_p&=(d\psi^{-1})_{\psi(p)} \circ d(\psi\circ\varphi^{-1})_{\varphi(p)}\left(\left.\frac{\partial}{\partial x^i}\right|_{\varphi(p)}\right)\\
&=(d\psi^{-1})_{\psi(p)}\left(\frac{\partial \tilde{x}^j}{\partial x^i}(\varphi(p))\left.\frac{\partial}{\partial \tilde{x}^j}\right|_{\psi(p)} \right)\\
&=\frac{\partial \tilde{x}^j}{\partial x^i}(\varphi(p)) \left.\frac{\partial}{\partial \tilde{x}^j}\right|_p
\end{align*}
$$
(This formula looks exactly the same as the chain rule for partial derivatives in $\mathbb{R}^n$)
Applying  this to the components of a vector $v=v^i\partial/\partial x^i|_p=\tilde{v}^i\partial/\partial \tilde{x}^i|_p$, we find that the components of $v$ transform by the rule 
$$
\tilde{v}^j=v^i\frac{\partial \tilde{x}^j}{\partial x^i}(\varphi(p)).
$$

## Tangent Bundles


**Definition 3.20.** Given a smooth manifold $M$ with or without boundary, we define the *tangent bundle of $M$* , denoted by $TM$, to be the union of the tangent spaces at all points of $M$:
$$
TM=\coprod_{p\in M} T_pM.
$$
The  tangent bundle comes with a *projection map* $\pi:TM\to M$ s.t. $\pi(p,v)=p$.
Ex. $$T\mathbb{R}^n=\coprod_{a\in \mathbb{R}^n}\cong \mathbb{R}^n\times\mathbb{R}^n$$

 **Proposition 3.21.** For any smooth n-manifold $M$, the tangent bundle $TM$ has a natural topology and smooth structure that make it into a 2n-dimensional smooth manifold. With respect to this structure, the projection map $\pi:TM\to M$ is smooth.
*Proof.*  Given any smooth chart $(U,\varphi)$ for $M$, note that $\pi^{-1}(U)\subset TM$ is the set of all tangent vectors to $M$ at all points of $U$. Let $(x^1,x^2,\dots,x^n)$ denote the coordinate functions of $\varphi$, and define a map $\tilde{\varphi}: \pi^{-1}(U)\to \mathbb{R}^{2n}$ by
$$
\tilde{\varphi}\left(v^i \left.\frac{\partial}{\partial x^i}\right|_p\right)=(x^1(p),\dots,x^n(p),v^1,\dots,v^n).
$$
Then it is a bijection onto its image.
Now suppose we are given two smooth charts $(U,\varphi)$ and $(V,\psi)$ for $M$, and let $(\pi^{-1}(U),\tilde{\varphi})$ and  $(\pi^{-1}(V),\tilde{\psi})$ be the corresponding charts on $TM$. Then the transition map 
$$
\tilde{\psi}\circ\tilde{\varphi}^{-1}(x^1,x^2,\dots,x^n,v^1,v^2,\dots,v^n)=(\tilde{x^1}(x),\dots,\tilde{x^n}(x),\frac{\partial \tilde{x}^1}{\partial x^j}(x)v^j,\dots,\frac{\partial \tilde{x}^n}{\partial x^j}(x)v^j).
$$
is smooth. 
Choosing a countable cover $\{U_i\}$ if $M$ by smooth coordinate domains, we obtain a countable cover of $TM$ by coordinate domains $\{\pi^{-1}(U_i)\}$ satisfying all the conditions of *the smooth chart lemma*. 
To see that $\pi$ is smooth, note that with respect to charts $(U,\varphi)$ for $M$ and $(\pi^-1(U),\tilde{\varphi})$ for $TM$, its coordinate representation is $\pi(x,v)=x$.  $\square$

**Definition 3.21.**  The coordinates $(x^i,v^i)$ given above are called *natural coordinates on $TM$*.

**Proposition 3.22.** If $M$ is a smooth n-manifold with or without boundary, and $M$ can be covered by a single chart, then $TM$ is diffeomorphic to $M\times \mathbb{R}^n$.

**Definition 3.23.** Let $F: M\to N$ be a smooth map, by putting all the differentials if $F$ at all points of $M$, we obtain a globally defined map between tangent bundles, called the *global differential* or *global tangent map* and denoted by $dF:TM\to TN$.

**Proposition 3.24.** If $F:M\to N$ is a smooth map, then its global differential $dF:TM\to TN$ is a smooth map.

**Corollary 3.25(Properties of the Global Differential).** Suppose $F:M\to N$ and $G:N\to P$ are smooth maps.
- (a) $d(G\circ F)=dG\circ dF$.
- (b) $d(Id_M)=Id_{TM}$.
- (c) If $F$ is a diffeomorphism, then $dF:TM\to TN$ is also a diffeomorphism, and $(dF)^{-1}=d(F^{-1})$.


## Velocity Vectors of Curves

**Definition 3.26.** If $M$ is a smooth manifold with or without boundary, we define a *curve in $M$* to be a continuous map $\gamma:J\to M$, where $J\subseteq \mathbb{R}$ is an interval.

**Definition 3.27.** Given $\gamma:J\to M$ and $t_0\in J$ we define *velocity of $\gamma$ at $t_0$*, denoted by $\gamma'(t_0)$, to be the vector 
$$
\gamma'(t_0)=d\gamma\left(\left.\frac{d}{dt}\right|_{t_0}\right)\in T_{\gamma(t_0)}M,
$$
where $d/dt|_{t_0}$ is the standard coordinate basis in $T_{t_0}\mathbb{R}$.
This tangent vector acts on the functions by
$$
\gamma'(t_0)f=d\gamma\left(\left.\frac{d}{dt}\right|_{t_0}\right)f=\left.\frac{d}{dt}\right|_{t_0}(f \circ \gamma)=(f \circ \gamma)'(t_0).
$$

Now let $(U,\varphi)$ ba a smooth chat with coordinate functions $(x^i)$. If $\gamma(t_0) \in U$, we can write the coordinate representation $(\gamma^1(t),\dots,\gamma^n(t))$ and then the coordinate formula for the differential yields
$$
\gamma'(t_0)=\frac{d\gamma^i}{dt}(t_0)\left.\frac{\partial}{\partial x^i}\right|_{\gamma(t_0)}
$$

**Proposition 3.28.** Suppose $M$ is a smooth manifold with or without boundary and $p\in M$. Every $v\in T_pM$ is the velocity of some smooth curve in $M$.
*Proof.* First suppose that $p\in \mathrm{Int}M$ . Let $(U,\varphi)$ be a smooth chart centred art $p$, and write $v=v^i\partial/\partial x^i|_p$ in terms of the coordinate basis.
For sufficiently small $\varepsilon >0$, let $\gamma:(-\varepsilon,\varepsilon)\to U$ be the curve whose coordinate representation is
$$
\gamma(t)=(tv^1,\dots,tv^n).
$$
Then this is a smooth curve with $\gamma(0)=p$, and that $\gamma'(0)=v^i\partial/\partial x^i|_p=v$.
Now suppose $p\in \partial M$. Let $(U,\varphi)$ be a smooth boundary chart centred at $p$, and write $v=v^1\partial/\partial x^i|_p$.  Now we can restrict the domain of $\gamma$: if $v^n=0$, we define $\gamma:(-\varepsilon,\varepsilon)\to U$; if $v^n>0$, we let the domain be $[0,\varepsilon)$; and if $v^n<0, we let it be $(-\varepsilon,0]$. In each case, $\gamma$ is a smooth curve in $M$ with $\gamma(0)=p$ and $\gamma'(0)=v$. $\square$

**Proposition 3.29(The Velocity of a Composite Curve).** Let $F:M\to N$ be a smooth map, and let $\gamma:J\to M$ be a smooth curve. For any $t_0\in J$, the velocity at $t=t_0$ of the composite curve $F\circ \gamma:J\to N$ is given by
$$
(F\circ \gamma)'(t_0)=dF(\gamma'(t_0)).
$$
*Proof.* By simple calculation
$$
(F\circ \gamma)'(t_0)=d(F\circ \gamma)\left(\left.\frac{d}{dt}\right|_{t_0}\right)=dF\circ d\gamma\left(\left.\frac{d}{dt}\right|_{t_0}\right)=dF(\gamma'(t_0)).
$$

**Corollary 3.30(Computing the Differential Using a Velocity Vector).** Suppose $F:M\to N$ is a smooth map, $p\in M$ and $v\in T_pM$. Then
$$
dF_p(v)=(F\circ \gamma)'(0).
$$
for any smooth curve $\gamma:J\to M$ such that $0\in J,\gamma(0)=p$, and $\gamma'(0)=v$.

## Alternative Definitions of the Tangent Space

### Tangent Vectors as Derivations of the Space of Germs

A *smooth function element* on $M$ is an ordered pair $(f,U)$, where $U$ is an open subset of$M$ anf $f:U\to \mathbb{R}^n$ is a smooth function. Given a point $p\in M$, let us define an equivalence relation on all smooth function elements whose domain contains $p$ by setting $(f,U)\sim (g,V)$ if $f\equiv g$ on some neighborhood of $p$. The equivalence class of a function element $(f,U)$ is called the *germ of $f$ at $p$*. The set of all germs of smooth functions at $p$ is denoted by $C_p^\infty(M)$. 
It is a real vector space and an associative algebra under the operations
$$
\begin{align}
c[(f,U)]&=[(cf,U)],\\
[(f,U)]+[(g,V)]&=[(f+g,U\cap V)],\\
[(f,U)][(g,V)]&=[(fg,U\cap V)].
\end{align}
$$

A *derivation of $C_p^\infty(M)$* is a linear map $v:C_p^\infty \to \mathbb{R}$ satisfying the following product rule:
$$
v[fg]_p=g(p)v[f]_p+f(p)v[g]_p.
$$
Then it is common to define the tangent space to $M$ at $p$ as the vector space $\mathcal{D}_p(M)$ of derivations of $C_p^\infty(M)$. Then $\mathcal{D}_p(M)$ is naturally isomorphic to the tangent space as we have defined it.

### Tangent Vectors as Equivalence Classes of Curves

Suppose $p$ is a point of $M$. Given two smooth curves $\gamma_1:J_1\to M$ and $\gamma_2:J_2\to M$ satisfying $0\in J_i$ and $\gamma_i(0)=p$, we say $\gamma_1\sim\gamma_2$ if $(f\circ \gamma_1)'(0)=(f\circ \gamma_2)'(0)$ for every smooth function $f$ defined in a neighborhood of $p$. Let $\mathcal{V}_pM$ denote the set of equivalence classes. Then the tangent space to $M$ at $p$ is often defined to be the set $\mathcal{V}_pM$.

### Tangent Vectors as Equivalence Classes of n-Tuples

This definition is based on the transformation rule for the components of tangent vectors in coordinates.
One defines a tangent vector at a point $p\in M$ to be a rule that assigns an ordered n-tuple $(v^1,v^2,\dots,v^n)\in \mathbb{R}^n$ to each smooth coordinate chart containing $p$, with the property that the n-tuple assigned to overlapping charts transform according to the transformation rule.


## Categories and Functors

some basic definitions of category theory...

**Definition 3.31** A *category* $\mathsf{C}$ consists of the following things:
- a class $\mathrm{Ob}(\mathsf{C})$, whose elements are called *objects of $\mathsf{C}$*,
- a class $\mathrm{Hom}(\mathsf{C})$ , whose elements are called *morphisms of $\mathsf{C}$*,
- for each morphism $f\in \mathrm{Hom}(\mathsf{C})$, two objects $X$,$Y\in \mathrm{Ob}(\mathsf{C})$ called the *source* and *target of $f$*, respectively,
- for each triple $X$, $Y$, $Z\in \mathrm{Ob}(\mathsf{C})$, a mapping called *composition*: $$\mathrm{Hom}_{\mathsf{C}}(X,Y)\times \mathrm{Hom}_{\mathsf{C}}(Y,Z)\to \mathrm{Hom}_{\mathsf{C}}(X,Z),$$ written $(f,g)\mapsto g\circ f$, where $\mathrm{Hom}_{\mathsf{C}}(X,Y)$ denotes the class of all morphisms with source $X$ and target $Y$.
The morphisms are required to satisfy the following axioms:
- (i)Associativity.
- (ii)Existence of Identities.
A morphism $f\in \mathrm{Hom}_{\mathsf{C}}(X,Y)$ is called a *isomorphism in $\mathsf{C}$* if there exists a morphism $g \in \mathrm{Hom}_{\mathsf{C}}(Y,X)$ s.t. $f\circ g=\mathrm{Id}_Y$ and $g\circ f=\mathrm{Id}_X$.

**Definition 3.32.** A *pointed set* is an ordered pair $(X,p)$, where $X$ is a set and $p$ is an element of $X$. Other pointed objects such as *pointed topological spaces* or *pointed smooth manifolds* are defined similarly.
If $(X,p)$ and $(X',p')$ are pointed sets (or topological spaces, etc.), a map $F:X\to X'$ is said to be a *pointed map* if $F(p)=p'$; in this case, we write $F:(X,p)\to(X',p')$.

A category in which both $\mathrm{Ob}(\mathsf{C})$ and $\mathrm{Hom}(\mathsf{C})$ are sets is called a *small category*, and one in which each class of morphisms $\mathrm{Hom}_{\mathsf{C}}(X,Y)$ is a set is called *locally small*. 

**Definition 3.33.** If $\mathsf{C}$ and $\mathsf{D}$ are categories, a *covariant functor from $\mathsf{C}$ to $\mathsf{D}$* is a rule $\mathscr{F}$ that assigns to each object $X\in \mathrm{Ob}(\mathsf{C})$ an object $\mathscr{F}(X)\in \mathrm{Ob}(\mathsf{D})$, and to each morphism $f \in\mathrm{Hom}_{\mathsf{C}}(X,Y)$ a morphism $\mathscr{F}(f) \in\mathrm{Hom}_{\mathsf{D}}(\mathscr{F}(X),\mathscr{F}(Y))$, so that identities and composition are preserved.
A *contravariant functor from  $\mathsf{C}$ to $\mathsf{D}$* is a rule $\mathscr{F}$ that assigns to each object $X\in \mathrm{Ob}(\mathsf{C})$ an object $\mathscr{F}(X)\in \mathrm{Ob}(\mathsf{D})$, and to each morphism $f \in\mathrm{Hom}_{\mathsf{C}}(X,Y)$ a morphism $\mathscr{F}(f) \in\mathrm{Hom}_{\mathsf{D}}(\mathscr{F}(Y),\mathscr{F}(X))$,such that
$$
\mathscr{F}(\mathrm{Id}_X)=\mathrm{Id}_{\mathscr{F}(X)};\quad \mathscr{F}(g\circ h)=\mathscr{F}(h)\circ\mathscr{F}(g).
$$


## Exercise

### 3-1
Show that $dF_p:T_pM\to T_{F(p)}N$ is the zero map for each $p\in M$ iff $F$ is constant on each component of $M$.
Proof:We only need to show that $F$ is constant on domain $U$ of any smooth chart $(U,\varphi)$.
$$
dF_p(\left.\frac{\partial}{\partial x^i}\right|_p)
=\frac{\partial \hat{F}^j}{\partial x^i}(\hat{p})\left.\frac{\partial}{\partial y^j}\right|_{F(p)}=0 \rightarrow \frac{\partial \hat{F}^j}{\partial x^i}(\hat{p})=0 
\quad \forall i,j
$$

### 3-2
Let $M_1,\dots,M_k$ be smooth manifolds, and for each $j$, let $\pi_j\colon M_1\times\cdots\times M_k\to M_j$ be the projection onto the $M_j$ factor. For any point $p=(p_1,\dots,p_k)\in M_1\times\cdots\times M_k$, the map

$$
\alpha\colon T_p(M_1\times\cdots\times M_k)\to T_{p_1}M_1\oplus\cdots\oplus T_{p_k}M_k
$$

defined by

$$
\alpha(v)=(d(\pi_1)_p(v),\dots,d(\pi_k)_p(v))
$$

is an isomorphism. The same is true when one of the spaces $M_j$ is a smooth manifold with boundary.
Proof: Follow the definition of isomorphism.

### 3-3
$T(M\times N)\cong TM\times TN$.
Proof: Consider the diffeomorphism $F:T(M\times N)\to TM\times TN$,
$$
F((a,b),(v,w))=((a,v),(b,w)).
$$

### 3-4
$T\mathbb{S}^1\cong \mathbb{S}^1\times \mathbb{R}$.
Proof:Embedding map: $\iota:\mathbb{S}^1\to \mathbb{R}^2$, for $p\in \mathbb{S}^1$, we denote $p$ by the representation $\iota(p)=(x_p,y_p)$.
For $p=(x_p,y_p)$, let $J_p:= \gamma_p'(p)$, where $\gamma_p(t)=(\cos t\cdot x_p-\sin  t\cdot y_p,\sin t\cdot x_p+\cos t\cdot y_p)$. 
Then $J_p\in T_p\mathbb{S}^1$ and clearly $J_p\neq 0$. 
Since $\mathrm{dim}T_p\mathbb{S}^1=1$, for any $v \in \mathbb{S}^1$, there exists unique $t_v\in \mathbb{R}$ such that $v=t_vJ_p$.
Consider diffeomorphism $dF:T\mathbb{S}^1 \to \mathbb{S}^1\times \mathbb{R}$ satisfying
$$
dF(p,v)=(p,t_v).
$$

### 3-5
$K=\{(x,y): \mathrm{max}(|x|,|y|)=1\}$. 
Show that  there is no diffeomorphism $F:\mathbb{R}^2\to \mathbb{R}^2$ s.t. $F(\mathbb{S}^1)=K$.
### 3-5
$K=\{(x,y): \mathrm{max}(|x|,|y|)=1\}$. 
Show that there is no diffeomorphism $F:\mathbb{R}^2\to \mathbb{R}^2$ s.t. $F(\mathbb{S}^1)=K$.
Proof: consider the point $p=(1,1)\in K$, $l_1=\{(t,1):-1\le t\le 1\}$, $l_2=\{(1,t):-1\le t\le 1\}$,
and $\gamma:(-1,1)\to \mathbb{S}^1$ such that $\gamma(t)=F^{-1}(t+1,1)$ when $-1< t\le 0$; $\gamma(t)=F^{-1}(1,1-t)$ when $0<t<1$.
Each piece of $\gamma$ is smooth, being $F^{-1}$ composed with an affine parametrization of $l_1$ resp. $l_2$, and lies in $\mathbb{S}^1$ since $F^{-1}(K)=\mathbb{S}^1$. Let $q=\gamma(0)$. The one-sided velocities at $0$ are $v_-=d(F^{-1})_p(1,0)$ and $v_+=d(F^{-1})_p(0,-1)$, linearly independent because $d(F^{-1})_p$ is an isomorphism. But for $r(x,y)=x^2+y^2-1$ we have $r\circ\gamma\equiv 0$ on each side, so $dr_q(v_\pm)=0$, i.e. $v_\pm\in T_q\mathbb{S}^1=\ker dr_q$, contradicting $\dim T_q\mathbb{S}^1=1$.

### 3-6
Consider $\mathbb{S}^3$ as the unit sphere in $\mathbb{C}^2$ under the usual identification $\mathbb{C}^2\leftrightarrow \mathbb{R}^4$.
For each $z=(z^1,z^2)\in \mathbb{S}^3$, define a curve $\gamma_z:\mathbb{R}\to \mathbb{S}^3$ by $\gamma_z(t)=(e^{it}z^1,e^{it}z^2)$.
Show that $\gamma_z$ is a smooth curve whose velocity is never zero.
Proof: Suppose, for the sake of contradiction, that there exists some $z=(z^1,z^2)$ and $t_0$, that $\gamma_z'(t_0)=0$.
Since $z=(z^1,z^2)\in \mathbb{S}^3$, either $z^1\neq 0$ or $z^2\neq 0$.
WLOG, suppose $z^1\neq 0$ and $\mathrm{Re}(e^{it_0}z^1)\neq 0$.
Let $f:\mathbb{S}^3\to \mathbb{R}: f(z,w)=\mathrm{Im}(z)$ then $f$ is a smooth function. In this case
$$
(f\circ \gamma)'(t_0)=\frac{d(\mathrm{Im}(e^{it}z^1))}{dt}(t_0)=\mathrm{Re}(e^{it_0}z^1)\neq 0.
$$
Contradiction! Therefore the proposition holds.

### 3-7







