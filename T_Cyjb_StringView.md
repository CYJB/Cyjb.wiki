# StringView 结构
 

表示字符串视图，其行为类似 <a href="https://learn.microsoft.com/dotnet/api/system.readonlymemory-1" target="_blank" rel="noopener noreferrer">ReadOnlyMemory(T)</a>，但支持类似 <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a> 的接口。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public readonly struct StringView : IEquatable<StringView>, 
	IEquatable<string>, IComparable, IComparable<StringView>, 
	IComparable<string>, IEnumerable<char>, IEnumerable
```

The StringView type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView__ctor">StringView(String)</a></td><td>
创建指定字符串的视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView__ctor_1">StringView(String, Int32)</a></td><td>
创建指定字符串从指定索引开始的视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView__ctor_2">StringView(String, Int32, Int32)</a></td><td>
创建指定字符串从指定索引开始的视图。</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_StringView_IsEmpty">IsEmpty</a></td><td>
获取当前字符串视图是否是空的。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_StringView_Item">Item</a></td><td>
获取当前字符串视图中位于指定位置的字符。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_StringView_Length">Length</a></td><td>
获取当前字符串视图中的字符数。</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsMemory">AsMemory()</a></td><td>
返回当前字符串视图的 <a href="https://learn.microsoft.com/dotnet/api/system.readonlymemory-1" target="_blank" rel="noopener noreferrer">ReadOnlyMemory(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsMemory_1">AsMemory(Int32)</a></td><td>
返回当前字符串视图的 <a href="https://learn.microsoft.com/dotnet/api/system.readonlymemory-1" target="_blank" rel="noopener noreferrer">ReadOnlyMemory(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsMemory_2">AsMemory(Int32, Int32)</a></td><td>
返回当前字符串视图的 <a href="https://learn.microsoft.com/dotnet/api/system.readonlymemory-1" target="_blank" rel="noopener noreferrer">ReadOnlyMemory(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsSpan">AsSpan()</a></td><td>
返回当前字符串视图的 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsSpan_1">AsSpan(Int32)</a></td><td>
返回当前字符串视图的 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_AsSpan_2">AsSpan(Int32, Int32)</a></td><td>
返回当前字符串视图的 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Compare_1">Compare(StringView, StringView, StringComparison)</a></td><td>
比较两个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Compare">Compare(StringView, StringView, CultureInfo, CompareOptions)</a></td><td>
比较两个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_CompareOrdinal">CompareOrdinal</a></td><td>
通过依次比较字符来比较两个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_CompareTo_1">CompareTo(Object)</a></td><td>
将当前对象与另一个对象进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_CompareTo_2">CompareTo(String)</a></td><td>
将当前对象与另一个字符串进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_CompareTo">CompareTo(StringView)</a></td><td>
将当前对象与同一类型的另一个对象进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Concat_4">Concat(IEnumerable(StringView))</a></td><td>
连接指定字符串视图的数组。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Concat_3">Concat(StringView[])</a></td><td>
连接指定字符串视图的数组。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Concat">Concat(StringView, StringView)</a></td><td>
连接指定的两个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Concat_1">Concat(StringView, StringView, StringView)</a></td><td>
连接指定的三个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Concat_2">Concat(StringView, StringView, StringView, StringView)</a></td><td>
连接指定的四个字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Contains">Contains(Char)</a></td><td>
返回当前字符串视图是否包含指定字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Contains_2">Contains(ReadOnlySpan(Char))</a></td><td>
返回当前字符串视图是否包含指定字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Contains_1">Contains(Char, StringComparison)</a></td><td>
返回当前字符串视图是否包含指定字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Contains_3">Contains(ReadOnlySpan(Char), StringComparison)</a></td><td>
返回当前字符串视图是否包含指定字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_EndsWith">EndsWith(Char)</a></td><td>
返回当前字符串视图的结尾是否与指定的字符匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_EndsWith_1">EndsWith(ReadOnlySpan(Char))</a></td><td>
返回当前字符串视图的结尾是否与指定的字符串匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_EndsWith_2">EndsWith(ReadOnlySpan(Char), StringComparison)</a></td><td>
返回当前字符串视图的结尾是否与指定的字符串匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Equals_2">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Equals_3">Equals(String)</a></td><td>
返回当前对象是否等于另一字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Equals">Equals(StringView)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Equals_4">Equals(String, StringComparison)</a></td><td>
返回当前对象是否等于另一字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Equals_1">Equals(StringView, StringComparison)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_GetOrigin">GetOrigin</a></td><td>
返回字符串视图的原始字符串及其位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf">IndexOf(Char)</a></td><td>
返回当前字符串视图中指定字符首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_4">IndexOf(ReadOnlySpan(Char))</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_1">IndexOf(Char, Int32)</a></td><td>
返回当前字符串视图中指定字符首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_3">IndexOf(Char, StringComparison)</a></td><td>
返回当前字符串视图中指定字符首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_5">IndexOf(ReadOnlySpan(Char), Int32)</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_9">IndexOf(ReadOnlySpan(Char), StringComparison)</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_2">IndexOf(Char, Int32, Int32)</a></td><td>
返回当前字符串视图中指定字符首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_6">IndexOf(ReadOnlySpan(Char), Int32, Int32)</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_8">IndexOf(ReadOnlySpan(Char), Int32, StringComparison)</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOf_7">IndexOf(ReadOnlySpan(Char), Int32, Int32, StringComparison)</a></td><td>
返回当前字符串视图中指定字符串首次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOfAny">IndexOfAny(Char[])</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中第一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOfAny_1">IndexOfAny(Char[], Int32)</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中第一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IndexOfAny_2">IndexOfAny(Char[], Int32, Int32)</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中第一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Insert">Insert</a></td><td>
返回一个新的字符串视图，在当前字符串视图中的指定索引位置插入指定的字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_IsWhiteSpace">IsWhiteSpace</a></td><td>
返回当前字符串视图是否仅由空白字符组成。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Join">Join(Char, StringView[])</a></td><td>
连接字符串视图数组，每个成员之间使用指定的分隔符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Join_1">Join(Char, IEnumerable(StringView))</a></td><td>
连接字符串视图数组，每个成员之间使用指定的分隔符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Join_2">Join(ReadOnlySpan(Char), IEnumerable(StringView))</a></td><td>
连接字符串视图数组，每个成员之间使用指定的分隔符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_Join_3">Join(String, StringView[])</a></td><td>
连接字符串视图数组，每个成员之间使用指定的分隔符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf">LastIndexOf(Char)</a></td><td>
返回当前字符串视图中指定字符最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_4">LastIndexOf(ReadOnlySpan(Char))</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_1">LastIndexOf(Char, Int32)</a></td><td>
返回当前字符串视图中指定字符最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_3">LastIndexOf(Char, StringComparison)</a></td><td>
返回当前字符串视图中指定字符最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_5">LastIndexOf(ReadOnlySpan(Char), Int32)</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_9">LastIndexOf(ReadOnlySpan(Char), StringComparison)</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_2">LastIndexOf(Char, Int32, Int32)</a></td><td>
返回当前字符串视图中指定字符最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_6">LastIndexOf(ReadOnlySpan(Char), Int32, Int32)</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_8">LastIndexOf(ReadOnlySpan(Char), Int32, StringComparison)</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOf_7">LastIndexOf(ReadOnlySpan(Char), Int32, Int32, StringComparison)</a></td><td>
返回当前字符串视图中指定字符串最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOfAny_2">LastIndexOfAny(ReadOnlySpan(Char))</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中最后一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOfAny">LastIndexOfAny(Char[], Int32)</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中最后一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_LastIndexOfAny_1">LastIndexOfAny(Char[], Int32, Int32)</a></td><td>
返回指定字符数组中任意字符在当前字符串视图中最后一个匹配项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_PadLeft">PadLeft(Int32)</a></td><td>
返回一个新字符串，在当前字符串视图的开头填充空格来达到指定的总长度。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_PadLeft_1">PadLeft(Int32, Char)</a></td><td>
返回一个新字符串，在当前字符串视图的开头填充指定字符来达到指定的总长度。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_PadRight">PadRight(Int32)</a></td><td>
返回一个新字符串，在当前字符串视图的末尾填充空格来达到指定的总长度。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_PadRight_1">PadRight(Int32, Char)</a></td><td>
返回一个新字符串，在当前字符串视图的末尾填充指定字符来达到指定的总长度。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Remove">Remove(Int32)</a></td><td>
返回删除当前字符串视图中指定位置之后所有字符的新字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Remove_1">Remove(Int32, Int32)</a></td><td>
返回删除当前字符串视图中指定位置之后指定个数字符的新字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Replace">Replace(Char, Char)</a></td><td>
返回一个新的字符串视图，将当前字符串视图中的指定字符替换为其它字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Replace_1">Replace(String, String)</a></td><td>
返回一个新的字符串视图，将当前字符串视图中的指定字符串替换为其它字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Replace_3">Replace(String, String, StringComparison)</a></td><td>
返回一个新的字符串视图，将当前字符串视图中的指定字符串替换为其它字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Replace_2">Replace(String, String, Boolean, CultureInfo)</a></td><td>
返回一个新的字符串视图，将当前字符串视图中的指定字符串替换为其它字符串。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ReplaceLineEndings">ReplaceLineEndings()</a></td><td>
将当前字符串视图中的所有换行序列替换为 <a href="https://learn.microsoft.com/dotnet/api/system.environment.newline#system-environment-newline" target="_blank" rel="noopener noreferrer">NewLine</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ReplaceLineEndings_1">ReplaceLineEndings(String)</a></td><td>
将当前字符串视图中的所有换行序列替换为 *replacementText*。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Slice">Slice</a></td><td>
返回从指定位置开始指定长度的子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_2">Split(Char[])</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_1">Split(Char, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_4">Split(Char[], StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_6">Split(String, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_8">Split(String[], StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split">Split(Char, Int32, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_3">Split(Char[], Int32, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_5">Split(String, Int32, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Split_7">Split(String[], Int32, StringSplitOptions)</a></td><td>
使用指定的分隔符将字符串视图拆分为子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_StartsWith">StartsWith(Char)</a></td><td>
返回当前字符串视图的开头是否与指定的字符匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_StartsWith_1">StartsWith(ReadOnlySpan(Char))</a></td><td>
返回当前字符串视图的开头是否与指定的字符串匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_StartsWith_2">StartsWith(ReadOnlySpan(Char), StringComparison)</a></td><td>
返回当前字符串视图的开头是否与指定的字符串匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Substring">Substring(Int32)</a></td><td>
返回从指定位置开始的子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Substring_1">Substring(Int32, Int32)</a></td><td>
返回从指定位置开始指定长度的子字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToCharArray">ToCharArray</a></td><td>
将当前字符串视图中的字符复制到字符数组。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToLower">ToLower()</a></td><td>
返回当前字符串视图的小写形式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToLower_1">ToLower(CultureInfo)</a></td><td>
返回当前字符串视图的小写形式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToLowerInvariant">ToLowerInvariant</a></td><td>
返回当前字符串视图的小写形式，使用固定区域性的大小写规则。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToUpper">ToUpper()</a></td><td>
返回当前字符串视图的大写形式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToUpper_1">ToUpper(CultureInfo)</a></td><td>
返回当前字符串视图的大写形式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_ToUpperInvariant">ToUpperInvariant</a></td><td>
返回当前字符串视图的大写形式，使用固定区域性的大小写规则。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Trim">Trim()</a></td><td>
从当前字符串视图删除所有前导和尾随空白字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Trim_1">Trim(Char)</a></td><td>
从当前字符串视图删除指定字符的前导和尾随匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_Trim_2">Trim(Char[])</a></td><td>
从当前字符串视图删除指定字符数组的前导和尾随匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimEnd">TrimEnd()</a></td><td>
从当前字符串视图删除所有尾随空白字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimEnd_1">TrimEnd(Char)</a></td><td>
从当前字符串视图删除指定字符的尾随匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimEnd_2">TrimEnd(Char[])</a></td><td>
从当前字符串视图删除指定字符数组的尾随匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimStart">TrimStart()</a></td><td>
从当前字符串视图删除所有前导空白字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimStart_1">TrimStart(Char)</a></td><td>
从当前字符串视图删除指定字符的前导匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TrimStart_2">TrimStart(Char[])</a></td><td>
从当前字符串视图删除指定字符数组的前导匹配项。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TryConcat">TryConcat</a></td><td>
尝试连接指定的字符串视图。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_StringView_TryCopyTo">TryCopyTo</a></td><td>
将当前字符串视图的内容复制到目标范围。</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_op_Equality">Equality</a></td><td>
返回指定的 StringView 是否相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_op_Implicit_1">Implicit(String to StringView)</a></td><td>
允许从 <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a> 隐式转换为 StringView。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_op_Implicit">Implicit(StringView to ReadOnlySpan(Char))</a></td><td>
允许从 StringView 隐式转换为 <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan(T)</a>。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_StringView_op_Inequality">Inequality</a></td><td>
返回指定的 StringView 是否不相等。</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_StringView_Empty">Empty</a></td><td>
表示空字符串视图，此字段为只读。</td></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_StringView_NewLineChars">NewLineChars</a></td><td>
Unicode 换行符。</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(Char)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_StringUtil_UnicodeEscape">UnicodeEscape</a></td><td>
返回当前字符串视图的 Unicode 转义字符串。
 (由 <a href="T_Cyjb_StringUtil">StringUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_StringUtil_UnicodeUnescape">UnicodeUnescape</a></td><td>
将字符串视图中的 \u,\U 和 \x 转义转换为对应的字符。
 (由 <a href="T_Cyjb_StringUtil">StringUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#stringview-结构">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />