# ConcurrentLruCache(*TKey*, *TValue*) 类
 

表示使用改进的 LRU（最近最少使用）算法的线程安全对象缓冲池。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Cache.ConcurrentLruCache(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public sealed class ConcurrentLruCache<TKey, TValue> : ICache<TKey, TValue>

```


#### 类型参数
&nbsp;<dl><dt>TKey</dt><dd>缓存对象的键的类型。</dd><dt>TValue</dt><dd>缓存对象的类型。</dd></dl>&nbsp;
The ConcurrentLruCache(TKey, TValue) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2__ctor">ConcurrentLruCache(TKey, TValue)(Int32)</a></td><td>
使用指定的最大对象数目初始化 ConcurrentLruCache(TKey, TValue) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2__ctor_1">ConcurrentLruCache(TKey, TValue)(Int32, Double)</a></td><td>
使用指定的最大对象数目和热对象所占的百分比初始化 ConcurrentLruCache(TKey, TValue) 类的新实例。</td></tr></table>&nbsp;
<a href="#concurrentlrucache(*tkey*,-*tvalue*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Cache_ConcurrentLruCache_2_Count">Count</a></td><td>
获取实际包含在缓存中的对象数目。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Cache_ConcurrentLruCache_2_MaxSize">MaxSize</a></td><td>
获取缓存中可以保存的最大对象数目。</td></tr></table>&nbsp;
<a href="#concurrentlrucache(*tkey*,-*tvalue*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_Add">Add</a></td><td>
将指定的键和对象添加到缓存中，无论键是否存在。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_Clear">Clear</a></td><td>
清空缓存中的所有对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_Contains">Contains</a></td><td>
确定缓存中是否包含指定的键。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_GetOrAdd">GetOrAdd(TKey, Func(TKey, TValue))</a></td><td>
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_GetOrAdd__1">GetOrAdd(TArg)(TKey, TArg, Func(TKey, TArg, TValue))</a></td><td>
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_Remove">Remove</a></td><td>
从缓存中移除具有指定键的对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ConcurrentLruCache_2_TryGet">TryGet</a></td><td>
尝试从缓存中获取与指定的键关联的对象。</td></tr></table>&nbsp;
<a href="#concurrentlrucache(*tkey*,-*tvalue*)-类">Back to Top</a>

## Remarks
关于改进的 LRU（最近最少使用）算法，可以参考我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/LruCache.html" target="_blank" rel="noopener noreferrer">
            《一个改进 LRU 算法的缓冲池》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/LruCache.html" target="_blank" rel="noopener noreferrer">
            《一个改进 LRU 算法的缓冲池》</a><br />