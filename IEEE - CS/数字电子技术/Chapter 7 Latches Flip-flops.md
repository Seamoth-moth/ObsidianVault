


## Part1 锁存器和触发器


### 一、锁存器

核心作用：保持两个数据状态 0 或 1， 或者 1 或 0


**The latch is a type of temporary device that has two stable states (bistable) and is normally placed in a category separate from that of flip-flops(触发器).** 
**The difference between latches and flip-flops is the method used for changing their states**




**最基本的结构 S-R latch**

![[Pasted image 20260409082543.png]]
![[Pasted image 20260409082556.png]]
![[Pasted image 20260409082748.png]]

**注意 S = R = 1， 是无效状态，因为会输出两个 1**

无论触发方式是高电平还是低电平，**Set（置位）的本质目的就是把输出 Q 强行拉到 1**；**Reset（复位）的本质目的就是把输出 Q 强行拉到 0**。

虽然逻辑结果一样，但考试写名字时**必须带横线（低有效）或不带横线（高有效）**。

- **若题目问**：怎么让 Q=1？
- **高有效 RS 锁存器**：答 **S=1**。
- **低有效 RS 锁存器**：答 **Reverse S=0**（不能只写 S=0）。




#### **进阶：The Gated S-R Latch（门控S-R锁存器）**


**增加使能控制**


![[Pasted image 20260409082909.png]]

封装以后，S和Q的输出就一样了


#### **进阶：The Gated D Latch**

![[Pasted image 20260409083034.png]]


**输出 Q 始终跟 D 保持一样**








### 二、触发器




#### 1. 核心定义

- **Flip-Flop**（触发器）：是一种**边沿触发**的、具有**两个稳定状态**的存储单元。
    
- 它只能在**时钟信号（CLK）的上升沿或下降沿**那一瞬间，根据输入改变输出；其余时间输出**锁存不变**。

**（锁存器和触发器的核心区别就在这里。触发器只在时钟上升沿触发，锁存器受使能控制，随时都会响应变化）**

#### 2. 与 Latch（锁存器）的关键区别（必考点）

| 对比项      | **Latch（锁存器）**    | **Flip-Flop（触发器）** |
| -------- | ----------------- | ------------------ |
| **触发方式** | **电平触发**          | **边沿触发**           |
| **动作时刻** | CLK 为高电平时**全程透明** | CLK **跳变的瞬间**      |
| **符号标识** | 无三角符号             | 时钟端有 **▶ 三角符号**    |
| **抗干扰**  | 易受毛刺干扰            | 抗干扰强，同步系统专用        |




#### **基础 ：The edge-triggered S-R FF**


The S and R inputs of the S-R flip-flop are called synchronous inputs because data on these inputs are transferred to the flip-flop’s output only on the triggering edge of the clock pulse. 
When S is HIGH and R is LOW on the triggering edge of the clock pulse, Q is HIGH and the flip-flop is SET. When S is LOW, R is HIGH, Q is LOW and flip-flop is RESET. When S and R are both LOW, the output does not change from its prior state. When S and R are both HIGH, it is an invalid condition.


![[Pasted image 20260409083507.png]]
![[Pasted image 20260409083514.png]]


![[Pasted image 20260409083721.png]]
![[Pasted image 20260409083735.png]]

**将 gate-controlled 锁存器中的 EN 换成脉冲即得到这个**
![[Pasted image 20260409083820.png]]



#### **进阶：The Edge-Triggered D FF**

![[Pasted image 20260409083850.png]]





#### **进阶：The Edge-Triggered J-K FF**

**当看到 JK 的时候，说明触发器不存在 Invalid State。**
**核心诀窍在于将输出也连接到输入控制的一端**

![[Pasted image 20260409084340.png]]

![[Pasted image 20260409084330.png]]




#### **进阶**：Asynchronous Preset and Clear Inputs（异步置位和复位）

**这里的异步，指的是相对于时钟而言。**

Asynchronous inputs are independent of the clock. Usually labeled preset (PRE) and clear (CLR), or direct set (SD) and direct reset (RD).  
An active level on the preset input will set the flip-flop, and an active level on the clear input will reset the flip-flop.


![[Pasted image 20260409085146.png]]

![[Pasted image 20260409085212.png]]


**记忆： preset 所以对应 set，将 Q 设置为 1。 CLR 将 Q 设置为 0**




#### 进阶：Master-slave Flip-Flops 主从触发器

![[Pasted image 20260409085526.png]]
![[Pasted image 20260409085542.png]]

![[Pasted image 20260409085551.png]]

**主从触发器 = 主锁存器负责在时钟高电平时“偷偷记笔记”，从锁存器负责在时钟变低电平时“把笔记念给大家听”。**


![[Pasted image 20260409090435.png]]

**上图是一个低电平有效的主从触发器。**









## 7.4 Flip-Flop Operating Characteristics


![[Pasted image 20260411101321.png]]
![[Pasted image 20260411101327.png]]

![[Pasted image 20260411101508.png]]
![[Pasted image 20260411101517.png]]


![[Pasted image 20260411101411.png]]

**换而言之，本小节讨论时间**

**CLK 变了输入还不变 - hold** 
**输入变了再输入 CLK - set up** 
**tPLH / PHL 从 high 到 low 或者 从 low 到 high - 经过CLK PRE CLR 信号设置**



## 7.5 Schimitt Trigger（施密特触发器）

![[Pasted image 20260411101534.png]]
![[Pasted image 20260411101600.png]]



**优点：稳定性强，抗干扰**

![[Pasted image 20260411101621.png]]






## 7.6 One-Shots (单稳态触发器)

![[Pasted image 20260411101640.png]]
![[Pasted image 20260411101705.png]]



### Non-retriggerable one-shot


![[Pasted image 20260417110114.png]]

**74LS121:**
![[Pasted image 20260417110137.png]]

![[Pasted image 20260417110501.png]]


**这部分内容需要着重记忆。**

![[Pasted image 20260417110554.png]]


**注意使用的时候必须外接电容。不外接的话输出30ns 是因为芯片内部实际上有寄生电容。但是 30ns 极短，很难达到预期要求。**

**电阻单位为KΩ，电容单位为pF，时间tW单位为ns**



### Retriggerable One-shots

![[Pasted image 20260417110957.png]]
![[Pasted image 20260417111023.png]]
![[Pasted image 20260417111033.png]]

**电阻单位为KΩ，电容单位为pF，时间tW单位为ns**

**注意二者的区别。一个是不可重复触发的触发器，因此就是一个简单的 RC 震荡电路，公式比较简单。 可重复触发器内部结构更复杂，因此公式也不一样，需要着重记忆。**




## 7.7 555 Timer


![[Pasted image 20260417111214.png]]

**芯片内部由 3个 5kΩ 精密电阻 构成分压网络，提供 1/3VCC3​ 和 2/3VCC​ 两个基准电压，“555”的名字就是这么来的。**

**其内部具有两个比较器。 + 端电压更大时 comparator 输出高电平(1) 否则输出低电平**

**各个引脚的含义我们需要背诵：**
**3 - 输出**
**4 - Reset，正常工作的时候接高电平**
**2, 6 - 分别对应两个比较器的 Trigger。 2 对应 1/3 Vcc，6 对应 2/3 Vcc (关注 555 内部的两个放大器， 2/3 Vcc 是接 - ， 1/3 Vcc 是接+)**
**5 - 控制电压，如果接了，会调整 555 Timer 的工作阈值区间。**
**7- Discharge 放电口**
**8 - Vcc 输入**


![[Pasted image 20260417111413.png]]



### Basic Operation （施密特锁存器）


**最基础地，555 Timer 可以作为一个施密特锁存器。**
**此时 三极管Q1 不起任何作用。**

![[Pasted image 20260417111552.png]]


![[Pasted image 20260417111944.png]]

**触发到一定程度 (大于或小于对应的 2/3 Vcc 或者 1/3 Vcc) 才会触发 SR 锁存器，因此可以用于模拟施密特触发器** 

**上面两图展现了 S = 0 R = 1 与 S = 1 R = 0 的情况**


**只接 2,6  不接 5,7 就可以构成一个施密特锁存器**




### One-shot Operation

![[Pasted image 20260417112752.png]]

**这里的意思是， B 与 E 之间的电压差大到一定程度时，三极管即允许电流流过。因此 允许流过电流的时候，Vcc 会变为 low(因为电流直接从导线流走了)。 电压差太小的时候，不允许电流流过，相当于断路，因此 Vcc 与 C 段等电势，为 High**

![[Pasted image 20260417113013.png]]

**于是我们可以用此电路来模拟单次触发器。**

![[Pasted image 20260417113423.png]]

**这是一个“待命”状态：**
- 输出 (3) 为 **低电平**。
- 电容 $C_1$ 被**放电管**强制清零。（三极管导通）
- 电路在等待第 (2) 脚（Trigger）出现一个负脉冲（就像你上一张图展示的那样），来打破这个平衡，开启计时。


![[Pasted image 20260417113459.png]]



