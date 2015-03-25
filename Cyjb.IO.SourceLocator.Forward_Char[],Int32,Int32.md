# SourceLocator.Forward 方法 (Char[], int, int) #

令位置前进指定字符数组的一部分。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void Forward (
		Char[] chars,
		int index,
		int count
	)


**参数**

*chars*  
&nbsp;&nbsp;类型：[System.Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)[]  
&nbsp;&nbsp;要前进的字符数组。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要前进的字符的索引。

*count*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要前进的字符的长度。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*chars* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 或 *count* 小于零。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 和 *count* 不表示 *chars* 中的有效范围。

## 请参见 ##

**参考**

 - [Forward 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward)
 - [SourceLocator 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
