


## Convex Optimization Problems



**以下是一个优化问题的最标准形式：**
**Optimization problem in standard form**

![[Pasted image 20261218174508.png]]
![[Pasted image 20261218174815.png]]


![[Pasted image 20261218174851.png]]

**一些比较概念性的东西**
**以下是严格的 凸优化问题的定义：**

![[Pasted image 20261218175029.png]]


一个函数 $f : \mathbb{R}^n \to \mathbb{R}$ 称为**拟凸函数**，如果它的定义域 $\operatorname{dom} f$ 是凸集，且**对任意实数** **$\alpha \in \mathbb{R}$****，它的** **$\alpha$****-下水平集（sublevel set）都是凸集**：

$$S_\alpha = \{x \in \operatorname{dom} f : f(x) \le \alpha\} \text{ 是凸集}$$

它有一个等价的代数写法（“弱化版 Jensen 不等式”）：对定义域内任意 $x, y$ 和任意 $\theta \in [0, 1]$，

$$f\big(\theta x + (1 - \theta) y\big) \le \max\{f(x),\, f(y)\}$$


![[Pasted image 20261218175732.png]]





## Somestandard convex problems


**主要要记住并学会识别不同的简称。**

![[Pasted image 20261218180338.png]]
![[Pasted image 20261218180403.png]]
![[Pasted image 20261218180415.png]]
![[Pasted image 20261218180524.png]]
![[Pasted image 20261218180553.png]]


**以下这一页没有考试要求，主要想展示的东西是， SDP  的表达力完全包含 LP 和 SOCP**

![[Pasted image 20261218181313.png]]





## Transforming problems



![[Pasted image 20261218181559.png]]
![[Pasted image 20261218181609.png]]



**本部分主要技巧：数学变形和换元。**
**重在实践而不是理论。**



