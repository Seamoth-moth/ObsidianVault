

**从本节开始，我们引入梯度下降的数值算法。**
**核心只有两个问题：如何选择 dk 和 tk, 以及如何才能确保 x 收敛。**

![[Pasted image 20261222153757.png]]



## Lipschitz Continuity and Step Size

**首先我们先来选择步长的范围。**


![[Pasted image 20261222154049.png]]


![[Pasted image 20261222154233.png]]



![[Pasted image 20261222154251.png]]





![[Pasted image 20261222160332.png]]

**证明是比较容易的。直观理解：一个函树如果存在绝对值大于 lambda 的特征值，那么总会出现一个方向，沿着该方向走，变化程度大于 L**

![[Pasted image 20261222154700.png]]
![[Pasted image 20261222154714.png]]






![[Pasted image 20261222160847.png]]
![[Pasted image 20261222160900.png]]

**下面给出基于二阶 hessain 阵的一个约束。**
**不要求 f 的凸性，因此比较强。**

**直观上：就是泰勒二阶展开，但是这里并没有给出二阶可微的条件，因此不能直接用泰勒函数去做。**
**证明上，首先构建一维函数，由牛顿-莱布尼茨公式，$g(1) - g(0) = \int_0^1 g'(t)\,dt$，两边各减掉一个 g'(0) 得到一个积分式，对这个式子取绝对值，按照柯西-施瓦茨不等式展开成两个 2-范数的成绩，然后根据 L smooth 化简，代回原式子即可得到结果。**


**拥有这个定理，我们就可以对步长 t 单位作一个估计。**
**我们可以说明，在 t ∈ \[0, 2/ L] 的时候，函数值一定是严格减小的。**

![[Pasted image 20261222161358.png]]



## convergence analysis


![[Pasted image 20261222222949.png]]

**依据之前的定理多次累加，我们可以说明 {x} 会收敛到一个梯度为 0 的点，但是我们不能保证这个点就是最优的。**

**同时我们还可以估计一个收敛速度的下界，但是可以看到，这个下界是比较差的。**

![[Pasted image 20261222162014.png]]
![[Pasted image 20261222162050.png]]
![[Pasted image 20261222162057.png]]


**需要说明的是，即使都是相同的 L -smooth 函数，收敛速度也有可能天差地别。**
**为了进一步分析收敛的快慢，我们需要引入强凸性的概念。**






## strong convexity



![[Pasted image 20261224220352.png]]

![[Pasted image 20261224220447.png]]
![[Pasted image 20261224220536.png]]

**证明是简单的，直接拆开来带入即可。**


![[Pasted image 20261224221024.png]]


**在此基础上，我们就可以展开收敛速度的分析了。**




![[Pasted image 20261224221150.png]]

**这个收敛速度就变成了非常快的 log 级别的做法。**

**证明不必完全背下来，但是应当理解其证明思路：利用各种 smooth 或者 strong connectivity 进行化简**

![[Pasted image 20261224221755.png]]



**下面我们来看一个二维收敛性的例子：**


![[Pasted image 20261224222125.png]]
![[Pasted image 20261224222151.png]]




## condition number


![[Pasted image 20261224222303.png]]

**condition number 比较小的时候，收敛速度快，称问题 min 1/2 (x \* Q\^T \* x) 是 well-conditioned**



![[Pasted image 20261224222924.png]]

几何根源在于：负梯度永远**垂直于当前等值线**，而在狭长椭圆的长边附近，法线几乎竖直指着短轴对面，根本不指着椭圆中心。




## Conclusion


![[Pasted image 20261224223144.png]]
![[Pasted image 20261224223151.png]]
![[Pasted image 20261224223158.png]]
![[Pasted image 20261224223220.png]]















