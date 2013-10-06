# DictionaryBase&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, bool) 构造函数 #

将 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 类的新实例初始化为指定字典的包装。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected DictionaryBase<TKey, TValue> (
		IDictionary<TKey, TValue> dict,
		bool isReadOnly
	)


**参数**

*dict*  
&nbsp;&nbsp;类型：**System.Collections.Generic.IDictionary{`0,&lt;TKey, TValue&gt;**  
&nbsp;&nbsp;由新的字典包装的字典。  

*isReadOnly*  
&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;集合的包装是否是只读的。  
