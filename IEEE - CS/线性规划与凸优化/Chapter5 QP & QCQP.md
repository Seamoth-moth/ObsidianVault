

![[Pasted image 20261221220521.png]]
![[Pasted image 20261221220529.png]]




### Example：Linear Least Squares Regression

**我们先以 Linear Least Squares Regression 作为一个例子引入。**

![[Pasted image 20261221220607.png]]
![[Pasted image 20261221220631.png]]
![[Pasted image 20261221220642.png]]

**这里按照列空间构造满秩矩阵，这样才能在按照 0 补全 X 之后，仍然满足：**$$\boldsymbol{y} - \boldsymbol{X}\boldsymbol{w}^* = \boldsymbol{y} - (\boldsymbol{X}_1, \boldsymbol{X}_2)\begin{pmatrix} \boldsymbol{w}_1^* \\ \mathbf{0} \end{pmatrix} = \boldsymbol{y} - \boldsymbol{X}_1\boldsymbol{w}_1^*$$
![[Pasted image 20261221221339.png]]

**一阶导等于 0 仍然是不变的，所以我们可以依据这个式子求最终答案。**
**这个方法在 X 不满秩的时候同样成立。**




### General Unconstrained QP


**于是得到 QP 问题的一般解法。**


![[Pasted image 20261221221543.png]]
![[Pasted image 20261221221551.png]]
![[Pasted image 20261221221606.png]]


**解法二：**

矩阵拆分 + 配方。

![[Pasted image 20261221221620.png]]





















