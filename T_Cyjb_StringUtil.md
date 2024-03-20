# StringUtil 类
 

提供 <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a> 类的扩展方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.StringUtil<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static class StringUtil
```

The StringUtil type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_AsView">AsView(String)</a></td><td>
返回当前字符串的视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_AsView_1">AsView(String, Int32)</a></td><td>
创建指定字符串从指定索引开始的视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_AsView_2">AsView(String, Int32, Int32)</a></td><td>
创建指定字符串从指定索引开始的视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_IsNullOrEmpty">IsNullOrEmpty</a></td><td>
判断指定的字符串是否是 `null` 或者 <a href="https://docs.microsoft.com/dotnet/api/system.string.empty" target="_blank" rel="noopener noreferrer">Empty</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_IsNullOrWhiteSpace">IsNullOrWhiteSpace</a></td><td>
判断指定的字符串是否是 `null`、<a href="https://docs.microsoft.com/dotnet/api/system.string.empty" target="_blank" rel="noopener noreferrer">Empty</a> 或者仅由空白字符组成。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_NaturalCompare_2">NaturalCompare(String, String, StringComparison)</a></td><td>
比较两个字符串，字符串中的数字部分会按照数字顺序比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_NaturalCompare">NaturalCompare(String, String, Boolean, CultureInfo)</a></td><td>
比较两个字符串，字符串中的数字部分会按照数字顺序比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_NaturalCompare_1">NaturalCompare(String, String, CultureInfo, CompareOptions)</a></td><td>
比较两个字符串，字符串中的数字部分会按照数字顺序比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_ReplacePattern">ReplacePattern(String, String, String)</a></td><td>
使用指定的字符串替换与指定正则表达式模式匹配的所有字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_ReplacePattern_1">ReplacePattern(String, String, String, RegexOptions)</a></td><td>
使用指定的字符串替换与指定正则表达式模式匹配的所有字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_Reverse">Reverse</a></td><td>
返回指定字符串的字符顺序是相反的字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeEscape_1">UnicodeEscape(ReadOnlySpan(Char), Boolean)</a></td><td>
返回当前字符串的 Unicode 转义字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeEscape_2">UnicodeEscape(String, Boolean)</a></td><td>
返回当前字符串的 Unicode 转义字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeEscape">UnicodeEscape(StringView, Boolean)</a></td><td>
返回当前字符串视图的 Unicode 转义字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeUnescape_1">UnicodeUnescape(ReadOnlySpan(Char))</a></td><td>
将字符串中的 \u,\U 和 \x 转义转换为对应的字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeUnescape_2">UnicodeUnescape(String)</a></td><td>
将字符串中的 \u,\U 和 \x 转义转换为对应的字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringUtil_UnicodeUnescape">UnicodeUnescape(StringView)</a></td><td>
将字符串视图中的 \u,\U 和 \x 转义转换为对应的字符。</td></tr></table>&nbsp;
<a href="#stringutil-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />