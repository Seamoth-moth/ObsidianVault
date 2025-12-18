

## Reinforced Learning


**在以往的 note 中，我们讨论的情况都是所有转移函数和奖励函数确定的情况。在本 Note 中，我们将探讨如何让 Agent 从0开始自主探索，并根据探索的结果得出最佳结论。**

**Always remember that reinforcement learning has an underlying MDP, and the goal of re inforcement learning is to solve this MDP by deriving an optimal policy.**


![[Pasted image 20251209133233.png]]
![[Pasted image 20251209133503.png]]

**我们将谈论两种情形的强化学习：Model-based learning 和 model-free learning。在第一种情形中，我们通过试验先计算出转移函数和奖励函数，然后根据我们已经学过的value Iteration 或者 Policy Iteration 计算出最优行动策略。然而在 model-free learning 中，我们尝试通过计算 state 的 value 或者 Q-value 来直接计算出最优策略。**

**Reminder： Value -> State     Q-Value -> state + action**

### Model-Based Learning

**这部分内容是简单的。我们已知一个关于世界的模型，通过不断的行动和大数定律，我们总归可以最终逼近精确的转移函数。但是这种方法的缺点是计算量太大。**

![[Pasted image 20251209135046.png]]
![[Pasted image 20251209135056.png]]




### Model-Free Learning


**我们在本部分会探讨三种方法：direct evaluation, temporal difference learning 和 Q-learning. 前二者成为被动强化学习。 Agent 先通过给定的policy执行，然后估计出不同 state 的Q-value 。 (这和 pocliy evaluation 是一样的) 然而在后者，我们在采取行动的同时还会不断更新我们的策略，从而以一种高效的方式找到最优策略。**

![[Pasted image 20251209135501.png]]

#### Direct Evaluation

**这个方法也是直观且好理解的。根据 episode 和 sample， 我们记录下每个状态的 value 总和以及经过次数。充分多次试验之后，我们就可以逼近每个状态的真实 value。显而易见的是，这个方法的缺点也在于计算量太大，耗时太长。**

![[Pasted image 20251209140141.png]]
![[Pasted image 20251209140153.png]]
![[Pasted image 20251209140201.png]]



#### Temporal Difference Learning (TD - Learning)

**注意：在TD算法的纯策略评估（Policy Evaluation）中，我们的policy是固定的，始终不发生改变。**
**这一以来，如果环境是确定的，那么从S出发必然抵达S‘。如果环境是随机的，那么抵达的目的地也是随机的。**
**然而TD算法是一个大家族。TD-算法也可被应用于控制和策略改进。**

**TD算法的思路：利用每一次sample的数据，仿照Bellman equation的做法，用已有估计和新sample 更新一个状态的估计。**
**一个 sample 的数据等于 从S到S‘的奖励函数 + 衰减因子γ * S’ 的 state value**
**TD算法采用指数收敛的方法来实现这一点。而且从TD算法的递归展开式我们可以看出，越老的样本被分配得到的权重越低，这是符合我们的预期的，因为老的样本是根据老的 State value 得出的，因而更加不准确。**


**TD算法的数学正确性：（转自Deepseek）**

在标准条件下（如 Robbins-Monro 随机近似条件：步长 αα 满足 ∑α=∞ 且 ∑α^2<∞，以及状态被充分访问），**TD(0) 算法已被证明会以概率1收敛到真实价值函数 vπ​**。

**直观理解**：TD更新公式实际上是**随机梯度下降**的一种形式，它最小化的是**贝尔曼误差的平方**。每次更新都朝着减小当前 TD 误差的方向微调价值函数。从整体上看，当所有状态的贝尔曼误差都趋近于零时，价值函数就收敛到了满足贝尔曼方程的解，即真实的价值函数。


![[Pasted image 20251209142211.png]]
![[Pasted image 20251209142223.png]]




#### Q - Learning

**Direct Evaluation 和 TD learning 在充分大的样本的情况下都可以逼近情景的真实价值。然而很重要的一个问题是：他们只适用于固定的策略！或者说，如果我们想要得出最优策略，我们就必须关注 Q-value。**

**Q-learning 天才地解决了这个问题。**

**Q-learning的想法和 TD learning 的想法本质上是一样的。但是不同之处在于， Q-learning 需要对 Bellman Function 稍作变形修改。将 V(s) 写成 max(a') -> Q(s, a')**

![[Pasted image 20251209142955.png]]
![[Pasted image 20251209143021.png]]




#### Approximate Q-Learning

**唯一每种不足的是，Q-state可能太多了，以至于我们没有办法存储这么多的情况。**

**Approximate Q-learning 的解决方案的核心思路是：将很多情况相近的 Q-state 并为一类！**

**提到分类，是否想起来之前提及的线性回归呢？ 没错！将二者的想法结合。每一个 Q-state 具有一个特征向量，而我们有一个权重向量 W， 此时，value 和 Q-value 都可以看成是特征值的线性组合。**

**V(s) = w1· f1(s)+w2· f2(s)+...+wn· fn(s)=⃗w·⃗ f(s)** 
**Q(s,a) = w1· f1(s,a)+w2· f2(s,a)+...+wn· fn(s,a) =⃗w·⃗ f(s,a)**
**difference = \[R(s,a,s′)+γ max(a′) -> Q(s′,a′)] − Q(s,a)**
**wi  ← wi+α·difference· fi(s,a)**

**如果 difference 大于 0，说明 W 还不够好，Q 可以更大。反之，如果 difference 大于 0，说明 W 还不够好，Q 可以更小。**

**difference 决定了对 w 的改变量，而 fi(s,a) 则决定了改变的权重。**


![[Pasted image 20251209144549.png]]
**（Q-learning 计算梯度的时候会将 γ  * max(a')  -> fi(s,a') 项视作为常数项，不会对此求偏导。）**




### Exploration and Exploitation

在本节Note的最后，我们来探讨一下如何平衡“探索”与“利用”之间的关系。

#### ε-Greedy Policies

**固定概率 ε ，每次有 1- ε 的概率利用现有策略，每次有 ε 概率探索新策略。**
**简单，但是需要平衡 ε 的大小。太大则表现过于随机。太小则没有充分探索所有可能情况。**

![[Pasted image 20251209163818.png]]


#### Exploration Functions


![[Pasted image 20251209163857.png]]
![[Pasted image 20251209163912.png]]



## Summary

![[Pasted image 20251209163953.png]]



## Last But Not Least...

![[Pasted image 20251209164710.png]]








