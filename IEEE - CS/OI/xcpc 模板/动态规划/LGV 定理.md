


LGV 定理（Lindström–Gessel–Viennot lemma）是图论与组合数学中用于计算有向无环图（DAG）上**点不相交路径组**加权方案数的核心定理。它将复杂的非相交路径计数问题，巧妙地转化为了求**矩阵的行列式**。

## 定理的数学定义与前提

设 $G = (V, E)$ 是一个有向无环图（DAG），每条边 $e$ 带有权值 $w(e)$（权值可以是实数、复数或形式变量；若为单纯路径计数，则每条边的权值设为 $1$）。

- **路径权值：** 路径 $P$ 的权值 $w(P)$ 定义为路径上所有边权值的乘积：
    
    $$w(P) = \prod_{e \in P} w(e)$$
    
- **两点间的路径和：** 设 $e(u, v)$ 表示从起点 $u$ 到终点 $v$ 的所有可能路径的权值和：
    
    $$e(u, v) = \sum_{P: u \to v} w(P)$$
    

给定起点集合 $A = \{a_1, a_2, \dots, a_n\}$ 与终点集合 $B = \{b_1, b_2, \dots, b_n\}$。

- **路径组 (Path Tuple)：** 一个路径组 $\mathbf{P} = (P_1, P_2, \dots, P_n)$ 包含 $n$ 条路径，其中 $P_i$ 从 $a_i$ 出发到达 $b_{\sigma(i)}$，其中 $\sigma \in S_n$ 是 $1 \dots n$ 的一个置换。
    
- **不相交路径组：** 若路径组中任意两条路径 $P_i, P_j$ ($i \neq j$) 没有公共顶点，即 $V(P_i) \cap V(P_j) = \varnothing$，则称其为点不相交路径组。
    

## 定理表述与常用特例

构造一个 $n \times n$ 的路径权值矩阵 $M$：

$$M = \begin{pmatrix} e(a_1, b_1) & e(a_1, b_2) & \dots & e(a_1, b_n) \\ e(a_2, b_1) & e(a_2, b_2) & \dots & e(a_2, b_n) \\ \vdots & \vdots & \ddots & \vdots \\ e(a_n, b_1) & e(a_n, b_2) & \dots & e(a_n, b_n) \end{pmatrix}$$

### 1. 一般形式

矩阵 $M$ 的行列式等于所有**点不相交路径组**带置换符号的权值和：

$$\det(M) = \sum_{\sigma \in S_n} \text{sgn}(\sigma) \sum_{\mathbf{P}: A \to B_\sigma \text{ 不相交}} \prod_{i=1}^n w(P_i)$$

其中 $\text{sgn}(\sigma)$ 为置换 $\sigma$ 的奇偶符号（偶置换为 $+1$，奇置换为 $-1$）。


（此处的展开式完全由行列式的定义决定的）

### 2. 常用特例（完全无错位条件）

在许多实际应用中（如平面网格图），图的拓扑结构满足：**只有当 $\sigma = \text{id}$（即 $a_i \to b_i$ 对应连接）时，才可能存在不相交路径**。任何让起点和终点交叉匹配的置换 $\sigma \neq \text{id}$，路径都必然会在平面上相交。

在此条件下，所有 $\sigma \neq \text{id}$ 的非相交项都为 $0$，行列式直接等于**恰好按 $a_i \to b_i$ 连接的点不相交路径组权值和**：

$$\det(M) = \sum_{\mathbf{P}: a_i \to b_i \text{ 不相交}} \prod_{i=1}^n w(P_i)$$

## 证明核心：符号改变对合 (Sign-Reversing Involution)

LGV 定理的证明采用了组合数学中极具巧妙性的**符号改变对合**思想。

### 步骤 1：展开行列式

根据行列式的 Leibniz 定义：

$$\det(M) = \sum_{\sigma \in S_n} \text{sgn}(\sigma) \prod_{i=1}^n e(a_i, b_{\sigma(i)}) = \sum_{\sigma \in S_n} \text{sgn}(\sigma) \sum_{\mathbf{P} \in \mathcal{P}_\sigma} w(\mathbf{P})$$

其中 $\mathcal{P}_\sigma$ 是所有起点 $a_i$ 到终点 $b_{\sigma(i)}$ 的路径组集合（包含相交与不相交的路径）。

### 步骤 2：拆分路径组

将所有可能出现的路径组分为两类：

1. **不相交路径组集合 $\mathcal{N}$**
    
2. **存在至少一个相交点的路径组集合 $\mathcal{I}$**
    

$$\det(M) = \sum_{\mathbf{P} \in \mathcal{N}} \text{sgn}(\sigma_{\mathbf{P}}) w(\mathbf{P}) + \sum_{\mathbf{P} \in \mathcal{I}} \text{sgn}(\sigma_{\mathbf{P}}) w(\mathbf{P})$$

### 步骤 3：构造相交路径组的双射映射 $f: \mathcal{I} \to \mathcal{I}$

对于任意属于 $\mathcal{I}$ 的相交路径组 $\mathbf{P}$：

1. 按照固定规则（例如优先看起点索引 $i$ 最小的路径）沿着路径走，找到**全图第一个出现的公共交叉顶点** $v$。
    
2. 在所有经过顶点 $v$ 的路径中，找到索引第二小的路径 $P_j$ ($j > i$)。
    
3. 将路径 $P_i$ 与 $P_j$ 在经过顶点 $v$ 之后的**后缀部分进行交换**。
    

### 步骤 4：正负对消

- **终点互换：** 交换后缀后，$P_i$ 原本到达 $b_{\sigma(i)}$，现在到达 $b_{\sigma(j)}$；$P_j$ 原本到达 $b_{\sigma(j)}$，现在到达 $b_{\sigma(i)}$。
    
- **置换改变：** 新路径组的置换变成了 $\sigma' = \sigma \circ (i \; j)$。因为乘以了一个对换 $(i \; j)$，所以置换符号反转：$\text{sgn}(\sigma') = -\text{sgn}(\sigma)$。
    
- **权值不变：** 路径组包含的边集完全没有变化，故总权值 $w(\mathbf{P}') = w(\mathbf{P})$。
    
- **对合性质：** 映射 $f$ 满足 $f(f(\mathbf{P})) = \mathbf{P}$，且它在 $\mathcal{I}$ 内部建立了一个**正负符号相反、权值完全相等**的一一对应（双射）。

注意这里的 P 是加粗的，代表一个路径组，内部是若干路径的组合的累乘，一年春改变终点之后一定对应一个方案，加起来互相抵消。


因此，$\sum_{\mathbf{P} \in \mathcal{I}} \text{sgn}(\sigma_{\mathbf{P}}) w(\mathbf{P}) = 0$，所有相交路径方案在求和中互相抵消，最终只留下了不相交路径组。


## 应用一：算法竞赛中的多源多汇不相交路径计数

### 场景描述

在 $N \times M$ 的网格图中，有 $k$ 个起点 $A_1, A_2, \dots, A_k$ 和 $k$ 个终点 $B_1, B_2, \dots, B_k$。起点从左到右排列，终点也从左到右排列。移动方向只能向右或向上，图中可能存在部分障碍物。

目标是计算**同时从 $A_i$ 走到 $B_i$（$i=1\dots k$）且任意两条路径顶点不重叠**的方案数。

### 解题步骤与 LGV 建模

1. **计算单点路径矩阵 $M$：**
    
    使用动态规划（网格 DP）或组合数公式，计算出任意起点 $A_i$ 到任意终点 $B_j$ 的路径数 $e(A_i, B_j)$。
    
    构造一个 $k \times k$ 的矩阵：
    
    $$M_{i, j} = e(A_i, B_j)$$
    
2. **拓扑相交分析：**
    
    因为起点和终点均单调排列，如果路径发生了交叉匹配（例如 $A_1 \to B_2$ 和 $A_2 \to B_1$），这两条路径在几何平面上**必然相交**。
    
    根据 LGV 定理，所有奇偶置换产生的交叉匹配方案都在行列式展开中被成对抵消，行列式的值正好等于恒等置换（即 $A_i \to B_i$）且互不相交的方案数：
    
    $$\text{Ans} = \det(M)$$
    
3. **高斯消元求行列式：**
    
    将矩阵 $M$ 在模 $P$ 意义下进行高斯消元，在 $O(k^3)$ 复杂度内求得 $\det(M)$。相比于暴力搜索或状态压缩 DP，LGV 定理实现了指数级到多项式级的效率飞跃。






























