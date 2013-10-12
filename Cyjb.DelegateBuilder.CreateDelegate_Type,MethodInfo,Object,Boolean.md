# DelegateBuilder.CreateDelegate 方法 (Type, MethodInfo, object, bool) #

使用指定的第一个参数和针对绑定失败的指定行为，创建表示指定的静态或实例方法的指定类型的委托。 支持参数的强制类型转换，参数声明可以与实际类型不同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		MethodInfo method,
		object firstArgument,
		bool throwOnBindFailure
	)


**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要创建的委托的类型。

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;描述委托要表示的静态或实例方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)。

*firstArgument*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;委托要绑定到的对象，或为 ``null``，后者表示将 *method* 视为 ``static``。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *method* 时引发异常；否则为 ``false``。

**返回值**  

&nbsp;&nbsp;类型：[System.Delegate](http://msdn2.microsoft.com/zh-CN/library/y22acf51)  
&nbsp;&nbsp;指定类型的委托，表示指定的静态或实例方法。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*type* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*method* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*type* 不继承[MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
无法绑定 *method*            且 *throwOnBindFailure* 为 ``true``。
 - [MissingMethodException](http://msdn2.microsoft.com/zh-CN/library/hz8wa4ce)
 : 
未找到 *type*            的 ``Invoke`` 方法。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问*method*。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
