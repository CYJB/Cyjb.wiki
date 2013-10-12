# DictionaryBase&lt;TKey, TValue&gt;.ICollection.CopyTo 方法 #

从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void ICollection.CopyTo (
		Array array,
		int index
	)


**参数**

*array*  
&nbsp;&nbsp;类型：[System.Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)  
&nbsp;&nbsp;作为从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 复制的元素的目标位置的一维 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)。[Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 必须具有从零开始的索引。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;*array* 中从零开始的索引，在此处开始复制。

**实现**

[ICollection.CopyTo(Array, int)](http://msdn2.microsoft.com/zh-CN/library/t4kx53hz)

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 小于零。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*array* 是多维的。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
源 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中的元素数目大于从 *index* 到目标 *array* 末尾之间的可用空间。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
源 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的类型无法自动转换为目标 *array* 的类型。

## 请参见 ##

**参考**

 - [DictionaryBase&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
