



这段代码同样是求解**带边权修改的离线动态最小生成树（Dynamic MST）**。相比第一份模板，这份代码将 **CDQ 分治** 与 **可撤销并查集（Undoable DSU）** 结合，省去了繁琐的节点重映射与显式缩点建图，实现更为精炼高效。

**代码作用与应用场景**

- **作用**：离线处理 $Q$ 次边权修改，并在每次修改后求出全图的 MST 权值和。
    
- **复杂度**：
    
    - **时间复杂度**：$O(Q \log^2 Q + M \log M)$（按大小合并的并查集单次操作为 $O(\log N)$，分治递归深度为 $O(\log Q)$）。
        
    - **空间复杂度**：$O(M + Q \log Q)$。
        

**背后的图论原理**

利用分治将时间区间 $[l, r]$ 拆分，区间内边集分为 **`mod`（变动边）** 和 **`notmod`（稳定边）**：

- **Reduction（删边）**：假定 `mod` 边全部失效/不存在，对 `notmod` 跑 Kruskal。若某条 `notmod` 边连此时都无法入选，说明它在 `notmod` 内部就构成了更大权值的环；后续无论加入什么 `mod` 边，它都绝不可能进入 MST，可直接剔除。
    
- **Contraction（缩点/必选边）**：假定 `mod` 边权全部极小（优先全部连上），在此基础上对 `notmod` 跑 Kruskal。此时依然能连通新连通块的 `notmod` 边，说明无论 `mod` 边的权值怎么变，它们都**必定存在于 MST 中**。直接将其权值计入答案，并利用可撤销并查集在当前递归子树中永久合并。


```cpp
struct Edge { int u, v, w; } edges[MAXN];
int vis[MAXN], stamp = 0; // 因为不好清空，用时间戳标记
struct Modify { int i, new_w; } op[MAXN]; // 只有修改边权
int ufs[MAXN], ufs_size[MAXN]; // 因为要撤销，不方便存 rank
void ufs_init(int n) { for (int i = 1; i <= n; i++) {
		ufs[i] = i; ufs_size[i] = 1; } }
int findufs(int x) { while (ufs[x] != x) x = ufs[x]; return x; }
void undo(const vector<int>& stk) {
	for (int i = (int)stk.size() - 1; ~i; i--) {
		int x = stk[i]; ufs_size[ufs[x]] -= ufs_size[x];
		ufs[x] = x; } }
bool link(int u, int v, vector<int>& stk) {
	int x = findufs(u), y = findufs(v);
	if (x != y) { if (ufs_size[x] > ufs_size[y]) swap(x, y);
		ufs[x] = y; ufs_size[y] += ufs_size[x];
		stk.push_back(x); return true; }
	return false; }
// 返回 { unused, used }. 传进来的 e 必须是有序的.
pair<vector<int>, vector<int>>
kruskal(const vector<int>& e, const vector<int>& must) {
	vector<int> stk, used[2];
	for (int i : must) link(edges[i].u, edges[i].v, stk);
	for (int i : e)
		used[link(edges[i].u, edges[i].v, stk)].push_back(i);
	undo(stk); return {used[0], used[1]}; }
LL ans[MAXN];
void solve(int l, int r, vector<int> e, LL sum) {
	if (l == r) { edges[op[l].i].w = op[l].new_w;
		sort(e.begin(), e.end(), [] (int i, int j) {
			return edges[i].w < edges[j].w; });
		for (int i : kruskal(e, {}).second) sum += edges[i].w;
		ans[l] = sum; return; } // 默认一定连通, 否则要判一下.
	sort(e.begin(), e.end(), [] (int i, int j) {
		return edges[i].w < edges[j].w; });
	stamp++; vector<int> mod; // 区间内被修改过的边
	for (int t = l; t <= r; t++) if (vis[op[t].i] < stamp) {
			vis[op[t].i] = stamp; mod.push_back(op[t].i); }
	vector<int> notmod; for (int i : e) // 没有被修改过的边
		if (vis[i] < stamp) notmod.push_back(i);
	notmod = get<1>(kruskal(notmod, {})); // Reduction
	auto [notsure, must] = kruskal(notmod, mod);//Contraction
	vector<int> stk;
	for (int i : must) {
		assert(link(edges[i].u, edges[i].v, stk));
		sum += edges[i].w; }
	for (int i : mod) notsure.push_back(i);
	int mid = (l + r) / 2; solve(l, mid, notsure, sum);
	solve(mid + 1, r, notsure, sum); undo(stk); }

```



**逐行代码深度解析**

**1. 可撤销并查集（Undoable DSU）**

```cpp
void ufs_init(int n) { ... }
int findufs(int x) { while (ufs[x] != x) x = ufs[x]; return x; } // 不能使用路径压缩！
void undo(const vector<int>& stk) {
    for (int i = (int)stk.size() - 1; ~i; i--) {
        int x = stk[i]; 
        ufs_size[ufs[x]] -= ufs_size[x];
        ufs[x] = x; 
    } 
}
bool link(int u, int v, vector<int>& stk) {
    int x = findufs(u), y = findufs(v);
    if (x != y) { 
        if (ufs_size[x] > ufs_size[y]) swap(x, y); // 按大小合并（启发式合并）
        ufs[x] = y; ufs_size[y] += ufs_size[x];
        stk.push_back(x); return true; 
    }
    return false; 
}
```

- **核心注意点**：为了能够通过 `undo()` 回溯撤销合并状态，**绝不能使用路径压缩**，必须严格使用按大小合并（`ufs_size`），保证单次查找与合并复杂度为 $O(\log N)$。`stk` 记录了被改变父节点的子树根，按栈的顺序逆序还原即可。
    

**2. 状态无害化测试函数 `kruskal`**

```cpp
// 返回 { unused, used }. 传进来的 e 必须是有序的.
pair<vector<int>, vector<int>> kruskal(const vector<int>& e, const vector<int>& must) {
    vector<int> stk, used[2];
    for (int i : must) link(edges[i].u, edges[i].v, stk); // 先强制连上 must 边
    for (int i : e)
        used[link(edges[i].u, edges[i].v, stk)].push_back(i); // 测试 e 边的连通性
    undo(stk); return {used[0], used[1]}; 
}
```

- 该函数用于**临时测试**边的连通性，末尾的 `undo(stk)` 会把本次测试对并查集产生的所有影响全部撤销，不破坏外部环境。
    
- `used[0]` 存放未选中的边，`used[1]` 存放成功的选边。
    

**3. 分治核心逻辑 `solve`**

在分治递归树的中间节点，$[l, r]$ 区间内的变动边 `mod` 的权值可能正在发生多次改变。**算法根本不需要知道 `mod` 边的具体权值是多少**，而是直接采用两种极端的“假设”来筛选 `notmod` 边：

- **Reduction 阶段（假定 `mod` 边权值为 $+\infty$）**：
    
    - 直接把 `mod` 边当成不存在。如果一条 `notmod` 边连此时都选不上，说明它仅凭自身 `notmod` 内部就形成了更大权值的环。无论 `mod` 的权值后续怎么改，这条 `notmod` 边都绝对没机会入选，直接剔除。
        
- **Contraction 阶段（假定 `mod` 边权值为 $-\infty$）**：
    
    - 在 `kruskal(notmod, mod)` 中，把 `mod` 边作为 `must` 参数传入，即**强制先把 `mod` 边全部连上**。如果此时某些 `notmod` 边依然被选中了，说明无论 `mod` 边的权值怎么变（哪怕变小到极端），这些 `notmod` 边都依然是构建连通性不可或缺的。因此它们是**绝对必选边**。

当 DFS 递归到达叶子节点 $l == r$ 时，对应着**时间轴上的第 $l$ 次修改**：

```cpp
if (l == r) { 
    edges[op[l].i].w = op[l].new_w; // 1. 在此时刻正式修改全局边权
    sort(e.begin(), e.end(), ...);  // 2. 对当前剩余的候选边重新按新权值排序
    for (int i : kruskal(e, {}).second) sum += edges[i].w; // 3. 计算此时刻的最终 MST
    ans[l] = sum; return; 
}
```

- **时间顺序自然保证**：
    
    因为 DFS 遵循**先递归左子树 $[l, mid]$，再递归右子树 $[mid + 1, r]$** 的顺序，这恰好对应了修改发生的**时间先后顺序**。
    
- **物理修改永久生效**： 在到达叶子节点 $l$ 并执行 `edges[op[l].i].w = op[l].new_w` 后，全局 `edges` 数组中的边权就被更新为了最新的值。后续递归到右子树（即后面的时间点）时，所看到的边权就已经包含了第 $l$ 次修改的结果。

通过“非叶节点用结构推理规避权值，叶节点顺应时间线更新全局数组”的协作，代码用极少的逻辑处理了复杂的动态权值修改。


```cpp
void solve(int l, int r, vector<int> e, LL sum) {
    if (l == r) { // 递归到单点修改时刻
        edges[op[l].i].w = op[l].new_w; // 执行修改
        sort(e.begin(), e.end(), ...);
        for (int i : kruskal(e, {}).second) sum += edges[i].w; // 跑最后一次 Kruskal 补全
        ans[l] = sum; return; 
    }
    
    sort(e.begin(), e.end(), ...);
    stamp++; vector<int> mod, notmod; // O(1) 清空标记：利用时间戳 stamp 区分 mod 与 notmod
    for (int t = l; t <= r; t++) 
        if (vis[op[t].i] < stamp) { vis[op[t].i] = stamp; mod.push_back(op[t].i); }
    for (int i : e) 
        if (vis[i] < stamp) notmod.push_back(i);

    // 1. Reduction（删边）：剔除即使没有 mod 边也无法入选的无用 notmod 边
    notmod = get<1>(kruskal(notmod, {})); 

    // 2. Contraction（缩点）：优先连入 mod 边，寻找绝对必选的 notmod 边（即 must）
    auto [notsure, must] = kruskal(notmod, mod);

    // 3. 永久生效与向下递归
    vector<int> stk;
    for (int i : must) {
        assert(link(edges[i].u, edges[i].v, stk)); // 将必选边真正合并进全局并查集
        sum += edges[i].w;                          // 累加边权到基准值 sum
    }
    for (int i : mod) notsure.push_back(i); // 将 mod 边与不确定的 notmod 边合并传给下一层

    int mid = (l + r) / 2; 
    solve(l, mid, notsure, sum);
    solve(mid + 1, r, notsure, sum);

    undo(stk); // 子树递归结束，一键撤销本层合并的 must 边，恢复环境
}
```





















