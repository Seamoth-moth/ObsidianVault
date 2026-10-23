

在树形dp 的时候，我们常常遇到频繁的子节点合并问题。
例如：

P2014 \[CTSC1997] 选课
P2015 二叉苹果树

**对于这类问题，直接暴力的复杂度通常是 O(N * Q ^ 2) 容易超时**
**第一种思路是转化为二叉树解决，繁琐且麻烦。**
**第二种思路是考虑子树的大小，每个节点的合并转化为一个背包问题，复杂度严格 O(n * q)**
**第三种思路是将树转化为 dfn 序，复杂度严格 O(n * q)**

**dp\[i]\[j] 表示 处理到第 i 个 dfn 序里选择 j 个点能够达到的值。（注意：是处理到！也就是说已经处理了 i - 1 个点）**

**状态转移方程为：对于每一种方案，\[i]\[j]，可以选择处理 i， 转移到 dp\[i+1]\[j + 1]**
**或者不处理 i，转移到 dp\[i+sz\[seq\[i]]]\[j]**

**处理到 i，j 时，如果 i，j 是合法方案，那么 i，j 的所有情况一定被讨论过了。否则，i， j 不合法，根据此来 continue 掉不合理的方案。**


**以下不是某一个具体题目的代码，只是拿来作为例子使用。**

**// dfn 序**

```cpp

// 1. 预处理 DFS 序
int seq[maxN], sz[maxN], val[maxN], cnt = 0;
void dfs_prep(int u, int fa, int w) {
    seq[++cnt] = u;
    sz[u] = 1;
    val[cnt] = w; // 边权赋给子节点
    for (int i = head[u]; i; i = nxt[i]) {
        if (to[i] != fa) {
            dfs_prep(to[i], u, weight[i]);
            sz[u] += sz[to[i]];
        }
    }
}

// 2. 线性 DP
// dp[i][j] 表示处理到 DFS 序第 i 个点（第 i 个点还有要处理），选了 j 个点的最大值
// 答案是 dp[n+1][m]
memset(dp, -0x3f, sizeof(dp));
dp[1][0] = 0; 

for (int i = 1; i <= n; ++i) {
    for (int j = 0; j <= q + 1; ++j) {
        if (dp[i][j] < 0) continue;

        // 选第 i 个点：转移到 i + 1
        if (j + 1 <= q + 1)
            dp[i + 1][j + 1] = max(dp[i + 1][j + 1], dp[i][j] + val[i]);

        // 不选第 i 个点：跳过子树，转移到 i + sz[seq[i]]
        int next_pos = i + sz[seq[i]];
        if (next_pos <= n + 1)
            dp[next_pos][j] = max(dp[next_pos][j], dp[i][j]);
    }
}
```



**// 树形背包 dp 上下界优化**


```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstring>

using namespace std;

const int maxN = 105;
int n, q;
int head[maxN], cur;
struct Edge { int to, nxt, w; } edge[maxN * 2];
int dp[maxN][maxN]; // dp[u][i] 表示以 u 为根的子树保留 i 条边的最大权值
int sz[maxN];       // sz[u] 表示以 u 为根的子树中“边的数量”

void add_edge(int u, int v, int w) {
    edge[++cur] = {v, head[u], w};
    head[u] = cur;
}

void dfs(int u, int fa) {
    // 初始化：保留 0 条边时权值为 0
    sz[u] = 0; 
    memset(dp[u], 0, sizeof(dp[u]));

    for (int i = head[u]; i; i = edge[i].nxt) {
        int v = edge[i].to;
        if (v == fa) continue;

        dfs(v, u);
        
        // 关键优化：限制循环上下界
        // j 表示当前 u 节点总共预留出的边数
        // k 表示分配给子树 v 的边数（包含连接 u-v 的那条边）
        for (int j = min(q, sz[u] + sz[v] + 1); j >= 0; --j) {
            for (int k = 1; k <= min(j, sz[v] + 1); ++k) {
                // dp[v][k-1] 表示在 v 子树内部选 k-1 条边
                // edge[i].w 是连接 u 和 v 的那条边的权值
                dp[u][j] = max(dp[u][j], dp[u][j - k] + dp[v][k - 1] + edge[i].w);
            }
        }
        sz[u] += (sz[v] + 1); // 更新 u 子树目前拥有的总边数
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin >> n >> q;
    for (int i = 1; i < n; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        add_edge(u, v, w);
        add_edge(v, u, w);
    }

    dfs(1, 0);

    cout << dp[1][q] << endl;
    return 0;
}


```


**为什么这段代码是 $O(N \cdot Q)$？**

1. **节点对合并理论**：在没有 $Q$ 限制时，两个大小分别为 $S_u$ 和 $S_v$ 的子树合并，复杂度是 $S_u \times S_v$。这等价于枚举 $u$ 子树中的所有点和 $v$ 子树中的所有点，将它们配对。
    
2. **LCA 原则**：每一对节点 $(a, b)$ 只会在它们的最近公共祖先（LCA）处进行一次合并。
    
3. **$Q$ 的截断效应**：由于循环上限被 `min(j, q)` 截断，超出 $Q$ 的部分不会被计算。在数学证明中，这种带限制的树上背包复杂度被严格证明为 $O(N \cdot Q)$。


**两种循环的次序是有所谓的！！**

```cpp
// 顺序 A：先枚举总容量，再枚举子树分配量
for (int j = m; j >= 0; j--) {
    for (int k = 0; k <= j; k++) {
        dp[u][j] = max(dp[u][j], dp[u][j-k] + dp[v][k]);
    }
}

// 顺序 B：先枚举子树分配量，再枚举总容量
for (int k = 0; k <= m; k++) {
    for (int j = m; j >= k; j--) {
        dp[u][j] = max(dp[u][j], dp[u][j-k] + dp[v][k]);
    }
}
```


树上背包在合并子树时，本质上是一个 **“分组背包”问题** 。 对于当前的 `neighbor` 子树，你有多种互斥的选择：“选 1 个”、“选 2 个”、“选 3 个”……你**只能从这些选项中挑一个**。

- **如果 `i` 在外层，`j` 在内层（你的代码）**： 这相当于把“选 1 个”和“选 2 个”当成了两件独立的物品。程序在 `i = 1` 时更新了 `dp[root]`，然后在 `i = 2` 时，它可能会拿刚才更新过的 `dp[root]` 再次进行转移。 **后果**：程序可能会在一个子树里同时“选了 1 个方案”又加上了“选了 2 个方案”，导致同一个子树里的节点被重复计算！
    
- **正确的“分组背包”写法**： 必须是 **`j`（背包容量）在外层倒序遍历，`i`（当前组内的不同物品）在内层遍历**。这保证了对于任意一个容量 `j`，我们在当前子树（这个分组）中最多只会选择一个 `i` 来更新它。

**必须先枚举容量，再枚举可以选择的 i** 

否则会出现比方说 3 的情况选了 1 ，然后又在更新过程中选了 2 的情况


**与二进制优化 背包 dp 构成对比**

| **特性**      | **树上背包（本质：分组背包）**   | **二进制拆分优化（本质：转化为 0-1 背包）**  |
| ----------- | ------------------- | --------------------------- |
| **选项间的关系**  | **互斥**（一棵子树只能选一种方案） | **独立且共存**（不同的包裹需要组合来凑出任意数量） |
| **期望的物理行为** | 打擂台选最优，**绝对不能**叠加   | 彼此组合，**必须允许**叠加             |
| **循环顺序**    | **先容量（倒序），再枚举组内选项** | **先枚举包裹，再容量（倒序）**           |
| **后果**      | 保证了同一组内的物品只能 选 1 个  | 保证了前一个包裹的状态能传递给后一个包裹        |






## 深刻视角：背包问题等同于处理笛卡尔积


这是一个非常深刻的代数视角。将背包问题（特别是合并两个子树的过程）等同于处理**笛卡尔积**，是因为动态规划的转移过程在本质上是对两个独立集合进行“全组合”并求最优值的过程。

我们可以从集合论和多项式两个维度来拆解这个等效性：

---

### 1. 集合论视角：状态空间的笛卡尔积

假设有两个子树 $A$ 和 $B$，它们的状态集合分别为：

- $S_A = \{ (i, val_{A,i}) \mid 0 \le i \le size_A \}$ （即：选 $i$ 个点，价值为 $val$）
    
- $S_B = \{ (j, val_{B,j}) \mid 0 \le j \le size_B \}$
    

当你合并这两个子树时，你实际上是在构建一个新的状态集合 $S_{new}$。

这个新集合的每一个元素，都是从 $S_A \times S_B$ 这个**笛卡尔积**中取出的一个元组 $((i, val_A), (j, val_B))$。

对于笛卡尔积中的每一对元素，你执行了以下操作：

1. **容量相加**：新容量为 $i + j$。
    
2. **价值相加**：新价值为 $val_A + val_B$。
    
3. **冲突处理**：如果多个元组产生了相同的容量 $k$，你通过 `max` 函数（算子）来保留最优的那一个。
    

这种“遍历所有可能的组合并聚合结果”的行为，正是笛卡尔积在动态规划中的具象化。

---

### 2. 多项式视角：卷积（Convolution）

在母函数（Generating Function）的框架下，背包问题等同于**多项式乘法**。

如果我们把子树 $A$ 的状态写成一个多项式：

$$P_A(x) = \sum val_{A,i} \cdot x^i$$

（注：这里的加法对应 `max`，乘法对应权值相加，即 $(\max, +)$ 卷积）。

合并子树 $A$ 和 $B$ 的过程，就是求这两个多项式的乘积 $P_A(x) \cdot P_B(x)$。

在计算多项式乘法时，每一项 $x^{i+j}$ 的系数是由 $A$ 的第 $i$ 项和 $B$ 的第 $j$ 项共同决定的。这种系数的组合方式，正是对项指标（容量）执行了**笛卡尔积式的枚举**。

---




## P2515 \[HAOI2010] 软件安装

### 题目描述

现在我们的手头有 $N$ 个软件，对于一个软件 $i$，它要占用 $W_i$ 的磁盘空间，它的价值为 $V_i$。我们希望从中选择一些软件安装到一台磁盘容量为 $M$ 计算机上，使得这些软件的价值尽可能大（即 $V_i$ 的和最大）。

但是现在有个问题：软件之间存在依赖关系，即软件 $i$ 只有在安装了软件 $j$（包括软件 $j$ 的直接或间接依赖）的情况下才能正确工作（软件 $i$ 依赖软件 $j$)。幸运的是，一个软件最多依赖另外一个软件。如果一个软件不能正常工作，那么它能够发挥的作用为 $0$。


我们现在知道了软件之间的依赖关系：软件 $i$ 依赖软件 $D_i$。现在请你设计出一种方案，安装价值尽量大的软件。一个软件只能被安装一次，如果一个软件没有依赖则 $D_i=0$，这时只要这个软件安装了，它就能正常工作。

### 输入格式

第 1 行：$N,M(0\leq N\leq 100, 0\leq M\leq 500)$

第 2 行：$W_1,W_2, ... W_i, ..., W_n (0\leq W_i\leq M)$

第 3 行：$V_1, V_2, ..., V_i, ..., V_n  (0\leq V_i\leq 1000)$

第 4 行：$D_1, D_2, ..., D_i, ..., D_n (0\leq D_i\leq N, D_i≠i)$

### 输出格式

一个整数，代表最大价值。

### 输入输出样例 #1

#### 输入 #1

```
3 10
5 5 6
2 3 4
0 1 1
```

#### 输出 #1

```
5
```



---

## 题解

tarjan 缩点不要忘，老生常谈不装唐


**两种做法。**

**第一种：dfs + 子树背包dp**
**缺点在于，控制子树边界来压缩背包 dp 复杂度的做法失效了，因为本题中，dp 的 第二个维度是占用的空间大小。那种优化方式仅仅对 背包 dp 的第二维度是孩子个数的时候生效**

**复杂度O(n * m^2)**

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <deque>

using namespace std;

const int maxN = 100;
const int maxM = 500;

int n, m;

int cost[maxN + 10];
int val[maxN + 10];
const int nega_INF = -1e9;

vector<int> adj[maxN + 10];

int counter = 0;
int low[maxN + 10];
int dfn[maxN + 10];
int inStack[maxN + 10];
int belong[maxN + 10];
deque<int> stack;
int scc = 0;

int tot_val[maxN + 10];
int tot_sz[maxN + 10];


void tarjan(int root) {
    counter++; dfn[root] = counter; low[root] = counter;
    inStack[root] = true; stack.push_back(root);

    for (auto child : adj[root]) {
        if (!dfn[child]) {
            tarjan(child);
            low[root] = min(low[root], low[child]);
        }
        else if (inStack[child]) {
            low[root] = min(low[root], dfn[child]);
        }
    }

    if (low[root] == dfn[root]) {
        scc++;
        int temp;
        while (true) {
            temp = stack.back(); stack.pop_back(); inStack[temp] = false;
            belong[temp] = scc;
            tot_sz[scc] += cost[temp];
            tot_val[scc] += val[temp];
            if (temp == root) break;
        }
    }
}

vector<int> new_adj[maxN + 10];
int dp[maxN + 10][maxM + 10];

void dfs(int root) {
    dp[root][0] = 0;
    for (int child : new_adj[root]) {
        dfs(child);
        for (int i = m; i >= 0; i--) {
            for (int j = 0; j <= i; j++) {
                dp[root][i] = max(dp[root][i], dp[root][i - j] + dp[child][j]);
            }
        }
    }

    for (int i = m; i >= 0; i--) {
        if (i >= tot_sz[root]) {
            dp[root][i] = dp[root][i - tot_sz[root]] + tot_val[root];
        }
        else {
            dp[root][i] = 0;
        }
    }
}

int in_degree[maxN + 10];



int main() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> cost[i];
    }
    for (int i = 1; i <= n; i++) {
        cin >> val[i];
    }
    int temp;
    for (int i = 1; i <= n; i++) {
        cin >> temp;
        adj[temp].push_back(i);
    }

    for (int i = 0; i <= n; i++) {
        if (!dfn[i]) tarjan(i);
    }

    for (int i = 0; i <= n; i++) {
        for (auto child : adj[i]) {
            if (belong[child] == belong[i]) continue;
            new_adj[belong[i]].push_back(belong[child]);
            in_degree[belong[child]]++;
        }
    }

    for (int i = 1; i <= scc; i++) {
        if (in_degree[i] == 0 && i != belong[0]) {
            new_adj[belong[0]].push_back(i);
        }
    }

    dfs(belong[0]);

    int ans = 0;

    for (int i = m; i >= 0; i--) {
        ans = max(ans, dp[belong[0]][i]);
    }
    cout << ans << endl;

    // for (int i = 0; i <= n; i++) {
    //     for (int j = 1; j <= m; j++) {
    //         cout << dp[i][j] << " ";
    //     }
    //     cout << endl;
    // }

    // cout << "here" << endl;
    return 0;
}

```



**注意不要忘记 cost 可能等于 0 的情况，循环上下限不要有遗漏。**




**做法二： dfn 序，严格 O(m* n)**

**从后向前遍历或者从前往后遍历都是可以的。关键在于，状态更新方程和数组的意义应该和更新顺序是一致的，从最基础，最小的情况开始遍历。**



```cpp


#include <vector>
#include <algorithm>
#include <iostream>
#include <deque>

using namespace std;

const int maxN = 100;
const int maxM = 500;

int n, m;

int cost[maxN + 10];
int val[maxN + 10];
const int nega_INF = -1e9;

vector<int> adj[maxN + 10];

int counter = 0;
int low[maxN + 10];
int dfn[maxN + 10];
int inStack[maxN + 10];
int belong[maxN + 10];
deque<int> stack;
int scc = 0;

int tot_val[maxN + 10];
int tot_sz[maxN + 10];


void tarjan(int root) {
    counter++; dfn[root] = counter; low[root] = counter;
    inStack[root] = true; stack.push_back(root);

    for (auto child : adj[root]) {
        if (!dfn[child]) {
            tarjan(child);
            low[root] = min(low[root], low[child]);
        }
        else if (inStack[child]) {
            low[root] = min(low[root], dfn[child]);
        }
    }

    if (low[root] == dfn[root]) {
        scc++;
        int temp;
        while (true) {
            temp = stack.back(); stack.pop_back(); inStack[temp] = false;
            belong[temp] = scc;
            tot_sz[scc] += cost[temp];
            tot_val[scc] += val[temp];
            if (temp == root) break;
        }
    }
}

vector<int> new_adj[maxN + 10];
int dp[maxN + 10][maxM + 10];
int in_degree[maxN + 10];
int sz[maxN + 10];
int re[maxN + 10];

int dfs(int root) {
    counter++;
    dfn[root] = counter; re[counter] = root;
    dp[counter][tot_sz[root]] = tot_val[root];
    int self = 0;
    for (auto child : new_adj[root]) {
        self += dfs(child);
    }
    self++;
    sz[root] = self;
    return self;
}


int main() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> cost[i];
    }
    for (int i = 1; i <= n; i++) {
        cin >> val[i];
    }
    int temp;
    for (int i = 1; i <= n; i++) {
        cin >> temp;
        adj[temp].push_back(i);
    }

    for (int i = 0; i <= n; i++) {
        if (!dfn[i]) tarjan(i);
    }

    for (int i = 0; i <= n; i++) {
        for (auto child : adj[i]) {
            if (belong[child] == belong[i]) continue;
            new_adj[belong[i]].push_back(belong[child]);
            in_degree[belong[child]]++;
        }
    }

    for (int i = 1; i <= scc; i++) {
        if (in_degree[i] == 0 && i != belong[0]) {
            new_adj[belong[0]].push_back(i);
        }
    }

    counter = 0;
    dfs(belong[0]);

    for (int df_number = counter; df_number > 0; df_number--) {
        for (int cap = m; cap >= 0; cap--) {
            if (cap >= tot_sz[re[df_number]]) {
                dp[df_number][cap] = max(dp[df_number][cap],
                    dp[df_number + 1][cap - tot_sz[re[df_number]]] + tot_val[re[df_number]]
                );
            }
            dp[df_number][cap] = max(dp[df_number][cap], dp[df_number + sz[re[df_number]]][cap]);
        }
    }


    int ans = 0;
    for (int i = m; i >= 0; i--) {
        ans = max(ans, dp[1][i]);
    }
    cout << ans << endl;

    // for (int i = 0; i <= n; i++) {
    //     for (int j = 1; j <= m; j++) {
    //         cout << dp[i][j] << " ";
    //     }
    //     cout << endl;
    // }

    // cout << "here" << endl;
    return 0;
}


```









## 问题：此类问题有没有必要初始化为 -1e9？


**以上例题中，不用。我们模拟的是一个背包问题，传统的背包问题中也并没有初始化为极小值。数组的第二位代表的是 容量 <= m 所能取得的最佳结果。**

**什么时候需要？**
**1、 我们需要区分不能选和选了但是结果为 0 的情况**
**2、权值可能有负的，初始化为 0 会影响结果的情况。**














