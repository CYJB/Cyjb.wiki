# CharSet.Contains 方法 (Char, Char)
 

确定当前集合是否包含指定范围内的全部字符。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.3

## 语法

**C#**<br />
``` C#
public bool Contains(
	char start,
	char end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要在当前集合中定位的字符起始范围。</dd><dt>end</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要在当前集合中定位的字符结束范围。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果在当前集合中找到范围内的全部字符，则为 `true`；否则为 `false`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>字符范围的起始大于结束。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_CharSet">CharSet 类</a><br /><a href="Overload_Cyjb_Collections_CharSet_Contains">Contains 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />