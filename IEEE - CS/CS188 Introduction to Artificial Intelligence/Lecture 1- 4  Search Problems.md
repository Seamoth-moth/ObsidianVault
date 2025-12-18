


![[Pasted image 20251121141313.png]]

![[Pasted image 20251121141816.png]]

## Uninformed Search 无信息搜索 / 盲目搜索

Tree Search可能陷循环，graph不会

![[Pasted image 20251123194827.png]]

![[Pasted image 20251123194907.png]]


**Tree Search 和 Graph Search的区别：graph中节点不会被重复访问。**
**但是请注意：如果节点包含附加的信息(i.e. 达到这个节点时候state space的信息)，即不同状态下的节点被认为是不同的节点，则重复访问在Graph Sarch中是合法的。**
**此时如果确定Search的state一定能达到目标，则tree和graph都保证产生结果。**



### Depth First Search

![[Pasted image 20251121145510.png]]

**space complexity为何是bm？**

**存储路径 - O(m)**
**记录路径上每一个节点的兄弟节点是否走过：O(bm)**

### Breadth First Search


![[Pasted image 20251121145536.png]]
![[Pasted image 20251121145737.png]]


**space complexity：**
**存储路径和最后一排所有未被访问的兄弟节点，最大是O(b^m)**



### Uniform Cost Search

![[Pasted image 20251121150239.png]]
![[Pasted image 20251121150527.png]]


**时间复杂度：假定步长以及最终距离，相除即可得。**
**空间复杂度：同理。某种形式上和BFS相同**





## Informed Search 启发式搜索


### Greedy Search and A* Search

**greedy Search -- 只考虑Heuristics，不保证找到解，不保证最优**
**A* Search -- 结合UCS的cost 和 Heuristics，保证找到解，保证最优，前提是Heuristics设置正确**


![[Pasted image 20251121154245.png]]

![[Pasted image 20251121154257.png]]


**伪代码通常包括以下步骤：**
1. **初始化开放列表（通常是一个优先队列）和关闭列表（记录已经访问过的节点）。**
    
2. **将起点加入开放列表。**
    
3. **循环直到找到目标节点或开放列表为空：**  
    **a. 从开放列表中取出f值最小的节点作为当前节点。**  
    **b. 如果当前节点是目标节点，则回溯路径并返回。**  
    **c. 否则，将当前节点移入关闭列表。**  
    **d. 遍历当前节点的所有邻居节点：**  
    - **如果邻居节点在关闭列表中，跳过。**  
    - **如果邻居节点不在开放列表中，计算其g、h和f值，并加入开放列表，同时记录父节点。**  
    - **如果邻居节点已经在开放列表中，检查通过当前节点到达它是否具有更小的g值，如果有则更新其g值和父节点，并调整在开放列表中的位置。**
    
4. **如果循环结束还没有找到目标，则返回失败。**

（如果是树查找，则不需要设置关闭列表）


### Admissibility and Consistency
**（可采纳性和一致性）**

**写在前面：这里的h(x)并不是简单的距离，而是依据步数而定。例如，agent距离目标3个单位长度，而agent速度是3，那么h*(x) = 1而不是3**


#### **保证树算法最优： Admissibility**

The condition required for optimality when using A* tree search is known as admissibility. The admissibility constraint states that the value estimated by an admissible heuristic is neither negative nor an overes timate. Defining h∗(n) as the true optimal forward cost to reach a goal state from a given node n, we can formulate the admissibility constraint mathematically as follows: 

**∀n, 0 ≤h(n)≤h∗(n)**

**注意这里的最优指的是一定能找到“路径最短”的解，而不是说找到解的过程所花费的时间最少。**（事实上，考虑所有h(n) = 0的情况，此时A\*算法退化为BFS算法，能够找到最优解，但是需要花费一定的时间。）


证明：不妨假设这是错误的。则存在一种情况，找到了比最优路径更长的路径。
**注意：这条被找到的路径的最后一个节点是需要被取出来才能够形成路径的！！
我们在判定g(n)的时候，不是单纯根据边来，而是根据 f(n) （边的权重+已有权重）+对应点的h(n)**

**取这个节点之前，已有的g(x) 等于找到路径的总长度，然而根据0 ≤h(n)≤h∗(n)，最短路径上必然存在一点使得f(n) + h(n) ≤ f(n) + h*(n) = 实际更短的路径 < 找到的路径长度**

那一个节点会优先被扩展，矛盾！！


然而单单这个性质是无法保证图算法一定成立的。因为一个关键节点可能因为一个更小的h(x)而先被使用，从而错过了正确的最短路径。

![[Pasted image 20251123152838.png]]


***注意！一个h(x)即使不是admissible，也可能在特定情况下产生最短路径***
参考如下的题目

![[Pasted image 20251124105442.png]]
![[Pasted image 20251124105504.png]]



#### **保证图算法最优：Consistency**

（从某种意义上说，consistency是admissibility的扩展与一般情况。）

**consistency.** The central idea of consistency is that we enforce not only that a heuristic underestimates the total distance to a goal from any given node, but also the cost/weight of each edge in the graph. The cost of an edge as measured by the heuristic function is simply the difference in heuristic values for two connected nodes. Mathematically, the consistency constraint can be expressed as follows: 

**∀A,C h(A)−h(C)≤cost(A,C)**

**反证法：假设有一个节点预先被更长的路径所使用，但是更短的路径需要使用它。**
**将这个特殊的节点设置为目的地，应用证明树搜索同样的方法即可。**

**(相当于证明抵达一个点的路径始终是最优的。)**

![[Pasted image 20251123153841.png]]

移除节点时的权重总是递增的，不存在非最优被移除的节点，否则最优的那一个路径一定会在其之前被移除。

#### Dominance

**一言以蔽之，越大的h(x)越强。**
**可以取多个不同的h(x)，然后取max(h(x))**

![[Pasted image 20251123163038.png]]
![[Pasted image 20251123163157.png]]





## Local Search 局部搜索

**在不关心路径存在性问题，即通常来讲有解就一定能轻易反推出路径的情况下，我们会采用局部搜索来寻找最优解。**

![[Pasted image 20251123175321.png]]


### Hill Climbing Search 爬山搜索

**不完备，可能陷入局部最优和“平原”结构**

**变体：**
Variants of hill-climbing, like **stochastic hill-climbing** which selects an action randomly among the possible uphill moves, have been proposed. Stochastic hill-climbing has been shown in practice to converge to higher maxima at the cost of more iterations. Another variant, **random sideways moves**, allows moves that don’t strictly increase the objective, allowing the algorithm to escape “shoulders".

 **random sideways moves 仍然可能陷入局部最优**

Hill-climbing is incomplete. **Random restart hill-climbing** on the other hand, which conducts a number of hill-climbing searches from randomly chosen initial states, is trivially complete as at some point a randomly chosen initial state can converge to the global maximum.

![[Pasted image 20251123175946.png]]


### Simulated Annealing Search 模拟退火搜索

**允许走坏步数，恰当情况下找到最优的概率趋近于1**

![[Pasted image 20251123180024.png]]


### Local Beam Search 局部束搜索

Local beam search is another variant of the hill-climbing search algorithm. The key difference between the two is that local beam search keeps track of k states (threads) at each iteration. The algorithm starts with **a random initialization of k states and at each iteration it takes on k new states as done in hill-climbing.** These aren’t just k copies of the regular hill-climbing algorithm. Crucially, the algorithm selects the k best successor states from the complete list of successor states from all the threads. If any of the threads finds the optimal value the algorithm stops. 

The k threads can **share information between them**, allowing “good" threads (for which objectives are high) to “attract" the other threads in that region as well. 

Local beam search is also susceptible in getting stuck in “flat" regions like hill-climbing does. Stochastic beam search, analogous to stochastic hill-climbing, can alleviate this issue.

**local beam search 仍然可能陷入局部最优**




### Genetic Algorithms 遗传算法

![[Pasted image 20251123180326.png]]


**总流程：**
**1、选择初始种群，由n个个体组成**
**2、根据权重设置繁衍下去的概率，权重越高概率越高。**
**3、繁衍，子对象为父母对象各一部分组合得出。同时每一步子对象有小概率变异。繁衍n个子对象形成新种群。**
**4、重复，直到某个子对象满足标准，或者达到重复上限。**


![[Pasted image 20251123180609.png]]

![[Pasted image 20251123180621.png]]


### Summary


| 特性              | 爬山搜索                                                              | 模拟退火搜索                                                                                       | 局部束搜索                                                                           | 遗传算法                                                                                                             |
| --------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **核心思想**        | 贪心策略：始终向邻近最优移动                                                    | 受冶金学启发：以一定概率接受“坏”移动，避免局部最优                                                                   | 并行搜索：同时跟踪k个状态，择优传播                                                              | 受进化论启发：通过选择、交叉、变异产生新一代                                                                                           |
| **搜索过程**        | 1. 从当前状态出发。  <br>2. 评估所有邻居。  <br>3. 移动到最优的邻居。  <br>4. 重复，直到无更好邻居。 | 1. 从当前状态出发。  <br>2. 随机选择一个邻居。  <br>3. 如果更好，则移动；如果更差，以概率 **e^(ΔE/T)** 接受。  <br>4. 随时间降低“温度”T。 | 1. 随机生成k个初始状态。  <br>2. 全部状态的邻居都被生成。  <br>3. 从所有邻居中选出最好的k个。  <br>4. 用这k个新状态重复过程。 | 1. 随机生成初始种群。  <br>2. **选择**：根据适应度选择父代。  <br>3. **交叉**：父代配对，交换部分基因。  <br>4. **变异**：以低概率随机改变基因。  <br>5. 重复，直到满足条件。 |
| **探索 vs. 利用**   | **极度贪婪的利用**。只上山，不下山。                                              | **平衡**。初期高温鼓励探索；后期低温鼓励利用。                                                                    | **有限的并行探索**。通过共享k个状态的信息来探索多个区域。                                                 | **强大的全局探索**。通过交叉操作探索新的解空间区域。                                                                                     |
| **是否可能跳出局部最优？** | **否**。极易陷入局部最优。                                                   | **是**。其核心机制就是通过接受差解来跳出。                                                                      | **有限**。如果所有k个状态都聚集在一个局部最优区域，则可能陷入。                                              | **是**。变异和交叉是跳出局部最优的强大机制。                                                                                         |
| **优点**          | - 简单易实现。  <br>- 收敛速度快（在简单问题上）。                                    | - 能有效避免局部最优。  <br>- 在理论上能以概率1找到全局最优（给定适当的降温计划）。                                              | - 比普通爬山搜索探索更多区域。  <br>- 通过状态间信息共享高效搜索。                                          | - 强大的全局搜索能力。  <br>- 适用于复杂、非线性的问题。                                                                                |
| **缺点**          | - 极易陷入局部最优。  <br>- 在高原区域会停滞。  <br>- 对初始状态敏感。                      | - 收敛速度可能较慢。  <br>- 参数（如初始温度、降温计划）需要精细调整。                                                     | - 可能过早收敛，使所有状态过于相似。  <br>- 不如遗传算法的搜索多样性高。                                       | - 计算成本高。  <br>- 参数多（交叉率、变异率等），调参复杂。  <br>- 需要将解编码为染色体。                                                           |
| **适用场景**        | - 问题简单，搜索空间是凸形的（只有一个峰）。  <br>- 用于快速获得一个“不错”的解。                    | - 复杂的组合优化问题（如旅行商问题、VLSI布局）。  <br>- 当需要高质量解且有时间进行退火时。                                         | - 问题有一定复杂度，需要比爬山更好的探索。  <br>- 可以作为遗传算法的一个更简单的替代。                                | - 复杂的、多峰的优化问题。  <br>- 问题解可以被自然地表示为字符串或数组（如调度、设计、机器学习超参数调优）。                                                      |









