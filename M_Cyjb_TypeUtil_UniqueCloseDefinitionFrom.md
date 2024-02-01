# TypeUtil.UniqueCloseDefinitionFrom 方法 
 

沿着指定 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的继承链向上查找，直到找到当前泛型类型定义的封闭构造类型。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Type? UniqueCloseDefinitionFrom(
	this Type definition,
	Type type
)
```


#### 参数
&nbsp;<dl><dt>definition</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要获取封闭构造类型的泛型类型定义。</dd><dt>type</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要查找继承链的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a><br />如果当前的泛型类型定义是 *type* 继承链中类型的泛型定义， 或者是 *type* 实现的接口的泛型定义， 或者 *type* 是泛型类型参数且当前泛型类型定义是 *type* 的约束之一， 则为相应的封闭构造类型。否则为 `null`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*definition* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*type* 为 `null`。</td></tr></table>

## Remarks
如果一个类将同一个接口实现了多次，那么该接口对应的封闭构造类型就不是唯一的。

## 示例
下面是 UniqueCloseDefinitionFrom(Type, Type) 方法的简单示例： 
```
Console.WriteLine(typeof(IEnumerable<>).UniqueCloseDefinitionFrom(typeof(List<int>)));
// 输出：System.Collections.Generic.IEnumerable`1[System.Int32]
```


## 参见


#### Reference
<a href="T_Cyjb_TypeUtil">TypeUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />