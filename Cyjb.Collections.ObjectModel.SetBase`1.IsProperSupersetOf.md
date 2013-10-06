# IsProperSupersetOf 方法 #

确定当前集是否为指定集合的真超集。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool IsProperSupersetOf (
		IEnumerable<T> other
	)


**参数**

*other*  
&nbsp;&nbsp;类型：**System.Collections.Generic.IEnumerable{&lt;T&gt;**  
&nbsp;&nbsp;要与当前集进行比较的集合。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果当前集是 *other* 的真超集，则为 ``true``；否则为 ``false``。  
