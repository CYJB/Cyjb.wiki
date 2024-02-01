# TextSpan&nbsp;Implicit 转换 (Range to TextSpan)
 

允许从 <a href="https://learn.microsoft.com/dotnet/api/system.range" target="_blank" rel="noopener noreferrer">Range</a> 隐式转换为 <a href="T_Cyjb_Text_TextSpan">TextSpan</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static implicit operator TextSpan (
	Range range
)
```


#### 参数
&nbsp;<dl><dt>range</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.range" target="_blank" rel="noopener noreferrer">System.Range</a><br />要转换的范围。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_TextSpan">TextSpan</a><br />转换得到的 <a href="T_Cyjb_Text_TextSpan">TextSpan</a>。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*range* 包含从结尾进行的索引。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_TextSpan">TextSpan 结构</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />