![[Pasted image 20260803190803.png]]


**题解：**

这是一个排列组合题。


**首先，每个点由红黑两种状态，因此采用二分图的方式去思考是十分正确且合理的。**

**显然：**
**Edge 红红 + Edge 红黑  =  n - 1;**
**Edge 黑黑 + Edge 红黑  =  n - 1;**

**为了最大化边的数量，我们需要最小化  Edge 红黑**

**同时，由于同色点内部不能成环，因此 Edge 红红 <= 点红红  - 1， Edge 黑黑 <= 点黑黑 - 1，** 

**为了尽可能平均的产生红红边和黑黑边，我们希望点的数量均分。**


**于是分类讨论。**

**n 为偶数时， 各 n / 2 个， Edge 红黑有 n / 2条，同时红点和黑点内部自由连边，构成一棵生成树。根据 Cayley 定理，k 个点的生成树数量为 (k) ^ (k  - 2)**

**ans = C(n, k) * (n / 2)! * ((k) ^ (k - 2)) ^ 2;**

**C(n , k) n 个中选一半**
**(n / 2)! 两两配对**
**((k) ^ (k - 2)) ^ 2 两个点集各自的生成树**



**n 为奇数时， 一边 n / 2 个，另一边 n / 2 + 1 个， Edge 红黑有 n / 2 + 1条，不妨设红点为 n / 2 个。红点内部仍然是一颗生成树。但是此时黑点内部是一个由两棵树组成的森林，并且刚好两棵树各有一个黑点连到同一个红点。我们根据这两个黑点的连边与原本森林的形态，可将所有情况一一映射到 (n / 2 + 1) 个点生成树 与树中任意一条边的组合。**

**ans = C(n, k) * 2 * (n / 2) * (n / 2 - 1)! * ((k) ^ (k - 2)) * (k + 1) ^ (k - 1) * k;**

**C(n, k)  n 个中选一半**
**\* 2 一半给黑，一半给红，因为数量不一致，所以有两种情况**
 **(n / 2) 挑出一个点作为连两条边的点**
 **(n / 2 - 1)! 剩下 n / 2 - 1 两两配对，扣除一条边因为有一个点需要映射两个点**
  **((k) ^ (k - 2)) 较少的那个点集的生成树**
  **(k + 1) ^ (k - 1) * k 较大的那个点集的森林的数目**




## Code :



```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

int n;
const int mod = 998244353;

long long quick(long long base, long long pow) {
    if (pow == 1) return base;
    if (pow == 0) return 1;

    auto res = quick(base, pow / 2);
    res = res * res % mod;
    if (pow & 1) res = res * base % mod;
    return res;
}

const int maxN = 1e6;
long long f[maxN + 10];
long long rev_f[maxN + 10];

void pre() {
    f[0] = 1;
    rev_f[0] = 1;
    for (int i = 1; i <= n; i++) {
        f[i] = f[i - 1] * i % mod;
    }
    rev_f[n] = quick(f[n], mod - 2);
    for (int i = n - 1; i >= 1; i--) {
        rev_f[i] = rev_f[i + 1] * (i + 1) % mod;
    }
}

long long C(int n, int k) {
    long long ans = 1;
    ans = f[n];
    ans = ans * rev_f[k] % mod;
    ans = ans * rev_f[n - k] % mod;
    return ans;
}



void solve() {
    cin >> n;
    pre();

    if (n == 3) {
        cout << 6 << endl;
        return;
    }

    if (n == 4) {
        cout << 12 << endl;
        return;
    }


    if (n & 1) {
        long long ans = 1;
        int half = n / 2;
        ans = C(n, half);
        ans = (ans * half) % mod;
        ans = (ans * f[half - 1]) % mod;
        auto tree = quick(half, half - 2);
        auto tree2 = quick(half + 1, half - 1);
        ans = (ans * tree) % mod;
        ans = (ans * tree2) % mod;
        ans = (ans * half) % mod;
        ans = ans * 2 % mod;
        cout << ans << endl;
    }
    else {
        long long ans = 1;
        int half = n / 2;
        ans = C(n, half);
        ans = (ans * f[half]) % mod;
        auto tree = quick(half, half - 2);
        ans = (ans * tree) % mod;
        ans = (ans * tree) % mod;
        cout << ans << endl;
    }
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    solve();

    return 0;
}



```