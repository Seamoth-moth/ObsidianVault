
关于 NTT 的部分，详见 NTT 章节。

**NTT 对于已经求出来的 A B 进行卷积是很方便的，但是，**
**当序列 $f$ 的递推式形如：**

$$f_i = \sum_{j=1}^{i} f_{i-j} g_j \quad (f_0 \text{ 已知})$$

**或者写成生成函数形式 $F(x) = 1 + F(x)G(x)$ 时，由于计算第 $i$ 项 $f_i$ 必须依赖前面已算出的 $f_0, f_1, \dots, f_{i-1}$，无法直接对整条序列做一次全局 NTT，此时即可使用分治 NTT 在 $O(N \log^2 N)$ 时间内求解。**




### 核心思想（CDQ 分治 + NTT）


分治 NTT 的核心在于**利用分治保证计算顺序，利用 NTT 加速跨区间转移**：

1. **分**：将区间 $[L, R]$ 划分为左半部分 $[L, \text{mid}]$ 和右半部分 $[\text{mid}+1, R]$（其中 $\text{mid} = \lfloor (L+R)/2 \rfloor$）。
    
2. **治（左半）**：先递归调用 `solve(L, mid)`，完整计算出左半区间的 $f[L \dots \text{mid}]$。
    
3. **转移（跨区间贡献）**：利用已知的 $f[L \dots \text{mid}]$ 计算其对右半区间 $f[\text{mid}+1 \dots R]$ 的贡献。这部分贡献的本质是 $f[L \dots \text{mid}]$ 与 $g[1 \dots R-L]$ 的多项式卷积，可用一次 NTT 批量累加。
    
4. **治（右半）**：递归调用 `solve(mid + 1, R)`，计算右半区间。
    

### 详细算法流程

定义递归函数 `CDQ_NTT(L, R)`，初始调用 `CDQ_NTT(0, N-1)`：

1. **边界条件**：若 $L = R$，说明 $f_L$ 的所有历史贡献已累加完毕，直接返回（若 $L=0$ 需初始化 $f_0$）。
    
2. **划分**：$\text{mid} = \lfloor (L+R)/2 \rfloor$。
    
3. **递归左区间**：调用 `CDQ_NTT(L, mid)`。
    
4. **计算左对右的贡献**：
    
    - 构建多项式 $A$：取 $A[k] = f_{L+k}$（$0 \le k \le \text{mid}-L$）。
        
    - 构建多项式 $B$：取 $B[k] = g_{k+1}$（$0 \le k < R-L$）。
        
    - 将 $A$ 与 $B$ 补零扩展至 $2^{\lceil \log_2(\vert{}A\vert{}+\vert{}B\vert{}-1) \rceil}$ 长度，执行 **NTT 点值相乘 + INTT**。
        
    - 将卷积结果 $C = A * B$ 的贡献更新到右区间：对于 $\text{mid}+1 \le i \le R$，将 $C[i - L - 1]$ 累加到 $f_i$。
        
5. **递归右区间**：调用 `CDQ_NTT(mid + 1, R)`。
    

### 复杂度分析

- **时间复杂度**：
    
    递归树深度为 $O(\log N)$。在第 $d$ 层有 $2^d$ 个子问题，每个子问题的区间长度为 $M = N / 2^d$，做一次长度为 $O(M)$ 的 NTT 需要耗时 $O(M \log M)$。
    
    每层总耗时为 $2^d \times O\left(\frac{N}{2^d} \log \frac{N}{2^d}\right) = O(N \log N)$。
    
    全过程总时间复杂度为：
    
    $$T(N) = 2T(N/2) + O(N \log N) = O(N \log^2 N)$$
    
- **空间复杂度**：$O(N)$，仅需存储序列 $f, g$ 以及 NTT 所需的临时缓冲区。
    

### 与多项式求逆的对比

|**特性**|**分治 NTT**|**多项式求逆 (Polynomial Inversion)**|
|---|---|---|
|**算法原理**|CDQ 分治 + 离线卷积|倍增法 / 牛顿迭代|
|**时间复杂度**|$O(N \log^2 N)$|$O(N \log N)$|
|**代码实现**|结构直观，易于编写和调试|边界及临时数组管理较复杂|
|**适用范围**|适用于转移系数 $g$ 包含位置限制、或存在动态在线计算依赖的情况|适用于标准的 $F(x) = \frac{1}{1-G(x)}$ 封闭形式|






## 例题：QOJ 9042 Fast Bogosort


![[Pasted image 20261029210939.png]]



### 题解：


**对于这类问题，我们希望规范其断点。这种思路已经养成了，很好。
定义 dp\[l] 为长度为 l 的不可再分割的区间的个数。**
**容易发现递推式 dp\[n] = n! - sigma(k = 1 -> n - 1) * dp\[k] * (n - k)!** 

接下来考虑如何计算答案。定义 f\[i] 为一个纯随机的排列按照题目算法执行所需的期望 shuffle 次数。 f\[0] = f\[1] = 1

考虑枚举每一个左端点。对于每一个最靠左的端点区间，如果长度不为1，那么需要执行一次 shuffle，然后递归到子问题。对于每一个靠右的区间，等价于完全随机，因此直接采用对应的 f 值。于是有递推式：

**f\[n] = sigma(k = 1 -> n) dp\[k] * (n - k)! * rev\[n!] * (\[k > 1] + f\[k] + f\[n - k])**

采用分治 NTT ，可以在 O(n * logN ^ 2) 时间内解决。

实现细节比较多。


### Code：


```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;

vector<int> omega[25];
const int maxN = 4e5;
static int prepared = 1;
const long long mod = 998244353;

long long quick(long long base, long long pow) {
    if (pow == 0) return 1;
    if (pow == 1) return base;
    auto res = quick(base, pow / 2);
    res = res * res % mod;
    if (pow & 1) res = res * base % mod;
    return res;
}

void ntt_init(int n) {
    if (n <= prepared) return;
    for (int k = prepared * 2, d = __builtin_ctz(prepared); k <= n; k *= 2, d++) {
        omega[d].resize(k + 1);
        int wn = quick(3, (mod - 1) / k), tmp = 1;
        for (int i = 0; i <= k; i++) {
            omega[d][i] = tmp;
            tmp = 1ll * tmp * wn % mod;
        }
    }
    prepared = n;
}

void ntt(int* c, int n, int tp) {
    static unsigned long long a[maxN + 10];
    for (int i = 0; i < n; i++) a[i] = c[i];
    for (int i = 1, j = 0; i < n - 1; i++) {
        int k = n; do j ^= (k >>= 1); while (j < k);
        if (i < j) swap(a[i], a[j]);
    }
    for (int k = 1, d = 0; k < n; k *= 2, d++) {
        if (d == 16) for (int i = 0; i < n; i++) a[i] %= mod;
        for (int i = 0; i < n; i += k * 2) {
            for (int j = 0; j < k; j++) {
                int w = omega[d][(tp > 0) ? j : k * 2 - j];
                unsigned long long u = a[i + j], v = w * a[i + j + k] % mod;
                a[i + j] = u + v;
                a[i + j + k] = u + mod - v;
            }
        }
    }
    if (tp > 0) for (int i = 0; i < n; i++) c[i] = a[i] % mod;
    else {
        int inv = quick(n, mod - 2);
        for (int i = 0; i < n; i++) c[i] = a[i] * inv % mod;
    }
}

vector<int> a;
vector<int> b;

void conduct_ntt() {
    int need = a.size() + b.size() - 1;
    int n = 1; while (n < need) n <<= 1;
    a.resize(n, 0); b.resize(n, 0); ntt_init(n);
    ntt(a.data(), n, 1); ntt(b.data(), n, 1);
    for (int i = 0; i < n; i++) a[i] = 1ll * a[i] * b[i] % mod;
    ntt(a.data(), n, -1);
    a.resize(need);
}

long long fact[maxN + 10];
long long rev[maxN + 10];
long long dp[maxN + 10];
long long sum[maxN + 10];
long long ans[maxN + 10];
int n;

void solve_dp_ntt(int l, int r) {
    if (l == r) return;
    int mid = (l + r) / 2;
    solve_dp_ntt(l, mid);
    a.clear(); b.clear();
    for (int i = l; i <= mid; i++) {
        a.push_back(dp[i]);
    }
    for (int i = 1; i <= r - l; i++) {
        b.push_back(fact[i]);
    }
    conduct_ntt();
    for (int i = mid - l, c = mid + 1; c <= r; c++, i++) {
        dp[c] = (dp[c] - a[i] + mod) % mod;
    }
    solve_dp_ntt(mid + 1, r);
}

void solve_ans_ntt(int l, int r) {
    if (l == r) {
        long long tmp = ((1ll - 1ll * rev[l] * dp[l]) % mod + mod) % mod;
        ans[l] = ans[l] * quick(tmp, mod - 2) % mod;
        return;
    }
    int mid = (l + r) / 2;
    solve_ans_ntt(l, mid);
    a.clear(); b.clear();
    for (int i = l; i <= mid; i++) {
        a.push_back(dp[i] * ans[i] % mod);
    }
    for (int i = 1; i <= r - l; i++) {
        b.push_back(fact[i]);
    }
    conduct_ntt();
    for (int i = mid + 1, c = mid - l; i <= r; c++, i++) {
        ans[i] += 1ll * rev[i] * (a[c]);
        ans[i] %= mod;
    }
    a.clear(); b.clear();
    for (int i = l; i <= mid; i++) {
        a.push_back(ans[i] * fact[i] % mod);
    }
    for (int i = 1; i <= r - l; i++) {
        b.push_back(dp[i]);
    }
    conduct_ntt();
    for (int i = mid + 1, c = mid - l; i <= r; c++, i++) {
        ans[i] += 1ll * rev[i] * (a[c]);
        ans[i] %= mod;
    }
    solve_ans_ntt(mid + 1, r);
}

void pre() {
    fact[0] = 1;
    for (int i = 1; i <= maxN; i++) {
        fact[i] = fact[i - 1] * i % mod;
    }
    rev[maxN] = quick(fact[maxN], mod - 2);
    for (int i = maxN - 1; i >= 0; i--) {
        rev[i] = rev[i + 1] * (i + 1) % mod;
    }
    int limit = 100000;
    for (int i = 1; i <= limit; i++) dp[i] = fact[i];
    solve_dp_ntt(1, limit);
    // for (int i = 1; i <= limit; i++) sum[i] = dp[i] + sum[i - 1];
    for (int i = 1; i <= limit; i++) { ans[i] = rev[i] * ((fact[i] - fact[i - 1] + mod) % mod) % mod; }
    solve_ans_ntt(1, limit);
    // for (int i = 1; i <= 10; i++) {
    //     cout << ans[i] << ' ';
    // }
    // cout << endl;
}

int input[maxN + 10];
int cnt[maxN + 10];

void solve() {
    cin >> n;
    // for (int i = 1; i <= 10; i++) {
    //     cout << dp[i] << ' ';
    // }
    // cout << endl;
    for (int i = 1; i <= n; i++) cin >> input[i];
    for (int i = 1; i <= n; i++) cnt[i] = 0;
    // for (int i = 1; i <= n; i++) {
    //     cout << dp[i] << ' ' << ans[i] << endl;
    // }
    long long final_ans = 0;
    int last = 0;
    int tot = 0;
    for (int cur = 1; cur <= n; cur++) {
        cnt[input[cur]]++;
        if (input[cur] < cur) tot++;
        if (cnt[cur]) tot++;
        if (tot == cur) {
            if (tot - last > 1) {
                final_ans += ans[tot - last] + 1;
                final_ans %= mod;
            }
            last = cur;
            // cout << cur << ' ' << last << endl;
        }
    }
    cout << final_ans << endl;
}

int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    pre();
    solve();
    return 0;
}

```









