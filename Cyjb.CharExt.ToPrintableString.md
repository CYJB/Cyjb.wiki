# CharExt.ToPrintableString 方法 #

返回当前字符的可打印字符串形式。不可打印的字符将返回相应的转义字符串。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string ToPrintableString (
		this Char ch
	)


**参数**

*ch*  
&nbsp;&nbsp;类型：[System.Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)  
&nbsp;&nbsp;要获取可打印字符串形式的字符。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;字符的可打印字符串形式。

## 备注 ##


对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），会返回原始字符。

对于某些特殊字符（\, \a, \b, \e, \f, \n, \r, \t, \v），会返回其转义形式。

对于其它字符，会返回其十六进制表示形式（\x00 或 \u0000）。


## 请参见 ##

**参考**

 - [CharExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.CharExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
