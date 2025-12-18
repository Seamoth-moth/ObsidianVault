

![[Pasted image 20250927214134.png]]




![[Pasted image 20250928145740.png]]

**这是一个很有趣的结论。**
**为了确保递归，我们需要构造形如f(f,k)的东西**
**然后构造我们需要的f来**
**因此我们需要f接收两个参数，一个是函数，即它自身，另一个是k用于迭代**


![[Pasted image 20250928151453.png]]



![[Pasted image 20250928191404.png]]


![[Pasted image 20250928191836.png]]


![[Pasted image 20250928192527.png]]

**严格执行抽象分层对于写代码而言是有好处的！！**



![[Pasted image 20250929145740.png]]


![[Pasted image 20250929150943.png]]
![[Pasted image 20250929150834.png]]


**另：不允许在声明并赋值变量之后再声明变量非局部。**

![[Pasted image 20250929151609.png]]

**赋值语句只允许改变现有帧中的变量**

**但是请注意，对于可变数据类型来说，修改数据的内容而不修改数据的引用是可行的。**
![[Pasted image 20250929165300.png]]


**这再一次回到了对于数据“是什么”的疑问。**

**数据不等于部分和，它本身具有一个标签。标签不变的前提下，即使部分和改变，数据仍然是它自身。**



以下例子展示了如何在不支持面向对象的语言中实行面向对象的编程思想




![[Pasted image 20250929205932.png]]

![[Pasted image 20250929205947.png]]
![[Pasted image 20250929210640.png]]


**例：我们用函数和列表实现了字典的功能**。


![[Pasted image 20250929210845.png]]
![[Pasted image 20250929210902.png]]

![[Pasted image 20250929210917.png]]


注意；两种实现的区别！
第一种：返回dispatch函数，dispatch接受字符串，根据字符串决定执行函数
第二种：返回dispatch字典，函数接受字典作为参数，依据参数key对应的value输出结果

























![[Pasted image 20250929164801.png]]
![[Pasted image 20250929171040.png]]

**很多迭代器采用惰性计算**


![[Pasted image 20250929171358.png]]







![[Pasted image 20250929192453.png]]

![[Pasted image 20250929193017.png]]









![[Pasted image 20250929212226.png]]



![[Pasted image 20250929213155.png]]





![[Pasted image 20250929213435.png]]


![[Pasted image 20250929214006.png]]
![[Pasted image 20250929214428.png]]




[2.6 实现类和对象](https://composingprograms.netlify.app/2/6)

以上链接给出一个案例，告诉我们如何仅仅通过字典，列表，函数和信息传递实现类和对象


![[Pasted image 20250930162104.png]]
![[Pasted image 20250930162114.png]]
![[Pasted image 20250930162157.png]]
![[Pasted image 20250930162537.png]]
![[Pasted image 20250930162632.png]]
![[Pasted image 20250930162826.png]]
![[Pasted image 20250930162845.png]]






![[Pasted image 20251001171340.png]]













