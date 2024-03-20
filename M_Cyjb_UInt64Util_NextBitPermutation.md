# UInt64Util.NextBitPermutation 方法 
 

返回指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 二进制表示的下一字典序排列。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static ulong NextBitPermutation(
	this ulong value
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">System.UInt64</a><br />要获取下一字典序排列的 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a><br />*value* 二进制表示的下一字典序排列。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Remarks

方法的返回值与 *value* 的二进制表示包含相同个数的 `1`， 而且是字典序的下一排列。

例如，`102` 的二进制表示为 `0b1100110`，它的下一字典序排列为 `0b1101001`，同样包含 `4` 个 `1`，而相应的值为 `105`。 `105` 的下一字典序排列为 `106` (`0b1101010`)， 接下来是 `108` (`0b1101100`)和 `113` (`0b1110001`)。


## 参见


#### Reference
<a href="T_Cyjb_UInt64Util">UInt64Util 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />