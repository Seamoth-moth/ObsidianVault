

K 短路问题：在有向图上按权值从小到大的顺序找出从起点 $S$ 到终点 $T$ 的前 $K$ 条最短路径。


Eppstein 算法的核心建构思路可以概括为：**将任意一条 $S \to T$ 的路径唯一分解为“反向最短路径树（SPT）”与若干条“偏离边（Sidetrack）”的组合**。

左偏树在其中的角色，是**快速维护每个节点沿着最短路树向 $T$ 走时，所有可用的偏离边构成的极小堆**。

**1. 偏离代价（Sidetrack Cost）与路径等价**

以 $T$ 为根建立反向最短路径树（SPT），设 $d[x]$ 为点 $x$ 到 $T$ 的最短距离。

对于图中的任意一条边 $e = (u, v)$，定义其**偏离代价**为：

$$\Delta e = w(e) + d[v] - d[u]$$

- 若 $e$ 是最短路径树上的树边，则 $\Delta e = 0$。
    
- 若 $e$ 是非树边（即偏离边），则 $\Delta e \ge 0$。
    

**核心定理**：任意一条 $S \to T$ 的路径 $P$，其总长度严格等于：**$d[S] + \sum_{e \in Sidetracks(P)} \Delta e$**。

因此，求第 $K$ 短路就等价于：**按 $\sum \Delta e$ 从小到大寻找偏离边的合法序列**。

**2. 偏离边的树形继承**

假设我们在路径上经过了偏离边 $e = (u, v)$，这意味着我们从 $u$ 跳到了 $v$。到达 $v$ 后，如果我们还想再选一条偏离边 $e' = (u', v')$，那么 $u'$ 必须位于 **$v$ 到 $T$ 的最短路径树链上**。

由于 $x$ 到 $T$ 的最短路径链等于 $\{x\} \cup (F[x] \text{ 到 } T \text{ 的链})$：

- 节点 $x$ 能选的所有偏离边集合，等于 **$x$ 本身出的非树边集合** 加上 **$F[x]$（父节点）能选的所有偏离边集合**。
    
- 这正是代码中 `RT[x] = RT[F[x]]` 并插入 $x$ 自身非树边的原因。可持久化左偏树保证了可以在 $O(\log M)$ 时间内完成这种树上堆继承。
    

**3. 全局优先队列与状态转移（如何求 $K$ 短路）**

算法维护一个全局优先队列 `Q`，队列中的每个状态表达为 `(x, node, total_cost)`：

- `x`：当前路径最后一条偏离边到达的节点。
    
- `node`：当前偏离边在左偏树中的指针。
    
- `total_cost`：当前路径的总实际长度。
Q 中按照 total_cost 从小到大排序


每次从 `Q` 中弹出当前代价最小的状态 $u$（这代表找到了当前最短的一条路径），并进行 **两种互斥的扩展转移**：

**转移一：同层替换（Replacement）**

- **含义**：撤销当前偏离边，替换为左偏树中左右儿子代表的“次优偏离边”。
    
- **操作**：取出 `Tr[u.y].l` 和 `Tr[u.y].r`。
    
- **代价变化**：`u.z + Tr[x].v - Tr[u.y].v`（减去旧偏离边代价，加上新偏离边代价）。
    

**转移二：深层追加（Extension）**

- **含义**：保留当前偏离边 $e=(u, v)$（它把我们带到了 $v$），并**追加**下一条偏离边。
    
- **操作**：下一条偏离边的最佳候选，必定是 $v$ 对应的左偏树根节点（即 `RT[v]`）。
    
- **代价变化**：`u.z + Tr[RT[v]].v`（直接加上 $v$ 的最小偏离边代价）。
    

通过这两种转移，优先队列按拓扑序覆盖了所有可能的偏离边组合序列。当弹出第 $K$ 次时，对应的主路径长度即为答案。


```cpp
int F[N],FF[N];namespace Left_Tree{//可持久化左偏树 
	struct P{int l,r,h,v,x,y;}Tr[N*40];int RT[N],num;
	//l和r是左右儿子,h是高度,v是数值,x和y是在图中的两点 
	int New(P o){Tr[++num]=o;return num;}
	void start(){num=0;Tr[0].l=Tr[0].r=Tr[0].h=0;Tr[0].v=inf;}
	int mg(int x,int y){
		if(!x)return y;
		if(Tr[x].v>Tr[y].v)swap(x,y);
		int o=New(Tr[x]);Tr[o].r=mg(Tr[o].r,y);
		if(Tr[Tr[o].l].h<Tr[Tr[o].r].h)swap(Tr[o].l,Tr[o].r);
		Tr[o].h=Tr[Tr[o].r].h+1;return o;}
	void add(int&k,int v,int x,int y){
		int o=New(Tr[0]);
		Tr[o].v=v;Tr[o].x=x;Tr[o].y=y;
		k=mg(k,o);	}}
using namespace Left_Tree;
struct SPFA{//SPFA, 这里要记录路径 
	void in(){tot=0;CL(fir);}void ins(x,y,z){}
	void work(int S,int n){//F[]求最短路从哪个点来，FF[]记最短路从哪条边来
}}A;
struct Kshort{
int tot,n,m,S,T,k,fir[N],va[M],la[M],ne[M];bool v[N];
struct P{
	int x,y,z;P(){}P(int x,int y,int z):x(x),y(y),z(z){}
	bool operator<(P a)const{return a.z<z;}};
priority_queue<P>Q;void in(){tot=0;CL(fir);}
void ins(x,y,z){}
void init(){//将图读入 
	int i,x,y,z;in();A.in();start();rd(n,m)
	fr(i,1,m)rd(x,y,z),A.ins(y,x,z),ins(x,y,z);
	rd(S,T,k);if(S==T)k++;//注意起点终点相同的情况 
	A.work(T,n);}//A是反向边 
void dfs(int x){
	if(v[x])return;v[x]=1;if(F[x])RT[x]=RT[F[x]];
	for(int i=fir[x],y;i;i=ne[i])if(y=la[i],A.d[y]!=inf&&FF[x]!=i)
		add(RT[x],A.d[y]-A.d[x]+va[i],x,y);
	for(int i=A.fir[x];i;i=A.ne[i])if(F[A.la[i]]==x)dfs(A.la[i]);} 
int work(){//返回答案, 没有返回-1 
	int i,x;dfs(T);
	if(!--k)return A.d[S]==inf?-1:A.d[S]; 
	P u,w;if(RT[S])Q.push(P(S,RT[S],A.d[S]+Tr[RT[S]].v));
	for(;k--;){
		if(Q.empty())return -1;u=Q.top();Q.pop();
		if(x=mg(Tr[u.y].l,Tr[u.y].r))
			Q.push(P(u.x,x,Tr[x].v-Tr[u.y].v+u.z));
		if(RT[x=Tr[u.y].y])Q.push(P(x,RT[x],u.z+Tr[RT[x]].v));}
	return u.z;}}G;
```



**我们需要再次提出这样的观察：**

**1、为什么转移不重不漏？**
**对于一个二叉堆，我们如何遍历它的所有情况？ 选父亲 -> 跳到新的节点，继续递归。不选父亲，遍历左右儿子。**

**这里的左右儿子包括非当前节点的，沿着 fa\[x] 向前跳产生的偏离边。**
**因此按在一开始的 dfs 中，需要继承父亲节点的左偏树。**

```cpp
				if(x=mg(Tr[u.y].l,Tr[u.y].r))
			Q.push(P(u.x,x,Tr[x].v-Tr[u.y].v+u.z));
```

**对应撤销父亲，选择左右节点，先 merge，然后放入堆。**

```cpp
		if(RT[x=Tr[u.y].y])Q.push(P(x,RT[x],u.z+Tr[RT[x]].v));
```

**对应选择父亲之后，跳转并再选择一条边。**

**一开始只把 S 放入 Q 中，因为只有 S 可以作为初始出发节点。**


**2、存在环的情况**

**如果存在负环，则不存在最短路。**
**如果存在正环，并不会产生影响。算法会把一个环视作是若干偏离边的组合。从逻辑上讲，一直走一个正环来刷步数也是可以的。**

**因此一个节点可能被多次访问。因此要用可持久化左偏树。每次合并的时候先复制原本的节点。**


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

- **堆继承**：若 $x$ 在 SPFA 上跑出来的树上有父节点 `F[x]`，首先继承父节点的左偏树 `RT[x] = RT[F[x]]`。
    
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





