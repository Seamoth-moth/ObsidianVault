
![[Pasted image 20260915135706.png]]
![[Pasted image 20260915135724.png]]



## 题解

非常有价值的一个练习题。

首先，不考虑复杂度的情况下，容易得出 O(n ^ 2) 的 dp。设置 dp\[u]\[i] 表以 u 为根的子树，该子树取值为 i 的情况下，所有子树的和的最小值。转移方程很好写。

考虑优化：观察到每个叶子节点的 dp\[] 值是一个凸函数，每次合并子树之后，新加入的权值是 |x| 也是一个凸函数，于是考虑使用 slop Tricks 进行优化。



具体地，我们需要维护原函数的斜率节点以及函数梯度，并且支持以下操作：

**1、凸函数闵可夫斯基合并。具体地，二者 x_min 相加，y_min 相加。然后依次合并斜率。**

假设节点 $v$ 有两个子节点 $u_1$ 和 $u_2$。

我们已知子节点 $u_1$ 的 DP 函数为 $f(x_1)$（表示 $u_1$ 子树和为 $x_1$ 时的最小代价），子节点 $u_2$ 的 DP 函数为 $g(x_2)$（表示 $u_2$ 子树和为 $x_2$ 时的最小代价）。

当我们将这两个子树合并时，合并后的总子树和为 $x = x_1 + x_2$。

对于给定的总和 $x$，为了让合并后的总代价最小，我们需要在所有满足 $x_1 + x_2 = x$ 的组合中找到最小值：

$$h(x) = (f \square g)(x) = \min_{x_1 + x_2 = x} \big( f(x_1) + g(x_2) \big)$$

在数学上，这个运算被称为 **下卷积（Infimal Convolution）**，在几何上对应于函数上图（Epigraph）的 **闵可夫斯基和（Minkowski Sum）**。

在题目中，$f(x)$ 和 $g(x)$ 都是**下凸函数（Convex Function）**。

对于自变量每次变化 $\Delta x = 2$ 的离散凸函数，定义其一阶差分（即斜率）：

$$\Delta f(x_1) = f(x_1 + 2) - f(x_1)$$

$$\Delta g(x_2) = g(x_2 + 2) - g(x_2)$$

由于函数是下凸的，**斜率序列是单调递增的**：

- $f(x)$ 的斜率序列：$a_1 \le a_2 \le a_3 \le \dots$
    
- $g(x)$ 的斜率序列：$b_1 \le b_2 \le b_3 \le \dots$

现在考虑合并后的函数 $h(x) = \min_{x_1+x_2=x} (f(x_1) + g(x_2))$：

1. **起点（最小值点）**：
    
    合并后的自变量最小值等于两个子节点最小值之和：
    
    $$x_{\min, h} = x_{\min, f} + x_{\min, g}$$
    
    此时的初始代价为：
    
    $$h(x_{\min, h}) = f(x_{\min, f}) + g(x_{\min, g})$$
    
2. **自变量增加时的贪心选择**：
    
    当我们想把合并后的总和 $x$ 从 $x_{\min, h}$ 增加到 $x_{\min, h} + 2$ 时，我们可以选择：
    
    - 让 $x_1$ 增加 $2$（代价增加 $a_1$）
        
    - 或者让 $x_2$ 增加 $2$（代价增加 $b_1$）
        
    
    为了保证 $h(x)$ 最小，我们显然应该**选择 $\min(a_1, b_1)$**！
    
3. **一般规律**：
    
    要依次得到 $x$ 每增加 $2$ 时的代价增量（即 $h(x)$ 的斜率），我们只需要在 $f$ 剩下的斜率和 $g$ 剩下的斜率中，**每次贪心地挑出较小的那个**。
    

> **核心结论**：
> 
> 两个凸函数的下卷积，在斜率层面**完全等价于将两个单调递增的斜率多重集（Multiset）进行归并排序（Sorted Merge）**。





**2、节点本身取值影响**
**如果是 1， x_min++**
**如果是 -1， x_min--**
**如果是 0，可以选1 或者 -1，相当于 x_min--  的同时，插入一个斜率 0**



**3、节点本身函数值对于最终答案的贡献。**
**等价于加一个 |x|**
**观察到原题限制，一个节点的取值奇偶性相同，只能是 |Sz(u)| 的奇偶性。**
**配合懒标记，大于等于 0 的部分标记 += 2，小于等于 0 的部分标记 -= 2**
**同时注意如果存在 \[-1, 1] 的区间，该区间的斜率值时不需要增加的。特别注意特判**




**于是我们维护两个 multiset，配合 dsu on trees，得到了优秀的 O(n logn logn) 复杂度**
在合并的时候，通过计算 cnt 来调整左右，两个 multiset 的元素个数。

**本题目对于锻炼 Slope Tricks 是极好的。**


## Code


```cpp
#include <iostream> 
#include <algorithm>
#include <vector>
#include <set>

using namespace std;

const int maxN = 2e5;
int input[maxN + 10];
vector<int> adj[maxN + 10];
int n;

struct Myset {
    long long  left_lazy = 0;
    long long  right_lazy = 0;
    int x_min = 0;
    long long  y_min = 0;
    multiset<long long > left;
    multiset<long long > right;
    void init() { left.clear(); right.clear(); x_min = y_min = left_lazy = right_lazy = 0; }
    void insert_left(long long  i) { left.insert(i - left_lazy); }
    void insert_right(long long  i) { right.insert(i - right_lazy); }
    long long  get_left() { return left_lazy + *left.begin(); }
    long long  get_left_big() { return left_lazy + *left.rbegin(); }
    void delete_left() { left.erase(left.begin()); }
    void delete_left_big() { left.erase(std::prev(left.end())); }
    long long  get_right() { return right_lazy + *right.begin(); }
    void delete_right() { right.erase(right.begin()); }
    bool left_empty() { return left.empty(); }
    bool right_empty() { return right.empty(); }
    long long size() { return left.size() + right.size(); }

    void balance() {
        int left_size = max(((x_min % 2 + 2) % 2 == 1) ? (-1 - x_min) / 2 : (0 - x_min) / 2, 0);
        while (!left.empty() && !right.empty() && get_left_big() > get_right()) {
            insert_right(get_left_big());
            delete_left_big();
        }
        while (left.size() > left_size && !left.empty()) {
            insert_right(get_left_big());
            delete_left_big();
        }
        while (left.size() < left_size && !right.empty()) {
            insert_left(get_right());
            delete_right();
        }
    }

    void update() {
        auto t = (x_min % 2 + 2) % 2;
        if (t == 0) {
            left_lazy -= 2;
            right_lazy += 2;
        }
        else if (t == 1) {
            if (x_min <= -1 && !right.empty()) {
                auto i = get_right();
                delete_right();
                right_lazy += 2;
                left_lazy -= 2;
                insert_right(i);
            }
            else {
                right_lazy += 2;
                left_lazy -= 2;
            }
        }
    }

};
Myset dp[maxN + 10];

void merge(Myset& a, Myset& b) {
    if (a.size() < b.size()) {
        swap(a.left_lazy, b.left_lazy);
        swap(a.right_lazy, b.right_lazy);
        swap(a.left, b.left);
        swap(a.right, b.right);
        swap(a.x_min, b.x_min);
        swap(a.y_min, b.y_min);
    }

    a.x_min += b.x_min;
    a.y_min += b.y_min;
    while (!b.left_empty()) {
        auto i = b.get_left();
        b.delete_left();
        a.insert_left(i);
    }
    while (!b.right_empty()) {
        auto i = b.get_right();
        b.delete_right();
        a.insert_right(i);
    }
    a.balance();
}

void dfs(int u, int fa) {
    dp[u].init();

    for (auto v : adj[u]) {
        if (v == fa) continue;
        dfs(v, u);
        merge(dp[u], dp[v]);
    }
    if (input[u] == 1) {
        dp[u].x_min++;
        dp[u].balance();
    }
    else if (input[u] == -1) {
        dp[u].x_min--;
        dp[u].balance();
    }
    else {
        dp[u].x_min--;
        dp[u].insert_left(0);
        dp[u].balance();
    }
    dp[u].y_min += abs(dp[u].x_min);
    dp[u].update();
}



void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) adj[i].clear();
    for (int i = 1; i <= n; i++) { cin >> input[i]; }
    int u, v;
    for (int i = 1; i <= n - 1; i++) {
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    dfs(1, 1);

    long long start = dp[1].y_min;
    long long ans = start;

    while (!dp[1].left_empty()) {
        start += dp[1].get_left();
        dp[1].delete_left();
        ans = min(ans, start);
    }
    while (!dp[1].right_empty()) {
        start += dp[1].get_right();
        dp[1].delete_right();
        ans = min(ans, start);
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








