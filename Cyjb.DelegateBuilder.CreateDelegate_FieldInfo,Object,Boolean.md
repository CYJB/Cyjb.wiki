# DelegateBuilder.CreateDelegate&lt;TDelegate&gt; 方法 (FieldInfo, object, bool) #

使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		this FieldInfo field,
		object firstArgument,
		bool throwOnBindFailure
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*field*  
&nbsp;&nbsp;类型：**System.Reflection.FieldInfo**  
&nbsp;&nbsp;描述委托要表示的静态或实例字段的 **PropertyInfo**。

*firstArgument*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;委托要绑定到的对象，或为 ``null``，后者表示将 *field* 视为 ``static``。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *field* 时引发异常；否则为 ``false``。

**返回值**  

&nbsp;&nbsp;类型：[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Object,Boolean)  
&nbsp;&nbsp;指定类型的委托，表示获取或设置指定的静态或实例字段。

## 异常 ##

 - **ArgumentNullException**
 : 
*field* 为 ``null``。
 - **ArgumentException**
 : 
*TDelegate* 不继承**MulticastDelegate**。
 - **ArgumentException**
 : 
不能绑定 *field* 且 *throwOnBindFailure* 为 ``true``。
 - **MissingMethodException**
 : 
未找到 *TDelegate*            的 ``Invoke`` 方法。
 - **MethodAccessException**
 : 
调用方无权访问*field*。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
