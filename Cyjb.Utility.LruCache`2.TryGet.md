# TryGet 方法 #

尝试从缓存中获取与指定的键关联的对象。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool TryGet (
		TKey key,
		TValue value
	)


**参数**

*key*  
&nbsp;&nbsp;类型：**TKey**  
&nbsp;&nbsp;要获取的对象的键。  

*value*  
&nbsp;&nbsp;类型：**TValue**  
&nbsp;&nbsp;此方法返回时，*value* 包含缓存中具有指定键的对象；如果操作失败，则包含默认值。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果在缓存中找到该键，则为 ``true``；否则为 ``false``。  
