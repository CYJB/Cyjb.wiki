# ReadOnlyPrefixTree(*TValue*).TryMatchShortest 方法 
 

匹配最短的前缀。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public bool TryMatchShortest(
	ReadOnlySpan<char> text,
	out KeyValuePair<string, TValue> pair
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">System.ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />要匹配的文本。</dd><dt>pair</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keyvaluepair-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.KeyValuePair</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">*TValue*</a>)<br />如果找到了需要的匹配，则返回相应的键值对； 否则返回 *pair* 参数的类型的默认值。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前前缀树找到了最短的匹配，则为 `true`；否则为 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyPrefixTree_1">ReadOnlyPrefixTree(TValue) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />