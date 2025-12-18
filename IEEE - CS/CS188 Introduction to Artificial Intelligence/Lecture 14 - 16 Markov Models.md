

## Reintroduction To markov Models

**贝叶斯网络为计算多个变量之间的条件概率给出了方便且强大的方法。但是当设计到单个变量的时序变化时，我们需要切换到另一个工具：马尔科夫模型（与马尔科夫链不完全是一个东西）。**


**马尔科夫模型：时序的，静态的，无限的，无记忆的。**
**性质1：马尔科夫性质**
**条件概率仅仅依赖于节点的父节点（类似贝叶斯网络）**
**性质2：stationary**
**转移概率表与时间和节点无关（马尔科夫链中，转移概率与节点有关）**


![[Pasted image 20251130220622.png]]
![[Pasted image 20251130220657.png]]



### 马尔科夫模型和贝叶斯网络的异同

相同：

1. **都属于概率图模型**：  
    两者都使用图的结构来表示变量之间的关系，其中节点表示随机变量，边表示变量之间的概率依赖关系。
2. **都编码了条件独立性**：  
    图的拓扑结构（即边的连接方式）为模型中的条件独立性假设提供了清晰、直观的表示。这使得复杂的联合概率分布可以被大大简化。
3. **都基于概率论**：  
    两者的核心都是概率论，特别是条件概率和链式法则，用于计算联合概率分布和进行概率推断。

不同：

| 特性       | 马尔可夫链                                                                           | 贝叶斯网络                                                                              |
| -------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **核心思想** | **无记忆性**（马尔可夫性）                                                                 | **条件独立性**                                                                          |
| **时间性**  | **本质上是时序的**，状态按离散时间步骤演变。                                                        | **通常是静态的**，描述一个系统在某个时间点的状态，但也可以扩展为动态贝叶斯网络。                                         |
| **图结构**  | **线性的链**，或围绕一个中心的环。节点通常按时间顺序排列。                                                 | **任意的有向无环图**。结构可以非常复杂，如树、星形、多层网络等。                                                 |
| **变量关系** | 主要是**顺序关系**：Xt+1Xt+1​ 依赖于 XtXt​。                                                | 是**一般性的依赖关系**：子节点依赖于父节点。可以是因果关系、影响关系等。                                             |
| **主要应用** | 时序预测、自然语言处理（N-gram模型）、排队论、蒙特卡洛方法（MCMC）。                                         | 诊断推理、因果分析、医疗诊断、故障诊断、风险分析。                                                          |
| **联合概率** | P(X1,X2,...,XT)=P(X1)∏t=2TP(Xt∥Xt−1)P(X1​,X2​,...,XT​)=P(X1​)∏t=2T​P(Xt​∥Xt−1​) | P(X1,X2,...,XN)=∏i=1NP(Xi∥Parents(Xi))P(X1​,X2​,...,XN​)=∏i=1N​P(Xi​∥Parents(Xi​)) |
| **灵活性**  | 相对固定，专注于序列依赖。                                                                   | 非常灵活，可以建模各种复杂的变量交互关系。                                                              |



### The Mini-Forward Algorith

![[Pasted image 20251130221130.png]]


**这个算法是简单且直观的。结合一个例子就能轻易理解。**


### Stationary Distribution

**即计算极限情况下马尔科夫模型的分布。**

![[Pasted image 20251130221220.png]]
![[Pasted image 20251130221248.png]]



## Hidden Markov Model (HMM)


**隐藏马尔科夫模型/隐式马尔科夫模型是一个结合了马尔科夫模型思想和贝叶斯网络思想的高妙结构。其核心出发点在于，有时我们可以通过新观测到的结果修正之前的概率。**

![[Pasted image 20251130224217.png]]

**W：预测节点，未知。F：证据节点，已知，取决于观测。**
**注意！：这里观测的对象一般和预测对象有关但是不完全相同。比如我们要预测天气是下雨还是晴天，可以根据观测到天空云彩密布程度/空气湿度的结果进行修正。如果W和F相同的话，即预测晴天雨天，观测晴天雨天，隐藏马尔科夫模型就退化为了普通的马尔科夫模型。**

**类比于普通的马尔科夫模型，我们在这里也有两个假设：**
**1、给定父节点，子节点和所有其他非后代概率条件无关。**
**2、转移概率不变。包括从W转移到W的概率和从W转移到F的概率。**



![[Pasted image 20251130224813.png]]
![[Pasted image 20251130224825.png]]



**HMM解决的三个经典问题：**

1. **评估问题**：给定模型λ和观测序列O，计算该观测序列出现的概率 P(O∣λ)P(O∣λ)。
    - **应用**：判断哪个模型更可能产生了已知的序列。
    - **算法**：**前向算法** 或 **后向算法**。通过动态规划高效地计算概率，避免了直接计算的组合爆炸。
    
2. **解码问题**：给定模型λ和观测序列O，找出最有可能产生该观测序列的隐藏状态序列 Q=(q1,q2,...,qT)Q=(q1​,q2​,...,qT​)。
    - **应用**：语音识别中，将声音信号（观测）转化为文字（状态）；生物信息学中，将DNA序列（观测）转化为基因编码区/非编码区（状态）。
    - **算法**：**维特比算法**。一种动态规划算法，用于找到全局最优的路径（状态序列）。
    
3. **学习问题**：给定观测序列O，如何调整模型参数 λ = (A, B, π) 以最大化 P(O∣λ)P(O∣λ)。
    - **应用**：从无标签的数据中训练模型。
    - **算法**：**鲍姆-韦尔奇算法**。一种无监督的期望最大化算法，它通过迭代来估计模型参数

![[Pasted image 20251201095314.png]]




### The Forward Algorithm (前向算法)

**该算法用于解决 filtering 和 prediction 问题。**
**我们关注的目标是 B(Wi) =P(Wi|f1,..., fi) 与 B′(Wi) = P(Wi|f1,..., fi−1) ，因为我们希望用已经观测到的事实修正之后的预测。因此我们需要递推出这两个概率的公式。**

**1、B′(Wi+1) = ∑ P(Wi+1|wi)B(wi)**

![[Pasted image 20251130225534.png]]
**留意此处第二步公式，思路很巧妙，通过求和直接凭空引入一个新的变量。正确性不难验证。**


**2、B(Wi+1) ∝ P(fi+1|Wi+1)∑ P(Wi+1|wi)B(wi)**

![[Pasted image 20251130225802.png]]
![[Pasted image 20251130225811.png]]

**此处的证明用到了丢掉常数因子的技巧。所有的f都是已知量，因此分母的条件概率也已知量。**

**由证明不难看出，从B(W<sub>i</sub>),B'(W<sub>i</sub>)推进到B(W<sub>i+1</sub>),B'(W<sub>i+1</sub>)共两步（省略了归一化）**
**1、由B(W<sub>i</sub>)乘以时序转移概率矩阵得到B'(W<sub>i+1</sub>)**
**2、由B’(W<sub>i+1</sub>)乘以观测结果转移概率矩阵得到B(W<sub>i+1</sub>)**

**这个结果在直观上具有数学美感（first advance our model’s state by one timestep with the time elapse update, then incorporate new evidence from that timestep with the observation update）**

![[Pasted image 20251130230300.png]]
![[Pasted image 20251130230346.png]]




### Viterbi Algorithm (维特比算法)

**维特比算法用于解决解码问题。(给定模型λ和观测序列O，找出最有可能产生该观测序列的隐藏状态序列 Q=(w1,w2,...,wT). 用人话说，在已知的观测结果下，模型最有可能是沿着哪条路径产生结果的。 )**

What is the most likely sequence of hidden states the system followed given the observed evidence variables so far? 
**In other words, we would like to solve for argmax<sub>x1:N</sub> P(x<sub>1:N</sub>|e<sub>1:N</sub>) = argmax<sub>x1:N</sub> P(x<sub>1:N</sub>,e<sub>1:N</sub>). （此处X<sub>1:N</sub>都是变量）**

**维特比算法的核心思路是递归。**

![[Pasted image 20251201085531.png]]
![[Pasted image 20251201085547.png]]

m<sub>t</sub>\[x<sub>t</sub>] = max<sub>x1:t−1</sub> \[ P(e<sub>t</sub>|x<sub>t</sub>) \* P(x<sub>t</sub>|x<sub>t−1</sub>) \* P(x<sub>1:t−1</sub>,e<sub>1:t−1</sub>) ]
	   = P(e<sub>t</sub>|x<sub>t</sub>) * <font color="#ff0000">max<sub>xt−1</sub>[</font> P(x<sub>t</sub>|x<sub>t−1</sub>) * max<sub>x1:t−2</sub> P(x<sub>1:t−1</sub>,e<sub>1:t−1</sub>) <font color="#ff0000">]</font> (P(e<sub>t</sub>|x<sub>t</sub>) 为常数，直接提出，然后其余项为X<sub>t-1</sub>每个情况的概率乘以到X<sub>t-1</sub>最大的概率)
	   = P(e<sub>t</sub>|x<sub>t</sub>) * <font color="#ff0000">max<sub>xt−1</sub> [</font> P(x<sub>t</sub>|x<sub>t−1</sub>) * m<sub>t−1</sub>\[x<sub>t−1</sub>] <font color="#ff0000">]</font>

**然后递归即可。**

![[Pasted image 20251201090959.png]]

