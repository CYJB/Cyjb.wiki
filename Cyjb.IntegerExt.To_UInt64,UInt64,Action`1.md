# To(ulong, ulong, Action&lt;ulong&gt;) 方法 #

从当前值递增（递减）到特定值并执行操作。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Void To (
		ulong source,
		ulong destination,
		Action<ulong> action
	)


**参数**

*source*  
&nbsp;&nbsp;类型：**System.UInt64**  
&nbsp;&nbsp;要执行操作的起始值。  

*destination*  
&nbsp;&nbsp;类型：**System.UInt64**  
&nbsp;&nbsp;要执行操作的目标值。  

*action*  
&nbsp;&nbsp;类型：**System.Action{System.UInt64}&lt;ulong&gt;**  
&nbsp;&nbsp;要执行的操作，参数为当前的值。  
