

## Utilities

本节内容较为简单。

![[Pasted image 20251201131943.png]]

**我们之间接触过Utility的概念。为了严格定义 Utility 和 rational Agent， 我们引入 rational Utility 的概念以及五条对应的公理。**

![[Pasted image 20251201132025.png]]
![[Pasted image 20251201132038.png]]

**不同 Agent 的 U(x) 的设置会导致出现不同的结果。**

![[Pasted image 20251201132118.png]]




## Decision Networks


**决策网络是一种结合了贝叶斯网络和expectimax方法的结构，用于模拟行动对utility的影响。决策网络由三种节点组成：概率节点，行动节点和效用节点。效用节点的父母是若干的概率节点和行动节点。**

![[Pasted image 20251201140121.png]]

**我们在决策网络中关注的一个重点是MEU (maximum expected utility), 即给定一些事实，我们该采取怎样的行动才能使得效用最大？**

**直观的想法是简单的。**
**1、通过贝叶斯网络计算所有节点在给定证据的条件下的概率。**
**2、计算所有的概率与行动组合产生的Expected Utility（注意这里的变量只有action，因为在求期望的过程中所有概率节点的未知量被消去了。）**
**3、从中选择最大的作为MEU**


![[Pasted image 20251201140826.png]]

Example：
![[Pasted image 20251201140859.png]]
![[Pasted image 20251201140910.png]]



### Outcome Trees

**网络的结果可以抽象为一棵 Outcome Tree，其中菱形中的Action项已知，所有的action节点取子节点的max，所有的概率节点取所有子节点的平均期望。**

![[Pasted image 20251201140936.png]]



### The Value of Perfect Information


In everything we’ve covered up to this point, we’ve generally always assumed that our agent has all the information it needs for a particular problem and/or has no way to acquire new information. In practice, this is hardly the case, and one of the most important parts of decision making is knowing whether or not it’s worth gathering more evidence to help decide which action to take. Observing new evidence almost always has some cost, whether it be in terms of time, money, or some other medium. In this section, we’ll talk about a very important concept- **the value of perfect information (VPI)**- which mathematically quantifies the amount an agent’s maximum expected utility is expected to increase if it observes some new evidence. We can compare the VPI of learning some new information with the cost associated with observing that information to make decisions about whether or not it’s worthwhile to observe.


#### General Formula

**推导过程：原本的最大期望Utility 是MEU(e), 引入新的证据e'**
**我们不知道e‘具体的值，只能有e’的概率，因此用E表示，新的最大期望功效为MEU(e, E‘)**
**因为只知道e’的概率，因此不能再用argmax的形式表示了。我们自然地想到采用期望概率求和的方式得出MEU(e,E′) =∑<sub>e′</sub>  P(e′|e)MEU(e,e′)**
**于是我们得出了VPI的计算公式：VPI(E′|e) = MEU(e,E′)−MEU(e)**

![[Pasted image 20251201141825.png]]

**Example：**
![[Pasted image 20251201141852.png]]


#### Properties of VPI

**性质1：非负性。 得知新的信息最次也是无关的，不可能让MEU降低。**
**性质2：不可加性。直观来讲，得知新的信息的先后顺序会影响信息的权重，故不可加。**
**性质3：无次序性。给定一定的信息序列，得知信息的先后顺序不会影响最终的MEU。**

![[Pasted image 20251201142755.png]]
![[Pasted image 20251201142825.png]]



**Example：**

![[Pasted image 20251201232611.png]]
![[Pasted image 20251201232636.png]]
![[Pasted image 20251201232627.png]]

**马尔科夫模型具有无记忆特性，得知更前面节点的VPI = 0，得知更后续节点有可能会修正行为。因为原本行为的计算只能根据平均期望，但是得知新信息之后用于计算的概率分布会发生改变**



## Markov Decision Process

本小节我们来探讨马尔科夫决策过程。从lecture Note中我们看出来，马尔科夫决策过程跟Eepectimax本质上没有任何区别。

A Markov Decision Process is defined by several properties: 

 • **A set of states S**. States in MDPs are represented in the same way as states in traditional search problems.  **（可以是有限的也可以是无限的，但是许多有关收敛性质的假设都基于有限的空间展开。）**
 
 • **A set of actions A.** Actions in MDPs are also represented in the same way as in traditional search problems. 
 
 • **A start state**. 
 
 • Possibly **one or more terminal states.** 
 
 • Possibly **a discount factor γ**. We’ll cover discount factors shortly. 
 
 • **A transition function**T(s,a,s′). Since we have introduced the possibility of nondeterministic actions, we need a way to delineate the likelihood of the possible outcomes after taking any given action from any given state. The transition function for a MDP does exactly this- it’s a probability function which represents the probability that an agent taking an action a ∈ A from a state s ∈ S ends up in a state s′ ∈ S. 
 
  • A **reward function R(s,a,s′)**. Typically, MDPs are modeled with small "living" rewards at each step to reward an agent’s survival, along with large rewards for arriving at a terminal state. Rewards may be positive or negative depending on whether or not they benefit the agent in question, and the agent’s objective is naturally to acquire the maximum reward possible before arriving at some terminal state.

![[Pasted image 20251204164128.png]]
![[Pasted image 20251204164140.png]]
![[Pasted image 20251204164430.png]]


**与以往学过的行动树不同的是，这次我们会出现Q-state。agent做出一个action之后由原本节点进入Q-state，然后在Q-state根据transition function随机进入下一个非Q-state**



### Finite Horizons and Discounting

**很自然地，根据递归和 minimax， expectimax已经积累的基础，我们可以得出判断采取action的基准是未来所有选择的 Reward function的总和。**
**但是，为了避免 agent 完全不采取任何 risk 或者 陷入无限循环的情况，我们需要设置agent 的生命周期(finite Horizons) 或者 reduce factor γ**

![[Pasted image 20251204164737.png]]


### Markovianess

**马尔科夫决策过程也具有“无记忆性质”，即知道现在的情况下，过去与未来独立。**

![[Pasted image 20251204164855.png]]


### Solving Markov Decision Processes

#### The Bellman Equation

![[Pasted image 20251204165110.png]]
![[Pasted image 20251204165321.png]]

**这个公式是直观且自然的。U*，Q\*分别表示 state 和 Q-state 的最大期望Utility。 注意： Q*(s,a) 包含a因为a会影响 s->s '的概率分布，进而影响Q-state的最大期望Utility**

**这实际上就是Utility版本的 Expectimax 算法**

**注意Note末尾提到的，如果对于一系列特定的state，我们定义/证明了 U*(s)，则由递归可以推出来所有在其之前的 U*(s)**




### Value Iteration

**Value iteration: Used for computing the optimal values of states, by iterative updates until convergence**

**该算法用于计算每个状态的最优value，此处用到了收敛的假设。（注意这里的最优value，指的是从该状态开始再走K步期望得到的最优value）
因此这个公式也是自然的。从该状态走 k+1 步的最优value，等同于从该状态走一步到另外一个状态，再从那个状态走k步。
注意这里的求和是对 a 求和，即我们考察的每种情况是根据a决定的。**

**思路：按照时间顺序向前推进， 直到收敛。每一步对 |S| 个对象进行操作，每个对象有 |A|个行为可以选择，每个行为又对应 |S| 种情况， 故每一步的复杂度是 O( |S|^2 * |A|)**

![[Pasted image 20251204215919.png]]
![[Pasted image 20251204220310.png]]

**证明： 令A = maxF(x), B = maxH(x), C = max|F(x) - H(x)|**
**不妨设 A > B, 反之同理。 则 F(x) - H(x) <= |F(x) - H(x)| <= C**
**得出 F(x) <= H(x) +C  有F(x) <= maxF(x) = F(x0) <= H(x0) + C <= maxH(x)**

![[Pasted image 20251204221416.png]]

**终止状态的U*(S) 一定是0， 因为没有别的行动可以使终止行动产生 reward**

Example：
![[Pasted image 20251204221604.png]]

**Value Iteration 收敛之后，每一轮循环对应最大值的 action就是应该被选择的 policy**



### Policy Extraction

Recall that our ultimate goal in solving a MDP is to determine an optimal policy. This can be done once all optimal values for states are determined using a method called policy extraction. The intuition behind **policy extraction** is very simple: if you’re in a state s, you should take the action a which yields the maximum expected utility. Not surprisingly, a is the action which takes us to the Q-state with maximum Q-value, allowing for a formal definition of the optimal policy:

![[Pasted image 20251204221805.png]]



### Q-value Iteration

**与value Iteration 本质上没有任何区别，只不过一个是对Q-状态遍历，action后选择，一个是对普通状态遍历，action前选择。复杂度和所需时间也是不变的。**

![[Pasted image 20251204222050.png]]


### Policy iteration

value-iteration 的复杂度过高，而且拥有过多重复计算。为了解决这些问题。policy iteration 提供了一个便捷的方法。

1、人为给定一个policy。和最优策略越接近，收敛速度越快。
2、重复 **policy evaluation**  和 **policy Extraction** 直到收敛
	- 根据已有的 policy 列出 |S| 个方程，计算每一个 state 的最佳 Utility。（类似于马尔科夫链中的期望， 这一步称为 **policy evaluation** ）
	- 根据计算出的 U(s) 重新生成一组新的 policy (**policy Extraction**)

**其中，每一次policy evaluation 涉及解一个n元方程，采用高斯消元法的复杂度为O(|S|^3) ，每一次policy Extraction 所需要的复杂度是 O(|S|^2 * |A|)**

![[Pasted image 20251204223241.png]]
![[Pasted image 20251204223251.png]]



**Example：**

![[Pasted image 20251204223439.png]]
![[Pasted image 20251204223446.png]]



### Summary

![[Pasted image 20251204222648.png]]



### From Discussions

![[Pasted image 20251208181900.png]]
![[Pasted image 20251208181909.png]]

**注意此处在 si 选择停止的 value 是 i 而不是 V(si)，因为 V(si) 只是理论上的最好情况，只应该被应用在迭代当中。万分注意！**












