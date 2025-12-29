
## Letcure 1 Fuctions


![[Pasted image 20251218160635.png]]

![[Pasted image 20251218160721.png]]

![[Pasted image 20251218161536.png]]



## Lecture 2 Strings and Streams

![[Pasted image 20251218161801.png]]

![[Pasted image 20251218162144.png]]

**You can get substrings by using the .substr member function. If you give two parameters, the first is a start index, and the second is a length, not an end index.**

![[Pasted image 20251218162449.png]]



## Lecture 3 - 5 Collections

### Parameter Passing & Vector

![[Pasted image 20251218162626.png]]
![[Pasted image 20251218162754.png]]
![[Pasted image 20251218162852.png]]

**以引用传递，节省复制一次的开销。**

![[Pasted image 20251218163302.png]]
![[Pasted image 20251218163457.png]]

**标准C++中是没有 v.subList() 这种用法的，务必注意。**
![[Pasted image 20251218163457.png]]

**这也是为什么我们想要修改 Vector 中的元素时需要按照引用传递的原因。**


![[Pasted image 20251218162924.png]]

![[Pasted image 20251218163819.png]]



### Stack， Queue， Set

![[Pasted image 20251218164229.png]]

![[Pasted image 20251218164437.png]]

![[Pasted image 20251218164914.png]]

**可以用 Trie 来实现，但并不一定通过 trie 实现，比如哈希表。**

![[Pasted image 20251218165456.png]]

**自动初始化，很好的性质。**
**更安全的方法是使用 find(item) 返回一个迭代器，迭代器位置指向元素的位置。如果元素不存在，则指向 map.end()**


![[Pasted image 20251218213520.png]]


















