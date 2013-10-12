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
[CreateDelegate(Type, object, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Object,String)
&nbsp; 
使用指定的实例和名称创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, object, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Object,String,BindingFlags)
&nbsp; 
使用指定的实例、名称和搜索方式，创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, object, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Object,String,BindingFlags,Boolean)
&nbsp; 
使用指定的实例、名称、搜索方式和针对绑定失败的指定行为，创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,FieldInfo)
&nbsp; 
创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, FieldInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,FieldInfo,Object)
&nbsp; 
使用指定的第一个参数创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, FieldInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,FieldInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, FieldInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,FieldInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,PropertyInfo)
&nbsp; 
创建用于表示获取或设置指定静态或实例属性的指定类型的委托。如果是实例属性，需要将实例对象作为委托的第一个参数。如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, PropertyInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,PropertyInfo,Object)
&nbsp; 
使用指定的第一个参数，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, PropertyInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,PropertyInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,PropertyInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。如果是实例属性，需要将实例对象作为委托的第一个参数。如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String,Object)
&nbsp; 
使用指定的名称和第一个参数，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一个参数和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一个参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, Type, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,Type,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, ConstructorInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,ConstructorInfo)
&nbsp; 
创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, ConstructorInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,ConstructorInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, MethodInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,MethodInfo)
&nbsp; 
创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, MethodInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,MethodInfo,Object)
&nbsp; 
使用指定的第一个参数创建表示指定的静态或实例方法的指定类型的委托。 支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, MethodInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,MethodInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示指定的静态或实例方法的指定类型的委托。 支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate(Type, MethodInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,MethodInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不同。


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
创建表示指定的静态或实例方法的的委托。如果是实例方法，需要将实例对象作为第一个参数；如果是静态方法，则第一个参数无效。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String)
&nbsp; 
使用指定的实例和名称，创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,BindingFlags)
&nbsp; 
使用指定的实例、名称和搜索方式，创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(object, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Object,String,BindingFlags,Boolean)
&nbsp; 
使用指定的实例、名称、搜索方式和针对绑定失败的指定行为，创建用于表示实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo)
&nbsp; 
创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Object)
&nbsp; 
使用指定的第一个参数创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(FieldInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_FieldInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例字段的指定类型的委托。 如果委托具有返回值，则认为是获取字段，否则认为是设置字段。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo)
&nbsp; 
创建用于表示获取或设置指定静态或实例属性的指定类型的委托。如果是实例属性，需要将实例对象作为委托的第一个参数。如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Object)
&nbsp; 
使用指定的第一个参数，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示获取或设置指定的静态或实例属性的指定类型的委托。 如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_PropertyInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示获取或设置指定静态或实例属性的指定类型的委托。如果是实例属性，需要将实例对象作为委托的第一个参数。如果委托具有返回值，则认为是获取属性，否则认为是设置属性。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object)
&nbsp; 
使用指定的名称和第一个参数，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一个参数和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一个参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(Type, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_Type,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(ConstructorInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_ConstructorInfo)
&nbsp; 
创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(ConstructorInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_ConstructorInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定构造函数的指定类型的委托。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo)
&nbsp; 
创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo,Object)
&nbsp; 
使用指定的第一个参数创建表示指定的静态或实例方法的指定类型的委托。 支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodInfo, object, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo,Object,Boolean)
&nbsp; 
使用指定的第一个参数和针对绑定失败的指定行为，创建表示指定的静态或实例方法的指定类型的委托。 支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegate&lt;TDelegate&gt;(MethodInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate_MethodInfo,Boolean)
&nbsp; 
使用针对绑定失败的指定行为，创建用于表示指定静态或实例方法的指定类型的委托。如果是实例方法，需要将实例对象作为委托的第一个参数。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String)
&nbsp; 
使用指定的名称创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object)
&nbsp; 
使用指定的名称和第一个参数，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object,BindingFlags)
&nbsp; 
使用指定的名称、第一个参数和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, object, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,Object,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、第一个参数、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果 *firstArgument* 不为 ``null``，则搜索实例成员，并将 *firstArgument* 作为实例。如果为 ``null``，则搜索静态成员。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, BindingFlags)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,BindingFlags)
&nbsp; 
使用指定的名称和搜索方式，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateDelegateLazy&lt;TDelegate&gt;(Type, string, BindingFlags, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegateLazy_Type,String,BindingFlags,Boolean)
&nbsp; 
使用指定的名称、搜索方式和针对绑定失败的指定行为，创建用于表示静态或实例成员的指定类型的委托。如果是实例成员，需要将实例对象作为委托的第一个参数。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。可以通过指定 [InvokeMethod](http://msdn2.microsoft.com/zh-CN/library/bb459261)，[CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bb495546)，[GetField](http://msdn2.microsoft.com/zh-CN/library/bb460733)，[SetField](http://msdn2.microsoft.com/zh-CN/library/bb495036)，[GetProperty](http://msdn2.microsoft.com/zh-CN/library/bb506682)，[SetProperty](http://msdn2.microsoft.com/zh-CN/library/bb492716) 来选择要绑定到的成员类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Wrap(Type, Delegate)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.Wrap_Type,Delegate)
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
		public static void TestMethod<T>(params T[] arg) { }
		static void Main(string[] args) {
			Type type = typeof(Program);
			Action<int> m1 = type.CreateDelegate<Action<int>>("TestMethod");
			m1(10);
			Program p = new Program();
			Action<Program, uint> m2 = type.CreateDelegate<Action<Program, uint>>("TestMethod");
			m2(p, 10);
			Action<object, uint> m3 = type.CreateDelegate<Action<object, uint>>("TestMethod");
			m3(p, 10);
			Action<uint> m4 = type.CreateDelegate<Action<uint>>("TestMethod", p);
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
