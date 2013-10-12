# CacheSection 类 #

表示 cyjb.cache 缓冲池配置节。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Configuration.ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)
 - &nbsp;&nbsp;&nbsp;&nbsp;[System.Configuration.ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)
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
[ElementProperty](http://msdn2.microsoft.com/zh-CN/library/ms134143)
&nbsp; 
获取本身表示 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的 [ConfigurationElementProperty](http://msdn2.microsoft.com/zh-CN/library/ms134174) 对象。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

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

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[SectionInformation](http://msdn2.microsoft.com/zh-CN/library/ms134300)
&nbsp; 
获取一个 [SectionInformation](http://msdn2.microsoft.com/zh-CN/library/ms134738) 对象，该对象包含 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287) 对象的不可自定义的信息和功能。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

## 方法 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[DeserializeElement](http://msdn2.microsoft.com/zh-CN/library/ms134126)
&nbsp; 
读取配置文件中的 XML。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[DeserializeSection](http://msdn2.microsoft.com/zh-CN/library/ms224434)
&nbsp; 
读取配置文件中的 XML。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/cy9e8hzc)
&nbsp; 
将当前的 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 实例与指定的对象进行比较。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/x2t3yh5a)
&nbsp; 
获取一个唯一值，表示当前 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 实例。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetRuntimeObject](http://msdn2.microsoft.com/zh-CN/library/fh19sky9)
&nbsp; 
在派生的类中重写时返回自定义对象。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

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

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IsModified](http://msdn2.microsoft.com/zh-CN/library/kkza18sx)
&nbsp; 
指示自上次在派生类中实现此配置元素时保存或加载以来是否对其进行过修改。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134129)
&nbsp; 
获取一个值，该值指示 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象是否为只读。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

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
[OnDeserializeUnrecognizedElement](http://msdn2.microsoft.com/zh-CN/library/ms134132)
&nbsp; 
获取一个值，该值指示反序列化过程中是否遇到未知元素。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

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

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Reset](http://msdn2.microsoft.com/zh-CN/library/ms134136)
&nbsp; 
重置 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象的内部状态，包括锁和属性集合。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ResetModified](http://msdn2.microsoft.com/zh-CN/library/43904a29)
&nbsp; 
在派生类中实现时，将 [IsModified](http://msdn2.microsoft.com/zh-CN/library/cc19b3s9) 方法的值重置为 false。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SerializeElement](http://msdn2.microsoft.com/zh-CN/library/ms134137)
&nbsp; 
当在派生类中实现后，将此配置元素的内容写入配置文件。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SerializeSection](http://msdn2.microsoft.com/zh-CN/library/ms224439)
&nbsp; 
创建一个包含 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287) 对象的分离视图的 XML 字符串，作为单独的节写入到文件中。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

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
[SetReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134139)
&nbsp; 
设置 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象及所有子元素的 [IsReadOnly](http://msdn2.microsoft.com/zh-CN/library/ms134129) 属性。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ShouldSerializeElementInTargetVersion](http://msdn2.microsoft.com/zh-CN/library/dd642104)
&nbsp; 
指示在为 .NET Framework 的指定目标版本序列化配置对象层次结构时，是否应序列化指定元素。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ShouldSerializePropertyInTargetVersion](http://msdn2.microsoft.com/zh-CN/library/ee169415)
&nbsp; 
指示在为指定目标版本的 .NET Framework 序列化配置对象层次结构时，是否应序列化指定属性。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ShouldSerializeSectionInTargetVersion](http://msdn2.microsoft.com/zh-CN/library/dd642108)
&nbsp; 
指示在为指定目标版本的 .NET Framework 序列化配置对象层次结构时，是否应序列化当前的 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287) 实例。
（继承自 [ConfigurationSection](http://msdn2.microsoft.com/zh-CN/library/x0kca287)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Unmerge](http://msdn2.microsoft.com/zh-CN/library/ms224427)
&nbsp; 
修改 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3) 对象以移除所有将不被保存的值。
（继承自 [ConfigurationElement](http://msdn2.microsoft.com/zh-CN/library/kyx77cz3)）

## 备注 ##

cyjb.cache 配置的使用请参见 [CacheFactory](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)。

## 请参见 ##

**参考**

 - [CacheFactory 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
