# TryGetValue(TKey, bool, TValue) 方法 #

获取与指定的键相关联的值。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected bool TryGetValue (
		TKey key,
		bool queryValue,
		TValue value
	)


**参数**

*key*  
&nbsp;&nbsp;类型：**TKey**  
&nbsp;&nbsp;要获取其值的键。  

*queryValue*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;是否需要获取值。如果为 ``true``，则需要获取值；否则只需要返回是否存在的布尔值。  

*value*  
&nbsp;&nbsp;类型：**TValue**  
&nbsp;&nbsp;当此方法返回时，如果找到指定键，则返回与该键相关联的值；否则，将返回 *key* 参数的类型的默认值。该参数未经初始化即被传递。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象包含具有指定键的元素，则为 ``true``；否则，为 ``false``。  
