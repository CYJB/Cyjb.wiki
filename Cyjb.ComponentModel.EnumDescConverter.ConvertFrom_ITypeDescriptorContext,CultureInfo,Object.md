# ConvertFrom(ITypeDescriptorContext, CultureInfo, object) 方法 #

将指定的值对象转换为枚举对象。

**命名空间：** [Cyjb.ComponentModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.ComponentModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public object ConvertFrom (
		ITypeDescriptorContext context,
		CultureInfo culture,
		object value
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

**返回值**

&nbsp;&nbsp;类型：**System.Object**  
&nbsp;&nbsp;表示转换的 *value* 的 **Object**。  
