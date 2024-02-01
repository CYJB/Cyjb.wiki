# CharUtil.Width 方法 (String, Int32)
 

返回指定字符串中位于指定位置的字符的宽度。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static int Width(
	string str,
	ref int index
)
```


#### 参数
&nbsp;<dl><dt>str</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要获取宽度的字符字符串。</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />*str* 中的字符位置，并在方法调用之后设置为下一个字符位置， 会识别可能的 Unicode 代理项对。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />*str* 中指定字符的宽度，结果可能是 `0`、`1` 或 `2`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*str* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.indexoutofrangeexception" target="_blank" rel="noopener noreferrer">IndexOutOfRangeException</a></td><td>*index* 大于等于字符串的长度或小于零。</td></tr></table>

## Remarks
此方法基于 Unicode 标准 13.0.0 版。详情请参见 <a href="http://www.unicode.org/reports/tr11/" target="_blank" rel="noopener noreferrer">Unicode Standard Annex #11 EAST ASIAN WIDTH</a>。 返回 `0` 表示控制字符、非间距字符或格式字符，`1` 表示半角字符， `2` 表示全角字符。

## 参见


#### Reference
<a href="T_Cyjb_CharUtil">CharUtil 类</a><br /><a href="Overload_Cyjb_CharUtil_Width">Width 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />

#### Other Resources
<a href="http://www.unicode.org/reports/tr11/" target="_blank" rel="noopener noreferrer">Unicode Standard Annex #11 EAST ASIAN WIDTH</a><br />