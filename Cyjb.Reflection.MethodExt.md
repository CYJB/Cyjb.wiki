# MethodExt 类 #

提供 [MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf) 及其子类的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Reflection.MethodExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt)

**命名空间：** [Cyjb.Reflection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class MethodExt

**MethodExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GenericArgumentsInferences(MethodBase, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.GenericArgumentsInferences_MethodBase,Type[])
&nbsp; 
根据给定的方法实参类型数组推断泛型方法的泛型类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GenericArgumentsInferences(MethodBase, Type[], MethodArgumentsOption)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.GenericArgumentsInferences_MethodBase,Type[],MethodArgumentsOption)
&nbsp; 
根据给定的方法实参类型数组推断泛型方法的泛型类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetParametersNoCopy](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.GetParametersNoCopy)
&nbsp; 
返回当前方法的参数列表，而不会复制参数列表。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetParameterTypes](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.GetParameterTypes)
&nbsp; 
返回当前方法的参数类型列表。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetParameterTypesWithReturn](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.GetParameterTypesWithReturn)
&nbsp; 
返回当前方法的参数类型列表，那么最后一个类型表示返回值类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsParamArray](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.IsParamArray)
&nbsp; 
获取当前参数是否是 params 参数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[MakeGenericMethodFromParamTypes(MethodInfo, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.MakeGenericMethodFromParamTypes_MethodInfo,Type[])
&nbsp; 
根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果封闭构造方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5) 对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[MakeGenericMethodFromParamTypes(MethodInfo, Type[], MethodArgumentsOption)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.MethodExt.MakeGenericMethodFromParamTypes_MethodInfo,Type[],MethodArgumentsOption)
&nbsp; 
根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果封闭构造方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5) 对象。


## 请参见 ##

**参考**

 - [Cyjb.Reflection 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
