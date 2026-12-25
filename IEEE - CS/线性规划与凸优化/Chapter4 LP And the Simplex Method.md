

## Linear Programming


**Linear Programming deals with the problem of**
**• optimizing a linear objective function** 
**• subject to linear equality and inequality constraints**




### Formulations


**When trying to formulate a problem as a linear program, the first step is to decide which decision variables to use.**

**The next step is to write down the objective function.**

**Finally, we need to describe the different constraints that need to be satisfied by the decision variables.**

**老生常谈，比较基础的东西。**

![[Pasted image 20261221205232.png]]



**LP 内容的标准形式：**

![[Pasted image 20261221205358.png]]

![[Pasted image 20261221205531.png]]




## The Simplex Method

**In 1947, George B. Dantzig developed a technique to solve LP**
**this technique is referred to as the simplex method.**

![[Pasted image 20261221205708.png]]


在凸优化框架下，线性规划的目标函数和约束集均具有凸性，其可行域是一个**凸多面体（Convex Polytope）**。线性规划的核心几何性质是：**最优解必在凸多面体的极点（顶点）处取得**。单纯形法正是利用这一性质，从一个初始顶点出发，沿着多面体的棱（Edge）向能使目标函数值改善的相邻顶点移动，直到找不到进一步改善的路径为止。由于问题的凸性，此时达到的局部最优解即为全局最优解。


**以下先给出一个单纯形法的例子。**

![[Pasted image 20261221210948.png]]

**首先，假定原问题是一个很特殊的形式。我们可以找到 m 个不在 z 中出现，并且构成单位阵 I 的变量。同时我们假定等式右侧的限制都大于 0.**
**通过将其他变量设置为 0，我们可以很轻松的解出这几个变量的取值，以及 z 的一个取值。**

![[Pasted image 20261221211300.png]]

**这样是一个合法的答案，但是未必是最优的。事实上我们可以看到，它也的确不是最优的。 x1 x2 x3 的系数都 >0 接下来我们希望增大其中的某一个变量，来增大 z 的值。**

**这里我们选择了 x1，但是不能无序增大，我们有一定的限制，即所有变量都应该是正的。由于仍然固定 x2 = 0, x3 = 0，这里正在变化的变量只有 x1 和 x456。我们按照不等式约束把它写开来，可以观察到x4 对于 x1 的限制是最紧的。于是我们把 x4 离开基，x1 进入基** 

![[Pasted image 20261221211608.png]]

**我们通过初等行变换实现换基的操作。**


![[Pasted image 20261221211920.png]]
![[Pasted image 20261221211907.png]]

**重复此操作，直到某个时刻出现所有非基元素的系数都变成了负数，于是得到问题的最优解。**


![[Pasted image 20261221212713.png]]

**几种特殊情况。**
**注意这个过程中：Slack variables can enter the basis. A previously leaving variable can enter again.**


### 通用数学描述

考虑标准型线性规划问题（以极小化问题为例）：

$$\begin{aligned} \min_{x} \quad & c^\top x \\ \text{s.t.} \quad & A x = b \\ & x \ge 0 \end{aligned}$$

其中 $A \in \mathbb{R}^{m \times n}$（设 $\mathrm{rank}(A) = m < n$），$b \ge 0 \in \mathbb{R}^m$，$c \in \mathbb{R}^n$。

#### (1) 代数分解与基方程

将变量下标集 $\{1, 2, \dots, n\}$ 划分为**基集** $\mathcal{B}$（包含 $m$ 个线性无关列的索引）和**非基集** $\mathcal{N}$（其余 $n-m$ 个索引）：

- 矩阵 $A$ 分解为 $A = [B \mid N]$，其中 $B \in \mathbb{R}^{m \times m}$ 为可逆的基矩阵；
    
- 向量 $x$ 分解为 $x = \begin{bmatrix} x_B \\ x_N \end{bmatrix}$，目标系数 $c = \begin{bmatrix} c_B \\ c_N \end{bmatrix}$。
    

约束方程 $A x = b \implies B x_B + N x_N = b$，将基变量用非基变量表示：

$$x_B = B^{-1}b - B^{-1}N x_N$$

令非基变量 $x_N = 0$，得到一个**基可行解（BFS，对应几何上的一个顶点）**：

$$x_B = B^{-1}b \ge 0, \quad x_N = 0$$

#### (2) 目标函数表达与检验数（Reduced Cost）

将 $x_B$ 代入目标函数：

$$z = c^\top x = c_B^\top x_B + c_N^\top x_N = c_B^\top B^{-1}b + (c_N^\top - c_B^\top B^{-1}N) x_N$$

定义非基变量 $j \in \mathcal{N}$ 的**检验数（Reduced Cost）** $\bar{c}_j$：

$$\bar{c}_j = c_j - c_B^\top B^{-1} A_j$$

- **判定法则**：
    
    - **最优性条件**：若对所有 $j \in \mathcal{N}$，均有 $\bar{c}_j \ge 0$，则当前解 $x = [x_B^\top, 0^\top]^\top$ 即为全局最优解（因为增大任何非基变量 $x_j$ 都会导致 $z$ 增加或不变）。
        
    - **进基法则**：若存在 $\bar{c}_e < 0$，说明增加非基变量 $x_e$ 可以降低目标函数值，选择 $x_e$ 作为**进基变量**。
        
    

#### (3) 步长确定（最小比值测试）

当非基变量 $x_e$ 从 $0$ 增加到 $\theta > 0$ 时，基变量随之改变：

$$x_B = B^{-1}b - \theta (B^{-1} A_e)$$

记 $d = B^{-1} A_e$。为了保持可行性（$x_B \ge 0$），必须满足：

$$x_{B, i} - \theta d_i \ge 0 \implies \theta \le \frac{x_{B, i}}{d_i} \quad (\text{对所有 } d_i > 0)$$

得到最大移动步长 $\theta^*$ 及**出基变量**索引 $l \in \mathcal{B}$：

$$\theta^* = \min_{i \in \mathcal{B}, d_i > 0} \frac{x_{B, i}}{d_i} = \frac{x_{B, l}}{d_l}$$

- 若所有 $d_i \le 0$，则步长 $\theta$ 可取至 $+\infty$，说明问题**无界（Unbounded）**。





### Phase I of The simplex Method


**我们刚刚提到的求解只是单纯形法的阶段二。接下来我们来看阶段一，即给定一个 LP 问题，如何转化成可以用阶段二求解的问题。**


![[Pasted image 20261221213736.png]]
![[Pasted image 20261221213745.png]]


这里首先通过乘 -1，将所有的 b 变成 >=0 然后通过补齐人工变量凑出一个 bfs


因为 $w'$ 的上界是 $0$，最优终止后正好分成 PPT 列的三种情况：

1. **最优值** **$w' = 0$****，且基里没有人工变量，说明所有 $x^a = \mathbf{0}$，当前的 $x$ 满足 $Ax = b, x \ge \mathbf{0}$，且基里的 $m$ 个变量全都是原变量 $x$ 中的分量，它们在 $A$ 中对应的列正好组成一个可逆的 $m \times m$ 基矩阵。直接删掉人工变量 $x^a$ 的列，把目标换回原问题的 $z$（**别忘了把基变量从** **$z$** **的表达式里消掉**），就可以无缝开启 Phase II。
    
2. **最优值** **$w' < 0$****（原问题无解）**假设原问题 `(P)` 存在任意可行解 $\bar{x}$（$A\bar{x} = b, \bar{x} \ge \mathbf{0}$），那么 $(\bar{x}, \mathbf{0})$ 一定是 `(Q)` 的可行解且能让 $w' = 0$，这与最优值 $w' < 0$ 矛盾。因此 `(P)` 必然不可行（infeasible），直接终止。
    
3. **最优值** **$w' = 0$****，但基里还留着某些人工变量 $x_k^a$ 既然 $w' = -\sum x^a = 0$ 且 $x^a \ge \mathbf{0}$，那么**就算** **$x_k^a$** **还赖在基里，它的取值也一定恰好是** **$0$**——也就是说，这是一个**退化的基本可行解**（degenerate BFS）。我们不能直接把这一列删掉，因为删掉后基变量就不足 $m$ 个了；必须盯着 $x_k^a$ 所在的第 $i$ 行方程来看：
    
    $$x_k^a + \sum_{j \in N_{\text{orig}}} \bar{a}_{ij} x_j + \sum_{l \in N_{\text{art}}} \bar{a}_{il} x_l^a = 0$$
    
    （**注意记号陷阱：** PPT 这里简写成了 $a_{ij}$，但它指的不是初始矩阵 $A$ 的元素，而是**当前终表中原非基变量** **$x_j$** **对应的系数** **$\bar{a}_{ij}$**。）接下来其实还分两种子情况：
    
    - **子情况 A（PPT 写了的）：存在某个原非基变量** **$x_j$** **满足** $\bar{a}_{ij} \neq 0$。 直接以 $\bar{a}_{ij}$ 为主元做一次**退化旋转（pivot）**，让 $x_j$ 进基、$x_k^a$ 出基。这里一个常见疑问是：**“****$\bar{a}_{ij}$** **如果是负数也能做主元吗？”** —— **可以！** 因为这一行右端常数项是 $0$，（此时单纯形已经做完，非基变量取 0 的时候，基变量的取值全部都是 0，即 b 全部都是 0）整行除以任何非零数 $\bar{a}_{ij}$（正负无所谓）后右端项仍然是 $0$，再去消别的方程也只是加减 $0$ 倍，所有变量取值和 $w' = 0$ 纹丝不动，非负可行性完全不会被破坏。把 $x_k^a$ 踢出基后，再删掉它的列。
        
    - **子情况 B（PPT 漏写了的考点）：该行所有原非基变量的系数全为** $0$。 此时这行只剩下人工变量的线性组合等于 $0$（令人工变量为 $0$ 就是 $0 = 0$）。这说明原约束方程组 $Ax = b$ 里存在**线性相关的冗余约束**（$\operatorname{rank}(A) < m$）。直接把这整行冗余方程连同对应的基人工变量 $x_k^a$ 一起删掉即可，问题行数减少 1。













