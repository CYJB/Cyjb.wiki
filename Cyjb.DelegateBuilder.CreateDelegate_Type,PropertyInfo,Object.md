# CreateDelegate(Type, PropertyInfo, object) 方法 #

使用指定的第一个参数，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		PropertyInfo property,
		object firstArgument
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要创建的委托的类型。  

*property*  
&nbsp;&nbsp;类型：**System.Reflection.PropertyInfo**  
&nbsp;&nbsp;描述委托要表示的静态或实例属性的 **PropertyInfo**。  

*firstArgument*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;委托要绑定到的对象，或为 ``null``，后者表示将 *property* 视为 ``static``。  

**返回值**

&nbsp;&nbsp;类型：**System.Delegate**  
&nbsp;&nbsp;指定类型的委托，表示获取或设置指定的静态或实例属性。  
