

**之前我们分析过的是最普通的梯度下降算法，我们给出了其在一些条件下的收敛性和快慢的证明。**

**接下来我们来研究其变体。变体主要就是从 step size 以及更新时的乘数入手。**


## exact line search


![[Pasted image 20261224223431.png]]

1: initialization x ← x₀ ∈ ℝⁿ
2: while ‖∇f(x)‖ > δ do
3:     t ← arg min_s f(x - s∇f(x))
4:     x ← x - t∇f(x)
5: end while
6: return x

**注意到，内部我们每次选取的步长是使得下降之后的 f(x - s \* gradient(f(x))) 最小的步长，因此每一步迭代都要在内部再求解一个优化问题。因此只有在计算内部的 s 开销很小的时候，采用这种方法才有实际意义的。**


**以下是一个具体的例子。**

![[Pasted image 20261224224041.png]]

**但是可以说明，在 ill-conditioned 的情况下，exact line search 的收敛速度仍然是比较慢的。**

**另外，Successive gradient directions are always orthogonal。相邻步长的梯度正交。**



### Convergence Analysis


![[Pasted image 20261224224414.png]]


**证明如下：**
![[Pasted image 20261224224730.png]]




## backtracking line search


![[Pasted image 20261224224909.png]]
![[Pasted image 20261224225159.png]]


**如何理解这里的判定条件？**

它的核心想法很务实：既然把一元函数 $f(\boldsymbol{x} - s\nabla f(\boldsymbol{x}))$ 精确最小化往往太贵、也没必要，那就干脆**先给一个偏大的初始步长** **$t_0$****，只要满足一个“还算不错”的下降标准就直接采用；不达标就按比例** **$\beta \in (0,1)$** **反复打折（****$t \leftarrow \beta t$****），直到达标为止**。


第 4 行 `while` 循环里用的是 `>`，它代表“不达标就继续缩步长”的拒绝条件；跳出循环时真正要满足的接受条件（Armijo 充分下降条件）是反过来的不等号：

$$f\big(\boldsymbol{x} - t\nabla f(\boldsymbol{x})\big) \le f(\boldsymbol{x}) - \alpha t \Vert{}\nabla f(\boldsymbol{x})\Vert{}_2^2$$

它其实只是最底下 **Note** 里一般形式的特例。把任意**下降方向** $\boldsymbol{d}$（满足 $\nabla f(\boldsymbol{x})^T \boldsymbol{d} < 0$）的推法走一遍，来源一目了然：

1. **先画出发点处的切线（一阶预测）：** 把沿方向 $\boldsymbol{d}$ 的函数值看作一元函数 $\phi(t) = f(\boldsymbol{x} + t\boldsymbol{d})$。它在 $t = 0$ 处的切线是
    
    $$\ell(t) = f(\boldsymbol{x}) + t \nabla f(\boldsymbol{x})^T \boldsymbol{d}$$
    
    它代表“如果坡度一直维持出发时的斜率，走步长 $t$ 后**理论上**能降到哪里”。
    
2. **给斜率打个折扣** **$\alpha \in (0, 1)$****，得到一条“及格线”：**
    
    $$L_\alpha(t) = f(\boldsymbol{x}) + \alpha t \nabla f(\boldsymbol{x})^T \boldsymbol{d}$$
    
    因为 $\nabla f(\boldsymbol{x})^T \boldsymbol{d} < 0$ 且 $0 < \alpha < 1$，这条直线比切线 $\ell(t)$ 更平缓（要求的下降幅度打了 $\alpha$ 折）。接受条件就是要求真实函数值压在及格线下面：$f(\boldsymbol{x} + t\boldsymbol{d}) \le L_\alpha(t)$；取反就是底部 Note 的拒绝条件 $f(\boldsymbol{x} + t\boldsymbol{d}) > f(\boldsymbol{x}) + \alpha t \nabla f(\boldsymbol{x})^T \boldsymbol{d}$。
    
3. **代回梯度下降方向** **$\boldsymbol{d} = -\nabla f(\boldsymbol{x})$****：** 算一下内积 $\nabla f(\boldsymbol{x})^T \boldsymbol{d} = -\nabla f(\boldsymbol{x})^T \nabla f(\boldsymbol{x}) = -\Vert{}\nabla f(\boldsymbol{x})\Vert{}_2^2$，代进去就一字不差地得到第 4 行的式子。



**为什么要乘以一个小于 1 的 alpha ？**


如果把 $\alpha$ 取成 $1$，相当于要求真实函数曲线压在**切线本身**的下方。但对于任何严格凸函数，曲线永远翘在切线上方——除了原地不动 $t = 0$ 之外，**没有任何** **$t > 0$** **能通过检验**，第 4 行的 `while` 循环会死循环（$t \to 0$）。

把 $\alpha$ 降到 $(0, 1)$ 里，就相当于把切线往上抬平了一点：在出发瞬间，曲线斜率是 $1$ 倍的 $-\Vert{}\nabla f\Vert{}_2^2$，比及格线（$\alpha$ 倍）更陡，所以**只要** **$t$** **足够小，曲线一定先钻到及格线下面**；而 $t$ 太大时，曲线往上翘又会穿出及格线。于是天然切出了一段合法步长区间。


**为什么 t 从大到小遍历？**

Armijo 条件只拦住了“步子太大、跨到对面山坡上导致降不够”的情况，它**拦不住步子太小**——如果每次故意拿 $t = 10^{-100}$，照样天天压在及格线下面，却寸步难行。

所以算法才要**双管齐下**：从大步长 $t_0$ 开始试，每次失败才乘 $\beta$ 缩小。这样停下来时，只要发生了回溯，前一次尝试 $t/\beta$ 刚刚才失败过，这就反过来锁住了**接受的步长** **$t$** **不可能小得离谱**。



### Convergence Analysis


![[Pasted image 20261224225936.png]]


**证明：**

![[Pasted image 20261224225943.png]]
![[Pasted image 20261224225951.png]]


**回溯线搜索，线搜索和梯度下降都只用到了一阶导的信息。但是，一阶导的信息未必是最优解的方向。**

**接下来的章节中，我们会尝试使用一些使用 Hessian 矩阵优化梯度算法，看看能否会有更好的结果。**













