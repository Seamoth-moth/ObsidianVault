


```cpp
// 点标号为$1, 2, \cdots, n$. f[k][v] : 恰好 k 条边走到 v 的最短路
ll f[N][N]; int u[M], v[M], w[M];
for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) f[i][j] = Inf;
for (int i = 1; i <= n; i++) f[0][i] = 0;
for(int i = 1; i <= n; i ++)
	for(int j = 0; j < m; j ++)
		f[i][v[j]] = min(f[i][v[j]], f[i - 1][u[j]] + w[j]);
double ans = Inf;
for(int i = 1; i <= n; i ++) if (f[n][i] < Inf / 2) {
	double t = -Inf; bool ok = 0;
	for(int j = 0; j < n; j ++) if (f[j][i] < Inf / 2) {
		t = max(t, (f[n][i] - f[j][i]) / (double)(n - j)); ok = 1; }
	if (ok) ans = min(t, ans); }
```


这份代码实现的是图论中极其经典的 **Karp 最小平均值环算法（Karp's Minimum Mean Weight Cycle Algorithm）**。

它用于求解有向图中**平均权值最小的环**，即寻找一个环 $C$，使得 $\frac{\sum_{e \in C} w(e)}{\vert{}C\vert{}}$ 达到全局最小值。

**核心理论基础（Karp 定理）**

设 $f(k, v)$ 表示从源点出发**恰好经过 $k$ 条边**到达节点 $v$ 的最短路径长度。Karp 定理表明，图中最小平均环的权值 $\lambda^*$ 严格等于：

$$\lambda^* = \min_{v \in V} \max_{0 \le k \le n-1} \left( \frac{f(n, v) - f(k, v)}{n - k} \right)$$

- **直观理解**：如果图中存在环，根据抽屉原理，走 $n$ 条边必然经过至少一个环。通过比较走 $n$ 步与走 $k$ 步 ($k < n$) 到达同一节点 $v$ 的权值差，除以相差的边数 $(n - k)$，就能精准“剥离”出该节点所在环的平均权值。





**代码核心机制解析**

- **虚拟超级源点**： 代码开头执行 `for (int i = 1; i <= n; i++) f[0][i] = 0;`。这等价于建立了一个超级源点 $S$，向图中每一个节点 $1 \dots n$ 连了一条权值为 0 的边。此举保证了即使图不强连通，也能一次性覆盖所有连通块中的环。
    
- **DP 动态规划（恰好走 $k$ 步的最短路）**：

    ```cpp
    for(int i = 1; i <= n; i ++)
        for(int j = 0; j < m; j ++)
            f[i][v[j]] = min(f[i][v[j]], f[i - 1][u[j]] + w[j]);
    ```
    
    通过 $O(n \cdot m)$ 的 DP 递推，准确算出走 $i$（$1 \le i \le n$）条边到达每个节点的最短距离。

- **极值取交（Karp 公式套用）**：
    
    ```cpp
    for(int i = 1; i <= n; i ++) if (f[n][i] < Inf / 2) {
        double t = -Inf; bool ok = 0;
        for(int j = 0; j < n; j ++) if (f[j][i] < Inf / 2) {
            t = max(t, (f[n][i] - f[j][i]) / (double)(n - j)); ok = 1; }
        if (ok) ans = min(t, ans); }
    ```
    
    - 对每个节点 $i$，内层循环先在 $0 \le j \le n-1$ 中取**最大值** $\max_j \frac{f(n, i) - f(j, i)}{n - j}$。这一步是在计算以 $i$ 为出口的最劣瓶颈环。
        
    - 外层循环在所有节点的评估值中取**全局最小值** $\min_i$，即为最终答案 `ans`。

**性能与使用指南**

- **复杂度**：
    
    - **时间复杂度**：$O(V \cdot E)$（DP 耗时 $n \times m$，后续计算耗时 $n^2$）。相比二分答案 + SPFA 判负环，Karp 算法复杂度稳定，**绝不会被特殊卡常数据卡死**。
        
    - **空间复杂度**：$O(N^2)$，用于存储 DP 状态表 `f[N][N]`。
        
- **使用注意**：
    
    1. **点与边下标**：节点编号为 $1 \dots n$；边集 $u, v, w$ 采用 0-indexed 存入 $0 \dots m-1$。
        
    2. **无环判定**：运行结束后若 `ans >= Inf / 2`，说明原图中不存在任何环。
        
    3. **求最大平均值环**：若题目要求**最大**平均值环，只需将所有边权 $w_j$ 变为 $-w_j$，跑完算法后将答案 `ans` 取相反数即可。


Karp 定理中的 f(i, j) 中，对于同一个算法 ，计算的时候的源点应该是固定的。

- **在强连通图（Strongly Connected Graph）中**：源点 $s$ 的选取**完全随意**，选任意一个点作为源点计算出的最终答案都是绝对相等的。
- **在非强连通图（一般有向图）中**：源点的选取**不能完全随意**，它必须能够到达图中的**所有环**；否则无法到达的环将被漏算。



