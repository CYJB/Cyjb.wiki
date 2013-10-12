# DelegateBuilder.CreateDelegateLazy 方法 #

使用指定的名称创建用于表示静态或实例成员的指定类型的委托。对于属性和字段成员，如果委托具有返回值，则认为是获取属性或字段，否则认为是设置。按照方法、属性、字段的顺序查找匹配的成员。支持参数的强制类型转换，参数声明可以与实际类型不同。

有关此成员的完整信息（包括语法、用法和示例），请单击重载列表中的相应名称。


## 重载列表 ##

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


## 请参见 ##

**参考**

 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
