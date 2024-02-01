# DictionaryBase(*TKey*, *TValue*).Add 方法 
 

向当前字典添加一个带有所提供的键和值的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public abstract void Add(
	TKey key,
	TValue value
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_DictionaryBase_2">*TKey*</a><br />要添加的元素的键。</dd><dt>value</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_DictionaryBase_2">*TValue*</a><br />要添加的元素的值。</dd></dl>

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.add#system-collections-generic-idictionary-2-add(-0-1)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).Add(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>当前字典中已存在具有相同键的元素。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_DictionaryBase_2">DictionaryBase(TKey, TValue) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />