# Remove(KeyValuePair&lt;TKey, TValue&gt;) 方法 #

从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除特定对象的第一个匹配项。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool Remove (
		KeyValuePair<TKey, TValue> item
	)


**参数**

*item*  
&nbsp;&nbsp;类型：**System.Collections.Generic.KeyValuePair{`0,&lt;TKey, TValue&gt;**  
&nbsp;&nbsp;要从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除的对象。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果已从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中成功移除*item*，则为 ``true``；否则为 ``false``。如果在原始 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中没有找到 *item*，该方法也会返回 ``false``。  
