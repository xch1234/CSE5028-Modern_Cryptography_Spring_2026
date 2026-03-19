# lecture 2

（未完工部分：1.8解释，Theorem 1.10补证明（P11-3, Lemma 2.3补证明（note）, 2.4,2.5证明，P34-1 到 P36 的例子）

## Notations

let $\sqcap$ = ***(Gen, Enc, Dec)*** be an enryption scheme with message space $\mathcal{M}$, and *A* an adversary.



### Definition of Perfect secrecy

#### **Definition 1.5** 

> **Definition 1.5** 
>
> An encryption scheme ***(Gen, Enc, Dec)*** with message space $\mathcal{M}$ and ciphertext space $\mathcal{C}$ is perfectly secure if for every distribution over $\mathcal{M}$, every $m\in \mathcal{M}$, and every $c\in \mathcal{C}$ with $\Pr[C = c] > 0$, it holds that 
> $$
> \Pr[M = m|C = c] = \Pr[M = m]
> $$

> Equivalently, for every set $M\subseteq \{0,1\}^l$ of plaintexts, and for every strategy used by Eve, if we choose at random $x\in M$ and a random key $k\in\{0,1\}^n$, then the probability that Eve guesses *x* after seeing $Enc_k (x)$ is at most $1/|M|$​, i.e.,
> $$
> \Pr[Eve(Enc_k (x)) = x]\leq 1/|M|
> $$



Another two equivalent definitions:

#### Definition 1.6

> **Definition 1.6** *Perfect secrecy.* 
>
> An encryption scheme ***(Gen, Enc, Dec)*** with message space $\mathcal{M}$ and ciphertext space $\mathcal{C}$ is perfectly secure if and only if for every two distinct plaintexts $\{x_0,x_1\}\in \mathcal{M}$, and for every strategy used by Eve, if we choose at random $b\in \{0,1\}$ and a random key $k\in\{0,1\}^{n}$, then the probability that Eve guesses $x_b$ after seeing the ciphertext $c = Enc_k (x_b )$ is at most 1/2.

#### Definition 1.7

> **Definition 1.7** *Perfect secrecy.* 
>
> Two probability distributions *X , Y* over $\{0,1\}^{l}$ are identical, denoted by $X\equiv Y$ , if for every $y\in\{0,1\}^l$, $\Pr[X = y ] = \Pr[Y = y ]$. An encryption scheme ***(Gen, Enc, Dec)*** is perfectly secure if for every pair of plaintexts *x, x′,* we have $Enc_{U_n} (x) ≡ Enc_{U_n} (x′)$.

(here $U_n$ is $k\leftarrow U_n$, $k\leftarrow U_n$ in $Enc_{U_n} (x)$ and $Enc_{U_n} (x)$ are not the same. It can be the same value or not.)



### Two-to-Many Theorem

