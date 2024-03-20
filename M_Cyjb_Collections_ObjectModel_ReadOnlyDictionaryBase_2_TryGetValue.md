# ReadOnlyDictionaryBase(*TKey*, *TValue*).TryGetValue 方法 
 

获取与指定键关联的值。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public abstract bool TryGetValue(
	TKey key,
	out TValue value
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">*TKey*</a><br />要获取其值的键。</dd><dt>value</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">*TValue*</a><br />如果找到指定键，则返回与该键相关联的值； 否则返回 *value* 参数的类型的默认值。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前字典包含具有指定键的元素，则为 `true`；否则为 `false`。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.trygetvalue#system-collections-generic-idictionary-2-trygetvalue(-0-1@)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br /><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2.trygetvalue#system-collections-generic-ireadonlydictionary-2-trygetvalue(-0-1@)" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">ReadOnlyDictionaryBase(TKey, TValue) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />