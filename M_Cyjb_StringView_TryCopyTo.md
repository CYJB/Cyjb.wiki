# StringView.TryCopyTo 方法 
 

将当前字符串视图的内容复制到目标范围。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool TryCopyTo(
	Span<char> destination
)
```


#### 参数
&nbsp;<dl><dt>destination</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">System.Span</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />要将内容复制到的目标。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果成功复制数据，则为 `true`；如果目标太短无法容纳字符串视图的内容，则为 `false`。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />