
![[Pasted image 20260724222129.png]]
![[Pasted image 20260724222137.png]]



## 题解：


这道题非常巧，重开（Reset）机制带来了一个看起来很棘手的**循环依赖**：你选择重开时所付出的代价，恰好就是你最终求的这个“期望总时间”本身！


**首先注意到原题目的数据范围非常小：n 最多只有 5000 ，而 trick 最多只有 50 个**

于是我们可以如下进行定义：$DP(i, k)$ 表示：处于第 $i$ 个 trick、已累计延误 $k$ 秒时，**为了最终成功破纪录，从当前状态开始还需要的最小期望剩余时间**。

注意这里用的是延误时间而不是总用时，因为一方面，总用时是没有上限的，不方便计算。另一方面，总用时是不确定的，期望体现为若干不同总用时 * 概率 的叠加，同样不好维护。



假设从游戏最开始（0 耗时、0 延误）玩到成功破纪录的**最佳期望总时间**是 $E$（这是我们要求的最终答案）。

如果在第 $i$ 个 trick 延误了 $k$ 秒后，你决定**直接重开**：

- 意味着你放弃当前这局，耗时 $0$ 秒回到起点。
    
- 回到起点后，你将面对的后续期望耗时就是 **$E$**。
    

所以在任何一个状态 $(i, k)$ 下，你永远有一个保底的决策——**重开**，其代价就是 $E$。

对于状态 $DP(i, k)$，你的决策是：

$$DP(i, k) = \min(\text{尝试挑战第 } i \text{ 个 trick 的期望时间}, E)$$



这时候我们会发现一个悖论：**我们在求 $DP$ 转移时需要用到 $E$，但起点 $DP(1, 0)$ 算出来的结果本身就是 $E$ 本身**




这种“自己依赖自己”的期望 DP，最标准的解题武器就是：**二分答案 $E$ + 倒推 DP 验证**！

- **单调性极强：** 假设的期望值 $M$ 越大，说明“重开”代价越高，你越倾向于硬着头皮继续玩；假设的 $M$ 越小，重开代价越低，你越频繁重开。
    
- **算法流程：**
    1. 二分猜一个期望总耗时 $M \in [n, \text{上界}]$。
    2. 把 $E = M$ 带入 DP 转移方程中。
    3. **从最后一个 trick（第 $m$ 个）倒着回推到第 1 个 trick**。
    4. 计算出游戏最开始的期望耗时 $E_{\text{calculated}}$。
    5. 如果 $E_{\text{calculated}} > M$，说明猜小了，抬高下界；反之降低上界。

总结来说，这道题的核心破局点就是：**用“累计延误时间 $k$”收敛状态空间，再用“二分答案 $E$”消除重开机制的循环依赖**。


**具体地，dp转移方程如下：**

**初始时刻 dp\[k]\[m + 1] = 0 if k <= r - n - 1 or mid otherwise
在之后，对于每个 trick 有 p 的概率成功 cost = dt + dp\[k]\[i +1]
有 p 的概率失败，cost = min(mid, dt + d + dp\[k + d]\[i + 1] (k + d <= r - n - 1) )
于是 dp\[k]\[i] = min(mid, p * cost +(1 - p) * cost)

**最终 tot_m = t\[0 -> 1] + dp\[0]\[1]**


**最后判断的时候：如果 tot_m > mid, 说明 mid 设置过小，导致算出来的 tot_m 偏大，需要调大 mid left = mid， 否则 right = mid**

二分求解即可。


**实现注意：**

**1、二分方向不要搞错**
**2、dp边界注意检查**



## Code


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <queue>
#include <iomanip>

using namespace std;

const int maxN = 5000;
int n, r, m;
const int maxM = 50;

struct Trick {
    int t;
    long double p;
    int cost;
};

long double thres = 1e-10;

Trick input[maxM + 10];

long double dp[maxN + 10][maxM + 10];


bool check(long double mid) {
    for (int i = 0; i <= maxN; i++) {
        if (i <= r - n - 1) dp[i][m + 1] = 0;
        else dp[i][m + 1] = mid;
    }

    int prev_t = n;
    for (int i = m; i >= 1; i--) {
        auto [t, p, cost] = input[i];
        for (int j = 0; j <= maxN; j++) dp[j][i] = mid;

        int dt = prev_t - t;
        for (int j = 0; j <= maxN; j++) {
            if (j > r - n - 1) break;
            long double pass_cost = dt + dp[j][i + 1];
            long double fail_cost = (j + cost > r - n - 1) ? mid : min(dt + dp[j + cost][i + 1] + cost, mid);
            long double fi = p * pass_cost + (1 - p) * fail_cost;

            dp[j][i] = min(dp[j][i], fi);
        }
        prev_t = t;
    }

    // for (int j = 0; j <= r - n + 1; j++) {
    //     for (int i = 1; i <= m + 1; i++) {
    //         cout << dp[j][i] << ' ';
    //     }
    //     cout << endl;
    // }


    long double final_m = input[1].t + dp[0][1];
    return (mid >= final_m);
}


void solve() {
    cin >> n >> r >> m;
    int t, cost;
    long double p;
    for (int i = 1; i <= m; i++) {
        cin >> t >> p >> cost;
        input[i] = { t, p, cost };
    }

    long double left = 0;
    long double right = 50000 * 5000;

    while (abs(right - left) > thres) {
        long double mid = (left + right) / 2;
        bool ans = check(mid);
        if (ans) {
            right = mid;
        }
        else {
            left = mid;
        }
    }

    cout << fixed << setprecision(16) << left << endl;
}





int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    solve();

    return 0;
}



```