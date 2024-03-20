# TextSpan.OverlapsWith 方法 
 

返回指定的 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 是否与当前范围存在重叠。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool OverlapsWith(
	TextSpan span
)
```


#### 参数
&nbsp;<dl><dt>span</dt><dd>Type: <a href="T_Cyjb_Text_TextSpan">Cyjb.Text.TextSpan</a><br />要检查的范围。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果指定的范围与当前范围存在重叠，则为 `true`；否则为 `false`。 对于空的范围，也会返回 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Text_TextSpan">TextSpan 结构</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />