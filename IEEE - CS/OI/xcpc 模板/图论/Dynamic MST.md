

这段代码实现的是基于线段树分治（CDQ分治）与收缩/删边优化（Contraction & Reduction）的动态最小生成树（Dynamic MST）模板。  

```cpp
int n, m, q; // $ O((m+q) \log q) $
struct EdgeInfo {
int u, v, w, l, r; EdgeInfo(int u,int v,int w,int l,int r) : 
	u(u),v(v),w(w),l(l),r(r){} EdgeInfo() {} };
long long ans[N]; int find(int f[], int u) {
	return f[u] == u ? u : f[u] = find(f, f[u]); }
bool join(int f[], int u, int v){ u=find(f,u), v=find(f, v);
	if (u == v) return false; return f[u] = v, true; }
void dfs(int l, int r, int n, const vector<EdgeInfo> &list, long long base) {
	if (list.empty())
		{ for (int i=l; i<=r; i++) ans[i]=base; return ; }
	static vector<EdgeInfo> all,part;all.clear();part.clear();
	for (auto &e : list) if (e.l <= l && r <= e.r) {
			all.push_back(e);
		} else if (l <= e.r && e.l <= r) {part.push_back(e);}
	static int f[N], color[N], id[N]; // Contraction
	for (int i = 0; i < n; i++) f[i] = color[i] = i;
	for (auto &e : part) join(f, e.u, e.v);
	for (auto &e : all) if (join(f, e.u, e.v)) {
		join(color, e.u, e.v); base += e.w; }
	if (l == r) { ans[l] = base; return ; }
	for (int i = 0; i < n; i++) id[i] = -1;
	int tot = 0; for (int u = 0; u < n; u++) {
		int v = find(color, u); if (id[v] == -1) id[v] = tot++;
		id[u] = id[v]; } int m = 0; // Reduction
	for (int i = 0; i < tot; i++) f[i] = i;
	for (auto &e : part) { e.u = id[find(color, e.u)];
		e.v = id[find(color, e.v)]; }
	for (auto &e : all) {
		e.u = id[find(color, e.u)], e.v = id[find(color, e.v)];
		if (e.u == e.v) continue; assert(e.u<tot && e.v<tot);
		if (join(f, e.u, e.v)) all[m++] = e; }
	all.resize(m); vector<EdgeInfo> new_list;
	for (int i=0, j=0; i < part.size() || j < all.size(); ) {
		if(i<part.size()&&(j==all.size()||all[j].w>part[i].w)){
			new_list.push_back(part[i++]);
		} else { new_list.push_back(all[j++]); } }
	int mid = (l + r) / 2; dfs(l, mid, tot, new_list, base);
	dfs(mid + 1, r, tot, new_list, base); }
int main() { scanf("%d %d %d", &n, &m, &q);
	vector<pair<int, int> > memo; static int u[N], v[N], w[N];
	for (int i = 0; i < m; i++) {
		scanf("%d %d %d", &u[i], &v[i], &w[i]);
		--u[i], --v[i]; memo.push_back({0, w[i]}); }
	vector<EdgeInfo> info; // 把第 k 条边权值改为 d
	for (int i = 0; i < q; i++) {
		int k, d; scanf("%d %d", &k, &d); --k;
		if (memo[k].first < i) {
			info.push_back({u[k], v[k], memo[k].second, memo[k].first, i - 1});
		} memo[k] = {i, d}; }
	for (int i = 0; i < m; i++) {
		info.push_back({u[i], v[i], memo[i].second, memo[i].first, q - 1}); }
	sort(info.begin(), info.end(), [&](const EdgeInfo &a, const EdgeInfo &b) { return a.w < b.w; });
	dfs(0, q - 1, n, info, 0);
	for (int i = 0; i < q; i++) printf("%lld\n", ans[i]); }
```



**代码作用与应用场景**

- **作用**：解决带边权修改的离线动态图最小生成树问题。给定一张包含 $n$ 个点、$m$ 条边的图，经过 $q$ 次修改（改变某条边的权值），在每次修改后求出当前全图的最小生成树边权和。
- **时空复杂度**：
    - **时间复杂度**：$O((m + q \log q) \alpha(n))$。利用线段树分治结合 Contraction（缩点）和 Reduction（删边），保证递归到深层时图的点数和边数均降至 $O(r - l)$ 级别。
    - **空间复杂度**：$O((m + q) \log q)$。

**核心图论原理**

针对时间区间 $[l, r]$，可以将所有边按生命周期划分为两类：

1. **`all` 边（稳定边）**：覆盖整个 $[l, r]$ 区间且权值保持不变的边。
2. **`part` 边（变动边）**：在 $[l, r]$ 内部发生了权值修改或失效，仅在区间内部分时间段存在的边。

在递归处理 $[l, r]$ 时，通过以下两个核心操作实现图规模的极大压缩：

- **Contraction（缩点 / 必选边识别）**：
    
    - **逻辑**：假设所有 `part` 边全选（即连通性最强的情况），若此时某条 `all` 边仍被 Kruskal 算法选中，说明在 $[l, r]$ 的**任何时刻**，无论 `part` 边如何变化，这条 `all` 边都**必定存在于 MST 中**。
        
    - **处理**：将这些必选边的边权直接累加进 `base`，并用并查集将它们连接的点**缩为一个新点**。

- **Reduction（删边 / 无用边剔除）**：
    
    - **逻辑**：假设所有 `part` 边全不选（即连通性最弱的情况），在缩点后的新图上对 `all` 边运行 Kruskal 算法。如果某条 `all` 边因为与更小的 `all` 边形成环而被丢弃，说明在 $[l, r]$ 的**任何时刻**，它都**不可能进入 MST**。
        
    - **处理**：直接从边集中永久剔除这些无用边。


**代码深度解析**


**1. 基础结构定义与并查集**

```cpp
struct EdgeInfo {
    int u, v, w, l, r; // 无向边(u, v)在时间区间 [l, r] 内的权值为 w
    ...
};
int find(int f[], int u) { return f[u] == u ? u : f[u] = find(f, f[u]); }
bool join(int f[], int u, int v) {
    u = find(f, u), v = find(f, v);
    if (u == v) return false;
    return f[u] = v, true; // 成功合并返回 true
}
```

`EdgeInfo` 将离线修改转化为带时间生命周期的边。并查集用于维护连通性，`join` 带有路径压缩，并在合并成功时返回 `true`。

  

**2. 分治主体与边集分类 (`dfs` 前半段)**

```cpp
if (list.empty()) {
    for (int i = l; i <= r; i++) ans[i] = base; // 边界情况：当前无可用边
    return;
}
```

_注：代码中的 `ans[l] = base` 属于原模板的写法笔误，语义上应为 `ans[i] = base`。_

```cpp
static vector<EdgeInfo> all, part;
all.clear(); part.clear();
for (auto &e : list) 
    if (e.l <= l && r <= e.r) { all.push_back(e); }     // 完全覆盖 [l, r]，为稳定边
    else if (l <= e.r && e.l <= r) { part.push_back(e); } // 部分覆盖 [l, r]，为变动边
```

**3. Contraction 阶段（必定选中的边缩点）**

```cpp
static int f[N], color[N], id[N]; 
for (int i = 0; i < n; i++) f[i] = color[i] = i;

for (auto &e : part) join(f, e.u, e.v); // 假想 part 边全部连通
for (auto &e : all) 
    if (join(f, e.u, e.v)) {            // 即使 part 全连通，依然不得不选的 all 边
        join(color, e.u, e.v);          // 用 color 记录缩点关系
        base += e.w;                    // 必选边边权直接计入答案
    }
```

**4. 节点重映射与 Reduction 阶段（无用边剔除）**

  
```cpp
if (l == r) { ans[l] = base; return; } // 递归到叶子节点，得到最终 MST 权值和

// 重新映射节点编号（缩点后的新图，节点数缩小为 tot）
for (int i = 0; i < n; i++) id[i] = -1;
int tot = 0; 
for (int u = 0; u < n; u++) {
    int v = find(color, u); 
    if (id[v] == -1) id[v] = tot++;
    id[u] = id[v]; 
}

// 删边过程：在新图上过滤全无用边
int m = 0;
for (int i = 0; i < tot; i++) f[i] = i;
for (auto &e : part) { 
    e.u = id[find(color, e.u)]; e.v = id[find(color, e.v)]; 
}
for (auto &e : all) {
    e.u = id[find(color, e.u)], e.v = id[find(color, e.v)];
    if (e.u == e.v) continue; // 两端点已缩为一个点，跳过
    if (join(f, e.u, e.v)) all[m++] = e; // 仅保留在 all 内部不形成环的有效边
}
all.resize(m);
```

**5. 归并排序与向下递归**

```cpp
// 将筛选后的 all 边与 part 边重新按权值 w 双指针归并合并（保持单调递增）
vector<EdgeInfo> new_list;
for (int i = 0, j = 0; i < part.size() || j < all.size(); ) {
    if (i < part.size() && (j == all.size() || all[j].w > part[i].w)) {
        new_list.push_back(part[i++]);
    } else { 
        new_list.push_back(all[j++]); 
    } 
}

int mid = (l + r) / 2;
dfs(l, mid, tot, new_list, base);       // 递归左半区间，传入缩小后的 tot
dfs(mid + 1, r, tot, new_list, base);   // 递归右半区间
```

**6. 主函数逻辑 (`main`)**

```cpp
// 离线处理：将单点修改转换为带 [l, r] 生命周期的 EdgeInfo
for (int i = 0; i < q; i++) {
    int k, d; scanf("%d %d", &k, &d); --k;
    if (memo[k].first < i) {
        // 第 k 条边在上一次修改到本次修改前，权值为 memo[k].second
        info.push_back({u[k], v[k], memo[k].second, memo[k].first, i - 1});
    } 
    memo[k] = {i, d}; 
}
// 补全所有边最后一段生命周期 [last_change, q - 1]
for (int i = 0; i < m; i++) {
    info.push_back({u[i], v[i], memo[i].second, memo[i].first, q - 1}); 
}

// 初始按权值从大到小（或从小到大）排序，此处为从小到大排序
sort(info.begin(), info.end(), [&](const EdgeInfo &a, const EdgeInfo &b) { return a.w < b.w; });

dfs(0, q - 1, n, info, 0); // 从时间 0 到 q-1 开始分治
```
