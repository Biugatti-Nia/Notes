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

**Definition 3.1.** The vectors $\partial/\partial x^i|_p$ are called the *coordinate vectors at $p$* associated with the given coordinates on $\mathbb{R}^n$.

When $M$ is a smooth manifold with boundary and $p\in\partial M$, the only change that needs to be made is to substitute $\mathbb{H}^n$ for $\mathbb{R}^n$. The $n$-th coordinate vector $\partial/\partial x^n|_p$ should be interpreted as a one-sided derivative in this case.

**Proposition 3.2.** Let $M$ be a smooth manifold with or without boundary, and $p\in M$. Then $T_pM$ is an $n$-dimensional vector space, and for any smooth chart $(U,(x^i))$ containing $p$, the coordinate vectors $\partial/\partial x^1|_p,\dots,\partial/\partial x^n|_p$ form a basis for $T_pM$.

**Definition 3.3.** The ordered basis $(\partial/\partial x^i|_p)$ is called a *coordinate basis for $T_pM$*, and the numbers $(v^1,\dots,v^n)$ are called the *components of $v$* with respect to the coordinate basis.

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


 
