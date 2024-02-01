# ConcurrentLruCache(*TKey*, *TValue*).GetOrAdd(*TArg*) 方法 (*TKey*, *TArg*, Func(*TKey*, *TArg*, *TValue*))
 

从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public TValue GetOrAdd<TArg>(
	TKey key,
	TArg arg,
	Func<TKey, TArg, TValue> valueFactory
)

```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a><br />要获取的对象的键。</dd><dt>arg</dt><dd>Type: *TArg*<br />用于生成新对象的参数。</dd><dt>valueFactory</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.func-3" target="_blank" rel="noopener noreferrer">System.Func</a>(<a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a>, *TArg*, <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TValue*</a>)<br />用于根据键和参数生成新对象的函数。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>TArg</dt><dd>参数的类型。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TValue*</a><br />如果在缓存中找到该键，则为对应的对象；否则为 *valueFactory* 返回的新对象。

#### 实现
<a href="M_Cyjb_Cache_ICache_2_GetOrAdd__1">ICache(TKey, TValue).GetOrAdd(TArg)(TKey, TArg, Func(TKey, TArg, TValue))</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue) 类</a><br /><a href="Overload_Cyjb_Cache_ConcurrentLruCache_2_GetOrAdd">GetOrAdd 重载</a><br /><a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />