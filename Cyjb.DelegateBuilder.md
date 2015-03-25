# DelegateBuilder 类 #

提供动态构造方法、属性或字段委托的方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.DelegateBuilder](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class DelegateBuilder

**DelegateBuilder** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(object, string, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,Type)
&nbsp; 
使用指定的名称，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(object, string, Type, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,Type,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(object, string, Type, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,Type,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(FieldInfo, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Type)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(FieldInfo, Type, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Type,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示获取或设置指定的静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(FieldInfo, Type, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Type,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示获取或设置指定的静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(FieldInfo, Type, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Type,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(MethodBase, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Type)
&nbsp; 
创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(MethodBase, Type, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Type,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(MethodBase, Type, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Type,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(MethodBase, Type, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Type,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(PropertyInfo, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Type)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(PropertyInfo, Type, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Type,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示获取或设置指定的静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(PropertyInfo, Type, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Type,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示获取或设置指定的静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(PropertyInfo, Type, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Type,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type,Object)
&nbsp; 
使用指定的名称和第一个参数，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一个参数和搜索方式，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一个参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, string, Type, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Type,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(ConstructorInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_ConstructorInfo)
&nbsp; 
创建表示指定的构造函数的的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(MethodInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo)
&nbsp; 
创建表示指定的静态或实例方法的的委托。如果是实例方法，需要将实例对象作为第一个参数；


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String)
&nbsp; 
使用指定的名称，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo)
&nbsp; 
创建用于表示获取或设置指定静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示获取或设置指定的静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示获取或设置指定的静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例字段的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodBase)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase)
&nbsp; 
创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodBase, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodBase, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodBase, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodBase,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo)
&nbsp; 
创建用于表示获取或设置指定静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Object)
&nbsp; 
使用指定的第一个参数，创建用于表示获取或设置指定的静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建用于表示获取或设置指定的静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type)
&nbsp; 
使用指定的名称创建用于表示默认构造函数的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object)
&nbsp; 
使用指定的名称和第一个参数，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一参数和搜索方式，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object)
&nbsp; 
使用指定的名称和第一参数创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一参数和搜索方式，创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的延迟初始化委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateInstanceCreator](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateInstanceCreator)
&nbsp; 
创建表示指定类型的默认构造函数的的委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Wrap(Delegate, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.Wrap_Delegate,Type)
&nbsp; 
将指定的委托用指定类型的委托包装，支持对参数进行强制类型转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Wrap&lt;TDelegate&gt;(Delegate)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.Wrap_Delegate)
&nbsp; 
将指定的委托用指定类型的委托包装，支持对参数进行强制类型转换。


## 备注 ##


[DelegateBuilder](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder) 类提供的 ``CreateDelegate`` 方法，其的用法与 ``Delegate.CreateDelegate`` 完全相同，功能却大大丰富，几乎可以只依靠委托类型、反射类型和成员名称构造出任何需要的委托，省去了自己反射获取类型成员的过程。

关于对反射创建委托的效率问题，以及该类的实现原理，可以参见我的博文 [《C# 反射的委托创建器》](http://www.cnblogs.com/cyjb/archive/p/DelegateBuilder.html)。


## 示例 ##

一下是一些简单的示例，很容易构造出需要的委托。

	class Program {
		public delegate void MyDelegate(params int[] args);
		public static void TestMethod(int value) { }
		public void TestMethod(uint value) { }
		public static void TestMethod{T}(params T[] arg) { }
		static void Main(string[] args) {
			Type type = typeof(Program);
			Action<int> m1 = type.CreateDelegate<Action<int>>("TestMethod");
			m1(10);
			Program p = new Program();
			Action<Program, uint> m2 = type.CreateDelegate<Action<Program, uint>>("TestMethod");
			m2(p, 10);
			Action<object, uint} m3 = type.CreateDelegate<Action<object, uint>>("TestMethod");
			m3(p, 10);
			Action<uint} m4 = type.CreateDelegate<Action<uint>>("TestMethod", p);
			m4(10);
			MyDelegate m5 = type.CreateDelegate<MyDelegate>("TestMethod");
			m5(0, 1, 2);
		}
	}



## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 反射的委托创建器》](http://www.cnblogs.com/cyjb/archive/p/DelegateBuilder.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
