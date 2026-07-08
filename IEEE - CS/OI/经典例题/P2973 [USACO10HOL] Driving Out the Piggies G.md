

## 题目描述

奶牛们制造了一种随机臭弹，目的是驱赶小猪。小猪文明由 $ N (2 \leq N \leq 300) $ 个小猪城市组成，这些城市编号为 1 到 N，通过 $ M (1 \leq M \leq 44,850) $ 条双向道路连接，具体由它们的不同端点 $A_j$ 和 $B_j$ 指定 $ (1 \leq A_j \leq N; 1 \leq B_j \leq N) $。小猪城市 $1$ 总是与至少一个其他城市相连。

臭弹在小猪城市 $1$ 部署。每小时（包括第一小时），它有 $P/Q (1 \leq P \leq 1,000,000, 1 \leq Q \leq 1,000,000; P \leq Q) $ 的概率爆炸并污染它所在的城市。如果它没有爆炸，它会随机选择一条通往其他城市的道路并沿着它走，直到到达一个新城市。所有从一个城市出发的道路被选择的概率相同。

由于臭弹的随机性质，奶牛们想知道哪些城市最有可能被污染。给定小猪文明的地图以及臭弹在每个小时内爆炸的概率，计算每个城市被污染的概率。

例如，假设小猪文明由两个城市组成并且相连，臭弹从城市 $1$ 开始，每次进入一个城市时有 $\frac12$ 的概率爆炸：

1--2

我们有以下可能的臭弹路径（最后一个城市是终点城市）：

1: 1

2: 1-2

3: 1-2-1

4: 1-2-1-2

5: 1-2-1-2-1

等等。
要找到臭弹最终停留在城市 $1$ 的概率，我们可以将上述每条路径的概率相加（具体来说，就是上述列表中每一个奇数编号的路径）。选择第 $k$ 条路径的概率正好是 $(1/2)^k$ ——臭弹必须在前 $k-1$ 次不留在它的城市（每次概率为 $1-\frac12=\frac12$），然后在最后一个城市停留（概率为 $\frac12$）。

因此，我们在城市 $1$ 停留的概率由无穷级数 $\displaystyle\sum_{2\nmid k}\left(\frac12\right)^k$ 表示。当我们无限地求和这些项时，最终得到的概率恰好是 $\frac23$，大约为 $0.666666667$。这意味着在城市 $2$ 停留的概率是 $\frac13$，大约为 $0.333333333$。

## 输入格式

第 $1$ 行：四个用空格分隔的整数：$N,M,P,Q$。

第 $2$ 行到第 $M+1$ 行：第 $i+1$ 行描述一条道路，包含两个用空格分隔的整数：$A_j$ 和 $B_j$。

## 输出格式

第 $1$ 行到第 $N$ 行：在第 $i$ 行，输出城市 $i$ 被摧毁的概率，格式为浮点数。绝对误差最多为 $10^{-6}$ 的答案将被接受（注意，您应该输出至少 $6$ 位小数以满足此要求）。

## 输入输出样例 #1

### 输入 #1

```
2 1 1 2 
1 2 

```

### 输出 #1

```
0.666666667 
0.333333333 

```

## 说明/提示

感谢 @[Alpha](https://www.luogu.com.cn/user/87058) 贡献 Special Judge。





## 题解



**第一眼观察到，这是一个很明显的类似于马尔科夫网络的运动过程。因此，考虑根据概率列线性方程组求解。**

**朴素的想法： p\[i]\[j]  表示 从 i 出发 到 j 炸弹爆炸的概率，于是很容易得出一个点爆炸的的概率等同于当前立刻爆炸 + 走向邻居。 这种状态的大小是 n ^ 2 非常麻烦。**



**引入期望之后，定义 E\[i] 表示整个游戏过程中，访问节点 $i$ 的总期望次数。**

**注意这里是期望次数，而不是访问 i 的概率，因为我们考虑了炸弹爆炸的概率 p。游戏进行时间越长，游戏就越有可能结束。因此这里的期望次数与普通马尔科夫网络的无限的期望次数不一样，是趋近于一个有限的上界的。**


**再次重复：期望次数！！很关键！！**


推导过程如下：

根据期望的定义，我们可以把“总次数”拆解到每一个具体的时间步 $k$（$k = 0, 1, 2, \dots$）上。引入指示变量（Indicator Variable），如果第 $k$ 步走到了节点 $i$，计为 1，否则计为 0。那么：

$$E[i] = \sum_{k=0}^{\infty} P(\text{第 } k \text{ 步刚好站在节点 } i)$$

现在，我们将这个无穷级数的第一项（$k=0$，即游戏刚开始的瞬间）单独剥离出来，把剩下的项（$k \ge 1$）统一交给全概率公式由上一步转移过来：

$$E[i] = \underbrace{P(\text{第 } 0 \text{ 步在节点 } i)}_{\text{初始状态}} + \sum_{k=1}^{\infty} P(\text{第 } k \text{ 步在节点 } i)$$

对于 $k \ge 1$ 的部分，第 $k$ 步在 $i$ 的概率，必然是由第 $k-1$ 步在 $i$ 的邻居 $j$，并且成功存活转移过来的。所以可以展开为：

$$E[i] = P(\text{第 } 0 \text{ 步在节点 } i) + \sum_{k=1}^{\infty} \sum_{j \in adj(i)} P(\text{第 } k-1 \text{ 步在 } j) \times \frac{1-P}{deg(j)}$$

交换求和符号，把与 $k$ 无关的转移概率提到前面：

$$E[i] = P(\text{第 } 0 \text{ 步在节点 } i) + \sum_{j \in adj(i)} \frac{1-P}{deg(j)} \sum_{k=1}^{\infty} P(\text{第 } k-1 \text{ 步在 } j)$$

注意看后面那个关于 $k$ 的求和，如果令 $m = k-1$，那么当 $k$ 从 $1$ 到 $\infty$ 时，$m$ 刚好从 $0$ 到 $\infty$。所以后面那一坨 $\sum_{m=0}^{\infty} P(\text{第 } m \text{ 步在 } j)$ **恰好就是 $E[j]$ 的定义本身！**

于是，我们得到了一个**普适的、没有破坏任何规律的统一方程**：

$$E[i] = P(\text{第 } 0 \text{ 步在节点 } i) + \sum_{j \in adj(i)} E[j] \times \frac{1-P}{deg(j)}$$

此时，我们代入游戏的初始条件：**游戏永远从 1 号点开始**。

- 当 $i = 1$ 时，$P(\text{第 } 0 \text{ 步在节点 } 1) = 1$。
    
- 当 $i \neq 1$ 时，$P(\text{第 } 0 \text{ 步在节点 } i) = 0$。
    

**因而这个转移方程对于 1 节点，常数项会多出一个 1 这个非常关键。**


**利用 gauss 消元法求出 E\[i] 之后，乘以炸弹爆炸的概率 p，即得到最终的爆炸概率。**

**（这个公式有其内在的逻辑美感。停留在所有点的次数的期望相加，应该等同于游戏期望进行的步长，即炸弹爆炸的概率的 p 的倒数。 算出来的期望次数乘完 p 之后累加正好等于 1，符合所有概率相加等于 1 的条件。）**




## Code


**几个需要注意的点：常见的 gauss 消元优化。**
**!cnt\[i]\[adj] 直接 continue 要不然可能会出现 0 / 0 的情况产生 nan**


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <iomanip>

using namespace std;

const int maxN = 300;

int in[maxN + 10];
int cnt[maxN + 10][maxN + 10];

long double pro;
int n, m;
long double p, q;


const double zero = 1e-9;

struct Matrix {
    long double val[maxN + 10][maxN + 10];
    long double fac[maxN + 10];
    int n;

    void solve() {
        for (int column = 1; column <= n; column++) {
            if (abs(val[column][column]) <= zero) {
                long double cur_max = 0;
                int row_index = 0;
                for (int row = column + 1; row <= n; row++) {
                    if (abs(val[row][column]) > cur_max) {
                        cur_max = val[row][column];
                        row_index = row;
                    }
                }
                if (!row_index) continue;
                for (int i = 1; i <= n; i++) {
                    swap(val[column][i], val[row_index][i]);
                }
                swap(fac[column], fac[row_index]);
            }

            for (int row = column + 1; row <= n; row++) {
                long double q = -val[row][column] / val[column][column];
                for (int i = column; i <= n; i++) {
                    val[row][i] += val[column][i] * q;
                }
                fac[row] += fac[column] * q;
            }
        }

        for (int column = n; column; column--) {
            for (int row = column + 1; row <= n; row++) {
                fac[column] -= fac[row] * val[column][row];
            }
            fac[column] /= val[column][column];
        }

        cout << fixed << setprecision(12);
        for (int i = 1; i <= n; i++) {
            cout << fac[i] * pro << endl;
        }
    }

};

Matrix base;


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n >> m >> p >> q;
    base.n = n;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            base.val[i][j] = 0;
        }
        base.fac[i] = 0;
    }

    pro = p / q;

    int start, end;
    for (int i = 0; i < m; i++) {
        cin >> start >> end;
        in[start]++;
        in[end]++;
        cnt[start][end]++;
        cnt[end][start]++;
    }

    for (int i = 1; i <= n; i++) {
        for (int adj = 1; adj <= n; adj++) {
            if (i == adj) {
                base.val[i][adj] = 1;
                continue;
            }
            if (!cnt[i][adj]) continue;
            base.val[i][adj] = -(1 - pro) * (long double)cnt[i][adj] / in[adj];
        }
    }
    base.fac[1] = 1;

    base.solve();
    return 0;
}


```




































