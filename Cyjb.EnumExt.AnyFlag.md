# EnumExt.AnyFlag 方法 #

确定当前实例中是否设置了一个或多个位域中的任何一个。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool AnyFlag (
		this Enum baseEnum,
		Enum value
	)


**参数**

*baseEnum*  
&nbsp;&nbsp;类型：[System.Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)  
&nbsp;&nbsp;当前枚举实例。

*value*  
&nbsp;&nbsp;类型：[System.Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)  
&nbsp;&nbsp;一个枚举值。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果在 *value* 中设置的位域的任意一个也在当前实例中进行了设置，则为 ``true``；否则为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*baseEnum* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。

## 请参见 ##

**参考**

 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
