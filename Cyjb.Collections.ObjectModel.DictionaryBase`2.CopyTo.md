# CopyTo 方法 #

从特定的 **Array** 索引处开始，将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 的元素复制到一个 **Array** 中。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public Void CopyTo (
		KeyValuePair<TKey, TValue>[] array,
		int arrayIndex
	)


**参数**

*array*  
&nbsp;&nbsp;类型：**System.Collections.Generic.KeyValuePair{`0,&lt;TKey, TValue&gt;[]**  
&nbsp;&nbsp;作为从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 复制的元素的目标位置的一维 **Array**。**Array** 必须具有从零开始的索引。  

*arrayIndex*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;*array* 中从零开始的索引，在此处开始复制。  
