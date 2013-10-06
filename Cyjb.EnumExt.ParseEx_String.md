# ParseEx&lt;TEnum&gt;(string) 方法 #

将一个或多个枚举常数的名称、描述或数字值的字符串表示转换成等效的枚举对象。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TEnum ParseEx<TEnum> (
		string value
	)


**类型参数**

TEnum : 要获取枚举对象的枚举类型。

**参数**

*value*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;包含要转换的值或名称的字符串。  

**返回值**

&nbsp;&nbsp;类型：**TEnum**  
&nbsp;&nbsp; 类型的对象，其值由 *value* 表示。  
