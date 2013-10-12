# CacheFactory 类 #

允许根据配置文件使用不同的缓冲池配置的工厂类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Utility.CacheFactory](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class CacheFactory

**CacheFactory** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CreateCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CreateCache)
&nbsp; 
返回与指定的键关联的缓冲池。如果配置信息不存在，则返回 ``null``。如果配置文件出现错误，同样返回 ``null``，这时候会发生 [CacheResolve](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CacheResolve) 事件。


## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[SectionName](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.SectionName)
&nbsp; 
缓冲池配置节的名称。


## 事件 ##

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CacheDefault](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CacheDefault)
&nbsp; 
当创建默认缓冲池时发生。


![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CacheResolve](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CacheResolve)
&nbsp; 
当创建缓冲池出现异常时发生。


## 备注 ##

配置文件示例：

	<configSections>
	  <!-- 这里的 Section 名称必须为 cyjb.cache -->
	  <section name="cyjb.cache" type="Cyjb.Utility.CacheSection, Cyjb" />
	</configSections>
	<cyjb.cache>
	  <!-- key 是缓冲池的键，cacheType 是缓冲池的类型，option 是缓冲池构造函数参数的名称和相应的值。 -->
	  <cache key="Cyjb.EnumDescriptionCache" cacheType="Cyjb.Utility.LruCacheNoSync`2, Cyjb">
	    <option name="maxSize" value="100" />
	  </cache>
	</cyjb.cache>



## 请参见 ##

**参考**

 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
