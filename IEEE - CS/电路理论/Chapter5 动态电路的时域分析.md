

**本章内容新元件：电容，电感，以及耦合电感**



## 5.1  动态元件


### **电容：**

![[Pasted image 20260421161353.png]]

![[Pasted image 20260421161502.png]]


**微分是线性算子。因此之前学过的叠加定理，戴维宁等等都成立。**


![[Pasted image 20260421161747.png]]
![[Pasted image 20260421162127.png]]
![[Pasted image 20260421162302.png]]

![[Pasted image 20260421162528.png]]

![[Pasted image 20260421162635.png]]
![[Pasted image 20260421162758.png]]


**电容串联的作用方式与电阻正好相反。**


![[Pasted image 20260421162713.png]]
![[Pasted image 20260421162740.png]]


![[Pasted image 20260421170347.png]]
![[Pasted image 20260421170442.png]]
![[Pasted image 20260421170509.png]]






### **电感元件**


![[Pasted image 20260421164303.png]]
![[Pasted image 20260421164610.png]]
![[Pasted image 20260421164632.png]]
![[Pasted image 20260421164647.png]]
![[Pasted image 20260421164704.png]]


**电容电压不能发生跳变。电感的电流不能发生跳变。**


![[Pasted image 20260421165724.png]]
![[Pasted image 20260421165744.png]]

![[Pasted image 20260421165815.png]]
![[Pasted image 20260421165926.png]]
![[Pasted image 20260421165939.png]]

![[Pasted image 20260421170153.png]]
![[Pasted image 20260421170207.png]]



### Summary

![[Pasted image 20260421170301.png]]




### 耦合电感元件


![[Pasted image 20260421170634.png]]

![[Pasted image 20260421170730.png]]

**互感有正有负。正则为互相增强，负则为互相削弱。**

![[Pasted image 20260421170830.png]]
![[Pasted image 20260421170939.png]]

![[Pasted image 20260421171442.png]]
![[Pasted image 20260421171500.png]]


**类似地，可以扩展出三线圈耦合。**

![[Pasted image 20260421171545.png]]


![[Pasted image 20260421171822.png]]
![[Pasted image 20260421171834.png]]



![[Pasted image 20260421172023.png]]



### 去耦等效

![[Pasted image 20260421180530.png]]

![[Pasted image 20260421182418.png]]
![[Pasted image 20260421182459.png]]

![[Pasted image 20260421183119.png]]

![[Pasted image 20260421183438.png]]


![[Pasted image 20260421183514.png]]



### 串并联等效


![[Pasted image 20260428181531.png]]
![[Pasted image 20260421173429.png]]
![[Pasted image 20260428182256.png]]



![[Pasted image 20260428182308.png]]
![[Pasted image 20260428182407.png]]
![[Pasted image 20260428160721.png]]
![[Pasted image 20260428160756.png]]





![[Pasted image 20260428161419.png]]
![[Pasted image 20260428161428.png]]
![[Pasted image 20260428161459.png]]

### 耦合电感元件的能量

![[Pasted image 20260428161535.png]]






## 5.2  动态电路方程


1、  **动态电路：含有储能元件的电路称为动态电路。储能元件又称为动态元件。**

**2、 一阶电路：由于动态元件的电压—电流关系都是导数关系或积分关系，所以描述动态电路输入—输出关系的方程通常为微分方程。如果电路的输入—输出方程是一阶微分方程，则称该电路为一阶电路。如果输入—输出方程是n阶微分方程，则相应的电路称为n阶电路。**


**电路的阶数可以通过电路中独立储能元件的个数判断**

![[Pasted image 20260428162214.png]]






## 5.3  动态电路的初始状态和变量初始值


### 5.3.1  暂态过程

1. **暂态过程：含储能元件电路在发生换路后，电路中的电压、电流通常会从新的值开始变化，经过足够长的时间才会稳定下来。这个过程称为动态电路的暂态过程，工业上也称为过渡过程。暂态过程的时间同稳定状态的时间相比是短暂的，因此又称为瞬态过程。**

![[Pasted image 20260428163205.png]]

**电路产生暂态过程的根本原因是电路中的电场和磁场的能量不能突变**



### 5.3.2  换路定律

![[Pasted image 20260428163227.png]]



![[Pasted image 20260428163308.png]]
![[Pasted image 20260428163324.png]]



### 5.3.3  初始值


![[Pasted image 20260428163540.png|464]]




### 5.3.4  强迫跳变（补充材料）


**换路定律在有些极端情况下会失效。**

![[Pasted image 20260428182802.png]]


**此时我们便需要辨析换路定律适用的条件，以及强迫跳变的情况。**
![[Pasted image 20260428182908.png]]

**换路定律要求以上两个条件。**

**于是我们就可以针对性地构造反面情况。**
**针对条件1：冲激信号**
**针对条件2：电压源和电流源， 受控电压源和受控电流源， 只有电压或只有电流**




![[Pasted image 20260428170430.png]]

![[Pasted image 20260428183113.png]]
![[Pasted image 20260428183156.png]]

**强迫跳变发生的情况：**
**① 换路后电路中存在全部由电容组成的回路或由电容与理想电压源组成的回路。**
**② 换路后电路中存在全部由含电感支路组成的割集或由含电感支路与理想电流源组成的割集。**


**于是我们自然引入了强迫跳变发生时的初始值求取。**


![[Pasted image 20260428184114.png]]
**图没了，凑合看吧。**

![[Pasted image 20260428184147.png]]
![[Pasted image 20260428184207.png]]

![[Pasted image 20260428184223.png]]
![[Pasted image 20260428184232.png]]


**总结：当积分方法不适用（有电压源，电流源）的时候，就用 KCL 和 KVL**

![[Pasted image 20260428184323.png]]
![[Pasted image 20260428184333.png]]
![[Pasted image 20260428184343.png]]


![[Pasted image 20260428184401.png]]
![[Pasted image 20260428184409.png]]






![[Pasted image 20260428184526.png]]

**这本质上和普通情况的换路定律是一样的。**


**做题的时候，如果有冲击函数，老老实实积分。如果没有的话，直接用换路定律。**





## 5.4  一阶动态电路的零输入响应

![[Pasted image 20260430141418.png]]

1. **零输入响应：对一个动态电路，仅由电路的原始状态引起的响应（此时电路的输入为零），称为电路的零输入响应。**


![[Pasted image 20260430142513.png]]
![[Pasted image 20260430142529.png]]

![[Pasted image 20260430142605.png]]

![[Pasted image 20260430143525.png]]
![[Pasted image 20260430143535.png]]

![[Pasted image 20260430143559.png]]



![[Pasted image 20260430145440.png]]
![[Pasted image 20260430145457.png]]




## 5.4  一阶动态电路的零状态响应

![[Pasted image 20260430145520.png]]
![[Pasted image 20260430145852.png]]
![[Pasted image 20260430145913.png|458]]
![[Pasted image 20260430150636.png]]
![[Pasted image 20260430150658.png]]
![[Pasted image 20260430150716.png]]



### 5.5.2  一阶电路在正弦电源激励下的零状态响应

![[Pasted image 20260430151809.png]]



### 5.5.3  一阶电路的阶跃响应

![[Pasted image 20260430152255.png]]















































