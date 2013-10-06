# ChangeType(object, Type) 方法 #

返回指定类型的对象，其值等效于指定对象。 对可空类型、枚举和用户自定义隐式类型转换提供支持。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static object ChangeType (
		object value,
		Type conversionType
	)


**参数**

*value*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;要转换的对象。  

*conversionType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要返回的对象的类型。  

**返回值**

&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;一个对象，其类型为 *conversionType*，并且其值等效于 *value*。  
