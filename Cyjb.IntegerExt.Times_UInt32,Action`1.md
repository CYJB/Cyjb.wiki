# Times(uint, Action&lt;uint&gt;) 方法 #

将特定操作执行多次。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Void Times (
		uint source,
		Action<uint> action
	)


**参数**

*source*  
&nbsp;&nbsp;类型：**System.UInt32**  
&nbsp;&nbsp;要执行操作的次数。  

*action*  
&nbsp;&nbsp;类型：**System.Action{System.UInt32}&lt;uint&gt;**  
&nbsp;&nbsp;要执行的操作，参数为当前执行的次数。  
