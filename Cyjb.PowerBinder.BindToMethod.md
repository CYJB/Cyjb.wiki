# PowerBinder.BindToMethod 方法 #

基于提供的参数，从给定的方法集中选择要调用的方法。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MethodBase BindToMethod (
		BindingFlags bindingAttr,
		MethodBase[] match,
		ref object[] args,
		ParameterModifier[] modifiers,
		CultureInfo culture,
		string[] names,
		out object state
	)


**参数**

*bindingAttr*  
&nbsp;&nbsp;类型：[System.Reflection.BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a)  
&nbsp;&nbsp;[BindingFlags](http://msdn2.microsoft.com/zh-CN/library/cexkb29a) 值的按位组合。

*match*  
&nbsp;&nbsp;类型：[System.Reflection.MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf)[]  
&nbsp;&nbsp;用于匹配的候选方法集。

*args*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)[]  
&nbsp;&nbsp;传入的参数。

*modifiers*  
&nbsp;&nbsp;类型：[System.Reflection.ParameterModifier](http://msdn2.microsoft.com/zh-CN/library/hckt7khh)[]  
&nbsp;&nbsp;使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;一个 [CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7) 实例，用于在强制类型的联编程序实现中控制数据类型强制。

*names*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)[]  
&nbsp;&nbsp;参数名（如果匹配时要考虑参数名）或 ``null``（如果要将变量视为纯位置）。

*state*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;方法返回之后，*state* 包含一个联编程序提供的对象，用于跟踪参数的重新排序。

**返回值**  

&nbsp;&nbsp;类型：[System.Reflection.MethodBase](http://msdn2.microsoft.com/zh-CN/library/29c267yf)  
&nbsp;&nbsp;匹配的方法。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
