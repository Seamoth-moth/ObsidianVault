

## 题目描述

有一个 $H \times W$ 的网格。网格中的每个格子被涂成黑色或白色。从上到下第 $i$ 行，从左到右第 $j$ 列的格子，如果 $S_i$ 的第 $j$ 个字符是 `#`，那么该格子是黑色；如果是 `.`，那么是白色。

Sunnuke 君可以任意次数地进行如下操作：

- 任选网格中的某一行或某一列，将该行或该列的所有格子的颜色反转（即，将黑色格子变成白色，将白色格子变成黑色）。

在操作结束后，Sunnuke 君会选择网格中的一个长方形。此时，所选长方形中的所有格子必须都是黑色。

若操作合理，Sunnuke 君能选择的长方形的最大面积是多少？

## 输入格式

输入以如下格式从标准输入中给出。

> $H$ $W$  
> $S_1$  
> $S_2$  
> $\vdots$  
> $S_H$

## 输出格式

输出 Sunnuke 君能选择的最大长方形的面积。

## 输入输出样例 #1

### 输入 #1

```
3 3
..#
##.
.#.
```

### 输出 #1

```
6
```

## 输入输出样例 #2

### 输入 #2

```
4 4
....
....
....
....
```

### 输出 #2

```
16
```

## 输入输出样例 #3

### 输入 #3

```
10 8
##...#.#
##...#.#
..###.#.
#.##.#.#
.#..#.#.
..##.#.#
##.#.#..
...#.#..
###.#.##
###..###
```

### 输出 #3

```
27
```

## 说明/提示

### 限制条件

- $2 \leq H \leq 2000$
- $2 \leq W \leq 2000$
- $|S_i| = W$
- $S_i$ 仅由 `#` 和 `.` 组成。

### 样例说明 1

如图所示，如果将第 1 行和第 3 列进行反转，则可以选出一个 $2 \times 3$ 的长方形。  
![](https://atcoder.jp/img/arc081/2995c3921ed4dffc8ee528b63b9c6118.png)

由 ChatGPT 5 翻译




## 题解：


**本题属于是一回生二回熟，见过一次之后，吃一堑长一智。**
**对于这种翻转问题，关键在于发现矩阵异或和的一些性质。**

**本题关键在于发现，如果最终能够贡献出长方形，那么一个 2 * 2 的方形内部的异或和一定是 0。并且可以证明，若干个这样的正方形链接在一起，一定可以经过操作变为纯色。**

**于是转化为经典的矩阵内部的最大 1 子矩阵问题，可以用动态规划连同单调栈优化。**


**实现中注意几个细节：**
**1、如果 w == 1 或者 h == 1 或者派生处的矩阵全是 0 （等价于原矩阵的任意一个 2 * 2 的小块的异或和都是 1），ans = max(h, w) 因为保底也能通过变换让一行或者一列变为纯色。**

**2、单调栈，出最高的同时，记录下左边的最左 idx，作为新入栈的元素的最左标记。**

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <deque>

using namespace std;

const int maxH = 2000;
const int maxW = 2000;

string input[maxH + 10];

int h, w;
int grid[maxH + 10][maxW + 10];
int height[maxW + 10];

int main() {
    cin >> h >> w;
    for (int i = 1; i <= h; i++) {
        cin >> input[i];
    }
    if (h == 1 || w == 1) {
        cout << h * w << endl;
        return 0;
    }

    int sum = 0;
    int ans = max(h, w);

    for (int i = 1; i < h; i++) {
        for (int j = 1; j < w; j++) {
            sum = 0;
            sum += (input[i][j - 1] == '.');
            sum += (input[i + 1][j - 1] == '.');
            sum += (input[i][j] == '.');
            sum += (input[i + 1][j] == '.');
            grid[i][j] = 1 - (sum & 1);
        }
    }

    for (int i = 1; i < h; i++) {
        for (int j = 1; j < w; j++) {
            if (grid[i][j] == 1) height[j]++;
            else height[j] = 0;
        }

        // for (int j = 1; j < w; j++) {
        //     cout << height[j] << ' ';
        // }
        // cout << endl;

        deque<pair<int, int>> dq;
        for (int j = 1; j < w; j++) {
            int last_idx = j;
            while (!dq.empty() && dq.back().second > height[j]) {
                ans = max(ans, (dq.back().second + 1) * (j - dq.back().first + 1));
                last_idx = dq.back().first;
                dq.pop_back();
            }
            if (height[j] != 0) {
                dq.push_back({ last_idx, height[j] });
            }
        }
        while (!dq.empty()) {
            ans = max(ans, (dq.back().second + 1) * (w + 1 - dq.back().first));
            dq.pop_back();
        }

    }

    cout << ans << endl;
    return 0;
}
```
































