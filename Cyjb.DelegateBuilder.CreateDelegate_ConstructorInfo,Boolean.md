# CreateDelegate&lt;TDelegate&gt;(ConstructorInfo, bool) 方法 #

使用针对绑定失败的指定行为，创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		ConstructorInfo ctor,
		bool throwOnBindFailure
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*ctor*  
&nbsp;&nbsp;类型：**System.Reflection.ConstructorInfo**  
&nbsp;&nbsp;描述委托要表示的构造函数的 **ConstructorInfo**。  

*throwOnBindFailure*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;为 ``true``，表示无法绑定 *ctor* 时引发异常；否则为 ``false``。  

**返回值**

&nbsp;&nbsp;类型：**TDelegate**  
&nbsp;&nbsp;指定类型的委托，表示指定的构造函数。  
