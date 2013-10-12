# ReadOnlyCollection&lt;T&gt; 类 #

为泛型只读集合提供基类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.CollectionBase](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1)>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ObjectModel.ReadOnlyCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1)>

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class ReadOnlyCollection<T> : CollectionBase<T>, ICollection<T>, 
		IEnumerable<T>, IEnumerable, ICollection

**类型参数**

T : 集合中的元素类型。

**ReadOnlyCollection&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ReadOnlyCollection&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1..ctor_)
&nbsp; 
初始化 [ReadOnlyCollection&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyCollection&lt;T&gt;(ICollection&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1..ctor_ICollection{T})
&nbsp; 
将 [ReadOnlyCollection&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1) 类的新实例初始化为指定集合的包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyCollection&lt;T&gt;(IEnumerable&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1..ctor_IEnumerable{T})
&nbsp; 
将 [ReadOnlyCollection&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1) 类的新实例初始化为指定迭代器中数据的包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyCollection&lt;T&gt;(T[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1..ctor_T[])
&nbsp; 
将 [ReadOnlyCollection&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1) 类的新实例初始化为指定数组的包装。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Count)
&nbsp; 
获取 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中包含的元素数。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Empty](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1.Empty)
&nbsp; 
获取空的只读泛型集合。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.IsReadOnly)
&nbsp; 
获取一个值，该值指示 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 是否为只读。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Items)
&nbsp; 
获取 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 周围的 [ICollection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/92t2ye13) 包装。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Add)
&nbsp; 
将某元素添加到 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.AddItem)
&nbsp; 
将元素添加到 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Clear)
&nbsp; 
从 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除所有元素。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.ClearItems)
&nbsp; 
从 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除所有元素。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Contains)
&nbsp; 
确定 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 是否包含特定值。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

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
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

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
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Remove)
&nbsp; 
从 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除特定对象的第一个匹配项。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.RemoveItem)
&nbsp; 
移除 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的指定元素。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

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
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

## 请参见 ##

**参考**

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
