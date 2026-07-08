
Kate has a set S of nn integers {1,…,n}{1,…,n}.

She thinks that imperfection of a subset M⊆S is equal to the maximum of gcd(a,b) over all pairs (a,b) such that both a and b are in M and a≠ba=b.

Kate is a very neat girl and for each k∈{2,…,n} she wants to find a subset that has the smallest imperfection among all subsets in SS of size kk. There can be more than one subset with the smallest imperfection and the same size, but you don't need to worry about it. Kate wants to find all the subsets herself, but she needs your help to find the smallest possible imperfection for each size k, will name it Ik​.

Please, help Kate to find I2​, I3​, ..., In​.

### Input

The first and only line in the input consists of only one integer nn (2≤n≤5e5)  — the size of the given set S.

### Output

Output contains only one line that includes n−1 integers: I2​, I3​, ..., In​.

### Examples

|Input复制|Output复制|
|---|---|
|2|1|

| Input复制 | Output复制 |
| ------- | -------- |
| 3       | 1 1      |

### Note

First sample: answer is 1, because gcd(1,2)=1 .

Second sample: there are subsets of S with sizes 2,3 with imperfection equal to 1. For example, {2,3} and {1,2,3}.




## 题解：


**首先摸出来答案是 1 的情况，是 1 + 所有素数 的情况。**


现在我们把任意两个数 $x, y$ 放进集合 $S$（假设 $x < y$），请思考以下两个问题：

1. **公约数的上限：** $\gcd(x, y)$ 最大可能会是多少？
    
    因为 $\gcd(x, y)$ 是 $y$ 的约数，且 $x < y$，所以 $\gcd(x, y)$ 绝对不可能超过 $y$ 的最大真因数 $f(y)$。即：
    
    $$\gcd(x, y) \le f(y)$$
    
2. **代价的必然性：** 如果我们把 $y$ 放进集合，且此时 $f(y)$ 已经在集合里了，那么它们贡献的 $\gcd(f(y), y)$ 是多少？
    
    显而易见，$\gcd(f(y), y) = f(y)$。也就是说，只要 $f(y)$ 在集合里，加入 $y$ 的**最小代价**就是让当前集合的 Max GCD 至少达到 $f(y)$。



**然后假设集合已经满了，再塞一个数进来，直观地，我们希望它和集合中已有的树的重合部分尽可能大，同时本身抬升又尽可能小。这个本质上是一种局部最优贪心。**

**于是考虑按照 f(i) 贪心**

**事后我们可以证明贪心是正确的，但是考试的时候，我们没有那么多时间，只能凭直觉摸样例。依靠直觉得出答案，海蛾，这是你必须要走的一步。**



### 贪心的正确性证明：


假设我们的贪心算法选出的前 $k$ 个元素中，最大的最大真因数是 $V$（即贪心解的 Max GCD = $V$）。

根据贪心的规则，这意味着在整个 $1 \dots n$ 中，**最大真因数严格小于 $V$ 的数字个数一定不足 $k$ 个**（否则轮不到 $V$ 登场）。

现在，我们假设存在一个“神级集合” $S$，它的容量也是 $k$，但它的 Max GCD 居然比我们的 $V$ 还要小：

$$\max_{x, y \in S} \gcd(x, y) < V$$

这意味着，**$S$ 里面任意两个数的 $\gcd$ 都必须严格小于 $V$**。

#### 降维打击：贪心替换操作

既然 $S$ 里面任意两数 $\gcd < V$，那么只要 $S$ 里面包含任何一个 $f(x) \ge V$ 的数字 $x$，都会显得很尴尬。

我们尝试对这个神级集合 $S$ 进行**改造**：如果 $S$ 中存在一个数字 $x$，它的 $f(x) \ge V$，我们就**强制把 $x$ 替换为它的最大真因数 $f(x)$**。

这个替换操作会破坏集合的性质吗？我们来看两个决定性的冲突测试：

#### 冲突测试 A：$f(x)$ 会不会本来就在 $S$ 里了？

- **不可能。** 如果 $f(x)$ 原本就在 $S$ 里，那么 $x$ 和 $f(x)$ 都在 $S$ 里，它们的 $\gcd(x, f(x)) = f(x) \ge V$。这就顶破了神级集合 $\max \gcd < V$ 的天花板。
    

#### 冲突测试 B：会不会有两个不同的数 $x, y$，替换后撞车变成了同一个 $f(x)$？

- **不可能。** 如果存在 $x \neq y$ 且 $f(x) = f(y) = g \ge V$，这意味着 $x$ 和 $y$ 都是 $g$ 的倍数。那么它们的 $\gcd(x, y)$ 至少是 $g$，即 $\gcd(x, y) \ge g \ge V$，同样严厉违反了神级集合的设定。
    

#### 性能测试：替换后，集合的 $\gcd$ 会变大吗？

- **不会。** 因为对于任何别的元素 $y$，$\gcd(f(x), y)$ 永远是 $\gcd(x, y)$ 的约数，所以 $\gcd(f(x), y) \le \gcd(x, y) < V$。新集合的 $\gcd$ 只会变小，不会变大。
    


既然这个替换操作**既不会减少集合的元素数量 $k$**（没有撞车），**又不会让 Max GCD 劣化**，那我们就可以对着 $S$ 疯狂迭代：只要有哪个数字的最大真因数 $\ge V$，我们就把它替换成它的最大真因数。因为数字在不断变小，这个替换终究会停止。

当替换完全停止时，我们得到了一个全新的集合 $S'$：

1. **容量不变：** $|S'| = k$
    
2. **成分纯洁：** $S'$ 里面的每一个元素 $x$，都满足 **$f(x) < V$**。
    

**终极大戏上演了：**

我们手里捧着 $k$ 个**互不相同**的数字，而且它们每一个数字的最大真因数都**严格小于 $V$**。这意味着在 $1 \dots n$ 中，最大真因数严格小于 $V$ 的数字至少有 $k$ 个。

但是！我们在第 1 步就由贪心定义得知：**全天下最大真因数严格小于 $V$ 的数字总数根本不足 $k$ 个！**


这个排他性的逻辑闭环（矛盾）告诉我们：**满足 $\max \gcd < V$ 且容量为 $k$ 的神级集合 $S$ 根本不可能存在。**

贪心成立


## Code：


```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;
const int maxN = 5e5;
int n;

int ans[maxN + 10];

void pre() {
    ans[1] = 1;
    for (long long i = 2; i <= n; i++) {
        if (!ans[i]) {
            ans[i] = 1;
            for (long long j = i * i; j <= n; j += i) {
                if (!ans[j]) ans[j] = j / i;
            }
        }
    }
}

vector<int> input;

void solve() {
    for (int i = 1; i <= n; i++) {
        input.push_back(i);
    }
    sort(input.begin(), input.end(), [&](int a, int b) {
        return ans[a] < ans[b];
        });

    for (int i = 1; i < n; i++) {
        cout << ans[input[i]] << ' ';
    }
    cout << endl;
}




int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n;
    pre();
    solve();
    return 0;
}

```
















