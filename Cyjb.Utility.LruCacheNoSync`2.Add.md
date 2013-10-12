# LruCacheNoSync&lt;TKey, TValue&gt;.Add 方法 #

将指定的键和对象添加到缓存中，无论键是否存在。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void Add (
		TKey key,
		TValue value
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;要添加的对象的键。

*value*  
&nbsp;&nbsp;类型：[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;要添加的对象。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*key* 为 ``null``。

## 请参见 ##

**参考**

 - [LruCacheNoSync&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
