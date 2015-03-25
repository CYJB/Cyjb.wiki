# CharExt.Escape 方法 (Char, ISet&lt;Char&gt;) #

返回当前字符的转义字符串。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string Escape (
		this Char ch,
		ISet<Char> customEscape
	)


**参数**

*ch*  
&nbsp;&nbsp;类型：[System.Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)  
&nbsp;&nbsp;要获取转义字符串的字符。

*customEscape*  
&nbsp;&nbsp;类型：[System.Collections.Generic.ISet](http://msdn2.microsoft.com/zh-CN/library/dd412081)<[Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)>  
&nbsp;&nbsp;自定义的需要转义的字符，会在前面加上 \。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;字符的转义字符串，如果无需转义则返回原始字符。

## 备注 ##


对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），会返回原始字符。

对于某些特殊字符（\0, \, \a, \b, \f, \n, \r, \t, \v）以及自定义的字符，会返回其转义形式。

对于其它字符，会返回其十六进制转义形式（\u0000）。


## 请参见 ##

**参考**

 - [Escape 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.CharExt.Escape)
 - [CharExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.CharExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
