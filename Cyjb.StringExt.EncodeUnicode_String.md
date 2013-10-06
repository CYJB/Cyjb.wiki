# EncodeUnicode(string) 方法 #

将字符串中不可显示字符（0x00~0x1F,0x7F之后）转义为 \\u 形式，其中十六进制以大写字母形式输出。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string EncodeUnicode (
		string str
	)


**参数**

*str*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;要转换的字符串。  

**返回值**

&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;转换后的字符串。  
