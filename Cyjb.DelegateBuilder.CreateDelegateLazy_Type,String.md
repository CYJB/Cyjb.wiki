# CreateDelegateLazy&lt;TDelegate&gt;(Type, string) 方法 #

使用指定的名称创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不相同。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Lazy<TDelegate> CreateDelegateLazy<TDelegate> (
		Type target,
		string memberName
	)


**类型参数**

TDelegate : 要创建的委托的类型。

**参数**

*target*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;表示实现成员的类的 **Type**。  

*memberName*  
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;委托要表示的成员的名称。  

**返回值**

&nbsp;&nbsp;类型：**System.Lazy{`&lt;TDelegate&gt;**  
&nbsp;&nbsp;指定类型的委托，表示指定的静态或实例成员。  
