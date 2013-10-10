# ArrayExt.Fill 方法 (Array, Func&lt;int, object&gt;, int, int) #

将数组从指定的索引位置开始使用指定的函数的返回值填充指定的长度。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static Array Fill (
		this Array array,
		Func<int, object> value,
		int startIndex,
		int length
	)


**参数**

*array*  
&nbsp;&nbsp;类型：**System.Array**  
&nbsp;&nbsp;要填充的数组。

*value*  
&nbsp;&nbsp;类型：**System.Func&lt;int, object&gt;**  
&nbsp;&nbsp;返回要填充数组指定索引的值的函数，其参数是当前填充到的索引。

*startIndex*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要开始填充的起始索引。

*length*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要填充的数组元素个数。

**返回值**

&nbsp;&nbsp;类型：**System.Array**  
&nbsp;&nbsp;填充完毕的数组。

## 异常 ##

 - **ArgumentOutOfRangeException**
 : 
*startIndex*            加 *length* 之和大于数组的长度。
 - **ArgumentOutOfRangeException**
 : 
*startIndex*            或 *length* 小于零。

## 请参见 ##

**参考**

 - [ArrayExt.Fill 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill)
 - [Cyjb.ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
