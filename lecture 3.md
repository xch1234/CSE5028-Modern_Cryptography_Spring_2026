# lecture 3

### Pseudo one-time pad

![image-20260318152010798](C:\Users\LENOVO\AppData\Roaming\Typora\typora-user-images\image-20260318152010798.png)

Let *G* be a deterministic, with $|G (k)| = p(|k|)$

- $Gen(1^n)$: output uniform *n*-bit key *k*

  Security parameter *n* $\Rightarrow$ message space $\{0,1\}^{p(n)}$

- $Enc_k (m)$: output $G(k)\oplus m$
- $Dec_k (m)$: output $G(k)\oplus c$

Would like to be able to prove computational security. (Based on the assumption that *G* is a *PRG*)

