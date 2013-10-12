# ExceptionHelper.CheckFlatArray 方法 #

检查数组是否是一维数组，并具有从 ``0`` 开始的下限；如果不是，则抛出异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void CheckFlatArray (
		Array array,
		string paramName
	)


**参数**

*array*  
&nbsp;&nbsp;类型：[System.Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)  
&nbsp;&nbsp;要检查的数组。

*paramName*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;产生异常的参数名称。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*array*是多维的。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*array*的下限不为 ``0``。

## 请参见 ##

**参考**

 - [ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
