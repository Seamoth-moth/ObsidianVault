

## 5.1 标量函数的梯度矩阵



![[Pasted image 20260420173117.png]]

![[Pasted image 20260420173224.png]]
![[Pasted image 20260420173722.png]]

**这里有个T 多打了**

![[Pasted image 20260423180510.png]]






![[Pasted image 20260423180520.png]]
![[Pasted image 20260423180533.png]]



![[Pasted image 20260423181003.png]]
![[Pasted image 20260423181011.png]]



![[Pasted image 20260423182502.png]]
![[Pasted image 20260423183024.png]]

![[Pasted image 20260423183941.png]]






## 5.2 矩阵函数的梯度矩阵

![[Pasted image 20260423184646.png]]

![[Pasted image 20260423184702.png]]
![[Pasted image 20260423184736.png]]




![[Pasted image 20260423190409.png]]
![[Pasted image 20260423190417.png]]


![[Pasted image 20260423190519.png]]
![[Pasted image 20260423190544.png]]



## 5.3 矩阵微分

![[Pasted image 20260423192508.png]]
![[Pasted image 20260423192722.png]]
![[Pasted image 20260423192809.png]]








![[Pasted image 20260423193956.png]]
![[Pasted image 20260423194342.png]]
![[Pasted image 20260504135242.png]]



**这个方法是相当有用的，我们来看几个例题。**
![[Pasted image 20260504141700.png]]

全微分法的核心在于利用迹（Trace）的性质。对于标量函数 $f$，其微分和梯度的关系为：$df = \text{tr}((\nabla_x f)^T dx)$。

1. **写出微分形式**：
    对 $f(x) = x^T Ax$ 两边求微分：
    $$df = d(x^T Ax) = (dx^T) Ax + x^T A (dx)$$
    
2. **利用标量的转置不变性**：
    
    因为 $df$ 是一个标量，所以 $(dx^T) Ax$ 的转置还是它本身：
    $$((dx^T) Ax)^T = x^T A^T dx$$
    
    于是微分式变为：
    $$df = x^T A^T dx + x^T A dx = x^T (A^T + A) dx$$
    
3. **提取梯度**：
    
    根据 $df = (\nabla_x f)^T dx$ 的定义，直接观察上式可得：
    $$(\nabla_x f)^T = x^T (A^T + A)$$
    
    两边取转置，得到梯度矩阵（通常按列向量排布）：
    $$\nabla_x f = (A + A^T) x$$
    

> **特别地**：如果 $A$ 是**对称矩阵**（即 $A = A^T$），那么结果简化为：
> $$\nabla_x (x^T Ax) = 2Ax$$





![[Pasted image 20260504141744.png]]

这道题要求的是**迹函数对矩阵的微分**。处理这类问题最强大的武器是**全微分法**，配合迹（Trace）的三个核心性质：

1. **线性**：$tr(A + B) = tr(A) + tr(B)$
2. **转置不变性**：$tr(A) = tr(A^T)$
3. **循环复写性**：$tr(ABC) = tr(BCA) = tr(CAB)$（非常关键！）

---

### 第一部分：求 $D_x f(X)$，其中 $f(X) = tr(XAXB)$

我们可以直接对函数求微分 $df$：

1. **应用乘积法则**：
    由于 $X$ 出现了两次，我们需要分别对两个 $X$ 位置求微分：
    $$df = tr(dX \cdot AXB) + tr(XA \cdot dX \cdot B)$$
    
2. **利用循环复写性整理**：
    为了提取出 $dX$，我们需要把 $dX$ 挪到乘积的最右边（或最左边）：
    - 第一项已经是 $tr((AXB) dX)$ 的形式。
    - 第二项 $tr(XAdXB)$，利用循环复写性，将 $B$ 移到前面：$tr(BXA \cdot dX)$。
        
3. **合并结果**：$$df = tr((AXB + BXA) dX)$$
    
4. **得出导数**：
    根据定义 $df = tr(D_X f \cdot dX)$，我们得到：$$D_X f(X) = (AXB + BXA)^T$$
    _(注：这里取决于你教材对 $D_X$ 的定义是行布局还是列布局，通常迹的导数直接取 $tr$ 后面的转置即可。)_

---

### 第二部分：求 $D_x g(X)$，其中 $g(X) = tr(AX^{-1})$

这部分涉及到逆矩阵的微分。

1. **逆矩阵的微分公式**：
    首先要记住（或推导） $d(X^{-1}) = -X^{-1} dX X^{-1}$。
    _(推导简述：由 $X X^{-1} = I$ 两边微分得 $dX \cdot X^{-1} + X \cdot d(X^{-1}) = 0$)_
    
2. **代入微分式**：
$$dg = tr(A \cdot d(X^{-1})) = tr(A \cdot (-X^{-1} dX X^{-1}))$$
    
3. **利用循环复写性整理**：
    我们要把 $dX$ 孤立出来。将最右边的 $X^{-1}$ 循环挪到最左边：
    $$dg = tr(-X^{-1} A X^{-1} \cdot dX)$$
4. **得出导数**：
    $$D_X g(X) = (-X^{-1} A X^{-1})^T$$
---

### 总结

处理矩阵迹的求导，套路非常固定：
- **第一步**：写出 $df$。
- **第二步**：利用矩阵微分运算法则展开。
- **第三步**：利用 $tr(ABC) = tr(BCA)$ 把 $dX$ 甩到最右边。
- **第四步**：$dX$ 左边剩下的那一坨转置一下就是答案。







## 三、矩阵函数的矩阵微分

![[Pasted image 20260504141912.png]]


![[Pasted image 20260504141933.png]]
![[Pasted image 20260504142328.png]]


### $P_{mn}$ 的定义

假设 $X$ 是一个 $m \times n$ 的矩阵，那么 $P_{mn}$ 是一个维度为 $mn \times mn$ 的方阵，其形式定义为：

$$\text{vec}(X^T) = P_{mn} \text{vec}(X)$$








