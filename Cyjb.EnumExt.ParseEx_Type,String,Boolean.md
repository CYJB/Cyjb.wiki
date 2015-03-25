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
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;枚举类型。

*value*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;包含要转换的值或名称的字符串。

*ignoreCase*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;``true`` 为忽略大小写；``false`` 为考虑大小写。

**返回值**  

&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;*enumType* 类型的对象，其值由 *value* 表示。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*enumType* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*enumType* 不是 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value* 是空字符串 ("") 或只包含空白。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value* 是一个名称或描述，但不是为该枚举定义的命名常量之一。
 - [OverflowException](http://msdn2.microsoft.com/zh-CN/library/41ktf3wy)
 : 
*value* 超出 *enumType*基础类型的范围。

## 请参见 ##

**参考**

 - [ParseEx 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.ParseEx)
 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
