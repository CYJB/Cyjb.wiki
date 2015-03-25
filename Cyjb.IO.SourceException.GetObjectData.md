# SourceException.GetObjectData 方法 #

使用将目标对象序列化所需的数据填充 [SerializationInfo](http://msdn2.microsoft.com/zh-CN/library/a9b6042e)。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void GetObjectData (
		SerializationInfo info,
		StreamingContext context
	)


**参数**

*info*  
&nbsp;&nbsp;类型：[System.Runtime.Serialization.SerializationInfo](http://msdn2.microsoft.com/zh-CN/library/a9b6042e)  
&nbsp;&nbsp;要填充数据的 [SerializationInfo](http://msdn2.microsoft.com/zh-CN/library/a9b6042e)。

*context*  
&nbsp;&nbsp;类型：[System.Runtime.Serialization.StreamingContext](http://msdn2.microsoft.com/zh-CN/library/t16abws5)  
&nbsp;&nbsp;此序列化的目标。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*info* 为 ``null``。

## 请参见 ##

**参考**

 - [SourceException 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceException)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
