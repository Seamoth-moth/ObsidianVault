

## P4375 \[USACO18OPEN] Out of Sorts G

### 题目描述

留意着农场之外的长期职业生涯的可能性，奶牛 Bessie 开始在不同的在线编程网站上学习算法。

她到目前为止最喜欢的算法是“冒泡排序”。以下是 Bessie 最初的对长度为 $N$ 的数组 $A$ 进行排序的代码实现：

```
sorted = false
while (not sorted):
   sorted = true
   moo
   for i = 0 to N-2:
      if A[i+1] < A[i]:
         swap A[i], A[i+1]
         sorted = false
```

显然，代码中的 `moo` 指令的作用只是输出“moo”。奇怪的是，Bessie 似乎执着于在她的代码中的不同位置使用这个语句。

在用若干个数组测试了她的代码之后，Bessie 观察到一个有趣的现象：大的元素很快就会被拉到数组末尾，而小的元素需要很长时间“冒泡”到数组的开头（她怀疑这就是这个算法得名的原因）。为了实验和缓解这一问题，Bessie 修改了她的代码，使代码在每次循环中向前再向后各扫描一次，从而无论是大的元素还是小的元素在每一次循环中都有机会被拉较长的一段距离。她的代码现在是这样的：

```
sorted = false
while (not sorted):
   sorted = true
   moo
   for i = 0 to N-2:
      if A[i+1] < A[i]:
         swap A[i], A[i+1]
   for i = N-2 downto 0:
      if A[i+1] < A[i]:
         swap A[i], A[i+1]
   for i = 0 to N-2:
      if A[i+1] < A[i]:
         sorted = false
```

给定一个输入数组，请预测 Bessie 修改后的代码会输出多少次“moo”。

### 输入格式

输入的第一行包含 $N$（$1 \leq N \leq 100,000$）。接下来的 $N$ 行描述了 $A[0] \ldots A[N-1]$，每个数都是一个范围在 $0 \ldots 10^9$ 的整数。输入数据不保证各不相同。

### 输出格式

输出“moo”被输出的次数。

### 输入输出样例 #1

#### 输入 #1

```
5
1
8
5
3
2
```

#### 输出 #1

```
2
```



### 题解

这个题的思路很巧妙。

**首先：正常冒泡的次数是多少？**
**答案是 max {1，每个数前面有几个比它大}**

**Ans 大于等于 max {1，每个数前面有几个比它大} 是很好理解的。因为每一次冒泡，都会把位于一个数前面的一个数挪到它后面去。这是显然的。**
**又经过  max {1，每个数前面有几个比它大} 次后，对于任意一个数，前面的数均小于它，这是排序完成的充要条件，因此 Ans =  max {1，每个数前面有几个比它大}** 


**那么，这个题中次数是多少？**

**答案是 max{前?个位置上值>?的数有多少个，1}**

**离散化之后，对于任意一个区间 \[1, i] 其中有 k < i 个比 i 小的数每一次向前冒泡都会把一个大于i数分离这个区间，向后冒泡又会把一个小于 i 的数带回这个区间。**
**又经过  max {1，每个数前面有几个比它大} 次后，对于任意一个区间，前面的数均属于它，这是排序完成的充要条件，因此 Ans =  max {1，每个数前面有几个比它大}** 


同时我们也可以通过严格的数学论证说明，双冒泡比正常冒泡用的次数一定少。

这是真正的神犇写出来的极简代码：

``` cpp
#include <iostream>
#include <vector>
#include <map>
#include <algorithm>

struct data {
    int value;
    int index;
};

  
int main() {
    int n;
    std::cin >> n;
    std::vector<data> a(n);
    for (int i = 0; i < n; ++i) {
        std::cin >> a[i].value;
        a[i].index = i + 1;
    }

    std::sort(a.begin(), a.end(), [](const data& d1, const data& d2) {
        if (d1.value == d2.value) {
            return d1.index < d2.index;
        }
        return d1.value < d2.value;
        });

  

    std::vector<int> visited(n + 1, 0);
    int ans = 1;
    int current = 0;
    for (int i = 1; i <= n; ++i) {
        if (a[i - 1].index > i) {
            ++current;
        }
        if (visited[i]) {
            current--;
        }
        ans = std::max(ans, current);
        visited[a[i - 1].index] = 1;
    }

    std::cout << ans << std::endl;
    return 0；
}
```





## **最小圆覆盖算法**


**给定平面上的 n 个点和R，如何判断所有点是否能被一个半径为 R 的圆覆盖。**


### 算法原理

最小圆有一个重要性质：**最小覆盖圆由点集中的最多三个点决定**。

**详细证明如下：（By seamoth）**
**对于任意3个点组成的三角形，三线共点视为钝角三角形，钝角与直角三角形的最小覆盖圆半径是最长边的一半，而锐角三角形最小覆盖圆半径是外接圆半径，同时该半径大于任意一条锐角三角形边长的一半。**

对于一个点集中任意3个点组成三角形的最小覆盖圆半径中最大的那一条：

**1、如果其为直角三角形或钝角三角形**，固定最长边的两个点任取一个其他点，不可能形成锐角三角形，否则形成的锐角三角形外接圆半径大于最长边的一半。矛盾。故所有点都在以最长边为直径的圆内部。

**2、如果其为锐角三角形，**

![[锐角三角形图示.jpg]]


**如果有点存在于蓝色部分，则与相对应的顶点形成的三角形最小覆盖圆半径更大。**
**如果有点处在红色部分，则与对应顶点以及任意一个相邻顶点形成的三角形的最小覆盖圆半径更大。**
**如果有点处在黑色部分，则被圆覆盖。**


**因此所有情况下，点集的最小覆盖圆半径至多由3个点决定。**


也就是说，最终圆的边界上至少有两个点，且如果边界上有两个点，则它们一定是圆的一条直径的两个端点；如果边界上有三个点，则圆心是这三个点构成的三角形的外心（且三角形为锐角三角形，否则最小圆仍由最远两点决定）。这个性质是算法递归的基础。

随机增量算法的基本思路是：

1. 将点集随机打乱顺序。
    
2. 依次将每个点加入当前已经构造好的圆中，并动态调整圆，使得它始终能覆盖已加入的所有点。
    
3. 如果新加入的点已经在当前圆内，则圆不变；否则需要重新构造一个能覆盖所有已有点且包含该新点的最小圆。
    

**关键点在于：当新点 p 在当前圆外时，新的最小圆一定经过 p，并且 p 是边界点。此时问题转化为：在已有点中找一个能覆盖它们且以 p 为边界点的最小圆。这可以通过递归调用一个子算法来实现，该子算法固定一个或两个边界点，逐步缩小问题规模。**


### 正确的递归算法（Welzl算法）

我们定义三个递归函数，分别对应固定0个、1个、2个边界点的情况。主函数调用固定0个点的版本。
**（实际操作中，这三个递归函数可以合并为一个递归函数。）**


注意一下的所有函数，为了确保结果能够覆盖所有圆，其算法都是从打乱的序列中取出一个点来，先递归计算后续点的结果，然后考虑取出的点是否在结果圆内。如果在的话直接通过，不在的话再重新返工计算。

**注意以下两个重要的事实：**
**1、每个函数内部摘出一个点递归调用的都是自己。如果需要调用下一层，一定是因为新的摘除的点是 （其他点 + 已经摘除的点 + 自己） 组成的点集的边界决定点。**
**2、一个点集最多由3个点决定边界。故最后一层，{P, a, b,c } 的最小覆盖圆一定是点 a, b, c组成三角形的外接圆。不需要再担心 P 中的点不在三角形ABC的外接圆内部。**


#### 1. 主函数 `min_circle(P)`

- 输入：点集 P。
- 输出：覆盖 P 的最小圆。
    
- 步骤：
    - 如果 P 为空，返回一个退化的圆（例如圆心任意，半径0）。
    - 随机打乱 P 的顺序。
    - 取第一个点 p，递归计算剩余点的最小圆 C=min_circle(P∖{p})
    - 如果 p 在 C 内，则返回 C；否则，返回 `min_circle_with_point(P \setminus \{p\}, p)`，即固定 p 在边界上，再求覆盖剩余点的最小圆。
        

#### 2. 辅助函数 `min_circle_with_point(P, q)`

- 输入：点集 P 和一个固定点 q（要求结果圆必须经过 q）。
- 输出：覆盖 P∪{q} 且以 q 为边界点的最小圆。
    
- 步骤：
    - 如果 P 为空，返回以 q 为圆心、半径为0的圆。
    - 随机打乱 P 的顺序。
    - 取第一个点 p，递归计算 `C = min_circle_with_point(P \setminus \{p\}, q)`。
    - 如果 p 在 C 内，返回 C；否则，返回 `min_circle_with_two_points(P \setminus \{p\}, q, p)`，即固定 q 和 p 在边界上，再求覆盖剩余点的最小圆。

#### 3. 辅助函数 `min_circle_with_two_points(P, a, b)`

- 输入：点集 PP 和两个固定点 a,ba,b（要求结果圆必须经过 aa 和 bb）。
- 输出：覆盖 P∪{a,b}P∪{a,b} 且以 a,ba,b 为边界点的最小圆。
    
- 步骤：
    - 如果 P 为空，则返回以 a 和 b 为直径的圆。
    - 随机打乱 P 的顺序。
    - 取第一个点 p，递归计算 `C = min_circle_with_two_points(P \setminus \{p\}, a, b)`。
    - 如果 pp 在 C 内，返回 C；否则，返回 `min_circle_with_three_points(P \setminus \{p\}, a, b, p)`，即固定三个点 a,b,p 在边界上，再求覆盖剩余点的最小圆。

#### 4. 辅助函数 `min_circle_with_three_points(P, a, b, c)`

- 输入：点集 P 和三个固定点 a,b,c。
- 输出：覆盖 P∪{a,b,c} 且以 a,b,c 为边界点的最小圆。
    
- 步骤：
    - 由 a,b,c 确定一个圆（如果三点共线，则取最远两点作直径）。

---

### 为什么是期望 O(n)？

算法的核心是随机化。通过将点随机打乱，可以证明每个点被加入时导致圆重构的概率很小，具体分析如下：

- 在最小圆覆盖问题中，每个点成为最终圆边界点的概率不超过 3/n（因为最终圆由最多三个点决定）。
    
- 每次重构的代价与当前已处理的点数成正比，但由于概率小，总的期望时间复杂度为线性。
    

严格证明需要用到概率分析，但直观理解就是：随机顺序下，大部分点都在当前圆内部，只有极少数点会触发递归调用，而每次递归的深度也很有限（最多两层）。




### 参考例题： P3517 \[POI 2011] WYK-Plot

思路：二分 + 最小圆覆盖算法。

附AC代码

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>
#include <random>
#include <algorithm>
  
struct Circle {
    double x = 0;
    double y = 0;
    double radius = 0;
};

struct Dot {
    double x = 0;
    double y = 0;
};


double distance(const Dot& pos1, const Dot& pos2) {
    return std::sqrt((pos1.x - pos2.x) * (pos1.x - pos2.x) + (pos1.y - pos2.y) * (pos1.y - pos2.y));
}

  

double distance(double& x1, double& y1, double& x2, double& y2) {
    return std::sqrt((x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2));
}

  
// 判断点是否在圆内（含边界）
bool in_circle(const Dot& p, const Circle& c) {
    double dx = p.x - c.x;
    double dy = p.y - c.y;
    return dx * dx + dy * dy <= c.radius * c.radius + 1e-9;
}

  

Circle get_Circle_fixed_3(const Dot& a, const Dot& b, const Dot& c) {
    double x1 = a.x, y1 = a.y;
    double x2 = b.x, y2 = b.y;
    double x3 = c.x, y3 = c.y;

    // 计算分母，用于判断三点是否共线
    double d = 2.0 * (x1 * (y2 - y3) + x2 * (y3 - y1) + x3 * (y1 - y2));
  
    // 如果分母为零，则三点共线，无法构成外接圆
    if (d == 0.0) {
        // 计算三条边的长度
        double d_ab = distance(a, b);
        double d_ac = distance(a, c);
        double d_bc = distance(b, c);
  
        // 找出最长的边，以此边为直径作圆

        if (d_ab >= d_ac && d_ab >= d_bc) {
            // 以AB为直径
            return Circle{ (a.x + b.x) / 2, (a.y + b.y) / 2, d_ab / 2 };
        }
        else if (d_ac >= d_ab && d_ac >= d_bc) {
            // 以AC为直径
            return Circle{ (a.x + c.x) / 2, (a.y + c.y) / 2, d_ac / 2 };
        }
        else {
            // 以BC为直径
            return Circle{ (b.x + c.x) / 2, (b.y + c.y) / 2, d_bc / 2 };
        }
    }

    // 正常情况：计算外接圆圆心坐标

    double ux = ((x1 * x1 + y1 * y1) * (y2 - y3) +
        (x2 * x2 + y2 * y2) * (y3 - y1) +
        (x3 * x3 + y3 * y3) * (y1 - y2)) / d;
    double uy = ((x1 * x1 + y1 * y1) * (x3 - x2) +
        (x2 * x2 + y2 * y2) * (x1 - x3) +
        (x3 * x3 + y3 * y3) * (x2 - x1)) / d;

    // 计算半径（取点A到圆心的距离）
    double r = std::sqrt((x1 - ux) * (x1 - ux) + (y1 - uy) * (y1 - uy));
  
    return Circle{ ux, uy, r };
}

  

// 根据0~3个边界点构造最小圆（点数由R大小决定）

Circle circle_from_points(const std::vector<Dot>& R, int n) {
    if (n == 0) {
        return Circle{ 0, 0, 0 };          // 实际不会用到
    }

    else if (n == 1) {
        return Circle{ R[0].x, R[0].y, 0 };
    }

    else if (n == 2) {
        double r = distance(R[0], R[1]) / 2.0;
        return Circle{ (R[0].x + R[1].x) / 2, (R[0].y + R[1].y) / 2, r };
    }

    else {
        return get_Circle_fixed_3(R[0], R[1], R[2]);
    }
}

  

// 递归核心：处理点集P中 [l, r) 范围内的点，当前边界点存在R中（已有r_cnt个）
Circle welzl(const std::vector<Dot>& P, int l, int r, std::vector<Dot>& R, int r_cnt) {
    // 如果没有剩余点，或已经固定了三个边界点，则直接由R构造圆
    if (l >= r || r_cnt == 3) {
        return circle_from_points(R, r_cnt);
    }

    // 取当前点（因为主函数已打乱，这里顺序取即可）
    Dot p = P[l];
  
    // 先递归处理剩余点（l+1 到 r-1），得到当前圆
    Circle C = welzl(P, l + 1, r, R, r_cnt);


    // 如果p已经在圆内，则直接返回
    if (in_circle(p, C)) {
        return C;
    }

  
    // 否则将p加入边界点集，并重新递归
    R[r_cnt] = p;
    return welzl(P, l + 1, r, R, r_cnt + 1);
}

  

// 主函数：求覆盖所有点的最小圆

Circle min_circle_cover(std::vector<Dot> points) {
    // 随机打乱点序，保证期望线性时间
    static std::random_device rd;
    static std::mt19937 g(rd());
    std::shuffle(points.begin(), points.end(), g);

    std::vector<Dot> R(3);          // 最多存放三个边界点
    return welzl(points, 0, points.size(), R, 0);
}

  
int main() {
    int n, groups;
    std::cin >> n >> groups;

    std::vector<Dot> input(n + 1);
    for (int i = 1; i <= n; i++) {
        std::cin >> input[i].x >> input[i].y;
    }
    std::cout << std::fixed << std::setprecision(8);

    if (n == groups) {
        std::cout << (float)0 << std::endl;
        std::cout << n << std::endl;
        for (int i = 1; i <= n; i++) {
            std::cout << (float)input[i].x << " " << (float)input[i].y << std::endl;
        }
        return 0;
    }


    double left = 0;
    double right = 3e6;

    // int count = 0;
  
    std::vector<Circle> results(1, { 0, 0, 0 });
    while (true) {
        double mid = (left + right) / 2;
        std::vector<Circle> circles;

        int pointer = 1;
        std::vector<Dot> current_group;
        Circle currentCircle{ 0, 0, 0 };

        // count++;
        // std::cout << count << ":" << left << " " << right <<  std::endl;
        // for (int i = 0; i < results.size(); i++) {
        //     std::cout << results[i].x << " " << results[i].y << " " << results[i].radius << std::endl;
        // }
        // std::cout << std::endl;
  
        while (pointer <= n) {
            // && groups - circles.size() - 1 < n - pointer + 1 && circles.size() + 1 <= groups
            if (distance(currentCircle.x, currentCircle.y, input[pointer].x,  input[pointer].y) <= mid + 1e-9) {
                current_group.push_back(input[pointer]);
                pointer++;
                continue;
            }

            current_group.push_back(input[pointer]);
            Circle tempCircle = min_circle_cover(current_group);
            if (tempCircle.radius <= mid + 1e-9) {
                currentCircle = tempCircle;
                pointer++;
            }
            else {
                current_group.pop_back();
                circles.push_back(currentCircle);
                current_group.clear();
                current_group.push_back(input[pointer]);
                currentCircle = { input[pointer].x, input[pointer].y, 0 };
                pointer++;
            }
        }

        circles.push_back(currentCircle);

        if (circles.size() <= groups) {
            right = mid;
            results = circles;
            if (right - left <= 0.00000001) {
                break;
            }
        }
        else {
            left = mid;
        }
    }

    std::cout << left << std::endl;
    std::cout << results.size() << std::endl;
    for (int i = 0; i < results.size(); i++) {
        std::cout << results[i].x << " " << results[i].y << std::endl;
    }

    return 0;
}
```





## P4155 \[SCOI2015] 国旗计划


### 题目描述

A 国正在开展一项伟大的计划 —— 国旗计划。这项计划的内容是边防战士手举国旗环绕边境线奔袭一圈。这项计划需要多名边防战士以接力的形式共同完成，为此，国土安全局已经挑选了 $N$ 名优秀的边防战士作为这项计划的候选人。


A 国幅员辽阔，边境线上设有 $M$ 个边防站，顺时针编号 $1$ 至 $M$。每名边防战士常驻两个边防站，并且善于在这两个边防站之间长途奔袭，我们称这两个边防站之间的路程是这个边防战士的奔袭区间。$N$ 名边防战士都是精心挑选的，身体素质极佳，所以每名边防战士的奔袭区间都不会被其他边防战士的奔袭区间所包含。


现在，国土安全局局长希望知道，至少需要多少名边防战士，才能使得他们的奔袭区间覆盖全部的边境线，从而顺利地完成国旗计划。不仅如此，安全局局长还希望知道更详细的信息：对于每一名边防战士，在他必须参加国旗计划的前提下，至少需要多少名边防战士才能覆盖全部边境线，从而顺利地完成国旗计划。

### 输入格式

第一行，包含两个正整数 $N,M$，分别表示边防战士数量和边防站数量。


随后 $N$ 行，每行包含两个正整数。其中第 $i$ 行包含的两个正整数 $C_i$、$D_i$ 分别表示 $i$ 号边防战士常驻的两个边防站编号，$C_i$ 号边防站沿顺时针方向至 $D_i$ 号边防站为他的奔袭区间。数据保证整个边境线都是可被覆盖的。

### 输出格式

输出数据仅 $1$ 行，需要包含 $N$ 个正整数。其中，第 $j$ 个正整数表示 $j$ 号边防战士必须参加的前提下至少需要多少名边防战士才能顺利地完成国旗计划。

### 输入输出样例 #1

#### 输入 #1

```
4 8
2 5
4 7
6 1
7 3
```

#### 输出 #1

```
3 3 4 3
```

#### 说明/提示

$N\leq 2×10^5,M<10^9,1\leq C_i,D_i\leq M$。


**题目并不是很难，但是注意其中的若干思想：**
**1、凡是涉及到跳跃，多次操作，就往倍增上去想。**
**2、涉及到环的时候，通用解法是剪成一条直线，插入两倍于环的周长的距离的元素**

附AC代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <cmath>

struct info {
    long long start;
    long long end;
    int index;
};

int query(std::vector<std::vector<int>>& jump, std::vector<std::vector<long long>>& size,
    int index, long long count) {
    int result = 0;
    for (int i = jump[index].size() - 1; i >= 0; i--) {
        if (count > size[index][i]) {
            count -= size[index][i];
            index = jump[index][i];
            result += 1 << i;
        }
    }
    return result + 2;
}
  

int main() {
    long long n, M;
    std::cin >> n >> M;
    std::vector<info> input;
    long long start, end;
    for (int i = 1; i <= n; i++) {
        std::cin >> start >> end;
        if (end < start) {
            end += M;
        }
        input.push_back({ start, end, i });
        input.push_back({ start + M, end + M, i });
    }

    const int STEP = std::ceil(std::log2(n)) + 1;
  
    std::vector<std::vector<int>> jump(n + 1, std::vector<int>(STEP, 0));
    std::vector<std::vector<long long>> size(n + 1, std::vector<long long>(STEP, 0));

    std::sort(input.begin(), input.end(), [&](info& a, info& b) {return a.start < b.start; });

    std::vector<long long> self_size(n + 1);
    int pointer1 = 0;
    int pointer2 = 0;
    while (pointer1 < n) {
        while (input[pointer2 + 1].start <= input[pointer1].end) {
            pointer2++;
        }
        jump[input[pointer1].index][0] = input[pointer2].index;
        size[input[pointer1].index][0] = input[pointer2].end - input[pointer1].end;
        self_size[input[pointer1].index] = input[pointer1].end - input[pointer1].start;
        pointer1++;
    }

    for (int i = 1; i < STEP; i++) {
        for (int j = 1; j <= n; j++) {
            jump[j][i] = jump[jump[j][i - 1]][i - 1];
            size[j][i] = size[j][i - 1] + size[jump[j][i - 1]][i - 1];
        }
    }


    for (int i = 1; i <= n; i++) {
        std::cout << query(jump, size, i, M - self_size[i]) << " ";
    }
    return 0;
}
```








## P6648 \[CCC 2019] Triangle: The Data Structure

### 题目背景

在 Shuchong 的平行宇宙里，计算机学中的最重要的数据结构就是三角形。   

### 题目描述

大小为 $m$ 的一个三角形由 $m$ 行组成，第 $i$ 行包含 $i$ 个元素。   
并且，这些行必须排为等边三角形的形状。  
比如说，以下是一个 $m=4$ 的三角形。   
![](https://cdn.luogu.com.cn/upload/image_hosting/fdut4hrs.png)    
每个三角形还包含子三角形。   
比如说上面这个三角形，包含：
- $10$ 个大小为 $1$ 的三角形。
- $6$ 个大小为 $2$ 的三角形。
- $3$ 个大小为 $3$ 的三角形。

注意，每个三角形都是自身的子三角形。   
现在给定一个大小为 $n$ 的三角形，求对于每个大小为 $k$ 的子三角形，子三角形内几个数的最大值的和。

### 输入格式

第一行两个整数 $n,k$ 代表三角形的大小和要求的子三角形的大小。   
接下来 $n$ 行第 $i$ 行有 $i$ 个整数代表这个三角形。

### 输出格式

一行一个整数代表对于每个大小为 $k$ 的子三角形，子三角形内几个数的最大值的和。

### 输入输出样例 #1

#### 输入 #1

```
4 2
3
1 2
4 2 1
6 1 4 2
```

#### 输出 #1

```
23
```

### 说明/提示

#### 数据规模与约定

- Subtask 1（25 pts）：$n \le 1000$。
- Subtask 2（75 pts）：无特殊限制。

对于 $100\%$ 的数据，$1 \le k \le n \le 3000$，$0 \le $ 三角形内每个数 $\le 10^9$。



### 题解

本题对于时间和空间卡的非常死。线段树并不好做，于是考虑ST表。注意每次查询的K是固定的，因此采用滚动数组。


无论是查询还是构建ST表的过程中，每一次更新如下：
注意蓝色三角形的起始点是红色三角形起始点的中间部分。

![[Pasted image 20260302081457.png]]






## P7562 \[JOISC 2021] イベント巡り 2 (Event Hopping 2) (Day4)



### 题目描述

IOI Park 将有 $n$ 场活动。

这些活动的编号从 $1$ 到 $n$。 活动 $i$ 从时间 $L_i+10^{-1}$ 到时间 $R_i-10^{-1}$ 举行。数据保证 $L_i$ 和 $R_i$ 是整数。

JOI 君决定参加其中的 $k$ 个活动。但是，JOI 君不能在中间加入或离开每个活动。**在两个活动场所间移动的时间忽略不计**。

JOI 君希望参加编号较小的活动。严格来说，JOI 君参加的 $k$ 个活动的编号依次为 $a_1,\cdots,a_k$，其中 $1 \le a_1 < \cdots < a_k \le n$。如果序列 $(a_1, \cdots, a_k)$ 的编号小于 $(b_1, \cdots, b_k)$，当且仅当存在 $j\ (1 \le j \le k)$ 满足在区间 $[1,j-1]$ 里的所有 $l$ 都有 $a_l=b_l$ 和 $a_j<b_j$。



给出每个活动的信息和 JOI 君参加的活动个数 $k$，判断 JOI 君是否可以参加 $k$ 个活动，如果可以，输出所有的 $k$ 个活动的编号。

### 输入格式

第一行，两个正整数 $n,k$。

第 $2 \sim n + 1$ 行，每行 $2$ 个正整数，$L_i, R_i$。

### 输出格式

如果 JOI 君可以参加 $k$ 个活动：
- 输出 $k$ 行。
- 我们设 JOI 君参与的 $k$ 个活动的编号为 $a_1, a_2, \cdots, a_k\ (1\le a_1 < \cdots < a_k \le n）$，你需要在第 $j$ 行输出 $a_j\ (1\le j \le k)$。 请注意，序列 $(a_1, \cdots, a_k)$ 必须是 **最小字典序**。




如果 JOI 君无法参加 $k$ 个活动，输出 $\texttt{-1}$。

### 输入输出样例 #1

#### 输入 #1

```
5 4
1 3
2 5
8 9
6 8
10 15

```

#### 输出 #1

```
1
3
4
5

```

### 输入输出样例 #2

#### 输入 #2

```
4 3
1 4
3 5
4 9
7 10

```

#### 输出 #2

```
-1

```

### 输入输出样例 #3

#### 输入 #3

```
10 6
77412002 93858605
244306432 318243514
280338037 358494212
439397354 492065507
485779890 529132783
571714810 632053254
659767854 709114867
718405631 733610573
786950301 815106357
878719468 899999649

```

#### 输出 #3

```
1
2
4
6
7
8

```

### 输入输出样例 #4

#### 输入 #4

```
20 16
250732298 258217736
26470443 34965880
252620676 260043105
692063405 697656580
497457675 504191511
391372149 397942668
858168758 867389085
235756850 241022021
585764751 593366541
207824318 217052204
661682908 671226688
886273261 892279963
770109416 778960597
264372562 270395107
176883483 186662376
509929119 519063796
109491630 118520141
162731982 168101507
662727316 668317158
757072772 765493222

```

#### 输出 #4

```
1
2
4
5
6
7
8
9
10
11
12
13
14
15
16
17

```

### 说明/提示

#### 样例 #1 解释

有 $2$ 种方式可以参加正好 $4$ 个活动。

- 参加 $1, 3, 4, 5$；
- 参加 $2, 3, 4, 5$。

数列 $(1,3,4,5)$ 比数列 $(2, 3, 4, 5)$ 字典序小，所以输出 $1, 3, 4, 5$。

#### 样例 #2 解释

无论怎么选择都不可能正好参加 $3$ 个活动，所以输出 $\tt -1$。

#### 样例 #3 解释

本样例满足所有 Subtask 的条件。

#### 数据规模与约定

**因洛谷限制，本题不予评测每个 Subtask 的第 $1\sim 20$ 个测试点。**

**本题采用 Subtask 计分法。**

| Subtask | 分值占比百分率 | $n$ | $L_i$ |
| :----: | :----: | :----: | :----:|
| $1$ | $7\%$ | / | $L_i \le L_{i+1}\ (1 \le i \le n − 1)$ |
| $2$ | $1\%$ | $\le20$ | / |
| $3$ | $31\%$ | $\le 3 \times 10^3$ |/ |
| $4$ | $61\%$ | / | / |

**注：斜线表示无特殊限制。**

对于 $100\%$ 的数据：
- $1\le n\le 10^5$；
- $1 \le k \le n$；
- $1\le L_i < R_i \le 10^9 (1\le i \le n)$。


### 题解


**思路：贪心，倍增，离散化，珂朵莉树，**

**题解写的太好了，全部抄下来以示尊重。**

[P7562题解（贪心 + 类珂朵莉树 + 倍增 + 简单dp） - 洛谷专栏](https://www.luogu.com.cn/article/e4k5mucr)

思维量比较大的题目，不过全部理解以后并不是很绕。这题需要理解 `set` 内部判断元素相等的机制才能做得出来，在做这题这之前对 `set` 内部的机制一直不太清楚。`set` 的运用比较类似于珂朵莉树，用 `set` 中的元素表示区间，从而进行维护。一开始只叙述大致思路，`set` 运用的具体细节与原理，在之后再写。

首先，可以很明显地发现这一题具有贪心性质。由于要保证答案的字典序最小，编号越小的活动被选择的优先级也就越高。用 i 从 1 至 n 遍历所有活动的编号，如果选择活动 i 后，在剩下的时间段内依然可以可以选出足够数量的活动，那么活动 i 就是必须要选择的，只有这样才能得到字典序最小的答案。

但是，想要实现以上的想法要解决两个问题：

1. 怎么知道选择活动 i，是否会和之前已经选择的活动发生冲突？（按题目要求，就是两条线段发生了相交，端点相交不算）
2. 怎么知道选择活动 i 前后，剩余的空余时间里还能选择多少个活动？

---

对于问题 1：

本题可以通过用 `set` 来维护 空闲时间 来解决问题 1。这和珂朵莉树是类似的，`set` 中每一个的元素表示的是一段区间，这段区间是空闲的，能够在其中参加若干个活动。

一个活动可以选择的条件是：它的起始时间和结束时间必须位于同一段空闲时间当中（对应题目中说的，不能在一个活动进行的中间加入或离开这个活动）。那么，判断活动 i 是否可选，就变为了判断是否能在 `set` 中找到一个元素，使得这个元素代表的区间可以完全包含活动 i。如果可以完全包含，就必须要选择活动 i，以此保证答案字典序最小。选择以后，活动 i 将找到的这个完全包含的元素分割为两个新的元素，即：

假设，找到的元素为 \[l,r]，活动 i 为 \[x,y]。那么，活动 i 会将找到的元素分割为 \[l,x]，\[y,r] 两个部分。因此，我们只需要在 `set` 中删除 \[l,r] 所代表的元素，重新插入 \[l,x]，\[y,r] 两个元素即可。

但是，怎么在 `set` 中找到一个可以完全包含活动 i 的元素呢？简单地说，就是对于表示区间的结构体，重载小于号时使用一些特殊的方法， 即：

```cpp
bool operator<(const Seg &rhs) const
{
	return r < rhs.l;
}
```

这样重载以后，就能直接调用 `set::find()` 函数进行查找。

比如，活动 i 为 \[x,y]，就直接调用 `set::find({x, y})`。此时，该函数会返回一个与 \[x,y] 这个区间相交的区间，而如果没有元素与 \[x,y] 相交，则会返回 `set::end()`。此时特判一下，如果这个与 \[x,y] 相交的元素能够完全包含活动 i，则找到了符合规定的元素，在答案里，就可以选择活动 i，然后在 `set` 里进行上面说过的分割操作，否则，不能找到完全包含活动 i 的元素，活动 i 不能选择。

之所以能够按以上方法寻找相交区间，是因为按照以上方法重载小于号后，`set` 会将相交的两段区间认为是相等的元素。这样做还有另一个好处，可以保证算法正确性。即，任何两个相交的元素都会被 `set` 认为相等，也就是会被自动去重。

这样一来，虽然可能有多个元素与活动 i 相交，但是，此时一定不会存在任意一个元素能完全包含活动 i。因此，这种情况下，找到任意一个与活动 i 相交的元素，特判的结果一定都是不合法，不会影响正确性。反之，如果存在一个元素能完全包含活动 i，则它一定是唯一一个与活动 i 相交的元素，一定可以通过特判。

但是为什么这样重载小于号后，`set` 就会认为两个相交的区间是相等的？这就涉及到了 `set` 的内部机制，之后再做说明。

---

对于问题 2：

如果有一个 query 函数，可以返回在 \[l,r] 这段区间里可以选择多少个活动，那么就可以通过在问题 1 中实现的，维护空闲时间来解决这个问题。

一开始的剩余时间为 \[start,end]，其中 start 和 end 是所有活动中最早的开始时间和最晚的结束时间（不过这个时间是经过了离散化的，这个后面会讲，暂时不用管）。用一个计数器 last 记录当前可选的活动数量，一开始这个变量的值为：

```cpp
query(start, end);
```

之后，用 i 循环 1 至 n 的所有活动编号

假设活动 i 代表的区间为 \[x,y]，在问题 1 中，查找到的完全包含活动 i 的元素为 \[l,r]。那么，选择了活动 i 以后，剩下的空余时间还能选择的活动数目就能这么计算：

```cpp
last - query(l, r) + query(l, x) + query(y, r);
```

式子并不难理解，即原本的 \[l,r] 这段区间被拆成了 \[l,x]，\[y,r]，剩余可选的数目就要减去老区间，再加上两个新区间。由于活动不能在进行过程中加入或退出，即不可能出现跨越两段分隔开的区间的活动，按以上方法计算出来的结果一定是正确的。只要计算出的这个值，大于等于剩余需要选的活动个数，活动 i 就是要选的。

现在关键的问题就是，如何实现这个 `query` 函数？

这是本题思维量最大的一个地方，设 f[i][j] 表示从坐标为 i 的点，往右挑选 2j 个活动后能够到达的最靠左的坐标为多少。由于坐标的取值范围最大到 109，直接开这样的 f 矩阵是会爆空间的。因此，首先要对坐标进行离散化。这个状态表示确实不容易想到，这么做的理由在下面 `query` 函数的实现中可以体会到。

`query` 函数中，利用倍增进行查询。

目的是调用 `query(l, r)`，利用 f 矩阵，返回 \[l,r] 这段区间里最多可以选择多少个活动。初始化 res=0，cur=l。res 是最后要返回的答案，cur 是当前位置的坐标。

用 j 从大到小遍历 log2​(N) ~ 0，由于 f\[cur]\[j] 就是往右选 2^j 个活动能到达的最左边的坐标，一旦发现 f\[cur]\[j] 的值在 r 左边，或者刚好跳到 r 上，说明可以往右选 2^j 个活动。此时，令 cur=f\[cur]\[j]，跳到对应的坐标，res=res+2^j，加上选择的活动数。最后结束循环，返回 res 即可。

通过以上的过程，也能体会到为什么 f 要这么定义。

之所以 f\[i]\[j] 表示的是尽量靠左的一个坐标值，就是因为在选取 2^j 个活动后，还想要最大化剩余可选的活动数，就要让选择后剩余的区间也尽量地更大一些，即往右跳的距离尽量小一些。所以，f 的值是向右挑选 2^j 个活动后，尽量靠左的坐标值。

接下来，考虑如何求出 f 矩阵。

先解决一个问题，解释一下为什么可以套用倍增的板子，即：

```cpp
f[i][j] = f[f[i][j - 1]][j - 1]
```

首先，要选 2j 个活动，同时要保证选完后的坐标最靠左，那么每一步的选择都是一定的。首先假设 j 为常数，可以发现，i 这个值越靠右，f\[i]\[j] 也一定越靠右。

因为，如果 f\[i+1]\[j] 反而比 f\[i]\[j] 更靠左，那 f\[i]\[j] 显然可以更新成 f\[i+1]\[j]。

所以，先不考虑倍增地往右选，而是一个个地往右选，那么往右选的每一个活动，都要保证选完后坐标更靠左，最终的所在的坐标才会最靠左。也就是说，选择的方案也具有贪心性质。

那么，想要使得 i 往右选 2^j 个活动后，所在坐标最靠左，选择 2^(j−1) 个活动的时候也要让坐标尽量靠左。想要选择 2^(j−1) 个活动的时候尽量靠左，就要让选择 2^(j−2) 个活动时尽量靠左。以此类推，只要求出往右选择 1 个活动时最靠左的下标，之后就可以利用倍增进行递推了。

所以现在，对于 f 矩阵，最关键的就是如何求出第 0 列，后面的列直接用倍增板子就全求出来了，递推式如上。

怎么求出第 0 列呢？首先，对于每一个坐标，如果它是活动的左端点，那就可以选择这个活动，到达这个活动的右端点处。而如果某个坐标，它并不是活动的左端点，而是在活动的中间，由于活动不能在中途加入，它就不能选择这一个活动了。而对于不在活动线段上的坐标，同样也是没法直接得到结果的。

因此，对于不是活动左端点的坐标，唯一的方法就是从它右边的某一个点递推而来。综上，求第 0 列时可以分两步走：

1. 对所有为活动左端点的坐标特殊考虑，赋上初值
2. 对于剩余的所有坐标，通过递推得来

首先来一个循环，用 i 遍历所有活动 为方便描述，令 l\[i] 表示活动 i 的左端点，r\[i] 表示活动 i 的右端点，式子就可以表示为如下形式：

```cpp
f[l[i]][0] = min(f[l[i]][0], r[i]);
```

然后再来一个循环，用 i 从右到左遍历所有坐标（当然是离散化过的），按照下式进行递推：

```cpp
f[i][0] = min(f[i][0], f[i + 1][0]);
```

经历了以上两个循环，f 矩阵的第 0 列已经被求出来了。之后用倍增即可得出 f 矩阵。得出 f 矩阵，即可使用 `query` 函数。可以使用 `query` 函数，也就解决了问题 2。解决了问题 2，之前也说了如何解决问题 1，那么这一题也就能够解决了。

---

最后的问题。

为什么按照上面的小于号重载方式，两段相交的区间会被 `set` 认为是相等，并且自动去重？

又是为什么，我们用 `set::find()` 查找一个区间，查询到的结果会是一个可能与查询区间不同，但一定与查询区间相交的区间？

`set` 内部的元素比较使用的是“严格弱序”这一种关系。这种关系的推导用了一些离散数学的知识，这里仅仅只做简单的解释。

比如，< 就是一种严格弱序，而 <= 不是一种严格弱序。使用严格弱序这一关系的好处，就是仅仅只用重载 < 一个运算符，即可完成元素的比较，不需要重载 <=、==、> 等等。

所有的比较情况如下：

a 小于 b --> `a < b`

b 小于 a --> `b < a`

a 等于 b --> `!(a < b) && !(b < a)`

关键点就在于最后的等于这个判断。

---

第一种相交情况：相交，但不包含。

假设有两个结构体，分别表示两段区间 a：\[1,4]、b：\[2,5]。

按照上面的小于号重载方式手动验算，得到的结果正好就是 `!(a < b) && !(b < a)` 因此，这种情况下，`set` 就会认为这两个元素是相等的。

---

第二种相交情况：相交且包含。

假设有两个结构体，分别表示两段区间 a：\[1,5]、b：\[2,4]。

按照上面的小于号重载方式手动验算，得到的结果正好也是 `!(a < b) && !(b < a)`

---

第三种情况：不相交 简单想象一下便知，此时，一定有某一个区间的右端点小于另一个区间的左端点。无论如何，这两个不相交的区间是不会被认为是相等的。

---

综上所述，一旦两个区间产生了相交，`set` 就会认为它们相等，从而自动去重。而一旦两个区间不相交，它们也一定就不相等。

代码如下：

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10;

struct Seg
{
    int l, r; // 区间的左右端点

    Seg(int x = 0, int y = 0) // 构造函数，默认形参为 0
    {
        l = x;
        r = y;
    }

    bool operator<(const Seg &rhs) const // 重载小于号，用于 set 的内部排序（不重载小于号，结构体不能放入 set）
    {
        return r < rhs.l;
        // return r <= rhs.l;

        // 如果用 <=，那么两条区间的端点重合时不会被认为是相等的元素，所以直接用 < 就行
        // （不过似乎两种方法都是对的）
    }
};

int n, k;
Seg s[N];           // 存储所有的活动
vector<int> all;    // 存储所有活动端点，之后用于离散化

int f[2 * N][19];   // f[i][j] 的含义如上，第二列是对 2*N 取以 2 为底对数的大概值

set<Seg> st;        // 用 set 维护空余时间，对于这点上面已经描述过了

// 利用倍增与简单的 dp，得到 f 矩阵
void get_f(void)
{
    memset(f, 0x3f, sizeof(f)); // 把整个矩阵初始化为最大值

    for (int i = 1; i <= n; i++) // 先通过所有活动的左右端点，赋上最初的初值
    {
        f[s[i].l][0] = min(f[s[i].l][0], s[i].r);
    }

    for (int i = all.size() - 1; ~i; i--) // 从右往左遍历离散化后的坐标，递推得出完整的第 0 列
    {
        f[i][0] = min(f[i][0], f[i + 1][0]);
    }

    // 用倍增板子，得出整个 f 矩阵
    for (int p = 1; p < 19; p++) // 外层循环枚举列
    {
        for (int i = 0; i < all.size(); i++) // 内层循环枚举行
        {
            // 如果往右选 2^(p-1) 个活动后跳到的坐标，是一个合法坐标才能进行递推
            // 否则，f[f[i][p - 1]][p - 1] 里的行号就是不合法的，调用后会数组越界
            if (f[i][p - 1] < all.size())
            f[i][p] = f[f[i][p - 1]][p - 1];
        }
    }
}

// 查询空闲区间 [l,r] 中最多能够选出几个活动
int query(int l, int r)
{
    int res = 0;
    int cur = l; // 初始位置位于左端点处

    for (int p = 18; ~p; p--)
    {
        if (f[cur][p] <= r)     // 往右选 2^p 个活动后不会超过右端点，那就选
        {
            cur = f[cur][p];    // 选了 2^p 个活动，跳到对应的位置
            res += (1 << p);    // 统计刚选上的 2^p 个活动
        }
    }

    return res; // 上述循环结束后 res 就是所求答案
}

// 用 x 与 y 构造出一个左端点为 x，右端点为 y 的元素，并将其返回
Seg make(int x, int y)
{
    Seg tmp(x, y);
    return tmp;
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    // cout << log2(2 * N) << '\n'; // 17.6098

    cin >> n >> k;

    for (int i = 1; i <= n; i++)    // 输入所有的活动
    {
        cin >> s[i].l >> s[i].r;
        all.push_back(s[i].l);      // 把每一个出现的左右端点放到 all 里，之后用于离散化
        all.push_back(s[i].r);
    }

    sort(all.begin(), all.end());               // 离散化前排序
    auto ed = unique(all.begin(), all.end());   // 离散化前去重
    all.erase(ed, all.end());                   // 把调用 unique 后放到最后的重复元素，直接删除，这样一来 all 的大小就是最右边的坐标值

    for (int i = 1; i <= n; i++)
    {
        s[i].l = lower_bound(all.begin(), all.end(), s[i].l) - all.begin(); // 令每个活动的端点变为离散化后的值
        s[i].r = lower_bound(all.begin(), all.end(), s[i].r) - all.begin();
    }

    get_f(); // 得到 f 矩阵

    // st 内维护的是空闲时间段，一开始，整个坐标轴都是空闲时间，因此插入的元素就是代表整个坐标轴的区间
    // 即，左端点是最左边的坐标，右端点是最右边的坐标
    st.insert(make(0, all.size() - 1));

    vector<int> res;                        // res 里保存最终要输出的活动编号
    set<Seg>::iterator it;
    int last = query(0, all.size() - 1);    // 一开始，所有空余时间段内能够选择的活动数，就是整个坐标轴上能选的活动数

    for (int i = 1; i <= n && res.size() < k; i++)      // 从 1~n 遍历每一个活动，遍历完所有活动或已选活动数达到 k 个后退出循环
    {
        if ((it = st.find(s[i])) == st.end()) continue; // 没有能与当前活动相交的空闲区间，直接跳过就好

        // it 现在指向的元素，就是与活动 i 相交的某一个元素

        if (s[i].l >= it->l && s[i].r <= it->r) // 如果该元素完全包含了活动 i，则继续进行考虑，否则跳过就好
        {
            // 如果选完这个活动以后，剩下的空余时间里依然能选出足够的活动，那就选上这个活动
            if (last - query(it->l, it->r) + query(it->l, s[i].l) + query(s[i].r, it->r) >= k - res.size() - 1)
            {
                last = last - query(it->l, it->r) + query(it->l, s[i].l) + query(s[i].r, it->r);    // 剩余能选的活动数对应减少
                res.push_back(i);                                                                   // 把当前活动存入 res
                Seg t1(it->l, s[i].l), t2(s[i].r, it->r);   // 两个新的要插入的元素，即被活动 i 分割开来的两个区间
                st.erase(it);                               // 删除旧的元素
                st.insert(t1);                              // 插入两个新元素
                st.insert(t2);
            }
        }
    }

    if (res.size() == k) // 退出循环后，如果已经选出了 k 个活动
    {
        for (auto j : res) // 输出选择的活动
        {
            cout << j << '\n';
        }
    }
    else // 否则说明无法选出 k 个活动
    {
        cout << -1;
    }

    return 0;
}
```



附个人AC代码：

```cpp

#include <vector>
#include <iostream>
#include <algorithm>
#include <cmath>
#include <set>

struct info {
    int value;
    int index;
    int position;
};

struct district {
    int left;
    int right;

    bool operator<(const district& rhs) const {
        return right < rhs.left;
    }
};

int query_input(std::vector<std::vector<int>>& jump, int position, int steps) {
    if (position >= jump.size()) return jump.size();
    return jump[position][steps];
}

int query(std::vector<std::vector<int>>& jump, int start, int end) {
    int result = 0;
    for (int j = jump[start].size() - 1; j >= 0; j--) {
        if (jump[start][j] <= end) {
            start = jump[start][j];
            result += (1 << j);
        }
    }
    return result;
}

int main() {
    int n, k;
    std::cin >> n >> k;
    // take input
    std::vector<std::pair<int, int>> input(n + 1);
    std::vector<info> discrete;

    for (int i = 1; i <= n; i++) {
        std::cin >> input[i].first >> input[i].second;
        discrete.push_back({ input[i].first, i, 1 });
        discrete.push_back({ input[i].second, i, 2 });
    }

    // discrete input data
    std::sort(discrete.begin(), discrete.end(), [&](const info& a, const info& b) {
        return a.value < b.value;
        });

    int previous = -1;
    int count = 0;
    for (int i = 0; i < discrete.size(); i++) {
        if (discrete[i].value != previous) {
            count++;
            previous = discrete[i].value;
        }
        if (discrete[i].position == 1) {
            input[discrete[i].index].first = count;
        }
        else {
            input[discrete[i].index].second = count;
        }
    }

    discrete.clear();
    
    // for (int i = 0; i < input.size(); i++) {
    //     std::cout << input[i].first << " " << input[i].second << std::endl;
    // }
  

    // 倍增部分, 第一索引表示起点，第二索引表示选择了 2^j 个活动，输出为选择了活动之后

    int STEP = std::ceil(std::log2(n)) + 1;
    std::vector<std::vector<int>> jump(count + 1, std::vector<int>(STEP, count + 1));
    for (int i = 1; i <= n; i++) {
        jump[input[i].first][0] = std::min(jump[input[i].first][0], input[i].second);
    }

    // std::cout << "here" << std::endl;

    for (int i = count - 1; i >= 1; i--) {
        jump[i][0] = std::min(jump[i][0], jump[i + 1][0]);
        // std::cout << jump[i][0] << " ";
    }

    // std::cout << std::endl;

    // std::cout << "here" << std::endl;
    for (int i = 1; i < STEP; i++) {
        for (int j = 1; j <= count; j++) {
            jump[j][i] = query_input(jump, query_input(jump, j, i - 1), i - 1);
            // std::cout << jump[j][i] << " ";
        }
        // std::cout << std::endl;
    }
    // std::cout << "here" << std::endl;

    // 最终得到有效的倍增表，询问 [start, end] 返回区间内部支持的活动的最大数。

    int max_activity = query(jump, 1, count);
    // std::cout << max_activity << std::endl;

    if (max_activity < k) {
        std::cout << -1 << std::endl;
        return 0;
    }

    std::vector<int> results;
    std::set<district> available;
    available.insert({ 1, count });

    for (int i = 1; i <= n; i++) {
        district temp = { input[i].first, input[i].second };
        auto pointer = available.find(temp);
        if (pointer == available.end()) {
            // std::cout << "Not found" << std::endl;
            continue;
        }
        if (pointer->left > temp.left || pointer->right < temp.right) {
            continue;
        }
        int change = -query(jump, pointer->left, pointer->right)
            + query(jump, pointer->left, temp.left) + query(jump, temp.right, pointer->right);

        // std::cout << max_activity + change << " " << k - results.size() - 1 << std::endl;
        if (max_activity + change >= k - results.size() - 1) {
            results.push_back(i);
            district left = { pointer->left, temp.left };
            district right = { temp.right, pointer->right };
            available.erase(pointer);
            available.insert(left);
            available.insert(right);
            max_activity += change;
        }
        if (results.size() == k) {
            break;
        }
    }

    for (int i = 0; i < results.size(); i++) {
        std::cout << results[i] << std::endl;
    }

    return 0;

}

```







