# StringView.ReplaceLineEndings 方法 (String)
 

将当前字符串视图中的所有换行序列替换为 *replacementText*。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public StringView ReplaceLineEndings(
	string replacementText
)
```


#### 参数
&nbsp;<dl><dt>replacementText</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要替换到的字符串。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />替换换行符后的字符串视图。

## Remarks
识别与 <a href="https://learn.microsoft.com/dotnet/api/system.string.replacelineendings#system-string-replacelineendings" target="_blank" rel="noopener noreferrer">ReplaceLineEndings()</a> 相同的换行序列，具体为 CR (U+000D)、LF (U+000A)、CRLF (U+000D U+000A)、NEL (U+0085)、LS (U+2028)、FF (U+000C)和 PS (U+2029)。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_ReplaceLineEndings">ReplaceLineEndings 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />