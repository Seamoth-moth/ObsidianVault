
标准的 SAM 只能处理单个字符串，而 **广义 SAM** 用于处理 **多个字符串** 或 **Trie 树**。

传统做法（伪广义 SAM）是把多串用特殊字符拼接，或者在标准 SAM 上每次把 `last` 重置为 `1` 直接插入。但这两种做法会导致自动机中产生大量**空节点**或**重复节点**，甚至破坏 Parent 树的结构。（直接插入的时候令 last = 1）

- **可以使用“拼接法”的情况**：只有 2~3 个串（如求两串的最长公共子串 LCS），且字符集够用。此时拼接 `#` 写起来最快，不易写挂。
    
- **必须使用“广义 SAM”的情况**：串的数量极多（$K$ 很大）、输入格式本身就是 Trie 树、或者需要严格统计多串集合的子串性质时，必须写真正的在线广义 SAM。


这份模板实现了真正的 **在线无冗余广义 SAM**：

1. **严格的时空复杂度**：节点数严格不超过 $2 \times \sum \vert{}S_i\vert{}$。
    
2. **在线插入**：可以直接插入多个独立字符串（如 `ins(s)`），也可以在 Trie 树上通过 DFS/BFS 进行插入。


```cpp
struct SAM{
	int ch[MAXN<<1][26], f[MAXN<<1], len[MAXN<<1], tot = 1;
	int ins(int c, int last){
		c -= 'a';
		int cur, p;
		if(ch[last][c]){
			p = last, cur = ch[p][c];
			if(len[p] + 1 == len[cur]) return cur;
			int q = cur, clone = ++tot;
			for(int i=0;i<26;i++) ch[clone][i] = ch[q][i];
			len[clone] = len[p] + 1;
			f[clone] = f[q], f[q] = clone;
			for(;p&&ch[p][c]==q;p=f[p]) ch[p][c] = clone;
			return clone;
		}
		p = last, cur = ++tot;
		len[cur] = len[p] + 1;
		for(;p&&!ch[p][c];p=f[p]) ch[p][c] = cur;
		if(!p) {f[cur] = 1; return cur;}
		int q = ch[p][c];
		if(len[p] + 1 == len[q]) {f[cur] = q; return cur;}
		int clone = ++tot; 
		for(int i=0;i<26;i++) ch[clone][i] = ch[q][i];
		len[clone] = len[p] + 1;
		f[clone] = f[q], f[q] = f[cur] = clone;
		for(;p&&ch[p][c]==q;p=f[p]) ch[p][c] = clone;
		return cur;
	}
	void ins(char* s){
		int last = 1;
		for(int i=0;s[i];i++) last = ins(s[i], last);
	}
} sam;
```



###  函数签名与关键区别

```cpp
int ins(int c, int last)
```

- **`last` 变成了参数**：标准 SAM 的 `last` 是全局变量；广义 SAM 的 `last` 代表当前插入位置的前驱节点。如果插入新字符串，初始 `last = 1`；如果在 Trie 上构建，`last` 为父节点对应的 SAM 节点。
    
- **返回值**：函数返回当前字符插入后对应的 **新 SAM 节点编号**，作为下一次插入时的 `last`。



###  `ins(int c, int last)` 逐行深度解析

整个插入函数被划分为两大分支：**转移边已存在（Trie 上已有该前缀）** 和 **转移边不存在（常规 SAM 扩展）**。

```cpp
	int ins(int c, int last){
		c -= 'a';
		int cur, p;
```

#### 分支 1：转移边已存在 (`if (ch[last][c])`)

当两个字符串有公共前缀，或者在 Trie 树上某个节点已经被访问过时，`ch[last][c]` 已经不为空。**此时绝对不能直接新建节点，否则会产生冗余状态**。

```cpp
		if(ch[last][c]){
			p = last, cur = ch[p][c];
			if(len[p] + 1 == len[cur]) return cur;
```

- **`p = last, cur = ch[p][c];`**：获取已经存在的转移目标节点 `cur`。
    
- **`if(len[p] + 1 == len[cur]) return cur;`**：
    
    - **完全连续**：说明节点 `cur` 代表的最长串就是由 `p` 接上字符 `c` 构成的，没有任何多余的更长子串混在 `cur` 里。
        
    - **处理**：无需新建或修改任何节点，直接返回 `cur` 作为下一位置的 `last`。
        


```cpp
			int q = cur, clone = ++tot;
			for(int i=0;i<26;i++) ch[clone][i] = ch[q][i];
			len[clone] = len[p] + 1;
			f[clone] = f[q], f[q] = clone;
			for(;p&&ch[p][c]==q;p=f[p]) ch[p][c] = clone;
			return clone;
		}
```

- **`len[p] + 1 != len[cur]`（特例分裂）**：说明 `cur`（即 `q`）中包含了比 `p + c` 更长的其他路径子串。
    
- **`int clone = ++tot; ...`**：必须将 `q` 分裂出 `clone` 节点：
    
    - 复制 `q` 的转移边和后缀链接 `f`。
        
    - 设 `len[clone] = len[p] + 1`。
        
    - 重定向 `f[q] = clone`。
        
    - 将 `p` 沿着 Parent 树向上所有指向 `q` 的转移边全部重定向指向 `clone`。
        
- **`return clone;`**：**极度关键**！此时代表当前前缀 `p + c` 的节点是新分裂出来的 **`clone`**，因此必须返回 `clone`！


#### 分支 2：转移边不存在（常规增量构建）

当 `ch[last][c]` 为空时，与标准 SAM 的逻辑完全一致，唯一区别是**最后返回新建的 `cur` 节点**。

```cpp
		p = last, cur = ++tot;
		len[cur] = len[p] + 1;
		for(;p&&!ch[p][c];p=f[p]) ch[p][c] = cur;
```

- **新建节点 `cur`**：代表插入字符 `c` 后的新状态。
    
- **向上补全转移**：沿着 `p` 的 Parent 树向上，将所有没有 `c` 转移的节点都连向 `cur`。


```cpp
		if(!p) {f[cur] = 1; return cur;}
```

- **`!p`**：一路跳到了根节点之上，说明字符 `c` 首次出现，设置 `f[cur] = 1` 并返回 `cur`。

```cpp
		int q = ch[p][c];
		if(len[p] + 1 == len[q]) {f[cur] = q; return cur;}
```

- **`len[p] + 1 == len[q]`**：遇到了连续转移节点 `q`，直接将 `f[cur]` 指向 `q` 并返回 `cur`。


```cpp
		int clone = ++tot; 
		for(int i=0;i<26;i++) ch[clone][i] = ch[q][i];
		len[clone] = len[p] + 1;
		f[clone] = f[q], f[q] = f[cur] = clone;
		for(;p&&ch[p][c]==q;p=f[p]) ch[p][c] = clone;
		return cur;
```

- **分裂 `q` 节点**：当 `len[q] > len[p] + 1` 时，复制 `q` 到 `clone`。
    
- **更新后缀链接**：`f[q] = f[cur] = clone`。
    
- **重定向转移**：向上将所有指向 `q` 的边重定向指向 `clone`。
    
- **`return cur;`**：返回新建的状态节点 `cur`。
    

#### 辅助函数：插入单个字符串

```cpp
	void ins(char* s){
		int last = 1;
		for(int i=0;s[i];i++) last = ins(s[i], last);
	}
```

- 插入一个新的完整字符串时，只需将 `last` 初始化为根节点 `1`。
    
- 随后在遍历字符时，用上一步 `ins` 返回的节点更新 `last` 即可。