**暴力枚举：O(Nᵀ · T)**  
**需要检查Nᵀ条路径，每条路径需要T次概率乘法。**
**维特比算法：O(T · N²)**  
**每个时间步，对每个新状态j，需要检查N个可能的前驱状态i。**




### Particle Filtering

**我们的目标是计算B(W<sub>i </sub>| f<sub>1:i</sub> )类似于贝叶斯网络中sampling的想法，在马尔科夫模型中，当直接计算精确值计算量过大时，我们可以使用样本近似逼近的技巧。在这里，particle就是sample的另一个名字。**

**在马尔科夫模型中的sample中，我们不储存每个状态的条件概率，而是选择储存n个粒子。**
**（注意！：这里的n个粒子都是针对于同一个时刻t的n个状态。我们通过计算n个粒子的分布来模拟某个时刻t的状态可能分布。）**

Notes：Instead of storing a full probability table mapping each state to its belief probability, we’ll instead store a list of n particles, where each particle is in one of the d possible states in the domain of our time-dependent random variable. Typically, n is significantly smaller than d (denoted symbolically as n << d) but still large enough to yield meaningful approximations; otherwise the performance advantage of particle filtering becomes negligible. Particles are just the name for samples in this algorithm.

**注意这里不仅仅节省了时间复杂度还节省了空间复杂度。我们不需要储存一个巨大的转移矩阵，而是储存一个小的函数，根据某个已知分布（噪声）的状态采样将采样结果与上一轮的例子带入转移得到下一轮粒子。**

**在下文的例子中，已知分布是\[0,1]内的均匀分布**



**Deepseek：**
**举例：一个6维问题，每维划分100个网格，需要计算 `100^6 = 10^12` 个点。而粒子滤波通常只用 `10^3 ~ 10^5` 个粒子就能得到很好的近似。（即Notes中提到的N<<d）**

**粒子滤波在哪些情况下“不简化”计算（计算效率更低）？**
**场景一：问题本身很简单**
**场景二：当似然函数计算极其昂贵时**

**粒子滤波的真正精髓：智能资源分配**



### Particle Filtering Simulation

![[Pasted image 20251201113014.png]]

**particle filtering simulation的模拟过程如下：**
**1、根据初始分布设置n个粒子**
**2、对每个进行时序推进，根据得出的概率模拟粒子变化。（即一个粒子对应n中不同的情况，根据概率选择一个新粒子。该步操作结束后，仍然是n个粒子。）**
**3、为每个粒子乘以P(Fi | Wi)分配权重**
**4、根据权重归一，分配新的n个粒子，循环。**


![[Pasted image 20251201115250.png]]
![[Pasted image 20251201115357.png]]
![[Pasted image 20251201115408.png]]
![[Pasted image 20251201115429.png]]


**为什么这里乘以的权重是P(Fi | Wi)而不是P(Wi | Fi)？**

**原因1：我们希望计算得到P(W<sub>i</sub> | F<sub>1:i</sub>)，P(Wi | Fi)是未知的，需要通过计算得到的，而P(Fi | Wi)是已知的，是根据观测模型确定的。

**原因2：我们希望计算得到P(W<sub>i</sub> | F<sub>1:i</sub>)，根据贝叶斯公式，P(W<sub>i</sub> | F<sub>1:i</sub>) = P(W<sub>i</sub>,F<sub>i</sub> | F<sub>1:i-1</sub>) / P(F<sub>i</sub> | F<sub>1:i-1</sub>) = P(W<sub>i</sub> | F<sub>1:i-1</sub>) * P(F<sub>i</sub> | W<sub>i</sub>, F<sub>1:i-1</sub>) / P(F<sub>i</sub> | F<sub>1:i-1</sub>)**
**前者P(W<sub>i</sub> | F<sub>1:i-1</sub>) 由预测集得到粒子分布近似决定**
**P(F<sub>i</sub> | W<sub>i</sub>, F<sub>1:i-1</sub>) = P(F<sub>i</sub> | W<sub>i</sub>) 已知，分母为常数**
**进而结果粒子集可以近似模拟P(W<sub>i</sub> | F<sub>1:i</sub>)**


**观察可以发现，这里的计算步骤和forward chaining 的算法几乎是一样的，只不过这里的B(...)是由粒子分布模拟而出的。这是particle sampling正确性的直观体现。**



## Summary

In this note, we covered two new types of models: 

• *Markov models*, which encode time-dependent random variables that possess the Markov property. We can compute a belief distribution at any timestep of our choice for a Markov model using proba bilistic inference with the mini-forward algorithm. 

• *Hidden Markov Models*, which are Markov models with the additional property that new evidence which can affect our belief distribution can be observed at each timestep. To compute the belief distribution at any given timestep with Hidden Markov Models, we use the forward algorithm. 

Sometimes, running exact inference on these models can be too computationally expensive, in which case we can use particle filtering as a method of approximate inference.








