# ListEqualityComparer&lt;T&gt; 类 #

表示根据内容比较 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6) 集合的比较器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Collections.Generic.EqualityComparer](http://msdn2.microsoft.com/zh-CN/library/ms132123)<[IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1)>>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ListEqualityComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1)>

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class ListEqualityComparer<T> : EqualityComparer<IList<T>>, 
		IEqualityComparer, IEqualityComparer<IList<T>>

**类型参数**

T : 要比较的列表元素的类型。

**ListEqualityComparer&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ListEqualityComparer&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1..ctor_)
&nbsp; 
初始化 [ListEqualityComparer&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ListEqualityComparer&lt;T&gt;(IEqualityComparer&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1..ctor_IEqualityComparer{T})
&nbsp; 
使用指定的元素比较器初始化 [ListEqualityComparer&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Default](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1.Default)
&nbsp; 
获取默认的相等比较器。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(IList&lt;T&gt;, IList&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1.Equals_IList{T},IList{T})
&nbsp; 
确定指定的对象是否相等。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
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
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode(IList&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1.GetHashCode_IList{T})
&nbsp; 
返回指定对象的哈希代码。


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
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEqualityComparer.Equals](http://msdn2.microsoft.com/zh-CN/library/bb358649)
&nbsp; 
确定指定的对象是否相等。
（继承自 [EqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132123)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEqualityComparer.GetHashCode](http://msdn2.microsoft.com/zh-CN/library/bb355722)
&nbsp; 
返回指定对象的哈希代码。
（继承自 [EqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132123)）

## 请参见 ##

**参考**

 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
