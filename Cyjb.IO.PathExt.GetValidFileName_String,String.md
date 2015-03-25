# PathExt.GetValidFileName 方法 (string, string) #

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
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要获取的文件名。

*replaceStr*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要替换文件名中的无效字符的字符串。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;得到的有效文件名。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*fileName* 为 ``null``。

## 请参见 ##

**参考**

 - [GetValidFileName 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidFileName)
 - [PathExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
