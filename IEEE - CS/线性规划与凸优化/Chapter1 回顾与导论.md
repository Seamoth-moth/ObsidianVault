


![[Pasted image 20261218153939.png]]

**主要记忆点：最小化，以及所有等式约束都是 <= 0**




## Introduction


### Global and Local Optima


Traditional techniques for general nonconvex problems involve compromises 

local optimization methods (nonlinear programming) 
• find a point that minimizes f0 among feasible points near it 
• can handle large problems, e.g., neural network training 
• require initial guess, and often, algorithm parameter tuning 
• provide no information about how suboptimal the point found is

global optimization methods 
• find the (global) solution 
• worst-case complexity grows exponentially with problem size 
• often based on solving convex subproblems


Maximum and minimum are called **extremum**.
Global extremum may not exist.



**A function f is called coercive if and f (x) → +∞ as ∥ x ∥ → ∞.**

![[Pasted image 20261218155139.png]]




### Optimality Conditions for Unconstrained Optimization



#### 回顾：梯度与一阶导数


![[Pasted image 20261218155422.png]]

**回顾一下多维空间映射到多维空间的函数的导数的定义。**

![[Pasted image 20261218155533.png]]


![[Pasted image 20261218155802.png]]
**老生常谈。回顾面向人工智能的线性代数中学到的矩阵微积分。**

![[Pasted image 20261218155846.png]]

**这里引入了梯度的定义，即导数的转置。**

![[Pasted image 20261218160030.png]]


**极值点处一阶导为 0.**
**证明思路还是很有意思的，构造了距离 d, 用到了链式法则。**
**stationary point （驻点）：一阶导为 0 的点。**


#### 回顾：Hessina 矩阵与二阶泰勒展开


![[Pasted image 20261218160544.png]]

**对于 f: Rn -> Rm 矩阵仍然存在，但是是 m * n * n 的大小，因此没有标准写法，在这里也不做讨论。**



![[Pasted image 20261218160705.png]]
![[Pasted image 20261218160848.png]]

**回顾：泰勒展开具有唯一性。**
**此处展示了一个利用泰勒展开的唯一性求一阶导和二阶导的例子。**
**同时以上例子告诉我们，对于形如二次型的式子 x^T * A * x ，总可以认为 A 是对称的，因为我们可以通过调整 A 使得其变得对称，并且不修改原始式子**


![[Pasted image 20261218161021.png]]
**链式法则同样成立。**



#### 回顾：正定矩阵与半正定矩阵


**矩阵的特征值，老生常谈。**
**在凸优化中， 默认正定性的讨论的前提条件是对称性。**

**正定与半正定，判断方法：**
(1) 特征值全部 >0 ( >= 0)
(2) 顺序主子式全部 >0 (>=0) 

**但是判断负定只能用 (1) 不能用 (2)**

![[Pasted image 20261218161851.png]]

**极小值处的黑塞矩阵是半正定的。**
**同时反过来我们可以说明，如果黑塞矩阵正定，并且梯度为 0，那么该点就是一个局部最小值。**

















