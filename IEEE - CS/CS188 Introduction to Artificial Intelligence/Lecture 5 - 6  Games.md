
**在这一大节内容当中，我们来探讨Game这一情景。即，场景中不仅仅只有我们自己的agent存在，还存在其他agent会尝试阻挠我们达成目标。（adversarial search problems）**

**第一小节，我们先来探讨确定零和博弈的游戏。deterministic zero-sum games**
（checker, chess, Go 都属于这个类型的游戏）

**The standard game formulation consists of the following definitions:** 
**• Initial state, s0** 
**• Players, Players(s) denote whose turn is** 
**• Actions, Actions(s) available actions for the player** 
**• Transition model Result(s,a)** 
**• Terminal test, Terminal −test(s)**
**• Terminal values, Utility(s, player)**

Utility - 功用，效用 （此处理解为情况的理想指数？）


## Minimax


### minimax 算法


对于没有对手干扰的情形，我们可以建立游戏state的树，然后通过递归得到最优解。

![[Pasted image 20251123203810.png]]
![[Pasted image 20251123203927.png]]


**关键公式：**

![[Pasted image 20251123203949.png]]

**然而在有对手干扰的情形中，我们需要另外考虑一些情况：**

![[Pasted image 20251123204039.png]]

**相应地，对于Max层，选择最大的分数。对于Min层，选择最小的分数。（因为对手是理智的，不会让你走更好的路线）**
**公式如下：**

![[Pasted image 20251123204230.png]]

![[Pasted image 20251123204330.png]]

```Python
def findBestMove(gameState, depth)
    bestValue = -∞
    bestMove = null
    alpha = -∞
    beta = +∞
    
    for each legal move in gameState
        makeMove(move)
        value = alphabeta(gameState, depth - 1, alpha, beta, false)
        undoMove(move)
        
        if value > bestValue
            bestValue = value
            bestMove = move
        
        alpha = max(alpha, bestValue)
    
    return bestMove
```


此处仍有一个点需要注意。以吃豆人为例，当我们说决策深度是3的时候，我们所希望做的是当**第四次轮到吃豆人行动**的时候调用evaluation function，而**不是在第三轮最后一只鬼行动的时候**调用！！切记。




### Alpha-Beta Pruning

在特定情况下，我们可以进行剪枝操作来减少计算量。


![[Pasted image 20251123204743.png]]
![[Pasted image 20251123204758.png]]

![[Pasted image 20251123212754.png]]





**伪代码：**
![[Pasted image 20251123204812.png]]

**注意这里的剪枝过程实际上涉及了循环递归，但是在理解的过程中，我们可以只看做是有3个层级。**

**α是父节点已有的最好的选择，β是父节点已有的最差的选择**

**α剪枝的，在MIN层发生，父节点不会选择比α更差的，直接停止计算。**
**β剪枝时，在MAX层发生，父节点不会选择比β更好的，直接停止计算。**

     MIN层
      / \
    /   \
   MAX层   \[剪枝\]
   /  |  \
 A   B   C

     MAX层
      / \
    /   \
  MIN层   \[剪枝]
  /   |  \
A   B   C

**更进一步地，注意到对MAX、MIN层剪枝的时候，我们其实不关系后续的层级是max还是Min，因此这一套剪枝策略可以应用于多个层级混搭的模型。**

**同时请注意，此时每一层内部的循环采用for循环更好。每一次循环过后，如果是max层，更新当前的alpha值。如果是min层，更新当前的beta值，传入下一轮循环。**




```Python pseudocode
def function alphabeta(node, depth, alpha, beta, maximizingPlayer):
    if depth == 0 or node is terminal node:
        return evaluate(node)
    
    if maximizingPlayer:
        value = -∞
        for each child of node:
            value = max(value, alphabeta(child, depth - 1, alpha, beta, False))
            alpha = max(alpha, value)
            if alpha >= beta:
                break  # β剪枝
        return value
    else:
        value = +∞
        for each child of node:
            value = min(value, alphabeta(child, depth - 1, alpha, beta, True))
            beta = min(beta, value)
            if beta <= alpha:
                break  # α剪枝
        return value
```



``` Python
    def getAction(self, gameState: GameState):

        """
        Returns the minimax action using self.depth and self.evaluationFunction
        """

        # "*** YOUR CODE HERE ***"

        max_agents = gameState.getNumAgents()

        max_recursion_depth = self.depth

  

        def max_value(
            currentGameState: GameState, agent_index, currentDepth, alpha, beta
        ) -> float:

            legalActions = currentGameState.getLegalActions(agent_index)

            score = -float("inf")

            this_alpha = alpha

            for action in legalActions:

                state = currentGameState.generateSuccessor(agent_index, action)

                score = max(

                    score,

                    alphaBetaMinimax(

                        state, agent_index + 1, currentDepth, this_alpha, beta

                    ),

                )

                if score > beta:

                    return score

                this_alpha = max(score, this_alpha)

            return score

  

        def min_value(

            currentGameState: GameState, agent_index, currentDepth, alpha, beta

        ) -> float:

            legalActions = currentGameState.getLegalActions(agent_index)

            score = float("inf")

            this_beta = beta

            for action in legalActions:

                state = currentGameState.generateSuccessor(agent_index, action)

                score = min(

                    score,

                    alphaBetaMinimax(

                        state, agent_index + 1, currentDepth, alpha, this_beta

                    ),

                )

                if score < alpha:

                    return score

                this_beta = min(this_beta, score)

            return score

  

        # input a gamestate, output the score for the result

        def alphaBetaMinimax(

            currentGameState: GameState, agent_index, currentDepth, alpha, beta

        ) -> float:

            agent_index = agent_index % max_agents

            if agent_index == 0:

                currentDepth += 1

  

            if currentGameState.isWin() or currentGameState.isLose():

                return self.evaluationFunction(currentGameState)

            if currentDepth == max_recursion_depth:

                return self.evaluationFunction(currentGameState)

  

            if agent_index == 0:

                return max_value(

                    currentGameState, agent_index, currentDepth, alpha, beta

                )

            else:

                return min_value(

                    currentGameState, agent_index, currentDepth, alpha, beta

                )

  

        legalActions = gameState.getLegalActions()

        initial_alpha = -float("inf")

        initial_beta = float("inf")

        score = -float("inf")

        chosenIndex = 0

        for i in range(len(legalActions)):

            state = gameState.generateSuccessor(0, legalActions[i])

            new_score = alphaBetaMinimax(state, 1, 0, initial_alpha, initial_beta)

            if new_score > score:

                score = new_score

                chosenIndex = i

            initial_alpha = max(initial_alpha, score)

  

        return legalActions[chosenIndex]
```



### Evaluation Functions

当层数过大时，我们不得不限制递归树的深度。（depth-limited minimax）此时，我们需要对递归末尾的节点调用evaluation functions来进行模拟他们距离实际结尾的最优解的数值。

![[Pasted image 20251123205554.png]]

**这个函数的选取需要比较精细的计算和规划，其形式也是多样且自由的。**
**最常见的版本是若干变量带权重的线性组合。**



### Expectimax


有的时候，对方未必如同我们想得一般理智。例如，对方的移动可能是完全随机的。这种情况下，采取minimax会导致错失很多潜在的更好的结果。

![[Pasted image 20251123220033.png]]

一种可行的解决方案是，根据随机的期望来决定权重。
此时的公式和伪代码：

![[Pasted image 20251123220109.png]]

![[Pasted image 20251123220123.png]]





### Mixed Layer Types & General Games


在有多个敌方行动的情况下，仅仅简单的minimax无法满足问题。
解决方案：在己方行动间插入多个layer。
这些layer可以是mini layer和random layer混用。

在多方势力并存的非零和博弈情况下，我们将mini层改为对应势力的max层。

![[Pasted image 20251123220547.png]]




## Monte Carlo Tree Search （MCTS / 蒙特卡洛树搜索与上限置信区间算法）


**算法核心思想：**
- **选择性扩展：重点探索有前途的节点**
- **随机模拟：用快速随机走子评估局面**
- **置信区间：平衡探索与利用**

![[Pasted image 20251123221543.png]]



 **算法特点分析：**
- **随着迭代次数增加，搜索重点逐渐转向更有希望的路径，无限时间情况下理论上保证找到最优解。**
- **可以在任何时刻停止并返回当前最佳决策，运行时间越长，决策质量越高**
- **只存储实际访问的节点，不构建完整游戏树。适合状态空间巨大的问题**


![[Pasted image 20251123222235.png]]
![[Pasted image 20251123222244.png]]

**注意以上的UCB算法是选择节点时分配权重用的。**

![[Pasted image 20251218144751.png]]



@source Deepseek
``` python pseudocode
class Node:
    def __init__(self, state, parent=None):
        self.state = state
        self.parent = parent
        self.children = {}
        self.visits = 0
        self.wins = 0
        self.untried_actions = state.get_legal_actions()

def mcts_uct(root_state, iterations=1000, exploration_param=1.414):
    root = Node(root_state)
    
    for _ in range(iterations):
        # 1. 选择阶段
        node = root
        while node.untried_actions == [] and node.children != {}:
            node = uct_select_child(node, exploration_param)
        
        # 2. 扩展阶段
        if node.untried_actions != [] and not node.state.is_terminal():
            action = random.choice(node.untried_actions)
            node.untried_actions.remove(action)
            new_state = node.state.apply(action)
            child = Node(new_state, parent=node)
            node.children[action] = child
            node = child
        
        # 3. 模拟阶段
        result = simulate(node)
        
        # 4. 回传阶段
        backpropagate(node, result)
    
    # 返回访问次数最多的动作
    return max(root.children.items(), key=lambda x: x[1].visits)[0]

def uct_select_child(node, c):
    # 选择UCT值最大的子节点
    best_score = -float('inf')
    best_child = None
    
    for child in node.children.values():
        if child.visits == 0:
            uct_score = float('inf')  # 未访问的节点优先探索
        else:
            exploitation = child.wins / child.visits
            exploration = c * math.sqrt(math.log(node.visits) / child.visits)
            uct_score = exploitation + exploration
        
        if uct_score > best_score:
            best_score = uct_score
            best_child = child
    
    return best_child
```



## Summary

![[Pasted image 20251123223002.png]]









