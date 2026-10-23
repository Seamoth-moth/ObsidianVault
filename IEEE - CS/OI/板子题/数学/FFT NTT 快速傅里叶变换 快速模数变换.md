

在编程里，我们最熟悉的计算之一就是**多项式乘法**（或者大整数乘法）。

比如有两个多项式：
- $A(x) = 2x + 3$
- $B(x) = 5x + 1$

我们要算 $A(x) \times B(x)$，朴素的方法是根据不同次数的项暴力展开：

如果这两个多项式特别长，项数有 $N$ 项（比如 $N = 100,000$）：

- $A$ 的每一项，都要和 $B$ 的每一项进行一次乘法计算。
- 总共需要计算 $N \times N = N^2$ 次乘法。

 **复杂度过高。**

**FFT 和 NTT 的作用，就是把这个 $O(N^2)$ 的复杂度，降到 $O(N \log N)$。**




## 点值表示法


**一个 $N-1$ 次的多项式，可以被平面上的 $N$ 个互不相同的点唯一确定。**

**如果知道了 A(x) 和 B(x) 在 x0 处的点值，那么 C(x) 在 x0 处的点值只需要一次乘法就可以求出。**

**如果我们用“点值”来算乘法，把对应的纵坐标两两相乘，只需要 $O(N)$ 的时间**

但是：
- **把系数转成点值**（挑 $N$ 个不同的 $x$ 代入方程算出 $y$）：朴素去算要 $O(N^2)$。
- **把点值转回系数**（高斯消元或插值法）：朴素去算要 $O(N^2)$ 甚至 $O(N^3)$。

**因此我们需要寻找快速 系数和点值互相转换 的算法。**



**为此我们需要找方法减少重复计算，寻找平面上特殊的点来利用重复计算化简。于是引入单位根。**

我们在复平面上画一个半径为 1 的圆（**单位圆**）。如果我们需要 $N$ 个点，我们就把这个圆周**完美地 $N$ 等分**。

这 $N$ 个等分点对应的复数，就叫做 **$N$次单位根**，记作 $\omega_N^0, \omega_N^1, \dots, \omega_N^{N-1}$。

它们具有极其美妙的**对称性**：

1. **折半对称**：前半部分的点，和后半部分的点，正好关于原点中心对称。即：后半部分的点就是前半部分的点取个负号（$\omega_N^{k + N/2} = -\omega_N^k$）。
    
2. **平方折半**：如果你把这 $N$ 个点全部平方，它们会两两重合，刚好变成 $\frac{N}{2}$ 个等分点。





## 蝴蝶变换 FFT 快速傅里叶变换



我们把多项式 $A(x) = a_0 + a_1x + a_2x^2 + a_3x^3 + a_4x^4 + a_5x^5 \dots$ 按照下标的**奇偶性**，强行拆成两半：

- **偶数项**：$A_{\text{even}}(x) = a_0 + a_2x + a_4x^2 \dots$
- **奇数项**：$A_{\text{odd}}(x) = a_1 + a_3x + a_5x^2 \dots$


稍微凑一下可以发现：$A(x) = A_{\text{even}}(x^2) + x \cdot A_{\text{odd}}(x^2)$。

现在，见证奇迹的时刻到了！我们把 $\omega_N^k$ 代入进去：

1. 对于**前半部分**的点（$k < N/2$）：
    
    $$A(\omega_N^k) = A_{\text{even}}(\omega_{N/2}^k) + \omega_N^k \cdot A_{\text{odd}}(\omega_{N/2}^k)$$
    
2. 对于**后半部分**位置对称的点（$k + N/2$）：
    
    由于 $\omega_N^{k+N/2} = -\omega_N^k$，代入后发现：
    
    $$A(\omega_N^{k + N/2}) = A_{\text{even}}(\omega_{N/2}^k) - \omega_N^k \cdot \text{A}_{\text{odd}}(\omega_{N/2}^k)$$

**括号里相等，是由于平方对称性。**
**括号外只有一个 x，直接取负号。**


**仔细观察这两个式子！**

只要我们计算出了规模为 $\frac{N}{2}$ 的子问题 $A_{\text{even}}$ 和 $A_{\text{odd}}$ 的值，我们就可以用**加一次、减一次**的极简操作，同时把大问题里对称的两个大点值一口气打包算出来！

这种“一块儿算、加减凑一对”的操作在电路和算法里有一个非常有诗意的名字：**蝴蝶变换 (Butterfly Operation)**。

因为每次问题规模都缩减一半（$N \rightarrow N/2 \rightarrow N/4 \dots$），这变成了和归并排序（Merge Sort）一模一样的分治结构。它的总复杂度变成了完美的 **$O(N \log N)$**！


**实现：我们应该如何设计这个函数？**
**输入： 当前多项式 A(x) 的系数，为一个数列**
**输出：当前多项式 A(x) 在 A(x) 对应的次数下的单位根的点值。**
**实现过程：先递归 left，后递归 right，于是我们得到了 Aleft 和 Aright 的点值**
**然后取自身的单位根，两两一组带入计算，可以在 O(n) 时间内求出 A 在 A 对应的单位根处的点值，返回即可。**


```python
def FFT(A):
    N = len(A)
    if N == 1:
        return A # 只有一个系数时，原样返回

    # 1. 奇偶拆分（消消乐的核心）
    A_even = [A[0], A[2], ..., A[N-2]] # 偶数项：[3, 5]
    A_odd  = [A[1], A[3], ..., A[N-1]] # 奇数项：[2, 4]

    # 2. 递归向下求解子问题
    Y_even = FFT(A_even) # 拿到偶数部分在低阶单位根处的点值
    Y_odd  = FFT(A_odd)  # 拿到奇数部分在低阶单位根处的点值

    # 3. 蝴蝶变换（合并答案）
    Y = [0] * N
    omega_N = cos(2*pi/N) + i*sin(2*pi/N) # 当前层的单位根基底
    w = 1 # 初始为 omega_N^0 = 1

    for k in range(N // 2):
        # 利用对称性，一次循环填两个位置！
        t = w * Y_odd[k]
        Y[k]          = Y_even[k] + t # 前半部分
        Y[k + N//2]   = Y_even[k] - t # 后半部分（利用了对顶角取负号的性质）
        w = w * omega_N # 旋转到下一个单位根

    return Y
```




现在我们通过 FFT 成功把 $A$ 和 $B$ 变成了点值，又花了 $O(N)$ 的时间把它们两两相乘得到了新多项式 $C$ 的点值。

最后的任务是：**怎么把 $C$ 的点值洗回成系数？**

数学家们通过严谨的代数推导发现了一个几乎不要钱的白嫖结论：

如果你想把点值变回系数，你只需要**沿用刚才一模一样的 FFT 互相凑的流程**，唯一的改动是：把当初顺时针旋转的单位根 $\omega_N^k$ 全部换成反向旋转的 $\omega_N^{-k}$，在做完所有分治后，把最终得到的每个系数都除以 $N$ 就可以了！

这意味着，在写代码时，**正向转换（FFT）和逆向转换（IFFT）共用同一套代码模板**，只需要传一个参数控制正负号即可。



**对于复数，我们需要手搓一个简单的类来表示**

```cpp
struct Complex {
    double r, i; // r 表示实部 (real), i 表示虚部 (imaginary)
    
    // 构造函数
    Complex(double r = 0, double i = 0) : r(r), i(i) {}
    
    // 运算符重载：加法
    Complex operator + (const Complex& o) const { 
        return Complex(r + o.r, i + o.i); 
    }
    // 运算符重载：减法
    Complex operator - (const Complex& o) const { 
        return Complex(r - o.r, i - o.i); 
    }
    // 运算符重载：乘法 (复数相乘：(a+bi)(c+di) = (ac-bd) + (bc+ad)i)
    Complex operator * (const Complex& o) const { 
        return Complex(r * o.r - i * o.i, r * o.i + i * o.r); 
    }
};
```




**同时要注意，FFT 是没有办法处理奇数的，因此在进行 FFT 之前，我们需要对多项式进行高位补零，使多项式的项数人为变成 2 的 n次幂的次数**

```cpp
int limit = 1;
// 寻找大于等于所需总项数的、最小的 2 的幂次
while (limit <= n + m) {
    limit <<= 1; 
}

// 此时 limit 就是最终的 N（一定是 2^k）
// 原数组中超出 n 和 m 的高位部分默认都是 0

FFT(A, limit, 1);  // 这时候 limit 必然是 2, 4, 8, 16, 32... 这样的顺滑数字
FFT(B, limit, 1);
```




## NTT 快速数论变换


既然 FFT 已经这么完美了，为什么你在算法竞赛中还会经常听到 **NTT** 这个词？

因为计算机里的复数是用浮点数（`double`）和三角函数算出来的。

- 浮点数在计算机里是有**精度限制**的（只能精确到小数点后十几位）。
    
- 当多项式的长度极其庞大，中间要经过数百万次浮点数加减乘除时，**精度误差会像滚雪球一样越来越大**。
    
- 更致命的是，算法竞赛和实际应用中，绝大多数题目要求的结果是**对一个大质数（比如 $998244353$）取模的精确整数**。
    

你拿一堆带着长长尾巴的浮点数小数去取模，结果会彻底乱套。我们需要一个**纯整数、完全没有精度误差、天然支持取模**的“FFT 青春升级版”。

这就是 **NTT（快速数论变换）** 的由来。





NTT 的核心问题在于：**我们能不能在整数和取模的世界里，找到一束数字，完美替代复数单位根 $\omega_N^k$ 的所有特权？**


它需要满足两个核心能力：
1. 连续走 $N$ 步正好绕一圈回到 $1$。
2. 前半部分和后半部分关于“中心”对称（相差一个负号）。
    

数论学家在模数域里翻箱倒柜，终于找到了它 —— **原根 (Primitive Root)**。

以算法竞赛里的明星模数 $P = 998244353$ 为例，它的原根是 **$g = 3$**。

什么是原根？就是说 $3^1, 3^2, 3^3 \dots$ 在模 $998244353$ 意义下，它的余数会各不相同地疯狂洗牌，直到走出第 $P-1$ 步时，才会重新回到 $1$。


如果我们要在一个大小为 $N$ 的问题里搞分治，我们就在这个大圆盘上均匀地切 $N$ 刀，令：

$$g_N = 3^{\frac{P-1}{N}} \pmod P$$

这个 $g_N$ 完美继承了复数单位根的一切数学特权：

- $g_N^N \equiv 1 \pmod P$ （绕完 $N$ 步回到起点）
    
- $g_N^{k + N/2} \equiv -g_N^k \pmod P$ （前半部分和后半部分完美关于原点负号对称）


**（为什么是 N - 1？ 由费马小定理， 任意与素数 p 互素的数 a 的 p - 1 次方 mod p  = 1。也就是说，0 是起点，N - 1 是终点二者等价，一共 N - 1步。）**


**!! 注意： 这里的 gN 等价于 FFT 中的 omiga0。也就是说，对于固定的 N，实际上的 n 个原根是 gN ^ 0,  gN ^ 1, gN ^ 2, .....**


既然性质完全一样，我们就可以把 FFT 代码里所有的复数结构体、小数值，**原封不动地替换成普通的 `long long` 整数运算**。当初的复数乘法，全部变成了整数乘法后对 $998244353$ 取模。





## 如何求给定素数的原根



由于目前数学界还没有一个公式能直接通过 $P$ 算出它的原根，我们通常采用“质因数分解检验法”**。幸运的是，素数的原根在自然数中分布非常稠密，且最小原根通常都很小（比如 $2, 3, 5$），因此结合高效的数学判定法则，我们可以通过**暴力枚举 + 快速幂验证在极短的时间内找到它。


根据费马小定理，对于任意与 $P$ 互质的数 $g$，都有 $g^{P-1} \equiv 1 \pmod P$。

如果 $g$ 是原根，意味着使得 $g^d \equiv 1 \pmod P$ 成立的最小正整数指数 $d$ 必须**恰好等于 $P-1$**（这个 $d$ 被称为 $g$ 模 $P$ 的“阶”）。

如果 $g$ **不是**原根，那么它的阶 $d$ 一定是 $P-1$ 的一个**严格真约数**。

根据群论的性质，如果 $d$ 整除 $P-1$ 且 $d < P-1$，那么 $d$ 必然会整除 $\frac{P-1}{p_i}$ 的其中一个，这里的 $p_i$ 是 $P-1$ 的某个**质因子**。


一个数 $g$ 是模 $P$ 的原根，当且仅当：

对于 $P-1$ 的**所有不同的质因子** $p_1, p_2, \dots, p_k$，都满足：

$$g^{\frac{P-1}{p_i}} \not\equiv 1 \pmod P$$


基于上述定理，求素数 $P$ 的最小原根算法流程如下：

1. **特殊情况处理**：如果 $P=2$，原根为 $1$。以下讨论 $P > 2$ 的情况。
    
2. **质因数分解**：对 $P-1$ 进行质因数分解，找出它所有**不同的**质因子，存入列表（或数组）中。
    
3. **暴力枚举**：从 $g = 2$ 开始往上枚举每一个正整数。
    
4. **合法性检查**：对于当前的 $g$，遍历 $P-1$ 的所有非重复质因子 $p_i$：
    
    - 利用快速幂计算 $g^{\frac{P-1}{p_i}} \bmod P$。
        
    - 如果算出来的结果有任何一个等于 $1$，说明当前的 $g$ **不是**原根，直接断开（`break`），枚举下一个 $g+1$。
        
    - 如果所有的质因子计算结果**都不等于 $1$**，说明找到了最小原根，直接返回 $g$。


```cpp
#include <iostream>
#include <vector>

using namespace std;

// 快速幂：计算 (base^exp) % mod
long long power(long long base, long long exp, long long mod) {
    long long res = 1;
    base %= mod;
    while (exp > 0) {
        if (exp % 2 == 1) res = (__int128)res * base % mod;
        base = (__int128)base * base % mod;
        exp /= 2;
    }
    return res;
}

// 求素数 P 的最小原根
int get_primitive_root(int P) {
    if (P == 2) return 1;

    vector<int> factors;
    int n = P - 1;
    
    // Step 1: 对 P - 1 进行质因数分解
    for (int i = 2; i * i <= n; ++i) {
        if (n % i == 0) {
            factors.push_back(i);
            while (n % i == 0) {
                n /= i;
            }
        }
    }
    if (n > 1) {
        factors.push_back(n); // 剩余的质因子
    }

    // Step 2: 从 2 开始枚举 g
    for (int g = 2; g < P; ++g) {
        bool is_primitive = true;
        
        // 检查是否对于所有的 p_i，g^((P-1)/p_i) != 1
        for (int p : factors) {
            if (power(g, (P - 1) / p, P) == 1) {
                is_primitive = false;
                break; // 当前 g 失败，跳出检查
            }
        }
        
        // 如果通过了所有质因子的考验，g 就是原根
        if (is_primitive) {
            return g;
        }
    }
    return -1; // 理论上素数必有原根，此处仅防呆
}

int main() {
    int P = 998244353;
    cout << P << " 的最小原根是: " << get_primitive_root(P) << endl; 
    // 输出: 3
    return 0;
}
```



如果我们不仅想要最小的那一个，而是想求出模 $P$ 意义下的**所有原根**，不需要对每个数都跑一遍上面的算法。我们有如下定理：

> 如果 $g_0$ 是模 $P$ 的最小原根，那么 $g_0^c \bmod P$ 是原根的充要条件是：**$\gcd(c, P-1) = 1$**。

也就是说，你只需要先用上面的算法捞出最小原根 $g_0$，然后遍历所有与 $P-1$ 互质的指数 $c$ ($1 \le c < P-1$)，通过快速幂计算 $g_0^c \bmod P$，就能不重不漏地生成所有的原根。模 $P$ 的原根总数恰好为 $\phi(\phi(P)) = \phi(P-1)$ 个。





## 纪念：海蛾的第一版 NTT



**原题目：**

给定一个 $n$ 次多项式 $A(x)$ 和一个 $m$ 次多项式 $B(x)$，计算 $C(x) = A(x) \cdot B(x)$ 的各项系数，所有运算对 $998244353$ 取模。

**输入格式**
- 第一行两个整数 $n, m$ ($1 \le n, m \le 10^5$)。
- 第二行 $n+1$ 个整数，依次表示 $a_0, a_1, \dots, a_n$ ($0 \le a_i \le 10^9$)。
- 第三行 $m+1$ 个整数，依次表示 $b_0, b_1, \dots, b_m$ ($0 \le b_i \le 10^9$)。

**输出格式**
- 一行 $n+m+1$ 个整数，依次表示 $c_0, c_1, \dots, c_{n+m}$。



**注意一些实现上的细节：**

**开了两个 vector  left 和right。初始输入是按照顺序次数从低到高给定的，因此先一半分给 left， 然后一半分给 right 递归。**
**NTT 完之后，a 变为存储的的点值。于是重新计算两个次数，较低的放在 left, 较高的放在 right**

**传入控制变量 -1， 如果是 -1 的话， NTT 原根的乘法次序需要反过来。**


```cpp
    long long root = quick(3, (mod - 1) / (2 * mid));
    if (flag == -1) root = quick(root, mod - 2);
    long long cur = 1;
    for (int i = l; i <= mid + l - 1; i++) {
        tmp_left.push_back((a[i] + a[i + mid] * cur) % mod);
        tmp_right.push_back(((a[i] - a[i + mid] * cur) % mod + mod) % mod);
        cur = cur * root % mod;
    }
```



```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

const int maxN = 1e5;
vector<long long> input_a;
vector<long long> input_b;
vector<long long> c;
int n, m;

const long long mod = 998244353;
int limit = 0;

long long quick(long long base, long long p) {
    if (p == 1) return base;
    if (p == 0) return 1;
    auto res = quick(base, p / 2);
    res = res * res % mod;
    if (p & 1) res = res * base % mod;
    return res;
}

void NTT(vector<long long>& a, int l, int r, int flag) {
    if (l == r) return;
    vector<long long> tmp_left;
    vector<long long> tmp_right;

    for (int i = l; i <= r; i += 2) {
        tmp_left.push_back(a[i]);
        tmp_right.push_back(a[i + 1]);
    }

    int mid = (r - l + 1) / 2;
    int i = l;
    for (int j = 0; j < tmp_left.size(); i++, j++) {
        a[i] = tmp_left[j];
    }
    NTT(a, l, l + mid - 1, flag);

    for (int j = 0; j < tmp_right.size(); i++, j++) {
        a[i] = tmp_right[j];
    }
    NTT(a, mid + l, r, flag);

    tmp_left.clear();
    tmp_right.clear();

    long long root = quick(3, (mod - 1) / (2 * mid));
    if (flag == -1) root = quick(root, mod - 2);
    long long cur = 1;
    for (int i = l; i <= mid + l - 1; i++) {
        tmp_left.push_back((a[i] + a[i + mid] * cur) % mod);
        tmp_right.push_back(((a[i] - a[i + mid] * cur) % mod + mod) % mod);
        cur = cur * root % mod;
    }


    i = l;
    for (int j = 0; j < tmp_left.size(); i++, j++) {
        a[i] = tmp_left[j];
    }
    for (int j = 0; j < tmp_right.size(); i++, j++) {
        a[i] = tmp_right[j];
    }
}



void solve() {
    cin >> n >> m;
    limit = n + m + 1;
    int cnt = 0;
    while ((1 << cnt) < limit) cnt++;
    limit = (1 << cnt);

    int tmp;
    for (int i = 1; i <= n + 1; i++) {
        cin >> tmp;
        input_a.push_back(tmp);
    }
    for (int i = 1; i <= m + 1; i++) {
        cin >> tmp;
        input_b.push_back(tmp);
    }

    while (input_a.size() < limit) {
        input_a.push_back(0);
    }
    while (input_b.size() < limit) {
        input_b.push_back(0);
    }

    NTT(input_a, 0, limit - 1, 1);
    NTT(input_b, 0, limit - 1, 1);

    c.resize(limit);

    for (int i = 0; i < input_a.size(); i++) {
        c[i] = input_a[i] * input_b[i] % mod;
    }
    NTT(c, 0, limit - 1, -1);

    while (!c.empty() && c.back() == 0) c.pop_back();
    auto rev = quick(limit, mod - 2);
    for (auto& i : c) {
        i = i * rev % mod;
    }

    for (auto i : c) {
        cout << i << ' ';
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









## 标准 NTT 模板（旧）


**1. `rev` 数组（位逆序置换）**

- **原理**：递归版 NTT 中，数据按奇偶不断拆分，最终底层叶子节点的位置恰好是原下标二进制下的“翻转”结果（如 $001_2 \to 100_2$）。
    
- **递推公式**：`rev[i] = (rev[i >> 1] >> 1) | ((i & 1) ? (limit >> 1) : 0)`
    
    - 把 `i` 剥离最低位后（`i >> 1`），其已翻转的结果再右移一位，最后把 `i` 的最低位作为最高位补在最左侧。
        
- **效果**：在进行运算前用 `swap(a[i], a[rev[i]])` 一次性重排完，后续就不需要任何递归或临时数组开辟了。
    

**2. 三层循环结构**

- **外层 `mid`**：当前阶段要合并的子问题半长（$1, 2, 4, 8, \dots$），跨度按 2 的幂次倍增。
    
- **中层 `i`**：按块大小 $2 \times mid$ 步进，遍历序列中所有的独立合并块。
    
- **内层 `j`**：块内从 $0$ 到 $mid - 1$ 的每一个元素与对应的右半部分做**蝶形变换**：
    
    $$a[i+j] = u + v, \quad a[i+j+mid] = u - v$$
    

**3. 常数优化技巧**

- **减少 `% MOD` 次数**：取模运算符 `%` 在 CPU 内是比较慢的除法指令。在内层加减法中，改用三目运算符判断 `u + v >= MOD` 和 `u - v < 0` 增减 `MOD`，能让运行速度翻倍。
    

**4. 逆变换归一化统一**

- 将正变换（`type = 1`）与逆变换（`type = -1`）合并在一个函数里。只需要在 `type = -1` 时使用 $G$ 的逆元 $GI$ 计算步长，并在最后统一乘上 `modInverse(limit)` 即可完成系数还原。




```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

const int MOD = 998244353;
const int G = 3;           // 998244353 的原根
const int GI = 332748118;  // 原根 3 的模逆元 (G^(MOD-2) % MOD)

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

int limit = 1;
vector<int> rev;

// 1. 预处理 limit 与位逆序映射数组
void init_ntt(int n) { // n 为乘积结果需要的项数 (如 n + m + 1)
    limit = 1;
    while (limit < n) limit <<= 1;
    rev.resize(limit);
    for (int i = 0; i < limit; i++) {
        rev[i] = (rev[i >> 1] >> 1) | ((i & 1) ? (limit >> 1) : 0);
    }
}

// 2. NTT 核心（type = 1 为正变换，type = -1 为逆变换）
void ntt(vector<long long>& a, int type) {
    // 步骤 A: 原地位逆序置换 (Bit-reversal)
    for (int i = 0; i < limit; i++) {
        if (i < rev[i]) swap(a[i], a[rev[i]]);
    }

    // 步骤 B: 三层循环自底向上做蝶形变换
    for (int mid = 1; mid < limit; mid <<= 1) { // mid 为当前待合并子区间的半长
        long long wlen = power(type == 1 ? G : GI, (MOD - 1) / (2 * mid));
        for (int i = 0; i < limit; i += (mid << 1)) { // i 为当前块的起点
            long long w = 1;
            for (int j = 0; j < mid; j++) { // j 为块内偏移量
                long long u = a[i + j];
                long long v = a[i + j + mid] * w % MOD;

                // 加减法取模小优化：替代 % MOD，极大提升运行速度
                a[i + j] = (u + v >= MOD ? u + v - MOD : u + v);
                a[i + j + mid] = (u - v < 0 ? u - v + MOD : u - v);

                w = w * wlen % MOD; // 旋转因子递推
            }
        }
    }

    // 步骤 C: INTT 逆变换归一化
    if (type == -1) {
        long long inv = modInverse(limit);
        for (int i = 0; i < limit; i++) {
            a[i] = a[i] * inv % MOD;
        }
    }
}

// 3. 多项式乘法封装函数
vector<long long> multiply(vector<long long> a, vector<long long> b, int target_size) {
    init_ntt(target_size);
    a.resize(limit, 0);
    b.resize(limit, 0);

    ntt(a, 1);
    ntt(b, 1);

    vector<long long> c(limit);
    for (int i = 0; i < limit; i++) {
        c[i] = a[i] * b[i] % MOD;
    }

    ntt(c, -1);
    c.resize(target_size); // 截断至目标大小
    return c;
}
```









## 标准 NTT 模板（新）


```cpp
vector<int> omega[25];

void ntt_init(int n) {
    for (int k = 2, d = 0; k <= n; k *= 2, d++) {
        omega[d].resize(k + 1);
        ll wn = quick(3, (mod - 1) / k);
        ll tmp = 1;
        for (int i = 0; i <= k; i++) {
            omega[d][i] = tmp;
            tmp = (tmp * wn) % mod;
        }
    }
}

void ntt(ll* c, int n, int tp) {
    static unsigned long long a[N];
    for (int i = 0; i < n; i++) a[i] = c[i];
    for (int i = 1, j = 0; i < n - 1; i++) {
        int k = n; do j ^= (k >>= 1); while (j < k);
        if (i < j) swap(a[i], a[j]);
    }
    for (int k = 1, d = 0; k < n; k *= 2, d++) {
        if (d == 16) for (int i = 0; i < n; i++) a[i] %= mod;
        for (int i = 0; i < n; i += k * 2) {
            for (int j = 0; j < k; j++) {
                int w = omega[d][tp > 0 ? j : k * 2 - j];
                unsigned long long u = a[i + j], v = a[i + j + k] * w % mod;
                a[i + j] = u + v;
                a[i + j + k] = u - v + mod;
            }
        }
    }
    if (tp > 0) for (int i = 0; i < n; i++) c[i] = a[i] % mod;
    else {
        int rev = quick(n, mod - 2);
        for (int i = 0; i < n; i++) c[i] = a[i] * rev % mod;
    }
}

vector<ll> a;
vector<ll> b;
vector<ll> s;

void conduct_ntt() {
    int need = a.size() + b.size() + 1;
    int n = 1;
    while (n < need) n <<= 1;
    a.resize(n); b.resize(n); ntt_init(n);
    ntt(a.data(), n, 1); ntt(b.data(), n, 1);
    for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % mod;
    ntt(a.data(), n, -1); ntt(b.data(), n, -1);
    a.resize(need);
}
```




使用 FFT / NTT（快速数论变换）中非常经典的**雷德算法（Rader's Algorithm）**，用于实现**二进制位反转置换（Bit-Reversal Permutation）**。

**在不借助额外辅助数组的情况下，把原数组 $a$ 原地（In-place）重排成“位反转顺序”**。

在 Cooley-Tukey 算法的迭代版（自底向上）FFT/NTT 中，为了实现原地的蝶形变换，输入序列必须先按照**二进制翻转后的下标**进行重排。（这个结论的证明是 Trivial 的，注意到 n 是 2 的幂次，取 n == 8 模拟一下即可。）

注意这里的 n 是 2 的整倍数。




## 例题：QOJ 14813



![[Pasted image 20261018233304.png]]




## 题解：


**多边形面积两倍，旋转叉积。于是问题转化成 NTT**

**定义 Ansk = sigma(d = 1 -> n - 1) (sigma(i = 1, i + d <= n) det(input\[i + d], input\[i]) * (C(n - d - 1, k - 2) - C(d - 1, k - 2)) ), 定义 n < m 时  C(n, m) = 0**

**第一次，对于 d 计算 det 的叉积。第二次，对于 k 计算 ans**
**利用 4 次 NTT**


**注意实现上的一些细节：**
**1、只要多项式最高次数为 M，那么 M 及以下的所有次数必须被正确赋值。**
**2、ntt 转化过程中很容易搞混，一定要配合换元仔细推导。**
3、 N 要开到 (1 << 25) 左右，总之要超过可能的 n 的总和


```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;

using ll = long long;
int n;
const int maxN = 2e5;
ll fact[maxN + 10];
ll rev[maxN + 10];
const ll mod = 998244353;
const int N = (1 << 20);

ll quick(ll base, ll pow) {
    if (pow == 0) return 1;
    if (pow == 1) return base;
    auto res = quick(base, pow / 2);
    res = res * res % mod;
    if (pow & 1) res = res * base % mod;
    return res;
}

void pre() {
    fact[0] = 1;
    for (int i = 1; i <= maxN; i++) {
        fact[i] = fact[i - 1] * i % mod;
    }
    rev[0] = 1;
    rev[maxN] = quick(fact[maxN], mod - 2);
    for (int i = maxN - 1; i >= 1; i--) {
        rev[i] = rev[i + 1] * (i + 1) % mod;
    }
}

ll C(int n, int m) {
    if (n < m) return 0;
    ll res = 1;
    res = fact[n];
    res = res * rev[m] % mod;
    res = res * rev[n - m] % mod;
    return res;
}

vector<int> omega[25];

void ntt_init(int n) {
    for (int k = 2, d = 0; k <= n; k *= 2, d++) {
        omega[d].resize(k + 1);
        ll wn = quick(3, (mod - 1) / k);
        ll tmp = 1;
        for (int i = 0; i <= k; i++) {
            omega[d][i] = tmp;
            tmp = (tmp * wn) % mod;
        }
    }
}

void ntt(ll* c, int n, int tp) {
    static unsigned long long a[N];
    for (int i = 0; i < n; i++) a[i] = c[i];
    for (int i = 1, j = 0; i < n - 1; i++) {
        int k = n; do j ^= (k >>= 1); while (j < k);
        if (i < j) swap(a[i], a[j]);
    }
    for (int k = 1, d = 0; k < n; k *= 2, d++) {
        if (d == 16) for (int i = 0; i < n; i++) a[i] %= mod;
        for (int i = 0; i < n; i += k * 2) {
            for (int j = 0; j < k; j++) {
                int w = omega[d][tp > 0 ? j : k * 2 - j];
                unsigned long long u = a[i + j], v = a[i + j + k] * w % mod;
                a[i + j] = u + v;
                a[i + j + k] = u - v + mod;
            }
        }
    }
    if (tp > 0) for (int i = 0; i < n; i++) c[i] = a[i] % mod;
    else {
        int rev = quick(n, mod - 2);
        for (int i = 0; i < n; i++) c[i] = a[i] * rev % mod;
    }
}

pair<ll, ll >input[maxN + 10];

vector<ll> a;
vector<ll> b;
vector<ll> s;

void conduct_ntt() {
    int need = a.size() + b.size() + 1;
    int n = 1;
    while (n < need) n <<= 1;
    a.resize(n); b.resize(n); ntt_init(n);
    ntt(a.data(), n, 1); ntt(b.data(), n, 1);
    for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % mod;
    ntt(a.data(), n, -1); ntt(b.data(), n, -1);
    a.resize(need);
}

void ntt1() {
    a.assign(n, 0);
    b.assign(n, 0);
    for (int i = 0; i < n; i++) {
        a[i] = (input[i + 1].first % mod + mod) % mod;
        b[n - 1 - i] = (input[i + 1].second % mod + mod) % mod;
    }
    conduct_ntt();
    s.assign(n, 0);
    for (int i = 0; i <= n - 1; i++) {
        s[i] += a[n - 1 - i];
    }
}

void ntt2() {
    a.assign(n, 0);
    b.assign(n, 0);
    for (int i = 0; i < n; i++) {
        a[i] = (input[i + 1].second % mod + mod) % mod;
        b[n - 1 - i] = (input[i + 1].first % mod + mod) % mod;
    }
    conduct_ntt();
    for (int i = 0; i <= n - 1; i++) {
        s[i] = (s[i] - a[n - 1 - i] + mod) % mod;
    }
}

vector<ll> ans;

void ntt3() {
    a.assign(n, 0);
    b.assign(n + 2, 0);
    for (int i = 0; i < n; i++) {
        a[i] = s[i] * fact[n - 1 - i] % mod;
    }
    for (int i = 0; i <= n + 1; i++) {
        b[i] = rev[i];
    }
    conduct_ntt();
    ans.assign(n + 1, 0);
    for (int i = 0; i <= n; i++) {
        ans[i] = a[n + 1 - i];
    }
}

void ntt4() {
    a.assign(n, 0);
    b.assign(n + 1, 0);
    for (int i = 0; i < n; i++) {
        a[i] = s[i] * (i == 0 ? 0 : fact[i - 1]) % mod;
        b[n - 1 - i] = (mod - rev[i]);
    }
    conduct_ntt();
    for (int i = 0; i <= n; i++) {
        ans[i] = (ans[i] + a[n - 2 + i]) % mod;
    }
}



void solve() {
    cin >> n;
    int x, y;
    for (int i = 1; i <= n; i++) {
        cin >> x >> y;
        input[i] = { x, y };
    }
    ntt1();
    ntt2();
    ntt3();
    ntt4();
    for (int k = 3; k <= n; k++) {
        cout << ans[k] * rev[k - 2] % mod << endl;
    }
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



