# DelegateBuilder.Wrap 方法 (Type, Delegate) #

将指定的委托用指定类型的委托包装，支持对参数进行强制类型转换。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Delegate Wrap (
		Type type,
		Delegate dlg
	)


**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要创建的委托的类型。

*dlg*  
&nbsp;&nbsp;类型：[System.Delegate](http://msdn2.microsoft.com/zh-CN/library/y22acf51)  
&nbsp;&nbsp;要被包装的委托。

**返回值**  

&nbsp;&nbsp;类型：[System.Delegate](http://msdn2.microsoft.com/zh-CN/library/y22acf51)  
&nbsp;&nbsp;指定类型的委托，其包装了 *dlg*。如果参数个数不同，或者参数间不能执行强制类型转换，则为 ``null``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*type* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*dlg* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*type* 不继承[MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问成员。

## 请参见 ##

**参考**

 - [Wrap 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.Wrap)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
