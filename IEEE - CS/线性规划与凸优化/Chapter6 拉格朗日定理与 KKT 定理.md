


## Lagrange Duality


![[Pasted image 20261221223157.png]]
![[Pasted image 20261221223209.png]]
![[Pasted image 20261221223221.png]]
![[Pasted image 20261221223440.png]]
![[Pasted image 20261221223930.png]]

- **第 1 页（提出痛点）：** 给定一个可行解 $x_0 = (1, 0)^T$（算出 $f(x_0) = 1$），不知道真最优值 $f^*$，怎么判断 $x_0$ 离最优还差多远？办法就是找一个 $f^*$ 的下界 $f_{\text{LB}}$，这样误差就被夹住了：$f(x_0) - f^* \le f(x_0) - f_{\text{LB}}$。而给 $f^*$ 找下界，等价于给所有可行点 $x \in X$ 的函数值 $f(x)$ 找统一的下界。
    
- **第 2 页（土办法凑下界）：** 把原 LP 的 3 条不等式各自乘上非负系数 $\mu_1, \mu_2, \mu_3 \ge 0$ 后相加，硬让左边各项系数凑成目标函数 $x_1 + 2x_2$，于是右边 $2\mu_1$ 白捡一个下界 $\psi(\mu)$。
    
- **第 3 页（把下界做到最紧 → 对偶 LP）：** 既然每个合法的 $\mu$ 都给一个下界，那当然要挑**最大**的那个下界，这就自然写出了右边的“对偶 LP”。算出来最优值 $\psi^* = 1$，而第 1 页的 $f(x_0)$ 正好也是 $1$——代回误差公式得 $0 \le f(x_0) - f^* \le 1 - 1 = 0$，**当场就把** **$x_0 = (1, 0)^T$** **认证成了全局最优解**。
    
- **第 4 页（升级成通用公式 → 拉格朗日对偶）：** “凑不等式系数”只对线性规划管用，碰到二次、指数等非线性问题根本凑不出来。于是第 4 页换了一个**对任意优化问题都通用**的造下界机器：拉格朗日函数 $\mathcal{L}(x, \mu)$，通过先在可行域内压低 $f(x)$、再松弛掉约束去求全局下确界 $\phi(\mu) := \inf_x \mathcal{L}(x, \mu)$，最后同样最大化 $\phi(\mu)$。

**总结：对偶问题的构造方式是，先写出拉格朗日函数，然后放宽 x 到全域，求出将 λ, μ 视为参数之后的最小值，然后变成关于 λ, μ 的最大化问题。**
**并且注意，μ >=0 是已有的限制。我们需要在函数的第一步要求 f(x) x∈D >= L(x, λ, μ) x∈ D。**



![[Pasted image 20261221224412.png]]

**注意构造拉格朗日函数的时候，需要让 f* 严格大于拉格朗日函数，因此要根据 f 的限制条件的不等号方向调整 L(x, lambfa, miu) 中的方向。**


![[Pasted image 20261221224947.png]]

**注意：PPT 上写错了，应该先放松函数，再放宽集合。**
$$f^* = \inf_{\boldsymbol{x} \in X} f(\boldsymbol{x}) \;\ge\; \inf_{\boldsymbol{x} \in X} \mathcal{L}(\boldsymbol{x}, \boldsymbol{\lambda}, \boldsymbol{\mu}) \;\ge\; \inf_{\boldsymbol{x} \in D} \mathcal{L}(\boldsymbol{x}, \boldsymbol{\lambda}, \boldsymbol{\mu}) = \phi(\boldsymbol{\lambda}, \boldsymbol{\mu})$$




![[Pasted image 20261221225114.png]]

核心思路：固定 x  之后，φ 函数是一个关于 lambda 和 miu 的超平面。在 x 中取 inf, 等价于无穷多个超平面的叠加，**利用定理：一族凸函数的逐点上确界（pointwise supremum）仍是凸函数，即可说明对偶问题永远凸的**。




![[Pasted image 20261221225300.png]]

**于是为了估算一个下界， 我们就可以求解拉格朗日函数延伸出的对偶凸优化问题。**




## Weak and Strong Duality

![[Pasted image 20261221225410.png]]


**此处引入了强对偶和弱对偶的概念。只有当强对偶成立的时候，估算出的 φ 函数的上界才严格等于 f*** 

**以下是几个例子，用于对于对偶性建立直观的认识：**

![[Pasted image 20261221225923.png]]
![[Pasted image 20261221225932.png]]



## Slater’s Condition for Convex Problems


![[Pasted image 20261221230018.png]]


**Slaster‘s 条件给了我们判断强对偶性的一个很强的条件：只要存在严格可行的点，那么强对偶性成立。对于仿射条件，可以放宽为非严格可行。**



![[Pasted image 20261221230554.png]]
![[Pasted image 20261221230621.png]]

**由于对偶是相对的，对偶问题的对偶问题是原问题，因此只要有一个问题满足存在可行解，就会出现强对偶性。但是只有当两个问题都可行的时候， f*  - φ 才是有意义的。**




![[Pasted image 20261221231319.png]]





## Strong Duality and KKT for Convex Problems



![[Pasted image 20261222102046.png]]



![[Pasted image 20261222102159.png]]

![[Pasted image 20261222102148.png]]




## KKT for Equality Constrained Convex Optimization Problem


**正常做题中，带入 KKT 一顿猛搞就可以，但是这个地方，我们需要先来研究一些定理和性质。**

**接下来的三页 PPT 会从零推导 KKT 的一个最干净的特例**——也就是**仅含线性等式约束** $\min f(\boldsymbol{x}) \text{ s.t. } \boldsymbol{A}\boldsymbol{x} = \boldsymbol{b}$ 时的最优性条件（高数里熟悉的拉格朗日乘数法）


![[Pasted image 20261222104113.png]]
![[Pasted image 20261222104214.png]]


![[Pasted image 20261222104225.png]]


**由以上两个定理自然导出以下的定理：**

![[Pasted image 20261222104336.png]]


**于是给出用 KKT 条件解等式约束问题的一般方法：**

![[Pasted image 20261222104528.png]]




### Equality Constrained Convex QP


![[Pasted image 20261222105650.png]]


**通常来讲，这里 A 并不满秩，限制条件个数小于未知数的个数。因此这个地方不能用 Ax = b 直接解出 x。**


![[Pasted image 20261222110739.png]]

**若 KKT 无界，要么原问题无解，要么原问题无界。原问题如果存在可行解，那么说明原问题无界。**


![[Pasted image 20261222112057.png]]
![[Pasted image 20261222112127.png]]
![[Pasted image 20261222112134.png]]


**核心结论：**
所以整页 PPT 翻译成大白话只有一句话：**哪怕原二次目标函数** **$\frac{1}{2}\boldsymbol{x}^T\boldsymbol{Q}\boldsymbol{x} + \boldsymbol{g}^T\boldsymbol{x}$** **在某些方向上是平的（****$\boldsymbol{Q}$** **半正定、不可逆），只要沿着等式约束允许你移动的方向（****$\operatorname{Null}(\boldsymbol{A})$****）它依然是严格往上翘的“碗状”（条件 3 / 4），最优解就依然唯一，KKT 矩阵** **$\boldsymbol{K}$** **就一定可逆**。




记下这一个事实（对称半正定 $\boldsymbol{Q} \succeq \boldsymbol{O}$ 的标准性质）：

$$\boldsymbol{x}^T \boldsymbol{Q} \boldsymbol{x} = 0 \iff \boldsymbol{Q}\boldsymbol{x} = \mathbf{0}$$

证明只有两行：由谱分解 $\boldsymbol{Q} = \boldsymbol{U}\boldsymbol{\Lambda}\boldsymbol{U}^T$（所有特征值 $\lambda_i \ge 0$），构造对称平方根 $\boldsymbol{Q}^{1/2} = \boldsymbol{U}\boldsymbol{\Lambda}^{1/2}\boldsymbol{U}^T$，于是

$$\boldsymbol{x}^T \boldsymbol{Q} \boldsymbol{x} = \boldsymbol{x}^T \boldsymbol{Q}^{1/2}\boldsymbol{Q}^{1/2}\boldsymbol{x} = \Vert{}\boldsymbol{Q}^{1/2}\boldsymbol{x}\Vert{}_2^2$$

模长为 $0$ 当且仅当 $\boldsymbol{Q}^{1/2}\boldsymbol{x} = \mathbf{0}$，两边再左乘 $\boldsymbol{Q}^{1/2}$ 立刻得 $\boldsymbol{Q}\boldsymbol{x} = \mathbf{0}$；反向显然。

（直觉上也非常好记：对于半正定矩阵，二次型函数 $g(\boldsymbol{x}) = \boldsymbol{x}^T\boldsymbol{Q}\boldsymbol{x} \ge 0$ 已经压在地板上了，哪个 $\boldsymbol{x}$ 让它踩到最小值 $0$，那个点的梯度 $2\boldsymbol{Q}\boldsymbol{x}$ 就必须为 $\mathbf{0}$。）




## General Equality Constrained Optimization Problem




![[Pasted image 20261222113436.png]]
![[Pasted image 20261222113339.png]]


**一般来说，对于一般的问题，拉格朗日函数写出来只满足必要条件，并不充分。**

上述的例子中，我们可以用极坐标化简。但是对于一般等式 $h(x, y) = 0$ 没法随手写出极坐标，所以搬出**隐函数定理（IFT）**：只要 $\nabla h(x_0, y_0) \neq 0$，就一定能在局部解出 $(t, \phi(t))$ 或 $(\psi(t), t)$，完美复用第 3–4 页的套路。于是正式定义**正则点（****$\nabla h \neq 0$****）******与******临界点（****$\nabla h = 0$****）**，并用三组关键反例划出边界：

- 满足拉格朗日条件**未必是极值**（$f = \Vert{}x\Vert{}^2, h = y - x^3 - 1$ 在 $(0,1)^T$ 处既非极大也非极小）；
    
- 在**临界点**处拉格朗日条件**可能直接失效**（$h = x^2 + y^2 = 0$ 的孤立点，以及 $h = y^2 + x^4 - x^3 = 0$ 的尖点）——所以解题时**必须同时检查“满足拉格朗日条件的正则点”和“可行的临界点”**。





### Appendix: Proof of Lagrange Condition


![[Pasted image 20261222115656.png]]
![[Pasted image 20261222115704.png]]

**隐函数存在定理保证隐函数存在，并且可以给出隐函数的导数。**

![[Pasted image 20261222115755.png]]




对复合函数 $g(\boldsymbol{y}) = f\big(x_1(\boldsymbol{y}), \dots, x_n(\boldsymbol{y})\big)$ 关于某一个 $y_\ell$（$\ell \in \{1, \dots, n-k\}$）求偏导，标准链式法则就是把**所有** **$n$** **条输入路径**的偏导乘积全部加起来：

$$\frac{\partial g(\boldsymbol{y})}{\partial y_\ell} = \sum_{j=1}^{n} \frac{\partial f(\boldsymbol{x})}{\partial x_j} \cdot \frac{\partial x_j(\boldsymbol{y})}{\partial y_\ell}$$

现在按 $j$ 的范围把求和拆成**前** **$n-k$** **项**和**后** **$k$** **项**：

- **前** **$n - k$** **项（****$j = 1, \dots, n-k$****）：** 这里 $x_j(\boldsymbol{y}) = y_j$。由于 $y_1, \dots, y_{n-k}$ 彼此独立，只有 $j = \ell$ 时 $\frac{\partial y_j}{\partial y_\ell} = 1$，其余 $j \neq \ell$ 全是 $0$！整整 $n-k$ 项几乎死光，只幸存一项：
    
    $$\sum_{j=1}^{n-k} \frac{\partial f(\boldsymbol{x}^*)}{\partial x_j} \frac{\partial y_j}{\partial y_\ell} = \frac{\partial f(\boldsymbol{x}^*)}{\partial x_\ell} \cdot 1 = \frac{\partial f(\boldsymbol{x}^*)}{\partial x_\ell}$$
    
- **后** **$k$** **项（****$j = n-k+1, \dots, n$****）：** 这里 $x_j(\boldsymbol{y}) = \phi_{j-(n-k)}(\boldsymbol{y})$。每一个 $\phi_p$ 都同时依赖于整个向量 $\boldsymbol{y}$，所以 $\frac{\partial \phi_{j-(n-k)}}{\partial y_\ell}$ 一般都不为 $0$，这 $k$ 项一个都消不掉，只能老老实实保留为求和号：
    
    $$\sum_{j=n-k+1}^{n} \frac{\partial f(\boldsymbol{x}^*)}{\partial x_j} \frac{\partial \phi_{j-(n-k)}(\boldsymbol{y}^*)}{\partial y_\ell}$$
    

两段加起来，再令它在极值点 $\boldsymbol{y}^*$ 处为 $0$，就是第二页的第一条式子。换个更清爽的写法，令 $p = j - (n - k)$，求和其实就是 $\sum_{p=1}^k \frac{\partial f(\boldsymbol{x}^*)}{\partial x_{n-k+p}} \frac{\partial \phi_p(\boldsymbol{y}^*)}{\partial y_\ell}$。


**这里 PPT 的矩阵形式中，右边的每一列一次对应 f, h1, h2, .. hn 等目标函数和约束条件，而左边的每一行对应每一个 yi 分量。**

![[Pasted image 20261222120133.png]]





## Inequality Constrained Problem



![[Pasted image 20261222122406.png]]


**ICP 是可以规约成 ECP 的** 
**如果最小值不落在任何不等式约束的边界上，那么直接转化成 ECP**
**否则，只保留约束生效的那些不定式，在一个小邻域内部，仍然可以转化成 ECP**

![[Pasted image 20261222122553.png]]

**于是统一形式，自然引出 KKT 的松弛互补性。**

留意一个定位：这种规约只是**事后的证明桥梁**（先假定手里已经拿到了某个局部极小点 $\boldsymbol{x}^*$ 及其活跃集 $J(\boldsymbol{x}^*)$），并不是说解题前可以直接把 (ICP) 等价改写成某一个固定的 (ECP) 来算。

注意：**此处要求 x* 具有正则性。正则性本来就是 KKT 必要条件定理写在条件里的显式前提**。



### Appendix: Proof for µ≥0


![[Pasted image 20261222122834.png]]

这只是一个**二维特例下的证明草图**，只是为了先把几何直觉和反证思路交待清楚，其证明思路并不严谨。


---


![[Pasted image 20261222130237.png]]


**反证假设：存在某个 $j_0$ 使得 $\mu_{j_0}^* < 0$。接着把 $j_0$ 从活跃集里剔除，记 $J'(\boldsymbol{x}^*) = J(\boldsymbol{x}^*) \setminus \{j_0\}$，并定义由其余全部活跃约束（等式约束 + $J'$ 中的不等式约束）共同围成的曲面：**

$$S = \big\{\boldsymbol{x} \in \mathbb{R}^n : h_i(\boldsymbol{x}) = 0,\ i=1,\dots,k;\;\; g_j(\boldsymbol{x}) = 0,\ j \in J'(\boldsymbol{x}^*)\big\}$$

这一步在动笔前用到了 3 个条件：

- **为什么** **$j_0$** **一定在活跃集** **$J(\boldsymbol{x}^*)$** **里？** 因为前面的规约中已经对所有不活跃约束 $j \notin J(\boldsymbol{x}^*)$ 设了 $\mu_j^* = 0$（也等价于互补松弛 $\mu_j^* g_j(\boldsymbol{x}^*) = 0$），既然 $\mu_{j_0}^* < 0 \neq 0$，就必然有 $j_0 \in J(\boldsymbol{x}^*)$、即 $g_{j_0}(\boldsymbol{x}^*) = 0$。
    
- **光滑性前提：** 调用隐函数定理要求 $h_i$ 与 $g_j$（至少在 $J'(\boldsymbol{x}^*)$ 中的那些）在 $\boldsymbol{x}^*$ 邻域内连续可微（$C^1$），$f$ 与 $g_{j_0}$ 在 $\boldsymbol{x}^*$ 处可微，其余不活跃的 $g_j$ 在 $\boldsymbol{x}^*$ 处连续。
    
- **维数边界自动满足（甚至含“角点”情形）：** 记 $K = k + \vert{}J'(\boldsymbol{x}^*)\vert{}$ 为定义 $S$ 的方程个数。由于正则性要求 $S$ 的 $K$ 个约束梯度再加上 $\nabla g_{j_0}(\boldsymbol{x}^*)$ 共 $K + 1$ 个向量在 $\mathbb{R}^n$ 中线性无关，必然有 $K + 1 \le n$，即 $K \le n - 1$。这意味着 $S$ 的切空间维数 $n - K \ge 1$，哪怕在“顶点/尖角”处（$K + 1 = n$），依然至少留着一条 1 维曲线让你溜进去；而另一个极端 **$K = 0$**（没有等式约束、且 $g_{j_0}$ 是唯一活跃约束）时，$S = \mathbb{R}^n$，正则性只剩 $\nabla g_{j_0}(\boldsymbol{x}^*) \neq \mathbf{0}$，直接取 $\boldsymbol{d}_0 = -\nabla g_{j_0}(\boldsymbol{x}^*)$ 和直线 $\boldsymbol{x}(t) = \boldsymbol{x}^* + t\boldsymbol{d}_0$ 即可。


---

![[Pasted image 20261222130249.png]]

Recall:
![[Pasted image 20261222131124.png]]



这里把 $S$ 在 $\boldsymbol{x}^*$ 处的 $K$ 个梯度按**列**排成 $\boldsymbol{A} \in \mathbb{R}^{n \times K}$：

$$\boldsymbol{A} = \big[\nabla h_1(\boldsymbol{x}^*),\dots,\nabla h_k(\boldsymbol{x}^*),\ (\nabla g_j(\boldsymbol{x}^*))_{j \in J'(\boldsymbol{x}^*)}\big]$$

所以切空间方程 $\nabla h_i(\boldsymbol{x}^*)^T \boldsymbol{d} = 0,\; \nabla g_j(\boldsymbol{x}^*)^T \boldsymbol{d} = 0$ 写成矩阵就是 $\boldsymbol{A}^T \boldsymbol{d} = \mathbf{0}$，即 $T(\boldsymbol{x}^*) = \operatorname{Null}(\boldsymbol{A}^T)$。

**把“****$\notin \operatorname{Null}(\boldsymbol{A}^T)^\perp$****”按量词翻开** 对线代基本定理 $\operatorname{Null}(\boldsymbol{B})^\perp = \operatorname{Range}(\boldsymbol{B}^T)$ 代入 $\boldsymbol{B} = \boldsymbol{A}^T$，就得到 $\operatorname{Null}(\boldsymbol{A}^T)^\perp = \operatorname{Range}(\boldsymbol{A}) = \operatorname{span}\{\text{A 的各列}\}$。 因为 $\boldsymbol{x}^*$ 是正则点，$\nabla g_{j_0}(\boldsymbol{x}^*)$ 不能被 $\boldsymbol{A}$ 的列线性表出，即 $\nabla g_{j_0}(\boldsymbol{x}^*) \notin \operatorname{Null}(\boldsymbol{A}^T)^\perp$。 把正交补的定义做逻辑取反：

- $\boldsymbol{v} \in W^\perp \iff \forall \boldsymbol{d} \in W,\ \boldsymbol{v}^T \boldsymbol{d} = 0$
    
- $\boldsymbol{v} \notin W^\perp \iff \exists \boldsymbol{d}_0 \in W,\ \boldsymbol{v}^T \boldsymbol{d}_0 \neq 0$
    

再加上 $W = T(\boldsymbol{x}^*) = \operatorname{Null}(\boldsymbol{A}^T)$ 是线性子空间（对取反封闭），如果找出的 $\boldsymbol{d}_0$ 导致内积 $> 0$，直接换成 $-\boldsymbol{d}_0 \in T(\boldsymbol{x}^*)$，立刻得到 $\nabla g_{j_0}(\boldsymbol{x}^*)^T \boldsymbol{d}_0 < 0$。


---

![[Pasted image 20261222130259.png]]

这一步逻辑最直白，只需确认**没有循环论证**：这里只用了 KKT 的条件 2（平稳性）和条件 3（互补松弛），完全没用到待证的条件 1（$\mu_j^* \ge 0$）。把 $\sum_{j=1}^m$ 按 $J'(\boldsymbol{x}^*)$、$\{j_0\}$、$j \notin J(\boldsymbol{x}^*)$ 拆成三段：

$$\nabla f(\boldsymbol{x}^*) = -\sum_{i=1}^k \lambda_i^* \nabla h_i(\boldsymbol{x}^*) - \sum_{j \in J'(\boldsymbol{x}^*)} \mu_j^* \nabla g_j(\boldsymbol{x}^*) - \mu_{j_0}^* \nabla g_{j_0}(\boldsymbol{x}^*) - \sum_{j \notin J(\boldsymbol{x}^*)} \underbrace{\mu_j^* \nabla g_j(\boldsymbol{x}^*)}_{=\,\mathbf{0}}$$

左乘 $\boldsymbol{d}_0^T$ 后，前两堆里每一个梯度都是 $\boldsymbol{A}$ 的列，而 $\boldsymbol{d}_0 \in \operatorname{Null}(\boldsymbol{A}^T)$，内积全部归零；整串式子塌缩成唯一一项：

$$\nabla f(\boldsymbol{x}^*)^T \boldsymbol{d}_0 = -\mu_{j_0}^* \big(\nabla g_{j_0}(\boldsymbol{x}^*)^T \boldsymbol{d}_0\big) = \underbrace{(-\mu_{j_0}^*)}_{>\,0}\cdot\underbrace{\big(\nabla g_{j_0}(\boldsymbol{x}^*)^T \boldsymbol{d}_0\big)}_{<\,0} < 0$$

三个负号相乘，严格小于 $0$。


---


![[Pasted image 20261222130308.png]]

![[Pasted image 20261222130319.png]]

**在反证假设 $\mu_{j_0}^* < 0$ 下，我先找到好方向 $\boldsymbol{d}_0$，再构造关于 $(t, \boldsymbol{\alpha})$ 的函数并用隐函数定理得到局部修正 $\boldsymbol{\alpha}(t)$，使曲线贴死在 $S$ 上且 $\boldsymbol{\alpha}'(0) = \mathbf{0}$（出发速度仍是 $\boldsymbol{d}_0$）；这样只要取充分小的正数 $t > 0$，就能让 $\boldsymbol{x}(t)$ 既留在完整可行域内、又使 $f$ 严格变小，直接导出矛盾。**

**这一部分中，构造了一个关于 (t, alpha) 的函数，又用隐函数存在定理说明 alpha 可以表示成 t 的函数，说明了t 充分小的时候一定可以任意取，同时初始方向仍然是 d0。**



#### 第 0 步：把所有留在 $S$ 上的约束统一改名为 $h_1, \dots, h_K$

- **在做什么：** 把 $j \in J'(\boldsymbol{x}^*)$ 的活跃不等式约束 $g_j$ 重新编号为 $h_{k+1}, \dots, h_K$，和原来的 $h_1, \dots, h_k$ 合并成 $\boldsymbol{h}(\boldsymbol{x}) = (h_1(\boldsymbol{x}), \dots, h_K(\boldsymbol{x}))^T$，于是 $S = \{\boldsymbol{x} \in \mathbb{R}^n : \boldsymbol{h}(\boldsymbol{x}) = \mathbf{0}_K\}$。
    
- **目的：** 一旦选定了 $S$，等式约束和 $J'(\boldsymbol{x}^*)$ 里的不等式约束在地位上完全相同——曲线必须让它们**同时恒等于** **$0$**。合并后才能直接写成一个向量方程 $\boldsymbol{h}(\boldsymbol{x}) = \mathbf{0}_K$ 喂给隐函数定理。
    
- **维度核对：** $\boldsymbol{h}$ 的输入是 $n$ 维点 $\boldsymbol{x}$，输出是 $K$ 维残差向量；它在 $\boldsymbol{x}^*$ 处的雅可比矩阵 $\dfrac{\partial \boldsymbol{h}(\boldsymbol{x}^*)}{\partial \boldsymbol{x}} = \begin{bmatrix} \nabla h_1(\boldsymbol{x}^*)^T \\ \vdots \\ \nabla h_K(\boldsymbol{x}^*)^T \end{bmatrix} \in \mathbb{R}^{K \times n}$，正好是列拼矩阵 $\boldsymbol{A} \in \mathbb{R}^{n \times K}$ 的转置，即 **$\dfrac{\partial \boldsymbol{h}(\boldsymbol{x}^*)}{\partial \boldsymbol{x}} = \boldsymbol{A}^T$**。
    

#### 第 1 步：构造辅助映射 $\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha})$

$$\underbrace{\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha})}_{n \times 1} = \underbrace{\boldsymbol{x}^*}_{n \times 1} + \underbrace{t}_{1 \times 1}\underbrace{\boldsymbol{d}_0}_{n \times 1} + \sum_{i=1}^K \underbrace{\alpha_i}_{1 \times 1}\underbrace{\nabla h_i(\boldsymbol{x}^*)}_{n \times 1} = \underbrace{\boldsymbol{x}^*}_{n \times 1} + \underbrace{t}_{1 \times 1}\underbrace{\boldsymbol{d}_0}_{n \times 1} + \underbrace{\boldsymbol{A}}_{n \times K}\underbrace{\boldsymbol{\alpha}}_{K \times 1}$$

- **在做什么：** 从 $\boldsymbol{x}^*$ 出发，先沿着切方向走 $t\boldsymbol{d}_0$，再加上一个位于**法空间** $\operatorname{Range}(\boldsymbol{A}) = \operatorname{span}\{\nabla h_1(\boldsymbol{x}^*), \dots, \nabla h_K(\boldsymbol{x}^*)\}$ 里的修正向量 $\boldsymbol{A}\boldsymbol{\alpha}$。
    
- **这一步的核心目的（为什么要这样加？）：**
    
    - **为什么不能直接用** **$\boldsymbol{x}^* + t\boldsymbol{d}_0$****？** 因为 $S$ 是弯曲的，直线切线一般会飘离 $S$（导致 $\boldsymbol{h}(\boldsymbol{x}^* + t\boldsymbol{d}_0) \neq \mathbf{0}_K$）。
        
    - **为什么不直接在** **$\mathbb{R}^n$** **里找满足** **$\boldsymbol{h}(\boldsymbol{x}) = \mathbf{0}_K$** **的** **$\boldsymbol{x}$****，而偏偏要把修正方向锁死在** **$K$** **维法空间** **$\operatorname{Range}(\boldsymbol{A})$** **里？** 因为隐函数定理要求**待解变量个数 = 方程个数**。$S$ 只提供 $K$ 个标量方程，如果直接把 $n$ 个坐标全当未知数，自由度过多（$n > K$），雅可比连方阵都不是；把修正向量限制为 $\boldsymbol{A}\boldsymbol{\alpha}$，未知数瞬间被压缩成**正好** **$K$** **个标量** **$\alpha_1, \dots, \alpha_K$**，与 $K$ 个方程严丝合缝！
        
    - **为什么选** **$\operatorname{Range}(\boldsymbol{A})$** **而不是随便挑** **$K$** **个基向量？** 一是因为它和切空间 $T(\boldsymbol{x}^*) = \operatorname{Null}(\boldsymbol{A}^T)$ **正交**，沿着法空间微调是“垂直拉回曲面”，不会破坏切向初速度 $\boldsymbol{d}_0$；二是直接让第 3 步的雅可比自然长成对称正定的 $\boldsymbol{A}^T\boldsymbol{A}$，连第 13 页那种“挑 $k$ 个线性无关列再重排坐标”的步骤都省了。
        
    
- **顺手算好** **$\tilde{\boldsymbol{x}}$** **的两个偏导（后面直接用）：**
    
    - 对标量 $t$ 求导：$\dfrac{\partial \tilde{\boldsymbol{x}}}{\partial t} = \boldsymbol{d}_0 \in \mathbb{R}^{n \times 1}$。
        
    - 对 $K$ 维向量 $\boldsymbol{\alpha}$ 求雅可比：第 $q$ 列是 $\dfrac{\partial \tilde{\boldsymbol{x}}}{\partial \alpha_q} = \nabla h_q(\boldsymbol{x}^*) \in \mathbb{R}^{n \times 1}$，拼满 $K$ 列正好是 $\dfrac{\partial \tilde{\boldsymbol{x}}}{\partial \boldsymbol{\alpha}} = \boldsymbol{A} \in \mathbb{R}^{n \times K}$。
        
    

#### 第 2 步：定义复合约束函数 $\tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha})$，对齐 IFT 模板

$$\tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha}) = \boldsymbol{h}\big(\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha})\big), \qquad \text{即 } \tilde{h}_p(t, \boldsymbol{\alpha}) = h_p\big(\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha})\big),\ p = 1, \dots, K$$

- **目的：** 把“对给定 $t$，求修正量 $\boldsymbol{\alpha}$ 让 $\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha})$ 落回 $S$ 上”翻译成隐函数定理的标准方程 $\tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha}) = \mathbf{0}_K$。
    
- **维度与第 12 页一般 IFT 逐一对号：**
    
    - 输入拆分为 $(t, \boldsymbol{\alpha}) \in \mathbb{R}^{1} \times \mathbb{R}^{K} = \mathbb{R}^{1+K}$：标量 $t$ 扮演第 12 页里**自变量**的角色（只是维度从一般情况缩成了 $1$），$\boldsymbol{\alpha} \in \mathbb{R}^K$ 扮演**被解出来的隐函数变量**的角色，输出 $\tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha}) \in \mathbb{R}^K$。
        
    - 基准锚点是 $(t_0, \boldsymbol{\alpha}_0) = (0, \mathbf{0}_K) \in \mathbb{R}^{1+K}$：代入验证 $\tilde{\boldsymbol{x}}(0, \mathbf{0}_K) = \boldsymbol{x}^*$，从而 $\tilde{\boldsymbol{h}}(0, \mathbf{0}_K) = \boldsymbol{h}(\boldsymbol{x}^*) = \mathbf{0}_K$，满足 IFT 的第一个硬条件（同时默认 $h_p$ 在 $\boldsymbol{x}^*$ 邻域内连续可微 $C^1$，而 $\tilde{\boldsymbol{x}}$ 是仿射映射，故复合函数 $\tilde{\boldsymbol{h}}$ 在 $(0, \mathbf{0}_K)$ 邻域内也是 $C^1$）。
        
    

#### 第 3 步：算出雅可比 $\dfrac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}}$ 并证明它可逆

先看 PPT 的分量算法（第 $(p, q)$ 个元素，标量）：

$$\frac{\partial \tilde{h}_p(0, \mathbf{0}_K)}{\partial \alpha_q} = \sum_{\ell=1}^{n} \frac{\partial h_p(\boldsymbol{x}^*)}{\partial x_\ell} \frac{\partial \tilde{x}_\ell(0, \mathbf{0}_K)}{\partial \alpha_q} = \sum_{\ell=1}^{n} \frac{\partial h_p(\boldsymbol{x}^*)}{\partial x_\ell} \frac{\partial h_q(\boldsymbol{x}^*)}{\partial x_\ell} = \nabla h_p(\boldsymbol{x}^*)^T \nabla h_q(\boldsymbol{x}^*)$$

再看一步到位的矩阵链式法则写法（省心又不容易错下标）：

$$\underbrace{\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}}}_{K \times K} = \underbrace{\frac{\partial \boldsymbol{h}(\boldsymbol{x}^*)}{\partial \boldsymbol{x}}}_{K \times n\;=\;\boldsymbol{A}^T} \cdot \underbrace{\frac{\partial \tilde{\boldsymbol{x}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}}}_{n \times K\;=\;\boldsymbol{A}} = \underbrace{\boldsymbol{A}^T \boldsymbol{A}}_{K \times K}$$

- **为什么一定可逆？** $\boldsymbol{A}^T\boldsymbol{A}$ 是 $K \times K$ 对称方阵。对任意非零向量 $\boldsymbol{v} \in \mathbb{R}^K \setminus \{\mathbf{0}_K\}$，有 $\boldsymbol{v}^T(\boldsymbol{A}^T\boldsymbol{A})\boldsymbol{v} = \Vert{}\boldsymbol{A}\boldsymbol{v}\Vert{}_2^2 \ge 0$。因为 $\boldsymbol{x}^*$ 是正则点，$\boldsymbol{A}$ 的 $K$ 个列向量线性无关（$\operatorname{rank}\boldsymbol{A} = K$），所以 $\boldsymbol{A}\boldsymbol{v} \neq \mathbf{0}_n$，严格有 $\Vert{}\boldsymbol{A}\boldsymbol{v}\Vert{}_2^2 > 0$。因此 $\boldsymbol{A}^T\boldsymbol{A} \succ \boldsymbol{O}$（对称正定），所有特征值严格为正，行列式 $\det(\boldsymbol{A}^T\boldsymbol{A}) > 0$，必然可逆。
    
- **目的：** 拿齐 IFT 的最后一张门票——$\det \dfrac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}} \neq 0$。直观上，这意味着沿着法空间动 $\boldsymbol{\alpha}$ 时，约束值 $\boldsymbol{h}$ 在所有 $K$ 个方向上的响应都不退化、互相不抵消，因此能唯一把飘离的切点拉回 $S$ 上。
    

（顺手留意 PPT 第 28 页的小笔误：`A = [∇h_1(x*), ..., ∇h̃_K(x*)]` 多印了个波浪号，应为 $\nabla h_K(\boldsymbol{x}^*)$。）

#### 第 4 步：调用 IFT 得到 $\boldsymbol{\alpha}(t)$，并证明 $\boldsymbol{\alpha}'(0) = \mathbf{0}_K$

- **IFT 的直接结论：** 存在 $\epsilon > 0$ 和唯一的 $C^1$ 函数 $\boldsymbol{\alpha} : (-\epsilon, \epsilon) \to \mathbb{R}^K$，满足 $\boldsymbol{\alpha}(0) = \mathbf{0}_K$ 且对所有 $\vert{}t\vert{} < \epsilon$ 恒有 $\tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha}(t)) = \mathbf{0}_K$。
    
- **计算初速度** **$\boldsymbol{\alpha}'(0)$****（先对恒等式关于** **$t$** **求导）：**
    
    $$\underbrace{\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial t}}_{K \times 1} + \underbrace{\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}}}_{K \times K} \underbrace{\boldsymbol{\alpha}'(0)}_{K \times 1} = \mathbf{0}_K$$
    
    移项解出（补上 PPT 第 29 页漏印的负号，对照第 12 页）：
    
    $$\underbrace{\boldsymbol{\alpha}'(0)}_{K \times 1} = -\underbrace{\left[\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial \boldsymbol{\alpha}}\right]^{-1}}_{K \times K} \underbrace{\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial t}}_{K \times 1}$$
    
    其中右边的列向量按链式法则展开：
    
    $$\underbrace{\frac{\partial \tilde{\boldsymbol{h}}(0, \mathbf{0}_K)}{\partial t}}_{K \times 1} = \underbrace{\frac{\partial \boldsymbol{h}(\boldsymbol{x}^*)}{\partial \boldsymbol{x}}}_{K \times n\;=\;\boldsymbol{A}^T} \underbrace{\frac{\partial \tilde{\boldsymbol{x}}(0, \mathbf{0}_K)}{\partial t}}_{n \times 1\;=\;\boldsymbol{d}_0} = \begin{bmatrix} \nabla h_1(\boldsymbol{x}^*)^T \boldsymbol{d}_0 \\ \vdots \\ \nabla h_K(\boldsymbol{x}^*)^T \boldsymbol{d}_0 \end{bmatrix} = \boldsymbol{A}^T \boldsymbol{d}_0$$
    
    因为 Step 1 选的就是 $\boldsymbol{d}_0 \in T(\boldsymbol{x}^*) = \operatorname{Null}(\boldsymbol{A}^T)$，所以 $\boldsymbol{A}^T\boldsymbol{d}_0 = \mathbf{0}_K$，代入立刻得 **$\boldsymbol{\alpha}'(0) = -(\boldsymbol{A}^T\boldsymbol{A})^{-1}\mathbf{0}_K = \mathbf{0}_K$**。
    
- **目的：** 证明为了把点拉回 $S$，所需的法向修正量 $\boldsymbol{\alpha}(t)$ 是 $t$ 的**高阶无穷小** **$o(t)$**——出发那一瞬间的法向修正速度为 $0$，保证下一步拼出的曲线不会被法向微调“带偏”初速度。
    

#### 第 5 步：回代定义曲线 $\boldsymbol{x}(t)$ 并逐项验收

$$\underbrace{\boldsymbol{x}(t)}_{n \times 1} \triangleq \tilde{\boldsymbol{x}}\big(t, \boldsymbol{\alpha}(t)\big) = \underbrace{\boldsymbol{x}^*}_{n \times 1} + t\underbrace{\boldsymbol{d}_0}_{n \times 1} + \underbrace{\boldsymbol{A}}_{n \times K}\underbrace{\boldsymbol{\alpha}(t)}_{K \times 1}, \qquad t \in (-\epsilon, \epsilon)$$

- **目的：** 把 IFT 吐出来的修正参数 $\boldsymbol{\alpha}(t)$ 塞回辅助点 $\tilde{\boldsymbol{x}}$，拿到一条真正的 $n$ 维光滑（$C^1$）曲线，供后面第 4–5 步沿 $t > 0$ 推进并套用链式法则。
    
- **逐条核对 3 个指标（注意两个零向量的维度）：**
    
    - **起点正确：** $\boldsymbol{x}(0) = \boldsymbol{x}^* + 0 \cdot \boldsymbol{d}_0 + \boldsymbol{A}\boldsymbol{\alpha}(0) = \boldsymbol{x}^* + \boldsymbol{A}\mathbf{0}_K = \boldsymbol{x}^* \in \mathbb{R}^n$。
        
    - **全程贴在** **$S$** **上：** $\boldsymbol{h}(\boldsymbol{x}(t)) = \boldsymbol{h}(\tilde{\boldsymbol{x}}(t, \boldsymbol{\alpha}(t))) = \tilde{\boldsymbol{h}}(t, \boldsymbol{\alpha}(t)) = \mathbf{0}_K$（对所有 $\vert{}t\vert{} < \epsilon$），因此 $\boldsymbol{x}(t) \subset S$。
        
    - **初速度正是** **$\boldsymbol{d}_0$****：** 对 $t$ 求导得 $\boldsymbol{x}'(t) = \boldsymbol{d}_0 + \sum_{i=1}^K \alpha_i'(t)\nabla h_i(\boldsymbol{x}^*) = \boldsymbol{d}_0 + \boldsymbol{A}\boldsymbol{\alpha}'(t) \in \mathbb{R}^{n \times 1}$。代入 $t = 0$ 时，$\boldsymbol{A}$ ($n \times K$) 乘 $\boldsymbol{\alpha}'(0) = \mathbf{0}_K$ ($K \times 1$) 得到 $\mathbf{0}_n$ ($n \times 1$)，故 **$\boldsymbol{x}'(0) = \boldsymbol{d}_0 \in \mathbb{R}^n$**。






曲线是 $\boldsymbol{x}(t) = \boldsymbol{x}^* + t\boldsymbol{d}_0 + \boldsymbol{A}\boldsymbol{\alpha}(t)$，其中 $\boldsymbol{\alpha}(0) = \mathbf{0}_K$。而 $\boldsymbol{x}'(0) = \boldsymbol{d}_0$ 等价于 $\boldsymbol{\alpha}'(0) = \mathbf{0}_K$，按导数定义，这就是在说当 $t \to 0$ 时 $\boldsymbol{\alpha}(t) = o(t)$——也就是说，为了把点拉回曲面 $S$ 所加的法向修正项 $\boldsymbol{A}\boldsymbol{\alpha}(t)$ 严格是 $t$ 的高阶无穷小。

要求初始方向是 d0，这样才能保证变化对于 梯度\*d 带来的影响是高阶小，不改变严格小于的符号方向。




---

拿到曲线 $\boldsymbol{x}(t) \subset S$ 后，要同时满足局部极小邻域、所有约束以及目标下降，分别得到 4 个正上界（再取最小即可）：

1. **曲线存在且留在** **$S$** **上：** $\vert{}t\vert{} < \epsilon_{\text{IFT}} \implies h_i(\boldsymbol{x}(t)) = 0\ (\forall i)$ 且 $g_j(\boldsymbol{x}(t)) = 0\ (\forall j \in J'(\boldsymbol{x}^*))$；
    
2. **落在局部极小邻域** **$B(\boldsymbol{x}^*, \delta)$** **内：** 因 $\boldsymbol{x}(t)$ 在 $t=0$ 处连续且 $\boldsymbol{x}(0) = \boldsymbol{x}^*$，$\exists \epsilon_\delta > 0$ 使 $\vert{}t\vert{} < \epsilon_\delta \implies \boldsymbol{x}(t) \in B(\boldsymbol{x}^*, \delta)$；
    
3. **不活跃约束不越界（Step 4）：** 对每个 $j \notin J(\boldsymbol{x}^*)$，有 $g_j(\boldsymbol{x}(0)) = g_j(\boldsymbol{x}^*) < 0$，由连续性 $\exists \epsilon_j > 0$ 使 $\vert{}t\vert{} < \epsilon_j \implies g_j(\boldsymbol{x}(t)) < 0$；
    
4. **$g_{j_0}$** **扎进内部且** **$f$** **严格下降（Step 5）：** 由链式法则与导数定义，
    
    $$\lim_{t \to 0^+} \frac{g_{j_0}(\boldsymbol{x}(t)) - g_{j_0}(\boldsymbol{x}^*)}{t} = \nabla g_{j_0}(\boldsymbol{x}^*)^T \boldsymbol{d}_0 < 0$$
    
    所以 $\exists \epsilon_{j_0} > 0$ 使 $t \in (0, \epsilon_{j_0}) \implies g_{j_0}(\boldsymbol{x}(t)) < g_{j_0}(\boldsymbol{x}^*) = 0$。同理对 $f(\boldsymbol{x}(t))$ 有 $\exists \epsilon_f > 0$ 使 $t \in (0, \epsilon_f) \implies f(\boldsymbol{x}(t)) < f(\boldsymbol{x}^*)$。
    

因为涉及的约束总数有限，取 $\epsilon^* = \min\{\epsilon_{\text{IFT}}, \epsilon_\delta, \min_{j \notin J(\boldsymbol{x}^*)} \epsilon_j, \epsilon_{j_0}, \epsilon_f\} > 0$。任取 $t \in (0, \epsilon^*)$，点 $\boldsymbol{x}(t)$ 既满足全部等式和不等式约束、又留在局部极小邻域内，同时 $f(\boldsymbol{x}(t)) < f(\boldsymbol{x}^*)$——与局部极小性矛盾，故必有 $\mu_{j_0}^* \ge 0$。





## Sufficiency of KKT Conditions for Convex Problems



**凸优化问题下，满足 KKT 条件的解就是最优解。**

![[Pasted image 20261222130342.png]]

这里 gj(x*) 活跃，因此一定是 0,，因而 gj(x) - gj(x*) <= 0


