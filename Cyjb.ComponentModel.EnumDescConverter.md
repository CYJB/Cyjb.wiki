# EnumDescConverter 类 #

提供将 
**Enum** 对象与其他各种表示形式相互转换的类型转换器。支持枚举值的描述信息。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.ComponentModel.TypeConverter**
 - &nbsp;&nbsp;&nbsp;&nbsp;**System.ComponentModel.EnumConverter**
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.ComponentModel.EnumDescConverter](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter)

**命名空间：** [Cyjb.ComponentModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public class EnumDescConverter : EnumConverter

**EnumDescConverter** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[EnumDescConverter(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter..ctor)
&nbsp; 
使用指定类型初始化 
[EnumDescConverter](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter) 类的新实例。


## 属性 ##

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Comparer**
&nbsp; 
获取可用于对枚举的值进行排序的 
**IComparer**。
（继承自 **EnumConverter**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**EnumType**
&nbsp; 
指定与此转换器关联的枚举数的类型。
（继承自 **EnumConverter**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Values**
&nbsp; 
获取或设置一个 
**StandardValuesCollection**，用来为枚举指定可能的值。
（继承自 **EnumConverter**）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[EnumDescConverter(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter..ctor)
&nbsp; 
使用指定类型初始化 
[EnumDescConverter](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CanConvertFrom(ITypeDescriptorContext, Type)**
&nbsp; 
获取一个值，该值指示此转换器是否可使用指定上下文将给定源类型的对象转换为枚举对象。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CanConvertFrom(Type)**
&nbsp; 
返回该转换器是否可以将给定类型的对象转换为此转换器的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CanConvertTo(ITypeDescriptorContext, Type)**
&nbsp; 
获取一个值，该值指示此转换器能否使用上下文将对象转换为给定的目标类型。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CanConvertTo(Type)**
&nbsp; 
返回此转换器是否可将该对象转换为指定的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFrom(ITypeDescriptorContext, CultureInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertFrom_ITypeDescriptorContext,CultureInfo,Object)
&nbsp; 
将指定的值对象转换为枚举对象。
（重写 **EnumConverter.ConvertFrom**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFrom(object)**
&nbsp; 
将给定值转换为此转换器的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFromInvariantString(ITypeDescriptorContext, string)**
&nbsp; 
使用不变区域性和指定上下文将给定字符串转换为此转换器的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFromInvariantString(string)**
&nbsp; 
使用不变区域性将给定字符串转换为此转换器的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFromString(ITypeDescriptorContext, CultureInfo, string)**
&nbsp; 
使用指定的上下文和区域性信息将给定的文本转换为对象。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFromString(ITypeDescriptorContext, string)**
&nbsp; 
使用指定的上下文将给定的文本转换为对象。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertFromString(string)**
&nbsp; 
将指定文本转换为对象。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertTo(ITypeDescriptorContext, CultureInfo, object, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertTo_ITypeDescriptorContext,CultureInfo,Object,Type)
&nbsp; 
将给定的值对象转换为指定的目标类型。
（重写 **EnumConverter.ConvertTo**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertTo(object, Type)**
&nbsp; 
使用参数将给定的值对象转换为指定的类型。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertToInvariantString(ITypeDescriptorContext, object)**
&nbsp; 
使用指定的上下文将指定的值转换为区域性不变的字符串表示形式。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertToInvariantString(object)**
&nbsp; 
将指定值转换为区域性不变的字符串表示形式。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertToString(ITypeDescriptorContext, object)**
&nbsp; 
使用给定的上下文将给定的值转换为字符串表示形式。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertToString(ITypeDescriptorContext, CultureInfo, object)**
&nbsp; 
使用指定的上下文和区域性信息将给定的值转换为字符串表示形式。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ConvertToString(object)**
&nbsp; 
将指定值转换为字符串表示形式。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CreateInstance(IDictionary)**
&nbsp; 
在给定 
**Object** 的一组属性值的情况下重新创建该对象。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CreateInstance(ITypeDescriptorContext, IDictionary)**
&nbsp; 
在已知对象的属性值集的情况下，使用指定的上下文创建与此 
**TypeConverter** 关联的类型的实例。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 
**Object** 在“垃圾回收”回收 
**Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetConvertFromException**
&nbsp; 
返回无法执行转换时引发的异常。
（继承自 **TypeConverter**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**GetConvertToException**
&nbsp; 
返回无法执行转换时引发的异常。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetCreateInstanceSupported**
&nbsp; 
返回更改此对象的值是否要求调用 
**CreateInstance** 方法来创建新值。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetCreateInstanceSupported(ITypeDescriptorContext)**
&nbsp; 
返回有关更改该对象上的某个值是否需要使用指定的上下文调用 
**CreateInstance** 以创建新值的情况。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetProperties(ITypeDescriptorContext, object)**
&nbsp; 
使用指定的上下文返回值参数指定的数组类型的属性的集合。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetProperties(ITypeDescriptorContext, object, Attribute[])**
&nbsp; 
使用指定的上下文和特性返回由 value 参数指定的数组类型的属性的集合。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetProperties(object)**
&nbsp; 
返回由值参数指定的数组类型的属性集合。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetPropertiesSupported**
&nbsp; 
返回此对象是否支持属性。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetPropertiesSupported(ITypeDescriptorContext)**
&nbsp; 
使用指定的上下文返回该对象是否支持属性。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValues**
&nbsp; 
从默认的上下文返回此类型转换器设计用于的数据类型的标准值集合。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValues(ITypeDescriptorContext)**
&nbsp; 
获取此验证器设计用于的数据类型的标准值集合。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValuesExclusive**
&nbsp; 
返回从 
**GetStandardValues** 返回的标准值的集合是否为独占列表。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValuesExclusive(ITypeDescriptorContext)**
&nbsp; 
获取一个值，该值指示从 
**GetStandardValues** 返回的标准值的列表是不是使用指定上下文的独占列表。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValuesSupported**
&nbsp; 
返回此对象是否支持可以从列表中选取的标准值集。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetStandardValuesSupported(ITypeDescriptorContext)**
&nbsp; 
获取一个值，该值指示此对象是否支持可使用指定上下文从列表中选取的标准值集。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IsValid(ITypeDescriptorContext, object)**
&nbsp; 
获取一个用于指示给定对象值是否对此类型有效的值。
（继承自 **EnumConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IsValid(object)**
&nbsp; 
返回给定值对象对于此类型是否有效。
（继承自 **TypeConverter**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SortProperties**
&nbsp; 
对属性的集合进行排序。
（继承自 **TypeConverter**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 
**Object** 的 
**String**。
（继承自 **Object**）

## 请参见 ##

 - [Cyjb.ComponentModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
