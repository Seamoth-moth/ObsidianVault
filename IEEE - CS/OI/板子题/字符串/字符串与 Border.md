

## 一、 基础概念与对偶映射

### 1. Border 的定义

对于长度为 $n$ 的字符串 $S$，若其子串 $T$ **既是 $S$ 的真前缀（Proper Prefix），也是 $S$ 的真后缀（Proper Suffix）**，则称 $T$ 为 $S$ 的一个 Border。

- 若 $T$ 的长度为 $L$，必须满足 $0 \le L < n$。
- 长度 $L = 0$ 对应空 Border（空串 $\varepsilon$ 是任意字符串的 Border）。

### 2. 周期（Period）的定义

正整数 $p \in [1, n]$ 称为字符串 $S$ 的一个周期，当且仅当对于所有 $1 \le i \le n - p$，都有：

$$S[i] = S[i + p]$$

- 含义：字符串中的每个字符，与其往后跨越 $p$ 个位置的字符完全相同。
- 周期 $p$ 不要求 $n$ 能被 $p$ 整除，末尾余下的部分可以是不足 $p$ 的不完整段。


### 3. Border 与周期的对偶定理（Duality Theorem）

**定理**：字符串 $S$ 存在一个长度为 $L$ 的 Border $\iff S$ 存在一个大小为 $p = n - L$ 的周期。

**证明**：
- 设 $L$ 为 Border 长度，则 $S[1 \dots L] = S[n - L + 1 \dots n]$。
- 逐位展开即得：对任意 $1 \le i \le L$，有 $S[i] = S[i + (n - L)]$。
- 令 $p = n - L$，上式退化为：对任意 $1 \le i \le n - p$，都有 $S[i] = S[i + p]$，这正是周期 $p$ 的定义。

## 二、 核心定理体系

### 1. Border 链定理（Border Chain Theorem）

- **内容**：若字符串 $A$ 是 $S$ 的 Border，且 $B$ 是 $A$ 的 Border，则 $B$ 也是 $S$ 的 Border。
    
- **图论表现**：字符串 $S$ 的所有 Border 形成了一条从 $\vert{}S\vert{}$ 一直指向 $0$ 的链，即 KMP 算法中的 **Fail 树（失配树）**。$S$ 的下一个最长 Border 长度即为 `next[n]`。

### 2. 弱周期定理（Weak Periodicity Lemma, WPL）

- **内容**：若正整数 $p, q$ 均为 $S$ 的周期，且满足 **$p + q \le \vert{}S\vert{}$**，则 $d = \gcd(p, q)$ 也是 $S$ 的周期。

- **推论**：若两个大 Border（长度 $> \vert{}S\vert{}/2$）对应的周期分别为 $p, q$，由于 $p < \vert{}S\vert{}/2, q < \vert{}S\vert{}/2$，必定满足 $p + q < \vert{}S\vert{}$。因此这两个大 Border 导出的最小周期 $\gcd(p, q)$ 也是合法周期。


### 3. 等差数列结构定理（Logarithmic Structure Theorem）

- **内容**：**任何字符串 $S$ 的所有 Border 长度集合，可以被划分为不超过 $O(\log \vert{}S\vert{})$ 个公差相同的等差数列。**

- **直观理解**：  
    - 所有长度大于 $\vert{}S\vert{}/2$ 的 Border 对应的周期都是最小周期 $p_1$ 的倍数，构成公差为 $-p_1$ 的**单个等差数列**。
    - 剥离掉这组大 Border 后，下一个最大的 Border 长度 $L' \le \vert{}S\vert{}/2$。
    - 问题规模递归砍半（$\vert{}S\vert{} \to \le \vert{}S\vert{}/2 \to \le \vert{}S\vert{}/4 \dots$），因此划分出的等差数列总数不超过 $O(\log \vert{}S\vert{})$。


































