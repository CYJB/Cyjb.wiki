# ICache&lt;TKey, TValue&gt; 接口 #

表示缓冲池的接口。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public interface ICache<TKey, TValue>

**类型参数**

TKey : 缓存对象的键的类型。

TValue : 缓存对象的类型。

**ICache&lt;TKey, TValue&gt;** 接口公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.Add)
&nbsp; 
将指定的键和对象添加到缓存中，无论键是否存在。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.Clear)
&nbsp; 
清空缓存中的所有对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.Contains)
&nbsp; 
确定缓存中是否包含指定的键。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd(TKey, Func&lt;TKey, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.GetOrAdd_TKey,Func{TKey,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd&lt;TArg&gt;(TKey, TArg, Func&lt;TKey, TArg, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.GetOrAdd_TKey,TArg,Func{TKey,TArg,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd&lt;TArg0, TArg1&gt;(TKey, TArg0, TArg1, Func&lt;TKey, TArg0, TArg1, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.Remove)
&nbsp; 
从缓存中移除具有指定键的对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TryGet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2.TryGet)
&nbsp; 
尝试从缓存中获取与指定的键关联的对象。


## 请参见 ##

**参考**

 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
