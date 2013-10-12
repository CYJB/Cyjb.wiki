# ExceptionHelper.CannotInferGenericArguments 方法 #

返回未能推导类型参数的异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ArgumentException CannotInferGenericArguments (
		string paramName,
		MethodBase method
	)


**参数**

*paramName*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;产生异常的参数名称。

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf)  
&nbsp;&nbsp;未能推导参数的方法。

**返回值**  

&nbsp;&nbsp;类型：[System.ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)  
&nbsp;&nbsp;[ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114) 对象。

## 请参见 ##

**参考**

 - [ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
