

**适用于边数极多，边权值有限，能够被维护的稠密图。 (比如节点数量级为 2e5 的完全图)**

具体地，我们用并查集维护当前的连通块。**模拟 Kruskal 的过程，我们每轮循环要对于每个连通块至多找出一条当前的权值最小边。当前边一定会出现在最小生成树当中。**

每次循环，合并联通块，连通块数量至少减半。循环次数 O(logN)



## 例题：QOJ 14549 造桥与砍树


首先意识到，原图是一个极大的连通图，一定存在最小生成树。
又因为最小生成树一定包含所有点，因此起点的位置是没有用的。

于是问题转化为：求原图的最小生成树的权值。

引入Borůvka 算法 

在 Borůvka 算法的每一轮中，我们的目标是：

> 对于某个点 $u$（假设它当前属于连通块 $C_u$），在指定的区间 $[L, R]$ 内找到一个点 $v$，使得 $a_v$ 尽量小，**且 $v$ 不能和 $u$ 在同一个连通块内（即 $C_v \neq C_u$）**。

- **如果只维护区间最小值（设为 $m_1$）：**
    
    如果 $m_1$ 的连通块刚好就是 $C_u$（即 $C_{m_1} == C_u$），这条边就是一条连通块内部的**无用环边**。此时我们就**不能**用 $m_1$。
    
- **那我们需要去找第 2 小的元素吗？**
    
    如果第 2 小的元素的连通块**依然**是 $C_u$，那还是不能用。难道我们要维护前 3 大、前 4 大？
    

**不需要！鸽巢原理（抽屉原理）告诉我们：**

对于查询点 $u$ 的连通块 $C_u$，只有两种可能：

1. 区间全局最小值 $m_1$ 的连通块 $C_{m_1} \neq C_u$ $\implies$ **直接用 $m_1$**。
    
2. 区间全局最小值 $m_1$ 的连通块 $C_{m_1} == C_u$ $\implies$ 既然 $m_1$ 和 $u$ 同块，那么**任何与 $m_1$ 不同块的点，也必然与 $u$ 不同块**！
    

因此，我们只需要在区间里额外记录一个 **“连通块与 $m_1$ 不同的最小值” $m_2$**：

- 当 $m_1$ 无法使用时（$C_{m_1} == C_u$），$m_2$ 的连通块 $C_{m_2}$ **一定满足 $C_{m_2} \neq C_u$**，所以 **$m_2$ 就是我们要找的最佳替代品**！

**因此我们构建一颗线段树，节点维护两个值：子节点最小权值，及其所属 id, 连通块，以及所有非当前连通块的次小值。**

**每轮循环，对于所有节点，查询其连通块编号 id， 然后，对于 t = k - val\[i], 用 lowerbound 寻找其下限位置 p， 查询可能存在的区间 \[1, p- 1] 与 \[p, n], 用答案更新连通块最优解。**

**然后合并。**
**当没有变化时，终止。**

总复杂度 O(n logN logN)


**几个实现细节：**
**1、边界情况繁多，注意特判。**
**2、每轮循环，每个连通块至多找一条边！**


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <set>
#include <map>

using namespace std;

const int maxN = 2e5;

struct Info {
    int val;
    int id;
    int fa;

    bool operator<(const Info& a) const {
        return val < a.val;
    }
    bool operator>(const Info& a) const {
        return val > a.val;
    }
};

vector<Info> input;
const int INF = 1e9;

struct SegTree {
    struct Node {
        Info min1;
        Info min2;
    };

    Node tree[maxN * 4 + 10];

