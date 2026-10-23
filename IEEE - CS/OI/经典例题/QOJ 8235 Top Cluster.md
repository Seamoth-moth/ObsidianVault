

![[Pasted image 20260808175512.png]]






## 题解：


#### 1. 题目大意

给定一棵 $N$ 个节点的带权树，节点编号为 $1 \sim N$，每个节点上的权值 $w_i \in [0, 10^9]$ **互不相同**。

有 $Q$ 次独立询问，每次给定点 $x$ 和距离 $k$，要求计算：

$$\text{mex} \left( \big\{ w_u \;\big\vert{}\; \text{dist}(u, x) \le k \big\} \right)$$

#### 2. 核心考点与转化思路

本题是一道将 **$\text{mex}$ 数值性质**、**树上点集直径性质** 以及 **线段树二分** 完美结合的高维维护题。


##### 核心观察 1：$\text{mex}$ 转化为“寻找第一个超出距离的点”

- 设整棵树中**未出现的最小非负整数**为 $M$。由于树上只有 $N$ 个节点，由抽屉原理知 $M \le N$。
    
- 因为所有点权 $w_i$ 互不相同，每个 $v \in [0, M-1]$ 都唯一对应树上的节点 $P_v$。
    
- **等价转化**：对于查询 $(x, k)$，求解 $\text{mex}$ 相当于求解 **最小的 $v \in [0, M-1]$，使得 $\text{dist}(P_v, x) > k$**。
    
    - 若在 $[0, M-1]$ 中所有 $v$ 均满足 $\text{dist}(P_v, x) \le k$，则答案为 $M$。
        

##### 核心观察 2：树上点集的“极值归约”（直径性质）

对于树上的任意点集 $S$，设其直径的两个端点为 $(A, B)$。
对于树上的任意节点 $x$，点集 $S$ 中离 $x$ 最远的点**必然是 $A$ 或 $B$ 之一**：

$$\max_{u \in S} \text{dist}(x, u) = \max \Big( \text{dist}(x, A),\, \text{dist}(x, B) \Big)$$

> **推论**：若 $\max(\text{dist}(x, A), \text{dist}(x, B)) \le k$，则点集 $S$ 中**所有节点**到 $x$ 的距离都 $\le k$。


#### 3. 算法模块拆解

##### 模块一：欧拉序 + ST 表实现 $O(1)$ LCA

1. **建立欧拉序**：长度为 $2N - 1$，记录首次访问与回溯位置 `dfn_list`，记录节点 $u$ 的首次出现位置 `first[u]`。
    
2. **ST 表维护**：定义 `st[i][j]` 维护欧拉序区间 $[i, i + 2^j - 1]$ 内 **`first` 值最小** 的节点。
    
    - $\text{LCA}(u, v)$ 即为区间 $[\min(\text{first}[u], \text{first}[v]),\, \max(\text{first}[u], \text{first}[v])]$ 内拥有最小 `first` 值的节点。
        
3. **距离计算**：
    
    $$\text{dist}(u, v) = \text{depth}[u] + \text{depth}[v] - 2 \cdot \text{depth}[\text{LCA}(u, v)]$$
    

##### 模块二：线段树维护区间直径

对值域序列 $v \in [1, M]$（对应权值 $0 \sim M-1$）建树：

- **叶节点 `[v]`**：保存节点 $P_{v-1}$，直径端点均为该节点本身，直径长度为 $0$。
    
- **PushUp 合并**：合并左右子节点 $S_1(A_1, B_1)$ 与 $S_2(A_2, B_2)$ 时，新的直径端点必然诞生于 $\{A_1, B_1, A_2, B_2\}$ 这 $4$ 个点构成的 $\binom{4}{2} = 6$ 对组合之中。计算 $6$ 次距离，取最大的一对作为父节点的直径端点。
    

##### 模块三：线段树二分查询

对于查询 $(x, k)$，在 $[1, M]$ 范围做线段树二分：

1. **一刀切剪枝**：计算当前节点 $p$ 的直径端点到 $x$ 的最大距离 $d_{\max} = \max(\text{dist}(x, A), \text{dist}(x, B))$。
    
    - 若 $d_{\max} \le k$，说明当前区间内所有点到 $x$ 的距离均 $\le k$，无解，直接返回 `-1`。
        
2. **到达叶节点**：若 $l == r$ 且通过了剪枝，说明该点距离 $> k$，直接返回下标 $l$。
    
3. **贪心优先搜左子树**：
    
    - `int left_ans = query(p << 1, l, mid, x, k);`
        
    - 若 `left_ans != -1`，说明较小的值域内已找到满足条件的 $v$，直接返回 `left_ans`。
        
    - 否则返回右子树递归结果 `query(p << 1 | 1, mid + 1, r, x, k)`。






## Code：



注意一些实现上容易采坑的点

- **ST 表空间与上界**：
    - 欧拉序总长 `dfn` 为 $2N - 1$，ST 表数组第一维必须开到 `MAXN * 2`。
    - 建表循环上界必须是 `dfn`，不能写成 $N$。
        
- **LCA 维护逻辑**：
    - 若用 `first` 维护 ST 表，表内直接存储 `first[dfn_list[i]]` 即可，合并用 `std::min`；查询时再通过 `dfn_list[min_first]` 映射回 LCA 节点。
        
- **数据类型溢出**：
    - 边权 $l_i \le 10^9$，树上深度可能突破 $2^{31}-1$。`depth` 数组、`k` 变量以及 `distance()` 函数的返回值必须使用 **`long long`**。
        
- **无解特判**：
    - 当线段树查询返回 `-1` 时，代表 $[0, M-1]$ 全部点都在 $k$ 距离以内，此时输出的 $\text{mex}$ 值为 **$M$（未在全树出现的最小非负整数）**。
      （注意我们二分查找的是第一个溢出的数）




```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;


int n, q;
const int maxN = 5e5;

int log_2[maxN * 2 + 10];

void pre() {
    log_2[0] = 0;
    log_2[1] = 0;
    for (int i = 1; i; i++) {
        int val = (1 << (i - 1));
        for (int j = (1 << (i - 1)); j <= min((1 << i) - 1, maxN * 2); j++) {
            log_2[j] = i - 1;
        }
        if ((1 << i) - 1 > maxN * 2) break;
    }
}

int weight[maxN + 10];
int weight_to_node_id[maxN + 10];
int head[maxN + 10];
int to[maxN * 2 + 10];
int nxt[maxN * 2 + 10];
long long length[maxN * 2 + 10];
int cur = 0;

void addEdge(int u, int v, long long l) {
    cur++; to[cur] = v; length[cur] = l; nxt[cur] = head[u]; head[u] = cur;
    cur++; to[cur] = u; length[cur] = l; nxt[cur] = head[v]; head[v] = cur;
}

const int root = 0;
int dfn = 0;
int first[maxN + 10];
int dfn_list[maxN * 2 + 10];
long long depth[maxN + 10];

void dfs(int u, int fa, long long d) {
    dfn++;
    depth[u] = depth[fa] + d;
    dfn_list[dfn] = u;
    first[u] = dfn;
    for (int i = head[u]; i; i = nxt[i]) {
        if (to[i] == fa) continue;
        dfs(to[i], u, length[i]);
        dfn++;
        dfn_list[dfn] = u;
    }
}

int st_table[maxN * 2 + 10][20];

void build_table() {
    for (int i = 1; i <= dfn; i++) {
        st_table[i][0] = first[dfn_list[i]];
    }

    for (int depth = 1; (1 << depth) <= dfn; depth++) {
        int length = (1 << depth);
        for (int start = 1; start + length - 1 <= dfn; start++) {
            st_table[start][depth] = min(st_table[start][depth - 1], st_table[start + length / 2][depth - 1]);
        }
    }
}

long long distance(int u, int v) {
    int l = min(first[u], first[v]);
    int r = max(first[u], first[v]);
    int length = r - l + 1;
    auto d = log_2[length];
    auto lca = min(st_table[l][d], st_table[r - (1 << d) + 1][d]);

    return depth[u] + depth[v] - 2 * depth[dfn_list[lca]];
}


struct Node {
    int point1;
    int point2;
    long long d;
};


int maxTree_n = 0;

Node tree[maxN * 4 + 10];

void buildTree(int l, int r, int p) {
    if (l == r) {
        tree[p].point1 = weight_to_node_id[l - 1];
        tree[p].point2 = weight_to_node_id[l - 1];
        tree[p].d = 0;
        return;
    }

    int mid = (l + r) / 2;
    buildTree(l, mid, p << 1);
    buildTree(mid + 1, r, p << 1 | 1);

    vector<Node> input;
    auto [a1, b1, d1] = tree[p << 1];
    auto [a2, b2, d2] = tree[p << 1 | 1];
    input.push_back(tree[p << 1]);
    input.push_back(tree[p << 1 | 1]);
    input.push_back({ a1, a2, distance(a1, a2) });
    input.push_back({ a1, b2, distance(a1, b2) });
    input.push_back({ b1, a2, distance(b1, a2) });
    input.push_back({ b1, b2, distance(b1, b2) });

    sort(input.begin(), input.end(), [&](const auto& a, const auto& b) {
        return a.d > b.d;
        });

    tree[p] = input[0];
}

int query(long long k, int p, int l, int r, int x) {
    auto d1 = distance(tree[p].point1, x);
    auto d2 = distance(tree[p].point2, x);

    // cout << "?????" << tree[p].point1 << ' ' << tree[p].point2 << " " << tree[p].d << endl;

    if (d1 <= k && d2 <= k) {
        return -1;
    }

    if (l == r) {
        return l;
    }
    int mid = (l + r) / 2;
    auto i = query(k, p << 1, l, mid, x);
    if (i != -1) return i;
    return query(k, p << 1 | 1, mid + 1, r, x);
}

void solve() {
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        cin >> weight[i];
        if (weight[i] <= maxN) weight_to_node_id[weight[i]] = i;
    }

    for (int i = 0; i >= 0; i++) {
        if (!weight_to_node_id[i]) {
            maxTree_n = i;
            break;
        }
    }


    int u, v, l;
    for (int i = 1; i <= n - 1; i++) {
        cin >> u >> v >> l;
        addEdge(u, v, l);
    }
    dfs(1, 1, 0);
    // cout << 1 << endl;

    build_table();
    buildTree(1, maxTree_n, 1);

    long long x, k;
    for (int i = 1;i <= q; i++) {
        cin >> x >> k;
        if (maxTree_n == 0) {
            cout << 0 << endl;
        }
        else {
            auto i = query(k, 1, 1, maxTree_n, x);
            if (i == -1) {
                cout << maxTree_n << endl;
            }
            else {
                cout << i - 1 << endl;
            }
        }
    }
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    pre();
    // for (int i = 0; i <= 16; i++) {
    //     cout << log_2[i] << ' ';
    // }
    // cout << endl;

    solve();
    return 0;
}


```





