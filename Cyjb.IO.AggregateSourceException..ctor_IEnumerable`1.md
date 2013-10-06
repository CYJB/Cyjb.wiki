# AggregateSourceException(IEnumerable&lt;SourceException&gt;) 构造函数 #

使用对导致此异常的内部异常的引用来初始化 [AggregateSourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.AggregateSourceException) 类的新实例。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public AggregateSourceException (
		IEnumerable<SourceException> innerExceptions
	)


**参数**

*innerExceptions*  
&nbsp;&nbsp;类型：**System.Collections.Generic.IEnumerable{Cyjb.IO.SourceException}&lt;SourceException&gt;**  
&nbsp;&nbsp;导致当前异常的异常。  
