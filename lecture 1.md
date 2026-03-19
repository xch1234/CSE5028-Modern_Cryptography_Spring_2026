# lecture 1

### Notations:

- **$\mathcal{M}$**: message space
- **M**: the r.v. denoting the value of the message, anges over $\mathcal{M}$.
- **K**: the r.v. denoting the key, ranges over $\mathcal{K}$

Random variables **M** and **K** are independent

- **C**: the r.v. denoting the value of the ciphertext in this experiment:

  Fix some encryption scheme **(Gen, Enc, Dec)**, and some distribution for *M*. Consider the following (randomized) experiment:

  1. Choose a message *m*, according to the given distribution
  2. Generate a key *k* using ***Gen***
  3. Compute $c \leftarrow Enc_k (m)$

  This defines a distribution on the ciphertext.

- **Eve**: the attacker and its algorithm



### Caesar Cipher

**Key:** k = 0, 1, . . . , 25

**Encryption:** encode i as (i + k) mod 26

**Decryption:** decode j as (j − k) mod 26

- **Kerchoff’s Principle (1883):** System should be secure even if algorithms are known, as long as key is secret.

### Substitution Cipher

**Encryption & Decryption:** letter by letter according to table

\# **of possible keys：**26! ≈ 4 × 1026

**Key observation:** can recover plaintext using statistics on letter frequencies.

### Vigenere Cipher (Multi-Caesar Cipher)

**Key:** **k** = $(k_1, k_2, . . . , k_m)$ – list of m numbers in [0..25]

**Encryption:** encode i as $(i+k_j)\mod 26$, if the location of i is j mod m. (Assume the location of $i$ is $p_i$, then $j=p_i \mod m$)

**Decryption:** decode j as $(j-k_i)\mod 26$, if the location of j is i mod m

**Important:** Cannot break using letter frequencies alone. Because the same letter e may be mapped to $e + k_1, e + k_2, . . . , e + k_m$ depending on different locations.

**Break:**

- **Step 1:** Guess the length of the key m

- **Step 2:** Group together positions{1, m + 1, 2m + 1, . . .}, {2, m + 2, 2m + 2, . . .}, · · ·,{m − 1, 2m − 1, 3m − 1, . . .}

- **Step 3:** Frequency-analyze each group independently



## Principles of Modern Cryptography

- **Principle 1 – Formal Definitions**

  Precise, mathematical model and definition of what security means.

- **Principle 2 – Precise Assumptions**

  Clearly stated and unambiguous

  要落实到具体的问题上。比如，“AES is secure” 就是不具体的，不可以作为假设；但是 “DLP is hard” 就是具体的，可以作为假设。

- **Principle 3 – Proofs of Security**

  Move away from “design-break-tweak”

### Private-key encryption

A private-key encryption scheme is defined by a message space $\mathcal{M}$ and algorithms **(Gen, Enc, Dec)**:

- **Gen (key-generation algorithm):** generates k

- **Enc (encryption algorithm)**: takes key k and message $m\in \mathcal{M}$ as input; outputs ciphertext c: $c \leftarrow Enc_k(m)$

- **Dec (decryption algorithm):** takes key k and ciphertext c as input; outputs m′: $m' := Dec_k (c)$

### Threat models for encryption

- **Ciphertext-only attack**：只能看到密文
- **Known-plaintext attack**: 还能看到（部分）密文的明文
- **Chosen-plaintext attack：** 可以对特定明文进行加密
- **Chosen-ciphertext attack：** 还能对特定密文进行解密



## Definitions of Security of Encryption

#### Version 1

>  **Definition 1.1** *Security of encryption* (Ver. 1)
>
> An encryption scheme ***(Gen, Enc, Dec)*** is *n-secure* if no matter what method Eve employs, the probability that she can recover the key *k* from the ciphertext c is at most $2^{-n}$.

too **weak**!

- **Example:** the secret key *k* is chosen at random in $\{0,1\}^n$ but our encryption scheme is simply $Enc_k (x) = x$ and $Dec_k (y ) = y$.

  >  **Lemma 1.2** Let ***(Gen, Enc, Dec)*** be the encryption scheme above. For every function $Eve: \{0,1\}^l \to \{0,1\}^n$ and for every $x\in \{0,1\}^l$, the probability that $Eve(Enc_k (x)) = k$ is exactly $2^{-n}$.

  **Proof.** This follows because $Enc_k (x) = x$ and hence $Eve(Enc_k (x)) = Eve(x)$ which is some fixed value $k'\in \{0,1\}^n$ independent of *k*. Hence the probability that $k=k'$ is $2^{-n}$.

**Problem** for Ver. 1: Could be hard to learn key, but easy to learn message.

#### Version 2

> **Definition 1.3** *Security of encryption* (Ver. 2). 
>
> An encryption scheme ***(Gen, Enc, Dec)*** is *n-secure* if for every message *x* no matter what method Eve employs, the probability that she can recover *x* from the ciphertext *c* is at most $2^{-n}$.

**Problem** for Ver. 2: Too strong, for “every message”, it is impossible to achieve!

- **Example**: $Eve(Enc_k(x))=0^l$ for all *x*. Then take $x=0^l$.

#### Version 3

> **Definition 1.4** *Security of encryption* (Ver. 3). 
>
> An encryption scheme ***(Gen, Enc, Dec)*** is *n-secure* if no matter what method Eve employs, if *x* is chosen at random from $\{0,1\}^l$, the probability that she can recover *x* from the ciphertext *c* is at most $2^{-n}$.

**Problem** for Ver. 3: Still **weak**!

- **Example**:  Consider an encryption that hides the last $l/2$ bits of the message, but completely reveals the first $l/2$ bits. The probability of guessing a random message is $2^{-l/2}$, and so it would be *l/2-secure*.



### Perfect Secrecy

#### Informal

- “Regardless of any prior information the attacker has about the plaintext, the ciphertext should leak no additional information about the plaintext”
- Attacker’s information about the plaintext = attacker-known distribution of *M*
- Perfect secrecy means that observing the ciphertext should not change the attacker’s knowledge about the distribution of *M*

#### formal

> **Definition 1.5** 
>
> An encryption scheme ***(Gen, Enc, Dec)*** with message space $\mathcal{M}$ and ciphertext space $\mathcal{C}$ is perfectly secure if for every distribution over $\mathcal{M}$, every $m\in \mathcal{M}$, and every $c\in \mathcal{C}$ with $\Pr[C = c] > 0$, it holds that 
> $$
> \Pr[M = m|C = c] = \Pr[M = m]
> $$

**Key point:** The ciphertext *c* reveals zero additional information about the plaintext *m*.

> Equivalently, for every set $M\subseteq \{0,1\}^l$ of plaintexts, and for every strategy used by Eve, if we choose at random $x\in M$ and a random key $k\in\{0,1\}^n$, then the probability that Eve guesses *x* after seeing $Enc_k (x)$ is at most $1/|M|$​, i.e.,
> $$
> \Pr[Eve(Enc_k (x)) = x]\leq 1/|M|
> $$

<u>（这里是 $\leq$，因为Eve有可能猜的是$\{0,1\}^l\setminus M$？）</u>