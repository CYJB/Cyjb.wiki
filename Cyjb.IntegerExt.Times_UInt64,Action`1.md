# Times(ulong, Action&lt;ulong&gt;) 方法 #

将特定操作执行多次。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Void Times (
		ulong source,
		Action<ulong> action
	)


**参数**

*source*  
&nbsp;&nbsp;类型：**System.UInt64**  
&nbsp;&nbsp;要执行操作的次数。  

*action*  
&nbsp;&nbsp;类型：**System.Action{System.UInt64}&lt;ulong&gt;**  
&nbsp;&nbsp;要执行的操作，参数为当前执行的次数。  
