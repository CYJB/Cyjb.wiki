# ReadOnlyPrefixTree(*TValue*) 构造函数 (IEnumerable(KeyValuePair(String, *TValue*)))
 

使用指定的内容初始化 <a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">ReadOnlyPrefixTree(TValue)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public ReadOnlyPrefixTree(
	IEnumerable<KeyValuePair<string, TValue>> collection
)
```


#### 参数
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keyvaluepair-2" target="_blank" rel="noopener noreferrer">KeyValuePair</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">*TValue*</a>))<br />要填充到前缀树中的内容。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*collection* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*collection* 包含重复键。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">ReadOnlyPrefixTree(TValue) 类</a><br /><a href="Overload_Cyjb_Collections_ReadOnlyPrefixTree_1__ctor">ReadOnlyPrefixTree(TValue) 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />