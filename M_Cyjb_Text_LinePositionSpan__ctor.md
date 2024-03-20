# LinePositionSpan 构造函数 
 

使用指定的起始和结束位置初始化。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public LinePositionSpan(
	LinePosition start,
	LinePosition end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Cyjb_Text_LinePosition">Cyjb.Text.LinePosition</a><br />起始行位置。</dd><dt>end</dt><dd>Type: <a href="T_Cyjb_Text_LinePosition">Cyjb.Text.LinePosition</a><br />结束起始行位置（不含）。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*end* 小于 *start*。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_LinePositionSpan">LinePositionSpan 结构</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />