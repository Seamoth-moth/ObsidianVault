

## CDQ 分治

面对三维区间查询，普通的线段树、树状数组往往是一维的。如果是三维，硬写“三维线段树”不仅代码量爆炸，空间复杂度 $O(N^3)$ 也会直接让你 MLE。

这时候就要请出由我国著名竞赛选手陈丹琦在高中阶段提出的 **CDQ 分治** 了。它的核心超能力是：**通过“离线”加“分治”，把高维度的限制，一层一层剥离掉，实现降维打击。**

为了理解它，我们先看一个经典的 **三维偏序（3D Inversion）** 问题：

> 给你 $N$ 个元素，每个元素有三个属性 $(a_i, b_i, c_i)$，求有多少对 $(i, j)$ 满足 $a_i \le a_j$ 且 $b_i \le b_j$ 且 $c_i \le c_j$。

CDQ 分治是这样干掉这三个维度的：

### 1. 第一维（$a$ 轴）：全局排序

我们把所有元素按照 $a$ 从小到大排个序。排序后，只要满足位置下标 $i < j$，就**天然保证**了 $a_i \le a_j$。第一维限制解除！

### 2. 第二维（$b$ 轴）：分治（Divide and Conquer）

像归并排序一样，我们把当前区间 `[L, R]` 斩成两半：`[L, mid]` 和 `[mid + 1, R]`。

由于全局按 $a$ 排过序，**左半边的所有 $a$ 统统 $\le$ 右半边的所有 $a$**。

此时，我们只考虑**左半边对右半边的贡献**（即 $i \in [L, mid], j \in [mid + 1, R]$ 的情况），区间内部的贡献交给子递归去算。

接下来，我们将左半边和右半边**分别按照 $b$ 轴从小到大排序**（在归并排序的 merge 过程中自然实现）。

### 3. 第三维（$c$ 轴）：双指针 + 树状数组

现在，左、右两半边各自内部的 $b$ 都是有序的，且左边的 $a$ 永远小于右边的 $a$。

我们用双指针同时扫描左边和右边：

- 当遍历到右边的元素 $j$ 时，把左边所有满足 $b_i \le b_j$ 的元素 $i$ 挑出来。
    
- 怎么处理它们的 $c_i$ 呢？把 $c_i$ 当作下标，扔进一个一维的**树状数组**里。
    
- 此时，树状数组里存的，全都是 $a$ 比 $j$ 小、且 $b$ 也比 $j$ 小的元素。我们直接在树状数组里查询 $\le c_j$ 的前缀和，就得到了满足全部三维条件的数量！
    

**看明白了吗？CDQ 的精髓在于：利用分治把空间切开，让左边天然在第一维压制右边；再利用归并排序让第二维有序；最后退化成一个最简单的一维树状数组处理第三维。**


**然而 cdq 分治不仅仅局限于三维偏序。任何涉及到左右区间合并，递归查询统计贡献答案的都可以用 cdq 分治。**











## 例题： CF1010E

Natasha was already going to fly back to Earth when she remembered that she needs to go to the Martian store to buy Martian souvenirs for her friends.

It is known, that the Martian year lasts xmax months, month lasts ymax days, day lasts zmax seconds. Natasha also knows that this store works according to the following schedule: 2 months in a year were selected: xl and xr (1≤xl≤xr≤xmax), 2 days in a month: yl and yr (1≤yl≤yr≤ymax) and 2 seconds in a day: zl and zr (1≤zl≤zr≤zmax). The store works at all such moments (month x, day y, second z), when simultaneously xl≤x≤xr, yl≤y≤yr and zl≤z≤zr.

Unfortunately, Natasha does not know the numbers xl,xr,yl,yr,zl,zr.

One Martian told Natasha: "I went to this store (n+m) times. n times of them it was opened, and m times — closed." He also described his every trip to the store: the month, day, second of the trip and whether the store was open or closed at that moment.

Natasha can go to the store k times. For each of them, determine whether the store at the time of the trip is open, closed, or this information is unknown.

**Input**

The first line contains 6 integers xmax, ymax, zmax, n, m, k (1≤xmax,ymax,zmax≤105, 1≤n≤105, 0≤m≤105, 1≤k≤105) — number of months in a year, days in a month, seconds in a day, times when the store (according to a Martian) was opened, when it was closed and Natasha's queries.

The i-th of the next n lines contains 3 integers xi, yi, zi (1≤xi≤xmax, 1≤yi≤ymax, 1≤zi≤zmax) — month, day and second of i-th time, when the store, according to the Martian, was opened.

The i-th of the next m lines contains 3 integers xi, yi, zi (1≤xi≤xmax, 1≤yi≤ymax, 1≤zi≤zmax) — month, day and second of i-th time, when the store, according to the Martian, was closed.

The i-th of the next k lines contains 3 integers xi, yi, zi (1≤xi≤xmax, 1≤yi≤ymax, 1≤zi≤zmax) — month, day and second of i-th Natasha's query.

**Output**

If the Martian was mistaken and his information about when the store is open and when it is closed is inconsistent, print a single line "INCORRECT" (without quotes).

Otherwise, print the first line "CORRECT" (without quotes). Next output k lines: in i-th of them, output an answer to i-th Natasha's query: "OPEN" (without quotes), if the store was opened at the moment of this query, "CLOSED" (without quotes), if it was closed, or "UNKNOWN" (without quotes), if this information can not be determined on the basis of available data.













## 题解：


题目给了一个三维空间，有 $n$ 个“合法的点”（必须包含），$m$ 个“非法的点”（不能包含）。我们要找一个三维超矩形（长方体），把所有合法点圈进去，同时不漏进任何一个非法点。

#### 阶梯 1：确定“底线”

既然长方体必须包含所有 $n$ 个合法点，那么这个长方体**至少**得有多大？

一定是这 $n$ 个点的**最小外接矩形（Minimum Bounding Box, 简称 MBB）**。

我们可以直接通过求 $n$ 个点在 $x, y, z$ 三个维度上的最大最小值，确定一个核心区域 $B$：

$$B = [X_{min}, X_{max}] \times [Y_{min}, Y_{max}] \times [Z_{min}, Z_{max}]$$

- **非法检查**：如果有任何一个 $m$ 中的非法点已经掉进了这个底线区域 $B$ 里，那完蛋了，无论如何也绕不开它，直接输出 `INCORRECT`。
    

#### 阶梯 2：对询问点 $Q(x_q, y_q, z_q)$ 的分类讨论

如果核心区域 $B$ 是合法的，我们来审视每一个询问点 $Q$：

1. **如果是 `OPEN`**：如果 $Q$ 本身就在 $B$ 里面，那它必定被包含，直接就是 `OPEN`。
    
2. **如果是 `CLOSED` 或 `UNKNOWN`**：如果 $Q$ 在 $B$ 外面，为了让长方体包含 $Q$，我们**必须被迫把核心区域 $B$ 扩大**，变成一个刚好能吞下 $B$ 和 $Q$ 的新大长方体 $B'$。
    
    - 这个新长方体 $B'$ 的边界很容易算：$X$ 轴方向变成 $[\min(X_{min}, x_q), \max(X_{max}, x_q)]$，$Y$ 和 $Z$ 轴同理。
        

**核心结论：** * 如果这个被迫扩大的新长方体 $B'$ 里面**包含了解析度内的任何一个非法点 $P$**，说明要吞下 $Q$ 就一定会把毒药（非法点）也吞下去。所以 $Q$ 永远不可能合法，它必须是 `CLOSED`。

- 如果 $B'$ 里面**干干净净，一个非法点也没有**，那我们只要把长方体正好设为 $B'$ 即可，所以 $Q$ 可以是 `OPEN`（或者缩回 $B$ 就是 `CLOSED`），即 `UNKNOWN`。
    

#### 最终问题转化

这道题的核心冲突变成了：**给你 $m$ 个三维空间中的静态点（非法点），有 $k$ 次询问，每次询问一个三维区间 $B'$，问这个区间内是否存在至少一个非法点。**

这，就是标准的 **三维区域查询（3D Range Query）** 问题。



### 如何用 CDQ 分治的思想来做这道题？

回到 CF 1010E。我们面对的不是点和点的偏序，而是**点和区间的包含关系**。

区间查询 $[X_l, X_r] \times [Y_l, Y_r] \times [Z_l, Z_r]$ 看起来像是一个“三维前缀和”的差分。

### 离线思维：把“点”和“询问”混在一起

在 CDQ 的世界里，我们不把“非法点”和“询问”分开看，而是把它们都看作是空间里的“事件”：

- **事件 A（赋值点）**：在 $(x_p, y_p, z_p)$ 处有一个非法点，权值为 1。
    
- **事件 B（查询点）**：我们需要查询区间。如果你学过二维前缀和/差分，就知道一个三维区间的查询，可以拆成 **8 个三维前缀矩形** $[0, X] \times [0, Y] \times [0, Z]$ 的容斥加减。
    

一旦拆成前缀查询，问题就变成了：**求有多少个非法点满足 $x_p \le X$ 且 $y_p \le Y$ 且 $z_p \le Z$**。

这不就完美的变成了上面介绍的**标准三维偏序**了吗？！

### 具体的思考步骤：

1. 收集所有的 $m$ 个非法点，它们是只贡献、不被查询的“修改源”。
    
2. 收集 $k$ 个询问。对每个询问，根据它被迫扩张出的 $B'$ 矩形，利用容斥原理拆成 8 个前缀查询事件（带上容斥系数 $+1$ 或 $-1$），并记录它们属于哪一个原始询问。
    
3. 把所有的“点”和“前缀查询”塞进同一个大数组里，按照第一维（$X$ 坐标）进行全局排序。
    
4. 套用 CDQ 分治的模版：
    
    - 递归分治。
        
    - 在左半边遇到“点”时，在归并第二维（$Y$）的同时，将其 $Z$ 坐标加入树状数组。
        
    - 在右半边遇到“查询”时，去树状数组里查满足 $\le Z$ 的点数，并把结果叠加回它所属的原始询问里。
        
5. 最终，检查每个询问的总计数。如果计数不为 0，说明区间内有非法点，该询问答案为 `CLOSED`；否则为 `UNKNOWN`。
    

这种“CDQ 分治 + 容斥拆点”的技巧，是通往 Codeforces 紫题（Master 级别）标准的数据结构大招。你可以先在草稿纸上画一下三维区间怎么拆成 8 个前缀点，理顺一下事件的结构体该怎么写。这个结构想通了，代码写起来会非常顺手！



## Code


**实现注意一些细节：**
**1、数组一定要开足够大**
**2、对于一个询问，是允许包括相同的点。所以对 x 排序的时候，表示插值的事件一定要排在表示询问的时间后面。**
**3、树状数组索引不能为 0，因此索引必须加一个偏移量。**
**4、可能会出现非常阴险的，cdq数组里一个也没有的情况，这时候调用的函数是 cdq(0, -1), 如果写法不是 l >= r 就会进入死循环。**
**5、每一次分治完，如果暴力清空树状数组，复杂度会爆炸。需要重新跑一遍左半序列的指针，减去左半序列的贡献。**



```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <set>

using namespace std;

const int maxN = 1e5;
const int maxM = 1e5;
const int maxK = 1e5;
const int maxL = 1e5;

int xmax, ymax, zmax;
int n, m, k;

int kxmin = 1e5; int kymin = 1e5; int kzmin = 1e5;
int kxmax = -1; int kymax = -1; int kzmax = -1;

int tree[maxL * 2 + 10];

int lowBit(int n) {
    return n & -n;
}

void add(int n, int val) {
    n += 1;
    while (n < maxL + 5) {
        tree[n] += val;
        n += lowBit(n);
    }
}

int query(int n) {
    n += 1;
    int ans = 0;
    while (n) {
        ans += tree[n];
        n -= lowBit(n);
    }
    return ans;
}


struct event {
    int x;
    int y;
    int z;
    int type;
    int id;
    int flag = 0;
};

event res[maxN * 10 + 10];
vector<event> input;
int q[maxN + 10];
const int INF = 1e7;

void cdq(int l, int r) {
    if (l == r) return;
    int mid = (l + r) / 2;
    cdq(l, mid);
    cdq(mid + 1, r);

    int i = l;
    for (int j = mid + 1; j <= r; j++) {
        while (i <= mid && input[i].y <= input[j].y) {
            if (input[i].type == 0) add(input[i].z, 1);
            i++;
        }
        if (input[j].type == 1) {
            auto tmp = query(input[j].z);
            q[input[j].id] += input[j].flag * tmp;
        }
    }

    for (int t = l; t < i; t++) {
        if (input[t].type == 0) add(input[t].z, -1);
    }

    i = l;
    int cur = i;
    for (int j = mid + 1; j <= r; j++) {
        while (i <= mid && input[i].y <= input[j].y) {
            res[cur] = input[i];
            i++; cur++;
        }
        res[cur] = input[j];cur++;
    }
    while (i <= mid) {
        res[cur] = input[i]; i++; cur++;
    }

    for (int i = l; i <= r; i++) {
        input[i] = res[i];
    }
}




int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> xmax >> ymax >> zmax >> n >> m >> k;
    int x, y, z;
    for (int i = 0; i < n; i++) {
        cin >> x >> y >> z;
        kxmax = max(kxmax, x);
        kxmin = min(kxmin, x);
        kymax = max(kymax, y);
        kymin = min(kymin, y);
        kzmax = max(kzmax, z);
        kzmin = min(kzmin, z);
    }

    for (int i = 0; i < m; i++) {
        cin >> x >> y >> z;
        if (kxmin <= x && x <= kxmax && kymin <= y && y <= kymax && kzmin <= z && z <= kzmax) {
            cout << "INCORRECT" << endl;
            return 0;
        }
        input.push_back({ x, y, z, 0, i, 0 });
    }
    cout << "CORRECT" << endl;

    // cout << kxmin << ' ' << kymin << ' ' << kzmin << endl;

    for (int i = 1; i <= k; i++) {
        cin >> x >> y >> z;
        if (kxmin <= x && x <= kxmax && kymin <= y && y <= kymax && kzmin <= z && z <= kzmax) {
            q[i] = -INF;
        }
        else {
            int tmp_x_min = min({ x, kxmin, kxmax });
            int tmp_x_max = max({ x, kxmin, kxmax });
            int tmp_y_min = min({ y, kymin, kymax });
            int tmp_y_max = max({ y, kymin, kymax });
            int tmp_z_min = min({ z, kzmin, kzmax });
            int tmp_z_max = max({ z, kzmin, kzmax });

            input.push_back({ tmp_x_max, tmp_y_max, tmp_z_max, 1, i, 1 });
            input.push_back({ tmp_x_max, tmp_y_max, tmp_z_min - 1, 1, i, -1 });
            input.push_back({ tmp_x_max, tmp_y_min - 1, tmp_z_max, 1, i, -1 });
            input.push_back({ tmp_x_min - 1, tmp_y_max, tmp_z_max, 1, i, -1 });
            input.push_back({ tmp_x_min - 1, tmp_y_min - 1, tmp_z_max, 1, i, 1 });
            input.push_back({ tmp_x_max, tmp_y_min - 1, tmp_z_min - 1, 1, i, 1 });
            input.push_back({ tmp_x_min - 1, tmp_y_max , tmp_z_min - 1, 1, i, 1 });
            input.push_back({ tmp_x_min - 1, tmp_y_min - 1, tmp_z_min - 1, 1, i, -1 });
        }
    }

    sort(input.begin(), input.end(), [&](event& a, event& b) {
        if (a.x == b.x) return a.type < b.type;
        return a.x < b.x;
        });

    cdq(0, input.size() - 1);
    for (int i = 1; i <= k; i++) {
        if (q[i] == -INF) cout << "OPEN\n";
        else if (q[i] > 0) cout << "CLOSED\n";
        else cout << "UNKNOWN\n";
    }
    return 0;
}




```













