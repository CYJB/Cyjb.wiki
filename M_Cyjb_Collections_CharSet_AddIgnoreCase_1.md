# CharSet.AddIgnoreCase 方法 (Char, CultureInfo)
 

向当前集内添加字符及其相应的大/小写字母，并返回一个指示是否已成功添加字符的值。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool AddIgnoreCase(
	char ch,
	CultureInfo? culture = null
)
```


#### 参数
&nbsp;<dl><dt>ch</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要添加到 <a href="T_Cyjb_Collections_CharSet">CharSet</a> 的中的字符。</dd><dt>culture (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />大小写转换使用的区域信息。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果该字符的任意大/小写已添加到集内，则为 `true`； 如果该字符的全部大小写都已在集内，则为 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Collections_CharSet">CharSet 类</a><br /><a href="Overload_Cyjb_Collections_CharSet_AddIgnoreCase">AddIgnoreCase 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />