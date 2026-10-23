




McQDyn（Max Clique Dynamic）算法是一种求解 **NP-Hard 最大团问题** 的高效分枝限界（Branch-and-Bound）精确算法。

其总体思路可以概括为：**在 DFS 回溯搜索的框架下，利用“图着色”提供极度紧致的上界进行剪枝，并结合“自适应重排序”动态优化搜索树的生长路径。**

### **核心搜索流程**

算法本质上是在遍历一棵由候选节点构成的搜索树：

1. **维护两个核心集合**：当前已经选定的团 $Q$，以及当前能够与 $Q$ 中所有节点相连的候选节点集 $R$。
    
2. **邻域收缩（分支扩展）**：从 $R$ 中挑选一个节点 $v$ 加入 $Q$，随后将候选集 $R$ 严格收缩为 $v$ 的邻居节点集 $R' = R \cap N(v)$，进入下一层递归。
    
3. **上界评估与截断（限界剪枝）**：在展开 $R'$ 前，对 $R'$ 中的节点进行**贪心着色**。染色值即为该节点未来能提供的最大增量上限。一旦发现 `当前团大小 + 剩余最大色号 <= 历史最大团大小`，说明该分支绝对不可能打破纪录，**直接截断剪枝**。
    
4. **回溯刷新**：当到达叶子节点（$R'$ 为空）且发现 $\vert{}Q\vert{} > \vert{}Q_{\text{MAX}}\vert{}$ 时，更新全局最大团记录 $Q_{\text{MAX}}$，随后弹出 $v$ 进行回溯。
    

### **三大核心支撑理论**

**1. 为什么用“图着色”做剪枝？（着色上界）**

- **图论定理**：同一种颜色的所有节点之间绝对没有连边（构成独立集）。而在一个“团”里面，任意两点必须全部有连边。
    
- **推论**：**一个团中，最多只能包含来自同一个颜色类中的 1 个节点**。
    
- 因此，如果候选集 $R$ 被染成了 $k$ 种颜色，那么 $R$ 中最多只能选出 $k$ 个节点加入团中。这为搜索树提供了一个比“节点度数”精确得多的代数上界。
    

**2. 为什么叫“Dynamic（动态）”？（自适应重排序）**

- **传统剪枝痛点**：在搜索树顶部按节点度数（Degree）排序效率很高；但随着递归深入，原图的度数信息在局部诱导子图中会逐渐失效，导致搜索树异常膨胀。
    
- **McQDyn 的创新**：通过 `StepCount` 实时监控当前深度的搜索开销。一旦检测到分支效率低下（陷入无效搜索），便**动态重新计算当前诱导子图的节点度数并重新排序**，强制搜索树优先走分支最少的高效路径。
    

**3. 尾部高效回溯**

- 算法始终从候选集 $R$ 的末尾（`R.back()`）提取节点，结合 `pop_back()` 压栈弹出。这种对内存连续数组的尾部操作完全避开了内存分配与指针跳转，将回溯法的常数开销压到了极致。


