---
cssclasses:
  - preprint-numbered
---
> [!authors]
> Your Name
> *Your Institution*

> [!date]
> 27 December 2026

> [!abstract]
> Two people in a small group probably share a birthday, and two items in a small table probably share a hash. This note proves a short lower bound on the probability of such a match, shows that it gives the familiar answer of 23 people, and uses it to estimate how many items a hash of a given length can hold before a collision becomes likely.

# Introduction

Place items one at a time into $N$ buckets, choosing each bucket at random. How many items can be placed before two of them probably share one? Intuition suggests about half of $N$. The true answer is close to the square root of $N$, which is far smaller.

With $N = 365$ this is the birthday problem, a version of which was studied by von Mises [^1]. With $N = 2^b$ it describes a hash function that returns $b$ bits, and the same argument sets the cost of a *birthday attack*. The bound below covers both cases, and [[#Hash lengths]] applies it.

> [!definition] Definition 1 (Collision)
> A *collision* is a pair of distinct items placed in the same bucket.

# A lower bound

> [!theorem] Theorem 1 (Collision bound)
> Let $n \le N$ items be placed independently and uniformly into $N$ buckets. The probability $p$ of at least one collision satisfies
> $$
> p \;\ge\; 1 - \exp\!\left( -\frac{n(n-1)}{2N} \right).
> $$

> [!proof]
> When $i$ buckets are already occupied, the next item avoids them all with probability $1 - i/N$. Since $1 - x \le e^{-x}$ for every real $x$, the probability of no collision is
> $$
> \prod_{i=1}^{n-1} \left( 1 - \frac{i}{N} \right) \;\le\; \prod_{i=1}^{n-1} e^{-i/N} \;=\; \exp\!\left( -\frac{n(n-1)}{2N} \right).
> $$
> Subtracting both sides from one gives the result.

> [!corollary] Corollary 2
> A collision is at least as likely as not whenever $n(n-1) \ge 2N \ln 2$.

For birthdays, $2N \ln 2 \approx 505.997$, and $23 \times 22 = 506$. The corollary therefore gives 23 people, which is also the exact answer. Figure 1 shows how closely the bound follows the exact probability.

> [!figure] Figure 1: The exact probability of a shared birthday and the bound from Theorem 1, for 365 equally likely days.
> ![[birthday.svg]]

# Hash lengths

Table 1 lists the smallest $n$ that satisfies Corollary 2 for several hash lengths. Doubling the number of bits roughly squares the number of items, so each extra bit helps by a factor of about 1.4 rather than 2.

> [!table] Table 1: Items needed for an even chance of a collision
> | Bits | Buckets | Items |
> | ---: | ------: | ----: |
> | 16 | 65,536 | 302 |
> | 32 | $4.3 \times 10^{9}$ | 77,164 |
> | 64 | $1.8 \times 10^{19}$ | $5.1 \times 10^{9}$ |
> | 128 | $3.4 \times 10^{38}$ | $2.2 \times 10^{19}$ |

## Checking the table

The smaller entries can be confirmed directly by multiplying the probabilities until they fall to one half.

```python
def items_for_even_chance(buckets):
    """Return the smallest n that makes a collision likely."""
    no_collision, n = 1.0, 1
    while no_collision > 0.5:
        no_collision *= 1 - n / buckets
        n += 1
    return n

print(items_for_even_chance(365))      # 23
print(items_for_even_chance(2 ** 16))  # 302
```

## Uneven hashes

> [!remark]
> A real hash function may favour some buckets. That can only make collisions more likely, so the bound still holds, but the true number of items may be smaller [^2].

> [!warning] Not a security estimate
> The bound assumes that nobody is choosing the items. An attacker who knows a weakness in the hash can do much better.

1. Estimate the number of items $n$ the table will ever hold.
2. Choose $b$ so that $2^b$ is much larger than $n^2$.
3. Handle collisions anyway.

[^1]: R. von Mises. Über Aufteilungs- und Besetzungswahrscheinlichkeiten. *Revue de la Faculté des Sciences de l'Université d'Istanbul*, 4:145–163, 1939.
[^2]: M. Bellare and T. Kohno. Hash function balance and its impact on birthday attacks. In *Advances in Cryptology: EUROCRYPT 2004*, LNCS 3027, pages 401–418. Springer, 2004.
