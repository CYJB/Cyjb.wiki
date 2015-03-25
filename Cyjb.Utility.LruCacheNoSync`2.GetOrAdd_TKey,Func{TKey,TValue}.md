# LruCacheNoSync&lt;TKey, TValue&gt;.GetOrAdd 方法 (TKey, Func&lt;TKey, TValue&gt;) #

从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public TValue GetOrAdd (
		TKey key,
		Func<TKey, TValue> valueFactory
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;要获取的对象的键。

*valueFactory*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)>  
&nbsp;&nbsp;用于根据键生成新对象的函数。

**返回值**  

&nbsp;&nbsp;类型：[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;如果在缓存中找到该键，则为对应的对象；否则为 *valueFactory* 返回的新对象。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*key* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*valueFactory* 为 ``null``。

## 请参见 ##

**参考**

 - [GetOrAdd 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd)
 - [LruCacheNoSync&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
