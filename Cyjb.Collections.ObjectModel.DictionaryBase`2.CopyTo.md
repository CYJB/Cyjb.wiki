# DictionaryBase&lt;TKey, TValue&gt;.CopyTo 方法 #

从特定的 **Array** 索引处开始，将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的元素复制到一个 **Array** 中。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void CopyTo (
		KeyValuePair<TKey, TValue>[] array,
		int arrayIndex
	)


**参数**

*array*  
&nbsp;&nbsp;类型：**System.Collections.Generic.KeyValuePair**<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)>[]  
&nbsp;&nbsp;作为从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 复制的元素的目标位置的一维 **Array**。**Array** 必须具有从零开始的索引。

*arrayIndex*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;*array* 中从零开始的索引，在此处开始复制。

## 异常 ##

 - **ArgumentNullException**
 : 
*array* 为 ``null``。
 - **ArgumentOutOfRangeException**
 : 
*arrayIndex* 小于零。
 - **ArgumentException**
 : 
*array* 是多维的。
 - **ArgumentException**
 : 
源 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中的元素数目大于从 *arrayIndex* 到目标 *array* 末尾之间的可用空间。

## 请参见 ##

**参考**

 - [DictionaryBase&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
