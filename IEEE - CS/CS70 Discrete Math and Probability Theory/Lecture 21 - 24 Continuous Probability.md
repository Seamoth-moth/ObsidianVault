



## Continuous Probability I


![[Pasted image 20251119164554.png]]

![[Pasted image 20251119164518.png]]

![[Pasted image 20251119164347.png]]

**注意：fx本身不代表任何概率，只有fx和一个x的小区间相乘才有意义**

![[Pasted image 20251119205123.png]]

![[Pasted image 20251119164753.png]]

**expo分布就是把e^λ在大于0时的图像沿 y = 1/2 翻转**

**expo分布是时间连续下的几何分布**

![[Pasted image 20251119210434.png]]
![[Pasted image 20251119210441.png]]



### Summary

![[Pasted image 20251119164832.png]]

![[Pasted image 20251119165213.png]]

**注意独立的表述形式也是根据一个区间定义的。**

![[Pasted image 20251119205635.png]]


![[Pasted image 20251119165237.png]]

![[Pasted image 20251119165328.png]]

![[Pasted image 20251119165432.png]]


## Continuous Probability II


![[Pasted image 20251119201840.png]]

![[Pasted image 20251119202359.png]]



![[Pasted image 20251119204120.png]]

![[Pasted image 20251119204213.png]]



## The central limit Therom

![[Pasted image 20251119213618.png]]
![[Pasted image 20251119213711.png]]


**任何分布在无穷大次试验的情况下都呈现出正态分布。
注意这里的无限次试验指的是无穷多个相同变量的和的平均值呈现正态分布，平均为nμ，方差为σ^2 * n**
**(前提条件是期望和方差都是有限值)**




注，备忘：
![[Pasted image 20251120171537.png]]






## Markov Chain


**马尔可夫链 -- 构建概率表达式，列出方程，用期望模拟事物运行的过程**

![[Pasted image 20251120192516.png]]
![[Pasted image 20251120192536.png]]



**马尔可夫链的无记忆性特性：**

![[Pasted image 20251120193308.png]]
![[Pasted image 20251120193421.png]]
![[Pasted image 20251120193530.png]]

**注意这里的P是概率矩阵！**

**πX表示第X步马尔可夫链在不同状态的分布概率**




![[Pasted image 20251120173213.png]]


![[Pasted image 20251120173358.png]]

![[Pasted image 20251120173459.png]]

![[Pasted image 20251120185136.png]]

![[Pasted image 20251120185829.png]]


### **以下内容探讨马尔科夫链的不同状态**


**1、马尔可夫链存在不变分布，而且可能有任意多个**

![[Pasted image 20251120194015.png]]


![[Pasted image 20251120194420.png]]
![[Pasted image 20251120201734.png]]
![[Pasted image 20251120201823.png]]

**证明过于困难，详见课程notes**

![[Pasted image 20251120191123.png]]



### 马尔可夫链的应用：


**计算抵达一个状态所需要花费的平均步数**

**计算先抵达一个数据集的概率**


![[Pasted image 20251120202955.png]]



注意马尔科夫链不同应用场景下不同的初始公式

求概率 - sigma p * P()
求平均步长期望 - E\[\] = k + sigma P * E\[\]


(这些特性依赖于马尔可夫链的无记忆特性)



![[Pasted image 20251120191708.png]]







## Last But Not Least...

![[Pasted image 20251120191859.png]]

![[Pasted image 20251120191926.png]]


**Power of course：**
**fight ignorance！**
**Tools for Rationality！**
**Think it through -- verify what you know and you concluded carefully and completely and simply**

![[Pasted image 20251120192118.png]]











