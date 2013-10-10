# ExceptionHelper.EnumTypeDoesNotMatch 方法  #

返回枚举参数类型不匹配的异常。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ArgumentException EnumTypeDoesNotMatch (
		string paramName,
		Type argType,
		Type baseType
	)


**参数**

*paramName*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;产生异常的参数名称。

*argType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;参数类型。

*baseType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;基类型。

**返回值**

&nbsp;&nbsp;类型：**System.ArgumentException**  
&nbsp;&nbsp;**ArgumentException** 对象。

## 请参见 ##

**参考**

 - [Cyjb.ExceptionHelper 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ExceptionHelper)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
