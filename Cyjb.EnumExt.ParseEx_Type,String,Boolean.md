# ParseEx(Type, string, bool) 方法 #

将一个或多个枚举常数的名称、描述或数字值的字符串表示转换成等效的枚举对象。一个参数指定该操作是否区分大小写。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static object ParseEx (
		Type enumType,
		string value,
		bool ignoreCase
	)


**参数**

*enumType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;枚举类型。  

*value*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;包含要转换的值或名称的字符串。  

*ignoreCase*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;若要忽略大小写则为 ``true``；否则为 ``false``。  

**返回值**

&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;*enumType* 类型的对象，其值由 *value* 表示。  
