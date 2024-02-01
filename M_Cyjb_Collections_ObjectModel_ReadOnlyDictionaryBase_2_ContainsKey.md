# ReadOnlyDictionaryBase(*TKey*, *TValue*).ContainsKey 方法 
 

确定当前字典是否包含带有指定键的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public abstract bool ContainsKey(
	TKey key
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">*TKey*</a><br />要在当前字典中定位的键。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前字典包含包含具有键的元素，则为 `true`；否则为 `false`。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.containskey#system-collections-generic-idictionary-2-containskey(-0)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br /><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2.containskey#system-collections-generic-ireadonlydictionary-2-containskey(-0)" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">ReadOnlyDictionaryBase(TKey, TValue) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />