# KeyedCollectionBase&lt;TKey, TItem&gt; 类 #

提供集合键嵌入在值中的集合的抽象基类。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ObjectModel.KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	[DefaultMember("Item")]
	public abstract class KeyedCollectionBase<TKey, TItem> : CollectionBase<TItem>, 
		ICollection<TItem>, IEnumerable<TItem>, IEnumerable, ICollection

**类型参数**

TKey : 集合中键的类型。

TItem : 集合中的项的类型。

**KeyedCollectionBase&lt;TKey, TItem&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_)
&nbsp; 
初始化使用默认相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey})
&nbsp; 
初始化使用指定相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Boolean)
&nbsp; 
初始化使用指定相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Int32)
&nbsp; 
初始化 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例，该新实例使用指定的相等比较器并在超过指定阈值时创建一个查找字典。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Int32,Boolean)
&nbsp; 
初始化 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例，该新实例使用指定的相等比较器并在超过指定阈值时创建一个查找字典。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_Boolean)
&nbsp; 
初始化使用默认相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Comparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Comparer)
&nbsp; 
获取用于确定集合中的键是否相等的泛型相等比较器。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Count)
&nbsp; 
获取 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中包含的元素数。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Dictionary](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Dictionary)
&nbsp; 
获取 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 的查找字典。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.IsReadOnly)
&nbsp; 
获取一个值，该值指示 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 是否为只读。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Item)
&nbsp; 
获取具有指定键的元素。


![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Items)
&nbsp; 
获取 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 周围的 
**ICollection&lt;T&gt;** 包装。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

## 方法 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_)
&nbsp; 
初始化使用默认相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey})
&nbsp; 
初始化使用指定相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Boolean)
&nbsp; 
初始化使用指定相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Int32)
&nbsp; 
初始化 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例，该新实例使用指定的相等比较器并在超过指定阈值时创建一个查找字典。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(IEqualityComparer&lt;TKey&gt;, int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_IEqualityComparer{TKey},Int32,Boolean)
&nbsp; 
初始化 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例，该新实例使用指定的相等比较器并在超过指定阈值时创建一个查找字典。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[KeyedCollectionBase&lt;TKey, TItem&gt;(bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2..ctor_Boolean)
&nbsp; 
初始化使用默认相等比较器的 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Add)
&nbsp; 
将某元素添加到 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.AddItem)
&nbsp; 
将元素添加到 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ChangeItemKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.ChangeItemKey)
&nbsp; 
更改与查找字典中指定元素相关联的键。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Clear)
&nbsp; 
从 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除所有元素。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.ClearItems)
&nbsp; 
从 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中移除所有元素。
（重写 [CollectionBase&lt;T&gt;.ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.ClearItems)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(TItem)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Contains_TItem)
&nbsp; 
确定 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 是否包含特定值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(TKey)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Contains_TKey)
&nbsp; 
确定某元素的键是否在 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.CopyTo)
&nbsp; 
从特定的 
**Array** 索引处开始，将 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的元素复制到一个 
**Array** 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 
**Object** 在“垃圾回收”回收 
**Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetKeyForItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.GetKeyForItem)
&nbsp; 
在派生类中实现时，将从指定元素提取键。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TItem)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.Remove)
&nbsp; 
从 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除特定对象的第一个匹配项。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TKey)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Remove_TKey)
&nbsp; 
从 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中移除具有指定键的元素。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.RemoveItem)
&nbsp; 
移除 
[KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 的指定元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 
**Object** 的 
**String**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TryGetItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.TryGetItem)
&nbsp; 
获取具有指定的键的元素。


## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 
**Array** 索引处开始，将 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的元素复制到一个 
**Array** 中。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1)）

## 请参见 ##

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
