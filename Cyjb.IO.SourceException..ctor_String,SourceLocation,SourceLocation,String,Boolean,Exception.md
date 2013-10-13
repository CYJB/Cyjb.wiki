# SourceException 构造函数 (string, SourceLocation, SourceLocation, string, bool, Exception) #

使用指定的错误消息和对导致此异常的内部异常的引用初始化 [SourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException) 类的新实例。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public SourceException (
		string message,
		SourceLocation start,
		SourceLocation end,
		string source,
		bool isWarning,
		Exception innerException
	)


**参数**

*message*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;解释异常原因的错误消息。

*start*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;异常的起始位置。

*end*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;异常的结束位置。

*source*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;源文件的位置。

*isWarning*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;异常表示的是否是警告。

*innerException*  
&nbsp;&nbsp;类型：[System.Exception](http://msdn2.microsoft.com/zh-CN/library/c18k6c59)  
&nbsp;&nbsp;导致当前异常的异常；如果未指定内部异常，则是一个 ``null`` 引用。

## 请参见 ##

**参考**

 - [SourceException 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException..ctor)
 - [SourceException 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
