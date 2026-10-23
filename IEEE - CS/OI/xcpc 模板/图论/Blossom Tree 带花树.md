


**带花树算法被用于解决全图最大匹配问题。传统的匈牙利算法只能解决二分图的情形。**


**带花树算法（Edmonds' Blossom Algorithm）核心理论**

- **奇环冲突（Blossom）**：在二分图匹配中，增广树的节点严格按偶数层（S 点 / 偶点）和奇数层（T 点 / 奇点）交替。但在一般图中存在**奇环**（即长度为 $2k+1$ 的环），会导致两个 S 点之间直接相连。
    
- **收缩与扩展（Blossom Contraction）**：带花树算法的核心思想是将检测到的奇环（称为“花” Blossom）收缩为一个超级 S 点（“花根” Root）。由于奇环内任意节点都可以通过环内内部匹配被完美覆盖，收缩后环内原本无法扩展的 T 点（奇点）会被重新激活转换为 S 点（偶点）加入 BFS 队列继续向外寻找增广路。

复杂度 O(V ^3)



```cpp
int mch[MAXN], pre[MAXN], fa[MAXN], col[MAXN];
int hscnt = 0, hs[MAXN]; queue<int> q;
int find(int x) {return fa[x]==x ? x : fa[x]=find(fa[x]);}
int lca(int x, int y) {
	for(++hscnt; x; y ? swap(x, y) : (void)0) {
		x = find(x);
		if(hs[x] == hscnt) return x;
		hs[x] = hscnt, x = pre[mch[x]]; } }
void blossom(int x, int y, int rt) {
	for(int z; find(x) != rt; y = z, x = pre[y]) {
		pre[x] = y, z = mch[x];
		if(col[z] == 1) q.push(z), col[z] = 0;
		if(find(x) == x) fa[x] = rt;
		if(find(z) == z) fa[z] = rt; } }
bool bfs(int st) {
	while(!q.empty()) q.pop();
	q.push(st), col[st] = 0;
	while(!q.empty()) {
		int x = q.front(); q.pop();
		for(auto v : e[x]) {
			if(col[v] == -1) {
				pre[v] = x, col[v] = 1;
				if(!mch[v]) {
					for(int y; v; swap(mch[y], v)) 
						mch[v] = y = pre[v];
					return true; }
				q.push(mch[v]); col[mch[v]] = 0;
			}else if(col[v] == 0 && find(x) != find(v)) {
				int f = lca(x, v); blossom(x, v, f); 
				blossom(v, x, f);} } }
	return false;}
int solve() {
	int ans = 0;
	for(int i=1;i<=n;i++) {
		for(int j=1;j<=n;j++) col[j] = -1, fa[j] = j;
		if(!mch[i] && bfs(i)) ans++;}
	return ans;}
```


我们首先需要声明一些重要的结论：
**1、碰撞之前，bfs 跑出来的是一棵树，并且每层严格 S  T 交替，其中 S 可能有多个孩子，但是 T 一定只有一个孩子。**
**2、 S 和 T 可以通过 mch 查询对方，但是只有 T 可以通过 pre\[] 查询自己的父亲。**
**只有在遇到奇环触发 `blossom()` 时**，算法为了能让增广路**绕着奇环的反方向**顺利回溯，才会在 `blossom()` 中强制给环上的 S 节点补写 `pre[S]`。

3、每一次如果成功匹配，就会出现找到一条形如 S - T - S .. - S - newT 的链，原本所有的 T - S 匹配，现在变成所有的 S - T 匹配，最后一个 S 和 new T 匹配

```cpp
for (int y; v; swap(mch[y], v)) 
    mch[v] = y = pre[v];
```

本质上就是在进行这个过程。

4、所有的属性修改（`mch`、`pre`、`col`）针对的都是原图中真实存在的具体节点。

5、一个点可以成为多个花环的花根。


**代码逐行精细剖析**

**数据结构与全局变量**

- `int mch[MAXN], pre[MAXN], fa[MAXN], col[MAXN];`：`mch` 保存每个点的当前匹配对象；`pre` 保存交替树上的前驱节点；`fa` 是并查集数组，负责维护收缩后的花环超点；`col` 记录染色状态（`-1` 未访问，`0` 表示 S点/偶点，`1` 表示 T点/奇点）。
    
- `int hscnt = 0, hs[MAXN]; queue<int> q;`：`hs` 与 `hscnt` 配合实现 $O(1)$ 清空标记的 LCA 时间戳；`q` 是 BFS 队列。
    
- `int find(int x) {return fa[x]==x ? x : fa[x]=find(fa[x]);}`：带路径压缩的并查集查找，返回节点 $x$ 所在的最外层超点代表。
    

**LCA 函数：寻找花根（奇环公共祖先）**

```cpp
int lca(int x, int y) {
	for(++hscnt; x; y ? swap(x, y) : (void)0) {
		x = find(x);
		if(hs[x] == hscnt) return x;
		hs[x] = hscnt, x = pre[mch[x]]; } }
```

- `++hscnt;`：时间戳自增 1，避免每次用 `memset` 清空 `hs` 数组，直接用新时间戳比对。
    
- `y ? swap(x, y) : (void)0`：在 $x$ 和 $y$ 之间**交替向上跳跃**。若 $y \neq 0$，则交换 $x, y$ 推进。
    
- `x = find(x);`：将当前点归一化为其所在的超级节点代表，防止重复跳跃已经缩掉的内部花环。
    
- `if(hs[x] == hscnt) return x;`：若在本次 LCA 查找中再次遇到了已被打标记的节点，说明 $x$ 与 $y$ 的路径在此汇合，该点即为花根。
    
- `hs[x] = hscnt, x = pre[mch[x]];`：标记 $x$ 已访问，并将 $x$ 沿着交替树向上跳两层（$x \to \text{mch}[x] \to \text{pre}[\text{mch}[x]]$，即从当前 S点跳过匹配的 T点，到达上一级 S点）。

**因为两个 S 得到父节点一定也是 S 节点，因此交替向上走，并把路径上的 S 节点全部打上时间戳。第一个重合的 S 一定是父亲。**




**blossom 函数：收缩奇环与激活 T点**

```cpp
void blossom(int x, int y, int rt) {
	for(int z; find(x) != rt; y = z, x = pre[y]) {
		pre[x] = y, z = mch[x];
		if(col[z] == 1) q.push(z), col[z] = 0;
		if(find(x) == x) fa[x] = rt;
		if(find(z) == z) fa[z] = rt; } }
```

- `for(...; find(x) != rt; y = z, x = pre[y])`：沿着奇环的一侧（从 $x$ 向上处理到花根 `rt`）循环推进。`y` 保存上一轮的节点，`x` 沿着 `pre[y]` 向上倒退。
    
- `pre[x] = y;`：**倒置前驱指针**。在环上重构双向交替路径，确保将来从环内部任何方向解包回溯时都能顺畅找到路。
    
- `z = mch[x];`：取出 $x$ 在环内的原配节点 $z$（$z$ 原本在树中是 T点，即 `col[z] == 1`）。
    
- `if(col[z] == 1) q.push(z), col[z] = 0;`：**变奇为偶（激活 T点）**。原为 T点的 $z$ 转换为 S点（`col[z] = 0`），并重新压入队列 `q`。这让 $z$ 获得了主动向外搜索增广路的机会！
    
- `if(find(x) == x) fa[x] = rt; if(find(z) == z) fa[z] = rt;`：将节点 $x$ 和 $z$ 所在的超点直接合并挂载到花根 `rt` 下。



**bfs 函数：增广路寻找与状态流转**

```cpp
bool bfs(int st) {
	while(!q.empty()) q.pop();
	q.push(st), col[st] = 0;
	while(!q.empty()) {
		int x = q.front(); q.pop();
		for(auto v : e[x]) {
			if(col[v] == -1) {
				pre[v] = x, col[v] = 1;
				if(!mch[v]) {
					for(int y; v; swap(mch[y], v)) 
						mch[v] = y = pre[v];
					return true; }
				q.push(mch[v]); col[mch[v]] = 0;
			}else if(col[v] == 0 && find(x) != find(v)) {
				int f = lca(x, v); blossom(x, v, f); 
				blossom(v, x, f);} } }
	return false;}
```

- `q.push(st), col[st] = 0;`：清空队列，将起点 `st` 压入队列并染为 S点（`col = 0`）。
    
- `if(col[v] == -1)` 分支（未访问节点）：
    
    - `pre[v] = x, col[v] = 1;`：记录 $v$ 的前驱为 $x$，并将 $v$ 染为 T点（`col = 1`）。
        
    - `if(!mch[v])`：若 $v$ 未匹配，说明找到增广路。
        
    - `for(int y; v; swap(mch[y], v)) mch[v] = y = pre[v];`：沿 `pre` 指针反转匹配边。`y = pre[v]` 取前驱，`mch[v] = y` 建立匹配，同时用 `swap(mch[y], v)` 保存旧匹配并推进指针，实现连续增广。
        
    - `q.push(mch[v]); col[mch[v]] = 0;`：若 $v$ 已匹配，将其匹配点 `mch[v]` 染为 S点并入队扩展。
        
- `else if(col[v] == 0 && find(x) != find(v))` 分支（奇环碰撞）：
    
    - 当 S点 $x$ 连向另一个超点代表不同的 S点 $v$ 时，触发奇环判定。
        
    - `int f = lca(x, v);`：计算花根 `f`。
        
    - `blossom(x, v, f); blossom(v, x, f);`：从 $x$ 和 $v$ 两侧双向收缩奇环。
































