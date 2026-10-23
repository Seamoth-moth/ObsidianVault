



![[Pasted image 20260923232601.png]]



## 题解：


容易观察到，对于每个素数 p， lcm 会取出现幂次中的最大值，而 p1 \* p2 * ... * pn 会取所有幂次之和。

**于是问题转化为：给定数列 \[ai], 以及数 x, 要求数列 \[bi] 使得对于每一个 i 都有 bi <= ai 同时 sumBi =  x + maxBi**

这个问题一望而知的不容易。**容易想到搜索的做法，进而，有搜索，就一定要想到 dp**

为了去重，我们需要枚举每一个位置 i 和最大值 m,要求 m 是 bi 的最大值并且位置 i 第一次出现最大值。

**外层循环 m: 内层求 suff\[pos]\[sum] 表示到 pos 位置，前缀和为 sum 的数列种类。要求转移过程中，当前位置的取值为 min(m - 1, ai) （因为限制 i 之前的数的值都小于 m）pre\[pos]\[sum] 表示到 pos 位置，前缀和为 sum 的数列种类。要求转移过程中，当前位置的取值为 min(m, ai) （因为限制 i 之后的数的值都小于等于 m）**

**统计答案：对于每一个位置，如果可以取  m, 那么 ans += suff\[i -1]\[k] + pre\[i + 1]\[x - k]**

总复杂度 O(x * n * max(ai))

**同时我们可以证明，这个算法对于整体仍然是使用的，因为 x 受限于 5e5 内素数对应的次幂，同时单轮算法内部，这个算法不会被调用很多次。**


**实现细节：**
**1、前缀转移上限是 upper - 1，后缀是 upper**
**2、滑动窗口维护和的部分，注意边界问题。**
**3、枚举最终位置，位置一定要能取到最大值。**



## Code:




```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;

const int maxM = 5e5;
const int maxN = 2e5;
int input[maxN + 10];
const long long mod = 1e9 + 7;
vector<pair<int, int>> tmp;
int n;
long long x;

int a[maxN + 10];
long long suff[maxN + 10][30];
long long pre[maxN + 10][30];

long long solve_dp(int limit, int sz) {
    int max_a = 0;
    for (int i = 1; i <= sz; i++) max_a = max(max_a, a[i]);

    long long res = 0;

    for (int upper = 1; upper <= max_a; upper++) {
        for (int k = 0; k <= sz + 1; k++) {
            for (int j = 0; j <= limit; j++) suff[k][j] = 0, pre[k][j] = 0;
        }
        pre[0][0] = 1; suff[sz + 1][0] = 1;
        // prefix
        for (int i = 1; i <= sz; i++) {
            long long sum = 0;
            int l = min(a[i], upper - 1);
            for (int s = 0; s <= limit; s++) {
                sum += pre[i - 1][s];
                if (s - l - 1 >= 0) sum -= pre[i - 1][s - l - 1];
                sum = (sum + mod) % mod;
                pre[i][s] = sum;
            }
        }

        for (int i = sz; i >= 1; i--) {
            long long sum = 0;
            int l = min(a[i], upper);
            for (int s = 0; s <= limit; s++) {
                sum += suff[i + 1][s];
                if (s - l - 1 >= 0) sum -= suff[i + 1][s - l - 1];
                sum = (sum + mod) % mod;
                suff[i][s] = sum;
            }
        }

        for (int i = 1; i <= sz; i++) {
            if (a[i] < upper) continue;
            for (int k = 0; k <= limit; k++) {
                res += pre[i - 1][k] * suff[i + 1][limit - k];
                res %= mod;
            }
        }
    }
    return res;
}






void solve() {
    cin >> n >> x;
    tmp.clear();
    for (int i = 1; i <= n; i++) cin >> input[i];
    for (int i = 1; i <= n; i++) {
        int u = input[i];
        // cout << u << ' ' << endl;
        for (int p = 2; p * p <= u; p++) {
            if (u % p == 0) {
                int c = 0;
                while (u % p == 0) c++, u /= p;
                // cout << p << ' ' << c << endl;
                tmp.push_back({ p ,c });
            }
        }
        if (u > 1) tmp.push_back({ u, 1 });
    }

    sort(tmp.begin(), tmp.end(), [&](auto& a, auto& b) {
        return a.first < b.first;
        });

    // for (auto [u, v] : tmp) {
    //     cout << u << ' ' << v << endl;
    // }
    long long ans = 1;
    vector<pair<int, int>> x_div;
    for (long long i = 2; i * i <= x; i++) {
        if (x % i == 0) {
            int c = 0;
            while (x % i == 0) c++, x /= i;
            x_div.push_back({ i, c });
        }
    }
    if (x > 1) x_div.push_back({ x, 1 });


    int k = 0;
    for (int i = 0; i < tmp.size(); ) {
        int j = i;
        long long c = 0;
        while (j < tmp.size() && tmp[i].first == tmp[j].first) c += tmp[j].second, j++;
        if (k < x_div.size() && x_div[k].first == tmp[i].first) {
            for (int t = i, idx = 1; t < j; t++, idx++) {
                a[idx] = tmp[t].second;
            }
            ans = ans * solve_dp(x_div[k].second, j - i) % mod;
            k++;
        }
        else if (k < x_div.size() && x_div[k].first < tmp[i].first) {
            // cout << x_div[k].first << ' ' << tmp[i].first << endl;
            // cout << "!!!" << endl;
            ans = 0; break;
        }
        else {
            ans = ans * (c + 1) % mod;
        }
        i = j;
    }
    if (k < x_div.size()) ans = 0;
    cout << ans << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int t;
    cin >> t;
    for (int i = 0; i < t;i++) {
        solve();
    }
    return 0;
}



```











