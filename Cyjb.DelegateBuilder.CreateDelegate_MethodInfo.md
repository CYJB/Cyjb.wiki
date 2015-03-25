# DelegateBuilder.CreateDelegate 方法 (MethodInfo) #

创建表示指定的静态或实例方法的的委托。如果是实例方法，需要将实例对象作为第一个参数；

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static MethodInvoker CreateDelegate (
		this MethodInfo method
	)


**参数**

*method*  
&nbsp;&nbsp;类型：[System.Reflection.MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)  
&nbsp;&nbsp;描述委托要表示的静态或实例方法的 [MethodInfo](http://msdn2.microsoft.com/zh-CN/library/1wa35kh5)。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.MethodInvoker](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodInvoker)  
&nbsp;&nbsp;表示指定的静态或实例方法的委托。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*method* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*method* 是开放构造方法。
 - [MethodAccessException](http://msdn2.microsoft.com/zh-CN/library/y9ct22sf)
 : 
调用方无权访问 *method*。

## 备注 ##

如果是静态方法，则第一个参数无效。对于可变参数方法，只支持固定参数。

## 请参见 ##

**参考**

 - [CreateDelegate 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder.CreateDelegate)
 - [DelegateBuilder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.DelegateBuilder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
