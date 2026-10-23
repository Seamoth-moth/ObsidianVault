
`std::multiset` 是 C++ STL（标准模板库）中的一种关联容器，底层基于平衡二叉搜索树（红黑树）实现。

简单来说，你可以把它看作是一个“自带自动排序”**且**“允许存在重复元素”的超级数组。

### 一、 `multiset` 的三大核心特性

1. **自动排序**：插入元素后，容器内部会自动按升序（默认从小到大）重排。
    
2. **允许重复**：与 `std::set` 不同，`multiset` 允许插入多个值相同的元素。
    
3. **高效操作**：插入、删除、查找的时间复杂度均为 $O(\log N)$。
    

### 二、 核心操作与常用代码

使用前需要引入头文件：`#include <set>`

C++

```cpp
#include <iostream>
#include <set>

using namespace std;

int main() {
    // 1. 定义与初始化
    multiset<int> ms; // 默认升序排列
    // multiset<int, greater<int>> ms_desc; // 如果需要降序排列，可以这样定义

    // 2. 插入元素 (insert)
    ms.insert(5);
    ms.insert(2);
    ms.insert(5); // 允许插入重复值
    ms.insert(8);
    ms.insert(1);

    // 遍历：输出结果会自动排序 -> 1 2 5 5 8
    cout << "当前元素: ";
    for (int x : ms) cout << x << " ";
    cout << endl;

    // 3. 极速获取最小值和最大值 (常数级别/极快)
    cout << "最小值: " << *ms.begin() << endl;   // 输出 1
    cout << "最大值: " << *ms.rbegin() << endl;  // 输出 8 (rbegin 是反向迭代器开头)

    // 4. 查找元素 (find & count)
    auto it = ms.find(5); // 返回指向其中一个 5 的迭代器；若没找到则返回 ms.end()
    if (it != ms.end()) {
        cout << "找到了 5" << endl;
    }
    cout << "5 的出现次数: " << ms.count(5) << endl; // 输出 2

    // 5. 删除元素（【重点避坑】两种删除方式）
    
    // 方式 A：根据【数值】删除 —— 会把容器里【所有】等于该值的元素统统删掉！
    // ms.erase(5); // 这样写会导致两个 5 全被删掉

    // 方式 B：根据【迭代器】删除 —— 只删掉【单个】元素（算法题中最常用！）
    auto del_it = ms.find(5);
    if (del_it != ms.end()) {
        ms.erase(del_it); // 传入迭代器，只删除这单个 5
    }

    cout << "删除单个 5 后: ";
    for (int x : ms) cout << x << " "; // 输出：1 2 5 8
    cout << endl;

    return 0;
}
```

### 三、 算法竞赛与实用开发中的 3 大核心技巧

#### 1. 避坑指南：`erase(x)` 与 `erase(it)` 的巨大区别

这是使用 `multiset` 时**最容易写出 Bug 的地方**：

- `ms.erase(x)`：删除**所有**数值等于 $x$ 的元素。
    
- `ms.erase(ms.find(x))`：只删除**一个**数值等于 $x$ 的元素。
    

> 在处理滑动窗口、扫描线或动态维护数值集合时，通常只需要移除某一个离开窗口的元素，此时**必须使用 `ms.erase(ms.find(x))`**。

#### 2. 二分查找（二分边界）

`multiset` 提供了高效的内部二分查找函数：

- `ms.lower_bound(x)`：返回指向**第一个 $\ge x$** 的元素的迭代器。
    
- `ms.upper_bound(x)`：返回指向**第一个 $> x$** 的元素的迭代器。
    

C++

```cpp
multiset<int> ms = {10, 20, 20, 30, 40};

auto it1 = ms.lower_bound(20); // 指向第一个 20
auto it2 = ms.upper_bound(20); // 指向 30
```

> **注意**：必须使用成员函数 `ms.lower_bound(x)`，**绝对不要调用**全局函数 `std::lower_bound(ms.begin(), ms.end(), x)`。全局函数在 `multiset` 这种非随机访问迭代器上使用，复杂度会退化为 $O(N)$。

#### 3. 动态维护中位数/最值

由于 `multiset` 是时刻有序的，因此：

- **动态获取最大值**：`*ms.rbegin()`
    
- **动态获取最小值**：`*ms.begin()`
    

在做“维护滑动窗口的最大最小值”或者“求两个集合交叠”的题目（比如前面聊到的 Atlantis 扫描线）时，`multiset` 是非常理想的动态数据结构。

### 四、 常用 API 复杂度总结

| **操作**  | **接口 / 写法**                        | **时间复杂度**                    |
| ------- | ---------------------------------- | ---------------------------- |
| **插入**  | `ms.insert(x)`                     | $O(\log N)$                  |
| **删单个** | `ms.erase(ms.find(x))`             | $O(\log N)$                  |
| **删全部** | `ms.erase(x)`                      | $O(\log N + k)$（$k$ 为被删元素个数） |
| **查找**  | `ms.find(x)` / `ms.lower_bound(x)` | $O(\log N)$                  |
| **取最值** | `*ms.begin()` / `*ms.rbegin()`     | $O(1)$                       |
| **查大小** | `ms.size()`                        | $O(1)$                       |
