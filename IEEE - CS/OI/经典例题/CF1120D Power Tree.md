
## 题目描述

给定一棵有 $n$ 个顶点的有根树，树的根为顶点 $1$。每个顶点都有一个非负的价格。树的叶子是指度为 $1$ 且不是根的顶点。

Arkady 和 Vasily 在树上玩一个奇怪的游戏。游戏分为三个阶段。第一阶段，Arkady 购买树上的一些非空顶点集合。第二阶段，Vasily 给所有叶子节点赋一些整数。第三阶段，Arkady 可以进行若干次（也可以不进行）如下操作：选择他在第一阶段购买的某个顶点 $v$ 和某个整数 $x$，然后将 $x$ 加到 $v$ 的子树中所有叶子的整数上。整数 $x$ 可以是正数、负数或零。

如果一条从叶子 $a$ 到根的简单路径经过顶点 $b$，则称叶子 $a$ 在顶点 $b$ 的子树中。

Arkady 的目标是让所有叶子上的整数都变为零。无论 Vasily 在第二阶段如何赋值，Arkady 都要保证自己能够达成目标。请你求出 Arkady 在第一阶段至少需要支付的总费用 $s$，以及有多少个顶点属于至少一个最优集合（即总费用为 $s$ 的集合），使得 Arkady 购买这些顶点后能够保证胜利。

请你输出所有属于至少一个最优集合的顶点编号。

## 输入格式

第一行包含一个整数 $n$（$2 \le n \le 200\,000$），表示树的顶点数。

第二行包含 $n$ 个整数 $c_1, c_2, \ldots, c_n$（$0 \le c_i \le 10^9$），其中 $c_i$ 表示第 $i$ 个顶点的价格。

接下来的 $n-1$ 行，每行包含两个整数 $a$ 和 $b$（$1 \le a, b \le n$），表示树上的一条边。

## 输出格式

第一行输出两个整数：Arkady 至少需要支付的最小总费用 $s$，以及属于至少一个最优集合的顶点个数 $k$。

第二行输出 $k$ 个不同的整数，按升序排列，表示属于至少一个最优集合的顶点编号。

## 输入输出样例 #1

### 输入 #1

```
5
5 1 3 2 1
1 2
2 3
2 4
1 5

```

### 输出 #1

```
4 3
2 4 5 

```

## 输入输出样例 #2

### 输入 #2

```
3
1 1 1
1 2
1 3

```

### 输出 #2

```
2 3
1 2 3 

```

## 说明/提示

在第二个样例中，所有包含两个顶点的集合都是最优的。因此，每个顶点都至少属于一个最优集合。

由 ChatGPT 4.1 翻译






## 题解


### **解法一：转化为最小生成树**


**几个要点：**
**第一：记得保留原本的节点输出。**
**第二：差分的时候左边要减1，可以证明这是充要条件。**
**第三：处理权值相同的边的时候需要特判**


```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>

using namespace std;

const int maxN = 2e5;

int price[maxN + 10];

int head[maxN + 10];
int next_edge[maxN * 2 + 10];
int to[maxN * 2 + 10];
int cur = 0;

void addEdge(int u, int v) {
    cur++; next_edge[cur] = head[u]; head[u] = cur; to[cur] = v;
    cur++; next_edge[cur] = head[v]; head[v] = cur; to[cur] = u;
}

int n;
int ldfn[maxN + 10];
int rdfn[maxN + 10];
int father[maxN + 10];
int counter = 0;


void dfs(int root, int fa) {
    bool isLeaf = true;
    int left = 1e9;
    int right = -1e9;
    father[root] = fa;
    for (int i = head[root]; i; i = next_edge[i]) {
        if (to[i] == fa) continue;
        dfs(to[i], root);
        isLeaf = false;
        left = min(left, ldfn[to[i]]);
        right = max(right, rdfn[to[i]]);
    }
    if (isLeaf) {
        counter++;
        ldfn[root] = counter;
        rdfn[root] = counter;
        return;
    }
    ldfn[root] = left;
    rdfn[root] = right;
}


int parent[maxN + 10];

int find(int x) {
    if (parent[x] == x) return x;
    parent[x] = find(parent[x]);
    return parent[x];
}

void merge(int u, int v) {
    u = find(u);
    v = find(v);
    if (u == v) return;
    parent[u] = v;
}

struct Edge {
    int start;
    int end;
    int weight;
    int origin;
};


int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> price[i];
    }
    int start, end;
    for (int i = 1; i <= n - 1; i++) {
        cin >> start >> end;
        addEdge(start, end);
    }

    dfs(1, 0);
    for (int i = 0; i < maxN + 10; i++) {
        parent[i] = i;
    }

    vector<Edge> pq;
    for (int i = 1; i <= n; i++) {
        pq.push_back({ ldfn[i] - 1, rdfn[i], price[i], i });
    }

    long long ans = 0;
    vector<int> result;
    Edge temp;
    int u, v;
    sort(pq.begin(), pq.end(), [&](Edge& a, Edge& b) {
        return a.weight < b.weight;
        });

    for (int i = 0; i < pq.size();) {
        int j = i;
        // 1. 先观察这一组权值相同的边
        while (j < pq.size() && pq[j].weight == pq[i].weight) {
            if (find(pq[j].start) != find(pq[j].end)) {
                // 只要当前两个端点不连通，它就是可选方案
                result.push_back(pq[j].origin);
            }
            j++;
        }
        // 2. 真正执行合并和代价累计
        j = i;
        while (j < pq.size() && pq[j].weight == pq[i].weight) {
            int u = find(pq[j].start), v = find(pq[j].end);
            if (u != v) {
                merge(u, v);
                ans += pq[j].weight;
            }
            j++;
        }
        i = j;
    }


    sort(result.begin(), result.end());
    cout << ans << " " << result.size() << endl;
    for (int i = 0; i < result.size(); i++) {
        cout << result[i] << " ";
    }
    cout << endl;
    return 0;
}
```









