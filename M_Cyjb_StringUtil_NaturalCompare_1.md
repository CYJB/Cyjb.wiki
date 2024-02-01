# StringUtil.NaturalCompare 方法 (String, String, CultureInfo, CompareOptions)
 

比较两个字符串，字符串中的数字部分会按照数字顺序比较。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static int NaturalCompare(
	string? strA,
	string? strB,
	CultureInfo? culture,
	CompareOptions options
)
```


#### 参数
&nbsp;<dl><dt>strA</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要比较的第一个字符串。</dd><dt>strB</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要比较的第二个字符串。</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />区域性特定的比较信息。如果 *culture* 为 `null`， 则使用当前区域性。</dd><dt>options</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.globalization.compareoptions" target="_blank" rel="noopener noreferrer">System.Globalization.CompareOptions</a><br />要在执行比较时使用的选项（如忽略大小写或符号）。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />一个 32 位带符号整数，指示两个字符串之间的顺序。
&nbsp;<table><tr><th>值</th><th>条件</th></tr><tr><td>小于零</td><td>*strA* 在排序顺序中位于 *strB* 之前。</td></tr><tr><td>零</td><td>*strA* 和 *strB* 在排序顺序中的位置相同。</td></tr><tr><td>大于零</td><td>*strA* 在排序顺序中位于 *strB* 之后。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringUtil">StringUtil 类</a><br /><a href="Overload_Cyjb_StringUtil_NaturalCompare">NaturalCompare 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />