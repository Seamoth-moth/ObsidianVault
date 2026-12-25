




## Steepest descent method


**我们之前的梯度下降算法中，取的下降方向 dk  = -gradient(f(x))**

**但是实际算法设计中，我们完全可以不选择这个方向。**

![[Pasted image 20261225100814.png]]

**比如，采取不同的范数定义方式，我们会得到不同的 dnsd，进而得到不同的 dk**

几个问题：

**1、dnsd 是怎么定义的？**

因为线性函数在闭单位球 $\{\Vert{}\boldsymbol{v}\Vert{} \le 1\}$ 上的最值一定在边界 $\{\Vert{}\boldsymbol{v}\Vert{} = 1\}$ 上取到，再加上范数对称（$\Vert{}-\boldsymbol{v}\Vert{} = \Vert{}\boldsymbol{v}\Vert{}$），直接令 $\boldsymbol{u} = -\boldsymbol{v}$ 就能算出这个最小值的精确大小：

$$\min_{\Vert{}\boldsymbol{v}\Vert{}=1} \nabla f(\boldsymbol{x})^T \boldsymbol{v} = -\max_{\Vert{}\boldsymbol{v}\Vert{}=1} \nabla f(\boldsymbol{x})^T (-\boldsymbol{v}) = -\max_{\Vert{}\boldsymbol{u}\Vert{}\le 1} \nabla f(\boldsymbol{x})^T \boldsymbol{u} = -\Vert{}\nabla f(\boldsymbol{x})\Vert{}_*$$

这就是 PPT 第 3 行末尾那句 $\nabla f(\boldsymbol{x})^T \boldsymbol{d}_{\mathrm{nsd}} = -\Vert{}\nabla f(\boldsymbol{x})\Vert{}_*$ 的由来。

_(注：若在某点_ _$\nabla f(\boldsymbol{x}) = \mathbf{0}$__，已经到了驻点，所有单位方向结果都是_ _$0$__；另外若选的范数单位球不严格凸，比如_ _$\ell_1$_ _或_ _$\ell_\infty$_ _范数，最优点_ _$\boldsymbol{d}_{\mathrm{nsd}}$_ _可能不唯一，任取其一即可。)_

**这里的 * 表示对偶范数。**
假设你选定了一个范数 $\Vert{}\cdot\Vert{}$ 来衡量向量（步长）的长度，那么任意向量 $\boldsymbol{z} \in \mathbb{R}^n$ 的**对偶范数**定义为：

$$\Vert{}\boldsymbol{z}\Vert{}_* \triangleq \sup_{\Vert{}\boldsymbol{v}\Vert{} \le 1} \boldsymbol{z}^T \boldsymbol{v} = \max_{\Vert{}\boldsymbol{v}\Vert{} = 1} \boldsymbol{z}^T \boldsymbol{v}$$
在欧式空间中，2范数的对偶范数就其本身。


2、为什么这里 dk 要再乘一个 $\Vert{}\nabla f(\boldsymbol{x})\Vert{}_*$  ？
乘上这个正标量主要有两个好处：

- **步长自然衰减 + 消掉分母：** 接近最优点时 $\nabla f(\boldsymbol{x}) \to \mathbf{0}$，$\Vert{}\nabla f(\boldsymbol{x})\Vert{}_*$ 跟着趋近于 $0$，方向向量长度 $\Vert{}\boldsymbol{d}_k\Vert{} = \Vert{}\nabla f(\boldsymbol{x})\Vert{}_*$ 自动缩水；而且等下算两个例子时，分母刚好被干净地约掉。
    
- **直接验证是下降方向：** 两边同时左乘 $\nabla f(\boldsymbol{x})^T$，代回上面刚推出来的式子：
    $$\nabla f(\boldsymbol{x})^T \boldsymbol{d}_k = \Vert{}\nabla f(\boldsymbol{x})\Vert{}_* \big(\nabla f(\boldsymbol{x})^T \boldsymbol{d}_{\mathrm{nsd}}\big) = -\Vert{}\nabla f(\boldsymbol{x})\Vert{}_*^2$$
    
    只要 $\nabla f(\boldsymbol{x}) \neq \mathbf{0}$，右边就严格小于 $0$，说明无论你换什么范数，**$\boldsymbol{d}_k$** **永远是合法的下降方向**。


**3、总结**

定义 A = 梯度的的对偶范数值
**不同范数下，最陡峭梯度下降的 dsn 点乘 gradint = -A**
**dsn 的取值是使得 dsn 点乘  gradient 取到 -A 的方向（可能有多个）**
**最终函数一阶近似下降的数值是 A^2**
**dx 的原范数长度是 A**




![[Pasted image 20261225101255.png]]




## Newton’s method



![[Pasted image 20261225101921.png]]

![[Pasted image 20261225102015.png]]


**Newton’s method takes a more “direct” path** 
**Newton’s method requires much fewer iterations, but each iteration is more expensive**


![[Pasted image 20261225104057.png]]
![[Pasted image 20261225104103.png]]

**当用一个传统的牛顿法求解 f(x) = 0 的时候，我们思路是在函数下方做一个切线，然后按照切线和 x 轴的交点去迭代。**

**凸优化中是类似的。最优点处的一阶导是等于 0 的，因此我们希望按照一阶导 = 0 的方程去进行迭代。**






## Analysis of Newton’s method



### 1D case


![[Pasted image 20261225105418.png]]

**证明：**
![[Pasted image 20261225105427.png]]




### Review 矩阵范数和诱导范数的定义


![[Pasted image 20261225110345.png]]

![[Pasted image 20261225110357.png]]

![[Pasted image 20261225110410.png]]



### 2D case



![[Pasted image 20261225110438.png]]


![[Pasted image 20261225110445.png]]
![[Pasted image 20261225110502.png]]
![[Pasted image 20261225110549.png]]




## Damped Newton’s Method


![[Pasted image 20261225111126.png]]


![[Pasted image 20261225113609.png]]
![[Pasted image 20261225113622.png]]




## Newton Direction for Equality Constrained Problem


**之前解的问题都是无限制的。这一节，我们探讨如何将限制拓宽到等式约束上。**

![[Pasted image 20261225134244.png]]
![[Pasted image 20261225134348.png]]


![[Pasted image 20261225134356.png]]
![[Pasted image 20261225134732.png]]


**线性**等式约束问题和之前的无约束牛顿法**不是“只是形式相似、本质不同”，而是本质上完全相同的同一个算法**——等价于在仿射子空间 $\{\boldsymbol{x} : \boldsymbol{A}\boldsymbol{x} = \boldsymbol{b}\}$ 上直接运行无约束牛顿法，因此连仿射不变性和“有限步阻尼 + 局部二次收敛”的两阶段定理都原封不动继承了下来。引入乘子 $\boldsymbol{\lambda}$ 写成 KKT 分块系统，只是为了避免显式计算零空间基 $\boldsymbol{F}$。




## Proximal gradient descent 近端梯度下降


**问题背景引入：**

![[Pasted image 20261225140454.png]]

**为什么这里能“把 Hessian $\nabla^2 f(x)$ 替换成 $\frac{1}{t}I$”？**

**这不是在说** **$\nabla^2 f(x) \approx \frac{1}{t}I$** **很准确。** 这是一个很粗糙的近似。
之所以这么替换合理，理由如下：

- **从“****$L$****-光滑上界”看，它是严格保证下降的二次包络（不依赖二阶导）：** 如果目标（或 $g$）是 $L$-光滑的，按之前证过的下降引理，只要步长满足 $0 < t \le \frac{1}{L}$（即 $\frac{1}{t} \ge L$），就有
$$f(z) \le f(x) + \nabla f(x)^T(z - x) + \frac{L}{2}\Vert{}z - x\Vert{}_2^2 \le f(x) + \nabla f(x)^T(z - x) + \frac{1}{2t}\Vert{}z - x\Vert{}_2^2 = \bar{f}_t(z)$$
    
    此时 $\bar{f}_t(z)$ 是 $f(z)$ 在全局范围内的严格二次上界，且在 $z = x$ 处相切。最小化上界得到的 $x^+$ 自动满足 $f(x^+) \le \bar{f}_t(x^+) \le \bar{f}_t(x) = f(x)$，连二阶导 $\nabla^2 f$ 根本不用存在。
    （证明 -> 按照定义选取一个值为起始  x -> f(x)）
    
- **替换成这样的形式方便计算**



![[Pasted image 20261225141728.png]]

**这里把不可微的 f 替换成可微的 g 和一个余项 h，控制 h 很小，就能得到比较好的解。**
**于是引出 proximal gradient descent**

![[Pasted image 20261225141824.png]]

**式子看着很麻烦，但实际上说的是同一件事情。对于当前的 xk-1, 我们寻找一个 z, 使得 1/2t \* || z - (xk-1 - t \* gradient( g(xk - 1) ))  || + h(z) ，然后令新的 xk = z**

**跟我们之前推导的定理是完全一样的。**

![[Pasted image 20261225143040.png]]

![[Pasted image 20261225143048.png]]








