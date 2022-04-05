# StringUtil.Combine 方法 
 

使用指定字符串，替换原字符串中连续的满足指定条件的字符。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public static string Combine(
	this string text,
	Predicate<char> predicate,
	string replace
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要合并连续字符的字符串。</dd><dt>predicate</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.predicate-1" target="_blank" rel="noopener noreferrer">System.Predicate</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />要合并的字符满足的条件。</dd><dt>replace</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要替换连续字符的字符串。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />合并完成的字符串。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_StringUtil">StringUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />