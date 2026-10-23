

### 回文串理论

- **双回文串定理**：若字符串 $s$ 满足 $s = x_1 x_2 = y_1 y_2 = z_1 z_2$（长度满足 $\vert{}x_1\vert{} < \vert{}y_1\vert{} < \vert{}z_1\vert{}$），且 $x_2, y_1, y_2, z_1$ 均为回文串，则 $x_1$ 与 $z_2$ 也必然是回文串。



### Border 理论


- **Border 与周期的推论**：
    
    - 若 $r$ 是 $S$ 的一个 Border，则 $\vert{}S\vert{} - r$ 必然是 $S$ 的一个周期。
        
    - **弱周期引理（Weak Periodicity Lemma）**：若 $p$ 和 $q$ 均为 $S$ 的周期，且满足 $p + q \le \vert{}S\vert{}$，则 $\gcd(p, q)$ 也是 $S$ 的周期。
	    
    -  **强周期引理（Weak Periodicity Lemma）**：若 $p$ 和 $q$ 均为 $S$ 的周期，且满足 $p + q \le \vert{}S\vert{} + \gcd(p, q)$，则 $\gcd(p, q)$ 也是 $S$ 的周期。


- **字符串匹配与 Border 的等差性质**：
    
    - 当模式串与文本串满足 $2\vert{}S\vert{} \ge \vert{}T\vert{}$ 时，$S$ 在 $T$ 中的所有匹配位置构成一个等差数列。
        
    - 若 $S$ 在 $T$ 中的匹配次数大于 2，则该等差数列的公差恰好等于 $S$ 的最小周期。


- **Border 的对数分段结构（slink）**：
    
    - 字符串 $S$ 所有长度不小于 $\frac{\vert{}S\vert{}}{2}$ 的 Border 构成一个单等差数列。
        
    - 字符串 $S$ 的所有 Border 按长度排序后，最多可以拆分为 $O(\log \vert{}S\vert{})$ 段等差数列。

- **回文串 Border 性质**：回文串长度为 $t$ 的后缀是回文后缀，当且仅当 $t$ 是该回文串的 Border。因此，回文后缀的长度分布同样满足拆分为 $O(\log \vert{}S\vert{})$ 段等差数列的性质。
	
- 可以利用这个性质实现 $O(N \log N)$ 回文划分 DP 优化
	
- 具体地，引入以下两个辅助变量
- **`diff[u] = len[u] - len[fail[u]]`**：表示节点 $u$ 与它最长真回文后缀的长度差。
- **`slink[u]`（Serial Link）**：指向 $u$ 的 `fail` 链上**第一个 `diff` 值与 $u$ 不同的祖先节点**
    $$\text{slink}[u] = \begin{cases} \text{slink}[\text{fail}[u]], & \text{if } \text{diff}[u] == \text{diff}[\text{fail}[u]] \\ \text{fail}[u], & \text{otherwise} \end{cases}$$
	同一条等差数列上的状态可以 $O(1)$ 继承。


### Run 理论

- **定义**：三元组 $(l, r, p)$ 称为字符串 $S$ 的一个 Run，当且仅当子串 $S[l \dots r]$ 的**最小周期**为 $p$，且满足：
    1. **周期重复**：$r - l + 1 \ge 2p$（至少重复 2 次）。
    2. **极大性**：无法向左拓展（$S[l-1] \neq S[l-1+p]$）且无法向右拓展（$S[r+1] \neq S[r+1-p]$）。
        
- **定理**：长度为 $N$ 的字符串中，不同的 Runs 数量小于 $1.83 N$，所有 Runs 的长度 / 周期之和小于 $3N$。

O(N) 求解所有 Runs：针对**每一个位置** $i \in [1, n]$，分别在正序 $\le$ 和反序 $\ge$ 字典序下求出以 $i$ 开头的最长 Lyndon 前缀长度 $\text{Lyn}[i]$。正反各产生 $n$ 个，共计 $2n$ 个候选周期 $p = \text{Lyn}[i]$，提取所有 $(i, i+p)$ 候选对传给 `check_run`。于每一个切分点形成的相邻位置 $i$ 与 $j$（假设周期 $p = j - i$）： 利用 ExKMP（或 SA / Hash + 二分）求出 $L_1 = \text{LCS}(S[1 \dots i-1], S[1 \dots j-1])$  $L_2 = \text{LCP}(S[i \dots N], S[j \dots N])$。若扩展总长 $L_1 + L_2 \ge p$，则构造出了一个合法 Run：$[i - L_1, j + L_2 - 1]$，其周期为 $p$。最后将所有提取到的三元组 $(l, r, p)$ 放入 `vector` 中，通过 `sort` + `unique` 排序去重，即可得到全串所有的 Runs。




### 后缀理论



- **子串最小后缀（minsuf）**：
    
    - 设 $s[p \dots n]$ 是所有 $s[i \dots n]$（$l \le i \le r$）中字典序最小者，则 $\text{minsuf}(l, r)$ 等于 $s[p \dots r]$ 的最短非空 Border。
        
    - 满足倍增递推式：$\text{minsuf}(l, r) = \min\{ s[p \dots r], \text{minsuf}(r - 2^k + 1, r) \}$（其中 $2^k < r - l + 1 \le 2^{k+1}$）。
        
- **子串最大后缀（maxsuf）维护**：从左往右扫描字符串，使用 `std::set` 维护字典序递减的单调队列。每一次插入字符的时候，先弹出队尾一定小于其字典序的位置，然后在对应时刻插入“小于事件”点以供后续修改队列。可以使用查找 LCP 后一位字符相对大小的方法找到这个对应的事件。删除的时候重新获取前驱后继计算事件插入即可。区间查询时直接在 `set` 上运行 `lower_bound`。
	
	
	
- 对于任意三个字符串 $A, B, C$，若它们满足字典序关系 $A \le B \le C$，则必有：

$$\text{LCP}(A, C) = \min\big(\text{LCP}(A, B), \ \text{LCP}(B, C)\Big)$$
-  因此，对于位置 l 和 r 的串的 LCP 查询，我们可以配合 ST 表和 height 数组实现 O(1) 查询




### 杂项


字符串哈希与数据结构结合之后，可动态维护一个可变的字符串的哈希。
引入行进制 $B_1$ 与列进制 $B_2$ ，可以实现二维哈希

