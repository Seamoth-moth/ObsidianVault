

## Memory

![[Pasted image 20251013205451.png]]



## NakedLists & SLLists

![[Pasted image 20251013212633.png]]

![[Pasted image 20251013214550.png]]





## Double Linked Lists


![[Pasted image 20251013215400.png]]



![[Pasted image 20251013215516.png]]


![[Pasted image 20251013215700.png]]








![[Pasted image 20251013222806.png]]


![[Pasted image 20251013222947.png]]


![[Pasted image 20251013223200.png]]






## Array Lists



![[Pasted image 20251014132901.png]]


![[Pasted image 20251014133226.png]]


![[Pasted image 20251014133144.png]]




![[Pasted image 20251014133440.png]]


![[Pasted image 20251014133520.png]]




## Inheritence and implement

![[Pasted image 20251014134220.png]]

![[Pasted image 20251014134126.png]]

## use interfaces and implements



![[Pasted image 20251014134910.png]]


![[Pasted image 20251014135104.png]]


![[Pasted image 20251014140105.png]]


![[Pasted image 20251014140441.png]]

**换而言之，只有被override的方法才会触发这种机制。**
**如果overload了一个方法，即便参数和对象类型似乎都符合，也不会触发。**




### 换一种理解方式如下：

![[Pasted image 20251014142737.png]]
### 编译阶段

 编译器看到 `a` 的声明类型是 `Animal`
 在 `Animal` 类型中查找 `praise` 方法
 找到的唯一方法是 `praise(Animal a)`
 编译器检查参数 `d` (类型 `Dog`) 是否可以传递给 `praise(Animal a)` → 可以（向上转型）
 **编译通过，绑定到 `Animal.praise(Animal)`**

### 运行阶段

JVM 看到要调用 `praise(Animal)` 方法
检查 `a` 的实际类型是 `Dog`
 在 `Dog` 类中查找是否**重写(override) 了 `praise(Animal)` 方法
`Dog` 类没有重写，只有重载的 `praise(Dog)` → 这是不同的方法签名
调用接口的默认实现**


![[Pasted image 20251014143821.png]]



![[Pasted image 20251014144040.png]]






## Extends

![[Pasted image 20251015133856.png]]



![[Pasted image 20251015161206.png]]




![[Pasted image 20251015185812.png]]

![[Pasted image 20251015190209.png]]


![[Pasted image 20251015190557.png]]


![[Pasted image 20251015190901.png]]


![[Pasted image 20251015191002.png]]



![[Pasted image 20251015191048.png]]






## Higher Order functions

![[Pasted image 20251015191623.png]]

![[Pasted image 20251015191640.png]]


![[Pasted image 20251015191707.png]]

