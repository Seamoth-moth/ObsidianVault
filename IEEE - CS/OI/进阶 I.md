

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





















































