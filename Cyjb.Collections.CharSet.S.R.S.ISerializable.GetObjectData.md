# CharSet.ISerializable.GetObjectData 方法  #

使用将目标对象序列化所需的数据填充 **SerializationInfo**。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void ISerializable.GetObjectData (
		SerializationInfo info,
		StreamingContext context
	)


**参数**

*info*  
&nbsp;&nbsp;类型：**System.Runtime.Serialization.SerializationInfo**  
&nbsp;&nbsp;要填充数据的 **SerializationInfo**。

*context*  
&nbsp;&nbsp;类型：**System.Runtime.Serialization.StreamingContext**  
&nbsp;&nbsp;此序列化的目标。

**实现**

**ISerializable.GetObjectData(SerializationInfo, StreamingContext) 方法**

## 异常 ##

 - **SecurityException**
 : 
调用方没有所要求的权限。
 - **ArgumentNullException**
 : 
info 参数为 ``null``。

## 请参见 ##

**参考**

 - [Cyjb.Collections.CharSet 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
