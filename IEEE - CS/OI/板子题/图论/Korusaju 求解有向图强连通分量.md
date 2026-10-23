

**korosaju 算法被用于解决有向图的强连通分量问题。**
**与 Trajan 算法相比，由于 Korosaju 可以实现位运算优化，因此在稠密图上更优。**


```cpp
bitset<N> e[N], re[N], vis; vector<int> sta;
void dfs0(int x, bitset<N> e[]) {
	vis.reset(x);
	while (true) {
		int go = (e[x] & vis)._Find_first();
		if(go == N) break;
		dfs0(go, e); }
	sta.push_back(x); }
vector<vector<int>> solve() { // re 需要连好反向边
	vis.set();
	for(int i = 1;i <= n;++i) if(vis.test(i)) dfs0(i, e);
	vis.set();
	auto s = sta;
	vector<vector<int>> ret;
	for(int i = n - 1;i >= 0;--i) if(vis.test(s[i])) {
		sta.clear(), dfs0(s[i], re), ret.push_back(sta); }
	return ret; }
```



这段代码实现了基于 **`bitset` 压位优化的 Kosaraju 算法**，用于求解有向图的 **强连通分量（SCC, Strongly Connected Components）**。

**大致流程**

1. **正向 DFS 记录离开时序**：在原图 $E$ 上执行 DFS，记录所有节点在递归退出（后序遍历）时的顺序入栈 `sta`。离开时间越晚的点，在缩点后的 DAG（有向无环图）中拓扑序越靠前。
    
2. **反向 DFS 提取强连通分量**：按 `sta` 中离开时间的**逆序**（即拓扑序靠前的节点优先），在反向图 $E^T$ 上依次跑 DFS。每一次 DFS 能够到达的所有未访问节点，恰好精确构成一个独立的强连通分量。
    

**实现方式**

- **位图邻接矩阵（`bitset<N> e[N]`）**：使用 `bitset` 存储原图与反向图的邻接关系。
    
- **位运算求交与快速找点（`_Find_first()`）**：令 `vis` 数组中的 `1` 代表“未访问”，`0` 代表“已访问”。通过 `e[x] & vis` 一步筛选出节点 $x$ 相连且未被访问的所有邻居，配合 `_Find_first()`（底层 CPU bit-scan 指令）跳过所有已访问点，将图遍历的最坏复杂度压缩至 $O(N^2 / 64)$，在稠密图下常数极小。
    

### **逐行解析**

**【全局数据结构】**

```cpp
bitset<N> e[N], re[N], vis; vector<int> sta;
```

- `e[N]`：原图邻接矩阵的位图表达，`e[x][y] = 1` 表示存在有向边 $x \to y$。
    
- `re[N]`：反向图邻接矩阵，`re[y][x] = 1` 表示原图中存在边 $x \to y$。
    
- `vis`：访问状态位图。**注意这里的位语义**：`1` 表示节点**未访问**，`0` 表示节点**已访问**。
    
- `sta`：复用的动态数组，第一阶段用于存储后序遍历节点序列，第二阶段用于收集单个 SCC 中的顶点。


**【`bitset` 化的核心 DFS 过程 (`dfs0`)】**

```cpp
void dfs0(int x, bitset<N> e[]) {
	vis.reset(x);
	while (true) {
		int go = (e[x] & vis)._Find_first();
		if(go == N) break;
		dfs0(go, e); }
	sta.push_back(x); }
```

- `vis.reset(x)`：将 `vis` 的第 $x$ 位置 `0`，标记节点 $x$ 为“已访问”。
    
- `(e[x] & vis)`：**位与运算核心**。`e[x]` 是 $x$ 的出边位图，`vis` 是未访问节点位图。按位与后，位为 `1` 的位置严格对应“与 $x$ 相连且尚未被访问”的邻居。
    
- `go = ..._Find_first()`：直接提取第一个可访问的邻居编号 $go$。若返回 `N`（越界标记），说明 $x$ 没有更多未访问邻居，循环 `break` 结束。
    
- `dfs0(go, e)`：对邻居节点递归深搜。
    
- `sta.push_back(x)`：**后序压栈**。在点 $x$ 的所有子孙节点全部 DFS 结束后，将 $x$ 压入 `sta` 中。


**【SCC 求解主函数 (`solve`)】**

```cpp
vector<vector<int>> solve() { // re 需要连好反向边
	vis.set();
	for(int i = 1;i <= n;++i) if(vis.test(i)) dfs0(i, e);
```

- **第一阶段：原图后序搜**
    
    - `vis.set()`：将 `vis` 的所有位初始化置为 `1`（全部标记为未访问）。
        
    - 遍历节点 $1 \dots n$。若 `vis.test(i)` 为真（即点 $i$ 未访问），调用 `dfs0(i, e)` 在原图上搜索。
        
    - 搜索结束后，离开时间最晚（拓扑序最靠前）的节点会被放在 `sta` 的末尾。

```cpp
	vis.set();
	auto s = sta;
	vector<vector<int>> ret;
```

- **第二阶段准备**
    
    - `vis.set()`：重新将 `vis` 初始化为全 `1`，准备在反向图上标记访问状态。
        
    - `auto s = sta`：将第一阶段得到的后序遍历序列备份一份到 `s`。
        
    - `ret`：用于存储最终求出的所有强连通分量列表。


```cpp
	for(int i = n - 1;i >= 0;--i) if(vis.test(s[i])) {
		sta.clear(), dfs0(s[i], re), ret.push_back(sta); }
	return ret; }
```

- **第二阶段：反向逆序搜**
    
    - `for(int i = n - 1; i >= 0; --i)`：按照离开时间的**逆序**（从 `s` 的末尾向开头）遍历节点。
        
    - `if (vis.test(s[i]))`：若节点 `s[i]` 在反向图搜索中尚未被访问过：
        
        - `sta.clear()`：清空 `sta` 数组，准备收集新的 SCC 节点。
            
        - `dfs0(s[i], re)`：**在反向图 `re` 上跑 DFS**。此时从 `s[i]` 能到达的所有未访问节点，必定且只能属于 `s[i]` 所在的同一个强连通分量。在递归过程中，这些节点会被依次压入 `sta`。
            
        - `ret.push_back(sta)`：将收集好的这一组 SCC 点集存入结果 `ret` 中。
            
- **返回结果**：返回所有求出的强连通分量集合 `ret`。
















