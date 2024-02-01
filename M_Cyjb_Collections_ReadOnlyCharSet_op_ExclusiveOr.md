# ReadOnlyCharSet.ExclusiveOr 运算符 
 

返回两个字符集合的异或集(symmetric except)。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static ReadOnlyCharSet operator ^(
	ReadOnlyCharSet left,
	IEnumerable<char> right
)
```


#### 参数
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_Cyjb_Collections_ReadOnlyCharSet">Cyjb.Collections.ReadOnlyCharSet</a><br />第一个字符集合。</dd><dt>right</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />第二个字符集合。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet</a><br />两个字符集合的异或集。

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyCharSet">ReadOnlyCharSet 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />