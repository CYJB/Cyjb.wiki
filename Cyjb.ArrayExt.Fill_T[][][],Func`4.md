# Fill&lt;T&gt;(T[][][], Func&lt;int, int, int, T&gt;) 方法 #

将数组使用指定的 *value* 填充。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[][][] Fill<T> (
		T[][][] array,
		Func<int, int, int, T> value
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：**T[][][]**  
&nbsp;&nbsp;要填充的数组。  

*value*  
&nbsp;&nbsp;类型：**System.Func{System.Int32,System.Int32,System.Int32,`&lt;int, int, int, T&gt;**  
&nbsp;&nbsp;返回要填充数组指定索引的值的函数。  

**返回值**

&nbsp;&nbsp;类型：**T[][][]**  
&nbsp;&nbsp;要填充的数组。  
