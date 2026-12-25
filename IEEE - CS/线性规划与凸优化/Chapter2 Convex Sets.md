

## Convex Sets


### 凸集


![[Pasted image 20261218162119.png]]


**例子：半平面是凸的。**
**凸集和凸集的交集是凸的。**


![[Pasted image 20261218162700.png]]

**Ax = b 可以视为若干半平面的交，因此是一个凸集。**


![[Pasted image 20261218163421.png]]


**Proposition. The image of a convex set under an affine transformation is convex**
**性质：凸集原空间在线性变换下得到的像空间仍然是凸集。**
**按照定义证明即可。**


![[Pasted image 20261218163903.png]]

**注意这里的意思是，对于在 convS 中的任何一个点，都可以找到不超过 n + 1 个点在 S 中，使得它们的凸组合包含那个点。**



### 仿射独立和单纯形


![[Pasted image 20261218164245.png]]
![[Pasted image 20261218164418.png]]



**一般的 𝑚单纯形，实际上是概率单纯形 Δ在一个线性变换 𝑋下的像**

![[Pasted image 20261218164824.png]]


**单纯形一定是超平面。**





## Convex Functions

![[Pasted image 20261218165645.png]]
![[Pasted image 20261218170206.png]]




![[Pasted image 20261218170501.png]]
![[Pasted image 20261218170509.png]]

**证明还是比较简单的。**


**定义上镜图：**
**epif = {(x,y) 2 Rn+1 : x 2 S,y ≥ f(x)}**
**The prefix epi- means “above”, “over”**

上镜图是凸分析中描述函数性质的⼏何⼯具， 它将函数的数值⾏为转化为集合性质


**定理： f 是凸的当且仅当 f 的上镜图是凸集。**
**显然易证。**


**下面来看几个利用凸函数和琴声不等式证明不等式的例子：**

![[Pasted image 20261218171054.png]]
![[Pasted image 20261218171106.png]]






### More Properties of Convex Functions


**性质1：凸函数的局部极小值一定是全局最小值。**
**性质2：严格凸函数只有一个全局最小值。**


![[Pasted image 20261218171419.png]]





## First-order Condition for Convexity


![[Pasted image 20261218171928.png]]

**证明：根据凸函数的定义写开来，取极限即可。**

![[Pasted image 20261218172407.png]]

**完全根据凸函数的定义写开，但是中间套一层。**

**结合之前的定理可以自然推出：严格凸函数的一阶导为 0 的点，一定是全局最小值点。**



## Second-order Condition for Convexity


**定理：连续二阶可导的函数 f 的值域是一个开凸集，其是凸的当且仅当其二阶导矩阵是半正定的。**


![[Pasted image 20261218172709.png]]
![[Pasted image 20261218172822.png]]

**类似的定理：连续二阶可导的函数 f 的值域是一个开凸集，当其 Hessian 矩阵是严格正定的时候，f 是一个严格凸函数。**

**反之不成立：反例为 y = x\^4**


![[Pasted image 20261218172829.png]]




![[Pasted image 20261218174027.png]]
![[Pasted image 20261218174210.png]]



### Convexity-preserving Opertations


![[Pasted image 20261218174249.png]]
![[Pasted image 20261218174420.png]]

















