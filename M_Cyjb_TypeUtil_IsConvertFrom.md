# TypeUtil.IsConvertFrom 方法 
 

确定当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的实例是否可以从 *fromType* 的实例类型转换得到。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static bool IsConvertFrom(
	this Type type,
	Type fromType,
	bool isExplicit = false
)
```


#### 参数
&nbsp;<dl><dt>type</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />当前类型。</dd><dt>fromType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要判断能否类型转换得到的类型。</dd><dt>isExplicit (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />如果考虑显式类型转换，则为 `true`；否则只考虑隐式类型转换。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的实例是否可以从 *fromType* 的实例类型转换得到，则为 `true`；否则为 `false`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*type* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*fromType* 为 `null`。</td></tr></table>

## Remarks
判断类型间能否进行类型转换的算法来自于 《CSharp Language Specification》v5.0 的第 6.1 节。

## 示例
下面是 IsConvertFrom(Type, Type, Boolean) 方法的一些实例。 
```
Console.WriteLine(typeof(object).IsExplicitFrom(typeof(uint), false)); // True
Console.WriteLine(typeof(int).IsExplicitFrom(typeof(short), false)); // True
Console.WriteLine(typeof(long?).IsExplicitFrom(typeof(int?), false)); // True
Console.WriteLine(typeof(uint).IsConvertFrom(typeof(object), true)); // True
Console.WriteLine(typeof(short).IsConvertFrom(typeof(int), true)); // True
Console.WriteLine(typeof(int).IsConvertFrom(typeof(long?), true)); // True
```


## 参见


#### Reference
<a href="T_Cyjb_TypeUtil">TypeUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/TypeAssignableFrom.html" target="_blank" rel="noopener noreferrer">
            《C# 判断类型间能否隐式或强制类型转换，以及开放泛型类型转换》</a><br />