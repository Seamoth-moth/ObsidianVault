

## Lecture 9 Template

![[Pasted image 20251216091801.png]]

![[Pasted image 20251216091822.png]]

![[Pasted image 20251216091949.png]]

![[Pasted image 20251216092318.png]]

![[Pasted image 20251216092504.png]]

**When implementing a template, must copy over template declaration**

![[Pasted image 20251216092800.png]]

![[Pasted image 20251216092823.png]]


**That’s pretty weird 🤨 Why?** 
**• Template .h must include .cpp due to the way template code generation is implemented in the compiler (and linker)** 
**• Don’t worry too much about the why (unless you’re curious!)** 
**• There are ways to get around this (ask us after!)**

![[Pasted image 20251216093015.png]]

![[Pasted image 20251216093301.png]]

![[Pasted image 20251216093313.png]]

![[Pasted image 20251216093503.png]]

![[Pasted image 20251216144104.png]]

![[Pasted image 20251216144114.png]]

![[Pasted image 20251216144235.png]]

![[Pasted image 20251216144312.png]]


**When to use const_cast?** 
**• Short answer: just about never** 
**• const_cast tells the compiler: “don’t worry I’ve got this”**
**• If you need a mutable value, just don’t add const in the first place**
**• Valid uses of const_cast are few and far between**


![[Pasted image 20251216144609.png]]





## Lecture 10 Template Function


![[Pasted image 20251216210317.png]]

![[Pasted image 20251216210456.png]]

![[Pasted image 20251216211059.png]]

![[Pasted image 20251216212540.png]]

![[Pasted image 20251216212717.png]]

![[Pasted image 20251216212924.png]]

![[Pasted image 20251216213016.png]]

![[Pasted image 20251216213050.png]]

![[Pasted image 20251216213115.png]]

![[Pasted image 20251216213536.png]]

![[Pasted image 20251216213655.png]]

![[Pasted image 20251216213852.png]]

**How can we do work at compile time?**

**TMP：We can execute arbitrary code at compile time**

![[Pasted image 20251216214526.png]]

![[Pasted image 20251216214545.png]]

![[Pasted image 20251216214557.png]]

![[Pasted image 20251216214732.png]]

### Summary

**When should I use templates?** 
**• I want the compiler to automate a repetitive coding task** 
	**• Template functions, variadic templates** 
**• I want better error messages** 
	**• Concepts** 
**• I don’t want to wait until runtime**
	**• Template metaprogramming, constexpr/consteval**


## Lecture 11 functions and lambda


### lambda functions

![[Pasted image 20251216222407.png]]

![[Pasted image 20251216222557.png]]


**Passing functions allows us to generalize an algorithm with user-defined behaviour**

![[Pasted image 20251216222838.png]]

![[Pasted image 20251216223001.png]]

![[Pasted image 20251216223031.png]]

![[Pasted image 20251216223147.png]]


**Definition: A functor is any object that defines an operator()** 
**In English: an object that acts like a function**

![[Pasted image 20251216223531.png]]

**When you use a lambda, a functor type is generated**

![[Pasted image 20251216223433.png]]
![[Pasted image 20251216223422.png]]

![[Pasted image 20251216223630.png]]




### Algorithms

**\<algorithems> lets us inspect and transform data**

**Ranges are a new version of the STL**
**Definition: A range is anything with a begin and end**

![[Pasted image 20251216224309.png]]

![[Pasted image 20251216224216.png]]
![[Pasted image 20251216224156.png]]



![[Pasted image 20251216224950.png]]

![[Pasted image 20251216225033.png]]

![[Pasted image 20251216225043.png]]

**Remember: views are lazy** 
**std::ranges::views are a lazy way of composing algorithms**

![[Pasted image 20251216224610.png]]


### Range Summary

range -> 任何可以迭代的对象，包括：
- 容器（`vector`、`list` 等）
- 原生数组
- 字符串
- 视图等

View - 惰性求值的 range
- 不拥有数据，只是对数据的转换或过滤
- 零开销抽象


**Ranges and view recap** 
**• Why you might like ranges/views?** 
- **Worry less about iterators** 
- **Constrained algorithms mean better error messages** 
- **Super readable, functional syntax** 
**• Why you might dislike ranges/views?** 
 - **They are extremely new, not fully feature complete yet** 
 -  **Lack of compiler support** 
 - **Loss of performance compared to hand-coded version** 
 - **For more info, see The Terrible Problem of Incrementing a Smart Iterator**



## Lecture 12 Operator Overloading


![[Pasted image 20251217084814.png]]
![[Pasted image 20251217085015.png]]
![[Pasted image 20251217085025.png]]
![[Pasted image 20251217085105.png]]

![[Pasted image 20251217085244.png]]
![[Pasted image 20251217085254.png]]

**Non-member overloading is actually preferred by the STL, and is more idiomatic C++**
**Why:** 
1. **Allows for the left-hand-side to be a non-class type**
2. **Allows us to overload operators with classes we don’t own** 
   **a. We could define an operator to compare a StanfordID to other custom classes you define.**
**It’s better to use non-member overloading so we can do comparison in both directions and with classes we don’t own!**

![[Pasted image 20251217085602.png]]

![[Pasted image 20251217085859.png]]

![[Pasted image 20251217085942.png]]

![[Pasted image 20251217090002.png]]


### Summary 

1. **Operator overloading unlocks a new layer of functionality and meaning within objects that we define** 
2. **Operators should make sense, the entire point is that convey some meaning that functions don’t about the type itself.** 
3. **You should overload when you need to, for example if you’re not using a stream with your type, then don’t overload << or >>**



## Lecture 13 Special Member Functions

![[Pasted image 20251217090628.png]]
![[Pasted image 20251217091023.png]]
![[Pasted image 20251217091010.png]]

![[Pasted image 20251217091140.png]]


**Why should we override SMFs? - Copying isn’t always so simple!** 

**● Many times, you will want to create a copy that does more than just copies the member variables.** 
**● Deep copy: an object that is a complete, independent copy of the original** 
**● In these cases, you’d want to override the default special member functions with your own implementation!**
**● Declare them in the header and write their implementation in the .cpp, like any function!**


![[Pasted image 20251217091730.png]]

![[Pasted image 20251217091749.png]]


##### Rule of Zero

**If the default SMFs work, don’t define your own!** 
**We should only define new ones when the default ones generated by the compiler won't work.** 
**● This usually happens when we work with dynamically allocated memory, like pointers to things on the heap!**

![[Pasted image 20251217091945.png]]

##### Rule of Three
**If you need a custom destructor, then you also probably need to define a copy constructor and a copy assignment operator for your class** 

**Why is this the case?**
If you use a destructor, that often means that you are manually dealing with dynamic memory allocation/are generally just handling your own memory. 

**If this is the case:** 
The compiler will not be able to automatically generate these for you, because of the manual memory management.

![[Pasted image 20251217093228.png]]

从上到下依次是：
参数 - copy constructor
1 - 默认构造函数
2 - 自定义含参构造函数
3 - uniform initialization
4 - tricky - 这是一个函数定义
5 - copy constructor
6 - uniform initialization ，只不过值为空
7 - uniform initialization
8 - Copy assignment operator
9 - copy constructor

#### 总结

1. **Uniform Initialization是语法**，自定义构造函数是类的功能
2. 统一初始化`{}`会**优先匹配`std::initializer_list`构造函数**
3. 统一初始化提供**更好的类型安全**（禁止窄化转换）
4. 统一初始化解决**C++最令人烦恼的解析**问题
    
5. **最佳实践**：
    - 默认使用`{}`进行初始化
    - 当需要明确调用非初始化列表构造函数时，使用`()`
    - 容器初始化优先使用`{}`
    - 类成员初始化使用`{}`



## Lecture 14 Move Semantics

![[Pasted image 20251217101510.png]]

![[Pasted image 20251217101534.png]]

**An lvalue can appear on either side of an =**
**An rvalue can appear only right of an =**

![[Pasted image 20251217101645.png]]

**An lvalue’s lifetime is until the end of scope**
**An rvalue’s lifetime is until the end of line**

**If we have an lvalue, how can we avoid copying its memory? -> We can pass by reference!**
**How can we avoid copying rvalues?**

![[Pasted image 20251217102056.png]]

**A few important points：**
**• lvalue references**
    **• Syntax: Type&** 
    **• Persistent, must keep object in valid state after function terminates** 
**• rvalue references** 
    **• Syntax: Type&& 
    • Temporary, we can steal (move) its resources** 
    **• Object might end up in an invalid state, but that’s okay! It’s temporary!**


**Key Idea: Overloading & and && parameters distinguish lvalue and rvalue references**
![[Pasted image 20251217102409.png]]

![[Pasted image 20251217102642.png]]
![[Pasted image 20251217102728.png]]


**Usually, we let the compiler decide between & and &&** 
**• Is that always the most efficient choice?** 
**• E.g. what if we know that an lvalue will never be used again?**

![[Pasted image 20251217103306.png]]

![[Pasted image 20251217103246.png]]

![[Pasted image 20251217103234.png]]



### Summary

![[Pasted image 20251217103645.png]]

![[Pasted image 20251217103653.png]]

![[Pasted image 20251217103702.png]]




## Lecture 15 Optional And Type Safety

![[Pasted image 20251217230531.png]]
![[Pasted image 20251217230700.png]]
![[Pasted image 20251217230733.png]]

![[Pasted image 20251217231109.png]]

**注：monadic function 单子函数。**

![[Pasted image 20251218110500.png]]

![[Pasted image 20251217231050.png]]

![[Pasted image 20251217231329.png]]

![[Pasted image 20251217231416.png]]





## Lecture 16 RAII & SmartPointers

![[Pasted image 20251218080704.png]]
![[Pasted image 20251218080825.png]]
![[Pasted image 20251218080953.png]]
![[Pasted image 20251218081004.png]]

![[Pasted image 20251218081209.png]]

![[Pasted image 20251218082010.png]]

![[Pasted image 20251218082129.png]]

**std::weak_ptr**
**Weak pointers are a way to avoid circular dependencies in our code so that we don’t leak any memory.**

（`weak_ptr` 是 **弱智能指针**，它指向一个由 `shared_ptr` 管理的对象，但**不拥有所有权**，不增加引用计数。通常用于解决循环引用问题。weak_ptr 可用于安全地检测对象是否存在）

![[Pasted image 20251218083205.png]]


### Building C++ projects

![[Pasted image 20251218083236.png]]
![[Pasted image 20251218083256.png]]
![[Pasted image 20251218083622.png]]
![[Pasted image 20251218083706.png]]




## Lecture 17 Unit Testing & C++ Iceberg



![[Pasted image 20251218084735.png]]
![[Pasted image 20251218084753.png]]
![[Pasted image 20251218085453.png]]
![[Pasted image 20251218085453.png]]



**For more content about google testing, please refer to the lecture slides.**














