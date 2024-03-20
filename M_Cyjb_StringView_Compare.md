# StringView.Compare 方法 (StringView, StringView, CultureInfo, CompareOptions)
 

比较两个字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static int Compare(
	StringView viewA,
	StringView viewB,
	CultureInfo? culture,
	CompareOptions options
)
```


#### 参数
&nbsp;<dl><dt>viewA</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />要比较的第一个字符串视图。</dd><dt>viewB</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a><br />要比较的第二个字符串视图。</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />比较时使用的区域特性。</dd><dt>options</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.globalization.compareoptions" target="_blank" rel="noopener noreferrer">System.Globalization.CompareOptions</a><br />比较时使用的选项。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />一个值，指示要比较的字符串视图的相对顺序。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Compare">Compare 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />