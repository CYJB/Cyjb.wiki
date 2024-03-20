# ConcurrentLruCache(*TKey*, *TValue*).GetOrAdd 方法 (*TKey*, Func(*TKey*, *TValue*))
 

从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public TValue GetOrAdd(
	TKey key,
	Func<TKey, TValue> valueFactory
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a><br />要获取的对象的键。</dd><dt>valueFactory</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.func-2" target="_blank" rel="noopener noreferrer">System.Func</a>(<a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a>, <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TValue*</a>)<br />用于根据键生成新对象的函数。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TValue*</a><br />如果在缓存中找到该键，则为对应的对象；否则为 *valueFactory* 返回的新对象。

#### 实现
<a href="M_Cyjb_Cache_ICache_2_GetOrAdd">ICache(TKey, TValue).GetOrAdd(TKey, Func(TKey, TValue))</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue) 类</a><br /><a href="Overload_Cyjb_Cache_ConcurrentLruCache_2_GetOrAdd">GetOrAdd 重载</a><br /><a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />