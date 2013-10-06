# RemoveItem 方法 #

移除 [CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 的指定元素。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected bool RemoveItem (
		Char item
	)


**参数**

*item*  
&nbsp;&nbsp;类型：**System.Char**  
&nbsp;&nbsp;要移除的元素。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果已从 [CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 中成功移除 *item*，则为 ``true``；否则为 ``false``。如果在原始 [CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet)            中没有找到 *item*，该方法也会返回 ``false``。  
