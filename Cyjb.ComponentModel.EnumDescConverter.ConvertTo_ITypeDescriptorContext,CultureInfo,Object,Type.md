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
&nbsp;&nbsp;类型：**System.ComponentModel.ITypeDescriptorContext**  
&nbsp;&nbsp;**ITypeDescriptorContext**，提供格式上下文。

*culture*  
&nbsp;&nbsp;类型：**System.Globalization.CultureInfo**  
&nbsp;&nbsp;一个可选的 **CultureInfo**。如果未提供区域性设置，则使用当前区域性。

*value*  
&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;要转换的 **Object**。

*destinationType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要将值转换成的 **Type**。

**返回值**

&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;表示转换的 *value* 的 **Object**。

## 请参见 ##

**参考**

 - [EnumDescConverter.ConvertTo 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter.ConvertTo)
 - [Cyjb.ComponentModel.EnumDescConverter 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel.EnumDescConverter)
 - [Cyjb.ComponentModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
