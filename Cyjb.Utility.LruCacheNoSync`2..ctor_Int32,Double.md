# LruCacheNoSync&lt;TKey, TValue&gt; 构造函数 (int, double) #

使用指定的最大对象数目和热对象所占的百分比初始化 [LruCacheNoSync&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2) 类的新实例。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public LruCacheNoSync<TKey, TValue> (
		int maxSize,
		double hotPrecent
	)


**参数**

*maxSize*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;缓存中可以保存的最大对象数目，必须大于等于 2。

*hotPrecent*  
&nbsp;&nbsp;类型：[System.Double](http://msdn2.microsoft.com/zh-CN/library/643eft0t)  
&nbsp;&nbsp;热对象所占的百分比，必须保证热对象和冷对象的实际值能够大于等于 1。

## 请参见 ##

**参考**

 - [LruCacheNoSync&lt;TKey, TValue&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2..ctor)
 - [LruCacheNoSync&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
