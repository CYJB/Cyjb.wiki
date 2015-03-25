# DelegateBuilder.CreateDelegateLazy&lt;TDelegate&gt; 方法 (Type, string, object, BindingFlags, bool) #

使用指定的名称、第一参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的延迟初始化委托。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Lazy<TDelegate> CreateDelegateLazy<TDelegate> (
		this Type type,
		string name,
		object firstArgument,
		BindingFlags bindingAttr,
		bool throwOnBindFailure
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要从中查找成员的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。

*name*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;委托要表示的成员的名称。

*firstArgument*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;如果是实例方法（非构造函数），则作为委托要绑定到的对象；否则将作为方法的第一个参数。

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;一个位屏蔽，由一个或多个指定搜索执行方式的 [BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 组成。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *name* 时引发异常；否则为 ``false``。

**返回值**  

&nbsp;&nbsp;类型：[System.Lazy](http://msdn2.microsoft.com/zh-CN/library/dd642331)<[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object,BindingFlags,Boolean)>  
&nbsp;&nbsp;指定类型的延迟初始化委托，表示指定的静态或实例成员。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*type* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*name* 为 ``null`` 或空字符串。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TDelegate* 不是委托类型。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*type* 是一个开放泛型类型。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
找不到名为 *name* 的类型成员且 *throwOnBindFailure* 为 ``true``。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问成员。

## 备注 ##

如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。支持参数的强制类型转换，参数声明可以与实际类型不同。按照方法、属性、字段的顺序查找匹配的成员，也可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。

## 请参见 ##

**参考**

 - [CreateDelegateLazy 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
