
### **算法概述**

**解决的问题** 这段代码实现了基于 **Eppstein 算法**（结合**可持久化左偏树**）的 **$K$ 短路（K-Shortest Path）** 高效求解程序。它用于在有向图上按权值从小到大的顺序找出从起点 $S$ 到终点 $T$ 的前 $K$ 条最短路径。

  

**大致流程**

1. **反向最短路树构造**：在反向图上从终点 $T$ 跑最短路（如 SPFA/Dijkstra），求出每个节点到 $T$ 的最短距离 $d[x]$，并导出以 $T$ 为根的树形最短路径树（SPT）。
    
2. **偏离边（Sidetrack）增量刻画**：对于非树边 $e = (u, v)$，定义其偏离代价为 $\Delta e = w(e) + d[v] - d[u] \ge 0$。任意一条路径的长度可表示为 $d[S]$ 加上其经过的所有偏离边的代价之和。
    
3. **可持久化左偏树构建**：在最短路径树上通过 DFS 从 $T$ 向下递归，利用可持久化左偏树让节点 $x$ 继承父节点 $F[x]$ 的堆结构，并将 $x$ 出发的所有非树边插入堆中，形成每个节点对应的偏离边小根堆 `RT[x]`。
    
4. **优先队列分支搜索**：利用全局优先队列搜索偏离边的组合，每次取出最小代价路径，并在左偏树上进行“替换当前偏离边”与“追加下一条偏离边”两种状态转移，直到找到第 $K$ 条最短路。
    

### **逐行解析**

#### **1. 可持久化左偏树模块 (`Left_Tree`)**


```cpp
int F[N],FF[N];namespace Left_Tree{//可持久化左偏树 
	struct P{int l,r,h,v,x,y;}Tr[N*40];int RT[N],num;
	//l和r是左右儿子,h是高度,v是数值,x和y是在图中的两点 
	int New(P o){Tr[++num]=o;return num;}
	void start(){num=0;Tr[0].l=Tr[0].r=Tr[0].h=0;Tr[0].v=inf;}
```

- **数据结构定义**：`Tr[i]` 存储堆节点，`l, r` 为左右儿子，`h` 为空距离（Dist/Height），`v` 为偏离边代价 $\Delta e$，`x, y` 为该偏离边的端点 $(x, y)$。`RT[x]` 记录节点 $x$ 对应的左偏树根节点编号。
    
- **初始化**：`start()` 清空节点池并将 0 号节点的代价设为 $\infty$。


```cpp
	int mg(int x,int y){
		if(!x)return y;
		if(Tr[x].v>Tr[y].v)swap(x,y);
		int o=New(Tr[x]);Tr[o].r=mg(Tr[o].r,y);
		if(Tr[Tr[o].l].h<Tr[Tr[o].r].h)swap(Tr[o].l,Tr[o].r);
		Tr[o].h=Tr[Tr[o].r].h+1;return o;}
```

- **可持久化合并 (`mg`)**：
    
    - 若某树为空，直接返回另一树。
        
    - 保持小根堆性质（`v` 较小者作为根）。
        
    - **可持久化关键**：`int o = New(Tr[x])` 新建复制节点，防止修改原树结构。
        
    - 递归合并右儿子 `mg(Tr[o].r, y)` 并维护左偏树性质（左儿子 `h` $\ge$ 右儿子 `h`），更新 `h` 值并返回新根编号 `o`。

```cpp
	void add(int&k,int v,int x,int y){
		int o=New(Tr[0]);
		Tr[o].v=v;Tr[o].x=x;Tr[o].y=y;
		k=mg(k,o);	}}
```

- **新偏离边插入 (`add`)**：新建包含偏离边 $(x, y)$（代价为 $v$）的单节点树 `o`，合并到树根 `k` 中。

#### **2. 最短路树构建模块 (`SPFA` 与 `init`)**

```cpp
struct SPFA{//SPFA, 这里要记录路径 
	void in(){tot=0;CL(fir);}void ins(x,y,z){}
	void work(int S,int n){//F[]求最短路从哪个点来，FF[]记最短路从哪条边来
}}A;
```

- **反向图最短路**：`A` 为反向图上的 SPFA/Dijkstra 求解器。从终点 $T$ 出发计算反向最短路 $A.d[x]$；`F[x]` 记录最短路树上 $x$ 的父节点，`FF[x]` 记录 $x$ 到父节点的树边编号。


```cpp
void init(){//将图读入 
	int i,x,y,z;in();A.in();start();rd(n,m)
	fr(i,1,m)rd(x,y,z),A.ins(y,x,z),ins(x,y,z);
	rd(S,T,k);if(S==T)k++;//注意起点终点相同的情况 
	A.work(T,n);}//A是反向边 
```

- **起点终点重合修正**：若 $S=T$，由于路径至少需包含 1 条边，需要跳过长度为 0 的空路径，令 `k++`。

**如果无负边的情况下，这里的 SPFA 可以替换成 Dij 求最短路。**

#### **3. 偏离边堆继承与树形 DFS (`dfs`)**

```cpp
void dfs(int x){
	if(v[x])return;v[x]=1;if(F[x])RT[x]=RT[F[x]];
	for(int i=fir[x],y;i;i=ne[i])if(y=la[i],A.d[y]!=inf&&FF[x]!=i)
		add(RT[x],A.d[y]-A.d[x]+va[i],x,y);
	for(int i=A.fir[x];i;i=A.ne[i])if(F[A.la[i]]==x)dfs(A.la[i]);} 
```

- **堆继承**：若 $x$ 有父节点 `F[x]`，首先继承父节点的左偏树 `RT[x] = RT[F[x]]`。

- **非树边插入**：遍历 $x$ 出发的所有正向边 $i$（指向 $y$）：  
    - 若 $y$ 可达（`A.d[y] != inf`）且该边不是最短路树边（`FF[x] != i`），则计算偏离代价 $\Delta e = A.d[y] - A.d[x] + va[i]$ 并插入 `RT[x]` 中。
- **树上递归**：沿最短路树的树边向子节点递归 `dfs(A.la[i])`。

#### **4. $K$ 短路搜索主过程 (`work`)**

```cpp
int work(){//返回答案, 没有返回-1 
	int i,x;dfs(T);
	if(!--k)return A.d[S]==inf?-1:A.d[S]; 
	P u,w;if(RT[S])Q.push(P(S,RT[S],A.d[S]+Tr[RT[S]].v));
```

- **边界判断与第一短路处理**：执行 `dfs(T)` 完成堆构建。第 1 短路直接为 $A.d[S]$；若 `S` 到 `T` 不连通直接返回 `-1`。
    
      
    
- **队列初始化**：若 $S$ 节点存在可用的偏离边（`RT[S] != 0`），将包含第 1 条最小偏离边的状态压入全局优先队列 `Q`。状态三元组为 `(起点, 当前左偏树节点, 路径总长度)`。

```cpp
	for(;k--;){
		if(Q.empty())return -1;u=Q.top();Q.pop();
		if(x=mg(Tr[u.y].l,Tr[u.y].r))
			Q.push(P(u.x,x,Tr[x].v-Tr[u.y].v+u.z));
		if(RT[x=Tr[u.y].y])Q.push(P(x,RT[x],u.z+Tr[RT[x]].v));}
	return u.z;}}G;
```

- **分支转移**：不断弹出队首最小代价状态 $u$。 
    - **转移 1（同层替换偏离边）**：将当前偏离边替换为左偏树左右儿子中较小的偏离边，压入 `Q`。代价更新为 $u.z + \Delta e_{new} - \Delta e_{old}$。
        
    - **转移 2（深层追加偏离边）**：当前偏离边指向 $y = Tr[u.y].y$。在到达 $y$ 后继续追加 $y$ 所在路径上的下一条偏离边（即压入 `RT[y]` 的根节点状态）。

- **返回答案**：循环 $K-1$ 次后，队首的 `u.z` 即为第 $K$ 短路的最终长度。