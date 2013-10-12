# LruCacheNoSync&lt;TKey, TValue&gt; 类 #

表示使用改进的 LRU（最近最少使用）算法的对象缓冲池，不包含多线程同步。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Utility.LruCacheNoSync](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)>

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class LruCacheNoSync<TKey, TValue> : ICache<TKey, TValue>

**类型参数**

TKey : 缓存对象的键的类型。

TValue : 缓存对象的类型。

**LruCacheNoSync&lt;TKey, TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCacheNoSync&lt;TKey, TValue&gt;(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2..ctor_Int32)
&nbsp; 
使用指定的最大对象数目初始化 [LruCacheNoSync&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCacheNoSync&lt;TKey, TValue&gt;(int, double)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2..ctor_Int32,Double)
&nbsp; 
使用指定的最大对象数目和热对象所占的百分比初始化 [LruCacheNoSync&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.Count)
&nbsp; 
获取实际包含在缓存中的对象数目。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[MaxSize](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.MaxSize)
&nbsp; 
获取缓存中可以保存的最大对象数目。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.Add)
&nbsp; 
将指定的键和对象添加到缓存中，无论键是否存在。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.Clear)
&nbsp; 
清空缓存中的所有对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.Contains)
&nbsp; 
确定缓存中是否包含指定的键。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd(TKey, Func&lt;TKey, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,Func{TKey,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd&lt;TArg&gt;(TKey, TArg, Func&lt;TKey, TArg, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg,Func{TKey,TArg,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd&lt;TArg0, TArg1&gt;(TKey, TArg0, TArg1, Func&lt;TKey, TArg0, TArg1, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue})
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.Remove)
&nbsp; 
从缓存中移除具有指定键的对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TryGet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.TryGet)
&nbsp; 
尝试从缓存中获取与指定的键关联的对象。


## 备注 ##


该类不包含多线程同步，请仅在单线程应用中使用。

关于改进的 LRU（最近最少使用）算法，可以参考我的博文[《一个改进 LRU 算法的缓冲池》](http://www.cnblogs.com/cyjb/archive/p/LruCache.html)。


## 请参见 ##

**参考**

 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

**其它资源**

 - [《一个改进 LRU 算法的缓冲池》](http://www.cnblogs.com/cyjb/archive/p/LruCache.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
