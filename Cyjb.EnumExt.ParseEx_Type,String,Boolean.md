# EnumExt.ParseEx 方法 (Type, string, bool) #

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

## 异常 ##

 - **ArgumentNullException**
 : 
*value* 为 ``null``。
 - **ArgumentException**
 : 
*enumType* 不是 **Enum**。
 - **ArgumentException**
 : 
*value* 是空字符串 ("") 或只包含空白。
 - **ArgumentException**
 : 
*value* 是一个名称，但不是为该枚举定义的命名常量之一。
 - **OverflowException**
 : 
*value* 超出 *enumType* 基础类型的范围。

## 请参见 ##

**参考**

 - [EnumExt.ParseEx 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.ParseEx)
 - [Cyjb.EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
