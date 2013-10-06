# Overlaps 方法 #

确定当前集是否与指定的集合重叠。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool Overlaps (
		IEnumerable<T> other
	)


**参数**

*other*  
&nbsp;&nbsp;类型：**System.Collections.Generic.IEnumerable{&lt;T&gt;**  
&nbsp;&nbsp;要与当前集进行比较的集合。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果当前集与 *other* 至少共享一个通用元素，则为 ``true``；否则为 ``false``。  
