

**Synchronous and Asynchronous Counters 同步和异步计数器**

**计数器的两大类是同步计数器和异步计数器。**
**这里的同步和异步是 相对于 输入 clock 来表述的。**
**计数器的内部实现基本都依靠 flip-flop 触发器。**



## Asynchronous Counters


**最简单的counter电路：若干 flip-flop 级联**
![[Pasted image 20260416081355.png]]
![[Pasted image 20260416081355.png]]


**优点：实现简单**
**缺点：有延迟**

![[Pasted image 20260416081446.png]]


**计数器可以和 MUX 级联实现数据选择。**

![[Pasted image 20260416081515.png]]
![[Pasted image 20260416081622.png]]


**我们可以根据需求设计调整计数器的周期**

![[Pasted image 20260416081821.png]]
![[Pasted image 20260416081834.png]]

通过 decoder 和 Clear 来实现



**但是这个样子会导致波形图上出现一个毛刺。**

![[Pasted image 20260416081906.png]]

**注意： 74HC93 的 CLKA 连接的是一个是一个 single flip-flop CLKB 连接的是三比特flip-flop，因此作为4-bit 计数器的话需要将 Q0 连接到 CLK B.**

**CLKA 对应 Q0 输出**


**解决方案：将 CLK 与 MUX 使能级联**

![[Pasted image 20260416081938.png]]
![[Pasted image 20260416081949.png]]

![[Pasted image 20260416082000.png]]


## Synchronous counters

![[Pasted image 20260416082346.png]]

**可以注意到，clock 是直接接入每一个 flip flop的**
**而且因为传播延迟的存在，Q1 不会在每一个上升沿都翻。**

![[Pasted image 20260416082524.png]]


**同步计数器的话，内部结构要复杂，相当于手动确定什么时候允许下一个计数器翻转。**

![[Pasted image 20260416082655.png]]

![[Pasted image 20260416082931.png]]

**类似地可以实现倒数的功能。**
**如果要同时要兼容正数或者倒数，那么需要一个额外的控制信号。**


![[Pasted image 20260416083201.png]]
![[Pasted image 20260416083610.png]]







## Examples


**本小节介绍一些非常有用且常见的计数器，务必理解并记忆。**


### 74HC163

![[Pasted image 20260416084515.png]]

![[Pasted image 20260416084526.png]]

**首先，学会读表格。**
**第一行：CLK 上升沿才触发 Clear 说明是同步清零（否则为异步）**
**后续几行全是 CLR = 1 说明 CLR 的优先级最高**
**第二行：CLK 上升沿触发 Load ，将输出 Q 设置为 D，说明 Load 同样是同步设置触发**
**第三行：正常工作模式，CLK 上升沿计数加一，如果达到了 1111 则 RCO 输出 1**
**第四五行：Inhibit 模式，维持 Q 不变，如果 Q = 1111 且 EN == 0 则 RCO 输出 1， 否则输出 0**


![[Pasted image 20260416085355.png]]

**其次，学会读波形图**
**第一行 CLR 排在 Load 前面暗示你 CLR 的优先级更高，绘图人的小巧思昭然若揭。**
**关注虚线的部分。**
**CLR 低电平时不置零，只有在CLK 上升沿才置零，说明是同步清零**
**同理 Load 也是同步重置。**



### 74HC160


![[Pasted image 20260416085741.png]]

![[Pasted image 20260416085822.png]]

![[Pasted image 20260416085836.png]]



### 74LS190


![[Pasted image 20260416090043.png]]

![[Pasted image 20260416090056.png]]







## Design of synchoronous counters


![[Pasted image 20260419154031.png]]


**连续的计数器仅仅是个例。更多时候，计数器是一连串给定序列。我们需要根据这个给定的序列决定计数器如何设计。**

![[Pasted image 20260419154143.png]]


**实际上，这就是一个马尔科夫过程的转移方程。**

![[Pasted image 20260419154238.png]]
![[Pasted image 20260419154246.png]]


![[Pasted image 20260419154304.png]]





## 9-6 Cascaded Counters（计数器级联）


![[Pasted image 20260421101704.png]]
![[Pasted image 20260421101724.png]]

![[Pasted image 20260421101732.png]]

**如图，通过RCO 来强制设置重回初始值，实现模数**



例子： 一个电子表

![[Pasted image 20260421102734.png]]
![[Pasted image 20260421102746.png]]
