### **解法2：树形dp**

**by seamoth & gemini**

**第一反应是这个，但是并不好解。**
**主要原因在于情况多且杂，如何判断很考验人的功底。**

**核心在于子树有哪些选择情况，如果子树有多个最大值，那么一定可以任选其一。**
**如果没有的话，要考察父节点是否可以选取，以及父节点是否能够涵盖子节点**


```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>

using namespace std;

const int maxN = 2e5;

int price[maxN + 10];

int head[maxN + 10];
int next_edge[maxN * 2 + 10];
int to[maxN * 2 + 10];
int cur = 0;

void addEdge(int u, int v) {
    cur++; next_edge[cur] = head[u]; head[u] = cur; to[cur] = v;
    cur++; next_edge[cur] = head[v]; head[v] = cur; to[cur] = u;
}

int n;

int father[maxN + 10];

struct Node {
    int value;
    int cnt = 1;
};

Node tree[maxN + 10];
vector<int> outputs[maxN + 10];
int child_max[maxN + 10];
int child_cnt[maxN + 10];
int child_direct[maxN + 10];

long long ans = 0;

Node dfs(int root, int fa) {
    father[root] = fa;
    tree[root].value = price[root];
    Node temp;
    int current_max = -1;
    int cnt = 0;
    int direct_cnt = 0;
    bool isLeaf = true;
    for (int i = head[root]; i; i = next_edge[i]) {
        if (to[i] == fa) continue;
        temp = dfs(to[i], root);
        if (temp.value > current_max) {
            current_max = temp.value;
            cnt = temp.cnt;
            direct_cnt = 1;
        }
        else if (temp.value == current_max) {
            cnt += temp.cnt;
            direct_cnt += 1;
        }
        isLeaf = false;
    }

    child_cnt[root] = cnt;
    child_max[root] = current_max;
    child_direct[root] = direct_cnt;

    if (isLeaf) {
        ans += price[root];
        return tree[root];
    }

    if (current_max < tree[root].value) {
        tree[root].value = current_max;
        tree[root].cnt = cnt;
    }
    else if (current_max == tree[root].value) {
        tree[root].cnt += cnt;
    }
    else {
        ans -= current_max;
        ans += tree[root].value;
    }
    return tree[root];
}

vector<int> result;

void dfs2(int root, bool can_add) {
    if (can_add && (child_max[root] == -1 || price[root] <= child_max[root])) {
        result.push_back(root);
    }

    if (child_direct[root] > 1) {
        can_add = true;
    }
    else {
        can_add = can_add && (tree[root].value == child_max[root]);
    }

    for (int i = head[root]; i; i = next_edge[i]) {
        if (to[i] == father[root]) continue;
        if (tree[to[i]].value == child_max[root]) dfs2(to[i], can_add);
        else dfs2(to[i], true);
    }
}

int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> price[i];
    }
    int start, end;
    for (int i = 1; i <= n - 1; i++) {
        cin >> start >> end;
        addEdge(start, end);
    }

    dfs(1, 0);

    // for (int i = 1; i <= n; i++) {
    //     cout << "Status:" << i << endl;
    //     cout << tree[i].value << " " << price[i] << " " << child_max[i] << " " << child_cnt[i] << endl;
    // }

    dfs2(1, true);
    sort(result.begin(), result.end());
    cout << ans << " " << result.size() << endl;
    for (int i = 0; i < result.size(); i++) {
        cout << result[i] << " ";
    }
    cout << endl;
    return 0;
}


```

































