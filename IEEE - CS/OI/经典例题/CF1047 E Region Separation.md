
![[Pasted image 20260612174602.png]]
![[Pasted image 20260612174613.png]]




## 题解：


**本题最难的点在于，限制条件极多。初见上，完全不知道从何下手。**
**于是我们需要删繁就简。**

**首先，本题有三个约束：层级，区域和区域和相同。后两个我们可以打包处理。**

**先不考虑层级，只考虑将一个树切割成若干权值相等的块。容易观察出，块的因数肯定是树的权值和，不妨设总和为 sum，块大小为 d，总共有 sum / d = k 个块。**

**那么，所有子树和为 d 的倍数的子树一共有多少个？答案正好是 k 个。**
**下证明：树能够划分为 k 个大小为 d 的块当且仅当树中有 k 个节点的子树和是 d 的倍数。**

**充分性：已知有 k 个块，选取其中深度最大的块。该块不可能有任何字块是 d 倍数，否则与深度最大矛盾。同时，该块和一定是 d，否则除掉该块之后，剩下的 sum < (k - 1) d，不能存在划分。**
**去掉这个块，得到一个新的，有 k - 1 个块的子树。递归得证。**

**必要性：假设存在这样的划分。k = 1 时成立。**
**k = n 的时候，像充分性中表述的那样删掉一块，然后得到 k = n - 1 的情况。**

**于是得证。**



**那么，现在我们就得到了一种判断划分总和 d 是否成立的方法。**
**如果枚举每个 d，朴素复杂度是 O(d 的数量 * n) 会爆炸，于是考虑优化。**
**我们观察到，如果一个子树的和是 s，整个树总和是 sum，那么对于任意 gcd(s, sum) ,这个子树都能产生贡献。**

**于是我们跑一遍dfs，对于每个子树，cnt\[gcd(sum, s)]++;**

**然后跑一遍高维狄利克雷前缀和。对于每一个素数 p，如果 d * p 的状态存在，那么 d 状态就可以由 d * p 转移而来。**
**（理解，假设素数为 a, b, c, d 对应指数 m, n, p, q, 那么跑完前缀和之后，对应的就是对应指数都大于等于 m, n, p, q 的数的总和）**

**复杂度 Sum 素数的个数 * sum 因数的个数。** 

**于是我们在 O(n log n) 时间内得出了所有可能的划分 d**



**那么加入 level 之后呢？**
**观察出一个结论：如果划分 d1，d2 均可行，且 d1 是 d2 的因数，那么就可以以 d1 为大小在 d2 上建立一层新的层次划分。**

**原因：既然存在，那么每个 d2 块至少是 2 个 d1 块加起来。**

**于是跑一遍 dp 就可以了。枚举所有符合条件的 d，排序，然后 O(d ^ 2) dp**



**实现细节：**
**1、枚举素数和因数的时候，记得用 long long，不然会爆看似无原因的 TLE，会很不幸...**
**2、sum / d 会很大。如果考虑优化的话，我们就只记录那些 sum / gcd(s, sum) <= n 的数，然后用 cnt\[k] 来表示贡献个数。**

**那么这个时候，狄利克雷前缀和的形式就要稍微变一变。这个时候就是小的 k 转移到大的 k**
**（因为 k 越小意味着 d 越大）**




## Code：


**加上优化的代码：**

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <map>

using namespace std;

const int maxN = 1e6;
int input[maxN + 10];
long long sum = 0;
int cnt[maxN + 10];
int valid[maxN + 10];
int dp[maxN + 10];
int n;
long long mod = 1e9 + 7;

vector<int> adj[maxN + 10];
const int root = 1;

vector<long long> get_primes(long long n) {
    vector<long long> ans;
    for (long long i = 2; i * i <= n; i++) {
        if (n % i == 0) ans.push_back(i);
        while (n % i == 0) n /= i;
    }
    if (n > 1) ans.push_back(n);
    return ans;
}

vector<long long> get_divisors(long long n) {
    vector<long long> ans;
    for (long long i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            ans.push_back(i);
            if (i * i != n) ans.push_back(n / i);
        }
    }
    return ans;
}

long long gcd(long long a, long long b) {
    if (b > a) return gcd(b, a);
    if (!b) return a;
    return gcd(b, a % b);
}

long long dfs(int cur, int fa) {
    long long s = input[cur];
    for (auto neighbot : adj[cur]) {
        if (neighbot == fa) continue;
        s += dfs(neighbot, cur);
    }
    long long tmp = gcd(s, sum);
    if (sum / tmp <= n) cnt[sum / tmp]++;
    return s;
}

void solve() {
    dfs(root, root);
    vector<long long> p = get_primes(sum);
    vector<long long> divisors = get_divisors(sum);
    sort(divisors.rbegin(), divisors.rend());

    for (long long prime : p) {
        for (long long d : divisors) {
            if (sum / d > n) continue;
            if (prime <= sum / d && sum % (prime * d) == 0) {
                cnt[sum / d] += cnt[sum / (prime * d)];
            }
        }
    }

    vector<long long> valid;
    for (auto d : divisors) {
        if (sum / d > n) continue;
        if (cnt[sum / d] == sum / d) valid.push_back(sum / d);
    }

    sort(valid.begin(), valid.end());


    long long ans = 0;
    vector<long long> dp = vector<long long>(valid.size(), 0);

    dp[0] = 1;
    for (int i = 0; i < valid.size(); i++) {
        for (int j = i + 1; j < valid.size(); j++) {
            if (valid[j] % valid[i] == 0) {
                dp[j] += dp[i];
                dp[j] %= mod;
            }
        }
    }

    for (int i = 0; i < valid.size(); i++) {
        ans = (ans + dp[i]) % mod;
    }
    cout << ans << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
        sum += input[i];
    }
    int tmp;
    for (int i = 1; i <= n - 1; i++) {
        cin >> tmp;
        adj[tmp].push_back(i + 1);
        adj[i + 1].push_back(tmp);
    }

    solve();
    return 0;
}


```



**原本的代码：**

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <map>

using namespace std;

const int maxN = 1e6;
int input[maxN + 10];
long long sum = 0;
int n;
long long mod = 1e9 + 7;

vector<int> adj[maxN + 10];
const int root = 1;

vector<long long> get_primes(long long n) {
    vector<long long> ans;
    for (long long i = 2; i * i <= n; i++) {
        if (n % i == 0) ans.push_back(i);
        while (n % i == 0) n /= i;
    }
    if (n > 1) ans.push_back(n);
    return ans;
}

vector<long long> get_divisors(long long n) {
    vector<long long> ans;
    for (long long i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            ans.push_back(i);
            if (i * i != n) ans.push_back(n / i);
        }
    }
    return ans;
}

long long gcd(long long a, long long b) {
    if (b > a) return gcd(b, a);
    if (!b) return a;
    return gcd(b, a % b);
}


vector<long long> tmp;
map<long long, int> bucket;
int small[maxN + 10];
int big[maxN + 10];

long long dfs(int cur, int fa) {
    long long s = input[cur];
    for (auto neighbot : adj[cur]) {
        if (neighbot == fa) continue;
        s += dfs(neighbot, cur);
    }
    tmp.push_back(gcd(s, sum));
    return s;
}

void solve() {
    dfs(root, root);
    vector<long long> p = get_primes(sum);
    vector<long long> divisors = get_divisors(sum);
    sort(divisors.rbegin(), divisors.rend());
    sort(tmp.begin(), tmp.end());

    for (int i = 0; i < tmp.size(); ) {
        int j = i;
        while (j < tmp.size() && tmp[j] == tmp[i]) j++;
        bucket[tmp[i]] = j - i;
        i = j;
    }

    for (long long prime : p) {
        for (long long d : divisors) {
            if (prime <= sum / d && sum % (prime * d) == 0) {
                bucket[d] += bucket[prime * d];
            }
        }
    }

    vector<long long> valid_x;
    for (auto d : divisors) {
        if (bucket[d] == sum / d) valid_x.push_back(d);
    }
    sort(valid_x.begin(), valid_x.end());

    long long ans = 0;
    vector<long long> dp = vector<long long>(valid_x.size(), 0);
    dp[valid_x.size() - 1] = 1;
    for (int i = valid_x.size() - 2; i >= 0; i--) {
        for (int j = i + 1; j <= valid_x.size() - 1; j++) {
            if (valid_x[j] % valid_x[i] == 0) {
                dp[i] += dp[j];
                dp[i] %= mod;
            }
        }
    }

    for (int i = 0; i < valid_x.size(); i++) {
        // cout << dp[i] << endl;
        ans += dp[i];
        ans %= mod;
    }

    cout << ans << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
        sum += input[i];
    }
    int tmp;
    for (int i = 1; i <= n - 1; i++) {
        cin >> tmp;
        adj[tmp].push_back(i + 1);
        adj[i + 1].push_back(tmp);
    }

    solve();
    return 0;
}



```














