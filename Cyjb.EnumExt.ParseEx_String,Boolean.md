# EnumExt.ParseEx&lt;TEnum&gt; 方法 (string, bool) #

将一个或多个枚举常数的名称、描述或数字值的字符串表示转换成等效的枚举对象。一个参数指定该操作是否区分大小写。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TEnum ParseEx<TEnum> (
		string value,
		bool ignoreCase
	)


**类型参数**

TEnum : 要获取枚举对象的枚举类型。

**参数**

*value*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;包含要转换的值或名称的字符串。

*ignoreCase*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;``true`` 为忽略大小写；``false`` 为考虑大小写。

**返回值**  

&nbsp;&nbsp;类型：[TEnum](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.ParseEx_String,Boolean)  
&nbsp;&nbsp;*TEnum* 类型的对象，其值由 *value* 表示。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TEnum* 不是 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value* 是空字符串 ("") 或只包含空白。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value* 是一个名称或描述，但不是为该枚举定义的命名常量之一。
 - [OverflowException](http://msdn2.microsoft.com/zh-CN/library/41ktf3wy)
 : 
*value* 超出 *TEnum* 基础类型的范围。

## 请参见 ##

**参考**

 - [ParseEx 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.ParseEx)
 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
