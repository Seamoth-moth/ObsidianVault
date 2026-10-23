


```cpp
int stp, sccs, top; // N 开$\text{**两倍**}$
int dfn[N], low[N], scc[N], stk[N], ans[N];
void add(int x, int a, int y, int b) { // 注意连边对称
	E[x << 1 | a].push_back(y << 1 | b); }
void tarjan(int x) {
	dfn[x] = low[x] = ++stp;
	stk[top++] = x;
	for (auto y : E[x]) {
		if (!dfn[y]) 
			tarjan(y), low[x] = min(low[x], low[y]);
		else if (!scc[y])
			low[x] = min(low[x], dfn[y]); }
	if (low[x] == dfn[x]) {
		sccs++;
		do scc[stk[--top]] = sccs;
		while (stk[top] != x); } }
bool solve() {
	int cnt = n + n; stp = top = sccs = 0;
	fill(dfn, dfn + cnt + 1, 0); fill(scc, scc + cnt + 1, 0);
	for (int i = 0; i < cnt; ++i) if (!dfn[i]) tarjan(i);
	for (int i = 0; i < n; ++i) {
		if (scc[i << 1] == scc[i << 1 | 1]) return false;
		ans[i] = (scc[i << 1 | 1] < scc[i << 1]); }
	return true; }
```



**2-SAT 算法核心理论**

- **模型定义**：2-SAT（2-Satisfiability）用于解决含 $N$ 个布尔变量的逻辑布尔方程组的可满足性问题，其中每个限制子句最多包含 2 个变量（如 $x_i \lor x_j$）。
    
- **推导图构建**：利用子句的等价逻辑关系表达式 $A \lor B \iff (\neg A \implies B) \land (\neg B \implies A)$，将每个变量 $i$ 拆分为两个状态节点：
    
    - $2i$ 表示 $x_i = \text{False}$
        
    - $2i + 1$ 表示 $x_i = \text{True}$
        
- **可行性判定**：若存在变量 $i$，使得 $2i$ 与 $2i+1$ 处于同一个强连通分量（SCC）中，说明 $x_i = \text{False} \iff x_i = \text{True}$ 产生矛盾，方程组无解。
    
- **拓扑序与赋值**：Tarjan 算法求出的 SCC 编号相当于**反向拓扑序**（最先被缩点的 SCC 编号更小，在缩点 DAG 图中处于拓扑序靠后的“汇点”位置）。选择拓扑序靠后的节点不会向外推导产生逻辑冲突，因此：
    
    - 若 `scc[2i + 1] < scc[2i]`，说明 $2i+1$（True）在拓扑序上更靠后，赋值 $x_i = \text{True}$。
        

**代码段分块解析**

**1. 状态定义与变量开辟**

```cpp
int stp, sccs, top; // N 开两倍
int dfn[N], low[N], scc[N], stk[N], ans[N];
```

- **`N 开两倍`**：每个逻辑变量包含 True 和 False 两种状态节点，因此图的节点总数为 $2n$，所有相关数组（`dfn`, `low`, `scc`, `stk`）大小必须开至 $2N$。
    
- **`dfn[x]` / `low[x]`**：Tarjan 算法的 DFS 时间戳与追溯值。
    
- **`scc[x]`**：节点 $x$ 所属的强连通分量编号。
    
- **`ans[i]`**：存储变量 $i$ 最终的布尔赋值（`1` 表示 True，`0` 表示 False）。
    

**2. 逻辑推导建边 `add`**


```cpp
void add(int x, int a, int y, int b) { // 注意连边对称
	E[x << 1 | a].push_back(y << 1 | b); }
```

- **`x << 1 | a`**：位运算映射。当 $a=0$ 时为 $2x$（表示 $x=\text{False}$）；当 $a=1$ 时为 $2x+1$（表示 $x=\text{True}$）。
    
- **`E[...].push_back(...)`**：建立一条有向边 $(x=a) \implies (y=b)$，表示若变量 $x$ 取值 $a$，则必定推导出变量 $y$ 必须取值 $b$。
    
- **注释“注意连边对称”**：在表达如 $x \lor y$ 条件时，必须同时加入对称的两条推导边：$\neg x \implies y$（即 `add(x, 0, y, 1)`）和 $\neg y \implies x$（即 `add(y, 0, x, 1)`）。
    

**3. Tarjan 求解强连通分量 `tarjan`**

```cpp
void tarjan(int x) {
	dfn[x] = low[x] = ++stp;
	stk[top++] = x;
	for (auto y : E[x]) {
		if (!dfn[y]) 
			tarjan(y), low[x] = min(low[x], low[y]);
		else if (!scc[y])
			low[x] = min(low[x], dfn[y]); }
	if (low[x] == dfn[x]) {
		sccs++;
		do scc[stk[--top]] = sccs;
		while (stk[top] != x); } }
```

- **标准的 Tarjan 算法逻辑**：
    
    - 初始化 `dfn[x]` 和 `low[x]`，并将节点 $x$ 压入栈 `stk`。
        
    - 遍历 $x$ 的出边 $y$：若 $y$ 未访问过则递归访问并更新 `low[x]`；若 $y$ 在栈中（`!scc[y]`）则用 `dfn[y]` 更新 `low[x]`。
        
    - 当 `low[x] == dfn[x]` 时，说明找到一个 SCC，弹出栈中节点并标记 `scc` 编号。
        

**4. 2-SAT 求解与赋值 `solve`**


```cpp
bool solve() {
	int cnt = n + n; stp = top = sccs = 0;
	fill(dfn, dfn + cnt + 1, 0); fill(scc, scc + cnt + 1, 0);
	for (int i = 0; i < cnt; ++i) if (!dfn[i]) tarjan(i);
	for (int i = 0; i < n; ++i) {
		if (scc[i << 1] == scc[i << 1 | 1]) return false;
		ans[i] = (scc[i << 1 | 1] < scc[i << 1]); }
	return true; }
```

- **`cnt = n + n`**：总结点数为 $2n$（包含所有状态节点 $0 \sim 2n-1$）。
    
- **`if (!dfn[i]) tarjan(i)`**：对未访问的节点运行 Tarjan，划分全图的 SCC。
    
- **`if (scc[i << 1] == scc[i << 1 | 1]) return false`**：可行性检查。若 $x_i=\text{False}$ 与 $x_i=\text{True}$ 处于同一个 SCC 中，说明存在推导矛盾，2-SAT 无解，返回 `false`。
    
- **`ans[i] = (scc[i << 1 | 1] < scc[i << 1])`**：构造可行解。Tarjan 标记的 SCC 编号越小，代表其在缩点图中的拓扑序越靠后（更接近汇点）。为避免逻辑推导冲突，优先选择拓扑序更靠后的状态：若 `scc[i << 1 | 1] < scc[i << 1]`，则选择 True（即 `ans[i] = 1`），否则选择 False（即 `ans[i] = 0`）。




















