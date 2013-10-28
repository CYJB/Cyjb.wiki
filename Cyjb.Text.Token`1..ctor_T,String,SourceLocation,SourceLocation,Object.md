# Token&lt;T&gt; 构造函数 (T, string, SourceLocation, SourceLocation, object) #

使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public Token<T> (
		T id,
		string text,
		SourceLocation start,
		SourceLocation end,
		object value
	)


**参数**

*id*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)  
&nbsp;&nbsp;标识符。

*text*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;文本。

*start*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;起始位置。

*end*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)  
&nbsp;&nbsp;结束位置。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;词法单元的值。

## 请参见 ##

**参考**

 - [Token&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor)
 - [Token&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)
 - [Cyjb.Text 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