**Trigger 下降 B处变为 1，Q输出变为0，三极管 断开， C1 开始充电**


![[Pasted image 20260417113651.png]]


**Trigger 很快复位为1，进而 B 复位 为0。 在 Vc1 充电过程中 A始终为0，直到 Vc1 的电位大于 2/3 Vcc导致 A 变成 1，触发 Q 变回0，Q1 连接， Vc1 开始放电。**
**放电结束后，重新回到待机状态。**


![[Pasted image 20260417113835.png]]



**计算公式：**
![[Pasted image 20260417113859.png|415]]


**注意这里的 555 - Timer 对应的 One-Shot 触发器和之前单稳态触发器时不一样的。因此计算公式的系数略有不同，为 1.1 **





![[Pasted image 20260417114151.png]]


### 1. 电源与基础组

- **Pin 1 (GND)**：**地端**。连接电源负极。
- **Pin 8 ($V_{CC}$)**：**电源正极**。通常支持 $4.5V$ 到 $16V$ 的宽电压范围。
- **Pin 5 (CONT / Control)**：**控制电压端**。内部连接在电阻分压网络的 $\frac{2}{3}V_{CC}$ 处。图中接了一个 $0.01\mu F$ 电容（$C_2$）到地，目的是滤除高频干扰，让内部参考电压更稳定。
    
### 2. 输入触发组（逻辑判断）

- **Pin 2 (TRIG / Trigger)**：**低电平触发端**。
    - 当此脚电压**低于** $\frac{1}{3}V_{CC}$ 时，芯片“置位”，输出端（Pin 3）跳变为**高电平**，计时开始。
        
- **Pin 6 (THRESH / Threshold)**：**高电平阈值端**。
    - 当此脚电压**超过** $\frac{2}{3}V_{CC}$ 时，芯片“复位”，输出端（Pin 3）跳回**低电平**，计时结束。

### 3. 定时控制组（决定时间）

- **Pin 7 (DISCH / Discharge)**：**放电端**。
    - 它内部连着一个三极管。当计时结束时，三极管导通，把电容 $C_1$ 里的电荷放掉。
    - 在图中，它和 Pin 6 连在一起，共同监控电容 $C_1$ 的状态。
        
- **外部元件 $R_1, C_1$**：这是**时间常数**的核心。
    - 计时脉冲的宽度 $T$ 计算公式为：
        $$T \approx 1.1 \cdot R_1 \cdot C_1$$
    - 这和你做算法优化时考虑时间复杂度类似，改变这两个参数就能精确控制输出脉冲的“运行时长”。

### 4. 输出与复位组

- **Pin 3 (OUT)**：**输出端**。这是执行机构（比如驱动 LED、蜂鸣器或给单片机中断信号）。
- **Pin 4 (RESET)**：**强行复位端**。
    - 图中直接连到了 $V_{CC}$（高电平），表示**禁用复位功能**，让芯片正常工作。如果把它拉低，芯片输出会瞬间强制变回低电平。



### Schimit 反相器


![[Pasted image 20260417114506.png]]


![[Pasted image 20260417114757.png]]


**这个不涉及三极管的作用，还是很好理解的。**
**用途：将传输过程中变得不规则的波转化为方波。**





## 7.8 Astable Multivibrators 多谐振荡器

**Astable multivibrator devices have no stable states, instead they continually switch between two unstable states. Consequently, they are used as oscillators to provide clock signals for timing purposes.**

![[Pasted image 20260417114958.png]]


![[Pasted image 20260417115230.png]]

![[Pasted image 20260417120030.png]]



**初始状态下，C1 = 0，充电过程中，在抵达 1/3 Vcc 之前，A = 0, B =1 , Q  = 1，Q1 = 0，三极管断开**
**在 1/3 Vcc 到 2/3 Vcc 区间中 A= 0, B = 0, 维持原本的输出状态不变。 三极管依旧断开。**
**在 2/3 Vcc 之后， A 变成 1， B = 0， Q = 1， Q1 = 0， 三极管改为放电，于是C1 不再充电，而是开始放电，直到低于 1/3 Vcc 如此成为一个循环**


![[Pasted image 20260417120046.png]]
![[Pasted image 20260417120054.png]]

**注意几个小细节：Vc 上升的时候，对应的 V0 是高电压（可以这样记忆：此时对应充电，二极管的控制电压要低，因此结果取反是 0，故结果是 1）**


**还可以在此基础上进行一些微调，来调整它的 Duty Cycle**

![[Pasted image 20260417120143.png]]

![[Pasted image 20260417120213.png]]

![[Pasted image 20260417120222.png]]


















