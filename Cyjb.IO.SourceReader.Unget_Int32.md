# SourceReader.Unget 方法 (int) #

回退 *count* 个字符，只有之前的数据未被丢弃时才可以进行回退。``Unget(1)`` 与 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 等价。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Unget (
		int count
	)


**参数**

*count*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要回退的字符个数。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;实际回退的字符个数，小于等于 *count*。

## 异常 ##

 - [ObjectDisposedException](http://msdn2.microsoft.com/zh-CN/library/y31w16ca)
 : 
当前 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 已关闭。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*count* 小于 ``0``。

## 请参见 ##

**参考**

 - [Unget 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget)
 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
