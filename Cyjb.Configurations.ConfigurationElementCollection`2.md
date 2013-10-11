# ConfigurationElementCollection&lt;TKey, TElement&gt; 类 #

表示强类型的包含一个子元素集合的配置元素。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Configuration.ConfigurationElement**
 - &nbsp;&nbsp;&nbsp;&nbsp;**System.Configuration.ConfigurationElementCollection**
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
**AddElementName**
&nbsp; 
在派生的类中重写时，获取或设置 **ConfigurationElement** 的名称，以便在 **ConfigurationElementCollection** 中与添加操作关联。
（继承自 **ConfigurationElementCollection**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**ClearElementName**
&nbsp; 
在派生的类中重写时，获取或设置 **ConfigurationElement** 的名称，以便在 **ConfigurationElementCollection** 中与清除操作关联。
（继承自 **ConfigurationElementCollection**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**CollectionType**
&nbsp; 
获取 **ConfigurationElementCollection** 的类型。
（继承自 **ConfigurationElementCollection**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Count**
&nbsp; 
获取集合中的元素数。
（继承自 **ConfigurationElementCollection**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**CurrentConfiguration**
&nbsp; 
获取对顶级 **Configuration** 实例的引用，该实例表示当前 **ConfigurationElement** 实例所属的配置层次结构。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**ElementInformation**
&nbsp; 
获取包含 **ConfigurationElement** 对象的不可自定义的信息和功能的 **ElementInformation** 对象。
（继承自 **ConfigurationElement**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**ElementName**
&nbsp; 
获取在派生的类中重写时用于标识配置文件中此元素集合的名称。
（继承自 **ConfigurationElementCollection**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**ElementProperty**
&nbsp; 
获取本身表示 **ConfigurationElement** 对象的 **ConfigurationElementProperty** 对象。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**EmitClear**
&nbsp; 
获取或设置一个值，该值指定是否已清除集合。
（继承自 **ConfigurationElementCollection**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**EvaluationContext**
&nbsp; 
获取 **ConfigurationElement** 对象的 **ContextInformation** 对象。
（继承自 **ConfigurationElement**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**HasContext**
&nbsp; 
获取一个值，该值指示 **CurrentConfiguration** 属性是否为 null。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**IsSynchronized**
&nbsp; 
获取一个值，该值指示对集合的访问是否同步。
（继承自 **ConfigurationElementCollection**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item[TKey]](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2.Item_TKey)
&nbsp; 
基于所提供的参数，获取或设置子配置元素。


![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Item[ConfigurationProperty]**
&nbsp; 
获取或设置此配置元素的属性或特性。
（继承自 **ConfigurationElement**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Item[string]**
&nbsp; 
获取或设置此配置元素的属性、特性或子元素。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item[int]](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Item_Int32)
&nbsp; 
获取或设置指定索引处的元素。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**LockAllAttributesExcept**
&nbsp; 
获取被锁定的特性的集合。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**LockAllElementsExcept**
&nbsp; 
获取被锁定的元素的集合。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**LockAttributes**
&nbsp; 
获取被锁定的特性的集合。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**LockElements**
&nbsp; 
获取被锁定的元素的集合。
（继承自 **ConfigurationElement**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**LockItem**
&nbsp; 
获取或设置一个值，该值指示是否已锁定该元素。
（继承自 **ConfigurationElement**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Properties**
&nbsp; 
获取属性的集合。
（继承自 **ConfigurationElement**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**RemoveElementName**
&nbsp; 
在派生的类中重写时，获取或设置 **ConfigurationElement** 的名称，以便在 **ConfigurationElementCollection** 中与移除操作关联。
（继承自 **ConfigurationElementCollection**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**SyncRoot**
&nbsp; 
获取用于同步对 **ConfigurationElementCollection** 的访问的对象。
（继承自 **ConfigurationElementCollection**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**ThrowOnDuplicate**
&nbsp; 
获取一个值，该值指示尝试向 **ConfigurationElementCollection** 添加重复的 **ConfigurationElement** 是否会导致引发异常。
（继承自 **ConfigurationElementCollection**）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Add)
&nbsp; 
将某项添加到 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseAdd(ConfigurationElement)**
&nbsp; 
向 **ConfigurationElementCollection** 添加配置元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseAdd(ConfigurationElement, bool)**
&nbsp; 
向配置元素集合添加配置元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseAdd(int, ConfigurationElement)**
&nbsp; 
向配置元素集合添加配置元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseClear**
&nbsp; 
从集合中移除所有配置元素对象。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseGet(object)**
&nbsp; 
返回具有指定键的配置元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseGet(int)**
&nbsp; 
获取位于指定索引位置的配置元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseGetAllKeys**
&nbsp; 
返回 **ConfigurationElementCollection** 中包含的所有配置元素的键数组。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseGetKey**
&nbsp; 
获取位于指定索引位置的 **ConfigurationElement** 的键。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseIndexOf**
&nbsp; 
获取指定的 **ConfigurationElement** 的索引。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseIsRemoved**
&nbsp; 
指示是否已从 **ConfigurationElementCollection** 中移除具有指定键的 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseRemove**
&nbsp; 
从集合中移除 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**BaseRemoveAt**
&nbsp; 
移除位于指定索引位置的 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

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
从特定的 **Array** 索引处开始，将 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 的元素复制到一个 **Array** 中。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CopyTo(ConfigurationElement[], int)**
&nbsp; 
将 **ConfigurationElementCollection** 的内容复制到数组。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**CreateNewElement**
&nbsp; 
当在派生的类中重写时，创建一个新的 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**CreateNewElement(string)**
&nbsp; 
在派生的类中重写时，创建新的 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**DeserializeElement**
&nbsp; 
读取配置文件中的 XML。
（继承自 **ConfigurationElement**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
将 **ConfigurationElementCollection** 与指定的对象进行比较。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 **Object** 在“垃圾回收”回收 **Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetElementKey**
&nbsp; 
在派生类中重写时获取指定配置元素的元素键。
（继承自 **ConfigurationElementCollection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetEnumerator**
&nbsp; 
获取用于循环访问 **ConfigurationElementCollection** 的 **IEnumerator**。
（继承自 **ConfigurationElementCollection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
获取表示 **ConfigurationElementCollection** 实例的唯一值。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetTransformedAssemblyString**
&nbsp; 
返回指定程序集名称的转换版本。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetTransformedTypeString**
&nbsp; 
返回指定类型名称的转换版本。
（继承自 **ConfigurationElement**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 **Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.IndexOf)
&nbsp; 
确定 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中特定项的索引。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Init**
&nbsp; 
将 **ConfigurationElement** 对象设置为其初始状态。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**InitializeDefault**
&nbsp; 
用于初始化 **ConfigurationElement** 对象的默认值集。
（继承自 **ConfigurationElement**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Insert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1.Insert)
&nbsp; 
在 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的指定索引处插入项。
（继承自 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**IsElementName**
&nbsp; 
指示指定的 **ConfigurationElement** 是否存在于 **ConfigurationElementCollection** 中。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**IsElementRemovable**
&nbsp; 
指示是否可从 **ConfigurationElementCollection** 中移除指定 **ConfigurationElement**。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**IsModified**
&nbsp; 
在派生的类中重写时，指示从最后一次保存或加载此 **ConfigurationElementCollection** 后是否对其进行了修改。
（继承自 **ConfigurationElementCollection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IsReadOnly**
&nbsp; 
指示 **ConfigurationElementCollection** 对象是否为只读的。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ListErrors**
&nbsp; 
将此 **ConfigurationElement** 对象以及所有子元素中无效属性的错误添加到传递的列表中。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 **Object** 的浅表副本。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**OnDeserializeUnrecognizedAttribute**
&nbsp; 
获取一个值，该值指示反序列化过程中是否遇到未知特性。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**OnDeserializeUnrecognizedElement**
&nbsp; 
导致配置系统引发异常。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**OnRequiredPropertyNotFound**
&nbsp; 
未找到所需属性时引发异常。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**PostDeserialize**
&nbsp; 
反序列化后调用。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**PreSerialize**
&nbsp; 
序列化前调用。
（继承自 **ConfigurationElement**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove(TKey)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`2.Remove_TKey)
&nbsp; 
基于所提供的键，从集合中移除 **ConfigurationElement** 对象。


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
**Reset**
&nbsp; 
在派生的类中重写时，将 **ConfigurationElementCollection** 重置为其未被修改时的状态。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ResetModified**
&nbsp; 
在派生的类中重写时，将 **IsModified** 属性的值重置为 false。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SerializeElement**
&nbsp; 
在派生的类中重写时，将配置数据写入配置文件中的 XML 元素。
（继承自 **ConfigurationElementCollection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SerializeToXmlElement**
&nbsp; 
当在派生类中实现后，将此配置元素的外部标记写入配置文件。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SetPropertyValue**
&nbsp; 
将属性设置为指定值。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SetReadOnly**
&nbsp; 
为 **ConfigurationElementCollection** 对象和所有子元素设置 **IsReadOnly** 属性。
（继承自 **ConfigurationElementCollection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 **Object** 的 **String**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Unmerge**
&nbsp; 
反转将配置层次结构的不同级别配置的信息合并在一起的效果
（继承自 **ConfigurationElementCollection**）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**ICollection.CopyTo**
&nbsp; 
将 **ConfigurationElementCollection** 复制到数组。
（继承自 **ConfigurationElementCollection**）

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
