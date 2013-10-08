# CharSet 类 #

表示特定于字符的集合，可以按字母顺序遍历集合。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet)

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public sealed class CharSet : SetBase<Char>, ISet<Char>, ICollection<Char>, 
		IEnumerable<Char>, IEnumerable, ICollection, ISerializable

**CharSet** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_)
&nbsp; 
初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char})
&nbsp; 
初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char},Boolean)
&nbsp; 
使用指定的是否区分大小写初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;, bool, CultureInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char},Boolean,CultureInfo)
&nbsp; 
使用指定的是否区分大小写和区域信息初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_Boolean)
&nbsp; 
使用指定的是否区分大小写初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(bool, CultureInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_Boolean,CultureInfo)
&nbsp; 
使用指定的是否区分大小写和区域信息初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.Count)
&nbsp; 
获取 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 中包含的元素数。
（重写 [SetBase&lt;T&gt;.Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Count)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Culture](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.Culture)
&nbsp; 
获取不区分大小写时使用的区域信息。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IgnoreCase](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IgnoreCase)
&nbsp; 
获取是否使用不区分大小写的比较。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsReadOnly)
&nbsp; 
获取一个值，该值指示 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 是否为只读。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Items)
&nbsp; 
获取 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 周围的 
**ISet&lt;T&gt;** 包装。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_)
&nbsp; 
初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char})
&nbsp; 
初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char},Boolean)
&nbsp; 
使用指定的是否区分大小写初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(IEnumerable&lt;Char&gt;, bool, CultureInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_IEnumerable{Char},Boolean,CultureInfo)
&nbsp; 
使用指定的是否区分大小写和区域信息初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_Boolean)
&nbsp; 
使用指定的是否区分大小写初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CharSet(bool, CultureInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor_Boolean,CultureInfo)
&nbsp; 
使用指定的是否区分大小写和区域信息初始化 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Add)
&nbsp; 
向当前集内添加元素，并返回一个指示是否已成功添加元素的值。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.AddItem)
&nbsp; 
向当前集内添加元素，并返回一个指示是否已成功添加元素的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Clear)
&nbsp; 
从 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中移除所有元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.ClearItems)
&nbsp; 
从 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 中移除所有元素。
（重写 [SetBase&lt;T&gt;.ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.ClearItems)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.Contains)
&nbsp; 
确定 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 是否包含特定值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.CopyTo)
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
[ExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.ExceptWith)
&nbsp; 
从当前集内移除指定集合中的所有元素。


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
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（重写 [SetBase&lt;T&gt;.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.GetEnumerator)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IntersectWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IntersectWith)
&nbsp; 
修改当前集，使该集仅包含指定集合中也存在的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsProperSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IsProperSubsetOf)
&nbsp; 
确定当前集是否为指定集合的真（严格）子集。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsProperSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IsProperSupersetOf)
&nbsp; 
确定当前集是否为指定集合的真（严格）超集。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IsSubsetOf)
&nbsp; 
确定当前集是否为指定集合的子集。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.IsSupersetOf)
&nbsp; 
确定当前集是否为指定集合的超集。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Overlaps](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.Overlaps)
&nbsp; 
确定当前集是否与指定的集合重叠。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Remove)
&nbsp; 
从 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中移除特定对象的第一个匹配项。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.RemoveItem)
&nbsp; 
移除 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 的指定元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SetEquals](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.SetEquals)
&nbsp; 
确定当前集与指定的集合中是否包含相同的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SymmetricExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.SymmetricExceptWith)
&nbsp; 
修改当前集，使该集仅包含当前集或指定集合中存在的元素（但不可包含两者共有的元素）。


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
[TrimExcess](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.TrimExcess)
&nbsp; 
将 
[CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 对象的容量设置为它所包含的元素的实际个数，向上舍入为接近的特定于实现的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UnionWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.UnionWith)
&nbsp; 
修改当前集，使该集包含当前集和指定集合中同时存在的所有元素。


## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection&lt;T&gt;.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.G.ICollection{T}.Add)
&nbsp; 
将某元素添加到 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 
**Array** 索引处开始，将 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 的元素复制到一个 
**Array** 中。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISerializable.GetObjectData](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet.S.R.S.ISerializable.GetObjectData)
&nbsp; 
使用将目标对象序列化所需的数据填充 
**SerializationInfo**。


## 备注 ##

该类采用位示图判断字符是否存在。

## 请参见 ##

 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
