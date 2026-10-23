

```cpp
vector <int> E[N];
vector <int> ml, mr, a, p;
void match (int nl, int nr) { // 1-based
	ml.assign(nl + 1, 0);
	mr.assign(nr + 1, 0); // nr
	while (true) {
		bool ok = 0;
		a.assign(nl + 1, 0);
		p.assign(nl + 1, 0); // nl
		static queue <int> q;
		for (int i = 1; i <= nl; i++)
			if (!ml[i]) a[i] = p[i] = i, q.push(i);
		while (!q.empty()) {
			int x = q.front(); q.pop();
			if (ml[a[x]]) continue;
			for (auto y : E[x]) {
				if (!mr[y]) {
					for (ok = 1; y; x = p[x])
						mr[y] = x, swap(ml[x], y);
					break;
				} else if (!p[mr[y]])
					q.push(y = mr[y]), p[y] = x, a[y] = a[x];
			} } // while (!q.empty())
		if (!ok) break; } }
array<vector<int>, 2> min_vertex_cover(int nl, int nr) { // Konig
 match(nl, nr); vector <int> l, r;
 for (int i = 1; i <= nl; i++) if (!a[i]) l.push_back(i);
 for (int i = 1; i <= nr; i++) if (a[mr[i]]) r.push_back(i);
 return {l, r}; }
vector<pair<int,int>> min_edge_cover(int nl, int nr) { // |V|-matching
 match(nl, nr); vector<pair<int,int>> es;
 vector<int> uL(nl+1), uR(nr+1);
 for (int i = 1; i <= nl; i++) if (ml[i])
  es.push_back({i, ml[i]}), uL[i] = uR[ml[i]] = 1;
 for (int i = 1; i <= nl; i++) if (!uL[i])
  for (int y : E[i]) { es.push_back({i, y}); uL[i] = uR[y] = 1; break; }
 for (int j = 1; j <= nr; j++) if (!uR[j])
  for (int i = 1; i <= nl && !uR[j]; i++)
   for (int y : E[i]) if (y == j) { es.push_back({i, j}); uR[j] = 1; break; }
 return es; }
```



这段代码实现了二分图的三大核心推导算法：**二分图最大匹配（Maximum Bipartite Matching）**、基于柯尼希定理（König's Theorem）的**二分图最小点覆盖（Minimum Vertex Cover）** 以及基于加莱恒等式（Gallai's Identity）的**二分图最小边覆盖（Minimum Edge Cover）**。

**大致流程**

1. **多源 BFS 快速匹配（`match`）**：采用了 skip2004 提出的极简高效二分图匹配算法。它将所有未匹配左部点同时入队，构建 BFS 交替树森林，并在找到增广路时立即沿树链反转匹配。
    
2. **构建最小点覆盖（`min_vertex_cover`）**：在最大匹配结束后，利用最后一轮 BFS 留下的交替树访问标记 `a`，根据柯尼希定理构造点集：选出未被交替树访问到的左部点与被交替树访问到的右部点。
    
3. **构建最小边覆盖（`min_edge_cover`）**：优先将最大匹配的匹配边加入边覆盖集，随后遍历未被覆盖的孤立点，贪心补充任意邻接边使其满足全图覆盖。
    

**实现方式**

- **交替树根指针 `a[x]`**：在 BFS 队列中解决多个树枝竞争同一条增广路的问题（若根已被匹配，则直接丢弃该分支）。
    
- **`swap(ml[x], y)` 链式翻转**：利用回溯指针 `p[x]` 与 `swap` 操作写出极简的增广路匹配状态更新。


### **逐行解析**

```cpp
vector <int> E[N];
vector <int> ml, mr, a, p;
void match (int nl, int nr) { // 1-based
	ml.assign(nl + 1, 0);
	mr.assign(nr + 1, 0); // nr
	while (true) {
		bool ok = 0;
		a.assign(nl + 1, 0);
		p.assign(nl + 1, 0); // nl
		static queue <int> q;
		for (int i = 1; i <= nl; i++)
			if (!ml[i]) a[i] = p[i] = i, q.push(i);
```

**【匹配初始化与多源交替树森林构建】**

- **图结构与匹配映射**：`E[N]` 为左部点到右部点的邻接表；`ml[x]` 记录左部点 $x$ 匹配的右部点，`mr[y]` 记录右部点 $y$ 匹配的左部点。
    
- **重置与轮次判定**：每轮大循环前将交替树根指针 `a` 与父节点指针 `p` 清零。
    
- **多源 BFS 入队**：扫描所有未匹配的左部点 `!ml[i]`，将它们作为交替树的根节点（`a[i] = p[i] = i`）压入 BFS 队列 `q` 中，同时启动多路增广寻找。


```cpp
		while (!q.empty()) {
			int x = q.front(); q.pop();
			if (ml[a[x]]) continue;
			for (auto y : E[x]) {
				if (!mr[y]) {
					for (ok = 1; y; x = p[x])
						mr[y] = x, swap(ml[x], y);
					break;
				} else if (!p[mr[y]])
					q.push(y = mr[y]), p[y] = x, a[y] = a[x];
			} } // while (!q.empty())
		if (!ok) break; } }
```

**【BFS 增广与冲突懒惰剪枝】**

- **竞争根失效检查（懒惰剪枝）**：取出队首左部点 $x$，若其交替树的起点根节点 `a[x]` 在本轮早些时候已经被其他分支匹配掉了（`ml[a[x]] != 0`），说明当前交替树失效，直接 `continue` 跳过。
    
- **找到未匹配右部点（成功增广）**：若邻居 $y$ 未匹配（`!mr[y]`），找到增广路！标记 `ok = 1`，沿着 `p` 指针回溯：执行 `mr[y] = x` 并通过 `swap(ml[x], y)` 将旧匹配压入 `y` 传给下一层，一步完成全链反转，最后 `break` 结束当前点的扩展。
    
- **扩展已匹配右部点（树枝延伸）**：若 $y$ 已匹配且其对应的左部点 `mr[y]` 在本轮未被访问（`!p[mr[y]]`），则将 `mr[y]` 压入队列，继承父亲 `p[y] = x` 与根节点标记 `a[y] = a[x]`。
    
- **轮次终止判定**：若整轮 BFS 无法找到任何一条可增广路径（`!ok`），说明已达到最大匹配，退出循环。


```cpp
array<vector<int>, 2> min_vertex_cover(int nl, int nr) { // Konig
 match(nl, nr); vector <int> l, r;
 for (int i = 1; i <= nl; i++) if (!a[i]) l.push_back(i);
 for (int i = 1; i <= nr; i++) if (a[mr[i]]) r.push_back(i);
 return {l, r}; }
```

**【柯尼希定理与最小点覆盖构造】**

- **柯尼希定理（König's Theorem）**：二分图中，最小点覆盖数等于最大匹配数（$\vert{}VC\vert{} = \vert{}Matching\vert{}$）。
    
- **构造集合划分**：设最后一轮 BFS 最终能访问到的交替树点集为 $Z$。最小点覆盖的点选自：**左部不属于 $Z$ 的点**（`L \ Z`）与 **右部属于 $Z$ 的点**（`R ∩ Z`）。
    
- **提取覆盖点**：
    
    - 左部点 `!a[i]` 未被交替树访问，选入左部覆盖集 `l`。
        
    - 右部点 $i$ 若已匹配且其匹配的左部点被交替树访问过（`a[mr[i]] != 0`），选入右部覆盖集 `r`。

```cpp
vector<pair<int,int>> min_edge_cover(int nl, int nr) { // |V|-matching
 match(nl, nr); vector<pair<int,int>> es;
 vector<int> uL(nl+1), uR(nr+1);
 for (int i = 1; i <= nl; i++) if (ml[i])
  es.push_back({i, ml[i]}), uL[i] = uR[ml[i]] = 1;
 for (int i = 1; i <= nl; i++) if (!uL[i])
  for (int y : E[i]) { es.push_back({i, y}); uL[i] = uR[y] = 1; break; }
 for (int j = 1; j <= nr; j++) if (!uR[j])
  for (int i = 1; i <= nl && !uR[j]; i++)
   for (int y : E[i]) if (y == j) { es.push_back({i, j}); uR[j] = 1; break; }
 return es; }
```

**【加莱恒等式与最小边覆盖构造】**

- **加莱恒等式（Gallai's Identity）**：在无孤立点的图上，最大匹配数与最小边覆盖数满足 $\vert{}Matching\vert{} + \vert{}EC\vert{} = \vert{}V\vert{}$。
    
- **优先选取匹配边**：将最大匹配结果中的所有匹配边 `(i, ml[i])` 全部加入边覆盖集 `es`，并标记两端点被覆盖（`uL[i] = uR[ml[i]] = 1`）。
    
- **贪心补全左部未覆盖点**：遍历未被覆盖的左部点 `!uL[i]`，从邻接表 `E[i]` 中任意挑一条边加入 `es`，将其覆盖。
    
- **贪心补全右部未覆盖点**：遍历未被覆盖的右部点 `!uR[j]`，搜索原图并挑一条与其相连的边加入 `es`。最终构成的 `es` 即为全图的最小边覆盖集。