```cpp
// DN超级快最大团, 建议 n <= 150
typedef bool BB[N]; struct Maxclique {
const BB *e; int pk, level; const float Tlimit;
struct Vertex { int i, d; Vertex(int i) : i(i), d(0) {}};
typedef vector<Vertex> Vertices; Vertices V;
typedef vector<int> ColorClass; ColorClass QMAX, Q;
vector<ColorClass> C;
static bool desc_degree(const Vertex &vi,const Vertex &vj)
{ return vi.d > vj.d; }
void init_colors(Vertices &v) {
	const int max_degree = v[0].d;
	for (int i = 0; i < (int)v.size(); i++)
		v[i].d = min(i, max_degree) + 1; }
void set_degrees(Vertices &v) {
	for (int i = 0, j; i < (int)v.size(); i++)
		for (v[i].d = j = 0; j < (int)v.size(); j++)
			v[i].d += e[v[i].i][v[j].i]; }
struct StepCount{ int i1, i2; StepCount(): i1(0),i2(0){}};
vector<StepCount> S;
bool cut1(const int pi, const ColorClass &A) {
	for (int i = 0; i < (int)A.size(); i++)
		if (e[pi][A[i]]) return true; return false; }
void cut2(const Vertices &A, Vertices & B) {
	for (int i = 0; i < (int)A.size() - 1; i++)
		if (e[A.back().i][A[i].i]) B.push_back(A[i].i); }
void color_sort(Vertices & R) { int j=0, maxno=1;
	int min_k=max((int)QMAX.size()-(int)Q.size()+1,1);
	C[1].clear(), C[2].clear();
	for (int i = 0; i < (int)R.size(); i++) {
		int pi = R[i].i, k = 1; while (cut1(pi, C[k])) k++;
		if (k > maxno) maxno = k, C[maxno + 1].clear();
		C[k].push_back(pi); if (k < min_k) R[j++].i = pi; }
	if (j > 0) R[j - 1].d = 0;
	for (int k = min_k; k <= maxno; k++)
		for (int i = 0; i < (int)C[k].size(); i++)
			R[j].i = C[k][i], R[j++].d = k; }
void expand_dyn(Vertices &R) {
	S[level].i1 = S[level].i1 + S[level-1].i1 - S[level].i2;
	S[level].i2 = S[level - 1].i1;
	while ((int)R.size()) {
		if ((int)Q.size() + R.back().d > (int)QMAX.size()) {
			Q.push_back(R.back().i); Vertices Rp; cut2(R, Rp);
			if ((int)Rp.size()) {
				if((float)S[level].i1/++pk<Tlimit)degree_sort(Rp);
				color_sort(Rp); S[level].i1++, level++;
				expand_dyn(Rp); level--;
			} else if ((int)Q.size() > (int)QMAX.size()) QMAX=Q;
			Q.pop_back(); } else return; R.pop_back(); }}
void mcqdyn(int *maxclique, int &sz) {
	set_degrees(V); sort(V.begin(), V.end(), desc_degree);
	init_colors(V);
	for (int i=0; i<(int)V.size()+1; i++) S[i].i1=S[i].i2=0;
	expand_dyn(V); sz = (int)QMAX.size();
 for(int i=0;i<(int)QMAX.size();i++)maxclique[i]=QMAX[i];}
void degree_sort(Vertices & R) {
	set_degrees(R); sort(R.begin(), R.end(), desc_degree); }
Maxclique(const BB *conn,const int sz,const float tt=.025)
	: pk(0), level(1), Tlimit(tt){
	for(int i = 0; i < sz; i++) V.push_back(Vertex(i));
	e = conn, C.resize(sz + 1), S.resize(sz + 1); }};
BB e[N]; int ans, sol[N]; for (...) e[x][y]=e[y][x]=true;
Maxclique mc(e, n); mc.mcqdyn(sol, ans); // 全部0下标
for (int i = 0; i < ans; ++i) cout << sol[i] << endl;
```



**建图与索引约定**

- **全局邻接矩阵**：直接使用全局数组 `BB e[N]`（本质是 `bool e[N][N]`）来表示图。
    
- **0-indexed 下标**：节点编号严格要求从 `0` 到 `n - 1`。
    
- **双向建边**：无向图加边时必须同时设置 `e[u][v] = e[v][u] = true`。

**核心调用步骤**

1. **准备接收容器**：声明 `int ans;` 接收最大团的大小，声明 `int sol[N];` 数组接收最大团中的具体节点编号。
    
2. **初始化求解器**：传入邻接矩阵 `e` 和节点总数 `n` 构造对象：`Maxclique mc(e, n);`。
    
3. **启动计算**：执行 `mc.mcqdyn(sol, ans);`。计算完成后，`ans` 即为最大团大小，`sol[0 ... ans-1]` 即为最大团包含的点。




**详细解析日后再补充，个人感觉过于科技。**




















