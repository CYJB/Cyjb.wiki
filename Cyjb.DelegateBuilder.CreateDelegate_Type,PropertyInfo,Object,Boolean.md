# DelegateBuilder.CreateDelegate 方法 (Type, PropertyInfo, object, bool) #

使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		PropertyInfo property,
		object firstArgument,
		bool throwOnBindFailure
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要创建的委托的类型。

*property*  
&nbsp;&nbsp;类型：**System.Reflection.PropertyInfo**  
&nbsp;&nbsp;描述委托要表示的静态或实例属性的 
**PropertyInfo**。

*firstArgument*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;委托要绑定到的对象，或为 
``null``，后者表示将 
*property* 视为 
``static``。

*throwOnBindFailure*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;为 
``true``，表示无法绑定 
*property* 时引发异常；否则为 
``false``。

**返回值**

&nbsp;&nbsp;类型：**System.Delegate**  
&nbsp;&nbsp;指定类型的委托，表示获取或设置指定的静态或实例属性。

## 异常 ##

 - **ArgumentNullException**
 : 
*type* 为 
``null``。
 - **ArgumentNullException**
 : 
*property* 为 
``null``。
 - **ArgumentException**
 : 
*type* 不继承
**MulticastDelegate**。
 - **ArgumentException**
 : 
不能绑定 
*property* 且 
*throwOnBindFailure* 为 
``true``。
 - **MissingMethodException**
 : 
未找到 
*type*            的 
``Invoke`` 方法。
 - **MethodAccessException**
 : 
调用方无权访问
*property*。

## 请参见 ##

 - [DelegateBuilder.CreateDelegate&lt;TDelegate&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [Cyjb.DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
