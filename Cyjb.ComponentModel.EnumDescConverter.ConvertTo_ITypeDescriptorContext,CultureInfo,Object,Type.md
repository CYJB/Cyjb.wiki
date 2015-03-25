# EnumDescConverter.ConvertTo 方法 (ITypeDescriptorContext, CultureInfo, object, Type) #

将给定的值对象转换为指定的目标类型。

**命名空间：** [Cyjb.ComponentModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public object ConvertTo (
		ITypeDescriptorContext context,
		CultureInfo culture,
		object value,
		Type destinationType
	)


**参数**

*context*  
&nbsp;&nbsp;类型：[System.ComponentModel.ITypeDescriptorContext](http://msdn2.microsoft.com/zh-CN/library/8d4c9xy5)  
&nbsp;&nbsp;[ITypeDescriptorContext](http://msdn2.microsoft.com/zh-CN/library/8d4c9xy5)，提供格式上下文。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;一个可选的 [CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)。如果未提供区域性设置，则使用当前区域性。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要转换的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。

*destinationType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要将值转换成的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。

**返回值**  

&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;表示转换的 *value* 的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*destinationType* 为 ``null``。

## 请参见 ##

**参考**

 - [ConvertTo 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertTo)
 - [EnumDescConverter 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter)
 - [Cyjb.ComponentModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
