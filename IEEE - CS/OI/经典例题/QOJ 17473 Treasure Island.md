

![[Pasted image 20260609171041.png]]
![[Pasted image 20260609171113.png]]




## 题解：


**本题的核心题意在于平衡金币和银币打怪兽的消耗，但是如何平衡，并不是一个非常简单的事情。**

**用金币打怪兽，如果打不满可能会亏损最终受益。但是金币的灵活性比不上银币。如果不用金币去打，可能出现最终出现多个怪兽，银币不够用的情况。**

**对于这种权衡博弈的题目，联想到反悔贪心是容易的。但是如何设计反悔，需要进一步考量。**

**本题有三个约束：金银币，出现时间顺序，以及最大化受益。用将来出现的金银币换以前的决策，来最大化受益，这在道理上是行不通的。**

**因此引入本题的关键：将出现时间的限制规约成金币数量的限制。用银币贪婪地打，返回用金币去替代。一旦出现金币总消耗量超过上限，就说明不可行。**

**思考角度和意义非常有价值。**



### 实现细节：


**用 multiset 维护可以反悔的决策，每次进行修改操作的时候，先把元素拿出来，做完操作之后更改完之后再放回去。**

**对于一个怪物，直接用银币去打，哪怕它并不小于 k。对于大于 k 且有金币的情况，等价记录一个权重为 k 的可反悔次数。**




```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <set>

using namespace std;

const int maxN = 2e5;
long long n, k;

multiset<pair<long long, long long>, greater<pair<long long, long long>>> regrets;

long long tot_gold;
long long cur_gold;
long long regret_gold;
long long silver;


long long solve() {
    cin >> n >> k;
    regrets.clear();
    silver = 0; tot_gold = 0; cur_gold = 0; regret_gold = 0;

    bool failed = false;
    long long flag, x;
    for (int i = 0; i < n; i++) {
        cin >> flag >> x;

        if (failed) continue;

        if (flag == 1) { tot_gold += x; }
        if (flag == 2) { silver += x; }
        if (flag == 3) {
            if (x >= k) { regrets.emplace(k, x / k); regret_gold += (x / k); }
            if (x % k) { regrets.emplace(x % k, 1); regret_gold++; }
            silver -= x;

            while (silver < 0) {
                if (regrets.empty()) {
                    failed = true; break;
                }
                auto p = *regrets.begin(); regrets.erase(regrets.begin());
                long long s = min(p.second, (-silver - 1) / p.first + 1);
                p.second -= s; cur_gold += s; regret_gold -= s;
                silver += p.first * s;
                if (p.second) regrets.insert(p);
            }

            while (cur_gold + regret_gold > tot_gold) {
                if (regrets.empty()) { failed = true; break; }
                auto p = *--regrets.end(); regrets.erase(--regrets.end());
                long long s = min(p.second, cur_gold + regret_gold - tot_gold);
                p.second -= s;
                regret_gold -= s;
                if (p.second) regrets.insert(p);
            }
        }
    }

    if (failed) return -1;

    return silver + (tot_gold - cur_gold) * k;
}



int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int t;
    cin >> t;
    for (int i = 0; i < t; i++) {
        cout << solve() << endl;
    }
    return 0;
}

```
































