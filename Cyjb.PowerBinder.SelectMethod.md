# PowerBinder.SelectMethod 方法 #

基于参数类型，从给定的方法集中选择一个方法。允许通过指定 [OptionalParamBinding](http://msdn2.microsoft.com/zh-CN/library/bb494381) 来匹配可选参数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MethodBase SelectMethod (
		BindingFlags bindingAttr,
		MethodBase[] match,
		Type[] types,
		ParameterModifier[] modifiers
	)


**参数**

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;[BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 值的按位组合。

*match*  
&nbsp;&nbsp;类型：[System.Reflection.MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf)[]  
&nbsp;&nbsp;用于匹配的候选方法集。

*types*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)[]  
&nbsp;&nbsp;用于定位匹配方法的参数类型。

*modifiers*  
&nbsp;&nbsp;类型：[System.Reflection.ParameterModifier](http://msdn2.microsoft.com/zh-CN/library/hckt7khh)[]  
&nbsp;&nbsp;使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。

**返回值**  

&nbsp;&nbsp;类型：[System.Reflection.MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf)  
&nbsp;&nbsp;如果找到，则为匹配的方法；否则为 ``null``。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
