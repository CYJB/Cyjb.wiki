# StringView&nbsp;Implicit 转换 (StringView to ReadOnlySpan(Char))
 

允许从 <a href="T_Cyjb_StringView">StringView</a> 隐式转换为 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static implicit operator ReadOnlySpan<char> (
	StringView value
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />要转换的字符串视图。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />转换得到的 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_op_Implicit">Implicit 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />