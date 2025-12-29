
## Lecture 2 Types And Structs


g++ -static-libstdc++ -std=c++20 "...cpp" -o main

interpreter -- 解释器，运行
complier -- 编译成 exe 可执行文件

![[Pasted image 20251215142553.png]]

![[Pasted image 20251215142541.png]]

![[Pasted image 20251215142649.png]]

**C++ 是一门静态编译 固定类型语言。**

**struct 可以被用于函数返回多个值。**
**A struct bundles named variables into a new type**

![[Pasted image 20251215143423.png]]

**对于二元素struct 可以用std 的pair**
**\#include  \<utility>**

![[Pasted image 20251215143601.png]]



**We prefix standard library names with std::** 
**• If we write using namespace std; we don’t have to, but this is considered bad style as it can introduce ambiguity**


![[Pasted image 20251215144125.png]]

![[Pasted image 20251215144202.png]]



## Lecture 3 Initialization And References


**Uniform initilization : {}**
**Direct initialization : =** 

![[Pasted image 20251215144519.png]]

### 总结

1. **Uniform Initialization是语法**，自定义构造函数是类的功能
2. 统一初始化`{}`会**优先匹配`std::initializer_list`构造函数**
3. 统一初始化提供**更好的类型安全**（禁止窄化转换）
4. 统一初始化解决**C++最令人烦恼的解析**问题
    
5. **最佳实践**：
    - 默认使用`{}`进行初始化
    - 当需要明确调用非初始化列表构造函数时，使用`()`
    - 容器初始化优先使用`{}`
    - 类成员初始化使用`{}`


![[Pasted image 20251215144839.png]]




**Pass by Value vs Pass by reference : &**

 ![[Pasted image 20251215145456.png]]

![[Pasted image 20251215145752.png]]

**引用永远是 L-value**

![[Pasted image 20251215150000.png]]


**You can’t declare a non-const reference to a const variable**
**You can declare a const reference to a const variable!**

![[Pasted image 20251215150424.png]]




## Lecture 4 Streams

**Streams help us read and write data**

![[Pasted image 20251215151132.png]]

![[Pasted image 20251215151345.png]]

![[Pasted image 20251215151435.png]]

![[Pasted image 20251215151524.png]]

Streams allow for a universal way of dealing with external data

![[Pasted image 20251215151937.png]]

![[Pasted image 20251215151948.png]]

![[Pasted image 20251215152307.png]]

![[Pasted image 20251215152323.png]]

![[Pasted image 20251215152932.png]]

**使用 “\n” 而不是 std::endl 来 flush 流中的输出**
**直接输入 std::cin 程序会等待用户的输入。** 

![[Pasted image 20251215153352.png]]
![[Pasted image 20251215153359.png]]





![[Pasted image 20251215153718.png]]

![[Pasted image 20251215153703.png]]

![[Pasted image 20251215153955.png]]

![[Pasted image 20251215154039.png]]


**奇怪的bug：**

![[Pasted image 20251215155140.png]]

![[Pasted image 20251215155159.png]]

![[Pasted image 20251215155043.png]]





## Lecture 5 Containers


### Vectors

![[Pasted image 20251215181054.png]]

![[Pasted image 20251215181907.png]]

![[Pasted image 20251215182530.png]]

![[Pasted image 20251215182056.png]]

![[Pasted image 20251215182118.png]]

![[Pasted image 20251215182141.png]]



### Deque

![[Pasted image 20251215182358.png]]


### Map

![[Pasted image 20251215182509.png]]

![[Pasted image 20251215182758.png]]

![[Pasted image 20251215182941.png]]

![[Pasted image 20251215183028.png]]
（内部实现采用红黑树）


### Set

![[Pasted image 20251215183125.png]]

![[Pasted image 20251215183252.png]]

![[Pasted image 20251215183636.png]]

![[Pasted image 20251215183707.png]]



## **Lecture 6 Iterators and Pointers**

### Iterators

![[Pasted image 20251215184050.png]]

**begin() 返回一个容器的迭代器。**

![[Pasted image 20251215184325.png]]

![[Pasted image 20251215184335.png]]

![[Pasted image 20251215184723.png]]

![[Pasted image 20251215185038.png]]

![[Pasted image 20251215185315.png]]

![[Pasted image 20251215185820.png]]

![[Pasted image 20251215185810.png]]

![[Pasted image 20251215190005.png]]

不同迭代器有不同的用途，注意甄别。

**iterator is a type alias**

### Pointers


![[Pasted image 20251215191211.png]]

![[Pasted image 20251215191247.png]]

![[Pasted image 20251215191310.png]]

![[Pasted image 20251215191429.png]]

**We could do the same thing with iterators!**
**Recall: iterator is a type alias**

![[Pasted image 20251215191514.png]]



## Lecture 7 Classes

![[Pasted image 20251215192032.png]]

![[Pasted image 20251215192118.png]]

![[Pasted image 20251215192336.png]]

**Class design**
**● A constructor** 
**● Private member functions/variables**
**● Public member functions (interface for a user)**
**● Destructor**


![[Pasted image 20251215193247.png]]

![[Pasted image 20251215194907.png]]

![[Pasted image 20251215193724.png]]

![[Pasted image 20251215193956.png]]



### Inheritence

![[Pasted image 20251215194502.png]]

![[Pasted image 20251215195341.png]]

**继承中的 public 关键词表示保护继承。**

![[Pasted image 20251215195422.png]]

![[Pasted image 20251216080650.png]]

**The way to fix this is to make B and C inherit from A in a virtual way. Virtual inheritance means that a derived class, in this case D, should only have a single instance of base classes, in this case A.**

![[Pasted image 20251216080710.png]]




## Lecture 8 Inheritence


![[Pasted image 20251216082521.png]]

![[Pasted image 20251216082539.png]]

![[Pasted image 20251216082553.png]]

![[Pasted image 20251216082748.png]]

![[Pasted image 20251216083035.png]]

![[Pasted image 20251216083043.png]]

![[Pasted image 20251216084040.png]]


![[Pasted image 20251216084447.png]]

![[Pasted image 20251216084435.png]]

![[Pasted image 20251216084508.png]]

**Using Entity* comes at a cost: We “forget” which type the object actually is！！**

![[Pasted image 20251216084720.png]]

![[Pasted image 20251216084838.png]]

![[Pasted image 20251216084952.png]]

![[Pasted image 20251216085156.png]]

![[Pasted image 20251216085250.png]]

![[Pasted image 20251216090944.png]]


























