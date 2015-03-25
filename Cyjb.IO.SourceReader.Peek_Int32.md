# SourceReader.Peek 方法 (int) #

返回文本读取器中之后的 *idx* 索引的字符，但不使用它。Peek(0) 就相当于 Peek()，但效率不如 Peek()。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Peek (
		int idx
	)


**参数**

*idx*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要读取的索引。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;文本读取器中之后的 *idx* 索引的字符，或为 ``-1``（如果没有更多的可用字符）。

## 异常 ##

 - [ObjectDisposedException](http://msdn2.microsoft.com/zh-CN/library/y31w16ca)
 : 
当前 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 已关闭。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*idx* 小于 ``0``。

## 请参见 ##

**参考**

 - [Peek 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Peek)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
