# ListStack&lt;T&gt; 类 #

表示同一任意类型的实例的大小可变的后进先出 (LIFO) 集合。该集合还允许使用索引访问堆栈中的元素。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Collections.Generic.Stack](http://msdn2.microsoft.com/zh-CN/library/3278tedw)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1)>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ListStack](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1)>

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[DefaultMember("Item")]
	public sealed class ListStack<T> : Stack<T>, IEnumerable<T>, IEnumerable, 
		ICollection

**类型参数**

T : 指定堆栈中的元素的类型。

**ListStack&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ListStack&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1..ctor_)
&nbsp; 
初始化 [ListStack&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1) 类的新实例，该实例为空并且具有默认初始容量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ListStack&lt;T&gt;(IEnumerable&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1..ctor_IEnumerable{T})
&nbsp; 
初始化 [ListStack&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1) 类的新实例，该实例包含从指定集合复制的元素并且具有足够的容量来容纳所复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ListStack&lt;T&gt;(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1..ctor_Int32)
&nbsp; 
初始化 [ListStack&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1) 类的新实例，该实例为空并且具有指定的初始容量或默认初始容量（这两个容量中的较大者）。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](http://msdn2.microsoft.com/zh-CN/library/th379yyz)
&nbsp; 
获取 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 中包含的元素数。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1.Item)
&nbsp; 
获取指定索引处的元素。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](http://msdn2.microsoft.com/zh-CN/library/kf30c40e)
&nbsp; 
从 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 中移除所有对象。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](http://msdn2.microsoft.com/zh-CN/library/xeaek790)
&nbsp; 
确定某元素是否在 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 中。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](http://msdn2.microsoft.com/zh-CN/library/b37c7fds)
&nbsp; 
从指定数组索引开始将 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 复制到现有一维 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/yfw8w9at)
&nbsp; 
返回 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 的一个枚举数。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Peek](http://msdn2.microsoft.com/zh-CN/library/1w32446f)
&nbsp; 
返回位于 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 顶部的对象但不将其移除。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Pop](http://msdn2.microsoft.com/zh-CN/library/9say334k)
&nbsp; 
移除并返回位于 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 顶部的对象。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Push](http://msdn2.microsoft.com/zh-CN/library/6335ax0f)
&nbsp; 
将对象插入 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 的顶部。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToArray](http://msdn2.microsoft.com/zh-CN/library/415129w1)
&nbsp; 
将 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 复制到新数组中。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TrimExcess](http://msdn2.microsoft.com/zh-CN/library/ms132388)
&nbsp; 
如果元素数小于当前容量的 90%，将容量设置为 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw) 中的实际元素数。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable&lt;T&gt;.GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/cc672423)
&nbsp; 
返回一个循环访问集合的枚举数。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](http://msdn2.microsoft.com/zh-CN/library/bb355702)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ICollection](http://msdn2.microsoft.com/zh-CN/library/b1ht6113) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/bb154821)
&nbsp; 
返回一个循环访问集合的枚举数。
（继承自 [Stack&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/3278tedw)）

## 请参见 ##

**参考**

 - [Stack&lt;T&gt; 类](http://msdn2.microsoft.com/zh-CN/library/3278tedw)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
