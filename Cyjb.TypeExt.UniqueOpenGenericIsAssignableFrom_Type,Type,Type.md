# TypeExt.UniqueOpenGenericIsAssignableFrom 方法 (Type, Type, Type) #

确定当前的开放泛型类型的实例是否可以从指定 
**Type** 的实例唯一分配，并返回唯一相应的封闭泛型类型。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool UniqueOpenGenericIsAssignableFrom (
		Type type,
		Type fromType,
		out Type closedType
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要判断的开放泛型类型。

*fromType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要与当前类型进行比较的类型。

*closedType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;如果可以唯一分配到开放泛型类型，则返回相应的封闭泛型类型；否则返回 
``null``。

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果当前的开放泛型类型可以从 
*fromType* 的实例唯一分配，则为 
``true``；否则为 
``false``。

## 请参见 ##

 - [TypeExt.UniqueOpenGenericIsAssignableFrom 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt.UniqueOpenGenericIsAssignableFrom)
 - [Cyjb.TypeExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
