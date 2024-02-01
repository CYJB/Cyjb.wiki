# CharUtil.IsAnyLineSeparator 方法 
 

返回当前字符是否是行分隔符，包含 `'\n'`, `'\r'`, `'\u0085'`, `'\u2028'` 和 `'\u2029'`。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static bool IsAnyLineSeparator(
	this char ch
)
```


#### 参数
&nbsp;<dl><dt>ch</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要检查的字符。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />当前字符是否是行分隔符。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_CharUtil">CharUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />