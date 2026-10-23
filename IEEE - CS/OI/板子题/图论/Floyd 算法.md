

Floyd算法，也称为Floyd-Warshall算法，是一种用于寻找加权图中**所有顶点对之间最短路径**的经典动态规划算法。它由罗伯特·弗洛伊德（Robert Floyd）和史蒂芬·沃舍尔（Stephen Warshall）在1962年独立发现。



### 1. 核心思想

算法通过动态规划逐步优化路径。其核心思路是：**逐个将图中的每个顶点作为“中间点”，检查经过该顶点是否能缩短任意两点之间的当前最短路径**。

如果顶点 k 作为中间点，使得从 i 到 j 的路径 i→k→j 比当前已知的 i→j 路径更短，则更新 i 到 j 的最短距离。

### 2. 状态转移方程

设 dist\[i]\[j] 表示从顶点 i 到顶点 j 的当前最短路径长度。  
对于每个中间顶点 k（从 1 到 n），更新所有 i,j：

dist\[i]\[j]=min⁡(dist\[i]\[j],dist\[i]\[k]+dist\[k]\[j])

初始时：

- dist\[i]\[i]=0（到自身的距离为0）
- 若 i 与 j 之间有直接边，则 dist\[i]\[j]=dist\[i]\[j]= 边权
- 否则 dist\[i]\[j]=∞

### 3. 算法步骤

1. 初始化距离矩阵 dist，用邻接矩阵表示图。
2. 对于 k=1 到 n（n为顶点数）：
    - 对于 i=1 到 n：
        - 对于 j=1 到 n：
            - 如果 dist\[i]\[k]+dist\[k]\[j]<dist\[i]\[j]，则更新 dist\[i]\[j]
                
3. 结束后，dist\[i]\[j] 即为 i 到 j 的最短路径长度。

如果需要记录具体路径，可以维护一个前驱矩阵 next\[i]\[j]，在更新距离时同步更新路径信息。

### 4. 复杂度分析

- **时间复杂度**：O(n3)，其中 n 为顶点数。这是由三层循环决定的，适用于顶点数不太大的稠密图（通常 n≤500 左右）。
    
- **空间复杂度**：O(n2)，用于存储距离矩阵和前驱矩阵。

### 5. 优点

- **实现简单**：核心代码只有几行三重循环。
- **适用于负权边**：可以处理边权为负数的情况（只要图中不存在负权回路，即总权值为负的环）。
- **一次计算，全源最短路径**：直接得到所有点对之间的最短距离。
(比以每个顶点为根的 Dijkstra 算法 少一个 logN 的常数)





**注意 Floyd 算法是不需要特意记录边的存在性以及权值的。所有东西都在接临矩阵中融合表示。**

**inf 设置值不应当超过int 表示上限的两倍，要不然会溢出。**






## Flyod 算法与 DP 的结合

原题： P2047 \[NOI2007] 社交网络

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <iomanip>

using namespace std;

const int maxN = 100;
const int maxM = 4500;

int weights[maxN + 1][maxN + 1];
double cnt[maxN + 1][maxN + 1];
const int inf = 1e9;
int n, m;

void floyd() {
    for (int k = 1; k <= n; k++) {
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) {
                if (i == k || j == k) continue;
                int temp = weights[i][k] + weights[k][j];
                if (temp < weights[i][j]) {
                    weights[i][j] = temp;
                    cnt[i][j] = cnt[i][k] * cnt[k][j];
                }
                else if (weights[i][j] == temp) {
                    cnt[i][j] += cnt[i][k] * cnt[k][j];
                }
            }
        }
    }

}


int main() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            weights[i][j] = inf;
        }
    }
    for (int i = 1; i <= n; i++) {
        weights[i][i] = 0;
        cnt[i][i] = 1;
    }
    int start, end, weight;
    for (int i = 0; i < m; i++) {
        cin >> start >> end >> weight;
        weights[start][end] = weight;
        weights[end][start] = weight;
        cnt[start][end] = 1;
        cnt[end][start] = 1;
    }

    floyd();

    // for (int j = 1; j <= n; j++) {
    //     for (int i = j; i <= n; i++) {
    //         cout << j << ":" << i << " " << weights[i][j] << " " << cnt[i][j] << endl;
    //     }
    // }


    cout << fixed << setprecision(3);

    double ans = 0;
    for (int k = 1; k <= n; k++) {
        ans = 0;

        for (int j = 1; j <= n; j++) {
            for (int i = j + 1; i <= n; i++) {
                if (j == k || i == k) continue;
                if (weights[i][k] + weights[k][j] != weights[i][j]) continue;
                ans += (cnt[i][k] * cnt[k][j]) / cnt[i][j];
            }
        }

        cout << ans * 2 << endl;
    }

    return 0;
}


```



**思路：不难想到。利用flyod 算法的特性计算路径条数。**
**正确性证明：任意两点之间非最短边的计数，最终都会被覆盖掉。**
**初始设置为1，因为两相邻点最短路径如果是加入的边那么当前只可能为1。**

**Floyd 算法的本质是基于中转点 $k$ 的阶段性转移。**
**当外层循环到 $k$ 时，`weights[i][j]` 存储的是“只允许经过前 $k-1$ 个点作为中转点”时的最短距离。**


- **路径组合**：任何一条最短路都可以被拆分为 $i \to k \to j$。根据最短路的最优子结构性质，如果 $i \to j$ 经过 $k$ 是最短的，那么 $i \to k$ 和 $k \to j$ 必定也分别是它们各自的最短路。
    
- **乘法原理**： `cnt[i][j] = cnt[i][k] * cnt[k][j]` 穷举了所有可能的组合。在枚举到 k 的时候，前 k - 1 个点作为中转的组合可能已经确定。只要 $i \to k$ 的 $A$ 条路和 $k \to j$ 的 $B$ 条路是已知的，那么经过 $k$ 的这 $A \times B$ 条路就绝对不会被遗漏。

---

- **中转点的严格顺序**：Floyd 的外层循环 $k$ 是从小到大确定的。对于确定的最短路 $i \to \dots \to k \to \dots \to j$，由于 $k$ 是唯一的，在 $k$ 这一层，我们只关注**以 $k$ 为当前阶段最大编号中转点**的情况，这在逻辑上形成了一个拓扑序列，保证了每条路径在被“合成”时只会被计算一次。

---

**总体而言，如果计算的不是最优，那么无影响，因为最后会被清除。**
**如果计算的是最优，那么逻辑上的处理拓扑次序和加法乘法原理保证不会遗漏情况。**
(类似于数学归纳法，但是base case 为 k == 1 的时候已经提供的边数输入，为1)
















