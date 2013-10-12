# ProcessorAttribute 类 #

指示当前方法是子类型处理器，会被相应的方法切换器调用。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)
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
[TypeId](http://msdn2.microsoft.com/zh-CN/library/sa1bf03e)
&nbsp; 
当在派生类中实现时，获取该 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626) 的唯一标识符。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/09ds241w)
&nbsp; 
返回一个值，该值指示此实例是否与指定的对象相等。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/365e1bxs)
&nbsp; 
返回此实例的哈希代码。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsDefaultAttribute](http://msdn2.microsoft.com/zh-CN/library/tbkb5x6t)
&nbsp; 
当在派生类中重写时，指示此实例的值是否是派生类的默认值。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Match](http://msdn2.microsoft.com/zh-CN/library/wy7chz44)
&nbsp; 
当在派生类中重写时，返回一个指示此实例是否等于指定对象的值。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[_Attribute.GetIDsOfNames](http://msdn2.microsoft.com/zh-CN/library/bb336374)
&nbsp; 
将一组名称映射为对应的一组调度标识符。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[_Attribute.GetTypeInfo](http://msdn2.microsoft.com/zh-CN/library/bb339743)
&nbsp; 
检索对象的类型信息，然后可以使用该信息获取接口的类型信息。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[_Attribute.GetTypeInfoCount](http://msdn2.microsoft.com/zh-CN/library/bb340142)
&nbsp; 
检索对象提供的类型信息接口的数量（0 或 1）。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[_Attribute.Invoke](http://msdn2.microsoft.com/zh-CN/library/bb337648)
&nbsp; 
提供对某一对象公开的属性和方法的访问。
（继承自 [Attribute](http://msdn2.microsoft.com/zh-CN/library/e8kc3626)）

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
