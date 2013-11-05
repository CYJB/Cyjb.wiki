# HttpWebClient.GetWebRequest 方法 #

为指定资源返回一个 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 对象。

**命名空间：** [Cyjb.Net](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected WebRequest GetWebRequest (
		Uri address
	)


**参数**

*address*  
&nbsp;&nbsp;类型：[System.Uri](http://msdn2.microsoft.com/zh-CN/library/txt7706a)  
&nbsp;&nbsp;一个 [Uri](http://msdn2.microsoft.com/zh-CN/library/txt7706a)，用于标识要请求的资源。

**返回值**  

&nbsp;&nbsp;类型：[System.Net.WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd)  
&nbsp;&nbsp;一个新的 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 对象，用于指定的资源。

## 请参见 ##

**参考**

 - [HttpWebClient 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient)
 - [Cyjb.Net 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
