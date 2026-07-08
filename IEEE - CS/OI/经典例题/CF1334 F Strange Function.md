
![[Pasted image 20260604112250.png]]




### Examples

| Input                                                                  | Output    |
| ---------------------------------------------------------------------- | --------- |
| 11<br>4 1 3 3 7 8 7 9 10 7 11<br>3 5 0 -2 5 3 6 7 8 2 4<br>3<br>3 7 10 | YES<br>20 |

| Input                                                | Output |
| ---------------------------------------------------- | ------ |
| 6<br>2 1 5 3 6 5<br>3 -9 0 16 22 -14<br>4<br>2 3 5 6 | NO     |





## 题解


**首先看到这个题想到 dp。**
**如果用 dp\[i]\[j] 表示用 a 的第 i 位匹配 b 的第 j 位，则显然复杂度会爆炸。**
**注意到如果一个 a 能够放入 b，那么 a 必定刚好等于 b 的某一位。所以可以依靠这个压掉一维。**

**可以列出朴素的状态转移方程，非常麻烦。**

**观察 j 到 j - 1的转移，路径上所有大于 b\[j - 1] 的元素，都必须删去，因此摸出来 某一点的 a 会对固定区间上的 dp 产生影响。**

**再单独考虑 a < 0 的情况下，能删就删。**

**用树状数组和差分维护 dp\[i] 的前缀和，需要加一个偏移量 1，因为树状数组的下标不能够是 1。**



```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;
const int maxN = 5e5;

int a[maxN + 10];
long long p[maxN + 10];
int n;

vector<int> b;
int b_size;

long long tree[maxN + 10];

int lowOfBit(int n) {
    return n & -n;
}

void add(int index, long long val) {
    while (index <= b_size + 2) {
        tree[index] += val;
        index += lowOfBit(index);
    }
}

long long query(int index) {
    long long ans = 0;
    while (index) {
        ans += tree[index];
        index -= lowOfBit(index);
    }
    return ans;
}

const long long INF = 1e16;

void solve() {
    add(2, INF);
    for (int i = 1; i <= n; i++) {
        auto pointer = lower_bound(b.begin(), b.end(), a[i]);
        int index = pointer - b.begin() + 1;
        long long prev = query(index);

        if (p[i] < 0) {
            add(1, p[i]);
        }
        else if (p[i] > 0) {
            add(1, p[i]);
            add(index + 1, -p[i]);
        }

        if (!(pointer == b.end() || b[index - 1] != a[i])) {
            long long cur = query(index + 1);
            if (prev < INF && prev < cur) {
                add(index + 1, prev - cur);
                add(index + 2, cur - prev);
            }
        }

    }

    long long ans = query(b_size + 1);
    if (ans >= 1e15) {
        cout << "NO" << endl;
    }
    else {
        cout << "YES" << endl;
        cout << ans << endl;
    }
}


int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
    }
    for (int i = 1; i <= n; i++) {
        cin >> p[i];
    }
    cin >> b_size;
    int tmp;
    for (int i = 1; i <= b_size; i++) {
        cin >> tmp;
        b.push_back(tmp);
    }

    solve();
    return 0;
}



```




































