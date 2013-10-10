# CacheSection 类 #

表示 cyjb.cache 缓冲池配置节。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Configuration.ConfigurationElement**
 - &nbsp;&nbsp;&nbsp;&nbsp;**System.Configuration.ConfigurationSection**
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Utility.CacheSection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheSection)

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class CacheSection : ConfigurationSection

**CacheSection** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CacheSection()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheSection..ctor)
&nbsp; 
初始化 [CacheSection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheSection) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Caches](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheSection.Caches)
&nbsp; 
获取缓存配置。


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
**ElementProperty**
&nbsp; 
获取本身表示 **ConfigurationElement** 对象的 **ConfigurationElementProperty** 对象。
（继承自 **ConfigurationElement**）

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

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**SectionInformation**
&nbsp; 
获取一个 **SectionInformation** 对象，该对象包含 **ConfigurationSection** 对象的不可自定义的信息和功能。
（继承自 **ConfigurationSection**）

## 方法 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**DeserializeElement**
&nbsp; 
读取配置文件中的 XML。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**DeserializeSection**
&nbsp; 
读取配置文件中的 XML。
（继承自 **ConfigurationSection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
将当前的 **ConfigurationElement** 实例与指定的对象进行比较。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 **Object** 在“垃圾回收”回收 **Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
获取一个唯一值，表示当前 **ConfigurationElement** 实例。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetRuntimeObject**
&nbsp; 
在派生的类中重写时返回自定义对象。
（继承自 **ConfigurationSection**）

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

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**IsModified**
&nbsp; 
指示自上次在派生类中实现此配置元素时保存或加载以来是否对其进行过修改。
（继承自 **ConfigurationSection**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IsReadOnly**
&nbsp; 
获取一个值，该值指示 **ConfigurationElement** 对象是否为只读。
（继承自 **ConfigurationElement**）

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
获取一个值，该值指示反序列化过程中是否遇到未知元素。
（继承自 **ConfigurationElement**）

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

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Reset**
&nbsp; 
重置 **ConfigurationElement** 对象的内部状态，包括锁和属性集合。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ResetModified**
&nbsp; 
在派生类中实现时，将 **IsModified** 方法的值重置为 false。
（继承自 **ConfigurationSection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SerializeElement**
&nbsp; 
当在派生类中实现后，将此配置元素的内容写入配置文件。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SerializeSection**
&nbsp; 
创建一个包含 **ConfigurationSection** 对象的分离视图的 XML 字符串，作为单独的节写入到文件中。
（继承自 **ConfigurationSection**）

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
设置 **ConfigurationElement** 对象及所有子元素的 **IsReadOnly** 属性。
（继承自 **ConfigurationElement**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ShouldSerializeElementInTargetVersion**
&nbsp; 
指示在为 .NET Framework 的指定目标版本序列化配置对象层次结构时，是否应序列化指定元素。
（继承自 **ConfigurationSection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ShouldSerializePropertyInTargetVersion**
&nbsp; 
指示在为指定目标版本的 .NET Framework 序列化配置对象层次结构时，是否应序列化指定属性。
（继承自 **ConfigurationSection**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ShouldSerializeSectionInTargetVersion**
&nbsp; 
指示在为指定目标版本的 .NET Framework 序列化配置对象层次结构时，是否应序列化当前的 **ConfigurationSection** 实例。
（继承自 **ConfigurationSection**）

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
修改 **ConfigurationElement** 对象以移除所有将不被保存的值。
（继承自 **ConfigurationElement**）

## 备注 ##

cyjb.cache 配置的使用请参见 [CacheFactory](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)。

## 请参见 ##

**参考**

 - [Cyjb.Utility.CacheFactory 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
