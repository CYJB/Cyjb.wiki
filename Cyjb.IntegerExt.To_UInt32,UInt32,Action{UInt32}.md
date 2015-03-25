# IntegerExt.To 方法 (uint, uint, Action&lt;uint&gt;) #

从当前值递增（递减）到指定值并执行操作。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void To (
		this uint source,
		uint destination,
		Action<uint> action
	)


**参数**

*source*  
&nbsp;&nbsp;类型：[System.UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)  
&nbsp;&nbsp;要执行操作的起始值。

*destination*  
&nbsp;&nbsp;类型：[System.UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)  
&nbsp;&nbsp;要执行操作的目标值。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)>  
&nbsp;&nbsp;要执行的操作，参数为当前的值。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*action* 为 ``null``。

## 请参见 ##

**参考**

 - [To 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.To)
 - [IntegerExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
