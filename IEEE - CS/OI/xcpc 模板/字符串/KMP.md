
这组代码包含了 **KMP 算法（前缀函数）** 与 **ExKMP 算法（扩展 KMP / Z 算法）** 的 1-based 极简实现。


```cpp
void kmp(const char *s, int n) { // 1-based
	fail[0] = fail[1] = 0;
	for (int i = 1; i < n; i++) { int j = fail[i];
		while (j && s[i + 1] != s[j + 1]) j = fail[j];
		if (s[i + 1] == s[j + 1]) fail[i + 1] = j + 1;
		else fail[i + 1] = 0; } }
void exkmp(const char *s, int *a, int n) { // 1-based
	int l = 0, r = 0; a[1] = n;
	for (int i = 2; i <= n; i++) {
		a[i] = i > r ? 0 : min(r - i + 1, a[i - l + 1]);
		while (i+a[i] <= n && s[1+a[i]] == s[i+a[i]]) a[i]++;
		if (i + a[i] - 1 > r) {l = i; r = i + a[i] - 1;}}}
```



### 一、 变量含义与空间开数说明

- **`s`**：输入的字符串，**严格使用 1-based 索引**（有效字符区间为 $s[1 \dots n]$）。
    
- **`fail`**：KMP 算法的前缀函数数组（常被称为 `next` 或 $\pi$ 数组）。
    
    - **含义**：`fail[i]` 表示子串 $s[1 \dots i]$ 的**最长相等真前缀与真后缀的长度**。
        
    - **开数**：大小为 **`MAXN`**。
        
- **`a`**：ExKMP 算法的 Z 数组。
    
    - **含义**：`a[i]` 表示后缀 $s[i \dots n]$ 与原串 $s[1 \dots n]$ 的**最长公共前缀（LCP）长度**。
        
    - **开数**：大小为 **`MAXN`**。
        
- **`l, r`**：ExKMP 维护的**最右匹配区间（Z-box）**，满足 $s[l \dots r] == s[1 \dots r - l + 1]$。
    

### 二、 `kmp()` 函数逐行解析

代码通过推导 `fail[i]` 来计算 `fail[i + 1]`：

```cpp
void kmp(const char *s, int n) { // 1-based
	fail[0] = fail[1] = 0;
```

- **`fail[0] = fail[1] = 0`**：边界初始化。空串和长度为 1 的串不存在真前后缀，匹配长度均置 0。
    
```cpp
	for (int i = 1; i < n; i++) { int j = fail[i];
```

- **`int j = fail[i]`**：当前准备递推计算 `fail[i + 1]`，先获取前一个位置 $i$ 的最长匹配长度 $j$。

```cpp
		while (j && s[i + 1] != s[j + 1]) j = fail[j];
```

- **失配跳转**：尝试匹配新字符 $s[i + 1]$ 与 $s[j + 1]$。若不相等，说明长度为 $j + 1$ 的前缀匹配失败，沿 `fail` 链跳转到 `fail[j]` 尝试更短的次长匹配。
    

```cpp
		if (s[i + 1] == s[j + 1]) fail[i + 1] = j + 1;
		else fail[i + 1] = 0; } }
```

- **更新 `fail[i + 1]`**：
    - 若字符相等，`fail[i + 1]` 在 $j$ 的基础上增加 1。
    - 若一直退到 $j = 0$ 仍不相等，说明不存在任何非空相等真前后缀，`fail[i + 1]` 置 0。

### 三、 `exkmp()` 函数逐行解析

ExKMP（Z 算法）利用先前匹配成功的窗口 $[l, r]$ 进行加速扩展：

```cpp
void exkmp(const char *s, int *a, int n) { // 1-based
	int l = 0, r = 0; a[1] = n;
```

- **`l = 0, r = 0`**：初始化最右 Z-box 为空。
    
- **`a[1] = n`**：原串 $s[1 \dots n]$ 与自己的 LCP 长度即为字符串全长 $n$。

```cpp
	for (int i = 2; i <= n; i++) {
		a[i] = i > r ? 0 : min(r - i + 1, a[i - l + 1]);
```

- **Z-box 状态继承（算法核心）**：
    
    - **若 $i > r$**：当前位置处于未知区域，直接继承 0。
        
    - **若 $i \le r$**：当前位置落在已知区间 $[l, r]$ 内。根据对偶映射，$s[i \dots r]$ 与前缀 $s[i - l + 1 \dots r - l + 1]$ 完全相同。因此 $a[i]$ 至少可以继承 $\min(r - i + 1, a[i - l + 1])$。

```cpp
		while (i+a[i] <= n && s[1+a[i]] == s[i+a[i]]) a[i]++;
```

- **暴力扩展**：在继承的基础上继续向右暴力比对未知区域，直到出现字符不匹配或到达字符串末尾。

```cpp
		if (i + a[i] - 1 > r) {l = i; r = i + a[i] - 1;}}}
```

- **维护最右 Z-box**：若当前位置扩展出的匹配右边界超出原有的 $r$，更新最右区间为 $[l, r] = [i, i + a[i] - 1]$，为后续位置提供更好的继承信息。


- ExKMP 维护 $[l, r]$ 遵循严格的**右边界单调递增**原则：

- 我们根本不在乎 $l$ 在哪里，也不在乎当前区间的长度是长是短。
- 我们**只关心右端点 $r$ 能不能延伸到更远的右方**。
- 只有当 $i + a[i] - 1 > r$ 时，才说明发现了能触及更远未知区域的新区间，此时更新 $(l, r)$ 才能把 protection 拓宽，让更多的后续节点受益。
（同时这也保证了复杂度不会退化。）
    

### 四、 复杂度

- **时间复杂度**：两者均为 **$O(n)$**。`exkmp` 中右指针 $r$ 保持单调递增，`while` 循环体累积最多执行 $n$ 次。
    
- **空间复杂度**：**$O(n)$**。

