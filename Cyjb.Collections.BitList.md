# BitList 类 #

管理位值的压缩列表，该值表示为布尔值，其中 
``true`` 表示位是打开的 (1)，
``false`` 表示位是关闭的 (0)。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public sealed class BitList : ListBase<bool>, IList<bool>, ICollection<bool>, 
		IEnumerable<bool>, IEnumerable, IList, ICollection

**BitList** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;bool&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Boolean})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;byte&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Byte})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;int&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Int32})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;uint&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{UInt32})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_Int32)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例可拥有指定的初始容量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_Int32,Boolean)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含指定数目的位值，并设定为指定的初始值。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Capacity](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Capacity)
&nbsp; 
获取或设置 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 在不调整大小的情况下能够容纳的元素总数。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Count)
&nbsp; 
获取 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中包含的元素数。
（重写 [ListBase&lt;T&gt;.Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Count)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.IsReadOnly)
&nbsp; 
获取一个值，该值指示 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 是否为只读。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Item)
&nbsp; 
获取或设置指定索引处的元素。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Items)
&nbsp; 
获取 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 周围的 
**IList&lt;T&gt;** 包装。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;bool&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Boolean})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;byte&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Byte})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;int&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{Int32})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(IEnumerable&lt;uint&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_IEnumerable{UInt32})
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_Int32)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例可拥有指定的初始容量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitList(int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor_Int32,Boolean)
&nbsp; 
初始化 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含指定数目的位值，并设定为指定的初始值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Add)
&nbsp; 
将某元素添加到 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange(IEnumerable&lt;bool&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange_IEnumerable{Boolean})
&nbsp; 
将指定集合的元素添加到 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange(IEnumerable&lt;byte&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange_IEnumerable{Byte})
&nbsp; 
将指定集合的元素添加到 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange(IEnumerable&lt;int&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange_IEnumerable{Int32})
&nbsp; 
将指定集合的元素添加到 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange(IEnumerable&lt;uint&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange_IEnumerable{UInt32})
&nbsp; 
将指定集合的元素添加到 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange(int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange_Int32,Boolean)
&nbsp; 
将指定长度的值添加到 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AllFalse](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AllFalse)
&nbsp; 
判断当前列表中的值是否全为 
``false``。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AllTrue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AllTrue)
&nbsp; 
判断当前列表中的值是否全为 
``true``。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[And](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.And)
&nbsp; 
对当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的元素和指定的 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的相应元素执行按位“与”运算。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Clear)
&nbsp; 
从 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除所有元素。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.ClearItems)
&nbsp; 
从 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中移除所有元素。
（重写 [ListBase&lt;T&gt;.ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.ClearItems)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Contains)
&nbsp; 
确定 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 是否包含特定值。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ContentEquals](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.ContentEquals)
&nbsp; 
判断与其它的列表是否内容相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.CopyTo)
&nbsp; 
从特定的 
**Array** 索引处开始，将 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 的元素复制到一个 
**Array** 中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Fill](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Fill)
&nbsp; 
填充指定范围中的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[FillAll](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.FillAll)
&nbsp; 
将所有位填充为指定的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[FillInternal](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.FillInternal)
&nbsp; 
填充指定范围中的元素。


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
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（重写 [ListBase&lt;T&gt;.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.GetEnumerator)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.GetItem)
&nbsp; 
返回指定索引处的元素。
（重写 [ListBase&lt;T&gt;.GetItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.GetItem)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.IndexOf)
&nbsp; 
确定 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中特定项的索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Insert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Insert)
&nbsp; 
在 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中的指定索引处插入项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[InsertItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertItem)
&nbsp; 
将元素插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InsertRange(int, IEnumerable&lt;bool&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange_Int32,IEnumerable{Boolean})
&nbsp; 
将指定集合中的元素插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InsertRange(int, IEnumerable&lt;byte&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange_Int32,IEnumerable{Byte})
&nbsp; 
将指定集合中的元素插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InsertRange(int, IEnumerable&lt;int&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange_Int32,IEnumerable{Int32})
&nbsp; 
将指定集合中的元素插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InsertRange(int, IEnumerable&lt;uint&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange_Int32,IEnumerable{UInt32})
&nbsp; 
将指定集合中的元素插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InsertRange(int, int, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange_Int32,Int32,Boolean)
&nbsp; 
将指定长度的值插入 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LeftShift](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.LeftShift)
&nbsp; 
将当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的所有位值左移
*offset* 位。这里的左移是向着索引增大的方向移动。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Not](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Not)
&nbsp; 
反转当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的所有位值，以便将设置为 
``true`` 的元素更改为 
``false``；将设置为 
``false`` 的元素更改为 
``true``。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Or](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Or)
&nbsp; 
对当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的元素和指定的 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的相应元素执行按位“或”运算。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.Remove)
&nbsp; 
从 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 中移除特定对象的第一个匹配项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RemoveAt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.RemoveAt)
&nbsp; 
移除指定索引处的 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.RemoveItem)
&nbsp; 
移除 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处的元素。
（重写 [ListBase&lt;T&gt;.RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.RemoveItem)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RemoveRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.RemoveRange)
&nbsp; 
从 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中移除一定范围的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RightShift](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.RightShift)
&nbsp; 
将当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的所有位值右移
*offset* 位。这里的右移是向着索引减小的方向移动。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SetItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.SetItem)
&nbsp; 
替换指定索引处的元素。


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
[Xor](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Xor)
&nbsp; 
对当前 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的元素和指定的 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的相应元素执行按位“异或”运算。


## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 
**Array** 索引处开始，将 
[CollectionBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.CollectionBase`1) 的元素复制到一个 
**Array** 中。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.Add)
&nbsp; 
向 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中添加项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.Clear)
&nbsp; 
从 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中移除所有项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.Contains)
&nbsp; 
确定 
**List&lt;T&gt;** 是否包含特定值。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.IndexOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.IndexOf)
&nbsp; 
确定 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中特定项的索引。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Insert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.Insert)
&nbsp; 
在 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中的指定索引处插入项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.Remove)
&nbsp; 
从 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中移除特定对象的第一个匹配项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.RemoveAt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1.S.C.IList.RemoveAt)
&nbsp; 
移除指定索引处的 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 项。
（继承自 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)）

## 请参见 ##

 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
