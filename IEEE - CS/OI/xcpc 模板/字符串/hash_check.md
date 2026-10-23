
这段代码是基于 **Lemire 无除法整除测试（Fast Divisibility Check）** 与 **Hensel 引理（牛顿迭代法求模逆元）** 实现的高性能 $O(1)$ 算法，用于在不使用昂贵硬件除法指令的情况下极速判定 $a \equiv b \pmod P$。


```cpp
static constexpr u128 inv = []() {
	u128 ret = P;
	for (int i = 0; i < 6; i++) ret *= 2 - ret * P;
	return ret; }();
constexpr u128 chk = u128(-1) / P;
bool check(i128 a, i128 b) { // 注意：i128
	if (a < b) swap(a, b);
	return (a - b) * inv <= chk; }
```



**变量与常数定义**

- **`P`**：预先设定的**奇数模数**（编译期常量）。
    
- **`inv`**：$P$ 在 $\bmod 2^{128}$ 意义下的**乘法逆元**（满足 $P \cdot inv \equiv 1 \pmod{2^{128}}$），由 Lambda 表达式在编译期（`constexpr`）算出。
    
- **`chk`**：整除判定的上限阈值，等于 $\lfloor \frac{2^{128} - 1}{P} \rfloor$。
    

**数学原理与逐行解析**

**1. 编译期求 128 位模逆元：牛顿迭代法（Hensel 引理）**

```cpp
static constexpr u128 inv = []() {
	u128 ret = P;
	for (int i = 0; i < 6; i++) ret *= 2 - ret * P;
	return ret; }();
```

在实数域中，求函数 $f(y) = 0$ 根的切线迭代公式为：

$$y_{n+1} = y_n - \frac{f(y_n)}{f'(y_n)}$$

要求奇数 $P$ 在 $\bmod 2^k$ 意义下的乘法逆元，相当于求解方程：

$$f(y) = y^{-1} - P = 0 \pmod{2^k}$$

对 $f(y)$ 求导得 $f'(y) = -y^{-2}$，代入牛顿迭代公式：

$$y_{n+1} = y_n - \frac{y_n^{-1} - P}{-y_n^{-2}} = y_n + y_n^2 (y_n^{-1} - P) = y_n (2 - P y_n)$$

这就是代码中 `ret *= 2 - ret * P` 的数学来源。

**精度翻倍推导（为什么迭代收敛极快？）**

假设当前估计值 $y_n$ 在 $\bmod 2^k$ 下是精确的逆元，即存在整数 $c$ 满足：

$$P y_n = 1 + c \cdot 2^k$$

将 $y_{n+1} = y_n (2 - P y_n)$ 两边同时乘以 $P$：

$$\begin{aligned} P y_{n+1} &= P y_n (2 - P y_n) \\ &= (1 + c \cdot 2^k) \left(2 - (1 + c \cdot 2^k)\right) \\ &= (1 + c \cdot 2^k) (1 - c \cdot 2^k) \\ &= 1 - c^2 \cdot 2^{2k} \\ &\equiv 1 \pmod{2^{2k}} \end{aligned}$$

- **结论**：每一次迭代，**正确匹配的二进制位数翻倍**（$k \to 2k$）。
    
- **初始状态**：对于任意奇数 $P$，由于 $P \cdot P \equiv 1 \pmod 4$，初始代入 $y_0 = P$ 时，至少在 $\bmod 2^2$ 意义下是正确的（$k = 2$）。
    
- **迭代轨迹**：精度随循环次数按 $2 \to 4 \to 8 \to 16 \to 32 \to 64 \to 128$ 呈指数级翻倍，因此**仅需 6 次循环**就能完全覆盖 128 位精度.


**2. 零除法开销的整除判定（Lemire 定理）**

```cpp
bool check(i128 a, i128 b) {
	if (a < b) swap(a, b);
	return (a - b) * inv <= chk; }
```

- **核心逻辑**：CPU 硬件执行取模/除法指令（如 `DIV` / `IDIV`）需要数十个时钟周期。本算法将其替换为 **1 次减法 + 1 次无符号乘法 + 1 次比较**，运行时间降低至 1~3 个周期。
    
- **数学推导**：
    
    令 $x = a - b \ge 0$：
    
    - **当 $P \mid x$ 时**：存在整数 $k \ge 0$ 使 $x = k \cdot P$。在 $\bmod 2^{128}$ 环下，算式转化为：
        
        $$x \cdot inv = (k \cdot P) \cdot P^{-1} \equiv k \pmod{2^{128}}$$
        
        由于 $x < 2^{128}$，此时得到的 $k = \frac{x}{P}$ 必定满足 $k \le \lfloor \frac{2^{128}-1}{P} \rfloor = chk$。
        
    - **当 $P \nmid x$ 时**：$x \cdot inv \bmod 2^{128}$ 的结果会发生**无符号溢出并回绕**，变成一个极大的正整数，严格大于 $chk$。
	    （正确性：变换 x -> x * inv % 2 ^ 128 构成数域 \[0, 2^128 - 1] -> \[0, 2^128 - 1]  的双射, 于是所有  <= chk 的数 * P 已经一一对应的变换后 <= chk 的位置）

**使用前提与注意事项**

- **模数 $P$ 必须为奇数**：若 $P$ 为偶数，它与 $2^{128}$ 不互质，在 $\bmod 2^{128}$ 意义下不存在乘法逆元。
    
- **符号敏感性**：`a < b` 时提前 `swap(a, b)` 是为了保证 $a - b \ge 0$，避免负数补码转换成 `u128` 时破坏无符号乘法的溢出特征。只要 $\vert{}a - b\vert{} < 2^{128}$，该函数就能保证 100% 正确。


