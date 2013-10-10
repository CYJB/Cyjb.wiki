# SourceLocator.Forward 方法 (Char[], int, int) #

在源文件中前进一个字符数组的一部分。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void Forward (
		Char[] arr,
		int index,
		int count
	)


**参数**

*arr*  
&nbsp;&nbsp;类型：**System.Char[]**  
&nbsp;&nbsp;源文件中前进的字符数组。

*index*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要前进的字符的索引。

*count*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要前进的字符的长度。

## 异常 ##

 - **ArgumentNullException**
 : 
*arr* 为 ``null``。
 - **ArgumentOutOfRangeException**
 : 
*index* 小于零。
 - **ArgumentOutOfRangeException**
 : 
*count* 小于零。
 - **ArgumentOutOfRangeException**
 : 
*index* 和 *count* 不表示*arr* 中的有效范围。

## 请参见 ##

**参考**

 - [SourceLocator.Forward 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward)
 - [Cyjb.IO.SourceLocator 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
