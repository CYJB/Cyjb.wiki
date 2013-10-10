# MethodExt.GenericArgumentsInferences 方法  #

根据给定的类型数组推断泛型方法的类型参数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Type[] GenericArgumentsInferences (
		this MethodBase method,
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

## 异常 ##

 - **InvalidOperationException**
 : 
当前 **MethodBase** 不表示泛型方法定义。也就是说，**IsGenericMethodDefinition** 返回 ``false``。
 - **ArgumentNullException**
 : 
*method* 为 ``null``。
 - **ArgumentNullException**
 : 
*types* 为 ``null``。

## 请参见 ##

**参考**

 - [Cyjb.MethodExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
