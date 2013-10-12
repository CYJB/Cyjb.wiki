# DelegateBuilder.CreateDelegate&lt;TDelegate&gt; 方法 (ConstructorInfo) #

创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		this ConstructorInfo ctor
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*ctor*  
&nbsp;&nbsp;类型：[System.Reflection.ConstructorInfo](http://msdn2.microsoft.com/zh-CN/library/b89d2dac)  
&nbsp;&nbsp;描述委托要表示的构造函数的 [ConstructorInfo](http://msdn2.microsoft.com/zh-CN/library/b89d2dac)。

**返回值**  

&nbsp;&nbsp;类型：[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_ConstructorInfo)  
&nbsp;&nbsp;指定类型的委托，表示指定的构造函数。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*ctor* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TDelegate* 不继承 [MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
无法绑定 *ctor*。
 - [MissingMethodException](http://msdn2.microsoft.com/zh-CN/library/hz8wa4ce)
 : 
未找到 *TDelegate*            的 ``Invoke`` 方法。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问*ctor*。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
# DelegateBuilder.CreateDelegate 方法 (ConstructorInfo) #

创建表示指定的构造函数的的委托。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static InstanceCreator CreateDelegate (
		this ConstructorInfo ctor
	)


**参数**

*ctor*  
&nbsp;&nbsp;类型：[System.Reflection.ConstructorInfo](http://msdn2.microsoft.com/zh-CN/library/b89d2dac)  
&nbsp;&nbsp;描述委托要表示的构造函数的 [ConstructorInfo](http://msdn2.microsoft.com/zh-CN/library/b89d2dac)。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.InstanceCreator](https://github.com/CYJB/Cyjb/wiki/Cyjb.InstanceCreator)  
&nbsp;&nbsp;表示指定的构造函数的委托。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*ctor* 为 ``null``。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问*ctor*。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
