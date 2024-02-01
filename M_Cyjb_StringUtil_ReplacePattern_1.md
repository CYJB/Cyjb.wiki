# StringUtil.ReplacePattern 方法 (String, String, String, RegexOptions)
 

使用指定的字符串替换与指定正则表达式模式匹配的所有字符串。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static string? ReplacePattern(
	this string? text,
	string pattern,
	string replacement,
	RegexOptions options
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要搜索匹配项的字符串。</dd><dt>pattern</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要匹配的正则表达式模式。</dd><dt>replacement</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />替换字符串。</dd><dt>options</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">System.Text.RegularExpressions.RegexOptions</a><br />正则表达式的匹配选项。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />被替换后的新字符串。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_StringUtil">StringUtil 类</a><br /><a href="Overload_Cyjb_StringUtil_ReplacePattern">ReplacePattern 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />