# DelegateBuilder.CreateDelegate&lt;TDelegate&gt; 方法 (PropertyInfo, object, bool) #

使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示获取或设置指定的静态或实例属性的指定类型的委托。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		this PropertyInfo property,
		object firstArgument,
		bool throwOnBindFailure
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*property*  
&nbsp;&nbsp;类型：[System.Reflection.PropertyInfo](http://msdn2.microsoft.com/zh-CN/library/8z852kf5)  
&nbsp;&nbsp;描述委托要表示的静态或实例属性的 [PropertyInfo](http://msdn2.microsoft.com/zh-CN/library/8z852kf5)。

*firstArgument*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;如果是实例属性，则作为委托要绑定到的对象；否则将作为属性的第一个参数。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *property* 时引发异常；否则为 ``false``。

**返回值**  

&nbsp;&nbsp;类型：[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Object,Boolean)  
&nbsp;&nbsp;指定类型的委托，表示获取或设置指定的静态或实例属性。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*property* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TDelegate* 不是委托类型。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
无法绑定 *property* 且 *throwOnBindFailure* 为 ``true``。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问 *property*。

## 备注 ##

如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
