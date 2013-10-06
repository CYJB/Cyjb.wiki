# Token(int, string, SourceLocation, SourceLocation, object) 构造函数 #

使用词法单元的相关信息初始化 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 结构的新实例。

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public Token (
		int idx,
		string text,
		SourceLocation start,
		SourceLocation end,
		object value
	)


**参数**

*idx*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;符号索引。  

*text*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;文本。  

*start*  
&nbsp;&nbsp;类型：**Cyjb.IO.SourceLocation**  
&nbsp;&nbsp;起始位置。  

*end*  
&nbsp;&nbsp;类型：**Cyjb.IO.SourceLocation**  
&nbsp;&nbsp;结束位置。  

*value*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;词法单元的值。  
