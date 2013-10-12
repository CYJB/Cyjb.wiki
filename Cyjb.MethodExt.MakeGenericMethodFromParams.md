# MethodExt.MakeGenericMethodFromParams 方法 #

根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果构造方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5) 对象。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static MethodInfo MakeGenericMethodFromParams (
		this MethodInfo method,
		Type[] types
	)


**参数**

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;要进行类型参数推断的泛型方法。

*types*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)[]  
&nbsp;&nbsp;泛型方法的实参参数数组。

**返回值**  

&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;一个 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5) 对象，表示通过将当前泛型方法定义的类型参数替换为根据 *types* 推断得到的元素生成的构造方法。

## 异常 ##

 - [InvalidOperationException](http://msdn2.microsoft.com/zh-CN/library/2asft85a)
 : 
当前 [MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf) 不表示泛型方法定义。也就是说，[IsGenericMethodDefinition](http://msdn2.microsoft.com/zh-CN/library/zh93zhhd) 返回 ``false``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*method* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*types* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
不能从 *types* 推断得到类型参数。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
根据 *types*            推断出来的类型参数中的某个元素不满足为当前泛型方法定义的相应类型参数指定的约束。

## 请参见 ##

**参考**

 - [MethodExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
