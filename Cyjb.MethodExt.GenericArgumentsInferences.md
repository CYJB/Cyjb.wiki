# GenericArgumentsInferences 方法 #

根据给定的类型数组推断泛型方法的类型参数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Type[] GenericArgumentsInferences (
		MethodBase method,
		Type[] types
	)


**参数**

*method*  
&nbsp;&nbsp;类型：**System.Reflection.MethodBase**  
&nbsp;&nbsp;要推断类型参数的泛型方法。  

*types*  
&nbsp;&nbsp;类型：**System.Type[]**  
&nbsp;&nbsp;实参参数数组。  

**返回值**

&nbsp;&nbsp;类型：**System.Type[]**  
&nbsp;&nbsp;如果成功推断泛型方法的类型参数，则为类型参数数组；如果推断失败，则为 ``null``。  
