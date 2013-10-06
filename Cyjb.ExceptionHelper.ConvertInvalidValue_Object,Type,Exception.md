# ConvertInvalidValue(object, Type, Exception) 方法 #

返回转换无效的异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static InvalidCastException ConvertInvalidValue (
		object value,
		Type type,
		Exception innerException
	)


**参数**

*value*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;无效的值。  

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要转换到的类型。  

*innerException*  
&nbsp;&nbsp;类型：**System.Exception**  
&nbsp;&nbsp;内部异常。  

**返回值**

&nbsp;&nbsp;类型：**System.InvalidCastException**  
&nbsp;&nbsp;**InvalidCastException** 对象。  
