# DelegateBuilder.CreateDelegate 方法 (Type, Type, string, object, BindingFlags, bool) #

使用指定的名称、第一个参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		Type target,
		string memberName,
		object firstArgument,
		BindingFlags bindingAttr,
		bool throwOnBindFailure
	)


**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要创建的委托的类型。

*target*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;表示实现成员的类的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。

*memberName*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;委托要表示的成员的名称。

*firstArgument*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;委托要绑定到的对象，或为 ``null``，后者表示将 *memberName* 视为 ``static``。

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;一个位屏蔽，由一个或多个指定搜索执行方式的 [BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 组成。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *memberName* 时引发异常；否则为 ``false``。

**返回值**  

&nbsp;&nbsp;类型：[System.Delegate](http://msdn2.microsoft.com/zh-CN/library/y22acf51)  
&nbsp;&nbsp;指定类型的委托，表示指定的静态或实例成员。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*type* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*target* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*memberName* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*type* 不继承[MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*target* 是一个开放式泛型类型。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
无法绑定 *memberName*            且 *throwOnBindFailure* 为 ``true``。
 - [MissingMethodException](http://msdn2.microsoft.com/zh-CN/library/hz8wa4ce)
 : 
未找到 *type*            的 ``Invoke`` 方法。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问成员。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
