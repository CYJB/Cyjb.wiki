# AggregateSourceException 类 #

表示源文件的异常的集合。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Exception**
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.IO.AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class AggregateSourceException : Exception, ISerializable, _Exception

**AggregateSourceException** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException()](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_)
&nbsp; 
初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(IEnumerable&lt;SourceException&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_IEnumerable{SourceException})
&nbsp; 
使用对导致此异常的内部异常的引用来初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AggregateSourceException(SerializationInfo, StreamingContext)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_SerializationInfo,StreamingContext)
&nbsp; 
用指定的序列化信息和上下文初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String)
&nbsp; 
使用指定的错误消息初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, IEnumerable&lt;SourceException&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,IEnumerable{SourceException})
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, Exception)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,Exception)
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, SourceException[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,SourceException[])
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(SourceException[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_SourceException[])
&nbsp; 
使用对导致此异常的内部异常的引用来初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Data**
&nbsp; 
获取一个提供用户定义的其他异常信息的键/值对的集合。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**HelpLink**
&nbsp; 
获取或设置指向此异常所关联帮助文件的链接。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**HResult**
&nbsp; 
获取或设置 HRESULT，它是分配给特定异常的编码数值。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**InnerException**
&nbsp; 
获取导致当前异常的 
**Exception** 实例。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[InnerExceptions](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException.InnerExceptions)
&nbsp; 
获取导致当前异常的 
[SourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException) 实例的只读集合。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Message**
&nbsp; 
获取描述当前异常的消息。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Source**
&nbsp; 
获取或设置导致错误的应用程序或对象的名称。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**StackTrace**
&nbsp; 
获取调用堆栈上直接帧的字符串表示形式。
（继承自 **Exception**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**TargetSite**
&nbsp; 
获取引发当前异常的方法。
（继承自 **Exception**）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException()](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_)
&nbsp; 
初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(IEnumerable&lt;SourceException&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_IEnumerable{SourceException})
&nbsp; 
使用对导致此异常的内部异常的引用来初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AggregateSourceException(SerializationInfo, StreamingContext)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_SerializationInfo,StreamingContext)
&nbsp; 
用指定的序列化信息和上下文初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String)
&nbsp; 
使用指定的错误消息初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, IEnumerable&lt;SourceException&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,IEnumerable{SourceException})
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, Exception)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,Exception)
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(string, SourceException[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_String,SourceException[])
&nbsp; 
使用指定的错误消息和对导致此异常的内部异常的引用初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AggregateSourceException(SourceException[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor_SourceException[])
&nbsp; 
使用对导致此异常的内部异常的引用来初始化 
[AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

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
**GetBaseException**
&nbsp; 
当在派生类中重写时，返回 
**Exception**，它是一个或多个并发的异常的根源。
（继承自 **Exception**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetObjectData](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException.GetObjectData)
&nbsp; 
使用将目标对象序列化所需的数据填充 
**SerializationInfo**。
（重写 **Exception.GetObjectData**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException.ToString)
&nbsp; 
返回当前对象的字符串形式。
（重写 **Exception.ToString**）

## 事件 ##

&nbsp; 
**SerializeObjectState**
&nbsp; 
在序列化异常，以创建包含有关异常的序列化数据的异常状态对象时发生。
（继承自 **Exception**）

## 请参见 ##

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
