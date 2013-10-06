# Fill&lt;T&gt;(T[], Func&lt;int, T&gt;, int, int) 方法 #

将数组从指定的索引位置开始使用指定的 *value* 填充指定的长度。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[] Fill<T> (
		T[] array,
		Func<int, T> value,
		int startIndex,
		int length
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：**T[]**  
&nbsp;&nbsp;要填充的数组。  

*value*  
&nbsp;&nbsp;类型：**System.Func{System.Int32,`&lt;int, T&gt;**  
&nbsp;&nbsp;返回要填充数组指定索引的值的函数。  

*startIndex*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要填充的起始索引。  

*length*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要填充的数组元素个数。  

**返回值**

&nbsp;&nbsp;类型：**T[]**  
&nbsp;&nbsp;要填充的数组。  
