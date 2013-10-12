# ExceptionHelper.CheckArgumentNull 方法 (object, string) #

检查参数是否为 ``null``，如果为 ``null`` 则抛出异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void CheckArgumentNull (
		object value,
		string paramName
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要检查的参数值。

*paramName*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要检查的参数名。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。

## 请参见 ##

**参考**

 - [CheckArgumentNull 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper.CheckArgumentNull)
 - [ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
