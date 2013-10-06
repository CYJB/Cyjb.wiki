# GetValidFileName(string, string) 方法 #

返回有效的文件名，文件名中的无效字符会被替换成给定的字符串。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string GetValidFileName (
		string fileName,
		string replaceStr
	)


**参数**

*fileName*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;要获取的文件名。  

*replaceStr*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;要替换文件名中的无效字符的字符串。  

**返回值**

&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;得到的有效文件名。  
