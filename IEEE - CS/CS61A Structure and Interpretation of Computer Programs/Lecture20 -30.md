
![[Pasted image 20251001185820.png]]


![[Pasted image 20251001190333.png]]


![[Pasted image 20251001190453.png]]


![[Pasted image 20251001191154.png]]


![[Pasted image 20251001192914.png]]







![[Pasted image 20251001193540.png]]
**二者在编码风格和组成上并没有太大区别。**

**前者不需要显式地声明数据提取器，也不需要考虑如何将所有的属性和方法以一种可以处理的方式输出出来。**






![[Pasted image 20251001202529.png]]
![[Pasted image 20251001202643.png]]






**link = Link(1, Link(2 , Link(3)))** 
**link.rest = link.rest.rest** 
**此时会得到什么结果？**

![[Pasted image 20251003201313.png]]





![[Pasted image 20251003213117.png]]


![[Pasted image 20251003223918.png]]



![[Pasted image 20251003223858.png]]


## Scheme

**scheme中，括号内的第一个符号会被判定为操作符。**
**也就是说，除了quote和quasiquote以外，输入的数据应当保证括号的第一个是操作符**


例
函数 f 接受0个参数，调用函数 f 用  (f)  而不是  f
函数 (print xxx) 返回None， 故 ( (print xxx)  ) 会报错，显示None is not callable




![[Pasted image 20251003224426.png]]

![[Pasted image 20251003224614.png]]





![[Pasted image 20251005230028.png]]

![[Pasted image 20251005230113.png]]






![[Pasted image 20251005225917.png]]




![[Pasted image 20251008214316.png]]
**注意这一段有关于宏的定义：**

**1、宏直接将表达式不求值的带入式子，这也就是为什么宏的参数不需要加quasiquote，但是在方法中书写的时候也需要恰当地加逗号**

**例：
(define-macro (twice expr) (list 'begin expr expr))**
**(define-macro (twice expr) \`(begin ,expr ,expr))**

2、宏先对body求值，得到一个expression，再对expression求值，得到final value






![[Pasted image 20251007193555.png]]

注意宏体现了program与data之间的关系

过程 参数需要加' 宏不需要
宏的内部，每一个list对应一个括号

![[Pasted image 20251007201747.png]]


![[Pasted image 20251007203117.png]]



![[Pasted image 20251007203506.png]]

![[Pasted image 20251007203346.png]]



![[Pasted image 20251007204601.png]]

![[Pasted image 20251007205226.png]]


**注意理解图中的例句：我们不关心数据的值具体是什么（类型），我们可以通过形如 a.parent 的形式访问parent列对应的数据**



![[Pasted image 20251007205917.png]]



![[Pasted image 20251008201810.png]]



![[Pasted image 20251008202352.png]]


![[Pasted image 20251008202330.png]]
![[Pasted image 20251008202540.png]]

![[Pasted image 20251008202647.png]]




![[Pasted image 20251008205811.png]]



**Example：**

**CREATE TABLE low_variance AS**
**SELECT** 
    **fur,**
    **MIN(height) AS min_height,**
    **MAX(height) AS max_height**
**FROM dogs**
**GROUP BY fur**
**HAVING MIN(height) >= 0.7 * AVG(height) AND MAX(height) <= 1.3 * AVG(height);**




- WHERE子句在分组前过滤行，它不能使用聚合函数（如AVG()）来过滤组。
- HAVING子句在分组后过滤组，可以使用聚合函数。
在这个问题中，我们需要检查每个组（按fur分组）中的最小身高和最大身高是否在平均身高的30%范围内。这个条件涉及组的聚合值（AVG(height)），因此必须使用HAVING。



FROM dogs
    ↓
GROUP BY fur           -- 先按毛皮类型分组
    ↓
HAVING 条件            -- 然后过滤掉不符合条件的组
    ↓
SELECT 结果            -- 最后选择要显示的列



![[Pasted image 20251008183358.png]]


![[Pasted image 20251008184109.png]]


![[Pasted image 20251008184448.png]]






## Prolog






![[Pasted image 20251008191151.png]]


![[Pasted image 20251008185316.png]]
![[Pasted image 20251008185335.png]]
![[Pasted image 20251008191306.png]]







