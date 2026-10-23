

**1. 定义与性质**

- **定义**：三元组 $(l, r, p)$ 称为字符串 $S$ 的一个 Run，当且仅当子串 $S[l \dots r]$ 的**最小周期**为 $p$，且满足：
    
    1. **周期重复**：$r - l + 1 \ge 2p$（至少重复 2 次）。
        
    2. **极大性**：无法向左拓展（$S[l-1] \neq S[l-1+p]$）且无法向右拓展（$S[r+1] \neq S[r+1-p]$）。
        
- **定理**：长度为 $N$ 的字符串中，不同的 Runs 数量小于 $1.83 N$，所有 Runs 的周期之和小于 $3N$。
    


**2. $O(N)$ 求解算法（Duval + LCP/LCS）**

算法核心是通过 **Lyndon 分解** 定位可能的周期边界：

1. **生成候选对**：
    - 根据 Bannai 等人的理论，所有的 Runs 对应 Lyndon 树上的相邻节点。
    
    - 必须对**每个位置 $i \in [1, n]$** 都求出以它为起点的最长 Lyndon 前缀长度 $\text{Lyn}[i]$，以 $(i, i + \text{Lyn}[i])$ 作为周期候选。正反字典序各遍历一遍，共产生 $2n$ 个候选对，这样才能保证覆盖所有的 Run。

2. **向两侧双向扩展（LCP / LCS）**：
    
    - 对于每一个切分点形成的相邻位置 $i$ 与 $j$（假设周期 $p = j - i$）：
    
    - 后缀数组有一个核心定理：**任意两个后缀 $i$ 和 $j$ 的 LCP，等于它们在 SA 中对应的排名区间 $[r_1 + 1, r_2]$ 内 Height 数组的最小值**：

$$\text{LCP}(S[i \dots], S[j \dots]) = \min_{k = r_1 + 1}^{r_2} \text{Height}[k]$$
	利用 ExKMP（或 SA / Hash + 二分）求出 $L_1 = \text{LCS}(S[1 \dots i-1], S[1 \dots j-1])$。$L_2 = \text{LCP}(S[i \dots N], S[j \dots N])$。



3. **判定与去重**：
    
    - 若扩展总长 $L_1 + L_2 \ge p$，则构造出了一个合法 Run：$[i - L_1, j + L_2 - 1]$，其周期为 $p$。
        
    - 最后将所有提取到的三元组 $(l, r, p)$ 放入 `vector` 中，通过 `sort` + `unique` 排序去重，即可得到全串所有的 Runs。
        

**3. Runs 的经典应用场景**

- **$O(N)$ 求所有平方串（Square $WW$）**：一个 Run $(l, r, p)$ 包含了所有长度为 $2p$ 且落在 $[l, r]$ 范围内的平方串。直接枚举 $p$ 遍历区间，无需写繁琐的 Main-Lorentz 算法。
    
- **区间周期/重复子串查询**：利用 Runs 数量为 $O(N)$ 的性质，将其转化为二维平面上的矩形区域，结合线段树/扫描线回答区间内最长周期子串。




```cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>

using namespace std;

// 三元组表示一个 Run: [l, r] 区间，最小周期为 p
struct Run {
    int l, r, p;
    bool operator<(const Run &o) const {
        if (l != o.l) return l < o.l;
        if (r != o.r) return r < o.r;
        return p < o.p;
    }
    bool operator==(const Run &o) const {
        return l == o.l && r == o.r && p == o.p;
    }
};

// 后缀数组 + ST 表实现 O(1) LCP 查询
struct SuffixArray {
    int n;
    vector<int> sa, rnk, height;
    vector<vector<int>> st;

    void build(const string &s) {
        n = s.length();
        sa.resize(n); rnk.resize(n); height.resize(n);
        vector<int> tmp(n);
        for (int i = 0; i < n; i++) sa[i] = i, rnk[i] = s[i];

        for (int k = 1; k < n; k <<= 1) {
            auto cmp = [&](int i, int j) {
                if (rnk[i] != rnk[j]) return rnk[i] < rnk[j];
                int ri = i + k < n ? rnk[i + k] : -1;
                int rj = j + k < n ? rnk[j + k] : -1;
                return ri < rj;
            };
            sort(sa.begin(), sa.end(), cmp);
            tmp[sa[0]] = 0;
            for (int i = 1; i < n; i++)
                tmp[sa[i]] = tmp[sa[i - 1]] + cmp(sa[i - 1], sa[i]);
            rnk = tmp;
            if (rnk[sa[n - 1]] == n - 1) break;
        }

        // Kasai 算法构建 Height 数组
        for (int i = 0, k = 0; i < n; i++) {
            if (rnk[i] == 0) { height[0] = 0; continue; }
            if (k) k--;
            int j = sa[rnk[i] - 1];
            while (i + k < n && j + k < n && s[i + k] == s[j + k]) k++;
            height[rnk[i]] = k;
        }

        // ST 表维护 Height 的区间最小值 (RMQ)
        int lg = 32 - __builtin_clz(n);
        st.assign(lg, vector<int>(n));
        st[0] = height;
        for (int j = 1; j < lg; j++) {
            for (int i = 0; i + (1 << j) <= n; i++) {
                st[j][i] = min(st[j - 1][i], st[j - 1][i + (1 << (j - 1))]);
            }
        }
    }

    int query_lcp(int i, int j) {
        if (i == j) return n - i;
        int ri = rnk[i], rj = rnk[j];
        if (ri > rj) swap(ri, rj);
        int k = 31 - __builtin_clz(rj - ri);
        return min(st[k][ri + 1], st[k][rj - (1 << k) + 1]);
    }
};

// Runs 求解器
struct RunsSolver {
    int n;
    string s, s_rev;
    SuffixArray sa_fwd, sa_rev;
    vector<Run> runs;

    void init(const string &str) {
        s = str;
        n = s.length();
        s_rev = s;
        reverse(s_rev.begin(), s_rev.end());
        sa_fwd.build(s);
        sa_rev.build(s_rev);
    }

    // 正向 LCP
    int get_lcp(int i, int j) {
        if (i < 0 || j < 0 || i >= n || j >= n) return 0;
        return sa_fwd.query_lcp(i, j);
    }

    // 反向 LCS（转化成反转串上的 LCP）
    int get_lcs(int i, int j) {
        if (i < 0 || j < 0 || i >= n || j >= n) return 0;
        return sa_rev.query_lcp(n - 1 - i, n - 1 - j);
    }

    // 尝试以 (l1, l2) 构造周期 p = l2 - l1 的 Run
    void check_run(int l1, int l2) {
        int p = l2 - l1;
        if (p <= 0 || l2 >= n) return;
        int lcp_len = get_lcp(l1, l2);
        int lcs_len = get_lcs(l1 - 1, l2 - 1);
        
        // 满足极大周期条件：扩展总长 >= p (即总匹配串长 >= 2p)
        if (lcs_len + lcp_len >= p) {
            int L = l1 - lcs_len;
            int R = l2 + lcp_len - 1;
            runs.push_back({L, R, p});
        }
    }

    // Duval 算法提取候选 Lyndon 划分点
    void duval(bool cmp_type) {
        for (int i = 0; i < n; ) {
            int j = i + 1, k = i;
            while (j < n) {
                bool ok = cmp_type ? (s[k] <= s[j]) : (s[k] >= s[j]);
                if (!ok) break;
                if (cmp_type ? (s[k] < s[j]) : (s[k] > s[j])) k = i;
                else k++;
                j++;
            }
            while (i <= k) {
                int p = j - k;
                check_run(i, i + p);
                i += p;
            }
        }
    }

    vector<Run> solve(const string &str) {
        init(str);
        duval(true);  // 字典序 <= 提取
        duval(false); // 字典序 >= 提取
        sort(runs.begin(), runs.end());
        runs.erase(unique(runs.begin(), runs.end()), runs.end());
        return runs;
    }
};
```


**一、 后缀结构与 $O(1)$ 最长公共前/后缀 (LCP / LCS)**

- **`SuffixArray` 模块**：
    
    - 构建正向串 $S$ 的 SA 与 Height 数组，并在 Height 数组上搭建 RMQ Sparse Table。
        
    - `query_lcp(i, j)`：通过查询区间 $[rnk[i]+1, rnk[j]]$ 的最小 Height 值，在 $O(1)$ 时间内返回后缀 $S[i \dots n-1]$ 与 $S[j \dots n-1]$ 的 LCP。
        
- **`get_lcs(i, j)` 函数**：
    
    - 将原串 $S$ 反转得到 $S^{rev}$，$S[i]$ 在反转串中的对应位置为 $n - 1 - i$。
        
    - $S[0 \dots i]$ 与 $S[0 \dots j]$ 的 LCS 严格等价于 $S^{rev}$ 在对应反转位置上的 LCP，同样实现 $O(1)$ 查询。
        

**二、 `check_run` 双向扩展机制**

给定候选相邻位置 $l_1, l_2$（候选周期 $p = l_2 - l_1$）：

1. **右侧扩展**：`lcp_len = get_lcp(l1, l2)`，求出从 $l_1, l_2$ 开始向右最多能匹配的长度。
    
2. **左侧扩展**：`lcs_len = get_lcs(l1 - 1, l2 - 1)`，求出从 $l_1-1, l_2-1$ 开始向左最多能匹配的长度。
    
3. **极大性与周期判定**：
    
    - 整个匹配子串覆盖区间为 $[l_1 - lcs\_len, \ l_2 + lcp\_len - 1]$，总长度为 $p + lcs\_len + lcp\_len$。
        
    - 判定条件 **`lcs_len + lcp_len >= p`** 数学上等价于总长度 $\ge 2p$。
        
    - 满足条件则必定构成一个无法继续向左右扩展的极大周期子串 Run，记录三元组 $(L, R, p)$。
        

**三、 `duval` 候选周期生成**

- 根据 Bannai 等人的理论，所有的 Runs 对应 Lyndon 树上的相邻节点。
    
- 在 Duval 算法执行过程中，`p = j - k` 恰好是当前正在被切分的 Lyndon 串的周期。
    
- 分别在 **标准字典序（$\le$）** 和 **反向字典序（$\ge$）** 下各跑一遍 Duval 算法，提取所有 $(i, i+p)$ 候选对传给 `check_run`，即可做到 **100% 覆盖全串所有的 Runs 且无遗漏**。
    

**四、 `solve` 去重与输出**

- 汇总两遍 Duval 收集到的 Runs，通过 `std::sort` 与 `std::unique` 进行三元组去重，返回按左端点升序排列的全部 Runs。






























