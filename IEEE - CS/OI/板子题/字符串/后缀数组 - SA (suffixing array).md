


后缀数组是一类有关于字符串所有后缀数组的问题，包括但不限于 SAM，在此同一收录。




## 求所有后缀子串字典序大小


朴素的做法是获取所有的后缀子串，进行排序，复杂度 O(n ^ 2 logn) ，因为判断字符串字典序需要 O(n)

利用后缀数组，倍增和基数排序，我们可以在 O(n log n) 时间内完成这个操作。

### **什么是基数排序？**

平时常用的快速排序、归并排序，都是通过“两两比较大小”来决定顺序的；而基数排序**完全不靠元素之间的直接对比**，它是把元素按“位”（Digit）分割，然后按位分配到不同的“桶”里来完成排序的。**其中，位的优先级从低到高进行操作。**


例如：101 201 112 312 131 311 

**先从最低位个位开始：1 : 101 201 131 311；  2: 112 312**
**再从十位开始: 0：101 201；  1:311 112 312；  3: 131**
**最后是最高位百位： 1:101 112 131  2: 201  3： 311 312**

基数排序能成功的绝对前提是：**每一轮按位排序必须是“稳定排序”（Stable Sort）**。

即，**当两个元素的当前位相同时，它们在上一轮排好的相对顺序不能被打乱**。 例如在第二轮排十位数时，`170` 和 `75` 的十位都是 `7`，但在第一轮（个位）排完后 `170`（个位 0）就在 `75`（个位 5）前面。所以在十位入桶时，`170` 必须依然在 `75` 前面。

在实际实现中，每一轮“按位入桶/出桶”通常直接用计数排序（Counting Sort）来实现。




### SA 求字典序大小


在实现 SA 时，需要维护以下几个关键数组：

- `sa[i]`：排名为 $i$ 的后缀的起始位置。
- `rk[i]`：从位置 $i$ 开始的后缀的当前排名。
- `px[i]`：按**第二关键字**排序后，排名为 $i$ 的后缀起始位置（即临时存储数组）。
- `cnt[i]`：计数排序使用的“桶”。
- `old_rk[i]`：备份上一轮的 `rk` 数组（防止在更新 `rk` 时被覆盖）。

**cnt 自始至终为计数排序服务。**
**old_rk 只有在每一步更新新的 rk 时使用。**
**每一步流程 rk -> 更新 px  -> 更新 sa -> 新 rk**


**该算法的核心思路是：每一轮更新步长，步长 w 中，对从位置 i 开始的后 w 个字符组成的串进行字典序排序。其中，超过原字符串的部分按照空串来表示。**

**参与排序的最终字符串是原字符串 L 的所有后缀子串，其中索引 i 最终表示以 i 作为起点的后缀子串。**

**在每一轮循环中，步长翻倍，每一个字符串可以用二元对  (rk\[i], rk\[i + w]) 来表示，我们先对第二位，也就是优先级较低的这一位进行排序。然后对第一位进行排序，通过这个排序更新 sa，最后再结合旧的 rk 和 sa 更新 rk。**



**注意：在循环过程中，最大的 rk 是可能不为 n 的。循环没有结束时，可能会有字符串的字典序完全一样。但是 sa 必然是两两不同的，因此哪怕 i 与 j 的 rk 相同，对应 i 与 j 的 sa 一定不同。**
**这也是为什么我们需要先更新 sa，再更新 rk**


**完整代码如下，接下来我们逐步拆解：**

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>

using namespace std;

const int MAXN = 1000005; // 根据题目 $N$ 的范围调整

int sa[MAXN];      // 排名为 i 的后缀起始位置
int rk[MAXN];      // 起始位置为 i 的后缀排名
int old_rk[MAXN];  // rk 临时备份数组
int px[MAXN];      // 按第二关键字排序后的起始位置
int cnt[MAXN];     // 计数排序桶

void build_sa(const string& s) {
    int n = s.length();
    int m = 128; // 初始字符集大小 (ASCII 范围)

    // 1. 初始化 w = 1 的情况 (按照单字符排序)
    for (int i = 1; i <= n; ++i) {
        rk[i] = s[i - 1];
        cnt[rk[i]]++;
    }
    for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];
    for (int i = n; i >= 1; --i) sa[cnt[rk[i]]--] = i;

    // 2. 倍增过程
    for (int w = 1; w < n; w <<= 1) {
        // ---- 步骤 A: 按第二关键字生成 px ----
        int p = 0;
        for (int i = n - w + 1; i <= n; ++i) px[++p] = i;
        for (int i = 1; i <= n; ++i) {
            if (sa[i] > w) px[++p] = sa[i] - w;
        }

        // ---- 步骤 B: 对第一关键字做计数排序 ----
        for (int i = 1; i <= m; ++i) cnt[i] = 0;
        for (int i = 1; i <= n; ++i) cnt[rk[px[i]]]++;
        for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];
        for (int i = n; i >= 1; --i) sa[cnt[rk[px[i]]]--] = px[i];

        // ---- 步骤 C: 重新计算 rk ----
        for (int i = 1; i <= n; ++i) old_rk[i] = rk[i];
        p = 0;
        for (int i = 1; i <= n; ++i) {
            if (old_rk[sa[i]] == old_rk[sa[i - 1]] &&
                old_rk[sa[i] + w] == old_rk[sa[i - 1] + w]) {
                rk[sa[i]] = p;
            } else {
                rk[sa[i]] = ++p;
            }
        }

        m = p;             // 下一轮桶的大小只需到当前最大 rk 值
        if (m == n) break; // 提前剪枝
    }
}
```



**首先第一步，初始化，每一步的 rk 就是其字符对应的 ASCII 码**
同时填补对应 sa 。

```cpp
    // 1. 初始化 w = 1 的情况 (按照单字符排序)
    for (int i = 1; i <= n; ++i) {
        rk[i] = s[i - 1];
        cnt[rk[i]]++;
    }
    for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];
    for (int i = n; i >= 1; --i) sa[cnt[rk[i]]--] = i;

```


**接下来，进入循环**

**(A) 更新 px**
**对于后缀起点索引范围在 \[n - w + 1, n] 范围内后缀，他们的后 w 个字符为空串，字典序最小，先进入 px 队列。**

**对于不会超出范围的数组，我们直接根据 rank : i 从低到高遍历 sa, i 即是从 sa\[i] - w （如果存在） 起始的长度为为 2w 的字符串的第二顺位的优先级**。

```cpp
        // ---- 步骤 A: 按第二关键字生成 px ----
        int p = 0;
        for (int i = n - w + 1; i <= n; ++i) px[++p] = i;
        for (int i = 1; i <= n; ++i) {
            if (sa[i] > w) px[++p] = sa[i] - w;
        }

```


**(B) 更新 sa**

**采用计数排序，每一轮，清空桶，填入桶，计算前缀和，然后依次填入**

```cpp
for (int i = 1; i <= m; ++i) cnt[i] = 0;             // 清空桶
for (int i = 1; i <= n; ++i) cnt[rk[px[i]]]++;        // 统计第一关键字频率
for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];   // 前缀和计算排名范围
// 注意：倒序遍历以保证排序稳定性（第二关键字大的后放）
for (int i = n; i >= 1; --i) sa[cnt[rk[px[i]]]--] = px[i];
```

**其中**
```cpp
for (int i = 1; i <= n; ++i) cnt[rk[px[i]]]++;        // 统计第一关键字频率
```

**可以换成**
```cpp
for (int i = 1; i <= n; ++i) cnt[rk[i]++;        // 统计第一关键字频率
```

**因为 px\[i] 只是 1 - n 按照第二优先级的一个全排列，本质上还是按照 1 - n 的第一优先级统计频次。**

**但是**
```cpp
// 注意：倒序遍历以保证排序稳定性（第二关键字大的后放）
for (int i = n; i >= 1; --i) sa[cnt[rk[px[i]]]--] = px[i];
```

**必须要按照 px\[i] 来，因为要保证不破坏基数排序的稳定性，第二优先级从高到低填入**

**注意这里的 cnt 累加起来的和一定是 n，累减的过程中保证了 sa 的索引是互不相同的。**
**（但依旧正如同之前所说，rank 是有可能重复的。）**


**(C) 更新 rk**

为了更新 rk ，我们需要根据  sa 从小到大遍历排名。同时，如果当前位置的两个数和前一个位置的两个数一模一样，那就不应该增加排名


```cpp
        // ---- 步骤 C: 重新计算 rk ----
        for (int i = 1; i <= n; ++i) old_rk[i] = rk[i];
        p = 0;
        for (int i = 1; i <= n; ++i) {
            if (old_rk[sa[i]] == old_rk[sa[i - 1]] &&
                old_rk[sa[i] + w] == old_rk[sa[i - 1] + w]) {
                rk[sa[i]] = p;
            } else {
                rk[sa[i]] = ++p;
            }
        }
```



**最后，如果已经到达了最终状态，剪枝**

```cpp
        m = p;             // 下一轮桶的大小只需到当前最大 rk 值
        if (m == n) break; // 提前剪枝
```





## 例题：QOJ 17784 Card Game


![[Pasted image 20260727203803.png]]



### 题解



假设当前未处理的卡牌区间为 $S[L \dots R]$：

1. **显而易见的贪心**：
    
    - 如果 $S[L] < S[R]$，毫无疑问选 $S[L]$（$L \leftarrow L + 1$）。
        
    - 如果 $S[L] > S[R]$，毫无疑问选 $S[R]$（$R \leftarrow R - 1$）。
        
2. **关键难点：当 $S[L] == S[R]$ 时怎么选？**
    
    - 假设 $S[L] = S[R] = \text{'C'}$，我们拿了左边的 $\text{'C'}$ 后，下一个面临的选择是比较 $S[L+1]$ 和 $S[R]$；如果拿了右边的 $\text{'C'}$，下一个面临的是比较 $S[L]$ 和 $S[R-1]$。
        
    - **本质推导**：顺着这个逻辑推下去，选左边还是右边，取决于**从 $L$ 往右看**与**从 $R$ 往左看**，哪一侧能更快遇到更小的字符。
        
    - **性质结论**：比较子串 $S[L \dots R]$ 与其**翻转字符串** $(S[L \dots R])^R$ 的字典序：
        
        - 若 $S[L \dots R] < (S[L \dots R])^R$，则选择 **$L$**；
            
        - 若 $S[L \dots R] > (S[L \dots R])^R$，则选择 **$R$**；
            
        - 若 $S[L \dots R] == (S[L \dots R])^R$（即原区间本身是个回文串），选 $L$ 或 $R$ 完全等价，随意选一边即可。



将原字符串 $S$ 和翻转串 $S^R$ 用分隔符拼接成新串：

$$T = S + \text{'\#'} + S^R$$

为 $T$ 构建 **后缀数组（SA）**，求出各后缀的字典序排名 `rank` 数组。

- $S[L \dots R]$ 的字典序等价于 $T$ 中从位置 $L$ 开始的后缀；
    
- $(S[L \dots R])^R$ 的字典序等价于 $T$ 中从 $S^R$ 对应位置开始的后缀；
    
- 每次比较平局时，直接对比两个后缀的 `rank` 值即可，单次判定时间降至 **$O(1)$**。
    
- **总复杂度**：$O(N \log N)$ 或 $O(N)$。




### Code:



```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

const int maxN = 5e5 * 2;
char input[maxN + 10];

int rk[maxN + 10];
int sa[maxN + 10];
int old_rk[maxN * 2 + 10];
int cnt[maxN + 10];
int px[maxN + 10];
int n;

void pre(int n) {
    for (int i = 1; i <= n; i++) {
        rk[i] = input[i];
    }
    int m = 128;

    for (int i = 0; i <= m; i++) cnt[i] = 0;
    for (int i = 1; i <= n; i++) cnt[rk[i]]++;
    for (int i = 1; i <= m; i++) cnt[i] += cnt[i - 1];
    int p = 0;
    for (int i = n; i >= 1; i--) sa[cnt[rk[i]]--] = i;

    for (int w = 1; w; w *= 2) {
        int cur = 0;
        for (int i = n - w + 1; i <= n; i++) { cur++; px[cur] = i; }
        for (int i = 1; i <= n; i++) {
            if (sa[i] <= w) continue;
            cur++; px[cur] = sa[i] - w;
        }

        for (int i = 0; i <= m; i++) cnt[i] = 0;
        for (int i = 1; i <= n; i++) cnt[rk[px[i]]]++;
        for (int i = 1; i <= m; i++) cnt[i] += cnt[i - 1];
        for (int i = n; i >= 1; i--) sa[cnt[rk[px[i]]]--] = px[i];

        for (int i = 1; i <= n; i++) old_rk[i] = rk[i];
        int p = 0;
        for (int i = 1; i <= n; i++) {
            if (old_rk[sa[i]] == old_rk[sa[i - 1]] &&
                old_rk[sa[i] + w] == old_rk[sa[i - 1] + w]) {
                rk[sa[i]] = p;
            }
            else {
                rk[sa[i]] = ++p;
            }
        }

        m = p;
        if (m == n) break;
    }


}


void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
    }
    input[n + 1] = '#';

    for (int i = n + 2, j = n; j >= 1; i++, j--) {
        input[i] = input[j];
    }

    pre(2 * n + 1);

    int head = 1;
    int end = n;
    while (head <= end) {
        if (input[head] < input[end]) { cout << input[head]; head++; }
        else if (input[end] < input[head]) { cout << input[end]; end--; }
        else {
            if (rk[head] < rk[2 * n + 2 - end]) { cout << input[head]; head++; }
            else { cout << input[end]; end--; }
        }
    }
    cout << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    solve();
    return 0;


}




```












