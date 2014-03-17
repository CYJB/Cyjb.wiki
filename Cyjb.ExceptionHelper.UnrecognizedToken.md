# ExceptionHelper.UnrecognizedToken 方法 #

返回未识别的词法单元的异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static SourceException UnrecognizedToken (
		string text,
		SourceLocation start,
		SourceLocation end
	)


**参数**

*text*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;未被识别的词法单元的文本。

*start*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;词法单元的起始位置。

*end*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;词法单元的结束位置。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.IO.SourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException)  
&nbsp;&nbsp;[SourceException](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException) 对象。

## 请参见 ##

**参考**

 - [ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