> **Theorem 1.8 (Two-to-Many Theorem)** 
>
> The scheme ***(Gen, Enc, Dec)*** is perfectly secure if and only if $\Pr[Eve(Enc_k(x_b))=x_b\leq 1/2$.

（对于任意 $x_0\neq x_1$ 的 $\{x_0,x_1\}\in \mathcal{M}$ 满足，$M=\{x_0,x_1\}\in \{0,1\}^l$）

**Proof:**

- "only if": By definition 1.5 with special case that $|A|=2$

- "if": (by contrapositive)

  （https://drive.google.com/file/d/1Cg9exGZd4tc1P9Xc9oTViBwc2UQMZLik/view?usp=sharing, https://drive.google.com/file/d/1bsyM8sKw5pPy0zZO8H_t9NqeXA34qOaG/view?usp=sharing, https://drive.google.com/file/d/1iMTzx03361bg9rjOPcTZs7xqHofzj9Uj/view?usp=sharing, https://drive.google.com/file/d/1lBbDcb7lovH5G7C6aVjOj50mWSmo51iy/view?usp=sharing, https://aistudio.google.com/app/prompts?state=%7B%22ids%22:%5B%221nZc1S0u85N31_Mdyoqfkp0PmtrDiC1YO%22%5D,%22action%22:%22open%22,%22userId%22:%22105964783678326138301%22,%22resourceKeys%22:%7B%7D%7D&usp=sharing）

  We need to show that if there is some set *A* and some strategy for Eve to guess a plaintext chosen from *A* with probability larger than 1/|*A*|, then there is also some set *A′* of size 2 and a strategy Eve′ for Eve to guess a plaintext chosen from *A′* with probability larger than 1/2.

  We fix $x_0=0^l$ and pick $x_1$ at random in *A*. Then it holds that for random key *k* and message $x\in A$,
  $$
  \text{Pr}_{k\leftarrow\{0,1\}^n,x\leftarrow A}[Eve(Enc_k(x))=x]>1/|A|
  $$
  （这里是说对于任意随机选一个k,x的话Eve求得结果是明文的概率大于1/|A|。不是特定选取）

  On the other hand, for every choice of $k$, $x′ = Eve(Enc_k (x_0))$ is a fixed string independent on the choice of $x$, and so if we pick $x$ at random in *A*, then the probability that $x = x′$ is at most 1/|*A*|, i.e.
  $$
  \text{Pr}_{k\leftarrow\{0,1\}^n,x\leftarrow A}[Eve(Enc_k(x_0))=x]\leq 1/|A|
  $$
  （实际上，这里是说随机选一个k,x的话Eve(Enc_k(x_0))=x的概率小于等于1/|A|，注意是说随机选一个x的话猜到x'=x的概率是1/|A|，x不是固定的值）

  Due to the linearity of expectation, there exists some $x_1$ satisfying
  $$
  \text{Pr}[Eve(Enc_k(x_1))=x_1]>\text{Pr}[Eve(Enc_k(x_0))=x_1]
  $$
  We now define a new attacker *Eve′* as:
  $$
  Eve'(c)=
  \begin{cases}
  x_1, & \text{if } Eve(c)=x_1\\
  x_i,i\in \{0,1\} \ \text{at random}, &\text{otherwise}
  \end{cases}
  $$
  This means the probability that $Eve′(Enc_k (x_b )) = x_b$ is larger than 1/2.



### One-time Pad

- **The One-time Pad scheme (Vernam 1917, Shannon 1949):**

  $n = |k| = |x|, Enc : \{0, 1\}^n \times \{0, 1\}^n \to \{0, 1\}^n$

  $Enc_k(x) = x \oplus k$
  $Dec_k(y) = y \oplus k$

  **Validity**: $Dec_k (Enc_k (x)) = (x \oplus k)\oplus k = x \oplus(k \oplus k) = x \oplus 0^n = x$

> **Theorem 1.9** One-time pad is *perfectly secure*.

**Proof.** Prove that for every $x\in \{0,1\}^n$, the distribution $Y_x = Enc_{Un} (x)$ is uniformly distributed.

Let $y\in \{0,1\}^n$, we need to show that $\Pr_{k\leftarrow_R\{0,1\}^n}[x\oplus k=y]=2^{-n}$.
Since there is a unique single value of $k=x\oplus y$, the probability that the equation is true is $2^{-n}$.

**Proof.** (Alternatively) Fix arbitrary distributuion over $\mathcal{M} = \{0, 1\}^n$, and arbitrary $m, c \in \{0,1\}^n$.
$$
\begin{align}
&\Pr[C=c]\\
&=\sum_{m'}\Pr[C=c|M=m']\cdot \Pr[M=m']\\
&=\sum_{m'}\Pr[K=m'\oplus c|M=m']\cdot \Pr[M=m']\\
&=\sum_{m'} 2^{-n}\cdot 2^{-n}\\
&=2^{-n}
\end{align}
$$

$$
\begin{align}
&\Pr[M=m|C=c]\\
&=\Pr[C=c|M=m]\cdot \Pr[M=m]/\Pr[C=c]\\
&=\Pr[K=m\oplus c|M=m]\cdot \Pr[M=m]/2^{-n}\\
&=2^{-n}\cdot \Pr[M=m]/2^{-n}\\
&=\Pr[M=m]
\end{align}
$$



**Weakness:**

- The key is as long as the message
- Only secure if each key is used to encrypt a single message
- Trivially broken by a known-plaintext attack ($k=c\oplus m$)

If using the same key twice, $c_1\oplus c_2=m_1\oplus m_2$. $m_1 \oplus m_2$ leaks information about $m_1, m_2$.



> **Theorem 1.10 (Limitations of perfect secrecy)** There is no perfectly secure encryption schemes ***(Gen, Enc, Dec)*** with *n*-bit plaintexts and *(n−1)*-bit keys.



### Key generation

#### access to uniformly distributed bits/bytes

Precise details depend on the system

- Linux or unix: /dev/random or /dev/urandom
- Do not use rand() or java.util.Random (线性同余法)
- Use crypto libraries instead

### Random-number generation

two steps:

1. Continually collect a “pool” of high-entropy (“unpredictable”) data

   - Must ultimately come from some physical process

     (keystroke/mouse movements, delays between network events, hard-disk access times, hardware random-number generation (Intel), etc.)

2. (Smoothing) When random bits are requested, process this data to generate a sequence of uniform, independent bits/bytes

   - Need to eliminate both bias and dependencies

Step 2: Smoothing

von Neumann technique for eliminating bias: 

- Collect two bits per output bit: 

  01 → 0, 10 → 1, 00, 11 → skip

- Note that this assumes independence 

  (as well as constant bias) 

Read desired number of bytes from “/dev/urandom”



## Statistical Security

We may say that an encryption scheme is $\epsilon$*-statistically* indistinguishable if the probability that Eve guesses which of the two messages was encrypted is at most 1/2 + $\epsilon$.

> **Definition 2.1** Let *X* and *Y* be two distributions over $\{0,1\}^n$. The *statistical distance* of *X* and *Y*, denoted by $\Delta$(*X,Y*) is defined to be
> $$
> \text{max}_{T\subseteq \{0,1\}^n}|\Pr[X\in T]-\Pr[Y\in T]|
> $$
> If $\Delta$(*X , Y* ) $\leq \epsilon$, we say that $X\equiv_{\epsilon} Y$.

> **Definition 2.2** *$\epsilon$-Statistical Security*. An encryption scheme ***(Gen, Enc, Dec)*** is *$\epsilon$-statistically secure* if for every pair of plaintexts *m, m′*, we have $Enc_{U_n}(m)\equiv_{\epsilon} Enc_{U_n}(m')$.

> **Lemma 2.3**
> $$
> \Delta(X,Y)=\frac12\sum_{w\in Supp(x)\cup Supp(Y)}|\Pr[X=w]-\Pr[Y=w]|
> $$

**Observations:**

- $0\leq \Delta(X,Y)\leq 1$
- $\Delta(X,Y)=0\text{ if }X=Y$（这里指X,Y两个随机变量相等。若是指概率分布相等的话应该是 $X\equiv Y$）

- $0\leq \Delta(X,Y)\leq \Delta(X,Z)+\Delta(Z,Y)$

> **Lemma 2.4** Eve has at most 1/2 + $\epsilon$ success probability if and only if for every pair of $m_1$, $m_2$,
> $$
> \Delta(Enc_{U_n}(m_1),Enc_{U_n}(m_2))\leq 2\epsilon
> $$

>**Theorem 2.5** Let ***(Gen, Enc, Dec)*** be a valid encryption with $Enc : \{0, 1\}^n \times \{0, 1\}^{n+1} \to \{0, 1\}^*$. Then there exist plaintexts $m_1$, $m_2$ with $\Delta(Enc_{U_n}(m_1),Enc_{U_n}(m_2))>1/2$.

（其实就是密钥长度不能为明文长度-1）



## Computational Security

### Perfect indistinguishability

let $\sqcap$ = ***(Gen, Enc, Dec)*** be an enryption scheme with message space $\mathcal{M}$, and *A* an adversary.

Define a randomized experiment $PrivK_{A,\sqcap}$:

1. A outputs $m_0,m_1\in \mathcal{M}$
2. $k\leftarrow Gen,b\leftarrow \{0,1\},c\leftarrow Enc_k(m_b)$
3. $b'\leftarrow A(c)$

Adversary *A* succeeds if *b = b′*, and we say the experiment evaluates to 1 in this case.

$\sqcap$ is perfectly indistinguishable if for all attackers (algorithms) *A*, it holds that
$$
\Pr[PrivK_{A,\sqcap}=1]\leq 1/2
$$
**Claim:** $\sqcap$ is perfectly indistinguishable $\Leftrightarrow$ $\sqcap$ is perfectly secure

### Computational indistinguishability

***$(t,\epsilon)$-indistinguishability*** (concrete)

- Security may fail with probability $\leq \epsilon$
- Restrict attention to attackers running in time $\leq t$

$\sqcap$ is $(t,\epsilon)$-indistinguishable if for all attackers A running in time at most *t*, it holds that
$$
\Pr[PrivK_{A,\sqcap}=1]\leq 1/2+\epsilon
$$
***security parameter n*** (asymptotic)

- For now, can view it as the key length
- Fixed by honest parties at initialization
- Known by adversary

#### Computational indistinguishability:

- Security may fail with probability *negligible* in n.
-  Restrict attention to attackers running in time (at most) *polynomial* in n.

#### Definitions

- **polynomial:** function $f:\mathbb{Z}^+\to \mathbb{Z}^+$ is (at most) *polynomial* if there exists $c$ s.t. $f(n)<n^c$ for large enough *n*.

- **negligible:** function $f:\mathbb{Z}^+\to [0,1]$ is *negligible* if every polynomial *p* it holds that $f(n)<1/p(n)$ for large enough *n*.

  Typical example: $f (n) = poly (n) \cdot 2^{-cn}$

- **PPT:**  “(probabilistic) polynomial-time (PPT)” = ***“Efficient”***
  （随机的、概率性的找到答案，并且能在多项式复杂度内找到答案）

**Convenient closure properties：**

- poly ∗ poly = poly

  Poly-many calls to PPT subroutine (with poly-size input) is still PPT

- poly ∗ negl = negl

##### (Re)defining encryption

A private-key encryption scheme is defined by three PPT algorithms ***(Gen, Enc, Dec)***:

- Gen: takes as input $1^n$; outputs *k*
- Enc: takes as input a key *k* and message $m\in\{0,1\}^*$; outputs ciphertext $c: c \leftarrow Enc_k (m)$
- Dec: takes key *k* and ciphertext *c* as input; outputs a message *m* or “error” ($\perp$)

### Computational indistinguishability (asymptotic)

Fix $\sqcap,A$. Define a randomized experiment $PrivK_{A,\sqcap}(n)$:

1. $A(1^n)$ outputs $m_0,m_1\in \{0,1\}^*$ of equal length
2. $k\leftarrow Gen(1^n),b\leftarrow \{0,1\},c\leftarrow Enc_k(m_b)$
3. $b'\leftarrow A(c)$

Adversary *A* succeeds if *b = b′*, and we say the experiment evaluates to 1 in this case.

$\sqcap$ is ***computationally indistinguishable*** (aka ***EAV-secure***) if for all PPT attackers (algorithms) *A*, there is a negligible function $\epsilon$ such that
$$
\Pr[PrivK_{A,\sqcap}(n)=1]\leq 1/2+\epsilon(n)
$$


## Pseudorandomness

**Informal:** Cannot be distinguished from uniform (“random”)

Pseudorandomness is a property of a *distribution*, not a single string.

### Cryptographic definition of pseudorandomness:

- D is pseudorandom if it passes all efficient statistical test

**(Concrete)** Let *D* be a distribution on p-bit strings. *D* is $(t,\epsilon)$-pseudorandom if for all *A* running in time at most *t*,
$$
|\text{Pr}_{x\leftarrow D}[A(x)=1]-\text{Pr}_{x\leftarrow U_p}[A(x)=1]|\leq \epsilon
$$
**(Asymptotic)** Security parameter *n*, polynomial *p*

> **Definition 3.2** Let $D_n$ be a distribution over p(n)-bit strings. {$D_n$} is pseudorandom if for all probabilistic, polynomial-time (PPT) distinguishers *A*, there is a negligible function $\epsilon$ such that
> $$
> |\text{Pr}_{x\leftarrow D_n}[A(x)=1]-\text{Pr}_{x\leftarrow U_{p(n)}}[A(x)=1]|\leq \epsilon(n)
> $$

### Pseudorandom generators (PRGs)

A ***PRG*** is an efficient, deterministic algorithm that expands a short, uniform seed into a longer, pseudorandom output.

Useful whenever you have a “small” number of true random bits, and want lots of “random-looking” bits.

Let *G* be a deterministic, poly-time algorithm that is expanding, i.e., $|G(x)|=p(|x|)>|x|$

*G* defines a sequence of distributions.

- $D_n$ = the distribution on *p(n)*-bit strings defined by choosing $x\leftarrow U_n$ and outputting *G (x)*

- $$
  \begin{align}
  \text{Pr}_{D_n}[y] &=\text{Pr}_{U_n}[G(x)=y]\\
  &=\sum_{x:G(x)=y}\text{Pr}_{U_n}[x]\\
  &=\sum_{x:G(x)=y}2^{-n}\\
  &=|\{x:G(x)=y\}|/2^n
  \end{align}
  $$

For all efficient distinguishers *A*, there is a negligible function $\epsilon$ such that
$$
|\text{Pr}_{x\leftarrow U_n}[A(G(x))=1]-\text{Pr}_{y\leftarrow U_{p(n)}}[A(y)=1]|\leq \epsilon(n)
$$
No efficient *A* can distinguish whether it is given *G(x)* (for uniform *x*) or a uniform string *y* !

**limited:**

- They have fixed-length output
- They produce the entire output in “one shot”
- In practice, PRGs are based on stream ciphers
- Can be viewed as producing an “unbounded” stream of pseudorandom bits, on demand
- Will be revisited later
