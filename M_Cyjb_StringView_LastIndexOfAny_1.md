# StringView.LastIndexOfAny 方法 (Char[], Int32, Int32)
 

返回指定字符数组中任意字符在当前字符串视图中最后一个匹配项的索引。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public int LastIndexOfAny(
	char[] anyOf,
	int startIndex,
	int count
)
```


#### 参数
&nbsp;<dl><dt>anyOf</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a>[]<br />要检查的字符数组。</dd><dt>startIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />搜索起始位置。</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要搜索的字符个数。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />当前字符串视图中最后一次找到 *anyOf* 中任意字符的索引；如果未找到 *anyOf* 中的字符则返回 `-1`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*startIndex* 或 *count* 小于零。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*startIndex* + *count* 表示的位置不在当前字符串视图内。</td></tr></table>

## Remarks
查找时使用区分大小写和不区分区域性的序列比较。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_LastIndexOfAny">LastIndexOfAny 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />