# LineLocatorUtil.GetSpan 方法 
 

返回指定文本范围的行位置范围。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static LinePositionSpan GetSpan(
	this LineLocator? locator,
	TextSpan span
)
```


#### 参数
&nbsp;<dl><dt>locator</dt><dd>Type: <a href="T_Cyjb_Text_LineLocator">Cyjb.Text.LineLocator</a><br />行定位器。</dd><dt>span</dt><dd>Type: <a href="T_Cyjb_Text_TextSpan">Cyjb.Text.TextSpan</a><br />要转换的文本范围。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_LinePositionSpan">LinePositionSpan</a><br />指定文本范围对应的行位置范围。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="T_Cyjb_Text_LineLocator">LineLocator</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_Text_LineLocatorUtil">LineLocatorUtil 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />