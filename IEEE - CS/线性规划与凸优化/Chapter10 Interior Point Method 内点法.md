


**内点法的完整知识架构**

1. **问题转化（从组合难点到光滑扰动）：** 凸问题有不等式约束 $g_j(\boldsymbol{x}) \le 0$ 时，KKT 的互补松弛 $u_j g_j = 0$ 是组合难点，枚举其组合有 2^式子个数 种方案；将其松弛为 $u_j g_j = -t$（$t > 0$），不仅得到光滑方程，而且直接满足严格可行性（$g_j < 0, u_j > 0$）和可验证的对偶间隙上界 $f(\boldsymbol{x}(t)) - p^* \le mt$。


![[Pasted image 20261225150401.png]]


**用对数障碍函数求最小化，等价于解扰动后的** **$\mathrm{KKT}(t)$**

![[Pasted image 20261225150721.png]]




2. **几何图景（中心路径 Central Path）：** 所有 $t > 0$ 对应的解 $\{\boldsymbol{x}(t)\}$ 在可行域内部连成一条光滑曲线——大 $t$ 端在“解析中心”，随 $t \to 0^+$ 滑向边界上的真实最优解 $\boldsymbol{x}^*$。
    
3. **算法实现：**
    
    - **障碍法（Barrier Method，对应第 28 页）：** 先用 $u_j = -t/g_j(\boldsymbol{x})$ 消元乘子，得到外层逐步缩 $t$（$t \leftarrow t/\mu$，常用 $\mu \in [10,20]$）、内层用等式约束牛顿法求解 $\min f(\boldsymbol{x}) - t\sum_j \log(-g_j(\boldsymbol{x}))$ 的双层循环；停机判据为 $mt < \epsilon$。
        
    - **原对偶内点法（Primal-Dual IPM，直接对应第 26 页）：** 不消元 $u_j$，直接把 $\mathrm{KKT}(t)$（含 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$）看成关于 $(\boldsymbol{x}, \boldsymbol{u}, \boldsymbol{\nu})$ 的非线性方程组，每一步同时迈一次牛顿步更新所有变量并缩小 $t$——不用等某个固定 $t$ 内层完全收敛，是现代 LP/QP/SOCP 求解器的主力。
    
4. **落地与细节：**
    
    - **为什么不能直接取小 $t$：** 条件数随 $t \to 0^+$ 按 $\Theta(1/t)$ 恶化，必须热启动逐步缩 $t$。
        
    - **回溯线搜索防越界：** 每步牛顿试探 $\boldsymbol{x} + s\boldsymbol{d}$ 必须先保证所有 $g_j < 0$（原对偶还需保证 $u_j > 0$），再检查 Armijo 下降条件。
        
    - **初值获取（Phase I）：** 若没有现成的严格可行点，先解 $\min_{\boldsymbol{x}, s} s\;\text{s.t.}\;g_j(\boldsymbol{x}) \le s,\;\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$，找到任意 $s < 0$ 即得到起点。
        
    - **外层轮数复杂度：** 每轮将 $t$ 除以 $\mu$，达到间隙 $mt < \epsilon$ 只需 $O\!\left(\log(mt_0/\epsilon)/\log\mu\right)$ 轮外层迭代（对精度 $\epsilon$ 呈对数依赖）。


![[Pasted image 20261225150241.png]]



**极端情况下，仍然可以出现初始选择一个大 t，迭代过程中，出现缩小 t 之后出现之前说的 numerical issues 。这是由内点法的方法本身性质所决定的。当 t ->0 的时候就会出现数值崩坏。**

**即便如此，内点法依旧是求解凸优化问题最优秀的方法之一，配合一些工程实践上的优化和技巧可以达到极高的精度。**
















