
**学习本章内容时，应该学会类比一元函数中的重要概念！**

![[Pasted image 20250901215106.png]]




## 6.1 多元函数

**本章主要探讨多元函数的基本概念**


![[Pasted image 20250901215140.png]]
![[Pasted image 20250901215156.png]]
![[Pasted image 20250901215258.png]]

![[Pasted image 20250901215400.png]]
![[Pasted image 20250901215416.png]]
![[Pasted image 20250901215420.png]]

![[Pasted image 20250901215440.png]]
![[Pasted image 20250901215506.png]]
![[Pasted image 20250901215720.png]]


## 6.2 多元函数的极限

**和一元函数一样，本章先从极限入手**

![[Pasted image 20250901221439.png]]
![[Pasted image 20250901221513.png]]
![[Pasted image 20250901221520.png]]

![[Pasted image 20250901221557.png]]
![[Pasted image 20250901221607.png]]


![[Pasted image 20250901221617.png]]
![[Pasted image 20250901221623.png]]
![[Pasted image 20250901221657.png]]


**在此提供两个案例供感受该定理的应用**
![[Pasted image 20250902134340.png]]
![[Pasted image 20250902134348.png]]



![[Pasted image 20250901221738.png]]
![[Pasted image 20250901221748.png]]


**出现形如sin(...)通常同时乘除一个数来进行代换。**



## 6.3 多元函数的连续性

![[Pasted image 20250902134444.png]]
![[Pasted image 20250902134518.png]]
![[Pasted image 20250902134553.png]]


![[Pasted image 20250902134627.png]]



## 6.4 偏导数和全微分

**由本节内容正式进入多元函数的导数和微积分**

![[Pasted image 20250902134659.png]]
![[Pasted image 20250902134732.png]]


![[Pasted image 20250902134807.png]]
![[Pasted image 20250902134818.png]]



![[Pasted image 20250902134823.png]]
![[Pasted image 20250902134832.png]]


![[Pasted image 20250902134856.png]]
![[Pasted image 20250902134910.png]]
![[Pasted image 20250902135117.png]]


**偏导数存在但是不可微的例子证明，一元函数与多元函数在可导与可谓的关系上存在某种实质性差异**

![[Pasted image 20250902135232.png]]
![[Pasted image 20250902135522.png]]


**注意，虽然全微分的定义中没有明确说明，但是ρ->0的条件蕴含了△x和△y均->0**
**以及，非常自然和符合常识的，为了凑出已经满足定义的微分式，必须要求证明中的α1和α2趋近于0，进而要求偏导函数的连续性。**

**类似的概念可以扩展到所有的多元函数**





## 6.5 复合函数微分法 & 一阶全微分的形式不变形和高阶微分

![[Pasted image 20250902144420.png]]
![[Pasted image 20250902145306.png]]
![[Pasted image 20250902145315.png]]


**证明思路：**
**首先证明y不变时，由deltaX引起的u，v函数值的改变恰好也会引起f函数值的改变，故deltaX->0时，依据定义，deltaF比deltaX就是F关于x的偏导数**
**其次，根据F可微，列出全积分式，带入，取deltaX->0，化简即可得出目标式子**


![[Pasted image 20250902205605.png]]
![[Pasted image 20250902205623.png]]

![[Pasted image 20250902205640.png]]





![[Pasted image 20250902205651.png]]
![[Pasted image 20250902205725.png]]

**意思即是可以先对于u和v微分，再将du和dv拆成关于xy的d式子**


![[Pasted image 20250902210036.png]]
![[Pasted image 20250902210041.png]]




![[Pasted image 20250902210211.png]]
![[Pasted image 20250902210219.png]]





![[Pasted image 20250902213305.png]]
**注意对于复合函数求二阶偏导的时候，不要忘记一阶导数也是复合函数！**
![[Pasted image 20250902213742.png]]

**注意：高阶微分和对一个变量求高阶偏导本质上是两个完全不同的东西！切勿搞混！**


经典例题：

![[Pasted image 20250903071554.png]]

**“对于其中任意一点 (x0 ,y0 )与直线 y=y0的交集是一个开区间”这个条件保证了对于每个固定的 y，x 的取值范围是连通的，即相当于确保对于一个y只有一个函数值F(y)**

有了这个定理，问题10，11也可迎刃而解。

**换言之，问题9为我们提供了一种判断多元函数是否可以转化为单元函数的方法**



## 6.6 方向导数和梯度

![[Pasted image 20250903072020.png]]

**注意：方向导数中的自变量是t！**


![[Pasted image 20250903072415.png]]
![[Pasted image 20250903072428.png]]



![[Pasted image 20250903073207.png]]
![[Pasted image 20250903073213.png]]



![[Pasted image 20250903073259.png]]
![[Pasted image 20250903073326.png]]

**或许可以将其看作是柯西不等式？每一个cosx代表t在一个坐标轴方向上分量与t的夹角，而且对于多元函数来说，所有cos的平方和都是相同的1，根据欧几里得空间的性质即可获得。**



![[Pasted image 20250903073740.png]]




## 6.7 多元函数的微分中值定理与泰勒公式

**本章节中大部分定理的证明都依赖于将多元函数转化为一个参数t的单元函数，并在应用一元函数的微分中值定理与泰勒公式的过程中根据链式法则对于t求导，凑出deltaX与deltaY**


![[Pasted image 20250903124835.png]]
![[Pasted image 20250903124852.png]]
![[Pasted image 20250903125202.png]]





![[Pasted image 20250903130501.png]]
![[Pasted image 20250903130642.png]]
![[Pasted image 20250903130756.png]]


**请注意：**
**一元函数中的泰勒公式，在X0处展开，展开后是关于X的多项式，X0带入具体值**
**二元函数中的泰勒公式，在(X0,Y0)处展开，展开后是关于deltaX和deltaY的多项式，X0，Y0带入具体值**
**然而在实操中，对于二元函数的展开，常常将X0Y0取固定值如0,0，而将deltaX和deltaY记作新的X,Y ，本质没有变，但符号注意转换**
**例如，在(1,1)处泰勒展开，那么对应的deltaX =x-1 deltaY = y-1**

**二者有着相似但是不完全相同之处，务必区分清楚，不要引起混淆**




![[Pasted image 20250903130946.png]]

![[Pasted image 20250903135239.png]]





## 6.8 隐函数存在定理

![[Pasted image 20250903204320.png]]
![[Pasted image 20250903204417.png]]


具体证明如下：


![[131bce1d6e45576d68ef97dff29a5736.jpg]]
![[8d0d0c0dce792afc6ce8f7a1f3fd9729.jpg]]
![[3edb30c22b763b4f03de3700d8b74c53.jpg]]



**核心思路：**
**先保证存在X0，Y0使得F(x,y)=0**
**然后证明存在F(x)。由于函数的连续性，以及F在y上的偏导≠0可以证明，在区间（X0+-σ，Y0+-σ）上一定会存在一一对应的F(x)和y**
**然后证明F(x)的连续性。同样依据连续性可以证明。**
**最后证明隐函数的导数**



![[Pasted image 20250903205342.png]]


**然而实际问题中，隐函数求导具有多种方法**

![[Pasted image 20250903210208.png]]
![[Pasted image 20250903210233.png]]




![[Pasted image 20250903210703.png]]
![[Pasted image 20250903210727.png]]
![[Pasted image 20250903210743.png]]



![[Pasted image 20250903211436.png]]
![[Pasted image 20250903211455.png]]
![[Pasted image 20250903211725.png]]

![[Pasted image 20250903212743.png]]




## 6.9 极值问题

![[Pasted image 20250905143616.png]]

![[Pasted image 20250905143653.png]]
![[Pasted image 20250905143730.png]]
![[Pasted image 20250905144916.png]]
![[Pasted image 20250905144925.png]]



**核心证明思路：二元函数的泰勒展开**
**当B^2<AC时，相当于二次方程式的delta<0，故符号一定不会发生改变**
**当B^2=AC时，距离说明即可**
**当B^2<AC时，在一定领域之内，只要满足deltaX->0，deltaY->0即可，故可随意放缩。只要出现符号不一致，即可说明不是极值点**






![[Pasted image 20250905145507.png]]
![[Pasted image 20250905145524.png]]



![[Pasted image 20250905145700.png]]
![[Pasted image 20250905145719.png]]
![[Pasted image 20250905145929.png]]



![[Pasted image 20250905151608.png]]




## 6.10 曲面论初步

![[Pasted image 20250905163829.png]]
![[Pasted image 20250905164117.png]]
![[Pasted image 20250905164130.png]]





![[Pasted image 20250905164155.png]]
![[Pasted image 20250905164336.png]]
![[Pasted image 20250905164615.png]]
![[Pasted image 20250905164633.png]]
![[Pasted image 20250905164657.png]]



**以上内容实际上给出了两种不同的求法向量和法平面的方法：**
**其一：直接求出点P0处的偏导，带入可得。**
**其二：分别固定u和v，求出两条曲线方向上的切向量，然后叉乘。（所取的u，v是根据P0的坐标决定的）**



## 6.10 经典例题

![[Pasted image 20250905225731.png]]
![[Pasted image 20250905225742.png]]
![[Pasted image 20250905225756.png]]
![[Pasted image 20250905225804.png]]

**请注意：在证明偏导数存在性和连续性时，虽然都涉及了路径 y=0，但两者的本质不同，导致结果不同。**

**证明存在性时：这里使用的是单变量极限，只考虑沿一条路径（x 轴）的变化，且极限值被 bounded 函数控制，因此极限存在。**

**证明连续性时：这里虽然也用了路径 y=0，但目的是展示二元极限不存在。偏导数的连续性需要从所有方向接近 (0,0)时极限都存在且相等，但沿一条路径极限就不存在，因此偏导数不连续。**









**证明可微的题型可以着重注意一下**



![[Pasted image 20250906130420.png]]


![[Pasted image 20250906130440.png]]

**解答：将积分式内部泰勒展开，然后根据φ积分即可，将rcosφ视为deltaX，将rsinφ视为deltaY**











