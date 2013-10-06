# GetCultureSpecificFile(string, string) 方法 #

返回与当前区域性相关的文件名。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string GetCultureSpecificFile (
		string path,
		string fileName
	)


**参数**

*path*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;文件的路径。  

*fileName*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;文件的名称。  

**返回值**

&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;与当前区域性相关的文件名，如果不存在则为 ``null``。  
