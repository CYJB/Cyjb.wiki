# StringView.StartsWith 方法 (Char)
 

返回当前字符串视图的开头是否与指定的字符匹配。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool StartsWith(
	char value
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要比较的字符。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果 *value* 与当前字符串视图的开头匹配，则返回 `true`； 否则返回 `false`。

## Remarks
查找时使用区分大小写和不区分区域性的序列比较。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_StartsWith">StartsWith 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />