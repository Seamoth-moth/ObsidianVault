


## 背包问题

背包DP是动态规划中解决**组合优化问题**的经典模型，核心思想是将问题抽象为：在**有限容量**下选择**若干物品**以达到最优目标（如最大价值、最小成本等）。

- **物品**：每个物品有重量 `w[i]` 和价值 `v[i]`
- **背包容量**：总承重限制 `C`
- **目标**：选择物品放入背包，使总价值最大（或满足其他目标）


### 0 - 1 背包 (最基础)

**特点**：每个物品只能选 **0次或1次**  
**状态定义**：`dp[j]` 表示容量为 `j` 的背包能装的最大价值  
**状态转移**：dp\[j] = max(dp\[j], dp\[j - w\[i]] + v\[i])
**关键**：**倒序**枚举容量（保证每个物品只选一次）

``` python
def zero_one_knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for i in range(len(weights)):
        for j in range(capacity, weights[i] - 1, -1):  # 倒序！
            dp[j] = max(dp[j], dp[j - weights[i]] + values[i])
    return dp[capacity]
```

注意这里最外层的循环是针对于weight 进行循环

#### Example:
给定一个正整数列，将其分成两部分，求两部分之差的绝对值最小的划分

**解法分析**
设数组总和为 `S`，问题转化为：
- 找到一个子集，其和尽可能接近 `S/2`
- 最小差值 = `S - 2 * max_sum`，其中 `max_sum` 是不超过 `S/2` 的最大子集和

**等价于 0-1 背包问题**：
- 背包容量 = `S/2`
- 物品重量 = 物品价值 = `nums[i]`
- 目标：求不超过容量的最大价值


**优化：二进制拆分。**

核心思路在于，将原数 n 拆成若干个通过线性组合能够表示 0 - n 的数依次进行 dp。
具体体现为 ： 1, 2, 2^2, 2^3, .... , n - 2 ^floor(log2(n)) 
注意这里并不是按 n & 1 进行拆分，因为这样的话会漏掉可行的情况。(例如 5
 = 101b 拆分会漏掉 2 和 3 的 情况)



**与树上dp 进行对比：**


| **特性**      | **树上背包（本质：分组背包）**   | **二进制拆分优化（本质：转化为 0-1 背包）**  |
| ----------- | ------------------- | --------------------------- |
| **选项间的关系**  | **互斥**（一棵子树只能选一种方案） | **独立且共存**（不同的包裹需要组合来凑出任意数量） |
| **期望的物理行为** | 打擂台选最优，**绝对不能**叠加   | 彼此组合，**必须允许**叠加             |
| **循环顺序**    | **先容量（倒序），再枚举组内选项** | **先枚举包裹，再容量（倒序）**           |
| **后果**      | 保证了同一组内的物品只能 选 1 个  | 保证了前一个包裹的状态能传递给后一个包裹        |





## 状态压缩DP / P1433 吃奶酪


### 题目描述

房间里放着 n 块奶酪。一只小老鼠要把它们都吃掉，问至少要跑多少距离？老鼠一开始在 (0,0) 点处。

### 输入格式

第一行有一个整数，表示奶酪的数量 n。
第 2 到第 (n+1) 行，每行两个实数，第 (i+1) 行的实数分别表示第 i 块奶酪的横纵坐标 xi​,yi​。

### 输出格式

输出一行一个实数，表示要跑的最少距离，保留 2 位小数。


### 思路

- 将起点视为第 `0` 号点，奶酪点编号为 `1` 到 `n`。
    
- 用二进制掩码 `mask` 表示已经访问的奶酪点集合，`dp[mask][i]` 表示从起点出发，访问了 `mask` 中的点，最后停在点 `i` 的最短路径长度。
- 
- 初始化：`dp[1<<(i-1)][i] = distance(0, i)`，即从起点直接到点 `i` 的距离。
    
- 状态转移：对于每个状态 `mask` 和当前最后点 `i`，枚举上一个点 `j`，要求 `j` 在 `mask` 中且 `j ≠ i`，则转移方程为：  
    `dp[mask][i] = min(dp[mask ^ (1<<(i-1))][j] + dist(j, i))`。
    
- 最终答案：`min(dp[(1<<n)-1][i])`，即访问所有点后停在任意点 `i` 的最短路径。



```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<pair<double, double>> points(n);
    for (int i = 0; i < n; i++) {
        cin >> points[i].first >> points[i].second;
    }

    if (n == 0) {
        printf("0.00\n");
        return 0;
    }

    // 计算奶酪点之间的距离
    vector<vector<double>> dist(n, vector<double>(n));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            double dx = points[i].first - points[j].first;
            double dy = points[i].second - points[j].second;
            dist[i][j] = sqrt(dx * dx + dy * dy);
        }
    }

    // 计算起点到各奶酪点的距离
    vector<double> start_dist(n);
    for (int i = 0; i < n; i++) {
        double dx = points[i].first;
        double dy = points[i].second;
        start_dist[i] = sqrt(dx * dx + dy * dy);
    }

    int total_states = 1 << n;
    const double INF = 1e20;
    vector<vector<double>> dp(total_states, vector<double>(n, INF));

    // 初始化：从起点直接到点 i
    for (int i = 0; i < n; i++) {
        dp[1 << i][i] = start_dist[i];
    }

    // 状态转移
    for (int mask = 1; mask < total_states; mask++) {
        for (int i = 0; i < n; i++) {
            if (!(mask & (1 << i))) continue; // 点 i 不在 mask 中
            int prev_mask = mask ^ (1 << i);
            if (prev_mask == 0) continue; // 只有一个点，已初始化
            for (int j = 0; j < n; j++) {
                if (!(prev_mask & (1 << j))) continue; // 点 j 不在 prev_mask 中
                dp[mask][i] = min(dp[mask][i], dp[prev_mask][j] + dist[j][i]);
            }
        }
    }

    double ans = INF;
    int full_mask = total_states - 1;
    for (int i = 0; i < n; i++) {
        ans = min(ans, dp[full_mask][i]);
    }

    printf("%.2lf\n", ans);
    return 0;
}
```



**注意几个问题：**
**1、循环时的索引**
**2、符号优先级问题。**
```cpp
if ((mask & (1 << j)) == 0) continue;
```
**不要写成**
```cpp
if (mask & (1 << j) == 0) continue;
```













