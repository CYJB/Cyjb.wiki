# ConfigurationElementCollection&lt;TKey, TElement&gt; 类 #

表示强类型的包含一个子元素集合的配置元素。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Configuration.ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)
 - &nbsp;&nbsp;&nbsp;&nbsp;[System.Configuration.ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Configurations.ConfigurationElementCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)<[TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2)>
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Configurations.ConfigurationElementCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2), [TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2)>

**命名空间：** [Cyjb.Configurations](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[DefaultMember("Item")]
	public abstract class ConfigurationElementCollection<TKey, TElement> : ConfigurationElementCollection<TElement>, 
		ICollection, IEnumerable, IList<TElement>, ICollection<TElement>, 
		IEnumerable<TElement>, IList

**类型参数**

TKey : 子配置元素的键的类型。

TElement : 子配置元素的类型。

**ConfigurationElementCollection&lt;TKey, TElement&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ConfigurationElementCollection&lt;TKey, TElement&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2..ctor)
&nbsp; 
初始化 [ConfigurationElementCollection&lt;TKey, TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2) 类的新实例。


## 属性 ##

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[AddElementName](http://msdn2.microsoft.com/zh-CN/library/ms134167)
&nbsp; 
在派生的类中重写时，获取或设置 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 的名称，以便在 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中与添加操作关联。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[ClearElementName](http://msdn2.microsoft.com/zh-CN/library/ms134168)
&nbsp; 
在派生的类中重写时，获取或设置 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 的名称，以便在 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中与清除操作关联。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CollectionType](http://msdn2.microsoft.com/zh-CN/library/x4skd9kd)
&nbsp; 
获取 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 的类型。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](http://msdn2.microsoft.com/zh-CN/library/yf0s34t1)
&nbsp; 
获取集合中的元素数。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CurrentConfiguration](http://msdn2.microsoft.com/zh-CN/library/dd412601)
&nbsp; 
获取对顶级 [Configuration](http://msdn2.microsoft.com/zh-CN/library/s7kc101z) 实例的引用，该实例表示当前 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 实例所属的配置层次结构。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ElementInformation](http://msdn2.microsoft.com/zh-CN/library/ms134142)
&nbsp; 
获取包含 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的不可自定义的信息和功能的 [ElementInformation](http://msdn2.microsoft.com/zh-CN/library/ms134413) 对象。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[ElementName](http://msdn2.microsoft.com/zh-CN/library/8f06bh6s)
&nbsp; 
获取在派生的类中重写时用于标识配置文件中此元素集合的名称。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[ElementProperty](http://msdn2.microsoft.com/zh-CN/library/ms134143)
&nbsp; 
获取本身表示 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的 [ConfigurationElementProperty](http://msdn2.microsoft.com/zh-CN/library/ms134174) 对象。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[EmitClear](http://msdn2.microsoft.com/zh-CN/library/adedfexe)
&nbsp; 
获取或设置一个值，该值指定是否已清除集合。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[EvaluationContext](http://msdn2.microsoft.com/zh-CN/library/ms134144)
&nbsp; 
获取 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的 [ContextInformation](http://msdn2.microsoft.com/zh-CN/library/ms134368) 对象。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[HasContext](http://msdn2.microsoft.com/zh-CN/library/hh136640)
&nbsp; 
获取一个值，该值指示 [CurrentConfiguration](http://msdn2.microsoft.com/zh-CN/library/dd412601) 属性是否为 null。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsSynchronized](http://msdn2.microsoft.com/zh-CN/library/ms134169)
&nbsp; 
获取一个值，该值指示对集合的访问是否同步。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item[TKey]](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2.Item_TKey)
&nbsp; 
基于所提供的参数，获取或设置子配置元素。


![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Item[ConfigurationProperty]](http://msdn2.microsoft.com/zh-CN/library/es150ftc)
&nbsp; 
获取或设置此配置元素的属性或特性。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Item[string]](http://msdn2.microsoft.com/zh-CN/library/c8693ks1)
&nbsp; 
获取或设置此配置元素的属性、特性或子元素。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item[int]](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Item_Int32)
&nbsp; 
获取或设置指定索引处的元素。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LockAllAttributesExcept](http://msdn2.microsoft.com/zh-CN/library/ms134146)
&nbsp; 
获取被锁定的特性的集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LockAllElementsExcept](http://msdn2.microsoft.com/zh-CN/library/ms134147)
&nbsp; 
获取被锁定的元素的集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LockAttributes](http://msdn2.microsoft.com/zh-CN/library/ms134148)
&nbsp; 
获取被锁定的特性的集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LockElements](http://msdn2.microsoft.com/zh-CN/library/ms134149)
&nbsp; 
获取被锁定的元素的集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LockItem](http://msdn2.microsoft.com/zh-CN/library/ms134150)
&nbsp; 
获取或设置一个值，该值指示是否已锁定该元素。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Properties](http://msdn2.microsoft.com/zh-CN/library/3kx8tt8d)
&nbsp; 
获取属性的集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[RemoveElementName](http://msdn2.microsoft.com/zh-CN/library/ms134170)
&nbsp; 
在派生的类中重写时，获取或设置 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 的名称，以便在 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中与移除操作关联。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[SyncRoot](http://msdn2.microsoft.com/zh-CN/library/ms134171)
&nbsp; 
获取用于同步对 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 的访问的对象。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[ThrowOnDuplicate](http://msdn2.microsoft.com/zh-CN/library/ea6s6hb8)
&nbsp; 
获取一个值，该值指示尝试向 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 添加重复的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 是否会导致引发异常。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Add)
&nbsp; 
将某项添加到 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseAdd(ConfigurationElement)](http://msdn2.microsoft.com/zh-CN/library/19tyhxbx)
&nbsp; 
向 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 添加配置元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseAdd(ConfigurationElement, bool)](http://msdn2.microsoft.com/zh-CN/library/94tzb2x4)
&nbsp; 
向配置元素集合添加配置元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseAdd(int, ConfigurationElement)](http://msdn2.microsoft.com/zh-CN/library/09d36k3s)
&nbsp; 
向配置元素集合添加配置元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseClear](http://msdn2.microsoft.com/zh-CN/library/b4yf3zw6)
&nbsp; 
从集合中移除所有配置元素对象。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseGet(object)](http://msdn2.microsoft.com/zh-CN/library/e90fbaaw)
&nbsp; 
返回具有指定键的配置元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseGet(int)](http://msdn2.microsoft.com/zh-CN/library/w493w5yy)
&nbsp; 
获取位于指定索引位置的配置元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseGetAllKeys](http://msdn2.microsoft.com/zh-CN/library/9ts4f970)
&nbsp; 
返回 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中包含的所有配置元素的键数组。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseGetKey](http://msdn2.microsoft.com/zh-CN/library/zf0857te)
&nbsp; 
获取位于指定索引位置的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 的键。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseIndexOf](http://msdn2.microsoft.com/zh-CN/library/8byca88s)
&nbsp; 
获取指定的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 的索引。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseIsRemoved](http://msdn2.microsoft.com/zh-CN/library/wk5tz03f)
&nbsp; 
指示是否已从 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中移除具有指定键的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseRemove](http://msdn2.microsoft.com/zh-CN/library/s4cs5s6w)
&nbsp; 
从集合中移除 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[BaseRemoveAt](http://msdn2.microsoft.com/zh-CN/library/wt92bf00)
&nbsp; 
移除位于指定索引位置的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Clear)
&nbsp; 
从 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中移除所有项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Contains)
&nbsp; 
确定 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 是否包含特定值。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo(TElement[], int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.CopyTo)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo(ConfigurationElement[], int)](http://msdn2.microsoft.com/zh-CN/library/d22w8c80)
&nbsp; 
将 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 的内容复制到数组。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[CreateNewElement](http://msdn2.microsoft.com/zh-CN/library/ak7z48w8)
&nbsp; 
当在派生的类中重写时，创建一个新的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[CreateNewElement(string)](http://msdn2.microsoft.com/zh-CN/library/ky49faah)
&nbsp; 
在派生的类中重写时，创建新的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[DeserializeElement](http://msdn2.microsoft.com/zh-CN/library/ms134126)
&nbsp; 
读取配置文件中的 XML。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/0eye6ky8)
&nbsp; 
将 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 与指定的对象进行比较。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetElementKey](http://msdn2.microsoft.com/zh-CN/library/bxcte21d)
&nbsp; 
在派生类中重写时获取指定配置元素的元素键。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/ms134159)
&nbsp; 
获取用于循环访问 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 的 [IEnumerator](http://msdn2.microsoft.com/zh-CN/library/1t2267t6)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/7w9k269c)
&nbsp; 
获取表示 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 实例的唯一值。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetTransformedAssemblyString](http://msdn2.microsoft.com/zh-CN/library/dd642109)
&nbsp; 
返回指定程序集名称的转换版本。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetTransformedTypeString](http://msdn2.microsoft.com/zh-CN/library/dd642039)
&nbsp; 
返回指定类型名称的转换版本。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.IndexOf)
&nbsp; 
确定 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中特定项的索引。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Init](http://msdn2.microsoft.com/zh-CN/library/ms134128)
&nbsp; 
将 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象设置为其初始状态。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[InitializeDefault](http://msdn2.microsoft.com/zh-CN/library/9kaww10k)
&nbsp; 
用于初始化 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的默认值集。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Insert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Insert)
&nbsp; 
在 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的指定索引处插入项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IsElementName](http://msdn2.microsoft.com/zh-CN/library/11833ks2)
&nbsp; 
指示指定的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 是否存在于 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IsElementRemovable](http://msdn2.microsoft.com/zh-CN/library/00et13y9)
&nbsp; 
指示是否可从 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 中移除指定 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IsModified](http://msdn2.microsoft.com/zh-CN/library/sdfx3fsd)
&nbsp; 
在派生的类中重写时，指示从最后一次保存或加载此 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 后是否对其进行了修改。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134160)
&nbsp; 
指示 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 对象是否为只读的。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ListErrors](http://msdn2.microsoft.com/zh-CN/library/ms134130)
&nbsp; 
将此 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象以及所有子元素中无效属性的错误添加到传递的列表中。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDeserializeUnrecognizedAttribute](http://msdn2.microsoft.com/zh-CN/library/ms134131)
&nbsp; 
获取一个值，该值指示反序列化过程中是否遇到未知特性。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDeserializeUnrecognizedElement](http://msdn2.microsoft.com/zh-CN/library/ms134161)
&nbsp; 
导致配置系统引发异常。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnRequiredPropertyNotFound](http://msdn2.microsoft.com/zh-CN/library/ms134133)
&nbsp; 
未找到所需属性时引发异常。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[PostDeserialize](http://msdn2.microsoft.com/zh-CN/library/ms134134)
&nbsp; 
反序列化后调用。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[PreSerialize](http://msdn2.microsoft.com/zh-CN/library/ms134135)
&nbsp; 
序列化前调用。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TKey)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2.Remove_TKey)
&nbsp; 
基于所提供的键，从集合中移除 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TElement)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Remove)
&nbsp; 
从 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中移除特定对象的第一个匹配项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RemoveAt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.RemoveAt)
&nbsp; 
移除指定索引处的 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Reset](http://msdn2.microsoft.com/zh-CN/library/ms134162)
&nbsp; 
在派生的类中重写时，将 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 重置为其未被修改时的状态。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ResetModified](http://msdn2.microsoft.com/zh-CN/library/5t09d48z)
&nbsp; 
在派生的类中重写时，将 [IsModified](http://msdn2.microsoft.com/zh-CN/library/sdfx3fsd) 属性的值重置为 false。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SerializeElement](http://msdn2.microsoft.com/zh-CN/library/ms134163)
&nbsp; 
在派生的类中重写时，将配置数据写入配置文件中的 XML 元素。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SerializeToXmlElement](http://msdn2.microsoft.com/zh-CN/library/yxcx3y27)
&nbsp; 
当在派生类中实现后，将此配置元素的外部标记写入配置文件。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SetPropertyValue](http://msdn2.microsoft.com/zh-CN/library/ms224426)
&nbsp; 
将属性设置为指定值。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SetReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134164)
&nbsp; 
为 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 对象和所有子元素设置 [IsReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134160) 属性。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Unmerge](http://msdn2.microsoft.com/zh-CN/library/ms224411)
&nbsp; 
反转将配置层次结构的不同级别配置的信息合并在一起的效果
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](http://msdn2.microsoft.com/zh-CN/library/bb298848)
&nbsp; 
将 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et) 复制到数组。
（继承自 [ConfigurationElementCollection](http://msdn2.microsoft.com/zh-CN/library/a35we8et)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.Add)
&nbsp; 
向 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中添加项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.Clear)
&nbsp; 
从 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中移除所有项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.Contains)
&nbsp; 
确定 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 是否包含特定值。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.IndexOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.IndexOf)
&nbsp; 
确定 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中特定项的索引。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Insert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.Insert)
&nbsp; 
在 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的指定索引处插入项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.Remove)
&nbsp; 
从 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中移除特定对象的第一个匹配项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.RemoveAt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.S.C.IList.RemoveAt)
&nbsp; 
移除指定索引处的 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

## 请参见 ##

**参考**

 - [Cyjb.Configurations 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
