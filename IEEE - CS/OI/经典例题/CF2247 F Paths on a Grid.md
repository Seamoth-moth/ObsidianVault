
![[Pasted image 20260725204036.png]]
![[Pasted image 20260725204047.png]]




## 题解：


**初始思路并不困难。**

**首先所有的格子可以分为两类：有路径经过 & 无路径经过，二者组成的好的集合必定不可能与彼此相交，因此分开讨论。**

**对于无路径经过很简单 ，ans = 2 ^ size - 1**
**对于有路径经过，如果经过A必定经过B，如果经过B必定经过A，按照这个规则划分为若干类，每一类的 ans = 2 ^size - 1**

**问题来了，如何快速求出每一类的划分呢？**



要判断 $P(x) = P(y)$，最优雅且高效的方法是：**随机边权 DP / 路径哈希 (Randomized DP / Path Hashing)**。

由于整张图是一个 DAG（有向无环图），我们可以用**随机多项式/随机边权**来唯一标识一个节点所覆盖的“路径集合”。


如果我们将网格图上的每条有效转移边 $e = (u \to v)$ 赋予一个随机生成的边权 $w(e) \in [1, \text{MOD}-1]$，那么：

- 一条路径 $P$ 的权值定义为路径上所有边权的乘积：
    $$W(P) = \prod_{e \in P} w(e)$$
    
- 节点 $x$ 的“路径集合哈希值” $H(x)$ 定义为**所有经过 $x$ 的合法路径权值之和**：
    $$H(x) = \sum_{P \in P(x)} W(P)$$
    

根据 **Schwartz-Zippel 定理**，如果 $P(x) = P(y)$，则 $H(x)$ 必然恒等于 $H(y)$；而只要边权是随机选择的，如果 $P(x) \neq P(y)$，两者的哈希值 $H(x)$ 与 $H(y)$ 碰撞的概率极其微小（接近于 $0$）。



**具体地，算法流程如下：**

**Step 1: 确定可达点集 $R$ 与不可达点集 $U$**
1. 从 $(1,1)$ 出发做一次 DP/BFS，记录哪些点能从 $(1,1)$ 到达；
2. 从 $(n,m)$ 反向做一次 DP/BFS，记录哪些点能到达 $(n,m)$；
3. **可达点 $R$**：既能从 $(1,1)$ 到达，又能到达 $(n,m)$ 的自由格子（`1`）；
4. **不可达点 $U$**：其余所有格子（包括障碍物 `0` 和无法构成长路径的 `1`）。


**Step 2: 给网格图上的边赋予随机权值**
对于所有连接可达点之间的有效边 $e = u \to v$（即向下和向右的边）：
- 随机生成边权 $w(u \to v)$。
- _(推荐做双哈希，即取两个不同的随机大质数模数 $\text{mod}_1, \text{mod}_2$，或使用 `unsigned long long` 自然溢出，防止哈希冲突)_。
**(单素数哈希非常容易出问题，详见生日悖论)**


**Step 3: 前向与后向 DP 求哈希值**
对于每一个可达点 $u \in R$：
1. **前向 DP ($f[u]$)**：从 $(1,1)$ 到 $u$ 的所有路径权值和。
    - 初始化 $f[(1,1)] = 1$
    - 转移公式：$f[u] = \sum_{v \to u} f[v] \times w(v \to u)$

2. **后向 DP ($g[u]$)**：从 $u$ 到 $(n,m)$ 的所有路径权值和。
    - 初始化 $g[(n,m)] = 1$
    - 转移公式：$g[u] = \sum_{u \to v} g[v] \times w(u \to v)$

3. **计算总哈希**：$H(u) = f[u] \times g[u] \pmod{\text{MOD}}$。


**Step 4: 等价类分组与答案统计**
1. 将所有 $u \in R$ 按照其哈希值 $H(u)$ 进行分组（用 `std::map` 或 `std::sort`）；
2. 统计各个组的大小 $k$，累加贡献 $2^k - 1$；
3. 加上不可达点集的贡献 $2^{\vert{}U\vert{}} - 1$。
    

$$\text{Total Ans} = (2^{\vert{}U\vert{}} - 1) + \sum_{C_i} (2^{\vert{}C_i\vert{}} - 1) \pmod{998244353}$$


## Code：


```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <queue>
#include <random>
#include <unordered_map>
#include <chrono>

using namespace std;

int n, m;
const int maxN = 1e6;
int visited[maxN + 10];
int valid_end[maxN + 10];
int valid_start[maxN + 10];
vector<string> input;

int dx_end[2] = { 0, -1 };
int dy_end[2] = { -1, 0 };
int dx_start[2] = { 0, 1 };
int dy_start[2] = { 1, 0 };

const int mod = 998244353;
const int mod2 = 1e9 + 7;
long long ans = 0;

long long val[maxN + 10][2];
long long dp_start[maxN + 10];
long long dp_end[maxN + 10];
long long val2[maxN + 10][2];
long long dp_start2[maxN + 10];
long long dp_end2[maxN + 10];

bool isFree(int r, int c) {
    return input[r - 1][c - 1] == '1';
}

void clr() {
    for (int i = 1; i <= n * m; i++) {
        valid_start[i] = false;
        valid_end[i] = false;
        visited[i] = false;
        val[i][0] = 0;
        val[i][1] = 0;
        dp_start[i] = 0;
        dp_end[i] = 0;
        val2[i][0] = 0;
        val2[i][1] = 0;
        dp_start2[i] = 0;
        dp_end2[i] = 0;
    }
}

void bfs_end() {
    for (int i = 1; i <= n * m; i++) {
        visited[i] = false;
    }
    // from end 
    queue<pair<int, int>> q;
    q.push({ n, m });

    visited[n * m] = 1;
    valid_end[n * m] = 1;

    while (!q.empty()) {
        auto [r, c] = q.front();
        q.pop();

        for (int i = 0;i < 2; i++) {
            int nr = r + dx_end[i];
            int nc = c + dy_end[i];

            if (nr <= 0 || nc <= 0) continue;
            if (!isFree(nr, nc)) continue;
            int idx = (nr - 1) * m + nc;
            if (visited[idx]) continue;
            visited[idx] = true;
            valid_end[idx] = true;
            q.push({ nr, nc });
        }
    }
}

void bfs_start() {
    for (int i = 1; i <= n * m; i++) {
        visited[i] = false;
    }
    // from start
    queue<pair<int, int>> q;
    q.push({ 1, 1 });

    visited[1] = 1;
    valid_start[1] = 1;

    while (!q.empty()) {
        auto [r, c] = q.front();
        q.pop();

        for (int i = 0;i < 2; i++) {
            int nr = r + dx_start[i];
            int nc = c + dy_start[i];

            if (nr > n || nc > m) continue;
            if (!isFree(nr, nc)) continue;
            int idx = (nr - 1) * m + nc;
            if (visited[idx]) continue;
            visited[idx] = true;
            valid_start[idx] = true;
            q.push({ nr, nc });
        }
    }


}


mt19937 rng;
uniform_int_distribution dist = uniform_int_distribution(1, mod - 1);
uniform_int_distribution dist2 = uniform_int_distribution(1, mod2 - 1);

vector<pair<long long, long long>> f;
int notreach_cnt;

void sethash() {
    for (int r = 1; r <= n; r++) {
        for (int c = 1; c <= m; c++) {
            int idx = (r - 1) * m + c;
            for (int i = 0; i < 2; i++) {
                int nr = r + dx_start[i];
                int nc = c + dy_start[i];

                if (nr > n || nc > m) continue;
                int nidx = (nr - 1) * m + nc;
                if (!valid_end[nidx] || !valid_start[nidx]) continue;
                val[idx][i] = dist(rng);
                val2[idx][i] = dist2(rng);
            }
        }
    }
}

void dp_from_start() {
    // from start
    dp_start[1] = 1;
    dp_start2[1] = 1;
    for (int r = 1; r <= n; r++) {
        for (int c = 1; c <= m; c++) {
            if (r == 1 && c == 1) continue;
            int idx = (r - 1) * m + c;
            if (!valid_end[idx] || !valid_start[idx]) continue;
            for (int i = 0; i < 2; i++) {
                int nr = r + dx_end[i];
                int nc = c + dy_end[i];
                if (nr <= 0 || nc <= 0) continue;
                int nidx = (nr - 1) * m + nc;
                if (!valid_end[nidx] || !valid_start[nidx]) continue;
                dp_start[idx] += dp_start[nidx] * val[nidx][i];
                dp_start[idx] %= mod;
                dp_start2[idx] += dp_start2[nidx] * val2[nidx][i];
                dp_start2[idx] %= mod2;
            }
        }
    }
}

void dp_from_end() {
    // from start
    dp_end[m * n] = 1;
    dp_end2[m * n] = 1;
    for (int r = n; r >= 1; r--) {
        for (int c = m; c >= 1; c--) {
            if (r == n && c == m) continue;
            int idx = (r - 1) * m + c;
            if (!valid_end[idx] || !valid_start[idx]) continue;
            for (int i = 0; i < 2; i++) {
                int nr = r + dx_start[i];
                int nc = c + dy_start[i];
                if (nr > n || nc > m) continue;
                int nidx = (nr - 1) * m + nc;
                if (!valid_end[nidx] || !valid_start[nidx]) continue;
                dp_end[idx] += dp_end[nidx] * val[idx][i];
                dp_end[idx] %= mod;
                dp_end2[idx] += dp_end2[nidx] * val2[idx][i];
                dp_end2[idx] %= mod2;
            }
        }
    }
}

void get_join() {
    f.clear();
    notreach_cnt = 0;

    int idx = 0;
    for (int r = 1; r <= n; r++) {
        for (int c = 1; c <= m; c++) {
            idx++;
            if (!valid_end[idx] || !valid_start[idx]) { notreach_cnt++; continue; }
            long long id = dp_start[idx] * dp_end[idx] % mod;
            long long id2 = dp_start2[idx] * dp_end2[idx] % mod2;
            f.push_back({ id, id2 });
        }
    }

    sort(f.begin(), f.end());
}

long long quick(long long base, long long p) {
    if (p == 0) return 1;
    if (p == 1) return base;
    auto res = quick(base, p / 2);
    res = res * res % mod;
    if (p & 1) return (res * base) % mod;
    return res;
}

void get_ans() {
    ans = 0;
    for (int i = 0; i < f.size();) {
        int j = i;
        while (j < f.size() && f[j] == f[i]) j++;
        ans += quick(2, j - i) - 1;
        ans %= mod;
        i = j;
    }
    ans += quick(2, notreach_cnt) - 1;
    ans = ((ans % mod) + mod) % mod;
}



void solve() {
    cin >> n >> m;
    input.clear();

    clr();

    string tmp;
    for (int i = 1; i <= n; i++) {
        cin >> tmp;
        input.push_back(tmp);
    }

    bfs_end();
    bfs_start();

    sethash();

    dp_from_start();
    dp_from_end();

    get_join();

    get_ans();

    cout << ans << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    auto c = chrono::steady_clock().now().time_since_epoch().count();
    rng = mt19937(c);

    int t;
    cin >> t;
    for (int i = 0; i < t; i++) {
        solve();
    }
    return 0;

}



```



