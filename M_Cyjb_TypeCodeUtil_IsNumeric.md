# TypeCodeUtil.IsNumeric 方法 
 

返回当前 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">TypeCode</a> 是否表示数字类型。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static bool IsNumeric(
	this TypeCode typeCode
)
```


#### 参数
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">System.TypeCode</a><br />要判断的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">TypeCode</a> 表示数字类型，则为 `true`；否则为 `false`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">TypeCode</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Remarks
数字类型为 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Char</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">SByte</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Byte</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Int16</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">UInt16</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Int32</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">UInt32</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Int64</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">UInt64</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Single</a>、<a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Double</a> 和 <a href="https://docs.microsoft.com/dotnet/api/system.typecode" target="_blank" rel="noopener noreferrer">Decimal</a>， 或者基础类型为其中之一的枚举类型。

## 参见


#### Reference
<a href="T_Cyjb_TypeCodeUtil">TypeCodeUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />