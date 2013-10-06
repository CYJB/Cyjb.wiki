# CreateDelegate(Type, MethodInfo, bool) 方法 #

使用针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate CreateDelegate (
		Type type,
		MethodInfo method,
		bool throwOnBindFailure
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要创建的委托的类型。  

*method*  
&nbsp;&nbsp;类型：**System.Reflection.MethodInfo**  
&nbsp;&nbsp;描述委托要表示的静态或实例方法的 **MethodInfo**。  

*throwOnBindFailure*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *method* 时引发异常；否则为 ``false``。  

**返回值**

&nbsp;&nbsp;类型：**System.Delegate**  
&nbsp;&nbsp;指定类型的委托，表示指定的静态或实例方法。  
