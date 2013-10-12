# DelegateBuilder.CreateDelegate&lt;TDelegate&gt; 方法 (MethodInfo) #

创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		this MethodInfo method
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;描述委托要表示的静态或实例方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)。

**返回值**  

&nbsp;&nbsp;类型：[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo)  
&nbsp;&nbsp;指定类型的委托，表示指定的静态或实例方法。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*method* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TDelegate* 不继承 [MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
无法绑定 *method*。
 - [MissingMethodException](http://msdn2.microsoft.com/zh-CN/library/hz8wa4ce)
 : 
未找到 *TDelegate*            的 ``Invoke`` 方法。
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
# DelegateBuilder.CreateDelegate 方法 (MethodInfo) #

创建表示指定的静态或实例方法的的委托。如果是实例方法，需要将实例对象作为第一个参数；如果是静态方法，则第一个参数无效。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static MethodInvoker CreateDelegate (
		this MethodInfo method
	)


**参数**

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;描述委托要表示的静态或实例方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.MethodInvoker](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodInvoker)  
&nbsp;&nbsp;表示指定的静态或实例方法的委托。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*method* 为 ``null``。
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
