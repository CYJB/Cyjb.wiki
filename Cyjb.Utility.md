# Cyjb.Utility 命名空间 #

[Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility) 命名空间包含一些实用类，包括缓冲池。

## 类 ##

 - [CacheElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheElement) : 表示缓冲池的配置元素。
 - [CacheElementCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheElementCollection) : 表示缓冲池配置元素的集合。
 - [CacheFactory](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory) : 允许根据配置文件使用不同的缓冲池配置的工厂类。
 - [CacheResolveEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs) : 为创建缓冲池事件提供数据。
 - [CacheDefaultEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheDefaultEventArgs) : 为创建默认缓冲池事件提供数据。
 - [CacheSection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheSection) : 表示 cyjb.cache 缓冲池配置节。
 - [LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2) : 表示使用改进的最近最少使用算法的对象缓冲池。
 - [LruCacheNoSync&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2) : 表示使用改进的最近最少使用算法的对象缓冲池，不包含多线程同步。
 - [SimplyCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.SimplyCache`2) : 表示缓存个数不受限制的对象缓冲池。
 - [SimplyCacheNoSync&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.SimplyCacheNoSync`2) : 表示缓存个数不受限制的对象缓冲池，不包含多线程同步。

## 接口 ##

 - [ICache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2) : 表示缓冲池的接口。

