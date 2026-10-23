
这组代码实现了 **利用 SAM 在 $O(N)$ 线性时间内直接导出 SA（后缀数组）与 Height 数组** 的高级技巧。


- **核心理论**：一个字符串 $S$ **反串（倒序）的 SAM 的 Parent 树，在结构上精确等价于 $S$ 正串的后缀树（Suffix Tree）**。
- （证明：反串的后缀等价于正串的前缀，反串的 Endpos 集合等价于正串的 Startpos 集合。）


**满足以下 5 个条件的树即为字符串 $S\$$ 的后缀树：**

- **叶节点对应后缀**：树中恰好有 $n+1$ 个叶节点，分别编号为 $1$ 到 $n+1$。编号为 $i$ 的叶节点代表从位置 $i$ 开始的后缀 $S[i \dots n+1]$。
- **边标记（Edge Label）**：每条边都标记为 $S\$$ 的一个非空子串。
- **分支分支度（路径压缩）**：除了根节点外，所有内部节点都至少有 2 个子节点（即度数 $\ge 2$），这保证了树中没有“单传”的冗余节点。
    
- **首字符唯一性**：从同一个节点引出的所有边中，标签的首字符互不相同。
    
- **路径拼接**：从根节点到叶节点 $i$ 的路径上所有边标签顺次拼接，恰好完全等于后缀 $S[i \dots n+1]$。

**如果我们允许一个节点代表多个字符串，那么实际上 S 的后缀树同构于 S 反串的 Parent Tree**

**构建出来的后缀树中，转移边设置的时候只有一个字符，但是这只是为了区分字典序。实际的后缀树中，转移边代表的子串应该是长度为 len(p) - len(par\[p]) 的一个串。**


- **实现逻辑**：
    
    1. 将原串倒序插入 SAM，构建出 Parent 树（即后缀树）。
        
    2. 显式还原后缀树节点之间的 26 叉字符转移边。
        
    3. 对后缀树按照字符 `'a' ~ 'z'` 的顺序进行 DFS 字典序遍历：
        
        - 访问到后缀节点的顺序天然就是字典序 **`sa`**。
            
        - 遍历过程中通过回溯维护 LCA 的深度 `val[LCA]`，**无需 ST 表或复杂 LCA 查询，直接 $O(N)$ 顺手带出 `height` 数组**！


```cpp
bool vis[MAXN * 2]; char s[MAXN];
int id[MAXN * 2], ch[MAXN * 2][26], height[MAXN], stamp = 0;
void dfs(int x) {
	if (id[x]) { height[stamp++] = val[last];
		sa[stamp] = id[x]; last = x; }
	for (int c = 0; c < 26; c++)
		if (ch[x][c]) dfs(ch[x][c]);
	last = par[x]; }
int main() { last = ++cnt; scanf("%s", s + 1);
	int n = strlen(s + 1); for (int i = n; i; i--) {
		expand(s[i] - 'a'); id[last] = i; }
	vis[1] = true; for (int i = 1; i <= cnt; i++) if (id[i])
			for (int x = i,pos = n; x && !vis[x]; x = par[x]){
				vis[x] = true; pos -= val[x] - val[par[x]];
				ch[par[x]][s[pos + 1] - 'a'] = x; }
	dfs(1); for (int i = 1; i <= n; i++)
		printf("%d%c", sa[i], i < n ? ' ' : '\n');
	for (int i = 1; i < n; i++) printf("%d%c", height[i],
		i < n ? ' ' : '\n'); return 0; }
```


### 全局变量定义

```cpp
bool vis[MAXN * 2]; char s[MAXN];
int id[MAXN * 2], ch[MAXN * 2][26], height[MAXN], stamp = 0;
```

**`MAXN`** 指的是**题目所允许的输入字符串的最大长度**

- **`vis[u]`**：Parent 树节点访问标记，避免重复向上还原边。
    
- **`id[u]`**：若 SAM 节点 `u` 对应原串中从位置 `i` 开始的完整后缀，则 `id[u] = i`。
    
- **`ch[u][c]`**：**注意**：此处的 `ch` 是 **后缀树上的字符转移边**（26 叉树），而非 SAM 的 DAG 边。
    
- **`stamp`**：DFS 遍历过程中用于记录当前已排好序的后缀计数器（1-based 填入 `sa`）。
    

### `dfs(int x)` 逐行深度解析


```cpp
void dfs(int x) {
	if (id[x]) { height[stamp++] = val[last];
		sa[stamp] = id[x]; last = x; }
	for (int c = 0; c < 26; c++)
		if (ch[x][c]) dfs(ch[x][c]);
	last = par[x]; }
```

- **`if (id[x])`**：
    
    - 当遍历到某个代表完整后缀的节点 `x` 时：
        
    - **`height[stamp++] = val[last]`**：上一个访问到的后缀与当前后缀的 LCA 节点的 `val`（即最长子串长度），就是它们的最长公共前缀 LCP，直接存入 `height`！
        
    - **`sa[stamp] = id[x]`**：当前字典序排名的后缀起始位置为 `id[x]`。
        
    - **`last = x`**：更新上一次访问的后缀节点为当前节点 `x`。
        
- **`for (int c = 0; c < 26; c++) if (ch[x][c]) dfs(ch[x][c]);`**：
    
    - 按字符 `'a' ~ 'z'` 升序递归遍历子节点，保证输出顺序严格符合字典序。
        
- **`last = par[x];`（最精妙的一行）**：
    
    - 在 DFS 回溯退栈离开节点 `x` 时，把 `last` 设为父节点 `par[x]`（即 `link[x]`）。
        
    - 这样当递归跳转到下一个兄弟子树去访问下一个后缀时，`last` 恰好指向了这两个相邻后缀在后缀树上的 **LCA（最近公共祖先）**，其 `val[last]` 正好是 LCA 的深度！
        

### `main()` 函数逐行深度解析

#### 1. 倒序插入 SAM 并标记后缀节点


```cpp
int main() { last = ++cnt; scanf("%s", s + 1);
	int n = strlen(s + 1); for (int i = n; i; i--) {
		expand(s[i] - 'a'); id[last] = i; }
```

- **`last = ++cnt;`**：初始化 SAM 根节点（`cnt` 相当于 `tot`）。
    
- **`for (int i = n; i; i--)`**：
    
    - **倒序插入**：从 $n$ 到 $1$ 将字符插入 SAM。
        
    - **`id[last] = i`**：插入 $S[i]$ 后，此时的 `last` 节点恰好包含了原串从 $i$ 开始的后缀 $S[i \dots n]$，标记 `id[last] = i`。
        

#### 2. 显式还原后缀树的转移边

SAM 的 Parent 树只记录了父节点 `par[x]`，没有记录父子之间是通过哪个字符连接的。这里利用后缀在原串中的实际字符，向下补全后缀树的 `ch[par[x]][c]` 边：


```cpp
	vis[1] = true; for (int i = 1; i <= cnt; i++) if (id[i])
			for (int x = i,pos = n; x && !vis[x]; x = par[x]){
				vis[x] = true; pos -= val[x] - val[par[x]];
				ch[par[x]][s[pos + 1] - 'a'] = x; }
```

- **`for (int i = 1; i <= cnt; i++) if (id[i])`**：遍历所有后缀节点 `i`。
    
- **`for (int x = i, pos = n; x && !vis[x]; x = par[x])`**：
    
    - 从后缀节点 `x` 开始沿着 Parent 树向上跳到根，直到遇到已访问过的节点。
        
    - **`pos -= val[x] - val[par[x]];`**：根据节点 `x` 与其父节点 `par[x]` 的长度差，定位当前树枝对应的字符在原串中的偏移位置。
    - （注意这里一开始设置的 pos 都是 n，由于 S 倒序插入，以及后缀缩短的性质，对应的 pos 每次逐渐缩短）
        
    - **`ch[par[x]][s[pos + 1] - 'a'] = x;`**：在后缀树上，建立从父节点 `par[x]` 到 `x` 的字符边 `s[pos + 1]`。
        

#### 3. 驱动 DFS 与答案输出


```cpp
	dfs(1); for (int i = 1; i <= n; i++)
		printf("%d%c", sa[i], i < n ? ' ' : '\n');
	for (int i = 1; i < n; i++) printf("%d%c", height[i],
		i < n ? ' ' : '\n'); return 0; }
```

- **`dfs(1)`**：从根节点 `1` 开始遍历后缀树，生成 `sa` 和 `height`。
    
- 打印输出结果。




















