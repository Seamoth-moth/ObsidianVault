

![[Pasted image 20260726210133.png]]
![[Pasted image 20260726210148.png]]






## **题解：**


**本题的关键思路在于建模的转化。**


假设最终放置好的蛋糕序列中：
- 如果第 $i$ 个蛋糕是 F，赋值为 $v_i = +1$；
- 如果第 $i$ 个蛋糕是 T，赋值为 $v_i = -1$。
    

如果 Chell 选择区间 $[l, r]$ 声明为 F（其余声明为 T），她犯错的总数等于：

$$\text{错误数} = (\text{区间外实际为 F 的数量}) + (\text{区间内实际为 T 的数量})$$

根据简单的集合运算，区间外实际为 F 的数量 = $\text{Total F} - \text{F}(l, r)$。

而区间内实际为 T 的数量 = $\text{T}(l, r)$。

所以：

$$\text{错误数} = \text{Total F} - (\text{F}(l, r) - \text{T}(l, r))$$

注意看括号里的 $\text{F}(l, r) - \text{T}(l, r)$，这不就是数组 $v$ 在区间 $[l, r]$ 上的**子段和** $\sum_{i=l}^r v_i$ 吗？

- **Chell 的目标**：在固定序列后，选择区间 $[l, r]$（或不选，即 $0$）来**最小化**错误数：
    
    $$\text{Chell 最少错误数} = \text{Total F} - \max\left(0, \max_{1 \le l \le r \le n} \sum_{i=l}^r v_i\right)$$
    
- **GLaDOS 的目标**：填补所有的 `N`（选 $+1$ 或 $-1$），使得上述“最少错误数”最大化。
    

也就是说：GLaDOS 要做的是填补 `N`，使得 **$(\text{F 的总数} - v \text{ 的最大子段和})$** 最大！





**这里为 F 和 T 赋值 + 1 和 - 1 的思路是非常巧妙的，尽管我们在其它题目中也应用过类似的技巧，但是从理解到学会，掌握，会用，还有很长的距离。**





既然题目变成了“在填补 `N` 的同时维护**最大子段和**”，我们就可以直接把 **Kadane 算法（求最大子段和的经典 DP）** 的状态塞进 DP 的维度里！

回忆 Kadane 算法，我们在遍历数组时需要维护两个量：
1. `cur`：**以当前位置结尾的最大后缀和**（必须 $\ge 0$）；
2. `mx`：**全局最大子段和**（必须 $\ge 0$）。
    

定义 $dp[i][cur][mx]$ 表示：

> 考虑前 $i$ 个蛋糕，当前**以 $i$ 结尾的最大后缀和为 $cur$**，且**前 $i$ 个蛋糕的最大子段和为 $mx$** 时，能够获得的**最大 F（即 $+1$）的数量**。


对于第 $i$ 个蛋糕，根据输入字符限制其赋值 $v_i \in \{+1, -1\}$（`T` 只能为 $-1$，`F` 只能为 $+1$，`N` 可以为 $+1$ 或 $-1$）：

对任意可达状态 $dp[cur][mx]$：

1. 算新的后缀和：$next\_cur = \max(0, cur + v_i)$；
2. 算新的最大子段和：$next\_mx = \max(mx, next\_cur)$；
3. 新的 F 计数：$next\_cnt = dp[cur][mx] + (1 \text{ if } v_i == +1 \text{ else } 0)$；
4. 更新转移：$next\_dp[next\_cur][next\_mx] = \max(next\_dp[next\_cur][next\_mx], next\_cnt)$
    
最后，遍历所有合法的终点状态 $(cur, mx)$，答案即为：

$$\text{Ans} = \max_{0 \le cur \le mx \le n} (dp[cur][mx] - mx)$$

## Code：


注意一些实现上的细节：
1、dp 数组滚掉一维，方面空间友好
2、注意 F 对应 +1  T对应 -1


```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

const int maxN = 500;
int n;
int dp[2][maxN + 10][maxN + 10];
string input;

const int negaINF = -1e8;

void pre() {
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j <= n; j++) {
            for (int z = 0; z <= n; z++) {
                dp[i][j][z] = negaINF;
            }
        }
    }
    dp[0][0][0] = 0;
}


void solve() {
    cin >> n;
    cin >> input;

    pre();

    int cur_idx = 0;
    for (int i = 1; i <= n; i++) {
        cur_idx++;
        cur_idx = (cur_idx & 1);
        int prev_idx = 1 - cur_idx;

        for (int cur = 0; cur <= i; cur++) {
            for (int mx = cur; mx <= i; mx++) {
                dp[cur_idx][cur][mx] = negaINF;
            }
        }

        for (int cur = 0; cur <= n;cur++) {
            for (int mx = cur; mx <= n; mx++) {
                if (dp[prev_idx][cur][mx] == negaINF) continue;
                if (input[i - 1] == 'F' || input[i - 1] == 'N') {
                    int new_cur = max(0, cur + 1);
                    int new_mx = max(mx, new_cur);
                    dp[cur_idx][new_cur][new_mx] = max(dp[cur_idx][new_cur][new_mx], dp[prev_idx][cur][mx] + 1);
                }
                if (input[i - 1] == 'T' || input[i - 1] == 'N') {
                    int new_cur = max(0, cur - 1);
                    int new_mx = max(mx, new_cur);
                    dp[cur_idx][new_cur][new_mx] = max(dp[cur_idx][new_cur][new_mx], dp[prev_idx][cur][mx]);
                }
            }
        }
    }

    int ans = 0;
    for (int cur = 0; cur <= n; cur++) {
        for (int mx = cur; mx <= n; mx++) {
            if (dp[cur_idx][cur][mx] == negaINF) continue;
            ans = max(ans, dp[cur_idx][cur][mx] - mx);
        }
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












