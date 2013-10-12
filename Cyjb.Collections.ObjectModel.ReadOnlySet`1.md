# ReadOnlySet&lt;T&gt; 类 #

为泛型只读集提供基类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.SetBase](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ObjectModel.ReadOnlySet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)>

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class ReadOnlySet<T> : SetBase<T>, ISet<T>, ICollection<T>, 
		IEnumerable<T>, IEnumerable, ICollection

**类型参数**

T : 集中的元素类型。

**ReadOnlySet&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_)
&nbsp; 
初始化 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;(IEnumerable&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_IEnumerable{T})
&nbsp; 
初始化 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例，该实例是指定迭代器周围的只读包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;(ISet&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_ISet{T})
&nbsp; 
初始化 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例，该实例是指定集周围的只读包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;(T[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_T[])
&nbsp; 
初始化 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例，该实例是指定数组周围的只读包装。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Count)
&nbsp; 
获取 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中包含的元素数。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Empty](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Empty)
&nbsp; 
获取空的只读泛型集。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsReadOnly)
&nbsp; 
获取一个值，该值指示 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 是否为只读。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Items)
&nbsp; 
获取 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 周围的 [ISet&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/dd412081) 包装。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Add)
&nbsp; 
向当前集内添加元素，并返回一个指示是否已成功添加元素的值。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.AddItem)
&nbsp; 
向当前集内添加元素，并返回一个指示是否已成功添加元素的值。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Clear)
&nbsp; 
从 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中移除所有元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.ClearItems)
&nbsp; 
从 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中移除所有元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Contains)
&nbsp; 
确定 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 是否包含特定值。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.ExceptWith)
&nbsp; 
从当前集内移除指定集合中的所有元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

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

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IntersectWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IntersectWith)
&nbsp; 
修改当前集，使该集仅包含指定集合中也存在的元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsProperSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsProperSubsetOf)
&nbsp; 
确定当前集是否为指定集合的真子集。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsProperSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsProperSupersetOf)
&nbsp; 
确定当前集是否为指定集合的真超集。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsSubsetOf)
&nbsp; 
确定当前集是否为指定集合的子集。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.IsSupersetOf)
&nbsp; 
确定当前集是否为指定集合的超集。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Overlaps](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Overlaps)
&nbsp; 
确定当前集是否与指定的集合重叠。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.Remove)
&nbsp; 
从 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中移除特定对象的第一个匹配项。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.RemoveItem)
&nbsp; 
移除 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 的指定元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SetEquals](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.SetEquals)
&nbsp; 
确定当前集与指定的集合中是否包含相同的元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SymmetricExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.SymmetricExceptWith)
&nbsp; 
修改当前集，使该集仅包含当前集或指定集合中存在的元素（但不可包含两者共有的元素）。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UnionWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.UnionWith)
&nbsp; 
修改当前集，使该集包含当前集和指定集合中同时存在的所有元素。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection&lt;T&gt;.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.G.ICollection{T}.Add)
&nbsp; 
将某元素添加到 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 中。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)）

## 请参见 ##

**参考**

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
