

## Heap & MinPQ



![[Pasted image 20251025152915.png]]



![[Pasted image 20251025153819.png]]

**注意Minheap只满足BT的性质而非BST！只是以上图中恰好表现为，左边的元素始终大于等于右边的元素。**


![[Pasted image 20251025153802.png]]

### 这个思路不好想，但是很符合Heap数据结构的定义


**只有最下层元素有空缺 -> 始终在最下层进行元素的增补操作**
**上层元素始终小于等于下层元素 -> 操作完之后需要对元素进行移动**



![[Pasted image 20251025154233.png]]



![[Pasted image 20251025154408.png]]


**可以将二维的结构表示成一维的！高妙的思想**


![[Pasted image 20251025154817.png]]



## **Abstract Data Structure Sumary**

### **区分一些概念：**

**Set, Map, Priority Queue, Disjointsets, List, Stack是基本的数据结构**

**LinkedList, array, ArrayList, Tree 2-3 Tree, BST, LLRB, Heap, Hashset/table, quick union/weighted quick union, heap是实现方式/算法**

**思考问题的时候务必理清概念**

![[Pasted image 20251025155401.png]]

![[Pasted image 20251025155511.png]]

![[Pasted image 20251025155825.png]]


**Tree 是一种思想**


![[Pasted image 20251025160409.png]]

**四种针对树遍历模式：前序，中序，后序，层序**


## Graph

![[Pasted image 20251025160744.png]]

![[Pasted image 20251025160845.png]]


![[Pasted image 20251025160854.png]]
![[Pasted image 20251025161514.png]]

### **Depth First Search**

![[Pasted image 20251025163313.png]]


**在这里同样有前序，后序和层序的概念之分：**

![[Pasted image 20251025164152.png]]

![[Pasted image 20251025164303.png]]

![[Pasted image 20251025164350.png]]


![[Pasted image 20251025163057.png]]



## BFS    breadth first Search

![[Pasted image 20251025165909.png]]

![[Pasted image 20251025170124.png]]


### graphAPI vs Cost


**API 会在极大程度上决定你的实现所花费的时间是多少。**
例如：对于一个函数，某种表示方式花费的复杂度是V^2， 另一种是V+E


**考虑一下两种表示方式：**


**第一种：adjacancy-Matrix：**
**建立一个N * N的表格，以Aij作为第i个节点到第j个节点的表示方式。1代表可连通，0代表不可连通。（Graph不一定对角对称，因为可能是有向的。）**
**在这种情况下，大部分操作都要花费V^2复杂度，因为你必须遍历整个列表才能得到一个节点所有的边**

**第二种：adjacency list representation**
**对于每一个节点创建一个列表，列表中写入可以从这个节点抵达的节点（同样考虑有向或者无向）这种情况通常是较优解，因为遍历所有的边只需要E复杂度**

**然而，对于一个非常联通的节点图，即节点之间两两连接的情况下，E和V^2差不多复杂，针对需要遍历所有Edge的操作，使用哪一种方式实现没有太大区分。**
**但是对于特定操作，如检测一条Edge（节点A和B是否联通），在充分联通的情况下，前者效率比后者高。后者仍需遍历列表，前者只需根据索引查找对应位置的元素即可。**

**(注意区分 "所有" 和 "一个" )**


![[Pasted image 20251025172133.png]]

![[Pasted image 20251025171935.png]]

![[Pasted image 20251025172341.png]]


![[Pasted image 20251025173550.png]]


![[Pasted image 20251025173627.png]]

![[Pasted image 20251025173717.png]]



### Shortest Path


![[Pasted image 20251026102822.png]]

**事实证明：**
**从一个节点到另一个节点的最短路径所组成的图案一定是一颗树！**

**并且注意到一个有V个节点的树总是有V-1条edge**

![[Pasted image 20251026103159.png]]


### Dijkstar 算法 （适用条件：所有边都是正的）

**建立一个fringe，存储所有点以及对应的距离，初始距离对应均为正无穷。**

**从点0点 (起点)， 其距离设为0，将其移出fringe，在fringe中将与0点链接的点的距离设为边长对应路径，然后选取其中路径最短的一个点，重复此操作，直到结束。**

**操作为：选一个点，将自己移出fringe，所有链接的点如果在fringe中，则将其的距离设置为Min(自身距离+路径距离, fringe 中已经存储的距离)，然后选取fringe中距离最短的一个点，重复操作**

**对零点的操作同样适用以上表述逻辑。**

**（注意：当我们选取一个链接的点重设路径，需要这个点在fringe中。选择一个点作为起点时，将其移出fringe）**

![[Pasted image 20251026104637.png]]



### dijkstar算法为什么是对的？

**从起点到一个点的最短路径 = Min(起点到其他点的最短路径 + 其他点到这个点的最短路径)**

**换而言之，对于fringe中任意一个点，其记录的数据是Min（已经走过的点到其的距离）**
**如果这个点的距离在fringe中是最小的，fringe中任意其他再走到这个的点的距离也一定比已记录的值大。**

**即这个点的最短路径已经是确定了的。**


![[Pasted image 20251026104844.png]]

![[Pasted image 20251026105121.png]]



## A* algorithm - Shortest path to single target

在针对单个目标的特定情况，D算法表现并不出色


![[Pasted image 20251026110051.png]]
**在设置权重的时候，我们采用distance(A,B) + h(A, B)**
**此处的h是人为的一个估计。也正因如此，h没有通解，不同算法和应用场景可以有不同的h。**

**例：地图上，h可取两点之间的线性距离。**



![[Pasted image 20251026105438.png]]

![[Pasted image 20251026110232.png]]

**heuristic ： 启发式的**



![[Pasted image 20251026110624.png]]


![[Pasted image 20251026110639.png]]







### **h有一些性质，但是我们现在不必了解（严重超纲）**
![[Pasted image 20251026105636.png]]


![[Pasted image 20251026105932.png]]

**详见UCB CS 188**

![[Pasted image 20251026105955.png]]


## Minimun Spanning Tree (最小生成树)

MST - minimum spanning tree
SPT - shortest path tree


![[Pasted image 20251026113139.png]]

**一个很自然的想法是，是否所有的MST都是某个节点的SPT？**
**遗憾的是，答案是否定的。**

![[Pasted image 20251026114039.png]]

**为了解决这个概念，我们引入另一个概念：分割和crossing edge，而它们具有极好的性质。**
![[Pasted image 20251026114411.png]]


**应用反证法即可轻松证明**

![[Pasted image 20251026114737.png]]

**遇到权重相同的情况，取任意其中之一可以保证一定得到一棵MST，但是不能保证所有其中的边都出现在MST当中。**
**即：可能有多棵MST**

下面讨论MST的实现


### Prim 算法

![[Pasted image 20251026115259.png]]

![[Pasted image 20251026115728.png]]

**巧妙的性质与相似**

![[Pasted image 20251026115918.png]]


### Kruskal 算法

![[Pasted image 20251026121117.png]]

![[Pasted image 20251026121325.png]]

![[Pasted image 20251026121850.png]]

**注意普通WQU是logV，但是加入PC之后是log * V**
**特定情况下，针对于已经排好序的edges list，我们只需要遍历其中的元素即可，故可以简化为log * N**


![[Pasted image 20251026122124.png]]
**答案是肯定的。不断追求极致的效率，这就是计算机科学的魅力所在。**
![[Pasted image 20251026153253.png]]



## Multi-dimensional data && Range Finding


**Problems ： Ranging ，Nearest object**

**针对2维数据而言，普通二叉树并不能很好的完成任务。**

**为此有若干解决方案。**

**核心思路：利用裁剪处理掉不需要考虑的数据。**

### 1、The Quard Tree

![[Pasted image 20251026155607.png]]

![[Pasted image 20251026160033.png]]

**3D data - Oct Tree**
以此类推

### 2、 K - D Tree (K - Dimendional Tree)

![[Pasted image 20251026162105.png]]

**核心思路：前K层数分别对应K个维度的空间划分。**
**每个节点仍然只有2个子节点。**


![[Pasted image 20251026161109.png]]


**在寻找最小值的过程中，有时我们没有办法单纯的做到只查找一边的值，因为以固定点为圆心，固定半径的圆可能覆盖两个区域。**

![[Pasted image 20251026161449.png]]


![[Pasted image 20251026162349.png]]


### 3、 Uniform Partitioning

**实现更为简单，而且在相当多的应用场景中性能足够良好。所以很多实践场景中都采用uniform Partitioning作为实现手段**


![[Pasted image 20251026162558.png]]

### Summary

![[Pasted image 20251026163048.png]]



## Trie


**本节内容是特定情况下对于Set 和Map实现的补充**

![[Pasted image 20251026200501.png]]

![[Pasted image 20251026200826.png]]



**一种简单且直接的实现**

![[Pasted image 20251026201131.png]]

![[Pasted image 20251026201338.png]]
![[Pasted image 20251026201418.png]]

![[Pasted image 20251026201837.png]]

![[Pasted image 20251026202637.png]]

![[Pasted image 20251026202717.png]]


## The End - for data structures

**我们学习这些数据结构，是为了改变我们的思考方式，用这些强大有效的工具解决那些我们原本不能解决的，复杂的问题。**



## Topological Sort

![[Pasted image 20251026212140.png]]

![[Pasted image 20251026212202.png]]

![[Pasted image 20251026212413.png]]

**这一定是对的。**
**假设一个节点N有若干节点指向自身。考虑反证法，即自身比其中的某一个节点后被标记。**

**然而这时不可能的。一个节点如果被标记，只能够是因为在DST的过程中有指向它的节点被选中了，或者自身被选中。若自身被选中，则选中之前自身无标记，即所有指向自己的节点同样无标记，进而自己仍然会出现在所有指向自己的节点之前。**




![[Pasted image 20251026212114.png]]


**仅仅针对于DAG的，可以有负数边长的SPT算法：**
**DAG - 有向无环图**

![[Pasted image 20251026214621.png]]
![[Pasted image 20251026214722.png]]

**第一步建立拓扑序列的复杂度是 V + E**
**第二部确定最短路径的花费也是 V + E**


**Longest Path Tree 在无向有环图上的问题至今仍未解决。**

![[Pasted image 20251026214942.png]]

### Reduction


**规约的思想相当重要**

**例：我们可以将3SAT问题规约为 Independent Sets 问题**


![[Pasted image 20251026220043.png]]





