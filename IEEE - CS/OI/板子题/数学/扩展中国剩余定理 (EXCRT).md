

给定若干 ai, bi ，要求求一个最小的 x 使得 x % ai == bi, 不保证 ai 之间彼此互素




当模数 $a_i$ 不保证两两互素时，无法直接使用传统的**中国剩余定理（CRT）**，需要使用**扩展中国剩余定理（EXCRT）**。

EXCRT 的核心思想是**逐式合并**：每次将两个同余方程合并为一个等价的同余方程，反复迭代 $n-1$ 次，最终将 $n$ 个方程规约为一个方程 $x \equiv B \pmod A$。此时满足条件的最小非负整数解即为 $(B \bmod A + A) \bmod A$。

### 一、推导过程

假设当前已经合并了前 $k-1$ 个方程，得到综合方程：

$$x \equiv B \pmod A \implies x = A \cdot p + B \quad (p \in \mathbb{Z})$$

现在加入第 $k$ 个方程：

$$x \equiv b_k \pmod{a_k}$$

将 $x = A \cdot p + B$ 代入第 $k$ 个方程中：

$$A \cdot p + B \equiv b_k \pmod{a_k}$$

$$A \cdot p \equiv b_k - B \pmod{a_k}$$

这可以写成关于整数 $p, q$ 的二元一次不定方程：

$$A \cdot p + a_k \cdot q = b_k - B$$

#### 1. 无解判定

设 $g = \gcd(A, a_k)$。由裴蜀定理可知，上述方程有解的充要条件是：

$$(b_k - B) \bmod g = 0$$

若不满足此条件，则原方程组无解。

#### 2. 求解最小 $p$

使用扩展欧几里得算法（exgcd）求出 $A \cdot p_0 + a_k \cdot q_0 = g$ 的一组特解 $p_0$。

方程两边同乘以 $\frac{b_k - B}{g}$，可得原方程的一个特解：

$$p' = p_0 \cdot \frac{b_k - B}{g}$$

$p$ 的通解模数为 $m = \frac{a_k}{g}$，为了防止中间过程溢出并保证新 $x$ 尽量小，将 $p$ 规约到区间 $[0, m - 1]$：

$$p = (p' \bmod m + m) \bmod m$$

#### 3. 更新综合方程

求出 $p$ 后，带回 $x = A \cdot p + B$，即得到同时满足前 $k$ 个方程的新解。

新的模数与余数更新为：

- 新的模数 $A' = \text{lcm}(A, a_k) = \frac{A \cdot a_k}{g}$
    
- 新的余数 $B' = B + A \cdot p$
    

然后更新 $A \leftarrow A', B \leftarrow B'$，继续合并下一个方程。


