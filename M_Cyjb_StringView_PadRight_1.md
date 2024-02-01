# StringView.PadRight 方法 (Int32, Char)
 

返回一个新字符串，在当前字符串视图的末尾填充指定字符来达到指定的总长度。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public StringView PadRight(
	int totalWidth,
	char paddingChar
)
```


#### 参数
&nbsp;<dl><dt>totalWidth</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />结果字符串中的字符数。</dd><dt>paddingChar</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要填充的字符。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />填充后的结果。根据参数的不同可能会创建新的字符串。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*totalWidth* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_PadRight">PadRight 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />