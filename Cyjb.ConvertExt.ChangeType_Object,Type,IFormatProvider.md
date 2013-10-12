# ConvertExt.ChangeType 方法 (object, Type, IFormatProvider) #

返回指定类型的对象，其值等效于指定对象。参数提供区域性特定的格式设置信息。支持可空类型、枚举和用户自定义类型转换。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static object ChangeType (
		object value,
		Type conversionType,
		IFormatProvider provider
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要转换的对象。

*conversionType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要返回的对象的类型。

*provider*  
&nbsp;&nbsp;类型：[System.IFormatProvider](http://msdn2.microsoft.com/zh-CN/library/efh2ww9y)  
&nbsp;&nbsp;一个提供区域性特定的格式设置信息的对象。

**返回值**  

&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;一个对象，其类型为 *conversionType*，并且其值等效于 *value*。

## 请参见 ##

**参考**

 - [ChangeType 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ConvertExt.ChangeType)
 - [ConvertExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ConvertExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
