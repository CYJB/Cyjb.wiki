# TryGetItem 方法 #

获取具有指定的键的元素。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool TryGetItem (
		TKey key,
		TItem item
	)


**参数**

*key*  
&nbsp;&nbsp;类型：**TKey**  
&nbsp;&nbsp;要获取的值的键。  

*item*  
&nbsp;&nbsp;类型：**TItem**  
&nbsp;&nbsp;当此方法返回值时，如果找到该键，便会返回与指定的键相关联的值；否则，则会返回 *item* 参数的类型默认值。 该参数未经初始化即被传递。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果包含具有指定键的元素，则为 ``true``；否则为 ``false``。  
