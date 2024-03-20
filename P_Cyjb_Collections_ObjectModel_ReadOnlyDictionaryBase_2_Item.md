# ReadOnlyDictionaryBase(*TKey*, *TValue*).Item 属性 
 

获取或设置具有指定键的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public TValue this[
	TKey key
] { get; set; }
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">*TKey*</a><br />要获取或设置的元素的键。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">*TValue*</a><br />指定键对应的值。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.item#system-collections-generic-idictionary-2-item(-0)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).Item(TKey)</a><br /><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2.item#system-collections-generic-ireadonlydictionary-2-item(-0)" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr><tr><td><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keynotfoundexception" target="_blank" rel="noopener noreferrer">KeyNotFoundException</a></td><td>未找到指定的 *key*。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.notsupportedexception" target="_blank" rel="noopener noreferrer">NotSupportedException</a></td><td>设置时总是引发。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">ReadOnlyDictionaryBase(TKey, TValue) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />