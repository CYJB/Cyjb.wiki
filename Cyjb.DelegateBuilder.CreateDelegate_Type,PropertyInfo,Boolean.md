# CreateDelegate(Type, PropertyInfo, bool) 方法 #

使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。如果是实例属性，需要将实例对象作为委托的第一个参数。如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		PropertyInfo property,
		bool throwOnBindFailure
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要创建的委托的类型。  

*property*  
&nbsp;&nbsp;类型：**System.Reflection.PropertyInfo**  
&nbsp;&nbsp;描述委托要表示的静态或实例属性的 **PropertyInfo**。  

*throwOnBindFailure*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *property* 时引发异常；否则为 ``false``。  

**返回值**

&nbsp;&nbsp;类型：**System.Delegate**  
&nbsp;&nbsp;指定类型的委托，表示获取或设置指定的静态或实例属性。  
