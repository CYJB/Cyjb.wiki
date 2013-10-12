# DictionaryBase&lt;TKey, TValue&gt;.Remove 方法 (KeyValuePair&lt;TKey, TValue&gt;) #

从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除特定对象的第一个匹配项。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool Remove (
		KeyValuePair<TKey, TValue> item
	)


**参数**

*item*  
&nbsp;&nbsp;类型：[System.Collections.Generic.KeyValuePair](http://msdn2.microsoft.com/zh-CN/library/5tbh8a42)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)>  
&nbsp;&nbsp;要从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除的对象。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果已从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中成功移除*item*，则为 ``true``；否则为 ``false``。如果在原始 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中没有找到 *item*，该方法也会返回 ``false``。

## 异常 ##

 - [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)
 : 
[DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是只读的。

## 请参见 ##

**参考**

 - [Remove 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.Remove)
 - [DictionaryBase&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
