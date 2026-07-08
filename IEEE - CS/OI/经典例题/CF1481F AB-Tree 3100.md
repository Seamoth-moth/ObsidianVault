

![[Pasted image 20260614202841.png]]
![[Pasted image 20260614202912.png]]
![[Pasted image 20260614202925.png]]





## 题解：


**首先，观察到这个题的答案至少是树的深度。**
**如果 a 能够刚好填满树的若干层，那么答案就是树的深度。这一步我们可以用多重背包dp + 二次幂拆分 + bitset 优化，达到 O(n ^ 3/2  / w) 复杂度，同时用 history 和 choice维护每一步的选择。**

**那么，如果不能拆分呢？**

**我们考虑当前层不能完美拆分。即剩余的 a 和 b 的选择数都小于该层的节点总数。**
**因为要贪婪地选取，我们希望一个位置的改变带来的影响最小，于是我们希望叶子尽可能填满。**

**假设有 m 个叶子， n 个非叶子。而每个叶子又必定对应至少一个子节点，于是就有 a + b 剩余总次数 >= m + 2n** 
**由容斥原理，必定有一个选项大于 n！**

**于是我们可以让那一项填满 n 和 m 中的若干项，剩下的另一项可以填满剩余的所有，答案就是树的深度 + 1；**



**本题归根结底还是思维题，发现这个性质的过程是不容易的。**


```cpp
#include <vector>
#include <algorithm>
#include <iostream>
#include <bitset>

using namespace std;

const int root = 1;

int n;
int x;
const int maxN = 1e5;

vector<int> depth_tree[maxN + 10];
vector<int> depth_leaf[maxN + 10];
int cnt[maxN + 10];
int depth[maxN + 10];

vector<int> adj[maxN + 10];

int a, b;

void bfs(int cur, int fa) {
    bool is_child = true;
    depth[cur] = depth[fa] + 1;
    for (auto c : adj[cur]) {
        if (c == fa) continue;
        bfs(c, cur);
        is_child = false;
    }
    cnt[depth[cur]]++;
    if (is_child) depth_leaf[depth[cur]].push_back(cur);
    else depth_tree[depth[cur]].push_back(cur);
}

vector<int> depths;
vector<pair<int, int>> choice;
vector<bitset<maxN + 10>> history;

int sol[maxN + 10];
int height = 0;
int res[maxN + 10];

void output();
void simulate();

void solve() {
    bitset<maxN + 10> dp = bitset<maxN + 10>(0);
    dp[0] = 1;
    history.push_back(dp);
    choice.push_back({ 0, 0 });
    for (int i = 1; i <= n + 1; i++) {
        if (!cnt[i]) { height = i - 1; break; }
        depths.push_back(cnt[i]);
    }
    sort(depths.begin(), depths.end());
    for (int i = 0; i < depths.size(); ) {
        int j = i;
        while (j < depths.size() && depths[i] == depths[j]) j++;
        int tmp = j - i;
        for (int k = 1; k <= tmp; k *= 2) {
            dp = (dp << (depths[i] * k)) | dp;
            history.push_back(dp);
            choice.push_back({ depths[i], k });
            tmp -= k;
        }
        if (tmp) {
            dp = (dp << (depths[i] * tmp)) | dp;
            history.push_back(dp);
            choice.push_back({ depths[i], tmp });
        }
        i = j;
    }

    if (dp[a] == 1) {
        cout << height << endl;
        output();
    }
    else {
        cout << height + 1 << endl;
        simulate();
    }
}

void output() {
    int tot = a;
    for (int i = history.size() - 1; i >= 1; i--) {
        if (history[i - 1][tot] == 1) continue;
        tot -= choice[i].first * choice[i].second;
        sol[choice[i].first] += choice[i].second;
    }

    for (int h = 1; h <= height; h++) {
        if (sol[cnt[h]]) {
            sol[cnt[h]]--;
            for (auto i : depth_leaf[h]) {
                res[i] = 1;
            }
            for (auto i : depth_tree[h]) {
                res[i] = 1;
            }
        }
    }

    for (int i = 1; i <= n; i++) {
        cout << (char)('b' - res[i]);
    }
    cout << endl;
}

void simulate() {
    for (int h = 1; h <= height; h++) {
        if (cnt[h] <= a) {
            a -= cnt[h];
            for (auto i : depth_leaf[h]) {
                res[i] = 1;
            }
            for (auto i : depth_tree[h]) {
                res[i] = 1;
            }
            continue;
        }
        if (cnt[h] <= b) {
            b -= cnt[h];
            continue;
        }

        if (depth_tree[h].size() <= a) {
            a -= depth_tree[h].size();
            for (auto i : depth_tree[h]) {
                res[i] = 1;
            }
            for (auto i : depth_leaf[h]) {
                if (a) {
                    res[i] = 1;
                    a--;
                }
                else {
                    b--;
                }
            }
        }
        else {
            b -= depth_tree[h].size();
            for (auto i : depth_leaf[h]) {
                if (b) {
                    b--;
                }
                else {
                    res[i] = 1;
                    a--;
                }
            }
        }


    }


    for (int i = 1; i <= n; i++) {
        cout << (char)('b' - res[i]);
    }
    cout << endl;
}




int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n >> x;

    a = x;
    b = n - x;
    int tmp;
    for (int i = 2; i <= n; i++) {
        cin >> tmp;
        adj[tmp].push_back(i);
        adj[i].push_back(tmp);
    }

    bfs(root, root);
    // for (int i = 1; i <= n; i++) {
    //     cout << i << " :";
    //     for (auto e : adj[i]) {
    //         cout << e << ' ';
    //     }
    //     cout << endl;
    // }

    // for (int i = 1; i <= n; i++) {
    //     if (!cnt[i]) break;
    //     cout << i << ' ' << cnt[i] << endl;
    // }

    // cout << height << endl;
    solve();
    return 0;
}


```








