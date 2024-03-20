# DictionaryEqualityComparer(*TKey*, *TValue*).Equals 方法 (IReadOnlyDictionary(*TKey*, *TValue*), IReadOnlyDictionary(*TKey*, *TValue*))
 

确定指定的对象是否相等。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public override bool Equals(
	IReadOnlyDictionary<TKey, TValue>? left,
	IReadOnlyDictionary<TKey, TValue>? right
)
```


#### 参数
&nbsp;<dl><dt>left</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlyDictionary</a>(<a href="T_Cyjb_Collections_DictionaryEqualityComparer_2">*TKey*</a>, <a href="T_Cyjb_Collections_DictionaryEqualityComparer_2">*TValue*</a>)<br />要比较的第一个 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue)</a> 的对象。</dd><dt>right</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlyDictionary</a>(<a href="T_Cyjb_Collections_DictionaryEqualityComparer_2">*TKey*</a>, <a href="T_Cyjb_Collections_DictionaryEqualityComparer_2">*TValue*</a>)<br />要比较的第二个 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue)</a> 的对象。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果指定的对象相等，则为 `true`；否则为 `false`。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1.equals#system-collections-generic-iequalitycomparer-1-equals(-0-0)" target="_blank" rel="noopener noreferrer">IEqualityComparer(T).Equals(T, T)</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Collections_DictionaryEqualityComparer_2">DictionaryEqualityComparer(TKey, TValue) 类</a><br /><a href="Overload_Cyjb_Collections_DictionaryEqualityComparer_2_Equals">Equals 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />