# StringBuilderUtil.Append 方法 
 

向当前 <a href="https://learn.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank" rel="noopener noreferrer">StringBuilder</a> 中追加指定的字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static StringBuilder Append(
	this StringBuilder text,
	StringView value
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank" rel="noopener noreferrer">System.Text.StringBuilder</a><br />要修改的 <a href="https://learn.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank" rel="noopener noreferrer">StringBuilder</a> 实例。</dd><dt>value</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />要追加的字符串视图。</dd></dl>

#### 返回值
Type: <a href="https://learn.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank" rel="noopener noreferrer">StringBuilder</a><br />完成追加操作后的 *text*。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://learn.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank" rel="noopener noreferrer">StringBuilder</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_Text_StringBuilderUtil">StringBuilderUtil 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />