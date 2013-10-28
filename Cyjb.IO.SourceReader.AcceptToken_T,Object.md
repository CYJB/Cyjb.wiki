# SourceReader.AcceptToken&lt;T&gt; 方法 (T, object) #

将当前位置之前的数据全部丢弃，并以 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 的形式返回被丢弃的数据。之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public Token<T> AcceptToken<T> (
		T id,
		object value
	)


**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**参数**

*id*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken_T,Object)  
&nbsp;&nbsp;返回的 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 的标识符。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;[Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 的值。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Text.Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken_T,Object)>  
&nbsp;&nbsp;当前位置之前的数据。

## 请参见 ##

**参考**

 - [AcceptToken 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
