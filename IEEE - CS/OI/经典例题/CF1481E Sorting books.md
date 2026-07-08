
![[Pasted image 20260611231125.png]]




## 题解：


**本题目的关键要点在于建立 dp 转移方程。**

**n 的数据非常大，告诉我们不可能是 O(n^2) 转移。
于是考虑线性 dp 。**

**每一次操作之后，书本会出现在队列末尾，天然有利于后缀和 dp，于是用后缀和转移。**

**转移方程不好想的时候，应当允许所有未收限制的节点自由变换。**
**具体地说，我们用 dp\[i] 表示所有满足条件的排序操作中，使得区间 \[i, n] 上保留原位置不动的书本的位置最多有多少个。**



**为什么这么设置动态规划的状态方程呢？**

**首先，所有被移动的书本可以任意改变顺序，因此移动之后的结果是不需要太过考虑的，考虑起来也比较麻烦。维持原位置不动的书本的相对次序则好确定一些。**

**其次，对于所有位于坐标 i 之前的点，我们不考虑它们是移动还是维持原位置，只需要存在一种合法的方案就可以，因此我们可以随便动，这为我们写出转移方程提供了便利。**




**首先，一个位置如果要移动，那么 dp\[i] = dp\[i + 1]**
**很显然，如果 dp\[i + 1] 都有方案能够满足，那么最差的情况也是前 i 个全部移动。**

**如果一个位置不移动：**
**如果这个颜色是最靠左的，那么等价于一段区间非这个颜色的书全部移动，加上区间之后的dp值。形式化地，dp\[i] = cnt\[right\[color\[i]]] - cnt\[left\[color\[i]]] + dp\[right\[color\[i]]+1]**

**因为 dp\[right\[color\[i]] + 1] 的数值保证了 一定存在符合条件的解，而单独拿出来放的书籍的顺序是可以随便调整的，因此可以大胆把这个区间上所有纯色的书籍拿出来。**

**如果这个颜色不是最靠左的，为了凑出一组绝对符合条件的解，最极端情况是保留所有当前颜色的块，然后剩下的块全部移动。**

**这个样子是能够覆盖所有情况的。最终的结果可能形如 \[c1] \[c2] \[c3] ... \[cn] 之类块。如果被保留的块大于等于两个，那么会在不移动的最靠左情况被覆盖，非最靠左情况不需要考虑保留块大于等于 2 的情况。**



**本题目 dp 的建立非常有参考意义，建议学习。**


## Code：



```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

const int maxN = 5e5;
int input[maxN + 10];
int l[maxN + 10];
int r[maxN + 10];
int dp[maxN + 10];
int previous[maxN + 10];
int cnt[maxN + 10];
int n;


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n;
    for (int i = 0; i <= n; i++) {
        l[i] = 1e9;
        r[i] = -1;
    }
    int tmp;
    for (int i = 1; i <= n; i++) {
        cin >> tmp;
        input[i] = tmp;
        l[tmp] = min(l[tmp], i);
        r[tmp] = max(r[tmp], i);
        cnt[i] = cnt[previous[tmp]] + 1;
        previous[tmp] = i;
    }

    for (int i = n; i >= 1; i--) {
        tmp = input[i];
        dp[i] = dp[i + 1];
        dp[i] = max(cnt[r[tmp]] - cnt[i] + 1, dp[i]);
        if (i == l[tmp]) dp[i] = max(dp[i], cnt[r[tmp]] - cnt[l[tmp]] + 1 + dp[r[tmp] + 1]);
    }

    cout << n - dp[1] << endl;
    return 0;
}





```










