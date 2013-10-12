# PowerBinder.SelectProperty 方法 #

基于指定的判据，从给定的属性集中选择一个属性。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public PropertyInfo SelectProperty (
		BindingFlags bindingAttr,
		PropertyInfo[] match,
		Type returnType,
		Type[] indexes,
		ParameterModifier[] modifiers
	)


**参数**

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;[BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 值的按位组合。

*match*  
&nbsp;&nbsp;类型：[System.Reflection.PropertyInfo](http://msdn2.microsoft.com/zh-CN/library/8z852kf5)[]  
&nbsp;&nbsp;用于匹配的候选属性集。

*returnType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;匹配属性必须具有的返回值。

*indexes*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)[]  
&nbsp;&nbsp;所搜索的属性的索引类型。

*modifiers*  
&nbsp;&nbsp;类型：[System.Reflection.ParameterModifier](http://msdn2.microsoft.com/zh-CN/library/hckt7khh)[]  
&nbsp;&nbsp;使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。

**返回值**  

&nbsp;&nbsp;类型：[System.Reflection.PropertyInfo](http://msdn2.microsoft.com/zh-CN/library/8z852kf5)  
&nbsp;&nbsp;如果找到，则为匹配的属性；否则为 ``null``。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
