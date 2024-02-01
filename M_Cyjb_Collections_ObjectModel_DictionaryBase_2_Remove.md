# DictionaryBase(*TKey*, *TValue*).Remove 方法 
 

从当字典中移除包含指定键的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public abstract bool Remove(
	TKey key
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_DictionaryBase_2">*TKey*</a><br />要移除的元素的键。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果成功移除该元素，则为 `true`；否则为 `false`。 如果在原始字典中没有找到指定键，也会返回 `false`。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.remove#system-collections-generic-idictionary-2-remove(-0)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).Remove(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_DictionaryBase_2">DictionaryBase(TKey, TValue) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />