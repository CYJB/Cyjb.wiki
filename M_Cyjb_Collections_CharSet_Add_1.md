# CharSet.Add 方法 (Char, Char)
 

将指定字符范围添加到当前集合中。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public bool Add(
	char start,
	char end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要添加到当前集合的字符范围起始（包含）。</dd><dt>end</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要添加到当前集合的字符范围结束（包含）。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果该字符范围内的<b>任何</b>字符已添加到集合内，则为 `true`； 如果该字符范围已全部在集合内，则为 `false`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>字符范围的起始大于结束。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_CharSet">CharSet 类</a><br /><a href="Overload_Cyjb_Collections_CharSet_Add">Add 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />