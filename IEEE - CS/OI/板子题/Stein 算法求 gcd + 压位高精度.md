


# P2152 \[SDOI2009] SuperGCD

## 题目描述

Sheng bill 有着惊人的心算能力，甚至能用大脑计算出两个巨大的数的最大公约数！因此他经常和别人比赛计算最大公约数。有一天 Sheng bill 很嚣张地找到了你，并要求和你比赛，但是输给 Sheng bill 岂不是很丢脸！所以你决定写一个程序来教训他。

## 输入格式

共两行，第一行一个整数 $a$，第二行一个整数 $b$。

## 输出格式

一行，表示 $a$ 和 $b$ 的最大公约数。

## 输入输出样例 #1

### 输入 #1

```
12
54
```

### 输出 #1

```
6
```

## 说明/提示

#### 数据规模与约定
- 对于 $20\%$ 的数据，有 $0<a,b\le 10^{18}$。
- 对于 $100\%$ 的数据，有 $0<a,b\le 10^{10000}$。



## 题解：



### Stein 算法

**传统求 gcd 的算法是辗转相除，但是除法对于大整数来说是不容易实现的。**
**我们求大整数的核心思想仍然是辗转，但是我们需要回归一些较为简单的运算方法。比方说，加法和减法。**

**但是单单这样还不够，只用减法的话，对于极端数据，如 1e100000 和 1 会爆炸。因此我们需要发挥计算机二进制的思想，引入除以 2 的操作。**


**尝试结合以下性质来优化减法过程：**

- 如果 $a, b$ 都是偶数，那么 $gcd(a, b) = 2 \times gcd(a/2, b/2)$
    
- 如果一个是偶数一个是奇数，那么 $gcd(偶, 奇) = gcd(偶/2, 奇)$
    
- 如果两个都是奇数，那么 $gcd(a, b) = gcd(a-b, b)$（此时 $a-b$ 一定变成了偶数，可以继续套用上面的规则）


**这就是 Stein 算法。**


**实现过程中，需要用微压高精度。实现微压高精度的时候，一定要注意各种计算的边界情况。对于减法，先减完再进位，先减完再进位，先减完再进位！！！**

**对于输出，不要忘了后续的输出需要加上先导0；**


```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

const int maxN = 1200;
long long power[20];


struct largeNumber {
    long long num[maxN + 10];
    int insert_times = 0;
    int cur = 0;


    void insert(long long a) {
        num[insert_times] = a;
        insert_times++;
        cur = insert_times - 1;
    }

    bool is_Zero() {
        return (!cur && !num[cur]);
    }

    bool is_even() {
        return num[0] % 2 == 0;
    }

    void divide() {
        for (int i = 0; i <= cur; i++) {
            if (num[i] % 2 == 1) {
                num[i - 1] += 5 * power[15];
            }
            num[i] /= 2;
        }
        while (num[cur] == 0 && cur > 0) cur--;
    }

    void mul() {
        for (int i = 0; i <= cur; i++) {
            num[i] *= 2;
        }
        for (int i = 0; i <= cur; i++) {
            if (num[i] >= power[16]) {
                num[i + 1]++;
                num[i] %= power[16];
            }
        }
        while (num[cur + 1] > 0) cur++;
    }

    bool comp(largeNumber& other) {
        if (other.cur == cur) {
            for (int i = cur; i >= 0; i--) {
                if (num[i] == other.num[i]) continue;
                return (num[i] > other.num[i]);
            }
        }
        return cur > other.cur;
    }

    void sub(largeNumber& other) {
        for (int i = 0; i <= other.cur; i++) {
            num[i] -= other.num[i];
        }
        for (int i = 0; i <= cur; i++) {
            if (num[i] < 0) {
                num[i] += power[16];
                num[i + 1]--;
            }
        }
        while (num[cur] == 0 && cur > 0) cur--;
    }
};

string a, b;
largeNumber inputA, inputB;
largeNumber res;


int main() {
    std::ios::sync_with_stdio(false);
    cout.tie(nullptr);
    cin.tie(nullptr);

    cin >> a >> b;
    power[0] = 1;
    for (int i = 1; i <= 17; i++) {
        power[i] = power[i - 1] * 10;
    }


    long long temp;
    for (int i = a.size() - 1; i >= 0;) {
        temp = 0;
        int j = max(0, i - 15);
        for (int z = j; z <= i; z++) {
            temp *= 10;
            temp += a[z] - '0';
        }
        inputA.insert(temp);
        i = j - 1;
    }
    for (int i = b.size() - 1; i >= 0;) {
        temp = 0;
        int j = max(0, i - 15);
        for (int z = j; z <= i; z++) {
            temp *= 10;
            temp += b[z] - '0';
        }
        inputB.insert(temp);
        i = j - 1;
    }


    int cnt = 0;
    while (true) {
        if (inputA.is_Zero()) {
            res = inputB;
            break;
        }
        if (inputB.is_Zero()) {
            res = inputA;
            break;
        }

        if (inputA.is_even() && inputB.is_even()) {
            cnt++;
            inputA.divide();
            inputB.divide();
        }
        else if (inputA.is_even()) {
            inputA.divide();
        }
        else if (inputB.is_even()) {
            inputB.divide();
        }
        else {
            if (inputA.comp(inputB)) {
                inputA.sub(inputB);
            }
            else {
                inputB.sub(inputA);
            }
        }
    }


    for (int i = 0; i < cnt; i++) {
        res.mul();
    }

    for (int i = res.cur; i >= 0; i--) {
        if (i == res.cur) {
            cout << res.num[i];
            continue;
        }

        for (int j = 15; j >= 0; j--) {
            cout << (res.num[i] / power[j]) % 10;
        }
    }

    cout << endl;
    return 0;
}



```





**本题目给我们的启示是：**
**1、当已有的运算思路行不通的时候，我们要转化为更简单的运算。在计算机的世界中，这通常意味着加减法，以及与 2 有关的操作。**
**2、不要贪那么一点代码空间。老老实实写全。不然高精度会死的很惨。**









