


在一般的 OI  中，我们常常会遇到一些凸优化与线性规划问题。对于不同类型的问题，我们有不同的解决方案。对于线性规划我们有网络流，对于一般的优化问题我们可以用贪心，反悔贪心，甚至随机化和爬山算法乱搞。

我们在这里介绍针对于复杂的凸优化问题求得精确解的一种分析方法——KKT 定理。



## KKT 定理


求解如下**标准小化凸优化问题**：

$$\begin{aligned} \min_{\mathbf{x}} \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & g_i(\mathbf{x}) \le 0 \quad (i = 1, \dots, m) \quad \text{(不等式约束)} \\ & h_j(\mathbf{x}) = 0 \quad (j = 1, \dots, p) \quad \text{(等式约束)} \end{aligned}$$

定义拉格朗日函数（采用**全加号**形式）：

$$L(\mathbf{x}, \boldsymbol{\mu}, \boldsymbol{\lambda}) = f(\mathbf{x}) + \sum_{i=1}^m \mu_i g_i(\mathbf{x}) + \sum_{j=1}^p \lambda_j h_j(\mathbf{x})$$

若 $\mathbf{x}^*$ 为最优解，且满足约束规范条件（如 Slater 条件），则必然存在对偶乘子向量 $\boldsymbol{\mu}^*$ 和 $\boldsymbol{\lambda}^*$，使得以下四大条件同时成立：

1. **一阶平稳性（Stationarity）：**
    
    $$\nabla_{\mathbf{x}} L(\mathbf{x}^*, \boldsymbol{\mu}^*, \boldsymbol{\lambda}^*) = \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \mu_i^* \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \lambda_j^* \nabla h_j(\mathbf{x}^*) = \mathbf{0}$$
    
2. **原始可行性（Primal Feasibility）：**
    
    $$g_i(\mathbf{x}^*) \le 0 \; (\forall i=1\dots m), \quad h_j(\mathbf{x}^*) = 0 \; (\forall j=1\dots p)$$
    
3. **对偶可行性（Dual Feasibility）：**
    
    $$\mu_i^* \ge 0 \; (\forall i=1\dots m)$$
    
4. **互补松弛性（Complementary Slackness）：**
    
$$\mu_i^* g_i(\mathbf{x}^*) = 0 \; (\forall i=1\dots m)$$


### 乘子符号表

假设拉格朗日函数均采用标准**全加号形式**：$L(\mathbf{x}, \boldsymbol{\mu}) = f(\mathbf{x}) + \sum_{i=1}^m \mu_i g_i(\mathbf{x})$

|**优化目标**|**约束条件形式**|**越界时的状态**|**乘子 μi​ 限制**|**物理/几何作用说明**|
|---|---|---|---|---|
|**最小化 $\min f$**|$g_i(\mathbf{x}) \le 0$ （标准型）|$g_i > 0$|**$\mu_i \ge 0$**|违界时 $\mu_i g_i > 0$，强行**拉高** $L$，形成**惩罚**（阻力）。|
|**最小化 $\min f$**|$g_i(\mathbf{x}) \ge 0$|$g_i < 0$|**$\mu_i \le 0$**|违界时 $\mu_i g_i > 0$，强行**拉高** $L$，形成**惩罚**（阻力）。|
|**最大化 $\max f$**|$g_i(\mathbf{x}) \le 0$|$g_i > 0$|**$\mu_i \le 0$**|违界时 $\mu_i g_i < 0$，强行**拉低** $L$，形成**惩罚**（阻力）。|
|**最大化 $\max f$**|$g_i(\mathbf{x}) \ge 0$|$g_i < 0$|**$\mu_i \ge 0$**|违界时 $\mu_i g_i < 0$，强行**拉低** $L$，形成**惩罚**（阻力）。|

> **极简统一记忆法**：
> 
> 记住标准型 **$\min f$ 且 $g_i \le 0 \implies \mu_i \ge 0$**。
> 
> 如果改变了 $g_i$ 的方向，或者将 $\min$ 改为 $\max$，乘子符号就**反转一次**。如果两者同时改，符号负负得正，保持不变。





### 什么是约束规范条件？


**约束规范条件（CQ）** 是保证“几何上的局部最优解”能够被“代数上的 KKT 方程”正确表达的**正则性条件**。

KKT 条件的核心几何含义是：**目标函数的梯度 $\nabla f(\mathbf{x}^*)$，可以被“激活约束”（即切于当前点的约束）的梯度 $\nabla g_i(\mathbf{x}^*)$ 线性组合出来**。

但如果约束在最优解处的**几何形状发生了退化**（如尖点、切点、梯度全为 0 等），几何上的阻力方向就无法用简单的梯度线性组合表示了。


在实际应用中，只要满足以下**任意一种**常见的 CQ 条件，KKT 条件的必要性就绝对成立：

1. **Slater 条件（凸优化中最常用）：**
    
    - **要求**：目标与约束为凸函数，且可行域内存在一个**严格可行点** $\mathbf{x}_0$，使得所有非线性不等式约束都满足严格小于零（$g_i(\mathbf{x}_0) < 0$）。
        
    - **含义**：可行域不能是单薄的“一片线/一点”，内部必须有“体积”。
        
2. **LICQ（线性独立约束规范，最通用）：**
    
    - **要求**：在最优解 $\mathbf{x}^*$ 处，所有**激活约束**（即 $g_i(\mathbf{x}^*) = 0$ 的约束）以及等式约束的梯度向量组 $\{\nabla g_i(\mathbf{x}^*), \nabla h_j(\mathbf{x}^*)\}$ 是**线性无关**的。
        
3. **仿射/线性约束规范（Affine CQ）：**
    
    - **要求**：所有的不等式约束 $g_i(\mathbf{x})$ 和等式约束 $h_j(\mathbf{x})$ 全都是**线性函数**（如 $Ax \le b, Cx = d$）。
    - **结论**：若所有约束都是线性的，**CQ 条件自动成立**，不需要任何额外验证！




### KKT 含义的理解


**KKT 的意思是，我们自己选取一些参数，在满足 CQ 的情况下，我们总可以找到一组参数使得参数满足一些条件的同时，四个性质也满足，并且对应的位置就是最优解。（凸优化中一定是全局最优解，非凸优化中可能是局部最优或者是鞍点。）**

KKT 的四个性质乍一看很唬人，但是我们可以通过直观的感受去理解并记忆这件事情。

如果没有限制条件，f 本身是凸的，因此我们通过梯度上升 / 梯度下降很容找到全局最优。但是现在有限制条件，我们通过拉格朗日函数引入限制条件的作用。

**如果取到全局最优的时候，没有触发任何限制条件，那么梯度等于 0 自然成立。同时可取所有的乘子都为 0 向量，自然得到对偶可行性和互补松弛性。**

如果取到全局最优的时候触发了一些限制条件，那么有一些 gi(x) 是等于 0 的，对于这一类 gi(x), 我们就可以调整其参数乘子，使得该点处的总梯度等于 0；

**这也能解释为什么乘子的符号和目标函数的最优化方向以及 g 的限制符号是有关的。**
**以 f 取 min 为例，定义梯度为函数值上升最快的方向，g <= 0**
**在边界处，f 为了下降，梯度取负，g 的梯度指向合法范围外部，与 f 梯度反方向方向相同，因此  grad(f) + μ * grad(g) = 0 中，μ 的取值大于等于 0**



1. **一阶平稳性（Stationarity）：**
$$\nabla_{\mathbf{x}} L(\mathbf{x}^*, \boldsymbol{\mu}^*, \boldsymbol{\lambda}^*) = \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \mu_i^* \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \lambda_j^* \nabla h_j(\mathbf{x}^*) = \mathbf{0}$$
    
2. **原始可行性（Primal Feasibility）：**
    $$g_i(\mathbf{x}^*) \le 0 \; (\forall i=1\dots m), \quad h_j(\mathbf{x}^*) = 0 \; (\forall j=1\dots p)$$
    
3. **对偶可行性（Dual Feasibility）：**
    $$\mu_i^* \ge 0 \; (\forall i=1\dots m)$$
    
4. **互补松弛性（Complementary Slackness）：**
    
$$\mu_i^* g_i(\mathbf{x}^*) = 0 \; (\forall i=1\dots m)$$






## QOJ 14725 Projection


我们以一道例题为例，来看一下如何应用 KKT 定理求解凸优化问题。


![[Pasted image 20261016173519.png]]




### 题解




假设我们已经将坐标取了绝对值（使得 $x_i \ge 0$），目标是求解以下优化问题：

$$\min_{\mathbf{y}} \frac{1}{2} \sum_{i=1}^n (y_i - x_i)^2$$

$$\text{s.t.} \quad y_i - l_i \le 0 \quad (\forall i)$$

$$-y_i \le 0 \quad (\forall i)$$

$$\frac{1}{2}\left( \sum_{i=1}^n y_i^2 - R^2 \right) \le 0$$

（注：给目标函数和球体约束加上乘数 $\frac{1}{2}$ 不影响最优解，但求导时会更简洁）



为每个约束引入乘子（拉格朗日乘子）：
- 矩形上限约束 $y_i \le l_i$ 对应 $\mu_i \ge 0$
- 矩形下限约束 $y_i \ge 0$ 对应 $\lambda_i \ge 0$
- 球体约束 $\sum y_i^2 \le R^2$ 对应 $\eta \ge 0$

拉格朗日函数定义为：

$$L(\mathbf{y}, \boldsymbol{\mu}, \boldsymbol{\lambda}, \eta) = \frac{1}{2} \sum_{i=1}^n (y_i - x_i)^2 + \sum_{i=1}^n \mu_i (y_i - l_i) - \sum_{i=1}^n \lambda_i y_i + \frac{\eta}{2} \left( \sum_{i=1}^n y_i^2 - R^2 \right)$$



根据 KKT 定理，最优解 $\mathbf{y}^*$ 和对偶变量必须满足以下条件：

#### ① 偏导数等于零（Stationarity）

对任意维度 $i$，对 $y_i$ 求偏导：

$$\frac{\partial L}{\partial y_i} = (y_i - x_i) + \mu_i - \lambda_i + \eta y_i = 0$$

整理得：

$$(1 + \eta) y_i = x_i - \mu_i + \lambda_i$$

#### ② 互补松弛条件（Complementary Slackness）

- $\mu_i (y_i - l_i) = 0$ 且 $\mu_i \ge 0$
- $\lambda_i (-y_i) = 0$ 且 $\lambda_i \ge 0$
- $\eta \left( \sum y_i^2 - R^2 \right) = 0$ 且 $\eta \ge 0$


我们开始利用题目所给的信息进行化简。

当单纯的矩形投影落在球外时，球体约束必然被激活（即最优解落在球面上 $\sum y_i^2 = R^2$），因此 **$\eta > 0$**。

对于任意 $x_i > 0$ 的维度：

1. **下限约束不激活**：因为 $x_i > 0$，最优解 $y_i$ 一定严格大于 $0$（如果 $y_i = 0$，增大 $y_i$ 可以同时靠近 $x_i$ 且保持可行性）。所以 $\lambda_i = 0$。
    
2. 偏导方程化简为：
    
    $$(1 + \eta) y_i = x_i - \mu_i \implies y_i = \frac{x_i - \mu_i}{1 + \eta}$$
    
3. **讨论上限乘子 $\mu_i$**：
    
    - **情况 A（未达上限）**：$y_i < l_i$。此时互补松弛条件要求 $\mu_i = 0$，代入得：
        
        $$y_i = \frac{x_i}{1 + \eta}$$
        
        这要求 $\frac{x_i}{1 + \eta} < l_i$。
        
    - **情况 B（达到上限）**：$y_i = l_i$。此时 $\mu_i \ge 0$，代入得：
        
        $$l_i = \frac{x_i - \mu_i}{1 + \eta} \implies \mu_i = x_i - (1 + \eta) l_i \ge 0$$
        
        这要求 $\frac{x_i}{1 + \eta} \ge l_i$。
        

综合情况 A 与情况 B，得出：

$$y_i = \min\left( \frac{x_i}{1 + \eta}, \; l_i \right)$$


令 **$\alpha = \frac{1}{1 + \eta}$**：

- 由于 $\eta > 0$，所以 $\alpha \in (0, 1)$。
    
- $y_i$ 的表达式变为：
    

$$y_i(\alpha) = \min(\alpha x_i, \; l_i)$$

**我们按照 l/x 降序排序，每一次枚举当前的 alpha 并带入求值检验。如果成立，说明当前的解就是全局最优。（KKT 定理保证）**

**复杂度 O(n log N)**


### Code：


注意实现细节。能不丢精度就不要丢精度。

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <cmath>
#include <iomanip>

using namespace std;

const int maxN = 1e5;
int need_rev[maxN + 10];
int n;
long long rect[maxN + 10];
long long input[maxN + 10];
long double output[maxN + 10];
long long R2 = 0;

bool check_rect() {
    long long d = 0;
    for (int i = 1; i <= n; i++) {
        int cur = min(rect[i], input[i]);
        d += cur * cur;
    }
    if (d <= R2) {
        for (int i = 1; i <= n; i++) {
            int cur = min(rect[i], input[i]);
            if (need_rev[i]) cout << -cur << ' ';
            else cout << cur << ' ';
        }
        cout << endl;
        return true;
    }
    return false;
}

struct Info {
    long long x;
    long long l;
    int id;
};

void solve() {
    cin >> n >> R2;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
        if (input[i] < 0) {
            input[i] = -input[i];
            need_rev[i] = true;
        }
        else need_rev[i] = false;
    }

    for (int i = 1; i <= n; i++) {
        cin >> rect[i];
    }
    if (check_rect()) return;

    long long sum = 0;
    vector<Info> tmp;
    for (int i = 1; i <= n; i++) {
        if (input[i] == 0) continue;
        tmp.push_back({ input[i], rect[i], i });
        sum += rect[i] * rect[i];
    }
    sort(tmp.begin(), tmp.end(), [&](Info& a, Info& b) {
        return a.l * b.x > b.l * a.x;
        });

    long double x_sum = 0;

    for (int i = 0; i < tmp.size(); i++) {
        auto [x, l, id] = tmp[i];
        sum -= l * l;
        x_sum += x * x;
        // cout << sum << ' ' << x_sum << endl;
        if (R2 < sum) continue;
        long double alpha = sqrt((long double)(R2 - sum) / (long double)x_sum);
        // cout << alpha << endl;
        if (alpha * x > l) continue;
        if (i < tmp.size() - 1) {
            if (alpha * tmp[i + 1].x < tmp[i + 1].l) continue;
        }
        for (int k = i + 1; k < tmp.size(); k++) {
            output[tmp[k].id] = tmp[k].l;
        }
        for (int k = 0; k <= i; k++) {
            output[tmp[k].id] = alpha * tmp[k].x;
        }
        break;
    }

    for (int i = 1; i <= n; i++) {
        if (input[i] == 0) {
            cout << 0 << ' ';
        }
        else if (need_rev[i]) {
            cout << -output[i] << ' ';
        }
        else {
            cout << output[i] << ' ';
        }
    }
    cout << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cout << std::fixed << setprecision(12);
    int t;
    cin >> t;
    for (int i = 1; i <= t; i++) {
        solve();
    }
    return 0;
}






```







