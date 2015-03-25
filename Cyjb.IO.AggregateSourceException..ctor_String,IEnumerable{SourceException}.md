# AggregateSourceException 构造函数 (string, IEnumerable&lt;SourceException&gt;) #

使用指定的错误消息和对导致此异常的内部异常的引用初始化 [AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public AggregateSourceException (
		string message,
		IEnumerable<SourceException> innerExceptions
	)


**参数**

*message*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;解释异常原因的错误消息。

*innerExceptions*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[SourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException)>  
&nbsp;&nbsp;导致当前异常的异常。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*innerExceptions* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*innerExceptions* 的元素为 ``null``。

## 请参见 ##

**参考**

 - [AggregateSourceException 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException..ctor)
 - [AggregateSourceException 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
