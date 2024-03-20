# ConcurrentLruCache(*TKey*, *TValue*) 构造函数 (Int32, Double)
 

使用指定的最大对象数目和热对象所占的百分比初始化 <a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Cache">Cyjb.Cache</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public ConcurrentLruCache(
	int maxSize,
	double hotPrecent
)
```


#### 参数
&nbsp;<dl><dt>maxSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />缓存中可以保存的最大对象数目，必须大于等于 2。</dd><dt>hotPrecent</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.double" target="_blank" rel="noopener noreferrer">System.Double</a><br />热对象所占的百分比。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Cache_ConcurrentLruCache_2">ConcurrentLruCache(TKey, TValue) 类</a><br /><a href="Overload_Cyjb_Cache_ConcurrentLruCache_2__ctor">ConcurrentLruCache(TKey, TValue) 重载</a><br /><a href="N_Cyjb_Cache">Cyjb.Cache 命名空间</a><br />