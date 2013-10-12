# PowerBinder.BindToField 方法 #

基于指定的判据，从给定的字段集中选择一个字段。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public FieldInfo BindToField (
		BindingFlags bindingAttr,
		FieldInfo[] match,
		object value,
		CultureInfo culture
	)


**参数**

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;[BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 值的按位组合。

*match*  
&nbsp;&nbsp;类型：[System.Reflection.FieldInfo](http://msdn2.microsoft.com/zh-CN/library/d8c2tewk)[]  
&nbsp;&nbsp;用于匹配的候选字段集。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;用于定位匹配字段的字段值。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;一个 [CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7) 实例，用于在强制类型的联编程序实现中控制数据类型强制。

**返回值**  

&nbsp;&nbsp;类型：[System.Reflection.FieldInfo](http://msdn2.microsoft.com/zh-CN/library/d8c2tewk)  
&nbsp;&nbsp;匹配的字段。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
