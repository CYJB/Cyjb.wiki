# SourceReader.Read 方法 (int) #

读取文本读取器中之后的 *idx* 索引的字符，并使该字符的位置提升。``Read(0)`` 与 [Read](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Read_) 等价。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Read (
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

 - [Read 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Read)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
