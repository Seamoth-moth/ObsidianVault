

![[Pasted image 20260604231825.png]]
![[Pasted image 20260604231956.png]]
![[Pasted image 20260604232003.png]]





## 题解：


**对于这种题目，我们需要观察到这样一个性质：pi 在爆炸了很多次之后就会变成 1，在此之后，每一次加压都会爆炸。**

因此考虑对是 1 和不是 1的压力锅进行分治。

线段树节点需要针对 1 和非 1 存储两组变量，分别用于计算 1 爆炸的次数 和 非 1爆炸的次数。

每一次非 1 单点更新最多 log N 次，因此复杂度可以稳稳控制在 $$O(Q \log N + N \log P \log N)$$



**注意一些实现上的细节：**
**1、处理爆炸的时候，如果该区间 l == r 但是没能爆炸，需要及时返回避免误伤。**
**2、long long 防止溢出**
**3、 min_remain 需要同步减，而不是和已有的 pressure 做比较，因为原来的这种判断方式没有办法处理多个区间分别操作之后合并的情形。**



```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <deque>

using namespace std;

const int maxN = 2e5;
int input[maxN + 10];
const int maxQ = 2e5;
int n, q;

struct Node {
    int cnt_old;
    long long min_remain;
    long long lazy_p;
    long long lazy_u;
    long long vent_sum;
};

Node tree[maxN * 4 + 10];

void merge(Node& mid, Node& left, Node& right) {
    mid.cnt_old = left.cnt_old + right.cnt_old;
    mid.min_remain = min(left.min_remain, right.min_remain);
    mid.vent_sum = left.vent_sum + right.vent_sum;
}

void buildTree(int p, int l, int r) {
    if (l == r) {
        if (input[l] == 1) {
            tree[p].cnt_old = 1;
            tree[p].min_remain = 1e18;
        }
        else {
            tree[p].cnt_old = 0;
            tree[p].min_remain = input[l];
        }
        tree[p].lazy_p = 0;
        tree[p].lazy_u = 0;
        tree[p].vent_sum = 0;
        return;
    }

    int mid = (l + r) / 2;
    buildTree(p << 1, l, mid);
    buildTree(p << 1 | 1, mid + 1, r);
    merge(tree[p], tree[p << 1], tree[p << 1 | 1]);
}

void pushDown(int p) {
    if (tree[p].lazy_p == 0 && tree[p].lazy_u == 0) return;
    Node& mid = tree[p]; Node& left = tree[p << 1]; Node& right = tree[p << 1 | 1];
    left.lazy_u += mid.lazy_u;
    left.vent_sum += mid.lazy_u * left.cnt_old;
    right.lazy_u += mid.lazy_u;
    right.vent_sum += mid.lazy_u * right.cnt_old;
    mid.lazy_u = 0;
    left.lazy_p += tree[p].lazy_p;
    left.min_remain -= tree[p].lazy_p;
    right.lazy_p += tree[p].lazy_p;
    right.min_remain -= tree[p].lazy_p;
    tree[p].lazy_p = 0;
}

void explode(int p, int l, int r) {
    if (tree[p].min_remain > 0) return;

    if (l == r) {
        input[l] = max(input[l] / 2, 1);
        tree[p].lazy_p = 0;
        if (input[l] == 1) {
            tree[p].cnt_old = 1;
            tree[p].min_remain = 1e18;
        }
        else {
            tree[p].min_remain = input[l];
        }
        tree[p].vent_sum++;
        return;
    }

    int mid = (l + r) / 2;
    pushDown(p);
    explode(p << 1, l, mid);
    explode(p << 1 | 1, mid + 1, r);
    merge(tree[p], tree[p << 1], tree[p << 1 | 1]);
}

void add(int p, int cl, int cr, int l, int r, int val) {
    if (l <= cl && cr <= r) {
        tree[p].vent_sum += tree[p].cnt_old;
        tree[p].lazy_p += val;
        tree[p].lazy_u++;
        tree[p].min_remain -= val;
        if (tree[p].min_remain > 0) return;
        else {
            explode(p, cl, cr);
            return;
        }
    }
    int mid = (cl + cr) / 2;
    pushDown(p);
    if (l <= mid) add(p << 1, cl, mid, l, r, val);
    if (r > mid) add(p << 1 | 1, mid + 1, cr, l, r, val);
    merge(tree[p], tree[p << 1], tree[p << 1 | 1]);
}

long long query(int p, int cl, int cr, int l, int r) {
    if (l <= cl && cr <= r) {
        return tree[p].vent_sum;
    }
    int mid = (cl + cr) / 2;
    pushDown(p);
    long long ans = 0;
    if (l <= mid) ans += query(p << 1, cl, mid, l, r);
    if (r > mid) ans += query(p << 1 | 1, mid + 1, cr, l, r);
    return ans;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        cin >> input[i];
    }

    buildTree(1, 1, n);

    int flag, l, r, k;
    for (int i = 0;i < q; i++) {
        cin >> flag;
        if (flag == 1) {
            cin >> l >> r >> k;
            add(1, 1, n, l, r, k);
        }
        else {
            cin >> l >> r;
            cout << query(1, 1, n, l, r) << endl;
        }
    }

    return 0;
}



```










