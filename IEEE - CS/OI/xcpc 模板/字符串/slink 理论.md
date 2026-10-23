
- 一个字符串 $S$ 所有长度 $\ge \vert{}S\vert{}/2$ 的 Border 构成一个单等差数列。
    
- 将所有 Border 按长度排序，可以精准划分为 **$O(\log \vert{}S\vert{})$ 个等差数列**。



**于是我们可以利用这个性质实现 $O(N \log N)$ 回文划分 DP 优化（`slink` & `diff`）**

当遇到“将字符串划分成最少/最优回文子串”这类 DP 问题时，直接在 `fail` 链上转移最坏复杂度为 $O(N^2)$。利用 **Border 的等差数列性质**，可以引入以下两个辅助变量：

- **`diff[u] = len[u] - len[fail[u]]`**：表示节点 $u$ 与它最长真回文后缀的长度差。
    
- **`slink[u]`（Serial Link）**：指向 $u$ 的 `fail` 链上**第一个 `diff` 值与 $u$ 不同的祖先节点**。
    
    $$\text{slink}[u] = \begin{cases} \text{slink}[\text{fail}[u]], & \text{if } \text{diff}[u] == \text{diff}[\text{fail}[u]] \\ \text{fail}[u], & \text{otherwise} \end{cases}$$
同一条等差数列上的状态可以 $O(1)$ 继承。



















