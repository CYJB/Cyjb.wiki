# StringExt.Escape 方法 (string) #

返回当前字符串的转义字符串。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string Escape (
		this string str
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要进行转义的字符串。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;转义后的字符串。

## 备注 ##


对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），不会发生改变。

对于某些特殊字符（\0, \, \a, \b, \f, \n, \r, \t, \v），会替换为其转义形式。

对于其它字符，会替换为其十六进制转义形式（\u0000）。


## 请参见 ##

**参考**

 - [Escape 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Escape)
 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
