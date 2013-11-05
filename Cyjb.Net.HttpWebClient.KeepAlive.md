# HttpWebClient.KeepAlive 属性 #

获取或设置一个值，该值指示是否与 Internet 资源建立持久性连接。

**命名空间：** [Cyjb.Net](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool KeepAlive { get; set; }

**属性值**

类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
如果对 Internet 资源的请求所包含的 ``Connection`` HTTP 标头带有 Keep-alive 这一值，则为 ``true``；否则为 ``false``。默认值为 ``true``。

## 请参见 ##

**参考**

 - [HttpWebClient 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient)
 - [Cyjb.Net 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
