# ReadOnlySet&lt;T&gt; 类 #

为泛型只读集合提供基类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.ReadOnlySet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)>

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class ReadOnlySet<T> : ISet<T>, ICollection<T>, IEnumerable<T>, 
		IEnumerable, ICollection

**类型参数**

T : 集合中的元素类型。

**ReadOnlySet&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_)
&nbsp; 
初始化 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlySet&lt;T&gt;(IEnumerable&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor_IEnumerable{T})
&nbsp; 
将 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例初始化为指定集合的包装。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Count)
&nbsp; 
获取 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 中包含的元素数。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Empty](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Empty)
&nbsp; 
获取空的只读泛型集合。


![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Items)
&nbsp; 
获取被 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 包装的内部 [ISet&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/dd412081)。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Contains)
&nbsp; 
确定 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 是否包含特定值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。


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
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。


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
[IsProperSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.IsProperSubsetOf)
&nbsp; 
确定当前集合是否为指定集合的真子集合。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsProperSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.IsProperSupersetOf)
&nbsp; 
确定当前集合是否为指定集合的真超集合。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSubsetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.IsSubsetOf)
&nbsp; 
确定当前集合是否为指定集合的子集合。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsSupersetOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.IsSupersetOf)
&nbsp; 
确定当前集合是否为指定集合的超集合。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Overlaps](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.Overlaps)
&nbsp; 
确定当前集合是否与指定的集合重叠。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SetEquals](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.SetEquals)
&nbsp; 
确定当前集合与指定的集合中是否包含相同的元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection&lt;T&gt;.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ICollection{T}.Add)
&nbsp; 
将指定对象添加到 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 中。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection&lt;T&gt;.Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ICollection{T}.Clear)
&nbsp; 
从 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 中移除所有元素。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection&lt;T&gt;.Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ICollection{T}.Remove)
&nbsp; 
从 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 中移除特定对象的第一个匹配项。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISet&lt;T&gt;.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ISet{T}.Add)
&nbsp; 
向当前集合内添加元素，并返回一个指示是否已成功添加元素的值。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISet&lt;T&gt;.ExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ISet{T}.ExceptWith)
&nbsp; 
从当前集合内移除指定集合中的所有元素。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISet&lt;T&gt;.IntersectWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ISet{T}.IntersectWith)
&nbsp; 
修改当前集合，使该集合仅包含指定集合中也存在的元素。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISet&lt;T&gt;.SymmetricExceptWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ISet{T}.SymmetricExceptWith)
&nbsp; 
修改当前集合，使该集合仅包含当前集合或指定集合中存在的元素（但不可包含两者共有的元素）。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ISet&lt;T&gt;.UnionWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.G.ISet{T}.UnionWith)
&nbsp; 
修改当前集合，使该集合包含当前集合和指定集合中同时存在的所有元素。此实现总是引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。


## 请参见 ##

**参考**

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
