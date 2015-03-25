# PathExt.GetValidPath 方法 (string) #

返回有效的路径，路径中的无效字符会被直接删去。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string GetValidPath (
		string path
	)


**参数**

*path*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要获取的路径。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;得到的有效路径。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*path* 为 ``null``。

## 请参见 ##

**参考**

 - [GetValidPath 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidPath)
 - [PathExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
