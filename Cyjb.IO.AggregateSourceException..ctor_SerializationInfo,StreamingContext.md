# AggregateSourceException 构造函数 (SerializationInfo, StreamingContext) #

用指定的序列化信息和上下文初始化 [AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected AggregateSourceException (
		SerializationInfo info,
		StreamingContext context
	)


**参数**

*info*  
&nbsp;&nbsp;类型：[System.Runtime.Serialization.SerializationInfo](http://msdn2.microsoft.com/zh-CN/library/a9b6042e)  
&nbsp;&nbsp;[SerializationInfo](http://msdn2.microsoft.com/zh-CN/library/a9b6042e) 对象，包含序列化 [AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 所需的信息。

*context*  
&nbsp;&nbsp;类型：[System.Runtime.Serialization.StreamingContext](http://msdn2.microsoft.com/zh-CN/library/t16abws5)  
&nbsp;&nbsp;[StreamingContext](http://msdn2.microsoft.com/zh-CN/library/t16abws5) 对象，该对象包含与 [AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 相关联的序列化流的源和目标。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*info* 参数为 ``null``。

## 请参见 ##

**参考**

 - [AggregateSourceException 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor)
 - [AggregateSourceException 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
