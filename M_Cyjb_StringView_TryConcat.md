# StringView.TryConcat 方法 
 

尝试连接指定的字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public bool TryConcat(
	StringView other,
	out StringView result
)
```


#### 参数
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />要连接的字符串视图。</dd><dt>result</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />连接的结果字符串视图。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前字符串视图与 *other* 是从相同字符串创建的， 且首尾相接时表示可以连接，返回 `true`，并将连接结果通过 *result* 返回； 或者两个字符串视图其中之一为空，不需要连接时也会返回 `true`； 否则返回 `false`，*result* 会返回空。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />