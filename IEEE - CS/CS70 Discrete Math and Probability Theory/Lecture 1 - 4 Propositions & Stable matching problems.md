
## Propositions

proposition -命题

命题一定是可以判断真伪的。

常见的操作符：
conjunction - 合取，
disjunction - 析取，
not - 取反，
implication -   → 

对于判断一个命题的真值 / 是否可满足，我们可以画真值表

常见的运算规律：

| 规律名称       | 逻辑等价式                                                                |
| ---------- | -------------------------------------------------------------------- |
| **双重否定律**  | ¬¬P ≡ P                                                              |
| **幂等律**    | P ∨ P ≡ P  <br>P ∧ P ≡ P                                             |
| **交换律**    | P ∨ Q ≡ Q ∨ P  <br>P ∧ Q ≡ Q ∧ P                                     |
| **结合律**    | (P ∨ Q) ∨ R ≡ P ∨ (Q ∨ R)  <br>(P ∧ Q) ∧ R ≡ P ∧ (Q ∧ R)             |
| **分配律**    | P ∨ (Q ∧ R) ≡ (P ∨ Q) ∧ (P ∨ R)  <br>P ∧ (Q ∨ R) ≡ (P ∧ Q) ∨ (P ∧ R) |
| **德摩根定律**  | ¬(P ∧ Q) ≡ ¬P ∨ ¬Q  <br>¬(P ∨ Q) ≡ ¬P ∧ ¬Q                           |
| **吸收律**    | P ∨ (P ∧ Q) ≡ P  <br>P ∧ (P ∨ Q) ≡ P                                 |
| **同一律**    | P ∨ F ≡ P  <br>P ∧ T ≡ P                                             |
| **支配律**    | P ∨ T ≡ T  <br>P ∧ F ≡ F                                             |
| **排中律**    | P ∨ ¬P ≡ T                                                           |
| **矛盾律**    | P ∧ ¬P ≡ F                                                           |
| **蕴含等价式**  | P → Q ≡ ¬P ∨ Q                                                       |
| **逆否等价式**  | P → Q ≡ ¬Q → ¬P                                                      |
| **双条件等价式** | P ↔ Q ≡ (P → Q) ∧ (Q → P)                                            |

![[Pasted image 20251103213831.png]]

![[Pasted image 20251103214518.png]]


逆命题 vs 否命题

predicate - 谓词 / 断言

**谓词包含变量，本身没有真假。在变量取一个特定的值的时候，谓词会返回一个布尔值。**

`P(x)`：`x` 是变量。`P(x)` 本身没有真假。

例如：`P(x): x > 3`

当 `x = 5` 时，`P(5)` 变成命题 “5 > 3”，这是一个**真**命题。  
当 `x = 1` 时，`P(1)` 变成命题 “1 > 3”，这是一个**假**命题。


![[Pasted image 20251103215028.png]]


quantifiers - 量词

与谓词搭配一同使用




## Proof

假定条件为真，推目标命题

或者假定目标命题为假，推条件为假

或者假定目标条件为假，原条件为真，可以推出来一个命题和这个命题的否命题，从而（not 目标条件）必定为假，目标条件为真。
（反证法）

P 推出 Q
inverse - 否命题                  -P 推出 -Q
converse - 逆命题               Q 推出 P
contrapositive - 逆否命题   -Q 推出 -P

![[Pasted image 20251103221938.png]]

![[Pasted image 20251103222634.png]]


![[Pasted image 20251103222828.png]]


## Induction

induction - 数学归纳法

![[Pasted image 20251104084843.png]]

![[Pasted image 20251104092004.png]]

![[Pasted image 20251104092917.png]]

![[Pasted image 20251104093809.png]]

![[Pasted image 20251104144850.png]]




## Stable Matching Problems

SMA - stable matching algorithm

定义：
![[Pasted image 20251104153752.png]]

![[Pasted image 20251104194535.png]]


**先固定一方作为参照，不妨设为A方，另一方设为B方。**
**B方主动出击，A方被动接受**
**英文中成为 B - propose-and-reject**

**把B按照B最理想的次序分给A。A选择自己的最优解，然后将排除的B按照B的次理想顺序分给A。如此循环****

**这样的操作可以保证：不存在Ax和Bx相互更理想，但是却没有分配在一起的情况。**

**不变量：在B确认自己的A时，一定已经遍历了所有列表中靠前的A而被拒绝。因此比目前靠前的A看不上自己，比目前A靠后的自己看不上。**

**当固定A时，得到的结果一定是每个A得到了自己最好的B**

![[Pasted image 20251104195412.png]]

![[Pasted image 20251104195855.png]]

![[Pasted image 20251104195823.png]]

![[Pasted image 20251104200147.png]]

![[Pasted image 20251104200544.png]]

**以上方法对于A是最优的么？对于B是最优的么？**

**注意x-optimal的定义：对于任意match**

**答案是：对B最优，对A最差！**
**(对主动出击的一方最优，对被动选择的一方最差)**


**证明：假设存在一个匹配方法S使得在S中，B<sub>0</sub>分配到了A<sub>1</sub>， 但是算法中B<sub>0</sub>分配到了A<sub>0</sub>，且A<sub>1</sub>优于A<sub>0</sub>。**

**在算法执行的过程中，考虑所有这种被自己的潜在的更优对象A拒绝的B，其中必有一个最先被拒绝。**
**我们选取这个最先被拒绝的B<sub>0</sub>进行考察。**

**注意过程当中的不变量：B0是第一个被潜在的更优对象拒绝的，即在B被拒绝之前，所有的B能够分配到的A都小于或等于其对应的最优对象A。**

**算法中B<sub>0</sub>没有匹配到A<sub>1</sub>，而A<sub>1</sub>优于A<sub>0</sub>，说明算法执行过程之中，A<sub>1</sub>拒绝了B<sub>0</sub>，有一个B<sub>1</sub>在A<sub>1</sub>心中优于B<sub>0</sub>**
**注意这个B<sub>1</sub>未必是A<sub>1</sub>最终的选择，因此假设算法中A<sub>1</sub>最终选择了B<sub>2</sub>，而对应的B<sub>2</sub>在分配方法S中匹配给了A<sub>2</sub>**

**关键：因为B<sub>2</sub>是第一个被拒绝的，所以B<sub>2</sub>在这之前所分配到的A一定都大于或等于B<sub>2</sub>最终的A**

**注意此时的状况：**
**算法中： A0 -- B0  A1 -- (有B1时拒绝B0，后拒绝B1) B2**
**S中： B0 -- A1    B2 --- 某个A**

**无论这个”某个A“是什么，由于B<sub>0</sub>被拒第一人的假设，这个某个A一定不会优于A1**
**在B2看来，A1 > 某个A； 在A1看来， B2 > B1 > B0 出现rougu case 矛盾**

**应用以上结论，我们可以进一步证明这种划分对于A是最劣的**

**假设存在更劣的B’和A匹配，称这个匹配为S。算法中A和B匹配，由已知条件，B的最优匹配是A，故在S中，B倾向于A，A倾向于B， rogue case 矛盾**





![[Pasted image 20251104200924.png]]

![[Pasted image 20251104212252.png]]

![[Pasted image 20251104212226.png]]



### **对于有的entity选择单身的情况：**

详见discussion3
[hw02-sol.pdf](file:///C:/Seamoth_Study/CS70%20Discrete%20math%20and%20probability%20theory/UCB-CS70/hws/hw02-sol.pdf)

![[Pasted image 20251104221553.png]]

![[Pasted image 20251104221603.png]]

**通过如此构造确保如果一个元素跟Robot选择配对，那么我们应当确保这个robot一定是它自己对应的robot。**

![[Pasted image 20251104215648.png]]

![[Pasted image 20251104215732.png]]

![[Pasted image 20251104215946.png]]


![[Pasted image 20251104221540.png]]






























