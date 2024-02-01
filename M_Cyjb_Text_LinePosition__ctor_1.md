# LinePosition 构造函数 (Int32, Int32, Int32)
 

使用的行号、字符位置和列号初始化。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public LinePosition(
	int line,
	int character,
	int column
)
```


#### 参数
&nbsp;<dl><dt>line</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />行号，从 `1` 开始。</dd><dt>character</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />行内的字符位置，从 `0` 开始。</dd><dt>column</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />列号，从 `1` 开始。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*line* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*character* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*column* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_LinePosition">LinePosition 结构</a><br /><a href="Overload_Cyjb_Text_LinePosition__ctor">LinePosition 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />