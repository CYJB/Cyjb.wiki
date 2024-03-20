# ConcurrentLruCache(*TKey*, *TValue*).Contains 方法 
 

确定缓存中是否包含指定的键。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool Contains(
	TKey key
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Cache_ConcurrentLruCache_2">*TKey*</a><br />要在缓存中查找的键。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果缓存中包含具有指定键的元素，则为 `true`；否则为 `false`。

#### 实现
<a href="M_Cyjb_Cache_ICache_2_Contains">ICache(TKey, TValue).Contains(TKey)</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue) 类</a><br /><a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />