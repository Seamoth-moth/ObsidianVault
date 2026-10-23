


## FHQ Treap



**FHQ Treap**（又称**无旋 Treap**），是由中国计算机国家集训队选手范浩强（Fan Haoqiang）提出的一种平衡二叉搜索树（BBST）。

传统的 Treap 在维护树的平衡时，需要用到复杂的“旋转”操作（Rotation）。而 FHQ Treap 的核心魅力在于：**它绝不旋转，全靠“分裂（Split）”与“合并（Merge）”两个核心操作包办一切。** 由于其代码极其简短、易于理解、扩展性极强（可以轻松实现区间翻转、可持久化等），它已经成为了当今算法竞赛中最受欢迎的平衡树之一。


一个标准的 FHQ Treap 节点通常包含以下属性：

1. **Value (权值)**：用于满足 **BST（二叉搜索树）** 的性质。即：`左子树的所有节点值 < 当前节点值 < 右子树的所有节点值`。
    
2. **Priority (随机优先级)**：用于满足 **Heap（堆）** 的性质（通常是全随机生成的键值，满足大根堆或小根堆性质）。即：`父亲节点的优先级 >= 子节点的优先级`。
    


> 如果我们单纯按照输入顺序插入一棵普通的二叉搜索树，在最坏情况下（如输入有序数据），树会退化成一条链，导致操作复杂度退化为 $O(n)$。而通过引入**随机**的优先级并强制其满足堆性质，在概率学上可以证明，整棵树的期望高度为 $O(\log n)$。




## 实现


### 基础操作：新建节点，向上更新



```cpp
#include <iostream> 
#include <random> 
using namespace std; 
const int MAXN = 100005; 

struct Node { int l, r; // 左右子树的节点编号 
int val; // BST 权值 
int rnd; // Heap 随机优先级 
int size; // 子树大小（用于求排名） 
} tr[MAXN]; 
int root, idx; 
mt19937 my_rand(114514); // 随机数生成器


int new_node(int v) {
    idx++;                // 计数器加 1，开辟数组新位置
    tr[idx].val = v;      // 写入这个节点的数学权值（用于满足 BST 性质）
    tr[idx].rnd = my_rand(); // 核心：随机生成一个优先级（用于满足 Heap 性质）
    tr[idx].size = 1;     // 刚出生时，以它为根的子树大小只有它自己，所以是 1
    tr[idx].l = tr[idx].r = 0; // 暂时没有左右儿子
    return idx;           // 返回这个新节点的“身份证号”（下标）
}


void pushup(int p) { // 当前子树大小 = 左子树大小 + 右子树大小 + 自身(1) 
tr[p].size = tr[tr[p].l].size + tr[tr[p].r].size + 1; 
}
```





### 拆分操作

`split(int p, int v, int &x, int &y)` 

- **功能**：把以 `p` 为根的树，拆成两棵独立的树。一棵树（根节点通过引用交代给 `x`）里面所有值都 $\le v$；另一棵树（根节点交代给 `y`）里面所有值都 $> v$。
    
- **注意参数**：`&x` 和 `&y` 是**引用传递**。它们用来把分裂出来的两棵新树的根节点编号带回去。

**使用的时候，先 int x, int y , 然后 split(p, v, x, y)**
**这样 x 和 y 就是分裂之后左子树和右子树的根节点。**

 
- **逻辑详细拆解**：

```cpp
void split(int p, int v, int &x, int &y) {
    if (!p) { 
        x = y = 0; // 边界条件：如果是空树，拆出来的两棵树自然也都是空树
        return;
    }
    if (tr[p].val <= v) { 
        // 情况 A：当前节点的值 <= v。
        // 依据 BST 性质，当前节点 p 以及它的整个左子树，值都必定 <= v。
        // 也就是说，它们铁定属于左边的 x 树！
        x = p; 

        // 但是，p 的右子树里，是不是也藏着一些 <= v 的节点呢？
        // 我们不知道。所以我们要去递归分裂 p 的右子树（tr[p].r）。
        // 分裂右子树时：<= v 的部分，应该顺理成章地接到当前 p 的右儿子上；
        // > v 的部分，则继续交给信使 y 带走。
        split(tr[p].r, v, tr[p].r, y); 

        // p 的右儿子变了，赶紧更新一下 p 的 size
        pushup(x); 
    } else {
        // 情况 B：当前节点的值 > v。
        // 依据 BST 性质，当前节点 p 以及它的整个右子树，值都必定 > v。
        // 它们铁定属于右边的 y 树！
        y = p;

        // 同样，p 的左子树里可能也藏着 > v 的节点。
        // 我们递归分裂 p 的左子树（tr[p].l）。
        // 分裂左子树时：<= v 的部分交给信使 x 带走；
        // > v 的部分，接到当前 p 的左儿子上。
        split(tr[p].l, v, x, tr[p].l);

        // p 的左儿子变了，赶紧更新一下 p 的 size
        pushup(y);
    }
}
```




### 合并操作

 `merge(int x, int y)`

- **功能**：把两棵树 `x` 和 `y` 合并成一棵树，返回合并后的总根节点。
    
- **绝对前提**：传入的树 `x` 中的最大值，必须严格小于树 `y` 中的最小值。
    
- **谁当爸爸由谁决定**：由于 `x` 整体小于 `y`，在二叉搜索树的结构里，`x` 必须在左边，`y` 必须在右边。但谁在上面（当父亲），谁在下面（当儿子），由它们的随机优先级 `rnd` 决定（这里采用大根堆：`rnd` 大的在上面）。

**应用范例：**

**int x, int y;**
**split(root, v, x, y);**
**// 进行某种操作**
**...**
**root = merge(x, y);**


- **逻辑详细拆解**：

```cpp
int merge(int x, int y) {
    if (!x || !y) return x + y; // 如果有一棵是空树，那合并结果就是另一棵树

    if (tr[x].rnd > tr[y].rnd) {
        // 情况 A：x 的随机优先级更高，x 当总老大（根节点）。
        // 因为 x 树的值都比 y 小，y 树只能往 x 的右子树方向合并。
        // 我们把“x的右子树”和“整个y树”递归合并，并把合并后的新根作为 x 的新右儿子。
        tr[x].r = merge(tr[x].r, y);

        pushup(x); // x 的右儿子变了，更新 size
        return x;  // 返回总老大 x
    } else {
        // 情况 B：y 的随机优先级更高，y 当总老大（根节点）。
        // 因为 y 树的值都比 x 大，x 树只能往 y 的左子树方向合并。
        // 我们把“整个x树”和“y的左子树”递归合并，并把合并后的新根作为 y 的新左儿子。
        tr[y].l = merge(x, tr[y].l);

        pushup(y); // y 的左儿子变了，更新 size
        return y;  // 返回总老大 y
    }
}
```




### 插入


 `insert(int v)` —— 插入新数字

- **逻辑**：
    1. 拿刀按 `v` 把整棵树切成两半：`x` ($\le v$) 和 `y` ($> v$)。
    2. 创造一个只包含 `v` 的单节点新树。
    3. 把新节点先跟 `x` 树粘起来，然后再跟 `y` 树粘起来，重新组合成大树。
        
- **代码**：

```cpp
void insert(int v) {
    int x, y;
    split(root, v, x, y);
    root = merge(merge(x, new_node(v)), y);
}
```


### 删除

`remove(int v)` —— 删除某个数字

**逻辑**：

1. 第一刀：按 `v` 切开，得到 `x` ($\le v$) 和 `z` ($> v$)。
2. 第二刀：拿大砍刀把 `x` 按 `v - 1` 再切开。这就把大树分成了三部分：`x` ($< v$)、`y` ($= v$)、`z` ($> v$)。
3. 此时 `y` 树里面全是等于 `v` 的节点。我们只想删掉**一个** `v`，怎么办？
4. 把 `y` 的根节点的左右儿子直接合并（`merge(l, r)`），这相当于直接抛弃了 `y` 的根节点，也就是抹杀了一个 `v`。
5. 最后，把 `x`、缩水后的 `y`、`z` 重新依次合并回去。


```cpp
void remove(int v) {
    int x, y, z;
    split(root, v, x, z);
    split(x, v - 1, x, y); 
    if (y) {
        y = merge(tr[y].l, tr[y].r); // 抛弃 y 的根节点，即删去一个 v
    }
    root = merge(merge(x, y), z);
}
```


### 排名查询


`get_rank(int v)` —— 查询数字 `v` 的排名

- **逻辑**：排名等于“比 `v` 小的数字个数 + 1”。
    1. 按 `v - 1` 砍一刀，切出 `x` 树（全 $< v$）和 `y` 树（全 $\ge v$）。
    2. `x` 树的总节点数量 `tr[x].size` 就是比 `v` 小的数字个数。
    3. 排名就是 `tr[x].size + 1`。
    4. **注意**：打完别忘了把大树再缝合回去！
        
- **代码**：
```cpp
int get_rank(int v) {
    int x, y;
    split(root, v - 1, x, y);
    int res = tr[x].size + 1;
    root = merge(x, y); // 还原树结构
    return res;
}
```


### 按照排名查询

`get_by_rank(int p, int k)` —— 寻找排名为 `k` 的数字

这是全代码中唯一不需要 Split/Merge 的传统 BST 遍历函数。
    
- **逻辑**：
    1. 看看当前节点 `p` 的左子树有多少人。当前节点在当前子树的排名是 `left_size = 左子树人数 + 1`。
    2. 如果刚好 `k == left_size`，那当前节点就是我们要找的，直接返回。
    3. 如果 `k < left_size`，说明要找的人在左子树，往左走。
    4. 如果 `k > left_size`，说明要找的人在右子树。往右走的时候要注意：我们要减去左边和根节点已经消磨掉的排名名额，所以在右子树中找排名为 `k - left_size` 的人。

```cpp
int get_by_rank(int p, int k) {
    int left_size = tr[tr[p].l].size + 1;
    if (k == left_size) return tr[p].val;
    if (k < left_size) return get_by_rank(tr[p].l, k);
    return get_by_rank(tr[p].r, k - left_size);
}
```


### 查找前驱后继

`get_pre(int v)` / `get_nxt(int v)` —— 查前驱与后继

- **逻辑（以前驱为例）**：前驱是指小于 `v` 的最大数。
    1. 按 `v - 1` 砍一刀，切出 `x` 树（全 $< v$）。
    2. 既然要在 `x` 树里找最大的数，根据 BST 性质，最大数一定在最右边。所以顺着右儿子一路往右走到尽头（直到没有右儿子），那个节点就是答案。
    3. 登记答案，缝合大树。
        
- **代码**：


（后继 `get_nxt` 同理，按 `v` 砍一刀，在 $> v$ 的右边树里，一路向左走到黑，找最小值。）



```cpp
int get_pre(int v) {
    int x, y;
    split(root, v - 1, x, y); // 砍出小于 v 的树 x
    int p = x;
    while (tr[p].r) p = tr[p].r; // 一路向右走到黑，找最大值
    int res = tr[p].val;
    root = merge(x, y); // 缝合
    return res;
}
```






## FHQ Treap 变体




### 可持久化变体

**核心原则，所有涉及到 l, r 的操作进行前，为了不破坏原节点，必须进行克隆。**
如果结合懒标记，这意味着， 所有 pushDown() 操作进行前，必须先对左右儿子进行克隆。
merge 操作，必须先对当前节点克隆，pushDown() 再递归。
split 操作之前，也必须对当前节点克隆。


```cpp
void pushup(int p) {
    tree[p].sz = tree[tree[p].l].sz + tree[tree[p].r].sz + 1;
}

void pushDown(int p) {
    if (!tree[p].lazy) return;
    if (tree[p].l) {
        tree[p].l = clone(tree[p].l);
        int l = tree[p].l;
        tree[l].lazy += tree[p].lazy;
        tree[l].val += tree[p].lazy;
    }
    if (tree[p].r) {
        tree[p].r = clone(tree[p].r);
        int r = tree[p].r;
        tree[r].lazy += tree[p].lazy;
        tree[r].val += tree[p].lazy;
    }
    tree[p].lazy = 0;
}

void split(int p, int v, int& x, int& y) {
    if (!p) { x = 0; y = 0; return; }
    p = clone(p);
    pushDown(p);
    if (tree[p].val <= v) {
        x = p;
        split(tree[p].r, v, tree[p].r, y);
    }
    else {
        y = p;
        split(tree[p].l, v, x, tree[p].l);
    }
    pushup(p);
}

```


但是同时这意味着，传统的维持随机化生成的 rnd 进行 treap 性质维护的做法失效了。

Treap 能够维持 $O(\log N)$ 树高的核心定理是：**所有节点的优先级（`rnd`）必须是互相独立且均匀分布的随机数**。在此条件下，树的结构等价于一棵随机生成的二叉搜索树（Random BST）。

每次 clone 操作都在复制子树（`right = clone(x); left = clone(y);`）：

- **优先级大量重复**：克隆出来的节点与原节点拥有**完全相同的 `rnd`**。整棵树里充斥着大量 `rnd` 相同的节点。
    
- **结构高度相关**：被复制的子树带有完全相同的“优先级地形”。当将这些克隆出来的子树重新 `split` 和 `merge` 拼接在一起时，节点之间的 `rnd` 不再互相独立。

这会导致复杂度从 O(log(n)) 退化成 O(n)

在这种情况下，我们必须换成根据子树大小合并。

**具体地，在子树 l, r 合并的时候，l 有 sz(l) / sz(l) +sz(r) 的概率成为根。**
**即，Randomized Meldable Treap（按大小概率合并）**
`merge` 过程中的概率 $\frac{sz(x)}{sz(x)+sz(y)}$ 永远是**动态且独立**的，数学期望严格 O(log N)

```cpp
int merge(int x, int y) {
    if (!x) return y;
    if (!y) return x;

    long double rx = dist(ran);
    if (rx < (long double)tree[x].sz / (tree[x].sz + tree[y].sz)) {
        x = clone(x);
        tree[x].r = merge(tree[x].r, y);
        pushup(x);
        return x;
    }
    else {
        y = clone(y);
        tree[y].l = merge(x, tree[y].l);
        pushup(y);
        return y;
    }
}

```



### 无权值变体


对于正常 set 查询，我们按照权值查询。

但是某些特殊的情形中，我们存的结构实际上是一个 map。我们排序的规则和查询的答案并不是同一个东西。

**在这种情况下，如果我们能保证 Treap 中的元素始终有序，那么不存储 key 也是可以的。**
**此时我们需要修改 split 的运行逻辑，改为提供分裂出来的左子树的大小为参数。**

```cpp
// 按隐式 Size 进行 split，并进行路径克隆
void split(int p, int k, int& x, int& y) {
    if (!p || k <= 0) {
        if (k <= 0) { x = 0; y = p; }
        else { x = 0; y = 0; }
        return;
    }
    if (k >= tree[p].sz) {
        x = p; y = 0;
        return;
    }
    int left_sz = tree[tree[p].l].sz;
    if (k <= left_sz) {
        y = p;
        split(tree[p].l, k, x, tree[p].l);
    } else {
        x = p;
        split(tree[p].r, k - left_sz - 1, tree[p].r, y);
    }
    pushup(p);
}
```




### 定期重构变体


**在可持久化的 Treap 中，如果我们需要的节点是固定的，大量的节点会随着操作的进行报废，那么我们需要对 Treap 定期重构，清除不需要被使用的节点。**



```cpp

vector<int> all;

void getall(int p) {
    if (!p) return;
    p = clone(p);
    getall(tree[p].l);
    all.push_back(tree[p].ans);
    getall(tree[p].r);
}

int build(int l, int r) {
    if (l > r) return 0;
    int mid = (l + r) / 2;
    int tmp = newNode(all[mid]);
    tree[tmp].l = build(l, mid - 1);
    tree[tmp].r = build(mid + 1, r);
    pushup(tmp);
    return tmp;
}

void rebuild() {
    all.clear();
    getall(root);
    init();
    root = build(0, all.size() - 1);
}
```


**此时不能反复调用 merge ，复杂度多一个 logN。**
**手动递归写入节点，复杂度 O(N)**




## **例题： CF2242F Summer Vacation**



![[Pasted image 20260915171557.png]]




### 题解：


**容易得到 dp**
**假设 dp\[i] 表示从当前位置进入，初始携带 i 块钱，最终能够剩余钱的数量。**
**那么转移方程为 dp\[u] = (u >= cost) ? dp\[u - cost] : dp\[u +cost]**

**于是问题转化成，如何快速处理区间的切割和拼凑。**
**答案是：FHQ Treap**

**因为当前 dp 需要用到旧的 dp, 所以需要可持久化。采用 Sz 大小概率合并。**

**初始化：剩余花费依次是 0，1， 2， ... ，2n**
**每次到新一天，先拼合，然后查询最小值。**

**定期重构。**



### Code:


```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <chrono>
#include <random>

using namespace std;

struct Node {
    int l = 0, r = 0;
    int sz = 1;
    int ans;
};

const int maxN = 1e5;
Node tree[maxN * 50 + 10];
int cur = 0;

mt19937 ran;
uniform_real_distribution<long double> dist = uniform_real_distribution<long double>(0, 1);
int n;
int input[maxN + 10];

int root = 0;

void init() {
    cur = 0;
    tree[0].l = 0; tree[0].r = 0;
    tree[0].ans = 0; tree[0].sz = 0;
}

int newNode(int ans) {
    cur++;
    tree[cur].ans = ans;
    tree[cur].l = tree[cur].r = 0; tree[cur].sz = 1;
    return cur;
}

int clone(int id) {
    cur++;
    tree[cur].l = tree[id].l;
    tree[cur].r = tree[id].r;
    tree[cur].sz = tree[id].sz;
    tree[cur].ans = tree[id].ans;
    return cur;
}

void pushup(int p) {
    tree[p].sz = tree[tree[p].l].sz + tree[tree[p].r].sz + 1;
}

void split(int p, int cnt, int& x, int& y) {
    if (!p) { x = 0; y = 0; return; }
    if (cnt <= 0) { x = 0; y = p; return; }
    p = clone(p);
    if (tree[tree[p].l].sz >= cnt) {
        y = p;
        split(tree[p].l, cnt, x, tree[p].l);
    }
    else {
        x = p;
        split(tree[p].r, cnt - tree[tree[p].l].sz - 1, tree[p].r, y);
    }
    pushup(p);
}

int merge(int x, int y) {
    if (!x) return y;
    if (!y) return x;

    long double rx = dist(ran);
    if (rx < (long double)tree[x].sz / (tree[x].sz + tree[y].sz)) {
        x = clone(x);
        tree[x].r = merge(tree[x].r, y);
        pushup(x);
        return x;
    }
    else {
        y = clone(y);
        tree[y].l = merge(x, tree[y].l);
        pushup(y);
        return y;
    }
}

void print_tree(int p) {
    if (!p) return;
    print_tree(tree[p].l);
    std::cout << tree[p].ans << ' ';
    print_tree(tree[p].r);
}


vector<int> all;

void getall(int p) {
    if (!p) return;
    p = clone(p);
    getall(tree[p].l);
    all.push_back(tree[p].ans);
    getall(tree[p].r);
}

int build(int l, int r) {
    if (l > r) return 0;
    int mid = (l + r) / 2;
    int tmp = newNode(all[mid]);
    tree[tmp].l = build(l, mid - 1);
    tree[tmp].r = build(mid + 1, r);
    pushup(tmp);
    return tmp;
}

void rebuild() {
    all.clear();
    getall(root);
    init();
    root = build(0, all.size() - 1);
}

int get_ans() {
    int x, y;
    split(root, 1, x, y);
    int ans = tree[x].ans;
    root = merge(x, y);
    return ans;
}


void solve() {
    init();
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> input[i];
    root = 0;

    for (int i = 0; i <= n * 2; i++) {
        all.push_back(i);
    }
    root = build(0, all.size() - 1);
    // cout << get_ans() << ' ';
    // print_tree(root);
    // cout << endl;
    // cout << "Root: " << tree[root].sz << endl;

    int cnt = 0;
    for (int i = n; i >= 1; i--) {
        cnt++;
        int cost = input[i];
        int x, y, z, right, left;
        split(root, n * 2 - cost + 1, x, y);
        right = clone(x);
        // cout << "Right : " << tree[right].sz << endl;
        root = merge(x, y);
        split(root, cost, x, y);
        split(y, cost, y, z);
        left = clone(y);
        // cout << "Left : " << tree[left].sz << endl;
        root = merge(x, merge(y, z));
        root = merge(left, right);
        std::cout << get_ans() << ' ';
        // print_tree(root);
        // cout << endl;
        // cin >> cost;
        if (cnt == 500) {
            cnt = 0;
            rebuild();
        }
    }
    std::cout << endl;
}


int main() {
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    std::cout.tie(nullptr);

    ran = mt19937(chrono::steady_clock().now().time_since_epoch().count());
    solve();
    return 0;
}

```

























