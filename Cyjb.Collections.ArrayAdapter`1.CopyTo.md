# ArrayAdapter&lt;T&gt;.CopyTo 方法 #

从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void CopyTo (
		T[] array,
		int arrayIndex
	)


**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1)[]  
&nbsp;&nbsp;作为从 [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) 复制的元素的目标位置的一维 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)。[Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 必须具有从零开始的索引。

*arrayIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;*array* 中从零开始的索引，在此处开始复制。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*arrayIndex* 小于 *array* 的下限。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*array* 是多维的。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
源 [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) 中的元素数目大于从 *arrayIndex* 到目标 *array* 末尾之间的可用空间。
 - [InvalidCastException](http://msdn2.microsoft.com/zh-CN/library/03tbzscz)
 : 
源 [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) 的类型无法自动转换为目标 *array* 的类型。

## 请参见 ##

**参考**

 - [ArrayAdapter&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
