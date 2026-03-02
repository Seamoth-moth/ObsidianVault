
## Comparator

**第一种方法：使用接口**
**自行创建一个接口，为所有实现了接口方法的对象提供一个max方法，然后实现这个接口。**
**或者使用java类内置的comparable接口，更高效泛用**




![[Pasted image 20251015200555.png]]

![[Pasted image 20251015200023.png]]

![[Pasted image 20251015200441.png]]

![[Pasted image 20251015200722.png]]





**第二种方法：**
**内置一个类，实现Comparator接口，并在需要比较的方法中传入comparator对象作为比较**



![[Pasted image 20251015195543.png]]
![[Pasted image 20251015195612.png]]


![[Pasted image 20251015195808.png]]




## Exceptions



![[Pasted image 20251015202445.png]]



## Iteration

![[Pasted image 20251015202919.png]]


![[Pasted image 20251015203352.png]]




![[Pasted image 20251015203449.png]]




![[Pasted image 20251015204030.png]]




## Object

![[Pasted image 20251015204704.png]]

![[Pasted image 20251015205517.png]]
![[Pasted image 20251015204833.png]]

![[Pasted image 20251015205227.png]]

![[Pasted image 20251015205415.png]]



## Command Line programming - Gitlet Preview



![[Pasted image 20251016210227.png]]




![[Pasted image 20251016210751.png]]


![[Pasted image 20251016210731.png]]


![[Pasted image 20251016210959.png]]


![[Pasted image 20251016211324.png]]
![[Pasted image 20251016211309.png]]



**2和3和以上的图片本质上相同**
**都是指向过去版本中相同的文件来节约开支**

![[Pasted image 20251016211622.png]]





![[Pasted image 20251016211537.png]]


![[Pasted image 20251016211853.png]]



![[Pasted image 20251016212015.png]]








![[Pasted image 20251016212343.png]]
![[Pasted image 20251016212241.png]]






![[Pasted image 20251016212440.png]]





## Asymptotics


![[Pasted image 20251016214058.png]]

![[Pasted image 20251016215604.png]]

![[Pasted image 20251017180010.png]]




## **Disjoint Sets**


![[Pasted image 20251017134026.png]]



![[Pasted image 20251017140015.png]]



![[Pasted image 20251017140153.png]]

![[Pasted image 20251017140319.png]]


**Weighted Quick Union 中树的高度严格满足：高度 h ≤ \[log₂n**\]

**为什么？**

**证明前的准备工作：**

**定义节点一次移动为：将这个节点连接至一个新的节点。**
**节点经历移动的时候，必定是因为树连接过程中，自己的树的weight更小，故每经历一次移动，节点所在的树的大小至少翻一倍！**

**又我们注意到：经过一次树合并之后，如果树的高度增加了，必定是两个高度相同且比操作后树高度少1的树进行了合并。**


**下用数学归纳法证明：对任意大小n的树，均有h ≤ log₂n***

**n = 1时，h = 0，成立**
**n = 2时，h = 1，成立**
**假设n = n1之前，均成立**
**考虑n = n1 + 1的情形：假设该树由两个子树m1， m2合并而来，对应高度 h1， h2。**
**如果树高 h = max{h1，h2}，则由假设，h ≤ \[log₂max{h1, h2}\] ≤ \[ log₂(h1 + h2) \]**
**如果h1 = h2 = h，合并后树高为h + 1， 那么由 h ≤ \[ log₂min{h1, h2} \] ：**
	**h + 1≤ \[ log₂min{h1, h2} \] + 1 ≤ \[ log₂min{h1, h2} \+ 1]   ≤ \[ log₂( n )]** 

**故 n = n1 + 1的情形成立。**

**故对任意的n均成立**






## ADTs，Sets，Maps，BSTs

**BST search 的复杂度是logN**


![[Pasted image 20251019124227.png]]


**优秀，理想且优美的BST实现应该具有以下的代码结构：**

**核心思想是将树作为参数传递。请注意！尽管形如tree.get(xxx)或者tree.find(xxx)的想法是十分自然的，不要这样做，因为在null的情况无法调用find，所以必须分出情况讨论，这很不好！破坏了递归的自然特性！**

**三个核心操作：Find，Insert and Delete**

![[Pasted image 20251020215132.png]]

![[Pasted image 20251020215332.png]]
![[Pasted image 20251020215423.png]]





![[Pasted image 20251019142138.png]]





**BST trees performance：**

![[Pasted image 20251019220337.png]]



## **B Trees**

![[Pasted image 20251019221821.png]]

![[Pasted image 20251019221759.png]]



![[Pasted image 20251019222430.png]]


![[Pasted image 20251019222629.png]]


![[Pasted image 20251019223144.png]]

![[Pasted image 20251019223235.png]]



### **进化路径：**

**树**
**-> 二分搜索，二叉树**
**-> 在Disjoint Sets 中，我们可以非常特殊地考虑weighted union的情况，因为不需要比较节点元素的大小**
**-> 在非Disjoint Sets情况中，tree可能退化为链表，所以我们需要处理tree不bushy的情况**
**-> random情况下，tree的表现也在logN左右，但是我们不能保证每一次增加元素都是随机的**
**-> 我们优化了树成为了B tree，保证tree一定是bushy的。其中不变量为：所有叶子的高度一定是相同的。对于非叶子的节点，如果其有K个元素，那么它一定有K + 1个子节点**。
*注意我们增加一个元素的时候，一定是先加到叶子上，叶子不够了再往节点上加*

**-> Badnews : Btree的实现很困难，而且最优美的算法不一定是最有效率的算法**

![[Pasted image 20251020125204.png]]


**-> Red - Black Trees**


## LLRB (Left-Leaning  Red Black Binary Searth Tree)


**Tree Rotation：**
**向左旋转，即让右节点成为新的父节点。反之亦然。**
**对于没有右节点的树定义向左旋转，这是没有意义的。**



![[Pasted image 20251020130103.png]]


![[Pasted image 20251020130317.png]]


**LLRB 和 2-3 Tree 之间存在单射**


![[Pasted image 20251020131113.png]]
![[Pasted image 20251020131126.png]]

**每有一个red节点，tree height 就加一**

![[Pasted image 20251020131233.png]]


### 好的性质：

**LLRB每一个节点最多只有一个红色分支（指向它自身的分支和指向其他的分支之和）；每一个叶子到树根的黑色分支数量相同。**


![[Pasted image 20251020131705.png]]
![[Pasted image 20251020132539.png]]

**实际的代码实现中，只需要增添关键三行即可完成任务**

**核心思路在于：add()方法返回的是增加了目标节点的tree object**
**所以只需要思考自身节点的处理逻辑，处理完之后再返回就不会出问题。**


![[Pasted image 20251020224336.png]]


**非常巧妙：建议加入更高更妙的编程思想。**
**实际编程中，也可以将节点视为红或黑，根节点总是为黑。**

![[Pasted image 20251020140002.png]]
![[Pasted image 20251020140648.png]]




## Hash


![[Pasted image 20251020141747.png]]

![[Pasted image 20251020142012.png]]

![[Pasted image 20251020143916.png]]


![[Pasted image 20251020144831.png]]

![[Pasted image 20251020150139.png]]


![[Pasted image 20251020150947.png]]

**One key thing to remember is that when we override the equals() method, we have to also override the hashCode() method to ensure equal objects have the same hashCode**


**HashSet工作原理：元素-> HashCode -> Reduced (取余数，etc.) -> 在对应索引存入值，必要时resize**
**HashMap工作原理：键值对 -> KeyHashCode -> Reduced (取余数，etc.) -> 在对应索引存入键值对，必要时resize**

**取余数得到可控的索引，才能用array压缩运行时间。**

**但在某些情况下，hash可以作为索引 (比如sha-1 hash，应用于git中)**
**但这种情况不是为了考虑性能，仅仅是为了区别文件。**



### Summary

![[Pasted image 20251020151538.png]]











