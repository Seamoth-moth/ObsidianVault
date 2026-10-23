
在现代 C++（C++11 及以上）中，`<random>` 头文件彻底替代了 C 语言旧式的 `rand()` 和 `srand()`。

对于计算机专业和算法竞赛来说，放弃 `rand()` 改用 `<random>` 是必然选择，原因非常直接：

1. **概率倾斜问题**：旧的 `rand() % N` 取模方式在 $N$ 无法整除 `RAND_MAX` 时会导致某些数字出现的概率偏高。
    
2. **随机质量与周期**：`rand()` 的随机周期很短，且在不同编译器/平台下表现不一致。
    
3. **防 Hack/防卡**：在 Codeforces 等平台，`rand()` 和 `time(0)` 极易被精心构造的样例卡掉；而 `<random>` 配合高精度时间种子可以生成无法被预测的伪随机数。
    

## 一、 核心解耦思想：引擎 + 分布器

`<random>` 的设计采用了“责任分离”的思想，把随机数生成拆成了两个独立部件：

- **引擎（Engine）**：负责生成**高质量、均匀分布的原始随机比特流**。最常用的是 **`std::mt19937`**（基于梅森旋转算法，周期长达 $2^{19937}-1$）。
    
- **分布器（Distribution）**：负责将引擎产生的比特流，**映射映射成你需要的数据类型与指定区间**（如整数、浮点数、正态分布等）。
    

## 二、 算法竞赛 / 标准实战模版

下面是 C++ 中最推荐的标准写法（带防 Hack 的高精度时间种子）：

C++

```cpp

#include <iostream>
#include <random>
#include <chrono>

using namespace std;

int main() {
    // 1. 获取防 Hack 的高精度纳秒时间作为种子
    auto seed = chrono::steady_clock::now().time_since_epoch().count();
    
    // 2. 初始化 32 位梅森旋转引擎 (生成 32 位伪随机数)
    mt19937 rng(seed);
    
    // 3. 定义分布器：生成 [1, 100] 区间内的均匀整数 (注意：左右均为闭区间！)
    uniform_int_distribution<int> dist(1, 100);
    
    // 4. 生成随机数：把引擎 rng 传给分布器
    for (int i = 0; i < 5; i++) {
        cout << dist(rng) << " ";
    }
    cout << "\n";

    return 0;
}
```

## 三、 4 个高频场景速查（即拿即用）

### 1. 生成 64 位大整数 (`long long`)

生成超过 $2^{31}-1$ 的随机大整数（如 Hash 种子、大范围图论坐标）时，请务必使用 **`mt19937_64`**：

C++

```cpp
auto seed = chrono::steady_clock::now().time_since_epoch().count();
mt19937_64 rng64(seed);

// 生成 [1, 1e18] 的 long long 整数
uniform_int_distribution<long long> dist(1, 1e18);
long long random_val = dist(rng64);
```

### 2. 生成均匀浮点数 (`double`)

生成某个区间内的实数（例如生成 $[0.0, 1.0)$ 之间的概率值）：

C++

```cpp
mt19937 rng(114514); // 也可以使用固定种子用于本地调试调试

// 生成 [0.0, 1.0) 范围内的 double（左闭右开）
uniform_real_distribution<double> dist(0.0, 1.0);
double prob = dist(rng);
```

### 3. 随机打乱数组 / `std::vector` (`std::shuffle`)

C++17 废弃了 `random_shuffle`，现在统一使用 `std::shuffle` 并配合引擎：

C++

```cpp
#include <algorithm>
#include <vector>

vector<int> a = {1, 2, 3, 4, 5, 6, 7, 8, 9};

auto seed = chrono::steady_clock::now().time_since_epoch().count();
mt19937 rng(seed);

// 随机打乱 vector
shuffle(a.begin(), a.end(), rng);
```

### 4. 概率选择 / 掷硬币 (Bernoulli Distribution)

判断某个事件是否以概率 $p$ 发生：

C++

```cpp
// 以 0.7 (70%) 的概率返回 true
bernoulli_distribution pass_prob(0.7);
if (pass_prob(rng)) {
    // 触发概率事件
}
```

## 四、 三大关键避坑指南

> 1. **注意区间的开闭状态：**
>     
>     - `uniform_int_distribution<int>(a, b)` 生成的是 **闭区间 $[a, b]$**（即包含 $a$ 也包含 $b$）。
>         
>     - `uniform_real_distribution<double>(a, b)` 生成的是 **半开区间 $[a, b)$**。
>         
> 2. **切勿在循环或函数内部频繁重新初始化引擎：**
>     
>     重新初始化引擎的开销较大，且如果种子相同，会生成完全重复序列。建议将 `mt19937` 声明为**全局变量**、**`static` 局部变量**，或通过引用传参。
>     
> 3. **为什么不直接用 `std::random_device` 做种子？**
>     
>     `std::random_device` 是 C++ 提供的硬件真随机种子，但在某些特定的 Windows 平台或旧版 MinGW 编译器下，它的实现可能是固定的伪随机数。使用 `chrono::steady_clock` 纳秒级时间戳是最稳妥且跨平台的种子来源。
>