# MakeGenericMethodFromParams 方法 #

根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果构造方法的 **MethodInfo** 对象。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static MethodInfo MakeGenericMethodFromParams (
		MethodInfo method,
		Type[] types
	)


**参数**

*method*  
&nbsp;&nbsp;类型：**System.Reflection.MethodInfo**  
&nbsp;&nbsp;要进行类型参数推断的泛型方法。  

*types*  
&nbsp;&nbsp;类型：**System.Type[]**  
&nbsp;&nbsp;泛型方法的实参参数数组。  

**返回值**

&nbsp;&nbsp;类型：**System.Reflection.MethodInfo**  
&nbsp;&nbsp;一个 **MethodInfo** 对象，表示通过将当前泛型方法定义的类型参数替换为根据 *types* 推断得到的元素生成的构造方法。  
