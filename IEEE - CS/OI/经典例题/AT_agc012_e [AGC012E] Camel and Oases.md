

## 题目描述

有 $N$ 个绿洲沿数轴排列，第 $i$ 个绿洲在坐标 $x_i$ 处。

骆驼想要访问所有这些绿洲。初始时骆驼有体积为 $V$ 的驼峰。将当前驼峰的体积记为 $v$，骆驼最多可储存 $v$ 单位的水。骆驼只能在绿洲补充水。每次在绿洲补水可以将水加满至当前最大容量，每个绿洲可以无数次补水。

骆驼有两种移动方式：步行或跳跃。

- 步行时，骆驼若走 $d$ 距离，则消耗 $d$ 单位水。水量不能为负。
- 只要当前水量 $v>0$，骆驼可以通过跳跃移动到数轴上任何一点。跳跃后，驼峰体积变为 $\left\lfloor v/2 \right\rfloor$（向下取整），水量归零。

请你判断，对每一个 $i=1,2,\dots,N$，如果从第 $i$ 个绿洲出发，是否可以访问所有绿洲。对于每个出发点，输出`Possible`（可以）或`Impossible`（不可以）。

## 输入格式

输入为：

> $N\ V\ x_1\ x_2\ \ldots\ x_N$

## 输出格式

输出 $N$ 行，第 $i$ 行为从第 $i$ 个绿洲出发能否访问所有绿洲。
能则输出 `Possible`，否则输出 `Impossible`。

## 输入输出样例 #1

### 输入 #1

```
3 2
1 3 6
```

### 输出 #1

```
Possible
Possible
Possible
```

## 输入输出样例 #2

### 输入 #2

```
7 2
-10 -4 -2 0 2 4 10
```

### 输出 #2

```
Impossible
Possible
Possible
Possible
Possible
Possible
Impossible
```

## 输入输出样例 #3

### 输入 #3

```
16 19
-49 -48 -33 -30 -21 -14 0 15 19 23 44 52 80 81 82 84
```

### 输出 #3

```
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Possible
Impossible
Impossible
Impossible
Impossible
```

## 说明/提示

## 限制

- $2\le N, V\le 2\times 10^5$
- $-10^9\le x_1 < x_2 <\ldots < x_N\le 10^9$
- $V$、$x_i$ 均为整数

## 样例说明1

如样例1所示，可以如下移动： 
- 从第 1 个绿洲步行到第 2 个绿洲，水用完。
- 在第 2 个绿洲补满水（容量 $2$）。
- 从第 2 个绿洲跳跃到第 3 个绿洲，水清零，驼峰体积变为 $1$。

## 样例说明2

同一个绿洲可以反复到达。

由 ChatGPT 5 翻译



## 题解

**很容易看出，原问题可以转化为若干连通块的拼合问题。问题在于怎么处理这个拼合。**

**关键在于将拼合转化为左侧和右侧两个部分。就像我之前说过的，如果dp的空间不够用，那就多开数组，新增含义。**

**left\[mask] 表示从左开始使用 mask 包含的步长能够走到的最靠右端。 right\[mask] 对称定义。**

**于是，一个点可以抵达当且仅当 存在mask 使得 点的连通块 ∪ left\[mask] ∪ right\[U/mask] = 全集。**


**一些小优化：初始情况，只处理连通块，不处理每个点。**
**对于每个固定的 left， 预处理所有 mask 里能够抵达的最靠右的位置。**


**一些注意事项：**
**边界条件：dp的过程中用 max 和min 加以限制。**
**jump_pre 的时候   right_min\[i] = n + 2 初始化为 大于 n + 1 的数， 因为 n + 1 用于表示右边不分到任何步数的情况。 n + 2 才能表示左侧情况不存在。**
**切记切记。这个地方坑了我好久。**


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

int n, v;
const int maxN = 2e5;
const int maxV = 2e5;
const int maxS = 20;

int input[maxN + 10];

int left_limit[22][maxN + 10];
int right_limit[22][maxN + 10];

int cnt = 0;
int dp_left[(1 << maxS) + 10];
int dp_right[(1 << maxS) + 10];

void process(int step, int index) {
    int left_index = 1;
    int right_index = 1;
    for (int i = 1; i <= n; ) {
        int j = i;
        while (j <= n && input[j] - input[right_index] <= step) {
            right_index = j; j++;
        }
        for (int c = i; c < j; c++) {
            left_limit[index][c] = left_index;
            right_limit[index][c] = right_index;
        }
        left_index = j; right_index = j; i = j;
    }
}

void dp_pre() {
    for (int state = 0; state < (1 << cnt); state++) {
        dp_left[state] = 0;
        dp_right[state] = n + 1;
    }

    for (int state = 1; state < (1 << cnt); state++) {
        for (int j = 0; j < cnt; j++) {
            if (state & (1 << j)) {
                // cout << "state:" << state << " j:" << j << " " << dp_left[state] << " " << dp_right[state] << endl;
                dp_left[state] = max(dp_left[state], right_limit[j + 1][min(dp_left[state - (1 << j)] + 1, n)]);
                dp_right[state] = min(dp_right[state], left_limit[j + 1][max(dp_right[state - (1 << j)] - 1, 1)]);
                // cout << "state:" << state << " j:" << j << " " << dp_left[state] << " " << dp_right[state] << endl;
            }
        }
    }
}

int right_min[maxN + 10];

void jump_pre() {
    for (int i = 0; i <= n; i++) {
        right_min[i] = n + 2;
    }

    int tot = (1 << cnt) - 1;
    for (int i = 0; i < (1 << cnt); i++) {
        right_min[dp_left[i]] = min(right_min[dp_left[i]], dp_right[tot - i]);
        // cout << "state:" << i << " " << dp_left[i] << " " << dp_right[tot - i] << endl;
    }



    for (int i = n - 1; i >= 0; i--) {
        right_min[i] = min(right_min[i], right_min[i + 1]);
    }

    // cout << " here" << endl;
    // for (int i = 1; i <= n; i++) {
    //     cout << i << "  " << right_min[i] << endl;
    // }
}

int part = 0;
int belong[maxN + 10];
int belong_left[maxN + 10];
int belong_right[maxN + 10];
int valid[maxN + 10];

int main() {
    cin >> n >> v;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
    }

    int copy = v;
    while (true) {
        process(copy, cnt);
        if (copy == 0) break;
        copy = copy / 2; cnt++;
    }

    dp_pre();

    int prev_left = -1;
    for (int i = 1; i <= n; i++) {
        if (prev_left != left_limit[0][i]) {
            prev_left = left_limit[0][i];
            part++;
            belong_left[part] = left_limit[0][i];
            belong_right[part] = right_limit[0][i];
        }
        belong[i] = part;
    }

    jump_pre();

    // for (int i = 0; i <= cnt; i++) {
    //     for (int j = 1; j <= n;j++) {
    //         cout << left_limit[i][j] << " " << right_limit[i][j] << " ";
    //     }
    //     cout << endl;
    // }

    // for (int i = 1; i <= n; i++) {
    //     cout << right_min[i] << " ";
    // }
    // cout << endl;

    // for (int i = 1; i < (1 << cnt); i++) {
    //     cout << i << " " << dp_left[i] << " " << dp_right[i] << endl;
    // }

    for (int i = 1; i <= part; i++) {
        if (right_min[belong_left[i] - 1] <= 1 + belong_right[i]) {
            valid[i] = 1;
        }
    }

    for (int i = 1; i <= n; i++) {
        if (valid[belong[i]]) {
            cout << "Possible" << endl;
        }
        else {
            cout << "Impossible" << endl;
        }
    }

    return 0;
}



```























