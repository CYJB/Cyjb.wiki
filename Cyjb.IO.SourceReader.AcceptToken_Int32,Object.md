# SourceReader.AcceptToken 方法 (int, object) #

将当前位置之前的数据全部丢弃，并以 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 的形式返回被丢弃的数据。之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public Token AcceptToken (
		int tokenIndex,
		object value
	)


**参数**

*tokenIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;返回的 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 的字符索引。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;[Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 的值。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Text.Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token)  
&nbsp;&nbsp;当前位置之前的数据。

## 请参见 ##

**参考**

 - [AcceptToken 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
