# ReadOnlyPrefixTree(*TValue*).ContainsKey 方法 
 

确定当前前缀树是否包含带有指定键的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public override bool ContainsKey(
	string key
)
```


#### 参数
&nbsp;<dl><dt>key</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要在当前前缀树中定位的键。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前前缀树包含包含具有键的元素，则为 `true`；否则为 `false`。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.containskey#system-collections-generic-idictionary-2-containskey(-0)" target="_blank" rel="noopener noreferrer">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br /><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2.containskey#system-collections-generic-ireadonlydictionary-2-containskey(-0)" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*key* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">ReadOnlyPrefixTree(TValue) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />