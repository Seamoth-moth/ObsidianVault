


## 题目描述

一个长度为 $n$ 的序列 $a$，设其排过序之后为 $b$，其中位数定义为 $b_{n/2}$，其中 $a,b$ 从 $0$ 开始标号，除法下取整。

给你一个长度为 $n$ 的序列 $s$。

回答 $Q$ 个这样的询问：$s$ 的左端点在 $[a,b]$ 之间，右端点在 $[c,d]$ 之间的子区间中，最大的中位数。

其中 $a<b<c<d$。

位置也从 $0$ 开始标号。

我会使用一些方式强制你在线。

## 输入格式

第一行序列长度 $n$。

接下来 $n$ 行按顺序给出 $a$ 中的数。

接下来一行 $Q$。

然后 $Q$ 行每行 $a,b,c,d$，我们令上个询问的答案是 $x$（如果这是第一个询问则 $x=0$）。

令数组 $q=\{(a+x)\bmod n,(b+x)\bmod n,(c+x)\bmod n,(d+x)\bmod n\}$。

将 $q$ 从小到大排序之后，令真正的要询问的 $a=q_0$，$b=q_1$，$c=q_2$，$d=q_3$。

输入保证满足条件。

## 输出格式

$Q$ 行依次给出询问的答案。

## 输入输出样例 #1

### 输入 #1

```
5
170337785
271451044
22430280
969056313
206452321
3
3 1 0 2
2 3 1 4
3 1 4 0
```

### 输出 #1

```
271451044
271451044
969056313
```

## 说明/提示

对于 $5\%$ 的数据，$n,Q \leq 100$；

对于另 $25\%$ 的数据，$n \leq 2000$；

对于 $100\%$ 的数据，$1\leq n \leq 20000$，$1\leq Q \leq 25000$，$1\leq a_i\leq 10 ^ 9$。









## 题解：


**本题目的思想是很有启发意义的。

**首先，中位数，本质上求区间第 k 小。固定区间 \[l, r] 可以非常容易的用线段树 + 二分解决这个问题。但是现在加上了左右区间端点范围的界定，传统二分不方便用了。需要新思路。**

**观察发现，本题目的难点就在于，区间长度是不固定的。因此我们需要想办法消去区间长度。**

二分过程中，中位数 $\ge X$ 的充要条件是：

$$(\text{区间内 } \ge X \text{ 的元素个数}) \ge (\text{区间内 } < X \text{ 的元素个数})$$
移项移过去：

$$(\text{区间内 } \ge X \text{ 的元素个数}) - (\text{区间内 } < X \text{ 的元素个数}) \ge 0$$

如果我们把 $\ge X$ 的数看作 $+1$，$< X$ 的数看作 $-1$，那么上面这个式子就变成了：

$$\text{区间 } [l, r] \text{ 的和 } \ge 0$$


**“区间长度”这个讨厌的变量，在移项之后，由于 $+1$ 和 $-1$ 的相互抵消，直接从判定条件里消失了！**

现在，无论你选的 $[l, r]$ 有多长，无论它的排名门槛是多少，你的 `check(X)` 条件永远只有一个：**是否存在一个区间的和 $\ge 0$**。

**因为判定条件变成了恒定的 `0`，而不再跟区间长度挂钩，我们就可以肆无忌惮地利用线段树去贪心拼凑最大区间和（最大后缀 + 固定区间 + 最大前缀）。**


**类比之前的题目，小白逛公园。**

**那么现在的问题转化为，如何高效地对于给定的 x 进行查询？**


**注意到值时不变的，是有次序的。一个值尽可能在一个时刻从 + 1 变为  - 1。每次只改一个点，却要记录历史所有的状态以供二分时查询…… 联想到这里，使用可持久化线段树，就可以解决这个问题。**






## Code


**实现细节：**
**1、下标要对应。值域区间对应值域区间，次序对应次序。**
**2、二分的时候有一个小细节。由于避免陷入死循环，通常的写法是 left = mid + 1. right = mid; 然后 left 作为最终答案。但是这里因为 sum >= 0 就可能是一个合法的解，因此这种写法会漏解。**

**为此有三种解决办法。**

**第一种：类比lower_bound 写法，找到第一个不满足条件的索引，然后减 1。初始区间 \[0, n]**

```cpp
        int left = 0; int right = n;
        while (left < right) {
            int mid = (left + right) / 2;
            if (valid) {
                left = mid + 1;
            }
            else {
                right = mid;
            }
        }

        x = id_to_number[left - 1];
```


**第二种：打标记法。最后留下来的标记就是最终答案。**
**初始区间 \[0, n - 1], 判断条件 left <= right**
**因为可能出现 left = right 情况，故 right = mid - 1**

```cpp
        int left = 0; int right = n - 1;
        int ans = 0;
        while (left <= right) {
            int mid = (left + right) / 2;
            if (valid) {
                left = mid + 1;
                ans = left;
            }
            else {
                right = mid - 1;
            }
        }

        x = id_to_number[ans];
```


**第三种：双指针不减写法。**最终留下来的 left 是答案。
当 `sum >= 0` 时，`mid` 不能丢，所以必须写 `left = mid`。 
**但是，为了防止 `left` 和 `right` 相邻时（比如 `left=0, right=1`）由于 `(0+1)/2 = 0` 导致 `mid` 一直等于 `left`，从而陷入 `left = mid` 的死循环，必须把 `mid` 的计算改成向上取整：**


```cpp
        int left = 0; int right = n - 1;
        int ans = 0;
        while (left < right) {
            int mid = (left + right + 1) / 2;
            if (valid) {
                left = mid;
                ans = left;
            }
            else {
                right = mid - 1;
            }
        }

        x = id_to_number[ans];
```


**完整的代码：**



```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;
const int maxN = 2e4;
const int maxQ = 3e4;
int n, q;

struct Node {
    int left_child;
    int right_child;
    int prefix;
    int suffix;
    int sum;
};

Node tree[maxN * 2 * 20 + 10];
int cur = 0;
int root[maxN + 10];

void merge(int idx) {
    auto left = tree[tree[idx].left_child];
    auto right = tree[tree[idx].right_child];
    tree[idx].sum = left.sum + right.sum;
    tree[idx].suffix = max(left.suffix, left.sum + right.suffix);
    tree[idx].prefix = max(right.prefix, right.sum + left.prefix);
}

Node merge(Node left, Node right) {
    Node res;
    res.sum = left.sum + right.sum;
    res.suffix = max(left.suffix, left.sum + right.suffix);
    res.prefix = max(right.prefix, right.sum + left.prefix);
    return res;
}

void build_Tree(int& idx, int l, int r) {
    if (!idx) idx = ++cur;
    if (l == r) {
        tree[idx].sum = 1;
        tree[idx].prefix = 1;
        tree[idx].suffix = 1;
        return;
    }
    int mid = (l + r) / 2;
    build_Tree(tree[idx].left_child, l, mid);
    build_Tree(tree[idx].right_child, mid + 1, r);
    merge(idx);
}

void insert(int& idx, int prev_idx, int l, int r, int p, int val) {
    idx = ++cur;
    tree[idx] = tree[prev_idx];
    if (l == r) {
        tree[idx].suffix = val;
        tree[idx].prefix = val;
        tree[idx].sum = val;
        return;
    }

    int mid = (l + r) / 2;
    if (p <= mid) insert(tree[idx].left_child, tree[prev_idx].left_child, l, mid, p, val);
    if (p > mid) insert(tree[idx].right_child, tree[prev_idx].right_child, mid + 1, r, p, val);
    merge(idx);
}

Node query(int idx, int cl, int cr, int l, int r) {
    if (l <= cl && cr <= r) return tree[idx];
    int mid = (cl + cr) / 2;
    if (r <= mid) return query(tree[idx].left_child, cl, mid, l, r);
    if (l > mid) return query(tree[idx].right_child, mid + 1, cr, l, r);

    Node res1 = query(tree[idx].left_child, cl, mid, l, r);
    Node res2 = query(tree[idx].right_child, mid + 1, cr, l, r);
    return merge(res1, res2);
}

int input[maxN + 10];
vector<pair<int, int>> diff;
int id_to_number[maxN + 10];
int id_to_pos[maxN + 10];

int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n;
    // 离散化
    for (int i = 0; i < n; i++) {
        cin >> input[i];
        diff.push_back({ input[i], i });
    }

    sort(diff.begin(), diff.end(), [&](const auto& a, const auto& b) {
        return a.first < b.first;
        });

    for (int i = 0; i < diff.size(); i++) {
        id_to_number[i] = diff[i].first;
        id_to_pos[i] = diff[i].second;
        input[diff[i].second] = i;
    }

    // 建树
    build_Tree(root[0], 0, n - 1);
    for (int i = 0; i < diff.size(); i++) {
        if (i < diff.size() - 1) {
            insert(root[i + 1], root[i], 0, n - 1, diff[i].second, -1);
        }
    }


    //
    cin >> q;
    int x = 0;
    int a, b, c, d;
    vector<int> tmp(4);
    for (int i = 0; i < q; i++) {
        cin >> a >> b >> c >> d;
        tmp[0] = (a + x) % n;
        tmp[1] = (b + x) % n;
        tmp[2] = (c + x) % n;
        tmp[3] = (d + x) % n;
        sort(tmp.begin(), tmp.end());
        a = tmp[0]; b = tmp[1]; c = tmp[2]; d = tmp[3];

        Node res1, res2, res3;
        int left = 0; int right = n;

        int sum;

        while (left < right) {
            int mid = (left + right) / 2;
            res1 = query(root[mid], 0, n - 1, a, b);
            res3 = query(root[mid], 0, n - 1, c, d);
            if (b + 1 <= c - 1) {
                res2 = query(root[mid], 0, n - 1, b + 1, c - 1);
                sum = res1.prefix + res2.sum + res3.suffix;
            }
            else {
                sum = res1.prefix + res3.suffix;
            }


            if (sum >= 0) {
                left = mid + 1;
            }
            else {
                right = mid;
            }
        }

        x = id_to_number[left - 1];
        cout << x << endl;
    }

    return 0;
}




```