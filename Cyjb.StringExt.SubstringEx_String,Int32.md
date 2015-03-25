# StringExt.SubstringEx 方法 (string, int) #

从此实例检索子字符串。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string SubstringEx (
		this string str,
		int startIndex
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要检索子字符串的字符串实例。

*startIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;此示例中子字符串的起始字符位置（从零开始）。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;与此实例中在 *startIndex* 处开头的子字符串等效的一个字符串，如果 *startIndex* 等于此实例的长度，则为 [Empty](http://msdn2.microsoft.com/zh-CN/library/74wsya52)。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*str* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 大于此实例的长度。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 小于负的此实例的长度。

## 请参见 ##

**参考**

 - [String.Substring(int)](http://msdn2.microsoft.com/zh-CN/library/hxthx5h6)
 - [SubstringEx 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.SubstringEx)
 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
