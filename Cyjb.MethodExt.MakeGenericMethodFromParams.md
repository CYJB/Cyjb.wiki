# MethodExt.MakeGenericMethodFromParams 方法  #

根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果构造方法的 **MethodInfo** 对象。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static MethodInfo MakeGenericMethodFromParams (
		this MethodInfo method,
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
 - **ArgumentException**
 : 
不能从 *types* 推断得到类型参数。
 - **ArgumentException**
 : 
根据 *types*            推断出来的类型参数中的某个元素不满足为当前泛型方法定义的相应类型参数指定的约束。

## 请参见 ##

**参考**

 - [Cyjb.MethodExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
