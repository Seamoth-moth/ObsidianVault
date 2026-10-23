

这段代码实现的是**基于 Dijkstra 算法与节点势能（Potential）优化的最小费用最大流（MCMF）算法**，在算法竞赛中常被称为 **Primal-Dual（原始对偶）算法**。

但是寻找增广路的部分，采用的是暴力的 Edmonds-Karp 算法。一次只找一条增广路。

```cpp
pii solve() {
	LL res = 0, flow = 0; 
	for (int i = S; i <= T; i++) h[i] = 0;
	while (true) {// first time may SPFA
		priority_queue <pii, vector<pii>, greater<pii>> q;
		for (int i = S; i <= T; i++) dis[i] = INF;
		dis[S] = 0; q.push(pii(0, S));
		while (!q.empty()) {
			pii now = q.top(); q.pop(); int x = now.second;
			if (dis[x] < now.first) continue;
			for (int o = head[x]; o; o = e[o].nxt) {
				if (e[o].f > 0 && dis[e[o].v] > dis[x] + e[o].w + h[x] - h[e[o].v]) {
					 dis[e[o].v] = dis[x] + e[o].w + h[x] - h[e[o].v];
					 prevv[e[o].v] = x; pree[e[o].v] = o;
					 q.push(pii(dis[e[o].v], e[o].v)); } } }
		if (dis[T] == INF) break;
		for (int i = S; i <= T; i++) h[i] += dis[i];
		int d = INF;
		for (int v = t; v != S; v = prevv[v]) d = min(d, e[pree[v]].f);
		flow += d; res += (LL)d * h[t];
		for (int v = t; v != S; v = prevv[v]) {
			e[pree[v]].f -= d; e[pree[v] ^ 1].f += d; } }
	return make_pair(flow, res); }
```




**代码作用与应用场景**

- **作用**：求解网络流图中的**最小费用最大流**，同时返回最大流量 `flow` 与对应的最小费用 `res`。
    
- **应用场景**：适用于需要频繁增广、且图中节点与边数较多的 MCMF 问题。

- **相比传统 SPFA-MCMF 的优势**：传统的 Edmonds-Karp + SPFA 算法在残留网络（含反向边的负权）中跑 SPFA，容易被特殊卡常（复杂度退化至 $O(V \cdot E^2)$）；利用势能将边权改写为非负数后，可以用堆优化的 Dijkstra 替代 SPFA，将单次增广复杂度稳定在 $O(E \log V)$，总复杂度为 $O(F \cdot E \log V)$（$F$ 为最大流量）。


注意 f 是流量， w 是花费，二者是不同的维度。
在 MCMF -Dij 中，我们通过修改价值使其恒为正来利用 Dij 优化，同时利用势能函数的性质来保证答案正确，但是 f 的修改和维护是另一套逻辑。
（尽管 Dij 的过程中我们仍需要考虑 f 的影响）



**背后的图论原理**
（这部分的数学证明放在最后）


1. **势能改写边权（Johnson 势能法）**：
    
    网络流的残留网络中，反向边边权为 $-w$（负权）。为了能使用 Dijkstra，算法为每个节点引入势能 $h(u)$，将原边权 $w(u, v)$ 改写为新边权 $w'(u, v)$：
    
    $$w'(u, v) = w(u, v) + h(u) - h(v)$$
    
    根据三角不等式，只要势能满足 $h(v) \le h(u) + w(u, v)$，即可保证新边权 $w'(u, v) \ge 0$，使 Dijkstra 可以正常运行。  
    
2. **势能的维护与更新**：
    
    每轮增广结束后，利用 Dijkstra 算出的到各点的最短距离 $dis[u]$ 累加更新势能：
    $$h'(u) = h(u) + dis[u]$$
    
    这能保证在下一轮残量网络更新（引入新的反向边）后，所有有效边的改写边权依然保持非负。

    
3. **真实费用计算**：
    
    经过势能累加后，节点 $T$ 的势能 $h(T)$ 恰好等于从 $S$ 到 $T$ 的**真实单位费用最短路**。


**逐行代码深度解析**

**1. 初始化与主循环**

```cpp
pii solve() {
    LL res = 0, flow = 0; 
    for (int i = S; i <= T; i++) h[i] = 0; // 初始化势能数组
    while (true) {                         // 每轮寻找一条最短增广路
```

- **注意**：此处默认建图时**无初始负权边**，故 $h[]$ 直接初始化为 0。若原图初始即包含负权边，第一轮需先跑一次 SPFA 来计算初始 $h[]$（即代码注释中的 `// first time may SPFA`）。

**2. 势能 Dijkstra 寻找最短路**

```cpp
        priority_queue <pii, vector<pii>, greater<pii>> q; // 小顶堆 <dis, node>
        for (int i = S; i <= T; i++) dis[i] = INF;
        dis[S] = 0; q.push(pii(0, S));

        while (!q.empty()) {
            pii now = q.top(); q.pop(); int x = now.second;
            if (dis[x] < now.first) continue; // 懒惰删除：跳过旧的无效状态

            for (int o = head[x]; o; o = e[o].nxt) {
                // e[o].f > 0 表示残量网络中有容量
                // e[o].w + h[x] - h[e[o].v] 即为改写后的非负边权 w'
                if (e[o].f > 0 && dis[e[o].v] > dis[x] + e[o].w + h[x] - h[e[o].v]) {
                     dis[e[o].v] = dis[x] + e[o].w + h[x] - h[e[o].v];
                     prevv[e[o].v] = x;    // 记录前驱节点，用于回溯
                     pree[e[o].v] = o;     // 记录前驱边索引，用于回溯
                     q.push(pii(dis[e[o].v], e[o].v)); 
                } 
            } 
        }
        if (dis[T] == INF) break; // 无法到达汇点 T，说明已无增广路，算法结束
```

**3. 势能更新与瓶颈流量计算**


```cpp
        for (int i = S; i <= T; i++) h[i] += dis[i]; // 关键：更新势能，确保下一轮边权仍非负

        int d = INF;
        // 沿着 prevv / pree 回溯路径，找到整条增广路上的最小残余容量（瓶颈流量）
        // 提示：代码中的 t 变量即为汇点 T
        for (int v = t; v != S; v = prevv[v]) d = min(d, e[pree[v]].f);
        
        flow += d;              // 累加最大流
        res += (LL)d * h[t];    // 累加最小费用：瓶颈流量 * 当前 S 到 T 的真实单位费用 h[t]
```

**4. 增广与残留网络更新**

```cpp
        for (int v = t; v != S; v = prevv[v]) {
            e[pree[v]].f -= d;      // 正向边减少残量容量
            e[pree[v] ^ 1].f += d;  // 反向边增加残量容量（使用成对变换 ^1 找到反向边）
        } 
    }
    return make_pair(flow, res); // 返回 pair<总流量, 总费用>
}
```





**数学证明：**


势能法的巧妙之处在于利用类似物理学中“势能差与路径无关”的性质，将边权改写并与线性规划对偶理论结合。下面是几个核心结论的数学证明。

**结论一：势能改写不改变最短路径形态**


**定理**：设起点为 $S$，终点为 $T$。对于任意节点势能 $h(u)$，改写边权 $w'(u, v) = w(u, v) + h(u) - h(v)$ 后，新图与原图的任意 $S \to T$ 路径的相对大小关系不变，且最短路径完全一致。

  
_证明_：

考虑任意一条从 $S$ 到 $T$ 的路径 $P = v_0 \to v_1 \to v_2 \to \dots \to v_k$（其中 $v_0 = S, v_k = T$）。

路径 $P$ 在新图中的边权和 $W'(P)$ 为：

$$W'(P) = \sum_{i=1}^k w'(v_{i-1}, v_i) = \sum_{i=1}^k \big(w(v_{i-1}, v_i) + h(v_{i-1}) - h(v_i)\big)$$

展开累加项，中间节点的势能项产生**裂项相消（Telescoping Sum）**：

$$W'(P) = \sum_{i=1}^k w(v_{i-1}, v_i) + (h(v_0) - h(v_1)) + (h(v_1) - h(v_2)) + \dots + (h(v_{k-1}) - h(v_k))$$

$$W'(P) = W(P) + h(S) - h(T)$$

由于起点 $S$ 和终点 $T$ 固定，$h(S) - h(T)$ 对于所有 $S \to T$ 的路径都是同一个**常数**。

因此，若路径 $P_1$ 在原图中比 $P_2$ 更短（$W(P_1) < W(P_2)$），在新图中必然也有 $W'(P_1) < W'(P_2)$。最短路形态保持不变。$\blacksquare$



  

**结论二：更新势能后残量网络所有边权始终非负**


**定理**：若当前残量网络中所有边满足 $w'(u, v) \ge 0$，在跑完 Dijkstra 得到最短路 $dis[u]$ 并更新势能 $h'(u) = h(u) + dis[u]$ 后，下一轮残量网络中的所有有效边（包括旧边与增广新产生的反向边）依然满足 $w''(u, v) \ge 0$。  

_证明_：

1. **对于残量网络中已存在的旧边 $(u, v)$**：
    
    根据 Dijkstra 算法的最短路三角不等式，对于图中任意存在剩余容量的边 $(u, v)$，必然满足：
    
      
    
    $$dis[v] \le dis[u] + w'(u, v)$$
    
    将 $w'(u, v) = w(u, v) + h(u) - h(v)$ 代入：
    
      
    
    $$dis[v] \le dis[u] + w(u, v) + h(u) - h(v)$$
    
    移项整理：
    
      
    
    $$w(u, v) + (h(u) + dis[u]) - (h(v) + dis[v]) \ge 0$$
    
    代入新势能定义 $h'(x) = h(x) + dis[x]$，得：
    
      
    
    $$w''(u, v) = w(u, v) + h'(u) - h'(v) \ge 0$$
    
    旧边的非负性得证。
    
      
    
2. **对于增广过程中新产生的反向边 $(v, u)$**：
    
    反向边 $(v, u)$ 能够被引入残量网络，当且仅当它的正向边 $(u, v)$ 在本轮被增广路径选中。
    
    而增广路径**必须是 Dijkstra 跑出来的最短路**，因此对于该正向边 $(u, v)$，三角不等式取**等号**：
    
      
    
    $$dis[v] = dis[u] + w'(u, v)$$
    
    同理代入整理可得正向边的新边权恰好为 zero：
    
      
    
    $$w''(u, v) = w(u, v) + h'(u) - h'(v) = 0$$
    
    反向边 $(v, u)$ 的原始费用为 $w(v, u) = -w(u, v)$。计算反向边在新势能下的边权：
    
      
    
    $$w''(v, u) = w(v, u) + h'(v) - h'(u)$$
    
    $$w''(v, u) = -w(u, v) - (h'(u) - h'(v)) = -\Big(w(u, v) + h'(u) - h'(v)\Big) = -w''(u, v) = 0$$
    
    由于 $w''(v, u) = 0$，新产生的反向边边权恰好也是 0，同样满足 $\ge 0$。$\blacksquare$



**结论3：经过势能累加后，节点 $T$ 的势能 $h(T)$ 恰好等于从 $S$ 到 $T$ 的真实单位费用最短路。**

假设起点 $S$ 的势能 $h(S)$ 在整个过程中始终保持为 0（因为从 $S$ 到 $S$ 的最短距离 $dis[S]$ 每一轮都为 0，累加后不变）。

设在第 $k$ 轮增广中：

- $D_k$ 表示当前残量网络中按**原始边权 $w$** 计算的 $S \to T$ 真实最短路长度。
    
- $h_{k-1}(T)$ 为上一轮更新后的节点 $T$ 的势能。
    

**1. Dijkstra 算出的 $dis_k[T]$ 是什么？**

根据前面证明的“改写边权与原始边权”的关系，对于任意一条 $S \to T$ 的路径 $P$，其在新边权下的长度 $W'(P)$ 为：

$$W'(P) = W(P) + h_{k-1}(S) - h_{k-1}(T)$$

因为 $h_{k-1}(S) = 0$，上式简化为：

$$W'(P) = W(P) - h_{k-1}(T)$$

因此，Dijkstra 算出的 $S \to T$ 最短路距离 $dis_k[T]$ 满足：

$$dis_k[T] = D_k - h_{k-1}(T)$$

**2. 势能更新后的 $h_k(T)$ 是什么？**

代码中的势能更新逻辑为：

$$h_k(T) = h_{k-1}(T) + dis_k[T]$$

我们将 $dis_k[T] = D_k - h_{k-1}(T)$ 代入上式：

$$h_k(T) = h_{k-1}(T) + \big(D_k - h_{k-1}(T)\big)$$

上一轮的势能项 $h_{k-1}(T)$ 被直接消去，得到：

$$h_k(T) = D_k$$


