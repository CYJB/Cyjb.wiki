# ArrayExt.BinarySearch 方法 (Array, int, int, object, IComparer) #

使用指定的 [IComparer](http://msdn2.microsoft.com/zh-CN/library/twxabsb7) 接口，在一维排序 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 的某个元素范围中搜索值。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int BinarySearch (
		this Array array,
		int index,
		int length,
		object value,
		IComparer comparer
	)


**参数**

*array*  
&nbsp;&nbsp;类型：[System.Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)  
&nbsp;&nbsp;要搜索的从零开始的一维排序 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的长度。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要搜索的对象。

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.IComparer](http://msdn2.microsoft.com/zh-CN/library/twxabsb7)  
&nbsp;&nbsp;比较元素时要使用的 [IComparer](http://msdn2.microsoft.com/zh-CN/library/twxabsb7) 实现。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;如果找到 *value*，则为指定 *array* 中的指定值的索引。如果找不到值且值小于 *array* 中的一个或多个元素，则为一个负数，该负数是大于值的第一个元素的索引的按位求补。如果找不到值且值大于 *array* 中的任何元素，则为一个负数，该负数是（最后一个元素的索引加 1）的按位求补。

## 请参见 ##

**参考**

 - [BinarySearch 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
