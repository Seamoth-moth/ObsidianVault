

```cpp
struct StringHash {
    int B = 131;
    int M = 1e9 + 7;
    int n = 0;
    vector<int> h, p;

    StringHash() {}
    StringHash(int base, int mod) : B(base), M(mod) {}

    void init(int base, int mod) {
        B = base;
        M = mod;
    }

    void build(const string& s) {
        n = s.size();
        h.assign(n + 1, 0);
        p.assign(n + 1, 1);
        for (int i = 1; i <= n; i++) {
            p[i] = 1LL * p[i - 1] * B % M;
            h[i] = (1LL * h[i - 1] * B + s[i - 1]) % M;
        }
    }

    void build(const string& s, int base, int mod) {
        init(base, mod);
        build(s);
    }

    int get(int l, int r) const {
        int res = (h[r] - 1LL * h[l - 1] * p[r - l + 1]) % M;
        if (res < 0) res += M;
        return res;
    }
};
```



**一、 变量含义与空间开数说明**

- **`B`**：哈希进制 Base，默认 `131`，可通过构造函数或 `init` 自定义。
    
- **`M`**：哈希模数 Mod，默认 `1e9 + 7`，可通过构造函数或 `init` 自定义。
    
- **`n`**：当前被预处理的字符串长度。
    
- **`h`**：前缀哈希数组，空间开 **`n + 1`**。$h[i]$ 表示前缀 $S[1 \dots i]$ 的哈希值（$h[0] = 0$ 为边界）。
    
- **`p`**：Base 幂次数组，空间开 **`n + 1`**。$p[i]$ 表示 $B^i \bmod M$（$p[0] = 1$）。




**二、 代码逐行深度解析**

**1. 结构体声明与构造函数**

```cpp
struct StringHash {
    int B = 131;
    int M = 1e9 + 7;
    int n = 0;
    vector<int> h, p;

    StringHash() {}
    StringHash(int base, int mod) : B(base), M(mod) {}
```

- **成员缺省值**：在类内直接给出默认的 $B$ 与 $M$，使用时若不传参即可采用最常用的缺省参数。
    
- **`vector<int> h, p`**：采用动态数组，相较于静态数组能更好适配多串或动态字符串，按需开辟内存空间，避免浪费。
    
- **构造函数**：提供默认无参构造与带参初始化，方便根据不同需求声明对象。


**2. 状态初始化与前缀构建**

```cpp
    void init(int base, int mod) {
        B = base;
        M = mod;
    }
```

- **`init(base, mod)`**：显式重置进制与模数，支持在同一对象上复用并更换哈希参数。

```cpp
    void build(const string &s) {
        n = s.size();
        h.assign(n + 1, 0);
        p.assign(n + 1, 1);
```

- **`n = s.size()`**：读取 `std::string` 实际长度。
    
- **`h.assign(n + 1, 0)`**：重新分配 $n+1$ 大小的空间，初始化为 0。保证 $h[0] = 0$ 充当空前缀。
    
- **`p.assign(n + 1, 1)`**：重新分配 $n+1$ 大小的空间，初始化 $p[0] = B^0 = 1$。

```cpp
        for (int i = 1; i <= n; i++) {
            p[i] = 1LL * p[i - 1] * B % M;
            h[i] = (1LL * h[i - 1] * B + s[i - 1]) % M;
        }
    }
```

- **`for (int i = 1; i <= n; i++)`**：采用 **1-based** 视角遍历字符串的前缀长度。
    
- **`p[i] = 1LL * p[i - 1] * B % M`**：递推预处理 $B^i \bmod M$。乘法前加 **`1LL`** 强制提升为 `long long` 运算，防止乘积超出 32 位 `int` 上限。
    
- **`h[i] = (1LL * h[i - 1] * B + s[i - 1]) % M`**：前缀哈希递推。把上一阶段的前缀哈希值乘以 $B$（相当于高位左移），再加上当前新字符 $s[i-1]$ 的 ASCII 码值取模。（注意：传入的 `std::string` 是 0-based，因此第 $i$ 个字符对应 `s[i - 1]`）。


```cpp
    void build(const string &s, int base, int mod) {
        init(base, mod);
        build(s);
    }
```

- **便捷重载**：将参数设置与前缀表构建合二为一，一步到位完成预处理。

**3. 子串哈希查询 `get(int l, int r)`**

```cpp
    int get(int l, int r) const {
        int res = (h[r] - 1LL * h[l - 1] * p[r - l + 1]) % M;
        if (res < 0) res += M;
        return res;
    }
```

- **核心数学公式**：
    
    - 前缀 $h[r]$ 包含了 $S[1 \dots r]$ 的高位信息；
        
    - 前缀 $h[l - 1]$ 包含了 $S[1 \dots l-1]$ 的高位信息；
        
    - 为了在相减时抵消掉前 $l-1$ 个字符，需要将 $h[l-1]$ 乘以 $B^{r - (l - 1)} = B^{r - l + 1}$ 进行高位对齐：
        
        $$\text{Hash}(S[l \dots r]) = \left( h[r] - h[l - 1] \times B^{r - l + 1} \right) \bmod M$$
        
- **`1LL * h[l - 1] * p[r - l + 1]`**：调用预处理的 $p$ 数组，利用 `1LL` 确保乘积在 `long long` 范围计算，避免截断溢出。
    
- **`if (res < 0) res += M;`**：由于 C++ 中负数对正数取模结果仍可能为负，相减后若 `res < 0`，直接加一个模数 $M$ 将其修正到标准非负区间 $[0, M - 1]$。此写法比 `(res % M + M) % M` 少一次硬件取模指令，常数更优。
















