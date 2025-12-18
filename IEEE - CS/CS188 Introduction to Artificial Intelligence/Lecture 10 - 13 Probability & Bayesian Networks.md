
## Probability Rundown

在CS70的基础上，有关于概率部分的基础内容不再赘述。

We use the notation P(A,B,C) to denote the **joint distribution of the variables A,B,C**. In joint distributions ordering does not matter
i.e. P(A,B,C) = P(C,B,A). 

We can expand a joint distribution using **the chain rule**, also sometimes referred to as the product rule. 

P(A,B) =P(A|B)  P(B) =P(B|A)P(A) 
P(A1,A2...Ak) = P(A1)  P(A2|A1)...P(Ak|A1...Ak−1)

The **marginal distribution** of A,B can be obtained by summing out all possible values that variable C can take as P(A,B) = ∑cP(A,B,C = c). The marginal distribution of A can also be obtained as P(A) = ∑b∑cP(A,B=b,C=c). We will also sometimes refer to the process of marginalization as "summing out". 

When we do operations on probability distributions, sometimes we get distributions that do not necessarily sum to 1. To fix this, we **normalize**: take the sum of all entries in the distribution and divide each entry by that sum. 

To write that random variables A and B are **conditionally independent** given another random variable C, we write A ⊥⊥B|C. This is also equivalent to B ⊥⊥ A|C.

**新东西：用 “A1，A2” 表示 A1∩A2，同时类比条件概率，我们引入了条件独立的概念。**

If A and B are conditionally independent given C, then **P(A,B|C) = P(A|C)P(B|C)**. This means that if we have knowledge about the value of C, then B and A do not affect each other. Equivalent to the above definition of conditional independence are the relations **P(A|B,C)=P(A|C) and P(B|A,C)=P(B|C).** Notice how these three equations are equivalent to the three equations for mutual independence, just with an added conditional on C!

这个结论是好证的，依据条件概率的定义展开即可。


### Probabilistic Inference & Inference By Enumeration

![[Pasted image 20251126192539.png]]

此处展示的表格是一个联合分布表格，展现了不同变量在取不同值时结果发生的概率。

![[Pasted image 20251126192730.png]]
![[Pasted image 20251126192741.png]]

**然而肉眼可见的是，这样的表述是非常有问题的。**
**执行该算法所需要的时间和空间复杂度都是O(d<sup>n</sup>) （假设有n个hidden variable，每个变量有d个可行取值，则存储这个表格需要指数级空间，相加进行enumeration操作所需要的时间也是指数级）**

为了解决这个问题，我们引入了贝叶斯网络。


## Bayesian Network


贝叶斯网络是一个有向无环图，每一个节点存储一些数据。

A conditional distribution for each node P(X|A1...An), where Ai is the ith parent of X, stored as a **conditional probability table or CPT**. Each CPT has n+2 columns: one for the values of each of the n parent variables A1...An, one for the values of X, and one for the conditional probability of X given its parents.
**（每个父节点可能有d个取值。对于每组固定的父节点取值，自己可以取true 或者 false）**
**（每个CPT存储的概率是条件概率。所有栏目的求和是父节点可能取值的累乘）**

**其核心思想是，通过条件概率来大大降低所需要存储的数据量和运算的复杂度。**

![[Pasted image 20251126193607.png]]

![[Pasted image 20251126193627.png]]

![[Pasted image 20251126193709.png]]

![[Pasted image 20251126193917.png]]
![[Pasted image 20251126193855.png]]

**三点值得注意：**
**1、边的方向并不代表严格的因果关系。两个节点相连可能是因为因果关系，可能是其他关系，可能是倒置的因果关系（取决于建模视角），或者仅仅取决于观察性的经验定律。**
**2、贝叶斯网络仅仅是一个模型，不能代表现实。在有的情境中它发挥出色，但这并不意味着它完美复刻了现实。**
**3、贝叶斯网络的定义是 一个有向无环图 + 因子分解的联合概率分布。后续结构的性质是依据此推出来的。**
**（”因子分解的联合概率分布“指的是上文PPT中的Bayes Network Global sematics）**



### Structure of Bayes Nets

**一下介绍的两个贝叶斯网络的性质，由于涉及过于复杂的数学知识，严格知识以后我们再补上。**

**在此之间，我们可以先依靠直觉直观地理解这些结论。**

**前置结论： 贝叶斯网络中的信息（或依赖关系）是沿着路径传播的。我们知道有三种基本结构可以“阻断”信息的流动：**

- **顺连 (Causal Chain):** `A -> B -> C`
    - 已知 `B`，则 `A` 和 `C` 独立。
    
- **分连 (Common Cause):** `A <- B -> C`
    - 已知 `B`，则 `A` 和 `C` 独立。
    
- **汇连 (Common Effect):** `A -> B <- C`
    - **未知 `B`**，则 `A` 和 `C` 独立。


**性质1（局部马尔科夫性质）：一个节点在给定其父节点后，条件独立于其所有的非后代节点**
**Each node is conditionally independent of all its ancestor nodes (non-descendants) in the graph, given all of its parents.**
***（注意这里的独立指的是条件独立的两个变量，这个节点本身仍然是一个变量，参考上文ppt中的例子）**

![[Pasted image 20251126201524.png]]

**性质2（马尔科夫毯）：给定一个节点的马尔科夫毯（父母、孩子、孩子的其他父母），这个节点和图中所有其他节点独立。**
**Each node is conditionally independent of all other variables given its Markov blanket. A vari able’s Markov blanket consists of parents, children, children’s other parents.**
![[Pasted image 20251126202128.png]]

#### 为什么马尔可夫毯的构成是“父母、孩子、孩子的其他父母”？

让我们分析任何一条连接节点 `X` 和网络外部某个节点 `Y` 的路径。这条路径要能传播信息，必须不被“阻断”。马尔可夫毯中的节点，正是为了**确保所有这些路径都被已知信息所阻断**。

考虑一条经过 `X` 的路径 `... <-> W <-> X <-> Z <-> ...`，我们分析路径上的 `X` 的邻居：

- **情况一：邻居是 `X` 的父节点 (W)**
    - 路径形式为 `W -> X -> ...` 或 `... -> X <- W`。
    - 如果不知道 `W`，信息可以通过 `W` 流入或流出 `X`。
    - **因此，必须将父节点 `W` 纳入毯子中**，通过“观测”它来阻断路径。
    
- **情况二：邻居是 `X` 的子节点 (Z)**
    - 路径形式为 `X -> Z -> ...`。
    - 如果不知道 `Z`，信息可以从 `X` 流向 `Z` 及更远。
    - **因此，必须将子节点 `Z` 纳入毯子中**，通过“观测”它来阻断这条顺连路径。
    
- **情况三：邻居是 `X` 的“配偶” (S) - 孩子的另一个父节点**
    - 这是最精妙的部分。路径形式为 `... -> S -> Z <- X`。这是一个以 `Z` 为共同效果的汇连结构！
    - 根据汇连的特性，如果 `Z` **未被观测**，那么这条路径是**阻断的**，`X` 和 `S` 独立。
    - 但是，如果 `Z` (**X** 的子节点) **被观测到了**（因为它已经在我们的马尔可夫毯里了！），那么这个汇连结构就被**激活**了，信息可以在 `X` 和 `S` 之间流动。
    - 为了阻断这条**因我们观测子节点而被激活**的路径，**我们必须也将配偶节点 `S` 纳入毯子中**进行观测。


![[Pasted image 20251126202317.png]]

**这样一来，利用贝叶斯网络计算概率的方法是显然的。**


### Exact Inference in Bayes Nets

Inference is the problem of finding the value of some probability distribution P(Q1...Qk|e1...ek), as detailed in the Probabilistic Inference section at the beginning of the note. Given a Bayes Net, we can solve this problem naively by forming the joint PDF and using Inference by Enumeration. This requires the creation of and iteration over an exponentially large table.


#### Two Approach：Inference by Enumeration v.s Varible Elimination

**最简单的inference方法就是enumeration，但是这种方法较为复杂，时间和空间复杂度都较高。**

![[Pasted image 20251127095124.png]]
![[Pasted image 20251127095142.png]]


**我们的基本想法是在相加的过程优先消除无关量，依次降低计算量和复杂度。**
**即 Inferenece by variable elimination**

![[Pasted image 20251127095231.png]]
![[Pasted image 20251127095304.png]]



#### 前置知识：Factor表示法

**简而言之：大字母表示所有一个变量可能取值的集合，小字母表示一个变量取特定值**

![[Pasted image 20251127095514.png]]
![[Pasted image 20251127095646.png]]

**这里的 |X| 表示的是变量X所有可能的取值个数。**

![[Pasted image 20251127095746.png]]

![[Pasted image 20251127095842.png]]

**注意这里笔记的最后一行：将条件概率 `P(A,b|c,D)` 写成函数形式 `fi(A,b,c,D)`的形式是完全没与问题的。前者表示给定c，d的情况下a，b联合分布的条件概率，其中bc是定值，AD是变量，后者表示关于abcd的函数，二者本质上是一样的。**

**这也就意味着Sum(P(A,b|c,D)) = Sum(fi(A,b,c,D)) 但这里取值未必等于1，因为这不是一个分布。不过这并没有任何问题。我们只需要在计算结果最后乘以一个常数归一化即可。**




#### Approach1：Enumeration

**Procedure: Join all factors, eliminate all hidden variables, normalize**

![[Pasted image 20251127100952.png]]

![[Pasted image 20251127101013.png]]
![[Pasted image 20251127101023.png]]

**这里的数学基础是贝叶斯公式。**

![[Pasted image 20251127101103.png]]
![[Pasted image 20251127101125.png]]



#### Approach2：Marginalizing Early (= Variable Elimination)

![[Pasted image 20251127101154.png]]

![[Pasted image 20251127101309.png]]
![[Pasted image 20251127101319.png]]

**此处的PPT揭示了一个简单而深刻的真理：对于联合概率分布，我们只需要进行Normalize操作就可以得到一个变量在另一个变量下的条件概率。**

![[Pasted image 20251127101516.png]]
**三点值得注意：**
**1、此处的相乘本质上是建立一个多维表格，从而囊括所有包含A的项，进而方便消除变量A**
**2、此处P(...|...)并不是乱写的，有两种理解方式。**
   1. **直观的数学理解。注意到左边三项中，给定BE之后，A的分布确定，进而j和m的取值也确定。故条件写在右边，被确定量写在左边，形成P(...|...)的形式**
   2. **严格的数学证明。我们依赖于贝叶斯网络的性质，链式法则，以及贝叶斯公式。**
	  **P(j,m,A|B,E) = P(j,m,A,B,E)/P(B,E) = P(B)\*P(E|B)\*P(A|B,E)\*P(j|A,B,E)\*P(m|j,A,B,E) / \[P(B)\*P(E|B)]**
	  **其中B和E独立，故P(E|B) = P(E)**
	  **由贝叶斯网络的性质，给定A后，J,M和所有非子后代独立，P(j|A,B,E) = P(j|A), P(m|j,A,B,E) = P(m|A)**
	  **约分即可得P(j,m,A|B,E) = P(m|A)\*P(j|A)\*P(A|B,E)**
    **事实上，稍加思考即可发现，对于即将消除的节点K，可以证明所有与K有关的项的乘积可以写成P(K +其余节点|K的父母节点 +K的子节点的非K父节点) 的形式。（按照父节点按顺序展开即可证明。）**
**3、 将P(...|...)试做一个巨大的概率联表，那么就可以将其写成f(...)的形式。这样来看，之前提到过的函数表示法是显然且直观的。每次我们消去一个未知元，相当于固定所有其他未知元，对这个特定的未知元的条件概率求和，根据我们之前的factor理论，这个和是1。经过一定的数学归纳法，我们可以很自然地得出这样一个结论：我们经过求和，不作归一化工作之后得到的实际值是P(query , given)，即目标变量和已知变量的联合概率。**


![[Pasted image 20251127103323.png]]

![[Pasted image 20251127103346.png]]

**注：不需要计算一次归一化一次，正确的做法是最后统一归一化。计算过程中所有用到的计算都是相乘，而归一化操作是线性的，常数因子可以提取出来留到最后。**

**计算的顺序是重要的。然而求解计算的最优顺序问题可以规约到3SAT。换句话说，这也是一个NP难问题。**



#### Last Example From Notes

![[Pasted image 20251127104121.png]]
![[Pasted image 20251127104137.png]]




#### Summary

![[Pasted image 20251127103715.png]]

![[Pasted image 20251127103624.png]]

**贝叶斯网络的表现形式可能是一个polytree**

![[Pasted image 20251127122510.png]]



## Bayesian Network - Sampling



### Approximate Inference in Bayes Nets: Sampling

本节我们关注的主要问题是，在计算量过大的时候，如何通过采样的过程来得到一个近似概率？依据此问题，我们引出了后文的4种采样方案。

**写在前面：**
**我们的采样空间是所有变量可能取值的排列组合。被采样的对象是整个网络的联合状态，也就是所有变量的一个完整赋值。每一个样本是所有变量的一组特定的取值。**

**采样过程：**
1. **按照网络拓扑顺序遍历所有变量**
2. **对于每个变量，根据其父节点的当前值从条件概率分布中随机采样**
3. **得到一个完整的变量赋值 → 这就是一个样本**

**注意在上一节我们提到了贝叶斯网络可以转化为一个多项式树的形式，这里的网络拓扑顺序就是按照多项式树自上到下地赋值。**

**理解这个赋值顺序对于理解采样算法至关重要！！！**



### Prior Sampling (先验采样)

**这是最简单的采样方法：根据概率自上而下地随机赋值**
**优势：简单**
**劣势：复杂度高。对于特定概率极小时间的条件概率计算会产生大量无用样本**
**一致性：True**

![[Pasted image 20251127141150.png]]
![[Pasted image 20251127141202.png]]

![[Pasted image 20251127141316.png]]
![[Pasted image 20251127141548.png]]
![[Pasted image 20251127141304.png]]

**一致性 指的是：当样本数量趋向无穷大时，采样得到的估计值收敛到真实的概率值。**
**（在贝叶斯网络的语境中，一致的意味着样本数量充分大时，采样值趋近于真实概率值）**

**（以上伪代码中sample的具体含义是根据概率分布取值）**


### Rejection Sampling (拒绝采样)

**较为简单的sample方法：给定一组evidence，如果生成过程中遇到了不符合evidence的样本，则直接舍弃这个样本。**
**优势：简单**
**劣势：如果evidence是较小可能发生的，那么会重复生成大量无用样本。以及，生成过程中evidence并没有被充分利用。**
**一致性：True**


![[Pasted image 20251127141717.png]]



### Likelihood Sampling (似然加权采样)

**在拒绝采样的基础上进行了修正。思路是，我们人为生成固定的evidence，但是代价是，我们需要给这个样本的权重乘以生成固定evidence的概率。自上而下按照网络拓扑顺序生成保证了这个概率一定可以通过计算得出。**
**优势：不需要生成重复样本，计算复杂度降低**
**劣势：先赋值的变量不会被后续的evidence所影响。尽管likelihood sampling是一致的，但是这个缺陷会导致样本量过低的时候计算结果较为不可靠。**
**一致性：True**

**(With evidence in k leaf nodes, weights will be O(2<sup>-k</sup>))**
**(With high probability, one lucky sample will have much larger weight than the others, dominating the result)**

![[Pasted image 20251127142530.png]]

![[Pasted image 20251127142539.png]]



If we simply force some variables to be equal to the evidence, then our samples occur with probability only equal to the products of the CPTs of the non-evidence variables. This means the joint PDF has no guarantee of being correct (though may be for some cases like our two variable Bayes Net). Instead, if we have sampled variables Z1 through Zp and fixed evidence variables E1 through Em a sample is given by the probability P(Z1...Zp,E1...Em) = ∏p i P(Zi|Parents(Zi)). What is missing is that the probability of a sample does not include all the probabilities of P(Ei|Parents(Ei)), i.e. not every CPT participates.

Likelihood weighting solves this issue by using a weight for each sample, which is the probability of the evidence variables given the sampled variables. That is, instead of counting all samples equally, we can define a weight wj for sample j that reflects how likely the observed values for the evidence variables are, given the sampled values. In this way, we ensure that every CPT participates. To do this, we iterate through each variable in the Bayes net, as we do for normal sampling), sampling a value if the variable is not an evidence variable, or changing the weight for the sample if the variable is evidence.

![[Pasted image 20251127142728.png]]




### Gibbs Sampling (MCMC)

**采用MCMC的思想，除了evidence以外，先对所有随机变量进行赋值。然后重复n次，选取随机变量，依据其马尔科夫毯内的节点对其取值。依据特定的采样准则，在变量值更新之后，记录系统的整个状态作为样本。**
**优势：计算效率极高。可以多线程运行。这是实践中最常用采样方法。**
**一致性：True**


![[Pasted image 20251127143135.png]]
![[Pasted image 20251127143207.png]]
![[Pasted image 20251127143247.png]]

![[Pasted image 20251127143711.png]]

![[Pasted image 20251127144026.png]]


![[Pasted image 20251127144256.png]]



### Summary

以上四种方法各有优劣。尽管他们都是一致的，须要意识到样本量偏小的时候，计算结果仍会有偏差。

![[Pasted image 20251127144626.png]]

![[Pasted image 20251127144614.png]]

![[Pasted image 20251127144550.png]]





## Summary & Conclusion

To summarize, Bayes’ Nets is a powerful representation of joint probability distributions. Its topological structure encodes independence and conditional independence relationships, and we can use it to model arbitrary distributions to perform inference and sampling. 

In this note, we covered two approaches to probabilistic inference: exact inference and probabilistic in ference (sampling). In exact inference, we are guaranteed the exact correct probability, but the amount of computation may be prohibitive.

The exact inference algorithms covered were: 
• Inference By Enumeration 
• Variable Elimination


We can turn to sampling to approximate solutions while using less compute. The sampling algorithms covered were: 
• Prior Sampling 
• Rejection Sampling 
• Likelihood Weighting 
• Gibbs Sampling


![[Pasted image 20251127144333.png]]



## Project


### 贝叶斯网络

 一个贝叶斯网络的数据结构可以如下表示：
 bayesian Network 类
  - 存储变量的数据集
  - 存储边的数据集，包括inEdges 和 outEdges，以字典表示一个点到另一个点的有向连接
  - 存储CPT表格的数据集，通常以一个字典表示。
  - variableDomainsDict， 表示所有变量的取值定义域，由一个字典组成

Factor 类，每一个对象代表一个CPT表格
   - 存储变量的数据集，包括条件变量和非条件变量
   - variableDomainsDict， 表示所有变量的取值定义域，由一个字典组成





```python
class BayesNet(object):

    def __init__(self, variables, inputInEdges, inputOutEdges, inputVariableDomains):
        """
        Bare bones constructor for bayes nets.
        Use constructEmptyBayesNet for a nicer interface.

        variables:       An iterable of all of the variables.
        inEdges:         A dict that maps variable to otherVariable
                         when there is an edge from otherVariable to
                         variable
        outEdges:        A dict that maps variable to otherVariable
                         where there is an edge from variable to
                         otherVariable  
        variableDomains: A dict mapping each variable to its domain (list like).
  
        Constructs a bayes net with edges given by inEdges and
        outEdges for each variable.
        Doesn't initialize the conditional probability table for any variables.
        """
        # Each variable is unique (so that they can be keys in dicts)
        self.__variablesSet = set(variables)
        self.__variables = sorted(list(variables))
        # self.__inEdges[v] = [u if the edge (u, v) exists]
        self.__inEdges  = inputInEdges
        # self.__outEdges[u] = [v if the edge (u, v) exists]
        self.__outEdges = inputOutEdges

        # make sure that the edge maps contain all variables
        for variable in self.__variablesSet:
            if variable not in self.__inEdges:
                self.__inEdges[variable]  = set()
            if variable not in self.__outEdges:
                self.__outEdges[variable] = set()
  
        self.__variableDomainsDict = inputVariableDomains
        self.__CPTDict = {}
```



```python
class Factor(object):
    def __init__(self, inputUnconditionedVariables, inputConditionedVariables, inputVariableDomainsDict):

        """
        Constructor for factors.
  
        Takes in as input an iterable unconditionedVariables, an iterable
        conditionedVariables, and a variableDomainsDict as a mapping from
        variables to domains.

        inputUnconditionedVariables is an iterable of variables (represented as strings) that contains the variables that are unconditioned in this factor
            
        inputConditionedVariables is an iterable of variables (represented as strings) that contains the variables that are conditioned in this factor

        inputVariableDomainsDict is a dictionary from variables to domains of those variables (typically represented as a list but could be any iterable)

        Initializes the probability entries of all possible assignmentDicts to be 0.0
        """
        # if only one variable is passed in (not in a list), wrap it in a list

        if isinstance(inputUnconditionedVariables, str):
            inputUnconditionedVariables = [inputUnconditionedVariables]

        if isinstance(inputConditionedVariables, str):
            inputConditionedVariables = [inputConditionedVariables]

        repeatedVariables = set(inputUnconditionedVariables) & set(inputConditionedVariables)
        if repeatedVariables:
            raise ValueError("unconditionedVariables and conditionedVariables "\
                               "can't have repeated \n variables. Repeats:\n" +  str(repeatedVariables))


        self.__variables = tuple(inputUnconditionedVariables) + tuple(inputConditionedVariables) # variables are unique string identifiersk
        self.__variablesSet = set(self.__variables)
  
        if not self.__variablesSet.issubset(set(inputVariableDomainsDict.keys())): # it's okay for variableDomainsDict to have more items than needed
            raise ValueError("variableDomainsDict doesn't have all the input variables \n" \

                               + str(self.__variablesSet))
  
        self.__unconditionedVariables = set(inputUnconditionedVariables)
        self.__conditionedVariables = set(inputConditionedVariables)
        self.__variableDomainsDict = deepcopy(inputVariableDomainsDict) # dict that maps {variable : variableDomain}
  
        self.__variableOrders = dict([(variable, i) for i, variable in enumerate(self.__variables)]) # internal order of the variables
        self.__probDict = {} # probability values are stored in an {assignmentValuesTuple : probability} dict,
                            # since we can't index using assignmentDicts. this is why we have to sort
        products = list(itertools.product(*[inputVariableDomainsDict[variable] for variable in self.__variables]))
        for assignmentsInOrder in products:
            self.__probDict[tuple(assignmentsInOrder)] = 0.0

```

**在此基础上，我们可以很方便的实现一些有关CPT的操作，例如实现 join factor**
**1、确定 conditioned 和 unconditioned 的变量**
**2、获取 variableDomainsDict**
**3、通过累乘获得新的CPT的概率分布**

**注意：joinFactors will only allow unconditioned Variables to appear in one input factor (so their join is well defined).**

```python

def joinFactors(factors: List[Factor]):

    """
    Input factors is a list of factors.
    
    You should calculate the set of unconditioned variables and conditioned
    variables for the join of those factors.
    Return a new factor that has those variables and whose probability entries are product of the corresponding rows of the input factors.


    You may assume that the variableDomainsDict for all the input
    factors are the same, since they come from the same BayesNet

    joinFactors will only allow unconditionedVariables to appear in
    one input factor (so their join is well defined).
  

    Hint: Factor methods that take an assignmentDict as input
    (such as getProbability and setProbability) can handle
    assignmentDicts that assign more variables than are in that factor.
    
    Useful functions:
    Factor.getAllPossibleAssignmentDicts
    Factor.getProbability
    Factor.setProbability
    Factor.unconditionedVariables
    Factor.conditionedVariables
    Factor.variableDomainsDict

    """


    # typecheck portion

    setsOfUnconditioned = [set(factor.unconditionedVariables()) for factor in factors]
    if len(factors) > 1:
        intersect = functools.reduce(lambda x, y: x & y, setsOfUnconditioned)
        if len(intersect) > 0:
            print("Factor failed joinFactors typecheck: ", singleFactor)
            raise ValueError(
                "unconditionedVariables can only appear in one factor. \n"
                + "unconditionedVariables: "
                + str(intersect)
                + "\nappear in more than one input factor.\n"
                + "Input factors: \n"
                + "\n".join(map(str, factors))
            )

    "*** YOUR CODE HERE ***"
    # Assert that the given factors can be joined
    # Establish the given varibles

    unconditionedVaribles = set()
    conditionedVaribles = set()
    varibleDomainsDict = None
    for singleFactor in factors:
        unconditionedVaribles = unconditionedVaribles | singleFactor.unconditionedVariables()
        conditionedVaribles = conditionedVaribles | singleFactor.conditionedVariables()
        varibleDomainsDict = singleFactor.variableDomainsDict()
    conditionedVaribles = conditionedVaribles - unconditionedVaribles
    result = Factor(unconditionedVaribles, conditionedVaribles, varibleDomainsDict)
  
    def mul(arguments:list):
        result = 1
        for i in arguments:
            result *= i
        return result

    # Set probabilities

    for i in result.getAllPossibleAssignmentDicts():
        result.setProbability(i, mul([x.getProbability(i) for x in factors]))

    return result
    "*** END YOUR CODE HERE ***"
```




### particle filtering


**实现一个新的数据结构，继承自dict，用于表示一个离散的概率分布。内部自己提供sample和normalize方法。**

```python
class DiscreteDistribution(dict):

    """
    A DiscreteDistribution models belief distributions and weight distributions
    over a finite set of discrete keys.
    """

    def __getitem__(self, key):
        self.setdefault(key, 0)
        return dict.__getitem__(self, key)
  
    def copy(self):
        """
        Return a copy of the distribution.
        """
        return DiscreteDistribution(dict.copy(self))
  

    def argMax(self):
        """
        Return the key with the highest value.
        """
        if len(self.keys()) == 0:
            return None
        all = list(self.items())
        values = [x[1] for x in all]
        maxIndex = values.index(max(values))
        return all[maxIndex][0]
  
    def total(self):
        """
        Return the sum of values for all keys.
        """
        return float(sum(self.values()))


    ########### ########### ###########
    ########### QUESTION 5a ###########
    ########### ########### ###########

    def normalize(self):
        """
        Normalize the distribution such that the total value of all keys sums to 1. The ratio of values for all keys will remain the same. In the case where the total value of the distribution is 0, do nothing.

        >>> dist = DiscreteDistribution()
        >>> dist['a'] = 1
        >>> dist['b'] = 2
        >>> dist['c'] = 2
        >>> dist['d'] = 0
        >>> dist.normalize()
        >>> list(sorted(dist.items()))
        [('a', 0.2), ('b', 0.4), ('c', 0.4), ('d', 0.0)]
        >>> dist['e'] = 4
        >>> list(sorted(dist.items()))
        [('a', 0.2), ('b', 0.4), ('c', 0.4), ('d', 0.0), ('e', 4)]
        >>> empty = DiscreteDistribution()
        >>> empty.normalize()
        >>> empty
        {}
        """
        
        "*** YOUR CODE HERE ***"
        total = self.total()
        if total < 10e-13:
            return
        for key in self.keys():
            self[key] = self[key] / total
        "*** END YOUR CODE HERE ***"
  
    def sample(self):

        """
        Draw a random sample from the distribution and return the key, weighted by the values associated with each key.

        >>> dist = DiscreteDistribution()
        >>> dist['a'] = 1
        >>> dist['b'] = 2
        >>> dist['c'] = 2
        >>> dist['d'] = 0
        >>> N = 100000.0
        >>> samples = [dist.sample() for _ in range(int(N))]
        >>> round(samples.count('a') * 1.0/N, 1)  # proportion of 'a'
        0.2
        >>> round(samples.count('b') * 1.0/N, 1)
        0.4
        >>> round(samples.count('c') * 1.0/N, 1)
        0.4
        >>> round(samples.count('d') * 1.0/N, 1)
        0.0
        """

        "*** YOUR CODE HERE ***"
        value = random.uniform(0, self.total())
        result = 0
        previous_result = 0
        for key in self.keys():
            previous_result = result
            result += self[key]
            if previous_result <= value and value < result:
                return key

        "*** END YOUR CODE HERE ***"
```


**将 particles 视为一个 list，每一个 particle 是一个二元数组，代表一个 (x, y) 坐标，则可以非常轻松的用代码表示由particle构建一个 distribution Table，或者根据 distribution Table生成一个 particle List**


```python
    def initializeUniformly(self, gameState: busters.GameState):

        """
        Initialize a list of particles. Use self.numParticles for the number of particles. Use self.legalPositions for the legal board positions where a particle could be located. Particles should be evenly (not randomly)

        distributed across positions in order to ensure a uniform prior. Use
        self.particles for the list of particles.
        """
        
        self.particles = []
        
        "*** YOUR CODE HERE ***"
        dividor = (self.numParticles) % len(self.legalPositions)
        num = (self.numParticles) // len(self.legalPositions)
        for i in range(len(self.legalPositions)):
            if i < dividor:
                for _ in range(num + 1):
                    self.particles.append(self.legalPositions[i])
            else:
                for _ in range(num):
                    self.particles.append(self.legalPositions[i])
        "*** END YOUR CODE HERE ***"
```






