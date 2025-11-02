



## Software Engineering I

### -- The philosophy of Simple and fighting Complexity

![[Pasted image 20251026204247.png]]

![[Pasted image 20251026205435.png]]

![[Pasted image 20251026205637.png]]

![[Pasted image 20251026205959.png]]

![[Pasted image 20251026210129.png]]

![[Pasted image 20251026210218.png]]

**总结：养成良好的变成习惯，拒绝重复，拒绝复杂。**





## Sorting


**basic sorting - O(N^2)   低效且耗时**

**heap - Sorting - O NlogN， 但是有θN的内存消耗**



### **In - Heap sort -- 节省内存开支**

![[Pasted image 20251027133415.png]]
![[Pasted image 20251027133702.png]]

### Merge sort

![[Pasted image 20251027134141.png]]



### Insertion Sort

![[Pasted image 20251027134210.png]]

![[Pasted image 20251027134340.png]]

![[Pasted image 20251027140343.png]]


### Compare Solutions

![[Pasted image 20251027140332.png]]

![[Pasted image 20251027140500.png]]




## Quick Sort


![[Pasted image 20251027144137.png]]

**通过将第一个元素设为pivot，划分为两个区域，左边区域元素全部比pivot小，右边元素全部比pivot大。**
**通过一次操作，我们确保立pivot一定是在正确的位置上，并由此将一个大问题拆分成了两个小问题。（左子问题排序和右子问题排序。）**


![[Pasted image 20251027144551.png]]

![[Pasted image 20251027145850.png]]

![[Pasted image 20251027145917.png]]

![[Pasted image 20251027145535.png]]


**理论上，Quick Sort在最好情况下复杂度为NlogN，最坏情况下复杂度为N^2。但是实际上，Quick Sort是最快的排序算法，而且平均运行时间接近于NlogN**

![[Pasted image 20251027150330.png]]

![[Pasted image 20251027150520.png]]

**可以这样去考虑：QS和BST二者所做的比较次数本质上是相同的。
BST是每插入一个元素就完成所有当前情况下针对于这个元素的排序，QS是在随机选取元素作为节点建立二叉树的过程中将所有剩余元素与其进行比较。**

![[Pasted image 20251027151539.png]]

![[Pasted image 20251027151619.png]]





## Software Engineering II


**Main Idea: Still to erase complexity**

**Using simple interfaces and modules**

![[Pasted image 20251027175248.png]]

![[Pasted image 20251027175714.png]]

![[Pasted image 20251027175850.png]]

![[Pasted image 20251027180117.png]]

![[Pasted image 20251027180332.png]]

![[Pasted image 20251027180521.png]]

![[Pasted image 20251027180756.png]]


## Quick Sort II

**本节旨在解决极端情况下pivot始终指向第一个的问题。**

![[Pasted image 20251027210024.png]]

![[Pasted image 20251027210227.png]]
![[Pasted image 20251027210708.png]]
![[Pasted image 20251027210645.png]]

![[Pasted image 20251027210752.png]]




### 具体性能分析如下：

**Hoare Partitioning可以极大地提升效率**

![[Pasted image 20251027211254.png]]

![[Pasted image 20251027212008.png]]

![[Pasted image 20251027213654.png]]

![[Pasted image 20251027213617.png]]

**取得严格的中位数需要花一些功夫，导致总体表现比不上随机取值。**



### Sorting Stability

![[Pasted image 20251027214634.png]]

![[Pasted image 20251027214740.png]]






## Software Engineering III


**抗争的指导**

![[Pasted image 20251029151449.png]]

![[Pasted image 20251029151548.png]]

![[Pasted image 20251029151922.png]]

![[Pasted image 20251029152241.png]]


## Sorting and Algorithmic Bounds

![[Pasted image 20251029153947.png]]

![[Pasted image 20251029155755.png]]

![[Pasted image 20251029155651.png]]

![[Pasted image 20251029160511.png]]

![[Pasted image 20251029161429.png]]





## Count Sort - LSD Radix Sort


### Count Sort

![[Pasted image 20251029164424.png]]

![[Pasted image 20251029164546.png]]

![[Pasted image 20251029165833.png]]

![[Pasted image 20251029164955.png]]

![[Pasted image 20251029165609.png]]

![[Pasted image 20251029165749.png]]



### LSD Radix Sort -- Least significant digit

![[Pasted image 20251029170908.png]]

![[Pasted image 20251029170640.png]]


### MSD Sort 

![[Pasted image 20251029171424.png]]

![[Pasted image 20251029171335.png]]



## Sorting and Data Structure End


![[Pasted image 20251029191932.png]]

![[Pasted image 20251029191950.png]]

![[Pasted image 20251029192030.png]]


### Summary

![[Pasted image 20251029192747.png]]

![[Pasted image 20251029192944.png]]

![[Pasted image 20251029194541.png]]




## Compression


![[Pasted image 20251029195348.png]]

![[Pasted image 20251029195439.png]]

![[Pasted image 20251029195701.png]]

![[Pasted image 20251029195839.png]]

![[Pasted image 20251029200602.png]]

![[Pasted image 20251029201105.png]]

![[Pasted image 20251029201521.png]]

![[Pasted image 20251029201954.png]]




## Opitmal Compression and Kolmogorov Complexity


![[Pasted image 20251031170422.png]]

![[Pasted image 20251031170521.png]]

![[Pasted image 20251031170704.png]]

![[Pasted image 20251031171247.png]]

![[Pasted image 20251031171540.png]]

![[Pasted image 20251031171657.png]]
























