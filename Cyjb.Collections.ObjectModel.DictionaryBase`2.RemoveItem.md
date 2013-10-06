# RemoveItem 方法 #

从 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中移除所指定的键的值。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected bool RemoveItem (
		TKey key
	)


**参数**

*key*  
&nbsp;&nbsp;类型：**TKey**  
&nbsp;&nbsp;要移除的元素的键。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果成功找到并移除该元素，则为 ``true``；否则为 ``false``。如果在 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 中没有找到 *key*，此方法则返回 ``false``。  
