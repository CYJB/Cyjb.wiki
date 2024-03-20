# ICache(*TKey*, *TValue*) 接口
 

表示缓冲池的接口。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public interface ICache<TKey, TValue>

```


#### 类型参数
&nbsp;<dl><dt>TKey</dt><dd>缓存对象的键的类型。</dd><dt>TValue</dt><dd>缓存对象的类型。</dd></dl>&nbsp;
The ICache(TKey, TValue) type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_Add">Add</a></td><td>
将指定的键和对象添加到缓存中，无论键是否存在。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_Clear">Clear</a></td><td>
清空缓存中的所有对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_Contains">Contains</a></td><td>
确定缓存中是否包含指定的键。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_GetOrAdd">GetOrAdd(TKey, Func(TKey, TValue))</a></td><td>
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_GetOrAdd__1">GetOrAdd(TArg)(TKey, TArg, Func(TKey, TArg, TValue))</a></td><td>
从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_Remove">Remove</a></td><td>
从缓存中移除具有指定键的对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Cache_ICache_2_TryGet">TryGet</a></td><td>
尝试从缓存中获取与指定的键关联的对象。</td></tr></table>&nbsp;
<a href="#icache(*tkey*,-*tvalue*)-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />