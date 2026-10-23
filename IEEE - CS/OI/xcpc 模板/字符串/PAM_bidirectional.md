

**`PAM_bidirectional`（双向回文自动机 / 双端 PAM）** 是一种支持在字符串 **前端（`push_front`）和后端（`push_back`）** 都能以 $O(1)$ 均摊复杂度插入字符的高级数据结构。

### 核心设计与原理

传统 PAM 只维护一个 `now` 指针记录**最长回文后缀**。而双向 PAM 允许双端扩展，需要同时维护两个方向的状态：

- **双指针维护**：
    
    - **`last_back`**：指向当前整个字符串的**最长回文后缀（LPS）**。
        
    - **`last_front`**：指向当前整个字符串的**最长回文前缀（LPP）**。
        
- **双端双向数组**：
    
    - 使用类似 deque 的字符数组（或左右留足 buffer 的字符数组），支持 `s[L]` 和 `s[R]` 的双向写入。
        
- **边界重合（整串回文）处理**：
    
    - 当插入一个新字符后，如果新形成的回文串长度恰好**等于当前整个字符串的总长度**（即 $len[u] == R - L + 1$），说明此时整个串就是一个大回文串。
        
    - 此时，**`last_front` 和 `last_back` 必须同时强制更新为当前新节点 $u$**。




```cpp
// 之前 PAM 的板子中，通过设置位置 0 为哨兵节点，因此不需要限制范围
// 本板子采用 while 循环中限制范围的做法来规避风险
struct PAM_bidirectional {
    int ch[N][26], len[N], fail[N], tot = 1;
    int last_front = 1, last_back = 1; // 维护前后端指针
    char s[N * 2];                      // 双向字符数组，首尾留足 buffer
    int L = N, R = N - 1;               // 初始指针居中
    
    void init() {
        fail[0] = 1; len[1] = -1;
    }

    // 后端插入 (push_back)
    void push_back(char c) {
        s[++R] = c;
        int v = c - 'a', p = last_back;
        while (s[R - len[p] - 1] != s[R]) p = fail[p];
        
        if (!ch[p][v]) {
            int cur = ++tot, j = fail[p];
            len[cur] = len[p] + 2;
            while (s[R - len[j] - 1] != s[R]) j = fail[j];
            fail[cur] = ch[j][v];
            ch[p][v] = cur;
        }
        last_back = ch[p][v];
        
        // 特殊判断：如果整串本身变成了回文串，同步更新 last_front
        if (len[last_back] == R - L + 1) last_front = last_back;
    }

    // 前端插入 (push_front)
    void push_front(char c) {
        s[--L] = c;
        int v = c - 'a', p = last_front;
        // 注意：前端匹配比较的是 s[L + len[p] + 1]
        while (s[L + len[p] + 1] != s[L]) p = fail[p];
        
        if (!ch[p][v]) {
            int cur = ++tot, j = fail[p];
            len[cur] = len[p] + 2;
            while (s[L + len[j] + 1] != s[L]) j = fail[j];
            fail[cur] = ch[j][v];
            ch[p][v] = cur;
        }
        last_front = ch[p][v];
        
        // 特殊判断：如果整串本身变成了回文串，同步更新 last_back
        if (len[last_front] == R - L + 1) last_back = last_front;
    }
};
```


**一、 变量含义与空间开数说明**

- **`N`**：单向允许插入的最大字符数。
    
- **`s[N * 2]`（开 2 倍空间）**：双向 PAM 的字符存储区。因为需要同时向左（前端）和向右（后端）扩展，为了防止下标溢出，将初始指针居中在 `N` 处，左右两边各自保留大小为 $N$ 的 buffer，因此数组空间必须开到 **`N * 2`**。
    
- **`L = N, R = N - 1`**：双端队列指针，分别指向当前字符串的左边界和右边界（初始为空，此时 $R - L + 1 = 0$）。
    
- **`last_back`**：指向当前整个字符串的最长回文后缀（LPS）节点编号。
    
- **`last_front`**：指向当前整个字符串的最长回文前缀（LPP）节点编号。
    
- **`tot = 1`**：PAM 节点总数（包含 `0` 号偶根和 `1` 号奇根）。
    
- **`ch[u][v], len[u], fail[u]`**：常规 PAM 结构，分别为节点 $u$ 的转移边、回文长度与失配指针。
    

**二、 代码逐行深度解析**

**1. 初始化与定义**


```cpp
void init() {
    fail[0] = 1; len[1] = -1;
}
```

- **`fail[0] = 1, len[1] = -1`**：与常规 PAM 一致，偶根（0）的 `fail` 指向奇根（1），奇根长度设为 -1。
    

**2. 后端插入 `push_back(char c)`**


```cpp
void push_back(char c) {
    s[++R] = c;
    int v = c - 'a', p = last_back;
    while (R - len[p] - 1 < L || s[R - len[p] - 1] != s[R]) p = fail[p];
```

- **`s[++R] = c`**：在右侧插入字符，更新右边界 `R`。
    
- **`while(s[R - len[p] - 1] != s[R])`**：从 `last_back` 开始沿 `fail` 链跳跃，寻找能与右端新字符 `s[R]` 匹配的回文后缀。匹配字符的位置是 `R - len[p] - 1`。

```cpp
    if (!ch[p][v]) {
        int cur = ++tot, j = fail[p];
        len[cur] = len[p] + 2;
        while (R - len[j] - 1 < L || s[R - len[j] - 1] != s[R]) j = fail[j];
        fail[cur] = ch[j][v];
        ch[p][v] = cur;
    }
    last_back = ch[p][v];
```

- **常规节点创建**：若该回文串不存在，新建节点 `cur`，递归找 `fail` 指针并建边，更新 `last_back` 指向当前串的最长回文后缀。


```cpp
    if (len[last_back] == R - L + 1) last_front = last_back;
}
```

- **双端同步核心点**：若新形成的最长回文后缀长度 `len[last_back]` 恰好等于当前整个字符串的总长度 `R - L + 1`，说明**此时整个字符串本身构成了一个大回文串**。此时，整个串的最长回文前缀与最长回文后缀完全重合，必须**强行把 `last_front` 也更新为 `last_back`**，避免前端指针失效。
    

**3. 前端插入 `push_front(char c)`**

```cpp
void push_front(char c) {
    s[--L] = c;
    int v = c - 'a', p = last_front;
    while (L + len[p] + 1 > R || s[L + len[p] + 1] != s[L]) p = fail[p];
```

- **`s[--L] = c`**：在左侧插入字符，更新左边界 `L`。
    
- **`while(s[L + len[p] + 1] != s[L])`（对称几何匹配）**：
    
    - 指针 $p$ 代表的回文前缀位于区间 $[L+1 \dots L+\text{len}[p]]$。
        
    - 若要与新插入的 $s[L]$ 形成更长回文串，需要比较右侧对称位置的字符 $s[L + \text{len}[p] + 1]$。
        
    - 当跳到奇根 $p=1$（$\text{len}[1]=-1$）时，$L + (-1) + 1 = L$，即比较 $s[L] \neq s[L]$ 恒假，保证循环能正确停在奇根。

```cpp
    if (!ch[p][v]) {
        int cur = ++tot, j = fail[p];
        len[cur] = len[p] + 2;
        while (L + len[j] + 1 > R || s[L + len[j] + 1] != s[L]) j = fail[j];
        fail[cur] = ch[j][v];
        ch[p][v] = cur;
    }
    last_front = ch[p][v];
```

- **前向节点创建**：结构与后端对称，`last_front` 更新为当前串的最长回文前缀节点。

```cpp
    if (len[last_front] == R - L + 1) last_back = last_front;
}
```

- **对称同步**：若前端插入后整个串变成了回文串（`len[last_front] == R - L + 1`），则同步将 `last_back` 更新为 `last_front`。
    

**三、 复杂度**

根据势能分析，虽然在前端和后端交替插入时可能会造成部分状态的重跳，但由于状态节点总数不会超过总插入字符数 $Q$，且当整串变成回文串时进行了双指针同步，因此双端插入的均摊时间复杂度依然保持在 **$O(1)$**（总复杂度 **$O(Q)$**）。
















