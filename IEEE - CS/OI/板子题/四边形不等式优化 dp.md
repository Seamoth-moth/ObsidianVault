



## 四边形不等式：


对于定义在整数集上的二元函数 $w(i, j)$，如果对于任意满足 $a \le b \le c \le d$ 的四个点，都满足：

$$w(a, c) + w(b, d) \le w(a, d) + w(b, c)$$

则称函数 $w$ 满足**四边形不等式**。



### 核心价值：如何证明它能优化 DP？（性质证明）

在 1D/1D 动态规划中，状态转移方程通常形如：

$$dp[i] = \min_{j < i} \{ dp[j] + w(j, i) \}$$

其中 $j$ 是**决策点**，$i$ 是**当前状态**。

**我们要证明的命题（决策单调性）：**

若 $w$ 满足四边形不等式，且对于状态 $c$，最优决策点是 $b$ 而不是 $a$（其中 $a < b < c$）。那么对于更靠后的状态 $d > c$，决策点 $b$ 依然比 $a$ 更优（即最优决策点绝不后退）。

**证明过程：**

1. 既然在状态 $c$ 时，选 $b$ 比选 $a$ 更好（或一样好），根据 DP 方程取 $\min$ 的规则，必然有：
    
    $$dp[b] + w(b, c) \le dp[a] + w(a, c)$$
    
    移项整理，得到决策 $b$ 胜出的代数条件：
    
    $$dp[b] - dp[a] \le w(a, c) - w(b, c)$$
    
2. 现在我们要看在后来的状态 $d$ 时，选 $b$ 是否依然比选 $a$ 好。即判断下式是否成立：
    
    $$dp[b] + w(b, d) \le dp[a] + w(a, d) \iff dp[b] - dp[a] \le w(a, d) - w(b, d)$$
    
3. 此时带入四边形不等式。因为已知 $a < b < c < d$，根据“交叉小于包含”：
    
    $$w(a, c) + w(b, d) \le w(a, d) + w(b, c)$$
    
    移项可得：
    
    $$w(a, c) - w(b, c) \le w(a, d) - w(b, d)$$
    
4. 把这个不等式和步骤 1 的已知条件串联起来：
    
    $$dp[b] - dp[a] \le w(a, c) - w(b, c) \le w(a, d) - w(b, d)$$
    
    从而完美推出了：
    
    $$dp[b] - dp[a] \le w(a, d) - w(b, d)$$
    

**结论：** 在状态 $d$ 时，决策 $b$ 同样完胜决策 $a$。最优决策点随着状态 $i$ 的增大单调递增！这就是单调队列/二分栈能够维护决策的基础




### 如何证明一个特定的函数满足四边形不等式？

在面对具体题目（如《诗人小G》）时，我们需要验证题目给出的权值函数 $w(j, i)$ 是否真的满足四边形不等式。通常有两种证明套路：

#### 方法一：邻项差分法（离散情况下的等价转换）

直接验证任意的 $a \le b \le c \le d$ 太繁琐。数学上可以证明，四边形不等式有一个**充分必要条件**：对于任意的 $i < j$，只要满足：

$$w(i, j) + w(i+1, j+1) \le w(i, j+1) + w(i+1, j)$$

那么宏观的四边形不等式就一定成立。

- **操作方式**：将上式移项写成 $w(i+1, j+1) - w(i, j+1) \le w(i+1, j) - w(i, j)$。你只需要固定 $i$，证明随着 $j$ 的增大，差分值 $\Delta = w(i+1, j) - w(i, j)$ 单调不增即可。
    

#### 方法二：利用函数的凸性（以《诗人小G》为例）

很多题目的代价函数长成这样：$w(j, i) = f(s[i] - s[j])$，其中 $s$ 是一个单调递增的数组（如前缀和）。

如果 $f(x)$ 是一个**下凸函数（Convex Function）**（即二阶导数 $\ge 0$，或者导数单调递增，如 $f(x) = |x|^p, p \ge 1$），我们可以直接利用凸性秒杀证明。

**证明过程：**

令 $f(x) = |x|^p$，设决策 $a < b$ 和状态 $c < d$。

设中间的一段核心跨度为 $x_1 = s[c] - s[b] - 1 - L$。

设左端延伸跨度 $\Delta_1 = s[b] - s[a] \ge 0$，右端延伸跨度 $\Delta_2 = s[d] - s[c] \ge 0$。

我们可以把四个权值形象地表达为：

- $w(b, c) = f(x_1)$
    
- $w(a, c) = f(x_1 + \Delta_1)$
    
- $w(b, d) = f(x_1 + \Delta_2)$
    
- $w(a, d) = f(x_1 + \Delta_1 + \Delta_2)$
    

我们要证的“交叉小于包含”式子变成了：

$$f(x_1 + \Delta_1) + f(x_1 + \Delta_2) \le f(x_1 + \Delta_1 + \Delta_2) + f(x_1)$$

移项：

$$f(x_1 + \Delta_1) - f(x_1) \le f(x_1 + \Delta_2 + \Delta_1) - f(x_1 + \Delta_2)$$

> **直观的几何理解：**
> 
> - **左边**：函数在起点为 $x_1$ 时，向右自变量增长了 $\Delta_1$，函数值产生的**增量**。
>     
> - **右边**：函数在起点为一个更靠右的 $x_1 + \Delta_2$ 时，向右自变量同样增长 $\Delta_1$，函数值产生的**增量**。
>     
> 
> 因为 $f(x) = |x|^p$ 在 $p \ge 1$ 时是一个完美的**下凸函数**，它的斜率（导数）是单调递增的。越往右走，同样的自变量跨度 $\Delta_1$ 带来的因变量增量必然越大。
> 
> 因此，右边的增量 $\ge$ 左边的增量必然成立。

通过这种“凸函数增量递增”的性质，不论 $p$ 是 2 还是 10，四边形不等式在代数结构上都天然成立。这也正是《诗人小G》可以用决策单调性优化的根本原因。











## 例题： P1912 \[NOI2009] 诗人小G

### 题目描述

小 G 是一个出色的诗人，经常作诗自娱自乐。但是，他一直被一件事情所困扰，那就是诗的排版问题。

一首诗包含了若干个句子，对于一些连续的短句，可以将它们用空格隔开并放在一行中，注意一行中可以放的句子数目是没有限制的。小 G 给每首诗定义了一个行标准长度（行的长度为一行中符号的总个数），他希望排版后每行的长度都和行标准长度相差不远。显然排版时，不应改变原有的句子顺序，并且小 G 不允许把一个句子分在两行或者更多的行内。在满足上面两个条件的情况下，小 G 对于排版中的每行定义了一个不协调度, 为这行的实际长度与行标准长度差值绝对值的 $P$ 次方，而一个排版的不协调度为所有行不协调度的总和。

小 G 最近又作了几首诗，现在请你对这首诗进行排版，使得排版后的诗尽量协调（即不协调度尽量小），并把排版的结果告诉他。

### 输入格式

输入文件中的第一行为一个整数 $T$，表示诗的数量。

接下来为 $T$ 首诗，这里一首诗即为一组测试数据。每组测试数据中的第一行为三个由空格分隔的正整数 $N,L,P$，其中：$N$ 表示这首诗句子的数目，$L$ 表示这首诗的行标准长度，$P$ 的含义见问题描述。

从第二行开始，每行为一个句子，句子由英文字母、数字、标点符号等符号组成（ASCII 码 $33 \sim 127$，但不包含 `-`）。

### 输出格式

对于每组测试数据，若最小的不协调度不超过 $10^{18}$，则第一行为一个数，表示不协调度。接下来若干行，表示你排版之后的诗。注意：在同一行的相邻两个句子之间需要用一个空格分开。

如果有多个可行解，它们的不协调度都是最小值，则输出任意一个解均可。若最小的不协调度超过 $10^{18}$，则输出 `Too hard to arrange`。每组测试数据结束后输出 `--------------------`，共 20 个 `-`，`-` 的 ASCII 码为 45，请勿输出多余的空行或者空格。

### 输入输出样例 #1

#### 输入 #1

```
4
4 9 3
brysj,
hhrhl.
yqqlm,
gsycl.
4 9 2
brysj,
hhrhl.
yqqlm,
gsycl.
1 1005 6
poet
1 1004 6
poet

```

#### 输出 #1

```
108
brysj,
hhrhl.
yqqlm,
gsycl.
--------------------
32
brysj, hhrhl.
yqqlm, gsycl.
--------------------
Too hard to arrange
--------------------
1000000000000000000
poet
--------------------

```

### 说明/提示

样例输入输出 1 解释

前两组输入数据中每行的实际长度均为 $6$，后两组输入数据每行的实际长度均为 $4$。一个排版方案中每行相邻两个句子之间的空格也算在这行的长度中（可参见样例中第二组数据）。每行末尾没有空格。

#### 数据规模与约定

| 测试点 | $T$ | $N$ | $L$ | $P$ |
| :-: | :-: | :-: | :-: | :-: |
| $1$ | $\le 10$ | $\le18$ | $\le 100$ | $\le5$ |
| $2$ | ^ | $\le 2\times 10^3$ |  $\le 6\times 10^4$| $\le10$ |
| $3$ | ^ | ^ | ^| ^ |
| $4$ | $\le 5$ | $\le 10^5$ | $\le 200$ | ^ |
| $5$ | ^ | ^ | ^ | ^ |
| $6$ | ^ | ^ | $\le 3\times 10^6$ | $2$ |
| $7$ | ^ | ^ | ^ | ^ |
| $8$ | ^ | ^ | ^ | $\le10$ |
| $9$ | ^ | ^ | ^ | ^ |
| $10$ | ^ | ^ | ^ | ^ |

所有句子的长度不超过 $30$ 。



### 题解


**首先，用前缀和处理前缀区间的诗句长度和。**

**容易写出 dp 方程为 dp\[i] = max(dp\[j] + (prefix\[i] - prefix\[j] - 1 - l) ^ p )**

**cost 是一个满足四边形不等似的具有凸性的函数，因此考虑用次优化dp**

**最直观的想法是，既然决策点 j 是单调不减的，能否根据当前的状态 i 在 \[j, i] 上寻找答案？**

**答案是不可以的。注意，凸性和四边形不等式保证的是随之 i 增大，j 会单调不减，但是固定 i，区间 dp\[i, j] 上不同点转移过来的 dp\[k] 的单调性并没有保证。 同理，固定 j，从 j 往后转移出去的不同的 dp\[k] 同样也没有单调性保证。**

**因此我们能用的单调性确定的是三元组  {idx, left, right} 其中 idx 表示当前索引，left - right 表示适配的最优区间。**

**每一次处理完 state i 之后，我们需要用 i 去更新单调队列。**

**首先：**
**队头如果区间右端小于 i ，肯定用不到，直接 pop**
**接着考虑队尾：如果 左端队尾的策略的 dp 值都小于新的决策点，那么直接 pop continue**
**如果在最右端(N),新的决策点表现都不如旧的决策点，说明新的一定没用，直接 break**
**如果不是，说明当前决策对应的区间的起始端点在队尾的区间中间，二分找到并设置这个值。**


总结：

| **方案**                                   | **怎么二分？**                                       | **为什么能/不能用？**                                                                                                                       | **适用场景**             |
| ---------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| **方案一：二分决策点**<br><br>  <br><br>(你的疑问)    | 固定状态 $i$，在决策 $j \in [0, i-1]$ 中二分。              | **绝对不行**。因为对于固定的 $i$，关于 $j$ 的函数不具单调性，二分无法判断方向。                                                                                      | 无                    |
| **方案二：分治结合二分**<br><br>  <br><br>(二分状态)   | 每次计算当前区间 $[L, R]$ 的中间状态 $mid$ 的最优决策点，从而把决策空间切开。 | **本题不行**。因为《诗人小G》是 **1D/1D 在线 DP**，你要算 $dp[i]$ 必须先知道 $dp[1 \dots i-1]$ 的确切值。分治法要求 DP 必须是“离线”的（如层级转移的 $dp[k][i]$ 仅依赖于 $dp[k-1][j]$）。 | 邮局问题、石子合并等离线2D/1D DP |
| **方案三：单调队列/栈**<br><br>  <br><br>(维护状态区间) | 每一个决策点承包一段未来的状态区间。新决策入队时，**二分未来的状态位置**来划定领土。    | **完美契合**。它既利用了跨状态的决策单调性，又巧妙避开了在线 DP 的依赖问题。                                                                                          | 本题、所有 1D/1D 在线动态规划优化 |


**这个单调性是很有讲究的。每个区间状态对应的最优决策位置单调不减，一定要吃透。**




**实现细节：**
**1、题目上限非常大，用 long long 不够。于是考虑用 long double 牺牲一点精度的同时换取几乎无上限的存储。自己实现 long double 的多幂乘法，因为系统内部为了确保精度会用泰勒展开等奇技淫巧，导致复杂度爆炸。**

**2、更新的时候，如果队尾还有元素，记得对应修改队尾对应的区间的右端点。**

**3、如果队列中没有元素了，也要记得把当前决策 pop-in 。 每次压入的时候，右端点取 n，不用担心爆炸，因为如果有更优的决策，在处理到更优的决策点的时候，一定会考虑到这个更优的决策点。**


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <deque>
#include <iomanip>

using namespace std;

const int maxN = 1e5;
int n, l, p;
string input[maxN + 10];
int prefix[maxN + 10];

long double dp[maxN + 10];
int idx[maxN + 10];

struct ans {
    int index;
    int left;
    int right;
};

void print_output() {
    int end = n;
    vector<int> stk;
    stk.push_back(end);
    while (end) {
        end = idx[end];
        stk.push_back(end);
    }
    int cur = stk.back();
    stk.pop_back();
    while (!stk.empty()) {
        for (int i = cur + 1; i <= stk.back(); i++) {
            cout << input[i];
            if (i != stk.back()) {
                cout << ' ';
            }
        }
        cout << endl;
        cur = stk.back();
        stk.pop_back();
    }
}

long double pow(long double base, int exp) {
    long double result = 1.0;
    for (int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
}


void solve() {
    for (int i = 1; i <= n; i++) {
        prefix[i] = input[i].size() + 1;
        prefix[i] += prefix[i - 1];
        dp[i] = 0;
        idx[i] = 0;
    }

    deque<ans> dq;
    ans tmp;
    dq.push_back({ 0, 1, n });
    for (int i = 1; i <= n; i++) {
        while (!dq.empty() && dq.front().right < i) {
            dq.pop_front();
        }
        tmp = dq.front();
        dp[i] = dp[tmp.index] + pow((long double)abs(prefix[i] - prefix[tmp.index] - 1 - l), p);
        idx[i] = tmp.index;

        while (!dq.empty()) {
            tmp = dq.back();
            long double origin = dp[tmp.index] + pow((long double)abs(prefix[tmp.left] - prefix[tmp.index] - 1 - l), p);
            long double new_val = dp[i] + pow((long double)abs(prefix[tmp.left] - prefix[i] - 1 - l), p);
            if (origin >= new_val) dq.pop_back();
            else break;
        }

        while (!dq.empty()) {
            tmp = dq.back();
            long double origin = dp[tmp.index] + pow((long double)abs(prefix[n] - prefix[tmp.index] - 1 - l), p);
            long double new_val = dp[i] + pow((long double)abs(prefix[n] - prefix[i] - 1 - l), p);
            if (origin <= new_val) {
                break;
            }
            else {
                int left = i + 1;
                int right = n;
                while (left < right) {
                    int mid = (left + right) / 2;
                    long double mid_origin = dp[tmp.index] + pow((long double)abs(prefix[mid] - prefix[tmp.index] - 1 - l), p);
                    long double mid_new = dp[i] + pow((long double)abs(prefix[mid] - prefix[i] - 1 - l), p);
                    if (mid_new <= mid_origin) {
                        right = mid;
                    }
                    else {
                        left = mid + 1;
                    }
                }
                dq.back().right = left - 1;
                dq.push_back({ i, left, n });
                break;
            }
        }

        if (dq.empty()) {
            dq.push_back({ i, i + 1, n });
        }
    }


    if (dp[n] > 1e18) {
        cout << "Too hard to arrange" << endl;
        cout << "--------------------" << endl;
    }
    else {
        cout << dp[n] << endl;
        print_output();
        cout << "--------------------" << endl;
    }
}



int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cout << fixed << setprecision(0);

    int t;
    cin >> t;
    for (int i = 0; i < t; i++) {
        cin >> n >> l >> p;
        for (int i = 1; i <= n; i++) {
            cin >> input[i];
        }
        solve();
    }

    return 0;
}



```

















