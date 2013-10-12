# ReadOnlyDictionary&lt;TKey, TValue&gt; 类 #

为泛型只读字典提供基类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.DictionaryBase](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2)>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.ObjectModel.ReadOnlyDictionary](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2)>

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class ReadOnlyDictionary<TKey, TValue> : DictionaryBase<TKey, TValue>, 
		IDictionary<TKey, TValue>, ICollection<KeyValuePair<TKey, TValue>>, 
		IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable, IDictionary, ICollection

**类型参数**

TKey : 字典的键的类型。

TValue : 字典的值的类型。

**ReadOnlyDictionary&lt;TKey, TValue&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ReadOnlyDictionary&lt;TKey, TValue&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2..ctor_)
&nbsp; 
初始化 [ReadOnlyDictionary&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyDictionary&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2..ctor_IDictionary{TKey,TValue})
&nbsp; 
将 [ReadOnlyDictionary&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2) 类的新实例初始化为指定字典的包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyDictionary&lt;TKey, TValue&gt;(IEnumerable&lt;KeyValuePair&lt;TKey, TValue&gt;&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2..ctor_IEnumerable{KeyValuePair{TKey,TValue}})
&nbsp; 
将 [ReadOnlyDictionary&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2) 类的新实例初始化为指定迭代器中数据的包装。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadOnlyDictionary&lt;TKey, TValue&gt;(KeyValuePair&lt;TKey, TValue&gt;[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2..ctor_KeyValuePair{TKey,TValue}[])
&nbsp; 
将 [ReadOnlyDictionary&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2) 类的新实例初始化为指定数组的包装。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Count)
&nbsp; 
获取 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中包含的元素数。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Empty](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2.Empty)
&nbsp; 
获取空的只读泛型字典。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsReadOnly](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.IsReadOnly)
&nbsp; 
获取一个值，该值指示 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是否为只读。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Item)
&nbsp; 
获取或设置具有指定键的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Items)
&nbsp; 
获取 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 周围的 [IDictionary&lt;TKey, TValue&gt;](http://msdn2.microsoft.com/zh-CN/library/s4ys34ea) 包装。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Keys](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Keys)
&nbsp; 
获取包含 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的键的[ICollection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/92t2ye13)。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Values](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Values)
&nbsp; 
获取包含 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中的值的 [ICollection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/92t2ye13)。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add(KeyValuePair&lt;TKey, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Add)
&nbsp; 
将某项添加到 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add(TKey, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Add)
&nbsp; 
向 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中添加一个带有所提供的键和值的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.AddItem)
&nbsp; 
在 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中添加一个带有所提供的键和值的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Clear)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除所有项。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.ClearItems)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除所有元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Contains)
&nbsp; 
确定 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是否包含特定值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ContainsKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.ContainsKey)
&nbsp; 
确定 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是否包含具有指定键的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ContainsValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.ContainsValue)
&nbsp; 
确定 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是否包含特定值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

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
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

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
[Remove(KeyValuePair&lt;TKey, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Remove)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除特定对象的第一个匹配项。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TKey)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Remove)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除所指定的键的值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.RemoveItem)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除所指定的键的值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SetItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.SetItem)
&nbsp; 
替换指定键对应的值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[TryGetValue(TKey, bool, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.TryGetValue)
&nbsp; 
获取与指定的键相关联的值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TryGetValue(TKey, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.TryGetValue)
&nbsp; 
获取与指定的键相关联的值。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.ICollection.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IDictionary.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IDictionary.Add)
&nbsp; 
在 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象中添加一个带有所提供的键和值的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IDictionary.Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IDictionary.Clear)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象中移除所有元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IDictionary.Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IDictionary.Contains)
&nbsp; 
确定 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象是否包含具有指定键的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IDictionary.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IDictionary.GetEnumerator)
&nbsp; 
返回一个用于 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象的[IDictionaryEnumerator](http://msdn2.microsoft.com/zh-CN/library/ebe1zk2c) 对象。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IDictionary.Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IDictionary.Remove)
&nbsp; 
从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象中移除带有指定键的元素。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。
（继承自 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)）

## 请参见 ##

**参考**

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
