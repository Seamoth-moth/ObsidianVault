

![[Pasted image 20260811182225.png]]






## **题解：**


首先，跑一遍 tarjan，得到缩点之后的图。这个图会长成一棵树的形状。

于是问题转化为了，如何计算给这棵树计算不同的方案数。

**采用“正难则反”的思想，用容斥原理统计选择 k 条树边。转化为一个树形  dp 问题，每一条边拆分成计算和不计算，分别计算贡献。第一维毫无疑问代表 u 所代表的子树，那么第二维代表什么呢？**

**一个朴素的想法是 i 个连通块。但是这是不合适的。一方面， dp 状态之间不方便转移。另一方面，转移方程和连通块之间点的数量有着密切关系，这个样子设置 dp 状态不能很好地计算后续的内容。**

**于是设置 dp\[u]\[i]  的 i 为 u 所在的连通块的点的个数， dp\[u]\[i] 表示以  u 为根的子树中，u 所在的连通块有 i 个点的情况下，总共存在的合理的方案数。**

**问题来了，如何转移呢？**

**对于一个边，我们可以选择选，或者不选。

### 情况 A：选择“不切断”边 $e$（$A$ 和 $B$ 合并成一个大块）

- $A$ 和 $B$ 合并后，内部总对数为 $\binom{W_A + W_B}{2} = \binom{W_A}{2} + \binom{W_B}{2} + W_A W_B$。
    
- 但是，**原图里本身就包含了树边 $e$ 这一条边**！
    
- 因为树边 $e$ 变成了大连通块**内部的边**，占用了 $1$ 个已有边位置，所以新增的可加边位置数是：
    
    $$\text{可加边位置} = \binom{W_A}{2} + \binom{W_B}{2} + W_A W_B - \underbrace{1}_{\text{树边 } e \text{ 占用了 } 1 \text{ 个位置}}$$
    
- 方案数贡献为：
    
    $$2^{\binom{W_A}{2} + \binom{W_B}{2} - 1} \times 2^{W_A W_B}$$
    

### 情况 B：选择“切断”边 $e$（$A$ 和 $B$ 被隔离为两个独立的块）

- $A$ 和 $B$ 无法跨块连边，各自独立。
    
- 树边 $e$ 跨越了两个隔离块，它**不再属于任何一个块的内部**！
    
- 此时两个块内部的可加边位置数各自为 $\binom{W_A}{2}$ 和 $\binom{W_B}{2}$，**不需要扣除树边 $e$**。
    
- 方案数贡献为：
    
    $$2^{\binom{W_A}{2} + \binom{W_B}{2}}$$

**于是如果我们提取出 1 / 2，那么就可以得到，选树边，贡献 2 ^ (W1 * W2) 。不选树边，贡献 -2**

```cpp
// 1. 选择【切断】树边 (u, v)
// 代表 u 和 v 隔离，产生容斥系数 -2
dp_next[u][su] += dp[u][su] * dp[v][sv] * (-2);

// 2. 选择【不切断】树边 (u, v)
// 代表 u 和 v 连通，产生跨块加边贡献 2^(su * sv)
dp_next[u][su + sv] += dp[u][su] * dp[v][sv] * power2[su * sv];
```


**如此就可以进行一个 O(n ^ 2) 的 dp 转移。**

**最后统计答案的时候，乘上所有树节点内部的贡献，以及 2 ^ (-(k - 1)) 因为一共 k - 1 条树边，提取出了 k - 1 个  1/ 2**



## Code：


本题可以作为一个非常好的树形 dp 的练习。

**实现要点：**

**1、为了实现 O(n ^ 2) 的总转移，内层合并遍历的时候，两轮循环的上限应该分别是 u 当前的子树，和 v 当前的子树大小，并且在每一轮循环结束的时候对 u 的子树大小累加 v 的子树大小。（这也就意味着不能用原本的 scc 的大小去做）**

**2、合并的时候，如果更新的状态会影响当前的状态，需要新开一个数组 dp_next\[] 来存储新的 dp 值。注意到新开一维数组的开销是不会影响总复杂度的，因为 sz\[u] + sz\[v] 的大小显然小于 sz\[u] * sz\[v] 的大小，而后者的总体上限是 O(n ^ 2) 的。**

**3、 老生常谈的细节，每一次连乘都要对  mod 取模**



```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <stack>
#include <cstring>

using namespace std;

int n, m;
const int maxN = 5000;

vector<int> adj[maxN + 10];

int dfn[maxN + 10];
int low[maxN + 10];
int scc[maxN + 10];
int scc_id = 0;
int dfn_number = 0;

vector<int> scc_adj[maxN + 10];
stack<int> st;
int sz[maxN + 10];
int tree_sz[maxN + 10];
int edge_cnt[maxN + 10];

void tarjan(int u, int fa) {
    st.push(u);
    dfn_number++;
    dfn[u] = dfn_number;
    low[u] = dfn_number;

    for (auto c : adj[u]) {
        if (c == fa) continue;
        if (dfn[c]) {
            low[u] = min(low[u], dfn[c]);
        }
        else {
            tarjan(c, u);
            low[u] = min(low[u], low[c]);
        }
    }

    if (low[u] == dfn[u]) {
        scc_id++;
        while (true) {
            auto i = st.top();
            st.pop();
            scc[i] = scc_id;
            sz[scc_id]++;
            if (i == u) break;
        }
    }
}

void rebuild() {
    for (int i = 1; i <= n; i++) {
        for (auto c : adj[i]) {
            if (scc[c] != scc[i]) {
                scc_adj[scc[c]].push_back(scc[i]);
            }
            else {
                edge_cnt[scc[c]]++;
            }
        }
    }

    for (int i = 1; i <= scc_id; i++) {
        edge_cnt[i] /= 2;
    }
}

const long long mod = 998244353;
long long ans = 0;

long long dp[maxN + 10][maxN + 10];
long long power_of_2[6250000 + 10];

void pre() {
    power_of_2[0] = 1;
    for (int i = 1; i <= 6250000; i++) {
        power_of_2[i] = power_of_2[i - 1] * 2 % mod;
    }
}

long long dp_next[maxN + 10];

void solve_dp(int u, int fa) {
    dp[u][sz[u]] = 1;
    int tot = sz[u];
    for (auto c : scc_adj[u]) {
        if (c == fa) continue;
        solve_dp(c, u);
        memset(dp_next, 0, sizeof(dp_next));
        for (int su = tot; su >= 1; su--) {
            for (int sv = tree_sz[c]; sv >= 1; sv--) {
                //choose
                dp_next[su] += (mod - 2) * dp[c][sv] % mod * dp[u][su];
                dp_next[su] %= mod;
                dp_next[su + sv] += (dp[c][sv] * dp[u][su]) % mod * power_of_2[su * sv] % mod;
                dp_next[su + sv] %= mod;
            }
        }
        tot += tree_sz[c];
        for (int i = 1; i <= tot; i++) {
            dp[u][i] = dp_next[i];
        }
    }
    tree_sz[u] = tot;
}

long long quick(long long base, long long p) {
    if (p == 0) return 1;
    if (p == 1) return base;
    auto res = quick(base, p / 2);
    res = res * res % mod;
    if (p & 1) res = res * base % mod;
    return res;
}

void solve() {
    cin >> n >> m;
    int x, y;
    for (int i = 1; i <= m; i++) {
        cin >> x >> y;
        adj[x].push_back(y);
        adj[y].push_back(x);
    }

    tarjan(1, 1);

    // cout << scc_id << endl;

    rebuild();
    solve_dp(1, 1);

    long long ans = 0;
    for (int i = 1; i <= n; i++) {
        ans += dp[1][i];
        ans %= mod;
    }
    int tot = 0;
    for (int i = 1; i <= scc_id; i++) {
        tot += (sz[i] * (sz[i] - 1) / 2) - edge_cnt[i];
    }
    tot -= (scc_id - 1);

    if (tot >= 0) ans = ans * quick(2, tot) % mod;
    else ans = ans * quick(499122177, -tot) % mod;
    cout << ans << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    pre();
    solve();
    return 0;
}

```








