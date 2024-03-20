# ConcurrentLruCache(*TKey*, *TValue*).TryGet 方法 
 

尝试从缓存中获取与指定的键关联的对象。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool TryGet(
	TKey key,
	out TValue value
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a><br />要获取的对象的键。</dd><dt>value</dt><dd>Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TValue*</a><br />此方法返回时，*value* 包含缓存中具有指定键的对象； 如果操作失败，则包含默认值。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果在缓存中找到该键，则为 `true`； 否则为 `false`。

#### 实现
<a href="M_Cyjb_Cache_ICache_2_TryGet">ICache(TKey, TValue).TryGet(TKey, TValue)</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue) 类</a><br /><a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />