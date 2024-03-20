# StringView.TrimStart 方法 (Char[])
 

从当前字符串视图删除指定字符数组的前导匹配项。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public StringView TrimStart(
	params char[]? trimChars
)
```


#### 参数
&nbsp;<dl><dt>trimChars</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a>[]<br />要删除的字符数组。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />删除前导字符后的剩余字符串视图。

## Remarks
如果 *trimChars* 为 `null` 或空数组，则删除所有空白字符。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_TrimStart">TrimStart 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />