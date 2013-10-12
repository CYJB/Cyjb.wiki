# EnumDescConverter 类 #

提供将 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4) 对象与其他各种表示形式相互转换的类型转换器。支持枚举值的描述信息。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.ComponentModel.TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)
 - &nbsp;&nbsp;&nbsp;&nbsp;[System.ComponentModel.EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)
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
使用指定类型初始化 [EnumDescConverter](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter) 类的新实例。


## 属性 ##

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Comparer](http://msdn2.microsoft.com/zh-CN/library/ez0k2h0h)
&nbsp; 
获取可用于对枚举的值进行排序的 [IComparer](http://msdn2.microsoft.com/zh-CN/library/twxabsb7)。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[EnumType](http://msdn2.microsoft.com/zh-CN/library/14e0abw2)
&nbsp; 
指定与此转换器关联的枚举数的类型。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Values](http://msdn2.microsoft.com/zh-CN/library/07abh259)
&nbsp; 
获取或设置一个 [StandardValuesCollection](http://msdn2.microsoft.com/zh-CN/library/z9h336cb)，用来为枚举指定可能的值。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CanConvertFrom(ITypeDescriptorContext, Type)](http://msdn2.microsoft.com/zh-CN/library/at9d6zbw)
&nbsp; 
获取一个值，该值指示此转换器是否可使用指定上下文将给定源类型的对象转换为枚举对象。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CanConvertFrom(Type)](http://msdn2.microsoft.com/zh-CN/library/92580th5)
&nbsp; 
返回该转换器是否可以将给定类型的对象转换为此转换器的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CanConvertTo(ITypeDescriptorContext, Type)](http://msdn2.microsoft.com/zh-CN/library/4w8cbeh1)
&nbsp; 
获取一个值，该值指示此转换器能否使用上下文将对象转换为给定的目标类型。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CanConvertTo(Type)](http://msdn2.microsoft.com/zh-CN/library/a1155ebw)
&nbsp; 
返回此转换器是否可将该对象转换为指定的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFrom(ITypeDescriptorContext, CultureInfo, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertFrom_ITypeDescriptorContext,CultureInfo,Object)
&nbsp; 
将指定的值对象转换为枚举对象。
（重写 [EnumConverter.ConvertFrom(ITypeDescriptorContext, CultureInfo, object)](http://msdn2.microsoft.com/zh-CN/library/zwfsya39)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFrom(object)](http://msdn2.microsoft.com/zh-CN/library/ef83h055)
&nbsp; 
将给定值转换为此转换器的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFromInvariantString(ITypeDescriptorContext, string)](http://msdn2.microsoft.com/zh-CN/library/7279h7xs)
&nbsp; 
使用不变区域性和指定上下文将给定字符串转换为此转换器的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFromInvariantString(string)](http://msdn2.microsoft.com/zh-CN/library/hceyy41f)
&nbsp; 
使用不变区域性将给定字符串转换为此转换器的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFromString(ITypeDescriptorContext, CultureInfo, string)](http://msdn2.microsoft.com/zh-CN/library/2kf8exy6)
&nbsp; 
使用指定的上下文和区域性信息将给定的文本转换为对象。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFromString(ITypeDescriptorContext, string)](http://msdn2.microsoft.com/zh-CN/library/565ff3sw)
&nbsp; 
使用指定的上下文将给定的文本转换为对象。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertFromString(string)](http://msdn2.microsoft.com/zh-CN/library/25ds5cb6)
&nbsp; 
将指定文本转换为对象。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertTo(ITypeDescriptorContext, CultureInfo, object, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertTo_ITypeDescriptorContext,CultureInfo,Object,Type)
&nbsp; 
将给定的值对象转换为指定的目标类型。
（重写 [EnumConverter.ConvertTo(ITypeDescriptorContext, CultureInfo, object, Type)](http://msdn2.microsoft.com/zh-CN/library/s4skd538)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertTo(object, Type)](http://msdn2.microsoft.com/zh-CN/library/y13battt)
&nbsp; 
使用参数将给定的值对象转换为指定的类型。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertToInvariantString(ITypeDescriptorContext, object)](http://msdn2.microsoft.com/zh-CN/library/6xc1782a)
&nbsp; 
使用指定的上下文将指定的值转换为区域性不变的字符串表示形式。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertToInvariantString(object)](http://msdn2.microsoft.com/zh-CN/library/w3yk2e6k)
&nbsp; 
将指定值转换为区域性不变的字符串表示形式。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertToString(ITypeDescriptorContext, object)](http://msdn2.microsoft.com/zh-CN/library/1w7yewa7)
&nbsp; 
使用给定的上下文将给定的值转换为字符串表示形式。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertToString(ITypeDescriptorContext, CultureInfo, object)](http://msdn2.microsoft.com/zh-CN/library/8y9ba363)
&nbsp; 
使用指定的上下文和区域性信息将给定的值转换为字符串表示形式。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ConvertToString(object)](http://msdn2.microsoft.com/zh-CN/library/92ybstc2)
&nbsp; 
将指定值转换为字符串表示形式。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CreateInstance(IDictionary)](http://msdn2.microsoft.com/zh-CN/library/bx8d838t)
&nbsp; 
在给定 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的一组属性值的情况下重新创建该对象。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CreateInstance(ITypeDescriptorContext, IDictionary)](http://msdn2.microsoft.com/zh-CN/library/4tz8f74s)
&nbsp; 
在已知对象的属性值集的情况下，使用指定的上下文创建与此 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x) 关联的类型的实例。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetConvertFromException](http://msdn2.microsoft.com/zh-CN/library/aes84x51)
&nbsp; 
返回无法执行转换时引发的异常。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetConvertToException](http://msdn2.microsoft.com/zh-CN/library/zaszsk1y)
&nbsp; 
返回无法执行转换时引发的异常。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetCreateInstanceSupported](http://msdn2.microsoft.com/zh-CN/library/wd3a73dd)
&nbsp; 
返回更改此对象的值是否要求调用 [CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bx8d838t) 方法来创建新值。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetCreateInstanceSupported(ITypeDescriptorContext)](http://msdn2.microsoft.com/zh-CN/library/ksc29xs7)
&nbsp; 
返回有关更改该对象上的某个值是否需要使用指定的上下文调用 [CreateInstance](http://msdn2.microsoft.com/zh-CN/library/bx8d838t) 以创建新值的情况。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetProperties(ITypeDescriptorContext, object)](http://msdn2.microsoft.com/zh-CN/library/yszc48z4)
&nbsp; 
使用指定的上下文返回值参数指定的数组类型的属性的集合。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetProperties(ITypeDescriptorContext, object, Attribute[])](http://msdn2.microsoft.com/zh-CN/library/taw9tc2y)
&nbsp; 
使用指定的上下文和特性返回由 value 参数指定的数组类型的属性的集合。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetProperties(object)](http://msdn2.microsoft.com/zh-CN/library/fh8bbs91)
&nbsp; 
返回由值参数指定的数组类型的属性集合。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetPropertiesSupported](http://msdn2.microsoft.com/zh-CN/library/7afsdzes)
&nbsp; 
返回此对象是否支持属性。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetPropertiesSupported(ITypeDescriptorContext)](http://msdn2.microsoft.com/zh-CN/library/5es32bbf)
&nbsp; 
使用指定的上下文返回该对象是否支持属性。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValues](http://msdn2.microsoft.com/zh-CN/library/k5079aa5)
&nbsp; 
从默认的上下文返回此类型转换器设计用于的数据类型的标准值集合。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValues(ITypeDescriptorContext)](http://msdn2.microsoft.com/zh-CN/library/9285z7wf)
&nbsp; 
获取此验证器设计用于的数据类型的标准值集合。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValuesExclusive](http://msdn2.microsoft.com/zh-CN/library/ec10dksk)
&nbsp; 
返回从 [GetStandardValues](http://msdn2.microsoft.com/zh-CN/library/k5079aa5) 返回的标准值的集合是否为独占列表。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValuesExclusive(ITypeDescriptorContext)](http://msdn2.microsoft.com/zh-CN/library/wk0f58sc)
&nbsp; 
获取一个值，该值指示从 [GetStandardValues](http://msdn2.microsoft.com/zh-CN/library/k5079aa5) 返回的标准值的列表是不是使用指定上下文的独占列表。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValuesSupported](http://msdn2.microsoft.com/zh-CN/library/94t8fch0)
&nbsp; 
返回此对象是否支持可以从列表中选取的标准值集。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetStandardValuesSupported(ITypeDescriptorContext)](http://msdn2.microsoft.com/zh-CN/library/dx2dexbk)
&nbsp; 
获取一个值，该值指示此对象是否支持可使用指定上下文从列表中选取的标准值集。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsValid(ITypeDescriptorContext, object)](http://msdn2.microsoft.com/zh-CN/library/t9145152)
&nbsp; 
获取一个用于指示给定对象值是否对此类型有效的值。
（继承自 [EnumConverter](http://msdn2.microsoft.com/zh-CN/library/w087sxab)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IsValid(object)](http://msdn2.microsoft.com/zh-CN/library/tez461eb)
&nbsp; 
返回给定值对象对于此类型是否有效。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SortProperties](http://msdn2.microsoft.com/zh-CN/library/55d6yhs3)
&nbsp; 
对属性的集合进行排序。
（继承自 [TypeConverter](http://msdn2.microsoft.com/zh-CN/library/x1z9x06x)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb.ComponentModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
