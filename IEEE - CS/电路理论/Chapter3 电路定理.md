
![[Pasted image 20260510145236.png|532]]

![[Pasted image 20260510145300.png]]
![[Pasted image 20260510145310.png]]
![[Pasted image 20260510145317.png]]


## 3.1  齐次性定理和叠加定理


### 3.1.1 叠加定理

**线性 <=> 可加性 + 齐次性**

![[Pasted image 20260331161133.png]]
![[Pasted image 20260331162055.png]]
![[Pasted image 20260331162445.png]]



![[Pasted image 20260331163521.png]]
![[Pasted image 20260331163538.png]]



### 3.1.2 齐次性定理

![[Pasted image 20260331164610.png]]

![[Pasted image 20260331164703.png]]




## 3.2.1  置换定理


![[Pasted image 20260331165830.png]]
![[Pasted image 20260331170612.png]]
![[Pasted image 20260331170737.png]]
![[Pasted image 20260331171010.png]]
![[Pasted image 20260331171042.png]]

**（置换是一个瞬时状态的转换）**
![[Pasted image 20260331171141.png]]






## 3.3  戴维宁定理


![[Pasted image 20260331171336.png]]

**注意这里 Uoc 不是 NL 的开路电压，而是 N 的 开路电压。**
**（我们就可以借助 一个电源 和 一个电阻 串联产生的组合电路为例子来理解这个定理）**

![[Pasted image 20260331172008.png]]
![[Pasted image 20260331172017.png]]
![[Pasted image 20260331172027.png]]



![[Pasted image 20260331172159.png|603]]
![[Pasted image 20260331172318.png]]
![[Pasted image 20260331172616.png]]
![[Pasted image 20260331172714.png]]


![[Pasted image 20260402144451.png]]
![[Pasted image 20260402145919.png]]

**需要多加练习**



## 3.4 诺顿定理


![[Pasted image 20260402145953.png]]
![[Pasted image 20260402151022.png]]
![[Pasted image 20260402151032.png]]
![[Pasted image 20260402151043.png]]






## **3.5  互易定理**


![[Pasted image 20260402151315.png]]


由特勒根定理证明。

![[Pasted image 20260402151834.png]]



![[Pasted image 20260402153248.png]]

![[Pasted image 20260411160546.png]]

![[Pasted image 20260411160935.png]]

![[Pasted image 20260411162425.png]]


**互易定理不适用回转器。所以说，互易性与无源性是没有关联关系的，即不相干的。**
**含有受控电源的电路一般是非互易电路。但在特定的条件下，个别含受控电源的电路也可能是互易电路**


![[Pasted image 20260411162835.png]]
![[Pasted image 20260411162855.png]]
![[Pasted image 20260411162903.png]]
![[Pasted image 20260411163713.png]]





![[Pasted image 20260411163737.png]]

**本质特勒根**





## 3.8  最大功率传输定理（补充内容）


![[Pasted image 20260414160824.png]]

![[Pasted image 20260414160851.png]]

![[Pasted image 20260414160905.png]]



## 3.9  受控源电路分析（补充内容）

![[Pasted image 20260414161027.png]]



## 2.8  端口特性分析



### 2.8.1 一端口特性分析


**会计算即可。方法很多**


![[Pasted image 20260414161436.png]]



### 2.8.2 二端口特性分析



![[Pasted image 20260414161608.png]]


![[Pasted image 20260414161645.png]]
![[Pasted image 20260414161709.png]]
![[Pasted image 20260414161802.png]]



### 2.8.3  不含独立电源端口特性


#### 2.8.3.1  开路电阻参数

![[Pasted image 20260414161839.png]]
![[Pasted image 20260414161922.png]]


##### 理解这里的驱动点电阻和转移电阻：

![[Pasted image 20260414162719.png]]






![[Pasted image 20260414162214.png]]



![[Pasted image 20260414162326.png]]

**r参数的求法**

**结构已知 ： 列方程，外加电压源直接分析**
**结构未知：实验室测量**



![[Pasted image 20260414162823.png]]
![[Pasted image 20260414162842.png]]
![[Pasted image 20260414163008.png]]

**对称性是基于互易定理展开的。**

**对称双口网络只有两个独立参数**

**对称性是指两个端口电气特性上对称。**
**电路结构左右对称的一般为对称二端口。**
**结构不对称的，其电气特性也可能是对称的。**


#### 2.8.3.2  短路电导参数


![[Pasted image 20260414163140.png]]
![[Pasted image 20260414163212.png]]
![[Pasted image 20260414163320.png]]

![[Pasted image 20260414163354.png]]
![[Pasted image 20260414163415.png]]
![[Pasted image 20260414163431.png]]
![[Pasted image 20260414163543.png]]


![[Pasted image 20260414163559.png]]

**条件时矩阵是非奇异的**
**对称性是比互异性更强的条件。互易只要求一边不接激励之后，两边响应和激励的比值是一样，对称要求互换电路之后完全没有影响。**



#### 2.8.3.3  第一种混合参数


![[Pasted image 20260414163709.png]]
![[Pasted image 20260414164239.png]]

![[Pasted image 20260414164249.png]]
![[Pasted image 20260414164330.png]]

![[Pasted image 20260414164450.png]]



#### 2.8.3.4  第二种混合参数

![[Pasted image 20260422202349.png]]

![[Pasted image 20260422202428.png]]
![[Pasted image 20260422202457.png]]
![[Pasted image 20260414165712.png]]

![[Pasted image 20260414165722.png]]





#### 2.8.3.5  第一种传输参数

![[Pasted image 20260414165946.png]]
![[Pasted image 20260414170006.png]]

**注意这里 i 是负的**

![[Pasted image 20260414170256.png]]


![[Pasted image 20260414170305.png]]

![[Pasted image 20260414170342.png]]


![[Pasted image 20260414170500.png]]



#### 2.8.3.6  第二种传输参数


![[Pasted image 20260414170528.png]]
![[Pasted image 20260422204454.png]]

![[Pasted image 20260422204506.png]]

![[Pasted image 20260422204518.png]]




**类似的定理省略。**



#### 2.8.3.7  各参数间的关系


**通解：化简到本源方程，然后依据需求求逆矩阵**

![[Pasted image 20260414171003.png]]

![[Pasted image 20260414171336.png]]



### 2.8.4  不含独立电源连接方式


#### 2.8.4.1  串联连接


![[Pasted image 20260414172828.png]]
![[Pasted image 20260414172819.png]]

**特别要注意有效性！！**

![[Pasted image 20260414172809.png]]



#### 2.8.4.2  并联连接



![[Pasted image 20260414174016.png]]
![[Pasted image 20260414174048.png]]

![[Pasted image 20260414174105.png]]
**图片实际上存在问题，N1，N2的右端是不应该用导线将 N1，N2 自己的两个端口连接在一起的。**


#### 2.8.4.3  串-并联连接


![[Pasted image 20260416140506.png]]

![[Pasted image 20260416140516.png]]

![[Pasted image 20260416140948.png]]



#### 2.8.4.5  级联连接


![[Pasted image 20260416140622.png]]
![[Pasted image 20260416140740.png]]



**注意：级联不需要有效性测试！**
(级联不破坏端口特性)


![[Pasted image 20260416141619.png]]


#### 2.8.4.6  端接连接


![[Pasted image 20260416142133.png]]
![[Pasted image 20260416142144.png]]












### 2.8.5   含独立电源端口特性




![[Pasted image 20260416145300.png]]
![[Pasted image 20260416145316.png]]

![[Pasted image 20260416150100.png]]


**其余情况是类似的。**
**唯一需要注意的是 A 与 A冒**

![[Pasted image 20260416150136.png]]

**没有明显物理意义，因此带入方程求出数值解。**


![[Pasted image 20260416150231.png]]
![[Pasted image 20260416150257.png]]













