# ProcessorAttribute 类 #

指示当前方法是子类型处理器，会被相应的方法切换器调用。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Attribute**
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.ProcessorAttribute](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	[AttributeUsage(AttributeTargets.Method,AllowMultiple=True,Inherited=True)]
	public sealed class ProcessorAttribute : Attribute, _Attribute

**ProcessorAttribute** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ProcessorAttribute()](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute..ctor_)
&nbsp; 
使用默认的标识符初始化 [ProcessorAttribute](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ProcessorAttribute(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute..ctor_String)
&nbsp; 
使用指定的标识符初始化 [ProcessorAttribute](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Id](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute.Id)
&nbsp; 
获取处理器的标识符。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**TypeId**
&nbsp; 
当在派生类中实现时，获取该 **Attribute** 的唯一标识符。
（继承自 **Attribute**）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
返回一个值，该值指示此实例是否与指定的对象相等。
（继承自 **Attribute**）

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
返回此实例的哈希代码。
（继承自 **Attribute**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 **Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IsDefaultAttribute**
&nbsp; 
当在派生类中重写时，指示此实例的值是否是派生类的默认值。
（继承自 **Attribute**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Match**
&nbsp; 
当在派生类中重写时，返回一个指示此实例是否等于指定对象的值。
（继承自 **Attribute**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 **Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 **Object** 的 **String**。
（继承自 **Object**）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**_Attribute.GetIDsOfNames**
&nbsp; 
将一组名称映射为对应的一组调度标识符。
（继承自 **Attribute**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**_Attribute.GetTypeInfo**
&nbsp; 
检索对象的类型信息，然后可以使用该信息获取接口的类型信息。
（继承自 **Attribute**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**_Attribute.GetTypeInfoCount**
&nbsp; 
检索对象提供的类型信息接口的数量（0 或 1）。
（继承自 **Attribute**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**_Attribute.Invoke**
&nbsp; 
提供对某一对象公开的属性和方法的访问。
（继承自 **Attribute**）

## 备注 ##

关于方法切换器的更多信息，可以参加我的博文[《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

## 请参见 ##

**参考**

 - [MethodSwitcher 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