    void merge(int p) {
        tree[p].min1 = { INF, -1, -1 };
        tree[p].min2 = { INF, -1, -1 };
        vector<Info> tmp;
        tmp.push_back(tree[p << 1].min1);
        tmp.push_back(tree[p << 1].min2);
        tmp.push_back(tree[p << 1 | 1].min1);
        tmp.push_back(tree[p << 1 | 1].min2);
        sort(tmp.begin(), tmp.end(), [&](Info& a, Info& b) {
            return a.val < b.val;
            });

        for (Info& t : tmp) {
            if (t.id == -1) continue;
            if (t.val < tree[p].min1.val) {
                if (t.fa != tree[p].min1.fa) {
                    tree[p].min2 = tree[p].min1;
                    tree[p].min1 = t;
                }
                else {
                    tree[p].min1 = t;
                }
            }
            else if (t.fa != tree[p].min1.fa && t.val < tree[p].min2.val) {
                tree[p].min2 = t;
            }
        }
    }

    void build(int l, int r, int p) {
        if (l == r) { tree[p].min1 = input[l - 1]; tree[p].min2 = { INF, -1, -1 };return; }
        int mid = (l + r) / 2;
        build(l, mid, p << 1);
        build(mid + 1, r, p << 1 | 1);
        merge(p);
    }

    Info query(int cl, int cr, int l, int r, int p, int fa) {
        if (l <= cl && cr <= r) {
            if (tree[p].min1.fa == fa) return tree[p].min2;
            return tree[p].min1;
        }
        int mid = (cl + cr) / 2;
        Info ans = { INF, -1, -1 };
        if (l <= mid) {
            Info res = query(cl, mid, l, r, p << 1, fa);
            if (res.val < ans.val) ans = res;
        }
        if (r > mid) {
            Info res = query(mid + 1, cr, l, r, p << 1 | 1, fa);
            if (res.val < ans.val) ans = res;
        }
        return ans;
    }
};

SegTree tree;

int n, k;
int val[maxN + 10];
int fa[maxN + 10];

void init() {
    for (int i = 1; i <= n; i++) fa[i] = i;
}
int find(int x) {
    return (fa[x] == x) ? x : fa[x] = find(fa[x]);
}
bool merge(int u, int v) {
    auto fu = find(u);
    auto fv = find(v);
    if (fu == fv) return false;
    fa[fu] = fv;
    return true;
}

void solve() {
    cin >> n >> k;
    init();
    for (int i = 1; i <= n; i++) { cin >> val[i]; val[i] %= k; }
    long long ans = 0;
    while (true) {
        input.clear();
        for (int i = 1; i <= n; i++) { input.push_back({ val[i], i, find(i) }); }
        sort(input.begin(), input.end());
        vector<pair<int, pair<int, int>>> best_edge(n + 1, { INF,{ -1, -1 } });
        tree.build(1, n, 1);

        for (int i = 1; i <= n; i++) {
            int fa = input[i - 1].fa;
            int t = k - input[i - 1].val;
            auto j = lower_bound(input.begin(), input.end(), Info{ t, -1, -1 });
            Info ans = { INF, -1, -1 };
            if (j != input.begin()) {
                auto res = tree.query(1, n, 1, j - input.begin(), 1, input[i - 1].fa);
                if (res.val != INF && (input[i - 1].val + res.val) % k < ans.val) {
                    res.val = (input[i - 1].val + res.val) % k;
                    ans = res;
                }
            }
            if (j != input.end()) {
                auto res = tree.query(1, n, j - input.begin() + 1, n, 1, input[i - 1].fa);
                if (res.val != INF && (input[i - 1].val + res.val) % k < ans.val) {
                    res.val = (input[i - 1].val + res.val) % k;
                    ans = res;
                }
            }
            if (ans.val != INF) {
                if (ans.val < best_edge[fa].first) {
                    best_edge[fa] = { ans.val,{ input[i - 1].id, ans.id } };
                }
            }
        }

        bool changed = false;
        for (int i = 1; i <= n; i++) {
            if (best_edge[i].first != INF) {
                if (merge(best_edge[i].second.first, best_edge[i].second.second)) {
                    ans += best_edge[i].first;
                    changed = true;
                }
            }
        }
        if (!changed) break;
    }
    cout << ans << endl;
}

int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int t;
    cin >> t;
    for (int i = 0; i < t; i++) {
        solve();
    }
    return 0;
}


```






















