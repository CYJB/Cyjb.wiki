# CreateDelegate&lt;TDelegate&gt;(ConstructorInfo) 方法 #

创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate CreateDelegate<TDelegate> (
		ConstructorInfo ctor
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*ctor*  
&nbsp;&nbsp;类型：**System.Reflection.ConstructorInfo**  
&nbsp;&nbsp;描述委托要表示的构造函数的 **ConstructorInfo**。  

**返回值**

&nbsp;&nbsp;类型：**TDelegate**  
&nbsp;&nbsp;指定类型的委托，表示指定的构造函数。  
# CreateDelegate(ConstructorInfo) 方法 #

创建表示指定的构造函数的的委托。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static InstanceCreator CreateDelegate (
		ConstructorInfo ctor
	)


**参数**

*ctor*  
&nbsp;&nbsp;类型：**System.Reflection.ConstructorInfo**  
&nbsp;&nbsp;描述委托要表示的构造函数的 **ConstructorInfo**。  

**返回值**

&nbsp;&nbsp;类型：**Cyjb.InstanceCreator**  
&nbsp;&nbsp;表示指定的构造函数的委托。  
