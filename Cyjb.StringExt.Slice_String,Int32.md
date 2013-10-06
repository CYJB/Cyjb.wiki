# Slice(string, int) 方法 #

从此实例检索子字符串。子字符串从指定的字符位置开始到字符串的结尾。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string Slice (
		string str,
		int startIndex
	)


**参数**

*str*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;要检索子字符串的字符串实例。  

*startIndex*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;此示例中子字符串的起始字符位置（从零开始）。  

**返回值**

&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;与此实例中在 *startIndex* 处开头到字符串结尾的子字符串等效的一个字符串，如果 *startIndex* 等于此实例的长度或大于等于字符串的长度，则为空字符串（""）。  
