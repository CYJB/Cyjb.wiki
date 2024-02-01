# StringView.Join 方法 (ReadOnlySpan(Char), IEnumerable(StringView))
 

连接字符串视图数组，每个成员之间使用指定的分隔符。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static StringView Join(
	ReadOnlySpan<char> separator,
	IEnumerable<StringView> texts
)
```


#### 参数
&nbsp;<dl><dt>separator</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">System.ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />用作分隔符的字符。</dd><dt>texts</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_StringView">StringView</a>)<br />要连接的字符串视图数组。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />连接结果。根据参数的不同可能会创建新的字符串。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Join">Join 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />