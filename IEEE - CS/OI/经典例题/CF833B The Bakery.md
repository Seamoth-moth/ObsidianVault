
## 题目描述

不久前，Slastyona the Sweetmaid 决定开设自己的面包店！她买齐了所需的原料，还有一台可以烘焙多种蛋糕的奇妙烤箱，并开张了面包店。

很快，开支开始超过收入，于是 Slastyona 决定研究甜点市场。她了解到，将蛋糕装入盒子会更有利可图，而且每个盒子里不同种类蛋糕越多（我们将这个数量称为盒子的价值），价格就越高。

她需要改变生产技术！问题在于，烤箱会自行决定蛋糕的种类，Slastyona 无法干预。然而，她知道今天烤箱将要依次烘烤出 $n$ 个蛋糕的类型和顺序。今天，Slastyona 必须准确地用 $k$ 个盒子来打包这些蛋糕，并且每个盒子内必须放入若干（至少一个）连续烘焙出来的蛋糕（换句话说，每个盒子包含一段蛋糕的连续区间）。

Slastyona 希望最大化所有盒子的总价值。请你帮她求出所有盒子的最大可能总价值。

## 输入格式

第一行包含两个整数 $n$ 和 $k$（$1 \leq n \leq 35000$，$1 \leq k \leq \min(n, 50)$）——蛋糕的数量以及盒子的数量。

第二行包含 $n$ 个整数 $a_{1}, a_{2}, ..., a_{n}$（$1 \leq a_{i} \leq n$）——按照烤箱生产顺序排列的蛋糕类型。

## 输出格式

输出唯一一个整数，表示所有盒子中的蛋糕最大可能的总价值。

## 输入输出样例 #1

### 输入 #1

```
4 1
1 2 2 1

```

### 输出 #1

```
2

```

## 输入输出样例 #2

### 输入 #2

```
7 2
1 3 3 1 4 4 4

```

### 输出 #2

```
5

```

## 输入输出样例 #3

### 输入 #3

```
8 3
7 7 8 7 7 8 1 7

```

### 输出 #3

```
6

```

## 说明/提示

在第一个样例中，Slastyona 只有一个盒子。她必须把所有蛋糕都放进这个盒子里，因此这个盒子有两种类型，价值为 $2$。

在第二个样例中，最优策略是将前两个蛋糕放入第一个盒子，其余的都放进第二个盒子。则第一个盒子有两种类型，第二个盒子有三种类型，因此总价值为 $5$。

由 ChatGPT 5 翻译






## 题解：


第一次做这个题，竟然是卡在了转移方程，而不是如何优化上。

**对于这种区间划分问题，每次转移方程包含一个区间，而不是包含一个点。切记不要陷入思维定式。**



先我们不考虑优化，先列出最直观的转移方程。

定义 $dp[i][j]$ 表示前 $j$ 个蛋糕，恰好分成 $i$ 组时，能获得的最大总价值。

那么，第 $i$ 组的左端点可以从任意一个位置 $l+1$ 开始（其中 $0 \le l < j$）。状态转移方程为：

$$dp[i][j] = \max_{0 \le l < j} \{ dp[i-1][l] + \text{cost}(l+1, j) \}$$

其中 $\text{cost}(l+1, j)$ 表示区间 $[l+1, j]$ 中不同口味蛋糕的数量。

这个朴素算法的复杂度是 $O(k \cdot n^2)$。题目中 $n = 35000, k = 50$，显然会超时。我们需要把转移的复杂度从 $O(n)$ 降到 $O(\log n)$。



于是考虑优化。


**我们观察右端点 $j$ 移动时的“增量”**

假设我们现在正在计算第 $i$ 层（即外层循环固定了 $i$），内层循环中，我们的右端点正在从 $j-1$ 移动到 $j$。

当新加入蛋糕 $A[j]$ 时，对于不同的左端点 $l$，$\text{cost}(l+1, j)$ 会发生什么变化？

假设蛋糕口味 $A[j]$ 上一次出现的位置是 $pre$（如果以前没出现过，则 $pre = 0$）：

- 如果左端点满足 $l+1 > pre$（即 $l \ge pre$），说明子区间 $[l+1, j]$ 里面**以前从未出现过**这种口味。现在加上 $A[j]$，这个区间的不同种类数就会 **$+1$**。
    
- 如果左端点满足 $l+1 \le pre$（即 $l < pre$），说明子区间 $[l+1, j]$ 里面**已经包含**了上一次出现的那个相同口味的蛋糕。新加入的 $A[j]$ 并不会增加区间的不同种类数，变化量为 **$0$**。
    

> **核心转折点：**
> 
> 当 $j-1 \to j$ 时，对于所有的 $l \in [pre, j-1]$，它们对应的 $\text{cost}(l+1, j)$ 全都**统一增加了 1**。



再回头看我们要最大化的式子：$dp[i-1][l] + \text{cost}(l+1, j)$。

如果在计算第 $i$ 层时，我们用一棵线段树来维护所有可能的左端点 $l$ 的值。线段树的每一个叶子节点 $l$ 存的值就是 $dp[i-1][l] + \text{cost}(l+1, j)$。

当右端点从 $j-1$ 变成 $j$ 时：

1. 找到当前蛋糕上次出现的位置 $pre = last\_pos[A[j]]$。
    
2. 在线段树上进行**区间更新**：将区间 $[pre, j-1]$ 的值全部 **$+1$**。
    
3. 此时，线段树中存储的就是当前最新的值了。我们只需要进行一次**区间查询**：查询区间 $[0, j-1]$ 的**最大值**，这个最大值就是 $dp[i][j]$ 的答案。
    
4. 最后更新这种口味的最后出现位置：$last\_pos[A[j]] = j$。
    

通过这样设计，每次转移的时间复杂度就直接从 $O(n)$ 降到了 $O(\log n)$，整体复杂度变为 $O(k \cdot n \log n)$，可以完美通过。


这个思路的核心就在于**把“区间的动态变化”转化为了线段树的“区间修改”**。
作为典型的数据结构优化 dp 的问题，非常有学习价值。




## Code



**实现的时候，一定要注意细节。比如叶子 l 表示当前 1 - (l - 1) 的情况中的 dp值 + cost。**
**在建树的过程中，要注意这样的细节角标问题。**



```cpp
#include <vector>
#include <iostream>
#include <algorithm>


using namespace std;

const int maxN = 35000;
const int maxK = 50;

struct Node {
    int lazy = 0;
    int val = 0;
};


Node tree[maxN * 4 + 10];
int dp[maxK + 10][maxN + 10];
int n, k;

void push_Down(int p) {
    if (tree[p].lazy == 0) return;
    tree[p << 1].val += tree[p].lazy;
    tree[p << 1 | 1].val += tree[p].lazy;
    tree[p << 1].lazy += tree[p].lazy;
    tree[p << 1 | 1].lazy += tree[p].lazy;
    tree[p].lazy = 0;
}

void build(int p, int l, int r, int ck) {
    if (l == r) {
        tree[p].val = dp[ck][l - 1];
        tree[p].lazy = 0;
        return;
    }
    int mid = (l + r) / 2;
    build(p << 1, l, mid, ck);
    build(p << 1 | 1, mid + 1, r, ck);
    tree[p].val = max(tree[p << 1].val, tree[p << 1 | 1].val);
    tree[p].lazy = 0;
}

int query(int p, int l, int r, int cl, int cr) {
    if (cl >= l && cr <= r) return tree[p].val;
    int mid = (cl + cr) / 2;
    push_Down(p);
    int cur_ans = 0;
    if (l <= mid) cur_ans = max(cur_ans, query(p << 1, l, r, cl, mid));
    if (r > mid) cur_ans = max(cur_ans, query(p << 1 | 1, l, r, mid + 1, cr));
    return cur_ans;
}

void add(int p, int l, int r, int cl, int cr) {
    if (cl >= l && cr <= r) {
        tree[p].lazy++;
        tree[p].val++;
        return;
    }
    push_Down(p);
    int mid = (cl + cr) / 2;
    if (l <= mid) add(p << 1, l, r, cl, mid);
    if (r > mid) add(p << 1 | 1, l, r, mid + 1, cr);
    tree[p].val = max(tree[p << 1].val, tree[p << 1 | 1].val);
}


int prev_index[maxN + 10];
int cur_prev[maxN + 10];
int input[maxN + 10];


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n >> k;
    int tmp;
    for (int i = 1; i <= n; i++) {
        cin >> tmp;
        prev_index[i] = cur_prev[tmp];
        cur_prev[tmp] = i;
        input[i] = tmp;
    }

    int ans = 0;
    for (int box = 1; box <= k; box++) {
        build(1, 1, n, box - 1);
        for (int cur = box; cur <= n; cur++) {
            // cout << cur << " " << prev_index[cur] + 1 << endl;
            add(1, max(prev_index[cur] + 1, box), cur, 1, n);
            dp[box][cur] = query(1, box, cur, 1, n);
            //cout << box << " " << cur << " " << query(1, box, cur, 1, n) << endl;
        }
    }

    cout << dp[k][n] << endl;
    return 0;
}

```












