# StringExt.EncodeUnicode 方法 (string, bool) #

将字符串中不可显示字符（0x00~0x1F, 0x7F之后）转义为 \\u 形式。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string EncodeUnicode (
		this string str,
		bool upperCase
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要转换的字符串。

*upperCase*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;是否以大写字母形式输出十六进制。如果为 ``true`` 则是以大写字母形式输出十六进制，否则以小写字母形式输出。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;转换后的字符串。

## 请参见 ##

**参考**

 - [EncodeUnicode 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.EncodeUnicode)
 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
