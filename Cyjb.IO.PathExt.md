# PathExt 类 #

对包含文件或目录路径信息的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 实例执行操作。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.IO.PathExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class PathExt

**PathExt** 类公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[InvalidFileNameChars](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.InvalidFileNameChars)
&nbsp; 
获取在文件名中无效的字符集合。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[InvalidPathChars](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.InvalidPathChars)
&nbsp; 
获取在路径中无效的字符集合。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetValidFileName(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidFileName_String)
&nbsp; 
返回有效的文件名，文件名中的无效字符会被直接删去。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetValidFileName(string, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidFileName_String,String)
&nbsp; 
返回有效的文件名，文件名中的无效字符会被替换成给定的字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetValidPath(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidPath_String)
&nbsp; 
返回有效的路径，路径中的无效字符会被直接删去。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetValidPath(string, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.GetValidPath_String,String)
&nbsp; 
返回有效的路径，路径中的无效字符会被替换成给定的字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsValidFileName](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.IsValidFileName)
&nbsp; 
检查指定文件名是否包含无效的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsValidPath](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.PathExt.IsValidPath)
&nbsp; 
检查指定路径是否包含无效的字符。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
