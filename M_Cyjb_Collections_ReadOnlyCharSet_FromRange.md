# ReadOnlyCharSet.FromRange 方法 
 

从指定的范围字符串初始化 <a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static ReadOnlyCharSet FromRange(
	string ranges
)
```


#### 参数
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />范围字符串，字符串依次包含了每个字符范围的起止位置。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet</a><br /><a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet</a> 实例。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*ranges* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />