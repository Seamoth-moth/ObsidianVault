
**tarjan 算法是一系列算法，其核心思路在于，通过一次简单的dfs 遍历和维护一个栈，依据一个节点能不能跳跃到自己的父节点，来对图的性质进行一些操作**

**最优秀的算法之一，是根据 Tarjan 算法的思想求图的强连通分量，从而将有向有环图缩点，变为有向无环图，进而通过拓扑排序进行处理**




## Gemini 说

**Tarjan 算法**是由 Robert Tarjan 在 1972 年提出的一种基于**深度优先搜索 (DFS)** 的经典图论算法。它最著名的应用是用于在有向图中寻找**强连通分量 (Strongly Connected Components, SCC)**，其效率极高，时间复杂度为线性的 O(V+E)（其中 V 为顶点数，E 为边数）。



### 1. 核心概念：两个关键数组

Tarjan 算法的核心在于给图中的每个节点打上两个“烙印”：

- **`dfn[u]` (Discovery Time)**：节点 $u$ 被 DFS 搜索到的**次序编号**（即时间戳）。一旦赋值，不再改变。
- **`low[u]` (Low Link Value)**：从节点 $u$ 出发，经过 DFS 树上的子树节点，以及一条**回溯边**，能够到达的次序编号最小的祖先节点的 `dfn` 值。

**（这里的一条回溯边，体现在回溯到已经在栈中的父节点的时候，用 dfn\[v] 而不是 low\[v] 更新）**


---

### 2. 算法流程

算法通过维护一个**栈 (Stack)** 来记录当前搜索路径上的节点：

1. **初始化**：对每个未访问的节点启动 DFS。
2. **入栈**：访问节点 $u$ 时，将 $u$ 的 `dfn` 和 `low` 都初始化为当前时间戳，并将其压入栈中，标记 $u$ 在栈内。
3. **递归遍历**：遍历 $u$ 的所有邻接点 $v$：
    - **如果 $v$ 未访问过**：递归访问 $v$。回溯时，更新 `low[u] = min(low[u], low[v])`。
    - **如果 $v$ 在栈中**：说明发现了一条指向祖先的反向边，更新 `low[u] = min(low[u], dfn[v])`。

4. **判定 SCC**：当遍历完 $u$ 的所有边后，如果发现 `dfn[u] == low[u]`，则说明 $u$ 是一个强连通分量的“根”。
    - 此时，将栈中 $u$ 及其上方的所有节点弹出，这些节点共同组成一个 **SCC**。

**（此处可以理解为，u 无论如何都无法抵达自己 dfn 序更小的父节点，说明 u 是一个强连通分量的起点，这个强连通分量所包括的点，是栈中所有未被弹出的点直到 u。）**

---

### 3. 为什么要用 Tarjan？（优势与应用）

Tarjan 算法之所以在算法竞赛和工程中备受青睐，是因为它能在**一次 DFS 过程中**完成所有任务：

- **寻找强连通分量 (SCC)**：将复杂的有向图缩点（缩点后会变成一个有向无环图 DAG），常用于处理类似“糖果”题中的环路逻辑判断。
    
- **寻找割点与桥**：在无向图中，Tarjan 算法稍作修改即可找到删除后会导致图不连通的点（割点）或边（桥）。
    
- **双连通分量**：用于分析无向图的结构稳定性。
    
- **2-SAT 问题**：通过 SCC 判断布尔方程组是否有解。


### 问题：为什么只允许一条回溯边？


**在寻找强连通分量的问题中，用 dfn\[v] 还是 low\[v] 其实是无关紧要的，因为无论用哪一种写法，所有不是根的节点依然不是根，所有是根的节点依然是根。**

**但是，Tarjan 算法不止应用在寻找强连通分量。在处理图的割集以及更复杂问题的时候，只允许一次回溯给算法带来了简洁优美的特性。**



### Talk is cheap, show me your code!


```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>

using namespace std;

const int MAXN = 100005; // 最大节点数
vector<int> adj[MAXN];    // 邻接表存图
int dfn[MAXN], low[MAXN]; // dfn: 访问次序, low: 能回溯到的最小dfn
bool inStack[MAXN];       // 标记节点是否在栈中
stack<int> s;
int timer = 0;            // 时间戳计数器
int sccCount = 0;         // 强连通分量个数
int belong[MAXN];         // 记录每个点属于哪个 SCC

/**
 * Tarjan DFS 过程
 */
void tarjan(int u) {
    // 1. 初始化 dfn 和 low
    dfn[u] = low[u] = ++timer;
    s.push(u);
    inStack[u] = true;

    // 2. 遍历邻接点
    for (int v : adj[u]) {
        if (!dfn[v]) { 
            // 情况 A: v 未被访问过（树枝边）
            tarjan(v);
            // 回溯时更新 low[u]，子树能跳多高，我也能跳多高
            low[u] = min(low[u], low[v]);
        } 
        else if (inStack[v]) {
            // 情况 B: v 在栈中（后向边）
            // 此时只能用 dfn[v] 更新，表示“我发现了一条直接跳回祖先 v 的路”
            low[u] = min(low[u], dfn[v]);
        }
    }

    // 3. 判定 SCC 的根
    if (low[u] == dfn[u]) {
        sccCount++;
        while (true) {
            int node = s.top();
            s.pop();
            inStack[node] = false;
            belong[node] = sccCount; // 缩点：标记所属 SCC
            if (node == u) break;
        }
    }
}

int main() {
    int n, m;
    cin >> n >> m; // 点数和边数

    for (int i = 0; i < m; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
    }

    // 处理森林情况（图可能不连通）
    for (int i = 1; i <= n; i++) {
        if (!dfn[i]) tarjan(i);
    }

    // 输出结果
    cout << "找到的强连通分量总数: " << sccCount << endl;
    for (int i = 1; i <= n; i++) {
        cout << "节点 " << i << " 属于 SCC #" << belong[i] << endl;
    }

    return 0;
}

```





## 例题：P3275 \[SCOI2011] 糖果


**细节注意：**
**1、建立超级源点0，以该源点作为起点进行 Tarjan， 同时该源点本身自己是一个 SCC，建立边长为1的边，保证每一个小朋友都能分到糖果。**
**2、如果需要常数优化，可以加入 SCC 之间的边数去重**
**3、快速读入很有用。**


```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <deque>

using namespace std;

int n, k;
const int maxN = 1e5;
const int maxK = 1e5;

int head[maxN + 10];
int to[maxK * 2 + maxN + 10];
int next_edge[maxK * 2 + maxN + 10];
int weights[maxK * 2 + maxN + 10];
int cur = 0;

void addEdge(int start, int end, int weight) {
    cur++;
    next_edge[cur] = head[start];
    head[start] = cur;
    to[cur] = end;
    weights[cur] = weight;
}

bool inStack[maxN + 10];
int belong[maxN + 10];
int low[maxN + 10];
int dfn[maxN + 10];
int step = 0;
vector<int> stack;
int scc_size[maxN + 10];
int cur_SSC = 0;

void tarjan(int u) {
    step++;
    low[u] = step;
    dfn[u] = step;
    inStack[u] = true;
    stack.push_back(u);
    for (int i = head[u]; i; i = next_edge[i]) {
        if (!dfn[to[i]]) {
            tarjan(to[i]);
            low[u] = min(low[u], low[to[i]]);
        }
        else if (inStack[to[i]]) {
            low[u] = min(dfn[to[i]], low[u]);
        }
    }

    if (low[u] == dfn[u]) {
        cur_SSC++;
        while (stack.back() != u) {
            inStack[stack.back()] = false;
            belong[stack.back()] = cur_SSC;
            stack.pop_back();
            scc_size[cur_SSC]++;
        }
        stack.pop_back();
        inStack[u] = false;
        scc_size[cur_SSC]++;
        belong[u] = cur_SSC;
    }
}

int scc_head[maxN + 10];
int in_degree[maxN + 10];
int scc_to[maxK * 2 + maxN + 10];
int scc_next_edge[maxK * 2 + maxN + 10];
int scc_weights[maxK * 2 + maxN + 10];
int scc_cur = 0;

int rebuild() {
    for (int i = 0; i <= n; i++) {
        for (int j = head[i]; j; j = next_edge[j]) {
            if (belong[i] == belong[to[j]]) {
                if (weights[j]) return -1;
                continue;
            }
            scc_cur++;
            scc_next_edge[scc_cur] = scc_head[belong[i]];
            scc_head[belong[i]] = scc_cur;
            in_degree[belong[to[j]]]++;
            scc_to[scc_cur] = belong[to[j]];
            scc_weights[scc_cur] = weights[j];
        }
    }

    return 1;
}

int min_distance[maxN + 10];

long long solve() {
    long long ans = 0;
    deque<int> dq;
    for (int i = 1; i <= cur_SSC; i++) {
        if (in_degree[i] == 0) {
            dq.push_back(i);
            min_distance[i] = 0;
        }
    }
    int temp;
    while (!dq.empty()) {
        temp = dq.front();
        dq.pop_front();
        for (int i = scc_head[temp]; i; i = scc_next_edge[i]) {
            in_degree[scc_to[i]]--;
            min_distance[scc_to[i]] = max(min_distance[scc_to[i]], scc_weights[i] + min_distance[temp]);
            if (!in_degree[scc_to[i]]) {
                dq.push_back(scc_to[i]);
            }
        }
    }

    for (int i = 1; i < cur_SSC; i++) {
        ans += min_distance[i] * scc_size[i];
    }

    return ans;
}



int main() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++) {
        addEdge(0, i, 1);
    }

    int flag, start, end;
    for (int i = 0; i < k; i++) {
        cin >> flag >> start >> end;
        if (flag == 1) {
            addEdge(start, end, 0);
            addEdge(end, start, 0);
        }
        else if (flag == 2) {
            addEdge(start, end, 1);
        }
        else if (flag == 3) {
            addEdge(end, start, 0);
        }
        else if (flag == 4) {
            addEdge(end, start, 1);
        }
        else {
            addEdge(start, end, 0);
        }
    }

    tarjan(0);
    int temp = rebuild();
    if (temp < 0) {
        cout << -1 << endl;
        return 0;
    }
    cout << solve() << endl;
    return 0;
}


```






## In Stack？


| **分量类型**  | **图类型** | **必须 inStack？** | **根本原因**                                          |
| --------- | ------- | --------------- | ------------------------------------------------- |
| **SCC**   | 有向图     | **是**           | 存在跨越边。若不加 `inStack`，`low` 会被已经出栈的、属于其他 SCC 的节点更新。 |
| **v-BCC** | 无向图     | **否**           | 无跨越边。且节点可属于多个 v-BCC（割点性质），`inStack` 反而会干扰逻辑。      |
| **e-BCC** | 无向图     | **否**           | 无跨越边。任何回边指向的节点都在“当前路径”上。                          |

**例：求BCC**


```cpp
void tarjan(int root, int fa) {
    counter++; dfn[root] = counter; low[root] = counter;
    dq.push_back(root);
    for (Edge e : input[root]) {
        if (e.end == fa) continue;
        if (!dfn[e.end]) {
            tarjan(e.end, root);
            low[root] = min(low[root], low[e.end]);
            if (low[e.end] >= dfn[root]) {
                scc++;
                int temp;
                int count = 0;
                while (true) {
                    temp = dq.back(); dq.pop_back();
                    tree[temp].push_back({ temp, scc });
                    tree[scc].push_back({ scc, temp });
                    count++;
                    if (temp == e.end) break;
                }
                count++;
                tree[root].push_back({ root, scc });
                tree[scc].push_back({ scc, root });
                value[scc] = count;
            }
        }
        else {
            low[root] = min(low[root], dfn[e.end]);
        }
    }
}
```


**注意：**
**在点双连通分量的 Tarjan 算法中，栈中的根节点 $u$ 和子节点 $v$ 并不总是相邻的。**

**反例: 1-2 2-3 3-1 2-4 4-5 5-2 从1开始**
**某一时刻的栈： 1 2 3 4 5 回溯 5 4 2**

**判定条件不能改成 low\[e.end] >= dfn\[e.end]，这样会变成求边双联通分量。**
**反例：叶子。（这也告诉我们边双和点双尽管相似，但是并不总是等价的）**

**也可以用边入栈的做法。**
**更为鲁棒，在求割点的时候不需要特判根节点。**

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>

using namespace std;

struct Edge {
    int u, v;
};

const int MAXN = 10005;
vector<int> adj[MAXN];
int dfn[MAXN], low[MAXN], timer;
stack<Edge> st;
vector<vector<Edge>> bccs; // 存储所有的点双（边集形式）

void findBCC(int u, int fa) {
    dfn[u] = low[u] = ++timer;
    
    for (int v : adj[u]) {
        if (v == fa) continue;
        
        // 只要不是回跳父节点的边，都入栈
        if (dfn[v] < dfn[u]) {
            st.push({u, v});
        }
        
        if (!dfn[v]) { // 树边
            findBCC(v, u);
            low[u] = min(low[u], low[v]);
            
            // 判定点双分量的临界点
            if (low[v] >= dfn[u]) {
                vector<Edge> currentBCC;
                while (true) {
                    Edge e = st.top();
                    st.pop();
                    currentBCC.push_back(e);
                    if (e.u == u && e.v == v) break;
                }
                bccs.push_back(currentBCC);
            }
        } else { // 反向边
            low[u] = min(low[u], dfn[v]);
        }
    }
}
```




**摘自 P4630 铁人两项**


**点双连通分量本质上是对边的划分。每一条边都必须且只能属于一个点双。**
**边双连通分量本质上是对点的划分。在无向图中，每一个点有且仅有一个所属的边双连通分量（e-BCC）**


| **特性**   | **点双连通分量 (v-BCC)** | **边双连通分量 (e-BCC)**                          |
| -------- | ------------------ | ------------------------------------------- |
| **容错对象** | 删掉一个**点**后仍连通      | 删掉一条**边**后仍连通                               |
| **禁忌结构** | 不允许有**割点**         | 不允许有**桥**                                   |
| **元素关系** | 是对**边**的划分         | 是对**点**的划分                                  |
| **重合性**  | 同一个点可以属于多个 v-BCC   | 每个点只能属于一个 e-BCC                             |
| **包含关系** | 点双**不一定**是边双       | 边双**一定**是点双（除孤立点外）<br>**（确切来说，边双一定多个点双的并）** |










