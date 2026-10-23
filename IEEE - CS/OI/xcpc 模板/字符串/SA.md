

对于长度为 $N$ 的字符串 $S$（下标 1-based），SA 算法的核心产物是三个数组：

1. **`sa[i]`：排名为 $i$ 的后缀在原串中的起始位置。**
2. **`rnk[i]`：起始位置为 $i$ 的后缀在所有后缀中的字典序排名。（`sa` 与 `rnk` 互为逆排列，满足 `sa[rnk[i]] = i`）**
3. **`height[i]`：字典序相邻的两个后缀 `sa[i]` 和 `sa[i-1]` 的最长公共前缀（LCP）长度。**


```cpp
// height[i] = lcp(sa[i], sa[i - 1])
// 如果有多组数据，全部都清空到 max(n, m)
constexpr int MAXN = 1000005;
// "abbb" n = 4
// 1 - based
void get_sa(char *s, int n, int *sa,
		int *rnk, int *height) { // 1-based
	static int buc[MAXN], id[MAXN], p[MAXN], t[MAXN];
	int m = 300;
	for (int i = 1; i <= n; i++) buc[rnk[i] = s[i]]++;
	for (int i = 1; i <= m; i++) buc[i] += buc[i - 1];
	for (int i = n; i; i--) sa[buc[rnk[i]]--] = i;
	memset(buc, 0, sizeof(int) * (m + 1));
	for (int k = 1, cnt = 0; cnt != n; k *= 2, m = cnt) {
		cnt = 0;
		for (int i = n; i > n - k; i--) id[++cnt] = i;
		for (int i = 1; i <= n; i++)
			if (sa[i] > k) id[++cnt] = sa[i] - k;
		for (int i = 1; i <= n; i++) buc[p[i]=rnk[id[i]]]++;
		for (int i = 1; i <= m; i++) buc[i] += buc[i - 1];
		for (int i = n; i; i--) sa[buc[p[i]]--] = id[i];
		memset(buc, 0, sizeof(int) * (m + 1));
		memcpy(t, rnk, sizeof(int) * (n + 1));
		t[n + 1] = 0; // 记得清空 n + 1
		cnt = 0; for (int i = 1; i <= n; i++) {
			if (t[sa[i]] != t[sa[i - 1]] ||
				t[sa[i] + k] != t[sa[i - 1] + k]) cnt++;
			rnk[sa[i]] = cnt; } }
	for (int i = 1; i <= n; i++) sa[rnk[i]] = i;
	for (int i = 1, k = 0; i <= n; i++) { if (k) k--;
		if (rnk[i] > 1) while (sa[rnk[i] - 1] + k <= n &&
				s[i + k] == s[sa[rnk[i] - 1] + k]) k++;
		height[rnk[i]] = k; } } // 两个都要判，否则会左/右越界
char s[MAXN]; int sa[MAXN], rnk[MAXN], height[MAXN];
int main() { scanf("%s", s + 1); int n = strlen(s + 1);
	get_sa(s, n, sa, rnk, height); }

```





这份模板采用了经典的 **倍增法（Doubling Algorithm）** + **基数排序**，在 $O(N \log N)$ 时间内求出 `sa` 和 `rnk`，并利用 **Kasai 算法** 在 $O(N)$ 时间内求出 `height`。

#### 1. 全局变量与函数声明



```cpp
constexpr int MAXN = 1000005;
void get_sa(char *s, int n, int *sa,
		int *rnk, int *height) { // 1-based
	static int buc[MAXN], id[MAXN], p[MAXN], t[MAXN];
	int m = 300;
```

**输入输出：**
- **`char *s`**：输入的目标字符串指针。必须注意该模板使用 **1-based 索引**，字符存储在 `s[1]` 到 `s[n]` 中，通常配合 `scanf("%s", s + 1)` 使用。
    
- **`int n`**：字符串的有效字符长度 $N$（即 `strlen(s + 1)`）。
    
- **`int *sa`**：**后缀数组（输出）**。`sa[i]` 代表所有后缀按字典序升序排序后，**排名为 $i$ 的后缀在原串中的起始下标**（$1 \le sa[i] \le n$）。
    
- **`int *rnk`**：**名次数组（输出）**。`rnk[i]` 代表**从位置 $i$ 开始的后缀在所有后缀中的字典序排名**（$1 \le rnk[i] \le n$）。`sa` 与 `rnk` 互为逆双射（即 `sa[rnk[i]] == i` 且 `rnk[sa[i]] == i`）。
    
- **`int *height`**：**高度数组（输出）**。`height[i]` 代表字典序**相邻的两个后缀 `sa[i]` 与 `sa[i - 1]` 的最长公共前缀（LCP）长度**。规定 `height[1] = 0`


**内部变量：**
- **`m = 300`**：基数排序桶的大小。初始时字符集的 ASCII 码最大约 128，设为 300 保证不溢出；后续倍增时 `m` 会更新为当前不同的排名总数 `cnt`。
    
- **`buc` (Bucket)**：基数排序的频数/前缀和桶数组。
    
- **`id`**：暂存按照 **第二关键字** 排序后的后缀起始位置。
    
- **`p`**：暂存每个后缀的 **第一关键字** 排名，用于基数排序。
    
- **`t`**：在更新 `rnk` 时，备份上一轮的 `rnk` 数组。
    

#### 2. 初始状态：对长度为 1 的子串排序


```cpp
	for (int i = 1; i <= n; i++) buc[rnk[i] = s[i]]++;
	for (int i = 1; i <= m; i++) buc[i] += buc[i - 1];
	for (int i = n; i; i--) sa[buc[rnk[i]]--] = i;
	memset(buc, 0, sizeof(int) * (m + 1));
```

- **第 1 行**：把单个字符的 ASCII 码直接作为初始 `rnk[i]`，并统计每个字符出现的频数。
    
- **第 2 行**：对桶求前缀和，计算每个字符在排序后的最终右边界。
    
- **第 3 行**：**倒序遍历**（保证基数排序稳定性），根据桶的位置把后缀起始下标 `i` 填入 `sa`。
    
- **第 4 行**：清空桶数组，为后续循环做准备。
    

#### 3. 倍增主循环


```cpp
	for (int k = 1, cnt = 0; cnt != n; k *= 2, m = cnt) {
```

- 每次循环将处理的子串长度 $k$ 翻倍（$1 \to 2 \to 4 \to 8 \dots$）。
    
- **双关键字定义**：求长度为 $2k$ 的子串排名时，以 $S[i \dots i+k-1]$ 的排名（即 `rnk[i]`）作为第一关键字，以 $S[i+k \dots i+2k-1]$ 的排名（即 `rnk[i+k]`）作为第二关键字。
    
- **`cnt != n` 剪枝优化**：若当前划分出的离散排名种类 `cnt` 已经等于 $n$，说明每个后缀的字典序都已经完全区分开，可提前终止倍增。
    

#### 4. 第二关键字优化排序

```cpp
		cnt = 0;
		for (int i = n; i > n - k; i--) id[++cnt] = i;
		for (int i = 1; i <= n; i++)
			if (sa[i] > k) id[++cnt] = sa[i] - k;
```

这里利用了上一轮已求出的 `sa`，无需调用基数排序直接 $O(N)$ 算出 `id`：

- **第 2 行**：起始位置在 $n-k+1 \dots n$ 的后缀，其右半部分（第二关键字）超出了字符串边界，相当于补充空串 $''$。空串字典序最小，因此优先排在最前面。
    
- **第 3-4 行**：按上一轮 `sa[i]` 的顺序遍历：如果 `sa[i] > k`，说明它能作为某个后缀（即 `sa[i] - k`）的右半部分。我们将 `sa[i] - k` 依次放入 `id`，此时 `id` 中的元素就天然按第二关键字有序了。
    

#### 5. 第一关键字基数排序

```cpp
		for (int i = 1; i <= n; i++) buc[p[i]=rnk[id[i]]]++;
		for (int i = 1; i <= m; i++) buc[i] += buc[i - 1];
		for (int i = n; i; i--) sa[buc[p[i]]--] = id[i];
		memset(buc, 0, sizeof(int) * (m + 1));
```

- **第 1 行**：取出按第二关键字排好序的元素 `id[i]`，获取它们的第一关键字 `rnk[id[i]]` 并存入 `p[i]`，对桶计数。
    
- **第 2-3 行**：标准基数排序，倒序扫描 `id` 结合桶位置填入新的 `sa`。
    
- **第 4 行**：重置桶。
    

#### 6. 离散化重构 `rnk` 数组



```cpp
		memcpy(t, rnk, sizeof(int) * (n + 1));
		t[n + 1] = 0; // 记得清空 n + 1
		cnt = 0; for (int i = 1; i <= n; i++) {
			if (t[sa[i]] != t[sa[i - 1]] ||
				t[sa[i] + k] != t[sa[i - 1] + k]) cnt++;
			rnk[sa[i]] = cnt; } }
```

- **第 1 行**：把上一轮的 `rnk` 备份到 `t` 中。
    
- **第 2 行**：**非常关键的防越界处理**！当 `sa[i] + k > n` 时，比较 `t[sa[i] + k]` 会访问第 `n + 1` 项，必须确保 `t[n + 1] = 0`，防止垃圾值导致误判相等。
- **（只设置 n + 1 是因为 n + 2 及以后的元素从来没有被动过）**
- **（这一点在多测时是不正确的，因此板子开头注释说 “如果有多组数据，全部都清空到 max(n, m)”）**
    
- **第 3-6 行**：比较 `sa[i]` 与 `sa[i-1]` 的双关键字（第一关键字 `t[sa[i]]`，第二关键字 `t[sa[i]+k]`）。若两个关键字完全相同，说明长度 $2k$ 的子串完全一致，维持相同排名 `cnt`；否则 `cnt++`。
    

#### 7. 离散化后的 SA 校准


```cpp
	for (int i = 1; i <= n; i++) sa[rnk[i]] = i;
```

由于上一步可能存在相同子串导致 `rnk` 中有并列排名，此行代码重构确保 `sa[rnk[i]] = i` 的严格双射映射。

#### 8. $O(N)$ 求 Height 数组（Kasai 算法）

Kasai 算法的核心定理：$height[rnk[i]] \ge height[rnk[i-1]] - 1$。即后缀 $i$ 与其前一位后缀的 LCP 长度，最多只比后缀 $i-1$ 的 LCP 长度减少 1。

证明：
我们按**原串的位置顺序 $i = 1 \dots n$** 来推导：
1. 设后缀 $i-1$（即 $S[i-1 \dots n]$）在 SA 中的前驱后缀是 $P$。
2. 假设它们的最长公共前缀长度 $LCP(S[i-1 \dots n], P) = k$。
3. 如果 $k > 0$，我们同时切掉这两个后缀的首字符：
    - 后缀 $i-1$ 变成了 **后缀 $i$**（即 $S[i \dots n]$）。
    - 后缀 $P$ 变成了 **后缀 $P+1$**（即 $S[P+1 \dots n]$）。
        
4. 显然，后缀 $i$ 与后缀 $P+1$ 的最长公共前缀长度恰好为 **$k - 1$**。
5. 根据后缀数组的性质：**在字典序排序中，后缀 $i$ 与其紧邻的前驱后缀的 LCP，必然大于等于后缀 $i$ 与任意其他后缀的 LCP**。
6. 因为后缀 $i$ 和后缀 $P+1$ 的 LCP 已经是 $k - 1$ 了，所以后缀 $i$ 与它在 SA 中的正牌前驱的 LCP（即 $Height[rnk[i]]$）**至少是 $k - 1$**。


```cpp
	for (int i = 1, k = 0; i <= n; i++) { if (k) k--;
		if (rnk[i] > 1) while (sa[rnk[i] - 1] + k <= n &&
				s[i + k] == s[sa[rnk[i] - 1] + k]) k++;
		height[rnk[i]] = k; } } // 两个都要判，否则会左/右越界
```

- **`i` 从 1 到 `n` 顺序遍历**：按原串位置顺序递推，才能利用 Kasai 定理。
    
- **`if (k) k--`**：继承上一次的匹配长度减 1，避免从 0 开始重新匹配。
    
- **`if (rnk[i] > 1)`**：排名第 1 的后缀没有前一个后缀（`sa[0]` 无意义），`height[1] = 0`。
    
- **`while (sa[rnk[i] - 1] + k <= n && s[i + k] == s[sa[rnk[i] - 1] + k]) k++;`**：暴力向后匹配字符。
    
    - `sa[rnk[i] - 1] + k <= n`：防止前一个后缀匹配时**右越界**。
        
    - `i + k <= n`：因为 `s` 末尾有 `\0` 止字符，`s[i + k]` 在越界时不会匹配成功，但判断 `sa[rnk[i]-1] + k <= n` 必须显式写出。
        
- **`height[rnk[i]] = k`**：成功计算并记录当前后缀与其字典序前驱后缀的 LCP。
    

整个 `while` 循环中，`k` 值的增加总总量不超过 $N$，减少总量也不超过 $N$，因此该算法的时间复杂度为严格 $O(N)$。














