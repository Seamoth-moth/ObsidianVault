

```cpp
#include <vector>
#include <iostream>

using namespace std;

const long long MOD = 1e9 + 7;

long long power(long long base, long long exp) {
    long long res = 1;
    base %= MOD;
    while (exp > 0) {
        if (exp & 1) res = (res * base) % MOD;
        base = (base * base) % MOD;
        exp >>= 1;
    }
    return res;
}

long long modInverse(long long n) {
    return power(n, MOD - 2);
}

// 输入序列 s，返回最短递推式的系数向量 C
// 使得 s[i] = sum_{j=0}^{L-1} C[j] * s[i - 1 - j]
vector<long long> berlekampMassey(const vector<long long>& s) {
    vector<long long> C, B; // C 为当前模型，B 为历史救星模型
    int L = 0, m = -1;
    long long dm = 0;

    for (int k = 0; k < (int)s.size(); ++k) {
        // 1. 计算残差 d_k
        long long dk = s[k];
        for (int i = 0; i < L; ++i) {
            dk = (dk - C[i] * s[k - 1 - i] % MOD + MOD) % MOD;
        }

        if (dk == 0) continue; // 预测准确，跳过

        // 2. 保存当前 C 用于后续可能的更新
        vector<long long> oldC = C;
        long long shift = k - m;

        // 3. 构造修正补丁并更新 C
        if (C.size() <  B.size() + shift) C.resize(B.size() + shift, 0);

        long long scale = dk * modInverse(dm) % MOD;
        
        // 抵消误差：C_new = C - scale * (x^{shift} * (1 - B))
        C[shift - 1] = (C[shift - 1] + scale) % MOD;
        for (int i = 0; i < (int)B.size(); ++i) {
            C[shift + i] = (C[shift + i] - scale * B[i] % MOD + MOD) % MOD;
        }

        // 4. 判断是否更新阶数 L 及历史最优状态 B
        // k + 1 - L 等价于 K - (m - B.size() + 1) + 1 = k - m + B.size()
        if (k + 1 - L > L) {
            L = k + 1 - L;
            B = oldC;
            m = k;
            dm = dk;
        }
    }
    return C;
}
```





**一、 基础数学工具（快速幂与逆元）**

```cpp
const long long MOD = 1e9 + 7;

long long power(long long base, long long exp) {
    long long res = 1;
    base %= MOD;
    while (exp > 0) {
        if (exp & 1) res = (res * base) % MOD;
        base = (base * base) % MOD;
        exp >>= 1;
    }
    return res;
}

long long modInverse(long long n) {
    return power(n, MOD - 2);
}
```

- **`power`**：标准模意义快速幂，在 $O(\log \text{exp})$ 内计算 $(base^{exp}) \bmod MOD$。

- **`modInverse`**：基于费马小定理（$n^{MOD-1} \equiv 1 \pmod{MOD}$），计算 $n$ 的乘法逆元 $n^{-1} \equiv n^{MOD-2} \pmod{MOD}$，用于处理后续残差修正时的模意义除法。
   

**二、 状态变量初始化**

```cpp
vector<long long> berlekampMassey(const vector<long long>& s) {
    vector<long long> C, B; 
    int L = 0, m = -1;
    long long dm = 0;
```

- **`C`**：当前维护的递推系数向量。$C[i]$ 表示关系 $s[k] \approx \sum C[i] \cdot s[k - 1 - i]$。
- **`B`**：历史上**上一次导致阶数 $L$ 增加**时的递推系数向量。
- **`L`**：当前递推式的最小阶数（即已知递推关系依赖的前项个数）。    
- **`m`**：上一次导致阶数 $L$ 增加的位置索引（对应输入序列 `s` 的下标）。
- **`dm`**：上一次在位置 `m` 产生预测失效时的残差（偏差值 $d_m$）。

**三、 序列增量遍历与残差计算**

```cpp
    for (int k = 0; k < (int)s.size(); ++k) {
        // 1. 计算残差 d_k
        long long dk = s[k];
        for (int i = 0; i < L; ++i) {
            dk = (dk - C[i] * s[k - 1 - i] % MOD + MOD) % MOD;
        }

        if (dk == 0) continue; // 预测准确，跳过
```

- **`for (int k = 0...)`**：从左到右依次扫描输入的已知项 $s[k]$。
- **`dk` 的计算**：用当前递推模型 `C` 去“预测”第 $k$ 项的值。$d_k = s[k] - \sum_{i=0}^{L-1} C[i] \cdot s[k - 1 - i]$。
- **`if (dk == 0) continue;`**：若偏差为 0，说明当前递推模型能够完美推导 $s[k]$，无需修正，直接测试下一项。

**四、 模型修正（构造抵消补丁）**

```cpp
        // 2. 保存当前 C 用于后续可能的更新
        vector<long long> oldC = C;
        long long shift = k - m;

        // 3. 构造修正补丁并更新 C
        if (C.size() < B.size() + shift) C.resize(B.size() + shift, 0);

        long long scale = dk * modInverse(dm) % MOD;
        
        // 抵消误差：C_new = C - scale * (x^{shift} * (1 - B))
        C[shift - 1] = (C[shift - 1] + scale) % MOD;
        for (int i = 0; i < (int)B.size(); ++i) {
            C[shift + i] = (C[shift + i] - scale * B[i] % MOD + MOD) % MOD;
        }
```

- **`oldC = C`**：备份修改前的 `C`。如果本次修正导致阶数 $L$ 增加，`oldC` 将作为新的历史基准 `B` 保存下来。
	  
- **`shift = k - m`**：当前失效位置 $k$ 与历史失效位置 $m$ 的位移量。将历史模型右移 `shift` 位即可对齐到当前位置。
    
- **`scale = dk * modInverse(dm)`**：计算缩放因子 $\text{scale} = \frac{d_k}{d_m}$。历史模型在位置 $m$ 的误差是 $d_m$，乘以该因子后在位置 $k$ 产生的误差正好等于 $d_k$。
    
- **`C[shift - 1] += scale` 与 `for` 循环**：
    
    - 在多项式表示中，构造的补丁多项式为 $\text{scale} \cdot x^{shift} \cdot (1 - \sum B[i] x^{i+1})$。
        
    - `C[shift - 1]` 加上 `scale` 对应补丁中的常数项 $1$；
        
    - `C[shift + i]` 减去 `scale * B[i]` 对应减去历史模型 $B$ 的项。
        
    - 最终相减后，新模型在位置 $k$ 的残差刚好被精确抵消为 $0$。

**五、 阶数更新与历史状态切换**


```cpp
        // 4. 判断是否更新阶数 L 及历史最优状态 B
        if (k + 1 - L > L) {
            L = k + 1 - L;
            B = oldC;
            m = k;
            dm = dk;
        }
    }
    return C;
}
```

- **`if (k + 1 - L > L)`**：判定修正后的新阶数（$k + 1 - L$）是否超过了原阶数 $L$。根据线性代数极小多项式理论，只有当新约束需要的阶数大于旧阶数时，才属于“打破瓶颈”的硬约束。
    
- **`L = k + 1 - L`**：更新最小阶数 $L$ 为更大的新值。
    
- **`B = oldC; m = k; dm = dk;`**：更新历史救星节点。将本次修改前的 `oldC` 存为新的 `B`，并记录此时的位置 $k$ 与残差 $d_k$，供后续更远的失效节点作为参考基准。
    
- **`return C`**：遍历完毕后，返回求出的最短递推系数向量。