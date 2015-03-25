# SourceReader 构造函数 (TextReader, int) #

使用指定的字符读取器和 Tab 宽度初始化 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类的新实例。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public SourceReader (
		TextReader reader,
		int tabSize
	)


**参数**

*reader*  
&nbsp;&nbsp;类型：[System.IO.TextReader](http://msdn2.microsoft.com/zh-CN/library/4dtxwhby)  
&nbsp;&nbsp;用于读取源文件的字符读取器。

*tabSize*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;Tab 的宽度。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*reader* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*tabSize* 小于等于 ``0``。

## 请参见 ##

**参考**

 - [SourceReader 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader..ctor)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
