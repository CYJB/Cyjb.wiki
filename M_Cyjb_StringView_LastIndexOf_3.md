# StringView.LastIndexOf 方法 (ReadOnlySpan(Char), StringComparison)
 

返回当前字符串视图中指定字符串最后一次出现的索引。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public int LastIndexOf(
	ReadOnlySpan<char> value,
	StringComparison comparisonType
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">System.ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />要检查的字符串。</dd><dt>comparisonType</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.stringcomparison" target="_blank" rel="noopener noreferrer">System.StringComparison</a><br />比较中要使用的规则。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />*value* 最后一次出现的索引，如果不存在则返回 `-1`。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_LastIndexOf">LastIndexOf 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />