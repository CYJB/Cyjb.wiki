# StringExt.Unescape 方法 (string, ISet&lt;Char&gt;) #

将字符串中的转义字符转换为原始的字符。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string Unescape (
		this string str,
		ISet<Char> customEscape
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要转换的字符串。

*customEscape*  
&nbsp;&nbsp;类型：[System.Collections.Generic.ISet](http://msdn2.microsoft.com/zh-CN/library/dd412081)<[Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)>  
&nbsp;&nbsp;自定义的转义字符，会在前面加上 \。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;转换后的字符串。

## 备注 ##


对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），不会发生改变。

对于特殊字符的转义（\0, \, \a, \b, \f, \n, \r, \t, \v）以及自定义的字符，会替换为其原始字符。

对于 Unicode 转义（\u, \U 和 \x），会替换为相应字符。


## 请参见 ##

**参考**

 - [Unescape 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Unescape)
 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
