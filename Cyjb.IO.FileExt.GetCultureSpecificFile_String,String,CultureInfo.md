# FileExt.GetCultureSpecificFile 方法 (string, string, CultureInfo) #

返回与特定区域性相关的文件名。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string GetCultureSpecificFile (
		string path,
		string fileName,
		CultureInfo culture
	)


**参数**

*path*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;文件的路径。

*fileName*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;文件的名称。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;要获取的文件的区域性信息。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;与特定区域性相关的文件名，如果不存在则为 ``null``。

## 请参见 ##

**参考**

 - [GetCultureSpecificFile 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.FileExt.GetCultureSpecificFile)
 - [FileExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.FileExt)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
