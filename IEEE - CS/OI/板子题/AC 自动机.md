
## AC 自动机

AC 自动机（Aho-Corasick Automaton）的名字取自于他的提出者。其核心思想非常优雅：**字典树（Trie） + KMP 算法的结合体**。

它解决的核心问题是**多模式串匹配**：给你 $N$ 个模式串和 $1$ 个长文本串，问这 $N$ 个模式串在文本串中出现了多少次，或者出现在哪些位置。如果是单模式串匹配，我们用 KMP；多模式串匹配，我们就用 AC 自动机。


---

### 第一步：建树（Trie 字典树）

首先，我们把所有的模式串放到一起，建一棵普通的字典树。

假设我们有模式串 `he`, `she`, `his`, `hers`。

树上的每一个节点代表一个**状态**（也就是某个模式串的前缀）。根节点代表空串。从根节点往下走，路径上的字符连起来，就是当前状态匹配到的字符串。

### 第二步：构建 `fail` 指针

这是 AC 自动机最核心、也是唯一的难点。

在 KMP 算法中，有一个 `next` 数组：当匹配失败时，我们不需要从头开始，而是跳到一个“最长公共前后缀”的位置继续匹配。

在 AC 自动机中，这个东西叫 `fail` 指针（失配指针）。

**`fail` 指针的定义：** 假设节点 $u$ 代表字符串 $S$。如果节点 $u$ 的 `fail` 指针指向节点 $v$，说明节点 $v$ 代表的字符串 $T$，是 $S$ 的**最长真后缀**，并且 $T$ 存在于这棵字典树中。

_换句话说，如果我在 $u$ 这里匹配不下去了，我可以直接跳到 $v$ 接着试，因为 $v$ 的这一段我已经确切地匹配过了。_

**如何利用 BFS 构建 `fail` 指针？**

1. 规定根节点（状态 0）的所有第一层子节点的 `fail` 都指向根节点，并将它们入队。
    
2. 每次从队列拿出一个节点 $u$，遍历它的 26 个字符边（假设只有小写字母）。
    
3. 如果节点 $u$ 的字符 $i$ 边存在（即有一个子节点 $v$）：
    
    那么 $v$ 的 `fail` 就等于 `u 的 fail 节点往下走字符 i 所到达的节点`。
    
**【极其重要的优化：字典树变图】** 如果节点 $u$ 的字符 $i$ 边**不存在**，我们不要让它空着，而是直接让这条边指向 `u 的 fail 节点往下走字符 i 所到达的节点`。

**因为是BFS ，所以我们能够保证遍历当前深度这一层的时候，所有深度较小的节点都已经处理完毕了。如果所有之前的层都是最优的，那么这一层处理完之后的结果也一定是最优的。这才确保了在之后的转移过程中，每一次转移都是O(1)的。**

这个优化把字典树补成了一张**状态转移图（Trie 图）**。它的好处是，以后状态转移时不需要像 KMP 那样写 `while` 循环往上跳，每一次转移都是严格的 $O(1)$，这对我们做“AC 自动机上 DP”是至关重要的。

### 第三步：文本查询（在图上跑）

拿着你的长文本串，从根节点开始，顺着字符边在这张 Trie 图上一步步往下走。

每走到一个节点 $u$，我们就顺着 $u$ 的 `fail` 指针一直往上跳，跳到根节点，把路径上所有标记为“单词结尾”的节点都统计一遍（因为如果你匹配了一个长串，那么作为它后缀的短串必然也匹配上了）。

---

### C++ 数组版模板实现

在算法竞赛中，为了追求极致的常数和内存分配速度，我们通常用静态数组来实现。


注意这里不能 dq.push_back(0) 然后统一处理。虽然根节点0 确实需要指向自己，但是这样子写会让后续子节点的 fail 出错，指向自身。原则上，根节点的子节点的fail 应该指向根节点。


```cpp
#include <iostream>
#include <string>
#include <queue>
#include <cstring>

using namespace std;

const int MAX_NODE = 100005; // 节点总数上限，通常是所有模式串长度之和

struct AC_Automaton {
    int tr[MAX_NODE][26]; // 字典树/状态图，存储指向子节点的边
    int fail[MAX_NODE];   // 失配指针
    int cnt[MAX_NODE];    // 记录每个节点是以它结尾的模式串数量
    int idx;              // 节点分配器

    void init() {
        memset(tr, 0, sizeof(tr));
        memset(fail, 0, sizeof(fail));
        memset(cnt, 0, sizeof(cnt));
        idx = 0;
    }

    // 1. 插入模式串（建标准 Trie）
    void insert(const string& s) {
        int u = 0;
        for (char c : s) {
            int v = c - 'a';
            if (!tr[u][v]) {
                tr[u][v] = ++idx; // 分配新节点
            }
            u = tr[u][v];
        }
        cnt[u]++; // 在末尾节点打上标记，表示这里结束了一个模式串
    }

    // 2. 构建 fail 指针和 Trie 图
    void build() {
        queue<int> q;
        // 把根节点的第一层子节点加入队列，它们的 fail 默认为 0 (根节点)
        for (int i = 0; i < 26; i++) {
            if (tr[0][i]) {
                q.push(tr[0][i]);
            }
        }

        while (!q.empty()) {
            int u = q.front();
            q.pop();

            for (int i = 0; i < 26; i++) {
                if (tr[u][i]) {
                    // 如果子节点存在，子节点的 fail 指向当前节点 fail 的对应子节点
                    fail[tr[u][i]] = tr[fail[u]][i];
                    q.push(tr[u][i]);
                } else {
                    // 【Trie图优化】如果子节点不存在，直接将边连向 fail 节点的对应子节点
                    // 这一步直接把树变成了图，使得状态转移 O(1)
                    tr[u][i] = tr[fail[u]][i];
                }
            }
        }
    }

    // 3. 匹配文本串
    int query(const string& t) {
        int u = 0, res = 0;
        for (char c : t) {
            u = tr[u][c - 'a']; // O(1) 转移，因为前面已经建好了 Trie 图
            // 沿着 fail 指针向上收集答案
            for (int j = u; j && cnt[j] != -1; j = fail[j]) {
                res += cnt[j];
                cnt[j] = -1; // 标记为 -1 防止重复计算
            }
        }
        return res;
    }
};
```

**注意这里的 query 函数。每匹配一步，从当前情况往上跳。**

**这里的修改逻辑也很有意思，因为是根据是否等于 0 判定，所以对于 0  的节点不需要修改 fail，（因为 fail 的含义是截止到当前节点所匹配的存在的最长后缀子串。如果当前节点不存在，那么当前节点的fail 根本不会被使用，也没有意义）只需要修改 tree，对于非 0 的节点不需要修改 tree, 需要修改 fail**



---

## 进阶用法：AC 自动机上 DP  P4045 \[JSOI2009] 密码


### 题目描述

众所周知，密码在信息领域起到了不可估量的作用。对于普通的登陆口令以，唯一的破解方法就是暴力破解——逐个尝试所有可能的字母组合，但这是一项很耗时又容易被发现的工作。所以，为了获取对方的登陆口令，在暴力破解密码之前，必须先做大量的准备工作。经过情报的搜集，现在得到了若干有用信息，形如：

> ​     “我观察到，密码中含有字符串*。”

例如，对于一个 $10$ 位的密码以及观察到的字符串 `hello` 与 `world`，可能的密码组合为 `helloworld`与 `worldhello`；而对于 $6$ 位的密码以及到的字符串 `good` 与 `day`,可能的密码组合为 `gooday`。

有了这些信息，就能够大大地减少尝试的次数了。请编一个程序，计算所有密码组合的可能。密码中仅可能包含 `a-z` 之间的小写字母。

### 输入格式

输入数据首先输入两个整数 $L,N$，分别表示密码的长度与观察到子串的个数。

接下来 $N$ 行，每行若干个字符，描述了每个观察到的字符串。

### 输出格式

输出数据第一行为一个整数，代表了满足所有观察条件字符串的总数。

若这个数字小于等于 $42$，则按字典顺序输出所有密码的可能情况，每行一个，否则，只输出满足所有观察条件字符串的总数即可。

### 输入输出样例 #1

#### 输入 #1

```
10 2
hello
world
```

#### 输出 #1

```
2
helloworld
worldhello
```

### 说明/提示

对于 $100\%$ 的数据，$1\leq L\leq 25,1\leq N\leq 10$，每个观察到的字符串长不超过 $10$，并且保证输出结果小于 $2^{63}$。



### 题解：


**有限个串匹配，联想到AC自动机。**

**此时状态不再用 isEnd 表示，而是用 State 表示最终有多少个给定串参与了匹配。确切的说，原Trie 中一个节点的 state，表示从根出发直到这个节点为止，有多少个初始给出的模式串成功参与了匹配，且在当前位置截止。**

**注意到 类比 KMP 算法， fail 数组的含义之一是当前节点为止形成的串的最长 Trie 中后缀子串的位置，因此 tree\[v].state |= tree\[fail\[v]].state; 语句才有意义 —— 当前的 State 等同于原本插入时就已经有的 State 和最长匹配的 后缀的 State（依靠 bfs 保证完整性和正确性）**

**也就是说对于 abc 和 abcde 预处理之后， abcde 的 e 对应的位置的 state 其实并不会包含 abc 的编码。**

**但是，在 dp 的过程中，当我们处理完 abc 的编码之后，向后传递的自然公式是选择有一个字母，然后 currentState |= 选择字母之后的状态的 state，所以构建过程中，构建到 abc 的时候 currentState = 1， 然后传递到过程中 currentState 一直有 1， 直到出现 |= abcde 的状态**

| **情况**          | **关系类型** | **靠什么捕捉状态？**                                             |
| --------------- | -------- | -------------------------------------------------------- |
| `abc` 与 `abcde` | 前缀关系     | **DP 路径的连续性**（经过 `abc` 节点时自然捡起标记）                        |
| `bc` 与 `abc`    | 后缀关系     | **`fail` 指针的合并**（在 `build` 时通过 `                         |
| `bcd` 与 `abcde` | 中间子串     | **两者结合**（走到 `abc` 时通过 `fail` 拿到 `bc`，继续走到 `d` 时拿到 `bcd`） |


**dp\[len]\[cur]\[state] 表示长度为 len的结果串，以trie 中 cur 结尾，使用了 state 状态的初始串的结果串个数。**

**转移的时候，初始 dp\[0]\[0]\[0]**
**从 0 到 l - 1， 对于每一个cur， 对于 0- 25 对于每一个 state， 新 state = state | 转移之后的 trie 节点的state**


**最后统计 dp\[L]\[0 - cur]\[(1 <<n) - 1]  的合即为 ans。**

**如果 ans <= 42, 还要跑一遍 dfs， 但是要预先处理能够到达终点的状态用来剪枝，跑一遍逆推就可以。**

**还有就是 build 的过程中，新的状态转移不要忘。**



```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <cstring>
#include <queue>
#include <sstream>

using namespace std;

const int maxN = 10;
struct Node {
    int next[26];
    int state = 0;
};

int cur = 0;
const int maxL = 200;
Node tree[maxL + 10];
int fail[maxL + 10];

void insert(string& input, int x) {
    int start = 0;
    int index;
    for (int i = 0; i < input.size(); i++) {
        index = input[i] - 'a';
        if (!tree[start].next[index]) {
            cur++;
            tree[start].next[index] = cur;
        }
        start = tree[start].next[index];
    }
    tree[start].state |= 1 << (x - 1);
}

void build() {
    deque<int> dq;
    for (int i = 0; i < 26;i++) {
        if (tree[0].next[i]) {
            dq.push_back(tree[0].next[i]);
        }
    }

    int temp;
    while (!dq.empty()) {
        temp = dq.front();
        dq.pop_front();
        for (int i = 0; i < 26;i++) {
            if (!tree[temp].next[i]) {
                tree[temp].next[i] = tree[fail[temp]].next[i];
            }
            else {
                fail[tree[temp].next[i]] = tree[fail[temp]].next[i];
                tree[tree[temp].next[i]].state |= tree[fail[tree[temp].next[i]]].state;
                dq.push_back(tree[temp].next[i]);
            }
        }
    }
}

int l, n;

long long ans = 0;
const int maxLength = 25;

long long dp[maxLength + 5][maxL + 10][(1 << maxN) + 10];
bool can_reach[maxLength + 5][maxL + 10][(1 << maxN) + 10];

vector<char> ss;

void prepare() {
    int end = (1 << n) - 1;
    for (int i = 0; i <= cur; i++) {
        if (dp[l][i][end]) {
            can_reach[l][i][end] = 1;
        }
    }

    for (int i = l - 1; i >= 0; i--) {
        for (int j = 0; j <= cur; j++) {
            for (int state = 0; state <= end; state++) {
                for (int z = 0; z < 26; z++) {
                    int nxt = tree[j].next[z];
                    if (can_reach[i + 1][nxt][state | tree[nxt].state]) {
                        can_reach[i][j][state] = 1;
                    }
                }
            }
        }
    }
}

void dfs(int rl, int cur, int mask) {
    if (rl == l && mask == (1 << n) - 1) {
        for (int i = 0; i < ss.size(); i++) {
            cout << ss[i];
        }
        cout << endl;
        return;
    }
    for (int i = 0; i < 26; i++) {
        int nxt = tree[cur].next[i];
        char out;
        if (can_reach[rl + 1][nxt][mask | tree[nxt].state]) {
            ss.push_back('a' + i);
            dfs(rl + 1, nxt, mask | tree[nxt].state);
            ss.pop_back();
        }
    }
}



int main() {
    cin >> l >> n;
    string input;
    for (int i = 1;i <= n; i++) {
        cin >> input;
        insert(input, i);
    }
    build();

    dp[0][0][0] = 1;

    for (int i = 0; i < l; i++) {
        for (int j = 0; j <= cur; j++) {
            for (int z = 0; z <= (1 << n) - 1; z++) {
                for (int nx = 0; nx < 26; nx++) {
                    int nex = tree[j].next[nx];
                    dp[i + 1][nex][z | tree[nex].state] += dp[i][j][z];
                }
            }
        }
    }

    int target = (1 << n) - 1;
    for (int j = 0; j <= cur; j++) {
        ans += dp[l][j][target];
    }
    cout << ans << endl;

    if (ans <= 42) {
        prepare();
        dfs(0, 0, 0);
    }
    return 0;
}


```









