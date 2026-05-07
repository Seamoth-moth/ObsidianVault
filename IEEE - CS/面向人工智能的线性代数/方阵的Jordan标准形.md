
## 一、方阵的 Jordan 标准型



![[Pasted image 20260323172243.png]]
![[Pasted image 20260323172254.png]]

**两个n阶Jordan块， lambda 不同 ， 二者不相似**

![[Pasted image 20260323172423.png]]

**幂零约当块的 lambda 值为0；**

![[Pasted image 20260323172452.png]]
![[Pasted image 20260323172509.png]]


### 5、一般矩阵的Jordan标准型计算


![[Pasted image 20260326181639.png]]

(1):
lambda E - A 相似于 lambdaE - J 由 A 相似于 E。
每有一个特征值为 lambda 的约当块，减完之后秩减。n - rank 即为个数

![[Pasted image 20260326182348.png]]







## 二、方阵的化零多项式



![[Pasted image 20260326182943.png]]

![[Pasted image 20260326183133.png]]


![[Pasted image 20260326183644.png]]




#### Caylay-Hamilton定理

![[Pasted image 20260326183721.png]]

**证明： P<sup>-1</sup>AP = J** 
**f(P<sup>-1</sup>AP) = J = P<sup>-1</sup>f(A)P**
**约当标准型是分块矩阵，可以设J = diag{J1, J2, J3 ...} 然后分别依次带入。**
**对于每一个约当块 ，其对角线为 lambda 阶数不超过n，经过特征多项式的 n 次方幂之后一定得到 零矩阵**



#### 方阵的最小多项式


![[Pasted image 20260326190602.png]]
![[Pasted image 20260326190617.png]]

**(1) 反正不是，假设有余式，则带入可以得出余式也是化零多项式，与 最小多项式的已经存在的条件满足。**
**(2) 存在性：上述定理。 唯一性：假设存在两个，相减得到次数更低，如果不等于0，则存在次数更低的最小多项式。**
**(3)** 
![[Pasted image 20260326191113.png]]




![[Pasted image 20260326191341.png]]
![[Pasted image 20260326191349.png]]

![[Pasted image 20260326191832.png]]


定理：设𝐴为𝑛阶方阵. 那么𝜆为𝐴的特征值 ⇔ 𝑚A(𝜆) = 0

![[Pasted image 20260326192218.png]]


**设 A为复数域上N 阶方阵. 那么A 相似于对角阵的充分必要条件是 A的最小多项式 没有重根**

**充分性：易证，假设相似于对角阵，对角阵的最小多项式没有重根，相似矩阵的最小多项式相同**
**反正：A相似于约当块，每个约当块都是1阶约当块才能保证没有重根。**


























