# ExceptionHelper.NotGenericMethodDefinition 方法  #

返回不表示泛型方法定义的异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static InvalidOperationException NotGenericMethodDefinition (
		MethodBase method,
		string operatorName
	)


**参数**

*method*  
&nbsp;&nbsp;类型：**System.Reflection.MethodBase**  
&nbsp;&nbsp;不是泛型方法的方法。

*operatorName*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;产生异常的操作名。

**返回值**

&nbsp;&nbsp;类型：**System.InvalidOperationException**  
&nbsp;&nbsp;**InvalidOperationException** 对象。

## 请参见 ##

**参考**

 - [Cyjb.ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
