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

Consider the special case of a smooth map $F\colon U\to V$, where $U\subset\mathbb{R}^n$ and $V\subset\mathbb{R}^m$ open. For any $p\in U$, determine the matrix of $dF_p\colon T_p\mathbb{R}^n\to T_{F(p)}\mathbb{R}^m$ in terms of the standard bases.(We cokpute by chain rule.)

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
\dfrac{\partial F^1}{\partial x^1}(p) & \cdots & \dfrac{\partial F^1}{\partial x^n}(p)\\[2mm]
\vdots & \ddots & \vdots\\[2mm]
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

### Tangent Bundles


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



 
