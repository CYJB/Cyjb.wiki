# Times(long, Func&lt;long, bool&gt;) 方法 #

将特定操作执行多次，并可以随时停止执行。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Void Times (
		long source,
		Func<long, bool> func
	)


**参数**

*source*  
&nbsp;&nbsp;类型：**System.Int64**  
&nbsp;&nbsp;要执行操作的次数。只有大于 0 时才有效。  

*func*  
&nbsp;&nbsp;类型：**System.Func{System.Int64,System.Boolean}&lt;long, bool&gt;**  
&nbsp;&nbsp;要执行的操作，参数为当前执行的次数。返回 ``true`` 则继续执行，``false`` 则停止。  
