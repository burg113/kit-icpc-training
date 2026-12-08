08.12.2026
Sebastian Kirmayer

# Polynomial Interpolation

For this talk, we will assume that we are working over a finite field, i.e.
we will assume exact arithmetic and not worry about numerical issues.

Setting: There is some hidden polynomial $p$, and we have several pairs
$(x_i, y_i)$ where $p(x_i) = y_i$, and the $x_i$ are pairwise distinct. We
would like to recover $p$.

If there are $n$ pairs, then there is a unique such polynomial of degree at
most $n-1$. Write $p(x) = \sum_{i=0}^{n-1} a_i x^i$. If we plug this into the
equations, we get a system of $n$ linear equations in $n$ unknowns $a_i$.
By solving this system, we can recover $p$ in $O(n^3)$ time. (The system
always has exactly one solution.)

There is a more constructive way to recover the coefficients: For this purpose,
we will construct the Lagrange polynomials $\ell_i$ with the property that
$\ell_i(x_i) = 1$, but for $j \neq i$, $\ell_i(x_j) = 0$. First, we ensure
that the second part holds, by taking the product $\prod_{j \neq i} (x-x_j)$.
Now, the value at $x_j$ ($j \neq i$) is $0$, and the value at $x_i$ is nonzero.
So we can make it $1$ by normalisation, giving the following definition:

$$ \ell_i(x) = \prod_{j \neq i} \frac{x - x_j}{x_i - x_j} $$

Now, by adding multiples of $\ell_i$ to some polynomial, we can modify the
value at $x_i$ without also accidentally modifying the values at $x_j$
($j \neq i$). Concretely, we have

$$ p(x) = \sum_{i} y_i \ell_i(x) $$

Note that if we plug in $x_j$, all summands are zero except for the $j$-th one,
which is $y_j$.

Evaluating this formula naively takes $O(n^3)$ time again. But with some
tricks, we can get it down to $O(n^2)$: Let

$$ q(x) = \prod_{i} (x - x_i).  $$

Then we have $q(x) = \ell_i(x) (x - x_i) \prod_{j \neq i} (x_i - x_j)$, or
conversely

$$ \ell_i(x) = \frac{1}{\prod_{j \neq i} (x_i - x_j)} \frac{q(x)}{x - x_i} $$

So we can first compute $q$ in $O(n^2)$ time. Then we can compute each
$\ell_i$ in $O(n)$ time, using polynomial division.

Using more advanced techniques it is possible to do it in $O(n (\log n)^2)$
time.

## Evaluating at a single point

Sometimes, we don't actually need the coefficients of $p$, but we only
need the value $p(a)$ for some $a$. Recovering the polynomial and then plugging
in $a$ obviously gives an $O(n^2)$ algorithm again, but can we do better?

We will try to use the same ideas as above but directly plug in $a$, so
first compute $q(a)$ in $O(n)$. Then, the polynomial division turns into
ordinary division, and if we compute prefix and suffix products of $q(a)$
instead, it can even be turned into a multiplication.

But there is a problem: How to compute $\prod_{j\neq i} (x_i - x_j)$? There
are $O(n^2)$ distinct differences involved, so it seems hard to make this
faster if the $x_i$ are arbitrary.

But if the $x_i$ have some special form, then we can do better! For example,
assume $x_i = i$. Then the product can be split into two factorials, and
possibly a factor of $-1$. Precomputing factorials (or better, inverses of
factorials), we can in fact do it in $O(n)$.

## An application

Let us consider the following situation: We have some known polynomial $p(x)$,
and want to compute $\sum_{i=0}^k p(i)$ for some large number $k$. Assume
that $\deg p = n$ and $p$ can be evaluated in time $T$ (clearly,
$T \leq O(n)$ ). For example, if $p(x) = x^n$, then $T = O(\log n)$.

It turns out that $q(k) = \sum_{i=0}^k p(i)$ is a polynomial in $k$, and
$\deg q = n + 1$. (One way to see this is by considering the binomial
basis for the space of polynomials.) But computing the coefficients of $q$
directly is not so easy. But if we can evaluate $q$ at $n + 2$ positions, we
have enough information to recover $q$. If we pick evaluation points $x_i = i$,
then the evaluation can obviously be done in $O(nT)$.

And since the evaluation points have a nice form, we can now evaluate $q(k)$
in $O(n)$ time. This gives a total runtime of $O(nT)$.
