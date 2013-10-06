# To(uint, uint, Func&lt;uint, bool&gt;) 方法 #

从当前值递增（递减）到特定值并执行操作，可以随时停止执行操作。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Void To (
		uint source,
		uint destination,
		Func<uint, bool> func
	)


**参数**

*source*  
&nbsp;&nbsp;类型：**System.UInt32**  
&nbsp;&nbsp;要执行操作的起始值。  

*destination*  
&nbsp;&nbsp;类型：**System.UInt32**  
&nbsp;&nbsp;要执行操作的目标值。  

*func*  
&nbsp;&nbsp;类型：**System.Func{System.UInt32,System.Boolean}&lt;uint, bool&gt;**  
&nbsp;&nbsp;要执行的操作，参数为当前的值。返回 ``true`` 则继续执行，``false`` 则停止。  
