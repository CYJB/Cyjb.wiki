# StringExt.Slice 方法 (string, int, int) #

从此实例检索子字符串。子字符串从指定的字符位置开始，从指定的字符位置结束。如果 *startIndex* 或 *endIndex*小于 ``0``，那么表示从字符串结束位置向前计算的位置。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string Slice (
		this string str,
		int startIndex,
		int endIndex
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要检索子字符串的字符串实例。

*startIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;此示例中子字符串的起始字符位置（从零开始）。

*endIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;此示例中子字符串的结束字符位置（从零开始），但不包括该位置的字符。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;与此实例中在 *startIndex* 处开头、在 *endIndex* 处结束的子字符串等效的一个字符串，如果 *startIndex* 等于此实例的长度或大于等于 *endIndex* ，则为 [Empty](http://msdn2.microsoft.com/zh-CN/library/74wsya52)。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*str* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 或 *endIndex*指示的位置不在此实例中。

## 请参见 ##

**参考**

 - [Slice 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Slice)
 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
