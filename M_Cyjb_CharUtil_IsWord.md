# CharUtil.IsWord 方法 
 

返回当前字符是否是单词字符。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static bool IsWord(
	this char ch
)
```


#### 参数
&nbsp;<dl><dt>ch</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要判断的字符。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前字符是单词字符，则返回 `true`；否则返回 `false`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Remarks
单词字符包括：
&nbsp;<table><tr><td>Ll</td><td>小写字母</td></tr><tr><td>Lu</td><td>大写字母</td></tr><tr><td>Lt</td><td>词首字母大写的字母</td></tr><tr><td>Lo</td><td>其它字母</td></tr><tr><td>Lm</td><td>修饰符字母</td></tr><tr><td>Mn</td><td>非间距标记</td></tr><tr><td>Nd</td><td>十进制数字</td></tr><tr><td>Pc</td><td>连接符标点</td></tr><tr><td>U+200C</td><td>ZERO WIDTH NON-JOINER</td></tr><tr><td>U+200D</td><td>ZERO WIDTH JOINER</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_CharUtil">CharUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />