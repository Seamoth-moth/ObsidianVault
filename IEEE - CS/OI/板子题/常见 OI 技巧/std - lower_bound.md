


在 C++ 中，`std::lower_bound` 和 `std::upper_bound` 是 `<algorithm>` 头文件中非常强大的二分查找函数。

它们要求查找的序列**必须已经按照特定规则排序（或至少按谓词划分）**。

**核心行为与区别**

简单来说，两者都是在半开区间 $[first, last)$ 中寻找特定边界的位置，但定义不同：

|**函数**|**默认语义（升序序列）**|**查找目标**|**形象理解**|
|---|---|---|---|
|**`std::lower_bound`**|**第一个 $\ge val$ 的位置**|第一个**不满足** $elem < val$ 的元素|$val$ **可插入的第一个**合法位置|
|**`std::upper_bound`**|**第一个 $> val$ 的位置**|第一个**满足** $val < elem$ 的元素|$val$ **可插入的最后一个**合法位置|



在实际工程和算法竞赛中，我们经常需要处理**自定义结构体**或**降序/特殊规则序列**，这时就需要传入 Lambda 函数作为比较器。

> ⚠️ **最核心的避坑要点（参数顺序不对对称）：**
> 
> - **`lower_bound`** 的 Lambda 签名：`(const ElementType& elem, const ValueType& val)`
>     
> - **`upper_bound`** 的 Lambda 签名：`(const ValueType& val, const ElementType& elem)`
>



1. **复杂度要求**：
    
    - 对于支持随机访问 Iterator 的容器（如 `std::vector`, `std::deque`，或原生数组），时间复杂度为 O(logN)。
        
    - 对于双向迭代器容器（如 `std::list`），迭代器移动只能递增/递减，虽然比较次数是 O(logN)，但迭代器移动是 O(N)，总体时间复杂度为 O(N)。
        
2. **`std::set` / `std::map` 的陷阱**：
    
    - 切勿对 `std::set` 使用 `std::lower_bound(s.begin(), s.end(), val)`，这会导致全遍历 O(N)。
        
    - 必须使用成员函数：`s.lower_bound(val)`，时间复杂度才是 O(logN)。
        
3. **未排序容器**：
    
    - 在未排序的容器上使用二分查找会导致未定义行为（通常是找到错误结果或越界）。




利用 std::prev ， 可以查找第一个严格小于 x 的元素的位置，或者小于等于 x 的元素的位置











